---
title: X Ads（旧Twitter Ads）連携の設定
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-11-09T09:33:40Z'
  edited_at: '2026-11-18T18:29:35Z'
  id: 4410472471825
  locale: ja
  section: X Ads (formerly Twitter Ads)
  section_id: 6551370375569
  url: https://support.appsflyer.com/hc/ja/articles/4410472471825
---
> **概要：** X AdsアカウントをAppsFlyerと連携し、X Adsキャンペーンのアトリビューションデータを表示します。

<div id="overview" />

## 概要

X AdsはアドバンスSRN（セルフレポーティングネットワーク）です。AppsFlyerは、プライバシーを保護するさまざまな計測手法で、X Adsキャンペーンの計測に対応しています。

<div id="x-ads-attribution-flow-in-appsflyer" />

### AppsFlyerにおけるX Adsのアトリビューションフロー

**AppsFlyerにおけるX Adsのアトリビューションフローは、以下のとおりです。**

1. AppsFlyerは、サーバー間（S2S）連携でX Adsからすべてのエンゲージメントデータを受信し、以下の方法でアトリビューションを行います。
   * インストールイベントとエンゲージメントの両方にモバイル広告ID（MAID）が含まれる場合は、確定的なIDマッチングを行います。
   * インストールとエンゲージメントのいずれかに広告IDがない場合は、お客様が別途設定していない限り、確率的モデリングでアトリビューションを行います。
2. インストールがX Adsにアトリビューションされたかどうかにかかわらず、すべてのインストールのポストバックが、お客様の連携を通じてX Adsに送信されます。
3. 広告IDがなく、<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks">高プライバシーモード（AP）</Anchor>が有効な場合、X Adsに送信されるポストバックの一部のフィールドが制限されます。制限されるフィールド：

   * X AdsのエンゲージメントID
   * ハッシュ化されたデバイスID
   * IPアドレス
   * ユーザーエージェント

   <Image align="center" alt="_- visual selection.png" src="https://files.readme.io/8c17755d275e732f88cf93e8e7e33df891911dd640d2dbfc2637313a9d59d43e-small-36433399199249.png" />

<div id="connecting-your-x-ads-account-to-appsflyer" />

## X AdsアカウントとAppsFlyerの接続

<div id="note" />

> 📘 **注意**
>
> 開始前に、X Adsアカウントにお支払い方法を追加していることを確認してください。追加していない場合、AppsFlyerでパートナー連携を有効にできません。

1. <Anchor target="_blank" href="https://business.x.com/en/advertising">X Ads</Anchor>でX Adsアカウントにログインします。  
   広告ページに自動的に移動しない場合は、左上の広告ボタンをクリックします。
2. **Simple (NEW)** または**Advanced**のキャンペーンの選択を求められたら、**Advanced**を選択します。
3. **キャンペーンの目的**で、**アプリのインストール**または**アプリのリエンゲージメント**を選択し、<strong>「次へ」</strong>をクリックします。

   <Image align="center" alt="X-Ads-campaign-objective.png" src="https://files.readme.io/44e5aca3895fc5aefa22f91542b9c23f9798b246ac8086e97a3994244fc2c5a8-36433415100561.png" />
4. アプリを選択し、**モバイル計測パートナー**のリンクをクリックします。
5. **コンバージョントラッキング**ページで、<strong>「AppsFlyerに移動」</strong>をクリックします。

   <Image align="center" alt="X-Ads-mmp-selection.png" src="https://files.readme.io/718bc93d2fcf606a8c165aed70364659ba23b74891b22775c5522ee9e4c7901a-36433422307345.png" />
