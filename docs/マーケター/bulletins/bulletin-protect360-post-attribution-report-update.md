---
title: お知らせ ｜ Protect360のポストアトリビューションレポートの更新
metadata:
  keywords:
    - Pull API
    - Advertisers
    - Protect360
    - Raw Data
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2020-11-25T11:39:55Z'
  edited_at: '2026-11-18T14:58:25Z'
  id: 360015900018
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/360015900018
---
| **変更内容** | Protect360のポストアトリビューションレポートに、ハイジャックされたインストールやアプリ内イベントの、正当な貢献メディアソースが表示されるようになります。これは、本来アトリビューションされるべきだった貢献メディアソースを意味します。 |
| --- | --- |
| **適用日** | 2020年11月23日 |
| **対象** | 以下の方法で取得する、Protect360のポストアトリビューションのローデータレポート：<ul><li>データ出力（ダウンロード）のローデータレポート</li><li>Pull APIのローデータレポート</li></ul> |
| **変更点** | <ul><li>これまでのポストアトリビューションレポートでは、正当な貢献メディアソースは表示されていませんでした。 **contributor[1-3]** と**organic**の各フィールドには貢献メディアソースが表示されていましたが、どれが本来アトリビューションされるべきだったかは判別できませんでした。</li><li>2020年11月23日以降、**rejected\_reason\_value**フィールドに、**contributor[1-3]** または**organic**が表示されます。<ul><li>Data Lockerでは、該当するフィールドは**validation\_reason\_value**です。</li></ul></li><li>広告主は**contributor[1-3]** フィールドを確認し、本来アトリビューションされるべきメディアソースを特定して、請求照合に活用できます。<ul><li>レポートに貢献フィールドが表示されない場合は、**データ出力**ページで追加できます。</li></ul></li></ul> |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports#postattribution-reports">ポストアトリビューションレポート</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports#pull-api">Pull APIレポート</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary#protect360::440536f1">Rejected\_reason\_value</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary#attribution::f1c497c7">Contributor[1-3]</Anchor>
> * AppsFlyerの最新情報

<div data-zendesk-anchors="h_01HDPEGXJSMW6Q9DXA89AZ20T6=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
