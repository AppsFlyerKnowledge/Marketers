---
title: Data Clean Room ｜ クラウドサービスの設定
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2022-03-06T08:23:55Z'
  edited_at: '2026-11-10T18:57:35Z'
  id: 4591167507217
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/4591167507217
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** データウェアハウス（BigQuery、Snowflake）やクラウドストレージのバケット（Amazon S3、GCS）を1つ以上設定し、Data Clean Roomとデータを共有してレポートを受信します。

<div id="overview" />

## 概要

Data Clean Room（DCR）の利用には、以下の設定が必要です。

* 自社システムのファーストパーティデータ（カスタムデータソース）をDCRが読み込むクラウドサービスと保存場所。これらを使って**入力用のデータ接続**を作成します。
* DCRが処理後のレポートを配信するクラウドサービスと保存場所。これらを使って**出力用のデータ接続**を作成します。

入力用・出力用のデータ接続は、次の2段階で作成します。

* **手順1：** 選択したクラウドサービスの管理画面で、DCRと連携するための準備を行います（この記事で説明）。
* **手順2：** AppsFlyer上で、クラウドサービスとDCRを接続します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections">「Data Clean Room ｜ データ接続の管理」</Anchor>をご覧ください。

<div id="note" />

> 📘 **注意**
>
> データソースの要件の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#ソースの要件">「Data Clean Room ｜ ソースの管理」</Anchor>をご覧ください。
>
> * データ形式*（すべてのデータソース）*
> * テーブルの列*（データウェアハウス内のソース）*
> * ファイル名と形式*（クラウドストレージのバケット内のソース）*

<div id="supported-cloud-services" />

### 対応するクラウドサービス

DCRへの入力用・出力用のデータ接続には、次の2種類のクラウドサービスを利用できます。

* **データウェアハウス：** BigQuery、Snowflake
* **クラウドストレージのバケット：** Amazon S3（AWS）、GCS

入力用・出力用のデータ接続に、いずれか1つのサービスを使用することも、複数を組み合わせることもできます。

<div id="important" />

