---
title: OpenDSR APIリクエストの送信
metadata:
  keywords:
    - Advertisers
    - GDPR
    - Developers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2022-12-12T09:14:00Z'
  edited_at: '2026-11-26T15:05:39Z'
  id: 11332840660625
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/11332840660625
---
> **At a glance:** この記事は、アプリの利用状況とアトリビューションを記録するためにAppsFlyerプラットフォームを利用しているお客様（広告主、またはアプリ所有者）を対象としています。アプリ所有者は、GDPR（欧州）、CCPA（カリフォルニア州）、LGPD（ブラジル）、PDPA（タイ）、PIPA（韓国）など、適用されるデータ保護法に対応するため、OpenDSR（データ主体からのリクエスト）APIを実装します。

<strong>法務担当者からのご案内：</strong><em>ここに記載する内容は、法的助言ではありません。情報提供と利便性のために掲載しています。 GDPRやCCPA、その他の法令が自社に適用されるかどうか、またどのように適用されるかを、法務担当者やその他の専門家と十分に確認してください。</em>お客様とAppsFlyerの間のプライバシーに関する取り決めは、<Anchor target="_blank" href="https://www.appsflyer.com/services-privacy-policy">AppsFlyerサービスプライバシーポリシー</Anchor>に基づきます。このサービスプライバシーポリシーに関するご質問やデータ保護責任者へのご連絡は、[privacy@appsflyer.com](mailto:privacy@appsflyer.com)までメールでお問い合わせください。一般データ保護規則の第27条に基づくAppsFlyerのEU域内代理人は、AppsFlyer Germany GmbH（住所：Schönhauser Allee 180, 10119 Berlin, Germany、連絡先：[privacy@appsflyer.com](mailto:privacy@appsflyer.com)、+49-30-166373500）です。

<div id="privacy-regulations" />

## プライバシー関連法令

この記事でいうプライバシー関連法令には、以下の表に記載する法令が含まれます。

