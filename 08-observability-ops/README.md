# 第8章 可観測性と運用

**所要時間: 約5時間**

Azure Monitor の統合体験に慣れていると、AWSの分散ぶりに戸惑います。**KQLが使えない**ことが最大のストレスになるので、CloudWatch Logs Insights の構文を早めに覚えるのが近道です。

## この章のゴール

- [ ] Azure Monitor が AWS では複数サービスに分かれることを説明できる
- [ ] CloudWatch Logs Insights のクエリが書ける
- [ ] CloudTrail と CloudWatch の役割の違いを説明できる
- [ ] Session Manager で踏み台なしにEC2へ接続できる
- [ ] Systems Manager でパッチ適用を自動化できる
- [ ] CloudWatch のコストが膨らむ原因を理解している

---

## ① Azureではこうだった

```
Azure Monitor（統合基盤）
├── メトリック                    … プラットフォームメトリック
├── ログ（Log Analytics ワークスペース）
│     └── KQL で横断クエリ         … ★これが強力
├── Application Insights          … APM、分散トレース、依存関係マップ
├── アラート                      … メトリック/ログ/アクティビティログ
├── ブック (Workbooks)            … ダッシュボード
└── アクティビティログ            … 管理操作の監査
```

**Azureエンジニアが最も惜しむのは KQL です。**

