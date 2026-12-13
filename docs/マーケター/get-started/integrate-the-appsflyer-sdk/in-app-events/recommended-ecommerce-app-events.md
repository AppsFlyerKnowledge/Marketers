---
title: eコマースアプリの推奨イベント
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
  created_at: '2021-04-19T06:32:18Z'
  edited_at: '2026-11-10T19:07:36Z'
  id: 360019347957
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019347957
---
> **概要：** eコマースアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-ecommerce" />

## <Image alt="InApp_Events_ecommerce.png" src="https://files.readme.io/c6497d250c22c7de5c13f01278ac72d8b3117bc60712ba3fe40ad24efcdc4947-360019350097.png" width="67px" /> eコマース

eコマースアプリでは、購入者がオンラインで商品を簡単に検索・購入できます。記録をおすすめする代表的なイベントは、検索、購入、カートへの追加、ウィッシュリストへの追加です。

イベントを記録すると、次のことを把握できます。

* 最も人気のあるカテゴリ
* 購入者が探しているもの
* 購入手続きを完了した購入者数
* 繰り返し購入するユーザーと、1回だけ購入したユーザーの人数

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="https://evgen.appsflyer.com/?vertical=ecommerce">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="https://evgen.appsflyer.com/?vertical=ecommerce&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">**AppsFlyerの開発者向けドキュメント**</Anchor>**で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events e-Commerce_app_user_journey" src="https://files.readme.io/81af149c4fbe9185af3dad4057147dbf9882eb30d30b0724f2ffad2714517084-360020063077.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、eコマース業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数や、ユーザーに好まれる登録方法を把握します。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | Email, Meta ads |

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

ユーザーが何を探しているか、どの検索結果が検索意図に合い、購入につながっているかを把握します。

**送信タイミング**

次のいずれか：

* ユーザーが検索ボタンをクリックしたとき
* ユーザーが検索結果ページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_search\_string | 検索語句 | Red dress, running shoes |
| af\_content\_list | コンテンツIDの一覧 | 001, 092 |

</Accordion>

<div id="content-view-af_content_view" />

<Accordion title="コンテンツの閲覧（af_content_view）">

**目的**

特定の商品の閲覧率を把握します。このイベントを使用すると、次のことができます。

* 商品の閲覧と売上の関連性の把握
* 商品の閲覧状況に基づく人気カテゴリの把握
* 購入者が利用する通貨と、閲覧する商品の関連性の把握

**送信タイミング**

ユーザーが特定の商品の詳細ページを閲覧したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 商品価格 | 2000 |
| af\_content | 国際商品番号（EAN）がある場合はその番号、ない場合は他の商品・コンテンツ識別子<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | ABC123 |
| af\_content\_id | 商品ID<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | 102 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shoes |
| af\_currency | 商品詳細ページに表示される通貨 | THB, USD |

</Accordion>

<div id="list-view-af_list_view" />

<Accordion title="一覧の閲覧（af_list_view）">

**目的**

購入者が最もよく閲覧する一覧（新着商品、関連商品、おすすめ商品など）を記録します。

**送信タイミング**

ユーザーが特定の一覧を閲覧したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Related, recommended, new arrivals |
| af\_content\_list | カテゴリ内のコンテンツIDの一覧 | 001, 092 |

</Accordion>

<div id="add-to-wishlist-af_add_to_wishlist" />

<Accordion title="ウィッシュリストへの追加（af_add_to_wishlist）">

**目的**

購入者がウィッシュリストに追加した商品やカテゴリを記録します。ウィッシュリストによく追加される商品が分かれば、セールや割引でそれらの商品を訴求し、購入を促せます。ウィッシュリストに追加した商品に応じて、ユーザーをリターゲティングすることもできます。

**送信タイミング**

ユーザーがウィッシュリストに商品を追加したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 商品の価格 | 600 |
| af\_content\_id | 商品ID | 300 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shoes, electronics |
| af\_currency | 商品詳細ページに表示される通貨 | GBP |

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

| フィールド名 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 商品価格 | 350, 1000 |
| af\_content | 国際商品番号（EAN）がある場合はその番号、ない場合は他の商品・コンテンツ識別子<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | ABC123 |
| af\_content\_id | 商品ID<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | 001, 092 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shirt, shoes |
| af\_currency | 商品の通貨 | THB, USD |
| af\_quantity | カートに追加された同一商品の数量 | 2, 5 |

</Accordion>

<div id="initiated-checkout-af_initiated_checkout" />

<Accordion title="購入手続きの開始（af_initiated_checkout）">

**目的**

購入手続きに進んだ際の購入者の行動を把握します。このイベントを使用すると、次のことを把握できます。

* 購入手続き開始時の平均金額と、購入完了時の平均金額の違い
* 購入手続きに進んだ後に、ユーザーが商品を追加・削除したかどうか

