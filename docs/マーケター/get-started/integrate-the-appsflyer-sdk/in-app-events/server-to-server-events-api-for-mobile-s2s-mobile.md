---
title: モバイル向けサーバー間イベントAPI（S2S-mobile）
metadata:
  keywords:
    - iOS
    - Android
    - API
    - In-App
    - S2S
    - HTTP API
    - appsflyer_id
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2014-05-21T17:47:21Z'
  edited_at: '2026-11-10T19:08:09Z'
  id: 207034486
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/207034486
---
> **At a glance:** サーバーからAppsFlyerにイベントを送信し、アプリ外で発生するモバイル関連のイベントを計測します。

<Image align="center" alt="S2S_us-en.png" src="https://files.readme.io/2f228a03ca00df529e42bd033825a0dca595e99a537cadcfd5419754a29b5490-35863179575441.png" />

<div id="server-to-server-events-api-for-mobile" />

## モバイル向けサーバー間イベントAPI

iOS 14以降のiOSアプリでは、os（オペレーティングシステム）パラメータを送信する必要があります。

AppsFlyerプラットフォームは、AppsFlyer SDKおよびAPIから送信されたモバイルアプリのイベントを記録し、アトリビューションを行います。 S2S APIを使うと、ユーザーがWebサイトでサブスクリプションを更新した場合など、アプリ外で発生したイベントを送信できます。記録されたS2Sイベントは、ダッシュボード、ローデータ、分析機能など、プラットフォーム全体で利用できます。 PBAのWebイベントについては、<Anchor target="_blank" href="/marketers/ja/docs/web-server-to-server-events-api-for-pba-web-s2s">PBA向けWeb S2S</Anchor>を参照してください。

AppsFlyerは、次の値をS2Sイベントに設定します。

* S2Sメッセージで送信された値
* インストール時刻やメディアソースなど、AppsFlyerのインストールアトリビューションに関する一部の値

API経由でイベントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/s2s-events-api3-post">サーバー間イベントAPIの手順</Anchor>に従うよう開発者に依頼してください。

<div id="populating-parameters" />

## パラメータへの値の設定

<div id="difference-between-organic-and-nonorganic" />

<Accordion title="オーガニックと非オーガニックの違い">

AppsFlyerはS2Sアプリ内イベントを処理する際、AppsFlyer IDを使って、そのイベントに対応する過去のインストールイベントを特定し、アトリビューション関連のフィールドに値を設定します。

そのため、非オーガニックのS2Sアプリ内イベントに紐づけられるデータの一部は、オーガニックのS2Sアプリ内イベントには紐づけられません。

> 📘 **Note**
>
> **例**
>
> たとえば、非オーガニックとオーガニックのS2Sアプリ内イベントのローデータレポートを比較すると、非オーガニックのイベントには、オーガニックのイベントに含まれないデータがあります。
>
> 非オーガニックのアプリ内イベントには、メディアソース、キャンペーン、インストールに貢献した広告接触の種類と時刻に関するデータが含まれます。
>
> 一方、オーガニックのアプリ内イベントは、オーガニックインストールの後に発生します。オーガニックインストールには、キャンペーン、メディアソース、インストールに貢献した広告接触の種類、インストール時刻に関するデータはありません。

</Accordion>

<div id="mapping-appsflyer-id-with-customer-user-id-cuid" />

<Accordion title="AppsFlyer IDとカスタマーユーザーID（CUID）の対応付け">

パラメータに設定する値を取得するには、バックエンド側の処理が必要です。 AppsFlyer IDの取得方法は次のとおりです。

* AppsFlyer IDは必須で、イベントのアトリビューションに使用されます。
* ユーザーがモバイルアプリを初めてインストールしたときに生成されます。
* CUIDとAppsFlyer IDを対応付けられるよう、アプリ内でCUIDを設定する必要があります。

どのユーザーがどのイベントを実行したかを把握しやすくするため、次の処理を実装してください。