6. X AdsからAppsFlyerのWebサイトへ移動することを知らせる通知が表示されます。 <strong>「AppsFlyerに移動」</strong>をクリックし、管理画面にログインします。
7. AppsFlyerのサイドメニューで、**連携** > **パートナー連携 > Marketplace**タブ**を選択します。**
8. **X Ads**を検索して選択します。
9. **連携**タブで、X Adsのモバイルアプリコンバージョン記録（MACT）の利用規約に同意し、<strong>「連携を保存」</strong>をクリックします。
10. <strong>「パートナーを有効化」</strong>をオンにし、<strong>「X Adsでログイン」</strong>をクリックします。
11. <strong>「アプリを認証（Authorize app）」</strong>をクリックし、AppsFlyerにX Adsアカウントの使用を許可します。
12. 再度<strong>「パートナーを有効化」</strong>をオンにし、**連携**タブの設定を表示して、アトリビューションを有効にします。  
    **注意：** パートナーとの連携中は、このトグルを常にオン（有効）にしておく必要があります。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーの有効化</Anchor>の詳細をご確認ください。
13. 有効にするX Adsアカウントを選択し、<strong>「保存して閉じる」</strong>をクリックします。

<div id="x-ads-attribution-setup" />

## X Adsのアトリビューション設定

パートナー設定ページのヘッダーの詳しい説明は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner">こちら</Anchor>を参照してください。

<div id="integration-tab" />

<Accordion title="連携タブ">

**連携タブ**は、以下のセクションに分かれています。初回のアクセス時に設定を行うには、<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーを有効にする</Anchor>必要があります。

<div id="ad-account-connected" />

### 接続済み広告アカウント

アトリビューションを有効にするアカウントを選択します。

<Image align="center" alt="X-Ads_msc_new_4.png" src="https://files.readme.io/8b8ecdfd79bc87d4a65766ce67e48a06524d825e04d5e642eb5e9741069a2f6c-36433422308241.png" />

**注意：** AppsFlyerで接続できる広告アカウントは、最大200件です。上限に達するのを防ぎ、利用中のすべてのアカウントでアトリビューションを継続できるよう、使用していない広告アカウントは削除することをお勧めします。

<div id="advanced-privacy" />

### 高プライバシーモード

iOSアプリのみ：<strong>高プライバシーモード（AP）</strong>のトグルで、ポストバックを通じてX Adsと共有するユーザーデータの範囲を制御できます。この設定は、iOS 14.5以降のプライバシー要件に対応しています。  
APのトグルがオンの場合：

* ポストバックには、<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks">高プライバシーモードのテンプレート</Anchor>が適用されます。
* 共有されるのは、<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">集計済みの匿名データのみ</Anchor>です。デバイスレベルの識別子は含まれません。

<div id="note-1" />

> 📘 **注意**
>
> * X Ads連携を有効にすると、高プライバシーモードのトグルは**デフォルトでオン**になります。
> * X Adsによると、高プライバシーモードを**オン**のままにすると、キャンペーンイベントが**過少に報告**され、X Adsでのパフォーマンス最適化が制限される可能性があります。

<div id="click-through-attribution" />

### クリックスルーアトリビューション

スライダーで、**クリックからインストールまでの最長期間**を設定します。ルックバック期間内に発生したインストール（初回起動）のみが、X Adsにアトリビューションされる可能性があります。

1〜23時間または1〜30日に設定できます。 X Adsの設定に合わせ、クリックスルーのルックバック期間を14日に設定することをお勧めします。

<Image align="center" alt="X-Ads_msc_new_6.png" src="https://files.readme.io/359f6145751f45d38c151572f1ba0c525d232d16ffaee6b68453da0bc1826a69-36433422308369.png" />

<div id="view-through-attribution-lookback-window" />

### ビュースルーアトリビューションのルックバック期間

スライダーで、**インプレッションからインストールまでの最長期間**を設定します。他に関連する広告クリックがない場合、広告のインプレッション後、このルックバック期間内に発生したインストール（初回起動）のみが、X Adsにアトリビューションされます。

1〜23時間または1〜7日に設定できます。 X Adsの設定に合わせ、ビュースルーのルックバック期間を1日に設定することをお勧めします。

<Image align="center" alt="X-Ads_msc_new_7.png" src="https://files.readme.io/15c9d815b05c03dfdf8578ed5af297c411991ab74accc5539fc1dbca178c3336-36433422308497.png" />

