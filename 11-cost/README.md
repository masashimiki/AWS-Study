# 第11章 コスト管理

**所要時間: 約3時間**

RGが無いAWSでは、**タグ設計がそのままコスト可視化の可否を決めます**。また Savings Plans は Azure の Reserved Instances より柔軟なので、正しく理解すると効果が大きいです。

## この章のゴール

- [ ] Azure と AWS の課金階層の違いを説明できる
- [ ] コスト配分タグを設定し、システム別にコストを見られる
- [ ] Savings Plans と Reserved Instances を使い分けられる
- [ ] AWSで請求が膨らみやすい「隠れコスト」を10個挙げられる
- [ ] 予算アラートと異常検知を設定できる

---

## ① Azureではこうだった

```
課金アカウント (EA / MCA)
└── 請求プロファイル
    └── 請求書セクション
        └── サブスクリプション        ← ここでコストを見るのが基本
            └── リソースグループ      ← ★RG単位でコストが見える
                └── リソース（タグ）
```

Azureエンジニアの感覚:
- **RG単位でコストが自動的に集計される**（タグ設定不要）
- Microsoft Cost Management でサブスク/RG/タグ別に分析
- 予算アラート
- Reserved VM Instances、Azure Hybrid Benefit、節約プラン

**AWSには「RG単位で自動集計」が無いのが最大の違いです。**

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| 課金アカウント (EA/MCA) | **Organizations 管理アカウント（一括請求）** | [一括請求](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/consolidated-billing.html) |
| サブスクリプション単位のコスト | **AWSアカウント単位のコスト** | 同上 |
| **リソースグループ単位のコスト** | **相当物なし** → **コスト配分タグ** ⚠️ | [コスト配分タグ](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) |
| Microsoft Cost Management | **AWS Cost Explorer** | [Cost Explorer](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/ce-what-is.html) |
| コスト分析 | Cost Explorer | 同上 |
| 予算 | **AWS Budgets** | [AWS Budgets](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/budgets-managing-costs.html) |
| コスト異常検出 | **AWS Cost Anomaly Detection** | [異常検出](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/manage-ad.html) |
| 使用状況の詳細エクスポート | **コストと使用状況レポート (CUR)** | [CUR](https://docs.aws.amazon.com/ja_jp/cur/latest/userguide/what-is-cur.html) |
| Reserved VM Instances | **Reserved Instances (RI)** | [RI](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-reserved-instances.html) |
| Azure 節約プラン | **Savings Plans** ⭐ | [Savings Plans](https://docs.aws.amazon.com/ja_jp/savingsplans/latest/userguide/what-is-savings-plans.html) |
| スポットVM | スポットインスタンス | [スポット](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/using-spot-instances.html) |
| Azure Hybrid Benefit | **BYOL / License Included の選択** ⚠️ 仕組みが違う | [ライセンスの持ち込み](https://aws.amazon.com/jp/windows/resources/licensing/) |
| Azure Advisor（コスト） | **Trusted Advisor / Compute Optimizer** | [Compute Optimizer](https://docs.aws.amazon.com/ja_jp/compute-optimizer/latest/ug/what-is-compute-optimizer.html) |

---

## ③ 決定的な違い

### 違い1: RG単位のコストが無い → タグが唯一の手段 ★最重要

Azureでは、RGを作れば自動的にRG単位でコストが集計されました。AWSでは**タグを付けて、さらにそのタグを「コスト配分タグ」として有効化する**必要があります。

**そして重要な落とし穴があります。**

> **コスト配分タグを有効化する前の期間のコストは、遡って集計されません。**

つまり、6ヶ月運用した後で「システム別のコストを見たい」と思っても、**過去6ヶ月分は見られません**。

**アカウント作成直後にやるべきこと:**

```bash
# タグを付けたリソースを作る
# ↓
# Billing コンソールで「コスト配分タグ」を有効化（反映に最大24時間）
aws ce list-cost-allocation-tags --status Inactive
aws ce update-cost-allocation-tags-status \
  --cost-allocation-tags-status \
    'TagKey=System,Status=Active' \
    'TagKey=Environment,Status=Active' \
    'TagKey=Owner,Status=Active' \
    'TagKey=CostCenter,Status=Active'
```

**必須タグの設計（第0章の再掲）:**

| タグキー | 例 | 用途 |
|---|---|---|
| `System` | `order-mgmt` | システム別コスト集計（**RGの代替**） |
| `Environment` | `prod` / `dev` | 環境別コスト |
| `Owner` | `platform-team` | 責任者 |
| `CostCenter` | `CC-1234` | 部門への配賦 |
| `Name` | `web-prod-01` | コンソール表示 |

**タグ付けを強制する:**

| 手段 | 説明 |
|---|---|
| **タグポリシー** (Organizations) | タグキーの表記ゆれを防ぐ（`env` / `Env` / `Environment` の統一） |
| **SCP** | `aws:RequestTag` 条件で、タグ無しのリソース作成を拒否 |
| **Config Rule** `required-tags` | タグ無しリソースを検出 |
| **IaC** | ⭐ 最も確実。CDKなら `Tags.of(app).add('System', 'xxx')` でスタック全体に付与 |

```typescript
// CDK: アプリ全体に一括でタグを付ける
cdk.Tags.of(app).add('System', 'order-mgmt');
cdk.Tags.of(app).add('Environment', 'prod');
cdk.Tags.of(app).add('Owner', 'platform-team');
```

→ [コスト配分タグの有効化](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/activating-tags.html)

**タグ付けできないコストがあることにも注意してください。** データ転送料、サポート料金、一部のマネージドサービスの費用はタグが付きません。この部分は「共通費」として按分するルールを決めておく必要があります。

### 違い2: Savings Plans は Reserved Instances より柔軟 ★理解の価値が大きい

| | Reserved Instances (RI) | **Savings Plans** |
|---|---|---|
| コミット対象 | **特定のインスタンスタイプ・リージョン** | **1時間あたりの利用額（$/h）** |
| 柔軟性 | 低い（Convertible RIならある程度） | **高い** |
| 適用先 | 該当サービスのみ | Compute SPなら **EC2 / Fargate / Lambda 全部** ⭐ |
| 割引率 | 最大72% | Compute SP: 最大66% / EC2 Instance SP: 最大72% |
| 期間 | 1年 or 3年 | 1年 or 3年 |
| 支払 | 全額前払い / 一部前払い / 前払いなし | 同じ |

**Savings Plans の2種類:**

| | Compute Savings Plans | EC2 Instance Savings Plans |
|---|---|---|
| 割引率 | 最大66% | 最大72% |
| 柔軟性 | ⭐⭐⭐ **インスタンスファミリー・サイズ・OS・テナンシー・リージョンすべて変更可**。**Fargate と Lambda にも適用** | インスタンスファミリーとリージョンを固定 |
| 適する場面 | コンテナ化を進めている、構成が変わる可能性がある | 構成が安定していてEC2固定 |

**実務での推奨:**

> **まず Compute Savings Plans を選んでください。**
> AzureのReserved VM Instancesは「特定VMサイズを固定」でしたが、Compute Savings Plans は**「EC2で始めて、途中でFargateに移行しても割引が継続する」**という決定的な利点があります。AWSではワークロードの実行基盤が変わりやすいので、この柔軟性が効きます。

**購入の進め方:**

```
1. Cost Explorer の「Savings Plans 推奨事項」を見る
   （過去7/30/60日の使用実績から最適なコミット額を算出してくれる）
2. まず「1年 / 前払いなし」で保守的に始める
3. 3〜6ヶ月運用してベースラインが安定したら、追加購入または3年に切り替え
4. カバレッジ率とユーティリゼーション率を定期的に確認
```

**重要な指標:**

| 指標 | 意味 | 目標 |
|---|---|---|
| **ユーティリゼーション率** | 買ったコミット額のうち実際に使えた割合 | **100%に近い**（低いと買いすぎ） |
| **カバレッジ率** | 全使用量のうち割引が適用されている割合 | 70〜80%程度（100%だと柔軟性が無い） |

```bash
aws ce get-savings-plans-utilization \
  --time-period Start=2026-07-01,End=2026-08-01

aws ce get-savings-plans-coverage \
  --time-period Start=2026-07-01,End=2026-08-01
```

→ [Savings Plans とは](https://docs.aws.amazon.com/ja_jp/savingsplans/latest/userguide/what-is-savings-plans.html)

### 違い3: AWSの「隠れコスト」10選 ★実務で必ず刺さる

Azureにも似たものはありますが、AWSで特に見落とされやすいものを挙げます。

| # | 隠れコスト | 対策 |
|---|---|---|
| 1 | **NAT Gateway** — 約$45/月/台 + データ処理料 $0.062/GB | VPCエンドポイント（S3/DynamoDBは無料）、開発環境は1台に集約 |
| 2 | **パブリックIPv4アドレス** — 2024年2月以降、**アタッチ済みも含め全て課金**（$0.005/h ≒ 月$3.6/個） | 不要なパブリックIPを付けない、IPv6を検討 |
| 3 | **CloudWatch Logs の無期限保持** — 既定で永久保存 | **必ず `RetentionInDays` を設定**（第8章） |
| 4 | **CloudWatch カスタムメトリクス** — $0.30/メトリクス/月 | カーディナリティの高いディメンションを避ける |
| 5 | **EBS の孤立ボリューム/古いスナップショット** | 定期棚卸し、Config Ruleで検出 |
| 6 | **S3 の不完全なマルチパートアップロード** — 見えないが課金される | ライフサイクルルールで7日後に削除 |
| 7 | **S3 バージョニングの古いバージョン** — `rm` しても消えていない | ライフサイクルで `NoncurrentVersionExpiration` |
| 8 | **AZ間データ転送** — 双方向に課金 | 同一AZ内で完結する設計、キャッシュ |
| 9 | **AWS Config** — 記録項目数に応じて課金 | 記録対象リソースタイプを絞る |
| 10 | **削除待機中のKMSキー** — 7〜30日間 $1/月が継続 | 不要なCMKを作りすぎない |

**さらに注意:**
- **Aurora の I/O 課金** — I/Oが多いワークロードは `I/O-Optimized` に切り替えると総額が下がる
- **NAT Gateway 経由の ECR イメージPull** — VPCエンドポイントで削減（第2章）
- **CloudTrail のデータイベント** — S3の高頻度アクセスバケットで有効にすると跳ねる
- **Lambda のプロビジョニング済み同時実行** — アイドル時も課金される
- **EKS のコントロールプレーン** — クラスターあたり約$73/月

### 違い4: Azure Hybrid Benefit に相当するものが違う

| | Azure | AWS |
|---|---|---|
| Windows Server | Azure Hybrid Benefit（SAあり社内ライセンスを持ち込み） | **License Included**（従量課金）または **BYOL**（Dedicated Host が必要な場合あり） |
| SQL Server | Azure Hybrid Benefit | RDS の License Included / BYOL |

**AWSでWindows/SQL ServerのBYOLをする場合、Dedicated Host が必要になるケースがあります。** ライセンス条件がAzureより制約が多く、コストメリットが出ないことがあります。

Windows ワークロードのコストは Azure の方が有利なことが多く、これは AWS vs Azure の選定で実際によく議論になる点です。

→ [AWS での Windows ライセンス](https://aws.amazon.com/jp/windows/resources/licensing/)
→ [AWS License Manager](https://docs.aws.amazon.com/ja_jp/license-manager/latest/userguide/license-manager.html)

### 違い5: 一括請求 (Consolidated Billing) の効果

Organizations で複数アカウントをまとめると:

1. **請求が1本化される**（管理アカウントに集約）
2. **ボリュームディスカウントが組織全体で計算される**（S3、データ転送等の階層料金）
3. **Savings Plans / RI が組織全体で共有される** ⭐

**3番目が重要です。** Prodアカウントで購入したSavings Plansの余剰分が、Devアカウントの使用量に自動的に適用されます。

ただし共有したくない場合は、Billing コンソールで**RI/SP の割引共有をオフ**にできます（部門別に厳密に配賦したい場合）。

→ [一括請求](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/consolidated-billing.html)

---

## ④ 実務での設計判断

### 判断1: コスト管理の初期セットアップ（Day 1）

```
[ ] Billing コンソールへのIAMアクセスを有効化
      （既定ではrootユーザーしか請求情報を見られない）
[ ] コスト配分タグを有効化（System / Environment / Owner / CostCenter）
      ★これを最初にやらないと過去分が見られない
[ ] AWS Budgets で予算アラート
      - 月次コスト予算（実績80% / 100% / 予測120%）
      - Savings Plans のカバレッジ予算
[ ] Cost Anomaly Detection を有効化（無料）
[ ] Cost Explorer を有効化（初回有効化から24時間で使えるようになる）
[ ] コストと使用状況レポート (CUR) を S3 に出力（詳細分析用）
```

**「Billing へのIAMアクセスを有効化」を忘れると、rootユーザーでログインしないと請求が見られません。** 最初にやってください。

```bash
# 予算アラートの作成
cat > budget.json <<'EOF'
{
  "BudgetName": "monthly-cost",
  "BudgetLimit": { "Amount": "100", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
EOF

cat > notifications.json <<'EOF'
[{
  "Notification": {
    "NotificationType": "ACTUAL",
    "ComparisonOperator": "GREATER_THAN",
    "Threshold": 80,
    "ThresholdType": "PERCENTAGE"
  },
  "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "you@example.com" }]
}]
EOF

aws budgets create-budget \
  --account-id $(aws sts get-caller-identity --query Account --output text) \
  --budget file://budget.json \
  --notifications-with-subscribers file://notifications.json
```

### 判断2: コスト最適化の進め方（効果が大きい順）

```
1. 使っていないリソースを消す           … 効果: 大  手間: 小 ⭐まずこれ
     - 停止中EC2にアタッチされたままのEBS
     - 未使用のEIP / パブリックIP
     - 古いスナップショット、AMI
     - 使われていないALB、NAT Gateway
     - 空のロググループ、無期限保持のログ

2. ライトサイジング                     … 効果: 大  手間: 中
     - Compute Optimizer の推奨に従う
     - gp2 → gp3（約20%減、無停止）
     - 過大なRDSインスタンスクラス

3. Graviton (ARM64) への移行            … 効果: 中〜大  手間: 中
     - EC2 / RDS / Lambda / Fargate すべてで約20%安い

4. Savings Plans の購入                 … 効果: 大  手間: 小
     - ベースライン負荷に対して Compute SP

5. スポットインスタンスの活用           … 効果: 大  手間: 中
     - ステートレスなワーカー、バッチ、開発環境

6. ストレージの階層化                   … 効果: 中
     - S3 Intelligent-Tiering
     - ログの Glacier 移行

7. アーキテクチャの見直し               … 効果: 大  手間: 大
     - EC2 → Fargate → Lambda
     - NAT Gateway → VPCエンドポイント
     - 開発環境の夜間・週末停止
```

**「1」と「4」から始めてください。** 手間が小さく効果が大きいです。

### 判断3: 開発環境のコスト削減

Azureでも同じですが、AWSでは特に効果が大きいです。

| 施策 | 効果 |
|---|---|
| **夜間・週末の自動停止** | 平日9-19時のみ稼働 = 約70%削減 |
| Aurora Serverless v2 の最小ACUを0.5に | アイドル時のコスト最小化 |
| NAT Gateway を1台に集約 | 月$90削減（3AZ → 1台） |
| スポットインスタンスの利用 | 最大90%削減 |
| SCPで大型インスタンスを禁止 | 事故防止 |

夜間停止は **EventBridge Scheduler + Lambda** または **SSM Automation** で実装できます。

```bash
# 例: タグが AutoStop=true のインスタンスを停止する SSM Automation
aws ssm start-automation-execution \
  --document-name "AWS-StopEC2Instance" \
  --targets "Key=tag:AutoStop,Values=true" \
  --target-parameter-name InstanceId
```

Azure の「自動シャットダウン」機能に相当するものはAWSには標準では無いので、自分で組む必要があります。

→ [Instance Scheduler on AWS](https://aws.amazon.com/jp/solutions/implementations/instance-scheduler-on-aws/) — AWS公式のソリューション

---

## ⑤ ハンズオン

### 実習1: コスト配分タグを有効化する

```bash
# 現在のタグの状態を確認
aws ce list-cost-allocation-tags --query 'CostAllocationTags[].{Key:TagKey,Status:Status,Type:Type}' --output table

# 有効化
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status \
  'TagKey=System,Status=Active' \
  'TagKey=Environment,Status=Active'
```

**反映には最大24時間かかります。** 今すぐやっておいてください。

### 実習2: Cost Explorer でコストを分析する

```bash
# サービス別の月次コスト
aws ce get-cost-and-usage \
  --time-period Start=2026-07-01,End=2026-08-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --query 'ResultsByTime[0].Groups[?Metrics.UnblendedCost.Amount>`1`].{Service:Keys[0],Cost:Metrics.UnblendedCost.Amount}' \
  --output table
```

```bash
# タグ別のコスト（★RG単位のコストの代替）
aws ce get-cost-and-usage \
  --time-period Start=2026-07-01,End=2026-08-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=TAG,Key=System \
  --output table
```

```bash
# 日次の推移（急増を見つける）
aws ce get-cost-and-usage \
  --time-period Start=2026-08-01,End=2026-08-10 \
  --granularity DAILY \
  --metrics UnblendedCost \
  --query 'ResultsByTime[].{Date:TimePeriod.Start,Cost:Total.UnblendedCost.Amount}' \
  --output table
```

### 実習3: Savings Plans の推奨を確認する

```bash
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP \
  --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT \
  --lookback-period-in-days SIXTY_DAYS \
  --query 'SavingsPlansPurchaseRecommendation.SavingsPlansPurchaseRecommendationSummary'
```

**過去60日の使用実績から、最適なコミット額と推定節約額が算出されます。** 実務ではこれを見て購入判断をします。

### 実習4: 無駄なリソースを洗い出す

```bash
# 未アタッチのEBSボリューム
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].{Id:VolumeId,Size:Size,Type:VolumeType,Created:CreateTime}' --output table

# 未関連付けのElastic IP（★課金対象）
aws ec2 describe-addresses --query 'Addresses[?!AssociationId].{Ip:PublicIp,Alloc:AllocationId}' --output table

# gp2 ボリューム（gp3にすれば約20%安い）
aws ec2 describe-volumes --filters Name=volume-type,Values=gp2 \
  --query 'Volumes[].{Id:VolumeId,Size:Size}' --output table

# 保持期間が無期限のロググループ
aws logs describe-log-groups \
  --query 'logGroups[?!retentionInDays].{Name:logGroupName,Bytes:storedBytes}' --output table

# 古いスナップショット（90日以上前）
aws ec2 describe-snapshots --owner-ids self \
  --query "Snapshots[?StartTime<='$(date -d '90 days ago' -Iseconds 2>/dev/null || date -v-90d -Iseconds)'].{Id:SnapshotId,Size:VolumeSize,Date:StartTime}" \
  --output table
```

**このスクリプトを自分のアカウントで実行してみてください。** 想像より多くの無駄が見つかるはずです。

### 実習5: Compute Optimizer の推奨を見る

```bash
aws compute-optimizer get-ec2-instance-recommendations \
  --query 'instanceRecommendations[].{Instance:instanceArn,Current:currentInstanceType,Finding:finding,Recommended:recommendationOptions[0].instanceType,Savings:recommendationOptions[0].savingsOpportunity.estimatedMonthlySavings.value}' \
  --output table
```

Azure Advisor の「仮想マシンのサイズ変更」推奨に相当します。

### 実習6: コスト異常検知を設定する

```bash
# モニターを作成（サービス単位で異常を検知）
aws ce create-anomaly-monitor --anomaly-monitor '{
  "MonitorName": "service-monitor",
  "MonitorType": "DIMENSIONAL",
  "MonitorDimension": "SERVICE"
}'

# サブスクリプション（閾値を超える異常を通知）
aws ce create-anomaly-subscription --anomaly-subscription '{
  "SubscriptionName": "cost-anomaly-alerts",
  "MonitorArnList": ["<monitor-arn>"],
  "Subscribers": [{"Type":"EMAIL","Address":"you@example.com"}],
  "Frequency": "DAILY",
  "ThresholdExpression": {
    "Dimensions": {
      "Key": "ANOMALY_TOTAL_IMPACT_ABSOLUTE",
      "Values": ["50"],
      "MatchOptions": ["GREATER_THAN_OR_EQUAL"]
    }
  }
}'
```

**機械学習で「普段と違う支出パターン」を検知します。無料で使えるので必ず有効にしてください。**

---

## ⑥ リンク

**AWS公式**
- [AWS Cost Explorer](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/ce-what-is.html)
- [コスト配分タグ](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html) — **RGが無いAWSでの必須知識**
- [コスト配分タグの有効化](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/activating-tags.html)
- [AWS Budgets](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/budgets-managing-costs.html)
- [AWS Cost Anomaly Detection](https://docs.aws.amazon.com/ja_jp/cost-management/latest/userguide/manage-ad.html)
- [Savings Plans とは](https://docs.aws.amazon.com/ja_jp/savingsplans/latest/userguide/what-is-savings-plans.html)
- [Reserved Instances](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/ec2-reserved-instances.html)
- [一括請求](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/consolidated-billing.html)
- [コストと使用状況レポート (CUR)](https://docs.aws.amazon.com/ja_jp/cur/latest/userguide/what-is-cur.html)
- [AWS Compute Optimizer](https://docs.aws.amazon.com/ja_jp/compute-optimizer/latest/ug/what-is-compute-optimizer.html)
- [Well-Architected コスト最適化の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [AWS 料金計算ツール](https://calculator.aws/) — 設計時の見積もりに必須

**ソリューション / ツール**
- [Instance Scheduler on AWS](https://aws.amazon.com/jp/solutions/implementations/instance-scheduler-on-aws/) — 夜間停止の公式ソリューション
- [Cloud Intelligence Dashboards](https://catalog.workshops.aws/awscid/ja-JP) — **CURを使った高度なコスト分析ダッシュボード（QuickSight）。無料で構築できる**
- [AWS Pricing Calculator](https://calculator.aws/)
- [ec2instances.info](https://instances.vantage.sh/) — インスタンスタイプと価格の横断比較

**学習リソース**
- [AWS Black Belt: AWS のコスト管理](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [AWS Cost Management ブログ](https://aws.amazon.com/jp/blogs/aws-cost-management/)

---

## ⑦ 理解度チェック

1. Azureで「RG単位でコストを見る」ことをしていました。AWSで同じことをするにはどうしますか。**いつまでに**やる必要がありますか。

2. 6ヶ月運用した本番環境で「システム別のコストを出して」と言われました。コスト配分タグは未設定です。何が起きますか。

3. Reserved Instances と Savings Plans の違いを説明してください。EC2からFargateへの移行を計画している場合、どちらを選びますか。

4. Compute Savings Plans と EC2 Instance Savings Plans の違いは何ですか。それぞれどんな場合に選びますか。

5. AWSの請求で「隠れコスト」になりやすいものを5つ挙げ、それぞれの対策を述べてください。

6. 3AZ構成の開発環境で、月$150のNAT Gateway費用がかかっています。削減案を2つ挙げてください。

7. Savings Plans のユーティリゼーション率が70%でした。何が起きていますか。どうしますか。

8. コスト最適化を頼まれました。効果が大きく手間が小さいものから2つ挙げてください。

9. Windows Server のワークロードをAzureからAWSに移す検討をしています。ライセンスコストで注意すべき点は何ですか。

<details>
<summary>解答の要点</summary>

1. **コスト配分タグ**（`System` 等）を付けて、Billingコンソールで**有効化**する。**アカウント作成直後（少なくともリソースを作り始める前）** にやる必要がある。有効化前の期間のコストは遡って集計されないため。
2. **過去6ヶ月分のシステム別コストは出せない**。今からタグを付けて有効化しても、集計されるのはそれ以降の期間のみ。過去分は CUR（コストと使用状況レポート）にリソースIDが残っていれば、リソースIDとシステムの対応表を自分で作って按分するしかない。
3. RIは**特定インスタンスタイプ・リージョン**にコミット。Savings Plansは**1時間あたりの利用額($/h)**にコミットする。EC2→Fargate移行を計画しているなら **Compute Savings Plans**（EC2 / Fargate / Lambda すべてに適用される）を選ぶ。
4. Compute SP は最大66%割引だが**ファミリー・サイズ・OS・リージョンすべて変更可能で Fargate/Lambda にも適用**。EC2 Instance SP は最大72%割引だが**ファミリーとリージョンを固定**。構成が変わる可能性があるなら Compute SP、安定していてEC2固定なら EC2 Instance SP。
5. 例: ① **NAT Gateway**（VPCエンドポイントで削減）② **パブリックIPv4**（不要なものを外す）③ **CloudWatch Logs の無期限保持**（`RetentionInDays` を設定）④ **S3の不完全なマルチパートアップロード**（ライフサイクルで削除）⑤ **孤立EBSボリューム・古いスナップショット**（定期棚卸し）。他にAZ間データ転送、CloudWatchカスタムメトリクス、AWS Config の記録対象、EKSコントロールプレーン、削除待機中のKMSキー。
6. ① **S3/DynamoDB の Gateway VPCエンドポイント（無料）を作る**＋ ECR/Logs の Interface エンドポイントでデータ処理料を削減 ② 開発環境なので **NAT Gateway を1台に集約**する（AZ障害耐性は落ちるが月$90削減）。さらにNATインスタンス（t4g.nano）での代替も選択肢。
7. **コミット額を使い切れていない（買いすぎ）**。30%分が無駄になっている。ワークロードが縮小したか、購入時の見積もりが過大だった。対応は、追加購入を止め、既存SPの期限まで待つ（SPは途中解約できない）。次回購入時は Cost Explorer の推奨に従い保守的な額にする。
8. ① **使っていないリソースの削除**（未アタッチEBS、未使用EIP、古いスナップショット、無期限ログ）② **Savings Plans の購入**（Cost Explorer の推奨をそのまま使える）。加えて gp2→gp3 変換も手間が小さく効果がある。
9. **Azure Hybrid Benefit に相当する仕組みがAWSでは制約が多い**。BYOL には Dedicated Host が必要になるケースがあり、コストメリットが出ないことがある。License Included（従量課金）を選ぶと単価が上がる。Windowsワークロードは Azure の方がコスト面で有利なことが多く、移行判断の重要な検討材料になる。

</details>

---

前章: [第10章 アーキテクチャ設計](../10-architecture/) / 次章: [第12章 ハンズオン](../12-hands-on/)
