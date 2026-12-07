---
title: 配車アプリの推奨イベント
metadata:
  keywords:
    - Advertisers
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
  created_at: '2021-04-29T08:42:34Z'
  edited_at: '2026-11-10T19:08:01Z'
  id: 360019651957
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019651957
---
> **概要：** 配車アプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-ride-hailing" />

## <Image alt="InApp_Events_ride.png" src="https://files.readme.io/3901cfcc0cc821cc9c93edbe806bc2d570698be366b76b3710cb60e9aa190d91-20659532208401.png" width="100px" /> 配車

近年、特に自家用車を持たない住民が多い都市部で、配車サービスの人気が高まっています。記録をおすすめする代表的なイベントは、配車のリクエストと予約です。

イベントを記録すると、次のことを把握できます。

* 乗客とドライバーのやり取り
* 配車サービスの利用者が多い国
* 料金、乗車、移動距離に関する指標

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=ride_hailing">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=ride_hailing&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events_ride_hailing_app_user_journey" src="https://files.readme.io/5ec4efcc699ef8749e1d5cd6e693472713f3d7945a41e1601965d0e7cdb68706-4402678863377.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、配車業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

このイベントを使用すると、次のことができます。

* ユーザーに好まれる登録方法の把握
* アプリのダウンロード・インストール後に、実際に登録したユーザー数の把握
* 国別の登録傾向に基づく、アプリが利用されやすい国の特定

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | ユーザーが登録に使用したプラットフォームまたは方法 | Facebook |
| country\_code | 電話番号の国番号 | 66 |

</Accordion>

<div id="login-af_login" />

<Accordion title="ログイン（af_login）">

**目的**

登録済みユーザーの継続利用状況の把握

**送信タイミング**

ユーザーがログインに成功したとき

**イベントパラメータ**

追加のパラメータなしで送信できます。

</Accordion>

<div id="add-payment-info-af_add_payment_info" />

<Accordion title="支払い情報の追加（af_add_payment_info）">

**目的**

ユーザーの分類に役立ちます。次のことができます。

* ユーザーが支払い情報を追加するまでにかかる時間の把握
* 人気のある支払い方法（クレジットカード、電子ウォレットなど）の把握
* キャンペーンの実施と、人気の決済サービス提供事業者との協業

**送信タイミング**

ユーザーがアカウントへの支払い情報の追加に成功したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_success | 支払い方法の登録に成功したかどうか | true |
| credit\_card\_type | クレジットカードの種類（任意） | Visa, Mastercard |
| payment\_method\_type | 支払い方法の種類 | credit card, eWallet |

</Accordion>

<div id="spent-credits-af_spent_credits" />

<Accordion title="クレジットの使用（af_spent_credits）">

**目的**

