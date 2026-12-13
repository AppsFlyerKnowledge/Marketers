---
title: Data Lockerのクロスプラットフォームユーザーイベントレポート
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Cross-Platform Measurement
  created_at: '2025-10-07T10:37:56Z'
  edited_at: '2026-11-18T16:46:36Z'
  id: 39748676204817
  locale: ja
  section: Cross platform reports
  section_id: 50467263168657
  url: https://support.appsflyer.com/hc/ja/articles/39748676204817
---
> **概要：** クロスプラットフォームユーザーイベントレポートでは、プラットフォームやデバイスをまたぐユーザージャーニー全体、コンバージョン、LTVを計測できます。

クロスプラットフォームユーザーイベントレポートは、顧客ユーザーID（CUID）を使用してプラットフォーム間のデータを紐付け、ユーザーごとのセッションとアプリ内イベントのログをイベント単位で提供するローデータレポートです。各イベントにはクロスプラットフォームアトリビューションの結果が含まれるため、ユーザージャーニー全体を分析できます。

ユーザーベースのアトリビューションの流れと設定については、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-attribution">ユーザーベースのクロスプラットフォームアトリビューション</Anchor>をご覧ください。

<div id="report-fields" />

## レポートの項目

レポートに含まれる項目を確認するには、[レポートのサンプルをダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vRhOl-tyaJvgPd9rxGkGMNrgzHPpr7ZsMMnONOHkzdObor158gJPt7XwCBkreM4ka4OkGIyDmqCp_hh/pub?output=csv)してください。

サンプルには、レポートのすべての項目と値が含まれています。各項目の定義については、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">項目の定義一覧</Anchor>をご覧ください。

<div id="report-data-freshness" />

## レポートデータの更新頻度

* このレポートは、4時間ごとにバッチ処理を実行します。
* 各バッチ処理では、直前の4時間枠にデータベースに取り込まれたイベントを処理します。
  * 例：午前8時のバッチ処理では、午前3時から午前7時までにデータベースに取り込まれたイベントを処理します。

* イベントは、対応する1時間ごとの区分に振り分けられます。
  * 例：午前3時から午前4時までにデータベースに取り込まれたイベントは、午前3時分の区分に含まれます。

<div id="important" />

> 🚧 **重要**
>
> 通常、イベントが実際に発生してからデータベースに取り込まれるまでには、わずかな遅延があります。このレポートでは、時間帯ごとに正確かつ一貫した分類を行うため、データベースへの取り込み時刻を使用します。

<div id="example-of-the-800-am-batch-run" />

### 午前8時のバッチ処理の例

| 日付 | レポートの対象時間帯 | レポートが利用可能になる時刻 | 対象イベントの発生時間帯 | 対象イベントのデータベース取り込み時間帯 |
| --- | --- | --- | --- | --- |
| 2025-10-01 | 3:00 | 9:00 | 2:00-4:00 | 3:00-4:00 |
| 2025-10-01 | 4:00 | 9:00 | 3:00-5:00 | 4:00-5:00 |
| 2025-10-01 | 5:00 | 9:00 | 4:00-6:00 | 5:00-6:00 |
| 2025-10-01 | 6:00 | 9:00 | 5:00-7:00 | 6:00-7:00 |

上の例に関する注意点：

* 各イベントに関連するCUIDを付加する時間を確保するため、バッチ実行直前の1時間に取り込まれたイベントは処理しません。上の例では、午前8時のバッチ処理で、午前3時から午前7時までにデータベースに取り込まれたイベントを処理します。午前7時から午前8時までにデータベースに取り込まれたイベントは処理されません。
* バッチ実行後の1時間に内部処理でバッチが更新されるため、レポートはバッチ実行の1時間後に利用可能になります。上の例では、午前8時のバッチ処理のレポートは午前9時に利用可能になります。

<div id="how-to-subscribe-to-the-report" />

## レポートの出力設定

1. AppsFlyerのサイドメニューで、［**データ出力**］＞［**Data Locker**］を選択します。
2. ［**Data Lockerの出力内容**］の領域で、［**アドバンスレポート**］セクションまでスクロールします。
3. ［**クロスプラットフォームユーザーイベント**］を選択します。

<div id="how-to-access-the-report-data-in-your-cloud-bucket" />

## クラウドバケット内のレポートデータへのアクセス

レポートのパスは、次のフォルダー階層で構成されます。

```
<bucket-name>/<DataLocker connection name>/t=end_user_events_user_level_cross_platform/dt=<dt=yyyy-mm-dd>/h=<hour>/
```

<div id="dl-report-folder-hierarchy" />

### Data Lockerレポートのフォルダー階層

<Image align="center" alt="" src="https://files.readme.io/c10bd982197388cbe412d491829ae896bffbcb13921f008ba1508dc46b173032-39751330744209.png" />

<div id="bi-developer-considerations" />

## BI開発者向けの注意事項

