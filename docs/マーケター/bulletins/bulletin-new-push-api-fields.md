---
title: お知らせ ｜ Push APIに新しいフィールドを追加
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
  created_at: '2023-11-15T10:46:08Z'
  edited_at: '2026-11-18T14:58:16Z'
  id: 20161752179601
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/20161752179601
---
| **変更内容** | Push APIに3つの新しいフィールドが追加されました。追加されたフィールド：<ul><li>engagement\_type</li><li>event\_type</li><li>store\_product\_page（Androidで新たに対応）</li></ul>**<span id="engagement_type"></span>engagement\_type**<br /><br />このパラメータは、preload、click\_to\_download、click\_to\_app、engaged\_click、engaged\_view、view、listeningの値を返します。報告されていない場合は空になります。<br /><br />新しいエンゲージメントタイプの詳細は、<Anchor target="_blank" href="/marketers/ja/docs/bulletin-engagement-types">こちら</Anchor>を参照してください。<br /><br />**<span id="event_type"></span>event\_type**<br /><br />このパラメータは、install、organic-install、install-in-app-event、organic-install-in-app-event、re-engagement、re-engagement-in-app-event、re-attribution、reinstall、organic-reinstall、re-attribution-in-app-event、skad-installs、skad-re-downloads、skad-in-app-events、skad-postbacks、skad-postbacks-copyの値を返します。<br /><br />**<span id="store_product_page"></span>store\_product\_page**<br /><br />このパラメータは、現在のiOSの値に準拠します。<br /><br />詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary#attribution::4c11e393">こちら</Anchor>を参照してください。<br /><br /><br /><br />**<span id="h_01HHEP7BBXF30VEK3XCSSK9GEE"></span>注意**<br />**custom\_data**フィールドは、フィールド名と値の間にコロンを含む形式に変更されました。 |
| --- | --- |
| **適用日** | 2024年1月17日 |
| **影響を受ける対象** | <Anchor target="_blank" href="/marketers/ja/docs/push-api-streaming-raw-data">Push API</Anchor>を使用する広告主と代理店。 |

<div data-zendesk-anchors="h_01HF9A6PNHDEQR9GVVW49ADB1E=engagement_type h_01HF9A6TA5Y3D485BFJ5FF42H6=event_type h_01HF9A6XV28CYDEPAZ352VY44K=store_product_page" />
