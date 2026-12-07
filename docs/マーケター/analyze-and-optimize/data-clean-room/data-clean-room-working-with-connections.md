---
title: Data Clean Room ｜ データ接続の管理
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
  created_at: '2023-03-20T13:18:17Z'
  edited_at: '2026-11-10T18:57:59Z'
  id: 13886278812817
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/13886278812817
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** クラウドサービスをData Clean Roomに接続し、データのアップロードとレポートの受信を行います。

<div id="overview" />

## 概要

Data Clean Room（DCR）用にクラウドサービスを準備したら、次はDCRに接続します。

* DCRが自社システムのファーストパーティデータを読み込むための接続を、<strong>入力用のデータ接続と呼びます。</strong>カスタムデータソースを設定する際に使用します。
* DCRが処理後のレポートを配信するための接続を、**出力用のデータ接続**と呼びます。レポートを設定する際に使用します。

<div id="creating-inbound-connections" />

## 入力用のデータ接続の作成

入力用のデータ接続は、以下のいずれかのタイミングで作成できます。

* ソースの作成前<strong><em>、または</em></strong>
* ソースの作成手順の途中

どちらも作成手順は同じで、作成したデータ接続の使い方も変わりません。異なるのは、作成のタイミングと操作の開始方法のみです。

**ソースの作成とは別に、入力用のデータ接続を新規作成する手順：**

