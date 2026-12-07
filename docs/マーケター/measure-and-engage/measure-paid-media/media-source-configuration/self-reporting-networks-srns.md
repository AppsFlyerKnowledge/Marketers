---
title: セルフレポーティングネットワーク（SRN）
metadata:
  keywords:
    - Facebook
    - Advertisers
    - Agencies
    - Ad Networks
    - srn
    - Self-reporting
    - networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2018-10-22T05:21:45Z'
  edited_at: '2026-11-12T11:58:08Z'
  id: 360001546905
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/360001546905
---
> **概要：** セルフレポーティングネットワーク（SRN）のアトリビューション、ディープリンク、iOSに関する留意点、よくある質問を説明します。

<div id="srns-integrated-with-appsflyer" />

## AppsFlyerと連携しているSRN

| **SRN** | **ロゴ** |
| --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/amazon-ads-campaign-configuration">Amazon Ads</Anchor> | <Image alt="amazon-ads-logo.png" src="https://files.readme.io/0a4c9078bd683c51bad40408c894f6e2b7314d7c369bd46ac90c3e622f62f0a7-11927906589329.png" width="134px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup">Apple Ads</Anchor> | <Image alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/iossearchads.png" width="131px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-integration-setup-for-advertisers">Google Ads</Anchor> | <Image alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/googleadwords.png?v=1" width="47px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/google-marketing-platform-display-video-360-dv360-integration">Google Marketing Platform（DV360）</Anchor> | <Image alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/doubleclick.png?v=1" width="45px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup">Meta ads</Anchor> | <Image alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/facebook.png?v=1" width="67px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/roku-integration-with-appsflyer">Roku</Anchor> | <Image alt="roku.png" src="https://files.readme.io/4909a45e611700e5c2a69f94710226e65e10faf620e3a7939a2c038bea1736ca-33565070184337.png" width="150px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/snapchat-advanced-srn-integration-setup">Snapchat ｜ アドバンスSRN</Anchor> | <Image alt="snapchat_logo.png" src="https://files.readme.io/c9b62d55d5c1497011d7411a21dca6f1668308bbe2806ab238b71742c421b182-32259457816209.png" width="41px" /> |
| Tencent Social Ads | <Image alt="blobid0.jpg" src="https://files.readme.io/6d6e9661c9d81f80ffeedfdf4850a84f3cc183faa49a514d1d3bb116641738da-32259428896017.jpg" width="80px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">TikTok for Business ｜ アドバンスSRN</Anchor> | ![TTFB_logo__4C_horizontal_black.png](https://files.readme.io/caa8c9e02b161eea10740cb79f26d04d3324e87b9cfd929281374d2d7936ef2e-32259428903953.png) |
| <Anchor target="_blank" href="/marketers/ja/docs/x-ads-formerly-twitter-ads-setup-guide-overview">X Ads</Anchor> | <Image alt="X Ads logo.png" src="https://files.readme.io/cecae90650321943ad1cb6d22b7f27d3d28b0484f1706cb1be1a19099dfbb20d-20375448207377.png" width="37px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/yahoo-integration-setup">Yahoo（Oath: Ad Platforms / Yahoo Gemini）</Anchor> | <Image alt="verizonmedia.png" src="https://files.readme.io/36291ff556d07a5dbf2ae8ff693ea33d21dae9e0518a94b251202634a24049cf-32259428916369.png" width="76px" /> |
| <Anchor target="_blank" href="/marketers/ja/docs/yahoo-japan-search-ads-campaign-configuration">Yahoo! Search Ads</Anchor> | <Image alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/yahoojapansearch.png" width="139px" /> |

**注意：** SRNには、<Anchor target="_blank" href="/marketers/ja/docs/user-level-data-retention">ユーザーレベルのデータの利用と保持に関する制限</Anchor>があります。

<div id="attribution" />

## アトリビューション

非SRNのアドネットワークはアトリビューションリンクを使ってAppsFlyerにイベントを報告します。一方、SRNはAppsFlyerからインストールの通知を受けると、デバイスIDを使って自社でアトリビューションを行います。 iOSアプリのアトリビューションには、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKAN</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）のフレームワーク</Anchor>が使用されます。

SRNと非SRNのいずれについても、AppsFlyerのアトリビューションは次の仕組みに基づいています。

* ラストタッチおよびマルチタッチの手法。
* 関連するインプレッションとクリックのデータを順序付ける、AppsFlyerの標準アトリビューションロジック。

<div id="how-does-attribution-work-with-srns" />

### SRNのアトリビューションはどのように行われますか？

SRNは、新規インストールやアプリ内イベントなどを、次の仕組みでAppsFlyerに報告します。

* APIを使用して、アトリビューション・計測プロバイダーと通信します。
* サードパーティのアトリビューションプロバイダーがインストールを検出すると、広告IDを使ってSRNに問い合わせます。
* SRNは、関連する広告クリックやインプレッションの詳細を報告します。

AppsFlyerがアトリビューションを行った後、<Anchor target="_blank" href="/marketers/ja/docs/user-level-data-retention#パートナーごとのデータ保持期間">パートナーのデータ保持期間</Anchor>中は、お客様からSRNにアプリ内イベントのポストバックが送信されます。

<div id="how-does-attribution-work-with-advanced-srns" />

### アドバンスSRNのアトリビューションはどのように行われますか？

アドバンスSRNは、通常のSRNと同じアトリビューション方法に対応しています。さらに、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-knowledge-base-glossary#aggregated-advanced-privacy">高プライバシー一括設定（AAP）</Anchor>のフレームワークによる計測にも対応しています。対応内容はアドネットワークによって異なり、二重同意が得られた場合の広告IDに基づくアトリビューションや、クリックとインプレッションのデータに基づくキャンペーン計測モデリングなどが含まれます。

<div id="install-attribution" />

### インストールアトリビューション

ユーザーは、アプリをインストールするまでに、複数の広告を見たり、広告に反応したりします。一般的にアトリビューションプロバイダーは、実際のインストール直前の最後のクリックにインストールを紐づける、ラストタッチアトリビューションを提供しています。

アプリの初回起動時には、次の処理が行われます。

* AppsFlyerは、以下を確認します。
  * アプリがSRNからのトラフィックを受け入れるように設定されていること。
  * ユーザーの広告IDがあること。
* 両方の条件を満たす場合、AppsFlyerは広告IDを使ってSRNに問い合わせます。
* AppsFlyerは、SRNからのアトリビューションの申告を考慮したうえで、アトリビューションを行います。

<div id="install-attribution-examples" />

#### インストールアトリビューションの例

<div id="example-a-assisted-attribution" />

<Accordion title="例A ｜ アシストアトリビューション">

<Image align="center" alt="SRN_1.png" src="https://files.readme.io/8e244c99f54b36a4e88b03bf05bb7ca0da2db5c7c601882ea9f68c191c38981b-32259428920337.png" />

**月曜日：** ネットワークAがユーザーのクリックを報告します。

**火曜日：** ネットワークBが動画エンゲージメントを報告します。

**水曜日：** ネットワークCがプレイアブル広告のクリックを報告し、その30分後にインストールが発生します。

**AppsFlyer**は、インストールをネットワークCにアトリビューションし、ネットワークAとBをインストールのアシスト元として評価します。

AppsFlyerは、アシストデータ（インストール前に発生した、アトリビューション先にならなかったエンゲージメント）を広告主に提供します。広告主はこのデータを使って、マルチタッチアトリビューションや貢献度を配分するアトリビューションのモデルをカスタマイズできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/measure-assisted-installs">アシストインストールの説明</Anchor>をご覧ください。

</Accordion>

<div id="example-b-last-click-attribution" />

<Accordion title="例B ｜ ラストクリックアトリビューション">

<Image align="center" alt="SRN_2.png" src="https://files.readme.io/6817d8235acfdbbb5324d07ea8a31ace21cf2306e8e099129d9802e3e0d58b0c-32259457863825.png" />

**ネットワークD**（SRN）は、ネットワークCより数分早いクリックを報告します。

**ネットワークC**は、標準的なアトリビューション連携を使用しています。

最後のクリックがネットワークCで発生しているため、**AppsFlyer**はインストールをネットワークCにアトリビューションします。

</Accordion>

<div id="attribution-windows" />

### アトリビューション期間

アトリビューション期間には、ルックバック期間とビュースルー期間があります。 一部のSRNは、1〜28日の期間内に発生したクリックやインプレッションを基に、インプレッション単価（CPM）やアクション単価（CPA）によって、インストールに対する料金を広告主に請求します。

**AppsFlyer**は、広告主が希望するアトリビューション方法とルックバック期間に基づき、インストール、アクティビティ、実効インストール単価（eCPI）、実効アクション単価（eCPA）をアトリビューションします。

**広告主**は、SRNのアトリビューションのルックバック期間やビュースルーモデルに基づいて、インストールの料金を支払う必要が生じる場合があります。

* 広告主は、AppsFlyerが提供するサードパーティとしての統一的なアトリビューション手法を、広告費の最適化と配分に役立てることを期待しています。
* その理由は、 AppsFlyerが広告主の定めた条件に基づいて、実際のeCPIとeCPAをレポートするためです。
* SRNは独自の支払い条件を定めることが多いため、短期的にはSRNに有利になる場合があります。広告主はサードパーティのアトリビューションプロバイダーを利用することで、この偏りを是正できます。

<div id="deep-linking-with-srns" />

## SRNでのディープリンク

リンクをクリックしたユーザーがアプリを開けるようにするには、App Links / Universal Links / URIスキームを設定するだけで対応できます。ただし、ディープリンクやディファードディープリンクでアプリ内の特定のページや画面に遷移させる場合、SRNはAppsFlyerのディープリンク方式を使わず、独自の方法を使用します。

では、SRNから必要なデータを取得し、ユーザーをディープリンクで遷移させるには、どうすればよいでしょうか。

<div id="direct-deep-linking" />

<Accordion title="ダイレクトディープリンク">

ユーザーのデバイスでSRNのダイレクトディープリンクが実行される際、AppsFlyerのディープリンクメソッドは呼び出されません。次の例では、広告をクリックした既存ユーザーはFacebookの仕組みで対象の画面に直接遷移します。新規ユーザーにも、AppsFlyerのコンバージョンデータを使って同じ体験を提供できます。 <Anchor target="_blank" href="/marketers/ja/docs/meta-ads-faq#who-needs-facebooks-sdk">Meta adsでOneLinkを使ってディープリンクを実装する方法</Anchor>をご覧ください。

<div id="example" />

> 📄 **例**
>
> 「greatapp」のモバイルマーケティング担当者Jillは、一般のオーディエンスを対象に、Meta adsでディープリンクキャンペーンを実施することにしました。このキャンペーンでは、クリックしたすべてのユーザーを「bonus」画面に遷移させます。
> モバイル開発者のJackは、コンバージョンデータの取得後に次のロジックを追加します。
>
> 1. Facebook経由かどうか（"is\_fb=true"）を確認します。
> 2. 該当する場合、広告グループのパラメータの値を取得します。
> 3. 値に「bonus」という文字列が含まれていれば、ユーザーを「bonus」画面に遷移させます。

</Accordion>

<div id="deferred-deep-linking" />

<Accordion title="ディファードディープリンク">

ダイレクトディープリンクとは異なり、SRNのディファードディープリンクはAppsFlyerのGCD APIを使用して実装できます。  AppsFlyerはコンバージョンデータを受信し、初回起動時にアプリがそのデータを取得できるようにします。 SRNのディープリンク / リターゲティングキャンペーンをクリックしてからインストールした新規ユーザーは、このコンバージョンデータを使って、起動時にアプリ内の目的の画面に遷移させることができます。

Google Ads、Meta（アプリにFB SDKを実装している場合）、Snapchat、TikTok for Businessでは、実際のディープリンク値を使ったディファードディープリンクに対応しています。この値は、GCDを介して`af_dp`フィールドから取得できます。 TikTok for Businessでは、`deep_link_value`フィールドからもこの値を取得できます。

一方、ほかのSRNでは、通常のAppsFlyerのディープリンクパラメータは、ディープリンクデータに含まれていません。このデータをアプリ内で利用するには、キャンペーン名、広告セット名、広告名など、取得可能なパラメータに基づく追加のロジックを開発者が実装する必要があります。

</Accordion>

<div id="ios-implications" />

## iOSに関する留意点

ほとんどのSRNはSKAdNetworkに対応しており、AppsFlyerとの必要な連携も実装されています。

<div id="ios-145-srn-attribution" />

<Accordion title="iOS 14.5でのSRNアトリビューション">

iOS 14.5以降では、ユーザーが広告主アプリとパブリッシャーアプリの両方でATTに同意した場合（<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-knowledge-base-glossary#デュアル同意">二重同意</Anchor>）、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKAdNetworkダッシュボード</Anchor>に記録されるSRN経由のインストールが、従来のダッシュボードにも表示されます。

<div id="note" />

> 📘 **注意**
>
> * 従来のダッシュボードでは、SRNにアトリビューションされるインストール数が減少します。 SRNの成果を評価する際は、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKAdNetworkダッシュボード</Anchor>を使用してください。全体として、SRNにアトリビューションされるインストールが減り、その分オーガニックインストールが増えることが想定されます。ただし、アドバンスSRNは<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）</Anchor>のフレームワークやその他のプライバシー保護手法による計測にも対応しているため、影響は比較的小さくなります。
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKAdNetworkダッシュボード</Anchor>は、インストールから48〜72時間遅れて更新されます。
> * Apple Ads（ASA）経由のインストールは、SKAdNetworkダッシュボードではアトリビューションされません。

</Accordion>

<div id="sending-event-postbacks-to-srns" />

<Accordion title="SRNへのイベントポストバックの送信">

SRNが受信したイベントポストバックを処理するには、ポストバックにデバイスIDが含まれている必要があります。 SRNはこのIDを使って、報告されたユーザーの行動を自社でアトリビューションします。 iOS 14ユーザーの多くは、デバイスID（IDFA）へのアクセスに同意していません。この場合、次のような影響が想定されます。

* SRNに送信されるイベントポストバック数の減少
* すべてのイベントを記録するAppsFlyerと、SRNとの間でのイベントポストバック数の差異

<div id="note-1" />

> 📘 **注意**
>
> * 広告IDを取得できない場合、インストール、アプリ起動、アプリ内イベントのポストバックはSRNに送信されません。[ただし、一部のケースでは、広告IDを取得できなくても、限定的なポストバックがSRNに送信される場合があります](/docs/self-reporting-networks-srns#does-appsflyer-send-postbacks-for-missing-advertising-ids-idfagaid)[。](/docs/self-reporting-networks-srns#does-appsflyer-send-postbacks-for-missing-advertising-ids-idfagaid)
> * クリックを利用するアドネットワークは、デバイスIDではなく独自のトランザクションIDを使ってイベントポストバック情報を自社でアトリビューションするため、この影響を受けません。

</Accordion>

<div id="faq" />

## よくある質問

<div id="how-does-retargeting-work-with-srns" />

<Accordion title="SRNでのリターゲティングはどのように行われますか？">

非SRNのリターゲティングクリックは、リターゲティング用のアトリビューションリンクに`is_retargeting=true`パラメータがあることで簡単に識別できます。  
SRNには、これに相当する識別情報がありません。そのため、AppsFlyerは別のロジックを使って、SRNからのリエンゲージメントをアトリビューションします。

* 前提条件：
  * ［**アプリ設定**］ページで［**リターゲティングを有効化**］をオンにします。
  * ［**有効な連携**］ページでSRNを選択し、［**リターゲティング**］をオンにします。
* AppsFlyerは、アプリが起動されるたびに、そのデバイスIDに紐づくユーザーが、そのアプリのキャンペーン広告に最近反応したかをSRNに問い合わせます。
  * SRNからエンゲージメントの詳細が返された場合、AppsFlyerは、そのエンゲージメントがルックバック期間内にあり、前回のリエンゲージメントから最小間隔を過ぎているかを検証します。
  * 検証を通過したエンゲージメントは、リエンゲージメントとして記録され、SRNにアトリビューションされます。

</Accordion>

<div id="what-is-srn-mistargeting" />

<Accordion title="SRNでの意図しないターゲティングとは何ですか？">

SRNキャンペーンでは、ユーザー獲得キャンペーンはアプリ未利用者、リターゲティングキャンペーンは既存ユーザーを対象とするべきですが、必ずしもそのとおりに配信されるとは限りません。

同じSRNでユーザー獲得とリターゲティングの両方のキャンペーンを実施すると、意図しないユーザーに広告が配信されることがあります。その結果、想定していないトラフィックに費用を支払うことになります。

**想定する状況：** AppsFlyerで、あるSRNとの連携をユーザー獲得キャンペーン用に有効にしています。

* AppsFlyerはアプリの起動のたびに、その広告IDのユーザーに最近のエンゲージメントがあるかをSRNに問い合わせます。
* エンゲージメントがある場合、次の処理が行われます。
  * SRNがキャンペーン名を返します。
  * AppsFlyerは初回起動かどうかを判断し、それに応じてアトリビューションします。  
    **初回起動**：新規インストールがキャンペーンにアトリビューションされます。  
    **2回目以降の起動**：リターゲティングイベントがキャンペーンにアトリビューションされます。

**結果：** ユーザー獲得キャンペーンからリターゲティングイベントが発生し、無駄な費用につながります。

<div id="is-mistargeting-a-problem" />

#### 意図しないターゲティングは、どの程度問題になりますか？

AppsFlyerのデータアナリストが、ある月のMeta adsの**ユーザー獲得**キャンペーンを調査しました。

* 調査対象では、リターゲティングが有効になっていました。
* キャンペーンの30%で、配信対象ユーザーの15%以上が既存のアプリユーザーでした。
* キャンペーンの5%では、配信対象ユーザーの40%以上が既存のアプリユーザーでした。
* **調査の結果、SRNのユーザー獲得キャンペーンでは、配信対象の10人に1人が、すでにアプリを利用していることが分かりました。**

<Image align="center" alt="mistargeted_users.png" src="https://files.readme.io/e135e9fc9ccda47a5d06c9595f171a60f9892f4c63212b4e459eeec897b16a3b-32259428927505.png" />

<div id="solving-the-mistargeting-problem" />

#### 意図しないターゲティングの解消

**基本的な対策：** ユーザー獲得キャンペーンの対象から、既存のアプリユーザーを除外します。

* これにより、SRNの配信対象を新規ユーザー候補に限定できます。
* **同じ予算で新規ユーザー獲得の成果を最大化できます**。
* たとえば月1回など、定期的にキャンペーンの対象を手動で更新します。
* ただし、更新の間隔が空くため、インストール後の最初の1か月は、既存ユーザーにもユーザー獲得キャンペーンの広告が配信される可能性があります。

AppsFlyerのプレミアム機能である<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">**Audiences**</Anchor>を利用すると、ユーザーの任意のセグメントを、数十のアドネットワークに毎日自動送信できます。

AppsFlyerの調査では、意図しないターゲティングを解消することで、マーケティングやユーザー獲得の成果が大きく改善する可能性が示されています。

</Accordion>

<div id="why-is-the-original-url-field-empty-in-raw-data-reports" />

<Accordion title="ローデータレポートのOriginal URLフィールドが空なのはなぜですか？">

クリックはSRNの環境内で発生し、AppsFlyerのアトリビューションリンクは使用されません。そのため、AppsFlyerはそのクリックに紐づくOriginal URLのデータを取得できません。

</Accordion>

<div id="dashboard-doesnt-show-srn-clicks-and-impressions" />

<Accordion title="ダッシュボードにSRNのクリックやインプレッションが表示されない">

クリックはSRNの環境内で発生し、AppsFlyerのアトリビューションリンクは使用されません。そのため、一部のSRNはクリックやインプレッションのデータをAppsFlyerに提供していません。

<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup#cost-clicks-and-impressions">Meta Ads</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-cost-and-ad-revenue">Google</Anchor>は、集計データをAppsFlyerに提供しています。

</Accordion>

<div id="can-agencies-configure-srn-campaigns" />

<Accordion title="代理店はSRNキャンペーンを設定できますか？">

はい。<Anchor target="_blank" href="/partners/ja/docs/about-agency-accounts#セルフレポーティングネットワーク">代理店によるSRNの設定についてはこちら</Anchor>をご覧ください。

</Accordion>

<div id="does-appsflyer-send-postbacks-for-missing-advertising-ids-idfagaid" />

<Accordion title="広告IDがなくてもポストバックは送信されますか？">

広告IDが空文字列（“”）、または「00000000-0000-0000-0000-000000000000」（ゼロ化されたIDFA）の場合、次の例外を除き、インストール、アプリ起動、アプリ内イベントのポストバックは送信されません。

* Google Ads：Google Adsとのリマーケティング計測連携では、二重同意が得られていないユーザーがアプリを起動したりアプリ内イベントを実行したりすると、`gbraid`とイベント情報がGoogle Adsに送信されます（`additional_data_json`イベント）。
* Google Ads：AndroidでデバイスIDがない場合でも、インストールのリファラに`gclid`が含まれているか、リエンゲージメントイベントのディープリンクに`gclid`パラメータが含まれていれば、`gclid`とイベント情報がGoogle Adsに送信されます。
* Meta：Facebook CookieやキャンペーンID（ディープリンクまたは過去のリエンゲージメントに含まれるもの）がある場合、またはAEMのスイッチが有効な場合。
* Snapchatと<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">TikTok for Business ｜ アドバンスSRN</Anchor>：確率論的モデリングによってSnapchatまたはTikTokにアトリビューションされたインストールに紐づくアプリ内イベントを受信した場合、ポストバックが送信されます。

**Google Adsの**`gbraid`**パラメータ：** Googleが生成する集計識別子です。デバイスのグループを識別し、ディープリンクで参照されます。

**Google Click ID（**`gclid`**パラメータ）：** 広告のクリック時にURLで渡されるパラメータで、キャンペーンや広告に紐づくその他のクリック属性を識別します。広告のトラッキングやキャンペーンのアトリビューションに使用されます。

</Accordion>

<div id="are-clicks-and-impressions-from-srns-available-in-raw-data-reports" />

<Accordion title="SRNのクリックとインプレッションはローデータレポートで取得できますか？">

いいえ。SRNのクリックとインプレッションは、ローデータレポートでは共有されません。 SRNのデータはアトリビューションに使用されますが、クリックとインプレッションのローデータはレポートに含まれません。これは、TikTok、Snap、Meta、Googleを含むすべてのSRNに適用されます。

</Accordion>

<div data-zendesk-anchors="srns-integrated-with-appsflyer=appsflyer%E3%81%A8%E9%80%A3%E6%90%BA%E3%81%97%E3%81%A6%E3%81%84%E3%82%8Bsrn h_01HFM2MET40AFB84AW5N8GKWF3=appsflyer%E3%81%A8%E9%80%A3%E6%90%BA%E3%81%97%E3%81%A6%E3%81%84%E3%82%8Bsrn attribution=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HFM2MET4ZNKEZBT3S74N8CMC=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 how-does-attribution-work-with-srns=srn%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E8%A1%8C%E3%82%8F%E3%82%8C%E3%81%BE%E3%81%99%E3%81%8B h_01HFM2MET42R6C87XB5RWX9ABJ=srn%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E8%A1%8C%E3%82%8F%E3%82%8C%E3%81%BE%E3%81%99%E3%81%8B how-does-attribution-work-with-advanced%E2%80%94srns=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9srn%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E8%A1%8C%E3%82%8F%E3%82%8C%E3%81%BE%E3%81%99%E3%81%8B h_01HFM2MET4Q6WCSANH18VTGBQX=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9srn%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AF%E3%81%A9%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E8%A1%8C%E3%82%8F%E3%82%8C%E3%81%BE%E3%81%99%E3%81%8B install-attribution=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HFM2MET4YQGN3GZKTTBRQ4HK=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 install-attribution-examples=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BE%8B h_01HFM2MET40Y9V8YGA20CCGVNN=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BE%8B h_01HFM2MET47BP3T07NTRVDWSJ3=example-a-assisted-attribution h_01HFM2MET4FY6SRS534NEA25WV=example-b-last-click-attribution attribution-windows=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%9F%E9%96%93 h_01HFM2MET4ZJF290QNE3TPXQMA=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%9F%E9%96%93 deep-linking-with-srns=srn%E3%81%A7%E3%81%AE%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF h_01HFM2MET4ZA6WD6HX92JNFW7X=srn%E3%81%A7%E3%81%AE%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF h_01HFM2MET4VZX943736W52V0ZJ=direct-deep-linking h_01HFM2MET4HSVHM0Q1C8D5Z279=%E4%BE%8B h_01HFM2MET4WGVMRJW7NJ7TF8GQ=deferred-deep-linking ios-implications=ios%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%95%99%E6%84%8F%E7%82%B9 h_01HFM2MET4DGERZJ18A7CEFDS9=ios%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%95%99%E6%84%8F%E7%82%B9 h_01HFM2MET4SRX0YRZRMHBY6DKT=ios-145-srn-attribution h_01HFM2MET471M5J2XFE7G2Z6J3=%E6%B3%A8%E6%84%8F h_01HFM2MET42KNAMWE9S9BSF4PK=sending-event-postbacks-to-srns h_01HFM2MET4WJ6TMTXM03NFFCAG=%E6%B3%A8%E6%84%8F-1 faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HFM2MET49FZ8QHDMA7H92BTE=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HFM2MET4VYGPWR98HMAWK4YP=how-does-retargeting-work-with-srns h_01HFM2MET4JGYTW6P1VGYMYGFS=what-is-srn-mistargeting is-mistargeting-a-problem=%E6%84%8F%E5%9B%B3%E3%81%97%E3%81%AA%E3%81%84%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AF%E3%81%A9%E3%81%AE%E7%A8%8B%E5%BA%A6%E5%95%8F%E9%A1%8C%E3%81%AB%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%81%8B h_01HFM2MET4C1HMWH715XP42ZAQ=%E6%84%8F%E5%9B%B3%E3%81%97%E3%81%AA%E3%81%84%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AF%E3%81%A9%E3%81%AE%E7%A8%8B%E5%BA%A6%E5%95%8F%E9%A1%8C%E3%81%AB%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%81%8B solving-the-mistargeting-problem=%E6%84%8F%E5%9B%B3%E3%81%97%E3%81%AA%E3%81%84%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E8%A7%A3%E6%B6%88 h_01HFM2MET41CDCP8VNGR39YMCK=%E6%84%8F%E5%9B%B3%E3%81%97%E3%81%AA%E3%81%84%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E8%A7%A3%E6%B6%88 h_01HFM2MET4DETEHT8PACHS6C6B=why-is-the-original-url-field-empty-in-raw-data-reports h_01HFM2MET48Y4ATGB1HNDGSFEP=dashboard-doesnt-show-srn-clicks-and-impressions h_01HFM2MET4JEA8BBGN564CQPYX=can-agencies-configure-srn-campaigns h_01HFM2MET42V7AVV2BPZGDRARV=does-appsflyer-send-postbacks-for-missing-advertising-ids-idfagaid h_01JMJ79S862T4M96ECZPVRZVJJ=are-clicks-and-impressions-from-srns-available-in-raw-data-reports" />
