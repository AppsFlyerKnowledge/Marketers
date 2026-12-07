---
title: PBA向けWebサーバー間イベントAPI（Web-S2S）
metadata:
  keywords:
    - SDK
    - Developers
    - pba
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2020-03-23T23:59:00Z'
  edited_at: '2026-11-18T18:26:04Z'
  id: 360006997298
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360006997298
---
> **概要：** Webサーバー間（Web-S2S）イベントAPIを使用して、Web SDKで送信されないイベントやコンバージョンをPBAに送信します。

<Image align="center" alt="5107_Infographic_Web_S2S_759x270_option1.jpg" src="https://files.readme.io/11ea958806271989fc6d01a1588762c0ae7313636968d5b878131a4b07d8eaf5-360007722397.jpg" />

<div id="web-server-to-server-events-api-for-pba" />

## PBA向けWebサーバー間イベントAPI

People-Based AttributionのWeb-S2S APIは、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide">Web SDK</Anchor>を補完するものです。Webサイトに関連して発生するイベントのうち、Web SDKでは取得できないイベントを送信できます。たとえば、Webサイトの訪問者（Webユーザー）がオンライン決済イベントを発生させ、バックエンドシステムが処理する場合などです。バックエンドは、処理後にS2S APIを使用してAppsFlyerにイベントを送信します。

S2S APIで送信したイベントは、以下のように扱われます。

* Web SDKから送信されたイベントと同様に記録されます。
* コンバージョンイベントに設定されている場合、PBAダッシュボードに含まれます。
* PBAローデータでは、*event\_sourceフィールド*に*web S2S*が設定されます。

<div id="api-use-instructions" />

## APIの使用方法

以下の説明に従って、API呼び出しを作成してください。

| 番号 | 項目 | 補足 |
| --- | --- | --- |
| 1 | 一意のユーザーID | <ul><li>利用できる中で、ユーザーを最も確実に識別できる一意のIDを送信してください。ユーザーIDは、データ分析に大きく影響します。</li><li>customerUserIdを送信することを推奨します。利用できない場合は、Web SDKがWebサイトに設定するCookie IDであるafUserIdを送信してください。</li><li>カスタマーユーザーID（<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">CUID</Anchor>）と[afUserId](/docs/web-server-to-server-events-api-for-pba-web-s2s#extracting-the-web-sdk-afuserid)を関連付けるたびに、両方のIDを含むsetCuID()メッセージを送信してください。</li></ul> |
| 2 | タイムスタンプ | <ul><li>AppsFlyerは、受信したイベントのタイムスタンプを厳密に検証します。</li></ul><ul><li>**遅れて到着するイベント：** イベントが、その発生日に対して設けられた24時間の受信猶予内に到着した場合、元のタイムスタンプのまま受け付けます。**たとえば**、月曜日のタイムスタンプ（2025-08-18 23:59 UTC）を持つイベントは、**火曜日の**23:59:59 UTCまでに送信されれば、そのタイムスタンプが維持されます。同じイベントを火曜日の23:59:59 UTCより後に送信すると、タイムスタンプはサーバーの受信時刻に上書きされます。</li><li>**未来のタイムスタンプ：** 実際の到着時刻より後のタイムスタンプは使用できません。このようなタイムスタンプも、サーバーの受信時刻に上書きされます。</li></ul><ul><li>タイムスタンプはUTCを基準とします。必要に応じて、パラメータに設定する前に、現地時刻からUTCに変換してください。</li></ul> |
| 3 | 収益と通貨 | eventValueに収益と通貨を含める場合も、*eventRevenueCurrency*と*eventRevenue*を設定する必要があります。ダッシュボードでは、これらのパラメータを使用するためです。 |

<div id="api-basics" />

<Accordion title="APIの基本情報">

APIの実装には、ダッシュボードで確認できる以下の認証情報が必要です。

* バンドルID（ブランドバンドルID）
* Web Devキー

**認証情報を取得するには：**

1. AppsFlyerの上部メニューで、**マイアプリ** > **［ブランドバンドルを表示］*を選択します。***  
   バンドルの一覧が表示されます。
2. 対象バンドルの以下の値をコピーして控えます。
   * ***ブランドバンドルID***
   * ***Web Devキー***

