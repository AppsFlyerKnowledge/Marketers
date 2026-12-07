---
title: お知らせ ｜ Amazon DSPの新しいEU同意ポリシーへの対応
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2026-04-12T09:11:36Z'
  edited_at: '2026-11-18T14:58:45Z'
  id: 45664244736529
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/45664244736529
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | Amazonは、デジタル市場法（DMA）への対応の一環として、Amazon AdsのEU同意ポリシーを更新します。 AppsFlyerもAmazonのポリシー要件に対応し、広告主がAmazon Adsのマーケティングチャネルを最大限に活用できるよう、必要な変更を行います。 |
| **適用日** | <ul><li>Amazonでの適用開始日：2026年6月30日</li><li>AppsFlyerでの対応開始日：2026年5月18日</li></ul> |
| **留意事項** | **対象の連携とお客様：**`amazondsp_int`のSRN連携でAmazon Adsと連携し、EU（英国とスイスを含む）で広告を配信しているアプリの、すべての広告主。<br /><br />**必要な対応：** EU、英国、スイスのユーザーのすべてのイベント（アプリ起動・アプリ内イベント）について、有効なDMA同意シグナルをAppsFlyerに送信してください。<br /><br />同意シグナルは、以下のいずれかの方法で送信できます。<ol><li>**手動の同意設定：** 手動で設定する同意配列で必須のフィールドは、`ad_user_data_enabled`のみです。 GoogleのDMA同意で必要な他のフィールドは、Amazonでは対象外です。</li><li>**TCFの同意：** CMPが生成したTCFの同意情報全体を送信し、同意済みベンダーのリストにAmazon AdsのベンダーID（`793`）を含めてください。</li><li>**GPP同意文字列：** AmazonはGPP同意文字列に対応していますが、AppsFlyerでは現時点で対応していません。</li></ol>**<span id="h_01KP0FAZ70YDRQ71TDRYFEG120"></span>関連記事**<ul><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/send-consent-for-dma-compliance">AppsFlyer SDKでDMAの同意を送信する方法</Anchor></li><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/s2s-events-api3-post">AppsFlyerのS2SでDMAの同意を送信する方法</Anchor>（`consent_data`を検索）</li></ul> |