<div id="reinstall-settings" />

### 再インストール設定

新しい連携では、<strong>「リアトリビューション計測」</strong>のトグルはデフォルトでオンになります。リアトリビューション計測では、リアトリビューション期間内にアプリを再インストールしたユーザーを計測できます。

インストールアトリビューションの設定値を使用するため、ルックバック期間を別途設定する必要はありません。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls">再インストールの計測</Anchor>を参照してください。

<div id="re-engagement-settings" />

### リエンゲージメント設定

X Adsのリターゲティングキャンペーンでは、AppsFlyerは**リエンゲージメント**の計測のみに対応しています。広告へのエンゲージメント時点で、既にアプリをインストールしているユーザーによる、リターゲティングキャンペーンへのエンゲージメントを指します。

<div id="important" />

> 🚧 **重要**
>
> アプリ設定ページで、アプリのリターゲティングが有効になっていることを確認してください。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/app-settings#reengagement-attribution">こちら</Anchor>を参照してください。

X Adsのリターゲティングアトリビューションに含まれるのは、リエンゲージメントのコンバージョンのみです。

X Adsのリエンゲージメントのアトリビューションを開始するには、**リエンゲージメントアトリビューション**のトグルをオンにします。

<div id="re-engagement-click-through-lookback-window" />

#### リエンゲージメントのクリックスルールックバック期間

**リエンゲージメントのクリックスルールックバック期間**を設定します。広告のクリック後、リターゲティング対象ユーザーをその広告にアトリビューションできる最長期間です。時間単位（最大23時間）または日単位（1〜30日）で設定できます。

<Image align="center" alt="X-Ads-reengagement-activate.png" src="https://files.readme.io/318deeab0432870035a163a7b8a5b8c03be7d683bfc369104c8577674fde0036-36433422309905.png" />

<div id="re-engagement-view-through-lookback-window" />

#### リエンゲージメントのビュースルールックバック期間

リターゲティング広告のインプレッションに基づくアトリビューションを開始するには、**リエンゲージメントのビュースルーアトリビューション**を有効にします。

続いて、**リエンゲージメントのビュースルールックバック期間**を設定します。広告の視聴後、リターゲティング対象ユーザーをその広告にアトリビューションできる最長期間です。時間単位（最大23時間）または日単位（1〜7日）で設定できます。

<Image align="center" alt="X-Ads-reengagement-view-through.png" src="https://files.readme.io/4faf93b6d8a8e45043eb9440d8f56a70eba2da51f3a572ea6cd698e072f033c6-36433415112849.png" />

<div id="re-engagement-window" />

#### リエンゲージメント期間

**リエンゲージメント期間**を設定します。ユーザーのアプリ内イベントを、リターゲティングのメディアソースにアトリビューションする期間です。日単位（1〜90日）、時間単位（最大23時間）、またはライフタイムに設定できます。

<Image align="center" alt="X-Ads-reengagement-window.png" src="https://files.readme.io/5bc42bd967929a88fd38f8bdd9cc36046a6f0381d1883ab1f26f5c680185a74c-36433415113105.png" width="628px" />

<div id="ignore-active-users-for-retargeting" />

#### リターゲティングCVの計測対象からアクティブユーザーを除外

指定した期間内にアクティブだったユーザーのリターゲティングコンバージョンを記録しないよう、休眠期間を設定します。<Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window">リターゲティングの休眠期間</Anchor>の詳細をご確認ください。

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
| **パートナー側のイベント名／ID** | パートナー側で定義されている、各イベントの一意の名前またはID。ドロップダウンリストから、定義済みのAppsFlyerイベントのうち、最も適したものを選択します。 |
| **対象ユーザーの流入元** | イベントを送信する条件を選択します。<br /><br /><br /><br />**<span id="h_01HDJVBAEZATGM580CNC7BCVTN"></span>注意**<br />代理店にアトリビューションされたイベントのポストバックをX Adsが受信するには、**オーガニックを含むすべてのメディアソース**を選択する必要があります。選択しない場合、これらのポストバックはX Adsに送信されません。<ul><li>**このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。</li><li>**オーガニックを含むすべてのメディアソース**：アトリビューション先のパートナーにかかわらず、すべてのイベント（オーガニックを含む）のポストバックを送信します。</li></ul> |
| **送信するデータ** | <ul><li>**データなし（デフォルト）**：イベント値を含めず、イベントの発生のみを送信します。</li><li>**値と収益**：収益額がイベントにある場合は、その値を**含む**、すべてのイベントパラメータを送信します。</li><li>**収益を除く値**：収益額を**除く**、すべてのパラメータを送信します。</li></ul> |

