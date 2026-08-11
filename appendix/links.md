# 付録C: 公式リンク集

迷ったらここに戻ってきてください。**AWS公式を優先**し、公式に載らない実務の勘所は記事・コミュニティリソースを挙げています。

---

## 🎯 まずここから

| リソース | 内容 |
|---|---|
| [AWS ドキュメント（日本語）](https://docs.aws.amazon.com/ja_jp/) | 全サービスの一次情報 |
| [AWS Skill Builder](https://skillbuilder.aws/) | **無料コース1,000本以上**。AWS公式のeラーニング |
| [AWS Black Belt Online Seminar（日本語）](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/) | **サービス単位の日本語解説スライド。日本語で最も詳しい** |
| [AWS Hands-on for Beginners（日本語）](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-hands-on/) | 日本語の入門ハンズオン動画 |
| [AWS Well-Architected Framework](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/framework/welcome.html) | 設計の指針（6本柱） |
| [AWS Architecture Center](https://aws.amazon.com/jp/architecture/) | リファレンスアーキテクチャ集 |
| [AWS 料金計算ツール](https://calculator.aws/) | 設計時の見積もり |

---

## 🔁 Azure ⇔ AWS の対比（本教材の背骨）

| リソース | 内容 |
|---|---|
| [**AWS プロフェッショナルのための Azure**（Microsoft公式）](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/) | **逆方向だが対応表としてそのまま使える。最重要** |
| ├ [アカウントとサブスクリプション](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/accounts) | 管理階層の対比 |
| ├ [コンピューティング](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/compute) | EC2 ⇔ VM |
| ├ [ネットワーキング](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/networking) | **サブネットとAZの違いが明記されている** |
| ├ [ストレージ](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/storage) | S3 ⇔ Blob |
| ├ [メッセージング](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/messaging) | SQS/SNS ⇔ Service Bus |
| ├ [マルチクラウド ID](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/security-identity) | IAM ⇔ Entra ID |
| ├ [データと人工知能](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/data-ai) | Bedrock ⇔ Azure OpenAI |
| └ [リソース管理](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/resources) | RGが無い件 |
| [Microsoft Azure and AWS Cloud Service Map (PDF)](https://www.microsoft.com/en-us/download/details.aspx?id=56124) | ダウンロード可能な対応表 |
| [Google Cloud: AWS / Azure / GCP 比較表](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison) | 3社比較 |
| [Microsoft Entra ID と AWS IAM Identity Center の統合](https://learn.microsoft.com/ja-jp/entra/identity/saas-apps/aws-single-sign-on-tutorial) | **実務で必ず使う連携手順** |

---

## 📘 サービス別 公式ドキュメント

### アカウント・IAM

- [AWS Organizations](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_introduction.html)
- [IAM ユーザーガイド](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/introduction.html)
- ⭐ [**ポリシーの評価論理**](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- ⭐ [IAM ロールの用語と概念](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)
- [IAM のセキュリティのベストプラクティス](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/best-practices.html)
- [IAM JSONポリシーの要素](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_elements.html)
- [グローバル条件コンテキストキー](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_condition-keys.html)
- [IAM Identity Center](https://docs.aws.amazon.com/ja_jp/singlesignon/latest/userguide/what-is.html)
- [SCP（サービスコントロールポリシー）](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [SCPの例](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)
- [IAM Access Analyzer](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/what-is-access-analyzer.html)
- [ARN リファレンス](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference-arns.html)
- [GitHub Actions での OIDC](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)

### ネットワーク

- [Amazon VPC](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/what-is-amazon-vpc.html)
- ⭐ [VPC のルートテーブル](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Route_Tables.html)
- [セキュリティグループ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-security-groups.html)
- [ネットワークACL](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-network-acls.html)
- [インターネットゲートウェイ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Internet_Gateway.html)
- [NATゲートウェイ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-nat-gateway.html)
- [AWS PrivateLink](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/what-is-privatelink.html)
- [Gateway エンドポイント](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/gateway-endpoints.html)
- [VPCピアリング](https://docs.aws.amazon.com/ja_jp/vpc/latest/peering/what-is-vpc-peering.html)
- [Transit Gateway](https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html)
- [VPC の設計例](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-examples.html)
- [Reachability Analyzer](https://docs.aws.amazon.com/ja_jp/vpc/latest/reachability/what-is-reachability-analyzer.html)
- [VPCフローログ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs.html)
- [VPC IPAM](https://docs.aws.amazon.com/ja_jp/vpc/latest/ipam/what-it-is-ipam.html)
- [Amazon Route 53](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/Welcome.html)
- [Direct Connect](https://docs.aws.amazon.com/ja_jp/directconnect/latest/UserGuide/Welcome.html)
- [Site-to-Site VPN](https://docs.aws.amazon.com/ja_jp/vpn/latest/s2svpn/VPC_VPN.html)

### コンピュート

- [Amazon EC2](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/concepts.html)
- [インスタンスタイプ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/instance-types.html)
- [AMI](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/AMIs.html)
- ⭐ [SSMパブリックパラメータで最新AMIを取得](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/parameter-store-public-parameters-ami.html)
- [EC2 Auto Scaling](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [複数インスタンスタイプ + スポット混在ASG](https://docs.aws.amazon.com/ja_jp/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html)
- [Elastic Load Balancing](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/userguide/what-is-load-balancing.html)
- [Application Load Balancer](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/application/introduction.html)
- [Network Load Balancer](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/network/introduction.html)
- [AWS Graviton](https://aws.amazon.com/jp/ec2/graviton/)
- [Compute Optimizer](https://docs.aws.amazon.com/ja_jp/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [EC2 Image Builder](https://docs.aws.amazon.com/ja_jp/imagebuilder/latest/userguide/what-is-image-builder.html)

### コンテナ・サーバーレス

- [Amazon ECS](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html)
- [ECS タスク定義](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task_definitions.html)
- ⭐ [タスク実行 IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- ⭐ [タスクの IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task-iam-roles.html)
- [ECS Exec](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/ecs-exec.html)
- [Amazon EKS](https://docs.aws.amazon.com/ja_jp/eks/latest/userguide/what-is-eks.html)
- [Amazon ECR](https://docs.aws.amazon.com/ja_jp/AmazonECR/latest/userguide/what-is-ecr.html)
- [AWS Lambda](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/welcome.html)
- ⭐ [Lambda の同時実行](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/lambda-concurrency.html)
- [Lambda のイベントソースマッピング](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Amazon SQS](https://docs.aws.amazon.com/ja_jp/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS](https://docs.aws.amazon.com/ja_jp/sns/latest/dg/welcome.html)
- [Amazon EventBridge](https://docs.aws.amazon.com/ja_jp/eventbridge/latest/userguide/eb-what-is.html)
- [AWS Step Functions](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/welcome.html)
- [Amazon States Language](https://states-language.net/spec.html)
- [API Gateway](https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/welcome.html)
- [HTTP API と REST API の比較](https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/http-api-vs-rest.html)
- [AWS SAM](https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/what-is-sam.html)
- ⭐ [Serverless Land](https://serverlessland.com/) — **AWS公式のサーバーレスパターン集**

### ストレージ

- [Amazon S3](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Welcome.html)
- ⭐ [S3 ブロックパブリックアクセス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/access-control-block-public-access.html)
- ⭐ [S3 のセキュリティのベストプラクティス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/security-best-practices.html)
- [S3 ストレージクラス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 ライフサイクル設定](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 バージョニング](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html)
- [S3 事前署名URL](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/using-presigned-url.html)
- [S3 Object Lock](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lock.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage_lens.html)
- [CloudFront の Origin Access Control](https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Amazon EBS](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/what-is-ebs.html)
- [EBS ボリュームの種類](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EFS](https://docs.aws.amazon.com/ja_jp/efs/latest/ug/whatisefs.html)
- [Amazon FSx](https://docs.aws.amazon.com/ja_jp/fsx/)
- [AWS Backup](https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/whatisbackup.html)
- [AWS Backup ボールトロック](https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/vault-lock.html)

### データベース

- [Amazon RDS](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon Aurora](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Aurora Serverless v2](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Multi-AZ 配置](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- ⭐ [Amazon RDS Proxy](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/rds-proxy.html)
- [IAM データベース認証](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
- [Amazon DynamoDB](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Introduction.html)
- ⭐ [DynamoDB のベストプラクティス](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/best-practices.html)
- ⭐ [パーティションキーの設計](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [NoSQL Workbench](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/workbench.html)
- [Amazon ElastiCache](https://docs.aws.amazon.com/ja_jp/AmazonElastiCache/latest/dg/WhatIs.html)
- [AWS DMS](https://docs.aws.amazon.com/ja_jp/dms/latest/userguide/Welcome.html)

### セキュリティ

- [AWS KMS](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/overview.html)
- ⭐ [KMS キーポリシー](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/key-policies.html)
- [AWS Secrets Manager](https://docs.aws.amazon.com/ja_jp/secretsmanager/latest/userguide/intro.html)
- [SSM Parameter Store](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS Certificate Manager](https://docs.aws.amazon.com/ja_jp/acm/latest/userguide/acm-overview.html)
- [Amazon GuardDuty](https://docs.aws.amazon.com/ja_jp/guardduty/latest/ug/what-is-guardduty.html)
- [AWS Security Hub](https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/what-is-securityhub.html)
- [Amazon Inspector](https://docs.aws.amazon.com/ja_jp/inspector/latest/user/what-is-inspector.html)
- [AWS Config](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/WhatIsConfig.html)
- [Config マネージドルール一覧](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/managed-rules-by-aws-config.html)
- [AWS WAF](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Shield](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/ddos-overview.html)
- [Amazon Macie](https://docs.aws.amazon.com/ja_jp/macie/latest/user/what-is-macie.html)
- [Amazon Security Lake](https://docs.aws.amazon.com/ja_jp/security-lake/latest/userguide/what-is-security-lake.html)
- ⭐ [**AWS Security Reference Architecture (SRA)**](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- ⭐ [Well-Architected セキュリティの柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html)

### 監視・運用

- [Amazon CloudWatch](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- ⭐ [CloudWatch Logs Insights クエリ構文](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [Logs Insights サンプルクエリ](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html)
- [CloudWatch アラーム](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [CloudWatch エージェント](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)
- [Embedded Metric Format (EMF)](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html)
- [AWS CloudTrail](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [AWS X-Ray](https://docs.aws.amazon.com/ja_jp/xray/latest/devguide/aws-xray.html)
- [AWS Systems Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html)
- ⭐ [Session Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html)
- [Patch Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html)
- [AWS Chatbot（Slack通知）](https://docs.aws.amazon.com/ja_jp/chatbot/latest/adminguide/what-is.html)
- [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction)

### IaC・DevOps

- [AWS CloudFormation](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation テンプレートリファレンス](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/template-reference.html)
- [組み込み関数](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/intrinsic-function-reference.html)
- ⭐ [更新動作（置換・中断なし）](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-update-behaviors.html)
- [DeletionPolicy 属性](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/aws-attribute-deletionpolicy.html)
- [チェンジセット](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-changesets.html)
- [StackSets](https://docs.aws.amazon.com/ja_jp/AWSCloudFormation/latest/UserGuide/what-is-cfnstacksets.html)
- [AWS CDK 開発者ガイド](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/home.html)
- [CDK API リファレンス](https://docs.aws.amazon.com/cdk/api/v2/)
- [CDK のベストプラクティス](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/best-practices.html)
- ⭐ [**AWS CDK Workshop（日本語）**](https://cdkworkshop.com/ja/)
- [Construct Hub](https://constructs.dev/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [aws-actions/configure-aws-credentials](https://github.com/aws-actions/configure-aws-credentials)

### アーキテクチャ

- ⭐ [**AWS Well-Architected Framework**](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/framework/welcome.html)
- ⭐ [**AWS 環境の整理（マルチアカウント戦略）**](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- ⭐ [クラウドにおけるディザスタリカバリのオプション](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)
- [AWS Control Tower](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html)
- [Landing Zone Accelerator on AWS](https://aws.amazon.com/jp/solutions/implementations/landing-zone-accelerator-on-aws/)
- [Well-Architected Tool](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/userguide/intro.html)
- [AWS Fault Injection Service](https://docs.aws.amazon.com/ja_jp/fis/latest/userguide/what-is.html)
- ⭐ [**Amazon Builders' Library**](https://aws.amazon.com/jp/builders-library/) — **AWS自身の設計手法の公開文書。質が非常に高い**
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/)
- [AWS ソリューションライブラリ](https://aws.amazon.com/jp/solutions/)

### コスト

- [AWS Cost Explorer](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/ce-what-is.html)
- ⭐ [コスト配分タグ](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
- [コスト配分タグの有効化](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/activating-tags.html)
- [AWS Budgets](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/budgets-managing-costs.html)
- [Cost Anomaly Detection](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/manage-ad.html)
- [Savings Plans](https://docs.aws.amazon.com/ja_jp/savingsplans/latest/userguide/what-is-savings-plans.html)
- [一括請求](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
- [コストと使用状況レポート (CUR)](https://docs.aws.amazon.com/ja_jp/cur/latest/userguide/what-is-cur.html)
- [Well-Architected コスト最適化の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Instance Scheduler on AWS](https://aws.amazon.com/jp/solutions/implementations/instance-scheduler-on-aws/)
- ⭐ [Cloud Intelligence Dashboards（日本語）](https://catalog.workshops.aws/awscid/ja-JP)

### データ分析・AI

- [Amazon Athena](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/what-is.html)
- ⭐ [Athena のパフォーマンスチューニング](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/performance-tuning.html)
- [パーティション射影](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/partition-projection.html)
- [AWS Glue](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/what-is-glue.html)
- [Glue Data Catalog](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/catalog-and-crawler.html)
- [Amazon Redshift](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/welcome.html)
- [Zero-ETL 統合](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/zero-etl-using.html)
- [Kinesis Data Streams](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/introduction.html)
- [Amazon Data Firehose](https://docs.aws.amazon.com/ja_jp/firehose/latest/dev/what-is-this-service.html)
- [Amazon MSK](https://docs.aws.amazon.com/ja_jp/msk/latest/developerguide/what-is-msk.html)
- [Amazon EMR](https://docs.aws.amazon.com/ja_jp/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [AWS Lake Formation](https://docs.aws.amazon.com/ja_jp/lake-formation/latest/dg/what-is-lake-formation.html)
- [Amazon QuickSight](https://docs.aws.amazon.com/ja_jp/quicksight/latest/user/welcome.html)
- [Amazon Bedrock](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/what-is-bedrock.html)
- ⭐ [Bedrock のモデルアクセス](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-access.html)
- ⭐ [Converse API](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/conversation-inference.html)
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-base.html)
- [Bedrock Agents](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/agents.html)
- [Bedrock Guardrails](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/guardrails.html)
- [Amazon SageMaker AI](https://docs.aws.amazon.com/ja_jp/sagemaker/latest/dg/whatis.html)

---

## 🧪 ハンズオン・ワークショップ

| リソース | 内容 |
|---|---|
| ⭐ [AWS Workshops](https://workshops.aws/) | **公式ハンズオンの総本山。数百本** |
| ⭐ [AWS Hands-on for Beginners（日本語）](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-hands-on/) | 日本語の入門ハンズオン |
| ⭐ [AWS CDK Workshop（日本語）](https://cdkworkshop.com/ja/) | CDK学習の定番 |
| ⭐ [AWS オブザーバビリティ ワークショップ（日本語）](https://catalog.workshops.aws/observability/ja-JP) | CloudWatch / X-Ray / OTel |
| [Amazon Bedrock ワークショップ（日本語）](https://catalog.workshops.aws/amazon-bedrock/ja-JP) | 生成AI |
| [AWS Well-Architected Labs](https://wellarchitectedlabs.com/) | 6本柱をハンズオンで |
| [Amazon ECS Workshop](https://ecsworkshop.com/) | コンテナ |
| [Cloud Intelligence Dashboards（日本語）](https://catalog.workshops.aws/awscid/ja-JP) | コスト分析 |

---

## 📝 ブログ・コミュニティ（公式に載らない勘所）

### AWS公式ブログ

| ブログ | 内容 |
|---|---|
| [AWS Japan ブログ](https://aws.amazon.com/jp/blogs/news/) | 日本語 |
| [AWS Architecture Blog](https://aws.amazon.com/jp/blogs/architecture/) | 設計 |
| [AWS Security Blog](https://aws.amazon.com/jp/blogs/security/) | セキュリティ |
| [AWS Database Blog](https://aws.amazon.com/jp/blogs/database/) | DB。Aurora/DynamoDBの深い記事が多い |
| [AWS Big Data Blog](https://aws.amazon.com/jp/blogs/big-data/) | データ分析 |
| [AWS Cost Management Blog](https://aws.amazon.com/jp/blogs/aws-cost-management/) | コスト |
| [AWS Compute Blog](https://aws.amazon.com/jp/blogs/compute/) | EC2/Lambda/コンテナ |

### 日本語コミュニティ

| リソース | 内容 |
|---|---|
| [クラスメソッド DevelopersIO](https://dev.classmethod.jp/) | **日本語のAWS技術記事で最大級。実務的な検証記事が豊富** |
| [Qiita AWS タグ](https://qiita.com/tags/aws) | |
| [JAWS-UG](https://jaws-ug.jp/) | 日本のAWSユーザーグループ |

### Azure ⇔ AWS 比較の参考記事

| 記事 | 内容 |
|---|---|
| [【Azure】AWS脳のままAzureを触ると混乱する理由（Qiita）](https://qiita.com/hasegawa-masao/items/1802d7484225ae0c66b2) | 逆方向だが管理階層とネットワークの差の説明が的確 |
| [徹底比較 AWS vs Azure 〜30の観点から〜（Qiita）](https://qiita.com/555hamano/items/80fb983f4a4ed9573923) | サービス別の比較シリーズ |
| [AWS vs Azure in 2026: An Honest Comparison](https://cloudwithsingh.ca/blog/aws-vs-azure-honest-comparison) | 両方使う立場からの設計思想比較 |
| [VPC (AWS) vs VNet (Azure): A Comparative Deep Dive](https://dev.to/prince_dumuhere_1f9367af5/vpc-aws-vs-vnet-azure-a-comparative-deep-dive-for-multi-cloud-beginners-cm6) | ネットワークの深掘り |
| [3大クラウドのネットワークサービス比較（クラウドエース）](https://cloud-ace.jp/column/detail325/) | AWS/Azure/GCP |
| [クラウドネットワーク比較: VPC/VNet/VPC Network](https://juicyltd.biz/the-cloud-titans-cloud-network-comparison/) | |
| [EC2から他サービスへの接続設計まとめ：IAM Role ＆ VPC Endpoint](https://koheicloud.com/connection-design/) | VPCエンドポイントの実務的な使い所 |

---

## 🛠️ 便利なツール

| ツール | 用途 |
|---|---|
| [AWS 料金計算ツール](https://calculator.aws/) | 見積もり |
| [ec2instances.info](https://instances.vantage.sh/) | インスタンスタイプと価格の横断比較（非公式だが定番） |
| [IAM ポリシーシミュレータ](https://policysim.aws.amazon.com/) | 権限の事前検証 |
| [AWS Policy Generator](https://awspolicygen.s3.amazonaws.com/policygen.html) | ポリシーJSONの生成 |
| [cfn-lint](https://github.com/aws-cloudformation/cfn-lint) | CFnテンプレートの静的解析 |
| [cfn_nag](https://github.com/stelligent/cfn_nag) / [checkov](https://www.checkov.io/) | IaCのセキュリティスキャン |
| [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning) | Lambdaのメモリ最適化 |
| [NoSQL Workbench](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/workbench.html) | DynamoDBのモデリング |
| [Construct Hub](https://constructs.dev/) | CDKコンストラクトの検索 |
| [SIEM on Amazon OpenSearch Service](https://github.com/aws-samples/siem-on-amazon-opensearch-service) | AWS公式のSIEMソリューション |
| [AWS アップデート（What's New）](https://aws.amazon.com/jp/new/) | 新機能の追跡 |

---

## 📜 認定資格（この教材の範囲外だが参考まで）

本教材は実務での設計・構築を目的としているため試験対策には特化していませんが、体系的な知識確認として有用です。

| 資格 | 対応する本教材の章 |
|---|---|
| [Cloud Practitioner (CLF-C02)](https://aws.amazon.com/jp/certification/certified-cloud-practitioner/) | 第0〜3章、第11章 |
| [Solutions Architect – Associate (SAA-C03)](https://aws.amazon.com/jp/certification/certified-solutions-architect-associate/) | **第0〜11章のほぼ全域** |
| [SysOps Administrator – Associate](https://aws.amazon.com/jp/certification/certified-sysops-admin-associate/) | 第8〜9章が中心 |
| [Developer – Associate](https://aws.amazon.com/jp/certification/certified-developer-associate/) | 第4章、第6章、第9章 |
| [Solutions Architect – Professional](https://aws.amazon.com/jp/certification/certified-solutions-architect-professional/) | 第10章 + 全域の深掘り |
| [Security – Specialty](https://aws.amazon.com/jp/certification/certified-security-specialty/) | 第1章、第7章の深掘り |

- [AWS 認定 学習パス](https://aws.amazon.com/jp/certification/certification-prep/)
- [AWS Skill Builder の認定学習プラン](https://skillbuilder.aws/)

---

[README に戻る](../README.md) / [用語対訳表](glossary.md) / [ハマりどころ総まとめ](pitfalls.md)
