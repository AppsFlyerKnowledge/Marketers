---
title: ［従来版］X Ads（旧Twitter Ads）連携の設定
deprecated: true
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2025-06-22T11:41:06Z'
  edited_at: '2026-11-18T18:29:29Z'
  id: 36433415114769
  locale: ja
  section: X Ads (formerly Twitter Ads)
  section_id: 6551370375569
  url: https://support.appsflyer.com/hc/ja/articles/36433415114769
---
> **概要：** X AdsアカウントをAppsFlyerと連携し、X Adsキャンペーンのアトリビューションデータを表示します。

<div id="connecting-your-x-ads-account-to-appsflyer" />

## X AdsアカウントとAppsFlyerの接続

<Accordion title="動画で確認">

<Embed title="［従来版］X Ads（旧Twitter Ads）連携の設定" typeOfEmbed="iframe" url="https://fast.wistia.com/embed/iframe/a65pnqoyxw" providerUrl="https://fast.wistia.com" />

</Accordion>

<Accordion title="手順を確認">

<div id="before-you-begin" />

> 📘 **開始前の確認事項**
>
> X Adsアカウントに<Anchor target="_blank" href="https://business.twitter.com/en/help/account-setup/billing-basics.html">お支払い方法を追加</Anchor>していることを確認してください。追加していない場合、AppsFlyerでパートナー連携を有効にできません。

1. <Anchor target="_blank" href="https://ads.twitter.com">ads.twitter.com</Anchor>でX Adsアカウントにログインします。  
   広告ページに自動的に移動しない場合は、左上の広告ボタンをクリックします。
2. **Simple (NEW)** または**Advanced**のキャンペーンの選択を求められたら、**Advanced**を選択します。
3. **キャンペーンの目的**で、**アプリのインストール**または**アプリのリエンゲージメント**を選択し、<strong>「次へ」</strong>をクリックします。

   <Image align="center" alt="twitter-campaign-objective.png" src="https://files.readme.io/44e5aca3895fc5aefa22f91542b9c23f9798b246ac8086e97a3994244fc2c5a8-36433415100561.png" />
4. アプリを選択し、**モバイル計測パートナー**のリンクをクリックします。
5. **コンバージョントラッキング**ページで、<strong>「AppsFlyerに移動」</strong>をクリックします。 

   <Image align="center" alt="twitter-mmp-selection.png" src="https://files.readme.io/718bc93d2fcf606a8c165aed70364659ba23b74891b22775c5522ee9e4c7901a-36433422307345.png" />
6. X AdsからAppsFlyerのWebサイトへ移動することを知らせる通知が表示されます。 <strong>「AppsFlyerに移動」</strong>をクリックし、管理画面にログインします。

   <Image align="center" alt="twitter-go-to-appsflyer.png" src="https://files.readme.io/bca10eea5032a495fd38c996d0aa4a9f2db8a285211e6cf0860dd6f21bcfa670-36433422307601.png" width="576px" />
7. AppsFlyerのサイドメニューで、**連携** > **パートナー連携 > Marketplace**タブ**を選択します。**
8. **X Ads**を検索して選択します。
9. **連携**タブで、X Adsのモバイルアプリコンバージョン記録（MACT）の利用規約に同意し、<strong>「連携を保存」</strong>をクリックします。
10. <strong>「パートナーを有効化」</strong>をオンにし、<strong>「X Adsでログイン」</strong>をクリックします。
11. <strong>「アプリを認証（Authorize app）」</strong>をクリックし、AppsFlyerにX Adsアカウントの使用を許可します。

    <Image align="center" alt="" src="https://lh3.googleusercontent.com/d/1MZMTnlFEOasqMCCNZj2vp90dWIHiipmk" width="476px" />
12. 再度<strong>「パートナーを有効化」</strong>をオンにし、**連携**タブの設定を表示して、アトリビューションを有効にします。  
    **注意：** パートナーとの連携中は、このトグルを常にオン（有効）にしておく必要があります。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーの有効化</Anchor>の詳細をご確認ください。
13. 有効にするX Adsアカウントを選択し、<strong>「保存して閉じる」</strong>をクリックします。

    <Image align="center" alt="twitter_account_name.png" src="https://files.readme.io/d74e9b3edd08c4ca3396b95ae20e20db99bcbe1a220318403bd6c9d6f9600282-36433415108497.png" />

</Accordion>

<div id="x-ads-attribution-setup" />

## X Adsのアトリビューション設定

パートナー設定ページのヘッダーの詳しい説明は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner">こちら</Anchor>を参照してください。

<div id="integration-tab" />

<Accordion title="連携タブ">

**連携タブ**は、以下のセクションに分かれています。初回のアクセス時に設定を行うには、<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーを有効にする</Anchor>必要があります。

