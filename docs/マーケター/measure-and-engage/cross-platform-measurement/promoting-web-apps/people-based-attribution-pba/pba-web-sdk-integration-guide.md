---
title: PBA Web SDKの実装ガイド
metadata:
  keywords:
    - Developers
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-05-17T09:05:30Z'
  edited_at: '2026-11-18T18:25:49Z'
  id: 360001610038
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360001610038
---
> **At a glance:** Web SDKを使用してWebサイトにAppsFlyerを実装し、訪問、イベント、コンバージョン、収益を記録・計測します。

<Image align="center" alt="5107_Infographic_Web_S2S_759x270_option1.jpg" src="https://files.readme.io/11ea958806271989fc6d01a1588762c0ae7313636968d5b878131a4b07d8eaf5-360007722397.jpg" />

<div id="web-sdk-user-and-integration-guide" />

## Web SDKの利用・実装ガイド

* Web SDKのJavaScriptタグには、以下の特徴があります。
  * 複数のプラットフォームを横断するユーザージャーニーを分析する、People-Based Attribution（PBA）ソリューションの一部です。
  * Webサイトへの訪問とユーザーの操作を、AppsFlyerプラットフォームに送信します。
  * Webサイト用のプラグインモジュールで、プログラミングは不要です。 Webサイト訪問者のOSやブラウザに依存しません。
  * サイズ：40～60Kb。
* AppsFlyerのモバイルSDKと併せてWeb SDKを実装すると、モバイルアプリとWebを横断するユーザーの行動を記録し、関連付けることができます。
* Webサイト外で発生するイベントは、<Anchor target="_blank" href="/marketers/ja/docs/web-server-to-server-events-api-for-pba-web-s2s">Webサーバー間イベントAPI</Anchor>（Web S2S）で記録できます。

<div id="selecting-a-code-snippet" />

## コードスニペットの選択

実装方法とセキュリティ要件に合ったスニペットを選択してください。以下の2種類があります。

