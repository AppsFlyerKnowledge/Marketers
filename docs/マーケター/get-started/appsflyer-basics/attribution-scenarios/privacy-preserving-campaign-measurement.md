---
title: プライバシーに配慮したキャンペーン計測
metadata:
  keywords:
    - Agencies
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2023-11-28T07:10:15Z'
  edited_at: '2026-11-18T16:44:56Z'
  id: 20489739742609
  locale: ja
  section: Attribution scenarios
  section_id: 6551328497041
  url: https://support.appsflyer.com/hc/ja/articles/20489739742609
---
> **概要：** プライバシーに配慮したキャンペーン計測の方法、対応するアドネットワーク、リターゲティングやビュースルー計測への影響、子ども向けアプリの制限に関するよくある質問に回答します。

<div id="overview" />

## 概要

プライバシーが重視される現在、さまざまなプラットフォームや技術で広告IDの利用制限が進んでいます。これに伴い、業界では、プライバシー要件を満たしながらキャンペーンの成果を効果的に計測できる方法への移行が進んでいます。 AppsFlyerは、こうした状況に対応するため、SRNと非SRNのアドネットワークの両方で、以下のようなプライバシーに配慮した複数のキャンペーン計測方法を提供しています。

<div id="what-methods-of-attribution-dont-require-collecting-device-ids" />

<Accordion title="広告IDを利用できない場合、AppsFlyerはどのようにキャンペーンの成果を計測しますか？">

AppsFlyerでは、次の計測方法を提供しています。

* <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#install-referrer-android-only">インストールリファラマッチング</Anchor>（Androidのみ）
* <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#deep-link">ディープリンク</Anchor>（リターゲティングのみ）

</Accordion>

<div id="what-networks-can-be-attributed-without-using-a-device-id" />

<Accordion title="アドネットワークは、どのアトリビューション計測方法に対応していますか？">

**非SRNのアドネットワーク**では、[上記のよくある質問](#what-methods-of-attribution-dont-require-collecting-device-ids)で説明した、プライバシーに配慮したその他のアトリビューション計測方法を使用できます。

**ほとんどの**<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">**SRN**</Anchor>では、計測に広告IDが必要です。ただし、以下の一部のSRNは、プライバシーに配慮した別の方法にも対応しています。

| SRN | 計測方法 |
| --- | --- |
| アドバンスSRN（TikTok、Snapchatなど） | アドバンスSRNからのクリックとインプレッションに基づく計測 |
| Meta ads | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup#iosの合算イベント測定aem">iOSデバイスではAEMを使用</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup#getting-userlevel-data-for-android-installs">Androidデバイスでは、次のパラメータを使用：</Anchor><ul><li>`gp_referrer`</li><li>`fb_referrer`</li><li>`ig_referrer`</li></ul></li></ul> |
| Google Ads | iOSデバイスでは`gbraid`パラメータを使用 |
| Apple Search Ads（ASA） | <Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup#asa-attribution">ASAアトリビューション</Anchor>を使用 |
| <ul><li>Google Ads</li><li>Meta Ads</li><li>Snapchat</li><li>TikTok</li><li>X ads</li><li>Yahoo! Japan</li></ul> | <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKAN</Anchor> |

</Accordion>

<div id="can-i-measure-retargeting-without-using-the-device-id" />

<Accordion title="AppsFlyerは、どのリターゲティング計測方法に対応していますか？">

リターゲティングのアトリビューション計測には、[上記の方法](#what-methods-of-attribution-dont-require-collecting-device-ids)を使用できます。   
**注意：** インストールリファラによるアトリビューション計測（Android）は、リアトリビューションにのみ対応し、リエンゲージメントには対応していません。

</Accordion>

<div id="can-i-measure-viewthrough" />

<Accordion title="上記の方法は、ビュースルー計測に対応していますか？">

<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング</Anchor>を使用したビュースルー計測に対応しています。リファラやディープリンクなどの他の方法は、クリック計測には対応していますが、ビュースルー計測には対応していません。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#viewthrough-attribution">ビュースルーアトリビューション</Anchor>を参照してください。

</Accordion>

<div id="can-deep-linking-be-done-without-a-device-id" />

<Accordion title="ディープリンクには広告IDが必要ですか？">

キャンペーンからアプリ内の特定の画面にユーザーを誘導するディープリンクは、アプリがすでにインストールされているかどうかによって、動作が異なります。

以下のケースでは、広告IDの利用可否がディープリンクの動作に影響する場合があります。

* **直接ディープリンク：影響はありません**。   
  既存ユーザーを、アプリ内の特定の画面に直接誘導します。<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#アトリビューション方法">アトリビューション計測方法の表</Anchor>に記載されているとおり、SDKに直接渡されるディープリンクURLの情報を使用してアトリビューションを行います。
* **間接ディープリンク：アトリビューションが成功した場合にのみ機能します**。   
  既存ユーザーをアプリ内の特定の画面に誘導しようとしますが、リンクから直接アプリが開かないケースです。ユーザーが後からアプリを再度起動すると、リエンゲージメントが記録され、**間接ディープリンクが実行されます。ただし、これはアトリビューションが成功した場合に限られます**（[上記のアトリビューション計測方法](#what-methods-of-attribution-dont-require-collecting-device-ids)を使用）。したがって、アトリビューションが成功すれば、ディープリンクも機能します。
* **ディファードディープリンク：アトリビューションが成功した場合にのみ機能します**。  
  新規ユーザーをアプリストアに誘導します。インストール後にアプリを起動すると、特定の画面が開きます。**この動作は、アトリビューションが成功した場合に限られます**（[上記のアトリビューション計測方法](#what-methods-of-attribution-dont-require-collecting-device-ids)を使用）。そのため、広告IDがなくてもアトリビューション計測が可能であれば、ディープリンクも機能します。

</Accordion>

<div id="what-are-the-implications-of-childdirected-app-limitations-on-attribution" />

<Accordion title="広告IDを利用できない場合、計測にはどのような違いが生じますか？">

プライバシー上の制限がある一部の状況では、計測できる範囲が狭まる場合があります。 AppsFlyerは、ユーザーのプライバシーを守りながら、キャンペーンの成果を把握するために役立つ計測を提供します。

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/preserve-user-privacy">ユーザーのプライバシー保護</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#ユーザーのプライバシー">SDKでのユーザープライバシー保護</Anchor>

<div data-zendesk-anchors="eeee=%E6%A6%82%E8%A6%81 h_01HMBEZD0P31S8N9ZERB17ZHPT=%E6%A6%82%E8%A6%81 h_01HGAC6QR6XJ20K92DE8KQ02P3=what-methods-of-attribution-dont-require-collecting-device-ids 01HMEBCTBWJX03WEHY3QTR3RAS=what-networks-can-be-attributed-without-using-a-device-id h_01HGAC6QR7VXFNPENAXTAV97Y7=can-i-measure-retargeting-without-using-the-device-id h_01HGAC6QR7E298ZTH8G4TTD7EC=can-i-measure-viewthrough h_01HMRHWVEQCHS7QBJHPZS3B8KZ=can-deep-linking-be-done-without-a-device-id h_01HGAC6QR752QPT4MSDQ7TWAXT=what-are-the-implications-of-childdirected-app-limitations-on-attribution h_01HGAC6QR7R4ZTWJEMSKHACNPF=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
