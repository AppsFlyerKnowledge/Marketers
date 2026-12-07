---
title: お知らせ ｜ AppsFlyer SDK 6.15以降向けの新しい広告収益SDK API
metadata:
  keywords:
    - Premium Feature
    - Marketers
    - ROI360
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-07-24T08:59:01Z'
  edited_at: '2026-11-18T14:57:56Z'
  id: 26956998859153
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/26956998859153
---
| **変更内容** | 広告収益SDKコネクターに代わり、AdRevenue SDK APIでインプレッションレベルの広告収益を取得できるようになりました。 |
| --- | --- |
| **対応開始バージョン** | AppsFlyer SDKバージョン6.15 |
| **留意事項** | <ul><li>これまでは、AppsFlyerの広告収益SDK**コネクター**でインプレッションレベルの広告収益を取得していました。適用日以降は、コネクターではなくAppsFlyer **SDK**自体の広告収益SDK APIを使用して連携します。</li><li>広告収益SDKコネクターは、以下のバージョンで引き続き動作します。<ul><li>AppsFlyer Android SDKバージョン6.14.2以前。</li><li>AppsFlyer iOS SDKバージョン6.14.6以前。</li></ul></li></ul> |
| **必要な対応** | <ul><li>現在、広告収益SDKコネクターを実装しており、AppsFlyer SDK 6.15以降にアップグレードする場合は、コネクターを削除し、広告収益SDK APIを実装する必要があります。</li><li>開発者による対応が必要です。開発者向けの<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ad-revenue">広告収益SDK APIの手順</Anchor>を参照してください。</li><li><Anchor target="_blank" href="/marketers/ja/docs/integrate-the-roi360-ad-revenue-sdk-api">インプレッションレベル広告収益SDK APIの実装</Anchor>についてもご確認ください。</li></ul> |