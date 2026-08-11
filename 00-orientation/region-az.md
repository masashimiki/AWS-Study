# 0-2. リージョンとアベイラビリティゾーン

## ① Azureではこうだった

- **リージョン**: `japaneast` (東日本) / `japanwest` (西日本) など
- **可用性ゾーン (AZ)**: リージョン内の物理的に分離されたデータセンター群。`1` / `2` / `3` という番号で指定
- **可用性セット**: ゾーンを使わない場合の障害ドメイン/更新ドメインによる分散
- **リージョンペア**: `japaneast` ⇔ `japanwest` のように、Microsoftがあらかじめ定めたDR用のペア。計画メンテナンスがペア同時には行われない保証がある
- **重要**: Azureの**サブネットはリージョン内の全AZにまたがる**。VMをデプロイするときにゾーンを選ぶ

この最後の1点が、AWSでは正反対になります。

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| リージョン (`japaneast`) | リージョン (`ap-northeast-1`) | [リージョンとゾーン](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) |
| 可用性ゾーン (`1`,`2`,`3`) | アベイラビリティゾーン (`ap-northeast-1a`) | 同上 |
| 可用性セット | プレイスメントグループ (spread) | [プレイスメントグループ](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/placement-groups.html) |
| リージョンペア | **（存在しない）** — DRリージョンは自分で選ぶ | — |
| Azure Edge Zones | AWS Local Zones | [Local Zones](https://docs.aws.amazon.com/ja_jp/local-zones/latest/ug/what-is-aws-local-zones.html) |
| Azure Local (旧 Azure Stack HCI) | AWS Outposts | [Outposts](https://docs.aws.amazon.com/ja_jp/outposts/latest/userguide/what-is-outposts.html) |
| Azure Front Door の PoP | CloudFront エッジロケーション | [CloudFront](https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/Introduction.html) |

日本のリージョン:

| リージョン名 | コード | AZ数 |
|---|---|---|
| アジアパシフィック（東京） | `ap-northeast-1` | 4 (うち一般利用可能は3) |
| アジアパシフィック（大阪） | `ap-northeast-3` | 3 |

→ [AWS グローバルインフラストラクチャ](https://aws.amazon.com/jp/about-aws/global-infrastructure/) で最新の一覧が確認できます

---

## ③ 決定的な違い

### 違い1: サブネットはAZに固定される ★最重要

これがAWSネットワーク設計のすべての起点です。

| | Azure | AWS |
|---|---|---|
| サブネットの範囲 | **リージョン内の全AZにまたがる** | **単一AZに閉じる** |
| ゾーン指定のタイミング | VM作成時にゾーンを選ぶ | **サブネットを選ぶことで自動的にAZが決まる** |
| マルチAZ構成のサブネット数 | 1サブネットでOK | **AZの数だけサブネットを作る** |

Azureで「Webサブネット」を1つ作れば3AZに分散できました。AWSでは:

```
VPC 10.0.0.0/16
├── subnet-web-1a   10.0.1.0/24   ← ap-northeast-1a
├── subnet-web-1c   10.0.2.0/24   ← ap-northeast-1c
├── subnet-web-1d   10.0.3.0/24   ← ap-northeast-1d
├── subnet-app-1a   10.0.11.0/24
├── subnet-app-1c   10.0.12.0/24
├── subnet-app-1d   10.0.13.0/24
├── subnet-db-1a    10.0.21.0/24
├── subnet-db-1c    10.0.22.0/24
└── subnet-db-1d    10.0.23.0/24
```

**3層 × 3AZ = 9サブネット**になります。Azureなら3サブネットで済んだ構成です。これがAWSのCIDR設計を難しくしている最大の理由で、後述のCIDR設計に直結します。

→ [VPC のサブネット](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/configure-subnets.html)
→ [AWS と Azure ネットワークオプションの比較（Microsoft公式）](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/networking)

### 違い2: AZ名はアカウントごとにシャッフルされる ★事故りやすい

**`ap-northeast-1a` は、あなたのアカウントと同僚のアカウントで、物理的に別のデータセンターを指します。**

AWSは、全顧客が `1a` に集中してリソースが偏るのを防ぐため、AZ名（`1a`, `1c`, …）を**アカウントごとにランダムに物理AZへマッピング**しています。

これが問題になる場面:

- 複数アカウント間でVPCピアリングして「同じAZ内で通信させたい」（AZ間通信は課金される）
- アカウント間で「同じAZに配置されているか」を検証したい
- 障害報告で「1a で障害」と言われたとき、それが自分の 1a と同じとは限らない

解決には **AZ ID**（`apne1-az1` のような、全アカウント共通の物理AZ識別子）を使います。

```bash
aws ec2 describe-availability-zones --region ap-northeast-1 \
  --query 'AvailabilityZones[].[ZoneName,ZoneId]' --output table
```

出力例:

```
------------------------------
|  ap-northeast-1a | apne1-az4 |
|  ap-northeast-1c | apne1-az1 |
|  ap-northeast-1d | apne1-az2 |
------------------------------
```

このアカウントでは `1a` が物理的には `apne1-az4` です。別アカウントでは `1c` が `apne1-az4` かもしれません。

**Azureにはこの概念がありません。** Azureにも「論理ゾーン → 物理ゾーン」のマッピングがサブスクリプションごとに異なる仕組みはありますが（`az account list-locations` で確認する Physical Zone）、AWSほど日常的に意識する場面は多くありません。AWSでは複数アカウント設計をした瞬間に必ずぶつかります。

→ [アベイラビリティゾーン ID](https://docs.aws.amazon.com/ja_jp/ram/latest/userguide/working-with-az-ids.html)

### 違い3: 東京リージョンの「1b」は使えない

`ap-northeast-1b` は多くのアカウントで新規リソースを作成できません。歴史的経緯で、東京リージョンでは実質 `1a` / `1c` / `1d` の3つを使います。

**IaCで `1a`, `1b`, `1c` とハードコードすると失敗します。** 必ず動的に取得してください。CloudFormationなら:

```yaml
Subnet1:
  Type: AWS::EC2::Subnet
  Properties:
    AvailabilityZone: !Select [0, !GetAZs '']   # 利用可能なAZを順に取得
```

### 違い4: リージョンペアが無い = DRリージョンは自分で決める

Azureの「japaneast の相方は japanwest」という前提はAWSにはありません。

- 計画メンテナンスのペア保証は無い
- 国内DRなら `ap-northeast-1` ⇔ `ap-northeast-3`（大阪）が定番だが、**大阪は東京より提供サービスが少ない**
- データレジデンシ要件が無ければ `ap-southeast-1`（シンガポール）等も選択肢

大阪リージョンで使えるサービスは事前に確認が必要です。
→ [AWS リージョン別のサービス提供状況](https://aws.amazon.com/jp/about-aws/global-infrastructure/regional-product-services/)

### 違い5: サービスがグローバルかリージョナルか

AWSでは一部のサービスが**グローバル**で、リージョンの概念を持ちません。コンソール右上のリージョン選択が効きません。

| グローバルなAWSサービス | 備考 |
|---|---|
| IAM | ユーザー・ロール・ポリシーはグローバル |
| Route 53 | DNS |
| CloudFront | CDN |
| AWS WAF (CloudFront用) | ★`us-east-1` で作成する必要がある |
| AWS Organizations | |
| S3 | バケット名はグローバル一意だが、**データは特定リージョンに置かれる** |

**`us-east-1`（バージニア北部）の特別扱い**は要注意です。CloudFront用の証明書 (ACM) と WAF WebACL は、東京リージョンでサービスを動かしていても **`us-east-1` に作らなければなりません**。これはAzureには無い制約で、初見では必ず引っかかります。

→ [CloudFront で ACM 証明書を使う際のリージョン要件](https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/cnames-and-https-requirements.html)

### 違い6: AZ間通信は課金される

Azureでも可用性ゾーン間の通信には課金が発生しますが、AWSは金額感が異なり、設計に影響します。

- **同一AZ内**: プライベートIP通信は無料
- **AZ間（同一リージョン）**: 送信・受信の**双方向**にデータ転送料が発生
- **リージョン間**: さらに高額

マルチAZは可用性のために必須ですが、チャットの多いマイクロサービス間通信をAZをまたいで大量に流すとコストが跳ねます。設計時にトラフィックフローを意識してください。

→ [Amazon EC2 のデータ転送料金](https://aws.amazon.com/jp/ec2/pricing/on-demand/#Data_Transfer)

---

## ④ 実務での設計判断

### 判断1: 何AZ使うか

| 構成 | 用途 | 備考 |
|---|---|---|
| 1AZ | 開発・検証のみ | 本番では不可 |
| **2AZ** | 標準的な本番 | 大半のワークロードはこれで十分。RDS Multi-AZ もデフォルト2AZ |
| 3AZ | 高い可用性が必要 / Quorumが必要なシステム | ZooKeeper, etcd, Aurora など |

Azureで「ゾーン冗長 (Zone-redundant)」を選ぶだけだったものが、AWSでは**サブネット設計として明示的に現れます**。

### 判断2: CIDR設計

サブネットがAZ固定でありAZ数だけ倍増するため、Azureより広めのCIDRを取るのが定石です。

```
VPC: 10.0.0.0/16 （65,536 IP）

Public   : 10.0.0.0/20  を 3AZ に分割 → /22 × 3
Private  : 10.0.16.0/20 を 3AZ に分割 → /22 × 3
Isolated : 10.0.32.0/20 を 3AZ に分割 → /22 × 3
予約     : 10.0.48.0/20 （将来のAZ追加・新規層用）
```

**AWSは各サブネットで先頭4つ + 末尾1つ、計5つのIPを予約します。** Azureも5つ予約するので同じですが、AWSは `/28` が最小サブネットサイズである点が異なります（Azureも `/29` が最小で近い）。

→ [VPC の CIDR ブロック](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-cidr-blocks.html)
→ [サブネットで予約されるIPアドレス](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/subnet-sizing.html)

**オンプレやAzureのVNetと接続する予定があるなら、CIDRの重複は絶対に避けてください。** AWS側とAzure側で同じ `10.0.0.0/16` を使っていると、後からVPN接続する際に詰みます。組織全体のIPアドレス管理表を最初に作るべきです。[Amazon VPC IP Address Manager (IPAM)](https://docs.aws.amazon.com/ja_jp/vpc/latest/ipam/what-it-is-ipam.html) がこれを支援します。

### 判断3: リージョン選択

| 観点 | 判断材料 |
|---|---|
| レイテンシ | 日本のユーザーなら `ap-northeast-1` |
| データレジデンシ | 国内要件があれば東京/大阪に限定 |
| サービス提供状況 | 新サービスは `us-east-1` から順に展開。東京は数ヶ月遅れることがある |
| 価格 | リージョンによって単価が違う。`us-east-1` が最安の傾向 |
| DR | 東京 + 大阪 が国内DRの標準構成 |

---

## ⑤ ハンズオン

### 自分のアカウントのAZマッピングを確認する

```bash
aws ec2 describe-availability-zones --region ap-northeast-1 --output table
```

`ZoneName` と `ZoneId` の対応をメモしてください。第2章のVPC設計で使います。

### 利用可能なリージョン一覧

```bash
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
```

Azure CLI の `az account list-locations -o table` に相当します。

### 特定サービスが特定リージョンで使えるか確認

```bash
aws ssm get-parameters-by-path \
  --path /aws/service/global-infrastructure/regions/ap-northeast-3/services \
  --query 'Parameters[].Value' --output text
```

大阪リージョン (`ap-northeast-3`) で提供されているサービス一覧が取れます。これはSSMパブリックパラメータという仕組みで、Azureには相当物がありません。

→ [グローバルインフラストラクチャのパブリックパラメータ](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/parameter-store-public-parameters-global-infrastructure.html)

### CloudFormation でAZを動的に取得するサブネットを作る

`multi-az.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: AZをハードコードしないマルチAZサブネット

Resources:
  Vpc:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      EnableDnsSupport: true
      Tags: [{ Key: Name, Value: orientation-vpc }]

  SubnetA:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.0.0/22
      AvailabilityZone: !Select [0, !GetAZs '']     # 1番目のAZ
      Tags: [{ Key: Name, Value: subnet-az-0 }]

  SubnetB:
    Type: AWS::EC2::Subnet
    Properties:
      VpcId: !Ref Vpc
      CidrBlock: 10.0.4.0/22
      AvailabilityZone: !Select [1, !GetAZs '']     # 2番目のAZ
      Tags: [{ Key: Name, Value: subnet-az-1 }]

Outputs:
  SubnetAAz:
    Value: !GetAtt SubnetA.AvailabilityZone
  SubnetBAz:
    Value: !GetAtt SubnetB.AvailabilityZone
```

```bash
aws cloudformation deploy --stack-name orientation-az --template-file multi-az.yaml
aws cloudformation describe-stacks --stack-name orientation-az --query 'Stacks[0].Outputs'
```

実際にどのAZが選ばれたか確認してください。**サブネットを作った瞬間にAZが確定し、後から変更できない**ことが体感できます。Azureのサブネットには無い性質です。

片付け:

```bash
aws cloudformation delete-stack --stack-name orientation-az
```

---

## ⑥ リンク

**AWS公式**
- [リージョンとアベイラビリティゾーン](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)
- [アベイラビリティゾーン ID](https://docs.aws.amazon.com/ja_jp/ram/latest/userguide/working-with-az-ids.html) — AZ名シャッフルの一次情報
- [AWS グローバルインフラストラクチャ](https://aws.amazon.com/jp/about-aws/global-infrastructure/)
- [リージョン別のサービス提供状況](https://aws.amazon.com/jp/about-aws/global-infrastructure/regional-product-services/)
- [VPC の CIDR ブロック](https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-cidr-blocks.html)
- [Amazon VPC IPAM](https://docs.aws.amazon.com/ja_jp/vpc/latest/ipam/what-it-is-ipam.html)

**Microsoft公式（逆引き）**
- [AWS と Azure ネットワークオプションの比較](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/networking) — サブネットとAZの関係の違いが明記されている

**参考記事**
- [徹底比較 AWS vs Azure — Day8: ネットワーク AWS VPC vs Azure VNet（Qiita）](https://qiita.com/555hamano/items/80fb983f4a4ed9573923)
- [3大クラウドのネットワークサービスを比較してみた（クラウドエース）](https://cloud-ace.jp/column/detail325/)

---

## ⑦ 理解度チェック

1. Azureで「Webサブネット1つを3ゾーン冗長で使う」構成をAWSに移すと、サブネットはいくつ必要ですか。なぜですか。

2. 同僚から「1a で障害が出ているらしい」と連絡を受けました。自分のシステムが影響を受けるか、どう確認しますか。

3. CloudFormationテンプレートに `AvailabilityZone: ap-northeast-1b` と書いたらスタック作成に失敗しました。原因と、正しい書き方は何ですか。

4. 東京リージョンで動かすWebサービスに CloudFront + ACM証明書 + WAF を付けます。証明書とWAFはどのリージョンに作りますか。なぜですか。

5. Azureで japaneast ⇔ japanwest のリージョンペアを前提にDR設計をしていました。AWSで同じ設計をする際、追加で確認すべきことは何ですか。

6. マイクロサービスAとBがAZをまたいで秒間数千リクエストの通信をしています。可用性上はマルチAZが正しいですが、何を追加で検討すべきですか。

<details>
<summary>解答の要点</summary>

1. 3つ。AWSのサブネットは単一AZに閉じるため、AZごとにサブネットを作る必要がある。Azureのサブネットはリージョン内の全AZにまたがるので1つで済んだ。
2. `aws ec2 describe-availability-zones` で自分のアカウントの `1a` に対応する **AZ ID** を確認し、AWS Health Dashboard や障害情報のAZ IDと突き合わせる。AZ名はアカウントごとにシャッフルされているため、名前だけでは判断できない。
3. 東京リージョンの `ap-northeast-1b` は多くのアカウントで新規リソース作成が不可。`!Select [1, !GetAZs '']` のように動的取得する。
4. **`us-east-1`**。CloudFrontはグローバルサービスで、それに紐づくACM証明書とWAF WebACLは `us-east-1` にあるものしか参照できない仕様のため。
5. AWSにはリージョンペアという概念が無い（計画メンテナンスの非同時実施保証も無い）。大阪 `ap-northeast-3` を選ぶ場合、**使用予定のサービスが大阪で提供されているか**を個別に確認する必要がある。
6. AZ間データ転送料が双方向に課金される。可用性要件を満たしつつ、同一AZ内で完結するルーティング（トポロジ考慮ルーティング、サービスメッシュのAZ アフィニティ）やキャッシュの導入を検討する。

</details>

---

前: [0-1. メンタルモデルの入れ替え](mental-model.md) / 次: [0-3. Azure⇔AWS サービス対応表](azure-aws-service-map.md)
