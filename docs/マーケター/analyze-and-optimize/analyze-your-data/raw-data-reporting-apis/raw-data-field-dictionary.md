---
title: ローデータのフィールド一覧
metadata:
  keywords:
    - raw reports
    - facebook rawdata
    - facebook raw data
    - Developers
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2016-03-10T14:37:44Z'
  edited_at: '2026-11-10T19:02:12Z'
  id: 208387843
  locale: ja
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/ja/articles/208387843
---
> **At a glance:** データフィールド一覧（ローデータ仕様）では、各フィールドの内容を説明します。フィールドの意味、形式、利用できる条件の確認にお役立てください。

<div id="overview" />

## 概要

ローデータのフィールド一覧には、AppsFlyerの各種レポートで利用できるローデータのフィールドを掲載しています。 AppsFlyerでローデータのフィールドが追加されるたびに、この表も随時更新されます。

一覧の各列は、以下の内容を示します。

* **フィールドグループ：** 用途に基づくフィールドの分類。**注意**広告収益グループのフィールドは、ローデータレポート内で個別の列として表示されるか、**Event value**の一部として入力されます。
* **名前：**
  * Data LockerおよびPush APIのレポートで使用されるフィールド名。
  * [n]は、番号のみが異なる同種のフィールドが複数あることを表します。例えば、Sub Param [n]はSub Param 1、Sub Param 2、…、Sub Param 5を意味します。 nの範囲は、(n=1-5)のように記載します。
* **フィールド名**：
  * 出力ページおよびPull APIで提供されるレポートのフィールド名。
  * [n]は、番号のみが異なる同種のフィールドが複数あることを表します。例えば、Sub Param [n]はSub Param 1、Sub Param 2、…、Sub Param 5を意味します。 nの範囲は、(n=1-5)のように記載します。
* **データソース**：フィールドの内容の取得元。例：
  * **リンク**：アトリビューションリンク（<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">AppsFlyerのアトリビューションリンクの構造とパラメータ</Anchor>を参照）、または該当する場合はSRNのAPI。
  * **SDK**：アプリ内のSDKで収集。
  * **AF**：AppsFlyerで生成。
  * など。
* **説明**
  * フィールドによっては、UAキャンペーンとリターゲティングキャンペーンなど、イベントが発生した文脈に応じて意味が異なります。
* **形式：** フィールドの型と長さ。
  * **文字列**：文字列の最大長。 1,024文字、または<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#計測リンクのパラメータuaとリターゲティング">こちらに記載されている</Anchor>各フィールドの文字数制限を超えないことを推奨します。
  * **日時：**
    * `yyyy-mm-dd hh:mm:ss`形式の文字列。例：`2019-09-17 00:09:25`。データの表示に使用されるタイムゾーンは、データの取得方法によって以下のように異なります。
      * データ出力ページ：アプリで選択したタイムゾーン。
      * Push API：時刻フィールドで*selected\_time\_zone*を選択するとアプリ固有のタイムゾーン、それ以外はUTC。
      * Master API：デフォルトでは、アプリで選択したタイムゾーン。
      * Data Locker：UTC。
    * CSVファイルの日付フィールドは、yyyy-mm-dd形式です。 CSVファイルをExcelで開くと、日付フィールドはコンピューターの日付と時刻の設定に従って表示されます。表示形式は<Anchor target="_blank" href="https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows">Excel</Anchor>で変更できます。書式が適用される前の値を確認するには、テキストエディターでファイルを開いてください。
    * Push API：
      * UTCのタイムスタンプフィールド：`yyyy-mm-dd hh:mm:ss.sss`形式。 例：`2019-09-17 00:09:25.123`
      * 選択したタイムゾーンのタイムスタンプフィールド：`yyyy-mm-dd hh:mm:ss.sss±th:tm`形式。例：`2019-01-20 04:51:16.000+0000`
  * **列挙型（n文字）**：指定された値のみを格納できるフィールド。例えば、コスト通貨は3文字で、定められた通貨コードのみを指定できます。
  * **列挙型（5文字、真偽値）：** フィールドの値は`TRUE`または`FALSE`です。

<div id="tip" />

> 👍 **ヒント**
>
> * <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRDdd2FKVQ0eISEwGVYyTeF4JD0rlOLnrepz8Nf1R3Kc6o7AESDwXQLOuSB41xN6wIuhmIFlb5b9Gvp/pub?output=xlsx">一覧をダウンロード</Anchor>することもできます。
> * ダウンロードしたCSVには、上記に加えて以下の項目が含まれます。
>   * **AppsFlyerの基本レポートスキーマに含まれるか**：
>     * AppsFlyerのレポートの多くは、共通のスキーマを使用し、同じフィールドで構成されています。
>     * レポートの種類や、アドネットワーク、広告主、デバイスのプラットフォームなどからデータが収集されるかどうかによって、一部のフィールドはnullまたは空欄になります。
>     * BIシステムを設定する際は、特定のレポートで常にnullまたは空欄になるフィールドも含めて、AppsFlyerの基本スキーマの全フィールドを設定することを推奨します。こうしておくと、将来データが利用可能になった際にもスムーズに取り込めます。
>     * 基本レポートスキーマに含まれないフィールドは、特定のレポートにのみ含まれます。例えば、SKANレポートなどです。
>   * **レポートの取得方法**：ダウンロードしたCSVには、各フィールドがPush API、データ出力 / Pull API、Data Lockerで利用できるかどうかが記載されています。**注意**：基本レポートスキーマに含まれるフィールドでも、取得方法によってはレポートに含まれない場合があります。例えば、placementフィールドはAppsFlyerの基本スキーマに含まれますが、Data Locker、Pull API、データ出力ページのレポートでのみ表示され、Push APIでは表示されません。

<div id="attribution::owu00001" />

<div id="field-dictionary" />

## フィールド一覧

以下の表に、利用可能なすべてのローデータフィールドと、それぞれのフィールドグループ、名前、データソース、説明、形式を示します。