<div id="ad-account-connected" />

### 接続済み広告アカウント

アトリビューションを有効にするアカウントを選択します。

<Image align="center" alt="Twitter_msc_new_4.png" src="https://files.readme.io/8b8ecdfd79bc87d4a65766ce67e48a06524d825e04d5e642eb5e9741069a2f6c-36433422308241.png" />

<div id="click-through-attribution" />

### クリックスルーアトリビューション

スライダーで、**クリックからインストールまでの最長期間**を設定します。ルックバック期間内に発生したインストール（初回起動）のみが、X Adsにアトリビューションされる可能性があります。

1〜23時間または1〜30日に設定できます。 X Adsの設定に合わせ、クリックスルーのルックバック期間を14日に設定することをお勧めします。

<Image align="center" alt="Twitter_msc_new_6.png" src="https://files.readme.io/359f6145751f45d38c151572f1ba0c525d232d16ffaee6b68453da0bc1826a69-36433422308369.png" />

<div id="view-through-attribution-lookback-window" />

### ビュースルーアトリビューションのルックバック期間

スライダーで、**インプレッションからインストールまでの最長期間**を設定します。他に関連する広告クリックがない場合、広告のインプレッション後、このルックバック期間内に発生したインストール（初回起動）のみが、X Adsにアトリビューションされます。

1〜23時間または1〜7日に設定できます。 X Adsの設定に合わせ、ビュースルーのルックバック期間を1日に設定することをお勧めします。

<Image align="center" alt="Twitter_msc_new_7.png" src="https://files.readme.io/15c9d815b05c03dfdf8578ed5af297c411991ab74accc5539fc1dbca178c3336-36433422308497.png" />

<div id="re-engagement-settings" />

### リエンゲージメント設定

X Adsのリターゲティングキャンペーンでは、AppsFlyerは**リエンゲージメント**の計測のみに対応しています。広告へのエンゲージメント時点で、既にアプリをインストールしているユーザーによる、リターゲティングキャンペーンへのエンゲージメントを指します。**現時点で、X Adsはリアトリビューション計測には対応していません。**

<div id="important" />

> 🚧 **重要**
>
> アプリ設定ページで、アプリのリターゲティングが有効になっていることを確認してください。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/app-settings#reengagement-attribution">こちら</Anchor>を参照してください。

<div id="re-engagement-click-through-lookback-window" />

#### リエンゲージメントのクリックスルールックバック期間

**リエンゲージメントのクリックスルールックバック期間**を設定します。広告のクリック後、リターゲティング対象ユーザーをその広告にアトリビューションできる最長期間です。時間単位（最大23時間）または日単位（1〜30日）で設定できます。

<Image align="center" alt="twitter-reengagement-activate.png" src="https://files.readme.io/318deeab0432870035a163a7b8a5b8c03be7d683bfc369104c8577674fde0036-36433422309905.png" />

<div id="re-engagement-view-through-lookback-window" />

#### リエンゲージメントのビュースルールックバック期間

リターゲティング広告のインプレッションに基づくアトリビューションを開始するには、**リエンゲージメントのビュースルーアトリビューション**を有効にします。

続いて、**リエンゲージメントのビュースルールックバック期間**を設定します。広告の視聴後、リターゲティング対象ユーザーをその広告にアトリビューションできる最長期間です。時間単位（最大23時間）または日単位（1〜7日）で設定できます。

<Image align="center" alt="twitter-reengagement-view-through.png" src="https://files.readme.io/4faf93b6d8a8e45043eb9440d8f56a70eba2da51f3a572ea6cd698e072f033c6-36433415112849.png" />

<div id="re-engagement-window" />

#### リエンゲージメント期間

**リエンゲージメント期間**を設定します。ユーザーのアプリ内イベントを、リターゲティングのメディアソースにアトリビューションする期間です。日単位（1〜90日）、時間単位（最大23時間）、またはライフタイムに設定できます。

<Image align="center" alt="Twitter-reengagement-window.png" src="https://files.readme.io/5bc42bd967929a88fd38f8bdd9cc36046a6f0381d1883ab1f26f5c680185a74c-36433415113105.png" />

<div id="in-app-event-postback-settings" />

### アプリ内イベントのポストバック設定

このセクションでは、ポストバックを通じて、AppsFlyerのイベントをパートナーのイベントにマッピングできます。

<Image align="center" alt="In-app_event_postbacks_en-us.png" src="https://files.readme.io/d89725172c53c309b5b58227ce53812e12f9cd4ee7611a6c375970b395122b15-36433415113361.png" />

**アプリ内イベントのポストバックを設定するには、次の手順に従ってください。**

