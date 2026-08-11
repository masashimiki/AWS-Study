# 第1章 アカウントとIAM

**所要時間: 約6時間**

AzureとAWSで**最も設計思想が違う領域**です。ここを「Entra ID と RBAC のようなもの」で済ませると、AWSでは必ず躓きます。

## この章のゴール

- [ ] AWSに「認証」と「認可」の分離が無いことを説明できる
- [ ] IAMロールが Azure の「ロール」とは全く別物であることを説明できる
- [ ] AssumeRole と一時認証情報の仕組みを説明できる
- [ ] アイデンティティベースポリシーとリソースベースポリシーを使い分けられる
- [ ] 権限評価の優先順位（明示的Deny > SCP > 許可）を説明できる
- [ ] IAM Identity Center + Entra ID の実務構成を設計できる

---

## ① Azureではこうだった

Azureでは**認証と認可がきれいに分離**しています。

```
[ 認証 ] Microsoft Entra ID
           ├─ ユーザー
           ├─ グループ
           ├─ サービスプリンシパル（アプリの身分証）
           └─ マネージドID（Azureリソースの身分証）
                          ↓ 「あなたは誰か」が確定
[ 認可 ] Azure RBAC
           ロール定義（Contributor 等） × スコープ（MG/Sub/RG/リソース）
           を「ロール割り当て」で紐づける
```

Azureエンジニアの感覚:

