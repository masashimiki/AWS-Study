# 第12章 ハンズオン — 3層Webアプリを作り切る

**所要時間: 約8時間**

第0〜11章で学んだ部品を全部組み合わせて、**実務でそのまま使える3層Webアプリケーション**をゼロから構築します。

## 作るもの

```
[ ユーザー ]
     │ HTTPS
CloudFront ── S3（静的コンテンツ、OAC経由）
     │ /api/*
   ALB (Public Subnet)
     │
ECS on Fargate (Private Subnet)  ← Auto Scaling
     │
Aurora Serverless v2 (Isolated Subnet)
     +
Secrets Manager / KMS / CloudWatch / X-Ray
```

**この章のポイント: 学んだ「決定的な違い」が全部出てきます。**

| 章 | この構築で出てくる箇所 |
|---|---|
| 0 | AZごとのサブネット、リージョン依存 |
| 1 | タスクロール / タスク実行ロール、最小権限 |
| 2 | IGW / NAT GW / ルートテーブル / SG参照 / VPCエンドポイント |
| 3 | ALB / ターゲットグループ |
| 4 | ECS Fargate / タスク定義 |
| 5 | S3 のセキュア設定 / OAC |
| 6 | Aurora / Secrets Manager 統合 |
| 7 | KMS / WAF / セキュリティベースライン |
| 8 | CloudWatch Logs / アラーム / X-Ray |
| 9 | CDK / GitHub Actions OIDC |
| 11 | タグ / コスト意識 |

---

## 事前準備

```bash
# 必要なツール
aws --version          # AWS CLI v2
node --version         # Node.js 20+
cdk --version          # AWS CDK v2
docker --version       # Docker

# 認証確認
aws sts get-caller-identity

# CDK ブートストラップ（初回のみ）
cdk bootstrap aws://$(aws sts get-caller-identity --query Account --output text)/ap-northeast-1
```

> ⚠️ **コストに関する重要な注意**
> この構成は NAT Gateway（約$45/月）、Aurora Serverless v2（最小0.5 ACUで約$45/月）、ALB（約$25/月）が常時課金されます。**合計で1日あたり $4〜5 程度**かかります。
> **学習が終わったら必ず `cdk destroy` してください。** 第11章で作った予算アラートを先に設定しておくことを強く推奨します。

---

## Step 0: プロジェクト作成

```bash
mkdir aws-study-app && cd aws-study-app
cdk init app --language typescript
npm install
```

`bin/aws-study-app.ts` を編集して、全体にタグを付けます（第11章）。

```typescript
#!/usr/bin/env node
import 'source-map-support/register';
import * as cdk from 'aws-cdk-lib';
import { NetworkStack } from '../lib/network-stack';
import { DataStack } from '../lib/data-stack';
import { AppStack } from '../lib/app-stack';

const app = new cdk.App();

const env = {
  account: process.env.CDK_DEFAULT_ACCOUNT,
  region: 'ap-northeast-1',
};

// ★スタックはライフサイクルで分ける（第9章）
const network = new NetworkStack(app, 'StudyNetwork', { env });
const data = new DataStack(app, 'StudyData', { env, vpc: network.vpc });
new AppStack(app, 'StudyApp', {
  env,
  vpc: network.vpc,
  dbCluster: data.cluster,
  dbSecret: data.secret,
});

// ★全リソースに一括タグ付け（第11章: RGが無いAWSでの必須作業）
cdk.Tags.of(app).add('System', 'aws-study');
cdk.Tags.of(app).add('Environment', 'dev');
cdk.Tags.of(app).add('Owner', 'masashi');
cdk.Tags.of(app).add('ManagedBy', 'cdk');
```

---

## Step 1: ネットワーク層（第2章の実践）

