# 第2章 ネットワーク

**所要時間: 約8時間**

AWSのネットワークは **「明示的に作らないと何も繋がらない」** のが原則です。Azureが暗黙的にやってくれていたことを、全部自分で組み立てます。最初は面倒に感じますが、逆に言えば「なぜ繋がるのか」が全部見えます。

## この章のゴール

- [ ] VPC / サブネット / ルートテーブル / IGW / NAT GW の関係を図で書ける
- [ ] 「パブリックサブネット」の定義を正確に説明できる
- [ ] セキュリティグループが NSG と何が違うか説明できる（3点以上）
- [ ] SG と NACL の使い分けができる
- [ ] VPCエンドポイントが必要な理由と、Gateway型/Interface型を使い分けられる
- [ ] VPCピアリングと Transit Gateway を使い分けられる

---

## ① Azureではこうだった

```
VNet (10.0.0.0/16)
├── サブネット web  (10.0.1.0/24)  ← 全AZにまたがる
│     └ NSG をサブネットに関連付け
├── サブネット app  (10.0.2.0/24)
└── サブネット db   (10.0.3.0/24)
```

Azureエンジニアが当然だと思っていること:

| | Azureの挙動 |
|---|---|
| インターネットへの送信 | **既定で可能**。何も設定しなくてもVMからパッチが落とせる |
| ルートテーブル | 既定でシステムルートが自動生成される。UDRは必要な時だけ書く |
| NSG | サブネットとNICの両方に付けられる。**拒否ルールが書ける**。優先度で評価 |
| サブネットとAZ | サブネットは全AZにまたがる |
| PaaSへのプライベート接続 | プライベートエンドポイント / サービスエンドポイント |
| VNet間接続 | ピアリング（推移的ではない）/ Virtual WAN |