- 権限は**ロール定義**（組み込みが豊富）を**スコープ**に割り当てるだけ。JSONを書くことは稀
- スコープは階層継承する。サブスクにContributorを付ければ配下のRG全部に効く
- 拒否割り当て (Deny assignment) は実質 Azure Blueprints / Managed Apps 経由でしか使わない
- アプリからAzureリソースへのアクセスは**マネージドID**を有効にするだけ

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| Entra ID（人間の認証） | **IAM Identity Center**（推奨）/ IAMユーザー（非推奨） | [IAM Identity Center とは](https://docs.aws.amazon.com/ja_jp/singlesignon/latest/userguide/what-is.html) |
| Azure RBAC | **IAM ポリシー** | [IAM ポリシー](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access_policies.html) |
| ロール定義（Contributor等） | **AWS管理ポリシー**（`AdministratorAccess` 等） | [AWS管理ポリシー](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access_policies_managed-vs-inline.html) |
| カスタムロール定義 | **カスタマー管理ポリシー** | 同上 |
| ロール割り当て | ポリシーのアタッチ | — |
| **スコープ（MG/Sub/RG）** | **ポリシー内の `Resource` にARNを書く** | [ARN](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference-arns.html) |
| マネージドID | **IAM ロール**（EC2インスタンスプロファイル / Lambda実行ロール等） | [IAM ロール](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles.html) |
| サービスプリンシパル | IAM ロール + AssumeRole（推奨）/ IAMユーザー+アクセスキー | [AssumeRole](https://docs.aws.amazon.com/ja_jp/STS/latest/APIReference/API_AssumeRole.html) |
| 条件付きアクセス | ポリシーの `Condition` 句 / SCP | [Condition](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_elements_condition.html) |
| Azure Policy（拒否効果） | **SCP (Service Control Policy)** | [SCP](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps.html) |
| 拒否割り当て | ポリシーの `Effect: Deny` | — |
| Entra ID Domain Services | AWS Directory Service | [Directory Service](https://docs.aws.amazon.com/ja_jp/directoryservice/latest/admin-guide/what_is.html) |
| Entra External ID / B2C | Amazon Cognito | [Cognito](https://docs.aws.amazon.com/ja_jp/cognito/latest/developerguide/what-is-amazon-cognito.html) |
| （相当物: OIDCフェデレーション） | IAM OIDC / SAML IDプロバイダ | [IDプロバイダとフェデレーション](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers.html) |
| PIM | **相当物なし**（自作 or 3rd party） | — |

Microsoft公式の逆引き: [Azure と AWS を使用したマルチクラウド ID](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/security-identity)

---

## ③ 決定的な違い

### 違い1: 認証と認可が分離していない ★最重要

Azureでは「Entra IDが誰かを決め、RBACが何をできるかを決める」という2段構えでした。

AWSのIAMは**1つのJSONドキュメントが両方を担います**。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowReadSpecificBucket",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-app-data",
        "arn:aws:s3:::my-app-data/*"
      ],
      "Condition": {
        "IpAddress": { "aws:SourceIp": "203.0.113.0/24" }
      }
    }
  ]
}
```

| 要素 | 意味 | Azureでの対応 |
|---|---|---|
| `Effect` | Allow / Deny | ロール割り当て / 拒否割り当て |
| `Action` | 何ができるか | ロール定義の `actions` |
| `Resource` | **どのリソースに対してか** | **スコープ**（ただしAzureは階層、AWSはARNパターン） |
| `Principal` | 誰が（リソースベースポリシーのみ） | ロール割り当ての対象 |
| `Condition` | 追加条件 | 条件付きアクセス / ABAC |

**最大の違いは `Resource` です。** Azureはスコープが階層構造で「サブスクリプションに付ければ配下全部」でしたが、AWSには階層がありません。ARNのワイルドカードで表現します。

```
Azure: /subscriptions/xxx/resourceGroups/prod  ← ここに付ければ配下のリソース全部
AWS:   arn:aws:s3:::prod-*                     ← 名前パターンで表現するしかない
```

これが「AWSではタグ付け規約とネーミング規約が死活的に重要」な理由です。

→ [IAM JSONポリシーの要素](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_elements.html)

### 違い2: 「ロール」という言葉の意味が全く違う ★事故りやすい

これは**用語の罠**です。必ず頭を切り替えてください。

| | Azure の「ロール」 | AWS の「IAMロール」 |
|---|---|---|
| 正体 | **権限のセット（ロール定義）** | **一時的に成り代われる、権限を持った身分そのもの** |
| 誰に付ける | ユーザー/グループ/SPに割り当てる | 誰にも「割り当て」ない。**引き受ける (assume)** |
| 近いAzure概念 | — | **マネージドID** + **別サブスクへの一時昇格** |
| 認証情報 | なし | **一時的なアクセスキー + セッショントークン**が発行される |

AWSのIAMロールは、Azureで言えば「**マネージドID + そこに付いたRBACロール割り当て**」をひとまとめにしたオブジェクトです。そして重要なのは:

**IAMロールには「誰がこのロールになれるか」を定義する信頼ポリシー (Trust Policy) が付いています。**

```json
// 信頼ポリシー: 誰がこのロールをAssumeできるか
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },   // EC2サービスが引き受けられる
    "Action": "sts:AssumeRole"
  }]
}
```

つまりIAMロールには**2種類のポリシー**が付きます。

| ポリシー | 何を定義するか |
|---|---|
| **信頼ポリシー (Trust Policy)** | **誰がこのロールになれるか** |
| **アクセス許可ポリシー (Permissions Policy)** | **このロールになると何ができるか** |

Azureには「信頼ポリシー」に相当する概念がありません。**ここが最も理解に時間がかかる部分です。**

→ [IAM ロールの用語と概念](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)

### 違い3: マネージドIDの代わりがIAMロールのアタッチ

Azureでは VM に「システム割り当てマネージドID」を有効にするだけでした。AWSでも考え方は同じですが、名前と手順が違います。

| リソース | Azure | AWS |
|---|---|---|
| VM / EC2 | システム割り当てマネージドID | **インスタンスプロファイル**経由でIAMロールをアタッチ |
| Functions / Lambda | マネージドID | **Lambda実行ロール** |
| AKS / EKS Pod | ワークロードID (OIDC) | **IRSA** または **EKS Pod Identity** |
| Container Apps / ECS | マネージドID | **ECSタスクロール** |

**鉄則: アクセスキー（`AKIA...`）をコードや環境変数に置かない。** Azureで「接続文字列を埋め込まずマネージドIDを使う」のと全く同じ原則です。AWSではこれが破られている現場が非常に多く、GitHubへの流出事故の主因になっています。

EC2上では、ロールをアタッチしておけばSDK/CLIが**インスタンスメタデータサービス (IMDS)** から自動的に一時認証情報を取得します。Azure の IMDS と全く同じ発想です。

```bash
# EC2上で実行（IMDSv2）
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

