---
title: データコラボレーションプラットフォーム（DCP） ｜ コラボレーション計測の準備
metadata:
  keywords:
    - Marketers
    - Data Management
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Data Management
  created_at: '2025-01-27T08:47:05Z'
  edited_at: '2026-11-18T15:01:41Z'
  id: 32144170371985
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/32144170371985
---
> **概要：** 計測用のデータソースを作成し、アトリビューションジョブが取り込めるようにアクセスを設定する方法を説明します。

<div id="overview" />

## 概要

計測プロセスの設定では、まず入力となるコンバージョン、エンゲージメント、キャンペーンマッピングの3つのデータを準備します。データの提供方法がアプリ内イベントかカスタムソースファイルかに応じて、あらかじめ定義されたスキーマまたはイベント構造に従ってデータを準備する必要があります。

カスタムソースファイルを使用する場合は、必要なコンバージョンレコードとエンゲージメントレコードのフォルダーをクラウドにアップロードすると、アトリビューションジョブが自動的に開始されます。アプリ内イベントを使用する場合は、対象のアプリ内イベントを選択するとジョブが開始されます。

<div id="prepare-in-app-events" />

## アプリ内イベントの準備

アプリに実装したAppsFlyer SDKが送信するアプリ内イベントを介して、コンバージョンデータとエンゲージメントデータを送信できます。

<div id="note" />

> 📘 **注意**
>
> SDKまたはサーバー間リクエストでAppsFlyerのアプリ内イベントをすでに送信している場合は、カスタムソースファイルを使用する方法よりも、こちらの方が導入しやすい可能性があります。

<div id="prepare-conversion-inapp-events" />

<Accordion title="コンバージョン用アプリ内イベントの準備">

コンバージョン用のアプリ内イベントには、`af_order_info`キー内にSKU情報を含める必要があります。

```
"event_value": {
    "event_id": "<event_id>",
    "af_content": "retail",
    "af_order_id": "637f7c400f0e3fddd9e5bcbc",
    "af_order_info": [
        {
            "sku": "a",
            "revenue": 1.1,
            "qty": 2
        },
        {
            "sku": "b",
            "revenue": 100.5,
            "qty": 1
        }
    ]
}
```

