---
title: Data Locker ｜ クラウドサービスの設定
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2021-02-10T17:35:25Z'
  edited_at: '2026-11-10T19:05:06Z'
  id: 360017603577
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/360017603577
---
> **概要**：Data Lockerからデータを受信できるように、GCS、AWS、BigQuery、Snowflakeのクラウドサービスを設定します。

Data Lockerでは、自社所有のバケットやデータウェアハウスなど、選択したストレージにデータをストリーミング配信できます。以下のいずれかの手順で、クラウドサービスを設定してください。

<div id="bucket-cloud-storage" />

## バケット型のクラウドストレージ

<div id="gcs-storage" />

<Accordion title="GCSストレージ">

始める前に、以下を確認してください。

* このセクションの手順は、自社のGoogle Cloud管理者が実施する必要があります。
* Data Lockerから書き込まれたファイルは、書き込みから25時間以上経過した後に削除できます。それより前に削除しないでください。

**GCS管理者向けの情報**

Data Lockerは、ストレージにデータをストリーミング配信するAppsFlyerのソリューションです。

**要件**

* Data Locker専用のGCSバケットを作成します。専用とは、他のサービスがそのバケットにデータを書き込まないことを意味します。
* 推奨バケット名：`af-datalocker`。
* 以下の手順で、Data Lockerに権限を付与します。

**Data Lockerへの権限付与：**

以下の手順では、`data-locker-example`を、Data Locker用に作成したバケット名に置き換えてください。

1. GCSコンソールにログインします。
2. **Storage** > **Storage browser**に移動します。

   <Image align="center" alt="mceclip0.png" src="https://files.readme.io/933df60c2073a7eba97429f3cf95967ae04513a50a14e8c22ec9ee0a94f480d7-360016875898.png" />
3. 作成済みのバケット（`data-locker-example`など）を選択します。
4. **Permissions**タブに移動します。
5. **+Add**をクリックします。  
   Add membersウィンドウが開きます。
6. 以下のように入力します。
   1. **New members**に、以下のスニペットを貼り付けます。

      ```http
      af-data-delivery@af-raw-data.iam.gserviceaccount.com
      ```
   2. **Select a role**：**Cloud storage** > **Storage Object Admin**。

      <Image align="center" alt="mceclip0.png" src="https://files.readme.io/925501e1f16f4276d4a7aa0be8a78c94057fbdf07d48929e55bafe489f01cd42-360017059798.png" />
7. **保存**をクリックします。

</Accordion>

<div id="aws-storage" />

<Accordion title="AWSストレージ">

始める前に、以下を確認してください。

* このセクションの手順は、自社のAWS管理者が実施する必要があります。
* Data Lockerから書き込まれたファイルは、書き込みから25時間以上経過した後に削除できます。それより前に削除しないでください。

**AWS管理者向けの情報**

Data Lockerは、ストレージにデータをストリーミング配信するAppsFlyerのソリューションです。

**要件**

* af-datalocker-mybucketという名前でAWSバケットを作成します。 af-datalocker-プレフィックスは必須です。末尾には任意のテキストを指定できます。
* af-datalocker-yyyy-mm-dd-hh-mm-free-textという形式を推奨します。 yyyy-mm-dd-hh-mmは現在の日時です。以下の図のように、任意のテキストを追加します。

**AWSコンソールの画面**

<Image align="center" alt="MyBucket.jpg" src="https://files.readme.io/b8a16d185279200026388e146cfb3eb03ae3c7737ac26da3aa0d116a0cf9c078-4403551836305.jpg" />

バケットを作成したら、以下の手順でAppsFlyerに権限を付与します。

**バケットの作成とAppsFlyerへの権限付与：**