> **セキュリティ上の必須設定**: 必ず **IMDSv2 を必須化** してください。IMDSv1 は SSRF 脆弱性経由で認証情報が盗まれる有名な攻撃経路です（Capital One の事例）。新規インスタンスではデフォルトでIMDSv2必須になりつつありますが、明示的に設定すべきです。
> → [インスタンスメタデータサービスバージョン2の使用](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/configuring-IMDS-new-instances.html)

### 違い4: リソースベースポリシーという第2の軸

Azureには実質的に存在しない概念です（ストレージのSASやACLが遠い親戚）。

AWSのポリシーは**2方向から**書けます。

```
[アイデンティティベースポリシー]        [リソースベースポリシー]
IAMユーザー/ロールに付ける              S3バケット/SQSキュー/KMSキー等に付ける
「この人は何ができるか」                 「このリソースに誰がアクセスできるか」
        │                                        │
        └────────── 両方が評価される ────────────┘
```

S3バケットポリシーの例:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "AllowCrossAccountRead",
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::210987654321:role/DataReader" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::my-shared-bucket/*"
  }]
}
```

**リソースベースポリシーが重要な理由:**

1. **クロスアカウントアクセスに必須**。別アカウントからのアクセスは、アクセス元のIAMポリシーとアクセス先のリソースポリシーの**両方**で許可が必要
2. サービス間連携（S3 → Lambda、SNS → SQS 等）で頻出
3. KMSキーポリシーは特に重要で、**KMSキーポリシーで許可されていない操作はIAMポリシーで許可しても通りません**

リソースベースポリシーをサポートするのは一部のサービスだけです。
→ [リソースベースポリシーをサポートするサービス](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_aws-services-that-work-with-iam.html)

### 違い5: 権限評価ロジック（明示的Denyが最強）

AWSの権限評価は複雑ですが、**この順序だけは暗記してください**。

```
1. 明示的な Deny があるか？        → あれば即座に拒否（何をしても覆らない）
2. SCP で許可されているか？        → されていなければ拒否
3. リソースコントロールポリシー(RCP)は？→ 拒否していれば拒否
4. アクセス許可の境界内か？        → 外なら拒否
5. セッションポリシー内か？        → 外なら拒否
6. 明示的な Allow があるか？       → あれば許可
7. それ以外                        → 暗黙的に拒否（デフォルト拒否）
```

Azureとの違い:

| | Azure RBAC | AWS IAM |
|---|---|---|
| デフォルト | 拒否 | 拒否（同じ） |
| 拒否の扱い | 拒否割り当ては稀 | **`Effect: Deny` を日常的に使う** |
| 階層 | スコープが継承 | **SCPが上位で「天井」を決める** |

**SCPは「許可を与えるもの」ではなく「上限を決めるもの」** です。SCPで `Allow` を書いても権限は増えません。IAMポリシーで許可された権限のうち、SCPが許す範囲だけが有効になります。Azure Policy の Deny 効果に似ていますが、Azure Policy がリソースの構成を評価するのに対し、SCPは**API呼び出しそのものを止めます**。

→ [ポリシーの評価論理](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) — **本章で最も重要な公式ページ**

### 違い6: IAMユーザーはもう使わない

Azureで「ローカルアカウント」を作らずEntra IDを使うのと同じ話です。

| 手法 | 評価 |
|---|---|
| IAMユーザー + アクセスキー | ❌ **非推奨**。長期認証情報でローテーションが必要、漏洩リスク |
| **IAM Identity Center** | ✅ 人間のアクセスはこれ |
| **IAM ロール + AssumeRole** | ✅ アプリ・サービス間はこれ |
| **OIDC フェデレーション** | ✅ GitHub Actions等の外部CI/CDからはこれ（キー不要） |

AWSは2024年以降、ルートユーザーMFA必須化など段階的に締めています。新規構築でIAMユーザーを作る理由はほぼありません。

**GitHub Actions から AWS にデプロイする場合**は、アクセスキーをSecretsに入れるのではなく OIDC フェデレーションを使ってください。Azure の「ワークロードID フェデレーション」と全く同じ発想です。
→ [GitHub Actions での OIDC の使用](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_providers_create_oidc.html)

### 違い7: IAMは結果整合性

IAMの変更は**即座には反映されません**。ポリシーを更新した直後にAPIを呼ぶと、古い権限で評価されることがあります。

Azure RBACも反映に数分かかることがありますが、AWSではIaCのデプロイ中に「ロールを作った直後にそれを使う」順序で失敗することがあり、CloudFormationの `DependsOn` や CDK の `node.addDependency()` で明示的に順序制御が必要になる場面があります。

→ [IAM の結果整合性](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/troubleshoot_general.html#troubleshoot_general_eventual-consistency)

---

## ④ 実務での設計判断

### 判断1: 人間のアクセス設計

**推奨構成（Azure経験者にとって最も自然）:**

```
Microsoft Entra ID（既存の全社ID基盤）
        │ SAML 2.0 (認証) + SCIM (ユーザー/グループ同期)
        ↓
