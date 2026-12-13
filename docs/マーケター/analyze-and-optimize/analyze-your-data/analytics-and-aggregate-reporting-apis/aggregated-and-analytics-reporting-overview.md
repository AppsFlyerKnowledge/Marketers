---
title: 集計・分析レポートの概要
metadata:
  keywords:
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
  created_at: '2020-02-04T09:38:14Z'
  edited_at: '2026-11-26T18:53:04Z'
  id: 360005437257
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/360005437257
---
> **At a glance:** 利用可能なアトリビューションの集計・分析レポート、ツール、APIについて説明し、それぞれの違いを比較します。

<div id="aggregated-and-analytics-performance-reporting-overview" />

## パフォーマンスの集計・分析レポートの概要

AppsFlyerの集計分析ツールは、広告主がアプリ、キャンペーン、ユーザーのパフォーマンスを評価するための指標を提供します。

ツールによってデータの表示方法が異なります。キャンペーンのライフタイムバリュー（LTV）指標を表示するツールもあれば、コホートのようにユーザーのエンゲージメントの推移を分析するツールもあります。

この記事では、AppsFlyerから出力できるデータを扱うツールについて説明します。以下の比較表で、各ツールの主な機能と違いを確認してください。

<Accordion title="レポート取得方法の比較">

以下の表に、集計データを取得するための各種レポート取得方法とダッシュボードを示します。