* ユーザーがアプリをインストールしたときに、<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">カスタマーユーザーIDを設定</Anchor>します。
* AppsFlyerのローデータレポートには、CUIDとAppsFlyer IDが含まれます。データ配信ツールのいずれか、またはAppsFlyer Push APIを使って、このデータを取得します。
* ローデータレポートを使ってCUIDとAppsFlyer IDを照合します。
* AppsFlyer IDは、アプリ（Android／iOS）に実装したSDKから取得できます。
* 自社システム内でAppsFlyer IDとカスタマーユーザーIDを対応付けます（今後の利用において重要です）。

AppsFlyer IDとCUIDを対応付けると、ユーザーと、そのユーザーが実行したイベントを紐づけられます。その後、他の値（イベント値、イベント通貨、イベント時刻など）を取得して、S2Sアプリ内イベントを送信できます。

</Accordion>

<div id="fetching-the-appsflyer-id" />

<Accordion title="AppsFlyer IDの取得">

`appsflyer_id`は、サーバー間イベントのメッセージで必須のパラメータです。 AppsFlyerはこのパラメータを使って、イベントを元のデバイスとアトリビューション先のメディアソースに紐づけます。 IDは次のいずれかの方法で取得できます。

* モバイル端末でAppsFlyer SDK APIを呼び出して取得します。

  <Tabs>
  <Tab title="Androidネイティブ">

  <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#getappsflyeruid">getAppsFlyerUID</Anchor>

  </Tab>

  <Tab title="iOSネイティブ">

  <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#getappsflyeruid">getAppsFlyerUID</Anchor>

  </Tab>

  <Tab title="Unity">

  <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/api#getappsflyerid">getAppsFlyerId</Anchor>

  </Tab>

  <Tab title="React Native">

  <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/rn_api#getappsflyeruid">getAppsFlyerUID</Anchor>

  </Tab>
  </Tabs>

* AppsFlyerプラットフォームから、<Anchor target="_blank" href="/marketers/ja/docs/pull-api-raw-data?query=pull">Pull API</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/push-api-streaming-raw-data">Push API</Anchor>、または<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">インストールのローデータレポートのエクスポート</Anchor>によって取得します。

</Accordion>

<div id="time-stamping-s2s-events" />

<Accordion title="S2Sイベント のタイムスタンプ設定">

<Image align="center" alt="タイムスタンプの設定ロジックを示す図" src="https://files.readme.io/f0b7cfff2ca412391d482d13508e983e92220eb2dfd2f03d7b643ef9e79fc2a7-30447054736145.png" />

S2SイベントがまとめてAppsFlyerに到着すると、`eventTime`プロパティの値と到着時刻に基づいてタイムスタンプが設定されます。 `eventTime`プロパティは、アプリ内イベントの発生時刻を示します。

到着したイベントのタイムスタンプは、次のように設定されます。

* イベントレコードに`eventTime`パラメータが含まれていない場合、HTTPメッセージの到着時刻がイベント時刻として設定されます。
* 02:00 UTCより前に到着したイベントには、`eventTime`の値が設定されます。つまり、`eventTime`をタイムスタンプに使用するには、イベントの発生日、または翌日の02:00 UTCまでにイベントを送信する必要があります。
* 前日以前に発生し、02:00 UTCより後に到着したイベントには、到着時刻（API呼び出し時刻）が設定されます。
* 未来の`eventTime`を指定して到着したイベント（eventTime > 到着時刻）：
  * 送信された`eventTime`と到着時刻が同じ日付の場合は、`eventTime`の値がタイムスタンプとして設定されます。
  * 送信された`eventTime`が翌日の場合は、到着時刻がタイムスタンプとして設定されます。
* `eventTime`の値が無効な場合は、HTTPメッセージの到着時刻が設定されます。

**例**

* `eventTime`＝月曜日21:00としてイベントを送信します。

| AppsFlyerへの到着時刻 | AppsFlyerで設定されるタイムスタンプ | 備考 |
| --- | --- | --- |
| 火曜日01:00 | 月曜日21:00 | イベント発生日の翌日02:00 UTCの締め切り前に到着。 `eventTime`の値が設定されます。 |
| 水曜日09:00 | 水曜日09:00 | イベント発生日の翌日02:00 UTCの締め切り後に到着。到着時刻が設定されます。 |