* 1時間ごとのレポートの区分には、それぞれ重複のないユーザーイベントが含まれます。すべてのレポートを、1時間ごと、または1日ごとに取得してください。
* 広告収益イベントは、現時点では含まれません。
* すべてのアプリのデータを1つのファイルで提供します。アプリIDの項目を使用してアプリごとにデータを分けるか、Data Lockerでアプリごとに出力するように設定してください。全アプリをまとめて出力する方式を推奨します。
* コスト、クリック数、インプレッション数など、アトリビューション前のデータは、コストETLレポートから取得してください。

<div id="query-examples" />

### クエリの例

BI開発者がData Locker経由で取得できるデータについて、よく使われる実用的な活用例を紹介します。各例にはSQL文を記載しています。

<div id="calculating-total-user-acquisitions" />

<Accordion title="獲得ユーザー総数の算出">

メディアソース・キャンペーンごとに、新規ユニークユーザー数を集計します。

```sql
SELECT DATE (event_time__conversion) AS install_date
	,CASE 
		WHEN media_source IS NULL
			OR media_source = ''
			OR media_source = 'null'
			THEN 'organic'
		ELSE media_source
		END AS media_source
	,campaign_name
	,count(DISTINCT customer_user_id) AS user_acquisition
	,
FROM end_user_events_user_level_cross_platform
WHERE product_line_name = 'YOUR_PRODUCT_LINE_NAME'
GROUP BY install_date
	,media_source
	,campaign_name
```

</Accordion>

<div id="calculating-total-platform-activations" />

<Accordion title="プラットフォームの新規利用総数の算出">

ユーザーごとに新たに利用されたプラットフォームの数を、プラットフォームグループ、メディアソース、キャンペーン別に合計します。

```sql
SELECT DATE (event_time__conversion) AS install_date
	,CASE 
		WHEN media_source IS NULL
			OR media_source = ''
			OR media_source = 'null'
			THEN 'organic'
		ELSE media_source
		END AS media_source
	,campaign_name
	,count(DISTINCT CASE 
			WHEN platform_group = 'PC'
				THEN customer_user_id
			ELSE NULL
			END) + count(DISTINCT CASE 
			WHEN platform_group = 'CONSOLE'
				THEN customer_user_id
			ELSE NULL
			END) + count(DISTINCT CASE 
			WHEN platform_group = 'CTV'
				THEN customer_user_id
			ELSE NULL
			END) + count(DISTINCT CASE 
			WHEN platform_group = 'MOBILE'
				THEN customer_user_id
			ELSE NULL
			END) + count(DISTINCT CASE 
			WHEN platform_group = 'Web'
				THEN customer_user_id
			ELSE NULL
			END) + count(DISTINCT CASE 
			WHEN platform_group = 'Other'
				THEN customer_user_id
			ELSE NULL
			END) AS total_activations
FROM end_user_events_user_level_cross_platform
WHERE product_line_name = 'YOUR_PRODUCT_LINE_NAME'
GROUP BY install_date
	,media_source
	,campaign_name
```

</Accordion>

<div id="calculating-total-revenue" />

<Accordion title="総収益の算出">

メディアソース・キャンペーンごとに、収益を合計します。

```sql
SELECT DATE (event_time__conversion) AS install_date
	,CASE 
		WHEN media_source IS NULL
			OR media_source = ''
			OR media_source = 'null'
			THEN 'organic'
		ELSE media_source
		END AS media_source
	,campaign_name
	,SUM(revenue_value_customer) AS total_revenue
FROM end_user_events_user_level_cross_platform
WHERE product_line_name = ’YOUR_PRODUCT_LINE_NAME’
GROUP BY install_date
	,media_source
	,campaign_name;
```

</Accordion>

<div data-zendesk-anchors="the-report-fields=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE h_01K6Z40KG9H1AC81H77XXEGK1B=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE report-data-freshness=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 h_01K6Z40KG9PTRAFGXB3XJH5TJ7=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 h_01K6Z40KG9QPSMXT13N50TE7KE=%E9%87%8D%E8%A6%81 example-of-the-800-am-batch-run=%E5%8D%88%E5%89%8D8%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86%E3%81%AE%E4%BE%8B h_01K6Z40KG9JTHGJG7YJNH9TTDT=%E5%8D%88%E5%89%8D8%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86%E3%81%AE%E4%BE%8B how-to-subscribe-to-the-report=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E8%A8%AD%E5%AE%9A h_01K6Z40KG9J1XWV99Z9M7AG0BY=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E8%A8%AD%E5%AE%9A how-to-access-the-report-in-your-bucket=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_01K6Z40KG9CDQ43ASM5T80AK65=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 dl-report-folder-hierarchy=data-locker%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E9%9A%8E%E5%B1%A4 h_01K6Z40KG9NSVWTRSHR71Q7PM6=data-locker%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E9%9A%8E%E5%B1%A4 bi-developer-considerations=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 h_01K6Z7QHDT4Q2D4JFGC28W8MND=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 query-examples=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BE%8B h_01K6Z40KG9E2F30Q9P5GFA9TWT=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BE%8B h_01K6Z40KG9Y4MWKY6HX8A5NPXA=calculating-total-user-acquisitions h_01K6Z40KG9J9VKC3JH6XNNDA52=calculating-total-platform-activations h_01K6Z40KG9SE8068HG75H59E8Q=calculating-total-revenue" />