1. AWSコンソールにログインします。
2. S3サービスに移動します。
3. **バケットの作成**：
   1. **Create bucket**をクリックします。
   2. **Bucket name**には、先頭に`af-datalocker-`を付け、前述のとおり任意のテキストを続けます。
   3. [対応するAWSリージョン](#対応するawsリージョン)のいずれかを指定します。
   4. **Create bucket**をクリックします。
4. **AppsFlyerへの権限付与：**
   1. バケットを選択します。
   2. **Permissions**タブに移動します。
   3. **Bucket policy**セクションで、**Edit**をクリックします。   
      Bucket policyウィンドウが開きます。
   4. 以下のスニペットをウィンドウに貼り付けます。

      ```json
      {
        "Version": "2012-10-17",
        "Statement": [
          {
            "Sid": "AF_DataLocker_Direct",
            "Effect": "Allow",
            "Principal": {
              "AWS": "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
            },
            "Action": [
              "s3:GetObject",
              "s3:ListBucket",
              "s3:DeleteObject",
              "s3:PutObject"
            ],
            "Resource": [
              "arn:aws:s3:::af-datalocker-my-bucket",
              "arn:aws:s3:::af-datalocker-my-bucket/*"
            ]
          }
        ]
      }
      ```
5. スニペット内の`af-datalocker-my-bucket`を、作成したバケット名に置き換えます。
6. ［任意］KMSで暗号化されたバケットへの対応を追加します。 **Key Policy**セクションで**Switch to policy view**を選択し、以下のスニペットを**Statement配列**に貼り付けます。

   ```json
   {
         "Sid": "Allow use of the key",
         "Effect": "Allow",
         "Principal": {
             "AWS": "arn:aws:iam::195229424603:user/product=datalocker__envtype=prod__ns=default"
         },
         "Action": "kms:GenerateDataKey*",
         "Resource": "*"
     }
   ```
7. **Save changes**をクリックします。
8. <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#data-lockerのレポート設定">Data Lockerの設定手順</Anchor>を完了します。

<div id="supported-aws-regions" />

#### **対応するAWSリージョン**

Data Lockerは、以下のAWSリージョンに対応しています。

* アジアパシフィック（東京）：`ap-northeast-1`
* アジアパシフィック（ソウル）：`ap-northeast-2`
* アジアパシフィック（ムンバイ）：`ap-south-1`
* アジアパシフィック（シンガポール）：`ap-southeast-1`
* アジアパシフィック（シドニー）：`ap-southeast-2`
* カナダ（中部）：`ca-central-1`
* EU（フランクフルト）：`eu-central-1`
* EU（アイルランド）：`eu-west-1`
* EU（ロンドン）：`eu-west-2`
* 南米（サンパウロ）：`sa-east-1`
* 米国東部（北部バージニア）：`us-east-1`
* 米国東部（オハイオ）：`us-east-2`
* 米国西部（北部カリフォルニア）：`us-west-1`
* 米国西部（オレゴン）：`us-west-2`

</Accordion>

<div id="beta--azure-storage" />

<Accordion title="Azureストレージ">

始める前に、以下を確認してください。

* このセクションの手順は、自社のAzure Cloud管理者が実施する必要があります。
* Data Lockerから書き込まれたファイルは、書き込みから25時間以上経過した後に削除できます。それより前に削除しないでください。

**Azure管理者向けの情報**

Data Lockerは、ストレージアカウントにデータをストリーミング配信するAppsFlyerのソリューションです。

**Data Locker用のストレージアカウントを設定するには：**

1. Azureポータルで[Azure storage accounts](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts)に移動します。 <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />**Create**をクリックし、AppsFlyerのデータを取得するためのストレージアカウントを作成します。
2. **Basic**タブの**Project details**で、以下をドロップダウンから選択します。
   1. **Subscription**を選択します。
   2. **Resource Group**を選択します。  
      任意：リソースグループがない場合は、**Create new**をクリックして作成します。
3. **Instance details**で、以下を設定します。
   1. **Storage account name**を入力します。
   2. ドロップダウンから**Region**を選択します。
4. **Next: Advanced >** をクリックします。
5. **Security**タブで、**Enable Hierarchical namespace**を選択します。
6. **Review > Create**をクリックします。
7. デプロイ完了後、[Azure storage accounts](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Storage%2FStorageAccounts)に戻り、作成したアカウントを選択します。
8. **Access keys**に移動し、**Storage account name**と、いずれか1つの**キー**をコピーします。
9. **Storage browser > Blob containers**に移動し、 <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />**Add containerをクリックします。**
   1. 新しいコンテナーの**Name**を入力します。
   2. **Create**をクリックします。
10. 有効になったら、AppsFlyerで<Anchor target="_blank" href="https://hq1.appsflyer.com/datalocker/overview">**Data Locker**</Anchor> **> <Image alt="predict_dashboard_plus_symbol.png" src="https://files.readme.io/b1840af83471c0604056a2045752f6d74603a83f371bf89c511e9b53f7e8f218-23044529420305.png" width="18px" />New connection**に移動します。
11. 新しい接続で、以下を設定します。
    1. 接続名を入力します。
    2. **Azure Blob**を選択します。
    3. **Bucket Name**フィールドに、Azureの**Container name**（手順9で作成したもの）を入力します。
    4. 手順8でコピーした**Storage account name**を入力します。
    5. 手順8でコピーした**Key**を入力します。
    6. **Test connection**をクリックします。
    7. **保存します。**

</Accordion>

<div id="yandex" />

<Accordion title="［Beta機能］Yandex Cloudストレージ">

始める前に、以下を確認してください。

* このセクションの手順は、自社のYandex Cloud管理者が実施する必要があります。
* Data Lockerから書き込まれたファイルは、書き込みから25時間以上経過した後に削除できます。それより前に削除しないでください。

**Yandex管理者向けの情報**

Data Lockerは、ストレージにデータをストリーミング配信するAppsFlyerのソリューションです。

**バケットを作成し、Data Lockerに権限を付与するには：**

1. <Anchor target="_blank" href="https://console.cloud.yandex.com/">Yandex Cloudコンソール</Anchor>で**Service Accounts**タブに移動し、**Create service account**をクリックします。
2. サービスアカウントに、`af-datalocker`などの名前を付けます。
3. サービスアカウントの静的アクセスキーを作成します。サービスアカウントで、以下を実行します。
   1. **Create a new key**をクリックします。
   2. **Create static access key**を選択します。
   3. **Key ID**と**Secret Key**を保存します。
4. 新しいサービスアカウントに、**storage.editor**権限を付与します。
   1. バケット設定で**Access Bindings**に移動し、**Assign bindings**をクリックします。
   2. 新しいサービスアカウントに**storage.editor**ロールを追加し、**保存**をクリックします。
5. 担当のAppsFlyer CSMに連絡し、Data LockerでYandexを有効にしてもらいます。
6. 有効になったら、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#set-up-data-locker">Data Lockerの設定</Anchor>でキーIDとシークレットキーを使用します。

</Accordion>

<div id="data-warehouse-cloud-storage" />

## データウェアハウス型のクラウドストレージ

<div id="bigquery" />

<Accordion title="BigQuery">

このセクションの手順は、自社のBigQuery管理者が実施する必要があります。

**BigQuery管理者向けの情報**

Data Lockerは、ストレージにデータをストリーミング配信するAppsFlyerのソリューションです。

**要件**

* BigQueryデータセットの作成

**BigQueryデータセットを作成するには：**

1. BigQueryでプロジェクトを新規作成するか、既存のプロジェクトを使用します。
2. プロジェクト内で、**CREATE DATASET**をクリックします。 ![GCSCreateDataSEt_1_.png](https://files.readme.io/702b81dcff4185ce98ad82afd0a9b545f99ef49e3f6292709f3b00330821472c-4405548469521.png)
3. データセットに適切なIDを付けます。

   <div id="note" />

   > 📘 **注意**
   >
   > 対象のプロジェクトまたはデータセットが、有効な請求先アカウントにリンクされていることを確認します。請求先アカウントがないと、Data LockerはBigQueryの送信先でテーブルを作成したり、書き込んだりできず、接続設定に失敗する可能性があります。

4. データセットへのアクセス権限をAppsFlyerに付与します。 <Anchor target="_blank" href="https://cloud.google.com/bigquery/docs/control-access-to-resources-iam#grant_access_to_a_resource">BigQueryの手順を参照</Anchor>
   * **Add principal**には、AppsFlyerのユーザー[datalocker-bq-admin-prod@datalocker-bq-prod.iam.gserviceaccount.com](mailto:datalocker-bq-admin-prod@datalocker-bq-prod.iam.gserviceaccount.com)を指定します。
   * **Assign roles**には、BigQuery Data Editorを選択します。
5. その他の設定は、必要に応じて行います。

</Accordion>

<div id="snowflake" />

<Accordion title="Snowflake">

Data Lockerを自社のSnowflakeアカウントに接続します。データがSnowflakeに送信されるようになり、選択したクラウドストレージでも引き続き取得できます。

**BI開発者向けの留意点**

* データの更新頻度・反映時間は、バケットに提供されるデータと同じです。
* データのテーブルと列の構成は、Data Lockerのバケットから直接取得するデータと同じです。
* Snowflakeの共有に行が追加されると、`_ingestion_time`列にはシステムのローカルタイムゾーン（UTCではありません）で時刻が入力されます。行の一意性を保ち、同じ行を複数回取り込まないために：
  1. 取り込んだテーブルごとに`max_ingestion_time`を保存します。
  2. 取り込み処理を実行するたびに、`_ingestion_time > max_ingestion_time`を満たす行だけを取り込みます。

以下の手順を完了して、SnowflakeをData Lockerに接続します。

<div id="snowflake-connector-procedures" />

#### **Snowflakeコネクターの設定手順**

**SnowflakeのアカウントIDとリージョンの確認**：

1. Snowflakeで、<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">自社のアカウントにログイン</Anchor>します。
2. メニューバーで、自分の名前を選択します。  
   アカウントIDとリージョンが表示されます。

   <Image align="center" alt="Snowflakeのアカウント情報" src="https://files.readme.io/6f508a5c2c6cd5dd84dd2639c73e62ff819e0a06ea3323d7a999a6b4fc717009-40394499797393.png" width="875px" />

**Data LockerとSnowflakeの接続**：

1. AppsFlyerで**レポート** > **Data Locker**に移動します。
2. Snowflakeを選択します。
3. Snowflakeで確認した情報に基づいて、リージョンとアカウントロケーターを入力します。
4. **保存**をクリックします。

**Snowflakeの共有からデータベースを作成するには**：

1. Snowflakeで、<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">自社のアカウントにログイン</Anchor>します。
2. ロールを**Accountadmin**に切り替えます。<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/data-share-consumers.html#creating-a-database-from-a-share">共有からのデータベースの作成</Anchor>を参照してください。
3. **Shares**を選択します。
4. AppsFlyerの共有（APPSFLYER\_ACC\_XXX\_DATA\_LOCKERなど）を選択します。
5. **Create Database from Secure Shareをクリックし、必要な情報を入力します**。**注意**共有データベース内のデータは限られた期間（現在は14日間）のみ取得可能なため、自社のテーブルに取り込む必要があります。
6. 自社のデータベースに、取り込まれたテーブルが表示されます。テーブル名と構造は、Data Lockerのバケット内のものと同じです。

</Accordion>

<div id="traits-and-limitations" />

## 特徴と制限事項

| 項目 | 説明 |
| --- | --- |
| AppsFlyerクラウド接続 | レポートを非圧縮で保存することはできません。 |
| BigQueryデータセットのロケーション変更 | BigQueryでデータセットのロケーションを変更した場合は、AppsFlyerで接続を保存し直す必要があります。 AppsFlyerの接続設定自体を変更する必要がないため、**保存**ボタンは無効になっています。ボタンを有効にするには、一時的な変更を加えて接続を保存し、その変更を元に戻して再度保存してください。 |
| 対応するSnowflakeリージョン | **AWSの対応リージョン：**<ul><li>us-east-1</li><li>us-east-2</li><li>us-west-2</li><li>eu-west-1</li><li>eu-west-2</li><li>eu-west-3</li><li>eu-central-1</li><li>eu-north-1</li><li>ca-central-1</li><li>sa-east-1</li><li>ap-south-1</li><li>ap-southeast-1</li><li>ap-southeast-2</li><li>ap-northeast-1</li><li>ap-northeast-2</li><li>ap-northeast-3</li></ul>**Azureの対応リージョン：**<ul><li>australia-east</li><li>east-us-2</li><li>central-us</li><li>southcentral-us</li><li>west-europe</li><li>west-us-2</li></ul>**GCPの対応リージョン：**<ul><li>対応は限定的です。ご利用のリージョンで対応しているかどうかは、AppsFlyerサポートにお問い合わせください。</li></ul> |

<div data-zendesk-anchors="bucket-cloud-storage=%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%9E%8B%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8 h_01HE2SPKYZWFXA63YD5NK4KJRD=%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%9E%8B%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8 h_01HE2SPKYZM9QQCGFN86J7FNDY=gcs-storage h_01HE2SPKYZK4F9E22MG3K8SJE8=aws-storage supported-aws-regions=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8Baws%E3%83%AA%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3 h_01J2DSZ4NVVMTTNSXP2Z9DAS0Q=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8Baws%E3%83%AA%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3 %5Bbeta%5D-azure-storage=beta--azure-storage h_01HE2SRAJA94R8ZKHRBEFNKX8D=beta--azure-storage h_01HE2SPKYZXAXMKPH5DQV40X1W=yandex data-warehouse-cloud-storage=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9%E5%9E%8B%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8 h_01HE2SPKYZ77X8WP9ZNRB1D05B=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%A6%E3%82%A7%E3%82%A2%E3%83%8F%E3%82%A6%E3%82%B9%E5%9E%8B%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8 h_01HE2SPKYZMNW776CZRZAFVV5H=bigquery h_01JXQM7DAHD40DJYERY106H826=%E6%B3%A8%E6%84%8F h_01HE2SPKYZC3W4G3YXFM10H9D3=snowflake snowflake-connector-procedures=snowflake%E3%82%B3%E3%83%8D%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01HE2SPKYZ11B1MJYX2HRCS07D=snowflake%E3%82%B3%E3%83%8D%E3%82%AF%E3%82%BF%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 traits-and-limitations=%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01J6S6HS0H0M6GQ81WGZ3XT0P9=%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KYVRP8CVMD01EZY5561W2RCJ=%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
