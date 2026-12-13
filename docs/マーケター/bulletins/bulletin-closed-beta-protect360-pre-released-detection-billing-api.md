---
title: お知らせ ｜ ［クローズドBeta機能］Protect360の未公開ロジックによる検出（Billing API）
metadata:
  keywords:
    - Marketers
    - Protect360
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2024-08-05T16:11:54Z'
  edited_at: '2026-11-18T14:56:09Z'
  id: 27286254350481
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/27286254350481
---
| **変更内容** | Protect360に、本番導入前の検出ロジックによる検出結果を反映する機能が追加されました。この追加の検出分は、AppsFlyerの契約プランの利用量から差し引かれます。契約プランの利用量として計上すべきではない、不正なコンバージョンに該当するためです。 |
| --- | --- |
| **リリース日［Beta機能］** | 2024年7月 |
| **留意事項** | <ul><li>未公開ロジックによる検出データは、**アカウント管理** -> **利用状況レポート** -> **コンバージョンソース** -> <strong>未公開ロジックによる検出（Pre-released detection）</strong>で確認できます。</li><li>検出データは、非オーガニックコンバージョンとオーガニックコンバージョンに分けて集計されます。</li><li>検出データは日次で更新されます。ただし、最終的な集計結果が提供されるのは翌月10日です。</li><li>検出ロジックがまだ本番導入されていないため、この検出結果はパートナーには反映されず、パートナーとの請求照合には使用できません。</li><li>2024年7月1日以降の検出数を確認できます。</li></ul> |
| **影響** | 未公開ロジックによる検出結果は、利用状況レポートで確認できます。検出された不正の分が契約プランの利用量から差し引かれるため、コストを削減できます。<br /><br />これらの検出結果は、AppsFlyerの契約プランの利用量から追加で差し引くコンバージョンを表します。 |
| **補足情報** | 以下のスクリーンショットに、利用状況レポートでのフィルターとデータ表示の例を示します。<br /><br />**利用状況レポート：フィルターの場所。**<br /><br />![Usage_protect1.jpg](https://files.readme.io/efdbb5f45e800a762c7c1acca6798845b70c81ce79330123fef90a1909b51b61-27361610892561.jpg)<br /><br />**<span id="billable-report-filtered-to-show-only-deduction-due-to-protect360-prereleased-detection-therefore-in-minus"></span>課金対象のレポート：Protect360の未公開ロジックによる検出に伴う控除分のみを表示するよう絞り込んだ状態です。そのため、値はマイナスになります。**<br /><br />![Usage_protect2.jpg](https://files.readme.io/0f5a8caef0d223878f8aee8bcc409313ec69cdef517f91cc0fe68ab8dc0abe16-27361550181905.jpg)<br /><br />**<span id="pie-chart-reflecting-the-total-billable-conversions-breakdown-after-the-deduction-of-the-prereleased-detection"></span>未公開ロジックによる検出分を差し引いた後の、課金対象コンバージョン総数の内訳を示す円グラフ。**<br /><br />![Usage_protect3.jpg](https://files.readme.io/4c327a495a21a16f7b03e6aaa216e79601b8ab31c29a9e1abf48381d345e6bc4-27361610894225.jpg) |

<div data-zendesk-anchors="h_01J4RBNWQ8B4XZA5CW9AX1F5C2=billable-report-filtered-to-show-only-deduction-due-to-protect360-prereleased-detection-therefore-in-minus h_01J4RBQWNBFDFZRSFHSBVDS89S=pie-chart-reflecting-the-total-billable-conversions-breakdown-after-the-deduction-of-the-prereleased-detection" />