</Accordion>

<div id="sending-negative-revenue" />

<Accordion title="マイナスの収益の送信">

収益値がマイナスのイベントも送信できます。たとえば、購入がキャンセルされた場合などです。キャンセルなどによるマイナスの収益を記録するには、`af_revenue`パラメータにマイナスの値を指定します。

`af_quantity`に値を設定する場合は、自社システムのロジックに応じてマイナスの値を指定することも検討してください。 AppsFlyerは`af_quantity`を使用しません。

</Accordion>

<div id="h_01_including-user-agent-and-ip-address-in-s2s-events" />

<Accordion title="S2SイベントへのユーザーエージェントとIPアドレスの追加">

`metaweb_int`エンドポイントにS2Sイベントを送信する場合、送信データに`ua`（ユーザーエージェント）と`ip`（IPアドレス）パラメータを含める必要があります。 Metaは、コンバージョンAPI（CAPI）を通じてキャンペーンの成果を最適化するために、これらの値を必要とします。

SDK経由で送信されたイベントには、AppsFlyerが`ua`と`ip`を自動で追加します。 S2Sイベントでは、広告主がリクエストの送信データにこれらのパラメータを明示的に含める必要があります。

</Accordion>

> 📘 **Note**
>
> **注意**
>
> <Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementality</Anchor>で計測するには、S2Sイベントの送信データに広告ID（iOSはIDFA、AndroidはGAID）を含める必要があります。

<div id="increasing-the-volume-of-data-transactions" />

## データ送信量の増加

送信量を段階的に増やすと、AppsFlyerの自動スケーリングによって、1秒あたりに大量のトランザクションを処理できます。例：

* 1秒あたり10,000トランザクション（TPS）から開始し、少なくとも1分の間隔を空けて段階的に送信量を増やします。
  * 00:00:00 - 10,000 TPSを送信（基準値）
  * 00:01:00 - 12,000 TPSに増加
  * 00:02:00 - 14,000 TPSに増加
  * 00:03:00 - 16,000 TPSに増加
  * 00:04:00 - 18,000 TPSに増加
  * …
* エラーを受信したときに再試行する仕組みを実装してください。

<div id="troubleshooting" />

## トラブルシューティング

<div id="events-arent-displaying-in-the-dashboard" />

<Accordion title="イベントがダッシュボードに表示されない">