1. **パートナーID**を設定します（必要な場合）。
2. **アプリ内イベントのポストバック**を有効にします。
3. <strong>「イベントを追加」</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントをリストに追加します。
4. 以下の表に従って、必要なパラメータを設定します。

| パラメータ | 説明 |
| --- | --- |
| **AppsFlyerイベント** | アプリに実装したSDK、またはサーバー間（S2S）のイベント送信でAppsFlyerが受信するイベント名。<br />**ヒント**：目的のイベントが表示されない場合は、次の方法をお試しください。<ul><li>非オーガニックインストールのデバイスでイベントを発生させ、再度確認します。</li><li><strong>「AppsFlyerイベント」</strong>にイベント名を入力し、<strong>「カスタムイベントを作成」</strong>をクリックします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>の詳細を参照してください。</li></ul> |
| **パートナー側のイベント名／ID** | パートナー側で定義されている、各イベントの一意の名前またはID。以下の<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#イベントのマッピング">方法でマッピングできます</Anchor>。<ul><li>**テキストフィールド：** 対応するイベントIDをパートナーから取得します。</li><li>**ドロップダウンリスト：** 定義済みのAppsFlyerイベントから、最も適したものを選択します。</li><li>**そのまま送信**：イベント名をマッピングせず、そのまま送信します。</li></ul> |
| **対象ユーザーの流入元** | イベントを送信する条件を選択します。<br /><br /><br /><br />**注意**<br />代理店にアトリビューションされたイベントのポストバックをX Adsが受信するには、**オーガニックを含むすべてのメディアソース**を選択する必要があります。選択しない場合、これらのポストバックはX Adsに送信されません。<ul><li>**このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。</li><li>**オーガニックを含むすべてのメディアソース**：アトリビューション先のパートナーにかかわらず、すべてのイベント（オーガニックを含む）のポストバックを送信します。</li></ul> |
| **送信するデータ** | <ul><li>**データなし（デフォルト）**：イベント値を含めず、イベントの発生のみを送信します。</li><li>**値と収益**：収益額がイベントにある場合は、その値を**含む**、すべてのイベントパラメータを送信します。</li><li>**収益を除く値**：収益額を**除く**、すべてのパラメータを送信します。</li></ul> |

5. ［任意］<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />をクリックし、特定のアプリ内イベントをパートナーに送信する条件を設定します。  
   <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件付きアプリ内イベントポストバック</Anchor>の詳細をご確認ください。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="アトリビューションリンクタブ">

X Adsは、アトリビューションリンクを使用してアトリビューションを行いません。

<div id="note" />

> 📘 **注意**
>
> Meta Ads、Apple Ads、Google Ads、X Adsなど、すべての<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">セルフレポーティングネットワーク（SRN）</Anchor>は外部のアトリビューションリンクを使用しないため、このタブは機能しません。

</Accordion>

<div id="cost-tab" />

<Accordion title="コストタブ">

コスト連携では、以下の集計データを取得できます。

* キャンペーン、広告セット、広告、チャネル、地域・国別のコストデータ。対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧</Anchor>を参照してください。  
  **注意：** コストデータの取得には、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview?query=xpend">ROI360</Anchor>のご契約が必要です。
* クリック、インプレッション、補完データ（キーワード、キャンペーン名、広告セット）。

**コストAPIを有効にするには、次の手順に従ってください**。

* <Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">こちらの連携手順</Anchor>に従います。

<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiのステータス">コストAPIのステータス</Anchor>と、対応するコストデータをAppsFlyerが最後に取得できた時刻は、コスト（および広告収益）連携ステータスダッシュボード、または各アドネットワークのダッシュボードで確認できます。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="広告収益タブ">

現時点で、X Adsの広告収益は取得できません。

</Accordion>

<div id="permissions-tab" />

<Accordion title="権限タブ">

このタブでは、X Adsがアドネットワーク、代理店、またはその両方として機能する場合に、付与する権限を選択できます。 X Adsのアトリビューションを無効にしていても、権限タブは利用でき、X Adsに操作権限を付与できます。

以下のトグルで、アドネットワークがアプリに関する自社の連携設定を管理できるよう、権限を付与します。

<div id="ad-network-permissions" />

### アドネットワークの権限

* **連携設定の変更を許可**：連携タブの設定をパートナーに許可します（アプリ内イベントのポストバックを除く）。
* **アプリ内イベントのポストバック設定を許可**：連携タブで、自社へのアプリ内イベントのポストバックのマッピングを設定することを許可します。
* **リテンションレポートへのアクセスを許可**：パートナー自身のリテンションデータのみが対象です。
* **ロイヤルユーザーの集計データへのアクセスを許可**：パートナー自身のロイヤルユーザーデータのみが対象です。
* **アプリ内イベントの集計データへのアクセスを許可**：パートナー自身のアプリ内イベントデータのみが対象です。
* **収益の集計データへのアクセスを許可**：パートナーにアトリビューションされた収益データのみが対象です。
* **Protect360ダッシュボードへのアクセスを許可**：パートナー自身のProtect360データのみが対象です。広告主側でこの機能が有効になっている必要があります。

