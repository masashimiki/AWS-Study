# 第3章 コンピュート

**所要時間: 約5時間**

Azure VM の知識はEC2にかなりそのまま転用できます。この章は差分が比較的小さいので、**AMI・ELB・ASG の3点に集中**してください。

## この章のゴール

- [ ] EC2インスタンスタイプの命名規則を読める
- [ ] AMIがリージョンスコープであることと、その運用上の意味を説明できる
- [ ] ALB / NLB / GWLB を使い分けられる
- [ ] Auto Scaling Group と VMSS の違いを説明できる
- [ ] AWSにApp Service相当のPaaSが無いことを踏まえた選択ができる

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| Virtual Machines | サイズ (`Standard_D4s_v5`) を選び、イメージを選び、VNet/サブネットを指定して作る |
| VM Scale Sets (VMSS) | 均一/柔軟オーケストレーションモード。自動スケールルールを設定 |
| 共有イメージギャラリー | イメージをリージョンにレプリケート |
| Load Balancer (L4) / Application Gateway (L7) | 明確に2つに分かれている |
| App Service | **強力なPaaS**。コードをpushすれば動く。スロット、自動スケール、認証統合 |
| Azure Batch | バッチジョブ |

Azureエンジニアがこの章で一番戸惑うのは、**「App Serviceに相当するものが無い」**ことです。

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Virtual Machines | **Amazon EC2** | [EC2 とは](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/concepts.html) |
| VMサイズ (`Standard_D4s_v5`) | インスタンスタイプ (`m6i.xlarge`) | [インスタンスタイプ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/instance-types.html) |
| VMイメージ / 共有イメージギャラリー | **AMI (Amazon Machine Image)** ⚠️ | [AMI](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/AMIs.html) |
| VM Scale Sets (VMSS) | **EC2 Auto Scaling Group (ASG)** | [EC2 Auto Scaling](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html) |
| VMSS のモデル定義 | **起動テンプレート (Launch Template)** | [起動テンプレート](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-launch-templates.html) |
| Load Balancer (L4) | **Network Load Balancer (NLB)** | [NLB](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/network/introduction.html) |
| Application Gateway (L7) | **Application Load Balancer (ALB)** | [ALB](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/application/introduction.html) |
| （NVA向けの構成） | **Gateway Load Balancer (GWLB)** | [GWLB](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/gateway/introduction.html) |
| 可用性セット | プレイスメントグループ (spread) | [プレイスメントグループ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/placement-groups.html) |
| スポットVM | **スポットインスタンス** | [スポットインスタンス](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/using-spot-instances.html) |
| Reserved VM Instances | Reserved Instances / **Savings Plans** | [Savings Plans](https://docs.aws.amazon.com/ja_jp/savingsplans/latest/userguide/what-is-savings-plans.html) |
| Dedicated Host | EC2 Dedicated Host | [Dedicated Host](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/dedicated-hosts-overview.html) |
| カスタムデータ / cloud-init | **ユーザーデータ** | [ユーザーデータ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/user-data.html) |
| マネージドID | **インスタンスプロファイル**（IAMロール） | [インスタンスプロファイル](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html) |
| **App Service** | Elastic Beanstalk / **App Runner** ⚠️ | [App Runner](https://docs.aws.amazon.com/ja_jp/apprunner/latest/dg/what-is-apprunner.html) |
| Azure Batch | **AWS Batch** | [AWS Batch](https://docs.aws.amazon.com/ja_jp/batch/latest/userguide/what-is-batch.html) |
| Azure Compute Gallery | EC2 Image Builder | [Image Builder](https://docs.aws.amazon.com/ja_jp/imagebuilder/latest/userguide/what-is-image-builder.html) |

Microsoft公式の逆引き: [Azure と AWS のコンピューティングサービスの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/compute)

---

## ③ 決定的な違い

### 違い1: インスタンスタイプの命名規則

Azureの `Standard_D4s_v5` に対し、AWSは `m6i.xlarge` のような形式です。読み方を覚えると選定が格段に速くなります。

```
m 6 i . xlarge
│ │ │    └─ サイズ（large, xlarge, 2xlarge, ...）
│ │ └───── 追加機能（i=Intel, a=AMD, g=Graviton(ARM), d=NVMe, n=高帯域）
│ └─────── 世代（数字が大きいほど新しい・安い・速い）
└───────── ファミリー
```

主なファミリー:

| ファミリー | 用途 | Azure相当 |
|---|---|---|
| `t` (t3, t4g) | **バースト可能**。開発・小規模 | B シリーズ |
| `m` (m6i, m7g) | 汎用（CPU:メモリ = 1:4） | D シリーズ |
| `c` (c6i, c7g) | コンピュート最適化（1:2） | F シリーズ |
| `r` (r6i, r7g) | メモリ最適化（1:8） | E シリーズ |
| `x`, `z` | 超大容量メモリ | M シリーズ |
| `i`, `d` | ストレージ最適化（ローカルNVMe） | L シリーズ |
| `p`, `g`, `inf`, `trn` | GPU / ML アクセラレータ | N シリーズ |

**`g` サフィックス = AWS Graviton（ARM64）は要注目です。** Azureにも Cobalt（ARM）が登場していますが、AWSのGravitonは提供範囲が広く、**同等性能で約20%安い**ため、実務では第一候補になります。ただしx86バイナリは動かないので、コンテナイメージのマルチアーキ対応が前提です。

**`t` ファミリーのCPUクレジットは要注意です。** Azure Bシリーズと同じくクレジットを消費して動き、枯渇すると性能が落ちます。`unlimited` モードだと超過分が追加課金されます。本番のCPU負荷が高いワークロードには使わないでください。

→ [バースト可能パフォーマンスインスタンス](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/burstable-performance-instances.html)

### 違い2: AMI はリージョンスコープ ★運用に効く

| | Azure イメージ | AWS AMI |
|---|---|---|
| スコープ | RG内。共有イメージギャラリーでリージョンにレプリケート | **リージョン単位** |
| リージョン間コピー | ギャラリーのレプリケーション設定 | **`aws ec2 copy-image` で明示的にコピー**（IDが変わる） |
| アカウント間共有 | ギャラリーをRBACで共有 | **AMIの起動許可をアカウントIDに付与** |
| ID | リソースID | `ami-0123456789abcdef0`（リージョンごとに異なる） |

**同じAMIでもリージョンが違えばIDが違います。** IaCでAMI IDをハードコードすると、リージョンを変えた瞬間に壊れます。

**正しいやり方: SSM パブリックパラメータから最新AMIを引く**

```bash
# 最新の Amazon Linux 2023 の AMI ID を取得
aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --query 'Parameter.Value' --output text
```

CloudFormationでは:

```yaml
Parameters:
  LatestAmiId:
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    Default: '/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64'

Resources:
  Instance:
    Type: AWS::EC2::Instance
    Properties:
      ImageId: !Ref LatestAmiId     # ★リージョンを問わず正しいAMIになる
```

Azureの `latest` イメージバージョン指定に相当する仕組みです。**AMI IDのハードコードは避けてください。**

→ [パブリックパラメータで最新AMIを取得](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/parameter-store-public-parameters-ami.html)

ゴールデンイメージを自分で作る場合は [EC2 Image Builder](https://docs.aws.amazon.com/ja_jp/imagebuilder/latest/userguide/what-is-image-builder.html)（Azure Compute Gallery + Packer的なもの）を使います。

### 違い3: ロードバランサーが3種類 + 位置づけが違う

| | ALB | NLB | GWLB |
|---|---|---|---|
| レイヤー | L7 (HTTP/HTTPS/gRPC) | L4 (TCP/UDP/TLS) | L3 (GENEVE) |
| Azure相当 | Application Gateway | Load Balancer | （Azure Firewall / NVA構成） |
| ルーティング | パス / ホスト / ヘッダー / クエリ / 送信元IP | ポートのみ | 全トラフィックをアプライアンスへ |
| 送信元IP保持 | ❌（`X-Forwarded-For` で伝える） | ✅ 保持できる | ✅ |
| 静的IP | ❌（DNS名で扱う）⚠️ | ✅ AZごとに固定IP/EIP可 | — |
| WAF連携 | ✅ | ❌ | ❌ |
| Lambda をターゲット | ✅ | ❌ | ❌ |
| 認証統合 (OIDC/Cognito) | ✅ | ❌ | ❌ |

**ALBには静的IPがありません。** これはAzure Application Gateway（フロントエンドIPを持つ）と大きく違い、「ファイアウォールにIPをホワイトリスト登録したい」という要件で必ず問題になります。

解決策:
- 静的IPが必要 → **NLB**を使う（またはNLB → ALB の2段構成）
- 外部からのIP固定 → **AWS Global Accelerator**（Anycast の静的IP 2つを提供）

→ [Elastic Load Balancing の種類](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)

**ALBのターゲットグループ**という概念も重要です。Azure Application Gateway の「バックエンドプール + HTTPセットアップ + ルール」を、AWSは「ターゲットグループ + リスナールール」に整理しています。

```
ALB
├── リスナー :443
│    ├── ルール: パスが /api/* → ターゲットグループ tg-api
│    ├── ルール: ホストが admin.example.com → ターゲットグループ tg-admin
│    └── デフォルト → ターゲットグループ tg-web
└── ターゲットグループ（ヘルスチェック設定はここ）
```

### 違い4: Auto Scaling Group と VMSS の違い

| | Azure VMSS | AWS ASG |
|---|---|---|
| モデル定義 | VMSSリソース自体に含まれる | **起動テンプレート**（別リソース）⚠️ |
| インスタンスの配置 | ゾーン指定 | **サブネットのリストを渡す**（= AZが決まる） |
| ヘルスチェック | Application Health Extension | **EC2 / ELB ヘルスチェック**を選択 |
| スケーリング | 自動スケールルール | **スケーリングポリシー**（ターゲット追跡/ステップ/簡易） |
| ローリング更新 | アップグレードポリシー | **インスタンスリフレッシュ** |
| 混在インスタンスタイプ | 可（柔軟オーケストレーション） | **可（複数タイプ + スポット/オンデマンド混在）** ✅ 強力 |

**AWS ASGの「複数インスタンスタイプ + スポット混在」は非常に強力です。**

```yaml
MixedInstancesPolicy:
  InstancesDistribution:
    OnDemandBaseCapacity: 2              # 最低2台はオンデマンドで確保
    OnDemandPercentageAboveBaseCapacity: 25   # それ以上は25%オンデマンド / 75%スポット
    SpotAllocationStrategy: price-capacity-optimized
  LaunchTemplate:
    Overrides:
      - InstanceType: m6i.large
      - InstanceType: m6a.large
      - InstanceType: m5.large           # 複数タイプを候補にして中断リスクを分散
```

スポットの中断リスクを複数インスタンスタイプに分散させつつ、ベースはオンデマンドで確保する、というのが実務の定石です。**コスト削減効果が非常に大きい**ので必ず押さえてください。

→ [複数のインスタンスタイプと購入オプションを持つASG](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html)

**推奨するスケーリングポリシー: ターゲット追跡 (Target Tracking)**

Azureの「メトリックベースの自動スケール」に相当しますが、AWSのターゲット追跡は「平均CPU使用率を50%に保つ」と書くだけで、スケールアウト/インのしきい値を自動計算してくれます。まずこれを使ってください。

```yaml
TargetTrackingConfiguration:
  PredefinedMetricSpecification:
    PredefinedMetricType: ASGAverageCPUUtilization
  TargetValue: 50.0
```

→ [ターゲット追跡スケーリングポリシー](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/as-scaling-target-tracking.html)

### 違い5: App Service に相当するものが無い ★方針判断が必要

これは**AWSの明確な弱点**として認識してください。

| 選択肢 | 評価 | Azure App Service との比較 |
|---|---|---|
| **Elastic Beanstalk** | AWS版PaaS。歴史が古く、内部でEC2+ASG+ALBを作る | 機能は近いが、新規採用は減少傾向。カスタマイズ性は高いが抽象化が漏れやすい |
| **App Runner** | コンテナ/ソースからデプロイするフルマネージド | シンプルで良いが、**VPC統合や機能が限定的**。App Serviceほど成熟していない |
| **ECS on Fargate** | ⭐ **実務の第一候補** | 少し手間が増えるが、制御性が高く情報も多い |
| **Lambda + API Gateway** | サーバーレス | ワークロードによる |

**Azureから移行する際の推奨:**

- App Service で単純なWebアプリを動かしていた → **ECS on Fargate + ALB**（第4章）
- とにかく手軽に動かしたい / PoC → **App Runner**
- 既存のEC2ベースの資産がある → Elastic Beanstalk か 素のEC2 + ASG + ALB

「App Serviceのデプロイスロット（Blue/Green）」に相当するものは、ECSなら **CodeDeploy の Blue/Green デプロイ** で実現します。

### 違い6: EC2の停止と課金

| 状態 | Azure VM | AWS EC2 |
|---|---|---|
| 停止（OS内から） | 「停止済み」= **課金され続ける** | 「stopped」= **インスタンス料金は停止**（EBSは課金継続） |
| 割り当て解除 | 「停止済み（割り当て解除）」= 課金停止 | — |
| 停止時のIP | 動的パブリックIPは解放される | **パブリックIPは解放される**（EIPを付けていれば維持） |
| 停止時のローカルディスク | 一時ディスクの内容は消える | **インスタンスストア（NVMe）の内容は消える** |

AWSでは「stop」すればインスタンス時間課金は止まります。Azureの「停止済み」と「割り当て解除」の区別に相当する紛らわしさはありません（ただしEBSボリュームとEIPは課金継続します）。

> **EIPの課金に注意**: 2024年2月以降、**未使用のEIPだけでなく、アタッチ済みのパブリックIPv4アドレスもすべて時間課金**されるようになりました。パブリックIPを不用意に付けないでください。
> → [パブリックIPv4アドレスの料金](https://aws.amazon.com/jp/vpc/pricing/)

---

## ④ 実務での設計判断

### 判断1: EC2を選ぶべきか

Azureで VM を使っていたワークロードも、AWSに来るタイミングで見直す価値があります。

```
Webアプリ / API
  ├ コンテナ化済み       → ECS on Fargate（第4章）★推奨
  ├ コンテナ化できる     → コンテナ化して ECS on Fargate
  ├ 特殊なOS設定が必要   → EC2 + ASG + ALB
  └ イベント駆動・低頻度 → Lambda（第4章）

バッチ処理
  ├ 定型・短時間 → Lambda（15分制限に注意）
  ├ 大規模並列   → AWS Batch
  └ 長時間       → ECS タスク（スケジュール実行）

パッケージソフト / レガシー
  └ EC2（Fargateでは動かないことが多い）
```

**「とりあえずEC2」を避けるのがAWSの現代的な設計です。** EC2を選んだ場合、OSパッチ・AMI更新・スケーリング設定の運用責任が全部自分に来ます。

### 判断2: インスタンスタイプの選定手順

1. **Graviton (`g` サフィックス) が使えるか確認** → 使えるなら約20%安い
2. CPU:メモリ比でファミリーを決める（`m` 汎用 / `c` CPU寄り / `r` メモリ寄り）
3. **最新世代を選ぶ**（`m6i` より `m7i`。新しい方が性能単価が良い）
4. サイズは小さめから始め、CloudWatch メトリクスで調整
5. **AWS Compute Optimizer** で推奨を確認 → [Compute Optimizer](https://docs.aws.amazon.com/ja_jp/compute-optimizer/latest/ug/what-is-compute-optimizer.html)

### 判断3: 購入オプション

| オプション | 割引 | 適用場面 |
|---|---|---|
| オンデマンド | 0% | 検証、予測できない負荷 |
| **Savings Plans (Compute)** | 最大66% | ⭐ **ベースライン負荷。インスタンスタイプもリージョンも変更可能** |
| Savings Plans (EC2 Instance) | 最大72% | ファミリーとリージョンを固定できる場合 |
| Reserved Instances | 最大72% | 現在は Savings Plans が推奨 |
| **スポット** | 最大90% | ⭐ **ステートレスなワーカー、バッチ、ASGでの混在** |

**Azureの Reserved VM Instances より Savings Plans の方が柔軟です。** インスタンスタイプを固定せず「1時間あたり$10分をコミット」という形なので、EC2からFargateへ移行しても割引が効きます（Compute Savings Plansの場合、Lambda/Fargateにも適用される）。

詳細は [第11章 コスト管理](../11-cost/) で扱います。

### 判断4: ALB か NLB か

```
HTTP/HTTPS で、パスやホストでルーティングしたい → ALB
WAF を付けたい                                  → ALB
OIDC/Cognito 認証をLBで済ませたい               → ALB
------------------------------------------------
静的IPが必要（FWホワイトリスト等）              → NLB
TCP/UDP（HTTP以外）                             → NLB
極めて低レイテンシ・超高スループット             → NLB
クライアントの送信元IPをそのまま渡したい         → NLB
------------------------------------------------
両方欲しい                                       → NLB → ALB の2段構成
                                                   または Global Accelerator + ALB
```

---

## ⑤ ハンズオン

### 実習1: EC2 + ASG + ALB を CloudFormation で構築

第2章で作ったVPCを前提にします（`study-vpc` スタックがある状態）。

`compute.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: ALB + ASG の最小構成

Parameters:
  LatestAmiId:
    Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'
    Default: '/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64'
  VpcId:
    Type: AWS::EC2::VPC::Id
  PublicSubnets:
    Type: List<AWS::EC2::Subnet::Id>
  PrivateSubnets:
    Type: List<AWS::EC2::Subnet::Id>

Resources:
  # ---------- セキュリティグループ ----------
  AlbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ALB
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0 }

  AppSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: App instances
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          SourceSecurityGroupId: !Ref AlbSg      # ★SG参照

  # ---------- IAMロール（★Azureのマネージド ID 相当） ----------
  InstanceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: ec2.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        # Session Manager でのシェル接続を可能にする（SSHキー不要）
        - arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

  InstanceProfile:
    Type: AWS::IAM::InstanceProfile
    Properties:
      Roles: [!Ref InstanceRole]

  # ---------- 起動テンプレート（★VMSSのモデル定義に相当） ----------
  LaunchTemplate:
    Type: AWS::EC2::LaunchTemplate
    Properties:
      LaunchTemplateName: study-app-lt
      LaunchTemplateData:
        ImageId: !Ref LatestAmiId
        InstanceType: t3.micro
        IamInstanceProfile: { Arn: !GetAtt InstanceProfile.Arn }
        SecurityGroupIds: [!Ref AppSg]
        MetadataOptions:
          HttpTokens: required           # ★IMDSv2 必須化（セキュリティ上の必須設定）
        UserData:
          Fn::Base64: |
            #!/bin/bash
            dnf install -y nginx
            TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
              -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
            AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
              http://169.254.169.254/latest/meta-data/placement/availability-zone)
            echo "<h1>Hello from $AZ</h1>" > /usr/share/nginx/html/index.html
            systemctl enable --now nginx
        TagSpecifications:
          - ResourceType: instance
            Tags: [{ Key: Name, Value: study-app }]

  # ---------- ALB ----------
  Alb:
    Type: AWS::ElasticLoadBalancingV2::LoadBalancer
    Properties:
      Type: application
      Scheme: internet-facing
      Subnets: !Ref PublicSubnets
      SecurityGroups: [!Ref AlbSg]

  TargetGroup:
    Type: AWS::ElasticLoadBalancingV2::TargetGroup
    Properties:
      VpcId: !Ref VpcId
      Port: 80
      Protocol: HTTP
      TargetType: instance
      HealthCheckPath: /
      HealthCheckIntervalSeconds: 15
      HealthyThresholdCount: 2
      UnhealthyThresholdCount: 2

  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref Alb
      Port: 80
      Protocol: HTTP
      DefaultActions:
        - Type: forward
          TargetGroupArn: !Ref TargetGroup

  # ---------- Auto Scaling Group（★VMSS 相当） ----------
  Asg:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      VPCZoneIdentifier: !Ref PrivateSubnets    # ★サブネットを渡すとAZが決まる
      MinSize: 2
      MaxSize: 6
      DesiredCapacity: 2
      TargetGroupARNs: [!Ref TargetGroup]
      HealthCheckType: ELB                      # ★ELBのヘルスチェック結果で入替
      HealthCheckGracePeriod: 120
      MixedInstancesPolicy:
        InstancesDistribution:
          OnDemandBaseCapacity: 1
          OnDemandPercentageAboveBaseCapacity: 50
          SpotAllocationStrategy: price-capacity-optimized
        LaunchTemplate:
          LaunchTemplateSpecification:
            LaunchTemplateId: !Ref LaunchTemplate
            Version: !GetAtt LaunchTemplate.LatestVersionNumber
          Overrides:                            # ★複数タイプで中断リスクを分散
            - InstanceType: t3.micro
            - InstanceType: t3a.micro
            - InstanceType: t2.micro
      Tags:
        - { Key: Name, Value: study-app, PropagateAtLaunch: true }

  # ---------- スケーリングポリシー（★ターゲット追跡） ----------
  ScalingPolicy:
    Type: AWS::AutoScaling::ScalingPolicy
    Properties:
      AutoScalingGroupName: !Ref Asg
      PolicyType: TargetTrackingScaling
      TargetTrackingConfiguration:
        PredefinedMetricSpecification:
          PredefinedMetricType: ASGAverageCPUUtilization
        TargetValue: 50.0

Outputs:
  AlbDnsName:
    Value: !GetAtt Alb.DNSName
```

デプロイ:

```bash
VPC_ID=$(aws cloudformation describe-stacks --stack-name study-vpc \
  --query 'Stacks[0].Outputs[?OutputKey==`VpcId`].OutputValue' --output text)

aws cloudformation deploy --stack-name study-compute \
  --template-file compute.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    VpcId=$VPC_ID \
    PublicSubnets=subnet-xxx\\,subnet-yyy \
    PrivateSubnets=subnet-aaa\\,subnet-bbb
```

アクセス:

```bash
ALB_DNS=$(aws cloudformation describe-stacks --stack-name study-compute \
  --query 'Stacks[0].Outputs[?OutputKey==`AlbDnsName`].OutputValue' --output text)
curl http://$ALB_DNS
```

**何度かアクセスして、表示されるAZが変わることを確認してください。** ロードバランシングが効いています。

### 実習2: Session Manager でシェル接続する（SSH不要）

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=study-app" "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ssm start-session --target $INSTANCE_ID
```

**Privateサブネットにあるインスタンスに、踏み台なし・SSHキーなし・22番ポート開放なしで接続できます。** Azure Bastionより手軽で安価です。

※ Privateサブネットで動かすには、NAT Gateway 経由か、`ssm`/`ssmmessages`/`ec2messages` のVPCエンドポイントが必要です。

→ [Session Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html)

### 実習3: インスタンスリフレッシュ（ローリング更新）

起動テンプレートを更新した後:

```bash
aws autoscaling start-instance-refresh \
  --auto-scaling-group-name <asg-name> \
  --preferences '{"MinHealthyPercentage":90,"InstanceWarmup":120}'

aws autoscaling describe-instance-refreshes --auto-scaling-group-name <asg-name>
```

Azure VMSS のローリングアップグレードに相当します。

### 実習4: スポット中断を体験する

```bash
# ASG内のスポットインスタンスを確認
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=study-app" \
  --query 'Reservations[].Instances[].{Id:InstanceId,Lifecycle:InstanceLifecycle,Type:InstanceType}' \
  --output table
```

`InstanceLifecycle` が `spot` のものと `null`（オンデマンド）が混在していることを確認してください。

### 片付け

```bash
aws cloudformation delete-stack --stack-name study-compute
aws cloudformation wait stack-delete-complete --stack-name study-compute
```

---

## ⑥ リンク

**AWS公式**
- [Amazon EC2 とは](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/concepts.html)
- [インスタンスタイプ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/instance-types.html)
- [Amazon Machine Image (AMI)](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/AMIs.html)
- [パブリックパラメータで最新AMIを取得](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/parameter-store-public-parameters-ami.html)
- [Amazon EC2 Auto Scaling とは](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [複数インスタンスタイプ + スポット混在ASG](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html)
- [Elastic Load Balancing とは](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancer](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancer](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/network/introduction.html)
- [AWS Graviton](https://aws.amazon.com/jp/ec2/graviton/)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/ja_jp/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [EC2 Image Builder](https://docs.aws.amazon.com/ja_jp/imagebuilder/latest/userguide/what-is-image-builder.html)

**学習リソース**
- [AWS Black Belt: Amazon EC2](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [Amazon EC2 インスタンスタイプ一覧（価格つき）](https://aws.amazon.com/jp/ec2/instance-types/)
- [ec2instances.info](https://instances.vantage.sh/) — 非公式だが、インスタンスタイプの横断比較に最も便利

**Microsoft公式（逆引き）**
- [Azure と AWS のコンピューティングサービスの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/compute)

---

## ⑦ 理解度チェック

1. `c7g.2xlarge` はどんなインスタンスですか。各要素の意味を説明してください。Azureで近いのは何ですか。

2. CloudFormationテンプレートに `ImageId: ami-0abc123...` と書きました。このテンプレートを大阪リージョンでデプロイするとどうなりますか。正しい書き方は何ですか。

3. Azure Application Gateway で固定のフロントエンドIPを取り、パートナーのファイアウォールに登録していました。AWSのALBで同じことをするには何が必要ですか。

4. ASGの `HealthCheckType` を `EC2` にした場合と `ELB` にした場合で、どう挙動が変わりますか。Webアプリではどちらを選びますか。

5. EC2の運用コストを下げたい。ベースライン負荷が常時20台分、ピーク時に+30台のワークロードがあります。購入オプションをどう組み合わせますか。

6. AWSに Azure App Service に相当するサービスはありますか。App Serviceで動かしていたNode.jsアプリをAWSに移すとき、何を推奨しますか。

7. EC2を `stop` しました。何の課金が止まり、何が課金され続けますか。パブリックIPはどうなりますか。

8. Privateサブネットにあるインスタンスに管理者がシェル接続する必要があります。踏み台サーバーを立てる案が出ました。何を提案しますか。

<details>
<summary>解答の要点</summary>

1. `c` = コンピュート最適化（CPU:メモリ = 1:2）、`7` = 第7世代、`g` = **Graviton (ARM64)**、`2xlarge` = 8 vCPU / 16 GiB。Azureで近いのは F シリーズ（ARMなら Cobalt ベースのDpsシリーズ）。
2. AMI IDはリージョンごとに異なるため、**存在しないAMI IDとしてエラーになる**。SSMパブリックパラメータを使い、`Type: 'AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>'` で動的に解決する。
3. **ALBには静的IPが無い**。① NLBを使う（AZごとにEIPを割り当て可能）② NLB → ALB の2段構成 ③ AWS Global Accelerator（Anycastの静的IP 2つ）を前段に置く。
4. `EC2` はインスタンスのステータスチェックのみ（OSは生きているがアプリが死んでいる状態を検知できない）。`ELB` はターゲットグループのヘルスチェック結果で異常判定し入れ替える。Webアプリでは **`ELB`** を選ぶ。
5. ベースライン20台分を **Compute Savings Plans** で1〜3年コミット（最大66%オフ）。ピーク時の+30台は **スポットインスタンス**をASGの混在ポリシーで使い、`OnDemandBaseCapacity` でオンデマンドの最低保証を設定。
6. **同等のものは無い**。Elastic Beanstalk（古い）と App Runner（機能限定）が近いが成熟度が違う。推奨は **ECS on Fargate + ALB**。手軽さ優先なら App Runner。
7. インスタンス時間課金が止まる。**EBSボリューム**とEIP（およびアタッチされたパブリックIPv4）は課金継続。動的パブリックIPは**解放され、次回起動時に別のIPになる**。インスタンスストア（NVMe）の内容は失われる。
8. **Systems Manager Session Manager** を使う。インスタンスプロファイルに `AmazonSSMManagedInstanceCore` を付ければ、SSHキー・22番ポート・踏み台・インバウンドルール全て不要で接続できる。Privateサブネットなら `ssm`/`ssmmessages`/`ec2messages` のVPCエンドポイントを作る。

</details>

---

前章: [第2章 ネットワーク](../02-network/) / 次章: [第4章 コンテナとサーバーレス](../04-container-serverless/)
