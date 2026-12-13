---
title: アプリ所有者向けアプリ一覧API
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2020-08-17T18:07:10Z'
  edited_at: '2026-11-26T18:58:59Z'
  id: 360011999877
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/360011999877
---
> **概要：** AppsFlyerアカウントに紐づく、有効なアプリと保留中のアプリの一覧を取得します。

<Image align="center" alt="mceclip0.png" src="https://files.readme.io/34b4b3d56ca5d7419830ba26701483f64ebb0a908e1e8e7ed65779bb89a14c67-24507752775313.png" />

アドネットワークは、<Anchor target="_blank" href="/partners/ja/docs/app-list-api-for-ad-networks">アドネットワーク向けアプリ一覧API</Anchor>を使用してください。

**関連情報**：<Anchor target="_blank" href="/marketers/ja/docs/about-advertiser-apis">広告主向けAPI一覧</Anchor>

<div id="get-app-list-api" />

## アプリ一覧取得API

以下では、このAPIを使用するために必要な情報を説明します。

**アプリ一覧取得の基本情報**

<div id="get-api-list-basics" />

<Accordion title="APIによる一覧取得の基本情報">

<table><thead><tr><th>カテゴリ</th><th>項目</th><th><span>説明</span></th></tr></thead><tbody><tr><td rowspan="3">リクエスト</td><td>HTTPメソッド</td><td><code>GET</code></td></tr><tr><td>パス</td><td><span>https://hq1.appsflyer.com/api/mng/apps</span></td></tr><tr><td>Authorizationヘッダー </td><td><ul><li>必須のAuthorizationヘッダーにBearerトークンを含めます。 </li><li>管理者は、管理画面から次の手順でトークンを取得できます：<a href="./managing-appsflyer-tokens" target="_blank">メールアドレスのドロップダウン＞APIトークンに移動し、V2.0トークンを取得します。</a> </li></ul></td></tr><tr><td rowspan="3"> レスポンス</td><td>結果</td><td>JSON形式で返されます。</td></tr><tr><td>リクエスト数の上限</td><td><ul><li>1分あたり20リクエスト</li><li>1日あたり100リクエスト</li></ul></td></tr><tr><td>レコード数の上限</td><td>1リクエストあたり1,000件。 1,000件を超えるレコードを取得する場合は、この記事で説明するページネーションのリクエストで、続きのデータを取得します。</td></tr></tbody></table>

</Accordion>

<div id="api-request" />

<Accordion title="APIリクエスト">

APIリクエストは、メソッド、パス、必須のcapabilitiesパラメータ、および任意のページネーション用パラメータで構成されます。トークンはAuthorizationヘッダーに含めます。

**メソッド**

```http
GET https://hq1.appsflyer.com/api/mng/apps
```

アプリ一覧取得の必須パラメータ：

| クエリパラメータ | 説明 |
| --- | --- |
|  | このAPIに必須のクエリパラメータはありません。 |

<div id="pagination-mechanism" />

#### **ページネーションの仕組み**

ページネーションは常に有効です。

**ページネーションの基本仕様：**

* 1リクエスト（1ページ）あたり最大1,000件のレコードが返されます。
* レスポンスのJSONには、ページネーションに関する次のキーが含まれます。
  * **meta.total\_items**：すべてのページで返されるレコードの合計件数。問い合わせ対象の*capabilities*権限が付与されているアプリの数を表します。
  * ページネーション用リンクには、次のキーがあります（以下のJSON例を参照）。
    * **links.prev**：前のリクエストがある場合に、前のページを生成するために使用したリクエスト。
    * **links.self**：現在のリクエスト。現在のJSON（ページ）を生成するために使用したリクエストです。
    * **links.next**：次のページを取得するためのリクエスト。 *next*キーがない場合は、最後のページです。

**次のいずれかの方法でページネーションを制御します。**

* ［推奨］JSON内の*links*を使用します。*links.next*キーがある場合は、その値を使用して次のページを取得するリクエストを作成します。 *links.next*キーが含まれないJSONを受け取るまで、これを繰り返します。
* *limit*パラメータと*offset*パラメータを*total\_items*キーと組み合わせて、プログラムで処理します。

**ページネーション用リンクのJSON例**

* 以下は2回目のリクエストの結果で、dataセクションには2件のレコードが含まれています（レコードは省略）。
* 返されるレコードの合計件数は6件です。
* **links.next**キーには、2ページ目にあたるレコード5と6を返すリクエストが含まれています。

```json
{                                                                                         
    "data": {[...]},   
    "meta": {
        "total_items": 6
    },
    "links": {
        "prev": "https://hq1.appsflyer.com/api/mng/apps?offset=0&limit=2",
        "self": "https://hq1.appsflyer.com/api/mng/apps?offset=2&limit=2",
        "next": "https://hq1.appsflyer.com/api/mng/apps?offset=4&limit=2"
    }
}
```

ページネーションのパラメータ（任意）：

