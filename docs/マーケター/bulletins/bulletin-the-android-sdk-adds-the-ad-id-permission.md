---
title: お知らせ ｜ Android SDKにAD_ID権限を追加
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2022-07-12T08:57:45Z'
  edited_at: '2026-11-18T14:58:50Z'
  id: 7569900844689
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/7569900844689
---
> **概要：** AppsFlyer Android SDK V6.8.0以降、SDKのAndroidManifest.xmlでAD\_ID権限を宣言します。

| **背景** | 2022年初め、GoogleはGoogle Play開発者サービスの動作と、Android広告IDの取得方法の変更を発表しました。<br /><br />この<Anchor target="_blank" href="https://support.google.com/googleplay/android-developer/answer/6048248?hl=en">発表</Anchor>によると、Android 13（API 33）以降を対象とするアプリがデバイスの広告IDにアクセスするには、マニフェストファイルでGoogle Play開発者サービスの通常の権限を宣言する必要があります。<br /><br />この権限はインストール時に付与され、ユーザーによる操作は発生しません。 |
| --- | --- |
| **変更点** | AppsFlyer Android SDK V6.8.0以降、SDKのAndroidManifest.xmlでAD\_ID権限を宣言します。アプリのビルド時には、デフォルトでSDKのマニフェストがアプリのマニフェストとマージされます。アプリ側で権限を明示的に宣言していなくても、追加されます。アプリとSDKの両方に同じ権限があっても、競合は発生せず、正常に動作します。 |
| **留意事項** | <ul><li>SDK V6.8.0を使用し、アプリのマニフェストにAD\_ID権限を宣言している場合は、その宣言を削除し、SDKによって追加することもできます。</li><li>V6.8.0**より前**のSDKでAndroid 13（API 33）以降を対象とする場合は、SDKが広告IDにアクセスできるよう、アプリにAD\_ID権限を追加してください。</li><li>**子ども向けアプリ：** <Anchor target="_blank" href="https://support.google.com/googleplay/android-developer/answer/11043825?hl=en">Googleのポリシー</Anchor>により、子どもを対象とするアプリは広告IDを送信してはいけません。子ども向けアプリでSDK V6.8.0以降を使用する場合は、AD\_ID権限を削除する必要があります。開発者向けの手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-android-sdk#revoking-the-ad_id-permission">こちら</Anchor>を参照してください。</li></ul> |