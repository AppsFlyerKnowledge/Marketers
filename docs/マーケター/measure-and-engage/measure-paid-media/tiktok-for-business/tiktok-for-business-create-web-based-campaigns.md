---
title: TikTok for Business ｜ Webキャンペーンの作成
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
  created_at: '2025-10-31T12:09:51Z'
  edited_at: '2026-11-12T12:00:14Z'
  id: 40496161157521
  locale: ja
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ja/articles/40496161157521
---
> **概要：** TikTok AdsのWebキャンペーンを使って、TikTok Ads経由のWeb-to-appコンバージョンをアトリビューションします。

<div id="overview" />

## 概要

AppsFlyerは、ユーザー獲得を目的とするWebキャンペーン向けにTikTok Ads（`tiktokweb_int`）連携を提供しています。TikTokのEvents APIを通じて、アトリビューションとコンバージョンのデータを直接レポートできます。 TikTokは、このデータを広告ターゲティングの最適化、成果の計測、カスタムオーディエンスの作成に利用できます。

<div id="important" />

> 🚧 **重要**
>
> 現在、TikTok Web連携は、CAPIへのリエンゲージメントポストバックの送信に対応していません。

<div id="prerequisites" />

### 前提条件

TikTok Web連携を有効にする前に、[TikTok Ads Manager](https://getstarted.tiktok.com/grow-your-business-gb?lang=en&attr_source=google&attr_source=google&attr_medium=search-br-ad&attr_medium=search-br-ad&attr_adgroup_id=155057567247&attr_adgroup_id=155057567247&attr_term=tiktok%20ads%20manager&attr_term=tiktok%20ads%20manager&no_parent_redirect=1&no_parent_redirect=1&creative=%7BGenZCopy%7D&matchtype=e&gad_source=1&gad_campaignid=20368896948&gbraid=0AAAAACeGRgRdqveOjiUJwxN0-j9g7VjPg&gclid=Cj0KCQjwmYzIBhC6ARIsAHA3IkTKsL0d1xAZLIO_9GIkDDIJR-jZs9jDGVa1hTDbsLzcxZl2j6p7ITcaAhf1EALw_wcB)のビジネスアカウントを用意してください。

<div id="how-to-create-a-tiktok-web-ads-campaign" />

### TikTok Web Adsキャンペーンの作成方法

この記事では、AppsFlyerを利用して、モバイルアプリ向けのWebキャンペーンをTikTok Adsで設定する方法を説明します。 TikTok AdsとAppsFlyerの連携、両プラットフォームでのキャンペーン設定、OneLink Smart ScriptまたはOneLink Smart Bannersを使用するランディングページの作成を行います。

必須の設定手順は次のとおりです。

* [AppsFlyerでTikTok Web Ads連携を設定](#appsflyerでのtiktok-web-ads連携の設定)（必須）
* [TikTok AdsでAppsFlyer連携を設定](#tiktok-adsでのappsflyer連携の設定)（必須）

以下は任意の手順です。

* <Anchor target="_blank" href="/marketers/ja/docs/meta-ads-create-web-based-campaigns#h_01HZKNS17KPJMP74HQKWY022T2">OneLink Smart Scriptを使用したランディングページの作成</Anchor>（任意）
* [OneLink Smart Bannersを使用したランディングページの作成](#onelink-smart-bannersを使ったランディングページの作成)（任意）

<div id="set-up-tiktok-web-ads-integration-in-appsflyer" />

## AppsFlyerでのTikTok Web Ads連携の設定

最初にTikTok Web連携を有効にし、AppsFlyerからEvents APIに送信するポストバックを設定します。

<div id="1-activate-the-tiktok-web-ads-integration" />

<Accordion title="1. TikTok Web Ads連携の有効化">

TikTok Web Ads連携を有効にする手順：

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［Partner Marketplace］</strong>を開きます。
2. **TikTok Web**（または`tiktokweb_int`）を検索して選択します。設定ページに移動します。
3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。 パートナーを利用している間は、トグルをオン（<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">有効</Anchor>）にしておく必要があります。
4. iOSアプリの連携を設定する場合は、<strong>［高プライバシーモード（AP）］</strong>をオフにします。
5. **詳細マッチングデータの共有：** オンにすると、AppsFlyerに送信するイベント情報に含まれる詳細マッチングの項目（ハッシュ化したメールアドレス、電話番号、名、姓など）をTikTokに共有します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/advanced-matching-data-sharing">詳細マッチングデータの共有</Anchor>をご覧ください。
6. **Pixel ID（ピクセルID）：** ピクセルIDを入力します。<Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">こちらの手順</Anchor>に従って、TikTok Ads Managerで作成または取得できます。
7. **アクセストークン：** アクセストークンを入力します。作成・取得方法は、<Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">こちらの手順</Anchor>に従ってください。
8. **TikTok Adsによるユーザーの個人情報の利用を制限（CCPA）：** このトグルをオンにして、<Anchor target="_blank" href="/marketers/ja/docs/send-opendsr-api-requests">データ保護法</Anchor>への対応を有効にします。

   <div id="note" />

   > 📘 **注意**
   >
   > CCPAのプライバシー規則に対応すると、カリフォルニア州や、同様に配慮が必要な米国の他の州に所在するTikTok Adsユーザーのデータが制限されます。


</Accordion>

<div id="2-enable-viewthrough-attribution" />

<Accordion title="2. ビュースルーアトリビューションの有効化">

AppsFlyerは、[Smart Script](#onelink-smart-scriptを使ったランディングページの作成)または[Smart Banners](#onelink-smart-bannersを使ったランディングページの作成)を実装したランディングページを使用する、TikTok Webキャンペーンのビュースルーアトリビューションに対応しています。広告を直接クリックしていない場合でも、広告閲覧によるアプリインストールを確率論的モデリング（PMOD）でアトリビューションできます。

ユーザーがTikTok Web広告をクリックし、[Smart Script](#onelink-smart-scriptを使ったランディングページの作成)または[Smart Banners](#onelink-smart-bannersを使ったランディングページの作成)を実装したランディングページにアクセスすると、その後のアプリインストールをAppsFlyerでアトリビューションできます。 `ttclid`を取得できる場合は、TikTokへのポストバックに含めることで、アトリビューションの精度を高めます。

**TikTok Webのビュースルーアトリビューションを有効にする手順：**

1. AppsFlyerのサイドメニューから、**［有効な連携］** > <strong>［TikTok web ads］</strong>を開きます。
2. <strong>［連携］</strong>タブで、<strong>［インストール計測］</strong>セクションまでスクロールします。
3. <strong>［インストールのビュースルーアトリビューション］</strong>をオンにします。
4. <strong>［任意］［クロスプラットフォームの同等アトリビューション優先度］</strong>をオンにし、そのルックバック期間を設定します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-cross-platform-links-for-multi-device-campaigns#step-3-enable-equal-priority-for-crossplatform-impressions">クロスプラットフォームのインプレッションに同等の優先度を設定する方法</Anchor>をご覧ください。
5. <strong>［計測リンク］</strong>タブを開きます。
6. <strong>［ビュースルーアトリビューション］</strong>セクションまでスクロールし、**ビュースルールックバック期間**を設定します（最大24時間）。
7. <strong>［連携を保存］</strong>をクリックして、設定を適用します。

</Accordion>

<div id="3-set-inapp-event-postbacks" />

<Accordion title="3. アプリ内イベントのポストバックの設定">

現在、TikTok Adsにデフォルトのポストバックが自動送信されるのは、インストールのみです。その他のイベントは、AppsFlyerのイベントをTikTok Adsのイベントにマッピングして、カスタムポストバックを作成できます。TikTok Ads Managerで確認できます。

アプリ内イベントのポストバックを設定する手順：

1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
2. 必要に応じて、アプリ内イベントのポストバック期間を設定します（一般的な設定方法は<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#アプリ内イベントのポストバック期間">こちらの記事</Anchor>を参照）。
3. <strong>［イベントを追加］</strong>をクリックし、イベントを一覧に追加します。
4. <strong>［AppsFlyerイベント］</strong>列のドロップダウンから、イベント名を選択します。 AppsFlyerは、アプリに実装されたSDKまたはサーバー間（S2S）イベントからイベント名を受信します。
5. <strong>［パートナー側のイベント名／ID］</strong>列<strong>で、</strong>定義済みのパートナーイベントから最も適切なものを選択します。
6. <strong>［対象ユーザーの流入元］</strong>列で<strong>［このパートナーのみ］</strong>を選択し、このパートナー経由で流入したユーザーのイベントに限ってポストバックを送信します。
7. <strong>［送信するデータ］</strong>列で、収益値を含めてイベントを送信するかどうかを選択します。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックに含めるデータ">ポストバックに含めるデータ</Anchor>をご覧ください。

   <div id="note-1" />

   > 📘 **注意**
   >
   > * 購入イベントを設定する場合は、<strong>［送信するデータ］</strong>列を<strong>［イベント値と収益］</strong>に設定してください。他の選択肢では、ポストバックの送信に失敗します。
   > * 現在、収益を含められるのは購入イベントのみです。

8. ［任意］<strong>［条件を追加］</strong>アイコンをクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">送信条件を設定</Anchor>します。
9. <strong>［連携を保存］</strong>をクリックします。
10. ［任意］連携を保存した後、設定ページから移動せずに、他のアプリについてもこのパートナーとの連携を設定できます。
    1. <span class="af-ol-a"></span>左上のパートナー名の下にあるアプリ名をクリックし、アプリ一覧を開きます。
    2. ドロップダウンから別のアプリを選択します。
    3. 選択したアプリについて、連携手順を繰り返します。

</Accordion>

<div id="set-up-appsflyer-integration-in-tiktok-ads" />

## TikTok AdsでのAppsFlyer連携の設定

TikTok Ads Managerで以下の手順を実施します。

<div id="1-set-the-campaign-type-objective-and-goals" />

<Accordion title="1. キャンペーンの種類、目的、目標の設定">

AppsFlyerから送信された定義済みのアプリ内イベントをキャンペーンの目標にできます。モバイルアプリのインストールを最適化する場合は、Download（ダウンロード）を選択します。

<div id="warning" />

> ❗️ **警告**
>
> Web-to-appのコンバージョンイベントを確実にTikTok Events API経由で送信するには、キャンペーン作成時に<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#measuring-app-activity-for-nonapp-campaigns">こちらの手順</Anchor>を実施しないでください。実施すると、TikTokがSRN API経由でこれらのコンバージョンを自社の成果として申告し、レポートや最適化に不整合が生じる場合があります。

</Accordion>

<div id="2-set-destination-url" />

<Accordion title="2. 遷移先URLの設定">

1. <strong>Destination（遷移先）</strong>の<strong>Website URL（WebサイトURL）</strong>欄<strong>に、</strong>広告の遷移先URLを入力します。 URLは、次のいずれかを指定します。
   * **Webランディングページ：** 以下の場合は、ランディングページの利用をおすすめします。
     * アプリが複数のプラットフォームに対応している場合。
     * 広告するプロダクトについて、ランディングページで詳しく説明したい場合。
     * ランディングページで、より多くのデータを収集したい場合。

       いずれの場合も、[Smart Script](#onelink-smart-scriptを使ったランディングページの作成)または[Smart Banners](#onelink-smart-bannersを使ったランディングページの作成)を実装したランディングページを作成してください。
   * **AppsFlyer計測リンク：** ランディングページを経由せずに直接ストアに誘導してアプリをダウンロードしてもらう場合は、AppsFlyer計測リンク（OneLink、単一プラットフォーム、クロスプラットフォーム）の利用をおすすめします。
2. <strong>Build a URL parameter（URLパラメータを作成）</strong>をクリックし、ランディングページURLまたはAppsFlyer計測リンクにURLパラメータを追加します。
3. <strong>Custom parameters（カスタムパラメータ）</strong>で、<strong>Add parameter（パラメータを追加）</strong>をクリックします。
4. AppsFlyerのパラメータを、対応するTikTokの値にマッピングします。マッピングするパラメータは、遷移先がランディングページ、計測リンク、PC・コンソールのストアのいずれかによって異なります。

   <div id="landing-page-or-attribution-link" />

   #### ランディングページまたは計測リンク

   遷移先URLが**ランディングページ、OneLink計測リンク、単一プラットフォームの計測リンク**の場合は、以下のAppsFlyerパラメータを対応するTikTokの値にマッピングします。

| AppsFlyerのパラメータ | マッピングするTikTokの値 |
| --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#pid">`pid`</Anchor> | `tiktokweb_int` |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#c">`c`</Anchor>* | **\_\_campaign\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_c_id">`af_c_id`</Anchor> | **\_\_campaign\_id\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_adset">`af_adset`</Anchor> | **\_\_aid\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_adset_id">`af_adset_id`</Anchor> | **\_\_aid\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_ad">`af_ad`</Anchor> | **\_\_cid\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_ad_id">`af_ad_id`</Anchor> | **\_\_cid\_\_** |

   * キャンペーンを分析しやすくするため、キャンペーン名の先頭または末尾に種類（Webまたはモバイル）を含めてください（例：campaign-name\_web）。

   生成されるURLの例：

   ```
   https://app.appsflyer.com/{app_id}?pid=tiktokweb_int&c=__campaign_name__&af_c_id=__campaign_id__&af_adset=__aid_name__&af_adset_id=__aid__&af_ad=__cid_name__&af_ad_id=__cid__&af_r={https://Add-your-store-url.com}
   ```

   アプリのAPKをGoogle Playストアで配信していない場合は、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_r">`af_r`</Anchor>パラメータを追加し、ストアURLを指定します。例：`https://Add-your-store-url.com`

   <div id="pc-or-console-store" />

   #### PCまたはコンソールのストア

   リンク先URLが**PCまたはコンソールのストア**の場合は、以下の表に従ってリンクを作成します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">CTV・PC・コンソールプラットフォーム向けの直接アトリビューションリンク</Anchor>をご覧ください。

| リンクの構成要素 | 値 |
| --- | --- |
| ベースURL | engagements.appsflyer.com/v1.0/c2s/click/app/ |
| 必須のパスパラメータ | ▪ platform（例：steam）  <br />▪ app\_id（例：123456） |
| 必須のクエリパラメータ | ▪ af\_media\_source  <br />▪ af\_campaign\_id  <br />▪ af\_r |
| その他のパラメータ | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links#パラメータ">すべてのパラメータを確認</Anchor> |
| URLの構造 | `https://engagements.appsflyer.com/v1.0/c2s/click/app/{platform}/{app_id}?af_media_source={media_source}&af_campaign_id={campaign_id}&af_r={app_store_url}` |

   以下のAppsFlyerパラメータに、対応するTikTokの値をマッピングします。

| AppsFlyerのパラメータ | マッピングするTikTokの値 |
| --- | --- |
| `af_media_source` | `tiktokweb_int` |
| `af_campaign` * | **\_\_campaign\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_c_id">`af_campaign_id`</Anchor> | **\_\_campaign\_id\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_adset">`af_adset`</Anchor> | **\_\_aid\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_adset_id">`af_adset_id`</Anchor> | **\_\_aid\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_ad">`af_ad`</Anchor> | **\_\_cid\_name\_\_** |
| <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_ad_id">`af_ad_id`</Anchor> | **\_\_cid\_\_** |

   * キャンペーンを分析しやすくするため、キャンペーン名の先頭または末尾に種類（Webまたはモバイル）を含めてください（例：campaign-name\_web）。

   クロスプラットフォームURLの例：

   ```
   https://engagements.appsflyer.com/v1.0/c2s/click/app/steam/123456?af_media_source=tiktokweb_int&af_campaign_id=__campaign_id__&af_campaign=__campaign_name__&af_adset=__aid_name__&af_adset_id=__aid__&af_ad=__cid_name__&af_ad_id=__cid__&af_r=https%3A%2F%2Fstore.steampowered.com%2Fapp%2F440%2FTest_app2%2F%3Futm_term%3Dhello
   ```

   <div id="note-2" />

   > 📘 **注意**
   >
   > 広告がクリックされると、TikTokによってリンク先URLに`ttclid={{ttclid}}`が自動的に追加されます。


</Accordion>

<div id="note-3" />

<div id="create-a-landing-page-with-onelink-smart-script" />

## OneLink Smart Scriptを使ったランディングページの作成

**ユーザージャーニー：** ユーザーがTikTok広告をクリックし、モバイルWebサイトに移動します。移動先のページには、1つ以上のプラットフォームからアプリをダウンロードするよう促すCTAボタンが表示されます。ボタンをクリックすると、ユーザーはストアにリダイレクトされます。

<div id="endtoend-data-flow" />

<Accordion title="データフローの全体像">

<Image align="center" alt="" src="https://files.readme.io/95b5a593eba3bc0bafb629bb8a27d83c077d5815a79897c004f8f085fa8e953b-25646834953105.png" />

1. TikTok広告のURLに、`pid=tiktokweb_int`パラメータが含まれています。ユーザーが広告をクリックすると、クリック先URLに`ttclid`パラメータが自動的に追加されます。
2. ユーザーは、リンク先URLであるSmart Scriptを設置したランディングページにリダイレクトされます。
3. ランディングページが読み込まれると、Smart Scriptは受信URLのパラメータを含むインプレッションをAppsFlyerに送信します。このインプレッションにより、Webランディングページを起点としたビュースルーアトリビューションが可能になります。インプレッションとビュースルーアトリビューションについては、<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">こちら</Anchor>をご覧ください。
4. Smart Scriptは、`ttclid`を含む受信URLのパラメータに基づいて、ページ上のCTAボタン用の送信URLを生成します。ボタンには、以下のようなリンク先を設定できます。
   * OneLinkアトリビューションリンクを経由したGoogle PlayおよびApp Storeへの遷移。
   * 複数のプラットフォームのストア（CTV、Epic、Steamなど）への遷移。この場合、Smart Scriptはプラットフォームごとにアトリビューションリンクを生成し、それぞれのストアに誘導します。
   * ユーザーのデバイスへのAPKファイルのダウンロード。
5. ユーザーがCTAボタンをクリックすると、クリックが送信され、AppsFlyerに記録されます。
6. ユーザーはストアにリダイレクトされ、アプリをダウンロードします。
7. ユーザーがアプリを開くと、インストールイベントがAppsFlyerに記録されます。
8. AppsFlyerは確率論的モデリングに基づいてインストールのアトリビューションを行います。[インストールリファラ](https://www.appsflyer.com/glossary/install-referrer/)を利用できる場合は、確定的な手法を使用します。
9. `ttclid`などのイベントパラメータを含むポストバックが生成され、Events API経由でTikTokに送信されます。 TikTokは`ttclid`パラメータを使って該当のクリックを特定し、その他のパラメータをキャンペーンの最適化に活用します。

</Accordion>

<div id="set-up-a-smart-script-landing-page" />

<Accordion title="Smart Scriptを使ったランディングページの設定">

Smart Scriptを利用するTikTok Adsキャンペーンを、以下の手順で設定します。

1. キャンペーンで使用するOneLinkアトリビューションリンクのテンプレートを設定します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレートの作成方法</Anchor>をご覧ください。
2. Smart Scriptを作成します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#how-to-create-a-onelink-smart-script">OneLink Smart Scriptの作成方法</Anchor>をご覧ください。

   <div id="note-6" />

   > 📘 **注意**
   >
   > 以下では、Smart Scriptを利用するTikTok Adsキャンペーンの設定に特有の手順を説明します。 Smart Scriptを利用するキャンペーンの設定方法全般については、<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#how-to-create-a-onelink-smart-script">「OneLink Smart Script V2の設定」</Anchor>の記事の<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#how-to-create-a-onelink-smart-script">「OneLink Smart Scriptの作成方法」</Anchor>をご覧ください。

3. 必要なURLパラメータがすべて受信URLに追加されていることを確認します。受信URLに追加されるパラメータを確認するには、TikTok Ads Managerを開き、リンク先URLの作成時に設定したURLパラメータを確認します。詳しくは、[「リンク先URLの設定](#2-set-destination-url)[」](#set-destination-url)をご覧ください。
4. TikTok Adsキャンペーンに必要な受信URLのパラメータを、ユーザーがCTAボタンをクリックした際にAppsFlyerに送信される送信URLのパラメータにマッピングします。
   * **PID：** Smart Scriptが受信URLから`pid=tiktokweb_int`の値を取得し、送信URLの対応するパラメータにマッピングすることを確認します。
   * **TTCLID：**`ttclid`パラメータは、アプリ内イベントのポストバックをTikTokに正常に送信するために不可欠です。 `ttclid`パラメータは、<strong>［Smart Script］</strong>ページの<strong>［URLパラメータのマッピング］</strong>で手動でマッピングする必要があります。

     1. <strong>［マッピング対象］</strong>で<strong>［カスタムパラメータ］</strong>を選択します。
     2. <strong>［送信URLのパラメータ］</strong>と<strong>［受信URLのパラメータ］</strong>に**ttclid**を入力します。

     <div id="note-4" />

     > 📘 **注意**
     >
     > AppsFlyerのローデータレポートに表示するには、受信URLの`ttclid`パラメータを、送信URLの`ttclid`に加え、`af_sub[1-5]`のいずれかにもマッピングする必要があります。


</Accordion>

<div id="set-up-a-smart-script-crossplatform-landing-page" />

<Accordion title="Smart Scriptを使ったクロスプラットフォーム向けランディングページの設定">

クロスプラットフォーム向けランディングページでSmart Scriptを利用するTikTok Adsキャンペーンを、以下の手順で設定します。

1. キャンペーンで使用するOneLinkアトリビューションリンクのテンプレートを設定します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレートの作成方法</Anchor>をご覧ください。
   * OneLinkテンプレートでクロスプラットフォームアトリビューションを有効にします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-cross-platform-links-for-multi-device-campaigns#クロスプラットフォームアトリビューション用のonelinkテンプレートの作成">こちら</Anchor>をご覧ください。
2. 必要なURLパラメータがすべて受信URLに追加されていることを確認します。受信URLに追加されるパラメータを確認するには、TikTok Ads Managerを開き、リンク先URLの作成時に設定したURLパラメータを確認します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-create-web-based-campaigns#h_01HZKNS17KT8TRD2TGDBRGKBZ3">「リンク先URLの設定」</Anchor>をご覧ください。
3. 受信URLの各パラメータを、送信URLのどのパラメータにマッピングするかを決めます。たとえば、受信URLの`af_site_id`パラメータを、送信URLの`af_site_id`パラメータにマッピングします。
4. 空欄にできない送信URLの必須パラメータについて、デフォルト値を決めます。
5. 開発者に以下の情報を共有します。
   * 受信URLと送信URLのパラメータのマッピング。開発者は、このマッピングに基づいて送信先の直接URLを生成するスクリプトを作成します。
   * パラメータのデフォルト値。スクリプトは、対応する受信URLのパラメータに値がない場合、送信URLのパラメータにデフォルト値を設定します。
   * OneLinkアトリビューションリンクを使用する場合は、ドメインとテンプレートIDを開発者に共有します。開発者はこれらを使って送信先のOneLink URLを生成します。例：`yourbrand.onelink.me/A1b2`。ブランドドメインを使用する場合の例：`click.yourbrand.com/A1b2`。
   * 以下のDev Hubのリンクを開発者に共有します。
     * モバイル以外のプラットフォーム向けに送信先の直接URLを作成するための[手順とコード例](https://dev.appsflyer.com/hc/docs/create-direct-click-url)。
     * クロスプラットフォーム向けランディングページを作成するための[デモと手順](https://appsflyersdk.github.io/appsflyer-sample-app-smartscript-demo-page/)。

* 受信URLの`ttclid`パラメータを送信URLにも含めるよう、開発者に伝えます。

  <div id="note-5" />

  > 📘 **注意**
  >
  > AppsFlyerのローデータレポートに表示するには、受信URLの`ttclid`パラメータを、送信URLの`ttclid`に加え、`af_sub[1-5]`のいずれかにもマッピングする必要があります。


</Accordion>

<div id="create-a-landing-page-with-onelink-smart-banners" />

## OneLink Smart Bannersを使ったランディングページの作成

**ユーザージャーニー：** ユーザーがTikTok広告をクリックし、モバイルWebサイトに移動します。移動先のページには、App Storeからアプリをダウンロードするよう促すCTA付きのSmart Bannerが表示されます。

<div id="endtoend-data-flow::e62b5c1b" />

<Accordion title="データフローの全体像">

1. TikTok広告のURLに、`pid=tiktokweb_int`パラメータが含まれています。ユーザーが広告をクリックすると、クリック先URLに`ttclid`パラメータが自動的に追加されます。
2. ユーザーは、リンク先URLであるSmart Bannerを設置したランディングページにリダイレクトされます。
3. ランディングページが読み込まれると、Smart Bannerは受信URLのパラメータを含む<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">インプレッション</Anchor>イベントをAppsFlyerに送信します。このインプレッションにより、ランディングページを起点としたビュースルーアトリビューションが可能になります。インプレッションとビュースルーアトリビューションについては、<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">こちら</Anchor>をご覧ください。
4. Smart Bannerは、バナー上のCTAボタン用の送信URLを生成します。送信URLは、`ttclid`を含む受信URLのパラメータに基づいて生成されます。 Smart Bannerで生成できるのは、OneLinkに基づくリンクのみです。
5. ユーザーがSmart BannerのCTAボタンをクリックすると、クリックが送信され、AppsFlyerに記録されます。
6. ユーザーはストアにリダイレクトされ、アプリをダウンロードします。
7. ユーザーがアプリを開くと、インストールイベントがAppsFlyerに記録されます。
8. AppsFlyerは確率論的モデリングに基づいてインストールのアトリビューションを行います。インストールリファラを利用できる場合は、確定的な手法を使用します。
9. `ttclid`などのイベントパラメータを含むポストバックが生成され、Events API経由でTikTokに送信されます。 TikTokは`ttclid`パラメータを使って該当のクリックを特定し、その他のパラメータをキャンペーンの最適化に活用します。

</Accordion>

<div id="set-up-a-smart-banners-landing-page" />

<Accordion title="Smart Bannersを使ったランディングページの設定">

Smart Bannersを利用するTikTok Adsキャンペーンを、以下の手順で設定します。

1. キャンペーンで使用するOneLinkアトリビューションリンクのテンプレートを設定します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレートの作成方法</Anchor>をご覧ください。
2. Smart Bannerを作成します。

   > 📘 **注意**
   >
   > 以下では、Smart Bannersを利用するTikTok Adsキャンペーンの設定に特有の手順を説明します。 Smart Bannersを利用するキャンペーンの設定方法全般については、<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">「Smart Banners ｜ マーケター向けモバイルWeb-to-Appガイド」</Anchor>の記事の<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers#設定">設定に関するセクション</Anchor>をご覧ください。

3. TikTok Adsキャンペーン用のSmart Bannerパラメータを設定します。
   * 必要なURLパラメータがすべて受信URLに追加されていることを確認します。特に、Smart Bannerが取得できるよう、受信URLに`pid=tiktokweb_int`と`ttclid`が含まれていることを確認してください。この2つのパラメータは、アトリビューションとTikTok Adsへのポストバック送信に必要です。受信URLに追加されるパラメータを確認するには、TikTok Ads Managerを開き、リンク先URLの作成時に設定したURLパラメータを確認します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-create-web-based-campaigns#h_01HZKNS17KT8TRD2TGDBRGKBZ3">「リンク先URLの設定」</Anchor>をご覧ください。

</Accordion>

<div id="view-web-to-app-attribution-data" />

## Web-to-Appアトリビューションデータの確認

Web経由のコンバージョンイベントは、元のPIDである`tiktokweb_int`としてTikTokに送信されますが、AppsFlyerのダッシュボードとローデータレポートでは`tiktokglobal_int`としてレポートされます。これは、主なコンバージョンイベントと、コンバージョンをアシストしたイベントの両方に適用されます。

このようにレポートが統合されるため、Webとモバイルのコストも含め、Webキャンペーンとアプリキャンペーンの成果を一か所で分析できます。

<div id="view-in-the-dashboard" />

### ダッシュボードでの確認

TikTokのWeb-to-Appアトリビューションはすべて、オーバービューダッシュボードとアクティビティダッシュボードで`tiktokglobal_int`として表示されます。これにより、プラットフォームをまたぐキャンペーンの成果をまとめて確認できます。通常のフィルターや内訳を使用して、TikTok Adsデータ内のアプリとWebのトラフィックを比較します。

<div id="view-in-raw-data-and-api-reports" />

### ローデータおよびAPIレポートでの確認

ローデータのエクスポートとAPIレスポンスでは、TikTokのWebでのアクティビティの`media_source`フィールドに、PIDとして`tiktokglobal_int`が含まれます。 Webキャンペーンの設定内容を確認するには、`original_url`フィールドを参照してください。このフィールドには、Webキャンペーンの作成時に使用したPIDである`tiktokweb_int`が表示されます。

<div id="measure-cost-clicks-and-impressions" />

## コスト・クリック・インプレッションの計測

ダッシュボードとコストETLレポートで、Web-to-AppアトリビューションデータとあわせてTikTokのコスト・クリック・インプレッションを計測できます（ROI360をご利用の場合のみ）。

1. モバイルアプリでTikTokのコスト連携を設定します。  
   <strong>［コスト］</strong>タブまたは<strong>［コスト設定］</strong>ページに移動し、`tiktokglobal_int`経由で接続します。詳しい手順は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data">ROI360コストAPIによるコストデータ計測の設定</Anchor>をご覧ください。
2. ランディングページのURLにキャンペーンIDを追加します。  
   ランディングページのURLには、`af_c_id`とキャンペーン階層全体の情報を含めます。これにより、コスト・クリック・インプレッションが、最も詳細な単位でWebアトリビューションデータと対応付けられます。

<div id="note-7" />

> 📘 **注意**
>
> コストデータを利用できるのは、ROI360をご利用のお客様のみです。この設定を完了したすべてのお客様が、クリックとインプレッションのデータを利用できます。

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01K8X2TS8CYRY1XVQNEABWHVF4=%E6%A6%82%E8%A6%81 h_01K8X2TS8C356J1VSAG70EB8HF=%E9%87%8D%E8%A6%81 prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K8X2TS8CEFSS92A9MRE7MQD1=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 how-to-create-a-tiktok-web-ads-campaign=tiktok-web-ads%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95 h_01K8X2TS8CXP0R5WQN14W8S8G3=tiktok-web-ads%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95 set-up-tiktok-web-ads-integration-in-appsflyer=appsflyer%E3%81%A7%E3%81%AEtiktok-web-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X2TS8CQDNNX59WDW38V24X=appsflyer%E3%81%A7%E3%81%AEtiktok-web-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X2TS8CYNWESDXCCFCE4TTA=1-activate-the-tiktok-web-ads-integration h_01K8X2TS8C4HNWR2Z3MTMKQ92Q=%E6%B3%A8%E6%84%8F h_01K8X2TS8C3RDCEX0R8HJGCARH=2-enable-viewthrough-attribution h_01K8X2TS8CP915Y7C5WSEYAJQV=3-set-inapp-event-postbacks h_01K8X2TS8CYD41E31EJ0ES76HP=%E6%B3%A8%E6%84%8F-1 set-up-appsflyer-integration-in-tiktok-ads=tiktok-ads%E3%81%A7%E3%81%AEappsflyer%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X2TS8CNQEQCB9SBVESBJ9H=tiktok-ads%E3%81%A7%E3%81%AEappsflyer%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X2TS8CZCGK55A71SVDRFXJ=1-set-the-campaign-type-objective-and-goals h_01K8X2TS8C8AFR6M3ME0SPP4QN=%E8%AD%A6%E5%91%8A h_01K8X2TS8CC4ZTST3Y5Q2RRVTC=2-set-destination-url landing-page-or-attribution-link=%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%BE%E3%81%9F%E3%81%AF%E8%A8%88%E6%B8%AC%E3%83%AA%E3%83%B3%E3%82%AF h_01K8X5E9VSFTD53NCA03KYT80P=%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%BE%E3%81%9F%E3%81%AF%E8%A8%88%E6%B8%AC%E3%83%AA%E3%83%B3%E3%82%AF pc-or-console-store=pc%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%AE%E3%82%B9%E3%83%88%E3%82%A2 h_01K8X5XC69TDW2DNFWFYRN9TMF=pc%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%AE%E3%82%B9%E3%83%88%E3%82%A2 h_01K8X2TS8DQ70RSFHBGM7ZHRYE=%E6%B3%A8%E6%84%8F-2 create-a-landing-page-with-onelink-smart-script=onelink-smart-script%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BD%9C%E6%88%90 h_01K8X2TS8DZ62VHY2W7SCBSWEN=onelink-smart-script%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BD%9C%E6%88%90 h_01K8X2TS8D7X7YT9FBDPZPVAH3=endtoend-data-flow h_01K8X2TS8DJ54M3H11PTXVE2JF=set-up-a-smart-script-landing-page h_01K8X2TS8DFS70S7YNA89R6N95=%E6%B3%A8%E6%84%8F-3 h_01K8X2TS8DZT5GG7BW41A3FA4B=%E6%B3%A8%E6%84%8F-5 h_01K8X2TS8DMTGJNQX3B3VXAM0W=set-up-a-smart-script-crossplatform-landing-page h_01K8X2TS8DZEY18AMT5J14VW42=%E6%B3%A8%E6%84%8F-5 create-a-landing-page-with-onelink-smart-banners=onelink-smart-banners%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BD%9C%E6%88%90 h_01K8X2TS8DAAN8JGJNJGJKD6PP=onelink-smart-banners%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%9F%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BD%9C%E6%88%90 h_01K8X2TS8DC94419514NK8Y98S=endtoend-data-flow::e62b5c1b h_01K8X2TS8E5EHDFX6RW34TQN4A=set-up-a-smart-banners-landing-page h_01K8X2TS8EC16VZXC9JZJ9Y3VG=%E6%B3%A8%E6%84%8F-6 TikTok-view=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D view-webtoapp-attribution-data-from-november-2-2025=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFNEYBZNR18133NMRP9=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D view-in-the-dashboard=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFNMHCVZ0C34E3D7AST=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D view-in-raw-data-and-api-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8A%E3%82%88%E3%81%B3api%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFN8W2572N92466YFZQ=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8A%E3%82%88%E3%81%B3api%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D h_01_measure-cost-clicks-impressions-tiktok-w2a=%E3%82%B3%E3%82%B9%E3%83%88%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%88%E6%B8%AC measure-cost-clicks-impressions-tiktok-w2a=%E3%82%B3%E3%82%B9%E3%83%88%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%88%E6%B8%AC h_01_tiktok_w2a_cost_note=%E6%B3%A8%E6%84%8F-7" />
