---
title: お知らせ ｜ iOS 17にリンクトラッキング保護（LTP）を導入
metadata:
  keywords:
    - Marketers
    - Smart Banners and Scripts
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Smart Banners and Scripts
  created_at: '2023-09-21T08:37:39Z'
  edited_at: '2026-11-18T14:57:39Z'
  id: 18730398273553
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/18730398273553
---
| **変更内容** | iOS 17では、メール、メッセージ、Safariのプライベートブラウズなどの標準アプリでユーザーが共有するリンクから、トラッキングパラメータと判定されたパラメータが検出・削除されます。<br /><br />AppsFlyerは、LTPがOneLinkに与える影響を社内でテストしました。テストでは、AppsFlyerのパラメータは削除されませんでした。テスト結果は以下のとおりです。<br /><br />**以下のパラメータはLTPによって削除されます。**<ul><li>`gclid` - Google Ads / AnalyticsのID</li></ul><ul><li>`fbclid` - Facebookの広告ID</li></ul>**<span id="h_01HAVEDAEFN7XEPK3TNCSZRAMW"></span>以下のパラメータはLTPで変更されません。**<ul><li>UTMパラメータ</li></ul>**<span id="h_01HAVEDAEFMGD1SFYRJNXE9JBE"></span>AppsFlyerのアトリビューションパラメータ：**<ul><li>`pid`</li></ul><ul><li>`c`</li></ul><ul><li>`Is_regtargeting`</li></ul><ul><li>`af_channel`</li></ul><ul><li>`af_adset`</li></ul><ul><li>`af_ad`</li></ul><ul><li>`af_sub1-10`</li></ul><ul><li>`af_inactivity_window`</li></ul><ul><li>`af_click_lookback`</li></ul><ul><li>`af_cost_value`</li></ul><ul><li>`af_cost_currency`</li></ul>**AppsFlyerのリダイレクトパラメータ**<ul><li>`af_dp`</li></ul><ul><li>`deep_link_value`</li></ul><ul><li>`af_deep_link_sub1-10`</li></ul><ul><li>`af_web_dp`</li></ul><ul><li>`af_ios_url`</li></ul><ul><li>`af_android_url`</li></ul><ul><li>`af_xp`</li></ul> |
| --- | --- |
| **適用日** | iOS 17の一般公開日（2023年9月18日） |
| **影響** | **<span id="h_01HAVEDAEFE7K3FT7RNA0FANHV"></span>リダイレクトとディープリンク**<br /><br />この変更がリダイレクトとディープリンクに影響する可能性は低いと考えられます。ディープリンクに影響する可能性があるのは、アトリビューションがGCLIDまたはFBCLIDに依存する場合のみです。<br /><br />**<span id="h_01HAVEDAEFAB2AGW54XW52YAXJ"></span>Web-to-app**<br /><br />SafariでLTPが適用されるのはプライベートブラウズモードのみのため、Web-to-appのアトリビューションへの影響は限定的と見込んでいます。ただし、Safariのプライベートブラウズでは、LTPが削除するGCLIDとFBCLIDのパラメータはSmart Scriptでマッピングされません。<br /><br />**<span id="h_01HAVEDAEFTC8QRKTZCQZSC8G6"></span>メール、SMS、通知**<br /><br />Appleのメールやメッセージなどの標準アプリでは、上記の該当するトラッキングパラメータがブロックされます。そのため、これらのキャンペーンのリンクでは、ユーザーレベルのデータを取得できなくなる可能性があります。加えて、メールサービスプロバイダー（ESP）の一部の統計用識別子がブロックされ、メールキャンペーンの統計に影響する可能性があります。影響の詳細は、ご利用のESPにお問い合わせください。 |