| クエリパラメータ | 説明 |
| --- | --- |
| limit | 1回の呼び出しで返されるレコード数<ul><li>最大：1,000件</li><li>`limit`を送信しない場合は、自動的に1,000に設定されます。</li><li>例：`limit=2`</li><li>必須：いいえ</li></ul> |
| offset | 呼び出しで最初に返すレコードの位置。レコード番号は0から始まります。<ul><li>`offset`を送信しない場合は、自動的に0に設定されます。</li><li>例：`offset=2`</li><li>必須：いいえ</li></ul> |

</Accordion>

<div id="json-response" />

<Accordion title="JSONレスポンス">

| **キー** | **説明** |
| --- | --- |
| id | アプリID。例：`id123456789`、`com.myapp.com` |
| type | 常に`app`が返されます。 |
| name | アプリ名 |
| platform | iOSまたはAndroid |
| currency | アプリ固有の通貨コード |
| time\_zone | アプリ固有のタイムゾーン |
| total\_items | アカウントに登録されているアプリの数 |
| links | ページネーションの仕組み（パラメータのセクションで説明）<ul><li>prev：前のページの生成に使用した呼び出し</li><li>self：現在のページの生成に使用した呼び出し</li><li>next：次のページの生成に使用した呼び出し</li></ul> |

</Accordion>

<div id="get-app-list-curl-example-and-response" />

<Accordion title="アプリ一覧取得のcURLリクエスト例とレスポンス">

**cURLリクエスト**

以下は、任意のページネーション用パラメータを含む、呼び出し全体の例です。

```bash
cURL --location --request GET 'https://hq1.appsflyer.com/api/mng/apps?limit=1000&offset=0' \
-H 'Authorization: Bearer {API V2.0 token having more than 700 characters available to the admin in the dashboard.}' \
```

**JSONレスポンス**

```json
{
    "data": [
        {
            "id": "com.appsflyer.xpend_qa1",
            "type": "app",
            "attributes": {
                "name": "com.appsflyer.xpend_qa1",
                "platform": "android",
                "currency": "USD",
                "time_zone": "UTC"
            }
        },
        {
            "id": "com.abc.app",
            "type": "app",
            "attributes": {
                "name": "com.abc.app",
                "platform": "android",
                "currency": "USD",
                "time_zone": "UTC",
                "enable_retargetting": true
            }
        },
        {
            "id": "com.def.app",
            "type": "app",
            "attributes": {
                "name": "com.def.app",
                "platform": "android",
                "currency": "JPY",
                "time_zone": "UTC"
            }
        }
    ],
    "meta": {
        "total_items": 6
    },
    "links": {
        "self": "https://hq1.appsflyer.com/api/mng/apps?offset=0&limit=1000"
           }
}
```

</Accordion>

<div id="http-response-codes" />

<Accordion title="HTTPレスポンスコード">

| コード | メッセージ | 補足／トラブルシューティング |
| --- | --- | --- |
| 200 | OK | 有効なデータが返されました。 |
| 200 | OK | **症状**：データが返されない<br /><br />**対処方法**：Bearer認証のヘッダーに認証トークンが含まれていることを確認してください。 |
| 400 | Bad request | JSONに含まれるメッセージを確認してください。 |
| 401 | Unauthorized | **メッセージ**：認証トークンの形式が不正です。<br /><br />正しいトークンを使用していることを確認してください。トークンは700文字以上である必要があります。 |
| 404 | Not found | <ul><li>ネットワークやファイアウォールに関する問題を解決してください。</li><li>AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-server-ip-address-ranges-allowlisting">IPアドレスが許可リストに登録されている</Anchor>ことを確認してください。</li><li>最後に発行された最新のトークンを使用していることを確認してください。</li><li>データが見つかりません：アプリが見つかりませんでした。</li></ul> |
| 429 | Too many requests | レート制限を超えています。 |

</Accordion>

<div data-zendesk-anchors="get-app-list-api=%E3%82%A2%E3%83%97%E3%83%AA%E4%B8%80%E8%A6%A7%E5%8F%96%E5%BE%97api h_01KQS56KS2G7TD4VHZCHVP0W9S=%E3%82%A2%E3%83%97%E3%83%AA%E4%B8%80%E8%A6%A7%E5%8F%96%E5%BE%97api h_01KQS56KS26TY81ACBN2XBK3W2=get-api-list-basics h_01KQS56KS27NETZ4C5RY28V804=api-request pagination-mechanism=%E3%83%9A%E3%83%BC%E3%82%B8%E3%83%8D%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KQS56KS33VFVX099T1S2928G=%E3%83%9A%E3%83%BC%E3%82%B8%E3%83%8D%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KQS56KS3Q5EEVSSC7G1FEFXR=json-response h_01KQS56KS3EZCH1KBBQQKTXWYP=get-app-list-curl-example-and-response h_01KQS56KS3S04KDZ58J7XKQNCK=http-response-codes" />
