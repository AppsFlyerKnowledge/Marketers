---
title: Data Collaboration Platform（DCP） ｜ クラウドサービスの設定
metadata:
  keywords:
    - Marketers
    - Audience Activation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Audience Activation
  created_at: '2024-04-28T14:01:34Z'
  edited_at: '2026-11-18T15:03:31Z'
  id: 24604528827921
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/24604528827921
---
> **概要：** クラウドサービスを設定し、ソースデータをDCPに接続できるようにするとともに、オーディエンスをクラウドストレージのバケットに出力できるようにします。

<div id="about-cloud-service-setup" />

## クラウドサービスの設定について

DCPでは、以下の2種類の接続を使用して、クラウドサービスとプラットフォームの間でデータをやり取りします。

* **ソース接続：** ファーストパーティデータをDCPに接続し、コラボレーションやオーディエンス作成に使用できます。
* **クラウドストレージ接続：** オーディエンスが更新されるたびに、クラウドストレージのバケットへ出力できます。

接続の設定は、2つのステップで行います。

* **ステップ1：** クラウドサービス側の画面で、DCPで利用するための準備を行います。
* **ステップ2：** AppsFlyerのプラットフォームで、クラウドサービスをDCPに接続します。 <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections">Data Collaboration Platform（DCP） ｜ 接続の追加</Anchor>をご覧ください。

接続タイプごとに対応するサービスは、以下のとおりです。

| クラウドサービス | ソース（受信） | クラウドストレージ（送信） |
| --- | --- | --- |
| Amazon S3 | ✓ | ✓ |
| Google Cloud Storage (GCS) | ✓ | ✓ |
| BigQuery | ✓ | - |
| Snowflake | ✓ | - |
| Salesforce Cloud/CRM | ✓ | - |

Amazon S3とGCSでは、ソース接続とクラウドストレージ接続に同じバケット設定と権限を使用するため、方向ごとに個別の設定は必要ありません。ソース接続を作成すると、対応するクラウドストレージ接続も自動作成されます。逆の場合も同様です。実際には両方のタブで1つの接続を共有しているため、一方を削除するともう一方も削除されます。

<div id="set-up-your-cloud-services" />

## クラウドサービスの設定

以下から利用するクラウドサービスを選び、設定手順を確認してください。

<div id="amazon-s3" />

<Accordion title="Amazon S3">

以下の手順で、DCPで利用するAmazon S3バケットを準備します。

<div id="note" />

> 📘 **注意**
>
> 以下の操作は、AWS管理者が行う必要があります。

**バケットを作成するには：**

