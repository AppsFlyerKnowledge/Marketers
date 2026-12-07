---
title: お知らせ ｜ Push APIの「メッセージフィールド」の選択動作の変更
metadata:
  keywords:
    - Marketers
    - Raw Reports
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Raw Reports
  created_at: '2025-12-10T11:38:33Z'
  edited_at: '2026-11-18T14:58:28Z'
  id: 41785747996689
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/41785747996689
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | Push APIの設定項目`selected_fields = "ALL FIELDS"`の動作が変わります。今後追加されるフィールドまで、自動的に選択する設定ではなくなります。設定を保存した時点で存在するメッセージフィールドにのみ適用されます。その後追加される新しいフィールドは、自動では含まれません。<br /><br />この変更により、スキーマの構成が明確になり、データパイプラインを管理しやすくなります。想定外のフィールド追加も防げます。 |
| **適用日** | 2025年12月30日 |
| **留意事項** | <ul><li>このPush APIの設定は、以下の方法で指定できます。<ul><li>[Push API設定を更新するREST API](https://dev.appsflyer.com/hc/reference/put_app-app-id)：<ul><li>`select_fields`プロパティをALL Fieldsに設定します。</li></ul></li><li><Anchor target="_blank" href="/marketers/ja/docs/push-api-streaming-raw-data#set-up-appsflyer-attribution-endpoint">AppsFlyerの「出力」->「APIアクセス」->「Push API」または「Push API（SKAN）」</Anchor>：<ul><li><strong>「すべて選択」</strong>を選択します。</li></ul></li></ul></li><li>`selected_fields = "ALL FIELDS"`が設定されている状態で<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_app-app-id">Push API設定を取得するREST API</Anchor>を呼び出すと、汎用的な「all」ではなく、選択したフィールドの明示的な一覧が返されます。</li></ul> |
| **必要な対応** | <ul><li>大半のお客様は対応不要です。</li><li>フィールド名と意味は変わりません。</li><li>新しく追加されたフィールドを受信するには、AppsFlyerの管理画面またはREST APIで、選択内容を手動で更新する必要があります。</li><li>「ALL FIELDS」を使用している場合は、定期的に設定を見直し、必要な新しいフィールドが含まれていることを確認してください。</li></ul> |