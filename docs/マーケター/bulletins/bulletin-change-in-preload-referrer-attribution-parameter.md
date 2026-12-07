---
title: お知らせ ｜ プリロードリファラのアトリビューションパラメータの変更
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-alina-koifman
    - Marketers
    - Mobile Attribution
  created_at: '2023-11-15T10:47:47Z'
  edited_at: '2026-11-18T14:56:52Z'
  id: 20161765461009
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/20161765461009
---
| **変更内容** | 適用日以降に記録された新規インストール、およびそのインストールにアトリビューションされるアプリ内イベントとセッションでは、プリロードリファラのアトリビューションパラメータの報告方法が変わります。<br /><br />パラメータは以下のように変更されます。<ul><li>**attributed\_touch\_type**は、preloadまたはclick\_to\_downloadから**download**に変わります。<ul><li>**engagement\_type**は、マッチタイプがpreload\_rfrの場合は**preload**、af\_referrerの場合は**click\_to\_download**になります。</li></ul></li></ul>適用日前のインストールにアトリビューションされるアプリ内イベントとセッションは、従来の動作を維持します。<ul><li>**attributed\_touch\_type**は**preload**または**click\_to\_download**になります。<ul><li>**engagement\_type**は**空**になります。</li></ul></li></ul> |
| --- | --- |
| **適用日** | 2024年1月17日 |
| **影響を受ける対象** | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-appsflyer-preload-referrer-attribution">AppsFlyerのプリロードリファラアトリビューション</Anchor>を使用する広告主と代理店。</li><li>変更の適用先：ローデータレポートとダッシュボード</li></ul> |