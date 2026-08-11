# AWS for Azure Engineers — Azure経験者のためのAWS体系学習教材

Azure の主要サービスを一通り理解している人が、**実務でAWSの設計・構築ができる**ようになるための教材です。
ゼロから積み上げるのではなく、**既に持っているAzureのメンタルモデルをAWSに写像し、写像しきれない差分を潰す**という方針で構成しています。

---

## この教材の使い方

各章は共通のフォーマットで書かれています。

| 節 | 内容 |
|---|---|
| ① Azureではこうだった | 既知の知識を出発点に置く |
| ② AWS対応表 | Azure ⇔ AWS のサービス対応 + 公式ドキュメントLink |
| ③ **決定的な違い** | 名前は似ているが挙動が違う所。**ここが本教材の主眼** |
| ④ 実務での設計判断 | 本番環境でどう選ぶか。Well-Architected 準拠 |
| ⑤ ハンズオン | AWS CLI と CloudFormation / CDK による最小手順 |
| ⑥ リンク | AWS公式を優先。公式に載らない勘所は記事へ |
| ⑦ 理解度チェック | Azure経験者が間違えやすい設問 |

**③ を飛ばさないでください。** Azure経験者がAWSで事故を起こすのは、知らないサービスではなく「知っていると思っていたサービス」です。

---

## 学習順路

### フェーズ1: 世界観を入れ替える（必須・最初にやる）

| # | 章 | 所要 | ねらい |
|---|---|---|---|
| 0 | [オリエンテーション](00-orientation/) | 2h | 管理階層とリージョン/AZ。ここを飛ばすと以降すべてが誤解される |
| 1 | [アカウントとIAM](01-account-iam/) | 6h | AWSの権限モデル。Azureと最も設計思想が違う領域 |
| 2 | [ネットワーク](02-network/) | 8h | VPC。AWSは「明示的に作らないと繋がらない」 |

### フェーズ2: ワークロードを載せる

| # | 章 | 所要 | ねらい |
|---|---|---|---|
| 3 | [コンピュート](03-compute/) | 5h | EC2 / Auto Scaling / ELB |
| 4 | [コンテナとサーバーレス](04-container-serverless/) | 8h | ECS/Fargate / EKS / Lambda / イベント連携 |
| 5 | [ストレージ](05-storage/) | 4h | S3 / EBS / EFS。S3はAzure Blobとかなり違う |
| 6 | [データベース](06-database/) | 6h | RDS/Aurora / DynamoDB |

### フェーズ3: 本番に耐えるようにする

| # | 章 | 所要 | ねらい |
|---|---|---|---|
| 7 | [セキュリティ](07-security/) | 6h | KMS / Secrets / WAF / GuardDuty |
| 8 | [可観測性と運用](08-observability-ops/) | 5h | CloudWatch / CloudTrail / Systems Manager |
| 9 | [IaCとDevOps](09-iac-devops/) | 6h | CloudFormation / CDK / Terraform |
| 10 | [アーキテクチャ設計](10-architecture/) | 6h | Well-Architected / マルチアカウント / DR |
| 11 | [コスト管理](11-cost/) | 3h | 課金モデルの違い / Savings Plans |

### フェーズ4: 応用と実践

| # | 章 | 所要 | ねらい |
|---|---|---|---|
| 12 | [ハンズオン](12-hands-on/) | 8h | 無料枠で3層Webアプリを CLI + CDK で構築 |
| 13 | [データとAI](13-data-ai/) | 6h | Kinesis / Glue / Athena / Bedrock / SageMaker |

### 付録

- [公式リンク集](appendix/links.md) — 迷ったらここ
- [用語対訳表](appendix/glossary.md) — Azure用語 → AWS用語の逆引き
- [Azure経験者が踏む罠 総まとめ](appendix/pitfalls.md) — **各章③の集約版。時間がない人はここだけでも**

合計およそ **80時間**。フェーズ1〜2（39h）まで終われば、AWSの設計レビューに参加できるレベルになります。

---

## 進捗チェックリスト

```
フェーズ1
[ ] 00 オリエンテーション
[ ] 01 アカウントとIAM
[ ] 02 ネットワーク

フェーズ2
[ ] 03 コンピュート
[ ] 04 コンテナとサーバーレス
[ ] 05 ストレージ
[ ] 06 データベース

フェーズ3
[ ] 07 セキュリティ
[ ] 08 可観測性と運用
[ ] 09 IaCとDevOps
[ ] 10 アーキテクチャ設計
[ ] 11 コスト管理

フェーズ4
[ ] 12 ハンズオン
[ ] 13 データとAI
```

---

## 学習を始める前の準備

### 1. 個人検証用のAWSアカウントを作る

Azureの「無料試用版サブスクリプション」に相当します。

- [AWS アカウント作成の手順（公式）](https://docs.aws.amazon.com/ja_jp/accounts/latest/reference/manage-acct-creating.html)
- [AWS 無料利用枠](https://aws.amazon.com/jp/free/) — 12ヶ月無料枠、常時無料枠、トライアルの3種類がある

> **重要:** 作成直後に必ず以下をやってください。Azureと違い、AWSのルートユーザーは**アカウントを削除できるほど強力**で、権限を絞る手段がありません。
> 1. ルートユーザーにMFAを設定する → [公式手順](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_root-user-mfa.html)
> 2. 以降ルートユーザーは使わない（IAMユーザーかIAM Identity Centerを使う）
> 3. [AWS Budgets](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/budgets-managing-costs.html) で予算アラートを設定する

### 2. AWS CLI をインストールする

```bash
winget install --id Amazon.AWSCLI -e
```

- [AWS CLI インストール手順（公式）](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)
- [aws configure による初期設定](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-configure-quickstart.html)

動作確認:

```bash
aws sts get-caller-identity
```

Azure CLI の `az account show` に相当します。

### 3. AWS CDK をインストールする（第9章以降で使用）

```bash
npm install -g aws-cdk
```

- [AWS CDK 入門（公式）](https://docs.aws.amazon.com/ja_jp/cdk/v2/guide/getting-started.html)

---

## 本教材の主な出典

**AWS公式**
- [AWS ドキュメント](https://docs.aws.amazon.com/ja_jp/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/framework/welcome.html)
- [AWS Skill Builder](https://skillbuilder.aws/) — 無料コース1,000本以上
- [AWS Black Belt Online Seminar（日本語）](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/) — サービス単位の日本語解説資料
- [AWS Architecture Center](https://aws.amazon.com/jp/architecture/)

**Azure ⇔ AWS 対比（Microsoft公式）**
- [AWS プロフェッショナルのための Azure](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/) — 逆向きだが対応表としてそのまま使える
- [Microsoft Azure and AWS Cloud Service Map (PDF)](https://www.microsoft.com/en-us/download/details.aspx?id=56124)

**3社比較**
- [Google Cloud: AWS / Azure サービス比較表](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