5. ［任意］<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />をクリックし、特定のアプリ内イベントをパートナーに送信する条件を設定します。  
   <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件付きアプリ内イベントポストバック</Anchor>の詳細をご確認ください。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="アトリビューションリンクタブ">

X Adsは、アトリビューションリンクを使用してアトリビューションを行いません。

<div id="note-2" />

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

X Adsの広告収益は取得できません。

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

<div id="x-ads-features" />

## X Adsの機能

<div id="mobile-app-promotion-on-x-ads" />

<Accordion title="X Adsでのモバイルアプリのプロモーション">

X Adsのモバイルアプリプロモーションは、X Ads上でアプリを宣伝する方法です。魅力的なアプリカードのデザインを使用して、インストール、アプリのエンゲージメント、ディープリンクを促進できます。ユーザーは、X Adsのタイムラインから直接、簡単にアプリをインストールし、利用できます。

</Accordion>

<div id="webtoapp-measuring-app-activity-for-nonapp-campaigns-android-only" />

<Accordion title="Web-to-app ｜ アプリ以外を目的とするキャンペーンのアプリアクティビティの計測（Androidのみ）">

X AdsとAppsFlyerの連携により、Androidで**アプリ以外を目的とするキャンペーン**でも、インストール、リエンゲージメント、アプリ内イベントなどのアプリアクティビティを計測できます。

たとえば、広告の遷移先が**Webランディングページ**でも、アプリのインストールやインストール後のアクティビティを計測し、Web-to-app（W2A）のユーザージャーニーを把握できます。

Xのアプリ以外を目的とするキャンペーンから発生するアプリアクティビティを計測し、ユーザー行動のインサイトを得るには、X Adsマネージャーで以下を設定します。

1. X Adsマネージャーで、キャンペーンの作成フォームを開きます。
2. <strong>配信（Delivery）</strong>セクションで、<strong>アプリコンバージョン（App Conversions）</strong>計測を有効にします。これにより、キャンペーンから発生するインストールとアプリ内コンバージョンを計測できます。詳しくは、<Anchor target="_blank" href="https://business.x.com/en/help/campaign-setup/create-an-app-installs-campaign/mobile-app-measurement-and-attribution">X Adsのドキュメント</Anchor>の*「Measuring app conversions on non-app objectives」*を参照してください。

<div id="important-1" />

> 🚧 **重要**
>
> この機能は、現時点では**Androidのみに対応しています**。

</Accordion>

<div id="twitter-ads-and-appsflyer-skan-interoperation" />

<Accordion title="X AdsとAppsFlyerのSKAN連携">

X Adsは、専用APIを通じてSKAdNetworkのポストバックデータを送信します。 X AdsのSKANデータは、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKANダッシュボード</Anchor>に表示されます。

X Adsは、SKANポストバックに以下のデータフィールドを追加します。

* キャンペーン名
* キャンペーンID
* 広告セット名
* 広告セットID

</Accordion>

<div id="twitter-user-privacy" />

<Accordion title="X Adsのユーザープライバシー">

X Adsの広告主とユーザーは、広告主やビジネスパートナーとの情報共有方法を制御できます。

