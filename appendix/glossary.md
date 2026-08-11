# 付録B: 用語対訳表

**Azure用語からAWS用語を引く**ための辞書です。サービス名レベルの対応は [Azure⇔AWS サービス対応表](../00-orientation/azure-aws-service-map.md) を見てください。ここでは**概念・用語レベル**を扱います。

Ctrl+F で検索してください。

---

## ID・認証・認可

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| テナント | （相当物なし） | AWSにはEntra IDのような全社ID基盤の階層が無い |
| Entra ID ユーザー | IAM Identity Center ユーザー / IAMユーザー | 後者は非推奨 |
| Entra ID グループ | IAM Identity Center グループ / IAMグループ | |
| **サービスプリンシパル** | **IAMロール**（+ AssumeRole） | AWSではキーレスが原則 |
| **マネージドID（システム割り当て）** | **IAMロール + インスタンスプロファイル / 実行ロール** | 考え方は同じ |
| マネージドID（ユーザー割り当て） | 複数リソースで共有するIAMロール | |
| **ロール定義**（Contributor等） | **IAMポリシー**（AWS管理ポリシー / カスタマー管理ポリシー） | ⚠️「IAMロール」ではない |
| ロール割り当て | ポリシーのアタッチ | |
| **スコープ**（MG/Sub/RG/リソース） | **ポリシーの `Resource` に書くARN** | AWSは階層継承が無い |
| 拒否割り当て (Deny assignment) | `Effect: Deny` のポリシー | AWSでは日常的に使う |
| 条件付きアクセス | ポリシーの `Condition` 句 / SCP | |
| PIM（特権ID管理） | （相当物なし） | 自作 or 3rd party |
| アプリ登録 | IAM OIDC / SAML IDプロバイダ | |
| **ワークロードID フェデレーション** | **IAM OIDC フェデレーション** (`AssumeRoleWithWebIdentity`) | GitHub Actions等 |
| アクセストークン | 一時的セキュリティ認証情報（AccessKeyId + SecretAccessKey + SessionToken） | |
| Azure RBAC の「アクセスの確認」 | IAM ポリシーシミュレータ / `simulate-principal-policy` | |
| （相当概念なし） | **信頼ポリシー (Trust Policy)** | 「誰がこのロールをAssumeできるか」 |
| （相当概念なし） | **リソースベースポリシー** | S3バケットポリシー、KMSキーポリシー等 |
| （相当概念なし） | **アクセス許可の境界 (Permissions Boundary)** | 権限委譲時の上限 |
| （相当概念なし） | **SCP (Service Control Policy)** | OU/アカウントの権限の天井 |

---

## 管理・階層

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| 管理グループ | **OU (組織単位)** | Organizations 配下 |
| **サブスクリプション** | **AWSアカウント** | AWSの方が分離が強い |
| **リソースグループ** | **（存在しない）** ≒ タグ + CloudFormationスタック | ⚠️最重要 |
| リソースID (`/subscriptions/.../`) | **ARN** (`arn:aws:...`) | |
| リソースプロバイダー | 各サービスのAPI名前空間 (`ec2:`, `s3:` 等) | |
| リソースロック | スタックポリシー / `DeletionPolicy: Retain` / 削除保護 | 複数手段の組み合わせ |
| タグ | タグ | ほぼ同じ。ただしAWSはコスト配分タグの有効化が別途必要 |
| Azure Resource Manager (ARM) | （統一コントロールプレーンは無い） | サービスごとにAPI |
| **What-If** | **チェンジセット** / `cdk diff` / `terraform plan` | |
| デプロイ | **スタック** | |
| Azure Portal | AWS Management Console | |
| Cloud Shell | AWS CloudShell | |
| `az login` | `aws sso login` / `aws configure` | |
| `az account show` | `aws sts get-caller-identity` | ⚠️返る内容が違う（AWSは「今の自分」） |
| `az account list-locations` | `aws ec2 describe-regions` | |
| サブスクリプションの切り替え | **プロファイルの切り替え** (`--profile`) / AssumeRole | |

---