> 🚧 **重要**
>
> * 1つのレポートに複数のカスタムデータソースを使用する場合は、クラウドストレージのバケットに配置する必要があります。
> * Amazon S3やGCSの同じバケットを入力用と出力用の両方に使用する構成は、一般的です。必ず[この構成用の手順](/docs/data-clean-room-setting-up-cloud-services#同じクラウドストレージのバケットを入力用出力用の両方に設定する方法)に従ってください。

<div id="setting-up-cloud-services-for-inbound-connections" />

## 入力用のデータ接続に使うクラウドサービスの設定

以下の各タブの手順に従って、選択したクラウドサービスをDCRの入力用のデータ接続に使えるよう準備します。

<div id="data-warehouses--bigquery-and-snowflake" />

### データウェアハウス ｜ BigQueryとSnowflake

<div id="bigquery-inbound" />

<Accordion title="BigQuery">

**注意：** 以下の操作は、Google Cloudの管理者が行う必要があります。

**データセットを作成し、DCRに権限を付与する手順：**

1. Google Cloudコンソールにログインします。
2. BigQueryのページに移動します。
3. 新規または既存のGoogle Cloudプロジェクトに、DCR専用のデータセットを作成します。
   1. **左側**のパネルで、プロジェクトIDの右側にある<strong>［View actions］</strong>ボタン<Image alt="BQ_view_actions_button.png" src="https://files.readme.io/c6cab0ddae51b561bf3bac606eccb99e0bdafe25b9a4bee957d6ec09ee48a973-13879852813073.png" width="22px" />をクリックします。
   2. <strong>［Create dataset］</strong>を選択します。

      <Image align="center" alt="BQ_create_dataset.png" src="https://files.readme.io/4f6b9e613b3fd83e0b461fdfae5d986f6eac003be5c3dfae78c42eae7b2c92bb-13879858009105.png" width="457px" />
   3. 表示された**右側**のパネルで、データセット名を入力し、必要に応じて他のオプションを設定します。
      * 英字、数字、アンダースコア（\_）のみを使い、任意の名前を指定できます。
        * **推奨：** 入力用のデータ接続で使用することが分かる名前にします。
      * テーブルの有効期限が切れるとDCRがソースを読み込めなくなるため、<strong>［Enable table expiration］</strong>は**使用しない**ことを強くおすすめします。
   4. <Image alt="BQ_create_dataset_button.png" src="https://files.readme.io/242c16aaa7e7f1f96b3392452260fa1c1987a8ebfd276c36630a028baa245b16-13879858133137.png" width="88px" />ボタンをクリックします。
4. データセットに対する権限をDCRに付与します。
   1. **左側**のパネルで、作成したデータセットの右側にある<strong>［View actions］</strong>ボタン<Image alt="BQ_view_actions_button.png" src="https://files.readme.io/c6cab0ddae51b561bf3bac606eccb99e0bdafe25b9a4bee957d6ec09ee48a973-13879852813073.png" width="22px" />をクリックします。
   2. <strong>［Share］</strong>を選択します。
   3. 表示された**右側**のパネルで、![BQ_add_principal_button.png](https://files.readme.io/77179cb4b9c81faa7cdc13397920699186df15fd1722247ccd8cbecb0cc43bce-13879857984017.png)ボタンをクリックします。
   4. <strong>［Add principals］</strong>セクションの<strong>［New principals］</strong>欄に、以下のアカウントを入力します。  
      `appsflyer-dcr@dcr-report.iam.gserviceaccount.com`
   5. <strong>［Assign roles］</strong>セクションで、<strong>［BigQuery > BigQuery Data Viewer］</strong>を選択します。

      <Image align="center" alt="BQ_data_viewer.png" src="https://files.readme.io/beec60ee830957ff265f8046875d1b8fa006a2c0cb60427ac969d7d45efa8b5b-14964740088721.png" width="311px" />
   6. <strong>［Save］</strong>をクリックします。
   7. <strong>［CLOSE］</strong>をクリックし、右側のパネルを閉じます。

</Accordion>

<div id="snowflake-inbound" />

<Accordion title="Snowflake">

**注意：** 以下の操作は、Snowflakeの**Accountadmin**が行う必要があります。

**DCRで使用するプライベート共有を作成する手順：**

1. DCRに共有するデータがある<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">Snowflakeアカウントにログイン</Anchor>します。
2. ロールを**Accountadminに切り替えます。**
3. 左側のパネルで<strong>［Private Sharing］</strong>を選択します。
4. 表示されたページで、<strong>［Shared By Your Account］</strong>タブを選択します。

   <Image align="center" alt="snowflake_private_sharing.png" src="https://files.readme.io/e99ddd6acf3a3714ea1818fc1d28489b0ea458abac3519d6e4fe67ab643de5bb-13879858362257.png" width="609px" />
5. <strong>［Share］</strong>ボタンをクリックします。 表示された一覧で<strong>［Create a Direct Share］</strong>を選択します。

   <Image align="center" alt="snowflake_create_direct_share.png" src="https://files.readme.io/0a33cddd326d03a13da19a1e1b4d75a7f6a9c5479dad2fdcad52f111bc5b4e14-13879858320913.png" width="219px" />
6. DCRに共有するテーブルやビューを選択し、<strong>［Done］</strong>をクリックします。
7. 必要に応じて<strong>［Secure Share Identifier］</strong>を変更し、説明を追加します（任意）。
8. <strong>［Add accounts in your region by name］</strong>欄に、Snowflakeアカウントのリージョンに応じて、以下のAppsFlyer Snowflakeアカウントを入力します。

| リージョン | AppsFlyerのアカウント |
| --- | --- |
| 欧州西部（eu-west-1） | QL63117 |
| 米国東部 ｜ バージニア北部（us-east-1） | MWB70410 |
| 米国東部 ｜ オハイオ（us-east-2） | BM15378 |

9. <strong>［Create Share］</strong>ボタンをクリックします。

</Accordion>

<div id="code-snippet" />

<div id="cloud-storage-buckets--amazon-s3-and-gcs" />

### クラウドストレージのバケット ｜ Amazon S3とGCS

DCRへのデータアップロードには、Amazon S3、GCS、または両方で、1つ以上のバケットを使用できます。ただし、多くの場合、単一のクラウドサービスに1つのバケットを用意する構成が最も管理しやすくなります。

* [こちらの手順](/docs/data-clean-room-setting-up-cloud-services#同じクラウドストレージのバケットを入力用出力用の両方に設定する方法)に従うと、同じバケットを入力用と出力用の両方に設定できます。

<span id="both-cloud-services"></span>以下の要件は、両方のクラウドサービスのバケットに適用されます。

* **用途：** バケットはAppsFlyer Data Clean Room専用にする必要があります。他のサービスからこのバケットにデータを書き込むことはできません。
* **権限：** AppsFlyerのDCRサービスに、バケットへのアクセス権限を付与する必要があります。権限の付与方法は、以下のクラウドサービス別のタブをご覧ください。
* **名前：** バケット名は、`af-dcr-`または`af-datalocker-`で始める必要があります。
  * 例：`af-dcr-example-bucket`
* **<span id="dcr-naming-requirements"></span>DCRの命名要件：** バケット、フォルダー、ファイルなど、DCRのすべてのデータ要素に以下の要件が適用されます。
  * 最大長：200文字
  * 使用できる文字：
    * 英字`(A-Z, a-z)`
    * 数字`(0-9)`。*名前の先頭には使用できません。*
    * ハイフン`(-)`。*名前の先頭には使用できません。*
    * 使用できない文字：
      * スペース
      * 上記以外の記号や特殊文字すべて
    * 特定の用途でのみ使用できる文字：
      * * 等号`(=)`。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#nested-subfolders-for-each-date-and-version">日付・バージョンフォルダーの名前</Anchor>に必要な箇所でのみ使用できます。
        * アンダースコア`(_)`。*<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#file-format">分割GZIPファイル</Anchor>の各部分を識別する場合、または*<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#_success-files">\_SUCCESSファイル</Anchor>の名前にのみ使用できます。
        * ドット`(.)`。*ファイルの拡張子*`(.csv, .gzip)`の直前にのみ使用できます。

<div id="amazon-s3-inbound" />

<Accordion title="Amazon S3">

**注意：** 以下の操作は、AWSの管理者が行う必要があります。

**バケットを作成し、AppsFlyerに権限を付与する手順：**

1. AWSコンソールにログインします。
2. S3サービスに移動します。
3. バケットを作成します。
   1. <strong>［Create bucket］</strong>をクリックします。
   2. <strong>［Bucket name］</strong>に、`af-dcr-`または`af-datalocker-`に任意の文字列を続けた名前を入力します。上記の[DCRの命名要件](/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements)に従ってください。
   3. <strong>［Create bucket］</strong>をクリックします。
4. <span id="step-4"></span>AppsFlyerにバケットへの権限を付与します。
   1. 作成したバケットを選択します。
   2. <strong>［Permissions］</strong>タブに移動します。
   3. <strong>［Bucket policy］</strong>セクションで［Edit］  
      をクリックします。［Edit bucket policy］ウィンドウが開きます。
   4. 以下のコードスニペットを貼り付けます。

      ```json
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "AF-DCR-DL",
            "Effect": "Allow",
            "Principal": {
              "AWS": [         "arn:aws:iam::195229424603:user/product=dcr-reporter__envtype=prod__ns=default",   "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
              ]
            },
            "Action": [
              "s3:GetObject",
              "s3:ListBucket",
              "s3:DeleteObject",
              "s3:PutObject"
            ],
            "Resource": [
              "arn:aws:s3:::af-dcr-mybucket",
              "arn:aws:s3:::af-dcr-mybucket/*"
            ]
          }
        ]
      }
      ```
5. スニペット内の*`af-dcr-mybucket`*（2か所）を、作成したバケットの名前に置き換えます。  
   <strong>注意：</strong><em>バケット名を置き換える際、2か所目の名前に続く</em>`/*`<em>を上書きしないよう注意してください。</em>
6. <strong>［Save changes］</strong>をクリックします。

</Accordion>

<div id="gcs-inbound" />

<Accordion title="GCS">

**注意：** 以下の操作は、Google Cloudの管理者が行う必要があります。

**バケットを作成し、AppsFlyerに権限を付与する手順：**

1. GCSコンソールにログインします。
2. Cloud Storage Browserのページに移動します。
3. バケットを作成します。
   1. <strong>［Create bucket］</strong>をクリックします。
   2. <strong>［Create a bucket］</strong>ページで、バケットの情報を入力します。バケット名には、`af-dcr-`または`af-datalocker-`に任意の文字列を続けた名前を指定します。上記の[DCRの命名要件](/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements)に従ってください。
   3. <strong>［Continue］</strong>をクリックします。
   4. <strong>［Create］</strong>をクリックします。
4. AppsFlyerにバケットへの権限を付与します。
   1. 作成したバケットを選択します。
   2. <strong>［Permissions］</strong>タブに移動します。
   3. <strong>［Permissions］</strong>セクションで<strong>［+ Add］</strong>をクリックします。  
      <strong>［Add members］</strong>ウィンドウが開きます。
   4. <strong>［New members］</strong>欄に、以下のアカウントを入力します。  
      `appsflyer-dcr@dcr-report.iam.gserviceaccount.com`
   5. <strong>［Role］</strong>一覧から、**［Cloud storage］** > <strong>［Storage Admin］</strong>を選択します。  

      <Image align="center" alt="dcr_gcs_permissions.png" src="https://files.readme.io/18c05537d96220c6a5b17f3f8344a5774193da68a30195bf3f4c1f660749f9b2-4726630155153.png" />
   6. <strong>［Save］</strong>をクリックします。

</Accordion>

<div id="setting-up-cloud-services-for-outbound-connections" />

## 出力用のデータ接続に使うクラウドサービスの設定

DCRは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">AppsFlyer Data Locker</Anchor>を使って、選択したクラウドサービスにレポートを配信します。

* **注意：** DCRレポートを受信するために、Data Lockerのプレミアム契約は必要ありません。 Data Lockerで他のAppsFlyerレポートも受信したい場合は、担当のCSMに連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールでお問い合わせください。

入力用と同じサービスを使用するかどうかにかかわらず、DCRレポートはクラウドサービス上の1つ以上の場所に配信できます。以下の各タブの手順に従って、出力用のデータ接続に使えるよう準備します。

<div id="data-warehouses--bigquery-and-snowflake-1" />

### データウェアハウス ｜ BigQueryとSnowflake

<div id="bigquery-outbound" />

<Accordion title="BigQuery">

**注意：** 以下の操作は、Google Cloudの管理者が行う必要があります。

**データセットを作成し、Data Lockerに権限を付与する手順：**

1. Google Cloudコンソールにログインします。
2. BigQueryのページに移動します。
3. 新規または既存のGoogle Cloudプロジェクトに、Data Locker専用のデータセットを作成します。
   1. **左側**のパネルで、プロジェクトIDの右側にある<strong>［View actions］</strong>ボタン<Image alt="BQ_view_actions_button.png" src="https://files.readme.io/c6cab0ddae51b561bf3bac606eccb99e0bdafe25b9a4bee957d6ec09ee48a973-13879852813073.png" width="22px" />をクリックします。
   2. <strong>［Create dataset］</strong>を選択します。

      <Image align="center" alt="BQ_create_dataset.png" src="https://files.readme.io/4f6b9e613b3fd83e0b461fdfae5d986f6eac003be5c3dfae78c42eae7b2c92bb-13879858009105.png" width="457px" />
   3. 表示された**右側**のパネルで、データセット名を入力し、必要に応じて他のオプションを設定します。
      * 英字、数字、アンダースコア（\_）のみを使い、任意の名前を指定できます。
        * **推奨：** 出力用のデータ接続で使用することが分かる名前にします。
      * テーブルの有効期限が切れるとData Lockerがデータセットにレポートを書き込めなくなるため、<strong>［Enable table expiration］</strong>は**使用しない**ことを強くおすすめします。
   4. <Image alt="BQ_create_dataset_button.png" src="https://files.readme.io/242c16aaa7e7f1f96b3392452260fa1c1987a8ebfd276c36630a028baa245b16-13879858133137.png" width="88px" />ボタンをクリックします。
4. データセットに対する権限をData Lockerに付与します。
   1. **左側**のパネルで、作成したデータセットの右側にある<strong>［View actions］</strong>ボタン<Image alt="BQ_view_actions_button.png" src="https://files.readme.io/c6cab0ddae51b561bf3bac606eccb99e0bdafe25b9a4bee957d6ec09ee48a973-13879852813073.png" width="22px" />をクリックします。
   2. <strong>［Share］</strong>を選択します。
   3. 表示された**右側**のパネルで、![BQ_add_principal_button.png](https://files.readme.io/77179cb4b9c81faa7cdc13397920699186df15fd1722247ccd8cbecb0cc43bce-13879857984017.png)ボタンをクリックします。
   4. <strong>［Add principals］</strong>セクションの<strong>［New principals］</strong>欄に、以下のアカウントを入力します。  
      `datalocker-bq-admin-prod@datalocker-bq-prod.iam.gserviceaccount.com`
   5. <strong>［Assign roles］</strong>セクションで、<strong>［BigQuery > BigQuery Data Editor］</strong>を選択します。

      <Image align="center" alt="BQ_data_editor.png" src="https://files.readme.io/cc26288d02f10805c971167d42d77efc9c7702f7fe231724b66eddd9b1b0e252-13879852726929.png" width="323px" />
   6. <strong>［Save］</strong>をクリックします。
   7. <strong>［CLOSE］</strong>をクリックし、右側のパネルを閉じます。

</Accordion>

<div id="snowflake-outbound" />

<Accordion title="Snowflake">

Snowflakeの出力用の準備は、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#snowflake-outbound">出力用のデータ接続の作成手順</Anchor>と併せて行います。

</Accordion>

<div id="cloud-storage-buckets--amazon-s3-and-gcs-1" />

### クラウドストレージのバケット ｜ Amazon S3とGCS

クラウドストレージのバケットを出力用に準備する手順は、[入力用のデータ接続](/docs/data-clean-room-setting-up-cloud-services#入力用のデータ接続に使うクラウドサービスの設定)の準備とほぼ同じです。両方のクラウドサービスに共通する要件も同様です。

以下の各タブは、バケットを**出力用にのみ使用する**場合の手順です。

* 同じバケットを入力用と出力用の両方に使う場合は、[この構成用の手順](/docs/data-clean-room-setting-up-cloud-services#同じクラウドストレージのバケットを入力用出力用の両方に設定する方法)に従ってください。

<div id="amazon-s3-outbound" />

<Accordion title="Amazon S3">

[入力用のAmazon S3バケットの作成手順](/docs/data-clean-room-setting-up-cloud-services#amazon-s3-inbound)を、そのまま実施します。

</Accordion>

<div id="gcs-outbound" />

<Accordion title="GCS">

[入力用のGCSバケットの作成手順](/docs/data-clean-room-setting-up-cloud-services#gcs-inbound)に従います。その手順4では、<strong>［New members］</strong>欄に以下のアカウントを入力します。  
`af-data-delivery@af-raw-data.iam.gserviceaccount.com`

</Accordion>

<div id="setting-up-the-same-cloud-storage-bucket-for-both-inbound-and-outbound-connections" />

## 同じクラウドストレージのバケットを入力用・出力用の両方に設定する方法

前述のとおり、Amazon S3やGCSの同じバケットを入力用と出力用の両方に使う構成は一般的です。

設定手順は、[入力用のデータ接続の手順](/docs/data-clean-room-setting-up-cloud-services#入力用のデータ接続に使うクラウドサービスの設定)と一部のみ異なります。 ただし、以下のどちらに該当するかによって、手順が異なります。

* DCRの入力用・出力用のデータ接続に使う新しいバケットを作成する場合<strong><em>、または</em></strong>
* Data Locker専用だったバケットを、DCRの入力用・出力用の両方に使うよう変更する場合

それぞれの手順を、以下の各タブで説明します。

<div id="amazon-s3-inbound-outbound" />

<Accordion title="Amazon S3">

<div id="creating-a-new-bucket-for-inboundoutbound-connections" />

#### 入力用・出力用の新しいバケットの作成

[入力用のAmazon S3バケットの作成手順](/docs/data-clean-room-setting-up-cloud-services#amazon-s3-inbound)を、そのまま実施します。

<div id="modifying-an-existing-bucket-previously-used-only-for-data-locker" />

#### Data Locker専用だった既存バケットの変更

Data Locker専用だった既存バケットを変更するには、DCRとData Lockerの両方からアクセスできるよう、バケットの権限を変更する必要があります。

**バケットの権限を変更する手順：**

1. AWSコンソールにログインします。
2. S3サービスに移動します。
3. Data Locker専用だったバケットを選択します。
4. <strong>［Permissions］</strong>タブに移動します。
5. <strong>［Bucket policy］</strong>セクションで［Edit］  
   をクリックします。［Edit bucket policy］ウィンドウが開きます。
6. ウィンドウの**内容を以下のコードスニペットで置き換えます**。

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AF-DCR-DL",
         "Effect": "Allow",
         "Principal": {
           "AWS": [         "arn:aws:iam::195229424603:user/product=dcr-reporter__envtype=prod__ns=default",   "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
           ]
         },
         "Action": [
           "s3:GetObject",
           "s3:ListBucket",
           "s3:DeleteObject",
           "s3:PutObject"
         ],
         "Resource": [
           "arn:aws:s3:::af-dcr-mybucket",
           "arn:aws:s3:::af-dcr-mybucket/*"
         ]
       }
     ]
   }
   ```

   * スニペット内の*`af-dcr-mybucket`*（2か所）を、作成したバケットの名前に置き換えます。
   * <strong>注意：</strong><em>バケット名を置き換える際、2か所目の名前に続く</em>`/*`<em>を上書きしないよう注意してください。</em>
7. <strong>［Save changes］</strong>をクリックします。

</Accordion>

<div id="gcs-inbound-outbound" />

<Accordion title="GCS">

<div id="creating-a-new-bucket-for-inboundoutbound-connections-1" />

#### 入力用・出力用の新しいバケットの作成

[入力用のGCSバケットの作成手順](/docs/data-clean-room-setting-up-cloud-services#gcs-inbound)に従います。手順4を変更し、<strong>［New members］</strong>欄に以下の**2つのアカウント**を入力します。  
`appsflyer-dcr@dcr-report.iam.gserviceaccount.com`  
`af-data-delivery@af-raw-data.iam.gserviceaccount.com`

<div id="modifying-an-existing-bucket-previously-used-only-for-data-locker-1" />

#### Data Locker専用だった既存バケットの変更

Data Locker専用だった既存バケットを変更するには、DCRとData Lockerの両方からアクセスできるよう、バケットの権限を変更する必要があります。

**バケットの権限を変更する手順：**

1. GCSコンソールにログインします。
2. Cloud Storage Browserのページに移動します。
3. Data Locker専用だったバケットを選択します。
4. <strong>［Permissions］</strong>タブに移動します。
5. ［Permissions］セクションで、<strong>［+ Add］</strong>をクリックします。  
   <strong>［Add members］</strong>ウィンドウが開きます。
6. <strong>［New members］</strong>欄に、以下のアカウントを入力します。  
   `appsflyer-dcr@dcr-report.iam.gserviceaccount.com`
7. <strong>［Role］</strong>一覧から、**［Cloud storage］** > <strong>［Storage Admin］</strong>を選択します。  

   <Image align="center" alt="dcr_gcs_permissions.png" src="https://files.readme.io/18c05537d96220c6a5b17f3f8344a5774193da68a30195bf3f4c1f660749f9b2-4726630155153.png" />
8. <strong>［Save］</strong>をクリックします。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01J6Y2P4CKMZ3R8WZ4X76DZ6ZY=%E6%A6%82%E8%A6%81 h_01J6Y2P4CMJ4CXJZ3EDDXQG4Y3=%E6%B3%A8%E6%84%8F supported-cloud-services=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9 h_01J6Y2P4CMNMTSPWDK9GGSDYMJ=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9 h_01J6Y2P4CM8VDWCD5XH91DJPYX=%E9%87%8D%E8%A6%81 setting-up-cloud-services-inbound=%E5%85%A5%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AB%E4%BD%BF%E3%81%86%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A h_01J6Y2P4CM61DEXMWB626X25TT=%E5%85%A5%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AB%E4%BD%BF%E3%81%86%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A data-warehouses-inbound=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9--bigquery%E3%81%A8snowflake h_01J6Y2P4CMDX64XXGNS7ZP3GKZ=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9--bigquery%E3%81%A8snowflake h_01J6Y2P4CMY5DHFEFGHQQPAPK9=bigquery-inbound h_01J6Y2P4CMMZFYDZWK82F5J65W=snowflake-inbound cloud-storage-buckets-inbound=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88--amazon-s3%E3%81%A8gcs h_01J6Y2P4CMCJDT2W6C52MF71TB=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88--amazon-s3%E3%81%A8gcs h_01J6Y2P4CMS2JF9Z7F13XW485F=amazon-s3-inbound code-snippet=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88--amazon-s3%E3%81%A8gcs h_01J6Y2P4CM9Y9114CH1ESY0QPJ=gcs-inbound setting-up-cloud-services-outbound=%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AB%E4%BD%BF%E3%81%86%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A h_01J6Y2P4CMEEG6PNM2PMEYGQ3A=%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AB%E4%BD%BF%E3%81%86%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A data-warehouses-outbound=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9--bigquery%E3%81%A8snowflake-1 h_01J6Y2P4CMNWQ0D3EZXJZZM1EY=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9--bigquery%E3%81%A8snowflake-1 h_01J6Y2P4CM8MVS3SZAYE2YDV2T=bigquery-outbound h_01J6Y2P4CN97P8GCV314TQ91EE=snowflake-outbound cloud-storage-buckets-outbound=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88--amazon-s3%E3%81%A8gcs-1 h_01J6Y2P4CNZ61PG9BTCVRFZ20K=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88--amazon-s3%E3%81%A8gcs-1 h_01J6Y2P4CN4ZRAMQ2E3R4Q4KHS=amazon-s3-outbound h_01J6Y2P4CN39GT0QT6THFAA3ZY=gcs-outbound setting-up-cloud-services-inbound-outbound=%E5%90%8C%E3%81%98%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%82%92%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E4%B8%A1%E6%96%B9%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95 h_01J6Y2P4CN2ARMJKRSAFZNN59G=%E5%90%8C%E3%81%98%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%82%92%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E4%B8%A1%E6%96%B9%E3%81%AB%E8%A8%AD%E5%AE%9A%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95 h_01J6Y2P4CNKC9P1FKECHZJ6AXP=amazon-s3-inbound-outbound creating-a-new-bucket-for-inboundoutbound-connections=%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01J6Y2P4CN216K0VZSWRP699TF=%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 modifying-an-existing-bucket-previously-used-only-for-data-locker=data-locker%E5%B0%82%E7%94%A8%E3%81%A0%E3%81%A3%E3%81%9F%E6%97%A2%E5%AD%98%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%A4%89%E6%9B%B4 h_01J6Y2P4CNDW888XTMKAMZAFCS=data-locker%E5%B0%82%E7%94%A8%E3%81%A0%E3%81%A3%E3%81%9F%E6%97%A2%E5%AD%98%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%A4%89%E6%9B%B4 h_01J6Y2P4CN0MEEKG0D2SKMDZVY=gcs-inbound-outbound creating-a-new-bucket-for-inboundoutbound-connections::e1cda9c8=%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90-1 h_01J6Y2P4CN336CRH1CWRJVCHHY=%E5%85%A5%E5%8A%9B%E7%94%A8%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90-1 modifying-an-existing-bucket-previously-used-only-for-data-locker::ba0d4803=data-locker%E5%B0%82%E7%94%A8%E3%81%A0%E3%81%A3%E3%81%9F%E6%97%A2%E5%AD%98%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%A4%89%E6%9B%B4-1 h_01J6Y2P4CNYCTVGN6CH0748S24=data-locker%E5%B0%82%E7%94%A8%E3%81%A0%E3%81%A3%E3%81%9F%E6%97%A2%E5%AD%98%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%AE%E5%A4%89%E6%9B%B4-1" />