AWS IAM Identity Center（Organizations管理アカウントで有効化）
        │ 許可セット (Permission Set) をアカウント × グループに割り当て
        ↓
各AWSアカウント（Prod / Dev / Sandbox …）
```

- **許可セット (Permission Set)** = Azureの「ロール定義 + 割り当て」に近い。IAM Identity Centerが各アカウントにIAMロールを自動生成する
- Entra IDのグループ（例: `aws-prod-readonly`）をSCIMで同期し、許可セットに紐づける
- 退職時は Entra ID 側でユーザーを無効化すれば全AWSアカウントから遮断される

→ [Microsoft Entra ID を IAM Identity Center の外部IdPにする（Microsoft公式チュートリアル）](https://learn.microsoft.com/ja-jp/entra/identity/saas-apps/aws-single-sign-on-tutorial)
→ [IAM Identity Center の許可セット](https://docs.aws.amazon.com/ja_jp/singlesignon/latest/userguide/permissionsetsconcept.html)

**CLIからの利用（重要）:**

```bash
aws configure sso
aws sso login --profile prod-readonly
aws s3 ls --profile prod-readonly
```

Azure CLI の `az login` に相当します。アクセスキーをローカルに置かなくて済むので、必ずこの方式にしてください。
→ [AWS CLI での IAM Identity Center 認証の設定](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-configure-sso.html)

### 判断2: SCPで何を禁止するか

Azure Policy の Deny 効果で「特定リージョンにデプロイ禁止」等をやっていたなら、SCPが対応します。

実務で最初に入れるべきSCPの例:

| 目的 | 内容 |
|---|---|
| リージョン制限 | `ap-northeast-1` と `us-east-1`（グローバルサービス用）以外を拒否 |
| ルートユーザー禁止 | `aws:PrincipalArn` がroot の場合に全Denyまたは主要操作をDeny |
| CloudTrail保護 | `cloudtrail:StopLogging` `cloudtrail:DeleteTrail` を全員Deny |
| ガードレール削除防止 | GuardDuty / Config / Security Hub の無効化をDeny |
| 高額サービス禁止（Sandbox用） | 大型インスタンスタイプや特定サービスをDeny |

リージョン制限SCPの例:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideAllowedRegions",
    "Effect": "Deny",
    "NotAction": [
      "iam:*", "organizations:*", "route53:*", "cloudfront:*",
      "support:*", "budgets:*", "waf:*", "sts:*"
    ],
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["ap-northeast-1", "us-east-1"]
      }
    }
  }]
}
```