## ネットワーク

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| VNet | VPC | |
| **サブネット（全AZにまたがる）** | **サブネット（単一AZ）** | ⚠️最重要 |
| NSG（ネットワークセキュリティグループ） | セキュリティグループ (SG) | ⚠️AWSは拒否ルールが書けない |
| アプリケーションセキュリティグループ (ASG) | SGのID参照（`SourceSecurityGroupId`） | AWSの方が普及している |
| サービスタグ | **マネージドプレフィックスリスト** | `com.amazonaws.<region>.s3` 等 |
| （サブネット適用のNSGに近い） | **ネットワークACL (NACL)** | ⚠️ステートレス |
| UDR（ユーザー定義ルート） | ルートテーブルのルート | AWSは全部自分で書く |
| システムルート | `local` ルート（自動生成されるのはこれだけ） | |
| ネクストホップ: VirtualAppliance | ターゲット: ENI / Gateway Load Balancer Endpoint | |
| （インターネット送信は既定で可） | **Internet Gateway (IGW)** | ⚠️明示的に作る |
| NAT Gateway | NAT Gateway | ⚠️AZごとに必要・高価 |
| パブリックIP | Elastic IP (EIP) / 自動割り当てパブリックIP | ⚠️2024年以降すべて課金 |
| **プライベートエンドポイント** | **VPCエンドポイント (Interface型) / PrivateLink** | 有料 |
| **サービスエンドポイント** | **VPCエンドポイント (Gateway型)** | S3/DynamoDBのみ、無料 |
| VNetピアリング | VPCピアリング | どちらも推移的ルーティング不可 |
| Virtual WAN / ハブ&スポーク | **Transit Gateway** | |
| ExpressRoute | Direct Connect | |
| VPN Gateway | Site-to-Site VPN | |
| 168.63.129.16（Azure提供DNS） | **VPC CIDR の `.2`**（例: `10.0.0.2`） | AmazonProvidedDNS |
| Private DNS Zone | Route 53 Private Hosted Zone | |
| DNS Private Resolver | Route 53 Resolver エンドポイント | |
| NSGフローログ | VPCフローログ | |
| Network Watcher 接続トラブルシューティング | **VPC Reachability Analyzer** | |
| Traffic Manager | Route 53 ルーティングポリシー | |
| フロントエンドIP（App Gateway） | （ALBには無い）→ NLB / Global Accelerator | ⚠️ALBは静的IPを持たない |
| バックエンドプール | **ターゲットグループ** | |
| リスナー / ルール | リスナー / リスナールール | |

---

## コンピュート

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| VMサイズ (`Standard_D4s_v5`) | インスタンスタイプ (`m6i.xlarge`) | |
| Bシリーズ（バースト） | `t` ファミリー（t3, t4g） | CPUクレジット制 |
| Dシリーズ（汎用） | `m` ファミリー | |
| Fシリーズ（CPU最適化） | `c` ファミリー | |
| Eシリーズ（メモリ最適化） | `r` ファミリー | |
| Cobalt（ARM） | **Graviton**（`g` サフィックス） | 約20%安い |
| VMイメージ | **AMI** | ⚠️リージョンスコープ |
| 共有イメージギャラリー | EC2 Image Builder + AMI共有 | |
| VMSS（仮想マシンスケールセット） | **Auto Scaling Group (ASG)** | |
| VMSSのモデル定義 | **起動テンプレート** | 別リソース |
| 自動スケールルール | スケーリングポリシー | ターゲット追跡が推奨 |
| ローリングアップグレード | **インスタンスリフレッシュ** | |
| カスタムデータ / cloud-init | **ユーザーデータ** | |
| 可用性セット | プレイスメントグループ (spread) | |
| 停止済み（割り当て解除） | `stopped` | AWSは stop で課金停止 |
| 一時ディスク | **インスタンスストア (NVMe)** | 停止で内容消失 |
| スポットVM | スポットインスタンス | |
| Reserved VM Instances | Reserved Instances / **Savings Plans** | SPの方が柔軟 |
| Azure Hybrid Benefit | BYOL / License Included | ⚠️AWSは制約が多い |

---