* **2021年7月31日**以降、X AdsのAdvanced Mobile Measurement（AMM）プログラムに**参加していない**広告主は、X AdsのMACTユーザーレベルデータを取得できなくなります。そのため、AppsFlyerのローデータツールでは、**X Adsのすべてのデータが制限されます**。 <Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#x-ads-formerly-twitter">X Adsのデータ制限の詳細をご確認ください。</Anchor>
* 広告主がAMMプログラムに参加し、ユーザーがプライバシー通知を確認している場合、**ローデータの制限は適用されません**。
* AMMの参加状況にかかわらず、ユーザーがEU域内におり、ビジネスパートナーとのデータ共有に同意している場合、**ローデータの制限は適用されません**。
* EU域内のユーザーがビジネスパートナーとのデータ共有に**同意していない**場合、**ローデータの制限が適用されます**。
* 集計アトリビューションデータは、AppsFlyerに正しく反映され、X Adsのポリシーの影響を受けません。

AMMプログラムを通じて、広告主はX Adsに監査の権限を付与することで、より完全なユーザーレベルデータを取得できます。この監査は、X Adsのデータが業界標準やデータ保護法に従い、計測目的のみに使用されていることを確認するためのものです。

<Anchor target="_blank" href="https://business.x.com/en/help/campaign-setup/create-an-app-installs-campaign/mobile-app-measurement-and-attribution">AMMプログラムの詳細は、よくある質問のセクションを参照してください</Anchor>。詳しい案内は、X Adsのアカウントマネージャーにお問い合わせください。

</Accordion>

<div id="advanced-srn-parameter-names" />

## アドバンスSRNのパラメータ名

X AdsのアドバンスSRN連携では、AppsFlyerのダッシュボード、集計レポート、イベントレベルのローデータで、従来のフィールドが以下のものに**置き換わります**。

| **AppsFlyerの**  <br />**データ列** | **従来のSRN** | アドバンスSRN |
| --- | --- | --- |
| **PID** | Twitter | Twitter |
| **キャンペーン名** | キャンペーン名 | キャンペーン名 |
| **キャンペーンID** | キャンペーンID  <br />（36進数：Xの管理画面とは異なる値。例：21I3V9） | キャンペーンID  <br />（10進数：Xの管理画面と同じ値。例：123456789） |
| **広告セット名** | ラインアイテムID  <br />（36進数：Xの管理画面とは異なる値。例：21I3V9） | ラインアイテム名 |
| **広告セットID** | ラインアイテムID  <br />（36進数：Xの管理画面とは異なる値。例：21I3V9） | ラインアイテムID  <br />（10進数：Xの管理画面と同じ値。例：123456789） |
| **広告名** | ツイートID | 広告名  <br />（取得できる場合） |
| **広告ID** | ツイートID | ツイートID |
| **マッチタイプ** | srn | id\_matching / probabilistic |

<div id="traits-and-limitations" />

## 特性と制限事項

