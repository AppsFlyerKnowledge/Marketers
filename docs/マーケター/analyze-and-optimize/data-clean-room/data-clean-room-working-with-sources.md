---
title: Data Clean Room ｜ ソースの管理
metadata:
  keywords:
    - Advertisers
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
  created_at: '2022-03-27T10:58:23Z'
  edited_at: '2026-11-10T18:59:50Z'
  id: 5041487011601
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/5041487011601
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** Data Clean Room（DCR）に共有するカスタムデータソースを設定します。アトリビューションデータとの照合やDCRレポートの作成に使用します。

<div id="introduction" />

## はじめに

多くのDCRレポートでは、**アトリビューションデータ**と<strong>カスタムデータソースのデータを照合します。</strong>この記事では、カスタムデータソースの以下の操作について説明します。

* [データソースの形式の設定](/docs/data-clean-room-working-with-sources#ソースの要件)
* DCR内での[ソースの作成](/docs/data-clean-room-working-with-sources#ソースの作成)
  * [ソースの命名](/docs/data-clean-room-working-with-sources#1-name-the-source)
  * DCRがデータソースを取得する[保存場所の指定](/docs/data-clean-room-working-with-sources#2-specify-the-source-location)
  * ソースの[構造の定義](/docs/data-clean-room-working-with-sources#3-define-the-source-structure)（フィールドを指標、ディメンション、識別子に分類）
  * [ソースの保存](/docs/data-clean-room-working-with-sources#4-save-the-source)
* レポート処理を開始するための[ソースデータの定期的な更新](/docs/data-clean-room-working-with-sources#ソースの更新によるレポート処理の開始)
* [既存ソースの操作](/docs/data-clean-room-working-with-sources#既存ソースの操作)

> 🚧 **Important**
>
> **事前準備**
>
> カスタムデータソースを作成する前に、以下を実施してください。
>
> * ［必須］DCRがデータを取得する<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services">クラウドサービスを設定</Anchor>します。次の2種類のクラウドサービスに対応しています。
>   * **データウェアハウス：** BigQuery、Snowflake
>   * **クラウドストレージのバケット：** Amazon S3（AWS）、GCS
> * ［任意］AppsFlyer上で<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#入力用のデータ接続の作成">入力用のデータ接続を作成</Anchor>し、クラウドサービスをDCRに接続します。
>   * 事前に接続を設定しなかった場合は、ソースの作成時に設定を求められます。

<div id="source-requirements" />

## ソースの要件

ソースの作成やレポート処理のエラーを防ぐため、以下の要件を満たす必要があります。

<div id="data-format" />

<Accordion title="データ形式 （すべてのデータソースに適用）">

ソース内のデータは、以下の要件を満たす必要があります。

* **日付と時刻：**
  * **形式：** yyyy-MMM-dd hh:mm:ss （*例*：`2023-APR-18 15:30:35`）
  * **タイムゾーン：** UTC
* **数値：** 小数点以下は最大2桁
* **文字列の長さ：** 最大256文字
* **使用できる文字の制限：**
  * **フィールド名（列見出し）：** スペースや特殊文字は使用不可
  * **その他のデータ：** 制限なし（すべての文字を使用可能）

</Accordion>

<div id="table-columns" />

<Accordion title="テーブルの列 （データウェアハウス内のソースのみ）">

BigQueryやSnowflakeのソーステーブルには、処理対象のデータに加えて、**日付**と**バージョン**を示す2つの列が必要です。

* **日付：**
  * **列見出し：**`dt`
  * **列の型：** date
  * **データ形式：** yyyy-mm-dd（*例*：`2023-04-18`）
  * **その他の要件：** BigQueryテーブルは、この列で<Anchor target="_blank" href="https://cloud.google.com/bigquery/docs/partitioned-tables">パーティション分割</Anchor>する必要があります。
* **バージョン：**
  * **列見出し：**`v`
  * **列の型：** string
  * **データ形式：** 数値（例：`1`、`2`、`3`、`10`）
  * **重要：** DCRがこの列の新しい値を検出するたびに、レポートの新しいバージョンの作成が開始されます。レポートの完全性を確保するため、この列の値を変更する際は、必ずソーステーブルに一式のデータをすべて格納してください。

</Accordion>

<div id="file-format" />

<Accordion title="ファイル名と形式 （クラウドストレージのバケット内のソースのみ）">

Amazon S3やGCSに保存するデータソースファイルは、以下の命名・形式の要件を満たす必要があります。

* ファイル名は<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>に従うこと
* CSVまたはGZIP形式
  * GZIPで圧縮する元のファイルは、CSVファイルであること
* [データフォルダー](/docs/data-clean-room-working-with-sources#nested-subfolders-for-each-date-and-version)ごとのソースファイル数：
  * **CSV：** 最大1ファイル
  * **GZIP：** 単一パートのファイルは最大1ファイルです。分割GZIPファイルは、`filename_part01.gz`、`filename_part02.gz`などの名前であれば使用できます。

</Accordion>

<div id="creating-a-source" />

## ソースの作成

ソースを作成するには、**以下の手順をすべて実施する必要があります**。読みやすさのため、手順を複数のタブに分けて説明しています。

**以下の手順に従って、ソースを作成します。**

<div id="1-name-the-source" />

<Accordion title="手順1 ｜ ソース名の指定">

1. **Data Clean Room**の<strong>［ソース］</strong>タブに移動します。
2. <strong>［+ 新しいソース］</strong>ボタンをクリックします。  
   <strong>［新しいソース］</strong>ページが開きます。
3. 左上にソース名を入力します。
   * DCR上でソースを識別しやすい、一意の名前を指定してください。クラウド連携の場合、ファイル名と一致させる必要はありません。
   * **重要：** 同じアカウント内の他のソースと異なる名前を指定してください。名前が重複していると、[ソースを保存](/docs/data-clean-room-working-with-sources#4-save-the-source)できません。
   * ソース名の要件：
     * 長さ：2～80文字
     * 使用できる文字：
       * 英字`(A-Z, a-z)`
       * 数字`(0-9)`。*名前の先頭には使用できません。*
     * 使用できない文字：
       * スペース
       * 上記以外の記号や特殊文字すべて

</Accordion>

<div id="2-specify-the-source-location" />

<Accordion title="手順2 ｜ ソースの保存場所の指定">

**データソースの保存場所を指定する手順：**

1. ソースを作成する、または作成済みの場所に対応する<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#概要">データ接続</Anchor>を選択します。
   * アカウントにデータ接続がない場合は、<strong>［新しいデータ接続］</strong>ダイアログが開き、作成を求められます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了">こちらの手順</Anchor>に従って作成します。
   * 既存のデータ接続があっても、新たに作成する場合は、![dcr_new_connection_button.png](https://files.readme.io/ea74c7dd6653a544216addddc5fda2a15126a6a26ba2e3ea0a954c58f4fe479e-13916096900753.png)ボタンをクリックして<strong>［新しいデータ接続］</strong>ダイアログを開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了">こちらの手順</Anchor>に従って作成します。
2. ソースデータの保存場所に応じて、以下の該当する手順に進みます。

<div id="source-locations-in-bigquery" />

#### BigQueryのソースの保存場所

**BigQueryのソースの保存場所を指定する手順：**

1. ソーステーブルを含むデータセットを選択します。
2. ソースデータを含むテーブルを選択します。

一覧には、データ接続の作成時に指定したBigQueryプロジェクトで利用可能なデータセットとテーブルが、それぞれ表示されます。

<div id="source-locations-in-snowflake" />

#### Snowflakeのソースの保存場所

**Snowflakeのソースの保存場所を指定する手順：**

1. ソースデータを含む共有を選択します。
2. ソーステーブルを含むスキーマを選択します。
3. ソースデータを含むテーブルを選択します。

一覧には、データ接続の作成時に指定したSnowflakeアカウント内の共有、スキーマ、テーブルが、それぞれ表示されます。

<div id="source-locations-in-cloud-storage-buckets" />

#### クラウドストレージのバケット内のソースの保存場所

Amazon S3やGCSのソースの保存場所は、データ接続で指定したバケットと、その配下のフォルダーパスで構成されます。DCRは更新のたびに、このパスからソースファイルを読み込みます。

データ接続を指定すると、ソースの作成手順の中で、必要なフォルダーパスをAppsFlyerが自動生成できます。

* 自動生成を利用すると、簡単に設定できます。または、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services">こちらの手順</Anchor>に従って手動で作成することもできます。

または

* データ接続からソースファイルの試作版を直接アップロードすることもできます。
  * この場合は、さらに以下のいずれかを選択します。
    * AppsFlyerによるソースのフォルダー構成の自動作成
    * ソースのフォルダー構成の手動作成

AppsFlyerがフォルダーを生成する場合、追加で必要な情報は**ソースフォルダー**に付ける名前のみです。これは、新しいバージョンのレポートを実行するため、毎回ソースを更新する最上位のフォルダーです。ソースフォルダーを親フォルダーの配下に作成するかどうかも指定できます。親フォルダーには、一般に**input**という名前を付けます。

**クラウドストレージのバケット内の保存場所を指定するには、ソースフォルダー名を入力します。**

* デフォルトで表示されるソースフォルダー名は、以下のようになっています。
  * [指定したソース名](/docs/data-clean-room-working-with-sources#1-name-the-source)に基づく名前です。 <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>を満たしていれば、フォルダー名は必要に応じて変更できます。
  * <strong>inputという親フォルダー内に生成されることを示しています。</strong>このフォルダーは、DCRにアップロードするすべてのソースの親フォルダーになります。
    * **input**フォルダーは必須ではありません。削除するか、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>に従う別の名前に変更することもできます。
    * 必須ではありませんが、**input**フォルダー、または別名の同等のフォルダーを用意することをおすすめします。特に、同じバケットをデータファイルのアップロード（入力）とレポートの受信（出力）の両方に使用する場合は、この構成を強くおすすめします。

> 🚧 **Important**
>
> **重要**
>
> フォルダーパスを手動で作成した場合は、<strong>［ソースの保存場所］</strong>セクションに入力するデータ接続とパスが、作成したパスと一致していることを確認してください。

</Accordion>

<div id="3-define-the-source-structure" />

<Accordion title="手順3 ｜ ソースの構造の定義">

DCRがレポートを作成するには、処理用に共有する各ソースのデータフィールドを、どのように使用するか指定する必要があります。ソースの構造の定義では、以下を行います。

* [ソースフィールドの読み込み](/docs/data-clean-room-working-with-sources#ソースフィールドの読み込み)
* 各フィールド（列）を、以下のいずれかに[分類](/docs/data-clean-room-working-with-sources#フィールドの分類)します。
  * **識別子：** アプリユーザーを一意に特定するフィールドです（CUID、AppsFlyer IDなど）。
    * DCRで識別子を使う主な目的は、データソースを結合し、対応するユーザーレベルのデータを照合することです。
  * **ディメンション：** アプリユーザーを分類するための属性です（地域、インストール日、キャンペーンなど）。
  * **指標：** アプリユーザーに関して収集した数値データです（収益、アプリの起動回数、LTVなど）。
    * 指標に分類したフィールドには、**数値のみ**を格納できます。

<div id="loading-source-fields" />

#### ソースフィールドの読み込み

以下の該当する手順で、ソースフィールドを読み込みます。

**データウェアハウスのソース**

データウェアハウス（BigQuery、Snowflake）のソースからフィールドを読み込むには、![dcr_load_fields_from_source.png](https://files.readme.io/667761e044a45e9a63bf904ada0ba07917014b5b446379213742510278b5a2dd-14986195290897.png)ボタンをクリックします。

> 🚧 **Important**
>
> **重要**
>
> 選択したソーステーブルに、必須の[日付列とバージョン列](/docs/data-clean-room-working-with-sources#table-columns)がない場合は、エラーになります。

**クラウドストレージのバケットのソース**

クラウドストレージのバケット（Amazon S3、GCS）のソースからフィールドを読み込むには、ソースファイルの試作版をアップロードする必要があります。

ソースの構造を定義するには、以下の方法を使用できます。

* データソースの試作版を、ローカルファイルからアップロードできます。
  * この場合、AppsFlyerがソースのフォルダーパスを必ず自動作成します。

または

* データ接続からソースファイルの試作版を直接アップロードすることもできます。
  * この場合は、さらに以下のいずれかを選択します。
    * AppsFlyerによるソースのフォルダー構成の自動作成
    * ソースのフォルダー構成の手動作成

**以下の該当するタブの手順に従って、ソースファイルの試作版をアップロードします。**

<Tabs>
<Tab title="ローカルファイル">

1. <strong>［ソースの構造］</strong>セクションで、<Image alt="DCR_load_fields_from_file.png" src="https://files.readme.io/544a069a05fd1afed0b4d9935ccea11dafae6afc78c09491b27809dd52daa373-11240944795025.png" width="125px" />ボタンをクリックします。
2. 表示されたウィンドウで、<strong>［ローカルファイルをアップロード］</strong>を選択します。
3. アップロードするCSVまたはGZIPファイルを指定し、［OK］をクリックします。

</Tab>

<Tab title="データ接続（自動作成）">

**データ接続からファイルを読み込み、AppsFlyerでソースのフォルダー構成を自動作成する手順：**

1. <strong>［ソースの構造］</strong>セクションで、<Image alt="DCR_load_fields_from_file.png" src="https://files.readme.io/544a069a05fd1afed0b4d9935ccea11dafae6afc78c09491b27809dd52daa373-11240944795025.png" width="125px" />ボタンをクリックします。
2. 表示されたウィンドウで、<strong>［データ接続から読み込み］</strong>を選択します。
3. <strong>［フォルダーを生成］</strong>リンクをクリックします。
   * 指定したデータ接続上に、指定したソースフォルダー名を使って、必要なフォルダー構成とソースフォルダーが自動作成されます。
4. 作成が完了すると、ソースフォルダーへのリンクを含む確認メッセージが表示されます。リンクをクリックし、ソースフォルダーに試作ファイルをアップロードします。
5. アップロードが完了したら、<strong>［OK］</strong>をクリックします。

</Tab>

<Tab title="データ接続（手動作成）">

**手動で作成したフォルダー構成からソースファイルをアップロードする手順：**

1. <strong>［ソースの構造］</strong>セクションで、<Image alt="DCR_load_fields_from_file.png" src="https://files.readme.io/544a069a05fd1afed0b4d9935ccea11dafae6afc78c09491b27809dd52daa373-11240944795025.png" width="125px" />ボタンをクリックします。
2. 表示されたウィンドウで、<strong>［データ接続から読み込み］</strong>を選択します。
3. <strong>［フォルダーを生成］</strong>は**クリックしないでください**。代わりに、作成済みのソースフォルダーにファイルを直接アップロードします。
4. アップロードが完了したら、<strong>［OK］</strong>をクリックします。

</Tab>
</Tabs>

<div id="categorize-fields" />

#### フィールドの分類

フィールドを読み込むと、AppsFlyerがファイルを分析し、すべてのデータフィールド（列）を<strong>［利用可能なフィールド］</strong>一覧に表示します。

**フィールドを分類する手順：**

1. 左側の<strong>［利用可能なフィールド］</strong>一覧で1つ以上選択し、画面中央のボタンで[識別子、ディメンション、指標](/docs/data-clean-room-working-with-sources#3-define-the-source-structure)のいずれかに分類します。
   * 分類すると、画面右側の対応する一覧にフィールドが表示されます。
   * 一覧内のフィールドは、検索バーで検索できます。
   * フィールドの分類を解除するには、該当する分類の一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［利用可能なフィールド］</strong>一覧に戻します。
2. DCRレポートに含めたいフィールドをすべて分類するまで、この操作を繰り返します。
   * <strong>［利用可能なフィールド］</strong>一覧のすべてを分類する必要はありません。ただし、後でレポートに使用するフィールドは、分類しておく必要があります。
3. [ソースを保存する](/docs/data-clean-room-working-with-sources#4-save-the-source)前に元データを編集し、そのフィールドを使いたい場合は、<strong>［利用可能なフィールド］</strong>一覧の下部にある<strong>［フィールドを再読み込み］</strong>リンクをクリックします。
   * 再読み込みすると、［利用可能なフィールド］一覧の名前が上書きされる点に注意してください。分類済みのフィールドは、<strong>［識別子］［ディメンション］</strong>または<strong>［指標］</strong>の一覧に残ります。
   * 分類済みのフィールドが再読み込みしたデータにない場合も、対応する一覧には残りますが、エラーアイコンが付きます。

> 📘 **Note**
>
> **注意**
>
> 保存後にソース内の他のフィールドも使いたい場合は、[ソースの構造を編集](/docs/data-clean-room-working-with-sources#editing-the-source-structure)して追加できます。

</Accordion>

<div id="4-save-the-source" />

<Accordion title="手順4 ｜ ソースの保存">

**ソースを保存する手順：**

1. ［任意］<Image alt="DCR_test_source.png" src="https://files.readme.io/c8d2bb2e7062d062a2ed7ddb84472c5acd02fc93b178b2299515b2374a3ad3e3-11240865384849.png" width="43px" />をクリックし、ソースフィールドの形式や値の妥当性にエラーがないかを確認します。
2. <strong>［保存］</strong>をクリックしてソースを保存します。

   ソースが作成され、確認メッセージが表示されます。

   * ローカルファイルからアップロードした場合は、ソースの保存時にフォルダー構成が自動作成され、確認メッセージにソースフォルダーへのリンクが表示されます。

   Data Clean Roomの<strong>［ソース］</strong>タブにある既存ソースの一覧に、新しいソースが表示されます。

</Accordion>

<div id="updating-sources-to-trigger-report-processing" />

## ソースの更新によるレポート処理の開始

データソースファイルを処理してレポートを実行するには、新しいバージョンのファイルをソースフォルダーにアップロードします。日付とバージョン番号を示す入れ子のサブフォルダー内に配置し、データの場所を示すサブフォルダーをさらに1つ設けます。

AppsFlyerは、**当日とその2日前まで**のソースファイルについて、新しいバージョンを継続的にスキャンします。ソースファイルの新しいバージョン（以下で説明する[\_SUCCESSファイル](/docs/data-clean-room-working-with-sources#_success-files)を含む）が見つかるたびに、レポートの新しいバージョンの作成が開始されます。

<div id="nested-subfolders-for-each-date-and-version" />

<Accordion title="日付・バージョン別のサブフォルダー構成">

サブフォルダーは、以下のように入れ子にします。

* ソースフォルダー内 --> 日付ごとに1つのサブフォルダー（日付フォルダー）
  * **形式：**`dt=yyyy-mm-dd/`
  * **例：**`dt=2022-12-15/`
* 日付フォルダー内 --> その日のバージョンごとに1つのサブフォルダー（バージョンフォルダー）
  * **形式：**`v=n/`
  * **例：**`v=1/`
  * **注意：** ファイルを1日に1回しかアップロードしない場合も、バージョンフォルダーは必要です。
* バージョンフォルダー内 --> データの場所を示すサブフォルダーを1つ（データフォルダー）
  * **形式：**`data/`
  * ソースファイルは、データフォルダーにアップロードします。

通常は、API呼び出しなどのプログラム処理により、ファイルをアップロードするたびに日付・バージョン・データの各フォルダーを自動作成します。詳しくは、クラウドサービスのAPIリファレンスをご覧ください：<Anchor target="_blank" href="https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html">AWS</Anchor>、<Anchor target="_blank" href="https://cloud.google.com/storage/docs/reference/libraries">GCS</Anchor>。

</Accordion>

<div id="_success-files" />

<Accordion title="_SUCCESSファイル">

データフォルダーへのアップロードが完了したら、**バージョン**フォルダーに`_SUCCESS`という名前の空ファイルをアップロードします。これにより、処理できる新しいファイルがあることをAppsFlyerに知らせます。通常は、APIスクリプトでこのファイルを自動生成・アップロードします。

**重要：** `_SUCCESS`ファイルは、データフォルダーの外側にある**バージョン**フォルダーにアップロードする必要があります。

\_SUCCESSファイルの命名要件：

* 英字はすべて大文字にする
* 先頭にアンダースコア`(_)`を付ける
* 拡張子を付けない

分割GZIPファイルの場合：

* すべてのパートに対して、`_SUCCESS`ファイルを1つだけアップロードします。
* すべてのパートのアップロードが完了してから、`_SUCCESS`ファイルをアップロードしてください。

</Accordion>

<div id="example-after-uploading-files" />

<Accordion title="ファイルのアップロード後の例">

2日間にわたり、日付・バージョン・データの各フォルダーと`_SUCCESS`ファイルをプログラムで作成してソースファイルをアップロードすると、バケット内は以下のような構成になります。

<Image align="center" alt="dcr_file_structure_after_uploads.png" src="https://files.readme.io/f6e753cdf8389c0b99cad9cbf1a06261473ef87ce6f840a21ab8d9ccea20aed4-11420299723665.png" />

</Accordion>

<div id="working-with-existing-sources" />

## 既存ソースの操作

既存ソースには、以下の操作を行えます。 Data Clean Roomの<strong>［ソース］</strong>タブから操作を開始します。

* [ソース名の編集](/docs/data-clean-room-working-with-sources#editing-the-source-name)
* [ソースの構造の編集](/docs/data-clean-room-working-with-sources#editing-the-source-structure)
* [ソースの削除](/docs/data-clean-room-working-with-sources#deleting-a-source)（レポートで使用されていない場合）

<div id="editing-the-source-name" />

<Accordion title="ソース名の編集">

ソース名を編集する手順：

1. **Data Clean Room**の<strong>［ソース］</strong>タブに移動します。
2. ソース一覧で、編集するソースの行にカーソルを合わせます。
3. 行の右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
4. <strong>［ソースを編集］</strong>ページで名前を変更します。
5. <strong>［保存］</strong>ボタンで新しい名前を保存するか、<strong>［キャンセル］</strong>で変更を取り消します。

</Accordion>

<div id="editing-the-source-structure" />

<Accordion title="ソースの構造の編集">

ソースの構造を編集する手順：

1. **Data Clean Room**の<strong>［ソース］</strong>タブに移動します。
2. ソース一覧で、編集するソースの行にカーソルを合わせます。
3. 行の右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
4. <strong>［ソースを編集］</strong>ページの右側に、分類済みのフィールドが[識別子、ディメンション、指標](/docs/data-clean-room-working-with-sources#3-define-the-source-structure)の各一覧に表示されます。
5. ソースファイルからフィールドを再読み込みしなくても、分類を変更できます。以下の操作を行います。
   1. まず、現在の分類の一覧でフィールドを選択し、<strong>［削除］</strong>ボタンで<strong>［利用可能なフィールド］</strong>一覧に戻します。
   2. 次に、<strong>［利用可能なフィールド］</strong>一覧でそのフィールドを選択し、画面中央のボタンで識別子、ディメンション、指標のいずれかに分類します。
6. 未分類のフィールドを使用するには、ソースの保存場所またはローカルファイルから再読み込みする必要があります。<strong>［利用可能なフィールド］</strong>一覧の下部にある<strong>［フィールドを再読み込み］</strong>リンクから、読み込み元を選択します。
7. AppsFlyerがファイルを分析し、未分類のデータフィールド（列）をすべて<strong>［利用可能なフィールド］</strong>一覧に表示します。
   * 分類済みのフィールドは、画面右側の識別子、ディメンション、指標の各一覧に残ります。
   * 分類済みのフィールドが再読み込みしたファイルにない場合も、対応する一覧には残りますが、エラーアイコンが付きます。
8. 左側の<strong>［利用可能なフィールド］</strong>一覧で1つ以上選択し、画面中央のボタンで識別子、ディメンション、指標に分類します。
9. 必要な変更を行ったら、<strong>［保存］</strong>ボタンで新しい構造を保存するか、<strong>［キャンセル］</strong>で変更を取り消します。

> 🚧 **Important**
>
> **重要**
>
> このソースを使用するレポートにも、新しいソース構造に対応する変更を反映してください。
>
> * 削除、分類解除、分類変更を行ったフィールドは、それを使用するすべてのレポートから自動的に除外されます。
> * 追加・分類したフィールドは、既存レポートには自動で追加されません。レポートの定義を編集して追加する必要があります。

</Accordion>

<div id="deleting-a-source" />

<Accordion title="ソースの削除">

1. **Data Clean Room**の<strong>［ソース］</strong>タブに移動します。
2. ソース一覧で、削除するソースの行にカーソルを合わせます。
3. 行の右側に表示される削除ボタン![delete_button.png](https://files.readme.io/10fbd4d4f09ddb56823a2824629f8bb9362b34c95038b3d9e747ffcde7b30381-24740010666129.png)をクリックします。
4. ダイアログで、ソースの削除を確定します。
   * レポートで使用されているソースは削除できません。該当する場合は、そのソースを使用しているレポートの一覧がメッセージに表示されます。ソースを削除するには、以下のいずれかを行います。
     * そのソースを使用するレポートを削除する
     * そのソースのフィールドを、使用しているレポートの定義から除外する

</Accordion>

<div id="reference" />

## リファレンス

<div id="manually-creating-a-folder-structure" />

<Accordion title="ストレージバケットのフォルダー構成の手動作成 （手動で作成する場合のみ）">

通常は、ソースの作成時にAppsFlyerの自動生成を利用すると、簡単に必要なフォルダー構成を作成できます。手動で作成したい場合は、以下の手順を使用できます。

<div id="create-a-dcr-key-folder" />

#### DCRキーフォルダーの作成

セキュリティを確保するため、バケット直下のDCRキーフォルダーには、アカウントに割り当てられた8文字の英数字の**DCRキー**を名前として使用する必要があります（例：`01bcc5fb`）。 *AppsFlyerアカウントに紐づく他のパスワードやキーとは異なる点に注意してください。*

DCRキーフォルダーは通常、使用するクラウドサービスの管理画面で手動作成します。

**アカウントのDCRキーを取得するには、DCRメインページ上部の［DCRキー］ボタンをクリックします。**

<Image align="center" alt="dcr_key_button.png" src="https://files.readme.io/8d02c129ce45b19b28523419e43ec8227a9179e3bafb2b84c0a523b247061c19-16571022734353.png" />

DCRキーフォルダーを作成すると、バケット内は以下のような構成になります。

<Image align="center" alt="dcr_file_structure_dcr_key_folder.png" src="https://files.readme.io/a57ba8076a2af5ef1f5a8339ac6b24e1ab6f8ff60956013a0a6547320a13072f-16571304308497.png" />

<div id="top-level-input-folder" />

#### 最上位の入力フォルダー

必須ではありませんが、DCRキーフォルダーの直下に、入力用の最上位フォルダーを作成することをおすすめします。 DCRにアップロードするファイル専用のフォルダーです。

通常は、使用するクラウドサービスの管理画面で手動作成します。

* 同じバケットをデータファイルのアップロード（入力）とレポートの受信（出力）の両方に使用する場合は、特にこの構成をおすすめします。
* <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>に従っていれば、任意の名前を指定できます。識別しやすいよう、通常は`input/`という名前にします。

最上位の入力フォルダーを作成すると、バケット内は以下のような構成になります。

<Image align="center" alt="dcr_file_structure_input_folder.png" src="https://files.readme.io/cb7249ee0cbc0b4721c701f7d735c73eb7acc0a2a9e73de102b5a5ec9a6a79fd-16571312292753.png" />

<div id="second-level-folder-for-each-data-source" />

#### データソースごとの第2階層のフォルダー

処理するデータソースファイルは、複数種類を定期的にDCRにアップロードできます。データソースごとに、個別のデータソースフォルダーを割り当てる必要があります。

たとえば、*BI-data.csv*と*CRM-data.gzip*の2ファイルを毎日アップロードする場合は、それぞれにフォルダーを割り当てます。フォルダー名は、たとえば`BI-data/`と`CRM-data/`とします。

データソースフォルダーは通常、使用するクラウドサービスの管理画面で手動作成します。

データソースフォルダーを2つ作成すると、バケット内は以下のような構成になります。

<Image align="center" alt="dcr_file_structure_source_folders.png" src="https://files.readme.io/f4624a213b79978d8ec080551649fae72d04d2f58a78344fc9df74a859881549-16571312297361.png" />

各データソースフォルダーの配下には、ソースを更新するたびに、[日付・バージョン別のサブフォルダー](/docs/data-clean-room-working-with-sources#nested-subfolders-for-each-date-and-version)を作成する必要があります。

</Accordion>

<div data-zendesk-anchors="introduction=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01HPKB2ERNRQG73AFA0X7XEDEF=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB source-format=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A6%81%E4%BB%B6 h_01HPKB2ERPANE0CAXFP9RG5YEH=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A6%81%E4%BB%B6 h_01HPKB2ERPQ787V0PAABP7Q2YY=data-format h_01HPKB2ERPJ5PVQ2QM5XCYZE0D=table-columns h_01HPKB2ERPWZFZN2DSCHWNXKXX=file-format creating-a-source=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HPKB2ERPX2T413N3T93YBBZB=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HPKB2ERPQMT0NKTE5NN40KG4=1-name-the-source h_01HPKB2ERQWDMYBEPDZY17T9PG=2-specify-the-source-location source-locations-in-bigquery=bigquery%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HPKB2ERQ28JQ2CK16RYZ38G6=bigquery%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 source-locations-in-snowflake=snowflake%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HPKB2ERQWFGF8MN8ZYAXWC87=snowflake%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 source-locations-in-cloud-storage-buckets=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HPKB2ERQZT3Y6GNZ2WWWM0M7=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HPKB2ERQ40VTVZA5DGNR907G=3-define-the-source-structure loading-source-fields=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF h_01HPKB2ERQTJPGG68FSEBHVVJA=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF categorize-fields=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E5%88%86%E9%A1%9E h_01HPKB2ERSYCFE1EYTCK550VTK=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E5%88%86%E9%A1%9E h_01HPKB2ERS55YGWY3RMRPR02Y4=4-save-the-source uploading-source-files-to-trigger-report-processing=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%9B%B4%E6%96%B0%E3%81%AB%E3%82%88%E3%82%8B%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%87%A6%E7%90%86%E3%81%AE%E9%96%8B%E5%A7%8B h_01HPKB2ERSCPAPB6WE3354ECW9=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%9B%B4%E6%96%B0%E3%81%AB%E3%82%88%E3%82%8B%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%87%A6%E7%90%86%E3%81%AE%E9%96%8B%E5%A7%8B h_01HPKB2ERSEVBTS3DR2TB6Y1AQ=nested-subfolders-for-each-date-and-version h_01HPKB2ERSJ9KNDK6CEBRQB65C=_success-files h_01HPKB2ERSJKGVE61T6J9HXTCK=example-after-uploading-files working-with-existing-sources=%E6%97%A2%E5%AD%98%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%93%8D%E4%BD%9C h_01HPKB2ERS5PK2P2XTC4ZMPCMC=%E6%97%A2%E5%AD%98%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%93%8D%E4%BD%9C h_01HPKB2ERTC48MGS0BM5SDR6XV=editing-the-source-name h_01HPKB2ERTS6DEQX0KP0EQTGSP=editing-the-source-structure h_01HPKB2ERVGJYJ9KW1RGX24CGV=deleting-a-source reference=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HPKB2ERV1KK3J8YX918GCF3M=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HPKB2ERVZ88MJ35JC66YDPAB=manually-creating-a-folder-structure creating-a-dcr-key-folder=dcr%E3%82%AD%E3%83%BC%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90 h_01HPKB2ERV7MQJ9CK44T92GK2G=dcr%E3%82%AD%E3%83%BC%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90 toplevel-input-folder=%E6%9C%80%E4%B8%8A%E4%BD%8D%E3%81%AE%E5%85%A5%E5%8A%9B%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC h_01HPKB2ERVPG4R9FHWZPQ8TCZQ=%E6%9C%80%E4%B8%8A%E4%BD%8D%E3%81%AE%E5%85%A5%E5%8A%9B%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC secondlevel-folder-for-each-data-source=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%94%E3%81%A8%E3%81%AE%E7%AC%AC2%E9%9A%8E%E5%B1%A4%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC h_01HPKB2ERVVFMP81RE8ATZ6SZ8=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%94%E3%81%A8%E3%81%AE%E7%AC%AC2%E9%9A%8E%E5%B1%A4%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC" />
