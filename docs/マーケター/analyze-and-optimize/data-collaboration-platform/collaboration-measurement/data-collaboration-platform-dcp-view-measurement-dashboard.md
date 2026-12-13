---
title: データコラボレーションプラットフォーム（DCP） ｜ 計測ダッシュボードの確認
metadata:
  keywords:
    - Marketers
    - Data Management
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Data Management
  created_at: '2025-04-03T11:06:11Z'
  edited_at: '2026-11-18T15:01:47Z'
  id: 34052274677905
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/34052274677905
---
> **概要：** グラフや表を使用して、共同キャンペーンのパフォーマンスと時系列の傾向を分析します。

計測ダッシュボードで、キャンペーンのパフォーマンスを確認・分析できます。 パフォーマンスのKPI、時系列の傾向、インプレッション、クリック、収益などの指標が表示されます。

<div id="the-measurement-dashboard" />

## 計測ダッシュボード

<Image align="center" alt="" src="https://files.readme.io/a69a72f87bbe6290548e52dea810d774ad09618ec1540bfb00db42e62d52f382-44443401136017.png" />

ダッシュボードには、次の要素があります。

<div id="a-filter-bar" />

<Accordion title="A ：計測パネル">

ダッシュボードパネル（**B**）に表示する計測を選択します。ライブダッシュボード、または設定済みの過去データのダッシュボードのいずれかを表示できます。ライブダッシュボードと過去データのダッシュボードについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-run-and-manage-measurement#about-measurement-run-modes">「計測の実行モードについて」</Anchor>を参照してください。

</Accordion>

<div id="h_01KJWV7PG61YPCBMG2X3NGZN96" />

<Accordion title="B ：ダッシュボードパネル">

計測パネル（**A**）で選択したダッシュボードを表示します。このパネルで、ダッシュボードの編集、複製、再実行、連携相手との共有ができます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-run-and-manage-measurement#計測の管理">計測の管理</Anchor>を参照してください。

</Accordion>

<div id="h_01KJWTTFECN74QDZ7GB2JCA9F5" />

<Accordion title="C ：フィルターバー">

アトリビューションの日付範囲と、表示するデータのフィルターを選択します。

**アトリビューションの日付範囲**

アトリビューションが発生した日付。

**フィルター**

デフォルトで利用できるフィルター：

* メディアソース
* キャンペーン

</Accordion>

<div id="b-kpi-headline-metrics" />

<Accordion title="D ：主要KPI指標">

<table><thead><tr><th>指標</th><th>選択した期間における内容</th></tr></thead><tbody><tr><td colspan="2"><strong>キャンペーンファネル</strong></td></tr><tr><td>インプレッション</td><td>ユーザーに広告が表示された合計回数。</td></tr><tr><td>クリック</td><td>広告がクリックされた合計回数。</td></tr><tr><td>非オーガニックコンバージョン</td><td>通常、クリックやインプレッションによるエンゲージメントの後に、非オーガニックのメディアソースに紐付けられた新しいコンバージョン。</td></tr><tr><td>クリック率</td><td>クリック数 / インプレッション数で算出します。</td></tr><tr><td>コンバージョン率</td><td>コンバージョン数 / クリック数で算出します。</td></tr><tr><td colspan="2"><strong>コンバージョン / 商品 / 収益</strong></td></tr><tr><td>非オーガニックコンバージョン</td><td>通常、クリックやインプレッションによるエンゲージメントの後に、非オーガニックのメディアソースに紐付けられた新しいコンバージョン。</td></tr><tr><td>オーガニックコンバージョン</td><td>事前にメディアソースとのエンゲージメントがなかったユーザーによる新しいコンバージョン。</td></tr><tr><td>コンバージョン総数</td><td>選択した期間における、オーガニックと非オーガニックの新しいコンバージョンの合計。コンバージョン総数 = 非オーガニックコンバージョン数 + オーガニックコンバージョン数。</td></tr><tr><td>商品</td><td>コンバージョンイベントに関連する商品の総数。非オーガニック、オーガニック、合計に分けて表示します。</td></tr><tr><td>収益</td><td>コンバージョンイベントによって発生したイベント収益の合計。非オーガニック、オーガニック、合計に分けて表示します。</td></tr><tr><td colspan="2"><strong>コスト指標</strong></td></tr><tr><td>コスト</td><td>メディアソース、キャンペーン、地域ごとに集計した日次の広告費。通貨記号付きで表示します。</td></tr><tr><td>ROAS</td><td>アトリビューションされた収益をコストで割った値。アトリビューションされた収益 / コストで算出します。</td></tr><tr><td>CPC</td><td>クリック単価。広告費 / クリック数で算出します。通貨記号付きで表示します。</td></tr><tr><td>CPM</td><td>1,000インプレッションあたりのコスト。広告費 / インプレッション数 × 1,000で算出します。通貨記号付きで表示します。</td></tr><tr><td>CPA</td><td>アクション単価。広告費 / アトリビューションされたコンバージョン数で算出します。通貨記号付きで表示します。</td></tr></tbody></table>

</Accordion>

<div id="c-view-charts" />

<Accordion title="E ：グラフ表示">

<div id="performance-comparison-charts" />

### **パフォーマンス比較グラフ**

<Image align="center" alt="" src="https://files.readme.io/85949b56375db9d94ff749159f25d75cb01deee1c2499cbdc497cdfd42a24976-34052274670097.png" />

**表示設定**

（a）ディメンションと指標。

<div id="trend-over-time-comparison" />

### **時系列の推移の比較**

<Image align="center" alt="" src="https://files.readme.io/703f0a9ce0a54399a5d36f29119ab99b5f6b2d975781fb9ec4fbb9558af8d761-34052246603665.png" />

**表示設定**：

（a）ディメンションと指標。

（b）表示するディメンション：フィルターバーで必要に応じて選択します。

</Accordion>

<div id="d-impression-and-clicks-chart" />

<Accordion title="F ：インプレッションとクリックのグラフ">

クリックとインプレッションの時系列の推移を比較します。

</Accordion>

<div id="e-campaign-performance-table" />

<Accordion title="G ：キャンペーンパフォーマンスの表">

各メディアソースのKPI指標を表に表示します。

</Accordion>

<div data-zendesk-anchors="the-measurement-dashboard=%E8%A8%88%E6%B8%AC%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01JQXNG58SQR32CZXQR5RZK3V9=%E8%A8%88%E6%B8%AC%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01JQXNG58SRY4FP8EP2F50KK1Q=a-filter-bar h_01JQXNG58SG2JF5J39RDKF8ZM8=b-kpi-headline-metrics h_01JQXNG58S23E1PKFVQEBVFVJ0=c-view-charts performance-comparison-charts=%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E6%AF%94%E8%BC%83%E3%82%B0%E3%83%A9%E3%83%95 h_01JQXNV0RXS8R5VFGG9VJX547R=%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E6%AF%94%E8%BC%83%E3%82%B0%E3%83%A9%E3%83%95 trend-over-time-comparison=%E6%99%82%E7%B3%BB%E5%88%97%E3%81%AE%E6%8E%A8%E7%A7%BB%E3%81%AE%E6%AF%94%E8%BC%83 h_01JQXNV749GCD6M7TM4CVVDWN7=%E6%99%82%E7%B3%BB%E5%88%97%E3%81%AE%E6%8E%A8%E7%A7%BB%E3%81%AE%E6%AF%94%E8%BC%83 h_01JQXNG58SWYQFYQ1EANYXE1XF=d-impression-and-clicks-chart h_01JQXNG58S3J48SQZDQMVJZAPS=e-campaign-performance-table" />
