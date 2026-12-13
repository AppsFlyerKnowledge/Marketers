---
title: キャンペーン名の変更
metadata:
  keywords:
    - Aggregated Data
    - Agencies
    - Ad Networks
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
    - Agencies
    - Ad Networks
  created_at: '2023-03-26T10:56:19Z'
  edited_at: '2026-11-26T18:53:09Z'
  id: 14038324952465
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/14038324952465
---
> **概要：** 同じデータが重複して表示されないように、キャンペーン名を変更する方法を説明します。

<div id="campaign-name-changes" />

## キャンペーン名の変更

キャンペーン名を変更すると、ダッシュボードやレポートの**集計データ**の表示に影響します。 AppsFlyerでは、キャンペーンIDをキーとしてキャンペーンを表示します。同じキャンペーンIDに複数の名前が紐付いている場合は、最後に報告された名前でデータを表示します。

* この記事では**キャンペーン**名の変更について説明していますが、広告セット名や広告名の変更にも同じルールが適用されます。
* 名前の変更は、インストール、アプリ内イベント、コスト、収益など、そのキャンペーンに関連するすべてのデータの表示に影響します。
* 大半のアドネットワークはキャンペーン名の変更に対応していますが、一部は対応していません。未対応の場合は、同じデータが複数の行に重複して表示されることがあります。
* ローデータは、名前の変更による影響を受けません。

以下の表に、キャンペーン名の変更に対応するダッシュボードとレポートを示します。

| ダッシュボード / レポート | キャンペーン名の変更への対応 |
| --- | --- |
| オーバービューダッシュボード | 対応（CTVビューを除く） |
| アクティビティダッシュボード | 対応 |
| コホートダッシュボード | 対応 |
| Cohort API | 対応 |
| Pull API | Pull API V5以前では未対応 |
| ピボットダッシュボード | 未対応 |
| カスタムダッシュボード | 未対応 |
| リテンションダッシュボード | 未対応 |
| イベントダッシュボード | 未対応 |
| Protect360ダッシュボード | 未対応 |
| コストETL | 対応 |
| SKANオーバービューダッシュボード | 未対応 |

<div id="example" />

> 📄 **例**
>
> * 1月1日に、**example\_a1**というキャンペーンの配信を開始しました。
> * 1月2日に、キャンペーン名を**example\_a1**から**example\_a2**に変更しました。
>
> #### <span id="example-campaign-data"></span>キャンペーンデータの例
>
>
>
> | 日付 | キャンペーン名 | キャンペーンID | インストール数 | 広告費 |
> | --- | --- | --- | --- | --- |
> | 1月1日 | example\_a1 | 123 | 100 | $100 |
> | 1月2日 | example\_a2 | 123 | 200 | $200 |
>
>
>
> #### <span id="overview-dashboard-display"></span>オーバービューダッシュボードでの表示
>
>
>
> <table><tbody><tr><th><p><span>キャンペーン</span></p></th><th><p><span>キャンペーンID</span></p></th><th><p><span>インストール数</span></p></th><th><p><span>広告費</span></p></th></tr><tr><td><p><span>example_a2</span></p></td><td><p><span>123</span></p></td><td><p><span>300</span></p></td><td><p><span>$300</span></p></td></tr><tr><td colspan="4"><p>結果：データは最新のキャンペーン名の下に表示されます。</p></td></tr></tbody></table>

<div id="best-practice" />

### 推奨事項

* 大半のアドネットワークはキャンペーン名の変更に対応していますが、一部は対応していません。未対応の場合は、同じデータが複数の行に重複して表示されることがあります。このような表示の問題を避けるため、キャンペーンごとに一意のキャンペーンIDを割り当ててください。
* 異なるキャンペーンIDに同じキャンペーン名を使用しないでください。
* 異なる広告IDに同じ広告名を使用しないでください。

<div data-zendesk-anchors="rollout-details=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HW896QQ2T4J0N5PDY6YFTJ49=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HW896QQ34YVGF6P212ZHAQHG=%E4%BE%8B example-campaign-data=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BE%8B h_01HW896QQ3G07XM06HR2CRXA3G=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BE%8B overview-dashboard-display-before-the-behavior-change=%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%93%E3%83%A5%E3%83%BC%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E8%A1%A8%E7%A4%BA h_01HW896QQ3J9NE9GZRKKAPX46B=%E3%82%AA%E3%83%BC%E3%83%90%E3%83%BC%E3%83%93%E3%83%A5%E3%83%BC%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E8%A1%A8%E7%A4%BA best-practice=%E6%8E%A8%E5%A5%A8%E4%BA%8B%E9%A0%85 h_01HW896QQ4RAQ51GPD17YYZBJF=%E6%8E%A8%E5%A5%A8%E4%BA%8B%E9%A0%85" />