## コンテナ・サーバーレス

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| AKS | EKS | ⚠️コントロールプレーン有料 |
| （相当物なし） | **ECS** | AWS独自のオーケストレータ |
| Container Apps | ECS on Fargate | |
| Container Instances (ACI) | ECS タスクの単発実行 (`RunTask`) | |
| ACR | ECR | |
| Pod | **タスク (Task)** | ECSの場合 |
| Deployment | **サービス (Service)** | ECSの場合 |
| Podマニフェスト | **タスク定義 (Task Definition)** | |
| `kubectl exec` | `aws ecs execute-command`（ECS Exec） | |
| ワークロードID (AKS) | **IRSA** / **EKS Pod Identity** | |
| Azure Functions | Lambda | ⚠️実行モデルが違う |
| Consumption プラン | オンデマンド | |
| Premium プラン（事前ウォーム） | **プロビジョニング済み同時実行** | |
| 入力/出力バインディング | **イベントソースマッピング** | バインディングという概念は無い |
| Durable Functions | **Step Functions** | 別サービス |
| オーケストレータ関数 | 状態機械 (State Machine) | ASLで定義 |
| （相当概念なし） | **同時実行数 (Concurrency)** | Lambdaのスケール単位 |
| （相当概念なし） | **タスク実行ロール** vs **タスクロール** | ⚠️混同しやすい |

---

## ストレージ

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| **ストレージアカウント** | **（存在しない）** | ⚠️S3はバケットが直接の単位 |
| Blobコンテナー | S3バケット | ⚠️名前はグローバル一意 |
| Blob | S3オブジェクト | |
| アクセス層 (Hot/Cool/Cold/Archive) | **ストレージクラス** | AWSの方が種類が多い |
| LRS / ZRS / GRS | （選択肢が無い）/ CRR（クロスリージョンレプリケーション） | S3 Standardは自動でAZ横断 |
| **SASトークン** | **事前署名URL (Presigned URL)** | ⚠️最大7日 |
| ストアドアクセスポリシー | （相当物なし） | 個別失効はできない |
| 不変ストレージ (WORM) | **S3 Object Lock** | |
| ライフサイクル管理ポリシー | S3ライフサイクルルール | |
| ソフト削除 | バージョニング + 削除マーカー | |
| マネージドディスク | **EBS** | ⚠️単一AZ固定 |
| Premium SSD v2 | **gp3** | 容量とIOPSを独立設定 |
| ゾーン冗長ディスク (ZRS) | **（相当物なし）** | ⚠️EBSはAZ固定 |
| 共有ディスク | EBS マルチアタッチ（io1/io2限定） | |
| ディスクスナップショット | EBSスナップショット（S3に保存） | 増分 |
| Azure Files (SMB) | **FSx for Windows File Server** | |
| Azure Files (NFS) | **Amazon EFS** | |
| Azure NetApp Files | FSx for NetApp ONTAP | |

---

## データベース

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| 論理サーバー | **DBインスタンス** | AWSは物理に近い |
| DTU / vCore | インスタンスクラス (`db.r6g.large`) | |
| （サーバーパラメータ） | **DBパラメータグループ** | 別リソース |
| （VNet統合） | **DBサブネットグループ** | |
| ゾーン冗長HA | **Multi-AZ** | ⚠️スタンバイは読み取り不可 |
| 読み取り可能セカンダリ | リードレプリカ / Multi-AZ DBクラスター | |
| 自動チューニング | （相当物なし） | Performance Insights で分析のみ |
| PITR | PITR / 自動バックアップ | 最大35日（同じ） |
| Azure SQL サーバーレス | **Aurora Serverless v2** | ACU単位 |
| Cosmos DB の RU/s | DynamoDB の **RCU/WCU** | オンデマンドモードもある |
| Cosmos DB パーティションキー | **パーティションキー (PK)** | + ソートキー (SK) |
| （自動インデックス） | **GSI / LSI を明示的に作る** | ⚠️設計思想が違う |
| 5つの整合性レベル | **結果整合性 / 強い整合性の2つ** | |
| Cosmos DB マルチリージョン書き込み | **DynamoDB グローバルテーブル** | |
| Cosmos DB 継続バックアップ | **PITR (Point-In-Time Recovery)** | |
| （接続プーリング機能） | **RDS Proxy** | Lambda利用時は必須 |
| Entra ID認証でSQLに接続 | **IAM データベース認証** | |

---