**送信タイミング**

ユーザーが購入手続きを開始し、まだ完了していないとき

**イベントパラメータ**

| フィールド名 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | カート内の合計金額 | 4000 |
| af\_content\_id | カート内の商品のID | 221, 124 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shirt, pants |
| af\_currency | 購入手続き時の通貨 | THB |
| af\_quantity | カート内の商品の合計数 | 2, 5 |

</Accordion>

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

アプリでの購入傾向を把握します。このイベントを使用すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のある商品やオファーの把握
* キャンペーンと購入商品を照合し、キャンペーンのターゲティングを最適化

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による推定収益 | 1205.99 |
| af\_price | 購入の合計金額 | 4000 |
| af\_content | 国際商品番号（EAN）がある場合はその番号、ない場合は他の商品・コンテンツ識別子<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | ABC123 |
| af\_content\_id | 商品ID<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | 121, 262 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | product\_group |
| af\_currency | 通貨コード | AUD |
| af\_quantity | カート内の商品数 | 2, 5 |
| af\_order\_id | 購入後に生成される注文のID | X123ABC |
| af\_receipt\_id | 注文ID<br /><br />**CriteoとGoogle Adsで購入を検証するために必須のパラメータ** | X123ABC |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="first-purchase-first_purchase" />

<Accordion title="初回購入（first_purchase）">

**目的**

[購入](/docs/recommended-ecommerce-app-events#purchase-af_purchase)イベントと同じです。さらに、このイベントを使用すると、次のことを把握できます。

* 新規購入者が購入に至るまでの時間
* 初回購入者に人気の商品
* 初回購入の平均価格と平均収益

**送信タイミング**

ユーザーが初回購入を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による収益 | 1205.99 |
| af\_price | 購入の合計金額 | 4000 |
| af\_content | 国際商品番号（EAN）がある場合はその番号、ない場合は他の商品・コンテンツ識別子<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | ABC123 |
| af\_content\_id | 商品ID<br /><br />**Meta adsのダイナミック広告で必須のパラメータ** | 121, 262 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shoes, pants |
| af\_currency | 通貨 | AUD |
| af\_quantity | カート内の商品数 | 2, 5 |
| af\_order\_id | 購入後に生成される注文のID | X123ABC |
| af\_receipt\_id | 注文ID<br /><br />**CriteoとGoogle Adsのリターゲティング連携で必須のパラメータ** | X123ABC |

</Accordion>

<div id="remove-from-cart-remove_from_cart" />

<Accordion title="カートからの削除（remove_from_cart）">

**目的**

このイベントを記録すると、次のことができます。

* 購入者がカートから削除する商品の把握
* 購入者がカートから削除する商品のカテゴリの把握
* [カートへの追加](/docs/recommended-ecommerce-app-events#add-to-cart-af_add_to_cart)イベントのデータとの比較による、購入手続きまで進まなかった商品の傾向の把握

**送信タイミング**

ユーザーがカートから商品を削除したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content\_id | 商品ID | 521 |
| af\_content\_type | 商品のカテゴリ<br /><br />**Meta adsのダイナミック広告で必須のパラメータ**  <br />  <br />**注意：**`af_content_type`をMetaの`fb_content_type`にマッピングする場合、対応する値は`product`または`product_group`のみです。 | Shoes |

</Accordion>

<div data-zendesk-anchors="ecommerce=-e%E3%82%B3%E3%83%9E%E3%83%BC%E3%82%B9 h_01HGTAWG2166CZYKJE9166G12J=-e%E3%82%B3%E3%83%9E%E3%83%BC%E3%82%B9 h_01HGTAWG21Z0C9SR2G54W68G8Q=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAWG2115VB3A8J2WG3DJKK=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAWG21EQ0FE40WGFJRDJY5=complete-registration-af_complete_registration h_01HGTAWG22HFZ24V2BDCH3RFN8=login-af_login h_01HGTAWG22B5Z9AXENDATKR67T=search-af_search h_01HGTAWG22PSKS80ZQNAC0K24M=content-view-af_content_view h_01HGTAWG2219SVQ86PT1K3TVV9=list-view-af_list_view h_01HGTAWG22EQMVWXJCXC2KQDX8=add-to-wishlist-af_add_to_wishlist h_01HGTAWG23T81SPFJEA6BY5F2W=add-to-cart-af_add_to_cart h_01HGTAWG23FPKQ6RHJ9VYET63Y=initiated-checkout-af_initiated_checkout h_01HGTAWG2385E9Q0FXZXEW38YK=purchase-af_purchase recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAWG235EXE17EJ5DWQYERM=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAWG23NTG0Q70B9A3685AD=first-purchase-first_purchase h_01HGTAWG239TQ51Z7FQW4FC1TZ=remove-from-cart-remove_from_cart" />
