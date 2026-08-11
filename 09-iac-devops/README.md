# 第9章 IaC と DevOps

**所要時間: 約6時間**

第0章で述べた通り、**AWSにはリソースグループが無いのでIaCの重要度がAzureより高い**です。この章では CloudFormation / CDK / Terraform を実際に比較します。

## この章のゴール

- [ ] ARM/Bicep と CloudFormation の対応関係を説明できる
- [ ] CDK が Bicep と何が違うか説明できる
- [ ] CloudFormation / CDK / Terraform を要件から選べる
- [ ] CDK でスタックを書いてデプロイできる
- [ ] GitHub Actions から OIDC でキーレスにデプロイできる
- [ ] スタックのドリフト検出と削除ポリシーを扱える

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| **ARM テンプレート** | JSON。冗長だが Azure Resource Manager がすべてを統一的に扱う |
| **Bicep** | ARMのDSL。簡潔で読みやすい。`az deployment group create` でデプロイ |
| **デプロイスコープ** | テナント / 管理グループ / サブスクリプション / **リソースグループ** |
| **What-If** | 適用前に差分を確認 |
| Azure DevOps / Azure Pipelines | CI/CD。YAML パイプライン |
| Azure Repos / Artifacts | Git / パッケージ |
| Terraform (azurerm) | 実務で広く使われている |

**Azureエンジニアの前提: 「RGを指定してデプロイする」「RGごと消せる」**