| 特性 | 補足 |
| --- | --- |
| プレロールのアトリビューションは未対応 | X Adsは、プレロールキャンペーンのMMPによるアトリビューションに対応していません。 |
| 広告名「Untitled」 | X Ads（旧Twitter Ads）のデータモデルでは、広告名は必須ではないため、設定されていない場合があります。 X Adsマネージャーで広告名を設定していない場合、AppsFlyerでは<strong>「Untitled」</strong>と表示されます。 |
| コスト | X Adsでは、SKANのみのキャンペーン（SKANインストールのみがあり、通常のインストールがないキャンペーン）のコストデータを、代理店は取得できません。コスト連携は広告主が設定する必要があります。データを確認できるのも広告主のみです。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01JV7CGQNZNEM3P98K6KSYKB0D=%E6%A6%82%E8%A6%81 xads-attribution-flow-in-appsflyer=appsflyer%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8Bx-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%95%E3%83%AD%E3%83%BC h_01JZG83EKX39SF8355EW62C462=appsflyer%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8Bx-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%95%E3%83%AD%E3%83%BC connecting-your-X-Ads-ads-account-to-appsflyer=x-ads%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A8appsflyer%E3%81%AE%E6%8E%A5%E7%B6%9A h_01HDJVCRYQESA17XZ83GS81YZ3=x-ads%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A8appsflyer%E3%81%AE%E6%8E%A5%E7%B6%9A h_01JV7D6AWYQ981HY6C130B021B=%E6%B3%A8%E6%84%8F X-Ads-ads-attribution-setup=x-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HDJVBAEZ5W3JH1BN7WXJ08P6=x-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HDJVBAEZSFKRXAKQJP58N550=integration-tab ad-account-connected=%E6%8E%A5%E7%B6%9A%E6%B8%88%E3%81%BF%E5%BA%83%E5%91%8A%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 h_01HDJVBAEZD89BSGHQTPR84HSC=%E6%8E%A5%E7%B6%9A%E6%B8%88%E3%81%BF%E5%BA%83%E5%91%8A%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 xads_advanced_privacy_toggle=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89 advanced-privacy=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89 h_01JV7HVQJ2GTP74G6JYB300E71=%E6%B3%A8%E6%84%8F-1 clickthrough-attribution=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HDJVBAEZFJWQ6FD4Q4GSPD76=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 viewthrough-attribution-lookback-window=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZ2H91WBHNSMRQYQ7H=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reinstall-settings=%E5%86%8D%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%AD%E5%AE%9A h_01HDJVBAF0XRWRZJQSS4STH7YN=%E5%86%8D%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%AD%E5%AE%9A reengagement-settings=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01HDJVBAEZZR1W06YH4XJSBKHV=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01JV9YQ7ZHRDD2NA5ENQXJQ31V=%E9%87%8D%E8%A6%81 reengagement-clickthrough-lookback-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZ59ERYD2WQQYK6T37=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reengagement-viewthrough-lookback-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HDJVBAEZSCK7430NJ8AMQYVY=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 reengagement-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93 h_01HDJVBAEZCMWY5X47FEEFXTBX=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93 ignore-active-users=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0cv%E3%81%AE%E8%A8%88%E6%B8%AC%E5%AF%BE%E8%B1%A1%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E9%99%A4%E5%A4%96 h_01JVC3PWDR9KHEFBQF5NWHCQJN=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0cv%E3%81%AE%E8%A8%88%E6%B8%AC%E5%AF%BE%E8%B1%A1%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E9%99%A4%E5%A4%96 inapp-event-postback-settings=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A h_01HDJVBAEZ5ZM9RDXPWTJPPYVA=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E8%A8%AD%E5%AE%9A h_01HDJVBAEZR1Q2SVE9MEQ9EXKP=attribution-link-tab h_01HDJVBAEZ7R7BKFAZYXXBGS5Y=%E6%B3%A8%E6%84%8F-2 h_01HDJVBAEZYSWN59VNXTDEWX93=cost-tab 01H88VAJH3A2Q0CZXQQZMW6YRC=ad-revenue-tab h_01HDJVBAF0KEVSWJ0EW54AEAWV=permissions-tab ad-network-permissions=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 h_01HDJVBAF0BMSCKF6J9NJ019YJ=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 agency-permissions=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 h_01HDJVBAF0W3ZE7J93CRE8EBRP=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 x-ad-features=x-ads%E3%81%AE%E6%A9%9F%E8%83%BD h_01JZWQA6DXRZ17SRVT4HM2MQSH=x-ads%E3%81%AE%E6%A9%9F%E8%83%BD h_01JZWQA6DX3BRNG8B5CJGA57AM=mobile-app-promotion-on-x-ads h_01JZWQA6DX7W9102P5S6KWJ1WB=webtoapp-measuring-app-activity-for-nonapp-campaigns-android-only h_01JZWQA6DX8AX5XG3W4A6XB53S=%E9%87%8D%E8%A6%81-1 h_01H9QR6TH74PKBGM5RC4M118GE=twitter-ads-and-appsflyer-skan-interoperation h_01H9QR6TH74R50K00H7FYN61KC=twitter-user-privacy x-ads-data-differences=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9srn%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E5%90%8D advanced-srn-parameter-names=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9srn%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E5%90%8D traits-and-limitations=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01JYGPBHHNQARG3GRMQJA95JKD=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