## セキュリティ

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| Key Vault（鍵） | **KMS** | |
| Key Vault（シークレット） | **Secrets Manager** / Parameter Store | |
| Key Vault（証明書） | **ACM** | ⚠️エクスポート不可 |
| Key Vault Managed HSM | CloudHSM | |
| カスタマー管理キー (CMK) | **カスタマー管理キー (CMK)** | 用語が同じ |
| プラットフォーム管理キー | AWS管理キー (`aws/s3` 等) | |
| Defender for Cloud（CSPM） | **Security Hub** | |
| Defender for Cloud（脅威検知） | **GuardDuty** | |
| Defender for Cloud（脆弱性） | **Inspector** | |
| セキュアスコア | Security Hub のコンプライアンススコア | |
| Sentinel | （相当物なし）→ Security Lake + OpenSearch | |
| **Azure Policy（Deny効果）** | **SCP** | 予防 |
| **Azure Policy（Audit効果）** | **AWS Config Rules** | 検知 |
| Azure Policy（DeployIfNotExists） | Config の自動修復（SSM Automation） | |
| イニシアチブ | コンフォーマンスパック / Security Hub 標準 | |
| Azure WAF | AWS WAF | ⚠️CloudFront用は us-east-1 |
| Azure DDoS Protection Basic | **AWS Shield Standard**（無料） | |
| Azure DDoS Network Protection | AWS Shield Advanced（$3,000/月） | |
| Azure Firewall | AWS Network Firewall | |
| Purview（機密データ検出） | **Amazon Macie** | |
| Confidential Computing | Nitro Enclaves | |

---

## 監視・運用

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| **Azure Monitor** | （統合基盤は無い） | CloudWatch / X-Ray / CloudTrail / Config に分散 |
| メトリック | CloudWatch メトリクス | ⚠️既定5分（EC2） |
| Log Analytics ワークスペース | CloudWatch Logs **ロググループ** | ⚠️保持期間が既定で無期限 |
| **KQL** | **CloudWatch Logs Insights クエリ構文** | 別言語 |
| `project` | `fields` | |
| `where` | `filter` | |
| `summarize ... by` | `stats ... by` | |
| `take` / `top` | `limit` | |
| `bin(TimeGenerated, 5m)` | `bin(5m)` | |
| `extend` | `fields x as y` | |
| customDimensions | 構造化JSONログのフィールド（自動パース） | |
| アラートルール | **CloudWatch アラーム** | |
| アクショングループ | **SNS トピック** | |
| アラート処理ルール | 複合アラーム (Composite Alarm) | |
| ブック (Workbooks) | CloudWatch ダッシュボード | |
| Application Insights | **X-Ray** + Application Signals | AWSの方が分散 |
| アプリケーションマップ | X-Ray サービスマップ | |
| 可用性テスト | **CloudWatch Synthetics（Canary）** | |
| **アクティビティログ** | **CloudTrail** | AWSの方が詳細 |
| （リソース構成の変更履歴） | **AWS Config** | |
| Azure Automation | **Systems Manager (SSM)** | |
| Runbook | SSM Automation ドキュメント | |
| Update Manager | **SSM Patch Manager** | |
| 実行コマンド | **SSM Run Command** | |
| **Azure Bastion** | **SSM Session Manager** | ⚠️仕組みが全く違う。AWSの方が手軽 |
| Azure Resource Health | AWS Health Dashboard | |
| Azure Chaos Studio | **AWS Fault Injection Service (FIS)** | |

---

## IaC・DevOps

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| ARMテンプレート | **CloudFormation テンプレート** | |
| **Bicep** | CloudFormation（YAML） | 抽象度は同程度 |
| （相当物なし） | **AWS CDK** | 汎用言語でIaC |
| デプロイ | **スタック** | |
| デプロイスコープ（RG/Sub/MG） | （スタックはアカウント×リージョン単位） | 複数展開は StackSets |
| What-If | **チェンジセット** / `cdk diff` | |
| リンクテンプレート / モジュール | ネストされたスタック / CDK Construct | |
| `az deployment group create` | `aws cloudformation deploy` / `cdk deploy` | |
| Azure Pipelines | CodePipeline + CodeBuild / GitHub Actions | |
| Azure Repos | （CodeCommitは新規提供終了）→ GitHub等 | |
| Azure Artifacts | CodeArtifact | |
| 環境の承認 | 手動承認アクション / GitHub Environments | |
| サービス接続 | **IAMロール + OIDC** | |
| Azure Developer CLI (azd) | AWS SAM CLI / Copilot CLI | |

---

