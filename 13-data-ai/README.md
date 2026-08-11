# 第13章 データと AI

**所要時間: 約6時間**

Azure の **Synapse / Data Factory / Azure OpenAI** といった「統合された箱」が、AWSでは**個別サービスの組み合わせ**になります。この分解のされ方を理解するのがこの章の中心です。

## この章のゴール

- [ ] Synapse Analytics が AWS では複数サービスに分かれることを説明できる
- [ ] S3 + Glue + Athena のレイクハウス構成を説明できる
- [ ] Redshift と Athena を使い分けられる
- [ ] Kinesis / MSK / EventBridge を使い分けられる
- [ ] Bedrock と Azure OpenAI Service の違いを説明できる
- [ ] Bedrock で RAG を構成する要素を説明できる

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| **Synapse Analytics** | **統合ワークスペース**。専用SQLプール（DWH）+ サーバーレスSQLプール + Spark + パイプライン が1つのUIに |
| **Data Factory** | ETL/ELT オーケストレーション。100以上のコネクタ、GUIでパイプライン |
| **Data Lake Storage Gen2** | 階層型名前空間つきBlob |
| **Event Hubs** | 大量イベントの取り込み（Kafka互換） |
| **Stream Analytics** | ストリーム処理（SQL風） |
| **Databricks** | Spark |
| **Power BI** | BI（非常に強力） |
| **Purview** | データガバナンス・カタログ |
| **Azure OpenAI Service** | OpenAIモデル（GPT等）をAzure上で |
| **Azure AI Foundry** | AI開発の統合ポータル |
| **Azure Machine Learning** | ML開発・学習・デプロイ |
| **Azure AI Search** | ベクトル検索（RAG用） |

**Azureの強みは「統合されていること」、AWSの強みは「各サービスが尖っていること」です。**

---

## ② AWS対応表

