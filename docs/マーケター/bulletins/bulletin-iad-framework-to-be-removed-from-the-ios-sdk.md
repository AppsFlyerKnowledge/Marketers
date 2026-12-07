---
title: お知らせ ｜ iOS SDKからiAdフレームワークを削除
metadata:
  keywords:
    - Developers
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
  created_at: '2023-10-13T10:20:29Z'
  edited_at: '2026-11-18T14:57:32Z'
  id: 19329934807569
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/19329934807569
---
| **変更内容** | Appleは、iAdフレームワークのコードを含むアプリは、2年後にiPhoneとiPadで起動できなくなると発表しました。 iAdフレームワークは、Apple Ads Attribution APIに置き換えられる前は、Apple Search Ads（ASA）を使用するiOSアプリに必須でした。<br /><br />AppsFlyerのiOS SDKは、バージョン6.10.1以降、iAdフレームワークを使用せず、Apple Ads Attribution APIのみを使用しています。ただし、SDKにはiAdフレームワークのコードが残っていました。<br /><br />次のAppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-ios-sdk-release-notes">iOS SDK</Anchor>バージョン6.12.3では、Appleの要件に従い、iAdフレームワークのコードをすべて削除します。バージョン6.12.3は11月中旬のリリースを予定しており、このバージョンの導入を強くお勧めします。<br /><br />**SDKを6.12.3にアップグレードしない場合でも、Appleがアプリの起動をブロックするまでに2年間の猶予期間があります。** |
| --- | --- |
| **適用日** | iOS SDK 6.12.3のリリース予定日（2023年11月） |
| **影響** | アトリビューションへの影響はありません。 AppsFlyer SDKは、v6.10.1以降、最新のASA AdServicesフレームワークを使用しており、廃止されたiAdフレームワークには依存していません。 |