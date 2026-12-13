---
title: APIによるAudiencesへの追加識別子のアップロード
metadata:
  keywords:
    - Advertisers
    - Developers
    - Premium Feature
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2021-11-22T14:05:51Z'
  edited_at: '2026-11-18T18:31:37Z'
  id: 4411552670993
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/4411552670993
---
> **概要：** Audiences Additional Identifiers APIを使用し、BIやCRMなどの社内システムからAppsFlyer Audiencesにユーザー識別子を一括アップロードできます。識別子を基に、対象パートナーでより幅広いオーディエンスにアプローチできるようになります。

<div id="about-the-api" />

## APIについて

Audiences Additional Identifiers APIでは、社内システムから以下のユーザー識別子をAppsFlyer Audiencesに追加できます。

* 最大2つのハッシュ化したメールアドレス
* ハッシュ化した電話番号
* ハッシュ化したE164形式の電話番号

<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">アカウント単位のユーザー識別子の共有ポリシー</Anchor>に従い、これらの識別子をAudiencesのパートナーに送信するよう選択できます。パートナーは、対象のオーディエンスをより正確に識別できるようになります。すべての広告パートナーがすべての識別子に対応しているわけではありません。

<div id="when-should-i-use-this-api" />

### このAPIを使用する場面

このAPIは、大量の識別子データをアップロードするためのものです。通常は、一定期間に収集したデータを対象とします。たとえば、過去12か月間にアプリの全ユーザーから収集した、ハッシュ化済みのメールアドレスなどです。特定デバイスの識別子をリアルタイムに個別更新する場合は、AppsFlyer SDKまたはS2S-mobile APIで<Anchor target="_blank" href="/marketers/ja/docs/audiences-configure-additional-identifiers-for-partner-audience-creation">追加識別子を設定</Anchor>してください。

<div id="important" />

> 🚧 **重要**
>
> 追加識別子のすべての値は、**必ず**SHA256でハッシュ化してください。ハッシュ化されていない識別子は処理されません。
>
> **利用可能になる時期：** 正確に照合できるよう、このAPIはAppsFlyer SDKから主要な識別子を送信した**翌日以降**に使用できます（UTC基準）。たとえば、2022年1月3日（UTC）に送信した主要な識別子は、1月4日（UTC）以降にこのAPIで更新できます。

<div id="actions" />

## 操作