### データ分析

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **Synapse Analytics（統合ワークスペース）** | **相当物なし** — 以下の組み合わせ ⚠️⚠️ | — |
| Synapse 専用SQLプール | **Amazon Redshift** | [Redshift](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/welcome.html) |
| Synapse サーバーレスSQLプール | **Amazon Athena** ⭐ | [Athena](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/what-is.html) |
| Synapse Spark プール | **Amazon EMR** / Glue ETL | [EMR](https://docs.aws.amazon.com/ja_jp/emr/latest/ManagementGuide/emr-what-is-emr.html) |
| **Data Factory** | **AWS Glue**（ETL）+ **Step Functions**（オーケストレーション）⚠️ | [AWS Glue](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/what-is-glue.html) |
| Data Factory のコネクタ | Glue コネクタ / **AWS AppFlow**（SaaS連携） | [AppFlow](https://docs.aws.amazon.com/ja_jp/appflow/latest/userguide/what-is-appflow.html) |
| **Data Lake Storage Gen2** | **Amazon S3** + **Lake Formation**（権限管理） | [Lake Formation](https://docs.aws.amazon.com/ja_jp/lake-formation/latest/dg/what-is-lake-formation.html) |
| **Event Hubs** | **Kinesis Data Streams** / **Amazon MSK**（Kafka） | [Kinesis Data Streams](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/introduction.html) |
| Event Hubs Capture | **Amazon Data Firehose** | [Data Firehose](https://docs.aws.amazon.com/ja_jp/firehose/latest/dev/what-is-this-service.html) |
| **Stream Analytics** | **Managed Service for Apache Flink** | [Managed Flink](https://docs.aws.amazon.com/ja_jp/managed-flink/latest/java/what-is.html) |
| Azure Databricks | Databricks on AWS / EMR | — |
| HDInsight | **Amazon EMR** | 同上 |
| **Power BI** | **Amazon QuickSight** ⚠️ Power BI の方が高機能 | [QuickSight](https://docs.aws.amazon.com/ja_jp/quicksight/latest/user/welcome.html) |
| Purview（カタログ） | **AWS Glue Data Catalog** + Lake Formation | [Glue Data Catalog](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/catalog-and-crawler.html) |
| Purview（機密データ検出） | **Amazon Macie**（S3） | [Macie](https://docs.aws.amazon.com/ja_jp/macie/latest/user/what-is-macie.html) |
| Azure Data Explorer | **OpenSearch Service** / Athena | [OpenSearch](https://docs.aws.amazon.com/ja_jp/opensearch-service/latest/developerguide/what-is.html) |
| Cosmos DB 分析ストア | **Zero-ETL 統合**（Aurora/DynamoDB → Redshift） | [Zero-ETL](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/zero-etl-using.html) |

### AI / 機械学習

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **Azure OpenAI Service** | **Amazon Bedrock** ⚠️⚠️ 複数ベンダーのモデル | [Bedrock](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/what-is-bedrock.html) |
| Azure AI Foundry | Bedrock + SageMaker AI | — |
| **Azure Machine Learning** | **Amazon SageMaker AI** | [SageMaker AI](https://docs.aws.amazon.com/ja_jp/sagemaker/latest/dg/whatis.html) |
| **Azure AI Search**（ベクトル検索） | **OpenSearch Serverless** / Aurora pgvector / **Bedrock Knowledge Bases** | [Knowledge Bases](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-base.html) |
| Azure AI Document Intelligence | **Amazon Textract** | [Textract](https://docs.aws.amazon.com/ja_jp/textract/latest/dg/what-is.html) |
| Azure AI Vision | **Amazon Rekognition** | [Rekognition](https://docs.aws.amazon.com/ja_jp/rekognition/latest/dg/what-is.html) |
| Azure AI Speech (STT) | **Amazon Transcribe** | [Transcribe](https://docs.aws.amazon.com/ja_jp/transcribe/latest/dg/what-is.html) |
| Azure AI Speech (TTS) | **Amazon Polly** | [Polly](https://docs.aws.amazon.com/ja_jp/polly/latest/dg/what-is.html) |
| Azure AI Translator | **Amazon Translate** | [Translate](https://docs.aws.amazon.com/ja_jp/translate/latest/dg/what-is.html) |
| Azure AI Language | **Amazon Comprehend** | [Comprehend](https://docs.aws.amazon.com/ja_jp/comprehend/latest/dg/what-is.html) |
| Azure AI Content Safety | **Bedrock Guardrails** | [Guardrails](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/guardrails.html) |
| Copilot Studio | **Amazon Bedrock Agents** | [Bedrock Agents](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/agents.html) |
| Azure AI Search（エンタープライズ検索） | **Amazon Kendra** | [Kendra](https://docs.aws.amazon.com/ja_jp/kendra/latest/dg/what-is-kendra.html) |

Microsoft公式の逆引き: [データと人工知能（Azure と AWS）](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/data-ai)

---

## ③ 決定的な違い

### 違い1: Synapse に相当する「統合ワークスペース」が無い ★最大の違い

```
[ Azure ]                      [ AWS ]
                                ┌─ S3 ──────────────── データレイク（ストレージ）
                                ├─ Glue Data Catalog ─ メタデータカタログ
Synapse Analytics ─────────────┼─ Glue Crawler ─────── スキーマ自動検出
（1つのワークスペースに        ├─ Glue ETL ────────── Spark ベースの変換
 DWH + Serverless SQL +        ├─ Athena ──────────── サーバーレス SQL クエリ
 Spark + パイプライン）        ├─ Redshift ────────── DWH（専用クラスタ）
                                ├─ EMR ─────────────── Spark / Hadoop
                                ├─ Step Functions ──── オーケストレーション
                                └─ QuickSight ──────── BI
```

**Azureエンジニアが最も戸惑うのはここです。** Synapse Studio のような「1つのUIで全部やる」体験はAWSにはありません。各サービスのコンソールを行き来することになります。

**ただし、AWSの各サービスは個別には非常に強力です。** 特に S3 + Athena の組み合わせは、Synapse サーバーレスSQLプールより安価で高速なケースが多くあります。

### 違い2: レイクハウスの基本形 — S3 + Glue + Athena

**AWSのデータ分析の基本形はこれです。必ず押さえてください。**

```
[ データソース ]
  RDS / DynamoDB / アプリログ / SaaS
        │
        │ Glue ETL / DMS / Firehose / AppFlow
        ↓
[ Amazon S3 ]  ← データレイクの実体
  s3://datalake/raw/       … 生データ（JSON, CSV）
  s3://datalake/curated/   … 変換済み（★Parquet + パーティション）
        │
        │ Glue Crawler がスキーマを自動検出
        ↓
[ AWS Glue Data Catalog ]  ← メタデータ（テーブル定義）
        │
        ├─→ Amazon Athena       … SQLでアドホッククエリ（サーバーレス）
        ├─→ Amazon Redshift Spectrum … DWHから直接S3を参照
        ├─→ Amazon EMR / Glue ETL    … Spark で大規模処理
        └─→ Amazon QuickSight        … BI ダッシュボード
```

**Glue Data Catalog は Hive メタストア互換**で、Athena / EMR / Redshift Spectrum / Glue ETL のすべてから共有されます。Azure Purview のカタログ機能に近いですが、**Purviewがガバナンス寄りなのに対し、Glue Data Catalogは実際のクエリエンジンが参照する実働のメタストア**です。

### 違い3: Athena のコスト構造 ★設計を左右する

**Athena は「スキャンしたデータ量」で課金されます（$5/TB）。** クラスタ料金はゼロです。

これはAzure Synapse サーバーレスSQLプール（同じくスキャン量課金）と同じ考え方ですが、AWSでは**S3のデータ配置がそのままコストと性能を決めます**。

**コストと性能を10倍以上変える3つの施策:**

| 施策 | 効果 |
|---|---|
| **1. Parquet / ORC 形式にする** | 列指向 + 圧縮。**スキャン量が1/10以下になることも** |
| **2. パーティショニング** | `s3://bucket/table/year=2026/month=08/day=10/` |
| **3. 圧縮** | Snappy / GZIP |

```sql
-- ❌ CSVで全件スキャン: 1TB スキャン = $5
SELECT COUNT(*) FROM logs WHERE dt = '2026-08-10';

-- ✅ Parquet + パーティション: 100MB スキャン = $0.0005
SELECT COUNT(*) FROM logs WHERE year='2026' AND month='08' AND day='10';
```

**CTAS（Create Table As Select）でParquetに変換するのが定石です:**

```sql
CREATE TABLE curated_logs
WITH (
  format = 'PARQUET',
  parquet_compression = 'SNAPPY',
  partitioned_by = ARRAY['year', 'month', 'day'],
  external_location = 's3://datalake/curated/logs/'
) AS
SELECT ..., year, month, day FROM raw_logs;
```

**さらに Partition Projection を使うと、パーティションのメタデータ管理が不要になります**（大量パーティションでのクエリ計画が高速化）。
→ [パーティション射影](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/partition-projection.html)

→ [Athena のパフォーマンスチューニング](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/performance-tuning.html)

### 違い4: Athena と Redshift の使い分け

| | Amazon Athena | Amazon Redshift |
|---|---|---|
| モデル | **サーバーレス**（クラスタなし） | **クラスタ**（またはServerless） |
| 課金 | **スキャン量 $5/TB** | ノード時間（Serverless は RPU 秒） |
| データの場所 | **S3のまま** | Redshift管理のストレージ（+ Spectrum でS3も） |
| 得意 | アドホッククエリ、ログ分析、探索 | **繰り返し実行される高速なBIクエリ、大規模結合** |
| 同時実行 | サービス上限あり | ワークロード管理で制御 |
| Azure相当 | Synapse サーバーレスSQLプール | Synapse 専用SQLプール |

**判断の指針:**

```
たまにアドホックに分析する / ログ調査          → ⭐ Athena（クラスタ維持費ゼロ）
BIダッシュボードで毎日大量のクエリが走る       → Redshift
S3のデータを使いつつ高速性も欲しい             → Redshift Serverless + Spectrum
数TB〜PB規模で複雑な結合と集計                 → Redshift
```

**まず Athena で始めて、性能や同時実行が問題になったら Redshift を検討する**のが実務的です。

**Zero-ETL 統合** を使うと、Aurora / DynamoDB のデータをETLパイプラインなしで Redshift にほぼリアルタイム連携できます。Azure の Cosmos DB 分析ストア（HTAP）に相当する発想です。
→ [Zero-ETL 統合](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/zero-etl-using.html)

### 違い5: ストリーミング — Kinesis と Event Hubs

| | Azure Event Hubs | Kinesis Data Streams | Amazon MSK |
|---|---|---|---|
| 実体 | 独自（Kafka互換エンドポイントあり） | **AWS独自** | **フルマネージドApache Kafka** |
| スケール単位 | スループットユニット / パーティション | **シャード**（オンデマンドモードあり） | ブローカー数 + パーティション |
| データ保持 | 1〜90日 | **1日〜365日** |設定次第 |
| 順序保証 | パーティション内 | **シャード内** | パーティション内 |
| Kafka互換 | ○（Kafkaエンドポイント） | ❌ | ✅ **完全互換** |
| 用途 | 汎用 | AWS内で完結するストリーミング | Kafka資産がある場合 |

**選択の指針:**

```
Kafka の資産・知識がある                     → Amazon MSK（Serverless もある）
AWS内で完結、シンプルに始めたい               → Kinesis Data Streams（オンデマンドモード）
とにかくS3/Redshift/OpenSearchに流し込むだけ  → ⭐ Amazon Data Firehose（最も簡単）
AWSサービスのイベント連携                     → EventBridge（第4章）
```

**Amazon Data Firehose（旧 Kinesis Data Firehose）は非常に便利です。** コード不要で、ストリームデータを S3 / Redshift / OpenSearch に配信し、**途中でParquet変換・圧縮・パーティショニングまでやってくれます**。Event Hubs Capture の高機能版と考えてください。

```
アプリ → Firehose → [ Lambda で変換 ] → [ Parquet変換 ] → S3 (year=/month=/day=)
                                                              ↓
                                                     Glue Catalog → Athena
```

→ [Amazon Data Firehose](https://docs.aws.amazon.com/ja_jp/firehose/latest/dev/what-is-this-service.html)

### 違い6: Bedrock と Azure OpenAI Service ★AIの最重要ポイント

| | Azure OpenAI Service | Amazon Bedrock |
|---|---|---|
| **モデル** | **OpenAI のモデルのみ**（GPT-4o, o1 等） | **複数ベンダー** ⭐ Anthropic Claude / Meta Llama / Mistral / Cohere / AI21 / Amazon Nova / Stability AI |
| デプロイ | **デプロイメントを作成**（モデル×容量） | **モデルIDを指定してAPI呼び出し**（デプロイ不要） |
| 課金 | トークン従量 / PTU（プロビジョニング） | **トークン従量** / プロビジョンドスループット |
| リージョン | モデルごとに提供リージョンが違う | 同様（モデルごとに提供リージョンが異なる）|
| クロスリージョン | — | **クロスリージョン推論**（複数リージョンに自動振り分けでスループット向上） |
| ファインチューニング | ✅ | ✅（モデルによる） |
| RAG | Azure AI Search と統合 | **Knowledge Bases** |
| エージェント | Assistants API / Copilot Studio | **Bedrock Agents** |
| ガードレール | Azure AI Content Safety | **Bedrock Guardrails** |
| 評価 | Azure AI Foundry の評価 | **Bedrock Evaluations** |

**最大の違いは「モデルの選択肢」です。**

Azure OpenAI は OpenAI のモデルに特化していますが、**Bedrock は Anthropic の Claude をはじめ複数ベンダーのモデルを同じAPIで使い分けられます**。用途ごとに最適なモデル・価格帯を選べるのが利点です。

> **Claude は Bedrock で使える主要モデルの1つです。** Anthropic の最新モデル（Claude Opus 5 / Sonnet 5 / Haiku 4.5）はBedrock経由で利用できます。長文処理・コード生成・エージェント用途で採用されることが多いモデルです。

**もう1つの重要な違い: デプロイの概念が無い**

```
Azure OpenAI: リソース作成 → デプロイメント作成（モデル×TPM割当）→ デプロイメント名でAPI呼び出し
Bedrock:      モデルアクセスを有効化 → モデルIDを指定してAPI呼び出し（デプロイ不要）
```

Bedrockの方が始めるまでが速い一方、**モデルアクセスの有効化（コンソールでの申請）を忘れると `AccessDeniedException` になります**。これが最初のつまずきポイントです。

```bash
# 利用可能なモデル一覧
aws bedrock list-foundation-models --region ap-northeast-1 \
  --query 'modelSummaries[].{Id:modelId,Provider:providerName}' --output table
```

→ [Amazon Bedrock とは](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/what-is-bedrock.html)
→ [Bedrock でのモデルアクセス](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-access.html)

### 違い7: RAG の構成要素

| 要素 | Azure | AWS |
|---|---|---|
| ベクトルストア | Azure AI Search | **OpenSearch Serverless** / **Aurora PostgreSQL (pgvector)** / Pinecone / Redis |
| 埋め込みモデル | Azure OpenAI Embeddings | **Amazon Titan Embeddings** / Cohere Embed |
| チャンク分割・取り込み | 自作 or AI Search のインデクサー | **Bedrock Knowledge Bases**（S3から自動） |
| 生成 | Azure OpenAI | **Bedrock**（Claude 等） |
| オーケストレーション | Semantic Kernel / LangChain | **Bedrock Agents** / LangChain / Strands Agents |

**Bedrock Knowledge Bases** を使うと、「S3にドキュメントを置く → 自動でチャンク分割・埋め込み・ベクトルストア投入」までをマネージドでやってくれます。Azure AI Search のインデクサーに相当しますが、生成AIとの統合がより密です。

```
S3（PDF, Markdown, HTML）
     │ Knowledge Base が自動で取り込み
     ↓
チャンク分割 → 埋め込み（Titan Embeddings）→ OpenSearch Serverless
     ↓
RetrieveAndGenerate API 一発で「検索 + 生成」
```

→ [Bedrock Knowledge Bases](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-base.html)

### 違い8: QuickSight は Power BI ほど高機能ではない

**これはAWSの明確な弱点です。**

| | Power BI | Amazon QuickSight |
|---|---|---|
| 機能の豊富さ | ⭐⭐⭐ | ⭐⭐ |
| DAX相当の計算言語 | DAX（非常に強力） | 計算フィールド（機能は限定的） |
| デスクトップ開発 | Power BI Desktop（無料） | ❌ ブラウザのみ |
| 料金 | ユーザー単位 / 容量 | **セッション単位の従量課金**（閲覧者が多いと有利） |
| 埋め込み | ✅ | ✅ 得意 |
| ML統合 | ✅ | ✅ QuickSight Q（自然言語質問） |

**Power BI を使っていた組織がAWSに移る場合、QuickSightではなく Power BI をそのまま使い続ける（Athena/Redshiftにコネクタで接続）のが現実的な選択肢です。** Power BI は Athena / Redshift への公式コネクタを持っています。

---

## ④ 実務での設計判断

### 判断1: データ分析基盤の構成

**小〜中規模（まずここから）:**

```
アプリ/RDS → DMS/Firehose → S3 (raw)
                              │ Glue Crawler + Glue ETL
                              ↓
                           S3 (curated, Parquet + パーティション)
                              │ Glue Data Catalog
                              ↓
                           Athena ← QuickSight / Power BI
```

**コスト:** S3の保管料 + Athenaのスキャン量 + Glueのジョブ実行時間。**アイドル時のコストがほぼゼロ**なのが強みです。

**大規模 / BI要件が厳しい場合:**

```
                           S3 (curated)
                              │
                    ┌─────────┴──────────┐
                    ↓                     ↓
              Redshift（+ Spectrum）  EMR / Glue ETL
                    ↓
              QuickSight / Power BI
```

### 判断2: ETL ツールの選択

| ツール | 用途 |
|---|---|
| **AWS Glue ETL** | Spark ベース。大規模変換。**Glue Studio でGUIも可** |
| **Glue DataBrew** | ノーコードのデータ準備（Data Factory のマッピングデータフローに近い） |
| **AWS DMS** | DBからの継続的レプリケーション（CDC） |
| **Amazon Data Firehose** | ストリーミングデータのS3配信 + Parquet変換 |
| **AWS AppFlow** | SaaS（Salesforce, SAP等）からの取り込み |
| **Step Functions** | パイプラインのオーケストレーション |
| **Amazon MWAA** | マネージドApache Airflow（複雑なDAGが必要な場合） |

**Data Factory の「GUIでパイプラインを組む」体験に最も近いのは Glue Studio + Step Functions ですが、Data Factory ほど統合されていません。** 複雑なワークフローが必要なら MWAA（Airflow）を選ぶチームも多いです。

### 判断3: 生成AIアプリの構成

```
[ ユーザー ]
     │
API Gateway → Lambda
                 │
                 ├─→ Bedrock (Claude 等)         … 生成
                 ├─→ Bedrock Knowledge Bases     … RAG（S3のドキュメントを検索）
                 ├─→ Bedrock Guardrails          … 有害コンテンツ・PII のフィルタ
                 └─→ DynamoDB                    … 会話履歴
```

**必ず設定すべきこと:**

| 項目 | 理由 |
|---|---|
| **Bedrock Guardrails** | 有害コンテンツ、PII、拒否トピックのフィルタ。Azure AI Content Safety 相当 |
| **モデル呼び出しログ** | CloudWatch Logs / S3 への記録。監査とデバッグに必須 |
| **IAMで `bedrock:InvokeModel` を最小権限に** | モデルIDまで絞る |
| **コスト監視** | トークン課金なので、暴走すると請求が跳ねる。Budgets必須 |
| **クロスリージョン推論** | スループット向上と可用性 |

```bash
# モデル呼び出しログを有効化
aws bedrock put-model-invocation-logging-configuration \
  --logging-config '{
    "cloudWatchConfig": {
      "logGroupName": "/aws/bedrock/invocations",
      "roleArn": "arn:aws:iam::123456789012:role/BedrockLoggingRole"
    },
    "textDataDeliveryEnabled": true
  }'
```

### 判断4: データガバナンス

| 要件 | AWS |
|---|---|
| データカタログ | **Glue Data Catalog** |
| きめ細かいアクセス制御（列・行レベル） | **AWS Lake Formation** |
| 機密データの検出 | **Amazon Macie** |
| データ品質チェック | **Glue Data Quality** |
| データ系統 (Lineage) | 限定的（DataZone / SageMaker Catalog） |

**Lake Formation は Azure Purview のアクセス制御部分に相当します。** S3上のデータに対して、テーブル/列/行レベルの権限をIAMより細かく設定できます。データレイクを複数チームで共有するなら必須です。

→ [AWS Lake Formation](https://docs.aws.amazon.com/ja_jp/lake-formation/latest/dg/what-is-lake-formation.html)

---

## ⑤ ハンズオン

### 実習1: S3 + Glue + Athena でレイクハウスを作る

**ステップ1: サンプルデータをS3に置く**

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
BUCKET="study-datalake-$ACCOUNT_ID"

aws s3 mb s3://$BUCKET

# パーティション構造でJSONを配置
cat > events.json <<'EOF'
{"userId":"u001","event":"page_view","path":"/home","latencyMs":120,"ts":"2026-08-10T10:00:00Z"}
{"userId":"u002","event":"click","path":"/products","latencyMs":85,"ts":"2026-08-10T10:01:00Z"}
{"userId":"u001","event":"purchase","path":"/checkout","latencyMs":450,"ts":"2026-08-10T10:05:00Z"}
{"userId":"u003","event":"page_view","path":"/home","latencyMs":95,"ts":"2026-08-10T10:07:00Z"}
EOF

aws s3 cp events.json s3://$BUCKET/raw/events/year=2026/month=08/day=10/
```

**ステップ2: Glue Crawler でスキーマを自動検出**

```bash
# Crawler 用のIAMロール
cat > glue-trust.json <<'EOF'
{"Version":"2012-10-17","Statement":[{"Effect":"Allow",
"Principal":{"Service":"glue.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF

aws iam create-role --role-name StudyGlueRole \
  --assume-role-policy-document file://glue-trust.json

aws iam attach-role-policy --role-name StudyGlueRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSGlueServiceRole

aws iam put-role-policy --role-name StudyGlueRole --policy-name S3Access \
  --policy-document "{\"Version\":\"2012-10-17\",\"Statement\":[{\"Effect\":\"Allow\",
   \"Action\":[\"s3:GetObject\",\"s3:PutObject\",\"s3:ListBucket\"],
   \"Resource\":[\"arn:aws:s3:::$BUCKET\",\"arn:aws:s3:::$BUCKET/*\"]}]}"

# データベース（論理的なグループ）
aws glue create-database --database-input Name=study_datalake

# Crawler
aws glue create-crawler --name study-events-crawler \
  --role StudyGlueRole \
  --database-name study_datalake \
  --targets "{\"S3Targets\":[{\"Path\":\"s3://$BUCKET/raw/events/\"}]}"

aws glue start-crawler --name study-events-crawler
```

数分待ってから:

```bash
aws glue get-tables --database-name study_datalake \
  --query 'TableList[].{Name:Name,Columns:StorageDescriptor.Columns[].Name,Partitions:PartitionKeys[].Name}'
```

**スキーマとパーティションキー（year/month/day）が自動検出されている**ことを確認してください。Azure Purview のスキャンに相当します。

**ステップ3: Athena でクエリする**

```bash
# クエリ結果の出力先を設定
aws athena start-query-execution \
  --query-string "SELECT event, COUNT(*) AS cnt, AVG(latencyms) AS avg_latency
                  FROM study_datalake.events
                  WHERE year='2026' AND month='08' AND day='10'
                  GROUP BY event ORDER BY cnt DESC" \
  --result-configuration "OutputLocation=s3://$BUCKET/athena-results/" \
  --query QueryExecutionId --output text
```

```bash
QID=<上で返ったID>
aws athena get-query-execution --query-execution-id $QID \
  --query 'QueryExecution.{State:Status.State,ScannedBytes:Statistics.DataScannedInBytes}'

aws athena get-query-results --query-execution-id $QID \
  --query 'ResultSet.Rows[].Data[].VarCharValue'
```

**`DataScannedInBytes` を必ず確認してください。** これが課金額の元になります。

**ステップ4: Parquet に変換してスキャン量を比較する（重要）**

Athena で CTAS を実行:

```sql
CREATE TABLE study_datalake.events_parquet
WITH (
  format = 'PARQUET',
  parquet_compression = 'SNAPPY',
  partitioned_by = ARRAY['year', 'month', 'day'],
  external_location = 's3://study-datalake-XXXXX/curated/events/'
) AS
SELECT userid, event, path, latencyms, ts, year, month, day
FROM study_datalake.events;
```

同じクエリを `events` と `events_parquet` に対して実行し、**`DataScannedInBytes` を比較してください。** 実データ量が大きいほど差が開きます（実務では10倍以上の差になります）。

### 実習2: Firehose でストリーミングデータをS3に流す

```bash
# Firehose 用ロールは省略（コンソールで作るのが早い）
aws firehose create-delivery-stream \
  --delivery-stream-name study-stream \
  --delivery-stream-type DirectPut \
  --extended-s3-destination-configuration "{
    \"RoleARN\": \"arn:aws:iam::$ACCOUNT_ID:role/FirehoseRole\",
    \"BucketARN\": \"arn:aws:s3:::$BUCKET\",
    \"Prefix\": \"stream/year=!{timestamp:yyyy}/month=!{timestamp:MM}/day=!{timestamp:dd}/\",
    \"ErrorOutputPrefix\": \"stream-errors/\",
    \"BufferingHints\": {\"SizeInMBs\": 5, \"IntervalInSeconds\": 60},
    \"CompressionFormat\": \"GZIP\"
  }"

# データを流す
aws firehose put-record --delivery-stream-name study-stream \
  --record '{"Data":"{\"userId\":\"u004\",\"event\":\"page_view\"}\n"}'
```

**`!{timestamp:yyyy}` の記法で自動的にパーティション構造のパスに配置されます。** Event Hubs Capture より柔軟です。

### 実習3: Bedrock でモデルを呼び出す

**まずコンソールでモデルアクセスを有効化してください**（[Bedrock コンソール](https://console.aws.amazon.com/bedrock/) → モデルアクセス）。これを忘れると `AccessDeniedException` になります。

```bash
# 利用可能なモデルを確認
aws bedrock list-foundation-models --region ap-northeast-1 \
  --query 'modelSummaries[?contains(modelId, `claude`)].{Id:modelId,Name:modelName}' \
  --output table
```

**Converse API（推奨）** — モデルによらず統一的なインターフェースで呼び出せます。

```bash
aws bedrock-runtime converse \
  --region ap-northeast-1 \
  --model-id "apac.anthropic.claude-sonnet-4-5-20250929-v1:0" \
  --messages '[{"role":"user","content":[{"text":"AWSとAzureのIAMの設計思想の違いを3行で説明して"}]}]' \
  --inference-config '{"maxTokens":500,"temperature":0.3}' \
  --query 'output.message.content[0].text' --output text
```

> モデルIDはリージョンとモデルのバージョンによって変わります。**必ず `list-foundation-models`（およびクロスリージョン推論プロファイルなら `list-inference-profiles`）で実際に使えるIDを確認してから指定してください。**

**Converse API と InvokeModel API の違い:**

| | InvokeModel | **Converse** |
|---|---|---|
| リクエスト形式 | **モデルごとに違う** | **統一** ⭐ |
| モデル切り替え | ボディの書き換えが必要 | **モデルIDを変えるだけ** |
| ツール使用 (Function Calling) | モデル依存 | 統一インターフェース |

**新規開発では Converse API を使ってください。** モデルを乗り換えやすくなります。

→ [Converse API](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/conversation-inference.html)

### 実習4: Bedrock Knowledge Bases で RAG を試す

コンソールから作るのが最も早いです（[Bedrock コンソール](https://console.aws.amazon.com/bedrock/) → ナレッジベース）。

```
1. S3にドキュメント（PDF, Markdown）をアップロード
2. ナレッジベースを作成
     - データソース: そのS3バケット
     - 埋め込みモデル: Amazon Titan Embeddings
     - ベクトルストア: OpenSearch Serverless（自動作成）
3. 同期（チャンク分割 + 埋め込み + インデックス作成が自動実行される）
4. テスト
```

```bash
aws bedrock-agent-runtime retrieve-and-generate \
  --input '{"text":"社内規定における経費精算の期限は？"}' \
  --retrieve-and-generate-configuration '{
    "type": "KNOWLEDGE_BASE",
    "knowledgeBaseConfiguration": {
      "knowledgeBaseId": "XXXXXXXXXX",
      "modelArn": "arn:aws:bedrock:ap-northeast-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0"
    }
  }'
```

**「検索 + 生成」がAPI一発で完結します。** Azure AI Search + Azure OpenAI を自分で繋ぐより手数が少ないのが利点です。

### 実習5: Bedrock Guardrails を設定する

```bash
aws bedrock create-guardrail \
  --name study-guardrail \
  --blocked-input-messaging "この質問にはお答えできません。" \
  --blocked-outputs-messaging "回答を生成できませんでした。" \
  --content-policy-config '{
    "filtersConfig": [
      {"type":"HATE","inputStrength":"HIGH","outputStrength":"HIGH"},
      {"type":"VIOLENCE","inputStrength":"HIGH","outputStrength":"HIGH"},
      {"type":"PROMPT_ATTACK","inputStrength":"HIGH","outputStrength":"NONE"}
    ]
  }' \
  --sensitive-information-policy-config '{
    "piiEntitiesConfig": [
      {"type":"EMAIL","action":"ANONYMIZE"},
      {"type":"CREDIT_DEBIT_CARD_NUMBER","action":"BLOCK"}
    ]
  }'
```

Azure AI Content Safety に相当します。**生成AIを本番投入する際は必須と考えてください。**

### 片付け

```bash
aws glue delete-crawler --name study-events-crawler
aws glue delete-database --name study_datalake
aws firehose delete-delivery-stream --delivery-stream-name study-stream
aws s3 rb s3://$BUCKET --force
aws iam delete-role-policy --role-name StudyGlueRole --policy-name S3Access
aws iam detach-role-policy --role-name StudyGlueRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSGlueServiceRole
aws iam delete-role --role-name StudyGlueRole
```

> **Knowledge Bases を作った場合、OpenSearch Serverless のコレクションが残ると課金が続きます（月$100以上になりうる）。** 必ず削除してください。

---

## ⑥ リンク

**AWS公式（データ分析）**
- [Amazon Athena とは](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/what-is.html)
- [Athena のパフォーマンスチューニング](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/performance-tuning.html) — **コストに直結。必読**
- [パーティション射影](https://docs.aws.amazon.com/ja_jp/athena/latest/ug/partition-projection.html)
- [AWS Glue とは](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/what-is-glue.html)
- [Glue Data Catalog](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/catalog-and-crawler.html)
- [Amazon Redshift とは](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/welcome.html)
- [Redshift Zero-ETL 統合](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/zero-etl-using.html)
- [Kinesis Data Streams](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/introduction.html)
- [Amazon Data Firehose](https://docs.aws.amazon.com/ja_jp/firehose/latest/dev/what-is-this-service.html)
- [Amazon MSK](https://docs.aws.amazon.com/ja_jp/msk/latest/developerguide/what-is-msk.html)
- [Amazon EMR](https://docs.aws.amazon.com/ja_jp/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [AWS Lake Formation](https://docs.aws.amazon.com/ja_jp/lake-formation/latest/dg/what-is-lake-formation.html)
- [Amazon QuickSight](https://docs.aws.amazon.com/ja_jp/quicksight/latest/user/welcome.html)

**AWS公式（AI）**
- [Amazon Bedrock とは](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/what-is-bedrock.html)
- [Bedrock でのモデルアクセス](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/model-access.html) — **最初のつまずきポイント**
- [Converse API](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/conversation-inference.html) — **新規開発ではこれを使う**
- [Bedrock Knowledge Bases](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-base.html)
- [Bedrock Agents](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/agents.html)
- [Bedrock Guardrails](https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/guardrails.html)
- [Amazon SageMaker AI](https://docs.aws.amazon.com/ja_jp/sagemaker/latest/dg/whatis.html)
- [Amazon Textract](https://docs.aws.amazon.com/ja_jp/textract/latest/dg/what-is.html) / [Rekognition](https://docs.aws.amazon.com/ja_jp/rekognition/latest/dg/what-is.html) / [Comprehend](https://docs.aws.amazon.com/ja_jp/comprehend/latest/dg/what-is.html)

**学習リソース**
- [AWS 分析ワークショップ](https://catalog.workshops.aws/) — 「analytics」で検索
- [Amazon Bedrock ワークショップ](https://catalog.workshops.aws/amazon-bedrock/ja-JP) — **日本語のハンズオン**
- [AWS ビッグデータブログ](https://aws.amazon.com/jp/blogs/big-data/)
- [AWS Black Belt: 分析サービス / 生成AI](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)

**Microsoft公式（逆引き）**
- [データと人工知能（Azure と AWS）](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/data-ai)

---

## ⑦ 理解度チェック

1. Azure Synapse Analytics に相当するAWSサービスは何ですか。1つで答えられない理由を説明してください。

2. Synapse サーバーレスSQLプールに相当するのは何ですか。専用SQLプールは何ですか。

3. Athenaのクエリが高額になりました。まず何をしますか（3点）。

4. S3にログを蓄積しています。パーティション構造をどう設計しますか。なぜですか。

5. Azure Event Hubs から AWS に移行します。3つの選択肢と、それぞれを選ぶ場面を述べてください。

6. Azure OpenAI Service と Amazon Bedrock の最大の違いは何ですか。「デプロイメント」の扱いはどう違いますか。

7. Bedrock で `AccessDeniedException` が出ました。IAMポリシーは正しく設定されています。何を確認しますか。

8. Bedrock で複数のモデルを試して比較したい。API の選び方で何を推奨しますか。

9. Azure AI Search + Azure OpenAI で RAG を組んでいました。AWSで同じことをする最短の方法は何ですか。

10. Power BI を全社で使っています。AWSに移行する際、QuickSightに乗り換えるべきですか。

<details>
<summary>解答の要点</summary>

1. **1つのサービスでは対応しない**。Synapse は DWH + サーバーレスSQL + Spark + パイプラインを1つのワークスペースに統合しているが、AWSでは **Redshift（DWH）+ Athena（サーバーレスSQL）+ EMR/Glue ETL（Spark）+ Step Functions/MWAA（オーケストレーション）+ Glue Data Catalog（メタデータ）** の組み合わせになる。
2. サーバーレスSQLプール → **Amazon Athena**。専用SQLプール → **Amazon Redshift**。
3. ① データを **Parquet 形式**に変換する（列指向 + 圧縮でスキャン量が激減）② **パーティショニング**してクエリで絞る ③ `SELECT *` をやめて必要な列だけ選ぶ。加えて Partition Projection の導入。
4. `s3://bucket/table/year=YYYY/month=MM/day=DD/` のようにHive形式で日付パーティションを切る。Athenaは**スキャンしたデータ量で課金される**ため、`WHERE year='2026' AND month='08'` で絞ることで読み込むS3オブジェクトを限定でき、コストと実行時間の両方が劇的に下がるから。
5. ① **Amazon MSK** — Kafka資産・知識がある場合（完全互換）② **Kinesis Data Streams** — AWS内で完結、シンプルに始めたい場合（オンデマンドモードあり）③ **Amazon Data Firehose** — 単にS3/Redshift/OpenSearchに流し込むだけならコード不要で最も簡単（Parquet変換とパーティショニングも自動）。
6. 最大の違いは**モデルの選択肢**。Azure OpenAI は OpenAI のモデルのみだが、**Bedrock は Anthropic Claude / Meta Llama / Mistral / Cohere / Amazon Nova 等の複数ベンダーのモデルを同じAPIで使える**。デプロイメントについては、Azure OpenAI は「モデル × 容量」のデプロイメントを作成してその名前で呼ぶが、**Bedrock はデプロイ不要でモデルIDを直接指定して呼ぶ**。
7. **Bedrock コンソールでの「モデルアクセス」の有効化**。IAM権限とは別に、アカウント単位・モデル単位でアクセスを有効化する必要がある。加えて、そのモデルが指定リージョンで提供されているか、クロスリージョン推論プロファイルのIDが必要でないかも確認。
8. **Converse API** を使う。InvokeModel はモデルごとにリクエスト/レスポンスの形式が異なるが、Converse は統一インターフェースなので**モデルIDを差し替えるだけで比較できる**。ツール使用（Function Calling）も統一的に扱える。
9. **Bedrock Knowledge Bases**。S3にドキュメントを置いてナレッジベースを作成すれば、チャンク分割・埋め込み（Titan Embeddings）・ベクトルストア（OpenSearch Serverless）への投入が自動化され、`RetrieveAndGenerate` API 一発で「検索 + 生成」が完結する。
10. **必ずしも乗り換える必要はない**。QuickSight は Power BI ほど高機能ではなく（DAX相当が弱い、デスクトップ開発ツールが無い）、既存のレポート資産と社内スキルを捨てることになる。**Power BI は Athena / Redshift への公式コネクタを持っている**ので、データ基盤だけAWSに移し、BI層はPower BIを維持するのが現実的。閲覧者が非常に多くライセンスコストが問題な場合はQuickSightのセッション課金が有利になることもある。

</details>

---

前章: [第12章 ハンズオン](../12-hands-on/) / 付録: [公式リンク集](../appendix/links.md)