* [標準Web SDK](#標準web-sdk)：標準的な実装方法です。
* [Advanced SDK Verification](#advanced-sdk-verification)：Web SDKのサプライチェーン保護を追加する、セキュリティを強化した実装方法です。 CDNの侵害、DNSハイジャック、中間者攻撃に対する保護をさらに強化したい場合に使用してください。

> 🚧 **Important**
>
> **重要**
>
> 標準Web SDKからAdvanced SDK Verificationに切り替える場合は、既存のスニペットを新しいものに置き換えてください。既存のスニペットに新しいスニペットを追加しないでください。

<div id="standard-web-sdk" />

### 標準Web SDK

標準のWeb SDKを実装するには、このスニペットを使用してください。 SDKを読み込むすべてのページで、`<head>`タグの先頭付近に貼り付けてください。

<div id="standard-without-smart-banners" />

<Accordion title="Smart Bannersを使用しない場合">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Inject SDK
  var o = document.createElement("script"),
      p = document.getElementsByTagName("script")[0];
  o.async = 1;
  o.src = "https://websdk.appsflyersdk.com?" + "st=pba&af_id=WEB_DEV_KEY";
  p.parentNode.insertBefore(o, p);
</script>
```

</Accordion>

<div id="standard-with-smart-banners" />

<Accordion title="Smart Bannersを使用する場合">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Inject SDK
  var o = document.createElement("script"),
      p = document.getElementsByTagName("script")[0];
  o.async = 1;
  o.src = "https://websdk.appsflyersdk.com?" + "st=pba,banners&af_id=WEB_DEV_KEY";
  p.parentNode.insertBefore(o, p);
  AF('banners', 'showBanner');
</script>
```

</Accordion>

### Advanced SDK Verification

Advanced SDK Verificationは、Web SDKのサプライチェーン保護を追加します。ユーザーのブラウザで実行されるコードが、AppsFlyerが公開したものと完全に一致することを保証します。 SDK自体のソースコードは標準の実装と同じで、配信と検証の仕組みだけが異なります。

Advanced SDK Verificationには、以下の特徴があります。

* CDNの侵害、DNSハイジャック、中間者攻撃に対する保護を強化します。
* SDKの読み込み時間が約250ミリ秒長くなります。

Advanced SDK Verificationの使用は任意です。標準の実装も引き続き全面的にサポートされており、サードパーティの分析ピクセルでは業界標準の方法です。 Advanced SDK Verificationは、この標準的な保護に加えて、さらに保護を強化します。

Webサイトでnonceを使用したコンテンツセキュリティポリシー（CSP）を適用している場合は、「プライバシーの管理」セクションの[コンテンツセキュリティポリシー（CSP）](#コンテンツセキュリティポリシーcsp)を参照し、nonce対応版のスニペットを使用してください。

<div id="advanced-verification-without-smart-banners" />

<Accordion title="Smart Bannersを使用しない場合">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["pba"]
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="advanced-verification-with-smart-banners" />

<Accordion title="Smart Bannersを使用する場合">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["banners", "pba"]
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="integrating-the-web-sdk-into-the-website" />

## WebサイトへのWeb SDKの実装

<div id="installation-and-integration" />

<Accordion title="導入と実装">

<div id="considerations-and-actions-required" />

#### 考慮事項と必要な対応

| 実装チェックリスト |
| --- |
| 訪問とイベントを確実に記録するため、Web SDKをWebサイトのすべてのページに実装してください。 |
| ページの読み込み時にできるだけ早く実行されるよう、[上記で選択した](#コードスニペットの選択)スニペットを配置してください。そのためには、headタグの先頭付近にコードを配置します。 |
| Google Tag Manager（GTM）を使用してSDKを実装する場合：<ul><li>ページの読み込みごとに、SDKが1回だけ読み込まれるようにしてください。</li><li><Anchor target="_blank" href="https://support.google.com/tagmanager/answer/2772421?hl=en">GTMの優先度設定</Anchor>を使用して、ページの読み込み開始時にSDKが読み込まれるように設定してください。</li></ul> |
| Web SDKは、Smart Bannersを**使用する場合**と**使用しない場合**のどちらでも実装できます。以下の該当する手順に従ってください。 |
| 実装に必須の要件<ul><li>訪問の記録</li><li>イベントの記録</li><li>[<mark>カスタマーユーザーID</mark>](/docs/pba-web-sdk-integration-guide#identifying-users-using-customer-user-id-cuid)<mark>（CUID）の設定</mark>：CUIDがない場合は、代替方法について担当CSMにご相談ください。</li></ul><Anchor target="_blank" href="/marketers/ja/docs/test-pba-web-sdk-integration">テストツール</Anchor>を使用した実装の検証 |

**事前準備**：

* マーケターに、<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings">ブランドバンドル</Anchor>を作成済みか確認してください。
* 詳細は、<Anchor target="_blank" href="/marketers/ja/docs/onboarding-guide-to-people-based-attribution">PBAの導入ガイド</Anchor>を参照してください。
* Smart Banners専用のWeb SDKをすでに実装している場合は、既存のSDKを削除し、Smart BannersとPBAの両方に対応するWeb SDKに置き換えてください。PBA専用のWeb SDKを単に追加しないでください。

**以下を実施してください。**

* Web SDKのWeb Devキーを取得します。 **注意：** モバイルアプリで使用するキーとは異なります。
  * **Web Devキーを取得するには：**
    1. AppsFlyerの上部メニューで、**マイアプリ**タブを選択します。
    2. <strong>［ブランドバンドルを表示］</strong>をクリックします。
    3. 対象の**Web Devキーをコピーします。 （WEB\_DEV\_KEY）**
* Smart Bannersを使用する場合は、Smart Bannerキーを取得します。
  * **Smart Bannerキーを取得するには：**
    1. AppsFlyerのサイドメニューで、**Engage** > **Web to App** > **Smart Banners**を選択します。
    2. 対象の**Smart Bannerキー**をコピーします。
* Webサイトのheadタグ内にスクリプトを追加する権限を用意します。
* Google Tag Managerを使用する場合は、Webサイトに実装しておく必要があります。

**以下のいずれかの方法で、Web SDKを実装してください。**

<Tabs>
<Tab title="直接実装">

<div id="javascript-code-snippet" />

#### JavaScriptコードスニペット

以下のいずれかの方法で、Web SDKを実装します。

<div id="to-install-the-web-sdk-without-smart-banners" />

#### **Smart Bannersを使用せずにWeb SDKを実装するには：**

1. Webサイトのすべてのページで、以下の手順を繰り返してください。
2. 以下のコードスニペットの`WEB_DEV_KEY`を、前提条件で取得したキーに置き換えます。
3. [上記で選択した](#コードスニペットの選択)コードスニペットを、Webサイトのheadタグ内に貼り付けます。 headタグの先頭付近に貼り付けてください。

<div id="to-implement-the-web-sdk-with-smart-banners" />

#### **Smart Bannersを使用してWeb SDKを実装するには：**

1. Webサイトのすべてのページで、以下の手順を繰り返してください。
2. [上記で選択した](#コードスニペットの選択)コードスニペットの`WEB_DEV_KEY`と`YOUR_BANNER_KEY`を、前提条件で取得したキーに置き換えます。
3. このコードスニペットを、Webサイトのheadタグ内に貼り付けます。 headタグの先頭付近に貼り付けてください。

</Tab>

<Tab title="Google Tag Manager">

**Google Tag Manager（GTM）でWeb SDKを実装するには：**

1. <Anchor target="_blank" href="https://developers.google.com/tag-manager/quickstart">Google Tag Managerを開きます。</Anchor>
2. AppsFlyer Web SDK用の新しいタグを作成します。

   <Image align="center" alt="Google Tag ManagerでのAppsFlyer Web SDK用タグの作成" src="https://files.readme.io/bd695bcbaf3983aac809cb7e1d63af0b89a08cea1751bbd8c2fc39863182fe7a-360002745245.png" />
3. タグの種類に**カスタムHTML**を選択します。
4. 内容がわかるタグ名を付けます。
5. 以下のいずれかを行います。
   * Smart Bannersを**使用せずに**Web SDKを実装する場合：
     1. [上記で選択した](#コードスニペットの選択)コードスニペットを、**タグの設定**ウィンドウに貼り付けます。
     2. コードスニペットの`WEB_DEV_KEY`を、前提条件で取得したキーに置き換えます。
   * Smart Bannersを**使用して**Web SDKを実装する場合：
     1. [上記で選択した](#コードスニペットの選択)コードスニペットを、**タグの設定**ウィンドウに貼り付けます。
     2. コードスニペットの`WEB_DEV_KEY`と`YOUR_BANNER_KEY`を、前提条件で取得したキーに置き換えます。
6. **保存**をクリックします。
7. 以下のいずれかを行います。
   * **すべてのページにトリガーを追加する場合：**
     1. <strong>［トリガーを追加］</strong>をクリックします。

        <Image align="center" alt="gtm-af-tag-sdk-trigger.png" src="https://files.readme.io/9cae70cdc376e57d3458fab80f8b9e57aa6981a3f3029c17d32e96b5f569fc28-360007722757.png" />
     2. **All Pages**を選択します。
     3. **保存**をクリックします。
     4. タグ名を入力し、**保存**をクリックします。  
        これで手順は完了です。
   * **特定のページにトリガーを追加する場合：**
     1. <strong>［タグを保存］</strong>をクリックします。
     2. GTMのメイン画面で、**トリガーを選択します。新規**をクリックします。
     3. 鉛筆アイコンをクリックします。
     4. トリガーの種類に**ページビュー**を選択します。  
        <Image align="center" alt="PBAselectTrigger_us-en.jpg" src="https://files.readme.io/e62926fed956da9f3fcbf04f818858c69f07cbac892fafd839451c73d72a6741-360007811677.jpg" />
     5. **一部のページビュー**を選択します。
     6. 必要に応じて、ページとトリガーの条件を設定します。
     7. **保存**をクリックします。
     8. トリガーをAppsFlyer Web SDKのタグに関連付けます。以下の手順で設定します。
        1. GTMのメイン画面で「タグ」を選択します。
        2. 先ほど作成したタグを選択します。
        3. トリガーのパネルで鉛筆アイコンをクリックします。
        4. 先ほど作成したページビュートリガーを選択します。

           <Image align="center" alt="Google Tag Managerで、先ほど作成したページビュートリガーを選択" src="https://files.readme.io/c4e9b2e4b4d3ce6b7377d419070be650e758eddcdf5603fa5f3c65560402f1d7-360002745305.png" />
        5. **保存**をクリックします。

</Tab>

<Tab title="Adobe Launch Tag Manager">

1. [Adobe Experience Cloudでのプロパティの作成](/docs/pba-web-sdk-integration-guide#create-a-property-in-adobe-experience-cloud)
2. [Adobe LaunchプロパティへのWeb SDKの追加](/docs/pba-web-sdk-integration-guide#add-the-web-sdk-to-the-adobe-launch-property)
3. [WebサイトへのAdobe Launchタグの追加](/docs/pba-web-sdk-integration-guide#add-the-adobe-launch-tag-to-the-website)
4. [Adobe Launch環境の公開](/docs/pba-web-sdk-integration-guide#publish-the-adobe-launch-environment)

<div id="create-a-property-in-adobe-experience-cloud" />

<Accordion title="Adobe Experience Cloudでのプロパティの作成">

<Image align="center" alt="adobe_create_property.png" src="https://files.readme.io/1f97d619d5fdfe47b1dd1a2e17c0169e939c32bcda62580ba259d6e86f61d6c2-20260884824209.png" />

1. **Adobe Experience Cloud** > **Launch**を開きます。
2. **Adobe Experience Cloud Launch**で、**Go to Launch**をクリックします。
3. **New Property**をクリックします。
4. プロパティ名を入力します。
5. **Platform**で**Web**を選択します。
6. Webサイトのドメインを入力します。
7. **Save**をクリックします。

</Accordion>

<div id="add-the-web-sdk-to-the-adobe-launch-property" />

<Accordion title="Adobe LaunchプロパティへのWeb SDKの追加">

<Image align="center" alt="web_property_rules.png" src="https://files.readme.io/5f592f3ce1f5b319c8f6f96a6235618d884a4faccb1387b1f22c1fd2ce662d15-360006168098.png" width="491px" />

1. **My web property**ページで、**Rules**タブを選択します。
2. ルール名を入力します。 **Load web SDK**という名前を推奨します。
3. **IF**セクションの**EVENTS**で、**+Add**をクリックします。
   * **Event Type**で、**Core - DOM Ready**を選択します。
   * **Keep Changes**をクリックします。
4. **THEN**セクションの**Actions**で、**+Add**をクリックします。
   * **Action Type** > **Custom Code**を選択します。
   * **JavaScript** > **Open Editor**を選択し、**&lt;script>タグを除いた**Web SDKスニペットを貼り付けます。
   * **Keep Changes**をクリックして、コードエディターを閉じます。
5. **Save**をクリックします。

</Accordion>

<div id="add-the-adobe-launch-tag-to-the-website" />

<Accordion title="WebサイトへのAdobe Launchタグの追加">

<Image align="center" alt="adobe_tag.png" src="https://files.readme.io/4da5418fc3f2591d15fe68ea1d0451f2b393cb177ae4309d5d431259e2d4003f-small-20260884828049.png" />

1. **My web property**ページで、**Environments**タブを選択します。
2. 公開する環境（開発環境または本番環境）の行を探します。
   * **INSTALL**の見出しの下で、該当する行のボックスアイコンをクリックします。通常は本番環境の行です。
   * **Adobe Launch**環境の公開に関するセクションを参照してください。
3. **Web Install Instructions**ダイアログで、以下を行います。
   * スクリプトのコードスニペットをコピーします。
   * ダイアログを閉じます。
4. コードスニペットをWebサイトの&lt;head>タグ内に貼り付けます。

</Accordion>

<div id="publish-the-adobe-launch-environment" />

<Accordion title="Adobe Launch環境の公開">

<Image align="center" alt="adobe_publishing_env.png" src="https://files.readme.io/863b7c81a9f90d774f7f4388a22db3420dca5c5db632efc6c0dc40783702f418-small-20260884829329.png" />

1. **My web property**ページで、**Publishing**タブを開きます。
2. **Development**セクションで、**Add New Library**をクリックします。
   * ライブラリ名を入力し、環境を選択します。
   * **RESOURCE CHANGES**で、**Add a Resource**をクリックします。
   * **Rules** > **Load web SDK** > **Latest** > **Select & Create a New Revision**をクリックします。
   * **Save**をクリックします。
3. **Development**セクションで、以下を行います。
   * 新しく作成したライブラリの横にある操作メニュー（3点アイコン）をクリックし、**Build for Development**を選択します。
   * もう一度操作メニューをクリックし、**Submit for Approval**を選択します。
4. **Submitted**セクションで、以下を行います。
   * 操作メニューをクリックし、**Build for Staging**を選択します。
   * もう一度操作メニューをクリックし、**Approve for Publishing**を選択します。
5. **Approved**セクションで、以下を行います。
   * 操作メニューをクリックし、**Build & Publish to Production**を選択します。
   * これで手順は完了です。

</Accordion>

モバイルデバイスでWebサイトが読み込まれると、有効なクリエイティブがバナーに表示されます。特定のページやユーザーの操作に応じてバナーを表示するには、<Anchor target="_blank" href="https://docs.adobe.com/content/help/en/launch/using/reference/manage-resources/rules.html">Adobe Launchのルール</Anchor>を参照してください。

</Tab>
</Tabs>

</Accordion>

<div id="ensure-that-the-sdk-is-working" />

<Accordion title="SDKの動作確認">

実装後は、訪問者のブラウザからAppsFlyer Web SDKが呼び出され、メッセージが送信されていることを確認してください。ブラウザに表示される、メッセージのネットワーク通信を調べて確認します。

**SDKが読み込まれ、動作していることを確認するには：**

1. Webサイトを開きます。
2. ブラウザの開発者ツールを開きます。

   <Image align="center" alt="WebSDK_us-en.jpg" src="https://files.readme.io/5550f0ee8c1a5852a983e6482cb0489696b669ffe5fade49d2308ee32f57201b-360009548497.jpg" />
3. （A）**Network**タブを開きます。
4. ページを再読み込みします。
5. （B）**wa.appsflyer**で絞り込みます。
6. （C）**events**メッセージを選択します。
7. Headersタブの（D）で、以下を確認します。
   * **Request URL**がwa.appsflyer.com/eventsになっていること。
   * site\_idクエリパラメータが`WEB_DEV_KEY`になっていること。
   * （E）**ステータスコードが200**になっていること。
8. site\_idの値が、ブランドバンドル設定の`WEB_DEV_KEY`の値と一致していることを確認します。
   1. AppsFlyerのサイドメニューで、**設定** > **ブランドバンドル**を選択します。
   2. **Web Devキー**をクリックして、キーをコピーします。
   3. ブラウザの新しいタブやメモ帳など、任意の場所に貼り付けて、キーを表示します。
   4. site\_idと`WEB_DEV_KEY`が一致していることを確認します。
9. SDKが1回だけ読み込まれることを確認してください。 SDKが複数回読み込まれると、動作しなくなる場合があります。

</Accordion>

<div id="sending-events-optinoptout" />

<Accordion title="イベント送信のオプトイン / オプトアウト">

<Image align="center" alt="5578-VistiorPrivacyOptIn_us-en.png" src="https://files.readme.io/cd6cbcaeb7f831f4efe74a9a6c6b20d5095602e7edf4dd38becd90864e73c2fb-360010263157.png" />

Web SDKは、訪問者のイベントデータをAppsFlyerに送信します。本セクションの方法で、イベント送信の制御、停止、開始ができます。

以下の点を考慮してください。

* **SDKの初期状態設定**：Webページの初回読み込み時にイベントを送信するか、明示的な開始コマンドを受け取るまで待機するかを決定します。この設定は、Webスニペットに含まれます。
* **コマンドによる明示的な制御：** イベント送信の停止や開始に使用します。たとえば、データ収集への同意を取得するオプトイン / オプトアウトバナー（Cookie同意バナー）を使用する場合は、バナーの操作にコマンドを組み込んで、イベント送信を開始・停止できます。この明示的な制御はSDKの初期状態設定より優先され、以下の特徴を持つ永続的なファーストパーティCookieを使用します。
  * Webサイトのドメインに設定されます。
  * Web SDKまたはブラウザが定める期間が経過すると、有効期限が切れます。 Cookieの有効期限が切れると、Web SDKは初期状態設定に戻ります。
  * Web SDKのCookieは、ブラウザ固有のCookie設定を妨げることはなく、常にその設定に従います。

<div id="sdk-initial-state-setting" />

#### SDKの初期状態設定

| 設定 | 必要なスニペット |
| --- | --- |
| ［デフォルト］イベントを送信 | Web SDKスニペットを以下のように変更します。 必要に応じて、measurementStatusパラメータを追加します。<br /><br />measurementStatus=trueを設定します。<br /><br />`{pba: {webAppId: "********-****-****-*****************", measurementStatus:true}` |
| イベントを送信しない | Web SDKスニペットを以下のように変更します。必要に応じて、measurementStatusパラメータを追加します。<br /><br />measurementStatus=falseを設定します。  <br />  <br />`{pba: {webAppId: "********-****-****-*****************", measurementStatus:false}` |

<div id="explicit-control" />

#### コマンドによる明示的な制御

| 操作 | コマンド |
| --- | --- |
| イベント送信の開始（オプトイン） | `window.AF_SDK.PLUGINS.PBA.enableMeasurement()` |
| イベント送信の停止（オプトアウト） | `window.AF_SDK.PLUGINS.PBA.disableMeasurement()` |

</Accordion>

<div id="implement-a-content-security-policy-csp-policy" />

<Accordion title="コンテンツセキュリティポリシー（CSP）の適用">

Webサイトで厳格なセキュリティやデータプライバシーの対策が必要な場合は、以下の仕組みを使って、Web SDKによる環境やデータへのアクセス方法を設定してください。

<div id="content-security-policy-csp" />

#### コンテンツセキュリティポリシー（CSP）

WebサイトのJavaScriptをCSPで保護する必要がある場合、Web SDKはCSPの設定に応じた2つの方法に対応しています。

* **selfを使用するCSP**：`https://websdk.appsflyersdk.com`を`script-src`の許可リストに追加してください。標準Web SDKとAdvanced SDK Verificationの両方で利用できます。
* **nonceを使用するCSP**：ポリシーで`script-src 'nonce-...'`を使用する場合は、[Advanced SDK Verificationのnonce対応版](#csp-nonceを使用するadvanced-sdk-verificationのスニペット)を利用できます。この方法では、検証処理に必要な3つのscriptタグすべてにnonceが渡されます。 `{{CSP_NONCE}}`を、サーバーがリクエストごとに生成するnonceの値に置き換えてください。

以下の表は、nonce対応版と各CSPポリシーの互換性を示しています。

| ポリシー | 動作可否 | 補足 |
| --- | --- | --- |
| `script-src 'self'` | 不可 | 外部CDNのオリジンが許可されず、インラインスクリプトもブロックされます。 |
| `script-src 'self' https://websdk.appsflyersdk.com` | 一部のみ | ローダーとSDKは許可されますが、インラインの設定スクリプトは引き続きブロックされます。 |
| `script-src 'nonce-...' https://websdk.appsflyersdk.com` | 可 | nonceがインラインスクリプトとローダーを許可し、SDKのタグにはローダーからnonceが渡されます。 |
| `script-src 'nonce-...' 'strict-dynamic'` | 可（推奨） | nonceがインラインスクリプトとローダーを許可し、`strict-dynamic`によって、動的に挿入されたSDKのタグにも信頼が引き継がれます。許可リストにCDNのオリジンを追加する必要はありません。 |

CSPポリシーの互換性

<div id="advanced-sdk-verification-with-csp-nonce-snippets" />

#### CSP nonceを使用するAdvanced SDK Verificationのスニペット

<div id="nonce-without-smart-banners" />

<Accordion title="Smart Bannersを使用しない場合">

```html
<script nonce="{{CSP_NONCE}}">
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config — nonce forwarded to the injected SDK <script> tag
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["pba"],
    nonce: "{{CSP_NONCE}}"
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.nonce = "{{CSP_NONCE}}";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="nonce-with-smart-banners" />

<Accordion title="Smart Bannersを使用する場合">

```html
<script nonce="{{CSP_NONCE}}">
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config — nonce forwarded to the injected SDK <script> tag
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["banners", "pba"],
    nonce: "{{CSP_NONCE}}"
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.nonce = "{{CSP_NONCE}}";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

</Accordion>

<div id="discard-query-params" />

<Accordion title="クエリパラメータの破棄">

クエリパラメータにAppsFlyerで記録したくないデータが含まれる場合は、一部またはすべてのクエリパラメータを破棄するよう指定できます。破棄したパラメータは、ローデータやレポートには含まれません。

以下の方法は、URL、リファラ、header\_refererに対して適用できます。

<div id="query-discard-options" />

#### クエリパラメータの破棄方法

| 方法 | 説明 |
| --- | --- |
| すべてのクエリパラメータを破棄 | URLに`af_url=true`を追加します。 |
| 指定したクエリパラメータを破棄 | 破棄するパラメータを指定するには、クエリパラメータのマスクを設定します。  `af_url_mask=param`を使用して、破棄するパラメータのマスクを設定します。paramはパラメータ名です。<br /><br />例：<br /><br />**マスクを設定したURL：**<br /><br />`param1=value1&param2=value2&param3=value3&af_url_mask=param2;param3`<br /><br />**破棄後のURL：**<br /><br />`param1=value1&af_url_mask=param2;param3` |

</Accordion>

<div id="principles-of-event-recording" />

## イベント記録の仕組み

<div id="conversion-and-standard-events" />

<Accordion title="コンバージョンイベントと標準イベント">

* SDKはユーザーイベントを記録し、AppsFlyerプラットフォームに送信します。
* AppsFlyerは、マーケターが設定した<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#web-event-settings">コンバージョンイベント</Anchor>のリストに基づき、イベントを標準イベントとコンバージョンイベントに分類します。
* コンバージョンイベントのデータは、PBAダッシュボードで確認できます。
* コンバージョンイベントと標準イベントのデータは、<Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">ローデータレポート</Anchor>で確認できます。

<div id="conversion-events" />

### コンバージョンイベント

* コンバージョンイベントは、マーケティング施策やビジネスの成果を把握するための情報を提供します。購入、ダウンロード、会員登録、サブスクリプションの登録などが該当します。
* PBAは、Webサイトへの訪問につながったメディアソースに、コンバージョンイベントをアトリビューションします。
* アトリビューション先のメディアソースを特定することで、各メディアソースが誘導したユーザーの質を計測し、比較できます。
* コンバージョンイベントは、収益の記録とROIの算出に使用されます。
* 特定のメディアソースに投じた広告予算と、そのメディアソースから流入したユーザーがもたらした収益を比較する際に活用してください。

<div id="standard-events" />

### 標準イベント

* 標準イベントは、コンバージョンに至るユーザージャーニーやファネルの検証に使用します。
* ユーザーの行動を計測し、エンゲージメントの高いユーザーを誘導するメディアソースを把握できます。
* ユーザーの行動を記録し、リエンゲージメントキャンペーンの対象ユーザーを識別するためにも使用できます。

<div id="recording-events" />

### イベントの記録

ランディングページの読み込み時や、ユーザーがWebサイトの要素を操作したときなど、特定の条件を満たした時点でWeb SDKを呼び出し、イベントを記録します。[イベント記録の例](#recording-events::f1e16eae)を参照してください。

</Accordion>

<div id="identifying-users-using-customer-user-id-cuid" />

<Accordion title="カスタマーユーザーID（CUID）によるユーザー識別">

* AppsFlyerでは、ユーザー側で割り当てた一意のCUIDを使って、Webユーザーを識別します。通常、CUIDはバックエンドサーバーで管理します。
* モバイル環境で使用しているものと同じCUIDの値を使用してください。これにより、複数のプラットフォームを横断したユーザーの行動を総合的に把握できます。モバイルSDKでは、setCustomerUserId関数を使用します（<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">iOS</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">Android、Unity</Anchor>）。
* Web SDKでCUIDを設定するには：
  * CUIDを取得できた時点で、できるだけ早く設定してください。通常は、ユーザーがログインまたは会員登録して、本人を識別できるようになるまで待つ必要があります。
  * 以下の例のように、JavaScriptからsetCustomerUserId()を呼び出してください。   
    注意： CUIDが数値の場合も、文字列として送信してください。そのために、値を引用符で囲んでください。
* Web S2Sを実装する場合、バックエンドでCUIDとWeb訪問者IDを<Anchor target="_blank" href="/marketers/ja/docs/web-server-to-server-events-api-for-pba-web-s2s#setcuid-method">関連付ける</Anchor>際に、PBAへの通知が必要になる場合があります。
* CUIDに、電話番号やメールアドレスなどの<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidとプライバシー">個人を直接識別できる情報</Anchor>を含めないでください。

**例：CUIDの設定**

```javascript
// Associate all current user web events to distinct ID 663274 
AF('pba', 'setCustomerUserId' , '663274')
```

</Accordion>

<div id="web-sdk-event-parameters" />

<Accordion title="Web SDKのイベントパラメータ">

| パラメータ名 | 必須 | 説明 |
| --- | --- | --- |
| eventType | はい | イベントタイプ<br /><br />形式：文字列<br /><br />このパラメータには、常にEVENTを設定してください。<br /><br />例：eventType: "EVENT" |
| eventName | はい | イベント名<br /><br />形式：文字列<br /><br />例：Purchase、Subscription |
| ~~eventCategory~~ | いいえ | このパラメータは非推奨で、システムから削除される予定です。削除日は今後発表されます。代わりにeventValueパラメータを使用してください。 |
| ~~eventLabel~~ | いいえ | このパラメータは非推奨で、システムから削除される予定です。削除日は今後発表されます。代わりにeventValueパラメータを使用してください。 |
| eventRevenue | いいえ | コンバージョンイベントに関連付ける収益<br /><br />形式：浮動小数点数 |
| eventRevenueCurrency | いいえ | 収益の通貨<ul><li><Anchor target="_blank" href="https://en.wikipedia.org/wiki/ISO_4217">ISO 4217</Anchor>に準拠した3文字の通貨コード</li><li>デフォルト：USD</li></ul>形式：文字列 |
| eventValue | いいえ | イベントの内容を表すパラメータのマップです。商品のSKUや明細ごとの価格など、詳細なアプリ内イベントの情報を送信するために使用します。<br /><br />形式：JSON<br /><br />**例：** SKUがABC123、色が青、単価が3.99米ドルの商品情報を送信する場合<br /><br />`{"sku": "ABC123", “color": "blue", "unit_price":3.99,"currency": "USD"}`<br /><br />**上限：** 1,000文字。超過した部分は切り捨てられるため、上限を超えないようにしてください。 |

</Accordion>

<div id="recording-event-scenarios" />

<Accordion title="イベント記録のシナリオ">

イベントの例

```javascript
// purchase event of shoes with associated revenue
AF('pba', 'event', {eventType: 'EVENT', eventName: 'purchase', eventRevenue: 12, eventValue: {"key1": 123, "key2": "name"}});
```

送信するイベントは、Webアプリの用途によって異なります。たとえば、オンラインストアで必要なイベントと、ニュースサイトで必要なイベントは異なります。以下のシナリオを参照して、どのようなイベントを、どのタイミングで送信すべきか確認してください。

<div id="online-store" />

#### オンラインストア

オンラインストアを運営している場合を考えます。記録する標準イベントの例は、以下のとおりです。

* 検索：標準イベント
* カートへの追加：標準イベント
* カートからの削除：標準イベント
* 購入：コンバージョンイベント

ニュースサイト

ニュースサイトを運営している場合を考えます。記録するイベントの例は、以下のとおりです。

* 会員登録：コンバージョンイベント
* 有料サブスクリプションの購入：コンバージョンイベント

</Accordion>

<div id="ensuring-that-events-are-sent" />

<Accordion title="イベント送信の確認">

本セクションは、Web開発者向けです。

<Anchor target="_blank" href="/marketers/ja/docs/test-pba-web-sdk-integration">PBA Web SDKの実装テスト：</Anchor>テストイベントをリアルタイムで確認できます。

**AppsFlyerにイベントが送信されていることを確認する**には：

1. Webサイトを開きます。
2. ブラウザの開発者ツールを開きます。
   * <Anchor target="_blank" href="https://developers.google.com/web/tools/chrome-devtools/open#console">Chromeで開発者ツールを開く方法</Anchor>
   * <Anchor target="_blank" href="https://developer.apple.com/library/archive/documentation/NetworkingInternetWeb/Conceptual/Web_Inspector_Tutorial/EnableWebInspector/EnableWebInspector.html">Safariで開発者ツールを開く方法</Anchor>
3. Networkタブに切り替えます。
4. イベントを発生させます。
5. メッセージで絞り込みます。

   <Image align="center" alt="pba_af_event.png" src="https://files.readme.io/394f43890d1aaf09114054a3bca1a003178526e768a5da0b554dbc8d63ef1eb4-360003502238.png" />
6. 送信先がwa.appsflyer.comで始まるネットワークリクエストを探します（下のスクリーンショットを参照）。
7. 以下を確認してください。
   1. ステータスコードが200であること。
   2. Request Payloadが、イベントのパラメータと一致していること。

</Accordion>

<div id="examples" />

## 例

<div id="recording-events::f1e16eae" />

<Accordion title="イベントの記録">

以下のコードは、説明用のサンプルです。そのまま使用しないでください。

* 前提：イベントを送信する時点で、ページによるWeb SDKの読み込みが完了しているものとします。
* 以下のシナリオでは、次のタイミングでイベントを記録するコードを示します。
  * ランディングページが読み込まれたとき。
  * ユーザーがWebサイトを操作したとき。

<Tabs>
<Tab title="直接実装によるイベントの記録">

**ランディングページの読み込み時のイベント記録**

* メールマガジンの登録ページがあり、登録を記録する場合を考えます。
* 登録完了ページを用意し、登録後のユーザーをそのページにリダイレクトすることもできます。

```html
<html>
    <head>
        <!-- Assume that the server returns a response with details about the newly subscribed user -->
        <!-- Alternatively, you can extract data from localStorage or cookies,
            in case data was set in either of them during the subscription process
        -->
        <script>window.onload = function(){
            AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category': 'holiday_promotion', eventValue: {'label' : 'newspaper'}, eventName: 'subscription',}); } </script> </head> <body> <h1>Thank You for Subscribing to Our Newsletter</h1> </body> </html>
```

* 上記のコードは、基本的なHTMLページの例です。イベントを送信するには、WebページでWeb SDKを読み込む必要があります。
* ユーザーがリダイレクトされ、ページが読み込まれると、ウィンドウの読み込み処理がAF()メソッドを呼び出し、AppsFlyerに登録イベントを送信します。

**Webサイトでのユーザー操作に伴うイベント記録**

* ECサイトで、購入手続きのイベントを記録する場合を考えます。
* ユーザーが購入手続きボタンをクリックすると、Web SDKがAppsFlyerにイベントを送信します。

```html
<html>
<head>
    <!-- Assume that data about products in the shopping cart
    is stored in localStorage -->
    <script>
        window.onload = function () {
            document.getElementById('checkout').addEventListener('click', function () {
                AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'checkout'});
            });
        }
    </script>
</head>
<body>
    <h1>Shopping Cart</h1>
    <h2>Shirt</h2>
    <p>
        <ul>
            <li>Color: Blue</li>
            <li>Quantity: 2</li>
            <li>Price: $20</li>
        </ul>
    </p>
    <h2>Pants</h2>
    <p>
        <ul>
            <li>Color: Black</li>
            <li>Quantity: 3</li>
            <li>Price: $15</li>
        </ul>
    </p>
    <button id='checkout'>Checkout</button>
</body>
</html>
```

上記のコードは、基本的なHTMLページの例です。 イベントを送信するには、WebページでWeb SDKを読み込む必要があります。

* ページが読み込まれると、**Checkout**ボタンにクリックリスナーが登録されます。
* ユーザーが**Checkout**ボタンをクリックすると、コールバック関数が以下を実行します。
  * localStorageからデータを取得します。
  * AF()メソッドを呼び出し、データを渡します。
* AF()メソッドがAppsFlyerにイベントを送信します。

</Tab>

<Tab title="タグマネージャーによるイベントの記録">

**ランディングページの読み込み時のイベント記録**

* メールマガジンの登録ページがあり、登録完了を記録する場合を考えます。
* 登録完了ページを用意し、登録が完了したユーザーをリダイレクトします。

1. 登録完了ページの設定

   ```html Markup
   <html>
   <head>
       <script>
            // Google Tag Manager loads the Web SDK
           <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
           new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
           j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
           'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
           })(window,document,'script','dataLayer','GTM-XXXX');
       </script>
        <script>
           // Assume that the server returns a response with details about the newly subscribed user
           function getResponseFromServer() {
               return JSON.stringify({ action: 'subscribe', category: 'site actions', label: userEmail })
           }
           //Alternatively, you can extract data from localStorage or cookies,
           //in case data was set in either of them during the subscription process
           localStorage.setItem('data', JSON.stringify({ action: 'subscribe', category: 'site actions', label: 'user@email.com' }));
       </script>
   </head>
   <body>
       <h1>Thank You for Subscribing to Our Newsletter</h1>
   </body>
   </html>
   ```

   上記のコードはGTMを読み込み、GTMがWeb SDKを読み込みます。その後、スクリプトでさらに2つの処理が行われます。 1つ目は、サーバーからユーザー情報を含むレスポンスを取得する関数の実行です。 2つ目は、ローカルストレージへのデータ保存です。 GTMは、この関数とlocalStorageの両方にアクセスできます。 GTMから関数を呼び出し、localStorageにアクセスできます。
2. 登録完了ページの読み込み後に、登録のアトリビューションを行う新しいタグを追加

   <Image align="center" alt="Google Tag Managerでの登録アトリビューション用タグの追加" src="https://files.readme.io/c85a3cbc6c9675e4bfa762ff0a9930d58b1e02b13f147342a11b433e1d211b11-360002750309.png" />
3. タグに識別しやすい名前を付け、タグの種類に**カスタムHTML**を選択します。
4. **カスタムHTML**に、以下のコードを入力します。

   ```html
   <script> 
   AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'subscription'}); </script>
   ```

   <Image align="center" alt="gtm_tag_after_subscribe.png" src="https://files.readme.io/6cf080f94a97a7f38c50899a93d154320995e91f60963c075a5dd03b3a080408-360003515298.png" />
5. テキスト欄の下にある**詳細設定**、続いて**タグの順序付け**を展開し、タグの実行後にコンバージョンが発火する設定になっていることを確認します。

   <Image align="center" alt="Google Tag Managerのタグの順序付けの設定" src="https://files.readme.io/67ab225ab5ddfe97da782fe6a0d659b609d930d3cd5e2b4478a19c250968f676-360002902065.png" />
6. コンバージョンタグを発火させるため、トリガーを設定します。この例では、登録完了ページの読み込み時にトリガーが発火します。

   <Image align="center" alt="登録完了ページの読み込み時に発火するトリガーの設定" src="https://files.readme.io/25fd3944971abc811cbe6192cec8c73bb31b3b3c3715a1b8918a71d7f8bf72b1-360002902185.png" />

**Webサイトでのユーザー操作に伴うイベント記録**

* ECサイトで、購入手続きのイベントを記録する場合を考えます。
* ユーザーが購入手続きボタンをクリックすると、Web SDKがAppsFlyerにイベントを送信します。

1. 購入手続きページの設定

   ```html Markup
   <html>
   <head>
       <script>
           // Google Tag Manager loads the Web SDK
           <script>(function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
           new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
           j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
           'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
           })(window,document,'script','dataLayer','GTM-XXXX');
       </script>
   </head>
   <body>
       <h1>Shopping Cart</h1>
       <h2>Shirt</h2>
       <p>
           <ul>
               <li>Color: Blue</li>
               <li>Quantity: 2</li>
               <li>Price: $20</li>
           </ul>
       </p>
       <h2>Pants</h2>
       <p>
           <ul>
               <li>Color: Black</li>
               <li>Quantity: 3</li>
               <li>Price: $15</li>
           </ul>
       </p>
       <button id='checkout'>Checkout</button>
   </body>
   </html>
   ```

   上記のコードは、GTMを使用してWeb SDKを読み込みます。それ以外の部分は、ショッピングカートページを模したHTMLです。 IDがcheckoutになっている**Checkout**ボタンに注目してください。このIDは、GTMでこのボタンのクリックを処理する設定に必要です。
2. GTMで**変数**、**設定**をクリックし、**組み込み変数**の一覧で**Click Element**にチェックを入れます。  

   <Image align="center" alt="gtm-create-variable.png" src="https://files.readme.io/2f38308b4e4b9f279420f0219b220f2796d337a39a79241861c3d31bdb442b24-360002899569.png" />
3. 新しい変数を作成して内容がわかる名前を付け、種類に**すべての要素**を選択します。  

   <Image align="center" alt="gtm-checkout-all-elements.png" src="https://files.readme.io/1c370646a4c21dc0fcb8351c756a9fdc81a1a8039d0557b716bc8a4ae51a3fad-360002899589.png" />
4. トリガーの設定で**一部のクリック**を選択し、**Click Element**が**CSSセレクタに一致する**条件として、#checkoutを指定します。  

   <Image align="center" alt="gtm-checkout-click-elememt.png" src="https://files.readme.io/a101d6c27438d3e05eed9db7ea58b57df8bba9a92d4f9e30caee005366dbcf8c-360002903565.png" />
5. 購入手続き用の新しいタグを作成します。種類に「カスタムHTML」を選択し、トリガーに購入手続き用のトリガーを設定します。

   ```html
   <script>
    AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'checkout'}); </script>
   ```

   <Image align="center" alt="gtm-checkout-tag.png" src="https://files.readme.io/8d3f99dcd3c3ff8df9e6fc13076b798237b86f8cbc5bbd26f349fa9948edb0d6-360003431857.png" />

</Tab>
</Tabs>

* イベントが発火する前に、Web SDKの関数を定義するタグが読み込まれていることを確認してください。
* イベント値には、収益の通貨記号などの特殊文字を含めないでください。
* 値の文字列は、50文字未満にしてください。

</Accordion>

<div id="setting-customer-user-id-after-signup" />

<Accordion title="会員登録後のカスタマーユーザーIDの設定">

以下のコードは、参考用のサンプルです。そのまま使用しないでください。使い方が不明な場合は、Web開発者にご相談ください。 

前提：イベントを送信する前に、ページによるWeb SDKの読み込みが完了しているものとします。SDKを再度読み込まないでください。

ユーザーの操作の流れ：

* ユーザーがWebサイトに会員登録します。
* Webサイトのコードがユーザー情報を収集し、サーバーに送信します。
* サーバーが、そのユーザーの一意のCUIDを生成します。
* 登録完了ページで、サーバーに新しいCUIDを問い合わせます。
* サーバーのレスポンスを使い、Web SDKのsetCustomerUserId()メソッドでAppsFlyerのCUIDを設定します。

<Tabs>
<Tab title="直接実装">

会員登録ページを設定します。

```html Markup
<html>
<head>
    <!-- The Web SDK script loads first -->
    <script>
!function(t,e,n,s,a,c,i,o,p){t.AppsFlyerSdkObject=a,t.AF=t.AF||function(){
(t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},
t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,
o.src="https://websdk.appsflyersdk.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),
p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "WEB_DEV_KEY"}})
    </script>
    <script>
        };
    // This function stores the user email sent to the server after the user reaches the thank you page
    // The response from the server is a unique CUID that should be set using the web SDK setCustomerUserId method
        function storeUserEmail (){
            var userEmail = document.getElementById('email').value;
            localStorage.setItem('user_email', userEmail);
        }
    </script>
</head>
<body>
    <h1>Sign Up</h1>
    <form onsubmit="storeUserEmail()" action="/signup" method="post">
        <div><label>Name</label>
            <input type="text" name="name" id="name"></div>
        <br />
        <div> <label>Email</label>
            <input type="email" name="email" id="email"></div>
        <br />
        <input type="submit" id="submit">
    </form>
</body>
</html>
```

上記のコードは、シンプルな会員登録フォームです。フォームが送信されると、メールアドレスがlocalStorageに保存されます。ユーザーが登録完了ページに到達すると、メールアドレスがサーバーに送信され、そのアドレスに対応する一意のCUIDが生成されます。

会員登録したユーザー向けの登録完了ページを設定します。

```html Markup
<html>
<head>
    <script>
!function(t,e,n,s,a,c,i,o,p){t.AppsFlyerSdkObject=a,t.AF=t.AF||function(){
(t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},
t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,
o.src="https://websdk.appsflyersdk.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),
p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "WEB_DEV_KEY"}})
    </script>
    <script>
        // Using the fetch API to send the user email to the server
        // and get the unique user id in return	
        window.onload = function () {
            var userEmail = localStorage.getItem('user_email');
            fetch('users/' + userEmail).then(function (res) {
                   res.text().then(function (id) {
                    console.log(id);
                    AF('pba', 'setCustomerUserId', id);
                });
            });
        }  </script> 
     </head> 
     <body> 
        <h1>Thank You for Signing Up!</h1> 
     </body> 
</html>
```

このコードはfetch APIを使用しています。ユーザーが入力したメールアドレスをサーバーに送信します。会員登録時にサーバーが一意のCUIDを持つユーザーを作成する前提で、メールアドレスは、そのCUIDを取得するためにサーバーに送信します。サーバーから返された一意のCUIDを、setCustomerUserIdメソッドに渡します。

</Tab>

<Tab title="Google Tag Manager">

1. 会員登録ページを設定します。

   ```html Markup
   <html>
   <head>
       <script>
            // Google Tag Manager loads the Web SDK
           (function (w, d, s, l, i) {
               w[l] = w[l] || []; w[l].push({
                   'gtm.start':
                       new Date().getTime(), event: 'gtm.js'
               }); var f = d.getElementsByTagName(s)[0],
                   j = d.createElement(s), dl = l != 'dataLayer' ? '&l=' + l : ''; j.async = true; j.src =
                       'https://www.googletagmanager.com/gtm.js?id=' + i + dl; f.parentNode.insertBefore(j, f);
           })(window, document, 'script', 'dataLayer', 'GTM-5VJ6C7R');

       // This function stores the user email to be sent to the server after the user reaches the thank you page
       // the response from the server is a unique CUID that should be used in the web SDK setCustomerUserId method
           function storeUserEmail (){
               var userEmail = document.getElementById('email').value;
               localStorage.setItem('user_email', userEmail);
           }
       </script>
   </head>
   <body>
       <h1>Sign Up</h1>
       <form onsubmit="storeUserEmail()" action="/signup" method="post">
           <div><label>Name</label>
               <input type="text" name="name" id="name"></div>
           <br />
           <div> <label>Email</label>
               <input type="email" name="email" id="email"></div>
           <br />
           <input type="submit" id="submit">
       </form>
   </body>
   </html>
   ```

   上記のコードは、シンプルな会員登録フォームです。フォームが送信されると、メールアドレスがlocalStorageに保存されます。ユーザーが登録完了ページに到達すると、そのメールアドレスに対応する一意のCUIDを取得するため、メールアドレスがサーバーに送信されます。
2. 会員登録したユーザー向けの登録完了ページを設定します。

   ```
   (t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},
   t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,
   o.src="https://websdk.appsflyersdk.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),
   p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "WEB_DEV_KEY"}})
       </script>
       <script>
           // using the fetch api to send the user email to the server
           // and get the unique user id in return 
           window.onload = function () {
           var userEmail = localStorage.getItem('user_email');
           fetch('users/' + userEmail).then(function (res) {
                  res.text().then(function (id) {
                  console.log(id);
                  AF('pba', 'setCustomerUserId', id);
               });
            });
           } </script> 
       </head>
       <body> 
               <h1>Thank You for Signing Up!</h1> 
        </body> 
    </html>
   ```

   上記のコードは登録完了ページの例で、GTMのトリガーにより、会員登録フォームでユーザーが入力したメールアドレスをサーバーに送信します。  
   会員登録時に、サーバーが一意のCUIDを持つユーザーを作成する前提です。  
   メールアドレスをサーバーに送信するのは、一意のCUIDを取得するためです。  
   サーバーから返された一意のCUIDを、setCustomerUserId()メソッドで送信します。  
   続いて、トリガーとタブを作成します。
3. 登録完了ページの読み込み後に登録のアトリビューションを行う、新しいタグを追加します。![Google Tag Managerでの登録アトリビューション用タグの追加](https://files.readme.io/c85a3cbc6c9675e4bfa762ff0a9930d58b1e02b13f147342a11b433e1d211b11-360002750309.png)
4. タグに識別しやすい名前を付け、タグの種類に「カスタムHTML」を選択します。![GoogleTag.jpg](https://files.readme.io/beab3305bc50c44c291997fa9b77bf4df7dd5dd9207a1bf766c2e1702e314d2c-360016246418.jpg)

   ```html
   <script>
           var userEmail = localStorage.getItem('user_email');
           fetch('users/' + userEmail).then(function (res) {
            res.text().then(function (id) {
                  console.log(id);
                  AF('pba', 'setCustomerUserId', id);
               });
            });
   </script>
   ```
5. テキスト欄の下にある**詳細設定**、続いて**タグの順序付け**を展開し、タグの実行後にコンバージョンが発火する設定になっていることを確認します。

   <Image align="center" alt="Google Tag Managerのタグの順序付けの設定" src="https://files.readme.io/67ab225ab5ddfe97da782fe6a0d659b609d930d3cd5e2b4478a19c250968f676-360002902065.png" />
6. コンバージョンタグをいつ発火させるかを指定するため、トリガーを設定します（以下の例では、登録完了ページの読み込み時に発火します）。

   <Image align="center" alt="登録完了ページの読み込み時に発火するトリガーの設定" src="https://files.readme.io/25fd3944971abc811cbe6192cec8c73bb31b3b3c3715a1b8918a71d7f8bf72b1-360002902185.png" />

</Tab>
</Tabs>

setCustomerUserId関数は、ログインや会員登録後など、ユーザーの操作の流れのどの段階でも呼び出せます。 AppsFlyerは、最後に送信されたCUIDを使用して、過去または今後のタッチポイントやイベントに関連する、現在観測しているユーザーの情報を更新します。

モバイルアプリのsetCustomerUserd関数と同じCUIDの値を使用してください（モバイルのsetCustomerUserId：<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">iOS</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">Android、</Anchor>Unityを参照）。

</Accordion>

<div id="addtional-information" />

## 補足情報

<div id="web-sdk-cookies" />

<Accordion title="Web SDKのCookie">

以下の表に示すCookieは、Web SDKがWebサイトで設定または使用するものです。

表内では、以下の略語を使用しています。

* AMP：Accelerated Mobile Pages
* CDN：コンテンツデリバリーネットワーク
* 3PC：サードパーティCookie

| Cookie名 | ドメイン | 有効期間 | 使用条件 | 詳細 |
| --- | --- | --- | --- | --- |
| afUserid | 自社Webサイトのドメイン | 395日 | AMP以外 | Webページの読み込みやページ遷移のイベントで、ユーザーを識別します。 |
| AF\_SYNC | 自社Webサイトのドメイン | 1週間 | AMP以外 | <ul><li>最終的なユーザー識別子が設定されたことを示すフラグです。</li><li>サイトの読み込み時間を短縮するために使用します。</li></ul> |
| af\_id | appsflyer.com | 395日 | サードパーティCookieが許可されている、AMP以外のページ | アプリの起動や画面遷移のイベントで、ユーザーを識別します。 |
| af\_id | onelink.me | 395日 | サードパーティCookieが許可されている、AMP以外のページ | バナーやOneLinkのエンゲージメントを、アプリ起動イベントに関連付けます。 |
| amp-afUserid | AMP CDNまたは自社Webサイトのドメイン | 1年 | AMPで配信されるページ |  |
| AF\_DEFAULT\_MEASUREMENT\_STATUS | 自社Webサイトのドメイン | 395日 | PBAへの同意状態を保存します。ユーザーの同意が得られるまで、SDKを動作させません。デフォルトでは設定されず、[同意に基づく制御](/docs/pba-web-sdk-integration-guide#sending-events-optinoptout)が設定されている場合にのみ使用されます。 | AMP以外 |

</Accordion>

<div id="release-notes" />

<Accordion title="Web SDKのリリースノート">

| 日付 | バージョン | 補足 |
| --- | --- | --- |
| 2021-07-01 | 1.0 | [クエリパラメータの破棄](/docs/pba-web-sdk-integration-guide#discard-query-params) |
| 2021-06-01 | 1.0 | [コンテンツセキュリティポリシー（CSP）の適用](/docs/pba-web-sdk-integration-guide#implement-a-content-security-policy-csp-policy) |
| 2020-08-31 | 1.0 | [オプトインとオプトアウト機能を追加](/docs/pba-web-sdk-integration-guide#sending-events-optinoptout) |
| 2020-04-16 | 1.0 | 一意のCUIDの送信方法を、IDENTIFYイベントからcustomerUserId()関数に変更 |
| 2020-07-30 | 1.0 | <ul><li>イベント送信を開始・停止する明示的な制御</li><li>デフォルトの初期状態の変更</li></ul> |

</Accordion>

<div id="deprecations" />

<Accordion title="非推奨機能">

* 非推奨の通知は、機能やメソッドのサポートを終了する予定であることを事前にお知らせするものです。その機能やメソッドは、サポート終了日まで引き続き動作します。
* 非推奨の通知を、コードを見直す機会として活用してください。

| 非推奨の通知日 | サポート終了日 | 詳細 |
| --- | --- | --- |
| 2020-04-16 | 未定 | **非推奨の方法：** eventTypeを"IDENTIFY"に設定し、イベントパラメータcustomUserIdでカスタマーユーザーID（CUID）を送信する方法<br /><br />**現在の方法：** setCustomerUserId()関数を使用して、CUIDを送信します。 |

</Accordion>

<div data-zendesk-anchors="web-sdk-user-and-integration-guide=web-sdk%E3%81%AE%E5%88%A9%E7%94%A8%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89 h_01HFKCMH8HAW5DN4K9H1A5Q2NJ=web-sdk%E3%81%AE%E5%88%A9%E7%94%A8%E5%AE%9F%E8%A3%85%E3%82%AC%E3%82%A4%E3%83%89 step-2-select-a-code-snippet=%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E h_01KP11XJV8RDV378GMFF0DVZ8V=%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E standard=%E6%A8%99%E6%BA%96web-sdk h_01KP11XJV8MN64YV17D1M0T5B9=%E6%A8%99%E6%BA%96web-sdk h_01KP3CJBZWK17M58W9M2EP8VC3=standard-without-smart-banners h_01KP3CJBZWKW1K9P9V1XGYM5ED=standard-with-smart-banners h_01KP11XJV8ZGF4SDXJH6FKX18E=advanced-sdk-verification h_01KP3CJBZWP7HDJ0GE2DF3TTE3=advanced-verification-without-smart-banners h_01KP3CJBZWJWS9H0XVHQFF758B=advanced-verification-with-smart-banners integrating-the-web-sdk-into-the-website=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AEweb-sdk%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HFKCMH8HCDNGFJEN32BNA9F2=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AEweb-sdk%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HFKCMH8HVTJX37PD22ZFV0AY=installation-and-integration considerations-and-actions-required=%E8%80%83%E6%85%AE%E4%BA%8B%E9%A0%85%E3%81%A8%E5%BF%85%E8%A6%81%E3%81%AA%E5%AF%BE%E5%BF%9C h_01HFKCMH8H0JBGD2GWY127428R=%E8%80%83%E6%85%AE%E4%BA%8B%E9%A0%85%E3%81%A8%E5%BF%85%E8%A6%81%E3%81%AA%E5%AF%BE%E5%BF%9C javascript-code-snippet=javascript%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 h_01HFKCMH8HC064MHGH8D66QCYK=javascript%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 to-install-the-web-sdk-without-smart-banners=smart-banners%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%9B%E3%81%9A%E3%81%ABweb-sdk%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01HFKCMH8HST7G880G44WXXXB6=smart-banners%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%9B%E3%81%9A%E3%81%ABweb-sdk%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF to-implement-the-web-sdk-with-smart-banners=smart-banners%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6web-sdk%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01HFKCMH8HX4SQP6YCBHJH4AX5=smart-banners%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6web-sdk%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01HFKCMH8JMMPMHFR4399QPRJV=create-a-property-in-adobe-experience-cloud h_01HFKCMH8J8WVHP7RZ2ENHGY9V=add-the-web-sdk-to-the-adobe-launch-property h_01HFKCMH8J2MAXJ3YVHJ2AJHWQ=add-the-adobe-launch-tag-to-the-website h_01HFKCMH8JWE1Q2749N54MAYRT=publish-the-adobe-launch-environment h_01HFKCMH8JFQQG0BEQ5CATGQ2P=ensure-that-the-sdk-is-working h_01HFKCMH8JCHH5WB5XRC8029DE=sending-events-optinoptout sdk-initial-state-setting=sdk%E3%81%AE%E5%88%9D%E6%9C%9F%E7%8A%B6%E6%85%8B%E8%A8%AD%E5%AE%9A h_01HFKCMH8JSJR95Y9KNANABBKR=sdk%E3%81%AE%E5%88%9D%E6%9C%9F%E7%8A%B6%E6%85%8B%E8%A8%AD%E5%AE%9A explicit-control=%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AB%E3%82%88%E3%82%8B%E6%98%8E%E7%A4%BA%E7%9A%84%E3%81%AA%E5%88%B6%E5%BE%A1 h_01HFKCMH8JG2C43P8QZ0SKZCBB=%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%AB%E3%82%88%E3%82%8B%E6%98%8E%E7%A4%BA%E7%9A%84%E3%81%AA%E5%88%B6%E5%BE%A1 h_01HFKCMH8J9XDX87ES4F5WW4GJ=implement-a-content-security-policy-csp-policy content-security-policy-csp=%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BCcsp h_01KGJCGCQ0QB7NK6YNZT5XJVJY=%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BCcsp advanced-sdk-verification-with-csp-nonce-snippets=csp-nonce%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8Badvanced-sdk-verification%E3%81%AE%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 h_01KP11XJV88YB2NSBZJTX9K7ZQ=csp-nonce%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8Badvanced-sdk-verification%E3%81%AE%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 h_01KP3CJBZXQ4D538H0T7N9FZ6Z=nonce-without-smart-banners h_01KP3CJBZX8K3WK6RHQMB029VN=nonce-with-smart-banners h_01HFKCMH8JG40DT9NHXG6TPMJ1=discard-query-params query-discard-options=%E3%82%AF%E3%82%A8%E3%83%AA%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A0%B4%E6%A3%84%E6%96%B9%E6%B3%95 h_01HFKCMH8JYSV81BEY5XQRZ24Y=%E3%82%AF%E3%82%A8%E3%83%AA%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A0%B4%E6%A3%84%E6%96%B9%E6%B3%95 principles-of-event-recording=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%98%E9%8C%B2%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01HFKCMH8JZCKH1JPTGBVJ3QP4=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%98%E9%8C%B2%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01HFKCMH8JEDEDC48AH5A2797D=conversion-and-standard-events conversion-events=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HFKCMH8JYYB7HG2W8XQ7RFPD=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 standard-events=%E6%A8%99%E6%BA%96%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HFKCMH8JQHSJF3T8SF4ZES7W=%E6%A8%99%E6%BA%96%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 recording-events=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%98%E9%8C%B2 h_01HFKCMH8J79VD5BX96ANAYAFQ=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%98%E9%8C%B2 h_01HFKCMH8JPJZQ81TYZX5PDF91=identifying-users-using-customer-user-id-cuid h_01HFKCMH8JYPNHJGYVRK1SZFYB=web-sdk-event-parameters h_01HFKCMH8J35YT2448PX8ZRM5P=recording-event-scenarios online-store=%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%82%A2 h_01HFKCMH8JQS3CTE6NTZY4G8ZR=%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%82%A2 h_01HFKCMH8J1EDH3XM5V4ECYCPS=ensuring-that-events-are-sent examples=%E4%BE%8B h_01HFKCMH8J4KQSZ489TMDEN426=%E4%BE%8B h_01HFKCMH8JAK25DZ1BZDFS4THD=recording-events::f1e16eae h_01HFKCMH8J4XNY5B9MKAS81T6Z=setting-customer-user-id-after-signup addtional-information=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01HFKCMH8KJDZ0A15RMQ8BDMDH=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01HFKCMH8KV3QD9CPBSVWM3EVE=web-sdk-cookies h_01HFKCMH8KGJTE7BMK4VSQJF33=release-notes h_01HFKCMH8KP1SHA21JZA5PTZXG=deprecations" />
