---
title: お知らせ ｜ エンゲージメントタイプ未指定時の値
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2024-12-09T15:17:50Z'
  edited_at: '2026-11-18T14:59:05Z'
  id: 30795194720785
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/30795194720785
---
| 変更内容 | `engagement_type`が未設定、または値が一致しない場合のレポート表記を統一するため、ローデータレポートとダッシュボードのデフォルト値として`click_unspecified`または`impression_unspecified`を導入します。 |
| --- | --- |
| 影響 | **コンバージョン**：  <br />適用日以降、`engagement_type`は空ではなく、接触タイプ（クリックまたはインプレッション）に応じて、デフォルトで`click_unspecified`または`impression_unspecified`が報告されます。  <br />  <br />**アプリ内イベントとセッション**：  <br />新しい値は、適用日以降に記録されたコンバージョンイベントにアトリビューションされる、アプリ内イベントとセッションにのみ適用されます。適用日前に記録されたコンバージョンイベントにアトリビューションされるものは、影響を受けません。 |
| 適用日 | 2024年12月9日 |
| 留意事項 | EETに関する情報は、以下のKB記事をご確認ください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-enriched-engagement-types">Enriched Engagement Types</Anchor></li><li><Anchor target="_blank" href="/partners/ja/docs/enriched-engagement-types-guide-for-ad-networks">パートナー向けEnriched Engagement Typesガイド</Anchor></li></ul>EETの導入による直接的な影響については、以下のお知らせをご確認ください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/bulletin-enhanced-engagement-types-visibility">エンゲージメントタイプの表示対象を拡大</Anchor></li></ul> |