* エンドポイント：使用しているエンドポイントが正しいことを確認してください。
* 送信データに必須パラメータが含まれていることを確認してください。[こちら](/docs/server-to-server-events-api-for-mobile-s2s-mobile#mapping-appsflyer-id-with-customer-user-id-cuid)を参照してください。
* イベント送信に使用しているAppsFlyer IDが、実際のアプリインストールに紐づく有効なappsflyer\_idであることを確認してください。[こちら](/docs/server-to-server-events-api-for-mobile-s2s-mobile#fetching-the-appsflyer-id)を参照してください。
* S2Sイベントでは、1件のS2Sリクエストで複数のイベントを送信することはできません。各イベントを個別に送信する必要があります。
  * 応答を待つ時間を短縮するため、非同期でイベントを送信できます。
* Overview dashboardの期間は、イベント日ではなく、アプリのインストール日（LTV）に基づきます。
  * 正しい期間を選択していることを確認してください。
  * ダッシュボードで選択した期間に、対象デバイス（appsflyer\_id）でアプリをインストールした日が含まれていることを確認してください。イベントの発生日を基準に期間を選択しないようにしてください。
* イベントのローデータレポート：期間はインストール日ではなく、イベント日に基づきます。

</Accordion>

<div id="events-dont-contain-revenue" />

<Accordion title="イベントの収益が記録されない">

S2Sイベントを送信しても収益が記録されない場合は、送信するJSONが文字列化されていることを確認してください。特に重要なのは、JSON内でイベント値を指定するパラメータです。このパラメータの値を、次の例のように文字列化する必要があります。

```json
"{\"af_revenue\":\"6\" ,\"af_content_type\":\"wallets\"}"
```

文字列化されていない場合、イベント値が正しく処理されず、収益が記録されません。

収益値は、通貨表記や桁区切りを加えず、数値のみで指定してください。小数点は含められます。通貨記号、通貨コード、桁区切りの`,`（カンマ）は含めないでください。収益値の先頭にはマイナス記号（-）を付けられます。 `-`

* 有効な値の例：`123`、`-123.45`、`123.456`
* 無効な値の例：`1,234.56`、`1,234`

</Accordion>

<div id="not-all-fields-are-populated-in-s2s-events" />

<Accordion title="S2Sイベントの一部のフィールドに値が設定されない">

S2Sイベントのローデータフィールドには、S2S呼び出しで送信された値のみが設定されます。次のフィールドはS2S API経由で送信できないため、S2Sイベントのローデータレポートには値が設定されません。

* WIFI
* 通信事業者
* 言語
* デバイスモデル
* デバイスカテゴリ
* アプリバージョン：`app_version_name`を使用できます。
* アプリ名

</Accordion>

<div id="S2S_in-app_events_are_wrongly_attributed_as_organic" />

<Accordion title="S2Sアプリ内イベントが誤ってオーガニックに分類される">

ログインなどのS2Sイベントは、アプリのインストールとSDKの開始直後にAppsFlyerに到着する場合があります。ただし、AppsFlyerがインストールイベントの処理を完了する前に到着すると、アトリビューション先のないオーガニックイベントとして記録される場合があります。インストールイベントの処理には、通常20～30秒以上かかります。

インストール直後に発生したS2Sアプリ内イベントをAppsFlyerのサーバーに送信する際は、少し時間を置いてから送信することを推奨します。

</Accordion>

<div data-zendesk-anchors="servertoserver-events-api-for-mobile=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E5%90%91%E3%81%91%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E9%96%93%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88api h_01H9Q8KBYGXAA8H4AKKXP8T8DY=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E5%90%91%E3%81%91%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E9%96%93%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88api populating-parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E5%80%A4%E3%81%AE%E8%A8%AD%E5%AE%9A h_01H9Q8KBYGHY1SDSMSFZRT2JXZ=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E5%80%A4%E3%81%AE%E8%A8%AD%E5%AE%9A h_01H9Q8KBYG6W4TERWHARZZZASZ=difference-between-organic-and-nonorganic h_01H9Q8KBYG6EBKPS5Y2KC1QT7G=mapping-appsflyer-id-with-customer-user-id-cuid h_01H9Q8KBYGR26VMQR9Y0CK85F6=fetching-the-appsflyer-id h_01H9Q8KBYG8ASB1WB9X4XM3CYZ=time-stamping-s2s-events h_01H9Q8KBYG63SZWNM4GWSJG605=sending-negative-revenue including-user-agent-and-ip-address-in-s2s-events=h_01_including-user-agent-and-ip-address-in-s2s-events increasing-the-volume-of-data-transactions=%E3%83%87%E3%83%BC%E3%82%BF%E9%80%81%E4%BF%A1%E9%87%8F%E3%81%AE%E5%A2%97%E5%8A%A0 h_01HX77GDZ1CCWN48CN616P860D=%E3%83%87%E3%83%BC%E3%82%BF%E9%80%81%E4%BF%A1%E9%87%8F%E3%81%AE%E5%A2%97%E5%8A%A0 troubleshooting=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01H9Q8KBYGYR9Y7DPCNWSB4QY0=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01H9Q8KBYGYHCWAPPNMG9WB8QN=events-arent-displaying-in-the-dashboard h_01H9Q8KBYGDC68637RH4DE2FZX=events-dont-contain-revenue h_01H9Q8KBYGDQKZF90EJAXRTMF3=not-all-fields-are-populated-in-s2s-events h_01JWV0CS5BFBXDT333794BHFER=S2S_in-app_events_are_wrongly_attributed_as_organic" />
