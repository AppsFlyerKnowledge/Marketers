---
title: お知らせ ｜ Push APIのSKANアトリビューションメッセージに新しいフィールドを追加
metadata:
  keywords:
    - Developers
    - SKAD
    - Marketers
    - SKAdNetwork (SKAN)
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2022-04-03T09:15:05Z'
  edited_at: '2026-11-18T14:58:08Z'
  id: 5203225179153
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/5203225179153
---
| **告知日** | 2022年4月3日 |
| --- | --- |
| **変更内容**<br /><br />**![Information_icon.png](https://files.readme.io/cc1ff74668360a2be64ec90db8f771d751b0a95847ecaee582c2e31c60e310cf-20445036062993.png)** | Push APIの<Anchor target="_blank" href="/marketers/ja/docs/push-api-streaming-raw-data#skan-attribution-messages">SKANアトリビューションメッセージ</Anchor>で、以下のフィールドを利用できるようになります。<ul><li>**af\_attributionフラグ：** SSOT（Single Source of Truth）が有効な場合、**true**は、AppsFlyerとSKANの両方でインストールがアトリビューションされたことを示します。 **false**は、AppsFlyerではインストールがアトリビューションされていないことを示します。 **null**は、コンバージョン値がnullであることを示します。</li><li>**measurement\_window**</li><li>**interval**</li></ul>デコード済みイベントレポートで<Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports#fields-available-in-decoded-event-reports">取得できるすべてのフィールド</Anchor>を参照してください。 |