| 法令 | ロゴ | 説明 |
| --- | --- | --- |
| GDPR | ![GDPR.png](https://files.readme.io/c3eb63a14b95bda24478f1d8fec75bcc59789157c4e53ffb44ab77ccd6dfe091-12830387561233.png) | 一般データ保護規則（GDPR）は、欧州連合の市民のデータ保護とプライバシーに関するEUの規則です。 |
| CCPA | ![CCPA.png](https://files.readme.io/57988a70f4e8395b9562fce9e424348cd7d61401ec7ca0ff32de518a093eb4dc-12830389364241.png) | カリフォルニア州消費者プライバシー法 |
| LGPD | ![LGPD.png](https://files.readme.io/4e50bdc8e83db49b4eb0d84f757816ebc1d0e461ae8792af9ab48d7e51d20af3-12830406815633.png) | ブラジル一般データ保護法 |
| PDPA | ![6137_Privacy_Shield_Thailand-01.png](https://files.readme.io/90833957690e7a52eb43b330d34a85c67af7a6c071b8ac79dec0733ec9aafcfc-12830408352657.png) | 個人データ保護法 |

この記事では、「プライバシー関連法令」「GDPR」「CCPA」「LGPD」「PDPA」を、同様の文脈で使用しています。

<div id="the-opendsr-initiative" />

### OpenDSRの取り組み

プライバシー関連法令に基づいてデータ主体から提出されたリクエストに対応し、管理するため、AppsFlyerはmParticle、Amplitude、Brazeと共同で、OpenDSRプロトコル（旧称OpenGDPR）を立ち上げました。

OpenDSRは、消費者データを公正かつ透明性をもって利用するためのテクノロジー企業間の協力を促進する、オープンソースのフレームワークです。顧客データを処理・保存する複数のシステムにまたがって、各ベンダーがデータプライバシーに関する対応を行えるようにします。

<Anchor target="_blank" href="https://www.appsflyer.com/company/newsroom/pr/opengdpr-initiative/">OpenDSRの取り組みの詳細</Anchor>をご覧ください。

<div id="definitions" />

### 用語の定義

| DSRでの用語 | AppsFlyerでの用語 | 説明 |
| --- | --- | --- |
| データ主体（個人データの対象となる本人） | アプリユーザーまたはエンドユーザー | 収集されるデータの対象となるアプリユーザー。 |
| データ管理者 | アプリ所有者または広告主 | アプリ所有者は、個人データを処理する目的と手段を決定します。 |
| データ処理者 | AppsFlyerとそのパートナー | AppsFlyerとそのパートナーは、データ管理者に代わって個人データを処理します。 |

<div id="dsr-requirements" />

### DSRの要件

DSRは、データ管理者が対応しなければならないデータ主体の権利を定めています。 APIでは、これらの権利をリクエストの種類として扱います。 AppsFlyerが各種類のリクエストをどのように処理するかを、以下に説明します。

| **リクエストの種類**<br /><br />**（権利）** | **GDPRでの定義** | AppsFlyerによるリクエストの処理 |
| --- | --- | --- |
| **開示** | <ul><li>アプリユーザーは、アプリ所有者が自分のデータを処理するかどうか、その理由と期間について、開示を求めて知る権利を有します。</li><li>データがAppsFlyerなどのサードパーティに共有される場合、アプリユーザーは、その共有先を知る権利を有します。</li><li>処理されるデータの種類を知る権利。</li><li>自分に重大な影響を及ぼす自動処理が行われているかどうかを知る権利。</li></ul> | アプリ所有者は、処理されたアプリユーザーの個人データのコピーを受け取ります。 |
| **データポータビリティ** | アプリユーザーは、CSVファイルなど、構造化され、一般的に使用され、機械で読み取り可能な形式で、自分のすべての個人データを受け取る必要があります。 | アプリ所有者は、処理されたアプリユーザーの個人データのコピーを受け取ります。 |
| **訂正** | アプリユーザーは、自分のデータが不正確、または事実と異なる場合に訂正を求めることができます。アプリ所有者は、不正確または不完全なデータを消去するか、訂正する必要があります。 | <ul><li>AppsFlyerは、そのアプリユーザーについて、*訂正*リクエストの日付より前に記録されたデータを削除します。</li><li>それ以降に受信したデータは、AppsFlyerに記録されます。</li></ul> |
| **消去** | 消去権に基づき、アプリ所有者は、リクエストを受け取ってから10日以内に個人データを削除する必要があります。 | データは削除されます。 |

## AppsFlyer GDPR Requests API

DSRへの対応には、このセクションで説明するGDPR Requests APIを使用します。

* **GDPRリクエスト：** 上記の開示、データポータビリティ、消去、訂正のいずれかを実行します。
* **ステータス照会リクエスト**：GDPRリクエストの現在のステータスを照会します。
* **対応形式の照会リクエスト**：対応するAPIバージョンとデータ形式を照会します。
* **キャンセル**：GDPRリクエストが***pending***の段階にある間に、リクエストをキャンセルします。

アプリ所有者は、アプリユーザーがリクエストを送信できるように、アプリのUIを変更する必要があります。 GDPRリクエストで一度に指定できるユーザーは1人のみです。

<Accordion title="1. GDPRリクエスト">

<div id="gdpr-request-flow" />

#### GDPRリクエストの処理の流れ

開示、データポータビリティ、消去、訂正のGDPRリクエストは、以下の流れで処理されます。

1. **アプリユーザー**がリクエストを提出します。
2. **アプリ所有者**がGDPRリクエストを作成し（以下参照）、AppsFlyerに送信します。
3. **AppsFlyer**がリクエストを受信し、有効なリクエストには「201 OK」を返します。
4. **開示とデータポータビリティの場合：** 8日以内にリクエストの処理が完了します。  
   **注意：** この8日間は、アプリ所有者がリクエストを送信した時点から起算します。リクエストのステータスはpendingからIn Progressに変わり、さらに6日以内、合計8日以内に処理が完了します。  
   **消去と訂正の場合：**
   * その後48時間、リクエストはキューで待機し、ステータスは***pending***になります。この間、アプリユーザーはリクエストをキャンセルできます。
   * 48時間後、リクエストのステータスは***in\_progressに変わります。*** AppsFlyerは、***ステータスの変更***を通知するポストバックを送信します。この時点から、リクエストはキャンセルできなくなります。
   * 10日以内（以下の注意を参照）に、AppsFlyerはリクエストの処理を完了し、ステータスは***completed***に変わります。 AppsFlyerは、ステータスの変更を通知するポストバックを送信します。

     * *消去*または*訂正*の場合、アプリユーザーのデータは削除されます。
     * *データポータビリティ*または*開示*の場合、AppsFlyer管理画面の［**GDPR**］、またはRequest API（以下参照）から、アプリユーザーのデータにアクセスできます。

     **注意：** この10日間は、アプリ所有者がリクエストを送信した時点から起算します。 48時間後にリクエストのステータスが**In Progress**に変わり、さらに8日以内、合計10日以内に処理が完了します。

<div id="gdpr-request-format" />

#### GDPRリクエストの形式

GDPR Request APIのリクエストは、以下のエンドポイントにHTTP POSTで送信できます。

```http
https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests
```

API認証には、Pull APIと同じV2 APIトークンを使用します。管理者ユーザーは、管理画面のAPIトークンページから<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens#トークンの取得">トークンを取得</Anchor>できます。リクエストヘッダーに、以下のようにトークンを追加します：`'Authorization': 'Bearer %AuthTokenV2%'`

<div id="parameters" />

#### パラメータ

<table><thead><tr><th><strong>プロパティ名</strong></th><th><strong>必須</strong></th><th><strong>説明</strong></th></tr></thead><tbody><tr><td><strong>subject_request_id</strong></td><td>はい</td><td>UUID v4形式の文字列。データ管理者がデータ処理者にリクエストを送信する際に生成します。その後、この値を使用してリクエストのステータスを確認したり、更新・キャンセルしたりできます。</td></tr><tr><td><strong>subject_request_type</strong></td><td>はい</td><td><p>GDPRリクエストの種類を表す文字列。サポートされる値：</p><ul><li>erasure</li><li>portability</li><li>access</li><li>rectification</li></ul></td></tr><tr><td><strong>subject_identities</strong></td><td>はい</td><td><ul><li>リクエスト対象者を識別するidentityオブジェクトの配列（以下参照）。</li><li>各リクエストに含められるデータ主体の識別情報は1件のみです。</li></ul></td></tr><tr><td><strong>submitted_time</strong></td><td>はい</td><td><ul><li>データ主体が最初にリクエストを提出した日時を示す、RFC 3339形式の日付文字列。</li><li>タイムスタンプはUTCで指定します。</li></ul></td></tr><tr><td><strong>property_id</strong></td><td>はい</td><td><p>このリクエストの対象となるモバイルアプリを表す文字列：</p><p><strong>例</strong>：</p><ul><li> <strong>iOS</strong>：id123456789</li><li> <strong>Android</strong>：com.example, com.publishers.name</li><li> <strong>Androidのストア外アプリ</strong>：com.publisher.name-channel<br/><strong>注意：</strong>アプリ所有者が、AndroidのGoogle Play用アプリ名を使用してストア外のアトリビューションを記録している場合があります。この場合は、管理画面に表示される通常のアプリ名を使用してください。</li></ul></td></tr><tr><td><strong>api_version</strong></td><td>いいえ</td><td>使用するGDPR Requests APIのバージョンを表す文字列。</td></tr><tr><td><strong>status_callback_urls</strong></td><td>いいえ（推奨）</td><td><ul><li>以下に示すリクエストのステータス変更時に、ステータスコールバックを送信するエンドポイントの配列。最大3件まで指定できます。</li><li>HTTPSのエンドポイントのみサポートされています。</li><li>無効なURLは拒否されます。</li></ul></td></tr><tr><td rowspan="2"> <strong>platform</strong><br/><br/> </td><td>いいえ</td><td>DSRでサポートされる以下のプラットフォームのいずれかを指定します。<br/><code>android</code>、<code>ios</code>、<code>web</code>、<code>windowsphone</code> </td></tr><tr><td>はい</td><td><p>CTV、PC、コンソール向けのリクエストでは、以下のプラットフォームのいずれかを指定してください。</p><p><code>nativepc</code>, <code>playstation</code>, <code>roku</code>, <code>steam</code>, <code>webos</code>, <br/><code>vidaa</code>,<code>tizen</code>, <code>smartcast</code>, <code>chatgpt</code>, <code>battlenet</code>, <br/><code>quest</code>, <code>switch</code>, <code>xbox</code>, <code>epic</code></p></td></tr></tbody></table>

<div id="subject_identities-objects" />

#### subject\_identitiesオブジェクト

| オブジェクトの種類 | **必須** | **説明** |
| --- | --- | --- |
| identity\_type | はい | <ul><li>`android`、`ios`、`web`、`windowsphone`の各プラットフォームでは、識別子の種類を表す文字列として、以下のいずれかを指定します。<ul><li>ios\_advertising\_id</li><li>android\_advertising\_id</li><li>fire\_advertising\_id</li><li>microsoft\_advertising\_id</li><li>appsflyer\_id</li><li>customer\_user\_id (CUID)</li></ul></li></ul><ul><li>`CTV`、`PC`、`Console`の各プラットフォームでは、以下のみ指定できます。<ul><li>appsflyer\_id</li><li>customer\_user\_id (CUID)</li></ul></li></ul><ul><li>例：`android_advertising_id`</li></ul>**Important**<br />**重要**<br /><br />OpenDSR APIでCUIDを使用するには、`event_name`が`Login - Complete`または`Registration - Account created`のアプリ内イベントで、CUIDを`idfa`または`appsflyer_id`とともに送信する必要があります。 |
| identity\_value | はい | <ul><li>形式：文字列</li><li>例："a7551968-d5d6-44b2-9831-815ac9017798"</li></ul> |
| identity\_format | はい | <ul><li>identity\_valueのエンコード方法。サポートされるのは`raw`のみです。</li><li>例："raw"</li></ul> |

<div id="zd-gdpr-erasure-request-code-example" />

<div id="example-gdpr-erasure-request" />

#### 例：GDPRの消去リクエスト

`android`、`ios`、`web`、`windowsphone`**向けの消去リクエストの例：**

```bash
curl --location --request POST 'https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer %AuthTokenv2% \
--data-raw '{
 "subject_request_id":"f4e5a271-f25e-4107-b681-************",
 "subject_request_type":"erasure",
 "submitted_time":"2020-07-05T10:00:00Z",
 "platform": "android",
 "subject_identities":[
  {
   "identity_type":"android_advertising_id",
   "identity_value":"55*****-****-****-************",
   "identity_format":"raw"
  }
 ],
 "api_version":"0.1",
 "property_id":"com.*********.*******.********",
 "status_callback_urls":[
  "https://examplecontroller.com/opengdpr_callbacks"
 ]
}'
```

`CTV`、`PC`、`Console`**向けの消去リクエストの例：**

```bash
curl --location --request POST 'https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests' \
--header 'Accept: application/json' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer %AuthTokenv2% \
--data-raw '
{"requester": "test@email.com",
"subject_request_id":"valid-uuid4-string",
"subject_request_type":"erasure",
"submitted_time":"2020-07-05T10:00:00Z",
"subject_identities":[
 {
  "identity_type":"appsflyer_id",
  "identity_value":"valid-appsflyer-id-string",
  "identity_format":"raw"
 }
],
"api_version":"0.1",
"property_id":"app-id",
"platform": "roku",
"status_callback_urls":[
 "https://examplecontroller.com/opengdpr_callbacks"
 ]
}'
```

<div id="gdpr-erasure-request-code-example" />

#### GDPRの消去リクエストのコード例

<Tabs>
<Tab title="Java">

```java
/*
using the okhttp package install from maven
https://mvnrepository.com/artifact/com.squareup.okhttp3/okhttp
 */

import okhttp3.*;
import java.io.IOException;

public class GdprSendRequest {
 public static void main(String[] args){

  OkHttpClient client = new OkHttpClient();
  RequestBody body = RequestBody.create(null, "" +
  "{\r\n\"subject_request_id\": \"\"," +
  "\r\n\"subject_request_type\": \"erasure\"," +
  "\r\n\"platform\": \"android\"," +
  "\r\n\"submitted_time\": \"2018-11-02T15:00:00Z\"," +
  "\r\n\"subject_identities\": [\r\n" +
  "{\r\n\"identity_type\": \"android_advertising_id\"," +
  "\r\n\"identity_value\": \"\"," +
  "\r\n\"identity_format\": \"raw\"\r\n}" +
   "\r\n]," +
   "\r\n\"property_id\": \"com.example.application\"}");

  Request request = new Request.Builder()
  .url("https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests/opendsr_requests")
  .post(body)
  .addHeader("Content-Type", "application/json")
  .addHeader("Accept", "application/json")
  .addHeader("Authorization: Bearer", "")
  .build();

  try {
   Response response = client.newCall(request).execute();
   System.out.println(response.code());
   System.out.println(response.body().string());
   System.exit(0);
  } catch (IOException e) {
   e.printStackTrace();
   System.exit(1);
  }
 }
}
```

</Tab>

<Tab title="PythonNode.jsC#">

```python
""" using the requests python package,
install using pip install requests """

import requests
import json
headers = {
 "Content-Type": "application/json",
 "Accept": "application/json",
 "Authorization: Bearer": ""
}

body = {
 "subject_request_id": "",
 "subject_request_type": "erasure",
 "submitted_time": "2018-10-02T15:00:00Z",
 "platform": "android",
 "subject_identities": [
  { "identity_type": "android_advertising_id",
   "identity_value": "",
   "identity_format": "raw" }
  ],
 "property_id": "com.example.application"
}
body = json.dumps(body)
res = requests.request("POST",
"https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests",
headers=headers, data=body, params=params)
print(res.text)
```

```javascript
/* using the request npm package,
install using npm install request */

var request = require("request");
var options = { method: 'POST',
 url: 'https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests',
 headers:
 { Accept: 'application/json',
  'Content-Type': 'application/json',
  'Authorization: Bearer': '' },
 body:
 { subject_request_id: '',
  subject_request_type: 'erasure',
  submitted_time: '2018-10-02T15:00:00Z',
  platform: 'android',
  subject_identities:
  [ { identity_type: 'android_advertising_id',
   identity_value: '',
   identity_format: 'raw' } ],
 property_id: 'com.example.application'
 },
 json: true };
request(options, function (error, response, body) {
 if (error) throw new Error(error);

 console.log(body);
});
```

```csharp
using System;
 using RestSharp;
 namespace CS
 {
  class Gdpr
  {
   static void Main(string[] args)
   {
 		var url = "https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests";
   var client = new RestClient(url);
   var request = new RestRequest(Method.POST);
   request.AddHeader("Content-Type", "application/json");
   request.AddHeader("Accept", "application/json");
   request.AddHeader("Authorization: Bearer", "")
   var body = "{\r\n\"subject_request_id\": \"\"," +
    "\r\n \"subject_request_type\": \"erasure\"," +
    "\r\n \"submitted_time\": \"2018-11-02T15:00:00Z\"," +
    "\r\n \"platform\": \"android\"," +
    "\r\n \"subject_identities\": [\r\n" +
    "{ \r\n \"identity_type\": \"android_advertising_id\"," +
    "\r\n \"identity_value\": \"\"," +
    "\r\n \"identity_format\": \"raw\"\r\n }" +
    "\r\n ]," +
    "\r\n \"property_id\": \"com.example.application\"}";

    request.AddParameter("undefined", body,ParameterType.RequestBody);
    IRestResponse response = client.Execute(request);
    // handle response by reading response.StatusCode
    Console.WriteLine(response.Content);
   }
  }
```

</Tab>
</Tabs>

</Accordion>

<Accordion title="2. ステータス照会リクエスト">

送信済みのGDPRリクエストは、`subject_request_id`を指定して、後からステータスを照会できます。以下の4種類のステータスがサポートされています。

1. ***pending***：有効なリクエストを受信し、キューで待機中
2. ***in\_progress***：リクエストを処理中
3. ***completed***：リクエストの処理が完了
4. ***canceled***：リクエストがキャンセル済み

<div id="status-request-format" />

#### ステータス照会リクエストの形式

ステータス照会リクエストは、以下のエンドポイントにHTTP GETで送信できます。

```http
https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests/<req_id>
```

<div id="status-response-example" />

#### ステータス照会へのレスポンス例

```http
HTTP/1.1 200 OK
Content-Type: application/json
X-OpenGDPR-Processor Domain: example processor.com
X-OpenGDPR-Signature:
kiGlog3PdQx+FQmB8wYwFC1fekbJG7Dm9WdqgmXc9uKkFRSM4uPzylLi7j083461xLZ+mUloo3tpsmyIZpt5eMfgo7ejXPh6lqB4ZgCnN6+1b6Q3NoNcn/+11UOrvmDj772wvg6uIAFzsSVSjMQxRs8LAmHqFO4cF2pbuoPuK2diHOixxLj6+t97q0nZM7u3wmgkwF9EHIo3C6G1SI04/odvyY/VdMZgj3H1fLnz+X5rc42/wU4974u3iBrKgUnv0fcB4YB+L6Q3GsMbmYzuAbe0HpVA17ud/bVoyQZAkrW2yoSy1x4Ts6XKba6pLifIHf446Bubsf5r7x1kg6Eo7B8zur666NyWOYrglkOzU4IYO8ifJFRZZXazOgk7ggn9obEd78GBc3kjKKZdwaCrLx7WV5y9TMDCf+2FILOJM/MwTUy1dLZiaFHhGdzld2AjbjK1CfVzyPssch0iQYYtbR49GhumvkYl11S4oDfu0c3t/xUCZWg0hoR3XL3B7NjcrlrQinB1KbyTNZccKR0F4Lk9fDgwTVkrAg152UqPyzXxpdzXjfkDkSEgAevXQwVJWBNf18bMIEgdH2usF/XauQoyrne7rcMIWBISPgtBPj3mhcrwscjGVsxqJva8KCVCKD/4Axmo9DISib5/7A6uczJxQG2Bcrdj++vQqK2succ=
{
 "controller_id":"example_controller_id",
 "expected_completion_time":"2018-11-01T15:00:01Z",
 "subject_request_id":"a7551968-d5d6-44b2-9831-815ac9017798",
 "request_status":"pending",
}
```

<div id="status-postbacks" />

#### ステータスポストバック

上記のGDPRリクエストの処理の流れで説明したように、ステータスが***pending***から***in\_progress***、さらに***completed***に変わると、AppsFlyerは**status\_callback\_urls**プロパティに指定されたエンドポイントにGDPRポストバックを送信します。

ステータスポストバックの例：

```http
POST /opengdpr_callbacks HTTP/1.1
Host: examplecontroller.com
Content-Type: application/json
X-OpenGDPR-Processor Domain: gdpr.appsflyer.com
X-OpenGDPR-Signature: kiGlog3PdQx+FQmB8wYwFC1fekbJG7Dm9WdqgmXc9uKkFRSM4uPzylLi7j083461xLZ+mUloo3tpsmyIZpt5eMfgo7ejXPh6lqB4ZgCnN6+1b6Q3NoNcn/+11UOrvmDj772wvg6uIAFzsSVSjMQxRs8LAmHqFO4cF2pbuoPuK2diHOixxLj6+t97q0nZM7u3wmgkwF9EHIo3C6G1SI04/odvyY/VdMZgj3H1fLnz+X5rc42/wU4974u3iBrKgUnv0fcB4YB+L6Q3GsMbmYzuAbe0HpVA17ud/bVoyQZAkrW2yoSy1x4Ts6XKba6pLifIHf446Bubsf5r7x1kg6Eo7B8zur666NyWOYrglkOzU4IYO8ifJFRZZXazOgk7ggn9obEd78GBc3kjKKZdwaCrLx7WV5y9TMDCf+2FILOJM/MwTUy1dLZiaFHhGdzld2AjbjK1CfVzyPssch0iQYYtbR49GhumvkYl11S4oDfu0c3t/xUCZWg0hoR3XL3B7NjcrlrQinB1KbyTNZccKR0F4Lk9fDgwTVkrAg152UqPyzXxpdzXjfkDkSEgAevXQwVJWBNf18bMIEgdH2usF/XauQoyrne7rcMIWBISPgtBPj3mhcrwscjGVsxqJva8KCVCKD/4Axmo9DISib5/7A6uczJxQG2Bcrdj++vQqK2succ=

{
"controller_id":"example controller id at the processor",
"expected_completion_time":"2018-11-01T15:00:01Z",
"status_callback_url":"https://examplecontroller.com/opengdpr_callbacks",
"Subject_request_id":"a7551968-d5d6-44b2-9831-815ac9017798",
"Request_status":"pending"
}
```

<div id="validate-postback" />

#### ポストバックの検証

**受信したポストバックの真正性を検証する手順**：

1. コールバックを許可するすべてのデータ処理者のドメインを、許可リストに登録します。
2. `X-OpenGDPR-Processor-Domain`ヘッダーの値が許可リストに含まれている場合、証明書を取得します。
   * 証明書のURLは、`/discovery`のレスポンスボディにある`processor_certificate`の値です。
   * 認証ヘッダーのBearerトークンにV2 APIトークンを指定し、AppsFlyerのエンドポイントから証明書を直接取得することもできます：`GET https://hq1.appsflyer.com/api/gdpr/v1/certificate`
3. ライブラリを使用して証明書を検証し、以下を確認します。
   1. 信頼できる認証局から発行されていること。
   2. `X-OpenGDPR-Processor-Domain`ヘッダーの値と同じ文字列に対して発行されていること。
   3. 有効期限が切れていないこと。
4. 証明書が有効であることを確認したら、その証明書を使い、受信したままのリクエストボディと`X-OpenGDPR-Signature`ヘッダーを照合して、署名を検証します。 AppsFlyerは、署名アルゴリズムにSHA256 RSAを使用しています。
5. ステータスヘッダーのレスポンスは、以下のとおりです。
   1. `202 Accepted`：検証に成功した場合。
   2. `401 Unauthorized`：署名の検証に失敗した場合、またはデータ処理者のドメインが許可リストに含まれていない場合。

</Accordion>

<Accordion title="3. レポート取得リクエスト">

**開示リクエスト**または**データポータビリティリクエスト**の処理が完了すると、以下のエンドポイントにHTTP GETを送信して、レポートをダウンロードできます。

```http
https://hq1.appsflyer.com/api/gdpr/v1/download/[REQUEST_ID]
```

生成されたレポートは、処理完了時点から14日間利用できます。

</Accordion>

<Accordion title="4. 対応形式の照会リクエスト｜対応中">

AppsFlyerがサポートする形式を確認するには、以下のエンドポイントにHTTP GETで対応形式の照会リクエストを送信します。

```http
https://hq1.appsflyer.com/api/gdpr/v1/discovery
```

<div id="discovery-response-example" />

#### 対応形式の照会へのレスポンス例

```http
HTTP/1.1 200 OK
Content-Type: application/json
{
 "api_version": "0.1",
 "supported_identities": [
 {
  "identity_type": "android_advertising_id",
  "identity_format": "raw"
 },
 ],
 "supported_subject_request_types": [
 "erasure", "access", "portability", "rectification"
 ],
 "processor_certificate": "https://exampleprocessor.com/cert.pem"
}
```

</Accordion>

<Accordion title="5. キャンセルリクエスト">

GDPRリクエストは、`subject_request_id`を指定してキャンセルできます。ただし、キャンセルできるのは***pending***の段階にある間のみです。

`subject_request_id`を指定して、HTTP DELETEを送信します。

```http
https://hq1.appsflyer.com/api/gdpr/v1/opendsr_requests/<req_id>
```

<div id="cancellation-response" />

#### キャンセルへのレスポンス

GDPRのキャンセルリクエストを受信すると、AppsFlyerはステータスコード202と、その他のパラメータを含むHTTPレスポンスを返します。

リクエストがキャンセルされると、AppsFlyerは***canceled***ステータスのポストバックを送信します。

</Accordion>

<Accordion title="6. GDPRリクエストのテストAPI">

このAPIは、AppsFlyerのGDPR Requests APIをテストするためのAPIです。

<div id="how-does-it-work" />

#### 動作の仕組み

テストAPIは、以下のように動作します。

1. GDPRリクエストが送信されると、そのリクエストは直ちに「Pending」ステータスになります。テスト用の動作として、ステータスは30秒ごとに変わります。

2. GDPRリクエストにステータスポストバックの送信先エンドポイントを指定した場合、リクエストの直後に最初のポストバックが送信され、その後30秒間隔でさらに2回、ステータスポストバックが送信されます。

**GDPRリクエストのテスト用エンドポイント**：POST

```http
https://hq1.appsflyer.com/api/gdpr/v1/stub
```

**ステータス照会リクエストのテスト用エンドポイント**：GET

```http
https://hq1.appsflyer.com/api/gdpr/v1/stub/:requestId
```

**対応形式の照会リクエストのテスト用エンドポイント**：GET

```http
https://hq1.appsflyer.com/api/gdpr/v1/stub/discovery
```

**キャンセルリクエストのテスト用エンドポイント**：DELETE

```http
https://hq1.appsflyer.com/api/gdpr/v1/stub/:requestId
```

**証明書のテスト用エンドポイント**：GET

```http
https://hq1.appsflyer.com/api/gdpr/v1/stubcertificate
```

**開示・データポータビリティレポートのテスト用エンドポイント**：GET

```http
https://hq1.appsflyer.com/api/gdpr/v1/stub/download/:requestId
```

> 📘 **Note**
>
> **注意**
>
> * リクエストヘッダーには、以下のように有効なV2 APIトークンを指定する必要があります：`'Authorization': 'Bearer %AuthTokenV2%'`
> * property\_idに指定するアプリIDは、APIトークンに紐づくアカウントに属している必要があります。

</Accordion>

<Accordion title="7. リクエストログ">

管理者ユーザーは、ログ画面で送信済みのGDPRリクエストを確認できます。

処理が完了した開示リクエストとデータポータビリティリクエストについては、この画面からレポートをダウンロードすることもできます。

ログ画面を開く手順：

1. 上部バーのアカウントメニュー（メールアドレスのドロップダウン）を開き、［**E-GDPRログ**］を選択します。
2. 以下の画面が開きます。

<Image align="center" alt="GDPR_Table.png" src="https://files.readme.io/5c2b2695b5c273e16a0396f0df2d227a0a0f61af6ad0626c0a911b77edc6a0d2-13949567038481.png" />

</Accordion>

<Accordion title="8. GDPR APIのレスポンスコードとエラーメッセージ">

このセクションでは、GDPR APIのHTTPレスポンスコードとエラーメッセージを説明します。

<div id="gdpr-api-return-codes" />

#### GDPR APIのレスポンスコード

| レスポンスコード | 説明 |
| --- | --- |
| 201 | 作成完了 |
| 202 | キャンセルリクエストを受信 |
| 400 | 不正なリクエスト。ボディには、以下の表に示すエラーコードとメッセージが含まれます。 |

<div id="http-return-code-400---bad-request" />

#### HTTPレスポンスコード400｜不正なリクエスト

レスポンスコードが400の場合、メッセージには、エラーコードとエラーメッセージを格納したJSONが含まれます。

`{ "error": { "code":400, "af_gdpr_code": "%AF error code%", "message":"%error message text%" } }`

<div id="return-code-400-bad-request-messages" />

#### レスポンスコード400のエラーメッセージ

| エラーコード | エラーの説明（メッセージ） |
| --- | --- |
| e211 | ステータスが無効なため、リクエストをキャンセルできません。 |
| e212 | リクエストは許可されていません。この識別子のデータの消去が進行中です。 |
| e213 | リクエストはすでに存在します。 |
| e214 | リクエストが見つかりません。 |
| e215 | 1件以上のデータ主体の識別情報が、未完了のリクエストにすでに含まれています。同じidentity\_valueの別のリクエストが、現在pendingまたはin\_progressの状態で未完了の場合に発生します。 |
| e311 | リクエストのcontent-typeが無効です。 |
| e312 | APIバージョンが無効です。 |
| e313 | subject\_request\_idが無効です。 |
| e314 | submitted\_timeの形式が無効です。 |
| e315 | status\_callback\_urlの長さが無効です。 |
| e316 | status\_callback\_urlの形式が無効です。 |
| e317 | app\_idの形式が無効です。 |
| e318 | identity\_typeが無効です。 |
| e319 | アプリのプラットフォームと識別子の種類が一致しません。 |
| e321 | APIではLATユーザーに対応していません。 |
| e322 | subject\_request\_typeが無効です。 |
| e323 | subject\_identitiesの形式が無効です。 |
| e324 | subject\_identitiesの長さが無効です。 |
| e325 | subject\_identitiesの値が無効です。 |
| e326 | リクエストボディのJSON形式が無効です。 |
| e411 | アプリIDが正しくないか、このアカウントに属していません。 |
| e412 | 消去リクエストをキャンセルする権限がありません。 |
| e413 | リクエストを表示する権限がありません。 |
| e511 | 内部エラーが発生しました。60分待ってから再試行してください。問題が解決しない場合は、AppsFlyerサポートにお問い合わせください。 support@AppsFlyer.com |

</Accordion>

<div id="traits-and-limitations" />

## 特性と制限事項

* **OpenDSR APIのレート制限：1分あたり350リクエスト**。この上限を超えるとエラーになり、リクエストを再送信する必要があります。このレート制限の範囲内で、1日あたり最大504,000件のリクエストを送信できます。
* 60日より前のリクエストのステータスを確認すると、「request not found」が返されます。

<div data-zendesk-anchors="privacy-regulations=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E9%96%A2%E9%80%A3%E6%B3%95%E4%BB%A4 h_01HB866TQ0AWHQ9659Q8Q4XMQM=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E9%96%A2%E9%80%A3%E6%B3%95%E4%BB%A4 the-opendsr-initiative=opendsr%E3%81%AE%E5%8F%96%E3%82%8A%E7%B5%84%E3%81%BF h_01HB866TQ0R18S4GCH3KPGNJHD=opendsr%E3%81%AE%E5%8F%96%E3%82%8A%E7%B5%84%E3%81%BF definitions=%E7%94%A8%E8%AA%9E%E3%81%AE%E5%AE%9A%E7%BE%A9 h_01HB866TQ06XV2AJDMA3M5Q5KK=%E7%94%A8%E8%AA%9E%E3%81%AE%E5%AE%9A%E7%BE%A9 dsr-requirements=dsr%E3%81%AE%E8%A6%81%E4%BB%B6 h_01HB866TQ0JNEZTHQ7BR1TMD5M=dsr%E3%81%AE%E8%A6%81%E4%BB%B6 h_01HB866TQ0HNFGF9QTJNT792N7=appsflyer-gdpr-requests-api gdpr-request-flow=gdpr%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C h_01HB866TQ0FCZGQ1DWENVSWHSG=gdpr%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C gdpr-request-format=gdpr%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%BD%A2%E5%BC%8F h_01HB866TQ0GC7V1081GT53TWEZ=gdpr%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%BD%A2%E5%BC%8F parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF h_01HB866TQ0CFAC0X2Y98B4EE5Q=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF subject_identities-objects=subject_identities%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88 h_01HB866TQ02HMKJMKKPHHR4CMN=subject_identities%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88 example-gdpr-erasure-request=%E4%BE%8Bgdpr%E3%81%AE%E6%B6%88%E5%8E%BB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88 h_01HB866TQ1CT316PTFBJC59C79=%E4%BE%8Bgdpr%E3%81%AE%E6%B6%88%E5%8E%BB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88 gdpr-erasure-request-code-example=%E4%BE%8Bgdpr%E3%81%AE%E6%B6%88%E5%8E%BB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88 h_01HB866TQ1D7290A6G29Q4HDE7=gdpr%E3%81%AE%E6%B6%88%E5%8E%BB%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E3%82%B3%E3%83%BC%E3%83%89%E4%BE%8B status-request-format=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E7%85%A7%E4%BC%9A%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%BD%A2%E5%BC%8F h_01HB866TQ1YEZZ4M6QMHTKCEGX=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E7%85%A7%E4%BC%9A%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E3%81%AE%E5%BD%A2%E5%BC%8F status-response-example=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E7%85%A7%E4%BC%9A%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E4%BE%8B h_01HB866TQ1M7G7JNH0V7TEVFYY=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E7%85%A7%E4%BC%9A%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E4%BE%8B status-postbacks=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HB866TQ1109WJ2J13D8FM8KX=%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF validate-postback=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E6%A4%9C%E8%A8%BC h_01HB866TQ1YG0B6JDEQ2KMFEN0=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E6%A4%9C%E8%A8%BC discovery-response-example=%E5%AF%BE%E5%BF%9C%E5%BD%A2%E5%BC%8F%E3%81%AE%E7%85%A7%E4%BC%9A%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E4%BE%8B h_01HB866TQ1AJCSS2442EEWA19X=%E5%AF%BE%E5%BF%9C%E5%BD%A2%E5%BC%8F%E3%81%AE%E7%85%A7%E4%BC%9A%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E4%BE%8B cancellation-response=%E3%82%AD%E3%83%A3%E3%83%B3%E3%82%BB%E3%83%AB%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9 h_01HB866TQ1F72KP3S55ZJYC8Y7=%E3%82%AD%E3%83%A3%E3%83%B3%E3%82%BB%E3%83%AB%E3%81%B8%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9 how-does-it-work=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01HB866TQ1KFRGX7NZCSJWVW0T=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF gdpr-api-return-codes=gdpr-api%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89 h_01HB866TQ128R2TSHS4JTCQK70=gdpr-api%E3%81%AE%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89 http-return-code-400-bad-request=http%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89400%E4%B8%8D%E6%AD%A3%E3%81%AA%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88 h_01HB866TQ1A51STZQCJC5TV65X=http%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89400%E4%B8%8D%E6%AD%A3%E3%81%AA%E3%83%AA%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88 return-code-400-bad-request-messages=%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89400%E3%81%AE%E3%82%A8%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 h_01HB866TQ10MAMTS9WB0CKN55V=%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89400%E3%81%AE%E3%82%A8%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 limitations=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HB866TQ1PXGRX5JRHRSCT0EN=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
