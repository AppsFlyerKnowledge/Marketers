---
title: スポーツベッティングの推奨イベント
metadata:
  keywords:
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
  created_at: '2021-11-11T13:24:45Z'
  edited_at: '2026-11-10T19:08:04Z'
  id: 4410672219025
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/4410672219025
---
> **概要：** スポーツベッティングアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-sports-betting" />

## <Image alt="soccer_ball.png" src="https://files.readme.io/2c5150b2c50ec166878cd976154dc81c0dc8a1e710fa8869aa582b535313b464-4413968925585.png" width="71px" /> スポーツベッティング

スポーツベッティングアプリでは、さまざまなスポーツの試合や結果などを対象に、ベット（賭け）を行えます。記録をおすすめする代表的なイベントは、入金、ベット、出金です。

イベントを記録すると、次のことを把握できます。

* アプリユーザーの質
* ユーザーのエンゲージメントの度合い
* ベットによる収益
* 収益が最も低い、または最も高いベットの種類

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * （近日提供予定）実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=gaming">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=gaming&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="In_appEvents_UserJourneys_-_Sports_betting__5_.png" src="https://files.readme.io/7a47ba917ebc5a6e661efb23b078675c16ce43c59c41f9c6fd6fd89d37c242bf-4424606611473.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、スポーツベッティング業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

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

ユーザーが登録を完了し、アプリでエラーなく登録が確認されたとき。

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | email, Facebook |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="first-time-deposit-first_time_deposit" />

<Accordion title="初回入金（first_time_deposit）">

**目的**

このイベントを記録すると、次のことを把握できます。

* ユーザーが初回入金を行うタイミング
* 初回入金による収益

さらに、アドネットワークのパートナーは、初回入金を行ったユーザーをターゲティングして広告キャンペーンを最適化できます。

**送信タイミング**

ユーザーがベッティングアカウントに初めて入金したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 入金額 | 200 |
| af\_currency | 入金時の通貨 | AUD |

</Accordion>

<div id="deposit-deposit" />

<Accordion title="入金（deposit）">

**目的**

ユーザーの入金額を把握します。

**送信タイミング**

ユーザーが初回入金後に追加入金したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 入金額 | 200 |
| af\_currency | 入金時の通貨 | AUD |

</Accordion>

<div id="placed-bet-placed_bet" />

<Accordion title="ベットの成立（placed_bet）">

**目的**

どの試合・競技イベントが最も少ない収益を生み、どれが最も多くの収益を生むかを把握します。

**送信タイミング**

ベットが正常に成立したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 成立したベットの金額 | 100 |
| af\_currency | ベット時の通貨 | AUD |
| event\_number | ベット対象の試合・競技イベントを識別する一意のID | 123789 |
| event\_date | ベット対象の試合・競技イベントの開催日 | 13122021 |
| event\_time | ベット対象の試合・競技イベントの開催時刻 | 17:30 |
| transaction\_id | 成立したベットのID | 221 |

</Accordion>

<div id="withdrawal-withdrawal" />

<Accordion title="出金（withdrawal）">

**目的**

ユーザーが以前ベッティングアカウントに入金した資金を、いつ引き出すかを把握します。

**送信タイミング**

ユーザーがベッティングアカウントから出金したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 出金額。マイナスの収益値として記録します。 | -100 |
| af\_currency | 出金時の通貨 | AUD |

</Accordion>

<div id="bonus-bet-bonus_bet" />

<Accordion title="ボーナスベット（bonus_bet）">

**目的**

ボーナスベットは、アプリ提供者が任意でユーザーに付与できるベット用の特典で、登録や入金の促進、特定の種類のベットの促進に利用できます。

このイベントを記録すると、ユーザーに付与したボーナスベットの総額と、それを利用したユーザー数を把握できます。

**送信タイミング**

ベットが正常に成立したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 成立したベットの金額 | 100 |
| af\_currency | ベット時の通貨 | AUD |
| event\_number | ベット対象の試合・競技イベントを識別する一意のID | 123789 |
| event\_date | ベット対象の試合・競技イベントの開催日 | 13122021 |
| event\_time | ベット対象の試合・競技イベントの開催時刻 | 17:30 |
| bonus\_id | ボーナスベットのID | 221 |

</Accordion>

<div id="cancels-bet-canceled_bet" />

<Accordion title="ベットのキャンセル（canceled_bet）">

**目的**

このイベントを使用すると、次のことができます。

* ベットのキャンセルを繰り返すユーザーの記録
* キャンセルされたベット数の把握
* ベットがキャンセルされる理由の把握

**送信タイミング**

ユーザーがベットをキャンセルしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 成立したベットの金額 | 100 |
| af\_currency | ベット時の通貨 | AUD |
| event\_number | ベット対象の試合・競技イベントを識別する一意のID | 123789 |
| event\_date | ベット対象の試合・競技イベントの開催日 | 13122021 |
| event\_time | ベット対象の試合・競技イベントの開催時刻 | 17:30 |

</Accordion>

<div id="account-deducted-account_deducted" />

<Accordion title="アカウント残高からの差し引き（account_deducted）">

**目的**

ユーザーのアカウント残高から差し引かれた金額の記録

**送信タイミング**

ベットに負けたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 成立したベットの金額 | 100 |
| af\_currency | ベット時の通貨 | AUD |
| account\_number | ユーザーアカウントの一意の識別子 | 15780 |
| event\_number | ベット対象の試合・競技イベントを識別する一意のID | 123789 |
| event\_date | ベット対象の試合・競技イベントの開催日 | 13122021 |
| event\_time | ベット対象の試合・競技イベントの開催時刻 | 17:30 |

</Accordion>

<div id="account-credited-account_credited" />

<Accordion title="アカウント残高への加算（account_credited）">

**目的**

ユーザーのアカウント残高に加算された金額の記録

**送信タイミング**

ベットに勝ったとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_price | 成立したベットの金額 | 100 |
| af\_currency | ベット時の通貨 | AUD |
| account\_number | ユーザーアカウントの一意の識別子 | 15780 |
| event\_number | ベット対象の試合・競技イベントを識別する一意のID | 123789 |
| event\_date | ベット対象の試合・競技イベントの開催日 | 13122021 |
| event\_time | ベット対象の試合・競技イベントの開催時刻 | 17:30 |

</Accordion>

<div data-zendesk-anchors="sports-betting=-%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%84%E3%83%99%E3%83%83%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01HGTAE0AT9KD9RKX7XPR7A4AT=-%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%84%E3%83%99%E3%83%83%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01HGTAE0ATTMEART2R1BD1ZDSB=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAE0ATYW0RDDZZD5EAR7BZ=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAE0ATMBJVKS14SGWGK0DG=login-af_login h_01HGTAE0ATHZWSM0R9A6R9BV96=complete-registration-af_complete_registration recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAE0ATJQDWWBB8D836QRJ5=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAE0AT3ZBH5G16QJW4MGQ1=first-time-deposit-first_time_deposit h_01HGTAE0ATTRCNX1Y4AFJ8VGWC=deposit-deposit h_01HGTAE0ATNW97Y8WJWWXTXX7V=placed-bet-placed_bet h_01HGTAE0ATPB6KHMHHBW7T9B0Q=withdrawal-withdrawal h_01HGTAE0ATGS9VS7QY1974XAPY=bonus-bet-bonus_bet h_01HGTAE0AVKKGGJCB9WWXMWT0D=cancels-bet-canceled_bet h_01HGTAE0AVMB59TDT6AM65DE94=account-deducted-account_deducted h_01HGTAE0AVXMY0J983V9NTYQ2J=account-credited-account_credited" />