| フィールドグループ | 名前 | フィールド名 | データソース | 説明 | 形式 |
| --- | --- | --- | --- | --- | --- |
| <span id="attribution::xde448d77"></span>アトリビューション | ad\_id | Ad id | リンク | 特定の広告に割り当てられた一意の識別子。<ul><li>[af\_ad\_id](#attribution::de448d77)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::b19119e4"></span>アトリビューション | {"ad_id__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、特定の広告に割り当てられた一意の識別子。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="xattribution"></span>アトリビューション | ad\_name | Ad name | リンク | 広告に付けられた、内容を示す名称。<ul><li>[af\_ad](#attribution)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::ce2d519c"></span>アトリビューション | {"ad_name__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、広告の内容を示す名称。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="skan"></span>SKAN | ad\_network\_ad\_id | Ad ID | アドネットワーク | 広告ID | 文字列 |
| <span id="skan::2fb2335a"></span>SKAN | ad\_network\_ad\_name | Ad name | アドネットワーク | 広告名 | 文字列 |
| <span id="skan::5dca70a1"></span>SKAN | ad\_network\_adset\_id | Adset ID | アドネットワーク | 広告セットID | 文字列 |
| <span id="skan::d952fce5"></span>SKAN | ad\_network\_adset\_name | Adset name | アドネットワーク | 広告セット名 | 文字列 |
| <span id="skan::6f93cee6"></span>SKAN | ad\_network\_campaign\_id | Campaign ID | アドネットワーク | アドネットワークからAppsFlyerに送信されたキャンペーンID。 | 文字列 |
| <span id="skan::ccaf995e"></span>SKAN | ad\_network\_campaign\_name | Campaign | アドネットワーク | アドネットワークからAppsFlyerに送信されたキャンペーン名。 | 文字列 |
| <span id="skan::5fe116d5"></span>SKAN | ad\_network\_channel | Channel | アドネットワーク | フィールドはレポートに追加されますが、必ずしも値が入力されるとは限りません。 | 文字列 |
| <span id="skan::5125d426"></span>SKAN | ad\_network\_creative | Creative | アドネットワーク | <ul><li>アドネットワークから提供された補完データに基づく値。</li><li>SKAN 3ではnullになります。</li></ul> | 文字列 |
| <span id="skan::5a2fa279"></span>SKAN | ad\_network\_name | Ad network name | アドネットワーク | アドネットワークからAppsFlyerに送信されたアドネットワーク名。<ul><li>空欄の場合は、アドネットワークが値を入力しなかった、または入力できなかったことを意味します。</li><li>[skad\_ad\_network\_id](#skan::70c7a914)を使用して、アドネットワーク名を特定できます。その際は<Anchor target="_blank" href="/marketers/ja/docs/skan-integrated-partners-list#apple-skadnetwork-ids-of-ad-networks">こちらの表</Anchor>を使用してください。</li></ul> | 文字列 |
| <span id="skan::39724216"></span>SKAN | ad\_network\_source\_app\_id | Ad network source app ID | アドネットワーク | アドネットワークから送信されたパブリッシャーのアプリID。アドネットワークから送信される値で、コストの照合に使用できます。このデータはパブリッシャーのアプリを基準とします。 | 文字列 |
| <span id="skan::11414be7"></span>SKAN | ad\_network\_timestamp | Ad network timestamp | アドネットワーク | アドネットワークがポストバックを受信した時刻。 Google Adsではこのフィールドに値が入力されますが、実際のポストバック受信時刻ではなく、推定インストール時刻が入ります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/get-skan-postback-data-from-google-ads">Google AdsからのSKANポストバックデータの取得</Anchor>を参照してください。 | タイムスタンプ |
| <span id="device-info::e7dfb109"></span>デバイス情報 | ad\_personalization\_enabled | Ad personalization enabled | SDK | Googleがパーソナライズ広告にユーザーレベルのデータを使用することについて、ユーザーが同意したかどうかを示します。同意した場合はtrue、同意していない場合はfalseです。 | 真偽値 |
| <span id="attribution::7ea87d9e"></span>アトリビューション | ad\_placement | Ad placement | リンク | CTVの広告掲載位置が入力されます。 | 文字列 |
| <span id="ad-revenue::a77b252f"></span>広告収益 | ad\_revenue\_ad\_type | Ad revenue ad type | 広告収益SDK | 表示された広告の種類。 | 文字列 |
| <span id="ad-revenue::e2b62d09"></span>広告収益 | ad\_revenue\_custom\_parameters | Ad revenue custom parameters | 広告収益SDK | アプリ内に表示された広告について、広告主が広告収益SDKを通じて指定したカスタムパラメータ。 | 文字列 |
| <span id="attribution::x5954755967"></span>アトリビューション | ad\_type | Ad type | リンク | エンゲージメントにつながった広告の種類。<ul><li>[af\_ad\_type](#attribution::59547559)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="ad-revenue"></span>広告収益 | ad\_unit | Ad unit | 広告収益API | A/Bテスト実施時の広告収益の広告セグメント名。 | 文字列 |
| <span id="device-info::ce4bb08e"></span>デバイス情報 | ad\_user\_data\_enabled | Ad user data enabled | SDK | Googleが計測とパーソナライズ広告にユーザーレベルのデータを使用することについて、ユーザーが同意したかどうかを示します。同意した場合はtrue、同意していない場合はfalseです。 | 真偽値 |
| <span id="attribution::x9b2f9ab6"></span>アトリビューション | adset\_id | Adset id | リンク | キャンペーン内の広告セットを識別する一意のID。<ul><li>[af\_adset\_id](#attribution::9b2f9ab6)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::9964905a"></span>アトリビューション | {"adset_id__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、キャンペーン内の広告セットを識別する一意のID。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::x5209dd66"></span>アトリビューション | adset\_name | Adset name | リンク | キャンペーン内の広告をまとめたグループ。<ul><li>[af\_adset](#attribution::5209dd66)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::f348c026"></span>アトリビューション | {"adset_name__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、キャンペーン内の広告グループ。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info-advertising-id"></span>デバイス情報 | advertising\_id | Advertising ID for Android devices | SDK | <ul><li>ユーザーがリセット可能なデバイスID。GAIDとも呼ばれます。</li><li>CTVでは、RIDAやVIDAなどのCTV IDです。</li></ul> | 文字列 |
| <span id="attribution::929faa8"></span>アトリビューション | advertising\_id\_type | Advertising id type | リンク | <ul><li>ユーザーがリセット可能なデバイスの一意の識別子の種類。</li><li>[advertising\_id\_value](#attribution::be9cb893)フィールドに入力される広告IDの種類を示します。代表的な種類に、IDFA（iOS）やGAID（Android）があります。</li></ul> | 文字列 |
| <span id="attribution::be9cb893"></span>アトリビューション | advertising\_id\_value | Advertising id value | リンク | ユーザーがリセット可能なデバイスの一意の識別子の値。<ul><li>[advertising\_id](#device-info-advertising-id)、[idfa](#device-info::e0372922)、[oaid](#device-info::4afa15f)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution"></span>アトリビューション | af\_ad | Ad | リンク | 広告名 | 文字列 |
| <span id="attribution::de448d77"></span>アトリビューション | af\_ad\_id | Ad ID | リンク | 広告ID | 文字列 / 整数 |
| <span id="attribution::59547559"></span>アトリビューション | af\_ad\_type | Ad type | リンク | <ul><li>例：banner、footer。</li></ul> | 文字列 |
| <span id="attribution::5209dd66"></span>アトリビューション | af\_adset | Adset | リンク | 広告セット名。1つ以上の広告を含むグループを識別します。 | 文字列 |
| <span id="attribution::9b2f9ab6"></span>アトリビューション | af\_adset\_id | Adset ID | リンク | 広告セットID。1つ以上の広告を含むグループを識別します。 | 文字列 |
| <span id="skan::1e316e1d"></span>SKAN | af\_attribution\_flag | AF attribution flag | AF | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#null-conversion-values">SSOT（Single Source of Truth）</Anchor>が有効な場合：trueなら、AppsFlyerとSKANの両方でそのインストールがアトリビューションされています。 falseなら、AppsFlyerではそのインストールがアトリビューションされていません。 [skad\_conversion\_value](#skan::41d3b405)がnullの場合、フラグは<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#null-conversion-values">モデリング</Anchor>に基づいてtrueまたはfalseになります。</li></ul> | 真偽値 |
| <span id="attribution::acbd5bea"></span>アトリビューション | af\_attribution\_lookback | Attribution lookback window | リンク | <ul><li>インストールを特定の広告にアトリビューションできる最大期間。</li><li>UA：クリックのアトリビューションでは、アトリビューションリンクのaf\_click\_lookbackパラメータで設定します。</li><li>リターゲティング：アプリ設定の<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window#リアトリビューション期間の設定方法">リターゲティングのクリックスルールックバック期間</Anchor>で設定します。</li></ul> | 文字 |
| <span id="attribution::reqloopback"></span>アトリビューション | requested\_lookback\_window |  | AF | エンゲージメントURLで指定された、解析前の元の値。クリックまたはインプレッションをコンバージョンにアトリビューションできる期間の判定に使用します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::75430560"></span>アトリビューション | af\_c\_id | Campaign ID | リンク | キャンペーンID | 文字列 |
| <span id="iap::a1f84da0"></span>アプリ内購入 | af\_cancelation\_date\_ms |  | AppsFlyerの購入検証 | キャンセル日。 |  |
| <span id="attribution::1d1e08b5"></span>アトリビューション | af\_channel | Channel | リンク | メディアソースのチャネル。例：GoogleのYouTube、Meta adsのInstagram。 | 動的な列挙型文字列 |
| <span id="attribution::8c179e3b"></span>アトリビューション | af\_cost\_currency | Cost currency | リンク | <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">ISO-4217に準拠した3文字の通貨コード（USD、EUR）</Anchor>。デフォルトはUSDです。 | 文字列 |
| <span id="attribution::8733a05b"></span>アトリビューション | af\_cost\_model | Cost model | リンク | アトリビューションリンクで送信されたコストモデル。 CPC / CPI / CPM / その他。現在、この値にかかわらず、すべてのコストがCPIに基づいて計算されます。 | 文字列 |
| <span id="attribution::5647f309"></span>アトリビューション | af\_cost\_value | Cost value | リンク | コスト通貨での金額。小数点以下4桁まで指定できます。例：320.5095。 | 文字列 |
| <span id="subscription"></span>サブスクリプション | af\_cuids | CUIDs | AppsFlyerの購入検証 | <ul><li>ARSでは、このパラメータにすべてのCUIDを含む配列が格納されます。</li><li>CUIDの配列はデバイスIDにかかわらず表示されます。そのため、複数のデバイスIDで同じCUIDが表示される場合があります。</li></ul> |  |
| <span id="iapsubscription"></span>アプリ内購入・サブスクリプション | af\_discount\_id | Discount ID | AppsFlyerの購入検証 | 初回購入時にユーザーに提示されたオファーID。割引コードがある場合にのみ入力されます。 |  |
| <span id="subscription::83d8905f"></span>サブスクリプション | af\_discount\_type | Discount type | AppsFlyerの購入検証 | ユーザーが利用した割引の種類。指定可能な値：<ul><li>iOS：<ul><li>introductory</li><li>subscription</li></ul></li><li>Android：<ul><li>intro price</li><li>one\_time\_code</li><li>vanity\_code</li></ul></li></ul> |  |
| <span id="attribution::4c444ee7"></span>アトリビューション | af\_engagement\_destination | Engagement destination | AF | 広告のリンク先の種類を示します。**Web**のランディングページ、**モバイル**アプリ（ディープリンクまたはアプリストア経由）、**CTV**、**PC**、**コンソール**などがあります。 | 文字列 |
| <span id="iapsubscription::6b5c7f1f"></span>アプリ内購入・サブスクリプション | af\_environment | Environment | AppsFlyerの購入検証 | データの送信元の環境。productionまたはsandboxです。 |  |
| <span id="subscription::9d10090e"></span>サブスクリプション | af\_expires\_date\_ms | Subscription expiration date |  | 現在のサブスクリプション請求サイクルの有効期限。 |  |
| <span id="attribution::9dd48973"></span>アトリビューション | af\_keywords | Keywords | リンク | ユーザーがオンライン検索で使用した語句。アドネットワークから送信された値。 | 文字列 |
| <span id="iapsubscription::ebbabfd3"></span>アプリ内購入・サブスクリプション | af\_net\_revenue | Net revenue | True Revenue API | すべての調整要因を反映して計算された純収益。 [af\_net\_revenue\_factors](#iapsubscription::398dcab)を参照してください。 |  |
| <span id="iapsubscription::d4d47a47"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_country | Net revenue country | True Revenue API | 課税対象国を示す2文字のISO国コード。<ul><li>例：GB。</li></ul> |  |
| <span id="iapsubscription::398dcab"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_factors | Net revenue factors | True Revenue API | レポートに記載される[af\_net\_revenue](#iapsubscription::ebbabfd3)の金額の算出に反映された、すべての調整要因を示す配列。<ul><li>値の例：[store\_commission](#iapsubscription::bd419a23)。</li></ul> |  |
| <span id="iapsubscription::45acb981"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_postal\_code | Net revenue postal code | True Revenue API | 英字、数字、または両方を含む文字列。<ul><li>例：L4J8E3。</li></ul> |  |
| <span id="iapsubscription::e1bc387a"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_subdivision | Net revenue subdivision | True Revenue API | 国によっては、州などの行政区分が追加される場合があります。 ISO 3166-2の行政区分コードに基づいて処理されます。<ul><li>国コードと行政区分コードが含まれます。</li><li>例：US-CA。</li></ul> |  |
| <span id="iapsubscription::9767b912"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_tax\_exclusive | Net revenue tax exclusive | True Revenue API | <ul><li>trueまたはfalseの真偽値パラメータ。</li><li>falseは、収益総額に税金が含まれていることを意味します。</li><li>trueは、記載された収益総額に税金が別途加算されることを意味します。例えば、米国やカナダでは、表示価格に売上税が含まれていません。</li></ul> |  |
| <span id="iapsubscription::60f8530"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_tax\_name | Net revenue tax name | True Revenue API | 顧客の請求書に記載される、税金の種類を示す名称。<ul><li>例：Sales、VAT、GST。</li></ul> |  |
| <span id="iapsubscription::e9ec3c4c"></span>アプリ内購入・サブスクリプション | af\_net\_revenue\_tax\_rate | Net revenue tax rate | True Revenue API | 徴収される税率を示す、小数点以下4桁までの数値。<ul><li>例：7.25。</li></ul> |  |
| <span id="iapsubscription::ddec7a40"></span>アプリ内購入・サブスクリプション | af\_offer\_id | Offer ID | AppsFlyerの購入検証 | 割引やプロモーションなど、該当する場合に取引に適用されるオファーID。 | 文字列 |
| <span id="iapsubscription::6a1d1d2a"></span>アプリ内購入・サブスクリプション | af\_original\_transaction\_id | Original transaction ID | AppsFlyerの購入検証 | <ul><li>元の取引ID。</li><li>iOSのみ。</li></ul> |  |
| <span id="subscription::b4ee3dae"></span>サブスクリプション | af\_period\_type | Subscription period type | AppsFlyerの購入検証 | <ul><li>サブスクリプションまたはトライアルの期間の種類。</li></ul>指定可能な値：<ul><li>trial、intro、normal。</li></ul> |  |
| <span id="iapsubscription::bb6f0cb2"></span>アプリ内購入・サブスクリプション | af\_product\_id | Product ID | AppsFlyerの購入検証 | サブスクリプションのプロダクトID。 |  |
| <span id="attribution::9067a60e"></span>アトリビューション | af\_prt | Partner | リンク | 代理店の識別子。 SKANでは、値が入力されない場合があります。 | 文字列 |
| <span id="iapsubscription::a48bb9e9"></span>アプリ内購入・サブスクリプション | af\_purchase\_date\_ms | Purchase date | AppsFlyerの購入検証 | 報告されたプロダクトIDのアプリ内イベントの購入日。 |  |
| <span id="iapsubscription::a56bb9e9"></span>アプリ内購入 | af\_purchase\_option\_id | Purchase option ID | AppsFlyerの購入検証 | 取引に関連付けられた購入オプションID。 | 文字列 |
| <span id="iapsubscription::a49872e9"></span>アプリ内購入 | af\_purchase\_option\_type | Purchase option type | AppsFlyerの購入検証 | 取引の購入オプションの種類。指定可能な値（Android）：buy、rent。 | 文字列 |
| <span id="iap"></span>アプリ内購入 | af\_purchase\_state | Purchase state | AppsFlyerの購入検証 | 指定可能な値：<ul><li>Purchased</li><li>Canceled</li><li>Pending</li></ul> |  |
| <span id="iapsubscription::4d962f68"></span>アプリ内購入・サブスクリプション | af\_purchase\_token | Purchase token | AppsFlyerの購入検証 | <ul><li>取引の購入トークン。</li><li>Androidのみ。</li></ul> |  |
| <span id="iapsubscription::b0119997"></span>アプリ内購入・サブスクリプション | af\_reason | Reason | AppsFlyerの購入検証 | キャンセルまたは解約に関するイベントでは、ユーザーが解約またはキャンセルした理由。指定可能な値：<ul><li>iOS：<ul><li>cancel\_intent</li><li>billing\_issue</li><li>declined\_price\_increase</li><li>product\_unavailable</li></ul></li><li>Android：<ul><li>I don't use this service enough</li><li>Technical issues</li><li>Cost-related reasons</li><li>I found a better app</li><li>Other</li></ul></li><li>サブスクリプション再開イベントでは、ユーザーがサブスクリプションを再開した理由。指定可能な値：Android：paused and resumed<br />disabled and enabled auto-renew</li><li>返金に関するイベントでは、ユーザーへの返金理由。指定可能な値：iOS：1：アプリに関する問題<br />0：その他の理由</li></ul> |  |
| <span id="attribution::15cc3657"></span>アトリビューション | af\_reengagement\_window | Reengagement window | リンク | リターゲティング：イベントがリターゲティングキャンペーンにアトリビューションされる期間。<ul><li>注意：リターゲティングキャンペーンでは、このフィールドに値は入力されません。</li></ul> | 文字列 |
| <span id="iapsubscription::d5fc1fe4"></span>アプリ内購入・サブスクリプション | af\_refunded\_transaction\_ids | Refund ransaction ID | AppsFlyerの購入検証 | <ul><li>返金されたすべての取引IDを含む配列。</li><li>iOSのみ。</li></ul> |  |
| <span id="attribution::e9b53459"></span>アトリビューション | af\_siteid | Site ID | リンク | パブリッシャーID。 | 文字列 |
| <span id="iapsubscription::22a14b24"></span>アプリ内購入・サブスクリプション | af\_store | Store | AppsFlyerの購入検証 | サブスクリプション商品を購入したアプリストア。 |  |
| <span id="attribution::eaeca85c"></span>アトリビューション | af\_sub[n] (n=1-5) | Sub param [n] | リンク | 広告主がアトリビューションリンクに入力したパラメータ。 | 文字列 |
| <span id="attribution::9fdff16d"></span>アトリビューション | af\_sub\_siteid | Sub site ID | リンク | サブパブリッシャーID。 | 文字列 |
| <span id="subscription::6f140cd3"></span>サブスクリプション | af\_subscription\_ownership\_type | Subscription ownership type | AppsFlyerの購入検証 | FAMILY\_SHAREDは、ユーザーがファミリー共有を通じてアクセスできることを意味します。 PURCHASEDは、支払いを行うユーザー本人が購入したことを意味します。 |  |
| <span id="iapsubscription::4571d5da"></span>アプリ内購入・サブスクリプション | af\_transaction\_id | Transaction ID | AppsFlyerの購入検証 | <ul><li>取引ID。</li><li>iOSのみ。</li></ul> |  |
| <span id="attribution::x9067a60e"></span>アトリビューション | agency | Agency | リンク | 代理店の識別子。<ul><li>[af\_prt](#attribution::9067a60e)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::ba8e1da9"></span>アトリビューション | {"agency__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる代理店の識別子。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::a9ae30bc"></span>デバイス情報 | amazon\_aid | Amazon Fire ID | SDK | Amazonデバイスでユーザーがリセット可能な広告ID。 | 文字列 |
| <span id="device-info::3a055021"></span>デバイス情報 | android\_id | Android ID | SDK | 固定のデバイスID。 | 文字列 |
| <span id="attribution::fbb2666c"></span>アトリビューション | app\_group\_id | App group ID | AF | クロスプラットフォームのアトリビューション用OneLinkテンプレートに関連付けられたアプリ。 | 文字列 |
| <span id="app"></span>アプリ | app\_id | App ID | SDK | AppsFlyer内でアプリを識別する一意のID。例：<ul><li>iOS：id123456789。</li><li>Android：com.appsflyer.referrersender。</li></ul> | 文字列 |
| <span id="app::38720e5d"></span>アプリ | app\_name | App name | SDK | 公開アプリストアおよびHQ1に表示されるアプリの正式名称。ユーザー向けに表示される値であり、内部識別子やバンドル識別子とは異なる場合があります。表示およびレポートに使用されます。<ul><li>広告主が設定します。</li></ul> | 文字列 |
| <span id="attribution::b4bcbe76"></span>アトリビューション | app\_store\_id | App store ID | AF | アプリストアに表示されるアプリID。 | 文字列 |
| <span id="app::5a1697f1"></span>アプリ | app\_type | App type | App Clip | 値：<ul><li>app\_clip、full\_app。</li></ul> | 文字列 |
| <span id="app::f992fbe9"></span>アプリ | app\_version | App version | SDK | 広告主のSDKまたはAppsFlyerのS2S APIを通じて送信された、広告主のアプリのバージョン。<ul><li>広告主が設定します。</li></ul> | 文字 |
| <span id="app::avc00001"></span>アプリ | app\_version\_\_conversion | App Version at Conversion | SDK | 広告主のSDKまたはAppsFlyerのS2S APIを通じて送信された、コンバージョン発生時の広告主のアプリのバージョン。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::98b3ecc7"></span>デバイス情報 | appsflyer\_id | AppsFlyer ID | SDK | <ul><li>アプリがデバイスにインストールされたときに、SDKが生成する一意のID。 LTVに基づくアプリ内イベントのアトリビューション、コンバージョンデータの取得、アプリ内イベントの関連付けに使用されます。</li><li>アプリを削除して再インストールすると、新しいIDが生成されます。 iCloudバックアップからのアプリの復元は、インストールとして扱われません。</li><li>CTVでは、custom\_device\_id（広告主が管理するデバイスID）が入力されます。</li></ul> | 文字列 |
| <span id="device-info"></span>デバイス情報 | appsflyer\_id\_type | AppsFlyer ID Type | SDK | モバイルSDKやWeb SDKなど、[appsflyer\_id\_value](#device-info::b482a05)の取得元を示します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::b482a05"></span>デバイス情報 | appsflyer\_id\_value | AppsFlyer ID Value | SDK | モバイルアプリのインストールまたはWebセッションという単位を表す、プラットフォームごとの識別子。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::5aed5231"></span>デバイス情報 | referring\_appsflyer\_id\_type | Referring AppsFlyer ID Type | SDK | <ul><li>関連するreferring\_appsflyer\_id\_valueフィールドの型。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::63466612"></span>デバイス情報 | referring\_appsflyer\_id\_value | Referring AppsFlyer ID Value | SDK | <ul><li>複数プラットフォームにまたがる計測をサポートするため、直前のコンテキストから引き渡されたAppsFlyer IDの値。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::dd85d811"></span>デバイス情報 | att | ATT | SDK | <ul><li>ATT（att\_statusとも呼ばれます）はiOS 14以降で利用可能です。<Anchor target="_blank" href="https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/">ATTrackingManager</Anchor>の戻り値、S2Sで送信された値、AppsFlyerが判定した値のいずれかが入力されます。</li><li>ATTの<Anchor target="_blank" href="/marketers/ja/docs/att-implications-ios-14-and-deprecation-of-lat">値</Anchor>は、not\_determined、restricted、denied、authorized、af\_unknown、af\_authorized、af\_unavailableのいずれかです。</li></ul> | 文字列 |
| <span id="attribution::46498f6f"></span>アトリビューション | attributed\_touch\_time | Attributed touch time | AF | <ul><li>UA：アトリビューション対象のタッチが発生した時刻。</li><li>リターゲティング：アトリビューション対象のエンゲージメントが発生した時刻。</li></ul> | 日時 |
| <span id="attribution::65deebe6"></span>アトリビューション | attributed\_touch\_type | Attributed touch type | AF | エンゲージメントの種類を示します。エンゲージメントがインストールと照合された後に、AppsFlyerが設定します。<ul><li>UA：指定可能な値はclick、download、impression、pre-install。</li><li>リターゲティング：click、impression。</li></ul> | 列挙型 |
| <span id="protect360"></span>Protect360 | blocked\_reason | Blocked reason | AF | Protect360：インストールがブロックされた理由。例：install\_hijacking、bots。 | 文字列 |
| <span id="protect360::e47c57b1"></span>Protect360 | blocked\_reason\_rule | Blocked reason rule (deprecated) | AF | 廃止済み | 文字列 |
| <span id="protect360::ecb2f1e5"></span>Protect360 | blocked\_reason\_value | Blocked reason value | AF | Protect360：ブロックに関する追加情報。例：サイトID、検証ルール名。 | 文字列 |
| <span id="protect360::e5842829"></span>Protect360 | blocked\_sub\_reason | Blocked sub reason | AF | Protect360：インストールのブロック理由をさらに詳しく分類したもの。例：理由：install\_hijacking。詳細な理由：referer hijack、CTIT\_anomalies、validation\_rules。 | 文字列 |
| <span id="app::d66d86c7"></span>アプリ | bundle\_id | Bundle ID | SDK | <Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">iOS：単一のアプリまたはアプリグループを照合するための識別子（Apple DeveloperのバンドルIDを参照</Anchor>）。<ul><li>Android：アプリID。</li><li>注意：このフィールドはAppsFlyerのPBAとは関係ありません。</li></ul> | 文字列 |
| <span id="attribution::274e74d5"></span>アトリビューション | campaign | Campaign | リンク | キャンペーン名。 | 文字列 |
| <span id="attribution::x75430560"></span>アトリビューション | campaign\_id | Campaign id | リンク | 特定の広告キャンペーンを識別する一意のID。<ul><li>[af\_c\_id](#attribution::75430560)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::f8b1a2e"></span>アトリビューション | {"campaign_id__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、特定の広告キャンペーンを識別する一意のID。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::x274e74d5"></span>アトリビューション | campaign\_name | Campaign name | リンク | 広告キャンペーンの内容を示す名称。<ul><li>[campaign](#attribution::274e74d5)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::64d77c36"></span>アトリビューション | {"campaign_name__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、広告キャンペーンの内容を示す名称。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::1ce994b8"></span>アトリビューション | campaign\_type | Campaign type | AF | ユーザーの流入元：<ul><li>AppsFlyerによるキャンペーンの目的の分類。</li><li>UA</li><li>Organic</li><li>Retargeting</li><li>Unknown（1）</li></ul>（1）どのメディアソースにもアトリビューションされていないアプリ内イベント / セッション。または、プライバシーポリシーやGDPRに基づく要求によりデータが削除されています。 | 文字列 |
| <span id="attribution::d8d5132b"></span>アトリビューション | campaign\_type | Campaign type |  | ユーザー獲得、リターゲティング、その他のいずれのキャンペーンかを示します。 | 文字列 |
| <span id="attribution::76ae00fe"></span>アトリビューション | campaign\_type\_\_assist\_3 |  | AF | 3番目のアシストアトリビューションに含まれる、AppsFlyerによるキャンペーンの目的の分類。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::5ba059c9"></span>デバイス情報 | carrier | Carrier | SDK | Androidの<Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getSimCarrierIdName()">getSimCarrierIdName()</Anchor>から取得される通信事業者名。<Anchor target="_blank" href="https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/assets/carrier_list.textpb">通信事業者のマッピング</Anchor>も参照してください。 | 文字列 |
| <span id="attribution::x1d1e08b5"></span>アトリビューション | channel | Channel | リンク | メディアソースのチャネル。<ul><li>[af\_channel](#attribution::1d1e08b5)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::760ee8ed"></span>アトリビューション | {"channel__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれるメディアソースのチャネル。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-location"></span>デバイスの位置情報 | city | City | AF | デバイスが所在する都市。通常は都市名ですが、より詳細な地区や区などが入力される場合もあります。 | 文字列 |
| <span id="device-location::ctc00001"></span>デバイスの位置情報 | city\_\_conversion | City at Conversion | AF | コンバージョン発生時にデバイスが所在していた都市。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::cit00001"></span>アトリビューション | click\_id\_type | Click ID Type | リンク | ネットワークのクリックIDの種類。クリックIDは、広告のクリックURLに付加される一意の英数字の識別子です。クリックを発生させた広告、キャンペーン、キーワードを特定することで、正確なアトリビューションを可能にします。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::civ00001"></span>アトリビューション | click\_id\_value | Click ID Value | リンク | 遷移先URLに含まれる実際のクリックIDの値。シグナルの送信や、パートナーAPIを通じたキャンペーン階層全体の特定に使用します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-location::11aea02f"></span>デバイスの位置情報 | continent | Continent | AF | 大陸名を示す2文字の略称。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::f1c497c7"></span>アトリビューション | contributor[n]\_af\_prt(n=1-3) | Contributor[n] partner | AF | 代理店またはPMD。常に小文字に変換されます。 | 文字列 |
| <span id="attribution::860c6c0d"></span>アトリビューション | contributor[n]\_campaign(n=1-3) | Contributor[n] campaign | AF | アシストしたキャンペーン。 | 文字列 |
| <span id="attribution::860c6c0d-2"></span>アトリビューション | contributor[n]\_engagement\_type (n=1-3) | Contributor[n] engagement type | AF | 指定可能な値：<ul><li>preload、click\_to\_download、click\_to\_app、engaged\_click、engaged\_view、view、listening、click\_unspecified、impression\_unspecified。</li></ul> | 列挙型 |
| <span id="attribution::daff87fa"></span>アトリビューション | contributor[n]\_match\_type(n=1-3) | Contributor[n] match type | AF | 指定可能な値は、match typeと同じです。 | 文字列 |
| <span id="attribution::78fcf7ca"></span>アトリビューション | contributor[n]\_media\_source(n=1-3) | Contributor[n] media source | AF | アシストしたメディアソース。 | 文字列 |
| <span id="attribution::d7d270cf"></span>アトリビューション | contributor[n]\_touch\_time(n=1-3) | Contributor[n] touch time | AF | アシストしたタッチの発生時刻。 | 日時 |
| <span id="attribution::43d06f64"></span>アトリビューション | contributor[n]\_touch\_type(n=1-3) | Contributor[n] touch type | AF | 指定可能な値：<ul><li>click、impression。</li></ul> | 列挙型 |
| <span id="attribution::afacec40"></span>アトリビューション | contributor\_[n]\_engagement\_type | Contributor[n] engagement type | AF | アシストしたエンゲージメントの種類。 | 列挙型 |
| <span id="attribution::942d31ab"></span>アトリビューション | conversion\_name | Conversion Name | AF | ユーザーの行動に基づいてAppsFlyerのシステム内で生成されたコンバージョンの名前。 [conversion\_type](#attribution::40c20c30)に関連するフィールドです。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::40c20c30"></span>アトリビューション | conversion\_type | Conversion type | AF | コンバージョンの種類：<ul><li>ユーザーの行動に基づいてAppsFlyerのシステム内で記録されたコンバージョンの種類。[conversion\_name](#attribution::942d31ab)に関連します。</li><li>Install</li><li>Reinstall（1）</li><li>Re-engagement</li><li>Unknown（2）</li></ul>（1）[conversion\_type](#attribution::40c20c30)=reinstallかつ[campaign\_type](#attribution::d8d5132b)=retargetingは、[retargeting\_conversion\_type](#attribution::eecda2a2)=re-attributionに相当します。<br /><br />（2）どのメディアソースにもアトリビューションされていないアプリ内イベント / セッション。 | 文字列 |
| <span id="attribution::x8c179e3b"></span>アトリビューション | cost\_currency | Cost currency | リンク | コストの通貨。[cost\_value](#attribution::x5647f309)を参照してください。<ul><li>[af\_cost\_currency](#attribution::8c179e3b)と同じです。</li></ul> | 文字列 |
| <span id="attribution::x8733a05b"></span>アトリビューション | cost\_model | Cost model | リンク | 広告の課金モデル（CPC、CPMなど）。<ul><li>[af\_cost\_model](#attribution::8733a05b)と同じです。</li></ul> | 文字列 |
| <span id="attribution::x5647f309"></span>アトリビューション | cost\_value | Cost value | リンク | キャンペーンに関連するコスト。[cost\_model](#attribution::x8733a05b)および[cost\_currency](#attribution::x8c179e3b)を参照してください。<ul><li>[af\_cost\_value](#attribution::5647f309)と同じです。</li></ul> | 金額 |
| <span id="device-location::4a3ca194"></span>デバイスの位置情報 | country\_code | Country code | AF | <ul><li><Anchor target="_blank" href="https://www.iso.org/iso-3166-country-codes.html">ISO 3166（alpha-2）</Anchor>に基づく国コード。例：US、CN。</li><li>英国のコードには、GBではなくUKを使用します。</li></ul> | 列挙型 |
| <span id="device-location::ccc00001"></span>デバイスの位置情報 | country\_code\_\_conversion | Country Code at Conversion | AF | コンバージョン発生時の、ISO 3166（alpha-2）に基づく国コード。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="monetary"></span>金額 | currency\_customer | Currency Customer | 該当なし | 広告主が選択した通貨。[revenue\_value\_customer](#monetary::1248941c)を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="monetary::rco00001"></span>金額 | revenue\_currency\_original | Revenue Currency (Original) | SDK | イベントで送信された元の収益の通貨。 [revenue\_value\_original](#monetary::rvo00001)を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::36c62977"></span>アトリビューション | custom\_data | Custom data | SDK | 広告主がSDKまたはS2Sで設定するデータ。主に外部サービスやAudiencesなどとの連携に使用します。 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">Android</Anchor>および<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">iOS</Anchor>を参照してください。<br /><br />**注意：** ASCII以外の文字を含む`custom_data`の値（韓国語、中国語、ヘブライ語、アクセント付き文字、絵文字など）は、SDKとS2Sのどちらで送信されたイベントでも、元の文字ではなくUnicodeエスケープシーケンス（`\uXXXX`）として保存・配信されます。これはJSONの標準的な有効なエスケープ処理であり、データは失われません。フィールドをJSONとして解析すると、元の値を復元できます。 | 文字列 \| オブジェクト |
| <span id="attribution::dc3d05d"></span>アトリビューション | custom\_dimension | Custom dimension | SDK | AppsFlyerが今後使用するために予約されています。 | 文字列 |
| <span id="device-info::40b02bb7"></span>デバイス情報 | customer\_user\_id | Customer user ID | SDK | 顧客ユーザーID（CUID）は、ユーザーを識別する一意のIDです。通常、ユーザー登録時にアプリ所有者が生成・設定します。 CUIDを使用すると、アプリ所有者は異なるデバイスにまたがるユーザージャーニーを追跡できます。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 \| 整数 |
| <span id="device-info::8be2aaee"></span>デバイス情報 | customer\_user\_id | Customer user ID | SDK | アプリ所有者が設定する、アプリユーザーの一意のID。 | 文字列 \| 整数 |
| <span id="device-info::ed856308"></span>デバイス情報 | deeplink\_url | Deeplink URL | SDK | ディープリンク先となる、アプリ内の画面や処理へのパス。ディープリンクおよび遅延ディープリンクに使用します。  <br />アトリビューションリンクのaf\_dpの値が入ります。 | 文字列 |
| <span id="protect360::8cb25250"></span>Protect360 | detection\_date | Detection date | AF | ポストアトリビューション不正が検出された日付。 | 文字列 |
| <span id="protect360::detstate"></span>Protect360 | protect\_detection\_state | Protect Detection State | AF | <ul><li>エンゲージメント、コンバージョン、エンドユーザーイベントなどにProtect360が割り当てた不正検知の結果。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::1fd8f0c4"></span>デバイス情報 | device\_category | Device category | 送信されたuser\_agent。 | <ul><li>デバイスのカテゴリ（MOBILE\_PHONE、TVなど）。</li><li>使用されたデバイスの種類：tablet、mobile\_phone、desktop、tv、set\_top\_box、games\_console、media\_player、unknown\_device\_category。AppsFlyerがデバイスのユーザーエージェントを検出できない場合、unknown\_device\_categoryが出力されます。これは、AppsFlyerがデバイスの特性の識別を試みたものの、既知のカテゴリに分類できなかったことを示します。</li></ul> | 文字列 |
| <span id="device-info::dfd9504e"></span>デバイス情報 | device\_download\_time | Device download Time | SDK | デバイスの<Anchor target="_blank" href="https://developer.android.com/reference/android/content/pm/PackageInfo#firstInstallTime">Android</Anchor> / <Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=occ">iOS</Anchor>の時計に基づくアプリのダウンロード完了時刻を、UTCに変換した値。常にUTCで表示されます。  <br />形式：yyyy-mm-dd hh:mm:ss.sss。 | 日時 |
| <span id="device-info::4a5568db"></span>デバイス情報 | device\_id\_type | Device ID type | SDK | CTVでは、CTVプラットフォームのIDの種類が入力されます。例えば、Rokuの場合はRIDAです。 | 列挙型 |
| <span id="device-info::716c46bf"></span>デバイス情報 | device\_model | Device model | SDK | デバイスの製品モデル名。例：xiaomi::Redmior iPhone7。 | 文字列 |
| <span id="device-info::2be6278"></span>デバイス情報 | device\_type | Device Type | SDK | デバイスの製品モデル名。<ul><li>［2022年2月2日以降、このフィールドに値は入力されません］</li><li>代わりに、同様の値が入力されるDevice modelを使用してください。</li><li>例：<ul><li>Device model：xiaomi::Redmi Note 8。</li><li>Device type：xiaomi-Redmi Note 8。</li><li>Device model：iPhone7。</li><li>Device type：iPhone 7。</li></ul></li></ul> | 文字列 |
| <span id="skan::d5ea0b47"></span>SKAN | did\_win |  | iOS | インストールへの<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">貢献とアトリビューション</Anchor>を区別するために使用します。<ul><li>trueの場合、インストールの獲得元として、そのキャンペーンがアトリビューションされています。</li><li>falseの場合、インストールへの貢献は認められますが、SKANのダッシュボードやレポートには含まれません。</li><li>nullの場合、<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">iOSまたはSKAdNetworkのバージョンが古い</Anchor>ため、iOSでフィールドに値が入力されていません。</li></ul> | 真偽値 |
| <span id="device-location::e6a26925"></span>デバイスの位置情報 | dma | DMA | AF | 指定マーケットエリア（DMA）、または地理的エリア。 <Anchor target="_blank" href="https://www.nielsen.com/us/en/solutions/nielsen-global-connect/">Nielsen社</Anchor>が定義しています。<Anchor target="_blank" href="/marketers/ja/docs/determine-user-location">ユーザーの位置情報の判定</Anchor>。 | 文字列 |
| <span id="device-location::dmac0001"></span>デバイスの位置情報 | dma\_\_conversion | DMA at Conversion | AF | コンバージョン発生時の指定マーケットエリア。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="lifetime-value-events"></span>LTVイベント | end\_user\_event\_type | End User Event Type | 該当なし | エンドユーザーイベントの種類を示します。現在の値には、ユーザーの操作によるアプリ内イベントを表す「IN\_APP」、アプリ起動に伴うセッションを表す「SESSION」、アプリのアンインストールイベントを表す「UNINSTALL」があります。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 列挙型 |
| <span id="attribution::8aab1f4d"></span>アトリビューション | engagement\_destination | Engagement Destination | AF | 広告のリンク先のplatform\_group。例えば、WebのランディングページはWEBSITE、ディープリンクまたはアプリストア経由のモバイルアプリはMOBILEです。リンク先が不明または未指定の場合は、空欄になることがあります。 |  |
| <span id="attribution::engcat"></span>アトリビューション | engagement\_category | Engagement Category | AF | ユーザーの広告への反応を大きく分類したもの。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::isintegrated"></span>アトリビューション | is\_integrated | Is Integrated | AF | メディアソースが連携済みかどうかを示します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 真偽値 |
| <span id="attribution::8cea583a"></span>アトリビューション | engagement\_subtype | Engagement Subtype | AF | ユーザーの広告への具体的な反応。[engagement\_type](#event)よりも詳細な分類です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::f7713604"></span>アトリビューション | {"engagement_subtype__assist_[n]"} (n=1-3) |  | AF | ユーザーの広告への具体的な反応。[engagement\_type](#event)よりも詳細な分類です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="event"></span>アトリビューション | engagement\_type | Engagement type | AF | <ul><li>ユーザーの広告への具体的な反応。engagement\_categoryよりも詳細な分類です。</li></ul>指定可能な値：<ul><li>preload、click\_to\_download、click\_to\_app、engaged\_click、engaged\_view、view、listening、click\_unspecified、impression\_unspecified。</li></ul> | 文字列 |
| <span id="attribution::18bbe871"></span>アトリビューション | {"engagement_type__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、ユーザーの広告への具体的な反応。engagement\_categoryよりも詳細な分類です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="event::13df6252"></span>イベント | event\_name | Event name | AF / SDK | <ul><li>アトリビューションイベントの種類、またはアプリから送信されたアプリ内イベント名。アトリビューションイベントの種類の例：install、re-engagementなど。</li><li>Data Lockerのリターゲティングレポートでは、イベント名のretargetingがリエンゲージメント、installがリアトリビューションを意味します。 SKANレポートでは、AppsFlyerで設定したアプリ内イベント名です。</li><li>SKANのSRNレポートでは、Meta adsで設定したアプリ内イベント名です。</li></ul> | 文字列 |
| <span id="event::2f7f426"></span>イベント | event\_revenue | Event revenue | SDK | <ul><li>Event Revenue Currencyの通貨で表した収益額。</li><li>-1,000,000米ドル～+1,000,000米ドル（または他通貨での相当額）の範囲を超える金額は、ローデータレポートには表示されますが、集計レポートには表示されません。</li></ul> | 文字列 |
| <span id="skan::eb2c0d57"></span>SKAN | event\_revenue | Event revenue | AF | 計算式：［特定のイベントの米ドル換算額の合計］ / ［特定の日に発生したイベント数］。 | 浮動小数点数 |
| <span id="event::78cfad98"></span>イベント | event\_revenue\_currency | Event revenue currency | SDK | SDKに送信されたイベント収益の通貨コード。 | 文字列 |
| <span id="event::f6999087"></span>イベント | event\_revenue\_usd* | Event revenue USD | AF | <ul><li>収益額。使用するレポート取得ツールによって通貨が異なります。</li><li>preferredまたはselectedは、アプリ設定で指定したアプリ固有の通貨を意味します。</li><li>Data Locker：常にUSD。</li><li>出力ページ：選択した通貨。</li><li>Pull API：USD、または&currency=preferredで指定した通貨を選択可能。</li><li>Push API：USDと選択した通貨の両方のフィールドが常に含まれます。</li></ul> | 文字列 \| 小数 |
| <span id="event::6b26cc93"></span>イベント | event\_revenue\_xxx | Event revenue selected currency |  | <ul><li>収益額。使用するレポート取得ツールによって通貨が異なります。</li><li>preferredまたはselectedは、アプリ設定で指定したアプリ固有の通貨を意味します。</li><li>Data Locker：常にUSD。</li><li>出力ページ：選択した通貨。</li><li>Pull API：USD、または&currency=preferredで指定した通貨を選択可能。</li><li>Push API：USDと選択した通貨の両方のフィールドが常に含まれます。</li></ul> | 文字列 |
| <span id="attribution::eb80c5ea"></span>アトリビューション | event\_source | Event source | AF | 指定可能な値は、エンゲージメントの種類によって異なります。<ul><li>**クリック**：<ul><li>`s2s`（リンクにredirect=falseが指定されている場合）。</li><li>それ以外は`sdk`。</li></ul></li><li>**インプレッション**：<ul><li>`af_ua`または`af_ip`がある場合は`s2s`。</li><li>それ以外は`unknown`。</li></ul></li><li>**クロスプラットフォームのインプレッション**：<ul><li>値なし。</li></ul></li></ul> | 列挙型 |
| <span id="event-2"></span>イベント | event\_time | Event time | ポストバック | イベント発生時刻を1時間単位で切り捨てた値。 | 日時 |
| <span id="event::b3d24688"></span>イベント | event\_time | Event time | SDK | <ul><li>イベントが発生した時刻。</li><li>イベントが発生した時刻。</li></ul> | 日時 |
| <span id="event::isfirstevent"></span>イベント | is\_first\_event |  | AF | <ul><li>コンバージョン後に、ユーザーが該当のアプリ内イベントを初めて実行したことを示します。この指標を時間の経過に沿って累積することで、特定のアプリ内イベントを実行したユニークユーザー数を計測できます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 真偽値 |
| <span id="event::isattributed"></span>イベント | is\_attributed |  | AF | <ul><li>エンドユーザーイベントがアトリビューションレコードに関連付けられているかどうかを示します。イベントがアトリビューションレコード（オーガニックまたは非オーガニック）に関連付けられている場合はtrueです。アトリビューションレコードがない場合（GDPRに基づく削除、期限切れ、その他の理由で利用できない場合など）はfalseです。これらのイベントはオーガニックとして扱われます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 真偽値 |
| <span id="event::devevttime"></span>イベント | device\_event\_time | Device Event Time | AF | イベントが生成されSDKのキャッシュに追加されたときに記録される、デバイス側のイベントタイムスタンプ（`af_timestamp`）。 AppsFlyer SDKは、Unixエポックからの経過時間をミリ秒で送信します。 Androidでは`System.currentTimeMillis()`、iOSでは同等のシステムAPIを使用して生成されます。サーバー側で値が正規化され、GMTのタイムスタンプとして保存されます。注意：クライアント側の時刻のため、デバイスの時計の誤りや意図的な変更の可能性があり、完全には信頼できません。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | タイムスタンプ |
| <span id="event::origevttime"></span>イベント | original\_event\_time | Original Event Time | AF | カットオフ処理が適用される前の、元のイベント発生時刻。大幅に遅延したイベントに関連します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | タイムスタンプ |
| <span id="event::556034db"></span>イベント | {"event_time__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれるイベントの発生時刻。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | タイムスタンプ |
| <span id="event::55b76d8f"></span>イベント | event\_time\_\_attribution |  | AF | アトリビューション（エンゲージメント）イベントの発生時刻。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | タイムスタンプ |
| <span id="time"></span>時刻 | event\_time\_\_conversion |  | 該当なし | イベント（コンバージョン、アトリビューション、セッション、アプリ内イベント）のタイムスタンプ。注意：[event\_time\_\_conversion](#time)は、コンテキストに応じた別名です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 日時 |
| <span id="event::94d6064c"></span>イベント | event\_type | Event type | AF / SDK | アトリビューションイベントの種類。アトリビューションイベントの種類の例：install、re-engagementなど。 | 文字列 |
| <span id="pba-event"></span>PBAイベント | event\_url | Event URL | Web SDK | イベントが発生したWebページのURL（Webサイト訪問のOriginal URLと同じ）。 | 文字列 |
| <span id="skan::ed9e6b7a"></span>SKAN | event\_uuid |  | AF | パートナーが重複ポストバックを識別できるようにする、一意のランダムな識別子。 | 文字列 |
| <span id="event::819be544"></span>イベント | event\_value | Event value | SDK | 通常、AppsFlyer SDKから送信されるイベントの内容。 JSONとして保存されます。JSONとして解析できない値は、\_\_unparseable\_\_キーでラップされます。 3,000文字を超える場合は3,000文字に切り詰められ、JSONにis\_truncated = trueが追加されます。 | 文字列 |
| <span id="event::evtorder"></span>イベント | event\_order | Event Order | AF | イベント生成時にデバイス上で記録されたイベント順序のカウンター。AppsFlyer SDKで使用される形式です。 SDKでの名称：iaecounter。アプリ内イベントごとに増加し続け、アプリの再インストール時にリセットされます。 SDKから文字列として送信されます。重要：このフィールドはデバイス上で生成されるため、不正行為者が改変する可能性があります。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 長整数 |
| <span id="skan::b328108"></span>SKAN | event\_value | Event value | S2S | <ul><li>デフォルト値：null。</li><li>カスタムデコードを実装したアプリ、または<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor>でイベントを送信するアプリが設定した文字列が含まれます。</li><li>広告主が自社システムで使用します。 AppsFlyerでは使用しません。</li></ul> | 文字列（JSON） |
| <span id="skan::15ab0ab2"></span>SKAN | fidelity\_type | Fidelity type |  | <ul><li>アトリビューションに影響する<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">広告の表示方法の違い</Anchor>を識別します。 0と1で、以下のように表します。<ul><li>ビュースルー広告（0）。</li><li>StoreKitで表示された広告（1）。</li><li>SKAN 2.2より前のバージョンでは、このフィールドの値は無視してください。</li></ul></li></ul> | 整数 |
| <span id="protect360::e2ef1cd4"></span>Protect360 | fraud\_reason | Fraud reason | AF | Protect360：Blocked reasonを参照してください。 | 文字列 |
| <span id="protect360::f3bc9fc2"></span>Protect360 | fraud\_sub\_reason | Fraud sub reason | AF | Protect360：Blocked sub reasonを参照してください。 | 文字列 |
| <span id="device-info::e7bb2cb9"></span>デバイス情報 | gdpr\_applies | GDPR applies | SDK | ユーザーがDMAの適用対象地域にいるかどうかを示します。対象地域内はtrue、対象地域外はfalseです。 | 真偽値 |
| <span id="attribution::169162d3"></span>アトリビューション | gp\_broadcast\_referrer | Google Play broadcast referrer | Google Playストア | Google Playブロードキャストリファラ | 文字列 |
| <span id="attribution::2ad3d84b"></span>アトリビューション | gp\_click\_time | Google Play click time | Google Playのフィールド | 広告のクリック後にGoogle Playでアプリページが読み込まれた時刻。<ul><li>時刻の取得元：Google API。</li><li>Android SDKバージョン4.8.5以降で利用可能。</li><li>例：[install\_time](#attribution::15b5bb86)と[gp\_click\_time](#attribution::2ad3d84b)を比較します。これにより、アプリのダウンロードからユーザーがアプリを開くまでの経過時間を把握できます。</li></ul> | タイムスタンプ |
| <span id="attribution::d8bdd9fe"></span>アトリビューション | gp\_install\_begin | Google Play install begin time | Google Playストア | インストールが開始された時刻。<ul><li>時刻の取得元：Google API。</li><li>Android SDK V4.8.5以降で利用可能。</li></ul> | タイムスタンプ |
| <span id="attribution::67a30c47"></span>アトリビューション | gp\_referrer | Google Play referrer | Google Playストア | インストールされたパッケージのリファラURL。<ul><li>Android SDK V4.8.5以降で利用可能。</li></ul> | 文字列 |
| <span id="attribution::fe9e4cb0"></span>アトリビューション | hardware\_id\_type | Hardware id type |  | ユーザーがリセットできない、デバイスの一意の識別子の種類。 | 文字列 |
| <span id="attribution::6bcef26e"></span>アトリビューション | hardware\_id\_value | Hardware id value |  | ユーザーがリセットできない、デバイス単位の一意の識別子（Android ID、IMEIなど）。 [hardware\_id\_type](#attribution::fe9e4cb0)フィールドで指定された種類に対応する値。<ul><li>android\_idおよびimeiと同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::2191a08e"></span>アトリビューション | http\_referrer | HTTP referrer | AF | 顧客のWebサイトへの訪問の直前に閲覧され、そのサイトへのリンク元となったWebページのURL。訪問URLに特定のアトリビューションパラメータ（PID、UTM、クリックID）がない場合に、アトリビューションの代替手段として使用します。 | 文字列 |
| <span id="device-info::e0372922"></span>デバイス情報 | idfa | IDFA | SDK | iOSデバイスの、ユーザーがリセット可能な広告ID。 IDFAを取得できない場合は、通常はゼロで埋められます。 | 文字 |
| <span id="device-info::8471310d"></span>デバイス情報 | idfv | IDFV | SDK | iOSが提供するベンダーID。 | 文字 |
| <span id="device-info::d4bf0a30"></span>デバイス情報 | imei | IMEI | SDK | 固定のデバイスID。 | 文字 |
| <span id="ad-revenue::5406d519"></span>広告収益 | impressions | Impressions | 広告収益API | ユーザーが広告を見た回数。 | 文字列 |
| <span id="attribution::instappdl"></span>アトリビューション | install\_app\_store | Install App Store | AF | アプリのインストール元のアプリストア（Google Play、Samsung Galaxy Store、Xiaomi Marketplace、Huawei AppGalleryなど）。 Androidのみが対象で、アプリ開発者が値を入力します。詳しくは、KBの<Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#single-dashboard-apk-preparation">複数のAndroidストアのアトリビューション設定</Anchor>を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="skan::913c6896"></span>SKAN | install\_date | Install date | iOS | ポストバックの到着時刻に基づき、AppsFlyerが推定します。 | 時刻の文字列 |
| <span id="attribution::15b5bb86"></span>アトリビューション | install\_time | Install time | ポストバック | <ul><li>UA：インストール後の初回起動。</li><li>リターゲティング：リエンゲージメント / リアトリビューション後の初回起動。</li></ul> | 日時 |
| <span id="skan::84c4214f"></span>SKAN | install\_type | Install type | iOS | 新規インストール。 | 文字列 |
| <span id="skan::576274f5"></span>SKAN | interval | Interval | AF | アクティビティ期間の区間。 | 整数 |
| <span id="device-location::f8003308"></span>デバイスの位置情報 | ip | IP | AF | IPv4またはIPv6の<Anchor target="_blank" href="/marketers/ja/docs/determine-user-location">IPアドレス</Anchor>。 AppsFlyerは、このアドレスを使用してユーザーの位置情報を判定します。広告主は、必要に応じてレポートやポストバックの<Anchor target="_blank" href="/marketers/ja/docs/apply-ip-masking-to-user-data">IPアドレスをマスキング</Anchor>できます。 | 文字列 |
| <span id="attribution::869dd814"></span>アトリビューション | ip\_address\_type | Ip address type |  | [ip\_address\_value](#device-location::xf8003308)フィールドのIPアドレスの形式（IPv4、IPv6など）を示します。<ul><li>IPマスキングが有効な場合、種類は「MD5\_HASH」です。中国のPIPL対応ソリューションでは、種類は「SHA256\_PIPL\_HASH」です。</li></ul> | 文字列 |
| <span id="device-location::xf8003308"></span>アトリビューション | ip\_address\_value | Ip address value | AF | デバイスのIPv4またはIPv6アドレスの値。 MD5またはSHA256でハッシュ化される場合があります。<ul><li>ipと同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::e79f7a7b"></span>デバイス情報 | is\_lat | Limit ad tracking | SDK | 追跡型広告の制限（LAT）：<ul><li>iOS：AppleはiOS 14以降でLATを廃止しました。ユーザーのプライバシー設定はATTで確認してください。この場合、[is\_lat](#device-info::e79f7a7b)は無視してください。<br />iOS 14より前では、trueの場合はIDFAを取得できず、0が設定されます。</li><li><Anchor target="_blank" href="https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info#public-constructor-summary">Android</Anchor>：trueの場合、ユーザーはインタレストベース広告をオプトアウトしています。 GAIDのデータは収集されず、代わりにゼロが表示されます。</li></ul> | 列挙型（真偽値） |
| <span id="protect360::d8a27dfc"></span>Protect360 | is\_organic | Is organic | AF | アプリ内イベントがオーガニックインストールに関連付けられているかどうかを示します。 | 文字列 |
| <span id="attribution::8aef34c8"></span>アトリビューション | is\_primary\_attribution | Is primary attribution | AF | UA：true。  <br />  <br />リターゲティング：リエンゲージメント期間中は、元のメディアソース（リエンゲージメント前）とリエンゲージメントのメディアソースの両方にアトリビューションされます。イベントがリエンゲージメント期間内に発生した場合：元のメディアソースはFALSE（プライマリアトリビューションではない）になります。リエンゲージメントのメディアソースはTRUEになります。<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">詳細</Anchor> | 列挙型 \| 真偽値 |
| <span id="event::isa00001"></span>イベント | is\_attributed | Is Attributed | AF | <ul><li>エンドユーザーイベントがアトリビューションレコードに関連付けられているかどうかを示します。アトリビューションレコード（オーガニックまたは非オーガニック）に関連付けられている場合はtrueです。アトリビューションレコードがない場合（GDPRに基づく削除、期限切れ、その他の理由で利用できない場合など）はfalseです。これらのイベントはオーガニックとして扱われます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 真偽値 |
| <span id="event::ife00001"></span>イベント | is\_first\_event | Is First Event | AF | <ul><li>コンバージョン後に、ユーザーが該当のアプリ内イベントを初めて実行したことを示します。この指標を累積することで、特定のアプリ内イベントを実行したユニークユーザー数を計測できます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 真偽値 |
| <span id="event::3177f2dd"></span>アプリ内購入・サブスクリプション | is\_receipt\_validated | Is receipt validated | AppsFlyerの購入検証 | <Anchor target="_blank" href="/marketers/ja/docs/purchase-and-subscription-validation-overview">AppsFlyerがアプリ内購入またはサブスクリプションを検証した</Anchor>場合は`TRUE`。 AppsFlyerで検証されていない場合は空欄。 AppsFlyerのみが設定します。アプリから`af_validated`イベントパラメータで値を送信しても、このフィールドには入力されません。 | 列挙型 \| 真偽値 |
| <span id="attribution::e433456e"></span>アトリビューション | is\_retargeting | Is retargeting | リンク | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports#ブロック理由">UA：false。</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports#ブロック理由">リターゲティング</Anchor>：リターゲティングのコンバージョンとイベントではtrue。</li></ul> | 列挙型 \| 真偽値 |
| <span id="protect360::1e7f166b"></span>Protect360 | is\_tagged |  | AppsFlyer | 検知結果にタグが付けられたかどうかを示します。 | 文字列 |
| <span id="attribution::1fb276b0"></span>アトリビューション | keyword\_id | Keyword ID | リンク | アドネットワークから返されるキーワードID。 af\_keywordのIDです。 | 文字列 |
| <span id="attribution::dc04765b"></span>アトリビューション | keyword\_match\_type | Keyword match type | AF | <ul><li>キーワードのマッチタイプは、Google AdWordsでのみ提供されます。</li><li>2021年2月15日以降、Apple Search Adsではこのフィールドに値は入力されません。</li></ul> | 文字列 |
| <span id="attribution::x9dd48973"></span>アトリビューション | keywords | Keywords | リンク | ユーザーがオンライン検索で使用した語句。<ul><li>[af\_keywords](#attribution::9dd48973)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::80f36786"></span>アトリビューション | keywords\_id |  | リンク | キーワードの識別子としてアドネットワークから返されるID。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::5d72ff40"></span>デバイス情報 | language | Language | SDK | デバイスのOSで設定され、デバイスから送信された言語（ロケール）。IETF BCP 47言語タグを使用します。通常、ll-DD形式です。 llは言語、DDは方言を表します。例えば、en-ZAは南アフリカで使用される英語を意味します。 | 文字列 |
| <span id="attribution::cecc12c5"></span>アトリビューション | match\_type | Match type | AF | <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#アトリビューション方法">アトリビューション方法の種類</Anchor>。指定可能な値の例：<ul><li>SRN</li><li>id\_matching</li><li>probabilistic</li><li>deeplink</li><li>preinstall</li><li>[gp\_referrer](#attribution::67a30c47)（Google Playリファラ文字列）。</li><li>fb\_referrer、ig\_referrer（Metaインストールリファラ）。</li><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#referrer-implementation-thirdparty-android-app-stores">サードパーティのAndroidアプリストアのリファラ。</Anchor></li></ul> | 文字列 |
| <span id="skan::ae39e2c4"></span>SKAN | max\_event\_counter | Max event counter | AF | ユーザーが特定のアプリ内イベントを実行した回数は、［（[min\_event\_counter](#skan::f2af60ce) + [max\_event\_counter](#skan::ae39e2c4)） / 2を切り上げ］で求めます。注意小数点以下を切り上げて整数にする必要があります。  <br />例：  <br />A. min = 0、max = 1の場合、平均は0.5で、切り上げると1になります。  <br />B. min = 5、max = 10の場合、平均は7.5で、切り上げると8になります。 | 整数 |
| <span id="skan::11f44c7e"></span>SKAN | max\_revenue | Max revenue | AF | 収益は常に[skad\_revenue](#skan::d831aefd)フィールドで提供されます。 SKAN 4またはカスタムモードを使用している場合、イベントに対応し、[skad\_revenue](#skan::d831aefd)の計算に使用されるバケットの範囲は、[min\_revenue](#skan::224372e8)と[max\_revenue](#skan::11f44c7e)で示されます。 | 実数 |
| <span id="skan::61d427e9"></span>SKAN | max\_time\_post\_install | Max time post-install | AF | <ul><li>カスタムコンバージョン：AppsFlyerは、ポストバック到着時刻から36時間と（[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）の平均を差し引いて、インストール時刻を計算します。ただし、CV=0の場合、（[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）の平均は0として扱われます。</li><li>デコードコンバージョン：[min\_time\_post\_install](#skan::2c7e94a3)は、[max\_time\_post\_install](#skan::61d427e9)の設定値より1時間短くなります。max\_time\_post\_installは、デコードコンバージョンのマッピングで設定したhours\_from\_installと同じ値です。</li></ul> | 整数 |
| <span id="skan::8c407dd5"></span>SKAN | measurement\_window | SKAN measurement window | AF | アクティビティ期間の長さ。デフォルトは24時間。 | 整数 |
| <span id="pba-attribution"></span>PBAアトリビューション | media\_channel | Media channel | Web SDK | Webサイト訪問のアトリビューション先のメディアチャネル。 | 文字列 |
| <span id="attribution::83b91456"></span>アトリビューション | media\_source | Media source | リンク | <Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#メディアソースの制限">イベントのアトリビューション先のメディアソース、またはrestricted。</Anchor>オーガニックデータでは空文字列を使用します。 | 文字列 |
| <span id="attribution::41d00e54"></span>アトリビューション | {"media_source__assist_[n]"} (n=1-3) |  | AF | n番目のアシストアトリビューションに含まれる、イベントのアトリビューション先のメディアソース。オーガニックデータでは空文字列を使用します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::929e716c"></span>アトリビューション | media\_type | Media type | AF | リンクを含む広告の掲載先を、以下のように示します。<ul><li>app：アプリ内にリンクがある場合。</li><li>web：モバイルWebサイト内にリンクがある場合。</li></ul> | 文字列 |
| <span id="ad-revenue::63a5ea9a"></span>広告収益 | mediation\_network | Mediation network | 広告収益API | イベントをAppsFlyerに送信する広告収益メディエーションネットワーク。 | 文字列 |
| <span id="skan::f2af60ce"></span>SKAN | min\_event\_counter | Min event count | AF | ユーザーがイベントを実行した回数の計算に使用します。ユーザーが特定のアプリ内イベントを実行した回数は、［（[min\_event\_counter](#skan::f2af60ce) + [max\_event\_counter](#skan::ae39e2c4)） / 2を切り上げ］で求めます。注意小数点以下を切り上げて整数にする必要があります。  <br />例：  <br />A. min = 0、max = 1の場合、平均は0.5で、切り上げると1になります。  <br />B. min = 5、max = 10の場合、平均は7.5で、切り上げると8になります。 | 整数 |
| <span id="skan::224372e8"></span>SKAN | min\_revenue | Min revenue | AF | 収益は常に[skad\_revenue](#skan::d831aefd)フィールドで提供されます。 SKAN 4またはカスタムモードを使用している場合、イベントに対応し、[skad\_revenue](#skan::d831aefd)の計算に使用されるバケットの範囲は、[min\_revenue](#skan::224372e8)と[max\_revenue](#skan::11f44c7e)で示されます。 | 実数 |
| <span id="skan::2c7e94a3"></span>SKAN | min\_time\_post\_install | Min time post-install | AF | <ul><li>カスタムコンバージョン：AppsFlyerは、ポストバック到着時刻から36時間と（[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）の平均を差し引いて、インストール時刻を計算します。ただし、CV=0の場合、（[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）の平均は0として扱われます。</li><li>デコードコンバージョン：[min\_time\_post\_install](#skan::2c7e94a3)は、[max\_time\_post\_install](#skan::61d427e9)の設定値より1時間短くなります。max\_time\_post\_installは、デコードコンバージョンのマッピングで設定したhours\_from\_installと同じ値です。</li></ul> | 整数 |
| <span id="ad-revenue::90d3bcb3"></span>広告収益 | monetization\_network | Monetization network | 広告収益API | 広告を配信する広告収益ネットワーク。 | 文字列 |
| <span id="attribution::7160d53a"></span>アトリビューション | network\_account\_id | Network account ID | リンク | アドネットワークにおける広告主のアカウントID。 | 文字列 \| 整数 |
| <span id="device-info::4afa15f"></span>デバイス情報 | oaid | <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-knowledge-base-glossary#o">OAID</Anchor> | SDK | 一部のAndroidデバイスで使用される、ユーザーがリセット可能なID。通常、GAIDの代替として使用されます。 | 文字 |
| <span id="device-info::44749108"></span>デバイス情報 | operator | Operator | SDK | <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">SIMのMCCMNCから取得されるモバイル通信事業者名。 AndroidのgetNetworkOperatorName()を使用し、ユーザーがネットワークに登録されている場合に取得できます。</Anchor> | 文字列 |
| <span id="attribution::2e20e418"></span>アトリビューション | original\_url | Original URL | リンク | <ul><li>UA：使用されたクリック / インプレッションURL。ブランドリンクの場合は、そのブランドリンクが入力されます。</li><li>リターゲティング：リターゲティングリンク、ディープリンクのデータのいずれかが入り、SRNの場合は空欄になります。</li></ul> | 文字列（URL） |
| <span id="attribution::rlw00001"></span>アトリビューション | requested\_lookback\_window | Requested Lookback Window | リンク | エンゲージメントURLで指定された、解析前の元の値。クリックまたはインプレッションをコンバージョンにアトリビューションできる期間の判定に使用します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::c9430692"></span>デバイス情報 | os\_version | OS version | SDK | デバイスのOSバージョン。 | 文字列 |
| <span id="device-info::ovc00001"></span>デバイス情報 | os\_version\_\_conversion | OS Version at Conversion | AF | コンバージョン発生時のデバイスのOSバージョン。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="ad-revenue::88ea46f4"></span>広告収益 | placement | Placement | 広告収益API | アプリ内で広告が表示される場所。 | 文字列 |
| <span id="device-info::858b3f6a"></span>デバイス情報 | platform | Platform | SDK | アプリが動作するOSまたはエコシステム。 | 列挙型 |
| <span id="app::1f608704"></span>アプリ | platform\_group | Platform Group | AF | 複数のPlatformの値を、レポートで扱いやすい大きな単位にまとめたビジネス上の分類。イベントが発生したプラットフォームのカテゴリに応じて、「Mobile App」「Web」「CTV app」などのグループ別にパフォーマンスを分析できます。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::3d0f4698"></span>デバイス情報 | platform\_user\_id\_type |  | SDK | プラットフォームが生成する、ユーザーの一意の識別子の種類。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::bbda346b"></span>デバイス情報 | platform\_user\_id\_value |  | SDK | プラットフォームが生成する、ユーザーの一意の識別子の値。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-location::9d71ef7e"></span>デバイスの位置情報 | postal\_code | Postal code | AF | デバイスの所在地の郵便番号。 | 文字列 |
| <span id="product-line"></span>プロダクトライン | product\_line\_id | Product Line ID | 該当なし | AppsFlyerのプロダクトラインを識別する一意のID。プラットフォームをまたいで同種のアプリをまとめ、統一されたクロスプラットフォーム計測を可能にします。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="product-line::d5e0225b"></span>プロダクトライン | product\_line\_name | Product Line Name | 該当なし | プラットフォームをまたいで同種のアプリをまとめるプロダクトラインの名前。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="pba"></span>PBA | query\_params | Query params | リンク | リダイレクト元URLのクエリパラメータ（?以降）。  <br />例：<Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">https://www.brandpitt.com/signin?utm_source=Google</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&utm\_term=shoes</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&utm\_campaign=cool</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&c=summer</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_siteid=publisher</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_sub1=helloworld</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_keyword=shoes</Anchor><br /><br />URLにクエリパラメータがない場合はnullになります。 | 文字列 |
| <span id="device-info::195c85df"></span>デバイス情報 | raw\_consent\_data | Raw consent data | SDK | 広告主からAppsFlyerに送信された、DMAの同意に関する元データ全体をJSONオブジェクトで返します。 | 文字列 \| オブジェクト |
| <span id="device-location::1720981c"></span>デバイスの位置情報 | region | Region | AF | SDKが送信したデバイスのIPアドレスを使用します。 SKANでは、[country\_code](#device-location::4a3ca194)に基づいて判定されます。 | 文字列 |
| <span id="protect360::d685b64e"></span>Protect360 | rejected\_reason | Rejected reason | AF | Protect360：廃止予定。現在は、ブロック理由が入ります。 | 文字列 |
| <span id="protect360::440536f1"></span>Protect360 | rejected\_reason\_value | Rejected reason value | AF | <ul><li>Protect360：ポストアトリビューションでハイジャックが検出されたインストール / アプリ内イベントについて、正当な貢献元（メディアソース）を表示します。 contributor[1-3]またはorganicが入力されます。</li><li>Data Lockerでは、validation\_reason\_valueとして表示されます。</li></ul> | 文字列 |
| <span id="attribution::eecda2a2"></span>アトリビューション | retargeting\_conversion\_type | Retargeting conversion type | AF | <ul><li>UA：再インストール。</li><li>リターゲティング：リエンゲージメント、リアトリビューション。</li></ul> | 列挙型 |
| <span id="monetary::cf660373"></span>金額 | revenue\_usd | Revenue USD | 該当なし | 米ドルに換算したイベント収益。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 数値 |
| <span id="monetary::1248941c"></span>金額 | revenue\_value\_customer | Revenue Value Customer | 該当なし | 広告主が選択した通貨に換算したイベント収益。[currency\_customer](#monetary)を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 数値 |
| <span id="monetary::nrvcust"></span>金額 | net\_revenue\_value\_customer | Net Revenue Value Customer | AF | 広告主が選択した通貨に換算したイベント（購入やサブスクリプションなど）の純収益。[currency\_customer](#monetary)を参照してください。総額（event\_revenue\_value\_customer）から、アプリストア / プラットフォームの手数料と適用される税金（VAT / GST、売上税）を差し引いた額です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 小数 |
| <span id="monetary::nrusd"></span>金額 | net\_revenue\_usd | Net Revenue Usd | AF | 米ドルに換算したイベント（購入やサブスクリプションなど）の純収益。総額（[event\_revenue\_usd](#event::f6999087)）から、アプリストア / プラットフォームの手数料と適用される税金（VAT / GST、売上税）を差し引いた額です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 小数 |
| <span id="monetary::rvo00001"></span>金額 | revenue\_value\_original | Revenue Value (Original) | SDK | イベントで送信された、元の通貨での収益額。 [revenue\_currency\_original](#monetary::rco00001)を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 数値 |
| <span id="app::89931c41"></span>アプリ | sdk\_version | SDK version | SDK | AppsFlyer SDKのバージョン。 | 文字列 |
| <span id="ad-revenue::ae2875be"></span>広告収益 | segment | Segment | 広告収益API | 広告収益の広告セグメント名。 | 文字列 |
| <span id="attribution::xe9b53459"></span>アトリビューション | site\_id | Site id | リンク | <ul><li>パブリッシャーID。メディアソースは複数のパブリッシャーに広告を配信する場合があり、それぞれが異なるサイトIDで識別されます。</li><li>[af\_siteid](#attribution::e9b53459)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::b09cbd8f"></span>アトリビューション | {"site_id__assist_[n]"} (n=1-3) |  | AF | <ul><li>n番目のアシストアトリビューションに含まれるパブリッシャーID。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="skan::70c7a914"></span>SKAN | skad\_ad\_network\_id | Ad network ID | iOS | ポストバックの送信先のアドネットワークID。 | 文字列 |
| <span id="skan::85b51b68"></span>SKAN | skad\_ambiguous\_event | Ambiguous event | AF | trueの場合、広告主がダッシュボードでSKANの設定を変更してから72時間以内に、iOSポストバックが受信されたことを示します。  <br />SKANにはさまざまなタイマーがあるため、AppsFlyerではイベントを正確にマッピングできません。 | 真偽値 |
| <span id="skan::89c88e44"></span>SKAN | skad\_app\_id | App ID | iOS | アプリID。 | 文字列 |
| <span id="skan::95b0801d"></span>SKAN | skad\_attribution\_signature | Attribution signature | iOS | アドネットワークがSKANポストバックに付加した署名。 | 文字列 |
| <span id="skan::9c8a097a"></span>SKAN | skad\_campaign\_id | Campaign ID | iOS | 広告の配信に使用されたキャンペーンID。範囲：0～100。 | 整数 \| 文字列 |
| <span id="skan::275a8850"></span>SKAN | skad\_coarse\_conversion\_value | Coarse conversion value | iOS | <ul><li>値はlow、medium、highのいずれかです。</li><li>SKAN 3ではnullになります。</li></ul> | 文字列 |
| <span id="skan::41d3b405"></span>SKAN | skad\_conversion\_value | Conversion value | iOS | iOSから送信されたコンバージョン値。範囲：0～63。<ul><li>nullの場合は、iOSで値が入力されていません。</li></ul> | 整数 |
| <span id="skan::accd42a5"></span>SKAN | skad\_did\_win | Did win | iOS | インストールへの<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">貢献とアトリビューション</Anchor>を区別するために使用します。<ul><li>trueの場合、インストールの獲得元として、そのキャンペーンがアトリビューションされています。</li><li>falseの場合、インストールへの貢献は認められますが、SKANのダッシュボードやレポートには含まれません。</li><li>nullの場合、<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">iOSまたはSKAdNetworkのバージョンが古い</Anchor>ため、iOSでフィールドに値が入力されていません。</li></ul> | 真偽値 |
| <span id="skan::3b4ad54f"></span>SKAN | skad\_fidelity\_type | Fidelity type | iOS | <ul><li>アトリビューションに影響する<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">広告の表示方法</Anchor>を区別します。 0と1で、以下のように表します。<ul><li>ビュースルー広告（0）。</li><li>StoreKitで表示された広告（1）。</li><li>SKAN 2.2より前のバージョンでは、このフィールドの値は無視してください。フィールドはレポートに追加されますが、必ずしも値が入力されるとは限りません。</li></ul></li></ul> | 整数 |
| <span id="skan::a36c9f3c"></span>SKAN | skad\_mode | SKAN mode | AF | iOSポストバックのデコードに使用するコンバージョン計測モード。選択肢：<ul><li>custom\_decode</li><li>revenue</li><li>events</li><li>skan4</li><li>custom\_encode</li><li>engagement</li></ul> | 文字列 |
| <span id="skan::546f8b91"></span>SKAN | skad\_postback\_sequence\_index | Postback sequence index | iOS | <ul><li>SKANの計測期間を表す値で、0、1、2のいずれかです。</li><li>SKAN 3では0です。</li></ul> | 整数 |
| <span id="skan::8e4acd4"></span>SKAN | skad\_redownload | Redownload | iOS | trueの場合、アプリが再ダウンロードされています。 | 真偽値 |
| <span id="skan::d831aefd"></span>SKAN | skad\_revenue | Revenue | iOS | 米ドルでのイベント収益額。 | 浮動小数点数 |
| <span id="skan::6d2ea88c"></span>SKAN | skad\_source\_app\_id | Source app ID | iOS | <ul><li>サイトID。広告を掲載するアプリ。</li><li>値が入力されるかどうかは、プライバシーしきい値によって異なります。</li></ul> | 文字列 |
| <span id="skan::3dbc953"></span>SKAN | skad\_source\_domain | Source domain | iOS | <ul><li>アトリビューション対象のWeb広告のソースを表す値。</li><li>SKAN 3ではnullになります。</li></ul> | 文字列 |
| <span id="skan::19de61ba"></span>SKAN | skad\_source\_identifier | Source identifier | iOS | <ul><li>値は最大4桁です。</li><li>SKAN 3ではnullです。</li></ul> | 文字列 |
| <span id="skan::b186321d"></span>SKAN | skad\_transaction\_id | SKAN transaction ID | iOS | Appleが付与したポストバックID。 | 文字列 |
| <span id="skan::3f316453"></span>SKAN | skad\_version | SKAN version | iOS | SKANのバージョン。 | 文字列 |
| <span id="skan::3cd1002"></span>SKAN | source\_app\_id |  | AF | サイトID。広告を掲載するアプリ。 [skad\_source\_app\_id](#skan::6d2ea88c)と同じフィールドです。 | 文字列 |
| <span id="device-location::6ae9b695"></span>デバイスの位置情報 | state | State | AF | デバイスが所在する州または省。 | 文字列 |
| <span id="device-location::stc00001"></span>デバイスの位置情報 | state\_\_conversion | State at Conversion | AF | コンバージョン発生時にデバイスが所在していた州または省。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="iapsubscription::bd419a23"></span>アプリ内購入・サブスクリプション | store\_commission | Store commission | True Revenue API | 購入された商品について、ストアが受け取る手数料の割合を計算した値。<ul><li>小数で表示されます。</li><li>例：30。</li></ul> |  |
| <span id="attribution::4c11e393"></span>アトリビューション | store\_product\_page | Store product page | AF | ユーザーのリダイレクト先となった、AndroidまたはApple App Store（iOS 15以降）のカスタムプロダクトページ。 | 文字列 |
| <span id="attribution::b75cae23"></span>アトリビューション | store\_product\_page\_id |  | リンク | ユーザーのリダイレクト先となった、AndroidまたはApple App Store（iOS 15以降）のカスタムプロダクトページID。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::2dc09e38"></span>デバイス情報 | store\_reinstall | Store reinstall | SDK | Apple App Storeでは、AppleユーザーIDを使用して、Apple Search Ads経由のユーザーが再インストールかどうかを判定します。<ul><li>新規ユーザー：false。</li><li>既存ユーザーによる再インストール：true。</li></ul> | 真偽値 \| 文字列 |
| <span id="attribution::ef045054"></span>アトリビューション | {"sub_param_[n]"} (n=1-5) |  | リンク | アトリビューションに使用する追加のトラッキングパラメータ。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::subp4"></span>アトリビューション | sub\_param\_4 |  | AF | アトリビューションに使用する追加のトラッキングパラメータ。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::subp5"></span>アトリビューション | sub\_param\_5 |  | AF | アトリビューションに使用する追加のトラッキングパラメータ。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::x9fdff16d"></span>アトリビューション | sub\_site\_id | Sub site id | リンク | サブパブリッシャーに割り当てられた識別子。<ul><li>[af\_sub\_siteid](#attribution::9fdff16d)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="protect360::3b89b7c1"></span>Protect360 | tagged\_additional\_data |  | AF | タグの種類に応じたデータが入力される動的なフィールド。例えば、タグ付けの理由が「new release」の場合、該当リリースのパッケージ番号が表示されます。 | 文字列 |
| <span id="protect360::d46f7957"></span>Protect360 | tagged\_type |  | AF | 検知結果にフラグを付けたタグの種類。タグの種類には、New release、App evaluationなどがあります。 | 文字列 |
| <span id="protect360::c64c1afb"></span>Protect360 | tagged\_validation\_reason\_value |  | AF | 検知が適用モードでリアルタイムに行われた場合に、正当なアトリビューション先となる貢献元を示します。 | 文字列 |
| <span id="skan::c7910cfb"></span>SKAN | timestamp | Timestamp | アドネットワーク | アドネットワークがポストバックを受信した時刻。 Google AdsとMeta ads APIではこのフィールドに値が入力されますが、実際のポストバック受信時刻ではなく、推定インストール時刻が入ります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/get-skan-postback-data-from-google-ads">Google AdsからのSKANポストバックデータの取得</Anchor>および<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-interoperation-with-meta-ads">Meta adsとSKAdNetwork（SKAN）の相互運用</Anchor>を参照してください。 | タイムスタンプ |
| <span id="time::tzc00001"></span>時刻 | timezone\_customer | Timezone (Customer) | AF | アプリ所有者が選択したタイムゾーン。IANA形式（Europe/Paris、America/Sao\_Pauloなど）です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="time::tzcc0001"></span>時刻 | timezone\_customer\_\_conversion | Timezone (Customer) at Conversion | AF | コンバージョン発生時にアプリ所有者が選択していたタイムゾーン。IANA形式（Europe/Paris、America/Sao\_Pauloなど）です。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="attribution::a543f19e"></span>アトリビューション | total\_candidates | Total Candidates | AF | コンバージョン発生時に、該当デバイスについて評価されたエンゲージメント（クリック、インプレッション、その他の種類）の総数。 | 文字列 |
| <span id="xapp"></span>アトリビューション | unified\_app\_id | Unified app id | SDK | AppsFlyer内でアプリを識別する一意のID。元の[app\_id](#app)はプラットフォーム内でアプリを識別します。[unified\_app\_id](#xapp)はプラットフォーム間で正規化されたIDで、異なるプラットフォーム間でのIDの重複を防ぎます。生成ルール：モバイルプラットフォーム（android、ios）では、[unified\_app\_id](#xapp)は元の[app\_id](#app)と同じです。それ以外のプラットフォーム（web、CTVなど）では、[unified\_app\_id](#xapp)は元の[app\_id](#app)にプラットフォーム名とハイフンを先頭に付けた値です。例：「&lt;platform>-&lt;[app\_id](#app)>」。<ul><li>[app\_id](#app)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="device-info::a74b0cd"></span>デバイス情報 | user\_agent | User agent | リンク | リクエスト元のブラウザー、OS、デバイスの種類、アプリのバージョンを識別する文字列。 | 文字列 |
| <span id="attribution::32f28e6f"></span>アトリビューション | vendor\_id\_type | Vendor id type |  | デバイスとapp\_vendorの組み合わせを識別する一意の識別子の種類。 | 文字列 |
| <span id="device-info::x8471310d"></span>アトリビューション | vendor\_id\_value | Vendor id value | SDK | デバイスとapp\_vendorの組み合わせを識別する一意の識別子の値。<ul><li>[idfv](#device-info::8471310d)と同じです。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>でのみ利用できます。</li></ul> | 文字列 |
| <span id="pba-event::c1d28dd1"></span>PBAイベント | web\_event\_type | Web event type | Web SDK | Webイベントの種類（Visit、Eventなど）。 | 文字列 |
| <span id="device-info::fdb1b524"></span>デバイス情報 | wifi | WIFI | SDK | TRUEまたはFALSEが設定されます。 | 列挙型（真偽値） |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01JYP22DSGHFMRW5JXDWH6YZZQ=%E6%A6%82%E8%A6%81 01H8BNKT33XGHES55AZXCY1H03=%E3%83%92%E3%83%B3%E3%83%88 field-dictionary=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E4%B8%80%E8%A6%A7 h_01M4X3TRTFJKSR4A24THFW6PXX=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E4%B8%80%E8%A6%A7" />
