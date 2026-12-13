---
title: iOS版Safariのアプリバナーの計測
metadata:
  keywords:
    - iOS Safari
    - Smart App Banner
    - Advertisers
    - Marketers
    - Smart Banners and Scripts
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Smart Banners and Scripts
  created_at: '2017-01-02T15:08:07Z'
  edited_at: '2026-11-26T15:00:27Z'
  id: 115000171743
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/115000171743
---
> **概要**　Safariの<Anchor target="_blank" href="http://developer.apple.com/library/ios/#documentation/AppleApplications/Reference/SafariWebContent/PromotingAppswithAppBanners/PromotingAppswithAppBanners.html">アプリバナー</Anchor>を使うと、AppleのApp Storeで配信されているアプリを共通の形式で宣伝できます。**これは、AppsFlyerが推奨する**<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">**スマートバナー**</Anchor>**とは別の機能です。**

<div id="note" />

> 📘 **注意**
>
> Webサイトの訪問者にアプリの利用を促すには、AppsFlyerのスマートバナーをおすすめします。
>
> AppsFlyerのスマートバナーには、以下の特長があります。
>
> * すべてのブラウザに対応しています。
> * カスタマイズできます。
> * すべてのAndroidおよびiOSデバイスで動作します。

<div id="ios-app-banner" />

## iOSのアプリバナー

iOS 6.0以降では、Safariにアプリバナーを表示して、App Storeで配信されているアプリを宣伝できます。

**Safariでのバナー表示例**

<Image align="center" alt="AppleBanner_en-us.jpg" src="https://files.readme.io/a45e35278a22e7c272e9af8b5caa2b134fed70f29bb5fbcf1605ed1662d9eddf-51444659311121.jpg" width="278px" />

iOSのアプリバナーを実装する前に、以下の点を確認してください。

* iOSのアプリバナーとAppsFlyerのスマートバナーを同時に実装しないでください。両方を実装すると、モバイルサイトの表示に問題が生じることがあります。
* アプリバナーはiOS専用のため、OS Xでは動作しません。
* アプリバナーはSafariでのみ動作します。

<div id="setting-a-web-page-with-an-app-banner-and-click-attribution-link" />

### Webページへのアプリバナーとクリック計測リンクの設定

1. WebページのHTMLで、次のコードを&lt;head>要素内に追加します。

   ```html Markup
   <meta name="apple-itunes-app" content="app-id=123456789">
   ```
2. アプリバナーで宣伝するモバイルアプリの計測リンクを生成します。 <Anchor target="_blank" href="/marketers/ja/docs/onelink-smart-script-overview">AppsFlyerのSmart Script</Anchor>を使うと、受信したUTMパラメータに基づいて計測リンクを動的に生成できます。アプリバナーで宣伝するモバイルアプリの計測リンクの例を以下に示します。<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">カスタム計測リンクの短縮URL</Anchor>も使用できます。

   ```http
   https://app.appsflyer.com/123456789?pid=ios_smart_banner&c=ios_campaign
   ```
3. 生成した計測リンクを画像ピクセルに埋め込みます。計測URLを埋め込んだ画像ピクセルは、以下の形式になります。

   ```html Markup
   <img src="https://app.appsflyer.com/123456789?pid=ios_smart_banner&c=ios_campaign" height="1" width="1" border ="0" />
   ```

   画像ピクセルを組み込んだHTML全体の例を以下に示します。

   ```html Markup
   <html>
     <head>
       <meta name="apple-itunes-app" content="app-id=123456789">

     </head>
     <body>
       <p>This is my website</p>
       <img src="https://app.appsflyer.com/123456789?pid=ios_smart_banner&c=ios_campaign" height="1" width="1" border ="0" />
     </body>
   </html>
   ```

**注意** このコードはiOSとAndroidの両方で読み込まれ、クリックイベントを発生させます。 Androidデバイスでこのコードを無効にするには、そのための処理をコードに追加してください。

<div data-zendesk-anchors="h_01M63G1712D0HXWH688309CDQB=%E6%B3%A8%E6%84%8F ios-app-banner=ios%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%90%E3%83%8A%E3%83%BC h_01M63G1713KMRCGZFNPB7CDRVX=ios%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%90%E3%83%8A%E3%83%BC setting-a-web-page-with-an-app-banner-and-click-attribution-link=web%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%90%E3%83%8A%E3%83%BC%E3%81%A8%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E8%A8%88%E6%B8%AC%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01M63G1713H59N0GGD2R82DPT8=web%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%83%90%E3%83%8A%E3%83%BC%E3%81%A8%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E8%A8%88%E6%B8%AC%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A" />
