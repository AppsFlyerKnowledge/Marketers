---
title: ホテル予約アプリの推奨イベント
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
  created_at: '2021-04-29T14:49:54Z'
  edited_at: '2026-11-10T19:07:53Z'
  id: 360019843558
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019843558
---
> **概要：** ホテル予約アプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-hotel-booking" />

## <Image alt="InApp_Events_hotel.png" src="https://files.readme.io/ffc23cc65b6b6cfe99c12e988cca3df6667058b7e3a672db3639472a17602546-20659548553745.png" width="100px" /> ホテル予約

ホテル予約アプリでは、旅行者が魅力的な宿泊プランを比較し、簡単にホテルを予約できます。記録をおすすめする代表的なイベントは、検索、購入、旅行予約、ウィッシュリストへの追加です。

イベントを記録すると、次のことを把握できます。

* 実際に旅行の予約をするユーザーを獲得したキャンペーンやメディアソース
* 予約回数が多く、より多くの収益を生むユーザーを獲得したキャンペーンやメディアソース

特定のメディアソースから流入したユーザーについて、ホテルの評価、旅行の季節や国、同行する子どもの人数などの好みや条件を把握できます。これらの好みや条件に合わせたターゲティングで、キャンペーンを最適化できます。

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=hotel_booking">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=hotel_booking&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events_hotel_booking_app_user_journey" src="https://files.readme.io/f425bc8865d731eb4934b6f32123156c7016ea1f75472e8878e76636aa593073-4402679204241.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、ホテル予約業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数、ユーザーに好まれる登録方法、実際に登録するユーザーを獲得したメディアソースを把握します。

**送信タイミング**

ユーザーが登録を完了したとき

イベントパラメータ

| フィールド名 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | email, Facebook |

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

<div id="search-af_search" />

<Accordion title="検索（af_search）">

**目的**

ユーザーが何を探しているか、どの検索結果が検索意図に合い、予約・購入につながっているかを把握します。さらに、特定の地域のユーザーが検索している内容を把握し、それに応じて複数のメディアソースでターゲティングできます。

**送信タイミング**

ユーザーが検索したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_date\_a | チェックイン日 | 2018/07/26 |
| af\_date\_b | チェックアウト日 | 2018/08/01 |
| af\_destination\_a | ユーザーの所在地 | London |
| af\_destination\_b | ホテルの所在地 | Madrid |
| af\_num\_adults | 宿泊する大人の人数 | 2 |
| af\_num\_children | 子どもの人数 | 0 |

</Accordion>

<div id="content-view-af_content_view" />

<Accordion title="コンテンツの閲覧（af_content_view）">

**目的**

このイベントを使用すると、次のことができます。

* 検索結果が検索条件に合っているかどうか
* ユーザーが探している宿泊施設の種類
* 季節ごとの傾向
* 人気の旅行先
* ユーザーを獲得したメディアソースの把握と、広告やプロモーションでのリターゲティング

**送信タイミング**

ユーザーが宿泊施設を閲覧しているとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | ホテルの表示宿泊料金 | 674 |
| af\_content\_id | ホテルのID | ODIRNH |
| af\_date\_a | チェックイン日 | 2018/07/26 |
| af\_date\_b | チェックアウト日 | 2018/08/01 |
| af\_destination\_a | ユーザーの所在地 | London |
| af\_destination\_b | ホテルの所在地 | Madrid |
| af\_class | 客室タイプ | Deluxe |
| af\_num\_adults | 宿泊する大人の人数 | 2 |
| af\_num\_children | 子どもの人数 | 0 |
| af\_hotel\_score | ホテルのレビュー評価 | 9.6 |
| af\_preferred\_star\_ratings | 希望するホテルの星評価 | 5 |
| af\_preferred\_neighborhoods | ホテルがある地域 | Centro |

</Accordion>

<div id="add-to-wishlist-af_add_to_wishlist" />

<Accordion title="ウィッシュリストへの追加（af_add_to_wishlist）">

**目的**

ユーザーが予約を検討しているホテルや目的地を記録します。例えば、ユーザーが探しているホテル、地域、星評価が分かれば、そのデータをリターゲティングに活用できます。

**送信タイミング**

ユーザーがウィッシュリストに施設を追加したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | ホテルの表示宿泊料金 | 674 |
| af\_content\_id | ホテルのID | ODIRNH |
| af\_date\_a | チェックイン日 | 2018/07/26 |
| af\_date\_b | チェックアウト日 | 2018/08/01 |
| af\_destination\_a | ユーザーの所在地 | London |
| af\_destination\_b | ホテルの所在地 | Madrid |
| af\_class | 客室タイプ | Deluxe |
| af\_num\_adults | 宿泊する大人の人数 | 2 |
| af\_num\_children | 子どもの人数 | 0 |
| af\_hotel\_score | ホテルのレビュー評価 | 9.6 |
| af\_preferred\_star\_ratings | 希望するホテルの星評価 | 5 |
| af\_preferred\_neighborhoods | ホテルがある地域 | Centro |
| purchase\_method | 支払い方法 | Credit card |
| af\_coupon\_code | プロモーションコードまたは会員特典のポイント | SUM2018 |
| property\_type | 宿泊施設の種類 | Hotel |

</Accordion>

<div id="initiated-checkout-af_initiated_checkout" />

<Accordion title="購入手続きの開始（af_initiated_checkout）">

**目的**

購入手続きに進んだ際の購入者の行動を把握します。このイベントを使用すると、次のことを把握できます。

* 使用された支払い方法（クレジットカード、電子ウォレットなど）
* ユーザーが購入手続きを完了したかどうか

**送信タイミング**