`NotAction` にグローバルサービスを列挙するのがポイントです。ここを忘れるとIAMが操作できなくなり、**自分で自分を締め出します**。

> **SCPの怖いところ**: 管理アカウント自身にはSCPが効きません（意図的な設計）。しかしメンバーアカウントで誤ったSCPを適用すると、そのアカウントの管理者ですら復旧できなくなります。**必ずSandbox OUで検証してから本番OUに適用してください。**

→ [SCPの例](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)

### 判断3: 権限の最小化をどう進めるか

Azureで「Contributorを付けて終わり」にしていた場合、AWSでも `AdministratorAccess` を付けて終わりにしがちです。実務では段階的に絞ります。

1. **まず AWS管理ポリシーで始める**: `ReadOnlyAccess`, `PowerUserAccess`, サービス別の `AmazonS3ReadOnlyAccess` 等
2. **IAM Access Analyzer で実際の利用状況から絞る**: CloudTrailのログから「実際に使われた権限だけ」のポリシーを自動生成できる
   → [Access Analyzer のポリシー生成](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access-analyzer-policy-generation.html)
3. **アクセス許可の境界 (Permissions Boundary)** で、権限委譲時の上限を設ける
   → [アクセス許可の境界](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access_policies_boundaries.html)
4. **IAM Access Analyzer の外部アクセス検出**で、意図しないクロスアカウント公開を検知
   → [Access Analyzer](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/what-is-access-analyzer.html)

### 判断4: ABAC（タグベースのアクセス制御）

RGが無いAWSでは、タグベースの権限制御が有効です。Azureの「スコープで縛る」の代替になります。

```json
{
  "Effect": "Allow",
  "Action": "ec2:StartInstances",
  "Resource": "arn:aws:ec2:*:*:instance/*",
  "Condition": {
    "StringEquals": {
      "aws:ResourceTag/Team": "${aws:PrincipalTag/Team}"
    }
  }
}
```

「自分と同じ `Team` タグが付いたインスタンスだけ起動できる」という意味です。アカウント数やチーム数が増えてもポリシーを増やさずに済みます。
→ [ABAC とは](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/introduction_attribute-based-access-control.html)

---

## ⑤ ハンズオン

### 準備: 自分の権限を確認する

```bash
aws sts get-caller-identity
```

### 実習1: IAMロールを作ってAssumeRoleを体験する

**この実習の目的**: Azureに存在しない「一時的に別の身分になる」という体験をすること。

#### 1. ロールを作る（CloudFormation）

`assume-role-demo.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: AssumeRole の体験用ロール

Parameters:
  TrustedPrincipalArn:
    Type: String
    Description: このロールをAssumeできる主体のARN（aws sts get-caller-identity の Arn）

Resources:
  ReadOnlyS3Role:
    Type: AWS::IAM::Role
    Properties:
      RoleName: demo-s3-readonly-role
      # ★信頼ポリシー: 誰がこのロールになれるか（Azureに無い概念）
      AssumeRolePolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Effect: Allow
            Principal:
              AWS: !Ref TrustedPrincipalArn
            Action: sts:AssumeRole
      # ★アクセス許可ポリシー: このロールになると何ができるか
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
      MaxSessionDuration: 3600
      Tags:
        - Key: System
          Value: iam-demo

Outputs:
  RoleArn:
    Value: !GetAtt ReadOnlyS3Role.Arn
```

デプロイ（`--capabilities` はIAMリソースを作る際に必須）:

```bash
MY_ARN=$(aws sts get-caller-identity --query Arn --output text)
aws cloudformation deploy --stack-name iam-demo \
  --template-file assume-role-demo.yaml \
  --parameter-overrides TrustedPrincipalArn=$MY_ARN \
  --capabilities CAPABILITY_NAMED_IAM
```

#### 2. ロールを引き受ける

```bash
ROLE_ARN=$(aws cloudformation describe-stacks --stack-name iam-demo \
  --query 'Stacks[0].Outputs[?OutputKey==`RoleArn`].OutputValue' --output text)

aws sts assume-role --role-arn $ROLE_ARN --role-session-name demo-session
```

