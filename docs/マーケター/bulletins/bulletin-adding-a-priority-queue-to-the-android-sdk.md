---
title: お知らせ ｜ Android SDKに優先キューを追加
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
  created_at: '2022-06-19T13:46:02Z'
  edited_at: '2026-11-18T14:56:24Z'
  id: 6971914107025
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/6971914107025
---
| **変更内容** | バージョン6.7.0で、SDKがAppsFlyerサーバーへの各種リクエストを処理する方法を変更しました。<br /><br />SDKを起動する前に、アプリ内イベントを送信しようとするアプリがあることが確認されたためです。この変更により、正しい順序で処理が実行されるようになります。 |
| --- | --- |
| **変更点** | **変更前**：以前のSDKバージョンでは、SDKの`start`メソッドを呼び出す前、つまりコンバージョンがサーバーに送信される前に、アプリからAppsFlyerへアプリ内イベントを送信できました。<br /><br />**変更後**：このバージョン以降、コンバージョンのリクエストが優先されます。`start`の呼び出し前に発生したすべてのアプリ内イベントは保存され、コンバージョンのリクエストが送信されるまで待機します。 |