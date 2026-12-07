---
title: ゲームアプリの推奨イベント
metadata:
  keywords:
    - Advertisers
    - Developers
    - Marketers
    - PC & Console Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - PC & Console Attribution
  created_at: '2021-04-06T14:46:54Z'
  edited_at: '2026-11-10T19:07:47Z'
  id: 360018941117
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360018941117
---
> **概要：** ゲームアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-gaming" />

## <Image alt="InApp_Events_games.png" src="https://files.readme.io/ee2d46ddf11a6a6cacc95399ffd778d6613ecdd905d237cd971073e095cada5b-20659444711953.png" width="100px" /> ゲーム

ゲームアプリには、アーケード、ストラテジー、教育ゲーム、ギャンブルなどがあります。記録をおすすめする代表的なイベントは、アプリ内購入、ソーシャルメディアでの共有、友人の招待です。レベルアップやゲーム内チュートリアルの完了などのイベントも含められます。

イベントを記録すると、次のことを把握できます。

* ユーザーが最もよく購入するアイテムやプラン
* ユーザーのエンゲージメントの度合い
* ソーシャルメディアで共有したユーザー数
* 友人にアプリのインストールを呼びかけたユーザー数

これらのイベントは、以下のプラットフォームで動作するゲームアプリにも適用できます。

* Android Smart TV
* Apple TV (tvOS)
* Amazon Fire TV
* Xbox
* Windowsモバイルデバイス

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=gaming">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=gaming&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">**AppsFlyerの開発者向けドキュメント**</Anchor>**で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events gaming_app_user_journey" src="https://files.readme.io/18546b2ca811e534d7b15527d3dadb4750edd8e985154543fa156216ad023f78-360020169778.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、ゲーム業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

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

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

多くのゲームアプリでは、コイン、宝石、武器などのアイテムを購入できます。これらの購入を記録すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のあるアイテムやプランの把握
* キャンペーンと購入アイテムを照合し、キャンペーンのターゲティングを最適化

このイベントの記録と検証については、<Anchor target="_blank" href="/marketers/ja/docs/purchase-and-subscription-validation-overview">購入とサブスクリプションの検証</Anchor>を参照してください。

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による推定収益 | 199.99 |
| af\_currency | 通貨コード | THB, USD |
| af\_quantity | 購入したアイテム数 | 2 |
| af\_content\_id | アイテムID | 001, 092 |
| af\_order\_id | 注文ID | 9277 |
| af\_receipt\_id | レシートID | 9277 |

</Accordion>

<div id="level-achieved-af_level_achieved" />

<Accordion title="レベル達成（af_level_achieved）">

**目的**

ゲームでレベルアップすることは、ユーザーの主な目標の1つです。レベルアップすると新機能や新しいステージが解放されることが多く、ユーザーの継続プレイにつながります。到達したレベルを記録すると、次のことができます。

* 最もアクティブなユーザーを獲得したキャンペーンの特定
* アクティブ度とエンゲージメントが最も高いユーザー層の把握
* ユーザー全体の行動と、収益などの指標との関連性の把握

**送信タイミング**

ユーザーがレベル達成画面にアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_level | ユーザーが達成したレベル | 3 |
| af\_score | ユーザーの実績に対するスコア | 500 |

</Accordion>

<div id="tutorial-completion-af_tutorial_completion" />

<Accordion title="チュートリアル完了（af_tutorial_completion）">

**目的**

チュートリアルは、アプリの使い方をユーザーに案内します。このイベントを記録すると、次のことを把握できます。

* ユーザーがつまずきやすい内容
* 十分な効果が得られていないチュートリアル

**送信タイミング**

* ユーザーがチュートリアルを完了したとき
* ユーザーがチュートリアルを開始したものの、完了せずに終了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_success | ユーザーがチュートリアルを完了したかどうか | true |
| af\_tutorial\_id | チュートリアルID | 3 |
| af\_content | チュートリアル名 | Getting started |

</Accordion>

<div id="share-af_share" />

<Accordion title="共有（af_share）">

**目的**

ユーザーは、ゲーム内の実績をソーシャルメディアで共有することを好みます。共有はブランドの認知を高め、アプリをダウンロード・インストールするユーザーの増加につながります。このイベントを記録すると、ユーザーがどのようなときにアプリを友人と共有しやすいかを把握できます。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/user-invite-attribution">共有と招待の記録</Anchor>を参照してください。

**送信タイミング**

ユーザーがソーシャルメディアへの共有投稿に成功したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_description | ソーシャルメディアで共有する理由。例えば、ハイスコアの更新やレベルアップなど。 | New high score, Level up, Game won |
| platform | 共有投稿に使用したプラットフォーム | Facebook, WhatsApp, email |

</Accordion>

<div id="invite-af_invite" />

<Accordion title="招待（af_invite）">

**目的**

招待の送信先となるソーシャルメディアや、友人にアプリのダウンロード・インストールを呼びかけたユーザー数を把握します。

**送信タイミング**

ユーザーが友人に対し、アプリのダウンロード・インストールを促す招待を正常に送信したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_description | 招待メッセージの内容 | Try this app |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="bonus-claimed-bonus_claimed" />

<Accordion title="ボーナスの受け取り（bonus_claimed）">

**目的**

提供されたボーナスを受け取ったユーザー数を確認し、その受け取りとユーザーのアクティビティ・エンゲージメントを関連付けます。

**送信タイミング**

ユーザーがボーナスを受け取り、アカウントに反映されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| bonus\_type | ユーザーが受け取ったボーナスの種類 | Coins |

</Accordion>

<div data-zendesk-anchors="gaming=-%E3%82%B2%E3%83%BC%E3%83%A0 h_01HGTAVT1XSEY0TS9T2R1H1KXV=-%E3%82%B2%E3%83%BC%E3%83%A0 h_01HGTAVT1XTXYHV1MTFR20BR6J=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAVT1X4QQS6GREKC0N0VK6=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAVT1XAAPGHBTXE6DT9927=login-af_login h_01HGTAVT1X4V41YCXBEXTV0KFR=complete-registration-af_complete_registration h_01HGTAVT1X64710WYNZHTHD7R5=purchase-af_purchase h_01HGTAVT1X24N9J3BMDHV3S54M=level-achieved-af_level_achieved h_01HGTAVT1X5RN4A1MAE0BFB3B4=tutorial-completion-af_tutorial_completion h_01HGTAVT1X952BV07KGZHK68P6=share-af_share h_01HGTAVT1X7KSTYXZGAKEPCXZM=invite-af_invite recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAVT1YXGTF0E5YQX1C3CJN=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAVT1YNH0YAFYX4PR7D6DH=bonus-claimed-bonus_claimed" />