<div id="web-s2s-api-basics" />

#### Web S2S APIの基本情報

| パス | `https://webs2s.appsflyer.com/v1/bundleId/method`<ul><li>`bundleId`：ダッシュボードで確認できるアプリのバンドルIDです。</li><li>`method`は、以下のいずれかです。<ul><li>[event](/docs/web-server-to-server-events-api-for-pba-web-s2s#event-method)：送信対象のバックエンドイベントが発生した際に送信します。</li><li>[setCuId：afUserId](/docs/web-server-to-server-events-api-for-pba-web-s2s#setcuid-method)とCUIDを関連付ける際に送信します。</li></ul></li></ul> |
| --- | --- |
| HTTPメソッド | `POST` |
| 対応するコンテンツタイプ | `application/json` |
| JSONペイロードの制限 | JSONペイロードのサイズ：最大1KB |
| レート制限 | POSTリクエストの上限：1分あたり60,000件。上限の引き上げについては、担当CSMにお問い合わせください。 |
| TLS | <ul><li>TLS 1.2以降</li><li><Anchor target="_blank" href="/marketers/ja/docs/appsflyer-https-ssl-encryption-policy-support#送信メッセージappsflyerがクライアントとなる場合">対応する暗号スイート</Anchor></li></ul> |

</Accordion>

<div id="setcuid-method" />

<Accordion title="setCuIdメソッド">

| メソッド名 | setCuId |
| --- | --- |
| 用途 | Webサイト訪問者にCUIDを関連付ける際に使用します。たとえば、Webの`afUserId`とカスタマーユーザーIDを関連付けるたびに使用します。これにより、PBAは複数のソースから得たデータを照合できます。 Webサイト上の<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#identifying-users-using-customer-user-id-cuid">setCustomerUserId</Anchor>と同様の役割です。 |
| メソッドのパス | `https://webs2s.appsflyer.com/v1/bundleId/setcuid` |
| ペイロード | JSONペイロードは、以下のパラメータで構成されます。すべてのパラメータが必須です。<ul><li>[customerUserID](/docs/web-server-to-server-events-api-for-pba-web-s2s#setcuid-method)</li><li>[afUserId](/docs/web-server-to-server-events-api-for-pba-web-s2s#extracting-the-web-sdk-afuserid)</li><li>[webDevKey](/docs/web-server-to-server-events-api-for-pba-web-s2s#webdevkey)</li></ul> |

<div id="curl-example-setcuid" />

#### setCuIdのcurlサンプル

```bash
curl --location --request POST 'https://webs2s.appsflyer.com/v1/bundleId/setcuid' \
--header 'Accept-Encoding: application/json' \
--header 'Content-Type: application/json' \
--data-raw '{
	"customerUserId": "1234567890abcdef",
	"afUserId":"9999999-f848-4963-a091-568f0bf9a361",
        "webDevKey" : "99999999-9999-9999-9999-999999999999"}
```

</Accordion>

<div id="event-method" />

<Accordion title="eventメソッド">

| メソッド名 | event |
| --- | --- |
| 用途 | 送信 |
| メソッドのパス | `https://webs2s.appsflyer.com/v1/bundleId/event` |
| 詳細情報 | 本記事の[eventメソッドの詳細](/docs/web-server-to-server-events-api-for-pba-web-s2s#eventメソッドの詳細)セクションには、ペイロードの詳細、curlサンプル、Pythonサンプル、テスト方法が記載されています。 |

</Accordion>

<div id="event-method-details" />

## eventメソッドの詳細

<div id="payload-parameters" />

<Accordion title="ペイロードのパラメータ">

ペイロードのパラメータは、ユーザー識別子とイベントパラメータに分かれます。

* ユーザーID：<mark>ユーザーIDのパラメータを少なくとも1つ送信する必要があります。</mark>
* イベント：必須パラメータに加え、必要に応じて任意のパラメータを送信します。

<div id="user-identifier-parameters-send-at-least-one-parameter" />

#### ユーザー識別子のパラメータ（少なくとも1つ送信）

| ユーザーIDのパラメータ | 説明 |
| --- | --- |
| <span id="customeruserid"></span>customerUserId | <Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">カスタマーユーザーID（CUID）</Anchor>は、ユーザー側で設定する一意の識別子です。<ul><li>AppsFlyerにイベントを送信する際は、送信方法にかかわらず、同じ識別子を使用してください。つまり、Web SDK、モバイルSDK、S2S APIで同じ識別子を使用します。</li><li><Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#setting-customer-user-id-after-signup">Web SDKのカスタマーユーザーID</Anchor></li><li>形式：文字列</li><li>例：`"customerUserId" : "663274"`</li><li>対応するローデータフィールド：`customer_user_id`</li></ul> |
| <span id="afuserid"></span>afUserId | Webサイトを訪問する各ユーザーに、Web SDKが割り当てる一意のユーザーIDです。 Cookieの値をバックエンドサーバーに渡す必要があります。<ul><li>Cookieの詳細：<ul><li>名前：afUserId</li><li>値：この値を*afUserId*に設定します。</li><li>ドメイン：website-domain</li></ul></li><li>例：`"afUserId" : "unique_cookie_uuid"`</li><li>対応するローデータフィールド：`af_web_id`</li></ul> |

<div id="event-parameters" />

#### イベントパラメータ

| パラメータ名 | 必須 | 説明 |
| --- | --- | --- |
| <span id="webdevkey"></span>webDevKey | はい | ダッシュボードで確認できる[Web Devキー](/docs/web-server-to-server-events-api-for-pba-web-s2s#getting-the-web-dev-key)を設定します。<ul><li>例：`"webDevKey" : "ffffffff-ffff-ffff-ffff-ffffffffffff"`</li></ul> |
| <span id="eventtype"></span>eventType | はい | AppsFlyerが内部で使用するイベント属性の識別子です。常に*EVENT*を設定します。<ul><li>例：`"eventType" : "EVENT"`</li></ul> |
| <span id="eventname"></span>eventName | はい | <ul><li>PBA設定でマーケターが指定した<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#web-event-settings">コンバージョンイベントのリスト</Anchor>に基づき、このパラメータでコンバージョンイベントとそれ以外のイベントを区別します。</li><li>マーケターのコンバージョンの定義と一致する値を設定してください。</li><li>形式：文字列</li><li>例：`"eventName" : "web_purchase"`</li><li>対応するローデータフィールド：`event_name`</li></ul> |
| <span id="timestamp"></span>timestamp | いいえ | イベントの発生時刻（ミリ秒単位）です。 13桁の<Anchor target="_blank" href="https://www.unixtimestamp.com/">Unixタイムスタンプ</Anchor>として送信します。<ul><li>タイムスタンプを送信しない場合は、サーバー時刻が設定されます。</li><li>**到着が遅れたイベントには、その時点のサーバー時刻がタイムスタンプとして設定されます。** 到着が遅れたイベントとは、イベント発生の翌日のUTC午前0時より後に到着したものを指します。たとえば、月曜日に発生したイベントは、火曜日のUTC午前0時より前に処理される**必要があります**。</li><li>現在のサーバー時刻より未来のタイムスタンプを持つイベントには、サーバー時刻が設定されます。</li><li>形式：整数</li><li>例：`"timestamp" : 1584835200123`</li><li>対応するローデータフィールド：`event_time`</li></ul> |
| <span id="eventvalue"></span>eventValue | いいえ | イベントの内容を表すパラメータのマップです。商品のSKUや明細ごとの価格など、詳細なアプリ内イベントの情報を送信するために使用します。<ul><li>**収益に関する注意**このパラメータには、収益の詳細を設定できます。その場合も、*eventRevenue*と*eventRevenueCurrency*を別途設定する必要があります。</li></ul><ul><li>形式：JSON</li><li>例：SKUがABC123、色が青、単価が3.99米ドルの商品情報を送信するには、eventValueを以下のように設定します。<br />`{"Purchase": {"sku" : "ABC123", "color": "blue", "unit_price":3.99,"currency": "USD"}}`</li><li>上限：1,000文字。超過した部分は切り捨てられるため、上限を超えないようにしてください。</li><li>対応するローデータフィールド：`event_value`</li></ul> |
| <span id="eventrevenuecurrency"></span>eventRevenueCurrency | いいえ | 収益イベントの通貨コードです。<Anchor target="_blank" href="https://en.wikipedia.org/wiki/ISO_4217">ISO 4217</Anchor>に準拠した3文字の通貨コードを使用します。<ul><li>デフォルト：USD</li><li>形式：文字列</li><li>例： `"eventRevenueCurrency" : "EUR"`</li><li>対応するローデータフィールド：`event_revenue_currency`</li></ul> |
| <span id="eventrevenue"></span>eventRevenue | いいえ | イベントに関連付ける収益（金額）です。<br /><br />**注意：** *eventValue*で収益を送信する場合は、*eventRevenue*でも送信し、eventRevenueCurrencyを設定してください。<ul><li>負の値も使用できます。たとえば、払い戻しに使用できます。</li><li>形式：浮動小数点数</li><li>値の例：`1` `1.2` `1234.20` `-1234.20`</li><li>対応するローデータフィールド：`event_revenue`</li></ul> |
| <span id="eventcategory"></span>~~eventCategory~~ | いいえ | このパラメータは非推奨で、将来システムから削除される予定です。代わりにeventValueを使用してください。 |
| <span id="eventlabel"></span>~~eventLabel~~ | いいえ | このパラメータは非推奨で、将来システムから削除される予定です。代わりにeventValueを使用してください。 |
| <span id="referrer"></span>referrer | いいえ | HTTPリファラ<ul><li>形式：文字列</li><li>例：`"referrer" : "https://www.google.com/"`</li><li>対応するローデータフィールド：`http_referrer`</li></ul> |
| <span id="useragent"></span>userAgent | いいえ | ブラウザからサーバーに送信される<Anchor target="_blank" href="https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/User-Agent">User-Agentリクエストヘッダー</Anchor>です。<ul><li>デバイスの種類の判定に役立つため、可能な限り送信してください。</li><li>形式：文字列</li><li>例：`"userAgent" : "Chrome/80.0.3987"`</li><li>対応するローデータフィールド：`user_agent`</li></ul> |
| <span id="ip"></span>ip | いいえ | ユーザーのIPアドレス<ul><li>可能な限り、このフィールドの値を送信してください。ユーザーの<Anchor target="_blank" href="/marketers/ja/docs/determine-user-location">位置情報</Anchor>の判定に役立ちます。</li></ul><ul><li>形式：文字列</li><li>例：`"ip": "192.0.2.1"`</li><li>対応するローデータフィールド：`ip`</li></ul> |

</Accordion>

<div id="curl-example" />

<Accordion title="curlサンプル">

```bash
curl --location --request POST 'https://webs2s.appsflyer.com/v1/bundleId/event' \
--header 'Accept-Encoding: application/json' \
--header 'Content-Type: application/json' \
--data-raw '{
	"customerUserId": "1234567890abcdef",
	"afUserId":"9999999-f848-4963-a091-568f0bf9a361",
    "webDevKey" : "99999999-9999-9999-9999-999999999999",
    "ip" : "192.0.2.1",
	"eventType":"EVENT",
	"timestamp" : 1234567890123,
	"eventName":"my_web_event",
	"eventRevenueCurrency" : "EUR",
	"eventRevenue" : 1234.56,

		"eventValue": {
		"purchase":{
		 "shoes": "color",
		 "quantity" : "3",
		 "Revenue" : "1234.56",
		 "Currency" : "ZAR"
		}
	}

}'
```

</Accordion>

<div id="python-example" />

<Accordion title="Pythonサンプル">

```python
''' using the requests python package, install using pip install requests  '''
import requests
url = "https://webs2s.appsflyer.com/v1/bundleId/event"
payload = {
    "customerUserId": "1234567890abcdef",
    "afUserId": "9999999-f848-4963-a091-568f0bf9a361",
    "webDevKey": "99999999-9999-9999-9999-999999999999",
    "ip": "192.0.2.1",
    "eventType": "EVENT",
    "timestamp": 1234567890123,
    "eventName": "my_web_event",
    "eventRevenenuCurrency": "EUR",
    "eventRevenue": 1234.56,
    "eventValue":
        {
            "purchase":
            {
                "shoes": "color",
                "quantity": "3",
                "Revenue": "1234.56",
                "Currency": "ZAR"
            }
        }
    }
headers = {
    'Accept-Encoding': 'application/json',
    'Content-Type': 'application/json'
}
response = requests.request("POST", url, headers=headers, json=payload)
print(response.text.encode('utf8'))
```

</Accordion>

<div id="testing" />

<Accordion title="テスト">

テストのために、以下の手順でイベントを数件送信してください。

1. イベントを送信します。
2. 戻りコードが200 OKであることを確認します。それ以外の場合は、戻りコードとエラーメッセージを参照して修正してください。
3. 送信したイベントがPBAローデータに反映されるまで、UTC午前0時から数時間お待ちください。 PBAデータは1日に1回処理されるため、待機する必要があります。

</Accordion>

<div id="additional-information" />

## 補足情報

<div id="getting-the-web-dev-key" />

<Accordion title="Web Devキーの取得">

**Web Devキーを取得するには：**

1. AppsFlyerで***マイアプリ***タブを開きます。
2. ［ブランドバンドルを表示］**をクリックします。**

   <Image align="center" alt="GetWebDevKeyPba_us-en.pn" src="https://files.readme.io/e6fdec52461790183f1b12f540db51235a0bb01d3489084ed78a40e96e207495-360007733958.png" />
3. 対象の**Web Devキーをコピーします。**

</Accordion>

<div id="extracting-the-web-sdk-afuserid" />

<Accordion title="Web SDKのafUserIDの取得">

* `afUserId`は、ユーザーがWebサイトを初めて訪問したときに、Web SDKが設定する一意の識別子です。
* `afUserId`が必要な場合は、以下のいずれかの方法で取得してください。

<div id="get-afuserid-from-the-http-cookie-header" />

#### **HTTP CookieヘッダーからのafUserIdの取得**

* `afUserId`は、Webサイトへのリクエスト時に、訪問者のブラウザから送信されます。
* 必要に応じて、HTTP Cookieヘッダーから取得してください。

<div id="viewing-afuserid-in-the-visitors-browser" />

#### **訪問者のブラウザでのafUserIdの確認**

* `afUserId`は、トラブルシューティングやデバッグのために、訪問者のブラウザで確認できます。
* 確認するには、訪問者がWeb SDKを実装したページに、少なくとも1回アクセスしている必要があります。
* `afUserId`を保持するCookieは、自社ドメインのファーストパーティCookieです。
* 以下の手順は、Chrome 81を使用して作成されています。ブラウザやOSによって、操作が異なる場合があります。

**訪問者のブラウザからafUserIdを取得するには：**

1. ブラウザでWebサイトを開きます。
2. 右クリックし、***検証***  
   を選択します。ブラウザの要素検証ウィンドウが開きます。

   <Image align="center" alt="S2S_inspect.jpg" src="https://files.readme.io/d1608d0085cb5333ad9631acdfb5306398f0388f42b5b3a333493daad8923385-360008059697.jpg" />
3. （A）***Application***タブを開きます。
4. サイドメニューで、（B）Cookiesを展開します。
5. Webサイトを選択します。表示されない場合は、ブラウザを再読み込みしてください。
6. （C）***filter***欄に、`afUserId`を入力します。  
   afUserIDの値が表示されます。

</Accordion>

<div id="response-codes" />

<Accordion title="レスポンスコード">

| レスポンスコード | メッセージ | 対応方法 |
| --- | --- | --- |
| 200 | OK |  |
| 404 | Not found | <ul><li>エンドポイントを確認してください。</li><li>バンドルIDが正しいことを確認してください。</li></ul> |
| 400 | Bad request | <ul><li>JSONにエラーがあります。詳細はエラーメッセージを確認してください。</li></ul> |

</Accordion>

<div id="troubleshooting" />

<Accordion title="トラブルシューティング">

* 症状：HTTP戻りコードが返されない。  
  解決方法：AppsFlyerサーバーを<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-server-ip-address-ranges-allowlisting">許可リストに追加</Anchor>してください。

</Accordion>

<div id="release-notes" />

<Accordion title="リリースノート">

<table><caption>Web SDKのリリースノート</caption><thead><tr><th>日付 </th><th>エンドポイントのバージョン\*</th><th>補足</th></tr></thead><tbody><tr><td>2020-05-12</td><td>1</td><td> 初回リリース</td></tr><tr><td>2020-05-24</td><td>1</td><td> </td></tr></tbody><tfoot><tr><td colspan="3">\* バージョン番号は、エンドポイントのバージョン番号を示します。 <code>https://webs2s.appsflyer.com/v1/<var>method</var></code> </td></tr></tfoot></table>

</Accordion>

<div data-zendesk-anchors="web-servertoserver-events-api-for-pba=pba%E5%90%91%E3%81%91web%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E9%96%93%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88api h_01HKW2YAW4HHYK27F41HC3B24Y=pba%E5%90%91%E3%81%91web%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E9%96%93%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88api api-use-instructions=api%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 h_01HKW2YAW4DCESP3MNY9D4GTFK=api%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 h_01HKW2YAW4Z6G8HEVJJHCVG9G3=api-basics web-s2s-api-basics=web-s2s-api%E3%81%AE%E5%9F%BA%E6%9C%AC%E6%83%85%E5%A0%B1 h_01HKW2YAW4XDKZ3YGAHAP3AG2T=web-s2s-api%E3%81%AE%E5%9F%BA%E6%9C%AC%E6%83%85%E5%A0%B1 h_01HKW2YAW4YFK2WWKM0VB8AGNN=setcuid-method curl-example-setcuid=setcuid%E3%81%AEcurl%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB h_01HKW2YAW5SJFKGTNRGRKN6NCJ=setcuid%E3%81%AEcurl%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB h_01HKW2YAW5A9TJGZG08K4ZW69C=event-method event-method-details=event%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E8%A9%B3%E7%B4%B0 h_01HKW2YAW53H43SCYTDXAYBDHX=event%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E8%A9%B3%E7%B4%B0 h_01HKW2YAW5WDPMXDKA3X4HZBD2=payload-parameters user-identifier-parameters-send-at-least-one-parameter=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E5%B0%91%E3%81%AA%E3%81%8F%E3%81%A8%E3%82%821%E3%81%A4%E9%80%81%E4%BF%A1 h_01HKW2YAW5RR4Q2PCWC9717ACG=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E5%B0%91%E3%81%AA%E3%81%8F%E3%81%A8%E3%82%821%E3%81%A4%E9%80%81%E4%BF%A1 event-parameters=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF h_01HKW2YAW5G46ZV4Z0CYEWB011=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF h_01HKW2YAW56HZ0WYRWNBATB8WR=curl-example h_01HKW2YAW5A78VREGZEZ12XMPE=python-example h_01HKW2YAW59JSCCACGD2H153M5=testing additional-information=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01HKW2YAW5D4N3SYA625F10YFW=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01HKW2YAW5HV506YV5328ME236=getting-the-web-dev-key h_01HKW2YAW52T0KME7P2CRQ6WBR=extracting-the-web-sdk-afuserid get-afuserid-from-the-http-cookie-header=http-cookie%E3%83%98%E3%83%83%E3%83%80%E3%83%BC%E3%81%8B%E3%82%89%E3%81%AEafuserid%E3%81%AE%E5%8F%96%E5%BE%97 h_01HKW2YAW5FK04C3AWCXGP1XAW=http-cookie%E3%83%98%E3%83%83%E3%83%80%E3%83%BC%E3%81%8B%E3%82%89%E3%81%AEafuserid%E3%81%AE%E5%8F%96%E5%BE%97 viewing-afuserid-in-the-visitors-browser=%E8%A8%AA%E5%95%8F%E8%80%85%E3%81%AE%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%81%A7%E3%81%AEafuserid%E3%81%AE%E7%A2%BA%E8%AA%8D h_01HKW2YAW5CT2WZ229KJD2FWYK=%E8%A8%AA%E5%95%8F%E8%80%85%E3%81%AE%E3%83%96%E3%83%A9%E3%82%A6%E3%82%B6%E3%81%A7%E3%81%AEafuserid%E3%81%AE%E7%A2%BA%E8%AA%8D h_01HKW2YAW5HTV9N4ZEJJ99RBN0=response-codes h_01HKW2YAW6MG7VNQJAB1Q37K6T=troubleshooting h_01HKW2YAW6RM6VJKFECT0ETGTG=release-notes" />
