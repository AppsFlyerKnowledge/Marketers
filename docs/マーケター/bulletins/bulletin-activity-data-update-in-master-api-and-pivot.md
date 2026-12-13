---
title: お知らせ ｜ Master APIとピボットのアクティビティデータの更新
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-08-17T07:26:26Z'
  edited_at: '2026-11-18T14:56:17Z'
  id: 49896622875537
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/49896622875537
---
| 項目 | 詳細 |
| --- | --- |
| 変更内容 | Master APIとピボットで使用するアクティビティデータを、マイダッシュボード、AppsFlyer MCP、AI Assistant、Agentsで既に使用しているデータに統一します。これにより、どこで確認してもアクティビティ指標が一致するようになります。<br /><br />アクティビティデータの絞り込みやグループ化に使用する一部の値が変更されます。詳細は以下をご確認ください。<br /><br />大半のお客様は対応不要です。 |
| 適用日 | 2026年10月15日 |
| 対象者 | <ul><li>Master APIとピボットで、次のアクティビティ指標を分析するすべてのお客様：`activity_average_dau`、`activity_average_dau_mau_rate`、`activity_average_arpdau`、`activity_sessions`、`activity_revenue`、`activity_event_counter_[event_name]`、`activity_sales_in_usd_[event_name]`、`activity_average_unique_users_[event_name]`。</li></ul>注意：`activity_average_mau`は影響を受けません。<ul><li>コホート、LTV、リテンションなど、その他のデータの種類には変更はありません。アクティビティとこれらのデータを同じレポートに含める場合、他の種類のデータにも同じ変更が適用されるまで、一部の値、特にメディアソース / `pid`が一致しない場合があります。</li></ul> |
| 必要な対応 | この変更は自動的に適用されるため、大半のお客様は対応不要です。<br /><br />以下の値を使用してアクティビティレポートを絞り込み・グループ化している場合は、2026年10月15日以降に設定を見直してください。変更前の値では、結果が変わったり、結果が返されなくなったりする場合があります。 |
| 留意事項 | 以下の変更点をご確認ください。<ul><li><strong>更新後、指標の値にわずかな差が生じる場合があります。</strong>アクティビティデータを新しいデータパイプラインに移行するため、指標の値が多少変わることがあります。ユニークユーザー数、DAU、および関連指標では、最大3%の差が生じる可能性があります。これはデータパイプラインの変更に伴う想定内の変動であり、データのエラーではありません。</li><li>`attributed_touch_type`によるグループ化では、**「pre-install」と「preload」が「download」に統合されます**。 Master APIの`attributed_touch_type`を「pre-install」または「preload」で絞り込み・グループ化しても、個別の結果は返されなくなります。これらのトラフィックは「download」に含まれます。</li><li>**Null値が空文字列に置き換わります。** organic / Noneのメディアソース（Master APIでは`pid`、ピボットではメディアソース）も、空文字列として返されるようになります。</li><li>**メディアソース名が2種類変更されます。**`facebook`は`Facebook Ads`に、`twitter`と`twitter_int`は`Twitter`になります。その他のメディアソース名は変わりません。</li><li>**フィールドの新しい切り詰め上限が適用されます。**<ul><li>`ad_id`（250文字）</li><li>`ad_name`（256文字）</li><li>`event_name`（100文字）</li><li>`app_version`（64文字）</li><li>`agency`（32文字）</li><li>`keywords`（90文字）</li><li>`install_app_store`（50文字）</li><li>`os_version`（20文字）</li></ul></li></ul>この移行により、アクティビティデータは、より新しく拡張性の高い基盤へ移ります。信頼性とパフォーマンスが向上し、今後の製品改善にも対応できるようになります。 |