返ってくる `AccessKeyId` / `SecretAccessKey` / `SessionToken` が**一時認証情報**です。有効期限 (`Expiration`) が付いていることを確認してください。AzureのマネージドIDが内部でやっていることが、AWSでは表に出ています。

#### 3. その身分になって操作する

```bash
CREDS=$(aws sts assume-role --role-arn $ROLE_ARN --role-session-name demo-session)
export AWS_ACCESS_KEY_ID=$(echo $CREDS | jq -r '.Credentials.AccessKeyId')
export AWS_SECRET_ACCESS_KEY=$(echo $CREDS | jq -r '.Credentials.SecretAccessKey')
export AWS_SESSION_TOKEN=$(echo $CREDS | jq -r '.Credentials.SessionToken')

aws sts get-caller-identity     # ← ARNが assumed-role/... に変わる
aws s3 ls                        # ← 成功する（読み取り権限がある）
aws s3 mb s3://test-bucket-xyz   # ← 失敗する（書き込み権限が無い）
```

`get-caller-identity` の出力が `arn:aws:sts::123456789012:assumed-role/demo-s3-readonly-role/demo-session` になります。**別人になっている**ことを確認してください。

環境変数を消せば元の身分に戻ります:

```bash
unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN
```

#### 4. プロファイルとして常用する（実務ではこちら）

`~/.aws/config` に追記:

```ini
[profile demo-readonly]
role_arn = arn:aws:iam::123456789012:role/demo-s3-readonly-role
source_profile = default
region = ap-northeast-1
```

```bash
aws s3 ls --profile demo-readonly
```

CLIが自動的にAssumeRoleしてくれます。マルチアカウント運用ではこのプロファイル定義が並びます。

### 実習2: 権限評価ロジックを体験する（明示的Denyの強さ）

上のロールに、明示的Denyを追加してみます。

```yaml
      Policies:
        - PolicyName: DenySpecificBucket
          PolicyDocument:
            Version: '2012-10-17'
            Statement:
              - Effect: Deny
                Action: 's3:*'
                Resource:
                  - 'arn:aws:s3:::secret-*'
                  - 'arn:aws:s3:::secret-*/*'
```

`AmazonS3ReadOnlyAccess`（Allow）が付いていても、`secret-` で始まるバケットには一切アクセスできなくなります。**Allow と Deny が両方あれば必ずDenyが勝つ**ことを確認してください。

### 実習3: ポリシーシミュレータで事前検証する