<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">アドネットワークの権限</Anchor>の付与について、ご確認ください。

<div id="agency-permissions" />

### 代理店の権限

<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#代理店の権限">代理店の権限の付与</Anchor>について、ご確認ください。

</Accordion>

<div id="advanced-x-ads-setup-video" />

## X Adsの詳細設定の動画

<Accordion title="動画で確認">

<Embed title="［従来版］X Ads（旧Twitter Ads）連携の設定" typeOfEmbed="iframe" url="https://fast.wistia.com/embed/iframe/3ypfld8enr" providerUrl="https://fast.wistia.com" />

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特性と制限事項">

| 特性 | 補足 |
| --- | --- |
| プレロールのアトリビューションは未対応 | X Adsは、プレロールキャンペーンのMMPによるアトリビューションに対応していません。 |
| 名前 | ダッシュボードでは、**ラインアイテム名**（広告セット名）と**ポスト名**（広告名）の代わりにIDが表示されます。これらの項目について、AppsFlyerがX Adsから受信するのはIDのみで、名前は提供されないためです。 |
| コスト | X Adsでは、SKANのみのキャンペーン（SKANインストールのみがあり、通常のインストールがないキャンペーン）のコストデータを、代理店は取得できません。コスト連携は広告主が設定する必要があります。データを確認できるのも広告主のみです。 |

特性と制限事項

</Accordion>

<div data-zendesk-anchors="connecting-your-twitter-ads-account-to-appsflyer=x-ads%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A8appsflyer%E3%81%AE%E6%8E%A5%E7%B6%9A h_01HDJVCRYQESA17XZ83GS81YZ3=x-ads%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A8appsflyer%E3%81%AE%E6%8E%A5%E7%B6%9A h_01HDJVBAEZXA0WJ94JYMK84MAX=%E9%96%8B%E5%A7%8B%E5%89%8D%E3%81%AE%E7%A2%BA%E8%AA%8D%E4%BA%8B%E9%A0%85 twitter-ads-attribution-setup=x-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HDJVBAEZ5W3JH1BN7WXJ08P6=x-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HDJVBAEZSFKRXAKQJP58N550=integration-tab ad-account-connected=%E6%8E%A5%E7%B6%9A%E6%B8%88%E3%81%BF%E5%BA%83%E5%91%8A%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 h_01HDJVBAEZD89BSGHQTPR84HSC=%E6%8E%A5%E7%B6%9A%E6%B8%88%E3%81%BF%E5%BA%83%E5%91%8A%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 clickthrough-attribution=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HDJVBAEZFJWQ6FD4Q4GSPD76=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 viewthrough-attribution-lookback-window=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZ2H91WBHNSMRQYQ7H=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reengagement-settings=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01HDJVBAEZZR1W06YH4XJSBKHV=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01JV9YQ7ZHRDD2NA5ENQXJQ31V=%E9%87%8D%E8%A6%81 reengagement-clickthrough-lookback-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZ59ERYD2WQQYK6T37=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reengagement-viewthrough-lookback-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZSCK7430NJ8AMQYVY=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reengagement-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93 h_01HDJVBAEZCMWY5X47FEEFXTBX=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93 inapp-event-postback-settings=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A h_01HDJVBAEZ5ZM9RDXPWTJPPYVA=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A h_01HDJVBAEZATGM580CNC7BCVTN=%E6%B3%A8%E6%84%8F h_01HDJVBAEZR1Q2SVE9MEQ9EXKP=attribution-link-tab h_01HDJVBAEZ7R7BKFAZYXXBGS5Y=%E6%B3%A8%E6%84%8F h_01HDJVBAEZYSWN59VNXTDEWX93=cost-tab h_01HDJVBAF0VPBBAEHJPG40HJP8=ad-revenue-tab h_01HDJVBAF0KEVSWJ0EW54AEAWV=permissions-tab ad-network-permissions=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 h_01HDJVBAF0BMSCKF6J9NJ019YJ=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 agency-permissions=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 h_01HDJVBAF0W3ZE7J93CRE8EBRP=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 advanced-twitter-ads-setup-video=x-ads%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%8B%95%E7%94%BB h_01HDJVBAF0SJ93TNQ8WSFVE91P=x-ads%E3%81%AE%E8%A9%B3%E7%B4%B0%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%8B%95%E7%94%BB h_01HGWGG2422VR9PFV88AMEHNT8=traits-and-limitations" />
