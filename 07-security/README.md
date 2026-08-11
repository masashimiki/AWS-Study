# 第7章 セキュリティ

**所要時間: 約6時間**

Azureでは **Key Vault** と **Defender for Cloud** が統合されていましたが、AWSでは**それぞれ3つのサービスに分かれます**。この分割を頭に入れることがこの章の中心です。

## この章のゴール

- [ ] Key Vault が AWS では KMS / Secrets Manager / ACM に分かれることを説明できる
- [ ] KMS のキーポリシーが IAM ポリシーより優先されることを説明できる
- [ ] Secrets Manager と Parameter Store を使い分けられる
- [ ] Defender for Cloud が AWS では GuardDuty / Inspector / Security Hub に分かれることを説明できる
- [ ] SCP（予防）と Config Rules（検知）を使い分けられる
- [ ] 新規AWS環境のセキュリティベースラインを設計できる

---

## ① Azureではこうだった

| Azure | 感覚 |
|---|---|
| **Key Vault** | **鍵・シークレット・証明書を1つのサービスで管理**。マネージドIDからアクセス。アクセスポリシー or RBAC |
| **Microsoft Defender for Cloud** | **CSPM + CWPP を統合**。セキュアスコア、推奨事項、脆弱性スキャン、脅威検知が一箇所 |
| **Microsoft Sentinel** | SIEM/SOAR |
| **Azure Policy** | **予防（Deny）と監査（Audit）を1つのサービスで**。イニシアチブで規制コンプライアンスをまとめて評価 |
| Azure WAF / DDoS Protection | Front Door / App Gateway に統合 |
| Microsoft Purview | データガバナンス |

