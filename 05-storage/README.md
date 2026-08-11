# 第5章 ストレージ

**所要時間: 約4時間**

「ストレージアカウントが無い」「S3のブロックパブリックアクセス」「EBSはAZに固定」の3点を押さえれば、この章は難しくありません。

## この章のゴール

- [ ] S3にストレージアカウント相当の階層が無いことと、その意味を説明できる
- [ ] S3のブロックパブリックアクセスとバケットポリシーの関係を説明できる
- [ ] S3ストレージクラスをコストとアクセス頻度から選べる
- [ ] EBSがAZに固定されることの設計上の意味を説明できる
- [ ] EFS / FSx を使い分けられる

---

## ① Azureではこうだった

```
ストレージアカウント (mystorageacct)   ← グローバル一意、レプリケーション設定(LRS/ZRS/GRS)、
  ├── Blob コンテナー                    アクセス層、ファイアウォール、暗号化 をここで設定
  │     └── Blob（Hot / Cool / Cold / Archive）
  ├── ファイル共有 (Azure Files)
  ├── キュー
  └── テーブル
```

Azureエンジニアの感覚:
- **ストレージアカウントが設定の単位**。冗長化・アクセス層・ネットワーク制限をここで一括設定
- 1つのストレージアカウントに Blob / Files / Queue / Table が同居
- 冗長化は LRS / ZRS / GRS / RA-GRS から選ぶ
- マネージドディスクは別リソース

**AWSにはストレージアカウントに相当する階層がありません。** これが最初の戸惑いポイントです。

---

## ② AWS対応表