* [識別子の追加・変更](/docs/upload-additional-identifiers-to-audiences-via-api#addmodify-identifiers-put)
* [識別子の削除](/docs/upload-additional-identifiers-to-audiences-via-api#remove-identifiers-delete)

<div id="authentication" />

## 認証

リクエストには、アカウントの<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">AppsFlyer V2.0 APIトークン</Anchor>を含むHTTPヘッダーが必要です。アカウントの管理者に、AppsFlyerの管理画面からトークンを取得するよう依頼してください。

<div id="api-specifications-and-sample-code" />

## APIの仕様とコード例

<div id="addmodify-identifiers-put" />

<Accordion title="識別子の追加・変更（PUT）">

<span id="01ECF4ZD0T03JBV8DDH25MM01W"></span>**APIリクエストURL**

```json
https://hq1.appsflyer.com/api/audience-bulk-api/v1/additional-identifiers/app/{app-id}
```

| パラメータ | 説明 | 必須 |
| --- | --- | --- |
| `{app-id}` | 識別子を収集したアプリのアプリID（AppsFlyerの管理画面に表示される値） | はい |

<span id="01ECF4ZD0TWPH3DXV2YKN7G9B0"></span>**APIリクエスト本文**

```json
{
  "key_type": "<key_type>",
  "action": "add",
  "data": [
    {
      "key_value": "<key_value>",
      "identifiers": {
        "hashed_emails": [
          "<hashed_email_value>",
          "<hashed_email_value>"
        ],
        "phone_number_sha256": "<phone_number_sha256_value>",
        "phone_number_e164_sha256": "<phone_number_e164_sha256_value>"
      }
    },
    {
      "key_value": "<key_value>",
      "identifiers": {
        "hashed_emails": [
          "<hashed_email_value>",
          "<hashed_email_value>"
        ],
        "phone_number_sha256": "<phone_number_sha256_value>",
        "phone_number_e164_sha256": "<phone_number_e164_sha256_value>"
      }
    }
  ]
}
```

| パラメータ | 説明 | 必須 |
| --- | --- | --- |
| `{key_type}` | リクエストの各データ行で、ユーザーを一意に表すために使用する識別子。<br /><br />ここで指定した値は、リクエスト内のすべての行に適用されます。<br /><br />指定可能な値：<ul><li>idfa</li><li>gaid</li><li>idfv</li><li>customer\_user\_id</li><li>imei</li><li>oaid</li></ul> | はい |
| `{action}` | "add" | いいえ<br /><br />デフォルト値："add" |
| `{key_value}` | 指定したkey\_typeに対応する有効な識別子の値 | はい |
| \{identifiers\} | 追加する識別子の名前と値を含むオブジェクト：<ul><li>\{hashed\_emails\}</li><li>\{phone\_number\_sha256\}</li><li>\{phone\_number\_e164\_sha256\}</li></ul> | はい<ul><li>3つの識別子のうち、少なくとも1つの値を含める必要があります。</li></ul> |
| `{hashed_emails}` | ハッシュ化したメールアドレスを最大2つ含む配列<br /><br />形式：<ul><li>小文字</li><li>空白なし</li><li>SHA256でハッシュ化</li></ul>ハッシュ化前の値の例：name@domain.com | いいえ |
| `{phone_number_sha256}` | 電話番号（下記の注意を参照）<br /><br />形式：<ul><li>記号、英字、先頭のゼロは使用不可</li><li>国番号を含める</li><li>SHA256でハッシュ化</li></ul>ハッシュ化前の値の例：<br /><br />442070313000 | いいえ |
| `{phone_number_e164_sha256}` | E164形式の電話番号（下記の注意を参照）<br /><br />形式<ul><li>E164形式の電話番号</li><li>SHA256でハッシュ化</li></ul>ハッシュ化前の値の例：<br /><br />+442070313000 | いいえ |

<div id="notes" />

> 📘 **注意**
>
> * 広告パートナーによって、対応する電話番号の形式が異なります。電話番号を追加する場合は、*phone\_number\_sha256*と*phone\_number\_e164\_sha256*の両方を送信することを推奨します。
> * `customer_user_id`は、このセクションのほかの記事でCUID（カスタマーユーザーID）と呼んでいる識別子と同じです。 `key_type`が`customer_user_id`の場合、アカウントのCUIDの値を`key_value`として使用します。この識別子やほかの対応識別子については、<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">Audiencesのユーザー識別子の共有ポリシー</Anchor>を参照してください。

**制限事項**

**識別子の追加・変更**リクエストには、以下の制限が適用されます。

* 既存の値がある場合は、リクエストで送信した値で上書きされます。
* `{data}`オブジェクトは、1リクエストにつき最大4,000行（key\_values）を含められます。

**識別子を追加するリクエストの例**

```json
HTTP PUT
body:
{
  "key_type": "idfv",
  "action": "add",
  "data": [
    {
      "key_value": "CDDA802e-AAAA-BBBB-CCCC-DDDDDDDDDDDD",
      "identifiers": {
        "hashed_emails": [
          "34d31be18022626de6b311d6a76e791176d2691b6eef406f524d8f56364c187a",
          "d8c2aec999baad2464e521873ee4465caaf7ff6db8c8b4a25b09ca07694e4dee"
        ],
        "phone_number_sha256": "6c91c4c640f6ef0162833260db4f13dec0df2b683092f4dba7e874bef1acea37",
        "phone_number_e164_sha256": "f3d7e96c73fb0de1b66acfce541d7af758fbd4f3fa3af0ea4e10110000d3625e"
      }
    }
  ]
}
```

</Accordion>

<div id="remove-identifiers-delete" />

<Accordion title="識別子の削除（PUT）">

**APIリクエストURL**

```json
https://hq1.appsflyer.com/api/audience-bulk-api/v1/additional-identifiers/app/{app-id}
```

| パラメータ | 説明 | 必須 |
| --- | --- | --- |
| `{app-id}` | 識別子を収集したアプリのアプリID（AppsFlyerの管理画面に表示される値） | はい |

**APIリクエスト本文**

```json
{
  "key_type": "<key_type>",
  "action": "remove",
  "data": [
    {
      "key_value": "<key_value>",
      "identifiers": [
        "hashed_emails",
        "phone_number_sha256",
        "phone_number_e164_sha256"
      ]
    },
    {
      "key_value": "<key_value>",
      "identifiers": [
        "hashed_emails",
        "phone_number_sha256",
        "phone_number_e164_sha256"
      ]
    }
  ]
}
```

| パラメータ | 説明 | 必須 |
| --- | --- | --- |
| `{key_type}` | リクエストの各データ行で、ユーザーを一意に表すために使用する識別子。<br /><br />ここで指定した値は、リクエスト内のすべての行に適用されます。<br /><br />指定可能な値：<ul><li>idfa</li><li>gaid</li><li>idfv</li><li>customer\_user\_id</li><li>imei</li><li>oaid</li></ul> | はい |
| `{key_value}` | 指定したkey\_typeに対応する有効な識別子の値 | はい |
| `{action}` | "remove" | いいえ<br /><br />デフォルト値："add" |
| \{identifiers\} | 値を削除する識別子の名前を含む配列：<ul><li>\{hashed\_emails\}</li><li>\{phone\_number\_sha256\}</li><li>\{phone\_number\_e164\_sha256\}</li></ul> | はい<ul><li>3つの識別子のうち、少なくとも1つを含める必要があります。</li></ul> |

**制限事項**

`{data}`オブジェクトは、1リクエストにつき最大4,000行（key\_values）を含められます。

**識別子を削除するリクエストの例**

```json
HTTP PUT
body:
{
  "key_type": "gaid",
  "action": "remove",
  "data": [
    {
      "key_value": "cdda802e-aaaa-bbbb-cccc-dddddddddddd",
      "identifiers": [
        "hashed_emails",
        "phone_number_sha256",
        "phone_number_e164_sha256"
      ]
    }
  ]
}
```

</Accordion>

<div id="responses" />

<Accordion title="レスポンス">

| コード | メッセージ | 説明 |
| --- | --- | --- |
| 202 | 処理を受け付けました | 次回の処理期間にリクエストを適用します。 |
| 400 | リクエスト本文には有効なkey\_typeが必要です | 以下のkey\_typesに対応しています。<ul><li>idfa</li><li>gaid</li><li>idfv</li><li>customer\_user\_id</li><li>imei</li><li>oaid</li></ul> |
| 400 | リクエストのdataには、少なくとも1つの要素が必要です | データリストは空にできません。 |
| 400 | 1つのリクエストのdataは、4,000件を超えることはできません | データリストは最大4,000行まで含められます。 |
| 400 | リクエストのdataに、無効な要素が多すぎます | 変更するデータの10%超が、仕様に適合していません。 |
| 404 | AppsFlyer ｜ ページが見つかりません | 以下を確認してください。<ul><li>APIリクエストURLの`{app-id}`が正しいこと。</li><li>HTTPヘッダーに正しい<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">AppsFlyer V2.0 APIトークン</Anchor>が含まれていること。アカウントの管理者は、AppsFlyerの管理画面からこのトークンを取得できます。</li></ul> |

**レスポンスの例**

```json
{
"message": "Accepted for processing",
"received": 1000,"invalid": 2,
"trace-id": "698ed323-c787-45b5-b792-463c67c94064"
}
```

```json
{
"error": "Request body must have a valid key_type",
"trace-id": "18a5f685-ea4d-4ca9-beab-a542a3786d12"
}
```

```json
{
"error": "Request must have 'data' with at least 1 element",
"trace-id": "c155a7fa-b573-4efe-9bfb-5ae7de40e7fd"
}
```

```json
{
"error": "Request 'data' should not exceeds the size of 4000 in a single request”,
"trace-id": "b325a7fa-b573-4efe-9bfb-5ae7de40e72c"
}
```

```json
{
"error": "Request data has too many invalid 'data' elements",
"valid": 2,
"invalid": 30,
"trace-id": "33551c1d-5682-405e-a959-c8729ca74735"
}
```

</Accordion>

<div id="rate-limitations" />

<Accordion title="リクエスト数の制限">

* 毎秒5リクエスト
* 毎分350リクエスト

</Accordion>

<div data-zendesk-anchors="api-overview=api%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HNZP1Y2MQ8W25SNP2XVNZ7WW=api%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 when-should-i-use-this-api=%E3%81%93%E3%81%AEapi%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E9%9D%A2 h_01HNZP1Y2MJY56TMN6QH4BVRPA=%E3%81%93%E3%81%AEapi%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E9%9D%A2 h_01HNZP1Y2MX414NJ49BCVW7KZC=%E9%87%8D%E8%A6%81 methods=%E6%93%8D%E4%BD%9C h_01HNZP1Y2MS5V43XS008GG4S32=%E6%93%8D%E4%BD%9C authentication=%E8%AA%8D%E8%A8%BC h_01HNZP1Y2MH2Y4P8ZT4SVM5GM2=%E8%AA%8D%E8%A8%BC api-specifications-and-sample-code=api%E3%81%AE%E4%BB%95%E6%A7%98%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B h_01HNZP1Y2MR0GCCA1916RMB6GJ=api%E3%81%AE%E4%BB%95%E6%A7%98%E3%81%A8%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B h_01HNZP1Y2M1N548KSMA6MQ601W=addmodify-identifiers-put h_01HNZP1Y2P2VVV4WT88D82QXJ4=%E6%B3%A8%E6%84%8F h_01HNZP1Y2Q0FAQQE3MTZ8B3FFS=remove-identifiers-delete h_01HNZP1Y2QK2J8ERP1SQTYB20C=responses h_01HNZP1Y2Q1WZCN2TCEAS6HB2X=rate-limitations" />
