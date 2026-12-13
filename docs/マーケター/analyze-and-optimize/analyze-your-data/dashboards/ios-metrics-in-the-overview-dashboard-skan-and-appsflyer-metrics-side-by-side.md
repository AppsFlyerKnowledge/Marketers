---
title: オーバービューダッシュボードのiOS指標 ｜ SKANとAppsFlyerの指標の並列表示
metadata:
  keywords:
    - Advertisers
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2021-08-02T07:18:18Z'
  edited_at: '2026-11-26T18:36:28Z'
  id: 4404976682257
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/4404976682257
---
> **概要**：オーバービューダッシュボードで、SKAdNetwork（SKAN）とAppsFlyerのアトリビューション方式の指標を並べて確認できます。キャンペーンの成果を判断するうえで、最も適した指標を提供する方式を見極め、分析とキャンペーンの最適化に活用します。

**オーバービューV2.0ダッシュボードでのアトリビューション指標の並列表示**

<Image align="center" alt="SBSDB.png" src="https://files.readme.io/550c465c329eac484d2b2e5a65c8f48831c350c3c4b967315e3b2059ab95a36d-4409263804049.png" />

<div id="finding-the-best-ios-14-campaign-performance-metrics" />

## iOS 14以降のキャンペーンの成果を適切に把握する指標の選択

iOS 14以降では、SKANと<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">AppsFlyer</Anchor>の両方のアトリビューション方式が、キャンペーンの成果指標を生成します。両者はアトリビューションの方法、仕様、制限事項が異なるため、指標に差異が生じることがよくあります。例えば、SKANには現在、Apple Ads（Search Ads）のキャンペーン指標が含まれますが、オウンドメディアの指標は含まれません。一方、AppsFlyerのSRNの指標には、同意していないユーザーのインストールは含まれません。また、SKANはインストール後の最初の1～3日間の成果を計測しますが、AppsFlyerは生涯価値（<Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV</Anchor>）を計測します。

並列表示では、両方式のデータを使ってキャンペーンの成果を確認できます。それぞれの指標を比較し、キャンペーンの実態を最も適切に表すものを判断します。

**データ共有の制限**：アドネットワークと代理店は、オーバービューダッシュボードのSKAN指標を利用できません。