[**比較表をCSVファイルでダウンロード**](https://docs.google.com/spreadsheets/d/e/2PACX-1vSICicxcvD0996RT59fTLDJvdGUKxqPqr47f5SMD8BmsbZtrWIoxRxJEo7tAXTBBmnIbiH097VtK6L9/pub?output=xlsx)**すると、各レポート取得方法を比較する際に役立つ、仕様や制限事項に関する追加の項目を確認できます。**

ダウンロードできるCSVファイルには、次の仕様項目が追加されています。

* <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support">データの反映時間</Anchor>：イベントが発生してから、該当する方法でデータを取得できるようになるまでの時間。
* <Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV / アクティビティ</Anchor>：データがLTVベースか、アクティビティベースか。
* <Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティング</Anchor>：リエンゲージメントとリアトリビューションのデータが表示されるか。
* <Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#attributed-to-the-first-install">再インストール後のイベントの初回インストールへの紐付け</Anchor>：再インストール後のイベントを、元のインストールに紐付けられるか。
* <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#date-and-timezone-principles">タイムゾーン</Anchor>：データの表示にUTCとアプリで選択したタイムゾーンのどちらを使用するか。
* <Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#unattributed-organic-inapps">未アトリビューションのイベント</Anchor>：再インストール後にアトリビューションされなかったイベントが表示されるか。
* <Anchor target="_blank" href="/marketers/ja/docs/campaign-name-changes?">キャンペーン名の変更</Anchor>：データの表示が重複することなくキャンペーン名を変更できるか。

| レポート取得方法 | 説明 |
| --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor>  <br />（プレミアム機能） | LTV、アクティビティ、リテンション、コホート、Protect360のキャンペーンパフォーマンスKPIから選択したものを、APIでCSVまたはJSON形式で取得します。 |
| <Anchor target="_blank" href="/marketers/ja/docs/pull-api-aggregate-data">Pull API ｜ 集計レポート</Anchor> | インストール、リエンゲージメント、リアトリビューションしたユーザーのライフタイムバリュー（LTV）をCSVファイルで取得します。 UAデータとリターゲティングデータは別々で、統合するオプションはありません。 |
| <Anchor target="_blank" href="/marketers/ja/docs/aggregated-data-export-page">データ出力ページ ｜ 集計レポート</Anchor> | インストール、リエンゲージメント、リアトリビューションしたユーザーのライフタイムバリュー（LTV）をCSVファイルで取得します。 UAデータとリターゲティングデータは別々で、統合するオプションはありません。 |
| <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKANオーバービュー</Anchor> | iOSのSKANポストバックで報告される指標と、ユーザーの初期計測期間中の追加データ。 |
| <Anchor target="_blank" href="/marketers/ja/docs/skan-aggregated-performance-report-api">SKAN集計データAPI</Anchor> | iOSのSKANポストバックで報告される指標と、ユーザーの初期計測期間中の追加データ。 |
| <Anchor target="_blank" href="/marketers/ja/docs/protect360-dashboard">Protect360ダッシュボード</Anchor> | 不正なトラフィックに関する指標とインサイト。  <br />インストールはLTVベース、アプリ内イベントはアクティビティベースのデータです。 |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホートダッシュボード</Anchor> | インストール後の日数ごとに、コホート別の各種LTVユーザー指標を表示します。 |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-api">Cohort API</Anchor>  <br />（プレミアム機能） | インストール後の日数ごとに、コホート別の各種LTVユーザー指標を取得します。コンバージョンから365日以内のユーザーについて、event\_date別のイベント単位のアクティビティも含みます。 |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-analytics-via-data-locker">コホートData Locker</Anchor>  <br />（プレミアム機能） | インストール後の日数ごとに、コホート別の各種LTVユーザー指標を取得します。コンバージョンから1,095日以内のユーザーについて、event\_date別のイベント単位のアクティビティも含みます。 |
| <Anchor target="_blank" href="/marketers/ja/docs/advanced-aggregated-reports-in-data-locker">アドバンス集計レポート</Anchor>  <br />（プレミアム機能） | バージョン管理された集計データレポート。 LTV。 |
| <Anchor target="_blank" href="/marketers/ja/docs/custom-dashboards">カスタムダッシュボード</Anchor> | LTVベースのユーザー獲得指標を表示する、カスタマイズされたダッシュボード。 |
| <Anchor target="_blank" href="/marketers/ja/docs/pivot-table-user-metrics">ピボットレポート</Anchor>  <br />（プレミアム機能） | LTV、アクティビティ、リテンション、Protect360のキャンペーンパフォーマンスKPIから選択したものを、ダッシュボードまたはCSVで取得します。 |
| <Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports">コストETL</Anchor> | メディアソースごとに取得可能な、最も詳細な粒度のキャンペーンコストデータ。 |
| 利用状況レポート | 請求期間中の契約上の利用量に影響する、AppsFlyerのすべての従量制機能の利用状況をまとめたレポート。 |
| <Anchor target="_blank" href="/marketers/ja/docs/creative-optimization-guide">Creative Optimizationダッシュボード</Anchor> | クリエイティブのLTVベースのパフォーマンスデータ。選択した期間内に、そのクリエイティブから発生したコンバージョンを対象とする指標です。 |

</Accordion>

<Accordion title="コホートデータの取得方法">

コホートは、<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホートダッシュボード</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/cohort-api">Cohort API</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/cohort-analytics-via-data-locker">Data Locker経由のコホート分析</Anchor>という複数の方法で利用できます。以下の表に、それぞれの違いを示します。

| 特性 | Data Lockerでのコホート分析 | Data Lockerのアドバンス集計レポート | コホートダッシュボード | Cohort API |
| --- | --- | --- | --- | --- |
| 対象アプリ数 | 複数。 1つのファイル内でアプリごとにグループ化するか、アプリごとにファイルを分けます。 | 複数。 1つのファイル内でアプリごとにグループ化するか、アプリごとにファイルを分けます。 | 複数。パフォーマンスを統合するか、アプリごとにグループ化できます。 | 単一 |
| グループ化 | キャンペーンの階層全体とイベント名。約20種類のグループ化項目 | キャンペーンの階層全体とイベント名。約20種類のグループ化項目 | 4種類のグループ化項目 | 7種類のグループ化項目 |
| 利用できる指標 | すべての指標 | すべての指標 | 表示ごとに、選択できる指標1つと固定の指標3つ | 呼び出しごとに、選択できる指標1つと固定の指標3つ |
| 取得可能なアトリビューション後の日数（コホート日数） | 365 | 1095 | 180 | 180 |
| データ出力の制限 | データセット全体を取得可能 | データセット全体を取得可能 | 手動でダウンロード・設定 | 呼び出し頻度と応答サイズに制限あり |
| リクエストのカスタマイズ | 不可 | 不可 | 可 | 可 |

コホートデータの取得方法の違い

</Accordion>

<div id="user-journey-reports" />

### ユーザージャーニーレポート

以下のレポートは、データ出力ページまたはPull APIの集計レポートで取得できます。

これらは<Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">ライフタイムバリュー（LTV）</Anchor>レポートです。そのため、次のルールが適用されます。

* レポートで取得できる最も古い日付は、そのアプリで最初にアトリビューションが発生した日です。
* レポートの日付範囲は、アトリビューション日に基づきます。
  * UAとProtect360のレポートでは、インストール日。
  * リターゲティングレポートでは、リアトリビューション日またはリエンゲージメント日。

<Accordion title="非オーガニック・オーガニックユーザーを含むUAのLTV集計データレポート">

<table><thead><tr><th>レポート名</th><th>グループ化の基準</th></tr></thead><tbody><tr><td>パートナー（メディアソース）</td><td>代理店、メディアソース、キャンペーン</td></tr><tr><td>日付別パートナー</td><td>日付、代理店、メディアソース、キャンペーン</td></tr><tr><td>日次アクティビティ</td><td>日付、代理店、メディアソース、キャンペーン</td></tr><tr><td>地域</td><td>国、代理店、メディアソース、キャンペーン</td></tr><tr><td>日付別地域</td><td>日付、国、代理店、メディアソース、キャンペーン</td></tr><tr><td>ビュースルーアトリビューション（VTA）のKPI</td><td><a href="./pull-api-aggregate-data" target="_blank">VTAレポートはPull APIで取得できます。</a></td></tr><tr><td colspan="2"> <strong>注意</strong>：<em>メディアソース</em>にMeta Adsを選択した場合は、広告グループID、広告グループ名、広告セットID、広告セット名の列が追加されます。</td></tr></tbody></table>

CSVファイルの日付フィールドは、yyyy-mm-dd形式です。 ExcelでCSVファイルを開くと、コンピューターの日付と時刻の設定に従って日付フィールドが書式設定されます。 <Anchor target="_blank" href="https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows">Excel</Anchor>で適切な日付表示形式を選択してください。

<div id="examples-of-aggregate-reports" />

#### 集計レポートの例

[スプレッドシートのレポート例](https://docs.google.com/spreadsheets/d/e/2PACX-1vQmzRons779Dk5QWVoPsOF8E7yJLwNPB1IF87shZr6rcMJLjszlSNIbAMVcdeQLysr8Bc4QAby5QB4u/pub?output=xlsx)

<div id="fields-in-ua-aggregate-reports" />

#### UA集計レポートのフィールド

<table><thead><tr><th rowspan="2">フィールド</th><th rowspan="2">説明</th><th colspan="5">レポート名</th></tr><tr><th>パートナー（メディアソース）</th><th>日付別パートナー</th><th>日次</th><th>地域</th><th>日付別地域</th></tr></thead><tbody><tr><td>国</td><td>インストールが発生した国</td><td></td><td></td><td></td><td>✓</td><td>✓</td></tr><tr><td>日付</td><td>アトリビューション日</td><td></td><td>✓</td><td></td><td></td><td>✓</td></tr><tr><td>代理店 / PMD（af_prt）</td><td>代理店 / パートナー名</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>メディアソース（pid）</td><td>ユーザーの流入元メディアソース（pid=メディアソース）</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>キャンペーン</td><td>キャンペーン名（c=キャンペーン名）</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>キャンペーンID</td><td>MetaのキャンペーンID</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td></tr><tr><td>広告グループID</td><td>Metaの広告グループIDまたは広告ID</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td></tr><tr><td>広告グループ名</td><td>Metaの広告グループ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td></tr><tr><td>広告セットID</td><td>Metaの広告セットID</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td></tr><tr><td>広告セット名</td><td>Metaの広告セット名</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td><td>Meta Adsのみ</td></tr><tr><td>ARPU</td><td>ユーザーあたりの平均収益</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>平均eCPI</td><td>平均eCPI</td><td></td><td>✓</td><td></td><td></td><td></td></tr><tr><td>クリック</td><td>クリック数</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>コンバージョン率</td><td>インストール数 / クリック数</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>CTR</td><td>クリック率</td><td></td><td>✓</td><td>✓</td><td></td><td></td></tr><tr><td>`{your event name}（ユニークユーザー）</td><td>イベントを実行したユニークユーザーの数</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>{your event name}（イベント数）</td><td>イベント数</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>{your event name}`（XXXでの売上）</td><td>アプリで選択した通貨XXXでのイベント売上</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>インプレッション</td><td>インプレッション数</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>インストール</td><td>インストール数</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>ロイヤルユーザー</td><td>［デフォルト］アプリを3回より多く起動したユーザー</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>ロイヤルユーザー数 / インストール数</td><td>ロイヤルユーザー率</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>ROI</td><td>投資収益率</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>セッション</td><td><ul><li>非オーガニックのアプリ起動数</li><li>コホート分析では、オーガニックと非オーガニックのセッションを確認できます。</li></ul></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>総コスト</td><td>-</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>総収益</td><td>そのメディアソースとキャンペーンから発生した収益の合計</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td colspan="7"> <strong>注意：</strong>「Meta Adsのみ」とある列は、メディアソースとしてMeta Adsのみを選択した場合に含まれます。</td></tr></tbody></table>

</Accordion>

<Accordion title="リターゲティング集計データレポート">

リターゲティングレポートは、<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#retargeting-reports-and-raw-data">リターゲティングキャンペーン</Anchor>に接触し、リエンゲージメントまたはリアトリビューションしたユーザーを対象とします。

リターゲティングレポートでは、オーガニックユーザーと非オーガニックユーザーを区別しません。

Pull APIでリターゲティングレポートを取得するには、パフォーマンスレポートのURIに*&reattr=true*パラメータを追加します。

<div id="aggregate-ltv-retargeting-reports" />

#### リターゲティングのLTV集計レポート

| レポート名 | グループ化の基準 |
| --- | --- |
| パートナー（メディアソース） | 代理店、メディアソース、キャンペーン |
| 日付別パートナー | 日付、代理店、メディアソース、キャンペーン |
| 日付別アクティビティ | 日付、代理店、メディアソース、キャンペーン |
| 国 | 国、代理店、メディアソース、キャンペーン |
| 日付別の国 | 日付、国、代理店、メディアソース、キャンペーン |

<div id="aggregate-ltv-retargeting-reports-1" />

#### リターゲティングのLTV集計レポート

| フィールド | 説明 | パートナー | 日次 | 日付別パートナー | 日付別地域 | 地域 |
| --- | --- | --- | --- | --- | --- | --- |
| 日付 | コンバージョン日 | - | - | ✓ | ✓ | - |
| 国 |  | - | ✓ |  | ✓ | ✓ |
| 代理店 / PMD（af\_prt） | 代理店 / パートナー名 | ✓ | ✓ | ✓ | ✓ | ✓ |
| メディアソース（pid） |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| キャンペーン（c） |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| クリック |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| コンバージョン |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| コンバージョンの種類 | リアトリビューションまたはリエンゲージメント | ✓ | ✓ | ✓ | ✓ | ✓ |
| コンバージョン率 | コンバージョン数 / クリック数 | ✓ | ✓ | ✓ | ✓ | ✓ |
| セッション |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| ロイヤルユーザー |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| ロイヤルユーザー数 / インストール数 |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| 総コスト |  | - | - | - | - | - |
| 平均eCPI |  | - | - | - | - | - |
| 総収益 |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| ROI |  | - | - | - | - | - |
| ARPU |  | ✓ | ✓ | ✓ | - | ✓ |

</Accordion>

<div id="feature-reports" />

## 機能別レポート

<Accordion title="SKAdNetwork">

<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#reporting-options">SKAdNetwork集計レポート</Anchor>

</Accordion>

<Accordion title="Protect360 ｜ ブロックされた不正">

<Image align="center" alt="Protect360のブロックされた不正レポートの例" src="https://theme.zdassets.com/theme_assets/245528/ffbbc473bb0e74b9fb636ed735f69e9af6a25a18.png" />

ブロックされた不正の集計レポートには、<Anchor target="_blank" href="/marketers/ja/docs/protect360-anti-fraud-guide">Protect360</Anchor>によってブロックされたイベントの詳細が含まれます。

レポートはPull APIで取得できます。これらのレポートは、データ出力ページでは取得できません。

日付範囲はインストール日に基づきます。

<div id="aggregate-protect360-reports-available-via-pull-api" />

#### Pull APIで取得できるProtect360集計レポート

| レポート名 |
| --- |
| パートナー（メディアソース） |
| 日付別パートナー |
| 地域 |
| 日付別地域 |
| パートナーのキャンペーンレポート |

**制限事項：** 本来のブロック理由が**アプリバージョン**や**カスタマーユーザーIDの欠落**である場合も、**ボット**と表示されます。

</Accordion>

<div id="see-also" />

#### 関連情報

* <Anchor target="_blank" href="/marketers/ja/docs/configuring-meta-campaign-management-partners">Metaのキャンペーン管理パートナーの設定</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータレポートの概要</Anchor>

<div data-zendesk-anchors="aggregated-and-analytics-performance-reporting%E2%80%94tools-and-reports=%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E3%81%AE%E9%9B%86%E8%A8%88%E5%88%86%E6%9E%90%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A6%82%E8%A6%81 01EWA9VQ2HH93525BMK6WN0P6S=%E3%83%91%E3%83%95%E3%82%A9%E3%83%BC%E3%83%9E%E3%83%B3%E3%82%B9%E3%81%AE%E9%9B%86%E8%A8%88%E5%88%86%E6%9E%90%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A6%82%E8%A6%81 user-journey-reports=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01ED4D7W8CVAQ9V2GCEX1G6KD7=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 examples-of-aggregate-reports=%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BE%8B 01ED4D7W8C3ZNBYR3CMHJF3QSE=%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BE%8B fields-in-ua-aggregate-reports=ua%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01HDNYFR9KTQ7ZF35C7E7M7AF1=ua%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 aggregate-ltv-retargeting-reports=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AEltv%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNYFR9MSJWCP3JA4M1WXN1H=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AEltv%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 aggregate-ltv-retargeting-reports::b2093953=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AEltv%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88-1 h_01HDNYFR9MSK9VQQ0Q889Z55TN=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AEltv%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88-1 feature-reports=%E6%A9%9F%E8%83%BD%E5%88%A5%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNYFR9MYXVZ5BA9FDZ6D82M=%E6%A9%9F%E8%83%BD%E5%88%A5%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 aggregate-protect360-reports-available-via-pull-api=pull-api%E3%81%A7%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8Bprotect360%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNYFR9MSZ9K8F283J0WBHCZ=pull-api%E3%81%A7%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8Bprotect360%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNYYJXVY9XHX87K06NXYQNS=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
