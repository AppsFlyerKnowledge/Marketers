---
title: お知らせ ｜ OneLink短縮URLのTTLを自動延長
metadata:
  keywords:
    - OneLink
    - User invite
    - OneLink API
    - Developers
    - Marketers
    - bulk upload
    - Link Management
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Link Management
  created_at: '2022-03-10T11:17:11Z'
  edited_at: '2026-11-18T14:58:20Z'
  id: 4667188714001
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/4667188714001
---
| **変更内容** | 一括アップロード、SDK（ユーザー招待）、OneLink APIで作成したOneLink短縮URLのデフォルトの有効期間（TTL）が、クリックのたびに延長されるようになります。<ul><li>一括アップロード：365日</li><li>SDKのユーザー招待：60日</li><li>OneLink API：31日</li></ul> |
| --- | --- |
| **適用日** | 2024年1月14日 |
| **対象** | <ul><li>OneLinkの一括アップロード</li><li>ユーザー招待リンク（SDKで作成したOneLink URL）</li><li>OneLink API</li></ul> |
| **変更点** | **変更前**：一括アップロード、SDK（ユーザー招待）、OneLink APIで作成したOneLink短縮URLには、有効期間（TTL）が設定されていました。 TTLが切れると、リンクは意図したとおりに機能しなくなり、アトリビューションデータも取得できなくなっていました。<br /><br />**変更後**：これらの方法で作成したOneLink短縮URLには、引き続きTTLが設定されます。ただし、リンクがクリックされるたびに、TTLが以下のとおり延長されます。<ul><li>一括アップロード：365日</li><li>SDKのユーザー招待：60日</li><li>OneLink API：31日</li></ul> |
| **留意事項** | <ul><li>TTLがある新規・既存の両方のOneLink短縮URLに適用されます。</li><li>OneLink APIの場合：<ul><li>`ttl={value}`パラメータを追加して日数・時間・分数を指定すると、デフォルトのTTLを変更できます。例：`ttl=7d`、`ttl=12h`、`ttl=10m`。</li></ul></li><li>OneLink APIと一括アップロードの場合：<ul><li>TTLを自動延長しない場合は、リンクに`renew_ttl=false`パラメータを追加してください。<br />**注意**：<ul><li>`renew_ttl`パラメータは、実際のURLには表示されません。</li><li>OneLink APIでは、値は真偽値で、true（デフォルト）またはfalseです。</li></ul></li></ul></li></ul> |