<mark>ダッシュボードにSKAN指標が表示されない場合は、[テーブル設定](/docs/ios-metrics-in-the-overview-dashboard-skan-and-appsflyer-metrics-side-by-side#display-skan-metrics-in-the-table)を更新する必要があります。</mark>

並列表示では、キャンペーンの指標を詳しく分析できます。以下の観点でキャンペーンの成果指標を評価します。

* [精度](/docs/ios-metrics-in-the-overview-dashboard-skan-and-appsflyer-metrics-side-by-side#campaign-precision)：
  * キャンペーンが獲得したインストール数はどのくらいか？
  * SKANとAppsFlyerの指標が異なるのはなぜか？
* [有効性：](/docs/ios-metrics-in-the-overview-dashboard-skan-and-appsflyer-metrics-side-by-side#campaign-effectiveness)コンバージョンしたユーザー数とROIはどのくらいか？
* [効率性](/docs/ios-metrics-in-the-overview-dashboard-skan-and-appsflyer-metrics-side-by-side#campaign-efficiency)：キャンペーンのeCPIはどのくらいか？

この記事では、当社の市場に関する知見と観察に基づき、データを読み解いて、施策に活用できる知見を得る方法を紹介します。アプリごとにマーケティング環境が異なることを踏まえ、自社のアプリに当てはまるかを確認しながら活用してください。

**用語**

* **インストール**：
  * AppsFlyer：新規インストールとリアトリビューション
  * SKAN：新規インストールと再ダウンロード
* **実態を表す値（Actual）：** すべてのデータを網羅していなくても、データの実態を最も適切に表す指標を指します。
* **同意したユーザー：** パブリッシャーアプリと広告対象アプリの両方で<Anchor target="_blank" href="/marketers/ja/docs/about-att-and-skan#att-principles">ATTの許可</Anchor>を与えた、iOS 14以降のユーザー。

<div id="campaign-precision" />

<Accordion title="キャンペーン計測の精度">

| 疑問 | キャンペーンにアトリビューションされた、実態に近いインストール数はどのくらいか？ |
| --- | --- |
| 状況 | 方式間でインストール指標が異なります。それぞれの方式で計測できるインストールは一部であり、方式間で重複や差異が生じる場合があります。 |
| 対応方法 | <ul><li>キャンペーン単位で、両方式のインストール指標を比較します。</li><li>より多くのインストールをレポートする方式の指標を、より精度の高い値とみなします。ただし、その値がアトリビューションの100%を網羅しているとは限りません。</li></ul> |
| 例 | ![S2Sinstalls.png](https://files.readme.io/9599ef8ac37aa1bc0da46112c1a7d6b4c42f3ff82efda0d0e4b47b8bddc6b52a-4406110225425.png)<br /><br />表では、インストール数の多い方の方式が強調表示されています。これを、キャンペーンが獲得した実態に近いインストール数とみなします。 |
| ヒント | テーブルをスプレッドシートに取り込めば、どちらの指標が高いかを自動で判定できます。 @max関数と条件付き書式を使用して、インストール数が多い方式を特定します。 |

| 疑問 | SKANとAppsFlyerの指標が異なるのはなぜか？ |
| --- | --- |
| 状況 | インストール指標が異なります。 |
| 説明 | <ul><li>AppsFlyerは、さまざまなキャンペーンタイプとアトリビューション方法を対象とする<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">アトリビューションモデル</Anchor>に従ってインストールを判定します。一方、SKANは有料のアプリ間キャンペーンでのインストールを計測します。</li><li>AppsFlyerが記録するのは同意したユーザーのみであるため、通常、SRNキャンペーンのインストール指標は、AppsFlyerよりSKANの方が高くなります。</li><li>非SRNのネットワーク（クリックネットワーク）では、両方式の指標がより近い値になることがよくあります。</li></ul> |

</Accordion>

<div id="campaign-effectiveness" />

<Accordion title="キャンペーンの有効性">

| 疑問 | コンバージョンしたユーザー数とROIはどのくらいか？ |
| --- | --- |
| 分析の観点 | <ul><li>収益やコンバージョン率を求めるには、ユーザーの成果を一定期間にわたって計測する必要があります。</li><li>SKANの計測はインストール後12～72時間に制限されますが、AppsFlyerの計測期間には制限がありません（LTV）。</li><li>AppsFlyerのアトリビューションに含まれるのは、同意したユーザーの指標のみです。</li></ul> |
| 対応方法 | AppsFlyerのアトリビューション指標が、SKANでレポートされたユーザーも含む、ユーザー全体の実態を適切に表しているかを検討します。適切に表している場合は、その指標からROIやコンバージョン率などのキャンペーンの有効性を推定します。<br /><br />**コンバージョンしたユーザー数を求めるには：**<ol><li>AppsFlyerのイベント別のコンバージョン率を使用します。</li><li>「キャンペーン計測の精度」の説明に従って求めた、実態に近いユーザー数にコンバージョン率を掛けます。</li></ol>**キャンペーンの収益とROIを求めるには：**<ol><li>「キャンペーン計測の精度」の説明に従い、実態に近いユーザー数（a）を求めます。</li><li>AppsFlyerのアトリビューションで提供されるARPU（b）を使用します。</li><li>キャンペーンの収益を、a × bで計算します。</li><li>ダッシュボードに表示されるキャンペーンのコストを使用します。</li><li>ROI =（キャンペーン収益 - キャンペーンコスト）/（キャンペーンコスト × 100）</li></ol> |
| 例 | **ROIの計算**<br /><br />![SBSCost.png](https://files.readme.io/052c862e0a93c4e938f84b22e04e8b088bf50acbf047b821ca6cd20f5b9eae57-4409270882577.png)<br /><br />**キャンペーンaのROIの計算例：**<ol><li>想定ユーザー数：2000</li><li>ダッシュボードのARPU：$0.76</li><li>キャンペーン収益 = 2000 × $0.76 = $1520</li><li>キャンペーンコスト：$905.88</li><li>ROI =（$1520 - $905.88）/（$905.88 × 100）= 68%</li></ol> |
| ヒント | 自社のBI製品分析ツールを使い、同意したユーザーとアプリのユーザー全体の成果を比較します。結果が異なる場合は、その違いを考慮して、上記の計算を調整する必要があります。 |

</Accordion>

<div id="campaign-efficiency" />

<Accordion title="キャンペーンの効率性">

| 疑問 | 実態に近いキャンペーンのeCPIはどのくらいか？ |
| --- | --- |
| 状況 | eCPIなどのキャンペーンコストに関する指標は、ユーザー数の精度に左右されるため、実態を誤って捉えるおそれがあります。 |
| 対応方法 | <ol><li>「キャンペーン計測の精度」の説明に従い、実態に近いユーザー数（a）を求めます。</li><li>eCPI = コスト /（a）で計算します。</li></ol> |
| 例 | ![mceclip1.png](https://files.readme.io/98fc80d1e995ba8ef0cce267fa12f22d48a77d7e25db4add1108144c6de7136d-4406111715217.png)<ul><li>インストール数が多い方式の値を、実態に近いインストール数とみなします。</li><li>eCPIは、コスト / インストール数で計算します。</li></ul> |

</Accordion>

<div id="using-side-by-side" />

## 並列表示の使い方

<div id="principles" />

<Accordion title="基本事項">

* 両方のアトリビューション方式でレポートされたインストールが含まれます。
* キャンペーンに関する利用可能なデータがすべて表示され、フィルターで意図せず非表示にならないように、オーバービューV2.0で統合ビューを使用してください。
* SKANデータは、SKANダッシュボードで利用できるデータと同じです。
* 方式間の時間差によるデータの差異を抑えるため、ダッシュボードの日付範囲を以下のように設定します。
  * 期間の長さ：最低7日間
  * 終了日：
    * 当日より3～5日前。アクティビティ期間によって異なります。
    * Google Adsキャンペーンを実施している場合、開始日は当日より8日前に設定する必要があります。

</Accordion>

<div id="display-skan-metrics-in-the-table" />

<Accordion title="テーブルへのSKAN指標の表示">

**テーブルにSKAN指標を表示するには：**

1. ⚙（テーブル設定）をクリックします。   
   指標の選択画面が開きます。

   <Image align="center" alt="SelectSkan.png" src="https://files.readme.io/6b60fa8e2d10a1b61b1bfb4b7a968adb5ee16086d80c9cc8bc097b8e8ed77b51-4408473842833.png" />
2. 「**SKANアトリビューション**」をクリックします。
3. 「**SKANインストール数**」をクリックします。
4. 「**SKAN収益**」をクリックします。
5. ［任意］アプリ内イベントを追加・削除するには：
   1. アプリ内イベントを選択します。
   2. 必要なアプリ内イベントを追加・削除します。
6. 「**適用**」をクリックします。   
   選択した指標とアプリ内イベントが表示されます。

</Accordion>

<div id="timerelated-differences" />

<Accordion title="時間に関する違い">

<table><thead><tr><th>相違点</th><th>AppsFlyer</th><th>SKAN</th></tr></thead><tbody><tr><td>過去データ</td><td><p>利用可能。制限なし</p></td><td><p>利用可能。制限なし。 </p></td></tr><tr><td>タイムゾーン</td><td><p>アプリ固有のタイムゾーン</p></td><td>UTC </td></tr><tr><td>データの更新頻度 </td><td>継続的に更新され、遅延は最大60分</td><td><p>毎<span>日UTCの08:00までに更新されます。 </span></p><p><span>遅延時間はアクティビティ期間の長さによって異なります。デフォルト：2～5日。Google Adsのキャンペーンでは最大13日。</span></p></td></tr><tr><td>インストール日</td><td>インストールが発生した日 </td><td>ポストバックの到着時刻から算出します。 （1） </td></tr><tr><td>計測期間</td><td>制限なし。LTVベース</td><td><p>12～72時間のアクティビティ期間に制限されます。デフォルト = 24時間。</p></td></tr><tr><td>アトリビューションのルックバック期間</td><td><ul><li>広告主またはSRNが決定</li><li>クリックから起動まで：7日</li></ul></td><td><ul><li>Appleが決定</li><li>クリックからダウンロードまで：30日</li><li>ダウンロードから起動まで：60日</li></ul></td></tr><tr><td colspan="3"><p>注意事項</p><p>（1）Google Adsのデータは、最大13日遅れて更新されます。</p></td></tr></tbody></table>

</Accordion>

<div id="cost-clicks-and-impressions" />

<Accordion title="コスト、クリック数、インプレッション数">

アドネットワークがAppsFlyerに提供するコスト、クリック数、インプレッション数の指標は、両方式で共通です。これらの指標は、方式別には分かれていません。

コスト指標には、以下が適用されます。

* 1日6回、平均4時間ごとに更新されます。
* AppsFlyerが、キャンペーンに関連する最初のエンゲージメント（クリックまたはインプレッション）を記録すると、それ以降、そのエンゲージメントに関連するキャンペーンコストが表示されます。
* SKANのインストールはアプリの初回起動から72～120時間後にレポートされるため、インストールに紐づく数日前から、コスト指標が表示される場合があります。
* Google Adsのインストールでは、最大13日の遅延が生じる場合があります。

</Accordion>

<div id="data-scope-differences" />

<Accordion title="データの範囲の違い">

| 相違点 | AppsFlyer | SKAN |
| --- | --- | --- |
| プラットフォーム | すべて | iOS |
| アトリビューションタイプ | <ul><li>インストール</li><li>リエンゲージメント</li><li>リアトリビューション</li></ul> | <ul><li>インストール</li><li>再ダウンロード</li></ul> |
| 広告収益 | 利用可能 | <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#recording-ad-revenue">制限あり。メディエーションパートナーによって異なります</Anchor>。 |
| Apple Ads（Search Ads） | 利用可能 | SKANアトリビューションに対応 |
| オウンドメディア | 利用可能 | SKANアトリビューションの対象外 |
| Webからアプリへの誘導 | 利用可能 | SKAN 4のアトリビューションに対応 |
| 通貨 | アプリ固有の通貨 | USD |

</Accordion>

<div id="matching-considerations" />

<Accordion title="照合時の留意事項">

<table><thead><tr><th>留意事項</th><th>AppsFlyer</th><th>SKAN</th></tr></thead><tbody><tr><td>運用媒体の開示設定</td><td>対応</td><td><p>インストールを獲得したメディアソースにアトリビューションされます。代理店が、キャンペーン名の先頭に自社の<em><a href="/partners/ja/docs/getting-started-agency-onboarding" target="_blank">prt</a>を追加するよう、メディアソースに指示することもできます。</em>これにより、代理店経由のトラフィックを識別できます。</p></td></tr><tr><td>キャンペーン名の変更</td><td><ul><li>対応</li><li>アドネットワークが最後にレポートした名前が、そのキャンペーンIDに紐づくすべてのインストールのキャンペーン名になります。過去に記録されたインストールも含みます。 </li></ul></td><td><ul><li>非対応</li><li>ユーザーのインストール時にレポートされたキャンペーン名を使用します。この名前は、後から変わりません。そのため、1つのキャンペーンIDに複数の名前が紐づく場合があります。 </li></ul></td></tr><tr><td>対応するディメンション</td><td>制限なし</td><td><p><strong>利用可能</strong>：地域、広告、広告ID、チャネル、広告セット、サイトID。</p><p><strong>代理店：</strong>現在は非対応。</p><p>非対応のディメンションを選択すると、SKANデータはなしと表示されます。</p></td></tr><tr><td>SRNのインストール指標</td><td>同意したユーザーに制限されるため、AppsFlyerがレポートする指標は、SKANの指標やSRN自体が提供する指標より低くなることが想定されます。 </td><td>SKANにアトリビューションされたすべてのインストール。通常、AppsFlyerの指標より高い値です。 </td></tr><tr><td>非表示のSKANキャンペーン</td><td colspan="2"><p>ダッシュボードのテーブルには、表示できる行数の上限があります。残りの行は、<em>その他</em>の行にまとめられます。</p><p>内訳を確認するには、テーブル全体をスプレッドシートに出力します。 </p></td></tr></tbody></table>

</Accordion>

<div id="dimensions-available" />

<Accordion title="利用できるディメンション">

並列表示では、以下のディメンションを利用できます。

* メディアソース
* キャンペーン名
* キャンペーンID
* 日付
* アトリビューションタイプ

</Accordion>

<div data-zendesk-anchors="finding-the-best-ios-14-campaign-performance-metrics=ios-14%E4%BB%A5%E9%99%8D%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E6%88%90%E6%9E%9C%E3%82%92%E9%81%A9%E5%88%87%E3%81%AB%E6%8A%8A%E6%8F%A1%E3%81%99%E3%82%8B%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%B8%E6%8A%9E h_01HYAQAR84BP9MRRXP7BPPDJ4N=ios-14%E4%BB%A5%E9%99%8D%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E6%88%90%E6%9E%9C%E3%82%92%E9%81%A9%E5%88%87%E3%81%AB%E6%8A%8A%E6%8F%A1%E3%81%99%E3%82%8B%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%B8%E6%8A%9E h_01HYAQAR856G6VARSH746SJB5Z=campaign-precision h_01HYAQAR856JT2JX28SE3QY7VZ=campaign-effectiveness h_01HYAQAR85GZN1RZYNV2MV7DAP=campaign-efficiency using-sidebyside=%E4%B8%A6%E5%88%97%E8%A1%A8%E7%A4%BA%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9 h_01HYAQAR85FY6K8R574GWFQW91=%E4%B8%A6%E5%88%97%E8%A1%A8%E7%A4%BA%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9 h_01HYAQAR85Z09SXSE8JGTG5AMF=principles h_01HYAQAR85V6CD29T9AY9XYX0Z=display-skan-metrics-in-the-table h_01HYAQAR85QSTB8QZPGMEV6MR9=timerelated-differences h_01HYAQAR85A03KNAHC5TEAZAZK=cost-clicks-and-impressions h_01HYAQAR85SPYQKDFP3CRGW5FN=data-scope-differences h_01HYAQAR85FSAXQ25X16N6XQEW=matching-considerations h_01HYAQAR85XF7CEG6F7PC44F1C=dimensions-available" />