`lib/network-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as logs from 'aws-cdk-lib/aws-logs';
import * as iam from 'aws-cdk-lib/aws-iam';

export class NetworkStack extends cdk.Stack {
  public readonly vpc: ec2.Vpc;

  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    this.vpc = new ec2.Vpc(this, 'Vpc', {
      ipAddresses: ec2.IpAddresses.cidr('10.30.0.0/16'),
      maxAzs: 2,                        // ★AZごとにサブネットが作られる（第0章）
      natGateways: 1,                   // ★学習用にコスト削減。本番はAZごとに1台
      subnetConfiguration: [
        // ★「パブリック」= 0.0.0.0/0 → IGW のルートを持つサブネット（第2章）
        { name: 'public',   subnetType: ec2.SubnetType.PUBLIC,              cidrMask: 24 },
        // ★NAT Gateway 経由で外に出られる
        { name: 'private',  subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS, cidrMask: 24 },
        // ★0.0.0.0/0 のルートを持たない = インターネット経路が存在しない
        { name: 'isolated', subnetType: ec2.SubnetType.PRIVATE_ISOLATED,    cidrMask: 24 },
      ],
      // ★DNS属性（忘れるとVPCエンドポイントのプライベートDNSが効かない）
      enableDnsHostnames: true,
      enableDnsSupport: true,
    });

    // ★Gateway エンドポイントは無料。必ず作る（第2章・第5章）
    this.vpc.addGatewayEndpoint('S3Endpoint', {
      service: ec2.GatewayVpcEndpointAwsService.S3,
    });
    this.vpc.addGatewayEndpoint('DynamoDbEndpoint', {
      service: ec2.GatewayVpcEndpointAwsService.DYNAMODB,
    });

    // ★Interface エンドポイント（有料だがNAT GWのデータ処理料を削減）
    //   ECR からのイメージPull と CloudWatch Logs への送信をNAT経由にしない
    const vpceSg = new ec2.SecurityGroup(this, 'VpceSg', {
      vpc: this.vpc,
      description: 'VPC endpoints',
      allowAllOutbound: true,
    });
    vpceSg.addIngressRule(ec2.Peer.ipv4(this.vpc.vpcCidrBlock), ec2.Port.tcp(443));

    for (const [name, svc] of [
      ['EcrApi',         ec2.InterfaceVpcEndpointAwsService.ECR],
      ['EcrDkr',         ec2.InterfaceVpcEndpointAwsService.ECR_DOCKER],
      ['CwLogs',         ec2.InterfaceVpcEndpointAwsService.CLOUDWATCH_LOGS],
      ['SecretsManager', ec2.InterfaceVpcEndpointAwsService.SECRETS_MANAGER],
      // ★Session Manager 用（第8章: 踏み台なしでコンテナ/EC2に接続）
      ['Ssm',            ec2.InterfaceVpcEndpointAwsService.SSM],
      ['SsmMessages',    ec2.InterfaceVpcEndpointAwsService.SSM_MESSAGES],
    ] as const) {
      this.vpc.addInterfaceEndpoint(name, {
        service: svc,
        securityGroups: [vpceSg],
        subnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
      });
    }

    // ★VPCフローログ（第8章: Azure の NSG フローログ相当）
    const flowLogGroup = new logs.LogGroup(this, 'FlowLogs', {
      retention: logs.RetentionDays.ONE_WEEK,     // ★保持期間を必ず指定（第8章・第11章）
      removalPolicy: cdk.RemovalPolicy.DESTROY,
    });
    this.vpc.addFlowLog('FlowLog', {
      destination: ec2.FlowLogDestination.toCloudWatchLogs(flowLogGroup),
      trafficType: ec2.FlowLogTrafficType.ALL,
    });

    new cdk.CfnOutput(this, 'VpcId', { value: this.vpc.vpcId });
  }
}
```

**デプロイして中身を確認:**

```bash
cdk deploy StudyNetwork
```

```bash
# ★「パブリックサブネット」の実体を確認（第2章の理解度チェック2）
VPC_ID=$(aws cloudformation describe-stacks --stack-name StudyNetwork \
  --query 'Stacks[0].Outputs[?OutputKey==`VpcId`].OutputValue' --output text)

aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[].{Name:Tags[?Key==`Name`]|[0].Value,Routes:Routes[].{Dest:DestinationCidrBlock,GW:GatewayId,NAT:NatGatewayId}}' \
  --output json
```

