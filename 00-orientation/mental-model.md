# 0-1. メンタルモデルの入れ替え — 管理階層とリソース整理

## ① Azureではこうだった

Azureのリソース整理は、きれいな4階層のツリーです。

```
Microsoft Entra テナント（ID境界）
└── ルート管理グループ
    └── 管理グループ（例: Corp / Sandbox）
        └── サブスクリプション（課金境界・クォータ境界）
            └── リソースグループ（ライフサイクル境界）
                └── リソース（VM, ストレージアカウント, …）
```

Azureエンジニアの体に染み付いている感覚:

- **リソースグループ (RG) は「まとめて消せる単位」**。検証が終わったらRGごと削除すれば片付く
- リソースは**必ず**どれか1つのRGに属する。RG無しのリソースは存在しない
- RBACのスコープは `管理グループ > サブスクリプション > RG > リソース` と階層継承する
- テナント（Entra ID）は複数サブスクリプションから共有される。**IDは1つ、サブスクは複数**

この「RGごと消せる」「IDは1箇所に集約」という2つが、AWSでは**両方とも成立しません**。

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Microsoft Entra テナント | （直接の等価物なし） | — |
| 管理グループ | AWS Organizations の **OU (組織単位)** | [AWS Organizations とは](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_introduction.html) |
| Azure Policy（管理グループ適用） | **SCP (サービスコントロールポリシー)** | [SCP](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps.html) |
| サブスクリプション | **AWSアカウント** | [AWS アカウント管理](https://docs.aws.amazon.com/ja_jp/accounts/latest/reference/accounts-welcome.html) |
| **リソースグループ** | **（存在しない）** ≒ タグ + CloudFormationスタック | [タグ付けのベストプラクティス](https://docs.aws.amazon.com/ja_jp/tag-editor/latest/userguide/tagging.html) |
| Azure RBAC | IAM ポリシー | [IAM とは](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/introduction.html) |
| Azure Lighthouse / ランディングゾーン | AWS Control Tower | [Control Tower とは](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html) |
| Azure Resource Graph | AWS Resource Explorer / Config Advanced Query | [Resource Explorer](https://docs.aws.amazon.com/ja_jp/resource-explorer/latest/userguide/welcome.html) |

Microsoft公式の逆引き: [Azure と AWS のアカウントとサブスクリプション](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/accounts) / [Azure と AWS でのリソース管理](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/resources)

AWSの階層はこうなります。

```
AWS Organizations（管理アカウントが頂点）
└── ルート
    └── OU（例: Workloads / Sandbox / Security）
        └── AWSアカウント（課金境界・クォータ境界・★セキュリティ境界）
            └── リージョン
                └── リソース（EC2, S3, …）
                    ※ RGに相当する中間層は無い
```

---

## ③ 決定的な違い

### 違い1: リソースグループが無い ★最重要

AWSには「関連リソースをまとめる第一級のコンテナ」がありません。EC2インスタンスとS3バケットとRDSは、**アカウント + リージョンの直下にフラットに並びます**。

これが実務に与える影響:

| Azureでの操作 | AWSでの代替 |
|---|---|
| RGごと削除して片付ける | **CloudFormation / CDK のスタックを削除する**。手作りしたリソースは手で消すしかない |
| RGでコストを見る | **コスト配分タグ**を有効化して、タグ単位でCost Explorerを見る |
| RGスコープでRBACを付与 | タグ条件付きIAMポリシー（`aws:ResourceTag`）を書く。**かなり面倒** |
| RG単位でデプロイ | CloudFormationスタック単位でデプロイ |

**結論として、AWSでは「タグ付け規約」と「IaC」が Azure よりも遥かに重要になります。** Azureは手作業で作ってもRGが最低限の秩序を保ってくれますが、AWSは規律が無いと即座に混沌になります。

> **実務での鉄則**: AWSでは検証であってもマネジメントコンソールの手作りを避け、CloudFormation/CDK/Terraform で作る。「あとで消す」がスタック削除一発になり、Azureの「RGごと削除」と同じ体験が得られます。

なお `AWS Resource Groups` というサービスは存在しますが、これは**タグでリソースを検索して仮想的にグルーピングするビュー**であって、Azure RG のようなライフサイクル境界ではありません。名前に釣られないこと。
→ [AWS Resource Groups](https://docs.aws.amazon.com/ja_jp/ARG/latest/userguide/welcome.html)

### 違い2: アカウントは「サブスクリプション」より重い

Azureでは、サブスクリプションを分ける主な理由は課金分離とクォータ回避です。分けなくてもRGとRBACで十分な分離ができます。

AWSでは違います。**AWSアカウントが事実上の唯一の強いセキュリティ境界**です。

- IAMポリシーのミスは、そのアカウント内には波及するが、隣のアカウントには波及しない
- サービスクォータ（上限値）はアカウント × リージョン単位
- 「本番と検証をIAMポリシーだけで分離する」はAWSではアンチパターン

したがって AWS のベストプラクティスは **マルチアカウント戦略**です。Azureで「サブスクリプションは1個、RGで分ける」とやっていた人が、AWSで「アカウントは1個、IAMで分ける」をやると設計レビューで必ず指摘されます。

→ [AWS でのマルチアカウント戦略のベストプラクティス](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)（AWS Whitepaper）
→ 詳細は [第10章 アーキテクチャ設計](../10-architecture/) で扱います

### 違い3: IDが集約されていない

Azureでは Entra ID テナントが1つあり、全サブスクリプションがそれを信頼します。ユーザーは1人1アカウント、どのサブスクにもRBACで権限を付けられます。

AWSでは、IAMユーザーは**アカウントごとに独立して存在します**。アカウントが10個あれば、素朴にやるとIAMユーザーが10セットできてしまいます。

これを解決するのが **AWS IAM Identity Center**（旧 AWS SSO）で、これがAzureの Entra ID + RBAC に最も近い体験を提供します。実務では Entra ID を IdP にして IAM Identity Center と SAML/SCIM 連携させる構成が非常に多いです。

→ [IAM Identity Center とは](https://docs.aws.amazon.com/ja_jp/singlesignon/latest/userguide/what-is.html)
→ [Microsoft Entra ID と IAM Identity Center の連携（Microsoft公式）](https://learn.microsoft.com/ja-jp/entra/identity/saas-apps/aws-single-sign-on-tutorial)
→ 詳細は [第1章 アカウントとIAM](../01-account-iam/) で扱います

### 違い4: リソースの識別子 — ARN

Azureのリソースには「リソースID」があります。

```
/subscriptions/{sub-id}/resourceGroups/{rg}/providers/Microsoft.Compute/virtualMachines/{vm}
```

AWSの対応物は **ARN (Amazon Resource Name)** です。

```
arn:aws:ec2:ap-northeast-1:123456789012:instance/i-0abc123def456
 │   │   │        │              │            │        └ リソースID
 │   │   │        │              │            └ リソースタイプ
 │   │   │        │              └ アカウントID
 │   │   │        └ リージョン
 │   │   └ サービス
 │   └ パーティション（aws / aws-cn / aws-us-gov）
 └ 固定
```

ARNはIAMポリシーの中で**主役**になります。Azureのリソース IDをRBAC定義に直接書くことは稀ですが、AWSではIAMポリシーの `Resource` フィールドにARNをワイルドカード付きで書くのが日常です。ここは早めに慣れてください。

→ [Amazon リソースネーム (ARN)](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference-arns.html)

一部のサービス（S3、IAMなど）はグローバルなので、ARNのリージョン欄が空になります。

```
arn:aws:s3:::my-bucket/path/to/object     ← リージョンもアカウントIDも空
arn:aws:iam::123456789012:role/MyRole     ← リージョンが空
```

### 違い5: 名前空間のスコープ

| リソース | Azure | AWS |
|---|---|---|
| オブジェクトストレージ | ストレージアカウント名がグローバル一意 | **S3バケット名がグローバル一意** |
| VM / インスタンス | RG内で一意 | 名前という概念が無い（IDは `i-xxxx`、名前はただの `Name` タグ） |
| VNet / VPC | RG内で一意 | 名前という概念が無い（`vpc-xxxx`、名前は `Name` タグ） |

**AWSのリソースの多くは「名前」を持ちません。** コンソールで名前らしきものが見えるのは、`Name` という予約タグの値を表示しているだけです。これはAzureから来ると相当な違和感がありますが、逆に言えば**タグを付けないとコンソールがID羅列になって何も分からなくなります**。

---

## ④ 実務での設計判断

### 判断1: アカウントをどう分けるか

Azureの「サブスクリプションをどう分けるか」より重い決断です。最低限の推奨:

| アカウント | 用途 |
|---|---|
| 管理アカウント (Management) | Organizations の管理のみ。ワークロードは置かない |
| Log Archive | CloudTrail / Config のログ集約先。誰も普段触らない |
| Security Tooling | GuardDuty / Security Hub の委任管理者 |
| Prod | 本番ワークロード |
| Dev / Staging | 開発・検証 |
| Sandbox | 個人検証用。SCPで高額サービスを禁止しておく |

これは [AWS Control Tower](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html) を使うと自動でセットアップされます。Azureの「エンタープライズ規模のランディングゾーン」に相当します。

### 判断2: タグ付け規約を最初に決める

RGが無い以上、タグが唯一の横断的な整理軸になります。最低限これらは必須にすべきです。

| タグキー | 例 | 用途 |
|---|---|---|
| `Name` | `web-prod-01` | コンソール表示（実質必須） |
| `Environment` | `prod` / `dev` | 環境分離、IAM条件 |
| `System` | `order-mgmt` | システム単位のコスト集計 |
| `Owner` | `platform-team` | 問い合わせ先 |
| `CostCenter` | `CC-1234` | 請求配賦 |

タグはCost Explorerで使う前に**コスト配分タグとして有効化**する必要があります。有効化前の利用分は遡って集計されないので、**アカウント作成直後にやってください**。
→ [コスト配分タグの有効化](https://docs.aws.amazon.com/ja_jp/awsaccountbilling/latest/aboutv2/activating-tags.html)

タグ付けを強制するには [AWS Organizations のタグポリシー](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_tag-policies.html) と IAMポリシーの `aws:RequestTag` 条件を使います。Azure Policy の「タグを要求する」に相当します。

### 判断3: IaC を最初から入れる

RGが無い分、IaCの重要度がAzureより明確に高いです。第9章で扱いますが、方針だけ先に:

- **既にAzureでTerraformを使っている** → そのままTerraformでAWSも書くのが最短
- **AzureでBicep/ARMを使っている** → AWS CDK（TypeScript/Python）が最も生産的。Bicepより表現力が高い
- **CloudFormation** はAWSネイティブでAzureのARMテンプレートに相当。CDKは最終的にCloudFormationを生成する

---

## ⑤ ハンズオン

### 現在の自分を確認する

```bash
aws sts get-caller-identity
```

出力例:

```json
{
    "UserId": "AIDAXXXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/masashi"
}
```

Azure CLI の `az account show` に相当しますが、**返ってくるのは「今使っている権限主体のARN」**です。Azureのように「今のサブスクリプション」ではなく「今の自分」が返る点に注目してください。AWSではアカウントの切り替え = 認証情報の切り替えです。

### アカウント内のリソースを横断的に探す（RGが無い世界の探し方）

```bash
aws resourcegroupstaggingapi get-resources --tag-filters Key=Environment,Values=dev
```

タグ `Environment=dev` が付いた**あらゆるサービスの**リソースのARNが返ります。Azure Resource Graph のクエリに近い感覚です。

→ [Resource Groups Tagging API](https://docs.aws.amazon.com/ja_jp/resourcegroupstagging/latest/APIReference/overview.html)

### CloudFormation で「RGごと削除」を再現する

最小のテンプレートを作ります。

`stack.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: RG代替としてのスタックの体験

Resources:
  DemoBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub 'demo-${AWS::AccountId}-${AWS::Region}'
      Tags:
        - Key: Environment
          Value: dev
        - Key: System
          Value: orientation-demo
```

デプロイ:

```bash
aws cloudformation deploy --stack-name orientation-demo --template-file stack.yaml
```

中身を確認:

```bash
aws cloudformation describe-stack-resources --stack-name orientation-demo
```

**まとめて削除（= Azureの「RGごと削除」）:**

```bash
aws cloudformation delete-stack --stack-name orientation-demo
```

この「スタック = 削除単位」という感覚が、AWSにおけるRGの代替です。手で作ったリソースはスタックに入らないので消え残ります。ここが規律の分かれ目です。

---

## ⑥ リンク

**AWS公式**
- [AWS Organizations とは](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_introduction.html)
- [AWS 環境の整理（Whitepaper）](https://docs.aws.amazon.com/ja_jp/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html) — マルチアカウント戦略の一次情報。**必読**
- [Amazon リソースネーム (ARN)](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference-arns.html)
- [AWS リソースのタグ付け](https://docs.aws.amazon.com/ja_jp/tag-editor/latest/userguide/tagging.html)
- [AWS Control Tower とは](https://docs.aws.amazon.com/ja_jp/controltower/latest/userguide/what-is-control-tower.html)

**Microsoft公式（逆引き）**
- [Azure と AWS のアカウントとサブスクリプション](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/accounts)
- [Azure と AWS でのリソース管理](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/resources)

**参考記事（公式に書かれない勘所）**
- [【Azure】AWS脳のままAzureを触ると混乱する理由 ─ 管理階層とネットワークの違いから理解する（Qiita）](https://qiita.com/hasegawa-masao/items/1802d7484225ae0c66b2) — 逆方向だが、階層の差の説明が的確
- [AWS vs Azure in 2026: An Honest Comparison from Someone Who Uses Both](https://cloudwithsingh.ca/blog/aws-vs-azure-honest-comparison) — 両方使う立場からの設計思想の比較

---

## ⑦ 理解度チェック

1. Azureで「検証が終わったのでRGごと削除した」のと同じことを、AWSで安全に実現するにはどうしますか。手作りしたリソースがある場合はどうなりますか。

2. 「本番と開発を1つのAWSアカウント内でIAMポリシーによって分離する」設計をレビューで見かけました。何を指摘しますか。Azureで同じことをサブスクリプション1つ + RG分割でやる場合との違いは何ですか。

3. コンソールでEC2インスタンス一覧を開いたら、名前欄が全部空白でした。なぜですか。どう対処しますか。

4. 次のARNのうち、リージョン欄が空になるのはどれで、なぜですか。
   - EC2インスタンス / S3バケット / IAMロール / RDSインスタンス

5. Azureで Entra ID に全社員のIDを集約していました。AWSアカウントが8個ある環境で同じ運用を実現するにはどうしますか。IAMユーザーを8アカウント分作る案の問題点は何ですか。

<details>
<summary>解答の要点</summary>

1. CloudFormation/CDKのスタックを削除する。手作りリソースはスタック管理外なので消え残り、手動削除が必要。だからAWSでは最初からIaCで作る規律が重要。
2. AWSアカウントが事実上唯一の強いセキュリティ境界であり、IAMポリシーの設定ミスが本番に波及する。サービスクォータもアカウント単位で共有されてしまう。Azureのサブスク1つ + RG分割は、RBACスコープが階層的に効くぶんまだ分離しやすいが、AWSにはその中間層が無い。→ マルチアカウントにすべき。
3. AWSのEC2インスタンスに「名前」属性は存在せず、コンソールは `Name` タグを表示しているだけ。`Name` タグを付ける。IaCとタグ規約で強制する。
4. S3バケットとIAMロール。S3のバケット名前空間はグローバル一意、IAMはグローバルサービスのため。（S3はアカウントIDも空になる点も要注目）
5. AWS IAM Identity Center を Organizations に対して有効化し、Entra ID を外部IdPとしてSAML/SCIM連携する。IAMユーザーを8セット作る案は、退職時の削除漏れ・パスワードとMFAの分散・棚卸し不能という運用破綻を招く。

</details>

---

次: [0-2. リージョンとAZ](region-az.md)
