---
title: お知らせ ｜ AppsFlyerとGoogleのアトリビューションソリューション［オープンBeta機能］
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2025-08-06T13:24:32Z'
  edited_at: '2026-11-18T14:56:44Z'
  id: 37857301293457
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/37857301293457
---
<Embed title="YouTube動画プレーヤー" typeOfEmbed="youtube" url="https://www.youtube.com/embed/VilMr6T0Yd0?si=p7FezQwuKkBtwkaB" providerUrl="https://www.youtube.com" />

| 項目 | 詳細 |
| --- | --- |
| **変更内容** | GoogleのIntegrated Conversions Measurement（ICM）が、Google Adsを使用してインストールとリアトリビューションを計測するすべてのお客様に提供されます。 |
| **一般提供（オープンBeta機能）の予定時期：** | <ul><li>**iOS**：11月12日時点でオープンBeta機能として、すべてのアプリで利用可能。</li><li>**Android**：2025年12月5日時点でオープンBeta機能として、すべてのアプリで利用可能。</li></ul> |
| **留意事項** | <ul><li>ICMを使用すると、AppsFlyerはプライバシーを保護する手法により、デバイスIDなしでインストールをGoogle Adsにアトリビューションできます。</li><li>Googleは、確定的ではないインストールのアトリビューション申告をAppsFlyerに送信します。<br />AppsFlyerのデータで妥当性が確認された申告が、アトリビューションに使用されます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-integration-setup-for-advertisers#高度なデータ共有を使用したgoogle-adsの計測フロー">拡張データ共有を使用したGoogle Adsのアトリビューションフロー</Anchor>を参照してください。</li></ul> |
| **必要な対応** | <ul><li>**SDKの要件：**<ul><li>**iOS：** AppsFlyerの<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-release-notes">iOS SDKバージョン6.17.9</Anchor>以降*に加えて*、Googleの<Anchor target="_blank" href="https://github.com/firebase/firebase-ios-sdk/releases">Firebase SDKバージョン11.14.0</Anchor>以降、または単独で使用できる<Anchor target="_blank" href="https://support.google.com/google-ads/answer/16384720">Google ODM SDK</Anchor>が必要です。</li><li>**Android：** SDKの更新は不要です。</li></ul></li><li>**拡張データ共有のトグル：** iOSとAndroid両方の`googleadwords_int`連携に、新しい設定が追加されます。<ul><li>**有効**の場合：AppsFlyerは、デバイスIDがないものも含め、すべてのインストールイベントをGoogleに送信します。</li><li>**無効**の場合：デバイスIDまたはGCLIDがあるインストールイベントのみを共有するため、ICMの効果が限定されます。</li></ul></li><li>**重要（iOSのみ）：** 欧州経済領域（EEA）、英国、スイスのユーザーからのトラフィックでは、ICMを利用できません。</li></ul> |