アプリ内イベントの準備については、以下の[アプリ内イベントの作成](#create-inapp-events)を参照してください。

</Accordion>

<div id="prepare-engagement-inapp-events" />

<Accordion title="エンゲージメント用アプリ内イベントの準備">

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#onsite-and-offsite-campaign-measurement">オンサイトキャンペーン</Anchor>では、アプリ内イベントを介してエンゲージメントを受信できます。エンゲージメント用のアプリ内イベントには、`event_value`キー内にアトリビューションデータを含める必要があります。次の`event_value`のJSON構造を例として参照してください。

```
"event_value": {
    "ad_name": "Spring_Sale_Ad_01",
    "ad_id": "ad_123456",
    "ad_type": "video",
    "adset_name": "Spring_Sale_Set_A",
    "adset_id": "adset_7890",
    "campaign_name": "Spring_2025_Promo",
    "campaign_id": "camp_456123",
    "channel": "facebook",
    "media_source": "meta_ads",
    "engagement_type": "click",
    "event_id": "evt_20250410_001"
}
```

`evant_value`のJSONキーには、以下のフィールドを使用できます。

| **フィールド** | **説明** | **必須** | **アプリ内イベントのスキーマに含まれるか** | **型** |
| --- | --- | --- | --- | --- |
| `campaign_id` | キャンペーンID | はい | いいえ | `string` |
| `campaign_name` | キャンペーン名 | いいえ | いいえ | `string` |
| `engagement_type` | クリックとインプレッションを区別します。 | はい | いいえ | `string` |
| `media_source` | イベントに紐付くメディアソース、またはrestricted（<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#メディアソースの制限">詳細</Anchor>） | はい | いいえ | `string` |
| `ad_id` | 広告ID | いいえ | いいえ | `string` |
| `ad_name` | 広告名 | いいえ | いいえ | `string` |
| `ad_type` | 例：banner、footer | いいえ | いいえ | `string` |
| `adset_id` | 1つ以上の広告を含むグループを識別する広告セットID | いいえ | いいえ | `string` |
| `adset_name` | 1つ以上の広告を含むグループを識別する広告セット名 | いいえ | いいえ | `string` |
| `channel` | メディアソースのチャネル。例：GoogleのYouTube、Meta AdsのInstagram | いいえ | いいえ | `string` |

アプリ内イベントの準備については、以下の「アプリ内イベントの作成」を参照してください。

</Accordion>

<div id="create-inapp-events" />

<Accordion title="アプリ内イベントの作成">

アプリ内イベントでコンバージョンデータとエンゲージメントデータを提供するには、アプリに実装したAppsFlyer SDKを設定します。アプリ内イベントの作成については、以下を参照してください。

* <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントの概要</Anchor>
* <Anchor target="_blank" href="http://dev.appsflyer.com/hc/docs/in-app-events-sdk">開発者向け：AppsFlyer SDKへのアプリ内イベントの実装</Anchor>

</Accordion>

<div id="prepare-custom-source-files" />

## カスタムソースファイルの準備

[オンサイトキャンペーン](#onsite-and-offsite-campaign-measurement)では、以下の表に示すスキーマに従ったカスタムソースファイルを、コンバージョンとエンゲージメントのソースとして使用できます。

<div id="the-conversion-source-scheme" />

<Accordion title="コンバージョン用カスタムソースの準備">

以下の表のスキーマを使用して、コンバージョン用のカスタムソースファイルを作成します。   
コンバージョンのスキーマは、オフサイトとオンサイト、および各メディアパートナーで共通です。

<div id="media-partners" />

#### メディアパートナー：

**G**：Google

**M**：Meta

<div id="background-colors" />

#### 背景色の意味：

必須フィールド

推奨フィールド

指定されたフィールドのいずれかが必須

SRNが指定するルールに従ってハッシュ化されるフィールド

<table><colgroup><col/><col/><col/><col/><col/><col/><col/><col/><col/></colgroup><thead><tr><th>カテゴリ</th><th>パラメータ</th><th>説明</th><th>型</th><th>CMN</th><th colspan="4">メディアパートナー</th></tr><tr><th></th><th></th><th></th><th></th><th></th><th colspan="2">アプリ</th><th colspan="2">Web</th></tr><tr><th></th><th></th><th></th><th></th><th></th><th>G</th><th>M</th><th>G</th><th>M</th></tr></thead><tbody><tr><td>イベント</td><td>event_id</td><td>イベントの一意の識別子。</td><td>string</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>event_name</td><td>イベントの名前または種類（purchase、clickなど）。</td><td>string</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>event_time</td><td>イベントが発生した日時のタイムスタンプ。</td><td>datetime</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>アプリ情報</td><td>app_id</td><td>アプリの一意の識別子。</td><td>string</td><td>✓</td><td>✓</td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>app_name</td><td>アプリ名。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>app_version</td><td>アプリのバージョン番号。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td>アトリビューションデータ</td><td>facebook_browser_id</td><td>Facebookのブラウザー計測用の一意の識別子。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_cookie</td><td>Facebook広告のアトリビューション用のクリック識別子。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>gbraid</td><td>Google広告のアトリビューション用の識別子。</td><td>string</td><td></td><td>✓</td><td></td><td></td><td></td></tr><tr><td> </td><td>google_click_id</td><td>Google Adsのクリック計測用の一意のID。</td><td>string</td><td></td><td>✓</td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>wbraid</td><td>GoogleのWebアトリビューション用の識別子。</td><td>string</td><td></td><td>✓</td><td></td><td></td><td></td></tr><tr><td> </td><td>tiktok_id</td><td>TikTokの計測用の一意の識別子。</td><td>string</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td>キャンペーンデータ</td><td>campaign_id</td><td>マーケティングキャンペーンの一意の識別子。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>install_id</td><td>アプリのインストールイベントの識別子。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td></td></tr><tr><td>コンバージョンデータ</td><td>sku</td><td>コンバージョンの対象となる商品のSKU。</td><td>string</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>sku_quantity</td><td>購入された、または対象となったSKUの数量。</td><td>integer</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>sku_revenue</td><td>SKUに関連する収益。</td><td>decimal</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>event_revenue</td><td>イベントから発生した収益。</td><td>decimal</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>event_revenue_currency</td><td>収益額の通貨。</td><td>decimal</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>デバイス情報</td><td>client_ip</td><td>ユーザーまたはデバイスのIPアドレス。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>client_user_agent</td><td>ユーザーのデバイスまたはブラウザーのユーザーエージェント文字列。</td><td>string</td><td></td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>device_category</td><td>ユーザーのデバイスのカテゴリ（モバイル、デスクトップなど）。</td><td>string</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>platform (os?)</td><td>ユーザーのデバイスのOS（iOS、Androidなど）。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>os_version</td><td>デバイスのOSバージョン。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td></td></tr><tr><td>ユーザーID</td><td>advertising_id</td><td>広告用途の一意の識別子（IDFAなど）。</td><td>string</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>appsflyer_id</td><td>AppsFlyerでの計測用の一意のID。</td><td>string</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>android_id</td><td>Androidデバイスの一意の識別子。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>idfa</td><td>iOSの広告識別子。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>idfv</td><td>iOSのベンダー識別子。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>client_id</td><td>クライアントの一意の識別子（システムが生成したものなど）。</td><td>string</td><td>✓</td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_client_id</td><td>指定されたルールなし</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>tiktok_hashed_client_id</td><td>前後の空白を除去し、小文字に変換</td><td>string</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>cookie</td><td>ユーザーやセッションの計測に使用するブラウザーのCookieデータ。</td><td>string</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>first_name</td><td>ユーザーの名。</td><td>string</td><td></td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>last_name</td><td>ユーザーの姓。</td><td>string</td><td></td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>phone_number</td><td>ユーザーの電話番号。</td><td>integer</td><td></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>date_of_birth</td><td>ユーザーの生年月日。</td><td>datetime</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>gender</td><td>ユーザーの性別。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>language</td><td>ユーザーの優先言語またはロケール。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td></td></tr><tr><td> </td><td>email</td><td>ユーザーのメールアドレス。</td><td>string</td><td></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>tiktok_hashed_email</td><td>前後の空白を除去し、小文字に変換。Googleのメールアドレスではドットも除去。</td><td>string</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>tiktok_hashed_phone</td><td>E164</td><td>string</td><td></td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>google_hashed_email</td><td>前後の空白を除去し、小文字に変換。Googleのメールアドレスではドットも除去。</td><td>string</td><td></td><td>✓</td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>google_hashed_phone</td><td>E164</td><td>string</td><td></td><td>✓</td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>google_hashed_first_name</td><td>前後の空白を除去し、小文字に変換</td><td>string</td><td></td><td></td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>google_hashed_last_name</td><td>前後の空白を除去し、小文字に変換</td><td>string</td><td></td><td></td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>facebook_hashed_email</td><td>前後の空白を除去し、小文字に変換</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_phone</td><td>独自の形式（+なし？）</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_first_name</td><td>小文字に変換し、句読点などの記号を除去</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_last_name</td><td>小文字に変換し、句読点などの記号を除去</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_date_of_birth</td><td>YYYYMMDD</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_gender</td><td>f / mを推奨しますが、ハッシュ化された値であれば使用できます。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td>ユーザー属性</td><td>att_status</td><td>ユーザー同意に関するApp Tracking Transparency（ATT）のステータス。</td><td>string</td><td></td><td>✓</td><td>✓</td><td></td><td></td></tr><tr><td>デバイスの位置情報</td><td>region</td><td>ユーザーの地域。</td><td>string</td><td>✓</td><td></td><td></td><td></td><td></td></tr><tr><td> </td><td>city</td><td>ユーザーの市区町村。</td><td>string</td><td>✓</td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>state</td><td>ユーザーの州・都道府県。</td><td>string</td><td>✓</td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>country_code</td><td>ユーザーの国のISOコード。</td><td>string</td><td>✓</td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>zip_code</td><td>ユーザーの郵便番号。</td><td>string</td><td></td><td></td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td> </td><td>street</td><td>ユーザーの住所（取得できる場合）。</td><td>string</td><td></td><td></td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>google_hashed_street</td><td>前後の空白を除去し、小文字に変換</td><td>string</td><td></td><td></td><td></td><td>✓</td><td></td></tr><tr><td> </td><td>facebook_hashed_city</td><td>小文字に変換し、句読点などの記号とスペースを除去</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_state</td><td>米国はANSIを使用。小文字に変換し、句読点などの記号とスペースを除去。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_zip_code</td><td>米国・英国には特別なルールを適用。小文字に変換し、句読点などの記号とスペースを除去。</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td> </td><td>facebook_hashed_country_code</td><td>ISO 3166-1 alpha-2の2文字の国コードを小文字で指定</td><td>string</td><td></td><td></td><td>✓</td><td></td><td>✓</td></tr><tr><td>リファラ・流入元データ</td><td>referrer_url</td><td>ユーザーを現在のページに誘導したサイトのURL。</td><td>string</td><td></td><td></td><td></td><td></td><td>✓</td></tr><tr><td> </td><td>source_url</td><td>ユーザーが最初にキャンペーンに接触した場所のソースURL。</td><td>string</td><td></td><td></td><td></td><td></td><td>✓</td></tr></tbody></table>

</Accordion>

<div id="the-engagement-source-scheme" />

<Accordion title="エンゲージメント用カスタムソースの準備">

以下のスキーマを使用して、エンゲージメントのデータソースを作成します。

<div id="note-1" />

> 📘 **注意**
>
> エンゲージメントソースのスキーマにマッピングする個人を特定できる情報（PII）のフィールドは、上記のコンバージョンソースのスキーマにマッピングするPIIと、少なくとも1つ共通している必要があります。

| **フィールド** | **説明** | 必須 | **想定される値の型** |
| --- | --- | --- | --- |
| `appsflyer_id` | アプリのインストール時にSDKが生成する一意のID | 任意のPIIフィールド。 PIIフィールドのうち1つが必須です。 | `string` |
| `cuid` | アプリのオーナーが設定する、アプリユーザーの一意のID | 任意のPIIフィールド。 PIIフィールドのうち1つが必須です。 | `string` |
| `idfa` | ユーザーがリセットできるiOSデバイスの広告ID。取得できない場合は、ゼロで埋められます。 | 任意のPIIフィールド。 PIIフィールドのうち1つが必須です。 | `string` |
| `idfv` | iOSが提供するベンダーID | 任意のPIIフィールド。 PIIフィールドのうち1つが必須です。 | `string` |
| `app_id` | AppsFlyer内でアプリを一意に識別するID。例：iOS：`id123456789`、Android：`com.appsflyer.referrersender` | 任意 | `string` |
| `campaign_id` | キャンペーンID | 必須 | `string` |
| `campaign_name` | キャンペーン名 | 任意 | `string` |
| `media_source` | イベントに紐付くメディアソース、またはrestricted（<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#メディアソースの制限">詳細</Anchor>） | 必須 | `string` |
| `engagement_type` | クリックとインプレッションを区別します。 | 必須 | `string` |
| `event_name` | 広告主が設定します。 | 必須 | `string` |
| `event_time` | イベント日時。1時間単位に切り捨てます。 | 必須 | `datetime` |
| `app_name` | 広告主が設定します。 | 任意 | `string` |
| `app_version` | 広告主が設定します。 | 任意 | `string` |
| `ad_id` | 広告ID | 任意 | `string` |
| `ad_name` | 広告名 | 任意 | `string` |
| `ad_type` | 例：banner、footer | 任意 | `string` |
| `adset_id` | 1つ以上の広告を含むグループを識別する広告セットID | 任意 | `string` |
| `adset_name` | 1つ以上の広告を含むグループを識別する広告セット名 | 任意 | `string` |
| `channel` | メディアソースのチャネル。例：GoogleのYouTube、Meta AdsのInstagram | 任意 | `string` |
| `platform` | デバイスのプラットフォーム：iOS、Android、Windows Mobile | 任意 | `string` |

</Accordion>

ソースの準備とクラウドサービスへのアップロードについては、この記事の[カスタムデータソースの作成と接続](#カスタムデータソースの作成と接続)を参照してください。

<div id="prepare-campaign-mapping-source" />

## キャンペーンマッピングソースの準備

キャンペーンマッピングデータは、以下の表のスキーマに従ったカスタムデータソースファイルで提供します。

<div id="note-2" />

> 📘 **注意**
>
> 管理・更新をしやすくするため、すべてのコラボレーションで1つのマッピングファイルを使用することをお勧めします。

<div id="the-campaign-mapping-scheme" />

<Accordion title="キャンペーンマッピングのスキーマ">

以下のスキーマを使用して、キャンペーンマッピングソースを作成します。

| **フィールドの種類** | **必須** | **想定される値** | **説明** |
| --- | --- | --- | --- |
| collaborator\_name | はい | string | 連携相手のコラボレーター名。 |
| collaborator\_id | はい | string | コラボレーターの一意の識別子。 |
| campaign\_id | はい | string | キャンペーンの一意の識別子。 |
| conversion\_targets | はい | string array | キャンペーンの対象SKUをカンマ区切りで指定するパラメータ。例：sku1、sku2など。 |
| campaign\_name | いいえ | string | キャンペーン名。 |

</Accordion>

ソースファイルの作成とクラウドサービスへのアップロードについては、この記事の[カスタムデータソースの作成と接続](#カスタムデータソースの作成と接続)を参照してください。

<div id="attribution-job-ingestion-flow" />

## アトリビューションジョブのデータ取り込みの流れ

各アトリビューションジョブは1日分のデータを対象とし、その日の終了後に実行されます。処理の開始時に、クラウドサービスまたはアプリ内イベントから、対象のコンバージョン、エンゲージメント、キャンペーンマッピングのデータを取り込みます。

<div id="campaign-mapping-source-ingestion" />

<Accordion title="キャンペーンマッピングソースの取り込み">

アトリビューションを実行する前に、DCPがカスタムソースからキャンペーンマッピングのレコードを読み込みます。レコードの読み込み方法は、次の2つから選択できます。

* **最新データ方式**：レコードのアップロード日に基づき、DCPが最も新しいレコードを取得します。

  たとえば、ソースに1月18日、1月17日、12月29日にアップロードされたレコードがある場合、1月18日のレコードを選択します。
* **日次方式**：アップロード日がアトリビューションの実行日と一致するレコードのみをDCPが取得します。たとえば、1月19日の午前0時に実行する場合、アップロード日が1月19日のキャンペーンレコードのみを選択します。

</Accordion>

<div id="conversion-source-ingestion" />

<Accordion title="コンバージョンソースの取り込み">

各日の終了時に、DCPは**その日専用のフォルダーと、その中のコンバージョンレコードにアクセスできる場合にのみ**、その日のアトリビューションジョブを実行します。特定の日のフォルダーを、後日アップロードすることもできます。たとえば、1月17日のフォルダーを1月22日にアップロードできます。

* 各日の終了時に、DCPがその日のアトリビューションジョブを実行します。ジョブが実行されるのは、**DCPがその日のフォルダーを見つけられた場合のみ**です。フォルダー名には、その日の日付を使用します。
* 日付別フォルダーには、フォルダーの日付から30日前までのイベントのレコードを含められます。たとえば、1月17日のフォルダーでは、12月18日から1月17日までのレコードが処理されます。
* 特定の日のフォルダーをアップロードし忘れた場合は、30日以内にアップロードできます。たとえば、1月17日のフォルダーをアップロードし忘れた場合は、2月17日までアップロードできます。ただし、フォルダーの日付からできるだけ早くアップロードすることをお勧めします。
* 当日のフォルダーが見つからない場合、DCPはその後7日間、10分ごとにフォルダーを検索し続けます。

</Accordion>

<div id="engagement-source-ingestion" />

<Accordion title="エンゲージメントソースの取り込み">

DCPは、コンバージョンレコードごとに、そのきっかけとなったエンゲージメントイベントを検索します。

* エンゲージメントレコードは、日付別のフォルダーに格納されます。ただし、エンゲージメントフォルダーを毎日アップロードする必要はありません。たとえば、1月14日のフォルダーをアップロードせず、1月13日と1月15日のフォルダーだけをアップロードできます。この場合、1月14日のレコードは1月15日のフォルダーから取得します。
* <strong>特定のコンバージョンフォルダーのアトリビューションジョブは、同日またはそれ以降の日付のエンゲージメントフォルダーが存在する場合にのみ開始されます。</strong>たとえば、1月17日の**コンバージョン**フォルダーのアトリビューションジョブは、1月17日、または1月18日などのそれ以降の日付のエンゲージメントフォルダーが存在する場合にのみ開始されます。
* アトリビューションジョブは、エンゲージメントのルックバック期間内にあるすべてのエンゲージメントイベントを収集します。

</Accordion>

<div id="inapp-data-ingestion" />

<Accordion title="アプリ内イベントデータの取り込み">

コンバージョンデータとエンゲージメントデータには、アプリ内イベント、カスタムソース、またはその両方を使用できます。 DCPでは、1つの方法のみを使用することも、組み合わせることもできます。たとえば、コンバージョンにはアプリ内イベント、エンゲージメントにはカスタムファイルを使用したり、その逆の構成にしたりできます。

コンバージョン、エンゲージメント、またはその両方にアプリ内イベントを設定する際は、アプリIDと、コンバージョンまたはエンゲージメントのイベント名を指定する必要があります。その日の終了時に、アトリビューションジョブが、指定した名前とアプリIDを持ち、イベント日がコンバージョン日と一致するすべてのイベントを選択します。

</Accordion>

<div id="create-and-connect-custom-data-sources" />

## カスタムデータソースの作成と接続

カスタムソースを介してデータを接続するには、まず以下のDCPのヘルプ記事の手順に従ってください。

* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">データコラボレーションプラットフォーム ｜ クラウドサービスの設定</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections">データコラボレーションプラットフォーム ｜ 接続の追加</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データコラボレーションプラットフォーム ｜ ソースの作成と管理</Anchor>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01JJKFW5Z2D7Y1MM5A7YR0TY0T=%E6%A6%82%E8%A6%81 prepare-inapp-events-for-conversions-and-engagements=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99 h_01JJKFW5Z22DG4CKFMXPGR3BW0=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99 h_01JJKFW5Z2NP9187GYHS0YEXED=%E6%B3%A8%E6%84%8F h_01JJKFW5Z2AX7SHHZ23P0KDQJY=prepare-conversion-inapp-events h_01JJKFW5Z2YD0B151VSR3TG6SP=prepare-engagement-inapp-events h_01JJKFW5Z3QES9BAZX7KNSPCM8=create-inapp-events prepare-custom-source-files-for-engagements-and-conversions=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%BA%96%E5%82%99 h_01JJKFW5Z3QX33NK3XP452AAFB=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AE%E6%BA%96%E5%82%99 h_01JK3QFQCK30A7SSPWXSH3VP0D=the-conversion-source-scheme media-partners=%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC h_01K399C7NME67HQGJKRG1A5JB2=%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC background-colors=%E8%83%8C%E6%99%AF%E8%89%B2%E3%81%AE%E6%84%8F%E5%91%B3 h_01K399DC8ZAEA86DD4W0181EM6=%E8%83%8C%E6%99%AF%E8%89%B2%E3%81%AE%E6%84%8F%E5%91%B3 h_01JK3QFQCKD1TV5G4N0KP85AWS=the-engagement-source-scheme h_01JK3QFQCK6C16SCW8EYQNS47F=%E6%B3%A8%E6%84%8F-1 prepare-campaign-mapping-source=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%BA%96%E5%82%99 h_01JJKFW5Z3QR107P3M111P4STG=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%BA%96%E5%82%99 h_01JJKFW5Z3ZSYET4HMWD7TWSD8=%E6%B3%A8%E6%84%8F-2 h_01JJKFW5Z3Q6F3DP0EMTNQRD8R=the-campaign-mapping-scheme prepare-data-for-attribution-job-ingestion=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B8%E3%83%A7%E3%83%96%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF%E3%81%AE%E6%B5%81%E3%82%8C h_01JJKFW5Z38W581F4CBW3T4CPZ=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%82%B8%E3%83%A7%E3%83%96%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF%E3%81%AE%E6%B5%81%E3%82%8C h_01JK5R1VPJ0WAF3WX4R1ECE0R7=campaign-mapping-source-ingestion h_01JK5R1VPJT41RF2EN8806ZY5C=conversion-source-ingestion h_01JK5R1VPJN8KTFTN21DA3619Y=engagement-source-ingestion h_01JK5R1VPJV6F5Y5JB3Q45R89B=inapp-data-ingestion create-and-connect-custom-data-sources=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E6%8E%A5%E7%B6%9A h_01JJKFW5Z3NKB0MB7GN2FC87H5=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E6%8E%A5%E7%B6%9A" />