**確認ポイント:**
- `public` のルートテーブルにだけ `0.0.0.0/0 → igw-xxx` がある
- `isolated` のルートテーブルには `local` と S3エンドポイント のルートしかない
- サブネットがAZごとに分かれている（Azureとの最大の違い）

---

## Step 2: データ層（第6章・第7章の実践）

`lib/data-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as rds from 'aws-cdk-lib/aws-rds';
import * as kms from 'aws-cdk-lib/aws-kms';
import * as secretsmanager from 'aws-cdk-lib/aws-secretsmanager';

interface DataStackProps extends cdk.StackProps {
  vpc: ec2.Vpc;
}

export class DataStack extends cdk.Stack {
  public readonly cluster: rds.DatabaseCluster;
  public readonly secret: secretsmanager.ISecret;

  constructor(scope: Construct, id: string, props: DataStackProps) {
    super(scope, id, props);

    // ★カスタマー管理キー（第7章）
    const key = new kms.Key(this, 'DbKey', {
      enableKeyRotation: true,
      description: 'Aurora encryption key',
      removalPolicy: cdk.RemovalPolicy.DESTROY,   // 学習用
    });

    // ★Aurora Serverless v2（第6章）
    this.cluster = new rds.DatabaseCluster(this, 'Aurora', {
      engine: rds.DatabaseClusterEngine.auroraPostgres({
        version: rds.AuroraPostgresEngineVersion.VER_16_4,
      }),
      vpc: props.vpc,
      // ★インターネット経路のないサブネットに配置（第2章の多層防御）
      vpcSubnets: { subnetType: ec2.SubnetType.PRIVATE_ISOLATED },
      writer: rds.ClusterInstance.serverlessV2('writer'),
      readers: [
        // ★リーダーエンドポイント経由で読み取りがスケールする（第6章）
        rds.ClusterInstance.serverlessV2('reader', { scaleWithWriter: true }),
      ],
      serverlessV2MinCapacity: 0.5,
      serverlessV2MaxCapacity: 4,
      defaultDatabaseName: 'appdb',
      // ★Secrets Manager でパスワードを自動生成・管理（第7章）
      credentials: rds.Credentials.fromGeneratedSecret('appuser', {
        secretName: 'study/aurora/credentials',
      }),
      storageEncrypted: true,          // ★作成後に変更できない（第6章・第7章）
      storageEncryptionKey: key,
      backup: { retention: cdk.Duration.days(7) },
      cloudwatchLogsExports: ['postgresql'],
      cloudwatchLogsRetention: cdk.aws_logs.RetentionDays.ONE_WEEK,
      enablePerformanceInsights: true,
      iamAuthentication: true,          // ★IAM DB認証（第6章）
      deletionProtection: false,        // 学習用。本番は true
      removalPolicy: cdk.RemovalPolicy.DESTROY,  // 学習用。本番は SNAPSHOT
    });

    this.secret = this.cluster.secret!;

    // ★シークレットの自動ローテーション（第7章）
    this.cluster.addRotationSingleUser({
      automaticallyAfter: cdk.Duration.days(30),
    });

    new cdk.CfnOutput(this, 'ClusterEndpoint', {
      value: this.cluster.clusterEndpoint.hostname,
    });
    new cdk.CfnOutput(this, 'ReaderEndpoint', {
      value: this.cluster.clusterReadEndpoint.hostname,
    });
  }
}
```

```bash
cdk deploy StudyData
```

**確認ポイント:**

```bash
# ★ライターとリーダーでエンドポイントが分かれている（第6章）
aws rds describe-db-clusters --query 'DBClusters[0].{Writer:Endpoint,Reader:ReaderEndpoint,Encrypted:StorageEncrypted}'

# ★パスワードはSecrets Managerに（コードにもIaCにも平文が無い）
aws secretsmanager get-secret-value --secret-id study/aurora/credentials \
  --query SecretString --output text | jq 'keys'
```

---

## Step 3: アプリケーション（コンテナ）

簡単なNode.jsアプリを作ります。

`app/package.json`:

```json
{
  "name": "study-app",
  "version": "1.0.0",
  "main": "server.js",
  "dependencies": {
    "express": "^4.19.2",
    "pg": "^8.12.0",
    "@aws-sdk/client-secrets-manager": "^3.600.0"
  }
}
```

`app/server.js`:

```javascript
const express = require('express');
const { Pool } = require('pg');
const { SecretsManagerClient, GetSecretValueCommand } =
  require('@aws-sdk/client-secrets-manager');

const app = express();
const port = process.env.PORT || 8080;

// ★構造化JSONログ（第8章: CloudWatch Logs Insights がフィールドをパースできる）
const log = (level, msg, extra = {}) =>
  console.log(JSON.stringify({
    level, msg, timestamp: new Date().toISOString(), ...extra
  }));

let pool = null;

async function getPool() {
  if (pool) return pool;
  // ★アクセスキーもDBパスワードも環境変数に無い。
  //   タスクロール（= Azureのマネージド ID 相当）でSecrets Managerを読む（第1章・第7章）
  const sm = new SecretsManagerClient({});
  const res = await sm.send(new GetSecretValueCommand({
    SecretId: process.env.DB_SECRET_ARN,
  }));
  const cred = JSON.parse(res.SecretString);
  pool = new Pool({
    host: cred.host,
    port: cred.port,
    user: cred.username,
    password: cred.password,
    database: cred.dbname,
    ssl: { rejectUnauthorized: false },
    max: 5,
  });
  return pool;
}

// ★ALBのヘルスチェック用（DBに依存させない）
app.get('/health', (_req, res) => res.json({ status: 'ok' }));

app.get('/api/info', (_req, res) => {
  log('info', 'info requested', { path: '/api/info' });
  res.json({
    message: 'Hello from ECS Fargate',
    az: process.env.AWS_AVAILABILITY_ZONE || 'unknown',
    taskArn: process.env.ECS_CONTAINER_METADATA_URI_V4 ? 'fargate' : 'local',
  });
});

app.get('/api/db', async (_req, res) => {
  const start = Date.now();
  try {
    const p = await getPool();
    const r = await p.query('SELECT NOW() as now, version() as version');
    log('info', 'db query ok', { latencyMs: Date.now() - start, path: '/api/db' });
    res.json(r.rows[0]);
  } catch (e) {
    log('error', 'db query failed', {
      latencyMs: Date.now() - start, path: '/api/db', error: e.message
    });
    res.status(500).json({ error: 'database error' });
  }
});

app.listen(port, () => log('info', `listening on ${port}`));
```

`app/Dockerfile`:

```dockerfile
FROM public.ecr.aws/docker/library/node:20-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY server.js ./
EXPOSE 8080
USER node
CMD ["node", "server.js"]
```

---

## Step 4: アプリケーション層（第3章・第4章・第7章・第8章の実践）