ユーザーがクレジットカード情報を追加するか、電子ウォレットを連携したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | ホテルの表示宿泊料金 | 674 |
| af\_content\_id | ホテルのID | ODIRNH |
| af\_date\_a | チェックイン日 | 2018/07/26 |
| af\_date\_b | チェックアウト日 | 2018/08/01 |
| af\_destination\_a | ユーザーの所在地 | London |
| af\_destination\_b | ホテルの所在地 | Madrid |
| af\_class | 客室タイプ | Deluxe |
| af\_num\_adults | 宿泊する大人の人数 | 2 |
| af\_num\_children | 子どもの人数 | 0 |
| af\_hotel\_score | ホテルのレビュー評価 | 9.6 |
| af\_preferred\_star\_ratings | 希望するホテルの星評価 | 5 |
| af\_preferred\_neighborhoods | ホテルがある地域 | Centro |
| purchase\_method | 支払い方法 | Credit card |
| af\_coupon\_code | プロモーションコードまたは会員特典のポイント | SUM2018 |
| property\_type | 宿泊施設の種類 | Hotel |

</Accordion>

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

ホテル予約アプリでの購入傾向を把握します。このイベントを使用すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のある宿泊プランの把握
* キャンペーンと購入内容を照合し、キャンペーンのターゲティングを最適化

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による推定収益 | 1205.99 |
| af\_price | 購入の合計金額 | 4000 |
| af\_content\_id | アイテムID | 121 |
| af\_content\_type | アイテムのカテゴリ | hotel |
| af\_currency | 通貨コード | AUD |
| af\_quantity | カート内のアイテム数 | 1 |
| af\_order\_id | 購入後に生成される注文のID | X123ABC |
| af\_receipt\_id | 注文ID。CriteoとGoogle Adsのリターゲティング連携で必須です。 | X123ABC |

</Accordion>

<div id="travel-booking-af_travel_booking" />

<Accordion title="旅行予約（af_travel_booking）">

**目的**

アプリ全体の予約率を把握します。このイベントを使用すると、次のことができます。

* 予約による収益の記録
* 子ども連れでホテルを予約したユーザー数の把握
* 季節ごとの傾向の把握
* 人気のホテルの把握

**送信タイミング**

ユーザーがホテル予約後にサンクスページへアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 予約による収益 | 647.95 |
| af\_currency | 通貨コード | GBP |
| af\_price | ホテルの表示宿泊料金 | 674 |
| af\_content\_id | ホテルのID | ODIRNH |
| af\_date\_a | 2018/07/26 | Check-in date |
| af\_date\_b | チェックアウト日 | 2018/08/01 |
| af\_destination\_a | ユーザーの所在地 | London |
| af\_destination\_b | ホテルの所在地 | Madrid |
| af\_class | 客室タイプ | Deluxe |
| af\_num\_adults | 宿泊する大人の人数 | 2 |
| af\_num\_children | 子どもの人数 | 0 |
| af\_hotel\_score | ホテルのレビュー評価 | 9.6 |
| af\_preferred\_star\_ratings | 希望するホテルの星評価 | 5 |
| af\_preferred\_neighborhoods | ホテルがある地域 | Centro |
| purchase\_method | 支払い方法 | Credit card |
| af\_coupon\_code | プロモーションコードまたは会員特典のポイント | SUM2018 |
| property\_type | 宿泊施設の種類 | Hotel |
| new\_booking | ユーザーの初回予約かどうか | true |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="first-purchase-first_purchase" />

<Accordion title="初回購入（first_purchase）">

**目的**

[購入](/docs/recommended-hotel-booking-app-events#purchase-af_purchase)イベントと同じです。さらに、このイベントを使用すると、次のことを把握できます。

* 新規購入者が購入に至るまでの時間
* 初回購入者に人気の予約商品やプラン
* 初回購入の平均価格と平均収益

**送信タイミング**

ユーザーが初回購入を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による収益 | 1205.95 |
| af\_price | 購入の合計金額 | 4000 |
| af\_content\_id | アイテムID | 121, 262 |
| af\_content\_type | アイテムのカテゴリ | hotel |
| af\_currency | 通貨 | AUD |
| af\_quantity | カート内のアイテム数 | 1 |
| af\_order\_id | 購入後に生成される注文のID | X123ABC |
| af\_receipt\_id | 注文ID。CriteoとGoogle Adsのリターゲティング連携で必須です。 | X123ABC |

</Accordion>

<div data-zendesk-anchors="hotel-booking=-%E3%83%9B%E3%83%86%E3%83%AB%E4%BA%88%E7%B4%84 h_01HGTB0APWWTRER6GAWJ7TJ05S=-%E3%83%9B%E3%83%86%E3%83%AB%E4%BA%88%E7%B4%84 h_01HGTB0APWQDX7VN96GM7520ZH=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTB0APW933179Q90HFASW1V=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTB0APWRKRGCJ5TFKTPHH33=complete-registration-af_complete_registration h_01HGTB0APW1XY5R69CJ8PSQV6C=login-af_login h_01HGTB0APW5YF2DASC0HYDPTA9=search-af_search h_01HGTB0APXTQWBS4EXJ8D724G0=content-view-af_content_view h_01HGTB0APXS95QGK17RE8B3Y1E=add-to-wishlist-af_add_to_wishlist h_01HGTB0APX1XX2W3YX85W75F6B=initiated-checkout-af_initiated_checkout h_01HGTB0APXGPW16FRY3C7VSMDM=purchase-af_purchase h_01HGTB0APXJFHMPGYC63ZTV4R9=travel-booking-af_travel_booking recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTB0APXP6WVM1AVEMEY6KVS=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTB0APX4ND0NGVTK9FA38QR=first-purchase-first_purchase" />
