---
title: リターゲティングの二重計測の仕組み
metadata:
  keywords:
    - Advertisers
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Ad Networks
  created_at: '2020-12-13T07:35:18Z'
  edited_at: '2026-11-10T19:10:17Z'
  id: 360016371077
  locale: ja
  section: Retargeting attribution
  section_id: 6551326229265
  url: https://support.appsflyer.com/hc/ja/articles/360016371077
---
> **概要：** リターゲティングキャンペーンのリエンゲージメント期間中の成果を評価できるよう、アプリ内イベントとセッションは、ユーザー獲得（UA）とリターゲティングの双方の媒体にアトリビューションされます。これを二重計測と呼びます。

<Image align="center" alt="" src="https://files.readme.io/fce514999471aa7bfced06fa0e1c7d6fa7363a8d30119bd20d0b5d7e56eb1f7d-9479192551825.png" />

<div id="overview" />

## 概要

リターゲティングキャンペーンの二重計測とは、初回インストールにつながった媒体と、リエンゲージメントまたはリアトリビューションにつながった媒体の両方に、アプリ内イベントをアトリビューションすることです。

二重計測の適用条件は、リエンゲージメントとリアトリビューションで異なります。

* **リエンゲージメント：** すべてのリエンゲージメントで二重計測が適用されます。
* **リアトリビューション：** 初回インストール基準モードのアプリで二重計測が適用されます。初回インストール基準モードでないアプリには、二重計測は適用されません。（初回インストール基準モードとは、再インストール後に発生したすべてのアプリ内イベントを、初回インストールにアトリビューションする方式です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#attributed-to-the-first-install">初回インストールへのアトリビューション</Anchor>をご覧ください。）既存のアプリを初回インストール基準モードに移行するには、AppsFlyerにお問い合わせいただくことをおすすめします。

上の図では、UAイベントはgreen\_networkにアトリビューションされます。このとき、イベントは1件生成されます。一方、ユーザーがblue\_networkのリターゲティング広告に接触した後は、イベントが2件生成されます。これらのイベントは、次のようにアトリビューションされます。

* blue\_networkは、リエンゲージメントにつながった媒体で、プライマリ（主なアトリビューション先）になります。
* green\_networkは、初回インストールにつながった媒体で、セカンダリ（副次的なアトリビューション先）になります。

以下の表は、リエンゲージメント期間の前・期間中・期間後で、アプリ内イベントのアトリビューションがどのように変わるかを示しています。表内の表記は、二重計測されたイベントを識別するためのローデータのフィールドを示しています。

* is\_primary\_attribution：trueの場合、その媒体がプライマリの媒体です。
* context（判別に使う情報）：以下のいずれかのフィールドを使用します。
  * ［推奨］**conversion\_type**：installまたはre-engagement。
  * is\_retargeting：trueの場合、リターゲティングキャンペーンに関するデータです。

<div id="attribution-relative-to-the-re-engagement-window" />

#### リエンゲージメント期間の前後と期間中のアトリビューション

| 媒体 | リエンゲージメント期間の前 | リエンゲージメント期間中 | リエンゲージメント期間の後 |
| --- | --- | --- | --- |
| ユーザー獲得 | プライマリ<br /><br />is\_primary\_attribution: True<br /><br />conversion\_type: install<br /><br />(is\_retargeting: False) | セカンダリ<br /><br />is\_primary\_attribution: False<br /><br />conversion\_type: re-engagement<br /><br />(is\_retargeting: False) | プライマリ<br /><br />is\_primary\_attribution: True<br /><br />conversion\_type: install<br /><br />(is\_retargeting: False) |
| リターゲティング | 該当なし | プライマリ<br /><br />is\_primary\_attribution: True<br /><br />conversion\_type: re-engagement<br /><br />(is\_retargeting: True) | 該当なし |

<div id="support-for-dashboard-view-types" />

## ダッシュボードの表示タイプへの適用

一部のダッシュボードとコホートレポートでは、「統合」「ユーザー獲得」「リターゲティング」の複数の表示タイプを選択できます。各表示タイプには、ローデータと同様のロジックが適用されます。

<Image align="center" alt="" src="https://files.readme.io/738bf91c1a12671b32b088993c43d4103498907a8bbe15821ddc53a0b071b876-32127949500305.png" />

