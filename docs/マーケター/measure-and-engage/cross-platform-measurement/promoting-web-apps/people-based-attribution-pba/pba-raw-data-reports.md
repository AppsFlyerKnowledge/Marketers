---
title: PBAのローデータレポート
metadata:
  keywords:
    - Data Locker
    - People Based Attribution
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-07-01T07:53:57Z'
  edited_at: '2026-11-18T18:25:45Z'
  id: 360001917778
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360001917778
---
> **概要**：PBAのローデータレポートは、Data Lockerで利用できます。

<div id="pba-raw-data-reports" />

## PBAのローデータレポート

PBAのローデータレポートを使用して、ユーザージャーニーやユーザーの行動を分析できます。

<div id="report-descriptions" />

### レポートの説明

PBAローデータレポートの種類

| ローデータレポートの種類 | 説明 |
| --- | --- |
| <span id="website-visits"></span>[Webサイト訪問](#website-visits-and-website-events) | <ul><li>Webサイトへの訪問を記録します。</li><li>Webサイトへの流入を促すキャンペーンに対する、ユーザーの接触やエンゲージメントを計測できます。</li></ul> |
| <span id="website-events"></span><Anchor target="_blank" href="/marketers/ja/docs/pba-website-attribution-dashboard">Webサイトイベント</Anchor> | <ul><li>サブスクリプションの登録や購入など、Webサイト訪問者の行動が含まれます。</li><li>イベントのアトリビューション先は、過去30日間のうち、直接流入を除く最後のWeb訪問です。</li><li>イベントに関連するアトリビューションパラメータには、メディアソース、メディアチャネル、キャンペーンなどがあります。</li><li>これらのパラメータを活用して、マーケティング施策を最適化できます。</li><li>メディアソース別にユーザーの行動を分析できます。</li><li>これらのフィールドの値は、<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules">PBAのメディアソースアトリビューションルール</Anchor>に従い、アトリビューション先の訪問から決定されます。</li><li>イベントは、特定のページビューではなく、特定のWebサイト訪問に関連付けることを目的としています。</li><li>ユーザーを誘導した流入元やキャンペーンと、そのユーザーが行った操作を把握するために利用してください。</li></ul> |

<div id="raw-data-report-fields" />

## ローデータレポートのフィールド

<div id="website-visits-and-website-events" />

<Accordion title="Webサイト訪問とWebサイトイベント">

<div id="sample-reports" />

#### サンプルレポート

* Webサイトイベント：<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vTAWrfTDOJmY04jkFNd0OJ3TcQgPiybcMkdQF7XLmIt33HV09GFYy7KwsmWN3Z8TT2JhStf3uQHfH2E/pub?gid=1096347999&single=true&output=csv">CSV</Anchor>
* Webサイト訪問：[CSV](https://docs.google.com/spreadsheets/d/e/2PACX-1vTAWrfTDOJmY04jkFNd0OJ3TcQgPiybcMkdQF7XLmIt33HV09GFYy7KwsmWN3Z8TT2JhStf3uQHfH2E/pub?gid=432734495&single=true&output=csv)

ローデータのフィールドの一部には、モバイルアプリユーザーのアトリビューションリンクや、アプリのインストールイベントに由来するデータが入力されます。

[フィールド一覧をCSV形式でダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vQmRBeUQS-xeiv069vIgnfBoJW8Wfl1ojv0rAK-pcOlAzNveG1lqvExVdhWfgCKIpJxczWksUiHjSa3/pub?gid=0&single=true&output=csv)

<div id="field-list-website-visits-and-website-events-report" />

#### Webサイト訪問・Webサイトイベントレポートのフィールド一覧

| フィールド名 | 説明 | 形式 | 例 |
| --- | --- | --- | --- |
| advertising\_id | 広告ID（GAID） | 文字列 | 7fzzz3fa-8bad-46c9-bb03-fffffffffffffffffffffffff |
| af\_web\_id | Web SDKから送信されるCookie ID | 文字列 | 68972980-58f9-4ca6-8743-c0d633364b6d |
| amazon\_aid | Amazon Fire TVの広告ID | 文字列 | df07c7dc-cea7-4a89-b328-810ff5acb15d |
| android\_id | AndroidのデバイスID | 文字列 | 68999980-58f9-4ca6-8743-c0d633364b6d |
| app\_id | 直近にインストールされたアプリのID | 文字列 | id123456789 |
| app\_name | 直近のアプリ名 | 文字列 | My App |
| app\_version | 直近のアプリバージョン | 文字列 | 6.32 |
| appsflyer\_id | AppsFlyer（インストール）ID | 文字列 | 1594825729709-5655157112349378588 |
| attributed\_touch\_time | Webサイト訪問の場合は訪問時のタイムスタンプ、Webサイトイベントの場合はアトリビューション先のWeb訪問のタイムスタンプ | yyyy-mm-dd hh:mm:ss | 9/17/2020 0:09:25 |
| attributed\_touch\_type | タッチポイントの種類です。現在は常にwebsite visitが設定されます。 | 文字列 | web visit |
| bundle\_id | PBAバンドルID | 文字列 | 048db9bf-97r7-4m2f-919b-607b7kk806d0 |
| campaign | Webサイト訪問のアトリビューション情報 | 文字列 | Summer Campaign |
| campaign\_id | Webサイト訪問のアトリビューション情報 | 文字列 | 12343425 |
| city | IPアドレスから判定 | 文字列 | Spring Valley |
| country\_code | IPアドレスから判定 | 文字列 | US |
| customer\_user\_id | カスタマーユーザーID（CUID） | 文字列 | 5a8771ecbb986ABC |
| device\_type | デバイスの種類 | 文字列 | Desktop |
| dma | IPアドレスから判定 | 文字列 | 501 |
| event\_name | Webサイト訪問レポート：常にwebsite visit。 Webサイトイベントレポート：Web SDKが送信したeventName。 | 文字列 | purchase |
| event\_revenue | 購入通貨で表したイベント収益額 | 文字列 | 199.99 |
| event\_revenue\_currency | event\_revenueの3桁の通貨コード | 文字列 | USD, ZAR, EUR |
| event\_revenue\_usd | 米ドルに換算したevent\_revenue | 文字列 | 57.46 |
| event\_source | Web SDKまたはサーバー間通信 | 文字列 | web SDK, S2S |
| event\_time | Webサイト訪問の場合は訪問時刻、Webサイトイベントの場合はイベント発生時刻 | yyyy-mm-dd hh:mm:ss | 9/17/2020 0:09:25 |
| event\_type | 標準イベント、コンバージョンイベント、Webサイト訪問のいずれか | 文字列 | conversion event |
| event\_url | イベントが発生したWebページのURL（Webサイト訪問ではOriginal URLと同じ値） | 文字列 | http://www.brandpit.com/checkout |
| event\_value | Webサイトイベント：JSON形式のイベント値の詳細。 Webサイト訪問：常にnull。 | JSON | `{"sku": "ABC123", “color": "blue", "unit_price":3.99,"currency": "USD"}` |
| idfa | 広告識別子 | 文字列 | A56B9887-FEBA-458C-BEFC-C891F9DF7681 |
| idfv | 広告識別子 | 文字列 | EBC2F523-B1E5-4484-A4C8-ADC32DC7C23D |
| imei | デバイス識別子 | 文字列 | 3532211234 |
| install\_time | 直近のアプリインストール時刻 | yyyy-mm-dd hh:mm:ss | 9/17/2020 0:09:25 |
| ip | 訪問者のIPアドレス | 文字列 | 24.7.104.115 |
| language | ユーザーエージェントから取得 | 文字列 | English |
| media\_channel | Webサイト訪問のアトリビューション情報 | 文字列 | Ad |
| media\_source | Webサイト訪問のアトリビューション情報 | 文字列 | googleadwords\_int |
| media\_type | Webサイト訪問のアトリビューション情報 | 文字列 | Paid |
| oaid | 広告識別子 | 文字列 | df07c7dc-cea7-4a89-b328-810ff5acb15d |
| original\_url | アトリビューション先のWebサイト訪問で、ユーザーをWebサイトにリダイレクトしたURL | 文字列 | https://www.brandpitt.com/signin?utm_source=Googleg&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld |
| platform | プラットフォーム | 文字列 | macOS |
| postal\_code | IPアドレスから判定 | 文字列 | 10977 |
| query\_params | リダイレクト元URLのクエリパラメータ（?以降の部分）例：https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes URLにクエリパラメータがない場合、値はnullになります。 | JSON | `{"c":"summer",af_siteid":"publisher",af_sub1":helloworld",af_keywords":"shoes","utm_source":"Google","utm_campaign":"cool","utm_term":"shoes"}` |
| referrer | アトリビューション先のWebサイト訪問のHTTPドキュメントリファラ | 文字列 | https://www.google.com/ |
| region | IPアドレスから判定 | 文字列 | NA |
| state | IPアドレスから判定 | 文字列 | NY |

</Accordion>

<div id="field-release-notes" />

<Accordion title="フィールドのリリースノート">

| 日付 | レポート | 変更内容 |
| --- | --- | --- |
| 2020-11-18 | Webサイトイベント<br /><br />Webサイト訪問 | レポート名と構造を以下のように変更：<ul><li>Web touchpointsを**Webサイト訪問**に変更</li><li>Web eventsを**Webサイトイベント**に変更</li></ul> |
| 2020-10-04 | Web-to-App | 追加されたフィールド：<ul><li>mobile\_campaign\_id</li><li>web\_campaign\_id</li></ul> |

</Accordion>

<div id="procedures" />

### 操作手順

<div id="setting-up-pba-reports-in-data-locker" />

<Accordion title="Data LockerでのPBAレポートの設定">

* 各日に発生したイベントのPBAレポートは、Data Lockerのh=23フォルダに日次で書き込まれます。
* 過去のデータを遡って書き込むことはできません。

**![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) PBAレポートを有効にするには、アカウント管理者がData Lockerを設定する必要があります。**

1. AppsFlyerのサイドメニューで、**レポート** > **Data Locker**を選択します。
2. People-Based Attributionセクションのすべてのレポートを選択します。
3. <strong>［設定を保存］</strong>をクリックします。

**レポートのダウンロード方法は、**<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">**Data Lockerレポートへのアクセス**</Anchor>**を参照してください。**

**Data Locker**のPBAローデータレポートは、h=23フォルダに格納されます。

例：t=website\_events/dt=2020-11-26/h=23

</Accordion>

<div id="combining-pba-and-mobile-data" />

<Accordion title="PBAデータとモバイルデータの結合">

このデータには、モバイルアプリとWebサイトの両方を利用する可能性が最も高いユーザーが反映されます。

モバイルアプリとWebサイトのデータを結合します。

**方法：**

* <Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">カスタマーユーザーID</Anchor>（CUID）を使用してレポートを結合します。
  * モバイルと<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#identifying-users-using-customer-user-id-cuid">Web</Anchor>で同じCUIDを使用し、CUIDをキーとしてレポートを結合します。
  * そのうえで、CUIDフィールドを使ってレポートを結合してください。
* PBAによるプラットフォーム横断のユーザー識別：
  * PBAは、Webとモバイルのユーザーが同一人物かどうかを判定できます。
  * 同一人物と判定した場合、PBAのWebレポートには、Android広告ID、iOS IDFA、OAID、Amazon広告IDなどのモバイル広告IDに加えて、`appsflyer_id`と`app_name`が含まれます。
  * このモバイル広告IDを使って、モバイルとWebのレポートを結合します。

<div id="use-cases-for-pba-and-mobile" />

#### **PBAデータとモバイルデータの活用例**

モバイルとWebのデータを結合して、プラットフォームやデバイスを横断したユーザーの行動を確認できます。結合したデータで、以下を行えます。

* ブランドのWebサイトやアプリを横断したユーザージャーニーの追跡
* 各プラットフォームでのユーザー行動の分析
* ユーザーエンゲージメントが高いプラットフォームの検討
* コンバージョンが多く発生するプラットフォームの確認
* Webからモバイルへのユーザー誘導施策の効果の計測

</Accordion>

<div id="application-note-downloading-and-combining-data-locker-files" />

<Accordion title="活用手順｜Data Lockerファイルのダウンロードと結合">

PBAのローデータはData Lockerで利用できます。各レポートのデータは、レポートタイプごとのh=23フォルダに、複数の圧縮ファイルとして格納されています。

以下の手順で、次の操作を行います。

* Cyber-Duckなど、S3ファイルをコピーできるツールを使用して、Data Lockerからファイルをコピーします。
* [Q](http://harelba.github.io/q/)を使用して、ファイルを1つのCSVファイルに結合します。

**Data LockerからのPBAデータのコピー**

**事前準備**：

* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#cyberduck">Cyber-Duckをインストールし、設定します。</Anchor>

**Cyber Duckでデータをコピーするには：**

1. Cyberduckを開きます。  
   利用できるデータタイプの一覧が表示されます。

   <Image align="center" alt="Duck_us-en.jpg" src="https://files.readme.io/b8e93ad9423605b3247531d276b9c2d45abd4ea044dde29ee177f4d71b738e9d-360008254377.jpg" />
2. PBAのレポートタイプを**ダブルクリック**し、web\_events、web\_to\_app、web\_touch\_pointsのいずれかを選択します。  
   利用できるレポートの日付一覧が表示されます。
3. 対象の日付を**右クリック**します。
4. **Download to a specific locationを選択し、保存先を指定します。**   
   ファイルがダウンロードされます。
5. 他のレポートタイプのデータをコピーするには、上記の手順を繰り返します。レポートタイプと日付の組み合わせごとに、パソコン上の別々のディレクトリに保存してください。

**CSVファイルの結合：**

**事前準備：**

パソコンに<Anchor target="_blank" href="http://harelba.github.io/q/">Q</Anchor>をインストールします。

**Qを使用してデータを1つのCSVファイルに結合するには**：

1. コマンドラインまたはMacのターミナルで、データのあるディレクトリに移動します。
2. 以下のコマンドを使用して、圧縮ファイルをpbadata.csvという名前の1つのファイルに結合します。  
   注意：~は、パソコン上でQコマンドが配置されているパスまたはホームフォルダを示します。コマンドの実行時に、フルパスの指定が必要になる場合があります。

   ```
   ~q "SELECT * from part*.gz" -d , -H -z -O >pbadata.csv
   ```
3. Excelなどのツールでファイルを開きます。

</Accordion>

<div data-zendesk-anchors="pba-raw-data-reports=pba%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HKW341NVTCP4FY5G4TC94MZY=pba%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 report-descriptions=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E8%AA%AC%E6%98%8E h_01HKW341NVC83ZC3HCH86QBJYG=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E8%AA%AC%E6%98%8E rawdata-report-fields=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01HKW341NVNYM1AGFC8GHV7VR2=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01EQD0FBKE0J71MA9MNETEZAMA=website-visits-and-website-events sample-reports=%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HKW341NVX51NQFAA79BD7MF3=%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 website-visits-events=web%E3%82%B5%E3%82%A4%E3%83%88%E8%A8%AA%E5%95%8Fweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E4%B8%80%E8%A6%A7 field-list-website-visits-and-website-events-report=web%E3%82%B5%E3%82%A4%E3%83%88%E8%A8%AA%E5%95%8Fweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E4%B8%80%E8%A6%A7 h_01J53BGNDSQCCFV1VQA8EV50GR=web%E3%82%B5%E3%82%A4%E3%83%88%E8%A8%AA%E5%95%8Fweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E4%B8%80%E8%A6%A7 h_01HKW341NW43C07KYAN3WCV0WY=field-release-notes procedures=%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 h_01HKW341NWXQ19ZB5QXZK84VMQ=%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 h_01HKW341NXR3MP2T99AAHNH3SG=setting-up-pba-reports-in-data-locker h_01HKW341NX2S093V1Y8YVY45VP=combining-pba-and-mobile-data use-cases-for-pba-and-mobile=pba%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%B4%BB%E7%94%A8%E4%BE%8B h_01HKW341NXTXX4FJ2ZZQFZ2V85=pba%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%B4%BB%E7%94%A8%E4%BE%8B h_01HKW341NX95YBGHZZG8KZC3KX=application-note-downloading-and-combining-data-locker-files" />
