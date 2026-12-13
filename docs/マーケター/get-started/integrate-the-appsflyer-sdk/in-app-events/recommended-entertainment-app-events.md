---
title: エンターテインメントアプリの推奨イベント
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
  created_at: '2021-04-25T10:44:33Z'
  edited_at: '2026-11-10T19:07:39Z'
  id: 360019699898
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019699898
---
> **概要：** エンターテインメントアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-entertainment" />

## <Image alt="InApp_Events_streaming.png" src="https://files.readme.io/27f2f38b0ce7d242580c60edeff730079a3801f98ff0d7cb8a605380ed11071f-20659453813905.png" width="100px" /> エンターテインメント

オンデマンドコンテンツへの需要が高まるにつれ、エンターテインメントアプリ市場の競争は激しくなっています。記録をおすすめする代表的なイベントは、サブスクリプション登録、コンテンツのストリーミング再生、コンテンツのダウンロードと保存です。

イベントを記録すると、次のことを把握できます。

* ユーザーが視聴・聴取するコンテンツ
* キャンペーンの成果（ユーザーが求めるコンテンツに基づく評価）
* ユーザーのエンゲージメントと利用状況

これらのイベントは、以下のスマートテレビで動作するエンターテインメントアプリにも適用できます。

* Android Smart TV
* Apple TV (tvOS)
* Amazon Fire TV

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=entertainment">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=entertainment&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">**AppsFlyerの開発者向けドキュメント**</Anchor>**で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events entertainment_app_user_journey" src="https://files.readme.io/4cce1846cd799226493b914bc36d0944192a3c6e5290ac461b22ed712265f59f-360020063177.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、エンターテインメント業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数や、ユーザーに好まれる登録方法を把握します。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | ユーザーが選択した登録方法 | Facebook, Google, email |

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

<div id="start-trial-af_start_trial" />

<Accordion title="トライアル開始（af_start_trial）">

**目的**

多くのストリーミングサービスでは、有料機能を試せるトライアル期間を提供しています。このイベントを使用すると、次のことができます。

* トライアルに申し込んだユーザー数の把握
* プロモーションやパートナーとの共同施策によるトライアルかどうかの把握
* トライアルの利用開始につながったプロモーションの把握

このイベントの記録と検証については、<Anchor target="_blank" href="/marketers/ja/docs/purchase-and-subscription-validation-overview">購入とサブスクリプションの検証</Anchor>を参照してください。

**送信タイミング**

ユーザーがトライアルに申し込み、利用を開始したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| trial\_method | トライアルの提供形態 | Free with a new phone, free with a carrier, promotion, coupon code |
| trial\_method\_identifier | トライアルの提供形態を識別する情報 | Name of carrier, for example, **Vodafone**<br /><br />Name of the partner, for example, **Meta ads**<br /><br />Coupon code, for example, **TRA123** |

<div id="note" />

> 📘 **注意**
>
> このイベントをMeta adsのStartTrialイベントにマッピングし、収益も関連付ける場合は、af\_revenueではなくaf\_priceパラメータを使用してください。

</Accordion>

<div id="subscription-af_subscribe" />

<Accordion title="サブスクリプション登録（af_subscribe）">

**目的**

サブスクリプションは、ストリーミングサービスの中心となる仕組みです。このイベントを使用すると、次のことができます。

* サブスクリプションに登録するユーザーを獲得したキャンペーンの把握
* トライアル利用者数とサブスクリプション登録者数の比較
* サブスクリプションによる収益額の把握と、その収益を生み出したキャンペーンやメディアソースの特定

**送信タイミング**

* ユーザーがサブスクリプションの登録に成功したとき
* サブスクリプションが更新されたとき

詳細は、サブスクリプションのアトリビューション：概要を参照してください。

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| new\_subscription | 新規のサブスクリプションか更新か | true / false |
| af\_coupon\_code | サブスクリプション登録時に使用したクーポンコード（該当する場合） | 3MonthsSubscription |
| coupon\_code\_value | クーポンによる割引額または割引率 | 10% |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | サブスクリプションによる収益 | 5.95 |
| af\_currency | サブスクリプションの支払い通貨 | USD |
| subscription\_method | サブスクリプションに使用した支払い方法 | credit card, e-wallet, PayPal |
| expiration\_date | サブスクリプションの有効期限 | 2018/07/18 |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="media-play-media_play" />

<Accordion title="メディアの再生（media_play）">

**目的**

ユーザーが、提供されているメディアを再生したことを記録します。メディアには、動画、音楽、テレビ番組、ラジオ番組などがあります。

このイベントを記録すると、次のことを把握できます。

* メディアの種類・コンテンツ別の視聴・聴取状況
* 最も人気のあるストリーミングコンテンツの言語
* ストリーミング再生されたコンテンツの長さ（最短・最長・平均）

