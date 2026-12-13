---
title: お知らせ ｜ Apple Adsのすべてのアトリビューション申告にタイムスタンプを追加
metadata:
  keywords:
    - apple ads
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-08-26T09:02:50Z'
  edited_at: '2026-11-18T14:56:04Z'
  id: 50216486847249
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/50216486847249
---
| 項目 | 詳細 |
| --- | --- |
| 変更内容 | 2026年9月1日以降、以下の変更が適用されます。<ul><li>AppleのAdServices APIでは、これまでタイムスタンプが含まれていなかったものも含め、iOSのすべてのアトリビューション申告にエンゲージメントのタイムスタンプが追加されます。 AppsFlyerはこのタイムスタンプを使用し、設定されたルックバック期間とラストタッチアトリビューションのルールを各申告に適用します。</li><li>年齢や性別でターゲティングする広告グループでは、Appleが返すアトリビューションのペイロードがfalseとなり、AppsFlyerでこれらのエンゲージメントをApple Adsにアトリビューションできなくなります。</li></ul> |
| 適用日 | 2026年9月1日 |
| 留意事項 | <ul><li>大半のApple Adsキャンペーンでは、従来のデフォルト期間ではなく、広告主が設定したルックバック期間に基づいてエンゲージメントを評価するため、アトリビューションの精度が向上します。これまでタイムスタンプなしでアトリビューションが申告されていた、同意していないユーザーのエンゲージメントも対象です。</li><li>一方、年齢や性別でターゲティングする広告グループでは、アトリビューションのペイロードがfalseとなります。これらの広告グループのエンゲージメントについては、Apple Adsがアトリビューションを申告しないため、Apple Adsにアトリビューションできません。</li></ul> |
| 必要な対応 | 対応は不要です。この変更は、Apple Ads連携に自動的に反映されます。年齢や性別でターゲティングする広告グループを運用している場合は、9月1日以降にApple Adsのレポートを確認し、アトリビューションされたコンバージョン数への影響を把握してください。 |

<div id="see-also" />

#### 関連記事

* <Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup">Apple Ads連携の設定</Anchor>

<div data-zendesk-anchors="h_01M0YZSHS593T92XC58PR1FXYY=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