<div id="data-filtering-by-view-type-using-the-conversion_type-field" />

#### conversion\_typeフィールドによる表示タイプ別のデータの絞り込み

<table><thead><tr><th>表示タイプ</th><th>conversion_type</th><th>is_primary</th><th>アトリビューション</th></tr></thead><tbody><tr><td rowspan="2">ユーザー獲得</td><td>install</td><td>TrueまたはFalse</td><td>UA媒体にアトリビューションされたUAイベント</td></tr><tr><td>re-engagement</td><td>False</td><td>UA媒体にアトリビューションされたリターゲティングイベント。</td></tr><tr><td>リターゲティング</td><td>re-engagementまたはre-attribution</td><td>True</td><td>リターゲティング媒体にアトリビューションされたリターゲティングイベント</td></tr><tr><td>統合</td><td>installまたはre-engagement</td><td>True</td><td>最後に接触した媒体にアトリビューションされたすべてのイベント</td></tr></tbody></table>

<div id="how-do-i-identify-double-attributed-retargeting-events-in-user-acquisition-in-app-reports" />

## ユーザー獲得のアプリ内イベントレポートで、二重計測されたリターゲティングイベントを識別するにはどうすればよいですか？

**UAのアプリ内イベントレポート**では、二重計測によって記録されたイベントを以下のように識別できます。

* is\_primary\_attributionフィールドは、プライマリとセカンダリの媒体を区別します。falseの場合、そのイベントはリターゲティングキャンペーンによってアトリビューションされ、UA媒体はセカンダリであることを示します。
* is\_retargetingフィールドは、常にfalseです。

リエンゲージメント期間中、リターゲティングのアプリ内イベントレポートの対応するレコードには、以下の値が設定されます。

* is\_primary\_attributionフィールドは、常にtrueです。
* is\_retargetingフィールドは、常にtrueです。
* リエンゲージメント期間外に発生したイベントについては、リターゲティングのアプリ内イベントレポートにレコード自体が作成されません。

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01J8FJW0TE4DV5BFHGARS4ERT6=%E6%A6%82%E8%A6%81 attribution-relative-to-the-reengagement-window=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93%E3%81%AE%E5%89%8D%E5%BE%8C%E3%81%A8%E6%9C%9F%E9%96%93%E4%B8%AD%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01J8FJW0TEJH716NXMM2RDN4J1=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E6%9C%9F%E9%96%93%E3%81%AE%E5%89%8D%E5%BE%8C%E3%81%A8%E6%9C%9F%E9%96%93%E4%B8%AD%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 support-for-dashboard-view-types=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%BF%E3%82%A4%E3%83%97%E3%81%B8%E3%81%AE%E9%81%A9%E7%94%A8 h_01J8FJW0TEDFGFPPYZEAREKY4Q=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%BF%E3%82%A4%E3%83%97%E3%81%B8%E3%81%AE%E9%81%A9%E7%94%A8 data-filtering-by-view-type-using-the-conversion_type-field=conversion_type%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E3%82%88%E3%82%8B%E8%A1%A8%E7%A4%BA%E3%82%BF%E3%82%A4%E3%83%97%E5%88%A5%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF h_01J8FJW0TETSV5X6D7NJ4EQHGC=conversion_type%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E3%82%88%E3%82%8B%E8%A1%A8%E7%A4%BA%E3%82%BF%E3%82%A4%E3%83%97%E5%88%A5%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF how-do-i-identify-doubleattributed-retargeting-events-in-user-acquisition-inapp-reports=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E4%BA%8C%E9%87%8D%E8%A8%88%E6%B8%AC%E3%81%95%E3%82%8C%E3%81%9F%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%92%E8%AD%98%E5%88%A5%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF%E3%81%A9%E3%81%86%E3%81%99%E3%82%8C%E3%81%B0%E3%82%88%E3%81%84%E3%81%A7%E3%81%99%E3%81%8B h_01J8FJW0TED4T9JN89PCRA3M9R=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E4%BA%8C%E9%87%8D%E8%A8%88%E6%B8%AC%E3%81%95%E3%82%8C%E3%81%9F%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%92%E8%AD%98%E5%88%A5%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF%E3%81%A9%E3%81%86%E3%81%99%E3%82%8C%E3%81%B0%E3%82%88%E3%81%84%E3%81%A7%E3%81%99%E3%81%8B" />