**送信タイミング**

コンテンツのストリーミング再生を開始してから、あらかじめ定めた時間（例：2分）が経過したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content\_type | ストリーミング再生するコンテンツの種類 | tv show, music |
| af\_content\_id | ストリーミング再生するコンテンツのID | 092, E34 |
| af\_content | コンテンツのタイトル。例えば、曲名、テレビ番組のタイトルとエピソードなど。 | Title of content |
| media\_duration | メディア全体の再生時間（動画の総再生時間など） | 5 |
| language | コンテンツの言語 | en-us, fr, es |

</Accordion>

<div id="media-minutes-media_minutes" />

<Accordion title="メディアの再生時間（media_minutes）">

**目的**

メディアの再生時間は、特定のコンテンツをユーザーが実際にどれだけ視聴・聴取したかを表します。ユーザーによるサービスの利用状況を評価できるため、ストリーミング業界では収益に次いで重要な指標です。サービス全体の利用率や、最も人気のあるコンテンツも把握できます。このイベントを使用すると、次のことができます。

* サービスをよく利用するユーザーの把握
* 人気のメディアの種類とコンテンツの種類の把握

**送信タイミング**

次のいずれか：

* ユーザーがメディアのストリーミング再生を完了したとき
* ユーザーがメディアのストリーミング再生を途中でやめたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| minutes\_consumed | ユーザーがメディアを実際に視聴・聴取した時間（分）。例えば、動画の総再生時間が5分でも、ユーザーが視聴したのは3分だけの場合があります。 | 3 |
| af\_content\_type | ストリーミング再生するコンテンツの種類 | tv show, music |
| af\_content\_id | ストリーミング再生するコンテンツのID | 092, E34 |
| af\_content | コンテンツのタイトル。例えば、曲名、テレビ番組のタイトルとエピソードなど。 | Title of content |
| media\_duration | メディア全体の再生時間（動画の総再生時間など） | 5 |
| language | コンテンツの言語 | en-us, fr, es |

</Accordion>

<div id="media-downloaded-media_downloaded" />

<Accordion title="メディアのダウンロード（media_downloaded）">

**目的**

メディアの再生とダウンロードを記録・比較し、ユーザーの好みを把握します。ストリーミング再生が好まれるメディアと、ダウンロードが好まれるメディアを確認できます。

**送信タイミング**

ユーザーがメディアのダウンロードを開始したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content\_type | コンテンツの種類 | tv show, music |
| af\_content\_id | コンテンツのID | 092, E34 |
| af\_content | コンテンツのタイトル。例えば、曲名、テレビ番組のタイトルとエピソードなど。 | Title of content |
| media\_duration | メディア全体の再生時間（動画の総再生時間など） | 5 |
| language | コンテンツの言語 | en-us, fr, es |

</Accordion>

<div id="media-saved-media_saved" />

<Accordion title="メディアの保存（media_saved）">

**目的**

ユーザーの好みの把握に役立ちます。

**送信タイミング**

メディアがユーザーのデバイスに保存されるたび

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_content\_type | コンテンツの種類 | tv show, music |
| af\_content\_id | コンテンツのID | 092, E34 |
| af\_content | コンテンツのタイトル。例えば、曲名、テレビ番組のタイトルとエピソードなど。 | Title of content |
| media\_duration | メディア全体の再生時間（動画の総再生時間など） | 5 |
| language | コンテンツの言語 | en-us, fr, es |

</Accordion>

<div data-zendesk-anchors="entertainment=-%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%86%E3%82%A4%E3%83%B3%E3%83%A1%E3%83%B3%E3%83%88 h_01HGTAX1B0KT8Q6PRE41JCPJ60=-%E3%82%A8%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%86%E3%82%A4%E3%83%B3%E3%83%A1%E3%83%B3%E3%83%88 h_01HGTAX1B0K2RKYGPFFARM0E1B=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAX1B05C7G67RJPSG3YF66=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAX1B0CN19DY7PAR27YATD=complete-registration-af_complete_registration h_01HGTAX1B0MG1MTD7QXBCK6JHN=login-af_login h_01HGTAX1B0GTJ6ZWRNW5SEJVE9=start-trial-af_start_trial h_01HGTAX1B1XW0RAV8WPP0HF8HD=%E6%B3%A8%E6%84%8F h_01HGTAX1B1AHHGW6SMXST1KXQE=subscription-af_subscribe recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAX1B1ATFH70K2BJZ7XW13=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAX1B1WRQ39H27KPRFZH9W=media-play-media_play h_01HGTAX1B15Z24J8JKKAQH2Z2S=media-minutes-media_minutes h_01HGTAX1B1JPY44SYM59K0M9H2=media-downloaded-media_downloaded h_01HGTAX1B1FXF1DRC91VYRCGMP=media-saved-media_saved" />
