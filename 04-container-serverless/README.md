# 第4章 コンテナとサーバーレス

**所要時間: 約8時間**

AWSに **ECS** という Azure に存在しないオーケストレータがあること、そして **Lambda の実行モデルが Azure Functions と根本的に違う**ことが、この章の2大テーマです。

## この章のゴール

- [ ] ECS / EKS / App Runner / Lambda を要件から使い分けられる
- [ ] ECSのタスク定義・サービス・クラスターの関係を説明できる
- [ ] タスクロールとタスク実行ロールの違いを説明できる
- [ ] Lambda のコールドスタートと同時実行数の考え方を説明できる
- [ ] SQS / SNS / EventBridge を使い分けられる
- [ ] Step Functions で状態機械を書ける

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| **Azure Functions** | Consumption / Premium / Dedicated プラン。Durable Functions で状態管理。App Service基盤の上に乗っている |
| **Container Apps** | KEDA/Dapr内蔵。裏はAKSだが隠蔽されている。スケール to ゼロ |
| **Container Instances (ACI)** | コンテナを1個だけ動かす |
| **AKS** | マネージドKubernetes。**コントロールプレーンは無料** |
| **ACR** | コンテナレジストリ |
| **Service Bus** | キューとトピック/サブスクリプション。**1つのサービスで両方** |
| **Event Grid** | イベントルーティング |
| **Logic Apps** | ノーコードワークフロー。コネクタが非常に豊富 |
| **API Management** | 本格的なAPIゲートウェイ |

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Azure Functions | **AWS Lambda** ⚠️ | [Lambda とは](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/welcome.html) |
| Durable Functions | **AWS Step Functions** | [Step Functions](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/welcome.html) |
| Container Apps | **ECS on Fargate** / App Runner | [Amazon ECS](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html) |
| Container Instances (ACI) | ECS タスク単発実行 (`RunTask`) | [タスクの実行](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/ecs_run_task-v2.html) |
| AKS | **Amazon EKS** ⚠️ 有料 | [Amazon EKS](https://docs.aws.amazon.com/ja_jp/eks/latest/userguide/what-is-eks.html) |
| （相当物なし） | **Amazon ECS** — AWS独自のオーケストレータ | 同上 |
| ACR | **Amazon ECR** | [Amazon ECR](https://docs.aws.amazon.com/ja_jp/AmazonECR/latest/userguide/what-is-ecr.html) |
| Service Bus キュー | **Amazon SQS** ⚠️ | [Amazon SQS](https://docs.aws.amazon.com/ja_jp/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html) |
| Service Bus トピック | **Amazon SNS** ⚠️ | [Amazon SNS](https://docs.aws.amazon.com/ja_jp/sns/latest/dg/welcome.html) |
| Event Grid | **Amazon EventBridge** | [EventBridge](https://docs.aws.amazon.com/ja_jp/eventbridge/latest/userguide/eb-what-is.html) |
| Logic Apps | Step Functions + Lambda ⚠️ | [Step Functions](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/welcome.html) |
| API Management | **Amazon API Gateway** ⚠️ | [API Gateway](https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/welcome.html) |
| Azure Cache（KEDAスケーラ） | Lambda / ECS のイベントソースマッピング | — |
| Dapr | 相当物なし（自前 or Service Connect） | — |

---

## ③ 決定的な違い

### 違い1: ECS という Azure に無い選択肢 ★最重要

AWSには**Kubernetesではない、AWS独自のコンテナオーケストレータ「ECS」**があります。Azureには対応物がありません（Container Apps が最も近いが、抽象度が違う）。

```
                  抽象度 低 ←──────────────→ 高

AWS:    EC2 → EKS → ECS on EC2 → ECS on Fargate → App Runner → Lambda
Azure:  VM  → AKS →      ─      → Container Apps → App Service → Functions
```

**ECSとEKSの比較（実務で最も重要な判断）:**

| | ECS | EKS |
|---|---|---|
| ベース | **AWS独自** | Kubernetes |
| コントロールプレーン料金 | **無料** | **約$73/月/クラスター** ⚠️ |
| 学習コスト | 低い（AWSを知っていれば数日） | 高い（K8sの知識が必要） |
| 運用負荷 | 低い | 高い（バージョンアップ、アドオン管理） |
| エコシステム | AWSサービスとの統合が深い | K8sエコシステム全部が使える |
| 移植性 | AWS固有 | 他クラウド/オンプレに移せる |
| Azureで近いもの | Container Apps | AKS |

**判断の指針:**

- Kubernetesの知識・要件が特に無い → **ECS on Fargate**（実務ではこれが最も多い）
- 既にK8sマニフェスト資産がある / マルチクラウド前提 / K8sエコシステム（Istio, ArgoCD等）が必要 → **EKS**

**AKSのコントロールプレーンが無料なのに対し、EKSは有料**という点は、小規模システムでは無視できない差です。マイクロサービスごとにクラスタを分ける設計をするとコストが積み上がります。

→ [Amazon ECS とは](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html)
→ [Amazon EKS の料金](https://aws.amazon.com/jp/eks/pricing/)

### 違い2: ECSの構成要素

Azureに直接の対応物が無いので、ここは新規に覚える必要があります。

```
クラスター (Cluster)              … 論理的なグループ。Fargateなら実体はほぼ無い
 └── サービス (Service)           … 「タスクをN個維持する」宣言。ASG + ALB連携に相当
      └── タスク (Task)           … 実行中の実体。Podに相当
           └── コンテナ (Container)

タスク定義 (Task Definition)       … 「何を、どのリソースで動かすか」の設計図。
                                    Podマニフェストに相当。バージョン管理される
```

**タスク定義の例（要点だけ）:**

```json
{
  "family": "study-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/study-app-task-role",
  "containerDefinitions": [{
    "name": "app",
    "image": "123456789012.dkr.ecr.ap-northeast-1.amazonaws.com/study-app:v1",
    "portMappings": [{ "containerPort": 8080 }],
    "secrets": [
      { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:...:secret:db-pw" }
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/study-app",
        "awslogs-region": "ap-northeast-1",
        "awslogs-stream-prefix": "app"
      }
    }
  }]
}
```

### 違い3: タスクロール vs タスク実行ロール ★ハマる

ECSには**2つのIAMロール**が出てきます。混同すると必ず詰まります。

| ロール | 誰が使うか | 何のために |
|---|---|---|
| **タスク実行ロール** (`executionRoleArn`) | **ECSエージェント（AWS側）** | ECRからイメージをPull / CloudWatch Logsにログ書き込み / Secrets Managerから値を取得**してコンテナの環境変数に注入** |
| **タスクロール** (`taskRoleArn`) | **アプリケーションのコード** | アプリがS3/DynamoDB/SQS等を呼ぶための権限。**Azureのマネージド ID に相当** |

```
[ タスク実行ロール ]  → ECR から image を pull
                     → ログを CloudWatch に送る
                     → 起動時に Secrets を読んで環境変数にセット
        ↓ コンテナ起動
[ タスクロール ]      → アプリのSDKがこれを使って S3 / DynamoDB を叩く
```

**「ECRからイメージがPullできない」→ タスク実行ロールの問題。**
**「アプリからS3にアクセスできない」→ タスクロールの問題。**

この切り分けができるだけでトラブルシュートが速くなります。

→ [タスク実行 IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
→ [タスクの IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task-iam-roles.html)

### 違い4: Lambda と Azure Functions の実行モデルの違い ★重要

見た目は似ていますが、内部の考え方が違います。

| | Azure Functions | AWS Lambda |
|---|---|---|
| **並列モデル** | 1インスタンスが**複数リクエストを同時処理**（言語による） | **1実行環境 = 1リクエスト** ⚠️⚠️ |
| スケール単位 | インスタンス（Scale Controller が判断） | **同時実行数 (Concurrency)** |
| 最大実行時間 | Consumption: 10分 / Premium: 無制限 | **15分（固定・延長不可）** ⚠️ |
| プラン | Consumption / Flex / Premium / Dedicated | オンデマンド / **プロビジョニング済み同時実行** |
| コールドスタート対策 | Premium プランの事前ウォーム | **プロビジョニング済み同時実行** / SnapStart |
| メモリとCPU | プランで決まる | **メモリを増やすとCPUも比例して増える** ⚠️ |
| バインディング | 入力/出力バインディングが豊富 | **イベントソースマッピング**（バインディングという概念は無い） |
| ステート管理 | Durable Functions | **Step Functions**（別サービス） |

**特に重要な2点:**

#### (a) 1実行環境 = 1リクエスト

Lambdaは同時に来た10リクエストに対し、**10個の実行環境を起動します**。Azure Functionsのように「1つのインスタンス内で並列処理」はしません。

これが意味すること:
- **同時実行数がスケールの単位**。アカウント全体でデフォルト1,000（リージョンごと、緩和申請可能）
- DBコネクションプールが効きにくい → **RDS Proxy** を使う
- 同時実行数を予約 (`ReservedConcurrency`) して、他の関数への影響を隔離できる

→ [Lambda の同時実行](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/lambda-concurrency.html)

#### (b) メモリ設定がCPU性能を決める

Lambdaでは**メモリを増やすとvCPUも比例して増えます**（1,769 MB でおよそ1 vCPU相当）。

```
128 MB   → CPU 少ない → 処理に10秒 → 課金 = 128MB × 10s
1024 MB  → CPU 8倍   → 処理に1.2秒 → 課金 = 1024MB × 1.2s ← 実は安い場合がある
```

**「メモリを増やしたら速くなって、しかも安くなる」ことが頻繁に起きます。** [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning) というツールで最適値を測定するのが実務の定石です。Azure Functionsには無い発想なので必ず押さえてください。

### 違い5: Service Bus が SQS と SNS に分かれている

Azureの Service Bus は「キュー」と「トピック/サブスクリプション」を1つのサービスで提供していましたが、AWSでは別サービスです。

| | SQS | SNS | EventBridge |
|---|---|---|---|
| モデル | **キュー**（1対1、ポーリング） | **Pub/Sub**（1対多、プッシュ） | **イベントバス**（ルール駆動） |
| Azure相当 | Service Bus キュー | Service Bus トピック | Event Grid |
| 配信保証 | 最低1回（Standard）/ 正確に1回（FIFO） | 最低1回 | 最低1回 |
| 順序保証 | FIFOキューのみ | FIFOトピックのみ | なし |
| メッセージ保持 | **最大14日** | なし（即時配信、失敗はDLQへ） | なし |
| フィルタリング | なし | サブスクリプションフィルタポリシー | **イベントパターン（強力）** |
| 主な用途 | 非同期ワーカー、バックプレッシャー吸収 | ファンアウト、通知 | AWSサービス間のイベント連携、SaaS連携、スケジュール |

**実務での定番パターン: SNS → SQS ファンアウト**

```
                       ┌→ SQS-A → Lambda A
イベント発生 → SNS ────┼→ SQS-B → ECS ワーカー B
                       └→ SQS-C → Lambda C
```

SNSだけだと配信失敗時にメッセージが消えますが、間にSQSを挟むと**バッファリングとリトライが効きます**。Azure の「Service Bus トピック + サブスクリプション」が1サービスで実現していたことを、AWSでは2サービスの組み合わせで作ります。

**EventBridge を使うべき場面:**

- AWSサービスのイベント（EC2の状態変化、S3のオブジェクト作成、ECSタスクの停止等）に反応したい
- cron/rate によるスケジュール実行（Azure Functions のタイマートリガーに相当）
- SaaS（Datadog, Zendesk等）からのイベントを受けたい
- 複雑な条件でルーティングしたい

```json
// EventBridge ルール: 特定タグのEC2が停止したときに反応
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped"] }
}
```

→ [EventBridge とは](https://docs.aws.amazon.com/ja_jp/eventbridge/latest/userguide/eb-what-is.html)

### 違い6: API Gateway は API Management より軽量

| | Azure API Management | Amazon API Gateway |
|---|---|---|
| 位置づけ | フル機能のAPIゲートウェイ + 開発者ポータル | ゲートウェイ機能中心 |
| 価格 | 高い（Developerでも月数千円、Premiumは数十万円） | **リクエスト従量課金**（安い） |
| ポリシー | XMLベースの強力なポリシー言語 | マッピングテンプレート (VTL) / Lambdaオーソライザー |
| 開発者ポータル | ✅ 標準装備 | ❌ 無い |
| 種類 | 1つ | **REST API / HTTP API / WebSocket API** の3つ |

**API Gateway の3種類の使い分け:**

| 種類 | 特徴 | 選ぶ場面 |
|---|---|---|
| **HTTP API** | シンプル・**安い（REST APIの約1/3）**・低レイテンシ | ⭐ Lambda/ALBへのプロキシならこれ |
| **REST API** | 高機能（APIキー、使用量プラン、リクエスト検証、WAF、VTL変換、プライベートAPI） | 高度な機能が必要な場合 |
| **WebSocket API** | 双方向通信 | チャット、リアルタイム通知 |

**まず HTTP API を検討し、足りない機能があれば REST API にする**のが定石です。

→ [HTTP API と REST API の比較](https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/http-api-vs-rest.html)

### 違い7: Logic Apps に相当するものが弱い

Azure Logic Apps の「1,400以上のコネクタをGUIで繋ぐ」体験に相当するものは AWS にありません。

| 用途 | AWS |
|---|---|
| AWSサービス間のワークフロー | **Step Functions**（200以上のAWSサービスと直接統合） |
| SaaS連携 | EventBridge の**パートナーイベントソース** + Lambda |
| 業務ユーザー向けノーコード | Amazon AppFlow（限定的） |

**Step Functions は Durable Functions に近い**と考えてください。JSON（Amazon States Language, ASL）で状態機械を定義します。

```json
{
  "Comment": "注文処理ワークフロー",
  "StartAt": "在庫確認",
  "States": {
    "在庫確認": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": { "FunctionName": "check-inventory", "Payload.$": "$" },
      "Retry": [{ "ErrorEquals": ["States.TaskFailed"], "MaxAttempts": 3, "BackoffRate": 2 }],
      "Catch": [{ "ErrorEquals": ["States.ALL"], "Next": "エラー通知" }],
      "Next": "在庫あり?"
    },
    "在庫あり?": {
      "Type": "Choice",
      "Choices": [{ "Variable": "$.available", "BooleanEquals": true, "Next": "決済処理" }],
      "Default": "在庫切れ通知"
    },
    "決済処理": { "Type": "Task", "Resource": "arn:aws:states:::lambda:invoke", "End": true },
    "在庫切れ通知": { "Type": "Task", "Resource": "arn:aws:states:::sns:publish", "End": true },
    "エラー通知": { "Type": "Task", "Resource": "arn:aws:states:::sns:publish", "End": true }
  }
}
```

**リトライ・エラーハンドリング・並列実行・待機を宣言的に書ける**のが強みです。Lambda内でtry-catchとリトライを書くより遥かに保守しやすくなります。

Step Functions には2種類あります:

| | Standard | Express |
|---|---|---|
| 実行時間 | 最大1年 | **最大5分** |
| 課金 | 状態遷移ごと | 実行時間 × メモリ |
| 実行履歴 | 全て記録 | CloudWatch Logs のみ |
| 用途 | 長時間の業務ワークフロー | 高頻度・短時間のイベント処理 |

→ [Step Functions とは](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/welcome.html)

---

## ④ 実務での設計判断

### 判断1: コンテナ実行基盤の選択フロー

```
Kubernetes の知識・要件・資産がある？
├─ Yes → EKS
│         ├ ノード管理したくない → EKS on Fargate または Karpenter
│         └ GPU/特殊要件あり     → EKS on EC2 (マネージドノードグループ)
└─ No  → ECS
          ├ サーバー管理したくない       → ⭐ ECS on Fargate（実務の第一候補）
          ├ コスト最優先 / GPU / 特殊要件 → ECS on EC2
          └ とにかく手軽に1サービスだけ  → App Runner
```

**Azureで Container Apps を使っていたなら ECS on Fargate、AKS を使っていたなら EKS** が自然な移行先です。

### 判断2: Fargate か EC2 か

| | Fargate | ECS on EC2 |
|---|---|---|
| サーバー管理 | 不要 | 必要（AMI更新、スケーリング） |
| 課金 | vCPU/メモリ × 秒 | EC2インスタンス料金 |
| 単価 | 高め | 安め（Savings Plans / スポットが効く） |
| 起動速度 | 30秒〜1分 | 即時（既存ノードに空きがあれば） |
| GPU | ❌ | ✅ |
| デーモンコンテナ | ❌ | ✅ |
| 特権コンテナ / ホストマウント | ❌ | ✅ |

**まず Fargate を検討し、コストや機能で問題が出たらEC2に移す**のが順序です。Fargate Spot を使えば最大70%オフになります（中断あり）。

### 判断3: Lambda を選ぶ / 選ばない基準

**Lambda が向く:**
- イベント駆動（S3アップロード、DynamoDB Stream、SQS、EventBridge）
- リクエストが散発的、またはスパイクが激しい
- 実行時間が短い（数秒〜数分）
- ステートレス

**Lambda が向かない:**
- **15分を超える処理** → ECS タスク / AWS Batch / Step Functions で分割
- 常時高負荷（Fargateの方が安くなる分岐点がある）
- コールドスタートが許容できない超低レイテンシ要件 → プロビジョニング済み同時実行 or ECS
- 大きなローカルディスクが必要（`/tmp` は最大10GB）
- WebSocketの長時間接続

### 判断4: メッセージング基盤の選択

```
AWSサービスのイベントに反応したい / スケジュール実行 → EventBridge
1対多のファンアウトが必要                          → SNS（+ SQS）
非同期ワーカーへのタスク投入・バックプレッシャー   → SQS
順序保証が必要                                     → SQS FIFO / SNS FIFO
ストリーム処理・再生が必要・高スループット         → Kinesis Data Streams（第13章）
Kafka 資産がある                                   → Amazon MSK
複数ステップのワークフロー                         → Step Functions
```

**Azureの Service Bus セッション（順序保証）を使っていた場合は SQS FIFO の `MessageGroupId` に対応します。** ただしFIFOキューはスループット上限が低い（デフォルト300 TPS、バッチで3,000 TPS）ので注意してください。

### 判断5: DLQ（デッドレターキュー）を必ず設定する

Azure Service Bus は DLQ が標準装備でしたが、AWSでは**明示的に設定が必要**です。

| サービス | DLQ設定 |
|---|---|
| SQS | RedrivePolicy で DLQ と `maxReceiveCount` を指定 |
| SNS | サブスクリプションごとに RedrivePolicy |
| Lambda | `DeadLetterConfig` または **Lambda Destinations**（推奨） |
| EventBridge | ターゲットごとに DLQ |
| Step Functions | Catch で明示的にハンドリング |

**DLQ未設定でメッセージが消えるのはAWSで最も多い事故の1つです。** 必ず設定してください。

---

## ⑤ ハンズオン

### 実習1: ECR にイメージをプッシュする

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
REGION=ap-northeast-1
REPO=study-app

# リポジトリ作成（Azure Container Registry に相当）
aws ecr create-repository --repository-name $REPO \
  --image-scanning-configuration scanOnPush=true

# ログイン（az acr login に相当）
aws ecr get-login-password --region $REGION | \
  docker login --username AWS --password-stdin $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com

# ビルド & プッシュ
cat > Dockerfile <<'EOF'
FROM public.ecr.aws/nginx/nginx:alpine
RUN echo '<h1>Hello from ECS Fargate</h1>' > /usr/share/nginx/html/index.html
EOF

docker build -t $REPO .
docker tag $REPO:latest $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/$REPO:latest
docker push $ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/$REPO:latest
```

> ECRは **プライベートレジストリのイメージ保存に課金**されます。使い終わったらリポジトリを削除するか、ライフサイクルポリシーで古いイメージを自動削除してください。

### 実習2: ECS on Fargate + ALB を CloudFormation で構築

`ecs-fargate.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: ECS on Fargate + ALB

Parameters:
  VpcId: { Type: AWS::EC2::VPC::Id }
  PublicSubnets: { Type: List<AWS::EC2::Subnet::Id> }
  PrivateSubnets: { Type: List<AWS::EC2::Subnet::Id> }
  ImageUri: { Type: String }

Resources:
  Cluster:
    Type: AWS::ECS::Cluster
    Properties:
      ClusterName: study-cluster
      ClusterSettings: [{ Name: containerInsights, Value: enabled }]

  LogGroup:
    Type: AWS::Logs::LogGroup
    Properties:
      LogGroupName: /ecs/study-app
      RetentionInDays: 7          # ★指定しないと「無期限」になり課金が積み上がる

  # ---------- ★タスク実行ロール（AWS側が使う） ----------
  TaskExecutionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: ecs-tasks.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy

  # ---------- ★タスクロール（アプリのコードが使う = マネージドID相当） ----------
  TaskRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: ecs-tasks.amazonaws.com }
            Action: sts:AssumeRole
      Policies:
        - PolicyName: AppPermissions
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              # ECS Exec（コンテナへのシェル接続）用
              - Effect: Allow
                Action:
                  - ssmmessages:CreateControlChannel
                  - ssmmessages:CreateDataChannel
                  - ssmmessages:OpenControlChannel
                  - ssmmessages:OpenDataChannel
                Resource: '*'

  TaskDefinition:
    Type: AWS::ECS::TaskDefinition
    Properties:
      Family: study-app
      NetworkMode: awsvpc
      RequiresCompatibilities: [FARGATE]
      Cpu: '256'
      Memory: '512'
      ExecutionRoleArn: !GetAtt TaskExecutionRole.Arn
      TaskRoleArn: !GetAtt TaskRole.Arn
      RuntimePlatform:
        CpuArchitecture: X86_64     # Graviton を使うなら ARM64（約20%安い）
      ContainerDefinitions:
        - Name: app
          Image: !Ref ImageUri
          PortMappings: [{ ContainerPort: 80 }]
          Essential: true
          LogConfiguration:
            LogDriver: awslogs
            Options:
              awslogs-group: !Ref LogGroup
              awslogs-region: !Ref AWS::Region
              awslogs-stream-prefix: app

  AlbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ALB
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 80, ToPort: 80, CidrIp: 0.0.0.0/0 }

  TaskSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ECS tasks
      VpcId: !Ref VpcId
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          SourceSecurityGroupId: !Ref AlbSg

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
      TargetType: ip              # ★Fargateは awsvpc モードなので "ip"（"instance" ではない）
      HealthCheckPath: /

  Listener:
    Type: AWS::ElasticLoadBalancingV2::Listener
    Properties:
      LoadBalancerArn: !Ref Alb
      Port: 80
      Protocol: HTTP
      DefaultActions: [{ Type: forward, TargetGroupArn: !Ref TargetGroup }]

  Service:
    Type: AWS::ECS::Service
    DependsOn: Listener
    Properties:
      Cluster: !Ref Cluster
      TaskDefinition: !Ref TaskDefinition
      DesiredCount: 2
      LaunchType: FARGATE
      EnableExecuteCommand: true         # ★ECS Exec を有効化
      NetworkConfiguration:
        AwsvpcConfiguration:
          Subnets: !Ref PrivateSubnets
          SecurityGroups: [!Ref TaskSg]
          AssignPublicIp: DISABLED       # Privateサブネット + NAT GW or VPCエンドポイント
      LoadBalancers:
        - ContainerName: app
          ContainerPort: 80
          TargetGroupArn: !Ref TargetGroup
      DeploymentConfiguration:
        MinimumHealthyPercent: 100
        MaximumPercent: 200              # ローリング更新（新旧が一時的に共存）

Outputs:
  AlbDnsName: { Value: !GetAtt Alb.DNSName }
```

デプロイ:

```bash
aws cloudformation deploy --stack-name study-ecs \
  --template-file ecs-fargate.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides \
    VpcId=$VPC_ID \
    PublicSubnets=subnet-xxx\\,subnet-yyy \
    PrivateSubnets=subnet-aaa\\,subnet-bbb \
    ImageUri=$ACCOUNT_ID.dkr.ecr.$REGION.amazonaws.com/study-app:latest
```

### 実習3: ECS Exec でコンテナに入る

```bash
TASK_ARN=$(aws ecs list-tasks --cluster study-cluster --query 'taskArns[0]' --output text)

aws ecs execute-command --cluster study-cluster \
  --task $TASK_ARN --container app \
  --interactive --command "/bin/sh"
```

`kubectl exec` に相当します。Azure Container Apps の `az containerapp exec` と同じ体験です。

### 実習4: Lambda + API Gateway (HTTP API) を作る

`lambda-api.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Lambda + HTTP API

Resources:
  FunctionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal: { Service: lambda.amazonaws.com }
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

  Function:
    Type: AWS::Lambda::Function
    Properties:
      FunctionName: study-hello
      Runtime: python3.12
      Handler: index.handler
      Role: !GetAtt FunctionRole.Arn
      MemorySize: 512          # ★メモリを増やすとCPUも増える
      Timeout: 10
      Architectures: [arm64]   # ★Graviton で約20%安い
      Code:
        ZipFile: |
          import json, os
          def handler(event, context):
              return {
                  "statusCode": 200,
                  "headers": {"Content-Type": "application/json"},
                  "body": json.dumps({
                      "message": "Hello from Lambda",
                      "memory": os.environ.get("AWS_LAMBDA_FUNCTION_MEMORY_SIZE"),
                      "requestId": context.aws_request_id
                  })
              }

  HttpApi:
    Type: AWS::ApiGatewayV2::Api
    Properties:
      Name: study-http-api
      ProtocolType: HTTP
      Target: !GetAtt Function.Arn      # 簡易統合

  InvokePermission:
    Type: AWS::Lambda::Permission
    Properties:
      FunctionName: !Ref Function
      Action: lambda:InvokeFunction
      Principal: apigateway.amazonaws.com
      SourceArn: !Sub 'arn:aws:execute-api:${AWS::Region}:${AWS::AccountId}:${HttpApi}/*'

Outputs:
  ApiEndpoint: { Value: !GetAtt HttpApi.ApiEndpoint }
```

```bash
aws cloudformation deploy --stack-name study-lambda \
  --template-file lambda-api.yaml --capabilities CAPABILITY_IAM

API=$(aws cloudformation describe-stacks --stack-name study-lambda \
  --query 'Stacks[0].Outputs[?OutputKey==`ApiEndpoint`].OutputValue' --output text)
curl $API
```

**同じリクエストを連続で送ってレスポンスタイムを比較してください。** 1回目（コールドスタート）と2回目以降の差が体感できます。

### 実習5: SQS + Lambda（DLQ付き）

```bash
# DLQを先に作る
aws sqs create-queue --queue-name study-dlq

DLQ_ARN=$(aws sqs get-queue-attributes \
  --queue-url $(aws sqs get-queue-url --queue-name study-dlq --query QueueUrl --output text) \
  --attribute-names QueueArn --query 'Attributes.QueueArn' --output text)

# メインキュー（★DLQを必ず設定する）
aws sqs create-queue --queue-name study-queue \
  --attributes "{\"RedrivePolicy\":\"{\\\"deadLetterTargetArn\\\":\\\"$DLQ_ARN\\\",\\\"maxReceiveCount\\\":\\\"3\\\"}\"}"

# メッセージ送信
QUEUE_URL=$(aws sqs get-queue-url --queue-name study-queue --query QueueUrl --output text)
aws sqs send-message --queue-url $QUEUE_URL --message-body '{"orderId":"12345"}'

# 受信
aws sqs receive-message --queue-url $QUEUE_URL
```

`maxReceiveCount: 3` = 3回処理に失敗したらDLQに移動、という意味です。

### 実習6: Step Functions で状態機械を動かす

コンソールの [Step Functions Workflow Studio](https://console.aws.amazon.com/states/) で GUI から作るのが最も理解が早いです。上の③にあるASLをコピーして貼り付け、実行結果のビジュアライゼーションを確認してください。

Durable Functions のオーケストレータ関数をコードで書くのに対し、Step Functions は**実行フローが図で見える**のが最大の利点です。

### 片付け

```bash
aws cloudformation delete-stack --stack-name study-lambda
aws cloudformation delete-stack --stack-name study-ecs
aws ecr delete-repository --repository-name study-app --force
aws sqs delete-queue --queue-url $QUEUE_URL
```

---

## ⑥ リンク

**AWS公式**
- [Amazon ECS とは](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/Welcome.html)
- [ECS タスク定義](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task_definitions.html)
- [タスク実行 IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task_execution_IAM_role.html)
- [タスクの IAM ロール](https://docs.aws.amazon.com/ja_jp/AmazonECS/latest/developerguide/task-iam-roles.html)
- [Amazon EKS とは](https://docs.aws.amazon.com/ja_jp/eks/latest/userguide/what-is-eks.html)
- [Amazon ECR とは](https://docs.aws.amazon.com/ja_jp/AmazonECR/latest/userguide/what-is-ecr.html)
- [AWS Lambda とは](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/welcome.html)
- [Lambda の同時実行](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/lambda-concurrency.html) — **Azure Functions との違いの核心**
- [Lambda のイベントソースマッピング](https://docs.aws.amazon.com/ja_jp/lambda/latest/dg/invocation-eventsourcemapping.html)
- [Amazon SQS とは](https://docs.aws.amazon.com/ja_jp/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html)
- [Amazon SNS とは](https://docs.aws.amazon.com/ja_jp/sns/latest/dg/welcome.html)
- [Amazon EventBridge とは](https://docs.aws.amazon.com/ja_jp/eventbridge/latest/userguide/eb-what-is.html)
- [AWS Step Functions とは](https://docs.aws.amazon.com/ja_jp/step-functions/latest/dg/welcome.html)
- [Amazon States Language](https://states-language.net/spec.html)
- [API Gateway: HTTP API と REST API の選択](https://docs.aws.amazon.com/ja_jp/apigateway/latest/developerguide/http-api-vs-rest.html)
- [AWS Serverless Application Model (SAM)](https://docs.aws.amazon.com/ja_jp/serverless-application-model/latest/developerguide/what-is-sam.html) — サーバーレス専用のIaC

**学習リソース**
- [AWS Black Belt: Amazon ECS / AWS Fargate](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [Serverless Land](https://serverlessland.com/) — AWS公式のサーバーレスパターン集。**非常に実用的**
- [AWS Lambda Power Tuning](https://github.com/alexcasalboni/aws-lambda-power-tuning) — メモリ設定の最適化ツール

**Microsoft公式（逆引き）**
- [Azure と AWS のコンピューティングサービスの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/compute)
- [Azure と AWS でのメッセージングサービス](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/messaging)

---

## ⑦ 理解度チェック

1. AzureのAKSは無料でしたが、EKSにはコントロールプレーン料金がかかります。マイクロサービス10個をどう配置しますか。ECSを選ぶ判断基準は何ですか。

2. ECSタスクが「ECRからイメージをPullできない」というエラーで起動しません。どちらのロールを疑いますか。アプリからS3が読めない場合はどちらですか。

3. Azure Functions で「1つのインスタンスが複数リクエストを並列処理する」前提のDBコネクションプール実装をしていました。Lambdaに移すと何が起きますか。対策は何ですか。

4. Lambdaのメモリを128MBから1024MBに増やしました。コストはどう変わる可能性がありますか。なぜですか。

5. Azure Service Bus のトピック + 3つのサブスクリプションで、それぞれ別の処理をしていました。AWSでどう構成しますか。SNSだけで組む場合の弱点は何ですか。

6. 20分かかるバッチ処理をLambdaで実装しようとしています。何が問題で、どう解決しますか（3案）。

7. `TargetType` を `instance` にしたら、Fargateタスクがターゲットグループに登録されません。なぜですか。

8. Azure Logic Apps で SaaS 連携ワークフローを組んでいました。AWSで同等のことをするには何を使いますか。ギャップは何ですか。

9. SQSでメッセージが処理されずに消えている疑いがあります。まず何を確認しますか。

<details>
<summary>解答の要点</summary>

1. EKSはクラスターあたり約$73/月なので、マイクロサービスごとにクラスタを分けるとコストが積み上がる。1クラスタに名前空間で分けて同居させるか、**Kubernetes固有の要件が無いなら ECS on Fargate を選ぶ**（コントロールプレーン無料）。ECSを選ぶ基準は「K8sの知識・エコシステム・マルチクラウド移植性が不要」なこと。
2. ECR Pull失敗は**タスク実行ロール** (`executionRoleArn`)。アプリからS3が読めないのは**タスクロール** (`taskRoleArn`)。
3. Lambdaは **1実行環境 = 1リクエスト**なので、同時実行数分だけDBコネクションが張られ、RDSの接続上限を枯渇させる。対策は **RDS Proxy** の導入、`ReservedConcurrency` による同時実行数の制限、DynamoDBのようなコネクションレスなDBへの変更。
4. **安くなる可能性がある**。Lambdaはメモリに比例してCPUも増えるため、実行時間が短縮されて `メモリ × 時間` の総量が減ることがある。Power Tuning で測定するのが定石。
5. **SNSトピック → 3つのSQSキュー → 各処理**（ファンアウトパターン）。SNSだけだと配信失敗時にメッセージが失われ、コンシューマ側のバックプレッシャーも効かない。SQSを挟むことでバッファリングとリトライが得られる。
6. Lambdaの最大実行時間は**15分**。案① ECSタスクとして実行（EventBridge Scheduler で起動）② AWS Batch ③ Step Functions で15分未満の単位に分割して直列/並列実行。
7. Fargateは `awsvpc` ネットワークモードで、タスクごとにENIとプライベートIPを持つため、ターゲットタイプは **`ip`** でなければならない。`instance` はEC2起動タイプ + bridge/host モード用。
8. **Step Functions + Lambda + EventBridge のパートナーイベントソース**。ギャップは、Logic Apps のような1,400以上のGUIコネクタが無く、SaaS連携は Lambda で自作する部分が増えること。開発者ポータルやノーコードUIも無い。
9. **DLQが設定されているか**を確認する。設定されていれば DLQ の中身を見る。未設定なら `maxReceiveCount` 超過でメッセージが破棄されている。加えて可視性タイムアウトが処理時間より短くないか、コンシューマが `DeleteMessage` を呼んでいるかを確認。

</details>

---

前章: [第3章 コンピュート](../03-compute/) / 次章: [第5章 ストレージ](../05-storage/)