**このうち上4つが、AWSでは全部違います。**

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Virtual Network (VNet) | **VPC** | [VPC とは](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/what-is-amazon-vpc.html) |
| サブネット | **サブネット（単一AZ）** ⚠️ | [サブネット](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/configure-subnets.html) |
| ネットワークセキュリティグループ (NSG) | **セキュリティグループ (SG)** ⚠️ | [セキュリティグループ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-security-groups.html) |
| （NSGのサブネット適用に近い） | **ネットワークACL (NACL)** ⚠️ | [ネットワークACL](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-network-acls.html) |
| ルートテーブル（システムルート自動） | **ルートテーブル（明示的）** ⚠️ | [ルートテーブル](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Route_Tables.html) |
| （インターネット送信は既定で可） | **Internet Gateway (IGW)** ⚠️ | [インターネットゲートウェイ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Internet_Gateway.html) |
| NAT Gateway | **NAT Gateway** | [NATゲートウェイ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-nat-gateway.html) |
| プライベートエンドポイント | **VPCエンドポイント (Interface型)** | [PrivateLink](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/what-is-privatelink.html) |
| サービスエンドポイント | **VPCエンドポイント (Gateway型)** — S3/DynamoDBのみ | [Gatewayエンドポイント](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/gateway-endpoints.html) |
| VNetピアリング | **VPCピアリング** | [VPCピアリング](https://docs.aws.amazon.com/ja_jp/vpc/latest/peering/what-is-vpc-peering.html) |
| Virtual WAN / ハブ&スポーク | **Transit Gateway** | [Transit Gateway](https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html) |
| ExpressRoute | **Direct Connect** | [Direct Connect](https://docs.aws.amazon.com/ja_jp/directconnect/latest/UserGuide/Welcome.html) |
| VPN Gateway | **Site-to-Site VPN** | [Site-to-Site VPN](https://docs.aws.amazon.com/ja_jp/vpn/latest/s2svpn/VPC_VPN.html) |
| Azure DNS | **Route 53** | [Route 53](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/Welcome.html) |
| Private DNS Zone | **Route 53 Private Hosted Zone** | [プライベートホストゾーン](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/hosted-zones-private.html) |
| DNS Private Resolver | **Route 53 Resolver エンドポイント** | [Route 53 Resolver](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/resolver.html) |
| Azure Firewall | **AWS Network Firewall** | [Network Firewall](https://docs.aws.amazon.com/ja_jp/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) |
| Traffic Manager | **Route 53 ルーティングポリシー** | [ルーティングポリシー](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/routing-policy.html) |
| Front Door / Azure CDN | **CloudFront**（+ Global Accelerator） | [CloudFront](https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |
| NSG フローログ | **VPC フローログ** | [VPCフローログ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs.html) |
| Network Watcher | **VPC Reachability Analyzer / Network Access Analyzer** | [Reachability Analyzer](https://docs.aws.amazon.com/ja_jp/vpc/latest/reachability/what-is-reachability-analyzer.html) |

Microsoft公式の逆引き: [AWS と Azure ネットワークオプションの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/networking)

---

## ③ 決定的な違い

### 違い1: インターネットに出るには明示的な配線が必要 ★最重要

Azureで作ったVMは、何も設定しなくても `apt update` が通ります。AWSでは通りません。

**AWSでインターネットに出るための3点セット:**

```
1. Internet Gateway (IGW) を VPC にアタッチする
2. ルートテーブルに 0.0.0.0/0 → IGW のルートを書く
3. そのルートテーブルをサブネットに関連付ける
```

さらにインスタンス側にパブリックIP（またはEIP）が必要です。

**「パブリックサブネット」の正確な定義:**

> パブリックサブネットとは、**関連付けられたルートテーブルに `0.0.0.0/0 → IGW` のルートがあるサブネット**のこと。

サブネットに「パブリック」というフラグやプロパティは存在しません。ルートテーブルの中身がすべてです。これはAzureから来ると非常に分かりにくい点です。

```
[パブリックサブネット]                  [プライベートサブネット]
ルートテーブル:                          ルートテーブル:
  10.0.0.0/16 → local                     10.0.0.0/16 → local
  0.0.0.0/0   → igw-xxxx    ★             0.0.0.0/0   → nat-xxxx  ★
```

**プライベートサブネットからの送信（アウトバウンド）には NAT Gateway が必要です。** Azureでも「送信専用アクセス」を明示的に構成する動きになっていますが（既定送信アクセスの廃止）、AWSは最初からこれが必須でした。

→ [インターネットゲートウェイを使用してインターネットに接続する](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Internet_Gateway.html)

### 違い2: セキュリティグループは NSG と別物 ★事故りやすい

| | Azure NSG | AWS セキュリティグループ |
|---|---|---|
| **拒否ルール** | **書ける**（Deny） | **書けない。Allowのみ** ⚠️⚠️ |
| 評価方法 | 優先度順（100〜4096）、最初にマッチしたルールで確定 | 優先度なし。**全SGのAllowルールの和集合** |
| ステート | ステートフル | ステートフル（同じ） |
| 適用先 | サブネット / NIC | **ENI（NIC相当）のみ**。サブネットには付かない ⚠️ |
| 複数適用 | サブネットとNICの両方（両方で許可が必要） | 1つのENIに**最大5つ**のSGを付けられる（**和集合**） |
| 参照 | サービスタグ / ASG（アプリケーションセキュリティグループ） | **他のSGのIDを送信元に指定できる** ⚠️ |
| 既定のアウトバウンド | 既定で許可 | 既定で全許可（新規SGは全アウトバウンド許可） |
| 既定のインバウンド | VNet内は既定で許可 | **全拒否**（何も許可されていない） |

**特に理解すべき2点:**

#### (a) 拒否ルールが書けない

Azureで「特定IPだけブロック」をNSGのDenyルールでやっていたなら、AWSではSGでは実現できません。**NACL**を使うか、WAF/Network Firewallを使います。

SGは「ホワイトリストのみ」と割り切ってください。

#### (b) 送信元にSGのIDを指定できる（これは強力）

```
SG-web  : インバウンド 443 from 0.0.0.0/0
SG-app  : インバウンド 8080 from sg-web         ★ IPではなくSGを指定
SG-db   : インバウンド 3306 from sg-app         ★
```

これにより、**IPアドレスやサブネットCIDRを一切書かずに階層防御が組めます**。インスタンスが増減してもルール変更が不要です。Azureのアプリケーションセキュリティグループ (ASG) が近い機能ですが、AWSのSG参照の方が普及しており、実務ではこれが標準です。

**Azure経験者が最初にやるべき頭の切り替えはこれです。** AWSのSGルールにCIDRを書き始めたら、SG参照でできないか一度立ち止まってください。

→ [セキュリティグループのルール](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/security-group-rules.html)

### 違い3: NACL はステートレス ★ハマる

NACLはサブネットに適用されるファイアウォールで、一見「Azureのサブネット適用NSG」に見えます。しかし:

| | セキュリティグループ | ネットワークACL |
|---|---|---|
| 適用先 | ENI | **サブネット** |
| ステート | **ステートフル**（戻りは自動許可） | **ステートレス**（戻りも明示的に許可が必要）⚠️ |
| ルール | Allowのみ | **Allow と Deny 両方** |
| 評価 | 全ルールの和集合 | **ルール番号の昇順**、最初にマッチで確定 |
| 既定 | インバウンド全拒否 / アウトバウンド全許可 | デフォルトNACLは**全許可** |

**ステートレスの罠:**

インバウンド80番を許可しても、**アウトバウンドのエフェメラルポート（1024-65535）を許可しないと応答が返りません**。

```
インバウンド:  100  TCP 80          0.0.0.0/0  ALLOW
アウトバウンド: 100  TCP 1024-65535  0.0.0.0/0  ALLOW   ★これを忘れると通信不能
```

Azure NSGはステートフルなのでこの考慮は不要でした。**NACLで謎の疎通不能が起きたら、まずエフェメラルポートを疑ってください。**

**実務での方針**: NACLは基本的にデフォルト（全許可）のまま使い、SGで制御する。NACLを触るのは以下のケースだけです。

- 特定IP/CIDRを確実にブロックしたい（SGではDenyが書けないため）
- コンプライアンス要件でサブネット境界の統制が要求されている
- DBサブネットに「インターネットへの経路を絶対に作らせない」多層防御

→ [ネットワークACL](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-network-acls.html)

### 違い4: ルートテーブルは全部自分で書く

Azureのシステムルートは自動生成され、UDRは例外的に書くものでした。AWSでは:

- VPC内通信のルート (`10.0.0.0/16 → local`) だけが自動生成される
- **それ以外は全部自分で書く**
- 1サブネットには**1つのルートテーブルだけ**が関連付けられる（明示しなければVPCのメインルートテーブル）

Azureにあった便利なUDRの `Next hop type: VirtualAppliance` に相当するのが、ターゲットにENIやGateway Load Balancer Endpointを指定するルートです。

**ミドルボックス（FW アプライアンス）を通す構成では、Gateway Load Balancer を使うのが現代的です。**
→ [Gateway Load Balancer](https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/gateway/introduction.html)

### 違い5: NAT Gateway はAZごとに必要で、しかも高い

| | Azure NAT Gateway | AWS NAT Gateway |
|---|---|---|
| 配置 | サブネットに関連付け（ゾーン冗長も可） | **1つのパブリックサブネット = 1つのAZ に配置** |
| 冗長化 | ゾーン冗長オプションあり | **AZごとに1台ずつ立てる**（3AZなら3台） |
| コスト | 時間課金 + データ処理料 | 時間課金 + **データ処理料（$/GB）** |

AWSのNAT Gatewayは、**東京リージョンで1台あたり月額 約$45 + データ処理料** かかります。3AZ構成なら約$135/月が固定でかかり、これは小規模システムでは無視できない金額です。

**コスト削減の定石:**

1. **VPCエンドポイントを使う**（後述）。S3/DynamoDB/ECR/CloudWatch Logs へのトラフィックはNAT Gatewayを経由させない
2. 開発環境では NAT Gateway を1台に集約（AZ障害耐性は落ちる）
3. 開発環境では NAT インスタンス（t4g.nano のEC2）で代替する手もある

**「NAT Gatewayの請求が想像より高い」はAWS初学者が必ず通る道です。** 特に、ECR からのコンテナイメージPullやCloudWatch Logsへのログ送信がNAT経由になっていると、データ処理料が積み上がります。

→ [NATゲートウェイの料金](https://aws.amazon.com/jp/vpc/pricing/)

### 違い6: VPCエンドポイント — 2種類ある

AzureのプライベートエンドポイントとサービスエンドポイントがAWSでも2種類に対応します。

| | Gateway エンドポイント | Interface エンドポイント (PrivateLink) |
|---|---|---|
| 対応サービス | **S3 と DynamoDB のみ** | 大半のAWSサービス |
| 仕組み | **ルートテーブルにルートを追加** | サブネットに**ENIを作成**し、プライベートIPを払い出す |
| 料金 | **無料** | 時間課金 + データ処理料 |
| DNS | パブリックDNS名のまま（ルーティングで解決） | プライベートDNS名で解決される |
| Azure相当 | サービスエンドポイント | プライベートエンドポイント |

**Gatewayエンドポイントは無料なので、S3とDynamoDBを使うVPCには無条件で作ってください。** NAT Gatewayのデータ処理料をそのぶん削減できます。

Interfaceエンドポイントは有料（1エンドポイント・1AZあたり月$10程度 + データ処理料）なので、NAT Gatewayのコストと比較して判断します。ECS/EKSでECRからイメージをPullする場合、`ecr.api` / `ecr.dkr` / `s3`(Gateway) / `logs` の4つを作るのが定番です。

→ [VPCエンドポイントの種類](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/concepts.html)
→ [PrivateLinkと統合されているAWSサービス](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/aws-services-privatelink-support.html)

### 違い7: VPCピアリングは推移的ルーティングができない

これはAzureのVNetピアリングと同じ制約です（Azureも推移的ルーティング不可）。ただしAWSの方が制約が厳しい点があります。

| | AWS VPCピアリング |
|---|---|
| 推移的ルーティング | ❌ 不可（A-B, B-C があってもA-Cは通信不可） |
| CIDR重複 | ❌ 不可 |
| ピア先のIGW/NAT GWの利用 | ❌ 不可 |
| ピア先のVPCエンドポイントの利用 | ❌ 不可 |
| リージョン跨ぎ | ✅ 可能 |
| アカウント跨ぎ | ✅ 可能 |

VPCが3つを超えたら、ピアリングのフルメッシュ（N×(N-1)/2 本）は破綻します。**Transit Gateway** に移行してください。Azureの Virtual WAN / ハブ&スポークに相当します。

| 規模 | 推奨 |
|---|---|
| VPC 2〜3個 | VPCピアリング |
| VPC 4個以上 / オンプレ接続あり / マルチアカウント | **Transit Gateway** |

→ [Transit Gateway とは](https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html)

### 違い8: DNS の考え方

| | Azure | AWS |
|---|---|---|
| VNet/VPC内の名前解決 | Azure提供DNS (168.63.129.16) | **AmazonProvidedDNS**（VPC CIDRの `.2`。例: `10.0.0.2`） |
| プライベートゾーン | Private DNS Zone をVNetにリンク | **Route 53 Private Hosted Zone** をVPCに関連付け |
| オンプレとの相互解決 | DNS Private Resolver | **Route 53 Resolver インバウンド/アウトバウンドエンドポイント** |
| 有効化 | 既定で有効 | **VPCの `enableDnsSupport` と `enableDnsHostnames` を有効にする必要がある** ⚠️ |

**`enableDnsHostnames` を有効にし忘れると、VPCエンドポイントのプライベートDNSが機能しません。** IaCで新規VPCを作る際は必ず両方 `true` にしてください。

→ [VPC の DNS 属性](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-dns.html)

---

## ④ 実務での設計判断

### 判断1: 標準的な3層VPC構成

```
VPC 10.0.0.0/16 (ap-northeast-1)

┌─ AZ: 1a ──────────┐ ┌─ AZ: 1c ──────────┐ ┌─ AZ: 1d ──────────┐
│ Public  10.0.0.0/22│ │ Public  10.0.4.0/22│ │ Public  10.0.8.0/22│
│   ├ ALB           │ │   ├ ALB           │ │   ├ ALB           │
│   └ NAT GW        │ │   └ NAT GW        │ │   └ NAT GW        │
├───────────────────┤ ├───────────────────┤ ├───────────────────┤
│ Private 10.0.16.0/22│ │Private 10.0.20.0/22│ │Private 10.0.24.0/22│
│   └ アプリ(ECS/EC2)│ │   └ アプリ         │ │   └ アプリ         │
├───────────────────┤ ├───────────────────┤ ├───────────────────┤
│ Isolated 10.0.32.0/22││Isolated 10.0.36.0/22││Isolated 10.0.40.0/22│
│   └ RDS            │ │   └ RDS            │ │   └ RDS            │
└───────────────────┘ └───────────────────┘ └───────────────────┘

ルートテーブル:
  Public   : 0.0.0.0/0 → IGW
  Private  : 0.0.0.0/0 → NAT GW (同一AZのもの)   ★AZごとに別のルートテーブル
  Isolated : 0.0.0.0/0 のルートなし（インターネット経路を持たない）
```

**Isolated（隔離）サブネットの `0.0.0.0/0` を意図的に作らない**のがポイントです。RDSがインターネットに出る必要はなく、出られないことが多層防御になります。

**Privateサブネットのルートテーブルは AZごとに分ける**必要があります。全AZで同じNAT Gatewayを指すと、AZ間データ転送料が発生し、そのAZが落ちたとき全滅します。

### 判断2: セキュリティグループの設計

SG参照によるチェーンを組んでください。

| SG名 | インバウンド | 用途 |
|---|---|---|
| `sg-alb` | 443 from `0.0.0.0/0` | ALB |
| `sg-app` | 8080 from **`sg-alb`** | アプリ |
| `sg-db` | 3306 from **`sg-app`** | RDS |
| `sg-vpce` | 443 from **`sg-app`** | VPCエンドポイント |

CIDRを一切書いていない点に注目してください。

### 判断3: VPCエンドポイントをどこまで作るか

**無条件で作るべき（無料）:**
- S3 (Gateway型)
- DynamoDB (Gateway型)

**ECS/EKS を使うなら（NAT Gatewayコスト削減効果が大きい）:**
- `com.amazonaws.<region>.ecr.api`
- `com.amazonaws.<region>.ecr.dkr`
- `com.amazonaws.<region>.logs`（CloudWatch Logs）

**必要に応じて:**
- `secretsmanager` / `ssm` / `ssmmessages` / `ec2messages`（Session Manager 用）
- `kms` / `sts` / `sqs` / `sns`

> **Session Manager を Privateサブネットで使う場合**、`ssm` / `ssmmessages` / `ec2messages` の3つのInterfaceエンドポイントを作れば、**NAT Gatewayもインターネット経路も無しでEC2にシェル接続できます**。Azure Bastion より安価で、踏み台サーバーも不要です。→ [第8章](../08-observability-ops/)

### 判断4: 大規模ネットワークの構成

```
                    [ Network アカウント ]
                    ┌──────────────────┐
   オンプレ ─DX/VPN─┤ Transit Gateway  ├─── Inspection VPC
                    └────────┬─────────┘    (Network Firewall)
                             │ RAM で他アカウントに共有
        ┌────────────────────┼────────────────────┐
   [Prod アカウント]    [Dev アカウント]     [Shared アカウント]
     Prod VPC             Dev VPC             Shared VPC
```

Transit Gateway は [AWS Resource Access Manager (RAM)](https://docs.aws.amazon.com/ja_jp/ram/latest/userguide/what-is.html) で他アカウントに共有します。Azureの Virtual WAN + Lighthouse 的な構成に相当します。

TGWのルートテーブルを分けることで、「Devから Prod へは通信させない」といった分離が可能です。

---

## ⑤ ハンズオン

### 実習1: 3層VPCを CloudFormation で作る

`vpc-3tier.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 2AZ 3層VPC（Azure経験者向けの最小構成）

Resources:
  # ---------- VPC ----------
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsSupport: true        # ★忘れるとVPCエンドポイントのDNSが効かない
      EnableDnsHostnames: true      # ★同上
      Tags: [{ Key: Name, Value: study-vpc }]

  # ---------- Internet Gateway（★Azureには無い明示的な配線） ----------
  Igw:
    Type: AWS::EC2::InternetGateway
    Properties:
      Tags: [{ Key: Name, Value: study-igw }]

  IgwAttach:
    Type: AWS::EC2::VPCGatewayAttachment
    Properties:
      VpcId: !Ref Vpc
      InternetGatewayId: !Ref Igw

  # ---------- サブネット（★AZごとに作る） ----------
  PublicSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.0.0/22
      AvailabilityZone: !Select [0, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: study-public-a }]

  PublicSubnetC:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.4.0/22
      AvailabilityZone: !Select [1, !GetAZs '']
      MapPublicIpOnLaunch: true
      Tags: [{ Key: Name, Value: study-public-c }]

  PrivateSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.16.0/22
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags: [{ Key: Name, Value: study-private-a }]

  PrivateSubnetC:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.20.0/22
      AvailabilityZone: !Select [1, !GetAZs '']
      Tags: [{ Key: Name, Value: study-private-c }]

  IsolatedSubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.32.0/22
      AvailabilityZone: !Select [0, !GetAZs '']
      Tags: [{ Key: Name, Value: study-isolated-a }]

  IsolatedSubnetC:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.36.0/22
      AvailabilityZone: !Select [1, !GetAZs '']
      Tags: [{ Key: Name, Value: study-isolated-c }]

  # ---------- NAT Gateway（★AZごとに1台） ----------
  NatEipA:
    Type: AWS::EC2::EIP
    Properties: { Domain: vpc }

  NatGwA:
    Type: AWS::EC2::NatGateway
    Properties:
      AllocationId: !GetAtt NatEipA.AllocationId
      SubnetId: !Ref PublicSubnetA
      Tags: [{ Key: Name, Value: study-nat-a }]

  # ---------- ルートテーブル ----------
  PublicRt:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: study-rt-public }]

  PublicDefaultRoute:                       # ★これがあるからパブリックサブネットになる
    Type: AWS::EC2::Route
    DependsOn: IgwAttach
    Properties:
      RouteTableId: !Ref PublicRt
      DestinationCidrBlock: 0.0.0.0/0
      GatewayId: !Ref Igw

  PublicRtAssocA:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties: { RouteTableId: !Ref PublicRt, SubnetId: !Ref PublicSubnetA }
  PublicRtAssocC:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties: { RouteTableId: !Ref PublicRt, SubnetId: !Ref PublicSubnetC }

  PrivateRtA:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: study-rt-private-a }]

  PrivateDefaultRouteA:
    Type: AWS::EC2::Route
    Properties:
      RouteTableId: !Ref PrivateRtA
      DestinationCidrBlock: 0.0.0.0/0
      NatGatewayId: !Ref NatGwA
  PrivateRtAssocA:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties: { RouteTableId: !Ref PrivateRtA, SubnetId: !Ref PrivateSubnetA }

  # Isolated用: 0.0.0.0/0 のルートを「作らない」ことがセキュリティ設計
  IsolatedRt:
    Type: AWS::EC2::RouteTable
    Properties:
      VpcId: !Ref Vpc
      Tags: [{ Key: Name, Value: study-rt-isolated }]
  IsolatedRtAssocA:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties: { RouteTableId: !Ref IsolatedRt, SubnetId: !Ref IsolatedSubnetA }
  IsolatedRtAssocC:
    Type: AWS::EC2::SubnetRouteTableAssociation
    Properties: { RouteTableId: !Ref IsolatedRt, SubnetId: !Ref IsolatedSubnetC }

  # ---------- S3 Gateway エンドポイント（★無料なので必ず作る） ----------
  S3Endpoint:
    Type: AWS::EC2::VPCEndpoint
    Properties:
      VpcId: !Ref Vpc
      ServiceName: !Sub 'com.amazonaws.${AWS::Region}.s3'
      VpcEndpointType: Gateway
      RouteTableIds: [!Ref PrivateRtA, !Ref IsolatedRt]

  # ---------- セキュリティグループ（★SG参照チェーン） ----------
  AlbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: ALB
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - { IpProtocol: tcp, FromPort: 443, ToPort: 443, CidrIp: 0.0.0.0/0 }
      Tags: [{ Key: Name, Value: sg-alb }]

  AppSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: App tier
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 8080
          ToPort: 8080
          SourceSecurityGroupId: !Ref AlbSg      # ★CIDRではなくSGを指定
      Tags: [{ Key: Name, Value: sg-app }]

  DbSg:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: DB tier
      VpcId: !Ref Vpc
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 3306
          ToPort: 3306
          SourceSecurityGroupId: !Ref AppSg      # ★
      Tags: [{ Key: Name, Value: sg-db }]

Outputs:
  VpcId:
    Value: !Ref Vpc
    Export: { Name: study-vpc-id }
  PrivateSubnetA:
    Value: !Ref PrivateSubnetA
  AppSgId:
    Value: !Ref AppSg
```

デプロイ:

```bash
aws cloudformation deploy --stack-name study-vpc --template-file vpc-3tier.yaml
```

> **注意**: NAT Gateway は起動している間ずっと課金されます（約$45/月 + データ処理料）。**学習が終わったら必ず削除してください。**

### 実習2: 「パブリックサブネット」の正体を確認する

```bash
VPC_ID=$(aws cloudformation describe-stacks --stack-name study-vpc \
  --query 'Stacks[0].Outputs[?OutputKey==`VpcId`].OutputValue' --output text)

aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[].{RT:RouteTableId,Name:Tags[?Key==`Name`]|[0].Value,Routes:Routes[].{Dest:DestinationCidrBlock,Target:GatewayId||NatGatewayId}}' \
  --output json
```

`study-rt-public` にだけ `0.0.0.0/0 → igw-xxx` があること、`study-rt-isolated` には `local` しか無いことを確認してください。**これがパブリック/プライベート/隔離の実体です。**

### 実習3: SG参照チェーンを確認する

```bash
aws ec2 describe-security-groups --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'SecurityGroups[].{Name:Tags[?Key==`Name`]|[0].Value,Ingress:IpPermissions[].{Port:FromPort,FromCidr:IpRanges[].CidrIp,FromSg:UserIdGroupPairs[].GroupId}}' \
  --output json
```

`sg-app` と `sg-db` の送信元がCIDRではなくSGのIDになっていることを確認してください。

### 実習4: 疎通を検証する（Reachability Analyzer）

Azureの Network Watcher の「接続のトラブルシューティング」に相当します。**実際にパケットを流さずに**、ルートテーブル・SG・NACLを解析して到達可能かを判定します。

```bash
# 例: ALBのENIから アプリのENI への到達性を検証
aws ec2 create-network-insights-path \
  --source <source-eni-or-igw-id> \
  --destination <dest-eni-id> \
  --protocol tcp --destination-port 8080

aws ec2 start-network-insights-analysis --network-insights-path-id <path-id>
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids <analysis-id>
```

**到達不能の場合、どのコンポーネント（ルートテーブル/SG/NACL）でブロックされているかを教えてくれます。** ネットワークトラブルシューティングの第一手にしてください。

→ [Reachability Analyzer](https://docs.aws.amazon.com/ja_jp/vpc/latest/reachability/what-is-reachability-analyzer.html)

### 実習5: VPCフローログを有効化する

```bash
aws ec2 create-flow-logs \
  --resource-type VPC --resource-ids $VPC_ID \
  --traffic-type ALL \
  --log-destination-type cloud-watch-logs \
  --log-group-name /aws/vpc/flowlogs \
  --deliver-logs-permission-arn <flow-logs-role-arn>
```

Azure の NSG フローログに相当します。ACCEPT/REJECT が記録されるので、SGでブロックされている通信の調査に使えます。

### 片付け（重要）

```bash
aws cloudformation delete-stack --stack-name study-vpc
aws cloudformation wait stack-delete-complete --stack-name study-vpc
```

NAT Gateway と EIP が確実に削除されたことを確認してください。

---

## ⑥ リンク

**AWS公式（必読順）**
1. [Amazon VPC とは](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/what-is-amazon-vpc.html)
2. [VPC のルートテーブル](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/VPC_Route_Tables.html) — **パブリック/プライベートの定義を理解する鍵**
3. [セキュリティグループ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-security-groups.html)
4. [ネットワークACL](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-network-acls.html) — ステートレスの説明を必ず読む
5. [AWS PrivateLink とは](https://docs.aws.amazon.com/ja_jp/vpc/latest/privatelink/what-is-privatelink.html)
6. [Transit Gateway とは](https://docs.aws.amazon.com/ja_jp/vpc/latest/tgw/what-is-transit-gateway.html)
7. [VPC の設計例](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-examples.html)
8. [Reachability Analyzer](https://docs.aws.amazon.com/ja_jp/vpc/latest/reachability/what-is-reachability-analyzer.html)
9. [VPCフローログ](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/flow-logs.html)
10. [Route 53 とは](https://docs.aws.amazon.com/ja_jp/Route53/latest/DeveloperGuide/Welcome.html)

**学習リソース**
- [AWS Black Belt: Amazon VPC 基礎編](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/) — 日本語で最も詳しいVPC解説
- [AWS Skill Builder: Networking Core](https://skillbuilder.aws/)

**Microsoft公式（逆引き）**
- [AWS と Azure ネットワークオプションの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/networking) — **サブネットとAZの違いが明記されている**

**参考記事（公式に書かれない勘所）**
- [徹底比較 AWS vs Azure — Day8: ネットワーク AWS VPC vs Azure VNet（Qiita）](https://qiita.com/555hamano/items/80fb983f4a4ed9573923)
- [VPC (AWS) vs VNet (Azure): A Comparative Deep Dive（DEV Community）](https://dev.to/prince_dumuhere_1f9367af5/vpc-aws-vs-vnet-azure-a-comparative-deep-dive-for-multi-cloud-beginners-cm6)
- [クラウドネットワーク比較: VPC/VNet/VPC Networkの概念と設定](https://juicyltd.biz/the-cloud-titans-cloud-network-comparison/)
- [EC2から他サービスへの接続設計まとめ：IAM Role ＆ VPC Endpoint](https://koheicloud.com/connection-design/) — VPCエンドポイントの実務的な使い所

---

## ⑦ 理解度チェック

1. AWSでEC2を起動したら `yum update` が通りません。Azureでは何もしなくても通っていました。確認すべき箇所を4つ挙げてください。

2. 「パブリックサブネット」の定義を、AWSの仕様に即して正確に述べてください。サブネットに `IsPublic` というプロパティはありますか。

3. Azure NSGで「特定の攻撃元IPをDenyする」ルールを書いていました。AWSのセキュリティグループで同じことができますか。できない場合の代替案は何ですか。

4. NACLでインバウンドTCP 443を許可したのに、HTTPSの応答が返ってきません。何を確認しますか。Azure NSGでこの問題が起きなかったのはなぜですか。

5. `sg-app` のインバウンドルールに `SourceSecurityGroupId: sg-alb` と書きました。この意味を説明してください。Azureで最も近い機能は何ですか。

6. 3AZ構成のシステムで、NAT Gatewayを1台だけ 1a に立て、全AZのPrivateサブネットからそこを指しています。何が問題ですか（2点）。

7. Privateサブネットのアプリから S3 に大量のデータをアップロードしています。NAT Gatewayのデータ処理料が高額です。どうしますか。

8. VPC A - VPC B、VPC B - VPC C がピアリングされています。VPC A から VPC C に通信できますか。VPCが6個に増えたらどうしますか。

9. VPCエンドポイントを作ったのに、プライベートDNS名で解決されません。VPCの設定で確認すべき属性は何ですか。

<details>
<summary>解答の要点</summary>

1. ① IGWがVPCにアタッチされているか ② サブネットのルートテーブルに `0.0.0.0/0 → IGW`(Public) または `→ NAT GW`(Private) があるか ③ SGのアウトバウンドが許可されているか ④ NACLのアウトバウンドとインバウンド（エフェメラルポート）が許可されているか。加えてPublicの場合はパブリックIPが付いているか。
2. 関連付けられたルートテーブルに `0.0.0.0/0 → Internet Gateway` のルートがあるサブネット。`IsPublic` のようなプロパティは**存在しない**。ルートテーブルの中身がすべて。
3. **できない**。セキュリティグループはAllowルールのみで、Denyが書けない。代替は ① NACLでDenyルールを書く ② AWS WAF（L7）③ AWS Network Firewall。
4. NACLは**ステートレス**なので、アウトバウンドのエフェメラルポート（1024-65535）の許可が必要。Azure NSGはステートフルで戻りトラフィックが自動的に許可されるため、この問題は起きなかった。
5. 「`sg-alb` が付いたENIからの通信のみ許可する」という意味。IPやCIDRを書かずに階層を作れる。Azureで最も近いのは**アプリケーションセキュリティグループ (ASG)**。
6. ① 1a のAZ障害で全AZのアウトバウンドが止まる（単一障害点）② 1c/1d からのトラフィックがAZをまたぐためAZ間データ転送料が発生する。
7. **S3 の Gateway型 VPCエンドポイントを作る**（無料）。ルートテーブルにS3向けルートが追加され、NAT Gatewayを経由しなくなる。
8. **できない**。VPCピアリングは推移的ルーティングをサポートしない。6個なら **Transit Gateway** に移行する（ピアリングだと15本必要になる）。
9. `enableDnsSupport` と `enableDnsHostnames` の両方が `true` になっているか。加えてエンドポイント側の `PrivateDnsEnabled` も確認。

</details>

---

前章: [第1章 アカウントとIAM](../01-account-iam/) / 次章: [第3章 コンピュート](../03-compute/)