[乗車完了イベント](/docs/recommended-ride-hailing-app-events#ride-booking-completed-ride_booking_completed)には、`credits_earned`というパラメータが含まれます。このパラメータは、乗車ごとに乗客が獲得するクレジット（アプリ内のポイントなど）を記録します。乗客は、クレジットをクーポンや割引と交換できます。

このイベントを使用すると、次のことができます。

* クレジットをクーポンに交換した乗客数の把握
* 乗客が好むクーポンや割引の種類の把握

**送信タイミング**

乗客がクレジットを使用したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content | クーポンまたは割引の種類 | Single movie ticket |
| credits\_used | 使用したクレジット数 | 1000 |
| credits\_remaining | アカウントに残っているクレジット数 | 2090 |
| invoice\_id | クレジット使用時に発行される請求書のID | KO215123SD |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="ride-booking-requested-ride_booking_requested" />

<Accordion title="配車予約のリクエスト（ride_booking_requested）">

**目的**

このイベントを使用すると、次のことができます。

* 人気の目的地の把握
* 乗車地と降車地の傾向の把握
* 平均移動距離の把握
* ユーザーが多い都市、地域、国の把握

さらに、このイベントを他の予約関連イベントと組み合わせて記録すると、正常に完了した取引を把握できます。その後、正常に完了した取引と、完了しなかった取引を比較できます。例えば、配車予約のリクエスト数と、乗車の完了数・キャンセル数を確認できます。

**送信タイミング**

乗客が配車予約をリクエストしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 乗車の見積料金 | 22.4 |
| af\_currency | 通貨 | SGD |
| af\_destination\_a | 出発地 | Plaza Singapura |
| af\_destination\_b | 到着地 | Marina Bay Sands |
| distance | 2地点間の距離 | 5.2 |
| af\_content\_type | 交通手段の種類 | Taxi |
| payment\_method\_type | 支払い方法の種類 | credit card, eWallet |
| af\_city | 配車を予約した都市 | Singapore |
| af\_region | 配車を予約した地域 | SFA |
| af\_country | 配車を予約した国 | Singapore |
| order\_id | 注文ID | 135790 |

</Accordion>

<div id="ride-booking-confirmed-ride_booking_confirmed" />

<Accordion title="配車予約の確定（ride_booking_confirmed）">

**目的**

このイベントを使用すると、次のことができます。

* 最もアクティブなドライバーの把握
* ドライバーがよく送迎する目的地の把握
* ドライバーごとの平均乗車料金と合計乗車料金の把握

さらに、このイベントを他の3つの予約関連イベントとともに記録すると、ドライバーの行動への理解を深められます。たとえば、最も多くの配車依頼を引き受けたドライバーや、長距離より短距離の送迎を選ぶドライバーを把握できます。

<div id="trigger" />

#### **送信タイミング**

ドライバーが配車依頼を引き受けたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 乗車の見積料金 | 22.4 |
| af\_currency | 通貨 | SGD |
| af\_destination\_a | 出発地 | Plaza Singapura |
| af\_destination\_b | 到着地 | Marina Bay Sands |
| distance | 2地点間の距離 | 5.2 |
| af\_content\_type | 交通手段の種類 | Taxi |
| driver\_id | 配車依頼を引き受けたドライバーのID | 1706 |
| payment\_method\_type | 支払い方法の種類 | credit card, eWallet |
| af\_city | 配車を予約した都市 | Singapore |
| af\_region | 配車を予約した地域 | SFA |
| af\_country | 配車を予約した国 | Singapore |
| af\_order\_id | 注文ID | 135790 |

</Accordion>

<div id="ride-booking-canceled-ride_booking_canceled" />

<Accordion title="配車予約のキャンセル（ride_booking_canceled）">

**目的**

このイベントを使用すると、次のことができます。

* キャンセルを繰り返すドライバーや乗客の記録
* キャンセルされた乗車数の把握
* キャンセル率と、料金、目的地、距離、都市などの属性との関連性の把握
* 乗車がキャンセルされる理由の把握

**送信タイミング**

予約がキャンセルされたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 乗車の見積料金 | 22.4 |
| af\_currency | 通貨 | SGD |
| af\_destination\_a | 出発地 | Plaza Singapura |
| af\_destination\_b | 到着地 | Marina Bay Sands |
| distance | 2地点間の距離 | 5.2 |
| af\_content\_type | 交通手段の種類 | Taxi |
| driver\_id | 配車依頼を引き受けたドライバーのID | 1706 |
| cancelation\_reason | 乗車がキャンセルされた理由 | price is too high, driver didn't show up, passenger didn't show up |
| payment\_method\_type | 支払い方法の種類 | credit card, eWallet |
| af\_city | 配車を予約した都市 | Singapore |
| af\_region | 配車を予約した地域 | SFA |
| af\_country | 配車を予約した国 | Singapore |
| order\_id | 注文ID | 135790 |
| canceled\_by | 乗客とドライバーのどちらがキャンセルしたか | Passenger |

</Accordion>

<div id="ride-booking-completed-ride_booking_completed" />

<Accordion title="乗車完了（ride_booking_completed）">

**目的**

このイベントを使用すると、次のことができます。

* 乗客の支出とドライバーの収入の把握
* 完了した乗車と、目的地、距離、支払い方法、ドライバーIDなどの属性との関連性の把握
* ドライバーと乗客の平均移動距離と合計移動距離の把握
* 完了した乗車とキャンセルされた乗車の比較
* ドライバーの評価の記録

**送信タイミング**

乗車が完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 乗車の見積料金 | 22.4 |
| af\_currency | 通貨 | SGD |
| af\_destination\_a | 出発地 | Plaza Singapura |
| af\_destination\_b | 到着地 | Marina Bay Sands |
| distance | 2地点間の距離 | 5.2 |
| af\_content\_type | 交通手段の種類 | Taxi |
| driver\_id | 配車依頼を引き受けたドライバーのID | 1706 |
| payment\_method\_type | 支払い方法の種類 | credit card, eWallet |
| af\_city | 配車を予約した都市 | Singapore |
| af\_region | 配車を予約した地域 | SFA |
| af\_country | 配車を予約した国 | Singapore |
| order\_id | 注文ID | 135790 |
| credits\_earned | 乗車を完了したことで乗客が獲得したクレジット | 248 |

</Accordion>

<div data-zendesk-anchors="ridehailing=-%E9%85%8D%E8%BB%8A h_01HGTAZ7J64RZE35JP8XPKMTPZ=-%E9%85%8D%E8%BB%8A h_01HGTAZ7J6N36EH492QDXCQYB1=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAZ7J6FJ8R9VXKK0F1A1E1=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAZ7J6FQQKV7JB0Z9MG8CD=complete-registration-af_complete_registration h_01HGTAZ7J6YM8DJ96E7Q4M4Y8Q=login-af_login h_01HGTAZ7J67MNJ8T9B9W4NJ5Y9=add-payment-info-af_add_payment_info h_01HGTAZ7J6Z3EX03JTPZFHJJF6=spent-credits-af_spent_credits recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAZ7J6Z6NE8D5A10CRJJH4=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAZ7J6WCY2BQJPSNSTJRQ0=ride-booking-requested-ride_booking_requested h_01HGTAZ7J78J1X3VAYMH8Q3ZBA=ride-booking-confirmed-ride_booking_confirmed trigger=%E9%80%81%E4%BF%A1%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 h_01HGTAZ7J7C4R7A7KT2S95835J=%E9%80%81%E4%BF%A1%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 h_01HGTAZ7J797KA791H1621F9TE=ride-booking-canceled-ride_booking_canceled h_01HGTAZ7J789CJ8P6X8B0V7A64=ride-booking-completed-ride_booking_completed" />
