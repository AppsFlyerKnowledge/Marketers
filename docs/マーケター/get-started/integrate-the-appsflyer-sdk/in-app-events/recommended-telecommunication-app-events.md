---
title: 通信サービスアプリの推奨イベント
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
  created_at: '2021-05-02T11:59:16Z'
  edited_at: '2026-11-10T19:08:06Z'
  id: 360019896558
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019896558
---
> **概要：** 通信サービスアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-telecommunication" />

## <Image alt="telecommunications_icon.png" src="https://files.readme.io/42f1aac3b825957d9d0584d83480c441b9d53665cc6cf1a6b8cd1803bb9b6121-20659194885393.png" width="100px" /> 通信サービス

通信サービスアプリでは、携帯電話の料金プランやデータ通信プランなどの購入・管理を行えます。記録をおすすめする代表的なイベントは、購入、チャージ、サブスクリプション登録です。

これらのイベントを記録すると、次のことを把握できます。

* 最も人気のある通信プラン
* ユーザーの予算に合った商品や通信プラン
* 顧客の長期契約につながりやすいプラン

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=telecommunication">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=telecommunication&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events_telecommunication_app_user_journey" src="https://files.readme.io/ae4c696208b49aa546ffc0a15f76b148b35af43984a76e699d1df7c54507352c-4404604045457.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、通信業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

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

<div id="content-view-af_content_view" />

<Accordion title="コンテンツの閲覧（af_content_view）">

**目的**

特定の商品の閲覧率を把握し、あわせて次のことを確認します。

* 商品の閲覧と売上の関連性の把握
* 商品の閲覧状況に基づく人気カテゴリの把握
* 購入者が利用する通貨と、閲覧する商品の関連性の把握

**送信タイミング**

ユーザーが特定の商品の詳細ページを閲覧したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 商品価格 | 200 |
| af\_content\_id | 商品ID | 102 |
| af\_content\_type | 商品のカテゴリ | Internet packages |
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
| af\_content\_type | 一覧の種類 | Related, recommended, new arrivals |
| af\_content\_list | カテゴリ内のコンテンツIDの一覧 | 001, 092 |

</Accordion>

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

多くの通信サービスアプリでは、追加のデータ容量などを購入できます。このイベントを記録すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のある通信プランや特典の把握
* キャンペーンと購入内容を照合し、キャンペーンのターゲティングを最適化

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による推定収益 | 2050.50 |
| af\_currency | 通貨コード | THB |
| af\_content\_type | 購入した通信プランの名称 | 5G |
| af\_order\_id | 注文ID | 9277 |
| payment\_method\_type | 支払い方法の種類 | credit card, local payment |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="select-package-select_package" />

<Accordion title="通信プランの選択（select_package）">

**目的**

ユーザーが通信プランの購入を決めたものの、まだ支払っていないタイミングを記録します。たとえば、このデータを使用して、ユーザーをリターゲティングし、他のサービスの特典やプランを案内できます。

**送信タイミング**

ユーザーが通信プランを選択し、まだ支払いを完了していないとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| price | サブスクリプションの価格 | 50000 |
| af\_content\_type | ユーザーが選択したコンテンツの種類 | Data 5 GB |

</Accordion>

<div id="topup-success-top_up_success" />

<Accordion title="チャージ成功（top_up_success）">

**目的**

チャージした資金は、アプリ内で提供される通信プランやその他のサービスの購入に使用できます。このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。たとえば、ユーザーがアカウントにいくら入金するかを把握し、チャージ金額をもとに、そのユーザーの予算に合ったキャンペーンを配信できます。

**送信タイミング**

ユーザーがチャージを完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | チャージ金額 | 2050.50 |
| top\_up\_id | チャージのID | 397 |
| payment\_method\_type | 支払い方法の種類 | credit card, local payment |

</Accordion>

<div id="topup-unsuccessful-top_up_unsuccessful" />

<Accordion title="チャージ失敗（top_up_unsuccessful）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、チャージを試みたものの、失敗したユーザー数を把握できます。

**送信タイミング**

ユーザーがチャージしようとして失敗したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| error\_reason | チャージに失敗した理由 | exceeded\_daily\_limit |

</Accordion>

<div id="subscription-complete-subscription_complete" />

<Accordion title="サブスクリプション登録の完了（subscription_complete）">

**目的**

このイベントを記録すると、次のことができます。

* サブスクリプションに登録するユーザーを獲得したキャンペーンの把握
* サブスクリプションの登録者数と未登録者数の比較
* サブスクリプションによる収益の記録と、その収益を生み出したキャンペーンやメディアソースの特定

**送信タイミング**

* ユーザーがサブスクリプションの登録に成功したとき
* サブスクリプションが更新されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| subscription\_type | サブスクリプションの種類 | Monthly 30 GB |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | サブスクリプションの金額 | 555.50 |

</Accordion>

<div data-zendesk-anchors="telecommunication=-%E9%80%9A%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9 h_01HGTAGFNFWKWYHPG6F5EK17YD=-%E9%80%9A%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9 h_01HGTAGFNG1Z8NAFJ71DP0YSYD=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAGFNG99PQC03F13WQ4CVK=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAGFNGQ56C8CN7A325SQ7M=login-af_login h_01HGTAGFNG1W5QWGN1D969JHGY=complete-registration-af_complete_registration h_01HGTAGFNGRJHD89332473DZFE=content-view-af_content_view h_01HGTAGFNG10GNZVMDNXRJSYJ9=list-view-af_list_view h_01HGTAGFNGV82NQSZ29B96YJCQ=purchase-af_purchase recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAGFNG3A2A6KCX8GGQAJBX=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAGFNGE3MKZEDKDZ0B9XDD=select-package-select_package h_01HGTAGFNGFSE2DAYRGG039GT9=topup-success-top_up_success h_01HGTAGFNGXBBYWJEMBVMN1YQS=topup-unsuccessful-top_up_unsuccessful h_01HGTAGFNGT3CJFRS2YC7R57KG=subscription-complete-subscription_complete" />
