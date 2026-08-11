# 第6章 データベース

**所要時間: 約6時間**

Azure SQL Database に慣れていると、RDS の「PaaS度の低さ」に驚きます。逆に Aurora と DynamoDB は AWS の強い武器です。

## この章のゴール

- [ ] RDS と Azure SQL Database の抽象度の違いを説明できる
- [ ] Aurora が通常のRDSと何が違うか説明できる
- [ ] RDS Multi-AZ（インスタンス構成 / クラスター構成）を使い分けられる
- [ ] DynamoDB と Cosmos DB の違いを説明できる
- [ ] DynamoDB のパーティションキー設計ができる
- [ ] Lambda + RDS で RDS Proxy が必要な理由を説明できる

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| **Azure SQL Database** | 抽象度が高い。DTU/vCoreモデル、サーバーレス、Hyperscale、自動チューニング、自動バックアップ、**インスタンスという概念が薄い** |
| SQL Managed Instance | オンプレSQL Serverとの互換性を保ったPaaS |
| Azure Database for MySQL / PostgreSQL | Flexible Server。ゾーン冗長HA |
| **Cosmos DB** | マルチモデル（NoSQL/MongoDB/Cassandra/Gremlin/Table）、**5つの整合性レベル**、マルチリージョン書き込み、RU（Request Unit）課金 |
| Azure Cache for Redis | マネージドRedis |
| Synapse Analytics | DWH |