コンソールの [IAM ポリシーシミュレータ](https://policysim.aws.amazon.com/) で、「このロールがこのアクションをこのリソースに実行できるか」を実行せずに検証できます。Azureの「アクセスの確認 (Check access)」に相当しますが、**Conditionまで含めてシミュレートできる点でより強力**です。

CLIからも実行できます:

```bash
aws iam simulate-principal-policy \
  --policy-source-arn $ROLE_ARN \
  --action-names s3:GetObject s3:PutObject \
  --resource-arns "arn:aws:s3:::my-bucket/test.txt"
```

→ [ポリシーシミュレータ](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/access_policies_testing-policies.html)

### 片付け

```bash
aws cloudformation delete-stack --stack-name iam-demo
```

---

## ⑥ リンク

**AWS公式（必読順）**
1. [ポリシーの評価論理](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) — **本章で最重要**
2. [IAM ロールの用語と概念](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/id_roles_terms-and-concepts.html)
3. [IAM のセキュリティのベストプラクティス](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/best-practices.html)
4. [IAM JSONポリシーの要素リファレンス](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_elements.html)
5. [IAM Identity Center とは](https://docs.aws.amazon.com/ja_jp/singlesignon/latest/userguide/what-is.html)
6. [SCP（サービスコントロールポリシー）](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps.html)
7. [IAM Access Analyzer](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/what-is-access-analyzer.html)
8. [グローバル条件コンテキストキー](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/reference_policies_condition-keys.html) — `aws:PrincipalArn`, `aws:SourceIp`, `aws:RequestedRegion` 等

**学習リソース**
- [AWS Skill Builder: AWS Identity and Access Management](https://skillbuilder.aws/) — 「IAM」で検索
- [AWS Black Belt: AWS Identity and Access Management (IAM) 基礎編](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/) — 日本語スライド

**Microsoft公式（逆引き）**
- [Azure と AWS を使用したマルチクラウド ID](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/security-identity)
- [Microsoft Entra ID と AWS IAM Identity Center の統合チュートリアル](https://learn.microsoft.com/ja-jp/entra/identity/saas-apps/aws-single-sign-on-tutorial)

---

## ⑦ 理解度チェック

1. AzureのRBACロール定義とAWSのIAMロールは、名前が似ていますが全く別のものです。それぞれ何ですか。AWSでAzureの「ロール定義」に相当するのは何ですか。

2. IAMロールに付く2種類のポリシーは何ですか。Azureに相当概念が無いのはどちらですか。

3. EC2で動くアプリからS3を読みたい。アクセスキーを環境変数に置く案が出ました。何を提案しますか。Azureで同じ場面ならどうしていましたか。

4. アカウントAのLambdaから、アカウントBのS3バケットを読みます。どこに何の許可が必要ですか（2箇所）。

5. あるIAMユーザーに `AdministratorAccess` が付いているのに、`ap-southeast-2` でEC2を起動できません。考えられる原因は何ですか。

6. IAMポリシーで許可されているのに、KMSで暗号化されたS3オブジェクトが復号できません。どこを見ますか。

7. GitHub Actions から AWS にデプロイします。アクセスキーをGitHub Secretsに登録する案の問題点と、推奨される代替案は何ですか。Azureでの同等機能は何ですか。

8. SCPで `"Effect": "Allow", "Action": "s3:*"` を書けば、IAMポリシーが無くてもS3が使えるようになりますか。

<details>
<summary>解答の要点</summary>

1. Azureのロール定義は「権限のセット」。AWSのIAMロールは「一時的に成り代われる身分（信頼ポリシー + 権限ポリシーを持つオブジェクト）」で、Azureの**マネージドID**の方が近い。AWSでAzureのロール定義に相当するのは**IAMポリシー**（AWS管理ポリシー / カスタマー管理ポリシー）。
2. **信頼ポリシー**（誰がこのロールをAssumeできるか）と**アクセス許可ポリシー**（このロールで何ができるか）。Azureに相当概念が無いのは**信頼ポリシー**。
3. EC2インスタンスプロファイル経由でIAMロールをアタッチし、SDKにIMDSから一時認証情報を取らせる。加えてIMDSv2を必須化する。Azureではシステム割り当てマネージドID。
4. (a) アカウントAのLambda実行ロールのIAMポリシーで `s3:GetObject` を許可。(b) アカウントBのS3**バケットポリシー**（リソースベースポリシー）で、アカウントAのロールARNをPrincipalとして許可。**両方必要**。
5. SCPでリージョン制限がかかっている / アクセス許可の境界で制限されている / そのリージョンがアカウントで有効化されていない（オプトインリージョン）。`AdministratorAccess` はSCPの天井を超えられない。
6. **KMSキーポリシー**（リソースベースポリシー）。KMSはキーポリシーで許可されない操作をIAMポリシーだけでは許可できない。加えてキーへのグラントも確認。
7. 長期認証情報がGitHub側に保存され、漏洩・ローテーション漏れのリスクがある。推奨は **OIDC フェデレーション**（IAM OIDC IDプロバイダ + AssumeRoleWithWebIdentity）でキーレスにすること。Azureの同等機能は**ワークロードID フェデレーション**。
8. なりません。SCPは**上限（ガードレール）**を定義するだけで、権限を付与しません。IAMポリシー側での明示的なAllowが別途必要です。

</details>

---

前章: [第0章 オリエンテーション](../00-orientation/) / 次章: [第2章 ネットワーク](../02-network/)