`lib/app-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as ecsPatterns from 'aws-cdk-lib/aws-ecs-patterns';
import * as rds from 'aws-cdk-lib/aws-rds';
import * as secretsmanager from 'aws-cdk-lib/aws-secretsmanager';
import * as logs from 'aws-cdk-lib/aws-logs';
import * as cloudwatch from 'aws-cdk-lib/aws-cloudwatch';
import * as cwActions from 'aws-cdk-lib/aws-cloudwatch-actions';
import * as sns from 'aws-cdk-lib/aws-sns';
import * as wafv2 from 'aws-cdk-lib/aws-wafv2';

interface AppStackProps extends cdk.StackProps {
  vpc: ec2.Vpc;
  dbCluster: rds.DatabaseCluster;
  dbSecret: secretsmanager.ISecret;
}

export class AppStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props: AppStackProps) {
    super(scope, id, props);

    const cluster = new ecs.Cluster(this, 'Cluster', {
      vpc: props.vpc,
      containerInsightsV2: ecs.ContainerInsights.ENABLED,
      enableFargateCapacityProviders: true,
    });

    // ★L3パターン: ALB + TG + Listener + SG + タスク定義 + サービス + IAMロール（第9章）
    const service = new ecsPatterns.ApplicationLoadBalancedFargateService(this, 'Service', {
      cluster,
      cpu: 512,
      memoryLimitMiB: 1024,
      desiredCount: 2,
      // ★Graviton (ARM64): 約20%安い（第3章・第11章）
      runtimePlatform: { cpuArchitecture: ecs.CpuArchitecture.ARM64 },
      taskImageOptions: {
        // ローカルの Dockerfile をビルドしてECRに自動プッシュ
        image: ecs.ContainerImage.fromAsset('app'),
        containerPort: 8080,
        environment: {
          DB_SECRET_ARN: props.dbSecret.secretArn,
          NODE_ENV: 'production',
        },
        logDriver: ecs.LogDrivers.awsLogs({
          streamPrefix: 'app',
          logRetention: logs.RetentionDays.ONE_WEEK,  // ★必須（第8章・第11章）
        }),
      },
      // ★タスクはPrivateサブネット、ALBはPublicサブネット（第2章）
      taskSubnets: { subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS },
      publicLoadBalancer: true,
      // ★ECS Exec: kubectl exec 相当（第4章）
      enableExecuteCommand: true,
      circuitBreaker: { rollback: true },   // デプロイ失敗時に自動ロールバック
      healthCheckGracePeriod: cdk.Duration.seconds(60),
    });

    // ★ヘルスチェックのパスを /health に（DBに依存しないエンドポイント）
    service.targetGroup.configureHealthCheck({
      path: '/health',
      interval: cdk.Duration.seconds(15),
      healthyThresholdCount: 2,
      unhealthyThresholdCount: 3,
    });

    // ★タスクロール（Azureのマネージド ID 相当）に最小権限を付与（第1章）
    //   grantRead が IAMポリシー + KMS の Decrypt 権限を自動生成する
    props.dbSecret.grantRead(service.taskDefinition.taskRole);

    // ★SG参照チェーン: DBはアプリのSGからのみ許可（第2章）
    props.dbCluster.connections.allowDefaultPortFrom(
      service.service,
      'from ECS tasks',
    );

    // ★ターゲット追跡オートスケーリング（第3章）
    const scaling = service.service.autoScaleTaskCount({
      minCapacity: 2,
      maxCapacity: 8,
    });
    scaling.scaleOnCpuUtilization('CpuScaling', {
      targetUtilizationPercent: 50,
      scaleInCooldown: cdk.Duration.seconds(120),
      scaleOutCooldown: cdk.Duration.seconds(60),
    });
    scaling.scaleOnRequestCount('RequestScaling', {
      requestsPerTarget: 500,
      targetGroup: service.targetGroup,
    });

    // ---------- WAF（第7章） ----------
    // ★ALB用なので同一リージョンでOK。CloudFront用なら us-east-1 が必要
    const webAcl = new wafv2.CfnWebACL(this, 'WebAcl', {
      scope: 'REGIONAL',
      defaultAction: { allow: {} },
      visibilityConfig: {
        cloudWatchMetricsEnabled: true,
        metricName: 'study-webacl',
        sampledRequestsEnabled: true,
      },
      rules: [
        {
          name: 'AWSManagedRulesCommonRuleSet',
          priority: 1,
          overrideAction: { none: {} },
          statement: {
            managedRuleGroupStatement: {
              vendorName: 'AWS',
              name: 'AWSManagedRulesCommonRuleSet',
            },
          },
          visibilityConfig: {
            cloudWatchMetricsEnabled: true,
            metricName: 'common-rules',
            sampledRequestsEnabled: true,
          },
        },
        {
          name: 'RateLimit',
          priority: 2,
          action: { block: {} },
          statement: {
            rateBasedStatement: { limit: 2000, aggregateKeyType: 'IP' },
          },
          visibilityConfig: {
            cloudWatchMetricsEnabled: true,
            metricName: 'rate-limit',
            sampledRequestsEnabled: true,
          },
        },
      ],
    });

    new wafv2.CfnWebACLAssociation(this, 'WebAclAssoc', {
      resourceArn: service.loadBalancer.loadBalancerArn,
      webAclArn: webAcl.attrArn,
    });

    // ---------- 監視（第8章） ----------
    const alarmTopic = new sns.Topic(this, 'AlarmTopic', {
      displayName: 'study-app-alarms',
    });

    service.targetGroup.metrics.unhealthyHostCount()
      .createAlarm(this, 'UnhealthyHosts', {
        threshold: 1,
        evaluationPeriods: 2,
        treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
      })
      .addAlarmAction(new cwActions.SnsAction(alarmTopic));

    service.loadBalancer.metrics.httpCodeTarget(
      cdk.aws_elasticloadbalancingv2.HttpCodeTarget.TARGET_5XX_COUNT,
    ).createAlarm(this, 'Target5xx', {
      threshold: 10,
      evaluationPeriods: 1,
      treatMissingData: cloudwatch.TreatMissingData.NOT_BREACHING,
    }).addAlarmAction(new cwActions.SnsAction(alarmTopic));

    // ★ダッシュボード
    new cloudwatch.Dashboard(this, 'Dashboard', {
      dashboardName: 'study-app',
      widgets: [[
        new cloudwatch.GraphWidget({
          title: 'ALB Requests / Errors',
          left: [service.loadBalancer.metrics.requestCount()],
          right: [service.loadBalancer.metrics.httpCodeTarget(
            cdk.aws_elasticloadbalancingv2.HttpCodeTarget.TARGET_5XX_COUNT)],
        }),
        new cloudwatch.GraphWidget({
          title: 'ECS CPU / Memory',
          left: [service.service.metricCpuUtilization()],
          right: [service.service.metricMemoryUtilization()],
        }),
      ]],
    });

    new cdk.CfnOutput(this, 'AlbUrl', {
      value: `http://${service.loadBalancer.loadBalancerDnsName}`,
    });
    new cdk.CfnOutput(this, 'AlarmTopicArn', { value: alarmTopic.topicArn });
  }
}
```

**デプロイ:**

```bash
cdk diff StudyApp      # ★Azure の What-If 相当。IAMとSGの変更が強調される
cdk deploy StudyApp
```

---

## Step 5: 動作確認

```bash
ALB_URL=$(aws cloudformation describe-stacks --stack-name StudyApp \
  --query 'Stacks[0].Outputs[?OutputKey==`AlbUrl`].OutputValue' --output text)