AWSでは**スタックがその役割を担います**。

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **ARM テンプレート / Bicep** | **AWS CloudFormation** | [CloudFormation とは](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/Welcome.html) |
| **リソースグループ（デプロイ単位）** | **CloudFormation スタック** | [スタック](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/stacks.html) |
| **What-If** | **チェンジセット (Change Set)** | [チェンジセット](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html) |
| （相当物なし） | **AWS CDK** ⭐ | [AWS CDK](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/home.html) |
| （サーバーレス専用の簡略記法なし） | **AWS SAM** | [AWS SAM](https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/what-is-sam.html) |
| Terraform (azurerm) | **Terraform (aws provider)** | [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) |
| 管理グループスコープのデプロイ | **StackSets**（複数アカウント/リージョン） | [StackSets](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html) |
| Azure Blueprints | CloudFormation StackSets + Control Tower | — |
| Azure Pipelines | **CodePipeline + CodeBuild** ⚠️ / GitHub Actions | [CodePipeline](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/welcome.html) |
| Azure Repos | **CodeCommit（新規提供終了）** → GitHub 等 ⚠️ | [CodeConnections](https://docs.aws.amazon.com/ja_jp/dtconsole/latest/userguide/welcome-connections.html) |
| Azure Artifacts | **CodeArtifact** | [CodeArtifact](https://docs.aws.amazon.com/ja_jp/codeartifact/latest/ug/welcome.html) |
| Azure Developer CLI (azd) | AWS SAM CLI / Copilot CLI | [Copilot CLI](https://aws.github.io/copilot-cli/ja/) |
| ワークロードID フェデレーション | **IAM OIDC IDプロバイダ** | [OIDC フェデレーション](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers_create_oidc.html) |

---

## ③ 決定的な違い

### 違い1: スタックがリソースグループの代わり ★概念の核心

| | Azure | AWS |
|---|---|---|
| デプロイ先の指定 | **リソースグループを指定** | **スタック名を指定**（RGのような場所の指定は無い） |
| 削除単位 | RG または デプロイ | **スタック** |
| 同じRGに複数デプロイ | ✅ 普通にやる | スタックは独立。同じリソースを2つのスタックが管理することはできない |
| リソースの所属 | **RGに属する（必須）** | **スタックに属する（任意）**。手動作成のリソースはどのスタックにも属さない |

**AWSでは「スタックに入っていないリソース」が普通に存在します。** これが管理を難しくする最大の要因です。

```
Azure: リソース → 必ずRGに属する → RGを見れば全部わかる
AWS:   リソース → スタックに属するかもしれないし、属さないかもしれない
```

**実務上の鉄則: 全リソースをIaCで作る。コンソールでの手作りを禁止する。**

### 違い2: スタックの状態遷移とロールバック ★Azureにない挙動

CloudFormationは、更新に失敗すると**自動的に前の状態にロールバックします**。これはARMデプロイ（差分適用、ロールバックはオプション）と大きく違います。

| 状態 | 意味 |
|---|---|
| `CREATE_COMPLETE` | 作成成功 |
| `UPDATE_COMPLETE` | 更新成功 |
| `UPDATE_ROLLBACK_COMPLETE` | 更新失敗 → ロールバック成功 |
| `UPDATE_ROLLBACK_FAILED` | ⚠️ **ロールバックにも失敗**。手動介入が必要 |
| `ROLLBACK_COMPLETE` | **初回作成に失敗** → この状態のスタックは**更新できず、削除するしかない** ⚠️ |
| `DELETE_FAILED` | 削除失敗（S3にオブジェクトが残っている等） |

**`ROLLBACK_COMPLETE` は初学者が必ずハマります。** 新規スタックの作成に失敗するとこの状態になり、修正してデプロイし直そうとしても `UPDATE` できません。**一度削除してから作り直す**必要があります。

```bash
aws cloudformation delete-stack --stack-name my-stack
aws cloudformation wait stack-delete-complete --stack-name my-stack
# その後、再度 deploy
```

開発中は `--disable-rollback` を付けると、失敗時にロールバックせず原因調査ができます。

```bash
aws cloudformation deploy --stack-name my-stack --template-file t.yaml --disable-rollback
```

### 違い3: 削除ポリシー — 大事故を防ぐ設定

CloudFormationはスタック削除時にリソースも削除します。**DBやS3を誤って消さないための保護が必要です。**

| 属性 | 意味 |
|---|---|
| `DeletionPolicy: Delete` | 既定。スタック削除時に消える |
| `DeletionPolicy: Retain` | **スタックから切り離すだけで、リソースは残す** |
| `DeletionPolicy: Snapshot` | 削除前にスナップショットを取る（RDS, EBS等） |
| `UpdateReplacePolicy` | **リソースが置換される更新時**の挙動（見落としがち） |

```yaml
Database:
  Type: AWS::RDS::DBInstance
  DeletionPolicy: Snapshot          # ★スタック削除時にスナップショット
  UpdateReplacePolicy: Snapshot     # ★置換更新時にもスナップショット
  Properties:
    DeletionProtection: true        # ★RDS側の削除保護も併用
```

さらに**スタックポリシー**で、特定リソースの更新自体を禁止できます。

```json
{
  "Statement": [{
    "Effect": "Deny",
    "Action": ["Update:Replace", "Update:Delete"],
    "Principal": "*",
    "Resource": "LogicalResourceId/ProductionDatabase"
  }]
}
```

Azureの「リソースロック (CanNotDelete)」に相当する保護は、AWSでは**スタックポリシー + リソース側の削除保護 + SCP**を組み合わせます。

**「置換 (Replacement)」の概念を理解してください。** CloudFormationはプロパティによっては「更新」ではなく「**新しく作って古いのを消す**」動作をします。RDSのDBインスタンス識別子やEC2のAMI IDを変えると置換が起きます。**チェンジセットで必ず確認してください。**

→ [更新動作（置換・中断なし・一部中断）](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html)

### 違い4: CDK — Bicepより1段階上の抽象

**AWS CDK は Bicep とは根本的に違います。**

| | Bicep | AWS CDK |
|---|---|---|
| 言語 | **専用DSL** | **TypeScript / Python / Java / C# / Go**（汎用言語） |
| 抽象化 | ARMリソースの薄いラッパー | **L1 / L2 / L3 の3層構造** |
| ロジック | 限定的（ループ、条件） | **完全なプログラミング**（クラス、関数、テスト、npm パッケージ） |
| 出力 | ARMテンプレート | **CloudFormationテンプレート** |
| 再利用 | モジュール | **クラス / Construct / npm パッケージとして配布可** |

**CDKのコンストラクトの3層:**

| レベル | 説明 | 例 |
|---|---|---|
| **L1 (Cfn*)** | CloudFormationリソースの1:1マッピング。Bicepとほぼ同じ抽象度 | `CfnBucket` |
| **L2** | ⭐ **ベストプラクティスがデフォルトで入る**。よく使う設定が簡潔に書ける | `s3.Bucket` |
| **L3 (Patterns)** | 複数リソースの組み合わせパターン | `ApplicationLoadBalancedFargateService` |

**L2の威力を見てください:**

```typescript
// CDK (L2) — たった6行
const vpc = new ec2.Vpc(this, 'Vpc', { maxAzs: 2 });
const cluster = new ecs.Cluster(this, 'Cluster', { vpc });
new ecsPatterns.ApplicationLoadBalancedFargateService(this, 'Service', {
  cluster,
  taskImageOptions: { image: ecs.ContainerImage.fromRegistry('nginx') },
  desiredCount: 2,
});
```

このコードは、**VPC、サブネット×4、IGW、NAT GW×2、ルートテーブル、ECSクラスター、タスク定義、IAMロール×2、ALB、ターゲットグループ、リスナー、セキュリティグループ×2、ロググループ** を含む約60リソースのCloudFormationテンプレートを生成します。

Bicepではここまでの抽象化はできません。**これがCDKを推す最大の理由です。**

ただし注意点もあります:
- 生成されるリソースが多く、**何が作られるか把握しづらい**（`cdk synth` で必ず確認する）
- L3パターンは融通が利かない場面がある
- CDKのバージョンアップで生成物が変わることがある

→ [AWS CDK とは](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/home.html)
→ [CDK コンストラクトライブラリ](https://docs.aws.amazon.com/cdk/api/v2/)
→ [Construct Hub](https://constructs.dev/) — サードパーティ製コンストラクトの検索

### 違い5: CodeCommit の新規提供終了

**AWS CodeCommit（Azure Repos 相当）は、2024年7月以降、新規顧客への提供を終了しました。** 既存ユーザーは継続利用できますが、新規構築では使えません。

**現在のAWSにおけるCI/CD構成の実務解:**

| 選択肢 | 評価 |
|---|---|
| **GitHub + GitHub Actions** | ⭐ **最も一般的**。OIDCでキーレス認証、エコシステムが豊富 |
| GitHub + CodePipeline (CodeConnections経由) | AWSネイティブのデプロイ制御が必要な場合 |
| GitLab / Bitbucket + CodePipeline | 同上 |
| Azure DevOps + AWS Toolkit | Azure DevOpsの資産を活かす場合 |

**Azure Pipelines を使っていた場合、GitHub Actions への移行が最も素直です。** YAMLの書き方も似ています。

→ [AWS CodeConnections](https://docs.aws.amazon.com/ja_jp/dtconsole/latest/userguide/welcome-connections.html)

### 違い6: GitHub Actions からのキーレス認証（OIDC）★必須知識

Azureの「ワークロードID フェデレーション」と全く同じ発想です。**アクセスキーをGitHub Secretsに置かないでください。**

```
GitHub Actions
    │ OIDC トークン（GitHubが署名）
    ↓
AWS IAM OIDC IDプロバイダ（token.actions.githubusercontent.com を信頼）
    │ AssumeRoleWithWebIdentity
    ↓
IAM ロール（信頼ポリシーで repo/branch を限定）
    │ 一時認証情報（15分〜1時間）
    ↓
AWS リソースを操作
```

信頼ポリシーの例:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:myorg/myrepo:ref:refs/heads/main"
      }
    }
  }]
}
```

**`sub` の条件を必ず絞ってください。** `repo:myorg/*` のように広く書くと、そのOrganizationの任意のリポジトリから本番環境にデプロイできてしまいます。

→ [GitHub Actions での OIDC](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
→ [configure-aws-credentials アクション](https://github.com/aws-actions/configure-aws-credentials)

### 違い7: Terraform を使うべきか

**Azureで既にTerraformを使っているなら、AWSでもTerraformが最短です。**

| | CloudFormation / CDK | Terraform |
|---|---|---|
| 状態管理 | **AWSがマネージド**（スタックが状態） | **tfstate を自分で管理**（S3 + DynamoDB ロック） |
| マルチクラウド | ❌ AWSのみ | ✅ Azure/AWS/GCPを同じHCLで |
| 新サービス対応 | 通常AWS公式が最速 | やや遅れることがある |
| ドリフト検出 | `detect-stack-drift` | `terraform plan` で自然に検出 |
| 学習コスト | AWS内で完結 | HCLの学習が必要（Azure経験があれば済んでいる） |
| ロールバック | **自動** | ❌ 手動（`plan` で事前確認する文化） |
| インポート | 対応（やや面倒） | `terraform import` / `import` ブロック |

**判断の指針:**

```
Azureで既にTerraformを運用している        → ⭐ Terraform（学習コストゼロ、統一運用）
AWS単独 + チームがTypeScript/Pythonを書ける → ⭐ AWS CDK
AWS単独 + 宣言的な設定ファイルを好む       → CloudFormation
サーバーレスに特化                         → AWS SAM
複数クラウド・オンプレも含む統一管理       → Terraform
```

**この教材では CloudFormation と CDK を扱いますが、実務でTerraformを選ぶのは全く問題ありません。** 重要なのは「何かしらのIaCで100%管理する」ことです。

---

## ④ 実務での設計判断

### 判断1: スタックの分割単位

Azureで「RGをどう分けるか」を考えていたのと同じ問題です。

**推奨: ライフサイクルで分ける**

```
network-stack       … VPC、サブネット、TGW（滅多に変わらない）
security-stack      … KMS、IAMロール、SG（たまに変わる）
data-stack          … RDS、DynamoDB、S3（データがあるので慎重に）
app-stack           … ECS、Lambda、ALB（頻繁に変わる）
```

**変更頻度が違うものを同じスタックに入れないでください。** アプリのデプロイのたびにVPCのチェンジセットを評価するのは無駄ですし、事故リスクも上がります。

スタック間の値の受け渡し:

| 方法 | 説明 |
|---|---|
| **クロススタック参照** (`Export` / `ImportValue`) | 簡単だが、**エクスポート元が削除できなくなる**という強い依存を作る |
| **SSM Parameter Store** | ⭐ 疎結合。エクスポート元の変更が自由 |
| CDKのスタック間参照 | CDKが自動的にExport/Importを生成 |

**実務では SSM Parameter Store 経由を推奨します。**

```yaml
# network-stack: 出力をSSMに書く
VpcIdParam:
  Type: AWS::SSM::Parameter
  Properties:
    Name: /study/network/vpc-id
    Type: String
    Value: !Ref Vpc

# app-stack: SSMから読む
Parameters:
  VpcId:
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::VPC::Id>'
    Default: /study/network/vpc-id
```

### 判断2: 環境の分け方

```
本番 / ステージング / 開発 は 別AWSアカウント（第0章・第10章）
        ↓
各アカウントに同じテンプレートを、パラメータを変えてデプロイ
        ↓
CDKなら: cdk deploy -c env=prod  /  Stage クラスで環境を表現
CFnなら: パラメータファイルを環境ごとに用意
```

**Azureの「同じテンプレートを別サブスクリプション・別RGにデプロイ」と同じ発想ですが、AWSではアカウントを跨ぐのでデプロイロールの設計が加わります。**

### 判断3: CI/CDパイプラインの構成

```
[ Pull Request ]
  ├ Lint（cfn-lint / cdk synth / tflint）
  ├ セキュリティスキャン（cfn_nag / checkov / Trivy）
  ├ 単体テスト（CDK なら jest でスナップショットテスト）
  └ チェンジセット / terraform plan の結果をPRにコメント

[ main へマージ ]
  ├ Dev アカウントへ自動デプロイ
  ├ 統合テスト
  ├ ★手動承認ゲート
  └ Prod アカウントへデプロイ
```

**手動承認ゲート**は Azure Pipelines の「環境の承認」に相当します。GitHub Actions では [Environments の Required reviewers](https://docs.github.com/ja/actions/deployment/targeting-different-environments/using-environments-for-deployment)、CodePipeline では手動承認アクションで実現します。

### 判断4: ドリフト（手動変更）への対処

コンソールで手を入れると、IaCの定義と実態がズレます。

```bash
# ドリフト検出
aws cloudformation detect-stack-drift --stack-name study-vpc
aws cloudformation describe-stack-resource-drifts --stack-name study-vpc \
  --stack-resource-drift-status-filters MODIFIED DELETED
```

**AWS Config Rule `cloudformation-stack-drift-detection-check` で定期的に自動検出できます。**

Terraformなら `terraform plan` を定期実行するだけで検出できます。

---

## ⑤ ハンズオン

### 実習1: CDK プロジェクトを作る

```bash
mkdir cdk-study && cd cdk-study
cdk init app --language typescript
```

初回のみ、アカウント×リージョンにCDK用のリソース（S3バケット、IAMロール等）を作ります。

```bash
cdk bootstrap aws://$(aws sts get-caller-identity --query Account --output text)/ap-northeast-1
```

Azureで言えば「デプロイ用のストレージアカウントとサービスプリンシパルを用意する」に近い準備です。

### 実習2: L2 コンストラクトでVPC + ECS + ALB を書く

`lib/cdk-study-stack.ts`:

```typescript
import * as cdk from 'aws-cdk-lib';
import { Construct } from 'constructs';
import * as ec2 from 'aws-cdk-lib/aws-ec2';
import * as ecs from 'aws-cdk-lib/aws-ecs';
import * as ecsPatterns from 'aws-cdk-lib/aws-ecs-patterns';
import * as s3 from 'aws-cdk-lib/aws-s3';
import * as logs from 'aws-cdk-lib/aws-logs';

export class CdkStudyStack extends cdk.Stack {
  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);

    // ★これだけで VPC + サブネット×6 + IGW + NAT GW + ルートテーブル が生成される
    const vpc = new ec2.Vpc(this, 'Vpc', {
      ipAddresses: ec2.IpAddresses.cidr('10.20.0.0/16'),
      maxAzs: 2,
      natGateways: 1,                 // ★学習用にコスト削減（本番はAZごとに1台）
      subnetConfiguration: [
        { name: 'public',   subnetType: ec2.SubnetType.PUBLIC,               cidrMask: 24 },
        { name: 'private',  subnetType: ec2.SubnetType.PRIVATE_WITH_EGRESS,  cidrMask: 24 },
        { name: 'isolated', subnetType: ec2.SubnetType.PRIVATE_ISOLATED,     cidrMask: 24 },
      ],
    });

    // S3 Gateway エンドポイント（無料なので必ず作る）
    vpc.addGatewayEndpoint('S3Endpoint', {
      service: ec2.GatewayVpcEndpointAwsService.S3,
    });

    // ★L2 コンストラクトは安全なデフォルトが入る
    //   （ブロックパブリックアクセス、暗号化、SSL必須 が自動）
    const bucket = new s3.Bucket(this, 'DataBucket', {
      encryption: s3.BucketEncryption.S3_MANAGED,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
      versioned: true,
      lifecycleRules: [{ abortIncompleteMultipartUploadAfter: cdk.Duration.days(7) }],
      removalPolicy: cdk.RemovalPolicy.DESTROY,   // 学習用。本番は RETAIN
      autoDeleteObjects: true,                     // 学習用
    });

    const cluster = new ecs.Cluster(this, 'Cluster', {
      vpc,
      containerInsightsV2: ecs.ContainerInsights.ENABLED,
    });

    // ★L3 パターン: これ1つで ALB + TG + Listener + SG + タスク定義 + サービス + IAMロール
    const service = new ecsPatterns.ApplicationLoadBalancedFargateService(this, 'Service', {
      cluster,
      cpu: 256,
      memoryLimitMiB: 512,
      desiredCount: 2,
      taskImageOptions: {
        image: ecs.ContainerImage.fromRegistry('public.ecr.aws/nginx/nginx:alpine'),
        containerPort: 80,
        logDriver: ecs.LogDrivers.awsLogs({
          streamPrefix: 'app',
          logRetention: logs.RetentionDays.ONE_WEEK,   // ★保持期間を必ず指定
        }),
      },
      publicLoadBalancer: true,
      runtimePlatform: { cpuArchitecture: ecs.CpuArchitecture.ARM64 },  // Graviton
    });

    // ★タスクロールにS3読み取り権限を付与（1行でIAMポリシーが生成される）
    bucket.grantRead(service.taskDefinition.taskRole);

    // オートスケーリング
    const scaling = service.service.autoScaleTaskCount({ minCapacity: 2, maxCapacity: 6 });
    scaling.scaleOnCpuUtilization('CpuScaling', {
      targetUtilizationPercent: 50,
      scaleInCooldown: cdk.Duration.seconds(60),
      scaleOutCooldown: cdk.Duration.seconds(60),
    });

    new cdk.CfnOutput(this, 'AlbDns', {
      value: service.loadBalancer.loadBalancerDnsName,
    });
  }
}
```

**`bucket.grantRead(taskRole)` の1行に注目してください。** これがIAMポリシーを自動生成します。CloudFormationやBicepで手書きすると20行以上になるものが1行です。**CDKの最大の生産性向上ポイントです。**

### 実習3: 生成されるCloudFormationを確認する（重要）

```bash
cdk synth > synth.yaml
wc -l synth.yaml
```

**数千行のCloudFormationが生成されているはずです。** 中身を必ず一度は読んでください。CDKは魔法ではなく、CloudFormationのジェネレータです。

```bash
# 何が作られるかリソース一覧で確認
cdk synth --quiet && cat cdk.out/CdkStudyStack.template.json | \
  jq -r '.Resources | to_entries[] | "\(.value.Type)\t\(.key)"' | sort | uniq -c | sort -rn
```

### 実習4: 差分を確認してデプロイ

```bash
cdk diff        # ★Azureの What-If に相当
cdk deploy
```

`cdk diff` の出力で、IAMポリシーとセキュリティグループの変更が**特別に強調表示される**ことに注目してください。CDKは権限の変更に対して確認を求めます。

### 実習5: CloudFormation のチェンジセットを見る

CDKを使わずCloudFormationを直接使う場合の差分確認です。

```bash
aws cloudformation create-change-set \
  --stack-name study-vpc \
  --change-set-name my-change \
  --template-body file://vpc-3tier.yaml

aws cloudformation describe-change-set \
  --stack-name study-vpc --change-set-name my-change \
  --query 'Changes[].ResourceChange.{Action:Action,Type:ResourceType,Id:LogicalResourceId,Replacement:Replacement}' \
  --output table
```

**`Replacement: True` になっているリソースがあれば要注意です。** 更新ではなく作り直しが起きる = ダウンタイムやデータ損失の可能性があります。

```bash
# 適用
aws cloudformation execute-change-set --stack-name study-vpc --change-set-name my-change
```

### 実習6: GitHub Actions から OIDC でデプロイする

**ステップ1: IAM OIDC IDプロバイダとロールを作る**

`github-oidc.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: GitHub Actions 用の OIDC ロール（キーレス）

Parameters:
  GitHubOrg: { Type: String }
  GitHubRepo: { Type: String }

Resources:
  GitHubOidcProvider:
    Type: AWS::IAM::OIDCProvider
    Properties:
      Url: https://token.actions.githubusercontent.com
      ClientIdList: [sts.amazonaws.com]

  DeployRole:
    Type: AWS::IAM::Role
    Properties:
      RoleName: github-actions-deploy
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              Federated: !Ref GitHubOidcProvider
            Action: sts:AssumeRoleWithWebIdentity
            Condition:
              StringEquals:
                'token.actions.githubusercontent.com:aud': sts.amazonaws.com
              StringLike:
                # ★リポジトリとブランチを必ず限定する
                'token.actions.githubusercontent.com:sub': !Sub 'repo:${GitHubOrg}/${GitHubRepo}:ref:refs/heads/main'
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/PowerUserAccess   # 実務では最小権限に絞る

Outputs:
  RoleArn: { Value: !GetAtt DeployRole.Arn }
```

**ステップ2: ワークフロー**

`.github/workflows/deploy.yml`:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [main]

permissions:
  id-token: write      # ★OIDCトークンの取得に必須
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # ★アクセスキー不要
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy
          aws-region: ap-northeast-1

      - run: aws sts get-caller-identity      # 誰になっているか確認

      - uses: actions/setup-node@v4
        with: { node-version: '20' }

      - run: npm ci
      - run: npx cdk diff
      - run: npx cdk deploy --require-approval never
```

**GitHub Secrets にアクセスキーを1つも入れていない**ことを確認してください。Azureのワークロード ID フェデレーションと全く同じ体験です。

### 実習7: ドリフト検出

コンソールでVPCのタグを手動変更してから:

```bash
DRIFT_ID=$(aws cloudformation detect-stack-drift --stack-name study-vpc \
  --query StackDriftDetectionId --output text)

sleep 10

aws cloudformation describe-stack-resource-drifts --stack-name study-vpc \
  --stack-resource-drift-status-filters MODIFIED \
  --query 'StackResourceDrifts[].{Resource:LogicalResourceId,Status:StackResourceDriftStatus,Diff:PropertyDifferences}'
```

**手動変更が検出されることを確認してください。** これがAWSで「コンソール禁止」を推奨する理由です。

### 片付け

```bash
cdk destroy
```

---

## ⑥ リンク

**AWS公式**
- [AWS CloudFormation とは](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation テンプレートリファレンス](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/template-reference.html)
- [組み込み関数（!Ref, !GetAtt, !Sub 等）](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- [更新動作（置換・中断なし）](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html) — **本番運用で必読**
- [DeletionPolicy 属性](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html)
- [チェンジセット](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [StackSets](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html)
- [AWS CDK 開発者ガイド](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/home.html)
- [CDK API リファレンス](https://docs.aws.amazon.com/cdk/api/v2/)
- [CDK のベストプラクティス](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/best-practices.html)
- [AWS SAM](https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/what-is-sam.html)
- [GitHub Actions での OIDC](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)
- [AWS CodePipeline](https://docs.aws.amazon.com/ja_jp/codepipeline/latest/userguide/welcome.html)

**ツール / 学習リソース**
- [AWS CDK Workshop（日本語）](https://cdkworkshop.com/ja/) — **CDK学習の定番。まずこれ**
- [Construct Hub](https://constructs.dev/) — CDKコンストラクトの検索
- [cfn-lint](https://github.com/aws-cloudformation/cfn-lint) — テンプレートの静的解析
- [cfn_nag](https://github.com/stelligent/cfn_nag) / [checkov](https://www.checkov.io/) — セキュリティスキャン
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)
- [AWS Black Belt: AWS CloudFormation / AWS CDK](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)

---

## ⑦ 理解度チェック

1. Azureで「RGを指定してデプロイし、不要になったらRGごと削除」していました。AWSではどうしますか。手動作成したリソースはどうなりますか。

2. 新規スタックのデプロイに失敗し、`ROLLBACK_COMPLETE` になりました。テンプレートを修正して再デプロイしようとしたら失敗します。なぜですか。どうしますか。

3. Bicep と AWS CDK の違いを3点挙げてください。CDKの「L2コンストラクト」とは何ですか。

4. 本番RDSを含むスタックを更新したら、DBインスタンスが作り直されてデータが消えました。事前に何をすべきでしたか（3点）。

5. VPCスタックとアプリスタックを分けました。アプリスタックからVPC IDを参照する方法を2つ挙げ、それぞれの長所短所を述べてください。

6. GitHub Actions から AWS にデプロイします。Azure のワークロード ID フェデレーションに相当する仕組みは何ですか。設定時に最も注意すべき点は何ですか。

7. CDKでECS Fargateサービスを3行で書いたら、CloudFormationが3,000行生成されました。デプロイ前に何をすべきですか。

8. チームメンバーがコンソールでセキュリティグループのルールを追加しました。どうやって検知しますか。恒久的な対策は何ですか。

9. Azure で Terraform を運用しています。AWSでもIaCを導入します。何を選びますか。理由は何ですか。

<details>
<summary>解答の要点</summary>

1. **CloudFormation / CDK のスタック**をデプロイ単位・削除単位として使う。手動作成したリソースはスタックに属さないため、スタック削除では消えず、手動で削除する必要がある。だからAWSでは「全リソースをIaCで作る」規律が必須。
2. `ROLLBACK_COMPLETE` は**初回作成に失敗した状態**で、このスタックは更新 (`UPDATE`) できない。一度 `delete-stack` してから作り直す必要がある。開発中は `--disable-rollback` を使うと原因調査がしやすい。
3. ① Bicepは専用DSL、CDKは**汎用プログラミング言語**（TypeScript/Python等）② CDKは**L1/L2/L3の3層の抽象度**を持つ ③ CDKはクラス・テスト・npmパッケージとして再利用/配布できる。**L2コンストラクト**は、ベストプラクティスがデフォルトで組み込まれた高レベルAPI（例: `s3.Bucket` はブロックパブリックアクセスと暗号化が既定で入る）。
4. ① **チェンジセット**（または `cdk diff`）で `Replacement: True` を事前確認 ② `DeletionPolicy: Snapshot` と `UpdateReplacePolicy: Snapshot` を設定 ③ RDS側の `DeletionProtection: true` とスタックポリシーで当該リソースの Update:Replace を Deny。
5. ① **クロススタック参照** (`Export`/`ImportValue`)：簡単だが、エクスポート元スタックが削除・変更できなくなる強い依存を作る。② **SSM Parameter Store 経由**：疎結合でエクスポート元の変更が自由だが、依存関係が暗黙的になる。実務では②を推奨。
6. **IAM OIDC IDプロバイダ + AssumeRoleWithWebIdentity**。最も注意すべきは信頼ポリシーの **`sub` 条件を repo とブランチまで厳密に絞る**こと。`repo:myorg/*` のように広いと、Organization内の任意のリポジトリから本番にデプロイできてしまう。
7. **`cdk synth` で生成されるテンプレートを確認する**、および **`cdk diff`** で変更内容（特にIAMとSGの変更）を確認する。CDKは魔法ではなくCloudFormationのジェネレータなので、何が作られるかを把握する責任は残る。
8. **CloudFormation のドリフト検出** (`detect-stack-drift`) または AWS Config Rule `cloudformation-stack-drift-detection-check` で定期検出。恒久対策は、本番アカウントでコンソールからの書き込み権限をIAM/SCPで剥奪し、変更をIaCパイプライン経由のみに限定すること。
9. **Terraform**。理由は ① HCLの学習コストが既にゼロ ② Azure/AWS を同じツール・同じCI/CDで統一運用できる ③ 既存のモジュール設計・tfstate運用のノウハウがそのまま活かせる。重要なのはツール選定より「100%をIaCで管理する」こと。

</details>

---

前章: [第8章 可観測性と運用](../08-observability-ops/) / 次章: [第10章 アーキテクチャ設計](../10-architecture/)