| Azure | AWS | 公式ドキュメント |
|---|---|---|
| **ストレージアカウント** | **相当物なし** ⚠️ | — |
| Blob コンテナー | **S3 バケット** ⚠️ | [Amazon S3 とは](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Welcome.html) |
| Blob | S3 オブジェクト | 同上 |
| アクセス層 (Hot/Cool/Cold/Archive) | **ストレージクラス**（7種類以上）⚠️ | [ストレージクラス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage-class-intro.html) |
| （Blobの自動階層化） | **S3 Intelligent-Tiering** | [Intelligent-Tiering](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/intelligent-tiering.html) |
| ライフサイクル管理 | **S3 ライフサイクルルール** | [ライフサイクル設定](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lifecycle-mgmt.html) |
| BLOBバージョニング | S3 バージョニング | [バージョニング](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html) |
| 不変ストレージ (WORM) | **S3 Object Lock** | [Object Lock](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lock.html) |
| SAS トークン | **S3 事前署名URL (Presigned URL)** | [事前署名URL](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/using-presigned-url.html) |
| Blob の静的Webサイト | S3 静的ウェブサイトホスティング | [静的ウェブサイト](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/WebsiteHosting.html) |
| **Azure Files (SMB/NFS)** | **EFS** (NFS) / **FSx for Windows** (SMB) ⚠️ 2つに分かれる | [Amazon EFS](https://docs.aws.amazon.com/ja_jp/efs/latest/ug/whatisefs.html) |
| Azure NetApp Files | FSx for NetApp ONTAP | [FSx](https://docs.aws.amazon.com/ja_jp/fsx/latest/ONTAPGuide/what-is-fsx-ontap.html) |
| **マネージドディスク** | **Amazon EBS** ⚠️ AZ固定 | [Amazon EBS](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/what-is-ebs.html) |
| 一時ディスク | インスタンスストア（NVMe） | [インスタンスストア](https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/InstanceStorage.html) |
| ディスクスナップショット | EBS スナップショット（**S3に保存**） | [EBSスナップショット](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/ebs-snapshots.html) |
| Azure Backup | **AWS Backup** | [AWS Backup](https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/whatisbackup.html) |
| Azure Data Box | AWS Snowball | [Snow Family](https://docs.aws.amazon.com/ja_jp/snowball/latest/developer-guide/whatissnowball.html) |
| StorSimple | AWS Storage Gateway | [Storage Gateway](https://docs.aws.amazon.com/ja_jp/storagegateway/latest/userguide/WhatIsStorageGateway.html) |
| ストレージアカウントのファイアウォール | **バケットポリシー + VPCエンドポイントポリシー** | — |

Microsoft公式の逆引き: [Azure と AWS 上のストレージ](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/storage)

---

## ③ 決定的な違い

### 違い1: ストレージアカウントが無い

Azureでは「ストレージアカウント」に設定が集約されていました。AWSでは**バケット単位**（またはオブジェクト単位）で個別に設定します。

| Azureでストレージアカウントに設定していたもの | AWSではどこで設定するか |
|---|---|
| レプリケーション (LRS/ZRS/GRS) | **選択肢が無い**。S3 Standardは自動的にAZ横断で冗長化。クロスリージョンは **CRR（レプリケーション設定）** |
| アクセス層 | オブジェクトごとの**ストレージクラス** + ライフサイクルルール |
| ネットワークアクセス制限 | **バケットポリシー**の `Condition`（`aws:SourceVpce`, `aws:SourceIp`） |
| 暗号化 | バケットのデフォルト暗号化設定（**SSE-S3 が既定で有効**） |
| BLOB/File/Queue/Table の同居 | **同居しない**。S3 / EFS / SQS / DynamoDB は完全に別サービス |

**S3の冗長性について:** S3 Standard は追加設定なしで**複数AZに冗長化**され、99.999999999%（イレブンナイン）の耐久性を持ちます。AzureのようにLRSを選んで安くする、ということはできません（S3 One Zone-IA が単一AZ版で安い）。

**クロスリージョンレプリケーション (CRR)** はAzureのGRSに相当しますが、**明示的に設定が必要**で、レプリカ側にも保管料と転送料がかかります。

→ [S3 レプリケーション](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/replication.html)

### 違い2: バケット名はグローバル一意 + パブリックアクセス問題 ★重要

**S3バケット名は全AWSアカウントで一意です。** Azureのストレージアカウント名と同じ性質ですが、AWSでは**バケットが直接データの入れ物**なので影響が大きくなります。

```
❌ my-app-data              ← 誰かが取っている可能性が高い
✅ my-app-data-123456789012-apne1   ← アカウントID + リージョンを含める
```

**命名規約の推奨:** `<system>-<env>-<purpose>-<account-id>-<region>`

#### ブロックパブリックアクセス（AWSで最も有名な事故の防止機構）

S3の情報漏洩事故はクラウドセキュリティ事故の代名詞になっています。AWSは対策として **ブロックパブリックアクセス**を導入し、**2023年4月以降に作成される新規バケットではデフォルトで全て有効**になっています。

4つの設定があります:

| 設定 | 意味 |
|---|---|
| `BlockPublicAcls` | パブリックなACLの**新規設定**をブロック |
| `IgnorePublicAcls` | 既存のパブリックACLを**無視** |
| `BlockPublicPolicy` | パブリックなバケットポリシーの**新規設定**をブロック |
| `RestrictPublicBuckets` | パブリックポリシーを持つバケットへの**匿名アクセスを制限** |

**実務での鉄則: 4つ全てを有効にしたまま運用する。** 静的サイトを公開したい場合も、S3を直接公開するのではなく **CloudFront + Origin Access Control (OAC)** を使ってください。

```
❌ S3バケットをパブリック公開 → CloudFront
✅ S3は完全非公開 → CloudFront (OAC) がバケットポリシーで許可された唯一のアクセス元
```

→ [S3 ブロックパブリックアクセス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/access-control-block-public-access.html)
→ [CloudFront の Origin Access Control](https://docs.aws.amazon.com/ja_jp/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

**ACLは使わない。** 現在のベストプラクティスは、バケットの「オブジェクト所有者」設定を `Bucket owner enforced`（ACL無効）にして、**バケットポリシーとIAMポリシーだけで制御する**ことです。2023年以降の新規バケットではこれが既定です。

### 違い3: ストレージクラスが細かい

Azureの4層 (Hot/Cool/Cold/Archive) に対し、S3は選択肢が多いです。

| ストレージクラス | 用途 | 最小保存期間 | 取り出し | Azure相当 |
|---|---|---|---|---|
| **S3 Standard** | 頻繁アクセス | なし | 即時 | Hot |
| **S3 Intelligent-Tiering** | ⭐ **アクセスパターン不明** | なし | 即時 | （自動階層化） |
| S3 Standard-IA | 低頻度・即時取り出し | 30日 | 即時 | Cool |
| S3 One Zone-IA | 低頻度・**単一AZ**・再作成可能 | 30日 | 即時 | （LRS + Cool） |
| S3 Glacier Instant Retrieval | アーカイブだが即時取り出し | 90日 | 即時 | Cold |
| S3 Glacier Flexible Retrieval | アーカイブ | 90日 | 分〜数時間 | Archive |
| S3 Glacier Deep Archive | 長期保管（最安） | 180日 | 12時間〜 | Archive |

**最小保存期間の罠:** Standard-IA に置いたオブジェクトを10日で消すと、**30日分の料金が請求されます**。ライフサイクルルールで短命なオブジェクトをIAに移すと、かえって高くつきます。

**実務での推奨:**
- **アクセスパターンが読めない → S3 Intelligent-Tiering 一択**。監視料（オブジェクトあたり月$0.0025/1000個）はかかるが、自動で最適な層に移動し、最小保存期間のペナルティもない
- ログの長期保管 → ライフサイクルで Standard → Glacier Flexible → Deep Archive
- 一時ファイル → ライフサイクルで N日後に削除

→ [S3 ストレージクラス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage-class-intro.html)

### 違い4: EBS は単一AZに固定される ★設計に効く

| | Azure マネージドディスク | AWS EBS |
|---|---|---|
| 可用性 | LRS / **ZRS（ゾーン冗長ディスク）が選べる** | **単一AZのみ**。ZRS相当は無い ⚠️ |
| 別AZへの移動 | ZRSなら不要 | **スナップショット → 別AZで復元** |
| 複数VMからのアタッチ | 共有ディスク（一部SKU） | **マルチアタッチ**（io1/io2 のみ、Nitroインスタンス限定） |
| スナップショット保存先 | ストレージアカウント | **S3（増分・自動管理）** |
| タイプ | Premium SSD v2 / Premium SSD / Standard SSD / HDD | **gp3 / gp2 / io2 / io1 / st1 / sc1** |

**EBSはAZに固定されるため、EC2をAZ間で移動させるにはスナップショットを介する必要があります。** Azureのゾーン冗長ディスクのような選択肢はありません。

これが「AWSでは可用性をインスタンスレベルではなくASG + ELBで作る」設計に繋がります。**個々のインスタンスは使い捨て、状態はEBSに持たせない（S3/RDS/EFSに置く）** という発想です。

#### EBSボリュームタイプの選択

| タイプ | 特徴 | 選ぶ場面 |
|---|---|---|
| **gp3** | ⭐ **既定の選択肢**。容量とIOPS/スループットを**独立して設定できる** | ほぼ全て |
| gp2 | 旧世代。容量に比例してIOPSが決まる | 新規では選ばない |
| io2 Block Express | 超高IOPS、高耐久 | 大規模DB |
| st1 / sc1 | HDD、シーケンシャル向け | ログ、ビッグデータ |

**gp2 を gp3 に変更するだけで約20%安くなり、しかもベースIOPSが3,000保証されます。** 既存環境の見直しで最初にやるべきことの1つです。Azureの Premium SSD v2 と近い考え方です。

```bash
aws ec2 modify-volume --volume-id vol-xxx --volume-type gp3
```

→ [EBS ボリュームの種類](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/ebs-volume-types.html)

### 違い5: Azure Files が EFS と FSx に分かれる

Azure Files は SMB と NFS の両方を1サービスで提供していましたが、AWSでは分かれています。

| プロトコル | AWS | 用途 |
|---|---|---|
| **NFS (Linux)** | **Amazon EFS** | Linuxコンテナ/EC2の共有ストレージ。**自動スケール、AZ横断** |
| **SMB (Windows)** | **FSx for Windows File Server** | Windowsファイルサーバー。Active Directory統合 |
| Lustre (HPC) | FSx for Lustre | 機械学習、HPC |
| NetApp ONTAP | FSx for NetApp ONTAP | オンプレのNetAppからの移行 |
| OpenZFS | FSx for OpenZFS | ZFSワークロード |

**EFSはAZをまたいでアクセスできる**のがEBSとの決定的な違いです。ECS/EKSの永続ボリュームとしてよく使われます。

**EFSのコスト注意:** EFS Standard は S3 Standard の約10倍の単価です。大量データの置き場には向きません。ライフサイクル管理で低頻度アクセス層 (IA) に移すか、S3を使ってください。

→ [Amazon EFS とは](https://docs.aws.amazon.com/ja_jp/efs/latest/ug/whatisefs.html)

### 違い6: 事前署名URL (Presigned URL) と SAS

| | Azure SAS | AWS 事前署名URL |
|---|---|---|
| 発行方法 | ストレージキーまたはユーザー委任キーで署名 | **署名者のIAM権限で署名** |
| 有効期限 | 任意に設定可能 | **最大7日**（IAMロールの一時認証情報を使う場合はそのセッション期限まで） |
| 権限の粒度 | 読み取り/書き込み/削除等を指定 | **署名時のオペレーション（GetObject / PutObject）で決まる** |
| ポリシー | ストアドアクセスポリシーで一元管理・失効可能 | **個別に失効できない**（署名者の権限を剥奪すれば無効化される） |

**重要な性質: 事前署名URLの権限は「署名した主体の権限」を超えられません。** 署名者がそのオブジェクトを読めなければ、発行したURLも機能しません。

```bash
# 15分有効なダウンロードURLを発行
aws s3 presign s3://my-bucket/report.pdf --expires-in 900
```

→ [事前署名URL](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/using-presigned-url.html)

### 違い7: S3 の整合性モデル

S3は2020年12月以降、**すべてのオペレーションで強い読み取り整合性 (Strong Read-After-Write Consistency)** を提供します。以前は結果整合性でしたが、現在は書き込み直後の読み取りが保証されます。

Azure Blob も強い整合性なので、この点で差はなくなりました。ただし**古い技術記事には「S3は結果整合性」と書かれているので注意してください**。

→ [S3 のデータ整合性モデル](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel)

---

## ④ 実務での設計判断

### 判断1: 何を使うか

```
オブジェクト（画像、ログ、バックアップ、データレイク） → S3
EC2のOSディスク・DBのデータ領域                       → EBS (gp3)
複数のLinuxインスタンス/コンテナで共有                 → EFS
Windowsのファイルサーバー（SMB, AD統合）              → FSx for Windows
超高速な一時領域（キャッシュ、スクラッチ）             → インスタンスストア（NVMe）
オンプレからのファイル移行・ハイブリッド               → Storage Gateway
```

**迷ったらS3です。** AWSではS3が中心にあり、コスト効率と耐久性で圧倒的に有利です。「Azureで Azure Files を使っていたから EFS」と短絡せず、S3で済まないかを先に検討してください。

### 判断2: S3バケットの必須設定チェックリスト

新規バケットを作るときは、以下を必ず設定してください。

```
[ ] ブロックパブリックアクセス 4つ全て有効
[ ] オブジェクト所有者 = Bucket owner enforced（ACL無効）
[ ] デフォルト暗号化（SSE-S3 は自動。機密データは SSE-KMS）
[ ] バージョニング有効化（誤削除・ランサムウェア対策）
[ ] ライフサイクルルール
      - 不完全なマルチパートアップロードを7日で削除（★見えないゴミが溜まる）
      - 古いバージョンを N日後に削除
      - 必要ならストレージクラスの移行
[ ] サーバーアクセスログ または CloudTrail データイベント（監査要件がある場合）
[ ] バケットポリシーで HTTPS 必須化（aws:SecureTransport）
[ ] タグ（System, Environment, Owner）
```

**「不完全なマルチパートアップロードの削除」は忘れられがちです。** 失敗したアップロードの断片が課金対象として残り続けます。

HTTPS必須化のバケットポリシー:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyInsecureTransport",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::my-bucket", "arn:aws:s3:::my-bucket/*"],
    "Condition": { "Bool": { "aws:SecureTransport": "false" } }
  }]
}
```

### 判断3: バックアップ戦略

Azure Backup に相当するのが **AWS Backup** です。

| | Azure Backup | AWS Backup |
|---|---|---|
| 対象 | VM, Files, SQL, Blob 等 | EBS, EFS, RDS, DynamoDB, FSx, S3, EC2 等 |
| ポリシー | バックアップポリシー | **バックアップ プラン** |
| 保管 | Recovery Services コンテナー | **バックアップ ボールト** |
| クロスリージョン | GRS | **コピー先を別リージョンに指定** |
| 論理削除保護 | 論理削除 | **ボールトロック**（WORM、削除不可） |

**ランサムウェア対策として ボールトロック (Vault Lock) を検討してください。** コンプライアンスモードでロックすると、rootユーザーですらバックアップを削除できなくなります。

```bash
aws backup put-backup-vault-lock-configuration \
  --backup-vault-name study-vault \
  --min-retention-days 7 --max-retention-days 365 \
  --changeable-for-days 3
```

→ [AWS Backup ボールトロック](https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/vault-lock.html)

### 判断4: データ転送コスト

**AWSのデータ転送料金はAzureと構造が似ていますが、S3周りに固有の注意点があります。**

| 経路 | 課金 |
|---|---|
| インターネット → S3（アップロード） | **無料** |
| S3 → インターネット（ダウンロード） | 課金（月100GBまで無料枠あり） |
| S3 → 同一リージョンのEC2 | **無料** |
| S3 → 別リージョン | 課金 |
| S3 → CloudFront | **無料**（2021年12月以降） |
| S3 → NAT Gateway 経由でEC2 | **NAT GWのデータ処理料が発生** ⚠️ |

**最後の行が重要です。** PrivateサブネットのEC2/ECSからS3にアクセスすると、S3 Gateway エンドポイントが無い場合はNAT Gateway経由になり、無料のはずの通信にデータ処理料がかかります。**S3 Gateway エンドポイントは無料なので必ず作ってください**（第2章参照）。

---

## ⑤ ハンズオン

### 実習1: セキュアなS3バケットを CloudFormation で作る

`s3-secure.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 実務で使えるセキュアなS3バケット

Resources:
  Bucket:
    Type: AWS::S3::Bucket
    DeletionPolicy: Delete           # 学習用。本番は Retain
    Properties:
      BucketName: !Sub 'study-secure-${AWS::AccountId}-${AWS::Region}'

      # ★ブロックパブリックアクセス 4つ全て有効
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true

      # ★ACL無効化（現在のベストプラクティス）
      OwnershipControls:
        Rules:
          - ObjectOwnership: BucketOwnerEnforced

      # ★デフォルト暗号化
      BucketEncryption:
        ServerSideEncryptionConfiguration:
          - ServerSideEncryptionByDefault:
              SSEAlgorithm: AES256
            BucketKeyEnabled: true    # KMS使用時のリクエストコスト削減

      # ★バージョニング（誤削除・ランサムウェア対策）
      VersioningConfiguration:
        Status: Enabled

      # ★ライフサイクル
      LifecycleConfiguration:
        Rules:
          - Id: AbortIncompleteUploads
            Status: Enabled
            AbortIncompleteMultipartUpload:
              DaysAfterInitiation: 7    # ★見えないゴミの掃除
          - Id: ExpireOldVersions
            Status: Enabled
            NoncurrentVersionExpiration:
              NoncurrentDays: 30
          - Id: TransitionToIntelligentTiering
            Status: Enabled
            Transitions:
              - StorageClass: INTELLIGENT_TIERING
                TransitionInDays: 0

      Tags:
        - { Key: System, Value: aws-study }
        - { Key: Environment, Value: dev }

  # ★HTTPS必須化
  BucketPolicy:
    Type: AWS::S3::BucketPolicy
    Properties:
      Bucket: !Ref Bucket
      PolicyDocument:
        Version: '2012-10-17'
        Statement:
          - Sid: DenyInsecureTransport
            Effect: Deny
            Principal: '*'
            Action: 's3:*'
            Resource:
              - !GetAtt Bucket.Arn
              - !Sub '${Bucket.Arn}/*'
            Condition:
              Bool: { 'aws:SecureTransport': 'false' }

Outputs:
  BucketName: { Value: !Ref Bucket }
```

```bash
aws cloudformation deploy --stack-name study-s3 --template-file s3-secure.yaml

BUCKET=$(aws cloudformation describe-stacks --stack-name study-s3 \
  --query 'Stacks[0].Outputs[?OutputKey==`BucketName`].OutputValue' --output text)
```

### 実習2: パブリックアクセスをブロックされることを確認する

```bash
echo "secret data" > test.txt
aws s3 cp test.txt s3://$BUCKET/

# パブリック公開を試みる → ブロックされる
aws s3api put-object-acl --bucket $BUCKET --key test.txt --acl public-read
```

`AccessControlListNotSupported` または `AccessDenied` が返ることを確認してください。**これがAWSがS3情報漏洩事故に対して打った手です。**

### 実習3: 事前署名URLを発行する

```bash
aws s3 presign s3://$BUCKET/test.txt --expires-in 300
```

出力されたURLをブラウザで開いてください。5分後にアクセスすると `Request has expired` になります。Azure SAS と同じ用途です。

### 実習4: バージョニングと誤削除からの復旧

```bash
# v1
echo "version 1" > data.txt && aws s3 cp data.txt s3://$BUCKET/data.txt
# v2
echo "version 2" > data.txt && aws s3 cp data.txt s3://$BUCKET/data.txt

# バージョン一覧
aws s3api list-object-versions --bucket $BUCKET --prefix data.txt \
  --query 'Versions[].{Id:VersionId,Latest:IsLatest,Date:LastModified}' --output table

# 削除（★削除マーカーが付くだけで実体は消えない）
aws s3 rm s3://$BUCKET/data.txt
aws s3api list-object-versions --bucket $BUCKET --prefix data.txt

# 削除マーカーを消して復活させる
DELETE_MARKER=$(aws s3api list-object-versions --bucket $BUCKET --prefix data.txt \
  --query 'DeleteMarkers[0].VersionId' --output text)
aws s3api delete-object --bucket $BUCKET --key data.txt --version-id $DELETE_MARKER

aws s3 cp s3://$BUCKET/data.txt -    # 復活している
```

**バージョニング有効時の `rm` は削除マーカーを付けるだけ**という挙動を理解してください。これがランサムウェア対策になる一方、「消したつもりでストレージ料金がかかり続ける」原因にもなります（だからライフサイクルで古いバージョンを消す）。

### 実習5: ストレージクラスとコストを確認する

```bash
# ストレージクラスを指定してアップロード
aws s3 cp test.txt s3://$BUCKET/archive/test.txt --storage-class GLACIER_IR

aws s3api list-objects-v2 --bucket $BUCKET \
  --query 'Contents[].{Key:Key,Class:StorageClass,Size:Size}' --output table
```

**S3 Storage Lens**（コンソール）で、バケット全体のストレージクラス分布とコスト最適化の推奨が見られます。
→ [S3 Storage Lens](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage_lens.html)

### 実習6: EBSボリュームを gp2 から gp3 に変換する

```bash
# gp2 のボリュームを探す
aws ec2 describe-volumes --filters "Name=volume-type,Values=gp2" \
  --query 'Volumes[].{Id:VolumeId,Size:Size,Az:AvailabilityZone}' --output table

# gp3 に変換（★無停止で実行可能、約20%安くなる）
aws ec2 modify-volume --volume-id vol-xxxxx --volume-type gp3

aws ec2 describe-volumes-modifications --volume-ids vol-xxxxx
```

### 実習7: EBSがAZに固定されることを確認する

```bash
# 1a にボリュームを作る
VOL=$(aws ec2 create-volume --availability-zone ap-northeast-1a \
  --size 8 --volume-type gp3 --query VolumeId --output text)

# 1c のインスタンスにアタッチしようとする → 失敗する
aws ec2 attach-volume --volume-id $VOL --instance-id <1c上のインスタンスID> --device /dev/sdf
```

`InvalidVolume.ZoneMismatch` が返ります。**Azureのゾーン冗長ディスクのような選択肢は無い**ことを体感してください。

別AZへ移すにはスナップショット経由です:

```bash
SNAP=$(aws ec2 create-snapshot --volume-id $VOL --query SnapshotId --output text)
aws ec2 wait snapshot-completed --snapshot-ids $SNAP
aws ec2 create-volume --availability-zone ap-northeast-1c --snapshot-id $SNAP --volume-type gp3
```

### 片付け

```bash
aws s3 rm s3://$BUCKET --recursive
# バージョニング有効時は全バージョンの削除が必要
aws s3api delete-objects --bucket $BUCKET --delete "$(aws s3api list-object-versions \
  --bucket $BUCKET --query '{Objects: Versions[].{Key:Key,VersionId:VersionId}}' --output json)"
aws cloudformation delete-stack --stack-name study-s3
aws ec2 delete-volume --volume-id $VOL
```

> **バージョニング有効なバケットは、全バージョンと削除マーカーを消さないと削除できません。** CloudFormationのスタック削除が失敗する典型原因です。

---

## ⑥ リンク

**AWS公式**
- [Amazon S3 とは](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Welcome.html)
- [S3 ブロックパブリックアクセス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/access-control-block-public-access.html) — **必読**
- [S3 のセキュリティのベストプラクティス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/security-best-practices.html)
- [S3 ストレージクラス](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage-class-intro.html)
- [S3 ライフサイクル設定](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
- [S3 バージョニング](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html)
- [S3 事前署名URL](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/using-presigned-url.html)
- [S3 Object Lock](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/object-lock.html)
- [Amazon EBS とは](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/what-is-ebs.html)
- [EBS ボリュームの種類](https://docs.aws.amazon.com/ja_jp/ebs/latest/userguide/ebs-volume-types.html)
- [Amazon EFS とは](https://docs.aws.amazon.com/ja_jp/efs/latest/ug/whatisefs.html)
- [Amazon FSx](https://docs.aws.amazon.com/ja_jp/fsx/)
- [AWS Backup とは](https://docs.aws.amazon.com/ja_jp/aws-backup/latest/devguide/whatisbackup.html)
- [S3 Storage Lens](https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/storage_lens.html)

**学習リソース**
- [AWS Black Belt: Amazon S3](https://aws.amazon.com/jp/aws-jp-introduction/aws-jp-webinar-service-cut/)
- [Amazon S3 の料金](https://aws.amazon.com/jp/s3/pricing/)

**Microsoft公式（逆引き）**
- [Azure と AWS 上のストレージ](https://learn.microsoft.com/ja-jp/azure/architecture/aws-professional/storage)

---

## ⑦ 理解度チェック

1. Azureでストレージアカウントに設定していた「レプリケーション」「アクセス層」「ネットワーク制限」は、AWSではそれぞれどこで設定しますか。

2. S3バケット `my-app-data` を作ろうとしたら `BucketAlreadyExists` が返りました。なぜですか。どう命名すべきですか。

3. 静的Webサイトを公開したい。S3バケットをパブリック公開する案が出ました。何を提案しますか。

4. ログファイルを大量に生成し、30日以内に必ず削除します。コスト削減のため Standard-IA に移すライフサイクルルールを提案されました。何を指摘しますか。

5. EC2を ap-northeast-1a から 1c に移動する必要があります。データはEBSにあります。手順を説明してください。Azureならどうしていましたか。

6. ECSのFargateタスク5個で同じディレクトリを共有したい。何を使いますか。EBSではダメな理由は何ですか。

7. 既存環境のコスト削減を1つだけ提案するとしたら、EBSに関して何をしますか。

8. S3バケットの「使用量」がコンソールの表示より請求が多い。考えられる原因を2つ挙げてください。

9. Azure SAS で1年有効なURLを発行していました。AWSの事前署名URLで同じことができますか。

<details>
<summary>解答の要点</summary>

1. レプリケーション → **選択肢が無い**（S3 Standardは自動的に複数AZ冗長。クロスリージョンはCRRを明示設定）。アクセス層 → オブジェクトごとの**ストレージクラス**とライフサイクルルール。ネットワーク制限 → **バケットポリシーの `Condition`**（`aws:SourceVpce` / `aws:SourceIp`）。
2. S3バケット名は**全AWSアカウントでグローバル一意**のため。`<system>-<env>-<purpose>-<accountid>-<region>` のようにアカウントIDとリージョンを含める。
3. S3をパブリックにせず、**CloudFront + Origin Access Control (OAC)** を使う。ブロックパブリックアクセスは4つ全て有効のまま、バケットポリシーでCloudFrontディストリビューションのみを許可する。
4. Standard-IA には**最小保存期間30日**があり、30日以内に削除すると30日分が課金される。移行のリクエスト料金も加わり、Standardのまま置くより高くなる可能性が高い。ライフサイクルは「N日後に削除」だけにすべき。
5. EBSは単一AZ固定なので、① スナップショットを作成 ② 1c でスナップショットからボリュームを復元 ③ 1c のインスタンスにアタッチ。Azureではゾーン冗長ディスク (ZRS) を選べば移動不要だった。
6. **Amazon EFS**（NFS）。EBSは単一AZ固定かつ通常は1インスタンスにしかアタッチできない（マルチアタッチはio1/io2 + Nitro限定でファイルシステムのクラスタ対応も必要）。Fargateは複数AZに分散するのでEFSが適切。
7. **gp2 ボリュームを gp3 に変換する**。無停止で実行でき、約20%安くなり、ベースIOPSも3,000保証される。加えてアタッチされていない孤立ボリュームと古いスナップショットの棚卸し。
8. ① **バージョニング有効で古いバージョンが残っている**（`rm` しても削除マーカーが付くだけ）② **不完全なマルチパートアップロードの断片**が残っている。どちらもライフサイクルルールで自動削除できる。
9. **できない**。事前署名URLの最大有効期限は7日。さらにIAMロールの一時認証情報で署名した場合はそのセッション期限（最大12時間等）が上限になる。長期公開が必要なら CloudFront の署名付きURL/Cookie を使う。

</details>

---

前章: [第4章 コンテナとサーバーレス](../04-container-serverless/) / 次章: [第6章 データベース](../06-database/)