1. AppsFlyerのDCRメインページ上部で、<strong>［データ接続を管理］</strong>ボタンをクリックします。

   <Image align="center" alt="dcr_manage_connections_button.png" src="https://files.readme.io/773e9568a1e9e642f127806fa3b80932699e0db6cc6a124d5a09898577ade645-13909932760593.png" />

   * アカウントに既存の入力用データ接続がある場合は、<strong>［データ接続を管理］</strong>ダイアログが表示されます。![dcr_new_connection_button.png](https://files.readme.io/ea74c7dd6653a544216addddc5fda2a15126a6a26ba2e3ea0a954c58f4fe479e-13916096900753.png)ボタンをクリックすると、<strong>［新しいデータ接続］</strong>ダイアログが開きます。
   * アカウントで初めて入力用のデータ接続を作成する場合は、<strong>［新しいデータ接続］</strong>ダイアログが自動的に開きます。
2. 以下の[「接続設定の完了」](#接続設定の完了)に進みます。

**ソースの作成手順の途中で、入力用のデータ接続を新規作成する手順：**

1. <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#2-specify-the-source-location">ソースの保存場所を指定する</Anchor>際に、データ接続を作成します。
   * アカウントにデータ接続がない場合は、<strong>［新しいデータ接続］</strong>ダイアログが開き、作成を求められます。
   * 既存のデータ接続があっても、新たに作成する場合は、![dcr_new_connection_button.png](https://files.readme.io/ea74c7dd6653a544216addddc5fda2a15126a6a26ba2e3ea0a954c58f4fe479e-13916096900753.png)ボタンをクリックして<strong>［新しいデータ接続］</strong>ダイアログを開きます。
2. 以下の[「接続設定の完了」](#接続設定の完了)に進みます。

<div id="complete-the-connection" />

#### 接続設定の完了

<strong>［新しいデータ接続］</strong>ダイアログでDCRに接続するクラウドサービスを選択し、以下の該当するタブの手順に進みます。

<Image align="center" alt="dcr_create_inbound_connection.png" src="https://files.readme.io/b30606026761528f4a0d3efcc1a3207e8b9c99ca8202f76b2d698a86efaa21ee-13913809617297.png" width="457px" />

<div id="bigquery-inbound" />

<Accordion title="BigQuery">

<strong>［新しいデータ接続］</strong>ダイアログに、カスタムデータソースを含むBigQueryプロジェクトの**プロジェクトID**を入力します。

* Google CloudコンソールのBigQueryページで確認できます。

  <Image align="center" alt="BQ_project_ID.png" src="https://files.readme.io/de295dfc0224ff90f041b1aeaf2996828ec1920a715ba668b46a2f50489fd15b-13910856739857.png" width="457px" />

</Accordion>

<div id="snowflake-inbound" />

<Accordion title="Snowflake">

<strong>［新しいデータ接続］</strong>ダイアログに、カスタムデータソースを含むアカウントの**SnowflakeアカウントID**と**リージョン**を入力します。 Snowflakeコンソールの左下メニューにあるアカウント名をクリックすると確認できます。

* **［ACCOUNTADMIN］** > **［Account］** > 対象のアカウントにカーソルを合わせる > <strong>［Copy account identifier］</strong>の順に操作します。詳しくは、<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/admin-account-identifier#finding-the-organization-and-account-name-for-an-account">Snowflakeのドキュメント</Anchor>をご覧ください。

<Image align="center" alt="ui-snowsight-account-identifier.png" src="https://files.readme.io/9995c3fd523548de93bafc7c575203e7d38be3b6be2a5e876d7a0a8495ca04c9-24698313004433.png" />

</Accordion>

<div id="s3-gcs-inbound" />

<Accordion title="Amazon S3とGCS">

<strong>［新しいデータ接続］</strong>ダイアログに、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#クラウドストレージのバケット--amazon-s3とgcs">DCR専用として作成したバケット</Anchor>の名前を入力します。

</Accordion>

<div id="creating-outbound-connections" />

## 出力用のデータ接続の作成

DCRは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">AppsFlyer Data Locker</Anchor>を使って、選択したクラウドサービスにレポートを配信します。レポートはData Locker経由で配信されるため、DCRの出力用データ接続は、実際にはData Lockerのデータ接続です。これらのデータ接続は、以下のいずれかのタイミングで作成できます。

* レポートの作成前（AppsFlyerのData Lockerページから開始）***、または***
* レポートの作成手順の途中（AppsFlyerのDCRページから開始）

どちらも作成手順はほぼ同じで、作成したデータ接続の使い方も変わりません。

<div id="note" />

> 📘 **注意**
>
> DCRレポートを受信するために、Data Lockerのプレミアム契約は必要ありません。 Data Lockerで他のAppsFlyerレポートも受信したい場合は、担当のCSMに連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールでお問い合わせください。

**レポートの作成とは別に、出力用のデータ接続を新規作成する手順：**

1. AppsFlyerの左側のメニューから、<strong>［レポート］ > ［Data Locker］</strong>を選択します。  
   * アカウントに既存のData Lockerのデータ接続がある場合は、Data Lockerのメインページに移動します。右上の![dcr_dl_new_connection_button.png](https://files.readme.io/8261a480674822371c6e585f995a496a6b5682dd935351375db200bbb1272689-13919327056657.png)ボタンをクリックし、<strong>［新しいデータ接続］</strong>ダイアログを開きます。
   * アカウントで初めてData Lockerのデータ接続を作成する場合は、<strong>［はじめに］</strong>ページが表示されます。![dcr_dl_get_started_button.png](https://files.readme.io/3176ed5c35cba0939dd36de8c1136d15dc8ce27ee2891894ef65dba92fc7e91a-13919329616657.png)ボタンをクリックし、<strong>［新しいデータ接続］</strong>ダイアログを開きます。
2. 以下の[「接続設定の完了」](#接続設定の完了-1)に進みます。

**レポートの作成手順の途中で、出力用のデータ接続を新規作成する手順：**

1. <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-creating-attribution-data-reports#set-the-report-destination-and-save-the-report">レポートの出力先を設定する</Anchor>際に、データ接続を作成します。
   * アカウントにデータ接続が設定されていない場合：
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。
   * 既存のデータ接続があっても、新たに作成する場合は、次の![dcr_new_connection_data_locker_button.png](https://files.readme.io/9850a4b8ea4f40f6320903c545c51add7b90207538a27c83a3b02a41197ba567-14995870859281.png)ボタンをクリックします。
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。
2. 以下の[「接続設定の完了」](#接続設定の完了-1)に進みます。
3. データ接続を作成したら、ブラウザーのDCRのタブに戻り、Data Lockerの一覧から新しいデータ接続を選択します。

<div id="complete-the-connection-1" />

#### 接続設定の完了

<div id="important" />

> 🚧 **重要**
>
> DCRレポートには、<strong>［AppsFlyer AWS Bucket］</strong>を使用しないでください。

<strong>［新しいデータ接続］</strong>ダイアログで接続先のクラウドサービスを選択し、以下の該当するタブの手順に進みます。

<Image align="center" alt="dcr_dl_new_connection_dialog.png" src="https://files.readme.io/fe77a008f036e15f6e192a7a2dc660efd54c92fb3bcceb0be9625420f66893e3-13928181611025.png" />

<div id="bigquery-outbound" />

<Accordion title="BigQuery">

1. <strong>［新しいデータ接続］</strong>ダイアログで接続名を入力し、<strong>［BigQuery］</strong>を選択します。
2. <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#bigquery-outbound">Data Locker用に作成したデータセット</Anchor>を含むBigQueryプロジェクトの<strong>［プロジェクトID］</strong>と<strong>［データセット名］</strong>を入力します。  
   * Google CloudコンソールのBigQueryページで確認できます。

     <Image align="center" alt="BQ_project_ID_dataset_name.png" src="https://files.readme.io/c784b0369c51a6e123279fdc5b2fa1fba255ae371d436e9247cb5e4685387983-13928683779089.png" width="457px" />
3. ![dcr_dl_test_connection_button.png](https://files.readme.io/8c789303491a4524515216aca06dc4b3435b5b0baa3aaa8726ff73cce968c5bc-13928683412241.png)ボタンをクリックし、Data Lockerがデータセットに接続されていることを確認します。
4. <strong>［保存］</strong>をクリックしてデータ接続を作成します。

</Accordion>

<div id="snowflake-outbound" />

<Accordion title="Snowflake">

SnowflakeとData Lockerの接続は、2段階で行います。

* **[手順1](/docs/data-clean-room-working-with-connections#step-1)：** AppsFlyerで初期接続を作成します。
  * これにより、SnowflakeアカウントからAppsFlyerのSnowflake共有にアクセスできるようになります。
* **[手順2](/docs/data-clean-room-working-with-connections#step-2)：** Snowflakeアカウント内で、共有からデータベースを作成します。
  * AppsFlyer共有内のテーブルを参照するデータベースが、自社アカウント内に作成されます。

**注意：** 以下の操作は、Snowflakeの**Accountadmin**が行う必要があります。

<span id="step-1"></span>**手順1 ｜ 初期接続の作成**

1. <strong>［新しいデータ接続］</strong>ダイアログで接続名を入力し、<strong>［Snowflake］</strong>を選択します。
2. SnowflakeアカウントのリージョンとアカウントIDを入力します。
   * Snowflakeコンソール左下のアカウント名をクリックし、ポップアップ内のアカウント名にカーソルを合わせると確認できます。<strong>重要： ［Locator］と表示されているIDを確認します。</strong>これは、入力用のSnowflakeデータ接続の作成時に使うIDとは**異なります**。  

     <Image align="center" alt="snowflake_account_locator.png" src="https://files.readme.io/23495b3209129f48ed1ca3442a1e96fac791d46df6f87050ac036893a050e427-13930022354961.png" width="536px" />
3. ![dcr_dl_test_connection_button.png](https://files.readme.io/8c789303491a4524515216aca06dc4b3435b5b0baa3aaa8726ff73cce968c5bc-13928683412241.png)ボタンをクリックし、Data LockerがSnowflakeアカウントに接続されていることを確認します。
4. <strong>［保存］</strong>をクリックしてデータ接続を作成します。

<span id="step-2"></span>**手順2 ｜ 共有からのデータベース作成**

1. <Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/connecting.html#logging-in-using-the-web-interface">Snowflakeアカウントにログイン</Anchor>します。
2. ロールを**Accountadminに切り替えます。**
3. 左側のパネルで<strong>［Private Sharing］</strong>を選択します。
4. 表示されたページで<strong>［Shared With You］</strong>タブを選択します。
5. 名前が**APPSFLYER**で始まる共有で、**［Get data］**![snowflake_get_data_button.png](https://files.readme.io/fbda3603d504f08980bd5329aad49e5e0c562e1de556ffb0e04ad4a1abbac89c-13930725492497.png)ボタンをクリックします。
6. ［任意］<strong>［Get Data］</strong>ダイアログで、必要に応じてデフォルトのデータベース名を変更し、Accountadmin以外にアクセスを許可するロールを選択します。
7. <strong>［Get Data］</strong>をクリックしてデータベースを作成します。

</Accordion>

<div id="s3-gcs-outbound" />

<Accordion title="Amazon S3とGCS">

1. Data Lockerの<strong>［新しいデータ接続］</strong>ダイアログで接続名を入力し、<strong>［Amazon S3］</strong>または<strong>［GCS］</strong>を選択します。
2. <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#クラウドストレージのバケット--amazon-s3とgcs">DCR専用として作成したバケット</Anchor>の名前を入力します。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HKA1AS2QGDTPW85WA07K35M0=%E6%A6%82%E8%A6%81 creating-inbound-connections=%E5%85%A5%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 h_01HKA1AS2QRRBJAYNKSWWZXE3N=%E5%85%A5%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 complete-the-connection-inbound=%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%AE%8C%E4%BA%86 h_01HKA1AS2Q06F07RDD8W384RE2=%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%AE%8C%E4%BA%86 h_01HKA1AS2QXP5H2HBJ911F3TPZ=bigquery-inbound h_01HKA1AS2QCPC6515FZ45E8Q67=snowflake-inbound h_01HKA1AS2QQZWFMRQD0T0FNQM5=s3-gcs-inbound creating-outbound-connections=%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 h_01HKA1AS2QAV9DJWZQ2703TS0Z=%E5%87%BA%E5%8A%9B%E7%94%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 h_01HKA1AS2Q76NP9FY7S4H0QP4D=%E6%B3%A8%E6%84%8F complete-the-connection-outbound=%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%AE%8C%E4%BA%86-1 h_01HKA1AS2RKTWNY2ZR7VYAJC90=%E6%8E%A5%E7%B6%9A%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%AE%8C%E4%BA%86-1 h_01HKA1AS2R7RFWKM2W89QSEH3V=%E9%87%8D%E8%A6%81 h_01HKA1AS2RJXZPCBKE7ST0SA63=bigquery-outbound h_01HKA1AS2R7TV495V39N35CWAR=snowflake-outbound h_01HKA1AS2RBTK8NZF09BYWDX2G=s3-gcs-outbound" />
