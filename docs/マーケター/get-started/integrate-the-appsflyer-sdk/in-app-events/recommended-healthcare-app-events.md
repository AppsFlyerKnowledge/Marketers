---
title: ヘルスケアアプリの推奨イベント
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
  created_at: '2021-05-01T10:41:05Z'
  edited_at: '2026-11-10T19:07:49Z'
  id: 360019888518
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019888518
---
> **概要：** ヘルスケアアプリで、ここで紹介するアプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-healthcare" />

## <Image alt="5669_Healthcare_icon_3.png" src="https://files.readme.io/bb4bb46d842d1f2d08da548724e7d69910b0a050302fcdbd1500a8ebef325516-20659200427281.png" width="100px" /> ヘルスケア

ヘルスケアアプリでは、医療保険への加入、診察の予約、医療相談などを行えます。一般的に記録されるのは、ログイン、登録、および個人情報や健康情報を含まないその他の汎用的なイベントです。

<div id="important" />

> 🚧 **重要**
>
> * **法務からの注意事項**：健康データは「制限対象データ」に該当し、多くの法域で特別なカテゴリのデータとして扱われます。そのため、お客様がそのようなデータをAppsFlyerに送信することは禁止されています。
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="https://evgen.appsflyer.com/?vertical=healthcare">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="https://evgen.appsflyer.com/?vertical=healthcare&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>**で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="In_appEvents_UserJourneys_-_Copy_of_Healthcare__1_.png" src="https://files.readme.io/54174e697c8dfe2d0d388c19fdd5fa0fbf9703c0155b9c250b40b5d0bcf19698-8232949117073.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、ヘルスケア業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、イベントパラメータのサンプルが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="login-af_login" />

<Accordion title="ログイン（af_login）">

**目的**

登録済みユーザーの継続利用状況の把握

**送信タイミング**

ユーザーがログインに成功するたび

**イベントパラメータ**

追加のパラメータなしで送信できます。

</Accordion>

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数や、ユーザーに好まれる登録方法を把握します。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | email, Facebook |

</Accordion>

<div id="add-to-cart-af_add_to_cart" />

<Accordion title="カートへの追加（af_add_to_cart）">

**目的**

ユーザーがカートに商品を追加したタイミングを記録します。このイベントを使用すると、次のことを把握できます。

* 購入1回あたりにカートに追加される商品の平均数
* カートに最初の商品を追加してから、別の商品を追加するまでの経過時間
* カートに商品を入れたまま購入しなかったユーザー数

**送信タイミング**

ユーザーがカートに商品を追加したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_quantity | 注文数量 | 1 |
| af\_price | 商品の価格 | 10 |

</Accordion>

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

ユーザーによるアプリ内購入を記録します。このイベントを使用すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のある商品やサービスの把握
* キャンペーンと購入内容を照合し、キャンペーンのターゲティングを最適化

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による収益 | 50.55 |
| af\_currency | 通貨コード | USD |
| af\_order\_id | 注文ID | 9277 |
| payment\_method\_type | 使用した支払い方法 | credit card, local |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名とイベントパラメータのサンプルを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="topup-success-top_up_success" />

<Accordion title="チャージ成功（top_up_success）">

**目的**

チャージした資金は、アプリ内で提供されるパッケージプランやサービスの購入に使用できます。このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。たとえば、ユーザーがアカウントにいくら入金するかを把握し、チャージ金額をもとに、そのユーザーのチャージ予算に合ったキャンペーンを配信できます。

**送信タイミング**

ユーザーがチャージを完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | チャージ金額 | 2000.55 |
| top\_up\_id | チャージのID | 397 |
| payment\_method\_type | 使用した支払い方法 | credit card, local payment |

</Accordion>

<div data-zendesk-anchors="healthcare=-%E3%83%98%E3%83%AB%E3%82%B9%E3%82%B1%E3%82%A2 h_01HGTAFRKKJ22SHB4JHMTGW2TV=-%E3%83%98%E3%83%AB%E3%82%B9%E3%82%B1%E3%82%A2 h_01HGTAFRKKPWC1PQTKF227WWBD=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAFRKKRB8EY8KJ9NXM4Z2T=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAFRKK35Q5W5ADQC2KYHR9=login-af_login h_01HGTAFRKK8E52FRVWQXP4Y3VV=complete-registration-af_complete_registration h_01HGTAFRKN6NJPDB053YYYH202=add-to-cart-af_add_to_cart h_01HGTAFRKNJVFECSFGSWG8B7GN=purchase-af_purchase recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAFRKN29RJRW2V2WCH2AXT=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAFRKNDWHDDR9KDRKJ4H8E=topup-success-top_up_success" />
