# 0-3. Azure ⇔ AWS サービス対応表

本教材のハブです。**暗記する必要はありません。** 各章を読むたびにここへ戻ってきてください。

「⚠️」が付いているものは、**名前や役割が対応していても挙動が大きく異なる**ものです。該当章の「③ 決定的な違い」を必ず読んでください。

一次情報:
- [AWS プロフェッショナルのための Azure（Microsoft公式）](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/)
- [Microsoft Azure and AWS Cloud Service Map (PDF)](https://www.microsoft.com/en-us/download/details.aspx?id=56124)
- [Google Cloud: AWS / Azure / GCP サービス比較表](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)

---

## 管理・ガバナンス

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| 管理グループ | Organizations の OU | ○ | [00](mental-model.md) |
| サブスクリプション | **AWSアカウント** | ⚠️ 分離の強さが違う | [00](mental-model.md) / [10](../10-architecture/) |
| **リソースグループ** | **相当物なし**（タグ + CFnスタック） | ⚠️⚠️ | [00](mental-model.md) |
| Azure Policy | AWS Config Rules / SCP | ⚠️ 予防と検知が別サービス | [07](../07-security/) |
| Azure Portal | AWS Management Console | ○ | — |
| Azure Resource Manager (ARM) | AWS の各サービスAPI | ⚠️ AWSに統一コントロールプレーンは無い | [09](../09-iac-devops/) |
| ARM テンプレート / Bicep | CloudFormation | ○ | [09](../09-iac-devops/) |
| （Bicepより高機能な位置づけ） | AWS CDK | — | [09](../09-iac-devops/) |
| Azure Blueprints / ランディングゾーン | AWS Control Tower | ○ | [10](../10-architecture/) |
| Azure Lighthouse | Control Tower / RAM | △ | [10](../10-architecture/) |
| Azure Advisor | AWS Trusted Advisor | ○ | [11](../11-cost/) |
| Azure Resource Graph | AWS Resource Explorer / Config Advanced Query | △ | [00](mental-model.md) |
| Microsoft Cost Management | AWS Cost Explorer + Budgets | ⚠️ 課金モデルが違う | [11](../11-cost/) |
| Azure Cloud Shell | AWS CloudShell | ○ | — |
| Azure CLI | AWS CLI | ⚠️ 認証情報の扱いが違う | 全章 |

## ID・認証・認可

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| **Microsoft Entra ID** | **IAM Identity Center**（人間の認証） | ⚠️⚠️ 設計思想が違う | [01](../01-account-iam/) |
| **Azure RBAC** | **IAM ポリシー**（認可） | ⚠️⚠️ 認証と認可が分離していない | [01](../01-account-iam/) |
| Entra ID のロール | IAM ロール | ⚠️ 全く別概念。AWSのロールは「一時的に成り代わる対象」 | [01](../01-account-iam/) |
| マネージドID | **IAM ロール（EC2/Lambda等にアタッチ）** | ○ 考え方は同じ | [01](../01-account-iam/) |
| サービスプリンシパル | IAM ロール + AssumeRole / IAMユーザー | ⚠️ | [01](../01-account-iam/) |
| Entra ID Domain Services | AWS Directory Service | ○ | [01](../01-account-iam/) |
| Entra External ID / B2C | Amazon Cognito | ○ | [01](../01-account-iam/) |
| 条件付きアクセス | IAM ポリシーの `Condition` / SCP | ⚠️ | [01](../01-account-iam/) |
| PIM (Privileged Identity Management) | 相当物なし（IAM Identity Center + 承認ワークフローを自作） | ⚠️ | [01](../01-account-iam/) |

## ネットワーク

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Virtual Network (VNet) | **VPC** | ⚠️ | [02](../02-network/) |
| **サブネット（全AZにまたがる）** | **サブネット（単一AZ）** | ⚠️⚠️ | [00](region-az.md) / [02](../02-network/) |
| ネットワークセキュリティグループ (NSG) | **セキュリティグループ (SG)** | ⚠️⚠️ 拒否ルールが書けない | [02](../02-network/) |
| （NSGのサブネット適用に近い） | ネットワークACL (NACL) | ⚠️ ステートレス | [02](../02-network/) |
| ルートテーブル（既定ルートが自動） | **ルートテーブル（明示的に書く）** | ⚠️⚠️ | [02](../02-network/) |
| （インターネット送信は既定で可） | **Internet Gateway (IGW)** | ⚠️⚠️ 明示的に作る | [02](../02-network/) |
| NAT Gateway | NAT Gateway | ⚠️ AZごとに必要・高価 | [02](../02-network/) |
| VNet ピアリング | VPC ピアリング | ⚠️ 推移的ルーティング不可 | [02](../02-network/) |
| Virtual WAN | **Transit Gateway** | ○ | [02](../02-network/) |
| Private Link / プライベートエンドポイント | **VPC エンドポイント (Interface型) / PrivateLink** | ○ | [02](../02-network/) |
| サービスエンドポイント | VPC エンドポイント (Gateway型) — S3/DynamoDBのみ | △ | [02](../02-network/) |
| ExpressRoute | Direct Connect | ○ | [02](../02-network/) |
| VPN Gateway | Site-to-Site VPN | ○ | [02](../02-network/) |
| Azure DNS / Private DNS Zone | Route 53 / Route 53 Private Hosted Zone | ○ | [02](../02-network/) |
| Azure Firewall | AWS Network Firewall | ○ | [02](../02-network/) / [07](../07-security/) |
| Load Balancer (L4) | **Network Load Balancer (NLB)** | ○ | [03](../03-compute/) |
| Application Gateway (L7) | **Application Load Balancer (ALB)** | ○ | [03](../03-compute/) |
| Traffic Manager | Route 53 ルーティングポリシー | ○ | [02](../02-network/) |
| Front Door | CloudFront (+ Global Accelerator) | ⚠️ 機能分割が違う | [02](../02-network/) |
| Azure CDN | CloudFront | ○ | [02](../02-network/) |

## コンピュート

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Virtual Machines | **EC2** | ○ | [03](../03-compute/) |
| VM Scale Sets (VMSS) | **EC2 Auto Scaling Group (ASG)** | ○ | [03](../03-compute/) |
| マネージドディスク | **EBS** | ⚠️ AZに固定される | [05](../05-storage/) |
| VMイメージ / 共有イメージギャラリー | **AMI** | ⚠️ リージョンごとにコピーが必要 | [03](../03-compute/) |
| スポットVM | スポットインスタンス | ○ | [03](../03-compute/) |
| Reserved VM Instances | Reserved Instances / **Savings Plans** | ⚠️ Savings Plansの方が柔軟 | [11](../11-cost/) |
| Azure Dedicated Host | EC2 Dedicated Host | ○ | [03](../03-compute/) |
| App Service | Elastic Beanstalk / App Runner | ⚠️ AWSにApp Serviceほど強いPaaSは無い | [03](../03-compute/) |
| Azure Functions | **Lambda** | ⚠️ 実行モデルが違う | [04](../04-container-serverless/) |
| Container Apps | **ECS on Fargate** / App Runner | ○ | [04](../04-container-serverless/) |
| Container Instances (ACI) | ECS on Fargate（タスク単発実行） | △ | [04](../04-container-serverless/) |
| AKS | **EKS** | ⚠️ コントロールプレーンが有料 | [04](../04-container-serverless/) |
| （AKSより軽量な独自基盤なし） | **ECS**（AWS独自のオーケストレータ） | — | [04](../04-container-serverless/) |
| Azure Container Registry (ACR) | **ECR** | ○ | [04](../04-container-serverless/) |
| Azure Batch | AWS Batch | ○ | [03](../03-compute/) |
| Azure Virtual Desktop | Amazon WorkSpaces | ○ | — |

## ストレージ

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| **ストレージアカウント** | **相当物なし** | ⚠️⚠️ S3はバケットが直接の単位 | [05](../05-storage/) |
| Blob Storage | **S3** | ⚠️ | [05](../05-storage/) |
| Blob: Hot / Cool / Cold / Archive | S3: Standard / IA / Glacier各種 | ⚠️ クラスの粒度が細かい | [05](../05-storage/) |
| （Blobの自動階層化） | **S3 Intelligent-Tiering** | ○ | [05](../05-storage/) |
| Azure Files | **EFS** (Linux/NFS) / **FSx for Windows** (SMB) | ⚠️ 2つに分かれる | [05](../05-storage/) |
| Azure NetApp Files | FSx for NetApp ONTAP | ○ | [05](../05-storage/) |
| マネージドディスク | EBS | ⚠️ | [05](../05-storage/) |
| Azure Backup | AWS Backup | ○ | [05](../05-storage/) |
| Azure Site Recovery | AWS Elastic Disaster Recovery (DRS) | ○ | [10](../10-architecture/) |
| StorSimple / Data Box | Storage Gateway / Snow Family | ○ | [05](../05-storage/) |
| ライフサイクル管理ポリシー | S3 ライフサイクルルール | ○ | [05](../05-storage/) |

## データベース

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Azure SQL Database | **RDS for SQL Server** / Aurora | ⚠️ Azure SQLはPaaS度が高い | [06](../06-database/) |
| Azure Database for MySQL / PostgreSQL | **RDS** / **Aurora** | ⚠️ Auroraは独自ストレージ層 | [06](../06-database/) |
| SQL Managed Instance | RDS Custom | △ | [06](../06-database/) |
| **Cosmos DB** | **DynamoDB** | ⚠️⚠️ API・整合性モデルが違う | [06](../06-database/) |
| Cosmos DB for MongoDB | DocumentDB | ○ | [06](../06-database/) |
| Azure Cache for Redis | **ElastiCache** (Redis/Valkey/Memcached) | ○ | [06](../06-database/) |
| Azure Synapse Analytics (専用SQLプール) | **Redshift** | ○ | [13](../13-data-ai/) |
| Azure Database Migration Service | **AWS DMS** | ○ | [06](../06-database/) |
| Azure Table Storage | DynamoDB | △ | [06](../06-database/) |
| Azure Cosmos DB for Gremlin | Amazon Neptune | ○ | [06](../06-database/) |
| Azure Managed Instance for Apache Cassandra | Amazon Keyspaces | ○ | [06](../06-database/) |

## メッセージング・統合

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Service Bus キュー | **SQS** | ⚠️ FIFOはオプション | [04](../04-container-serverless/) |
| Service Bus トピック/サブスクリプション | **SNS** | ⚠️ | [04](../04-container-serverless/) |
| Event Grid | **EventBridge** | ○ | [04](../04-container-serverless/) |
| Event Hubs | **Kinesis Data Streams** / MSK | ○ | [13](../13-data-ai/) |
| Logic Apps | **Step Functions** | ⚠️ Logic Appsの方がコネクタ豊富 | [04](../04-container-serverless/) |
| API Management | **API Gateway** | ⚠️ APIMの方が高機能・高価 | [04](../04-container-serverless/) |
| Azure Relay | 相当物なし | — | — |

## セキュリティ

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| **Key Vault**（鍵・シークレット・証明書の3in1） | **KMS**（鍵） + **Secrets Manager**（シークレット） + **ACM**（証明書） | ⚠️⚠️ 3つに分かれる | [07](../07-security/) |
| Key Vault Managed HSM | CloudHSM | ○ | [07](../07-security/) |
| App Configuration | AWS AppConfig / Parameter Store | ○ | [07](../07-security/) |
| Microsoft Defender for Cloud | **Security Hub** + **GuardDuty** + **Inspector** | ⚠️⚠️ 3つに分かれる | [07](../07-security/) |
| Microsoft Sentinel (SIEM) | Security Lake + OpenSearch / 3rd party | ⚠️ AWSにSentinel相当の統合SIEMは無い | [07](../07-security/) |
| Azure WAF | **AWS WAF** | ○ | [07](../07-security/) |
| Azure DDoS Protection | **AWS Shield** (Standard/Advanced) | ○ | [07](../07-security/) |
| Azure Policy（予防的統制） | **SCP**（予防）+ **Config Rules**（検知） | ⚠️⚠️ | [07](../07-security/) |
| Purview | Macie（データ検出） + Lake Formation | △ | [07](../07-security/) / [13](../13-data-ai/) |
| Azure Confidential Computing | Nitro Enclaves | ○ | — |

## 監視・運用

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| **Azure Monitor**（統合基盤） | **CloudWatch**（メトリクス/ログ/アラーム） | ⚠️ | [08](../08-observability-ops/) |
| Log Analytics ワークスペース | CloudWatch Logs ロググループ | ⚠️ | [08](../08-observability-ops/) |
| KQL (Kusto Query Language) | **CloudWatch Logs Insights クエリ構文** | ⚠️⚠️ 全く別の言語 | [08](../08-observability-ops/) |
| Application Insights | **X-Ray** + CloudWatch Application Signals | ⚠️ App Insightsの方が統合されている | [08](../08-observability-ops/) |
| アクティビティログ | **CloudTrail** | ⚠️ CloudTrailの方が詳細 | [08](../08-observability-ops/) |
| Azure Automation / Update Manager | **Systems Manager (SSM)** | ○ | [08](../08-observability-ops/) |
| Azure Bastion | **SSM Session Manager** | ⚠️ 仕組みが全く違う | [08](../08-observability-ops/) |
| Azure Resource Health | AWS Health Dashboard | ○ | [08](../08-observability-ops/) |
| Azure Managed Grafana | Amazon Managed Grafana | ○ | [08](../08-observability-ops/) |
| Azure Monitor マネージド Prometheus | Amazon Managed Service for Prometheus | ○ | [08](../08-observability-ops/) |

## DevOps

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Azure Repos | CodeCommit（**新規提供終了**）→ GitHub / CodeConnections | ⚠️ | [09](../09-iac-devops/) |
| Azure Pipelines | CodePipeline + CodeBuild | ⚠️ Pipelinesの方が高機能 | [09](../09-iac-devops/) |
| Azure Artifacts | CodeArtifact | ○ | [09](../09-iac-devops/) |
| ARM / Bicep | CloudFormation | ○ | [09](../09-iac-devops/) |
| （相当物なし） | **AWS CDK** | — | [09](../09-iac-devops/) |
| Terraform (azurerm provider) | Terraform (aws provider) | ○ | [09](../09-iac-devops/) |
| Azure Developer CLI (azd) | AWS SAM CLI / Copilot CLI | △ | [09](../09-iac-devops/) |

## データ分析・AI

| Azure | AWS | 対応度 | 該当章 |
|---|---|---|---|
| Data Factory | **AWS Glue** (ETL) + Step Functions (オーケストレーション) | ⚠️ 2つに分かれる | [13](../13-data-ai/) |
| Synapse Analytics | Redshift + Athena + EMR | ⚠️⚠️ AWSに統合ワークスペースは無い | [13](../13-data-ai/) |
| Synapse Serverless SQL Pool | **Athena** | ○ | [13](../13-data-ai/) |
| Databricks (Azure Databricks) | Databricks on AWS / EMR | ○ | [13](../13-data-ai/) |
| HDInsight | **EMR** | ○ | [13](../13-data-ai/) |
| Stream Analytics | **Kinesis Data Analytics** (Managed Flink) | ○ | [13](../13-data-ai/) |
| Event Hubs | **Kinesis Data Streams** / MSK | ○ | [13](../13-data-ai/) |
| Power BI | **QuickSight** | ⚠️ Power BIの方が高機能 | [13](../13-data-ai/) |
| Data Lake Storage Gen2 | **S3** + Lake Formation | ⚠️ | [13](../13-data-ai/) |
| Purview | Glue Data Catalog + Lake Formation | △ | [13](../13-data-ai/) |
| **Azure OpenAI Service** | **Amazon Bedrock** | ⚠️⚠️ Bedrockは複数ベンダーのモデルを扱う | [13](../13-data-ai/) |
| Azure AI Foundry | Bedrock + SageMaker AI | ⚠️ | [13](../13-data-ai/) |
| Azure Machine Learning | **SageMaker AI** | ○ | [13](../13-data-ai/) |
| Azure AI Search | **Amazon Kendra** / OpenSearch | ○ | [13](../13-data-ai/) |
| Azure AI Document Intelligence | **Amazon Textract** | ○ | [13](../13-data-ai/) |
| Azure AI Vision | **Amazon Rekognition** | ○ | [13](../13-data-ai/) |
| Azure AI Speech | **Amazon Transcribe** / **Polly** | ⚠️ 2つに分かれる | [13](../13-data-ai/) |
| Azure AI Translator | **Amazon Translate** | ○ | [13](../13-data-ai/) |

## ハイブリッド・移行

| Azure | AWS | 対応度 |
|---|---|---|
| Azure Arc | AWS Systems Manager ハイブリッドアクティベーション / EKS Anywhere | ⚠️ Arcほど広範ではない |
| Azure Local (旧 Stack HCI) | AWS Outposts | ○ |
| Azure Migrate | AWS Application Discovery Service + Application Migration Service (MGN) | ○ |
| Azure Site Recovery | AWS Elastic Disaster Recovery (DRS) | ○ |
| Azure Stack Edge | AWS Snowball Edge | ○ |
| Azure Data Box | AWS Snowball | ○ |

---

## AWSにしか無い / Azureにしか無い

### AWSにあってAzureに直接の相当物が無いもの

| AWS | 説明 |
|---|---|
| **ECS** | Kubernetesではない、AWS独自のコンテナオーケストレータ。EKSより運用が軽い |
| **Aurora** | MySQL/PostgreSQL互換だがストレージ層を独自実装。6本のコピーを3AZに分散 |
| **S3 Intelligent-Tiering** | アクセスパターンを学習して自動的にストレージクラスを移動（Blobにも自動階層化はあるがルールベース寄り） |
| **AWS CDK** | 汎用プログラミング言語でIaCを書く公式フレームワーク（BicepはDSL） |
| **Nitro System** | 仮想化基盤そのものを製品として公開 |
| **Systems Manager Session Manager** | エージェント経由のシェルアクセス。踏み台サーバーもポート開放も不要 |
| **Savings Plans** | インスタンスタイプを固定しないコミット割引 |

### Azureにあって AWSに直接の相当物が無いもの

| Azure | AWS側の対処 |
|---|---|
| **リソースグループ** | タグ + CloudFormationスタックで代替 |
| **Microsoft Entra ID の統合性** | IAM Identity Center + 外部IdP連携。M365との一体感は無い |
| **Azure Monitor の統合性** | CloudWatch / X-Ray / CloudTrail / Config に分散 |
| **Azure Policy の予防的統制** | SCP（予防）と Config Rules（検知）に分かれる |
| **Microsoft Sentinel** | Security Lake + OpenSearch や Splunk 等で組む |
| **App Service** | AWSにこれほど成熟したPaaSは無い。Elastic Beanstalk はやや古く、App Runner はまだ機能が少ない |
| **Logic Apps のコネクタ群** | Step Functions + Lambda で自作する部分が増える |
| **PIM（特権ID管理）** | 承認ワークフローを自作するか、3rd partyを使う |
| **リージョンペア** | DRリージョンを自分で選定する |

---

## 使い方のコツ

Azureサービス名からAWSを引きたいときは、このページを Ctrl+F してください。
用語レベル（「マネージドID」「サービスプリンシパル」等）の逆引きは [用語対訳表](../appendix/glossary.md) にあります。

---

前: [0-2. リージョンとAZ](region-az.md) / 次章: [第1章 アカウントとIAM](../01-account-iam/)