curl $ALB_URL/health
curl $ALB_URL/api/info
curl $ALB_URL/api/db      # ★Secrets Manager 経由でAuroraに接続できているか
```

`/api/db` が成功すれば、**タスクロール → Secrets Manager → Aurora という「パスワードをコードに持たない」経路が動いている**ことになります。

---

## Step 6: 学んだことを確認する検証タスク

### 検証1: SG参照チェーンの確認（第2章）

```bash
VPC_ID=$(aws cloudformation describe-stacks --stack-name StudyNetwork \
  --query 'Stacks[0].Outputs[?OutputKey==`VpcId`].OutputValue' --output text)

aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'SecurityGroups[].{Desc:Description,Ingress:IpPermissions[].{Port:FromPort,Cidr:IpRanges[].CidrIp,Sg:UserIdGroupPairs[].GroupId}}' \
  --output json
```

**Auroraのセキュリティグループの送信元がCIDRではなくECSサービスのSG IDになっていることを確認してください。**

### 検証2: ECS Exec でコンテナに入る（第4章）

```bash
CLUSTER=$(aws ecs list-clusters --query 'clusterArns[0]' --output text)
TASK=$(aws ecs list-tasks --cluster $CLUSTER --query 'taskArns[0]' --output text)

aws ecs execute-command --cluster $CLUSTER --task $TASK \
  --container web --interactive --command "/bin/sh"
```

コンテナ内で:

```sh
# ★環境変数にDBパスワードが「無い」ことを確認
env | grep -i -E 'password|secret'
# → DB_SECRET_ARN（ARNだけ）しか無い

# ★タスクロールの一時認証情報が取得されている（第1章）
curl -s $AWS_CONTAINER_CREDENTIALS_RELATIVE_URI \
  | head -c 200
