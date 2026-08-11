# 第10章 アーキテクチャ設計

**所要時間: 約6時間**

ここまでの部品を組み合わせて、**本番に耐える設計**を作る章です。AWS Well-Architected Framework を軸に、マルチアカウント戦略とDR設計を扱います。

## この章のゴール

- [ ] Well-Architected Framework の6本柱を説明できる
- [ ] Azure Well-Architected Framework との違いを説明できる
- [ ] マルチアカウント戦略を設計できる
- [ ] 4つのDR戦略をRTO/RPOとコストで選択できる
- [ ] 典型的な3層Webアプリのリファレンスアーキテクチャを書ける

---

## ① Azureではこうだった

**Azure Well-Architected Framework の5本柱:**

| 柱 | 内容 |
|---|---|
| 信頼性 (Reliability) | 障害からの回復 |
| セキュリティ (Security) | 脅威からの保護 |
| コスト最適化 (Cost Optimization) | 投資対効果 |
| オペレーショナル エクセレンス | 運用プロセス |
| パフォーマンス効率 | 需要に応じたスケール |

**Cloud Adoption Framework (CAF) とランディングゾーン:**
- エンタープライズ規模のランディングゾーン
- 管理グループ階層 (Platform / Landing Zones / Sandbox / Decommissioned)
- Azure Policy によるガードレール

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Azure Well-Architected Framework（5本柱） | **AWS Well-Architected Framework（6本柱）** ⚠️ | [AWS WAF](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/framework/welcome.html) |
| Azure Well-Architected Review | **AWS Well-Architected Tool** | [WA Tool](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/userguide/intro.html) |
| Cloud Adoption Framework (CAF) | **AWS Cloud Adoption Framework (AWS CAF)** | [AWS CAF](https://aws.amazon.com/jp/cloud-adoption-framework/) |
| エンタープライズ規模のランディングゾーン | **AWS Control Tower / Landing Zone Accelerator** | [Control Tower](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html) |
| 管理グループ階層 | **Organizations の OU 構造** | [OU の推奨構成](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) |
| Azure Advisor | **AWS Trusted Advisor** | [Trusted Advisor](https://docs.aws.amazon.com/ja_jp/awssupport/latest/user/trusted-advisor.html) |
| Azure Site Recovery | **AWS Elastic Disaster Recovery (DRS)** | [AWS DRS](https://docs.aws.amazon.com/ja_jp/drs/latest/userguide/what-is-drs.html) |
| Azure Migrate | AWS Application Migration Service (MGN) | [MGN](https://docs.aws.amazon.com/ja_jp/mgn/latest/ug/what-is-application-migration-service.html) |
| Azure Architecture Center | **AWS Architecture Center** | [Architecture Center](https://aws.amazon.com/jp/architecture/) |
| Azure Chaos Studio | **AWS Fault Injection Service (FIS)** | [FIS](https://docs.aws.amazon.com/ja_jp/fis/latest/userguide/what-is.html) |

---

## ③ 決定的な違い

### 違い1: 6本目の柱「持続可能性 (Sustainability)」

AWSは2021年に**持続可能性の柱**を追加し、6本柱になりました。Azureは5本柱です。

| AWS Well-Architected の6本柱 | Azure との対応 |
|---|---|
| 1. **運用上の優秀性** (Operational Excellence) | オペレーショナル エクセレンス |
| 2. **セキュリティ** (Security) | セキュリティ |
| 3. **信頼性** (Reliability) | 信頼性 |
| 4. **パフォーマンス効率** (Performance Efficiency) | パフォーマンス効率 |
| 5. **コスト最適化** (Cost Optimization) | コスト最適化 |
| 6. **持続可能性** (Sustainability) ★ | **なし**（AzureはCAFで別途扱う） |

**持続可能性の柱**は、環境負荷（消費電力、リソース効率）を設計判断に含めるものです。具体的な施策は多くがコスト最適化と一致します。

- 使っていないリソースを削除する
- Graviton（ARM）を使う（同等性能で消費電力が少ない）
- スポットインスタンスで余剰キャパシティを使う
- ストレージクラスの階層化
- リージョン選択（再生可能エネルギー比率）

→ [持続可能性の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html)

**AWS Well-Architected Framework の各柱の詳細:**

| 柱 | 設計原則の要点 | 一次情報 |
|---|---|---|
| 運用上の優秀性 | 運用をコードとして実行、小さく可逆的な変更、失敗から学ぶ | [Operational Excellence Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/operational-excellence-pillar/welcome.html) |
| セキュリティ | 強力なID基盤、トレーサビリティ、全レイヤーへの適用、自動化、保管時と転送時の暗号化 | [Security Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html) |
| 信頼性 | 障害からの自動復旧、復旧手順のテスト、水平スケール、キャパシティ推測をやめる | [Reliability Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/reliability-pillar/welcome.html) |
| パフォーマンス効率 | 高度な技術の民主化、数分でグローバル展開、サーバーレス、実験、メカニカルシンパシー | [Performance Efficiency Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/performance-efficiency-pillar/welcome.html) |
| コスト最適化 | クラウド財務管理、消費モデル、効率測定、差別化しない重労働をやめる、支出の帰属 | [Cost Optimization Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/cost-optimization-pillar/welcome.html) |
| 持続可能性 | 影響の理解、目標設定、使用率の最大化、新しい効率的な製品の採用 | [Sustainability Pillar](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html) |

### 違い2: マルチアカウントが前提 ★Azureとの最大の設計差

第0章で述べた通り、**AWSアカウントが事実上唯一の強いセキュリティ境界**です。Azureで「サブスクリプション1つ + RG分割」で済んでいた設計を、AWSではアカウント分割で実現します。

**AWS推奨の OU 構造:**

```
Root
├── Security OU
│    ├── Log Archive アカウント      … CloudTrail/Config のログ集約（誰も触らない）
│    └── Security Tooling アカウント … GuardDuty/Security Hub の委任管理者
├── Infrastructure OU
│    ├── Network アカウント          … Transit Gateway、Direct Connect、集中DNS
│    └── Shared Services アカウント  … 共有AMI、CI/CD、ECRレジストリ
├── Workloads OU
│    ├── Prod OU
│    │    ├── SystemA-Prod アカウント
│    │    └── SystemB-Prod アカウント
│    └── NonProd OU
│         ├── SystemA-Dev アカウント
│         └── SystemB-Dev アカウント
├── Sandbox OU                        … 個人検証。SCPで高額サービス禁止
├── Suspended OU                      … 廃止予定。SCPで全操作をDeny
└── （管理アカウント）                 … Organizations の管理のみ。ワークロードを置かない
```

Azureの管理グループ階層（Platform / Landing Zones / Sandbox / Decommissioned）と構造が似ていることに気づくはずです。**考え方は同じで、単位がサブスクリプションからアカウントに変わっただけ**です。

**アカウント分割の判断基準:**

| 分けるべき理由 | 例 |
|---|---|
| **セキュリティ境界** | 本番と開発、PCI DSS対象と非対象 |
| **課金の分離** | 部門別、プロジェクト別 |
| **サービスクォータの分離** | 大量のLambda同時実行が必要なシステム |
| **障害の影響範囲の限定** | 1システムの暴走が他に波及しない |
| **異なるコンプライアンス要件** | データレジデンシ要件がある領域 |

→ [AWS 環境の整理（Whitepaper）](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) — **この章で最も重要な一次情報**

**AWS Control Tower を使えば、この構造とガードレールが自動でセットアップされます。** Azureの「エンタープライズ規模のランディングゾーン」のデプロイに相当します。

さらに大規模・カスタマイズが必要な場合は **Landing Zone Accelerator on AWS** を使います。
→ [Landing Zone Accelerator on AWS](https://aws.amazon.com/jp/solutions/implementations/landing-zone-accelerator-on-aws/)

### 違い3: DR設計 — リージョンペアが無い

第0章で述べた通り、AWSには Azure のリージョンペアがありません。DRリージョンは自分で選定します。

**AWSが定義する4つのDR戦略:**

| 戦略 | RTO | RPO | コスト | 内容 |
|---|---|---|---|---|
| **バックアップ&リストア** | 数時間〜数日 | 数時間 | 最安 | バックアップを別リージョンにコピー。障害時に構築 |
| **パイロットライト** | 数十分 | 数分 | 低 | **DBだけレプリケーションし、アプリ層は停止状態で待機** |
| **ウォームスタンバイ** | 数分 | 数秒〜数分 | 中 | **縮小版が常時稼働**。障害時にスケールアップ |
| **マルチサイト アクティブ/アクティブ** | ほぼゼロ | ほぼゼロ | 最高 | 両リージョンで本番稼働 |

Azureの「Azure Site Recovery でVMをレプリケーション」に相当する考え方ですが、AWSではワークロードの構成要素ごとに戦略を組み立てます。

**各要素のリージョン間レプリケーション手段:**

| 要素 | 手段 |
|---|---|
| S3 | **クロスリージョンレプリケーション (CRR)** |
| RDS | **クロスリージョンリードレプリカ** / 自動バックアップのレプリケーション |
| Aurora | **Aurora Global Database**（RPO 1秒未満、RTO 1分未満）⭐ |
| DynamoDB | **グローバルテーブル**（マルチアクティブ） |
| EBS | スナップショットのリージョン間コピー / **AWS Backup** |
| AMI | `copy-image` / EC2 Image Builder のディストリビューション |
| Secrets | Secrets Manager のレプリケーション |
| EC2全体 | **AWS Elastic Disaster Recovery (DRS)**（= Azure Site Recovery 相当）|
| DNSフェイルオーバー | **Route 53 ヘルスチェック + フェイルオーバールーティング** |

→ [ディザスタリカバリのオプション（AWS公式）](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html)

**重要: まずマルチAZで十分かを検討してください。** リージョン全体の障害は稀で、多くのシステムではマルチAZ構成 + バックアップの別リージョンコピーで十分です。マルチリージョンは複雑さとコストが跳ね上がります。

### 違い4: 可用性の作り方

| | Azure | AWS |
|---|---|---|
| VMの可用性 | 可用性ゾーン / 可用性セット | **ASG + ELB + マルチAZサブネット** |
| PaaSの可用性 | ゾーン冗長オプションを選ぶだけ | サービスによる（ALBは自動、RDSはMulti-AZを明示） |
| ストレージの冗長 | LRS/ZRS/GRSを選ぶ | S3は自動でAZ横断、EBSは**単一AZ** |
| ステートの持ち方 | ゾーン冗長ディスク等 | **インスタンスに状態を持たせない**設計が前提 |

**AWSの設計哲学は「インスタンスは使い捨て (Cattle, not Pets)」です。**

```
❌ EC2にアプリの状態を持たせ、そのEC2を守る
✅ EC2は使い捨て。状態はS3/RDS/DynamoDB/ElastiCacheに置く
   → ASGが勝手に入れ替えても問題ない
```

Azureでもこの原則は同じですが、AWSはEBSがAZ固定なぶん、より強くこの設計を要求します。

### 違い5: 障害注入テスト

| Azure | AWS |
|---|---|
| Azure Chaos Studio | **AWS Fault Injection Service (FIS)** |

FISでは、AZ障害、EC2の停止、ECSタスクの停止、RDSのフェイルオーバー、ネットワーク遅延、API のスロットリングなどを意図的に発生させて、システムの回復力を検証できます。

**Well-Architected の信頼性の柱は「復旧手順をテストせよ」と明記しています。** 本番相当環境で年に数回は実施すべきです。

→ [AWS Fault Injection Service](https://docs.aws.amazon.com/ja_jp/fis/latest/userguide/what-is.html)

---

## ④ 実務での設計判断

### リファレンスアーキテクチャ1: 標準的な3層Webアプリケーション

```
                        [ ユーザー ]
                             │
                    ┌────────▼─────────┐
                    │  Route 53        │  DNS + ヘルスチェック
                    └────────┬─────────┘
                    ┌────────▼─────────┐
                    │  AWS Shield      │  DDoS（Standard は無料・自動）
                    │  AWS WAF         │  L7攻撃 ※us-east-1 に作る
                    │  CloudFront      │  CDN + TLS終端 + オリジン隠蔽
                    └────────┬─────────┘
      ┌──────────────────────┼──────────────────────┐
      │  VPC 10.0.0.0/16     │                       │
      │  ┌───────────────────▼──────────────────┐   │
      │  │ Public Subnet (1a) │ Public Subnet(1c)│   │
      │  │       ALB (internet-facing)           │   │
      │  │       NAT GW        │  NAT GW         │   │
      │  └───────────────────┬──────────────────┘   │
      │  ┌───────────────────▼──────────────────┐   │
      │  │ Private Subnet(1a) │ Private Subnet(1c)│  │
      │  │  ECS Fargate Task  │  ECS Fargate Task │  │
      │  │  （Auto Scaling）   │                   │  │
      │  └───────────────────┬──────────────────┘   │
      │  ┌───────────────────▼──────────────────┐   │
      │  │ Isolated Subnet(1a)│Isolated Subnet(1c)│  │
      │  │  Aurora Writer     │  Aurora Reader    │  │
      │  │  ElastiCache       │  ElastiCache      │  │
      │  └──────────────────────────────────────┘   │
      │                                              │
      │  VPCエンドポイント: S3(GW) / ECR / Logs / Secrets │
      └──────────────────────────────────────────────┘
                             │
              [ S3: 静的コンテンツ / ログ / バックアップ ]
```

**セキュリティグループのチェーン:**

```
sg-alb   ← 443 from 0.0.0.0/0（実際はCloudFrontのプレフィックスリストのみに絞ると尚良い）
sg-app   ← 8080 from sg-alb
sg-db    ← 5432 from sg-app
sg-cache ← 6379 from sg-app
sg-vpce  ← 443  from sg-app
```

**Well-Architected の各柱がどこに現れているか:**

| 柱 | この設計での実装 |
|---|---|
| 運用上の優秀性 | 全リソースをIaCで管理、CloudWatch + X-Ray、Session Manager |
| セキュリティ | 多層防御、Isolatedサブネット、KMS暗号化、Secrets Manager、最小権限IAM |
| 信頼性 | マルチAZ、ASG、ALBヘルスチェック、Aurora自動フェイルオーバー、AWS Backup |
| パフォーマンス効率 | CloudFrontでエッジキャッシュ、ElastiCache、Auroraリーダー、ターゲット追跡スケーリング |
| コスト最適化 | Fargate Spot、Savings Plans、S3ライフサイクル、VPCエンドポイントでNAT料金削減 |
| 持続可能性 | Graviton (ARM64)、オートスケールで過剰プロビジョニング回避 |

### リファレンスアーキテクチャ2: サーバーレスWeb API

```
[ ユーザー ]
     │
CloudFront + WAF
     │
     ├─ /*         → S3（静的サイト、OAC経由）
     └─ /api/*     → API Gateway (HTTP API)
                          │
                     Lambda（VPC外 or VPC内）
                          ├─ DynamoDB（コネクションレス）
                          ├─ S3
                          └─ EventBridge → Step Functions → 非同期処理
                                                 │
                                            SQS → Lambda（ワーカー）
                                                 └ DLQ（★必須）
```

**この構成の利点:**
- NAT Gatewayが不要（LambdaをVPC外で動かせる場合）
- スケールが自動
- アイドル時のコストがほぼゼロ

**注意点:**
- Lambda 15分制限
- コールドスタート
- RDBMSを使うなら RDS Proxy 必須（第6章）

### リファレンスアーキテクチャ3: マルチアカウント + Transit Gateway

```
                    [ オンプレミス / Azure ]
                             │ Direct Connect / Site-to-Site VPN
                    ┌────────▼──────────────────┐
                    │  Network アカウント        │
                    │   Transit Gateway          │
                    │   ├ Inspection VPC         │
                    │   │   (Network Firewall)   │
                    │   └ Route 53 Resolver EP   │
                    └────────┬──────────────────┘
                             │ RAM で共有
        ┌────────────────────┼────────────────────┐
   [Prod アカウント]    [Dev アカウント]   [Shared Services]
     Prod VPC             Dev VPC            Shared VPC
                                              (ECR, CI/CD)

   [Log Archive アカウント] ← CloudTrail / Config / VPCフローログ を集約
   [Security Tooling]      ← GuardDuty / Security Hub 委任管理者
```

**Azure の「Virtual WAN + ハブ&スポーク + 管理グループ」の構成に対応します。**

### DR設計の選択

要件からDR戦略を選ぶフローチャート:

```
リージョン全体の障害に耐える必要があるか？
├─ No → マルチAZ + 別リージョンへのバックアップコピーで十分 ⭐（多くの場合これ）
└─ Yes
    ├─ RTO 数時間以上OK   → バックアップ&リストア
    ├─ RTO 数十分         → パイロットライト（Aurora Global Database + 停止したECS）
    ├─ RTO 数分           → ウォームスタンバイ（縮小版を常時稼働）
    └─ RTO ほぼゼロ       → アクティブ/アクティブ
                             （DynamoDBグローバルテーブル + Route 53 レイテンシルーティング）
```

**コストは下に行くほど跳ね上がります。** ビジネス要件（1時間の停止でいくら損失するか）とコストを比較して決めてください。

---

## ⑤ ハンズオン

### 実習1: Well-Architected Tool でレビューする

コンソールの [AWS Well-Architected Tool](https://console.aws.amazon.com/wellarchitected/) でワークロードを定義し、6本柱の質問に答えます。

```bash
aws wellarchitected create-workload \
  --workload-name "study-webapp" \
  --description "学習用の3層Webアプリ" \
  --environment PREPRODUCTION \
  --aws-regions ap-northeast-1 \
  --lenses wellarchitected \
  --review-owner "masashi"
```

**質問に答えていくと、リスクの高い項目 (High Risk Issues) が可視化され、改善提案とドキュメントリンクが提示されます。** Azure Well-Architected Review と同じ体験です。

**これは実務で非常に有用です。** 設計レビューの前にこれを回すと、抜け漏れが機械的に洗い出されます。

### 実習2: Trusted Advisor でチェックする

```bash
# チェック項目一覧（ビジネス/エンタープライズサポート契約が必要な項目あり）
aws support describe-trusted-advisor-checks --language ja \
  --query 'checks[].{Name:name,Category:category}' --output table
```

Basic/Developer サポートでは「サービス制限」「セキュリティ」の一部のみ利用できます。Azure Advisor が無料で全機能使えるのと違う点です。

**Trusted Advisorが有料な代わりに、Security Hub や Compute Optimizer が同等の情報を提供します。**

### 実習3: マルチアカウント構成を確認する（Organizations環境がある場合）

```bash
# 組織の構造を見る
aws organizations list-roots
aws organizations list-organizational-units-for-parent --parent-id r-xxxx
aws organizations list-accounts --query 'Accounts[].{Id:Id,Name:Name,Status:Status}' --output table

# 適用されているSCPを確認
aws organizations list-policies --filter SERVICE_CONTROL_POLICY
aws organizations list-policies-for-target --target-id <ou-id> --filter SERVICE_CONTROL_POLICY
```

### 実習4: Route 53 でフェイルオーバールーティングを設定する

DR構成の要となる部分です。

```bash
# プライマリのヘルスチェックを作成
HC_ID=$(aws route53 create-health-check \
  --caller-reference "primary-$(date +%s)" \
  --health-check-config '{
    "Type":"HTTPS",
    "FullyQualifiedDomainName":"primary.example.com",
    "Port":443,
    "ResourcePath":"/health",
    "RequestInterval":30,
    "FailureThreshold":3
  }' --query 'HealthCheck.Id' --output text)
```

レコードセット（プライマリ / セカンダリ）:

```json
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "primary-tokyo",
        "Failover": "PRIMARY",
        "HealthCheckId": "HC_ID",
        "AliasTarget": {
          "HostedZoneId": "Z14GRHDCWA56QT",
          "DNSName": "primary-alb-xxx.ap-northeast-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    },
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "secondary-osaka",
        "Failover": "SECONDARY",
        "AliasTarget": {
          "HostedZoneId": "ZXXXXXX",
          "DNSName": "dr-alb-xxx.ap-northeast-3.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }
  ]
}
```

Azure Traffic Manager の優先度ルーティングに相当します。

### 実習5: FIS で障害注入テスト（AZ障害のシミュレーション）

**本番環境では絶対に実行しないでください。** 検証環境で試します。

```bash
# 実験テンプレート: 特定AZのECSタスクを停止する
cat > fis-experiment.json <<'EOF'
{
  "description": "AZ障害シミュレーション",
  "targets": {
    "Instances": {
      "resourceType": "aws:ec2:instance",
      "resourceTags": { "Environment": "dev" },
      "filters": [
        { "path": "Placement.AvailabilityZone", "values": ["ap-northeast-1a"] },
        { "path": "State.Name", "values": ["running"] }
      ],
      "selectionMode": "ALL"
    }
  },
  "actions": {
    "StopInstances": {
      "actionId": "aws:ec2:stop-instances",
      "parameters": { "startInstancesAfterDuration": "PT10M" },
      "targets": { "Instances": "Instances" }
    }
  },
  "stopConditions": [{ "source": "none" }],
  "roleArn": "arn:aws:iam::123456789012:role/FISRole"
}
EOF

aws fis create-experiment-template --cli-input-json file://fis-experiment.json
```

**確認すべきこと:**
- ALBが異常なターゲットを切り離すか
- ASGが別AZでインスタンスを起動するか
- ユーザーから見てサービスが継続しているか
- アラートが正しく飛ぶか

→ [AWS FIS のシナリオライブラリ](https://docs.aws.amazon.com/ja_jp/fis/latest/userguide/fis-scenario-library.html) — AZ障害等のシナリオがテンプレート化されている

---

## ⑥ リンク

**AWS公式（この章で最重要）**
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/framework/welcome.html) — **6本柱の一次情報**
  - [運用上の優秀性の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/operational-excellence-pillar/welcome.html)
  - [セキュリティの柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html)
  - [信頼性の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/reliability-pillar/welcome.html)
  - [パフォーマンス効率の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/performance-efficiency-pillar/welcome.html)
  - [コスト最適化の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/cost-optimization-pillar/welcome.html)
  - [持続可能性の柱](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/sustainability-pillar/sustainability-pillar.html)
- [AWS 環境の整理（マルチアカウント戦略）](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) — **必読**
- [AWS Security Reference Architecture](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/security-reference-architecture/welcome.html)
- [クラウドにおけるディザスタリカバリのオプション](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html) — **4つのDR戦略の一次情報**
- [AWS Control Tower とは](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html)
- [AWS Well-Architected Tool](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/userguide/intro.html)
- [AWS Fault Injection Service](https://docs.aws.amazon.com/ja_jp/fis/latest/userguide/what-is.html)
- [AWS Elastic Disaster Recovery](https://docs.aws.amazon.com/ja_jp/drs/latest/userguide/what-is-drs.html)

**アーキテクチャの参考**
- [AWS Architecture Center](https://aws.amazon.com/jp/architecture/) — リファレンスアーキテクチャ集
- [AWS ソリューションライブラリ](https://aws.amazon.com/jp/solutions/) — デプロイ可能なソリューション
- [AWS Prescriptive Guidance](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/) — パターンとガイド
- [Landing Zone Accelerator on AWS](https://aws.amazon.com/jp/solutions/implementations/landing-zone-accelerator-on-aws/)
- [Amazon Builders' Library](https://aws.amazon.com/jp/builders-library/) — **AWS自身がどう設計しているかの公開文書。非常に質が高い**

**学習リソース**
- [AWS Well-Architected ラボ](https://wellarchitectedlabs.com/) — ハンズオン形式で各柱を学べる
- [AWS Black Belt: AWS Well-Architected Framework](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)

**Microsoft公式（逆引き）**
- [Azure Well-Architected Framework](https://learn.microsoft.com/ja-jp/azure/well-architected/) — 5本柱との対比用

---

## ⑦ 理解度チェック

1. AWS Well-Architected Framework の6本柱を挙げてください。Azureの5本柱に無いのはどれですか。

2. Azureで「サブスクリプション1つ、RGで本番/開発を分離」していました。AWSではどう設計しますか。理由を2つ挙げてください。

3. AWS推奨のOU構造で、Log Archive アカウントと Security Tooling アカウントを分ける理由は何ですか。

4. 東京リージョンで動くシステムのDRを設計します。Azureのリージョンペアの感覚で大阪を選ぶ際、追加で確認すべきことは何ですか。

5. 4つのDR戦略を、RTOの短い順に並べてください。「DBだけレプリケーションし、アプリは停止状態で待機」はどれですか。

6. RTO 5分、RPO 1分の要件があります。Aurora を使う場合、何を使いますか。DynamoDBの場合はどうですか。

7. 「EC2にアプリの状態を持たせ、そのEC2を厳重に守る」という設計をレビューで見ました。何を指摘しますか。AWSでEBSがAZ固定であることがどう関係しますか。

8. Well-Architected の「信頼性の柱」は復旧手順のテストを求めています。AWSで実施する具体的な手段は何ですか。Azureの対応サービスは何ですか。

9. リージョン障害への対応が必要か迷っています。判断の出発点として何を確認しますか。

<details>
<summary>解答の要点</summary>

1. ① 運用上の優秀性 ② セキュリティ ③ 信頼性 ④ パフォーマンス効率 ⑤ コスト最適化 ⑥ **持続可能性**。Azureに無いのは⑥の持続可能性。
2. **アカウントを分ける**（Prod アカウント / Dev アカウント）。理由: ① AWSアカウントが事実上唯一の強いセキュリティ境界で、IAMポリシーのミスが本番に波及するのを防げる ② サービスクォータがアカウント単位なので、開発環境の負荷が本番のクォータを食い潰さない。
3. **Log Archive は監査証跡の保管庫として、誰も日常操作しない状態を保つ必要がある**（改ざん防止）。Security Tooling は GuardDuty/Security Hub の委任管理者として日常的にアナリストが操作する。役割と必要な権限が異なるため分離する。
4. **大阪リージョン (`ap-northeast-3`) で使用予定のサービスがすべて提供されているか**。AWSにはリージョンペアの概念が無く、計画メンテナンスの非同時実施保証も無い。大阪は東京より提供サービスが少ない。
5. 短い順: ① マルチサイト アクティブ/アクティブ ② ウォームスタンバイ ③ パイロットライト ④ バックアップ&リストア。「DBだけレプリケーションし、アプリは停止状態で待機」は**パイロットライト**。
6. Aurora なら **Aurora Global Database**（RPO 1秒未満、RTO 1分未満）+ アプリ層をウォームスタンバイまたはパイロットライトで待機。DynamoDB なら**グローバルテーブル**（マルチアクティブ、ほぼリアルタイム）。
7. AWSの設計哲学は「インスタンスは使い捨て (Cattle, not Pets)」。状態は S3 / RDS / DynamoDB / ElastiCache / EFS に外出しし、EC2はASGが自由に入れ替えられるようにする。**EBSは単一AZ固定なので、そのEC2が属するAZが落ちるとEBS上の状態ごと失われる**。AZ障害に耐えるには状態を外出しするしかない。
8. **AWS Fault Injection Service (FIS)** で障害注入テスト（AZ障害、インスタンス停止、RDSフェイルオーバー、ネットワーク遅延等）を実施する。Azureの対応サービスは **Azure Chaos Studio**。
9. **まずマルチAZで要件を満たせないかを確認する**。リージョン全体の障害は稀で、多くのシステムはマルチAZ + 別リージョンへのバックアップコピーで十分。マルチリージョンは複雑さとコストが跳ね上がるので、ビジネス影響（停止1時間あたりの損失）と比較して判断する。

</details>

---

前章: [第9章 IaCとDevOps](../09-iac-devops/) / 次章: [第11章 コスト管理](../11-cost/)