**特に Azure SQL Database の「サーバーインスタンスをあまり意識しない」体験に慣れていると、RDSは一段階レイヤーが低く感じられます。**

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Azure SQL Database | **RDS for SQL Server** / Aurora ⚠️ | [Amazon RDS とは](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Welcome.html) |
| SQL Managed Instance | RDS Custom for SQL Server | [RDS Custom](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/rds-custom.html) |
| Azure Database for MySQL/PostgreSQL | **RDS for MySQL/PostgreSQL** | [RDS](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Welcome.html) |
| （AWS独自の高性能版） | **Amazon Aurora** ⭐ | [Amazon Aurora](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html) |
| Azure SQL サーバーレス | **Aurora Serverless v2** | [Aurora Serverless v2](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html) |
| **Cosmos DB (NoSQL API)** | **Amazon DynamoDB** ⚠️⚠️ | [DynamoDB](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Introduction.html) |
| Cosmos DB for MongoDB | Amazon DocumentDB | [DocumentDB](https://docs.aws.amazon.com/ja_jp/documentdb/latest/developerguide/what-is.html) |
| Cosmos DB for Cassandra | Amazon Keyspaces | [Keyspaces](https://docs.aws.amazon.com/ja_jp/keyspaces/latest/devguide/what-is-keyspaces.html) |
| Cosmos DB for Gremlin | Amazon Neptune | [Neptune](https://docs.aws.amazon.com/ja_jp/neptune/latest/userguide/intro.html) |
| Azure Table Storage | DynamoDB | 同上 |
| **Azure Cache for Redis** | **Amazon ElastiCache** (Valkey/Redis OSS/Memcached) | [ElastiCache](https://docs.aws.amazon.com/ja_jp/AmazonElastiCache/latest/dg/WhatIs.html) |
| Synapse (専用SQLプール) | **Amazon Redshift** | [Redshift](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/welcome.html) |
| Azure Database Migration Service | **AWS DMS** | [AWS DMS](https://docs.aws.amazon.com/ja_jp/dms/latest/userguide/Welcome.html) |
| Azure Data Studio / クエリエディタ | RDS Query Editor / **Aurora Data API** | [Data API](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/data-api.html) |
| （接続プーリング） | **Amazon RDS Proxy** ⚠️ | [RDS Proxy](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/rds-proxy.html) |
| Azure Cosmos DB 分析ストア | DynamoDB → S3 エクスポート / Zero-ETL | [Zero-ETL](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/zero-etl-using.html) |

---

## ③ 決定的な違い

### 違い1: RDS は Azure SQL Database より抽象度が低い ★最初の戸惑い

| | Azure SQL Database | Amazon RDS |
|---|---|---|
| 単位 | **データベース**（サーバーは論理的な入れ物） | **DBインスタンス**（EC2に近い。インスタンスクラスを選ぶ） |
| サイジング | DTU または vCore | **インスタンスクラス** (`db.r6g.large` 等) + ストレージ |
| スケール | オンラインでvCore変更 | **インスタンスクラス変更 = 再起動を伴う**（Multi-AZならフェイルオーバーで短縮） |
| ストレージ | 自動拡張 | **自動拡張は設定が必要**（Storage Autoscaling） |
| 自動チューニング | ✅ インデックス推奨・自動適用 | ❌ **相当機能なし**（Performance Insights で分析は可能） |
| バックアップ | 自動、PITR 最大35日 | 自動、**PITR 最大35日**（同じ） |
| メンテナンス | Microsoftが実施 | **メンテナンスウィンドウで自動、またはユーザーが適用** |
| 高可用性 | ゾーン冗長を選ぶだけ | **Multi-AZ を明示的に有効化** |

**要するに、RDSは「マネージドなDBサーバー」であって、Azure SQL Databaseのような「マネージドなデータベース」ではありません。** インスタンスサイズ、ストレージ、パラメータグループ（`my.cnf` 相当）を自分で管理します。

**パラメータグループ**という概念は特にAzureに無いものです。

| RDSの概念 | 説明 | Azure相当 |
|---|---|---|
| **DBパラメータグループ** | DBエンジンの設定（`max_connections` 等） | サーバーパラメータ |
| **DBオプショングループ** | 追加機能の有効化（Oracle/SQL Server） | — |
| **DBサブネットグループ** | どのサブネットに配置するか | VNet統合 |

→ [DBパラメータグループ](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/USER_WorkingWithDBInstanceParamGroups.html)

### 違い2: Aurora — AWS独自の強力な選択肢 ★必ず押さえる

Auroraは MySQL / PostgreSQL 互換ですが、**ストレージ層をAWSが独自実装した別物**です。Azureに直接の対応物がありません。

```
[ 通常のRDS ]                    [ Aurora ]
                                  ライター  リーダー  リーダー
  プライマリ ──同期レプリケーション→ スタンバイ    │       │        │
     │                                  └───────┴────────┘
   EBSボリューム                                   │
                                    ┌──────────────┴───────────────┐
                                    │  共有分散ストレージ層          │
                                    │  データを6分割して3AZに複製    │
                                    │  （4/6で書き込み、3/6で読み取り）│
                                    └──────────────────────────────┘
```

| | RDS (MySQL/PostgreSQL) | Aurora |
|---|---|---|
| ストレージ | EBS（インスタンスに紐づく） | **共有分散ストレージ（3AZ × 2 = 6コピー）** |
| 容量 | 事前確保（最大64TB） | **自動拡張（最大128TB）** |
| リードレプリカ | 非同期レプリケーション、遅延あり | **同一ストレージを参照、遅延は通常10ms未満**、最大15台 |
| フェイルオーバー | 60秒〜120秒 | **通常30秒未満** |
| バックアップ | スナップショット | 継続的にS3へ、**性能影響なし** |
| 性能 | — | MySQL比 最大5倍、PostgreSQL比 最大3倍（AWS公称） |
| 価格 | 安い | **インスタンス単価が約20%高い** + I/O課金 |

**実務での判断:**
- 本番の RDBMS → **Aurora を第一候補に**。可用性とスケーラビリティが明確に上
- 開発環境、小規模、コスト最優先 → RDS
- Aurora I/O-Optimized を選ぶと I/O課金が無くなり、I/Oの多いワークロードでは総額が安くなる

**Aurora Serverless v2** は Azure SQL のサーバーレス層に相当します。ACU (Aurora Capacity Unit) 単位で0.5〜256まで秒単位でスケールします。開発環境や負荷が読めないワークロードに適します。

→ [Amazon Aurora とは](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)

### 違い3: Multi-AZ には2種類ある ★間違えやすい

| | Multi-AZ **DBインスタンス** | Multi-AZ **DBクラスター** |
|---|---|---|
| 構成 | プライマリ 1 + **スタンバイ 1（読み取り不可）** | ライター 1 + **読み取り可能なスタンバイ 2** |
| AZ数 | 2 | **3** |
| スタンバイの活用 | ❌ 待機のみ（コストが無駄に見える） | ✅ 読み取りクエリを流せる |
| フェイルオーバー | 60〜120秒 | **35秒以内** |
| 対応エンジン | 全て | MySQL / PostgreSQL |

**Multi-AZ DBインスタンスのスタンバイは読み取りにも使えません。** Azureの「読み取り可能なセカンダリ」に慣れていると驚く点です。読み取りをスケールしたい場合は**リードレプリカを別途作る**必要があります。

```
[ 可用性のため ]  Multi-AZ           （スタンバイは読めない）
[ 読み取り拡張 ]  リードレプリカ      （非同期、遅延あり、自動フェイルオーバーしない）
```

Auroraならライター1 + リーダー複数で両方が同時に満たされます。**これがAuroraを勧める最大の理由の1つです。**

→ [Multi-AZ 配置](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

### 違い4: DynamoDB と Cosmos DB の違い ★設計思想が違う

名前の対応は「Cosmos DB ⇔ DynamoDB」ですが、**中身はかなり違います**。

| | Azure Cosmos DB | Amazon DynamoDB |
|---|---|---|
| API | NoSQL / MongoDB / Cassandra / Gremlin / Table の**マルチモデル** | **独自APIのみ** |
| 整合性 | **5レベル**（Strong / Bounded Staleness / Session / Consistent Prefix / Eventual） | **2つのみ**（結果整合性 / 強い整合性） |
| 課金 | RU/s（プロビジョニング / サーバーレス / 自動スケール） | **RCU/WCU**（プロビジョニング / **オンデマンド**） |
| インデックス | **デフォルトで全プロパティに自動インデックス** | **明示的にGSI/LSIを作る** ⚠️ |
| クエリ | SQL風のクエリ言語 | **キーによるアクセスが基本**。Scanは非推奨 |
| マルチリージョン書き込み | ✅ ネイティブ | **グローバルテーブル**（マルチリージョン、マルチアクティブ） |
| パーティション | パーティションキー | **パーティションキー + ソートキー** |

**最大の違いは「インデックス」です。**

Cosmos DBは全プロパティに自動でインデックスが張られるので、どんなクエリもそこそこ動きます。DynamoDBは**アクセスパターンを先に決めて、それに合わせてテーブルとインデックスを設計する**必要があります。

```
[ RDBMS / Cosmos DB の思考 ]     [ DynamoDB の思考 ]
1. データモデルを正規化する        1. アクセスパターンを全部洗い出す
2. テーブルを作る                  2. それを満たすキー設計を考える
3. あとからクエリを書く            3. テーブルを作る
                                   ※ あとから新しいクエリが必要になったら
                                     GSIを追加するか、設計をやり直す
```

**これはDynamoDBを使う上で最も重要な心構えです。** 「とりあえずDynamoDB」でRDBMS的な設計をすると必ず破綻します。

#### パーティションキー設計

```
テーブル: Orders
  パーティションキー (PK): CustomerId     ← どのパーティションに置くか決まる
  ソートキー (SK):        OrderDate#OrderId ← 同一PK内でのソート・範囲検索

Query: PK = "CUST#123" AND SK BEGINS_WITH "2026-08"   ← 効率的
Scan:  全件走査してフィルタ                              ← 遅い・高い・避ける
```

**ホットパーティション問題:** パーティションキーの値が偏ると、特定パーティションにアクセスが集中してスロットリングされます。Cosmos DBにも同じ問題がありますが、DynamoDBの方がシビアです。

- ❌ PK = `Status`（値が数種類しかない）
- ✅ PK = `CustomerId`（値が分散する）
- ✅ PK = `Date#ShardId`（人工的に分散させる）

→ [DynamoDB のベストプラクティス](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/best-practices.html)
→ [パーティションキーの設計](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/bp-partition-key-design.html)

#### GSI と LSI

| | GSI (グローバルセカンダリインデックス) | LSI (ローカルセカンダリインデックス) |
|---|---|---|
| PK | **変更できる** | **テーブルと同じ** |
| 作成タイミング | いつでも追加/削除可能 | **テーブル作成時のみ** ⚠️ |
| 整合性 | 結果整合性のみ | 強い整合性も可 |
| 容量 | 独立したRCU/WCU | テーブルと共有 |

**実務ではほぼGSIを使います。** LSIはテーブル作成後に追加できないため、設計変更に耐えられません。

#### オンデマンド課金を使う

DynamoDBの課金モードは2つです。

| | プロビジョニング済み | **オンデマンド** |
|---|---|---|
| 課金 | RCU/WCU を事前確保 | **リクエスト数に応じた従量課金** |
| スロットリング | 上限超過で発生 | 実質なし（急激なスパイクを除く） |
| 単価 | 安い | 約6〜7倍高い |
| 向き | 負荷が安定・予測可能 | ⭐ **負荷が読めない、開発環境、スパイクあり** |

**まずオンデマンドで始めて、パターンが見えたらプロビジョニング + Auto Scalingに切り替える**のが実務の定石です。

### 違い5: Lambda から RDS に繋ぐ問題（RDS Proxy）★重要

第4章で触れましたが、ここで詳しく扱います。

**問題:** Lambda は 1実行環境 = 1リクエストなので、同時実行数が増えるとその数だけDBコネクションが張られます。RDSの `max_connections` はインスタンスクラスに比例するため、`db.t3.medium` では数百程度しかありません。

```
Lambda 同時実行 500  →  DB接続 500  →  max_connections 超過 → 全体が落ちる
```

**解決策: Amazon RDS Proxy**

```
Lambda ×500 → RDS Proxy（コネクションプール） → RDS（実接続は数十）
```

Azure Functions では1インスタンスが複数リクエストを処理するためプール共有が効き、この問題は起きにくいものでした。**AWSでLambda + RDSを組む場合、RDS Proxyはほぼ必須と考えてください。**

RDS Proxy の追加効果:
- Secrets Manager と統合し、**アプリがDBパスワードを持たなくて済む**
- フェイルオーバー時間を最大66%短縮

→ [Amazon RDS Proxy](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/rds-proxy.html)

**代替案:** サーバーレスアーキテクチャなら、そもそも DynamoDB（HTTPベースでコネクションレス）や Aurora Data API を選ぶ方が素直です。

### 違い6: IAM データベース認証

AWSでは、DBパスワードの代わりに**IAM認証**でRDS/Auroraに接続できます。Azureの「Entra ID認証でAzure SQLに接続」に相当します。

```bash
TOKEN=$(aws rds generate-db-auth-token \
  --hostname mydb.xxxxx.ap-northeast-1.rds.amazonaws.com \
  --port 3306 --username iam_user)

mysql -h mydb.xxxxx.ap-northeast-1.rds.amazonaws.com -u iam_user --password=$TOKEN
```

トークンは15分間有効です。**パスワードをどこにも保存しなくて済む**のが利点ですが、接続レート制限があるため大量接続には向きません（RDS Proxyと組み合わせるのが定石）。

→ [IAM データベース認証](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)

### 違い7: ElastiCache のエンジン

Azure Cache for Redis に対し、AWSは3つのエンジンから選びます。

| エンジン | 説明 |
|---|---|
| **Valkey** | ⭐ Redis のオープンソースフォーク。**ElastiCache Serverless では最安**。新規はこれを推奨 |
| Redis OSS | 従来のRedis |
| Memcached | シンプルなキャッシュ。永続化・レプリケーションなし |

**ElastiCache Serverless** は容量計画不要で、Azure Cache for Redis の Enterprise 自動スケールに近い体験を提供します。

→ [ElastiCache とは](https://docs.aws.amazon.com/ja_jp/AmazonElastiCache/latest/dg/WhatIs.html)

---

## ④ 実務での設計判断

### 判断1: どのデータベースを選ぶか

```
リレーショナルが必要？
├ Yes
│  ├ 本番・高可用性・スケール重視 → ⭐ Aurora (MySQL/PostgreSQL互換)
│  ├ 負荷が読めない / 開発環境      → Aurora Serverless v2
│  ├ SQL Server / Oracle が必要     → RDS for SQL Server / Oracle
│  └ 小規模・コスト最優先           → RDS for MySQL/PostgreSQL
└ No
   ├ Key-Value / ドキュメント、アクセスパターンが明確 → ⭐ DynamoDB
   ├ MongoDB互換が必要                                → DocumentDB
   ├ Cassandra互換が必要                              → Keyspaces
   ├ グラフ                                            → Neptune
   ├ キャッシュ / セッション                           → ElastiCache (Valkey)
   ├ 時系列                                            → Amazon Timestream
   └ 全文検索                                          → OpenSearch Service
```

**Azure SQL Database を使っていた場合、素直な移行先は Aurora PostgreSQL または RDS for SQL Server です。** SQL Serverの機能に強く依存しているなら後者、この機会にOSSに移るなら前者（AWS DMS + Schema Conversion Tool で移行支援があります）。

### 判断2: 本番RDSの必須設定チェックリスト

```
[ ] Multi-AZ 有効化（本番は必須）
[ ] Isolatedサブネット（インターネット経路のないサブネット）に配置
[ ] パブリックアクセス無効
[ ] セキュリティグループはアプリ層のSGからのみ許可（SG参照）
[ ] 保管時の暗号化（KMS）★作成後に有効化できないので最初から
[ ] 転送時の暗号化（SSL/TLS必須化）
[ ] 自動バックアップ 保持期間 7〜35日
[ ] 削除保護 (Deletion Protection) 有効
[ ] 最終スナップショットの取得を有効
[ ] マイナーバージョン自動アップグレード 有効
[ ] メンテナンスウィンドウを業務時間外に設定
[ ] Performance Insights 有効化（無料枠7日分）
[ ] Enhanced Monitoring 有効化
[ ] CloudWatch へのログエクスポート（error, slowquery, audit）
[ ] パスワードは Secrets Manager で管理 + 自動ローテーション
```

> **RDSの暗号化は作成後に有効化できません。** 後から必要になったら、スナップショットを暗号化コピーして復元するという手順になります。**最初から必ず有効にしてください。**

### 判断3: DynamoDB のテーブル設計手順

1. **アクセスパターンを全て書き出す**（これが8割）
   - 「顧客IDで注文一覧を新しい順に取得」
   - 「注文IDで注文詳細を取得」
   - 「ステータスが pending の注文を取得」
2. 各パターンを PK/SK で満たせるか検討
3. 満たせないものは GSI で対応
4. シングルテーブル設計を検討（1テーブルに複数エンティティを入れる）
5. ホットパーティションにならないか確認

**シングルテーブル設計**はDynamoDBの上級パターンです。最初は無理に採用せず、エンティティごとにテーブルを分けても問題ありません。

→ [DynamoDB のモデリング](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/data-modeling.html)
→ [NoSQL Workbench](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/workbench.html) — GUI でデータモデルを設計・可視化できる公式ツール

### 判断4: データベース移行

Azure → AWS の移行では **AWS DMS** を使います。

| ツール | 用途 |
|---|---|
| **AWS DMS** | 継続的レプリケーション付きのデータ移行。**同種・異種DBの両方** |
| **AWS SCT (Schema Conversion Tool)** | スキーマとストアドプロシージャの変換（SQL Server → PostgreSQL 等） |
| **DMS Schema Conversion** | SCTのマネージド版 |

DMSは**ソースを稼働させたまま継続的にレプリケーション (CDC) できる**ので、ダウンタイムを最小化した移行が可能です。Azure Database Migration Service と同じ考え方です。

→ [AWS DMS とは](https://docs.aws.amazon.com/ja_jp/dms/latest/userguide/Welcome.html)

---

## ⑤ ハンズオン

### 実習1: Aurora Serverless v2 クラスターを作る

`aurora.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Aurora PostgreSQL Serverless v2（学習用の最小構成）

Parameters:
  VpcId: { Type: AWS::EC2::VPC::Id }
  IsolatedSubnets: { Type: List<AWS::EC2::Subnet::Id> }
  AppSecurityGroupId: { Type: String }

Resources:
  # ★パスワードは Secrets Manager で管理（Azure Key Vault 相当）
  DbSecret:
    Type: AWS::SecretsManager::Secret
    Properties:
      Name: study/aurora/master
      GenerateSecretString:
        SecretStringTemplate: '{"username":"postgres"}'
        GenerateStringKey: password
        PasswordLength: 32
        ExcludeCharacters: '"@/\'

  DbSubnetGroup:
    Type: AWS::RDS::DBSubnetGroup
    Properties:
      DBSubnetGroupDescription: Aurora subnets
      SubnetIds: !Ref IsolatedSubnets      # ★インターネット経路のないサブネット

  DbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Aurora
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 5432
          ToPort: 5432
          SourceSecurityGroupId: !Ref AppSecurityGroupId   # ★SG参照

  DbCluster:
    Type: AWS::RDS::DBCluster
    DeletionPolicy: Delete                 # 学習用。本番は Snapshot
    Properties:
      Engine: aurora-postgresql
      EngineVersion: '16.4'
      DatabaseName: studydb
      MasterUsername: !Sub '{{resolve:secretsmanager:${DbSecret}:SecretString:username}}'
      MasterUserPassword: !Sub '{{resolve:secretsmanager:${DbSecret}:SecretString:password}}'
      DBSubnetGroupName: !Ref DbSubnetGroup
      VpcSecurityGroupIds: [!Ref DbSg]
      StorageEncrypted: true               # ★作成後に変更できない
      BackupRetentionPeriod: 7
      DeletionProtection: false            # 学習用。本番は true
      EnableIAMDatabaseAuthentication: true
      ServerlessV2ScalingConfiguration:
        MinCapacity: 0.5                   # ACU
        MaxCapacity: 4
      EnableCloudwatchLogsExports: [postgresql]

  DbInstance:
    Type: AWS::RDS::DBInstance
    Properties:
      DBClusterIdentifier: !Ref DbCluster
      DBInstanceClass: db.serverless
      Engine: aurora-postgresql
      EnablePerformanceInsights: true

  # ★Secrets Manager と RDS を紐づける（ローテーション対象にする）
  SecretAttachment:
    Type: AWS::SecretsManager::SecretTargetAttachment
    Properties:
      SecretId: !Ref DbSecret
      TargetId: !Ref DbCluster
      TargetType: AWS::RDS::DBCluster

Outputs:
  ClusterEndpoint:
    Value: !GetAtt DbCluster.Endpoint.Address        # 書き込み用
  ReaderEndpoint:
    Value: !GetAtt DbCluster.ReadEndpoint.Address    # ★読み取り用（自動で分散される）
  SecretArn:
    Value: !Ref DbSecret
```

```bash
aws cloudformation deploy --stack-name study-aurora \
  --template-file aurora.yaml \
  --parameter-overrides VpcId=$VPC_ID \
    IsolatedSubnets=subnet-aaa\\,subnet-bbb \
    AppSecurityGroupId=sg-xxxxx
```

> Aurora Serverless v2 は最小0.5 ACUでも起動している間は課金されます。**学習後は必ず削除してください。**

**ライターエンドポイントとリーダーエンドポイントが分かれている**ことを確認してください。アプリは書き込みをライターに、読み取りをリーダーに向けることで、リードレプリカを追加するだけで読み取りがスケールします。

### 実習2: Secrets Manager からパスワードを取得する

```bash
SECRET_ARN=$(aws cloudformation describe-stacks --stack-name study-aurora \
  --query 'Stacks[0].Outputs[?OutputKey==`SecretArn`].OutputValue' --output text)

aws secretsmanager get-secret-value --secret-id $SECRET_ARN \
  --query SecretString --output text | jq
```

**アプリはこのAPIを呼ぶだけで、コードにパスワードを持ちません。** Azure Key Vault + マネージドID と同じパターンです。

### 実習3: DynamoDB テーブルを作る（アクセスパターン駆動）

想定するアクセスパターン:
1. 顧客IDで注文一覧を新しい順に取得
2. 注文IDで詳細を取得
3. ステータスで注文を検索

`dynamodb.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: DynamoDB テーブル（アクセスパターン駆動設計）

Resources:
  OrdersTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: study-orders
      BillingMode: PAY_PER_REQUEST         # ★オンデマンド。まずこれで始める
      AttributeDefinitions:
        - { AttributeName: CustomerId, AttributeType: S }
        - { AttributeName: OrderDate,  AttributeType: S }
        - { AttributeName: OrderId,    AttributeType: S }
        - { AttributeName: Status,     AttributeType: S }
      KeySchema:
        - { AttributeName: CustomerId, KeyType: HASH }   # PK ← パターン1
        - { AttributeName: OrderDate,  KeyType: RANGE }  # SK ← 新しい順のソート
      GlobalSecondaryIndexes:
        - IndexName: OrderIdIndex                        # ← パターン2
          KeySchema:
            - { AttributeName: OrderId, KeyType: HASH }
          Projection: { ProjectionType: ALL }
        - IndexName: StatusIndex                         # ← パターン3
          KeySchema:
            - { AttributeName: Status,    KeyType: HASH }
            - { AttributeName: OrderDate, KeyType: RANGE }
          Projection: { ProjectionType: ALL }
      PointInTimeRecoverySpecification:
        PointInTimeRecoveryEnabled: true    # ★PITR（Azure Cosmos の継続バックアップ相当）
      SSESpecification:
        SSEEnabled: true
      StreamSpecification:
        StreamViewType: NEW_AND_OLD_IMAGES  # 変更をLambdaでキャプチャできる
      Tags:
        - { Key: System, Value: aws-study }
```

```bash
aws cloudformation deploy --stack-name study-ddb --template-file dynamodb.yaml
```

データ投入:

```bash
aws dynamodb put-item --table-name study-orders --item '{
  "CustomerId": {"S": "CUST#001"},
  "OrderDate":  {"S": "2026-08-10T10:00:00Z"},
  "OrderId":    {"S": "ORD#1001"},
  "Status":     {"S": "pending"},
  "Amount":     {"N": "12000"}
}'

aws dynamodb put-item --table-name study-orders --item '{
  "CustomerId": {"S": "CUST#001"},
  "OrderDate":  {"S": "2026-08-09T15:30:00Z"},
  "OrderId":    {"S": "ORD#1000"},
  "Status":     {"S": "shipped"},
  "Amount":     {"N": "8000"}
}'
```

**パターン1: 顧客の注文を新しい順に取得（Query = 効率的）**

```bash
aws dynamodb query --table-name study-orders \
  --key-condition-expression "CustomerId = :c" \
  --expression-attribute-values '{":c":{"S":"CUST#001"}}' \
  --scan-index-forward false
```

**パターン3: ステータスで検索（GSI）**

```bash
aws dynamodb query --table-name study-orders --index-name StatusIndex \
  --key-condition-expression "#s = :s" \
  --expression-attribute-names '{"#s":"Status"}' \
  --expression-attribute-values '{":s":{"S":"pending"}}'
```

**アンチパターン: Scan（全件走査）**

```bash
aws dynamodb scan --table-name study-orders \
  --filter-expression "Amount > :a" \
  --expression-attribute-values '{":a":{"N":"10000"}}' \
  --return-consumed-capacity TOTAL
```

`ConsumedCapacity` を比較してください。**Scanはフィルタで絞る前に全件読むため、消費容量がQueryと桁違いになります。** Cosmos DBの「全プロパティ自動インデックス」に慣れていると、この違いが最も重要な学びです。

### 実習4: 消費容量を比較する

```bash
# Query
aws dynamodb query --table-name study-orders \
  --key-condition-expression "CustomerId = :c" \
  --expression-attribute-values '{":c":{"S":"CUST#001"}}' \
  --return-consumed-capacity TOTAL --query ConsumedCapacity

# Scan
aws dynamodb scan --table-name study-orders \
  --return-consumed-capacity TOTAL --query ConsumedCapacity
```

データが増えるほど差が開きます。**「DynamoDBが高い」という声の大半はScanの多用が原因です。**

### 実習5: NoSQL Workbench でモデリングする

[NoSQL Workbench](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/workbench.html) をインストールし、上記のテーブルをGUIで可視化してみてください。シングルテーブル設計を検討する際に必須のツールです。

### 片付け

```bash
aws cloudformation delete-stack --stack-name study-ddb
aws cloudformation delete-stack --stack-name study-aurora
```

---

## ⑥ リンク

**AWS公式**
- [Amazon RDS とは](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Welcome.html)
- [Amazon Aurora とは](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/CHAP_AuroraOverview.html)
- [Aurora Serverless v2](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/AuroraUserGuide/aurora-serverless-v2.html)
- [Multi-AZ 配置](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)
- [Amazon RDS Proxy](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/rds-proxy.html) — **Lambda + RDS では必須**
- [IAM データベース認証](https://docs.aws.amazon.com/ja_jp/AmazonRDS/latest/UserGuide/UsingWithRDS.IAMDBAuth.html)
- [Amazon DynamoDB とは](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/Introduction.html)
- [DynamoDB のベストプラクティス](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/best-practices.html) — **必読**
- [パーティションキーの設計](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [DynamoDB のモデリング](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/data-modeling.html)
- [NoSQL Workbench](https://docs.aws.amazon.com/ja_jp/amazondynamodb/latest/developerguide/workbench.html)
- [Amazon ElastiCache とは](https://docs.aws.amazon.com/ja_jp/AmazonElastiCache/latest/dg/WhatIs.html)
- [AWS DMS とは](https://docs.aws.amazon.com/ja_jp/dms/latest/userguide/Welcome.html)
- [Amazon Redshift とは](https://docs.aws.amazon.com/ja_jp/redshift/latest/mgmt/welcome.html)

**学習リソース**
- [AWS Black Belt: Amazon RDS / Amazon Aurora / Amazon DynamoDB](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [AWS データベースブログ](https://aws.amazon.com/jp/blogs/database/) — Auroraの内部動作やDynamoDB設計の記事が豊富
- [Amazon DynamoDB の料金](https://aws.amazon.com/jp/dynamodb/pricing/)

**Microsoft公式（逆引き）**
- [AWS プロフェッショナルのための Azure](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/) — リレーショナルDBの節

---

## ⑦ 理解度チェック

1. Azure SQL Database で「vCoreをオンラインで変更」していました。RDSで同じことをするとどうなりますか。Multi-AZだと何が変わりますか。

2. AuroraがRDS for MySQLと決定的に違う点を3つ挙げてください。どんな場合にAuroraを選びますか。

3. 「Multi-AZ にしたのでスタンバイに読み取りクエリを流す」という設計をレビューで見ました。何を指摘しますか。Auroraならどうなりますか。

4. Cosmos DBで「どんなクエリも書けば動いた」経験があります。DynamoDBで同じ感覚で設計すると何が起きますか。

5. DynamoDBのテーブルで、パーティションキーを `Status`（pending / shipped / delivered の3値）にしました。何が問題ですか。

6. テーブル作成後に新しい検索軸が必要になりました。GSIとLSIのどちらで対応できますか。なぜですか。

7. Lambda（同時実行 最大500）から Aurora に接続する設計です。何が問題で、どう解決しますか。Azure Functionsで同じ問題が起きにくかったのはなぜですか。

8. 本番RDSを作成した後で「暗号化を有効にし忘れた」と気づきました。どうしますか。

9. DynamoDBの請求が想定より高いと言われました。まず何を確認しますか。

<details>
<summary>解答の要点</summary>

1. RDSのインスタンスクラス変更は**再起動を伴うダウンタイム**が発生する。Multi-AZならスタンバイ側を先に変更してフェイルオーバーさせるため、ダウンタイムは数十秒程度に短縮される（それでも無停止ではない）。
2. ① **共有分散ストレージ**（3AZ × 2 = 6コピー、自動拡張最大128TB）② **リードレプリカが同一ストレージを参照**するので遅延が通常10ms未満、最大15台 ③ **フェイルオーバーが通常30秒未満**。本番のRDBMSで可用性・スケーラビリティが必要なら第一候補。
3. Multi-AZ **DBインスタンス**構成のスタンバイは**読み取りにも使えない**。読み取りをスケールするならリードレプリカを別途作るか、Multi-AZ **DBクラスター**構成（読み取り可能なスタンバイ2台）を使う。Auroraならライター + リーダーで最初から両立する。
4. DynamoDBは**明示的に作ったキー/インデックスでしかクエリできない**。想定外のクエリはScan（全件走査）になり、遅く高価になる。アクセスパターンを先に洗い出してキー設計する必要がある。
5. **ホットパーティション**になる。値が3種類しかないため特定パーティションにアクセスが集中し、スロットリングが発生する。`Status#ShardId` のように分散させるか、GSIとして使い、PKには分散する値（CustomerId等）を使う。
6. **GSI**。LSIはテーブル作成時にしか定義できず、後から追加も削除もできない。GSIはいつでも追加・削除できる。
7. Lambdaは1実行環境 = 1リクエストなので最大500のDBコネクションが張られ、`max_connections` を超過する。**RDS Proxy** を挟んでコネクションプールを共有する。Azure Functionsは1インスタンスが複数リクエストを処理するため、インスタンス内でプールが共有され問題が起きにくかった。
8. **RDSの暗号化は作成後に有効化できない**。スナップショットを取り、それを**暗号化オプション付きでコピー**し、そのコピーから新しいインスタンスを復元する。切り替えにはダウンタイムが必要。
9. ① **Scanの多用**（Queryに置き換えられないか）② オンデマンド課金のまま安定負荷を流していないか（プロビジョニング + Auto Scalingが安い）③ GSIの数と Projection（`ALL` は書き込み容量を消費する）④ PITRとバックアップの保持。

</details>

---

前章: [第5章 ストレージ](../05-storage/) / 次章: [第7章 セキュリティ](../07-security/)