1. AWSコンソールにログインします。
2. S3サービスを開きます。
3. バケットを作成します。
   1. 「**バケットを作成**」をクリックします。
   2. 「**バケット名**」を、`af-dcr-`で始まる名前に設定します。

       その後ろに、[DCRの命名要件](#dcr-naming-requirements)に従って任意の文字列を追加します。
   3. 「**バケットを作成**」をクリックします。

**AppsFlyerにバケットの権限を付与するには：**

1. 作成したバケットを選択します。
2. 「**アクセス許可**」タブを開きます。
3. 「**バケットポリシー**」セクションで、「**編集**」をクリックします。「**バケットポリシーを編集**」画面が開きます。
4. 以下のコードスニペットを画面内に貼り付けます。

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "AF-DCR-DL",
         "Effect": "Allow",
         "Principal": {
           "AWS": [
             "arn:aws:iam::195229424603:user/product=dcr-reporter__envtype=prod__ns=default",
             "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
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
5. スニペット内の`af-dcr-mybucket`（2か所）を、作成したバケットの名前に置き換えます。
6. 「**変更を保存**」をクリックします。

<div id="important" />

> 🚧 **重要！**
>
> スニペット内のバケット名を置き換える際は、2か所目のバケット名に続く`/*`を上書きしないでください。

</Accordion>

<div id="google-cloud-storage-gcs" />

<Accordion title="Google Cloud Storage (GCS)">

以下の手順で、DCPで利用するGCSバケットを準備します。

<div id="note-2" />

<div id="note-1" />

> 📘 **注意**
>
> 以下の操作は、Google Cloud管理者が行う必要があります。

**バケットを作成するには：**

1. GCSコンソールにログインします。
2. Cloud Storageのブラウザページを開きます。
3. バケットを作成します。
   1. 「**バケットを作成**」をクリックします。
   2. **バケットの作成**ページで、バケット情報を入力します。バケット名は`af-dcr-`で始め、

       その後ろに、[DCRの命名要件](#dcr-naming-requirements)に従って任意の文字列を追加します。
   3. 「**続行**」をクリックします。
   4. 「**作成**」をクリックします。

**AppsFlyerにバケットの権限を付与するには：**

1. 作成したバケットを選択します。
2. 「**権限**」タブを開きます。
3. 「**権限**」セクションで、「**+ 追加**」をクリックします。「**メンバーを追加**」画面が開きます。
4. 「**新しいメンバー**」欄に、以下のアカウントを入力します。
   * `appsflyer-dcr@dcr-report.iam.gserviceaccount.com`
   * `af-data-delivery@af-raw-data.iam.gserviceaccount.com`
5. 「**ロール**」リストから、**Cloud Storage** > 「**ストレージ管理者**」を選択します。
6. 「**保存**」をクリックします。

</Accordion>

<div id="bigquery" />

<Accordion title="BigQuery">

BigQueryはソース接続のみに対応しています。以下の手順でデータセットを作成し、AppsFlyerに権限を付与します。

> 📘 **注意**
>
> 以下の操作は、Google Cloud管理者が行う必要があります。

**データセットを作成するには：**

1. Google Cloudコンソールにログインします。
2. BigQueryのページを開きます。
3. 新規または既存のGoogle Cloudプロジェクトで、DCP専用のデータセットを作成します。
   1. 左側のパネルで、プロジェクトIDの右側にある3点メニューアイコン（**操作を表示**）をクリックします。
   2. 「**データセットを作成**」を選択します。
   3. 開いた右側のパネルで、データセット名を入力し、必要に応じて他のオプションを選択します。
      * 名前は任意ですが、使用できる文字は英字、数字、アンダースコアのみです。
        * **推奨：** ソース接続用のデータセットであることがわかる名前を使用してください。
      * **テーブルの有効期限を有効にする**オプションは使用しないでください。テーブルの期限が切れると、DCPでデータを読み込めなくなります。
   4. 「**データセットを作成**」をクリックします。

**AppsFlyerにデータセットの権限を付与するには：**

1. 左側のパネルで、作成したデータセットの右側にある3点メニューアイコン（**操作を表示**）をクリックします。
2. 「**共有**」を選択します。
3. 開いた右側のパネルで、「**プリンシパルを追加**」をクリックします。
4. 「**プリンシパルの追加**」セクションの「**新しいプリンシパル**」フィールドに、以下のアカウントを入力します。
   * `appsflyer-dcr@dcr-report.iam.gserviceaccount.com`
5. 「**ロールを割り当てる**」セクションで、**BigQuery** > 「**BigQueryデータ閲覧者**」を選択します。
6. 「**保存**」をクリックします。
7. 「**閉じる**」をクリックして、右側のパネルを閉じます。

</Accordion>

<div id="snowflake" />

<Accordion title="Snowflake">

Snowflakeはソース接続のみに対応しています。以下の手順で、DCPで使用するプライベート共有を作成します。

<div id="note-3" />

> 📘 **注意**
>
> 以下の操作は、Snowflakeの**Accountadmin**が行う必要があります。

**プライベート共有を作成するには：**

1. DCPと共有するデータが含まれる<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">Snowflakeアカウントにログイン</Anchor>します。
2. ロールを「**Account admin**」に切り替えます。
3. 左側のパネルで、「**Private Sharing**」を選択します。
4. 開いたページで、「**Shared By Your Account**」タブを選択します。
5. 「**Share**」をクリックします。表示されたリストから、「**Create a Direct Share**」を選択します。
6. DCPと共有するテーブルやビューを選択し、「**Done**」をクリックします。
7. 必要に応じて、「**Secure Share Identifier**」を変更し、説明を追加します。
8. 「**Add accounts in your region by name**」フィールドに、利用するリージョンのAppsFlyerのSnowflakeアカウントを入力します。

| リージョン | AppsFlyerアカウント |
| --- | --- |
| 欧州西部（eu-west-1） | QL63117 |
| 米国東部 - バージニア北部（us-east-1） | MWB70410 |
| 米国東部 - オハイオ（us-east-2） | BM15378 |

9. 「**Create Share**」をクリックします。

</Accordion>

<div id="salesforce-cloudcrm" />

<Accordion title="Salesforce Cloud/CRM">

Salesforce Cloud/CRMはソース接続のみに対応しています。設定手順は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-integration-with-salesforce-data-cloud">DCP ｜ Salesforce Data Cloudとの連携</Anchor>をご覧ください。

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| 対応するクラウドサービス | Amazon S3とGCSは、ソース接続とクラウドストレージ接続の両方に対応しています。 BigQuery、Snowflake、Salesforce Cloud/CRMは、ソース接続のみに対応しています。 |
| バケットの用途 | S3とGCSのバケットは、DCP専用である必要があります。他のサービスからバケットにデータを書き込むことはできません。 |
| <span id="dcr-naming-requirements"></span>DCRの命名要件 | バケット、フォルダ、ファイルなど、DCRのすべてのデータ要素には、以下の命名要件が適用されます。<ul><li>**最大文字数：** 200文字</li><li>**使用できる文字：** 英字（A-Z、a-z）、数字（0-9）、ハイフン（-）</li><li>**使用できない文字：** スペース、および上記以外のすべての記号・特殊文字</li><li>名前の先頭に数字やハイフンは使用できません。</li><li>**以下の文字は、指定の用途でのみ使用できます。**<ul><li>等号（=）：<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#nested-subfolders-for-each-date-and-version">日付・バージョンのフォルダ名</Anchor>のみ</li><li>アンダースコア（{"_"}）：<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#file-format">複数パートに分かれたGZIPファイルの名前</Anchor>、または<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#_success-files">{"_SUCCESS"}ファイル</Anchor>のみ</li><li>ピリオド（.）：ファイル拡張子（.csv、.gzip）の直前のみ</li></ul></li></ul> |
| バケットの命名 | バケット名は`af-dcr-`で始め、その後ろに任意の文字列を追加する必要があります。例：`af-dcr-example-bucket`。 |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections">DCP ｜ 接続の追加</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">DCP ｜ オーディエンスの作成と広告配信への活用</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">DCP ｜ ソースの作成と管理</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-guide">Data Collaboration Platform（DCP）ガイド</Anchor>

<div data-zendesk-anchors="about-cloud-service-setup=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KY1VRHDTX2W1YC4QX1N093GF=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 set-up-your-cloud-services=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KY1VRHDT63WWBPNNN3QC9N49=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KY1VRHDT2GRP2MMYTKFNRN3P=amazon-s3 h_01KY1VRHDTYMG39CRENZC971RS=%E6%B3%A8%E6%84%8F h_01KY1VRHDVV1ZHTVV5SXGXRZ59=%E9%87%8D%E8%A6%81 h_01KY1VRHDVS3S0F22T0EQ5MCKY=google-cloud-storage-gcs h_01KY1VRHDVX4KYCT627NN92TCT=%E6%B3%A8%E6%84%8F-1 h_01KY1VRHDVR3CZAZK0PGXDBWRC=bigquery h_01KY1VRHDV8Q3TRG7TBM5TRDYM=%E6%B3%A8%E6%84%8F-2 h_01KY1VRHDVSE9WJSDFXYV7W2R3=snowflake h_01KY1VRHDVDDK9B8Y7DKA5GA75=%E6%B3%A8%E6%84%8F-3 h_01KY1VRHDV9PJQMAGBY52G9RS8=salesforce-cloudcrm traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KY1VRHDVT3PYP5QVKNKQ803G=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KY1VRHDVEWNCDKZYCGWD1SRM=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