```

### 検証3: 構造化ログをクエリする（第8章）

```bash
LOG_GROUP=$(aws logs describe-log-groups --log-group-name-prefix /aws/ecs \
  --query 'logGroups[0].logGroupName' --output text)

# 何度かアクセスしてログを作る
for i in $(seq 1 20); do curl -s $ALB_URL/api/db > /dev/null; done

QID=$(aws logs start-query --log-group-name $LOG_GROUP \
  --start-time $(($(date +%s) - 900)) --end-time $(date +%s) \
  --query-string 'fields @timestamp, level, path, latencyMs
    | filter ispresent(latencyMs)
    | stats count(*) as reqs, avg(latencyMs) as avgMs, pct(latencyMs, 95) as p95 by path' \
  --query queryId --output text)

sleep 5
aws logs get-query-results --query-id $QID
```

**JSONログのフィールドが自動でパースされている**ことを確認してください（第8章）。KQLとの書き比べを意識しながら書いてみてください。

### 検証4: オートスケールを発火させる（第3章）

```bash
# 負荷をかける（別ターミナルで）
while true; do curl -s $ALB_URL/api/info > /dev/null; done
```

```bash
# タスク数の推移を観察
watch -n 10 "aws ecs describe-services --cluster $CLUSTER \
  --services \$(aws ecs list-services --cluster $CLUSTER --query 'serviceArns[0]' --output text) \
  --query 'services[0].{Desired:desiredCount,Running:runningCount}'"
```

### 検証5: 障害注入 — タスクを強制停止する（第10章）

```bash
aws ecs stop-task --cluster $CLUSTER --task $TASK --reason "failure test"

# ALBが異常を検知して切り離し、ECSが新しいタスクを起動することを確認
watch -n 5 "aws elbv2 describe-target-health --target-group-arn <TG_ARN> \
  --query 'TargetHealthDescriptions[].{Target:Target.Id,State:TargetHealth.State}'"
```

**サービスが継続していることを `curl` で確認してください。** これが「インスタンスは使い捨て」の実感です（第10章）。

### 検証6: WAFのレート制限を発火させる（第7章）

```bash
# 2000リクエスト/5分の制限にかける
for i in $(seq 1 3000); do curl -s -o /dev/null $ALB_URL/api/info & done; wait

# ブロックされたリクエストを確認
aws wafv2 get-sampled-requests \
  --web-acl-arn <WEBACL_ARN> --rule-metric-name rate-limit \
  --scope REGIONAL --time-window StartTime=$(date -u -d '10 min ago' +%s),EndTime=$(date -u +%s) \
  --max-items 10
```

### 検証7: コストを確認する（第11章）

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date -d '7 days ago' +%Y-%m-%d),End=$(date +%Y-%m-%d) \
  --granularity DAILY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[-1].Groups[?Metrics.UnblendedCost.Amount>`0.1`].{Service:Keys[0],Cost:Metrics.UnblendedCost.Amount}' \
  --output table
```

**NAT Gateway、ALB、RDS が上位に来ているはずです。** 第11章の「隠れコスト」が実感できます。

タグ別のコストも見てみてください（コスト配分タグを有効化してから24時間後）:

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date -d '7 days ago' +%Y-%m-%d),End=$(date +%Y-%m-%d) \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=TAG,Key=System --output table
```

---

## Step 7: CI/CD をつなぐ（第9章）

`.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]
  pull_request:

permissions:
  id-token: write     # ★OIDC（キーレス認証）に必須
  contents: read
  pull-requests: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci

      # ★アクセスキーをSecretsに置かない（第9章）
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ap-northeast-1

      - run: aws sts get-caller-identity

      - name: CDK Diff
        if: github.event_name == 'pull_request'
        run: npx cdk diff --all

      - name: CDK Deploy
        if: github.ref == 'refs/heads/main'
        run: npx cdk deploy --all --require-approval never