**Azureの強みは「統合されていること」でした。AWSでは同じことをするのに複数のサービスを組み合わせます。**

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **Key Vault（鍵）** | **AWS KMS** | [AWS KMS](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/overview.html) |
| **Key Vault（シークレット）** | **AWS Secrets Manager** / SSM Parameter Store | [Secrets Manager](https://docs.aws.amazon.com/ja_jp/secretsmanager/latest/userguide/intro.html) |
| **Key Vault（証明書）** | **AWS Certificate Manager (ACM)** | [ACM](https://docs.aws.amazon.com/ja_jp/acm/latest/userguide/acm-overview.html) |
| Key Vault Managed HSM | **AWS CloudHSM** | [CloudHSM](https://docs.aws.amazon.com/ja_jp/cloudhsm/latest/userguide/introduction.html) |
| App Configuration | AWS AppConfig / Parameter Store | [AppConfig](https://docs.aws.amazon.com/ja_jp/appconfig/latest/userguide/what-is-appconfig.html) |
| **Defender for Cloud（CSPM）** | **AWS Security Hub** | [Security Hub](https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/what-is-securityhub.html) |
| **Defender for Cloud（脅威検知）** | **Amazon GuardDuty** | [GuardDuty](https://docs.aws.amazon.com/ja_jp/guardduty/latest/ug/what-is-guardduty.html) |
| **Defender for Cloud（脆弱性）** | **Amazon Inspector** | [Inspector](https://docs.aws.amazon.com/ja_jp/inspector/latest/user/what-is-inspector.html) |
| Microsoft Sentinel | **Amazon Security Lake** + OpenSearch / 3rd party ⚠️ | [Security Lake](https://docs.aws.amazon.com/ja_jp/security-lake/latest/userguide/what-is-security-lake.html) |
| **Azure Policy（Deny）** | **SCP** | [SCP](https://docs.aws.amazon.com/ja_jp/organizations/latest/userguide/orgs_manage_policies_scps.html) |
| **Azure Policy（Audit）** | **AWS Config Rules** | [AWS Config](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/WhatIsConfig.html) |
| Azure Policy イニシアチブ | Config **コンフォーマンスパック** / Security Hub 標準 | [コンフォーマンスパック](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/conformance-packs.html) |
| Azure WAF | **AWS WAF** | [AWS WAF](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html) |
| Azure DDoS Protection | **AWS Shield** (Standard / Advanced) | [AWS Shield](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/ddos-overview.html) |
| Azure Firewall | **AWS Network Firewall** | [Network Firewall](https://docs.aws.amazon.com/ja_jp/network-firewall/latest/developerguide/what-is-aws-network-firewall.html) |
| Purview（データ検出） | **Amazon Macie** | [Macie](https://docs.aws.amazon.com/ja_jp/macie/latest/user/what-is-macie.html) |
| Defender for Cloud（規制コンプライアンス） | AWS Audit Manager | [Audit Manager](https://docs.aws.amazon.com/ja_jp/audit-manager/latest/userguide/what-is.html) |
| Confidential Computing | AWS Nitro Enclaves | [Nitro Enclaves](https://docs.aws.amazon.com/ja_jp/enclaves/latest/user/nitro-enclave.html) |

---

## ③ 決定的な違い

### 違い1: Key Vault が3つに分かれる ★最重要

```
[ Azure ]                       [ AWS ]
                                 ┌─ AWS KMS ────────── 暗号化キー（データの暗号化）
Azure Key Vault ────────────────┼─ Secrets Manager ── DBパスワード、APIキー（ローテーション付き）
（鍵・シークレット・証明書）      ├─ SSM Parameter Store ─ 設定値（安価なシークレット代替）
                                 └─ ACM ────────────── TLS証明書
```

用途ごとに使い分ける必要があります。

| 保存したいもの | AWS のサービス |
|---|---|
| 暗号化キー（S3/EBS/RDSの暗号化用） | **KMS** |
| DBパスワード、外部APIのキー | **Secrets Manager** |
| 設定値、環境変数、機密性の低いパラメータ | **SSM Parameter Store** |
| TLS/SSL証明書（ALB/CloudFront用） | **ACM** |
| 独自CAで発行する内部証明書 | ACM Private CA |

### 違い2: KMS のキーポリシーは IAM ポリシーより強い ★ハマる

**これはAWSで最も多いトラブル原因の1つです。**

KMSキーには**キーポリシー（リソースベースポリシー）**が必ず付いています。

```
IAMポリシーで kms:Decrypt を許可
        ↓
   でもキーポリシーで許可されていない
        ↓
   ❌ 拒否される
```

**KMSキーポリシーで許可されていない操作は、IAMポリシーでどれだけ許可しても実行できません。** これはS3バケットポリシー等の他のリソースベースポリシーとも挙動が異なる特殊な扱いです（他の多くのサービスは「どちらかで許可されていればOK」に近い動作をするケースがある）。

デフォルトのキーポリシーには通常これが入っています:

```json
{
  "Sid": "Enable IAM User Permissions",
  "Effect": "Allow",
  "Principal": { "AWS": "arn:aws:iam::123456789012:root" },
  "Action": "kms:*",
  "Resource": "*"
}
```

`Principal: root` は「rootユーザーだけ」という意味ではなく、**「このアカウント内のIAMポリシーによる制御を許可する」**という意味です。これが無いと、IAMポリシーが一切効かなくなります。

> **キーポリシーからこのステートメントを消すと、誰もそのキーを操作できなくなり、AWSサポートに連絡する以外に復旧手段がなくなります。** 必ず残してください。

**AWS管理キーとカスタマー管理キーの違い:**

| | AWS管理キー (`aws/s3` 等) | カスタマー管理キー (CMK) |
|---|---|---|
| 作成 | 自動 | 自分で作る |
| キーポリシー | 変更不可 | **変更可能** |
| ローテーション | 自動（年次） | 有効/無効を選択 |
| クロスアカウント共有 | ❌ | ✅ |
| 料金 | 無料 | **$1/月/キー** + リクエスト料 |

**クロスアカウントでデータを共有する場合、AWS管理キーでは不可能です。** 必ずカスタマー管理キーを使ってください。

→ [KMS キーポリシー](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/key-policies.html)

### 違い3: Secrets Manager と Parameter Store の使い分け

Azure Key Vault のシークレット機能が、AWSでは2つに分かれています。

| | Secrets Manager | SSM Parameter Store |
|---|---|---|
| 料金 | **$0.40/月/シークレット** + API料金 | **標準パラメータは無料**（Advancedは$0.05/月） |
| 自動ローテーション | ✅ **Lambda で自動ローテーション** | ❌ |
| RDS/Aurora統合 | ✅ ネイティブ統合 | ❌ |
| クロスアカウント共有 | ✅ リソースポリシー | ❌ |
| クロスリージョンレプリケーション | ✅ | ❌ |
| サイズ上限 | 64 KB | 4 KB（標準）/ 8 KB（Advanced） |
| 暗号化 | 常にKMS | `SecureString` 型でKMS |
| バージョニング | ✅ | ✅ |

**使い分けの指針:**

```
DBパスワード、自動ローテーションが必要 → Secrets Manager
外部APIのキー、クロスアカウント共有   → Secrets Manager
アプリの設定値、環境ごとのパラメータ   → Parameter Store（無料）
機密だがローテーション不要、数が多い   → Parameter Store SecureString（コスト重視）
```

シークレットが100個ある場合、Secrets Manager だと月$40、Parameter Store なら無料です。**この差は無視できません。**

→ [Secrets Manager とは](https://docs.aws.amazon.com/ja_jp/secretsmanager/latest/userguide/intro.html)
→ [Parameter Store](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-parameter-store.html)

### 違い4: Defender for Cloud が3つに分かれる

```
[ Azure ]                              [ AWS ]
                                        ┌─ GuardDuty ──── 脅威検知（振る舞い分析）
Microsoft Defender for Cloud ──────────┼─ Inspector ──── 脆弱性スキャン（CVE）
（CSPM + CWPP + 脅威検知 + 脆弱性）     ├─ Security Hub ─ 統合ダッシュボード + CSPM
                                        ├─ Macie ─────── 機密データ検出（S3）
                                        └─ Config ────── 構成コンプライアンス
```

| サービス | 何を見るか | Azureの対応部分 |
|---|---|---|
| **GuardDuty** | CloudTrail / VPCフローログ / DNSログ / EKS監査ログ / S3データイベント を機械学習で分析し**脅威を検知** | Defender for Cloud の脅威検知 |
| **Inspector** | EC2 / ECR / Lambda の**脆弱性（CVE）を継続スキャン** | Defender for Cloud の脆弱性評価 |
| **Security Hub** | 各サービスの検出結果を**統合し、CIS/PCI DSS等の標準でスコアリング** | Defender for Cloud のセキュアスコア |
| **Macie** | S3内の**個人情報・機密データを検出** | Purview |
| **Config** | リソース構成の変更履歴と**コンプライアンス評価** | Azure Policy（Audit） |

**新規環境では最低限 GuardDuty + Security Hub を有効化してください。** どちらもOrganizationsで委任管理者を設定し、全アカウントを一括で有効化できます。

→ [GuardDuty とは](https://docs.aws.amazon.com/ja_jp/guardduty/latest/ug/what-is-guardduty.html)
→ [Security Hub とは](https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/what-is-securityhub.html)

### 違い5: Azure Policy が SCP と Config Rules に分かれる ★概念の分離

これは第1章でも触れましたが、セキュリティ設計上とても重要なので再掲します。

| | Azure Policy | AWS |
|---|---|---|
| **予防**（そもそもさせない） | `Deny` 効果 | **SCP**（Organizations） |
| **検知**（作られたものを評価） | `Audit` 効果 | **AWS Config Rules** |
| **修復**（自動で直す） | `DeployIfNotExists` / 修復タスク | **Config の自動修復**（SSM Automation） |
| 適用スコープ | 管理グループ / サブスク / RG | SCP は OU / アカウント、Config はアカウント × リージョン |

**Azure Policy が1つでできていたことを、AWSでは2つのサービスで組み立てます。**

| 要件 | AWS での実装 |
|---|---|
| 「特定リージョン以外にデプロイさせない」 | **SCP**（`aws:RequestedRegion` 条件でDeny） |
| 「暗号化されていないEBSを作らせない」 | **SCP**（`ec2:Encrypted` 条件でDeny）★予防 |
| 「暗号化されていないS3バケットを検出する」 | **Config Rule** `s3-bucket-server-side-encryption-enabled` ★検知 |
| 「タグが無いリソースを検出して自動でタグ付け」 | Config Rule + **SSM Automation** で修復 |
| 「CIS Benchmark への準拠状況を見る」 | **Security Hub の CIS AWS Foundations Benchmark 標準** |

**予防はSCP、検知はConfig、可視化はSecurity Hub** と覚えてください。

**AWS Config の注意点:** 記録するリソースタイプを絞らないと**課金が積み上がります**。設定項目の記録ごとに課金されるため、変更が頻繁なリソース（Auto Scaling関連等）を全部記録すると想定外の請求になります。

→ [AWS Config とは](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/WhatIsConfig.html)
→ [Config マネージドルール一覧](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/managed-rules-by-aws-config.html)

### 違い6: Sentinel に相当するSIEMが無い

これはAWSの明確なギャップです。

| Azure | AWS |
|---|---|
| Microsoft Sentinel（SIEM + SOAR、統合UI、KQL） | **相当物なし** |

AWSでSIEMを組む選択肢:

| 選択肢 | 説明 |
|---|---|
| **Amazon Security Lake** | 各種セキュリティログを **OCSF形式**でS3に集約。分析は別ツール |
| Security Hub + EventBridge + Lambda | 検出結果をトリガーに自動対応（SOARの簡易版） |
| OpenSearch Service | Security Lake / CloudWatch Logs のデータを可視化・検索 |
| **Splunk / Datadog / Sumo Logic** | 3rd party SIEM。**実務では多い** |
| [SIEM on Amazon OpenSearch Service](https://github.com/aws-samples/siem-on-amazon-opensearch-service) | AWS公式のソリューション（日本のAWSチームが開発） |

**Sentinelのような「入れたら動く統合SIEM」はAWSには無い**と認識してください。Security Lake + OpenSearch か 3rd party を選ぶことになります。

→ [Amazon Security Lake](https://docs.aws.amazon.com/ja_jp/security-lake/latest/userguide/what-is-security-lake.html)

### 違い7: WAF の適用先と料金

| | Azure WAF | AWS WAF |
|---|---|---|
| 適用先 | Application Gateway / Front Door | **ALB / CloudFront / API Gateway / AppSync / Cognito / App Runner / Verified Access** |
| ルールセット | OWASP CRS | **AWS マネージドルール**（無料〜有料）+ Marketplace |
| 料金 | WAFポリシー + ルール + リクエスト | **WebACL $5/月 + ルール $1/月 + リクエスト $0.60/100万** |
| リージョン | リージョナル / グローバル | **CloudFront用は `us-east-1` に作る必要がある** ⚠️ |

**CloudFront に WAF を付ける場合、WebACL は必ず `us-east-1` に作成します。** 東京リージョンで作ったWebACLはCloudFrontにアタッチできません（第0章参照）。

**AWS Shield:**

| | Shield Standard | Shield Advanced |
|---|---|---|
| 料金 | **無料**（全AWSユーザーに自動適用） | **$3,000/月** + データ転送料 |
| 保護 | L3/L4 の一般的なDDoS | + L7、DDoS Response Team (DRT) サポート、コスト保護 |

Azure DDoS Protection の Basic / Network Protection と同じ構造です。**通常は Standard で十分**で、Advancedは高額なので要件を精査してください。

→ [AWS WAF とは](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)

### 違い8: ACM 証明書は無料だが制約がある

| | Azure App Service Managed Certificate / Key Vault | AWS ACM |
|---|---|---|
| パブリック証明書の発行 | Key Vault 経由で購入 or App Service マネージド証明書 | **無料** ✅ |
| 自動更新 | ✅ | ✅ |
| **エクスポート** | ✅ 可能 | ❌ **不可能** ⚠️ |
| 使える先 | どこでも | **ALB / NLB / CloudFront / API Gateway 等のAWSサービスのみ** |

**ACMのパブリック証明書は秘密鍵をエクスポートできません。** EC2上のnginxに直接置きたい、といったケースでは使えず、Let's Encrypt や外部CAの証明書をIAMまたはACMにインポートする必要があります。

→ [ACM とは](https://docs.aws.amazon.com/ja_jp/acm/latest/userguide/acm-overview.html)

---

## ④ 実務での設計判断

### 判断1: 新規AWS環境のセキュリティベースライン

Azureの「エンタープライズ規模のランディングゾーン」に相当するものを、AWSでは以下のように組みます。**AWS Control Tower を使うと大半が自動化されます。**

#### 必ずやること（Day 1）

```
[ ] ルートユーザーにMFA、以降使わない
[ ] IAM Identity Center を有効化（IAMユーザーを作らない）
[ ] CloudTrail を全リージョンで有効化 → 専用アカウントのS3に集約
      └ ログファイル検証 (Log File Validation) を有効化
      └ S3バケットに Object Lock（改ざん防止）
[ ] AWS Config を有効化 → 同じく集約
[ ] GuardDuty を全リージョン・全アカウントで有効化（委任管理者を設定）
[ ] Security Hub を有効化（AWS基礎セキュリティのベストプラクティス標準 + CIS）
[ ] AWS Budgets で予算アラート
[ ] SCP でガードレール
      └ リージョン制限
      └ CloudTrail / Config / GuardDuty の無効化を禁止
      └ ルートユーザーの操作を禁止
[ ] S3 のアカウントレベル ブロックパブリックアクセス を有効化
[ ] EBS のデフォルト暗号化 を有効化（リージョンごと）
```

**「S3のアカウントレベル ブロックパブリックアクセス」と「EBSデフォルト暗号化」はリージョンごとの設定で忘れられがちです。**

```bash
# アカウント全体でS3のパブリックアクセスをブロック
aws s3control put-public-access-block --account-id $ACCOUNT_ID \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# EBSのデフォルト暗号化を有効化
aws ec2 enable-ebs-encryption-by-default
aws ec2 get-ebs-encryption-by-default
```

#### 次にやること（Day 2）

```
[ ] Inspector を有効化（EC2 / ECR / Lambda の脆弱性スキャン）
[ ] Macie を有効化（S3の機密データ検出）※コストに注意
[ ] IAM Access Analyzer を有効化（外部アクセスの検出）
[ ] AWS Backup + ボールトロック
[ ] Security Hub の検出結果を EventBridge → SNS/Slack に通知
[ ] Config の自動修復ルール
```

### 判断2: 暗号化の設計

| 対象 | 設定方法 | 注意点 |
|---|---|---|
| S3 | バケットのデフォルト暗号化 | SSE-S3 は無料で既定有効。機密データは SSE-KMS |
| EBS | **リージョンのデフォルト暗号化を有効化** | 後からの有効化はスナップショット経由 |
| RDS / Aurora | 作成時に `StorageEncrypted: true` | **作成後に変更不可** ⚠️ |
| DynamoDB | 既定で暗号化 | CMKに変更可能 |
| EFS | 作成時に指定 | 作成後に変更不可 |
| Secrets Manager | 常にKMS | — |
| CloudWatch Logs | ロググループにKMSキーを指定 | — |

**「作成後に変更不可」が多いことに注意してください。** IaCのテンプレートに最初から書いておくのが唯一の対策です。

**SSE-KMS のコスト注意:** S3でSSE-KMSを使うと、オブジェクトごとにKMS APIが呼ばれて課金されます。**S3 Bucket Keys** を有効にすると呼び出し回数が最大99%削減されます。必ず有効にしてください。

```yaml
BucketEncryption:
  ServerSideEncryptionConfiguration:
    - ServerSideEncryptionByDefault:
        SSEAlgorithm: aws:kms
        KMSMasterKeyID: !Ref MyKey
      BucketKeyEnabled: true    # ★これ
```

### 判断3: シークレット管理の方針

```
アプリがDBに接続する
  └ Secrets Manager に保存 + RDS統合 + 自動ローテーション
      └ ECS: タスク定義の secrets で環境変数に注入（★タスク実行ロールに権限）
      └ Lambda: SDK で GetSecretValue（★実行ロールに権限）
      └ EC2: SDK で GetSecretValue（★インスタンスプロファイルに権限）

アプリの設定値（機密性低）
  └ SSM Parameter Store（無料）
      └ ECS/Lambda: 同様に注入

外部SaaSのAPIキー
  └ Secrets Manager（ローテーションはSaaS次第）

TLS証明書
  └ ACM（ALB/CloudFrontで使うなら）
```

**絶対にやってはいけないこと:**
- 環境変数に平文でパスワードを書く（`docker-compose.yml`, Lambda の環境変数）
- コードやGitにコミットする
- IAMアクセスキーをアプリに埋め込む（→ IAMロールを使う）

Lambdaの環境変数は**KMSで暗号化されますが、コンソールで見られます**。シークレットはSecrets Managerから実行時に取得してください。

### 判断4: 多層防御の構成

```
[ インターネット ]
       │
   ┌───▼────┐
   │ Shield  │ … DDoS（Standardは自動、無料）
   ├────────┤
   │ WAF     │ … L7攻撃（SQLi, XSS, レート制限, 地理的制限）
   ├────────┤
   │CloudFront│ … エッジで終端、オリジン隠蔽
   └───┬────┘
       │
   ┌───▼────┐
   │  ALB    │ … SG: 443 from 0.0.0.0/0
   ├────────┤
   │ SG(app) │ … 8080 from sg-alb のみ
   ├────────┤
   │ NACL    │ … サブネット境界（既知の悪性IPをDeny）
   ├────────┤
   │Isolated │ … DBはインターネット経路を持たないサブネット
   │ Subnet  │
   └────────┘
       │
   [ KMS暗号化 ] … 保管時の暗号化
```

Azureの「Front Door + WAF + App Gateway + NSG + Private Endpoint」と考え方は同じですが、部品名が違うだけです。

---

## ⑤ ハンズオン

### 実習1: KMS キーを作り、キーポリシーの効力を確認する

`kms.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: KMS カスタマー管理キー

Resources:
  StudyKey:
    Type: AWS::KMS::Key
    Properties:
      Description: 学習用の暗号化キー
      EnableKeyRotation: true          # ★年次自動ローテーション
      KeyPolicy:
        Version: '2012-10-17'
        Statement:
          # ★これを消すと誰もキーを操作できなくなる
          - Sid: EnableIAMPolicies
            Effect: Allow
            Principal: { AWS: !Sub 'arn:aws:iam::${AWS::AccountId}:root' }
            Action: 'kms:*'
            Resource: '*'

  StudyKeyAlias:
    Type: AWS::KMS::Alias
    Properties:
      AliasName: alias/study-key
      TargetKeyId: !Ref StudyKey

Outputs:
  KeyId: { Value: !Ref StudyKey }
  KeyArn: { Value: !GetAtt StudyKey.Arn }
```

```bash
aws cloudformation deploy --stack-name study-kms --template-file kms.yaml
```

暗号化と復号:

```bash
KEY_ID=$(aws cloudformation describe-stacks --stack-name study-kms \
  --query 'Stacks[0].Outputs[?OutputKey==`KeyId`].OutputValue' --output text)

# 暗号化
CIPHER=$(aws kms encrypt --key-id $KEY_ID --plaintext "$(echo -n 'secret message' | base64)" \
  --query CiphertextBlob --output text)
echo $CIPHER

# 復号
aws kms decrypt --ciphertext-blob fileb://<(echo $CIPHER | base64 -d) \
  --query Plaintext --output text | base64 -d
```

**キーポリシーを検証する:**

```bash
aws kms get-key-policy --key-id $KEY_ID --policy-name default --query Policy --output text | jq
```

第1章で作ったAssumeRoleのロールから、KMSの権限をIAMポリシーで付けても、キーポリシーで許可されていなければ失敗します。実際に試して**IAMポリシーだけでは足りない**ことを体感してください。

### 実習2: Secrets Manager でシークレットを管理する

```bash
# シークレット作成
aws secretsmanager create-secret --name study/app/api-key \
  --secret-string '{"apiKey":"abc123","endpoint":"https://api.example.com"}'

# 取得
aws secretsmanager get-secret-value --secret-id study/app/api-key \
  --query SecretString --output text | jq

# ローテーション後も古い値にアクセスできる（バージョンステージ）
aws secretsmanager list-secret-version-ids --secret-id study/app/api-key
```

### 実習3: Parameter Store（無料）と比較する

```bash
# 標準パラメータ（無料）
aws ssm put-parameter --name /study/app/log-level --value INFO --type String

# SecureString（KMSで暗号化、これも標準なら無料）
aws ssm put-parameter --name /study/app/db-password \
  --value 'P@ssw0rd!' --type SecureString --key-id alias/study-key

# 取得（復号あり）
aws ssm get-parameter --name /study/app/db-password --with-decryption \
  --query Parameter.Value --output text

# パス配下を一括取得（アプリ起動時の定番パターン）
aws ssm get-parameters-by-path --path /study/app --recursive --with-decryption
```

**`get-parameters-by-path` で階層的に設定を取得できる**のがParameter Storeの便利な点です。Azure App Configuration に近い使い方ができます。

### 実習4: GuardDuty を有効化して検出をテストする

```bash
# 有効化
DETECTOR_ID=$(aws guardduty create-detector --enable --query DetectorId --output text)

# サンプル検出結果を生成（★実際の攻撃なしでテストできる）
aws guardduty create-sample-findings --detector-id $DETECTOR_ID

# 検出結果を確認
aws guardduty list-findings --detector-id $DETECTOR_ID
aws guardduty get-findings --detector-id $DETECTOR_ID \
  --finding-ids $(aws guardduty list-findings --detector-id $DETECTOR_ID \
    --query 'FindingIds[0]' --output text) \
  --query 'Findings[0].{Type:Type,Severity:Severity,Title:Title}'
```

`create-sample-findings` は**実際の攻撃なしにアラート連携をテストできる**便利なコマンドです。Slack通知等のパイプラインを検証するのに使ってください。

### 実習5: Security Hub で全体を可視化する

```bash
aws securityhub enable-security-hub \
  --enable-default-standards

# 有効な標準を確認
aws securityhub get-enabled-standards

# 検出結果のサマリ
aws securityhub get-findings \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}' \
  --max-results 10 \
  --query 'Findings[].{Title:Title,Resource:Resources[0].Id}' --output table
```

コンソールで見ると **Azure の「セキュアスコア」に相当するコンプライアンススコア**が表示されます。CIS AWS Foundations Benchmark への準拠状況が一目でわかります。

### 実習6: Config Rule で検知する

```bash
# 例: S3バケットの暗号化が有効かを評価するマネージドルール
aws configservice put-config-rule --config-rule '{
  "ConfigRuleName": "s3-bucket-encryption-enabled",
  "Source": {
    "Owner": "AWS",
    "SourceIdentifier": "S3_BUCKET_SERVER_SIDE_ENCRYPTION_ENABLED"
  }
}'

# 評価結果
aws configservice get-compliance-details-by-config-rule \
  --config-rule-name s3-bucket-encryption-enabled \
  --query 'EvaluationResults[].{Resource:EvaluationResultIdentifier.EvaluationResultQualifier.ResourceId,Compliance:ComplianceType}' \
  --output table
```

**Azure Policy の `Audit` 効果と同じ体験**です。ただしAWS Configの有効化には別途「設定レコーダー」と配信チャネル (S3) の設定が必要です。

### 実習7: 予防（SCP）と検知（Config）の違いを体感する

Organizations環境がある場合のみ実施できます。

```
1. Config Rule で「暗号化されていないEBSボリューム」を検知する設定にする
   → 暗号化なしのボリュームを作れてしまう。あとから NON_COMPLIANT と報告される

2. SCP で ec2:CreateVolume に Condition: ec2:Encrypted = true を付ける
   → 暗号化なしのボリュームは作成そのものが失敗する
```

**Azure Policy の Deny と Audit の違いがそのまま SCP と Config の違いになっている**ことを確認してください。

### 片付け

```bash
aws secretsmanager delete-secret --secret-id study/app/api-key --force-delete-without-recovery
aws ssm delete-parameter --name /study/app/log-level
aws ssm delete-parameter --name /study/app/db-password
aws guardduty delete-detector --detector-id $DETECTOR_ID
aws cloudformation delete-stack --stack-name study-kms
```

> **KMSキーは即座には削除されません。** 7〜30日の待機期間後に削除されます（誤削除防止）。待機期間中は $1/月 の課金が続きます。

---

## ⑥ リンク

**AWS公式**
- [AWS KMS とは](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/overview.html)
- [KMS キーポリシー](https://docs.aws.amazon.com/ja_jp/kms/latest/developerguide/key-policies.html) — **IAMポリシーとの関係を必ず読む**
- [AWS Secrets Manager とは](https://docs.aws.amazon.com/ja_jp/secretsmanager/latest/userguide/intro.html)
- [SSM Parameter Store](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/systems-manager-parameter-store.html)
- [AWS Certificate Manager](https://docs.aws.amazon.com/ja_jp/acm/latest/userguide/acm-overview.html)
- [Amazon GuardDuty とは](https://docs.aws.amazon.com/ja_jp/guardduty/latest/ug/what-is-guardduty.html)
- [AWS Security Hub とは](https://docs.aws.amazon.com/ja_jp/securityhub/latest/userguide/what-is-securityhub.html)
- [Amazon Inspector とは](https://docs.aws.amazon.com/ja_jp/inspector/latest/user/what-is-inspector.html)
- [AWS Config とは](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/WhatIsConfig.html)
- [Config マネージドルール一覧](https://docs.aws.amazon.com/ja_jp/config/latest/developerguide/managed-rules-by-aws-config.html)
- [AWS WAF とは](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/what-is-aws-waf.html)
- [AWS Shield](https://docs.aws.amazon.com/ja_jp/waf/latest/developerguide/ddos-overview.html)
- [Amazon Macie とは](https://docs.aws.amazon.com/ja_jp/macie/latest/user/what-is-macie.html)
- [Amazon Security Lake](https://docs.aws.amazon.com/ja_jp/security-lake/latest/userguide/what-is-security-lake.html)
- [AWS セキュリティのベストプラクティス（Well-Architected セキュリティの柱）](https://docs.aws.amazon.com/ja_jp/wellarchitected/latest/security-pillar/welcome.html) — **必読**

**学習リソース**
- [AWS Security Reference Architecture (AWS SRA)](https://docs.aws.amazon.com/ja_jp/prescriptive-guidance/latest/security-reference-architecture/welcome.html) — **マルチアカウントのセキュリティ設計の一次情報。必読**
- [AWS Black Belt: セキュリティ関連](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [SIEM on Amazon OpenSearch Service](https://github.com/aws-samples/siem-on-amazon-opensearch-service) — AWS公式のSIEMソリューション
- [AWS セキュリティブログ](https://aws.amazon.com/jp/blogs/security/)

**Microsoft公式（逆引き）**
- [Azure と AWS を使用したマルチクラウド ID](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/security-identity)

---

## ⑦ 理解度チェック

1. Azure Key Vault に相当するAWSサービスを3つ挙げ、それぞれ何を保存するか説明してください。

2. IAMポリシーで `kms:Decrypt` を許可したのに、S3のKMS暗号化オブジェクトが読めません。何を確認しますか。

3. KMSキーポリシーから `Principal: arn:aws:iam::123456789012:root` のステートメントを削除しました。何が起きますか。

4. シークレットが150個あります。全部 Secrets Manager に入れる案の月額コストはいくらですか。代替案は何ですか。

5. Microsoft Defender for Cloud に相当するAWSサービスを挙げ、それぞれの役割を説明してください。

6. Azure Policy で「暗号化されていないディスクの作成を Deny」していました。AWSで同じことをするには何を使いますか。「作られたものを検出したい」場合は何を使いますか。

7. CloudFront にWAFを付けようとしたら、東京リージョンで作ったWebACLが選択肢に出てきません。なぜですか。

8. ALBで使っているACM証明書を、EC2上のnginxにも使いたいと言われました。可能ですか。

9. Microsoft Sentinel でセキュリティログを統合分析していました。AWSで同等の環境を作るにはどうしますか。

10. 新規AWSアカウントを受け取りました。最初にやるべきセキュリティ設定を5つ挙げてください。

<details>
<summary>解答の要点</summary>

1. **KMS**（暗号化キー）、**Secrets Manager**（DBパスワード等、ローテーション付き）、**ACM**（TLS証明書）。加えて安価な代替として SSM Parameter Store（設定値・SecureString）。
2. **KMSキーポリシー**。KMSはキーポリシーで許可されていない操作をIAMポリシーだけでは許可できない。キーポリシーに当該プリンシパルの `kms:Decrypt` 許可があるか、または `Principal: root` のステートメント（IAMポリシー委譲）があるかを確認。
3. **誰もそのキーを操作・管理できなくなる**。IAMポリシーによる制御が委譲されなくなるため、rootユーザーでも復旧できず、AWSサポートに連絡するしかなくなる。
4. 150 × $0.40 = **月$60** + API呼び出し料金。代替は、ローテーションやRDS統合が不要なものを **SSM Parameter Store の SecureString**（標準パラメータは無料）に移す。
5. **GuardDuty**（脅威検知）、**Inspector**（脆弱性スキャン）、**Security Hub**（統合ダッシュボードとCSPMスコアリング）、**Macie**（S3の機密データ検出）、**Config**（構成コンプライアンス）。
6. 予防（Deny）は **SCP**（`ec2:Encrypted` 条件）。検知は **AWS Config Rules**（`encrypted-volumes` 等のマネージドルール）。自動修復まで含めるなら Config + SSM Automation。
7. **CloudFront用のWebACLは `us-east-1`（バージニア北部）に作成する必要がある**。CloudFrontがグローバルサービスのため。ACM証明書も同様。
8. **できない**。ACMのパブリック証明書は秘密鍵をエクスポートできず、ALB/NLB/CloudFront/API Gateway等のAWSサービスでのみ使える。EC2上で使うには外部CA/Let's Encryptの証明書を用意する。
9. AWSに Sentinel 相当の統合SIEMは無い。**Amazon Security Lake**（OCSF形式でS3に集約）+ **OpenSearch Service** で構築するか、**Splunk/Datadog等の3rd party SIEM** を使う。AWS公式の [SIEM on Amazon OpenSearch Service](https://github.com/aws-samples/siem-on-amazon-opensearch-service) も選択肢。
10. ① ルートユーザーにMFA設定＆以降使わない ② IAM Identity Center 有効化（IAMユーザーを作らない）③ CloudTrail 全リージョン有効化 ④ GuardDuty + Security Hub 有効化 ⑤ AWS Budgets で予算アラート。加えて S3のアカウントレベル ブロックパブリックアクセス、EBSデフォルト暗号化、SCPガードレール。

</details>

---

前章: [第6章 データベース](../06-database/) / 次章: [第8章 可観測性と運用](../08-observability-ops/)