## コスト

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| Microsoft Cost Management | **Cost Explorer** | |
| コスト分析 | Cost Explorer | |
| 予算 | **AWS Budgets** | |
| （RG単位のコスト） | **コスト配分タグ** | ⚠️有効化が必要、遡及なし |
| 使用状況の詳細 | **コストと使用状況レポート (CUR)** | |
| Reserved VM Instances | Reserved Instances | |
| Azure 節約プラン | **Savings Plans** | Compute SPが柔軟 |
| Azure Advisor（コスト） | Trusted Advisor / **Compute Optimizer** | |
| EA / MCA 課金アカウント | Organizations 管理アカウント（一括請求） | |

---

## データ分析・AI

| Azure用語 | AWS用語 | 補足 |
|---|---|---|
| Synapse Analytics | （統合ワークスペースは無い） | Redshift + Athena + EMR + Glue |
| 専用SQLプール | **Redshift** | |
| サーバーレスSQLプール | **Athena** | ⚠️スキャン量課金 |
| Sparkプール | EMR / Glue ETL | |
| Data Factory | **Glue**（ETL）+ Step Functions | |
| マッピングデータフロー | Glue DataBrew / Glue Studio | |
| Data Lake Storage Gen2 | **S3** + Lake Formation | |
| Event Hubs | **Kinesis Data Streams** / MSK | |
| Event Hubs Capture | **Amazon Data Firehose** | |
| Stream Analytics | Managed Service for Apache Flink | |
| Purview（カタログ） | **Glue Data Catalog** | Hiveメタストア互換 |
| Power BI | QuickSight | ⚠️Power BIの方が高機能 |
| **Azure OpenAI Service** | **Amazon Bedrock** | ⚠️Bedrockは複数ベンダー |
| デプロイメント（モデル×容量） | （デプロイ不要。モデルIDで直接呼ぶ） | |
| PTU（プロビジョニング済みスループット） | プロビジョンドスループット | |
| Azure AI Search（ベクトル） | OpenSearch Serverless / pgvector | |
| （RAGの自動構築） | **Bedrock Knowledge Bases** | |
| Azure AI Content Safety | **Bedrock Guardrails** | |
| Assistants API / Copilot Studio | **Bedrock Agents** | |
| Azure Machine Learning | SageMaker AI | |
| Azure AI Document Intelligence | Textract | |
| Azure AI Vision | Rekognition | |
| Azure AI Speech (STT/TTS) | Transcribe / Polly | |
| Azure AI Language | Comprehend | |
| Azure AI Translator | Translate | |

---

## AWSにしか無い概念（Azureに対訳が無い）

| AWS用語 | 説明 | 詳細 |
|---|---|---|
| **ARN** | Amazon Resource Name。IAMポリシーの主役 | [第0章](../00-orientation/mental-model.md) |
| **AZ ID** (`apne1-az1`) | 全アカウント共通の物理AZ識別子 | [第0章](../00-orientation/region-az.md) |
| **信頼ポリシー** | 「誰がこのIAMロールをAssumeできるか」 | [第1章](../01-account-iam/) |
| **リソースベースポリシー** | S3バケットポリシー、KMSキーポリシー等 | [第1章](../01-account-iam/) |
| **SCP** | OU/アカウントの権限の天井 | [第1章](../01-account-iam/) |
| **アクセス許可の境界** | 権限委譲時の上限 | [第1章](../01-account-iam/) |
| **AssumeRole** | 一時的に別の身分になる | [第1章](../01-account-iam/) |
| **タスク実行ロール / タスクロール** | ECSの2種類のIAMロール | [第4章](../04-container-serverless/) |
| **同時実行数 (Concurrency)** | Lambdaのスケール単位 | [第4章](../04-container-serverless/) |
| **Savings Plans** | 利用額ベースのコミット割引 | [第11章](../11-cost/) |
| **コスト配分タグ** | 有効化しないとコスト集計されない | [第11章](../11-cost/) |
| **置換 (Replacement)** | CloudFormationで「作り直し」が起きる更新 | [第9章](../09-iac-devops/) |
| **Gateway型 / Interface型 エンドポイント** | VPCエンドポイントの2種類 | [第2章](../02-network/) |
| **Nitro System** | AWSの仮想化基盤 | [第3章](../03-compute/) |

---

[README に戻る](../README.md) / [Azure⇔AWS サービス対応表](../00-orientation/azure-aws-service-map.md) / [ハマりどころ総まとめ](pitfalls.md)