```kusto
// Azure でこう書いていた
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize count() by ResultCode, bin(TimeGenerated, 5m)
| render timechart
```

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **Azure Monitor（統合基盤）** | **相当物なし** — 以下に分散 ⚠️ | — |
| メトリック | **CloudWatch メトリクス** | [CloudWatch](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html) |
| Log Analytics ワークスペース | **CloudWatch Logs ロググループ** | [CloudWatch Logs](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html) |
| **KQL** | **CloudWatch Logs Insights クエリ構文** ⚠️⚠️ | [Logs Insights クエリ構文](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) |
| アラート | **CloudWatch アラーム** | [アラーム](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html) |
| アクショングループ | **SNS トピック** | [SNS](https://docs.aws.amazon.com/ja_jp/sns/latest/dg/welcome.html) |
| ブック / ダッシュボード | **CloudWatch ダッシュボード** | [ダッシュボード](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html) |
| **Application Insights** | **AWS X-Ray** + CloudWatch Application Signals ⚠️ | [X-Ray](https://docs.aws.amazon.com/ja_jp/xray/latest/devguide/aws-xray.html) |
| 分散トレース | X-Ray | 同上 |
| 可用性テスト (Web テスト) | **CloudWatch Synthetics** | [Synthetics](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch_Synthetics_Canaries.html) |
| **アクティビティログ** | **AWS CloudTrail** ⚠️ より詳細 | [CloudTrail](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/cloudtrail-user-guide.html) |
| リソースの変更履歴 | **AWS Config** | [AWS Config](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/WhatIsConfig.html) |
| Azure Automation | **AWS Systems Manager (SSM)** | [Systems Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html) |
| Update Manager | **SSM Patch Manager** | [Patch Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html) |
| 実行コマンド (Run Command) | **SSM Run Command** | [Run Command](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/execute-remote-commands.html) |
| **Azure Bastion** | **SSM Session Manager** ⚠️ 仕組みが全く違う | [Session Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html) |
| 変更履歴 / インベントリ | SSM Inventory | [Inventory](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-inventory.html) |
| Azure Resource Health | AWS Health Dashboard | [AWS Health](https://docs.aws.amazon.com/ja_jp/health/latest/ug/what-is-aws-health.html) |
| Azure Managed Grafana | Amazon Managed Grafana | [Managed Grafana](https://docs.aws.amazon.com/ja_jp/grafana/latest/userguide/what-is-Amazon-Managed-Service-Grafana.html) |
| Azure Monitor マネージド Prometheus | Amazon Managed Service for Prometheus | [AMP](https://docs.aws.amazon.com/ja_jp/prometheus/latest/userguide/what-is-Amazon-Managed-Service-Prometheus.html) |

---

## ③ 決定的な違い

### 違い1: 統合された「Azure Monitor」に相当するものが無い

```
[ Azure ]                    [ AWS ]
                              ┌─ CloudWatch メトリクス ── 数値
                              ├─ CloudWatch Logs ──────── ログ
Azure Monitor ───────────────┼─ CloudWatch アラーム ──── アラート
（1つのサービス）              ├─ CloudWatch ダッシュボード
                              ├─ X-Ray ──────────────── 分散トレース
                              ├─ CloudTrail ──────────── API監査ログ
                              └─ AWS Config ──────────── 構成変更履歴
```

**特に「CloudTrail は CloudWatch とは別サービス」**という点を押さえてください。Azureではアクティビティログも Azure Monitor の一部でしたが、AWSでは完全に別です。

| | CloudTrail | CloudWatch Logs |
|---|---|---|
| 何を記録するか | **AWS APIの呼び出し**（誰が、いつ、何をしたか） | **アプリ/OS/サービスのログ** |
| Azure相当 | アクティビティログ | Log Analytics（アプリログ） |
| 既定 | **過去90日のイベント履歴は自動で無料** | ロググループごとに設定が必要 |
| 長期保存 | 証跡 (Trail) を作ってS3に保存 | 保持期間を設定 |

### 違い2: KQL が使えない ★最大のストレス

CloudWatch Logs Insights のクエリ構文は KQL とは全く別物です。パイプで繋ぐ点は似ていますが、コマンド名も関数も違います。

**対応表:**

| やりたいこと | KQL | CloudWatch Logs Insights |
|---|---|---|
| フィールド選択 | `project a, b` | `fields a, b` |
| フィルタ | `where x == "y"` | `filter x = "y"` |
| 集計 | `summarize count() by x` | `stats count(*) by x` |
| 並べ替え | `sort by x desc` | `sort x desc` |
| 件数制限 | `take 20` / `top 20 by x` | `limit 20` |
| 時間ビン | `bin(TimeGenerated, 5m)` | `bin(5m)` |
| 文字列検索 | `contains "error"` | `filter @message like /error/` |
| パース | `parse` / `extract()` | `parse @message "..." as x` |
| 新しい列 | `extend y = a + b` | `fields a + b as y` |

**同じクエリの書き比べ:**

```kusto
// KQL（Azure）
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize ErrorCount = count() by ResultCode, bin(TimeGenerated, 5m)
| sort by ErrorCount desc
```

```
# CloudWatch Logs Insights（AWS）
fields @timestamp, @message
| filter status >= 400
| stats count(*) as ErrorCount by status, bin(5m)
| sort ErrorCount desc
```

**予約フィールド（`@` で始まる）:**

| フィールド | 意味 |
|---|---|
| `@timestamp` | イベントの時刻 |
| `@message` | 生のログメッセージ |
| `@logStream` | ログストリーム名 |
| `@log` | ロググループ名 |
| `@ingestionTime` | 取り込み時刻 |
| `@duration` | Lambda の実行時間（`REPORT` 行から自動抽出） |
| `@billedDuration`, `@maxMemoryUsed` | Lambda のメトリクス |

**JSON形式でログを出すと自動でパースされます。** これは非常に重要です。

```json
{"level":"error","userId":"u-123","latencyMs":450,"path":"/api/orders"}
```

```
fields @timestamp, userId, latencyMs, path
| filter level = "error"
| stats avg(latencyMs), max(latencyMs), count(*) by path
| sort count(*) desc
```

**アプリケーションログは必ず構造化JSONで出力してください。** Azureで `customDimensions` を使っていたのと同じ発想です。

→ [CloudWatch Logs Insights クエリ構文](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
→ [Logs Insights のサンプルクエリ](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html)

### 違い3: Application Insights に相当するものが弱い

| | Application Insights | AWS |
|---|---|---|
| 自動計装 | ✅ エージェントを入れるだけで依存関係も取れる | X-Ray SDK / **ADOT (AWS Distro for OpenTelemetry)** の設定が必要 |
| 分散トレース | ✅ | ✅ X-Ray |
| 依存関係マップ | ✅ アプリケーションマップ | ✅ X-Ray サービスマップ（やや簡素） |
| ライブメトリクス | ✅ | ❌ |
| 例外の自動収集 | ✅ | 手動でログに出す |
| ユーザー行動分析 | ✅ | ❌（CloudWatch RUM が近い） |
| SLO管理 | — | **CloudWatch Application Signals**（比較的新しい） |

**CloudWatch Application Signals** が Application Insights に最も近いサービスです。SLI/SLOの定義とサービスマップを提供します。ただし Application Insights ほど「入れるだけ」ではありません。

**実務では OpenTelemetry (ADOT) を使うのが現代的です。** ベンダーロックインを避けつつ、X-Ray / Managed Prometheus / 3rd party（Datadog, New Relic）のどこにでも送れます。

→ [CloudWatch Application Signals](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch-Application-Monitoring-Sections.html)
→ [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction)

### 違い4: Session Manager と Azure Bastion は仕組みが違う ★AWSの方が優れている点

| | Azure Bastion | AWS Systems Manager Session Manager |
|---|---|---|
| 仕組み | **専用サブネットに Bastion ホストをデプロイ** | **SSMエージェントがアウトバウンドで接続を確立** |
| 追加リソース | AzureBastionSubnet + Bastion リソース | **不要** |
| インバウンドポート | Bastionへの443 | **完全に不要（インバウンド0）** ✅ |
| パブリックIP | Bastion に必要 | **不要** ✅ |
| 料金 | 時間課金（Basic で月$140程度〜） | **無料**（VPCエンドポイント使用時はその料金） |
| 監査 | Bastionのログ | **CloudTrail + セッションログをS3/CloudWatchに記録** ✅ |
| ポートフォワード | ✅ | ✅ |

**Session Manager は AWS の運用面で最も優れた機能の1つです。**

必要な条件:
1. インスタンスに **SSM Agent** がインストールされている（Amazon Linux / Ubuntu / Windows Server の公式AMIには最初から入っている）
2. インスタンスプロファイルに **`AmazonSSMManagedInstanceCore`** ポリシーが付いている
3. インスタンスから SSMエンドポイントへの**アウトバウンド**通信ができる（NAT GW または VPCエンドポイント）

```bash
aws ssm start-session --target i-0123456789abcdef0
```

**SSHキーも22番ポートも踏み台サーバーもパブリックIPも不要です。** さらに全操作がCloudTrailに記録され、セッションログをS3に保存できるので監査要件も満たせます。

→ [Session Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html)

### 違い5: CloudWatch のコストが膨らみやすい ★実務で必ず問題になる

Azure Monitor も従量課金ですが、AWSは以下の点でコストが読みにくいです。

| コスト要因 | 単価の目安（東京） | 対策 |
|---|---|---|
| **ログ取り込み** | $0.76/GB | ⚠️ **最大の要因**。不要なログを送らない、DEBUGを本番で出さない |
| ログ保存 | $0.033/GB/月 | **保持期間を必ず設定**（既定は「無期限」）★ |
| Logs Insights クエリ | $0.0076/GBスキャン | クエリの時間範囲を絞る |
| カスタムメトリクス | **$0.30/メトリクス/月** | ⚠️ ディメンションの組み合わせ爆発に注意 |
| 高解像度アラーム | $0.30/アラーム/月 | 必要な箇所のみ |
| Contributor Insights | $0.50/ルール/月 + データ | |

**特に危険な2つ:**

#### (a) ロググループの保持期間が「無期限」

CloudWatch Logs のロググループは、**明示的に設定しない限り永久にログを保持します**。Lambda が自動作成するロググループも同様です。数年後に数TBのログが溜まって課金され続けている、という事故が頻発します。

```bash
# 保持期間が未設定のロググループを洗い出す
aws logs describe-log-groups \
  --query 'logGroups[?!retentionInDays].[logGroupName,storedBytes]' --output table

# まとめて30日に設定
aws logs describe-log-groups --query 'logGroups[?!retentionInDays].logGroupName' --output text | \
  tr '\t' '\n' | while read lg; do
    aws logs put-retention-policy --log-group-name "$lg" --retention-in-days 30
  done
```

**IaCでロググループを作るときは必ず `RetentionInDays` を書いてください。**

#### (b) カスタムメトリクスのディメンション爆発

CloudWatch のカスタムメトリクスは**「メトリクス名 × ディメンションの組み合わせ」ごとに課金**されます。

```
メトリクス: RequestLatency
ディメンション: UserId （ユーザーが10,000人）
→ 10,000メトリクス × $0.30 = 月$3,000  ⚠️
```

**カーディナリティの高い値（ユーザーID、リクエストID）をディメンションにしないでください。** 代わりに **CloudWatch Embedded Metric Format (EMF)** や Contributor Insights を使います。

→ [CloudWatch の料金](https://aws.amazon.com/jp/cloudwatch/pricing/)

### 違い6: メトリクスの解像度と保持期間

| | Azure Monitor | CloudWatch |
|---|---|---|
| 既定の解像度 | 1分 | **5分**（EC2の基本モニタリング）⚠️ |
| 詳細モニタリング | — | **1分**（EC2は追加課金） |
| 高解像度カスタムメトリクス | 1分 | **1秒**（追加課金） |
| 保持期間 | 93日 | **1分データは15日、5分は63日、1時間は15ヶ月** |

**EC2の既定のモニタリングは5分間隔です。** Auto Scalingで細かく反応させたい場合は「詳細モニタリング」を有効にしてください（1インスタンスあたり月$2.10程度）。

**メモリ使用率とディスク使用率はデフォルトでは取れません。** これはAzureと大きく違う点です。**CloudWatch エージェント**をインストールして送信する必要があります。

```bash
# SSM経由でCloudWatchエージェントをインストール・設定
aws ssm send-command \
  --document-name "AWS-ConfigureAWSPackage" \
  --targets "Key=tag:Environment,Values=prod" \
  --parameters '{"action":["Install"],"name":["AmazonCloudWatchAgent"]}'
```

→ [CloudWatch エージェント](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html)

### 違い7: CloudTrail の設定で見落としやすい点

| 項目 | 注意 |
|---|---|
| **管理イベント** | 既定で記録される。過去90日は無料で参照可能 |
| **データイベント** | **既定では記録されない** ⚠️（S3のGetObject、Lambdaの実行等）。有効化すると高額になりうる |
| **Insights イベント** | 異常なAPI呼び出しパターンを検出。追加課金 |
| 全リージョン | **必ず全リージョンで有効化**（使っていないリージョンでの不正利用を検知するため） |
| ログファイル検証 | **有効化する**（ログの改ざん検知） |
| 組織証跡 | Organizations で全アカウント分を一括収集 |

**「誰がS3のこのオブジェクトを読んだか」を知るにはデータイベントの有効化が必要です。** 監査要件がある場合は必須ですが、アクセス頻度が高いバケットでは課金が跳ねるので、対象バケットを絞ってください。

→ [CloudTrail のデータイベント](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)

---

## ④ 実務での設計判断

### 判断1: 可観測性の基本構成

```
[ メトリクス ]
  AWSサービス     → CloudWatch メトリクス（自動）
  OS（メモリ/ディスク）→ CloudWatch エージェント
  アプリ          → EMF (Embedded Metric Format) または PutMetricData
  Kubernetes      → Container Insights / Managed Prometheus

[ ログ ]
  アプリ  → 構造化JSON で stdout → CloudWatch Logs
  ECS     → awslogs ドライバー or FireLens
  Lambda  → 自動
  VPC     → VPCフローログ
  ALB     → S3へのアクセスログ

[ トレース ]
  ADOT (OpenTelemetry) → X-Ray

[ 監査 ]
  CloudTrail（全リージョン、組織証跡）→ 専用アカウントのS3
  AWS Config → 同上

[ 通知 ]
  CloudWatch アラーム → SNS → Email / Slack (Chatbot) / PagerDuty
  Security Hub / GuardDuty → EventBridge → SNS
```

### 判断2: アラート設計

Azureの「アクショングループ」に相当するのが **SNSトピック** です。

**最低限設定すべきアラーム:**

| 対象 | メトリクス | しきい値の例 |
|---|---|---|
| ALB | `HTTPCode_Target_5XX_Count` | 5分で10件以上 |
| ALB | `TargetResponseTime` | p99 が 2秒超 |
| ALB | `UnHealthyHostCount` | 1以上 |
| ECS/EC2 | `CPUUtilization` | 80%超が3回連続 |
| RDS | `CPUUtilization`, `FreeableMemory`, `DatabaseConnections` | |
| RDS | `FreeStorageSpace` | 20%未満 |
| Lambda | `Errors`, `Throttles`, `Duration` | |
| SQS | `ApproximateAgeOfOldestMessage` | 5分超 |
| DLQ | `ApproximateNumberOfMessagesVisible` | **1以上（★必須）** |
| 請求 | `EstimatedCharges` | 予算の80% |

**複合アラーム (Composite Alarm)** を使うと、「AとBが両方異常なときだけ通知」といったノイズ削減ができます。Azureのアラート処理ルールに近い機能です。

→ [複合アラーム](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/Create_Composite_Alarm.html)

**Slack通知は AWS Chatbot（Amazon Q Developer in chat applications）**で簡単に構成できます。
→ [AWS Chatbot](https://docs.aws.amazon.com/ja_jp/chatbot/latest/adminguide/what-is.html)

### 判断3: ログ設計

```
[ アプリケーションログ ]
  形式: 構造化JSON（必須）
  内容: level, timestamp, traceId, userId(ハッシュ), message, その他コンテキスト
  出力: stdout/stderr（ECS/Lambdaが自動収集）
  保持: 本番30日、開発7日

[ 監査ログ ]
  CloudTrail → S3（Object Lock で改ざん防止）
  保持: 1年〜7年（要件次第）
  ライフサイクル: 90日後に Glacier

[ 長期保存が必要だがCloudWatchは高い ]
  CloudWatch Logs → サブスクリプションフィルタ → Kinesis Firehose → S3
  → Athena で分析（第13章）
```

**大量ログの長期保存はCloudWatch Logsではなく S3 + Athena** が定石です。CloudWatch Logs の保存料は S3 の約10倍です。

### 判断4: パッチ管理

Azure Update Manager に相当するのが **SSM Patch Manager** です。

```
1. パッチベースラインを定義（承認するパッチの条件、自動承認までの日数）
2. パッチグループをタグで定義（Patch Group = prod / dev）
3. メンテナンスウィンドウを設定（毎週日曜 3:00-5:00 等）
4. Scan（検出）→ Install（適用）を自動実行
5. コンプライアンス状況を Systems Manager で確認
```

**マネージドノードにするには、インスタンスプロファイルに `AmazonSSMManagedInstanceCore` を付けるだけです。** これ1つで Session Manager / Run Command / Patch Manager / Inventory が全部使えるようになります。

→ [Patch Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html)

---

## ⑤ ハンズオン

### 実習1: CloudWatch Logs Insights でクエリを書く

まず構造化ログを投入します。

```bash
aws logs create-log-group --log-group-name /study/app
aws logs put-retention-policy --log-group-name /study/app --retention-in-days 7  # ★必須
aws logs create-log-stream --log-group-name /study/app --log-stream-name test

TS=$(date +%s000)
aws logs put-log-events --log-group-name /study/app --log-stream-name test --log-events \
  "timestamp=$TS,message='{\"level\":\"info\",\"path\":\"/api/orders\",\"latencyMs\":120,\"status\":200}'" \
  "timestamp=$((TS+1)),message='{\"level\":\"error\",\"path\":\"/api/orders\",\"latencyMs\":3200,\"status\":500}'" \
  "timestamp=$((TS+2)),message='{\"level\":\"info\",\"path\":\"/api/users\",\"latencyMs\":80,\"status\":200}'" \
  "timestamp=$((TS+3)),message='{\"level\":\"error\",\"path\":\"/api/users\",\"latencyMs\":5000,\"status\":503}'"
```

クエリを実行:

```bash
QUERY_ID=$(aws logs start-query \
  --log-group-name /study/app \
  --start-time $(($(date +%s) - 3600)) \
  --end-time $(date +%s) \
  --query-string 'fields @timestamp, path, latencyMs, status
    | filter status >= 400
    | stats count(*) as errors, avg(latencyMs) as avgLatency by path
    | sort errors desc' \
  --query queryId --output text)

sleep 3
aws logs get-query-results --query-id $QUERY_ID
```

**JSONログのフィールドが自動でパースされている**ことを確認してください。これがJSON構造化ログを推奨する理由です。

**KQLとの対比で練習すべきクエリ:**

```
# 直近1時間のエラー率
fields @timestamp, status
| filter ispresent(status)
| stats count(*) as total, sum(status >= 400) as errors by bin(5m)
| fields errors * 100 / total as errorRate

# レイテンシのパーセンタイル
fields latencyMs
| stats pct(latencyMs, 50) as p50, pct(latencyMs, 95) as p95, pct(latencyMs, 99) as p99 by path

# Lambda の実行時間とメモリ使用量（予約フィールド）
filter @type = "REPORT"
| stats avg(@duration), max(@duration), max(@maxMemoryUsed) by bin(5m)

# 正規表現での検索
fields @timestamp, @message
| filter @message like /(?i)(exception|timeout|refused)/
| sort @timestamp desc
| limit 50
```

### 実習2: アラームとSNS通知を作る

`monitoring.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: アラーム + SNS 通知

Parameters:
  NotifyEmail: { Type: String }

Resources:
  AlarmTopic:
    Type: AWS::SNS::Topic
    Properties:
      TopicName: study-alarms

  EmailSub:
    Type: AWS::SNS::Subscription
    Properties:
      TopicArn: !Ref AlarmTopic
      Protocol: email
      Endpoint: !Ref NotifyEmail

  # ログからメトリクスを作る（★Azureのログアラートに相当）
  ErrorMetricFilter:
    Type: AWS::Logs::MetricFilter
    Properties:
      LogGroupName: /study/app
      FilterPattern: '{ $.level = "error" }'      # JSONログのフィルタパターン
      MetricTransformations:
        - MetricNamespace: Study/App
          MetricName: ErrorCount
          MetricValue: '1'
          DefaultValue: 0

  ErrorAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: study-app-errors
      MetricName: ErrorCount
      Namespace: Study/App
      Statistic: Sum
      Period: 300
      EvaluationPeriods: 1
      Threshold: 5
      ComparisonOperator: GreaterThanThreshold
      TreatMissingData: notBreaching        # ★データ無し = 正常扱い（重要）
      AlarmActions: [!Ref AlarmTopic]
      OKActions: [!Ref AlarmTopic]

  BillingAlarm:
    Type: AWS::CloudWatch::Alarm
    Properties:
      AlarmName: study-billing
      MetricName: EstimatedCharges
      Namespace: AWS/Billing
      Dimensions: [{ Name: Currency, Value: USD }]
      Statistic: Maximum
      Period: 21600
      EvaluationPeriods: 1
      Threshold: 20
      ComparisonOperator: GreaterThanThreshold
      AlarmActions: [!Ref AlarmTopic]
```

```bash
aws cloudformation deploy --stack-name study-monitoring \
  --template-file monitoring.yaml \
  --parameter-overrides NotifyEmail=masashi.miki1228@gmail.com
```

**メールで届く購読確認リンクをクリックしてください**（Azureのアクショングループと同じ）。

> **請求アラーム (`AWS/Billing`) は `us-east-1` にしか存在しません。** 東京リージョンで作ろうとしても動きません。第0章の「us-east-1 の特別扱い」の一例です。

**`TreatMissingData` の設定は重要です。** 既定は `missing` で、データが無いとアラーム状態が維持されます。ログが出ない = 正常なケースでは `notBreaching` にしてください。

### 実習3: Session Manager でEC2に接続する（Bastion不要）

第3章で作ったインスタンスに接続します。

```bash
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=study-app" "Name=instance-state-name,Values=running" \
  --query 'Reservations[0].Instances[0].InstanceId' --output text)

aws ssm start-session --target $INSTANCE_ID
```

**ポートフォワードも可能です**（Azure Bastion のトンネリングに相当）:

```bash
# ローカルの8888番をインスタンスの80番に転送
aws ssm start-session --target $INSTANCE_ID \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["80"],"localPortNumber":["8888"]}'

# 別のホスト（RDS等）へのポートフォワード
aws ssm start-session --target $INSTANCE_ID \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["mydb.xxx.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
```

**最後のコマンドは非常に有用です。** Privateサブネットの RDS に、踏み台もVPNも無しでローカルのDBクライアントから接続できます。

### 実習4: Run Command でまとめて操作する

```bash
# タグで対象を指定して一括コマンド実行（Azure Automation の Runbook に近い）
CMD_ID=$(aws ssm send-command \
  --document-name "AWS-RunShellScript" \
  --targets "Key=tag:Environment,Values=dev" \
  --parameters 'commands=["uptime","df -h"]' \
  --query 'Command.CommandId' --output text)

aws ssm list-command-invocations --command-id $CMD_ID --details \
  --query 'CommandInvocations[].{Instance:InstanceId,Status:Status,Output:CommandPlugins[0].Output}'
```

### 実習5: X-Ray でトレースを見る

Lambdaでトレースを有効化するだけで始められます。

```bash
aws lambda update-function-configuration \
  --function-name study-hello \
  --tracing-config Mode=Active
```

数回呼び出した後、コンソールの [X-Ray トレースマップ](https://console.aws.amazon.com/cloudwatch/home#xray:service-map) を確認してください。Application Insights のアプリケーションマップに相当します。

### 実習6: ロググループの保持期間を棚卸しする

```bash
# 保持期間が未設定 = 無期限のロググループとその容量
aws logs describe-log-groups \
  --query 'logGroups[?!retentionInDays].{Name:logGroupName,GB:storedBytes}' --output table
```

**これは今すぐ自分のアカウントで実行してみてください。** 想像より多く見つかるはずです。

### 片付け

```bash
aws cloudformation delete-stack --stack-name study-monitoring
aws logs delete-log-group --log-group-name /study/app
```

---

## ⑥ リンク

**AWS公式**
- [Amazon CloudWatch とは](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/WhatIsCloudWatch.html)
- [CloudWatch Logs Insights クエリ構文](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html) — **KQLの代わりに覚える**
- [Logs Insights のサンプルクエリ](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/logs/CWL_QuerySyntax-examples.html)
- [CloudWatch アラーム](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [CloudWatch エージェント](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/Install-CloudWatch-Agent.html) — メモリ/ディスクメトリクスに必須
- [Embedded Metric Format (EMF)](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html)
- [AWS CloudTrail とは](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)
- [CloudTrail のベストプラクティス](https://docs.aws.amazon.com/ja_jp/awscloudtrail/latest/userguide/best-practices-security.html)
- [AWS X-Ray とは](https://docs.aws.amazon.com/ja_jp/xray/latest/devguide/aws-xray.html)
- [CloudWatch Application Signals](https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/CloudWatch-Application-Monitoring-Sections.html)
- [AWS Systems Manager とは](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager.html) — **AWSの運用で最も便利な機能の1つ**
- [Patch Manager](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-patch.html)
- [AWS Chatbot（Slack通知）](https://docs.aws.amazon.com/ja_jp/chatbot/latest/adminguide/what-is.html)
- [Well-Architected 運用上の優秀性の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/operational-excellence-pillar/welcome.html)

**学習リソース**
- [AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/introduction) — ベンダーロックインを避ける計装
- [AWS Black Belt: Amazon CloudWatch / AWS Systems Manager](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [CloudWatch の料金](https://aws.amazon.com/jp/cloudwatch/pricing/)
- [AWS オブザーバビリティ ワークショップ](https://catalog.workshops.aws/observability/ja-JP) — **日本語のハンズオン教材。非常に良質**

---

## ⑦ 理解度チェック

1. Azure Monitor に相当するAWSのサービスを挙げてください。1つではない理由を説明してください。

2. 以下のKQLをCloudWatch Logs Insightsで書き換えてください。
   ```kusto
   AppRequests
   | where Success == false
   | summarize count() by ResultCode
   | sort by count_ desc
   | take 10
   ```

3. アプリのログをCloudWatch Logsに送っていますが、フィールド単位で検索できません。どうすべきですか。

4. EC2のメモリ使用率でアラートを設定したい。CloudWatchのメトリクス一覧に見当たりません。なぜですか。

5. Privateサブネットの本番EC2に緊急でログインする必要があります。Azure Bastion を立てる案が出ました。何を提案しますか。必要な前提条件は何ですか。

6. ローカルPCのDBクライアントから、PrivateサブネットのRDSに接続したい。VPNを引く以外の方法はありますか。

7. CloudWatchの請求が想定の5倍でした。まず何を確認しますか（3点）。

8. 「ユーザーごとのAPIレイテンシ」をカスタムメトリクスとして送る設計が提案されました。何を指摘しますか。

9. 請求アラームを東京リージョンで作ろうとしたら `AWS/Billing` 名前空間が見つかりません。なぜですか。

10. CloudTrailを有効化しているのに、「誰がS3のこのファイルをダウンロードしたか」がわかりません。なぜですか。

<details>
<summary>解答の要点</summary>

1. **CloudWatch**（メトリクス/ログ/アラーム/ダッシュボード）、**X-Ray**（分散トレース）、**CloudTrail**（API監査）、**AWS Config**（構成変更履歴）。AWSにはAzure Monitorのような統合基盤が無く、機能ごとにサービスが分かれているため。
2. ```
   filter status >= 400
   | stats count(*) as cnt by status
   | sort cnt desc
   | limit 10
   ```
3. **構造化JSON形式でログを出力する**。CloudWatch Logs Insights はJSONを自動でパースし、フィールド名で `filter` / `stats` できるようになる。
4. **CloudWatchはハイパーバイザーから見えるメトリクスしか自動収集せず、メモリとディスク使用率はゲストOS内部の情報のため取得できない**。CloudWatch エージェントをインストールして送信する必要がある。（Azureは診断拡張機能が既定で入るケースが多い）
5. **Systems Manager Session Manager** を使う。追加リソース不要・無料・インバウンドポート不要。前提条件は ① SSM Agent がインストール済み ② インスタンスプロファイルに `AmazonSSMManagedInstanceCore` ③ SSMエンドポイントへのアウトバウンド疎通（NAT GW または `ssm`/`ssmmessages`/`ec2messages` のVPCエンドポイント）。
6. **Session Manager のリモートホストへのポートフォワード** (`AWS-StartPortForwardingSessionToRemoteHost`)。踏み台EC2を経由して、ローカルポートをRDSのエンドポイントに転送できる。
7. ① **ログ取り込み量**（$0.76/GB。DEBUGログを本番で出していないか）② **ロググループの保持期間が未設定＝無期限**になっていないか ③ **カスタムメトリクスの数**（ディメンションの組み合わせ爆発）。
8. ユーザーIDのような**カーディナリティの高い値をディメンションにすると、メトリクス数 × $0.30 で爆発的にコストが増える**。代わりに構造化ログ + Logs Insights、または CloudWatch Contributor Insights / EMF を使う。
9. **請求メトリクス (`AWS/Billing`) は `us-east-1` にのみ存在する**グローバルな性質のため。アラームも `us-east-1` に作成する必要がある。
10. **CloudTrail のデータイベントは既定で無効**だから。管理イベント（バケットの作成/削除等）は記録されるが、オブジェクトレベルの操作（GetObject / PutObject）は明示的にデータイベントを有効化する必要がある。

</details>

---

前章: [第7章 セキュリティ](../07-security/) / 次章: [第9章 IaCとDevOps](../09-iac-devops/)