```

デプロイ用ロールは第9章の `github-oidc.yaml` で作成します。

---

## Step 8: 片付け（必ず実行）

```bash
# アプリ → データ → ネットワークの順に削除
cdk destroy StudyApp
cdk destroy StudyData
cdk destroy StudyNetwork
```

**削除後の確認（消え残りが無いか）:**

```bash
# NAT Gateway（最も高い）
aws ec2 describe-nat-gateways --filter Name=state,Values=available \
  --query 'NatGateways[].{Id:NatGatewayId,Vpc:VpcId}' --output table

# 未関連付けのEIP（課金される）
aws ec2 describe-addresses --query 'Addresses[?!AssociationId].PublicIp' --output table

# ALB
aws elbv2 describe-load-balancers --query 'LoadBalancers[].LoadBalancerName' --output table

# RDS
aws rds describe-db-clusters --query 'DBClusters[].DBClusterIdentifier' --output table

# ECRのイメージ（CDKのアセット）
aws ecr describe-repositories --query 'repositories[].repositoryName' --output table
```

> **CDKアセット用のECRリポジトリとS3バケット（`cdk-hnb659fds-*`）は `cdk destroy` では消えません。** 学習を完全に終えるなら `cdk bootstrap` で作られたスタック（`CDKToolkit`）も削除してください。ただし今後もCDKを使うなら残しておいて問題ありません。

---

## この章で確認できたこと

| 学んだ「違い」 | この構築での実感 |
|---|---|
| サブネットはAZ固定 | 2AZ × 3層 = 6サブネットが生成された |
| パブリック = ルートテーブル次第 | `0.0.0.0/0 → IGW` の有無だけが違う |
| SGは拒否が書けない / SG参照ができる | CIDRを一切書かずに階層防御を組めた |
| IAMロールは「成り代わる身分」 | タスクロールで、キーレスにSecrets Managerを読めた |
| タスクロール vs タスク実行ロール | 前者はアプリ、後者はECRとログ |
| Key Vault は3つに分かれる | KMS（暗号化）+ Secrets Manager（パスワード）を別々に使った |
| KQLは使えない | Logs Insights の構文でクエリを書いた |
| RGが無い | タグを一括付与し、Cost Explorer でシステム別に集計した |
| NAT Gatewayが高い | 1日のコストの大半を占めることを確認した |
| インスタンスは使い捨て | タスクを強制停止してもサービスが継続した |

---

## 発展課題

余力があれば、以下を追加してみてください。

1. **CloudFront + S3（OAC）を前段に追加**（第5章）— 静的コンテンツを配信し、S3は完全非公開に
2. **ACM証明書 + 独自ドメイン + Route 53**（第2章・第7章）— HTTPS化
3. **X-Ray でトレースを有効化**（第8章）— ADOT サイドカーを追加
4. **Aurora のリードレプリカにアプリの読み取りを向ける**（第6章）
5. **Fargate Spot を使う**（第4章・第11章）— キャパシティプロバイダー戦略で70%削減
6. **FIS でAZ障害をシミュレート**（第10章）
7. **開発環境の夜間停止を実装**（第11章）— EventBridge Scheduler + Lambda
8. **Blue/Green デプロイ**（CodeDeploy）— Azure App Service のスロットに相当

---

## リンク

**この章で使ったAWS公式ドキュメント**
- [AWS CDK 開発者ガイド](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/home.html)
- [ecs-patterns の API リファレンス](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_ecs_patterns-readme.html)
- [Amazon ECS デベロッパーガイド](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html)
- [Aurora Serverless v2](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [AWS WAF マネージドルール](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/aws-managed-rule-groups.html)
- [ECS Exec](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/ecs-exec.html)

**さらに実践したい人へ**
- [AWS ワークショップ一覧](https://workshops.aws/) — 公式のハンズオン教材が数百本
- [AWS Hands-on for Beginners（日本語）](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-hands-on/) — **日本語の入門ハンズオン。おすすめ**
- [AWS オブザーバビリティ ワークショップ（日本語）](https://catalog.workshops.aws/observability/ja-JP)
- [Amazon ECS Workshop](https://ecsworkshop.com/)
- [Serverless Land](https://serverlessland.com/) — サーバーレスのパターン集

---

前章: [第11章 コスト管理](../11-cost/) / 次章: [第13章 データとAI](../13-data-ai/)
