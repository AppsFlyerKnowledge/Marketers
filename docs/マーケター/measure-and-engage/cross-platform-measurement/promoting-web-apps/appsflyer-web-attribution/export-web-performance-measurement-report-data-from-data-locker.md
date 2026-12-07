---
title: Data LockerからのWeb Performance Measurementレポートデータの出力
metadata:
  keywords:
    - Agencies
    - Web Attribution
    - Web Attribution SDK
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T10:49:59Z'
  edited_at: '2026-11-18T18:25:17Z'
  id: 43510758321809
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43510758321809
---
> **概要：** Data Lockerから2種類のWeb Performance Measurementレポートを出力し、目的に合った粒度でWebサイトのパフォーマンスを分析できます。すべての訪問とイベントの分析にはユーザーイベントレポートを使用し、重複のないコンバージョンの基点（初回訪問、再訪問、ユーザー獲得イベント）の集計とアトリビューションにはコンバージョンレポートを使用します。

> ❗️ **Warning**
>
> **重要** Data LockerでWeb Performance Measurementレポートを使用するには、Data Lockerの契約が必要です。

<div id="about-the-web-performance-measurement-reports" />

## Web Performance Measurementレポートについて

Data Lockerは、分析目的に応じた2種類のWeb Performance Measurementレポート、**ユーザーイベント**と**コンバージョン**を提供します。

* **ユーザーイベント**レポートは、Webサイトのアクティビティを分析する際の主なデータソースです。
  * **すべてのWebイベントと訪問**が含まれます。
  * 各訪問を、アトリビューション済みの`SESSION`として記録します。
  * **訪問単位**および**イベント単位**のレポートに適しています。
* **コンバージョン**レポートは、コンバージョン単位の分析に適しています。コンバージョンはアトリビューションの基点であり、マーケティングの成果をいつ、どのように計上するかを決めるタッチポイントです。次のものが含まれます。
  * *初回訪問*（ユーザーが初めてWebサイトにアクセスした時点）、
  * *再訪問*（非オーガニックの広告エンゲージメント後にユーザーが戻った時点）、および
  * ユーザーを獲得したことを示す*ユーザー獲得イベント*（登録や初回入金などのカスタムイベント）。
* その後、すべてのユーザーイベントがこれらのコンバージョンに紐付けられ、キャンペーン情報を引き継ぎます。

Data Lockerのアドバンスレポート画面には、Web Performance Measurementのレポートの選択肢として、**エンゲージメント**と**クロスプラットフォームユーザーイベント**も個別に表示されます。この記事では、Web Performance Measurementの多くの分析で使用する**ユーザーイベント**と**コンバージョン**の2つのレポートを説明します。

<div id="select-a-web-performance-measurement-report" />

## Web Performance Measurementレポートの選択

Web Performance Measurementデータを出力する前に、Data Lockerで対象のレポートを選択します。

1. AppsFlyerのサイドメニューで、［**データ出力］＞［Data Locker**］を選択します。
2. ［**アドバンスレポート**］タブをクリックします。
3. Web Performance Measurementレポートのリストから、［**ユーザーイベント**］または［**コンバージョン**］を選択します。
4. ［**設定を保存**］をクリックします。

<div id="report-fields" />

## レポートの項目

レポートに含まれる項目を確認するには、各レポートのサンプルをダウンロードしてください。

* [ユーザーイベントレポートのサンプル](https://docs.google.com/spreadsheets/d/e/2PACX-1vQYFF0r4pMpo_voSK8QObpiRtx-diU_0a-0XVuKIVMEfh6rRPudIDXA5bgDw_lcc0qwBPcPhYtLdWwh/pub?output=csv)
* [コンバージョンイベントレポートのサンプル](https://docs.google.com/spreadsheets/d/e/2PACX-1vTMqcc6PKBATBg1DYVO8MWKrAs_wlqXxyANe3a_gu62xp3hFZV9wWT1X8c9oRekaIEwCfKZ2y9agVeV/pub?output=csv)

サンプルには、レポートのすべての項目と値が含まれています。各項目の定義については、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">項目の定義一覧</Anchor>をご覧ください。

<div id="report-timing-and-data-freshness" />

## レポートの出力タイミングとデータの更新頻度

新しいデータが追加されるタイミングと、直近のイベントがレポートに反映されるまでの時間を説明します。

* **出力頻度**：1時間ごとに新しいデータが追加されます。
* **データの反映時間**：通常、イベント発生から2～3時間以内にレポートに反映されます。

<div id="heres-how-each-batch-works" />

### 各バッチ処理は、次のように動作します。

* 各バッチは、1.5時間分のイベントを**処理**します。
* そのうち、最初の1時間に発生したイベントのみが**アトリビューションの対象**です。
* 残りの30分は、アトリビューション済みのイベントにカスタマーユーザーID（CUID）を**付加するためだけ**に使用します。
* 直近30分間のイベントは**まだアトリビューションされず**、次のバッチの対象になります。

<Image align="center" alt="" src="https://files.readme.io/1957b8b0c6b29fb44934ef7d10fd04278d541a4f2c12bb90e49fc8cb61ec7db5-44460048223761.png" />

<div id="when-will-these-events-appear-in-the-report" />

### イベントがレポートに反映されるタイミング

イベントは、**処理が完了した後**にレポートに書き込まれます。たとえば、**08:00～09:00**のイベントを午前10時のバッチでアトリビューションした場合、そのデータは**午前11時分のレポート**に反映されます。

<div id="example-what-the-1000-am-batch-does" />

### 例 ｜ 午前10時のバッチ処理

| **日付** | **レポートが利用可能になる時刻** | **アトリビューション対象のWebイベント（発生時刻）** | **先行イベントへのCUID付加のために処理するWebイベント** |
| --- | --- | --- | --- |
| 2026-01-28 | 11:00 | 08:00 – 09:00 | 09:00–09:30 |
| 2026-01-28 | 12:00 | 09:00 – 10:00 | 10:00–10:30 |
| 2026-01-28 | 13:00 | 10:00 – 11:00 | 10:00-11:30 |

<div id="download-report-data-from-your-cloud-bucket" />

## クラウドバケットからのレポートデータのダウンロード

クラウドバケットからレポートデータをダウンロードする方法については、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#folder-structure">Data Lockerのフォルダー構造</Anchor>をご覧ください。

<div id="bi-developer-considerations" />

## BI開発者向けの注意事項

<Accordion title="Webとモバイルの主な違い">

Webアトリビューションは、識別子とデータ処理のロジックの両方で、モバイルのアトリビューションと異なります。データの正確性を高めるため、クエリに次のフィルターと推奨事項を適用してください。

| 比較項目 | モバイル | Web |
| --- | --- | --- |
| プラットフォームのフィルター | `platform = 'IOS'` or `platform = 'ANDROID’` | `platform = 'WEBSITE'` |
| ユーザー識別子（値） | `appsflyer_id`（デバイスベース） | `appsflyer_id_value`（Cookieベース） |
| 識別子の種類 | デバイスに応じて異なります。 | `appsflyer_id_type`は常に`web_id`です。 |
| 獲得イベント | インストール | デフォルトは初回訪問ですが、ユーザー獲得イベントはカスタマイズ可能です。 |
| リエンゲージメント | `RE-ENGAGEMENT` | `REVISIT` |
| リアトリビューション | 対応 | 非対応。Webではユーザー獲得と再訪問のみを使用します。 |
| アプリID | アプリID（例：`id123456789`） | プレフィックス付きドメイン（例：`website-www.example.com`） |

</Accordion>

<Accordion title="クエリ対象のテーブルの選択">

ほとんどの分析には、**ユーザーイベント**レポートが適しています。 Webサイトのすべてのイベントと訪問が含まれます。各Web訪問も、アトリビューション済みの`SESSION`としてこのレポートに記録されるため、訪問単位やイベント単位のレポートを作成する際の主なデータソースになります。

**コンバージョン**テーブルは、イベント記録の重複を避け、ユニークなコンバージョンとして初回訪問、再訪問、ユーザー獲得を集計する場合に適しています。

| 用途 | テーブル | 理由 |
| --- | --- | --- |
| 訪問・セッションの集計 | `end_user_events` | 各行がセッションまたはイベントを表すため。 |
| ユニークコンバージョンの集計 | `conversions` | 重複を回避できるため。 |
| アプリ内イベントの分析 | `end_user_events`で`end_user_event_type = 'IN_APP'`を指定 | イベント名があるのはアプリ内イベントのみのため。 |

</Accordion>

<Accordion title="クエリフィルターの適用">

ローデータのクエリを正確にするため、次のフィルターを適用してください。適用しない場合、重複データや、複数のプラットフォームが混在した指標が生じます。

* **プラットフォームのフィルター（必須）：**`WHERE platform = 'WEBSITE'`を指定し、Web由来のデータのみを抽出します。モバイル、PC、CTVのレコードは除外します。
* **アトリビューションの計上先のフィルター（必須）：** AppsFlyerはレポートのビューに応じて1つの行動に2つの計上先を設定できるため、同じユーザーの行動が`end_user_events`に2回記録される場合があります。

  次の両方がある場合に発生することがあります。

  * 最初の<strong>ユーザー獲得（UA）</strong>の流入元と、その後の
  * **リエンゲージメント**の流入元。

  この場合、同じイベントに対して2つのレコードが作成されることがあります。

  * **メインの計上先：** 対象となる最新のマーケティング接点に、イベントの成果を計上します。統合ビューとリターゲティングビューで使用します。

    重複計上を避けるため、通常はメインの計上先のレコードのみを使用して、`end_user_events`にクエリを実行します。

    ```sql
    WHERE platform = 'WEBSITE'
      AND is_primary_attribution = true
    ```
  * **サブの計上先：** 元のユーザー獲得元にもイベントの成果を計上します。ユーザー獲得ビューで、生涯価値（LTV）の計測に使用します。

    同じユーザーの行動が、メインとサブの2つのレコードとして保存される場合があるため、フィルターを適用せずにイベントを集計すると、その行動を重複計上する可能性があります。

    BigQueryやその他のBIツールでWebアトリビューションデータを分析する際は、これらのクエリをテンプレートとして使用してください。

* **コンバージョンタイプのフィルター（任意）：**`WHERE conversion_type = 'USER_ACQUISITION'`または`WHERE conversion_type = 'RETARGETING'`を指定し、キャンペーンタイプ別のアトリビューションデータを抽出します。

<div id="filter-summary-table" />

#### フィルター一覧

| フィルターの要件 | SQLの条件 | 適用場面 |
| --- | --- | --- |
| プラットフォームの指定 | `WHERE platform = 'WEBSITE'` | ほかのプラットフォームのレコードを除き、Web由来のデータのみを抽出します。 |
| 統合ビュー（重複の回避） | `WHERE is_primary_attribution = true AND platform = 'WEBSITE'` | 元のUAキャンペーンより、リターゲティングキャンペーンへの計上を優先します。重複計上を防ぐため、通常のレポート作成で使用します。 |
| リターゲティングビューのみ | `WHERE conversion_type = 'RETARGETING' AND platform = 'WEBSITE'` | リターゲティングキャンペーンのみのパフォーマンスを分析する場合に使用します。 |
| ユーザー獲得ビューのみ | `WHERE conversion_type = 'USER_ACQUISITION' AND platform = 'WEBSITE'` | イベントを初回訪問に紐付ける必要がある、ユーザー獲得中心の分析で使用します。 |

</Accordion>

<Accordion title="ユーザーの識別と集計">

Web Performance Measurementのローデータでは、同じユーザーが2種類の識別子で記録される場合があります。

* `customer_user_id`：お客様が設定する安定した識別子です。通常はログイン済みのユーザーに使用します。
* `appsflyer_id_value`：CookieベースのIDです。時間の経過により有効期限が切れる場合があります。

**ユニークユーザー**を正しく識別し、**ユーザー単位の指標**を算出するため、必ず次の式を使用してください。

```sql
COALESCE(customer_user_id, appsflyer_id_value)
```

動作は次のとおりです。

* `customer_user_id`がある場合は、それを使用します。安定しているため優先されます。
* ない場合は、`appsflyer_id_value`を代わりに使用します。

次の処理では、`COALESCE(customer_user_id, appsflyer_id_value)`を使用してください。

* ユニークユーザー数の集計
* ユーザーごとのグループ化
* 特定のユーザーによる絞り込み
* ユーザーをキーとしたテーブルの結合
* ユーザー単位の指標の算出

<div id="example-count-distinct-users" />

#### 例 ｜ ユニークユーザー数の集計

```sql
SELECT 
  COUNT(DISTINCT COALESCE(customer_user_id, appsflyer_id_value)) AS unique_users
FROM `end_user_events`
WHERE platform = 'WEBSITE'
  AND is_primary_attribution = TRUE
```

</Accordion>

<Accordion title="オーガニックと非オーガニックのトラフィック">

`is_organic`フィールドを使用します。

| トラフィックの種類 | フィルター |
| --- | --- |
| オーガニック | `is_organic = true` |
| 非オーガニック | `is_organic = false` |

</Accordion>

<Accordion title="空の値の扱い">

| データ型 | 空の値 |
| --- | --- |
| 文字列 | `''`（空文字列） |
| 数値 | `NULL` |

</Accordion>

<Accordion title="クエリの例">

<Accordion title="1. メディアソース別の訪問数（7日間）">

各メディアソースの成果として計測されたWebセッションを集計します。

```sql
SELECT media_source, COUNT(*) AS total_visits
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
  AND end_user_event_type = 'SESSION'
GROUP BY media_source
ORDER BY total_visits DESC
```

</Accordion>

<Accordion title="2. キャンペーン別の初回訪問と再訪問">

```sql
SELECT campaign_name, conversion_name, COUNT(*) AS conversion_count
FROM conversions
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND conversion_name IN ('FIRST_VISIT', 'REVISIT')
GROUP BY campaign_name, conversion_name
ORDER BY conversion_count DESC
```

</Accordion>

<Accordion title="3. ユニークなイベント名の集計（アプリ内イベントのみ）">

```sql
SELECT
  event_name,
  COUNT(*) AS event_count
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
  AND end_user_event_type = 'IN_APP'
GROUP BY event_name
ORDER BY event_count DESC
```

</Accordion>

<Accordion title="4. メディアソース別のユニークユーザー数">

```sql
SELECT
  media_source,
  COUNT(DISTINCT COALESCE(customer_user_id, appsflyer_id_value)) AS unique_users
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
GROUP BY media_source
ORDER BY unique_users DESC
```

</Accordion>

<Accordion title="5. コンバージョン率 ｜ 初回訪問から購入まで（テーブル間の結合）">

```sql
WITH first_visits AS (
  SELECT
    COALESCE(customer_user_id, appsflyer_id_value) AS user_id,
    media_source
  FROM conversions
  WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
    AND platform = 'WEBSITE'
    AND unified_app_id = 'website-example.com'
    AND conversion_name = 'FIRST_VISIT'
),
purchases AS (
  SELECT DISTINCT
    COALESCE(customer_user_id, appsflyer_id_value) AS user_id
  FROM end_user_events
  WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
    AND platform = 'WEBSITE'
    AND unified_app_id = 'website-example.com'
    AND is_primary_attribution = true
    AND end_user_event_type = 'IN_APP'
    AND event_name = 'purchase'
)
SELECT
  fv.media_source,
  COUNT(DISTINCT fv.user_id) AS first_visit_users,
  COUNT(DISTINCT p.user_id) AS purchasers,
  SAFE_DIVIDE(COUNT(DISTINCT p.user_id), COUNT(DISTINCT fv.user_id)) AS conversion_rate
FROM first_visits fv
LEFT JOIN purchases p ON fv.user_id = p.user_id
GROUP BY fv.media_source
ORDER BY conversion_rate DESC
```

</Accordion>

<Accordion title="6. キャンペーン別の収益（直近7日間）">

```sql
SELECT
  campaign_name,
  media_source,
  SUM(revenue_usd) AS total_revenue_usd,
  COUNT(*) AS revenue_events
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
  AND revenue_usd IS NOT NULL
  AND revenue_usd <> 0.0
GROUP BY campaign_name, media_source
ORDER BY total_revenue_usd DESC
```

</Accordion>

<Accordion title="7. 日別のオーガニック・非オーガニックの初回訪問">

```sql
SELECT
  DATE(event_time) AS visit_date,
  CASE WHEN is_organic = true THEN 'Organic' ELSE 'Non-Organic' END AS traffic_type,
  COUNT(*) AS first_visits
FROM conversions
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND conversion_name = 'FIRST_VISIT'
GROUP BY visit_date, traffic_type
ORDER BY visit_date, traffic_type
```

</Accordion>

<Accordion title="8. ユーザー獲得とリターゲティングの内訳">

```sql
SELECT
  conversion_type,
  conversion_name,
  COUNT(*) AS conversions
FROM conversions
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
GROUP BY conversion_type, conversion_name
ORDER BY conversions DESC
```

</Accordion>

<Accordion title="9. クリックIDの分布（Google、Meta、TikTokなど）">

```sql
SELECT
  click_id_type,
  COUNT(*) AS events_with_click_id
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
  AND click_id_type != ''
GROUP BY click_id_type
ORDER BY events_with_click_id DESC
```

</Accordion>

<Accordion title="10. コンバージョン日別のユーザーコホート（モバイルのインストール日に相当）">

```sql
SELECT
  DATE(event_time__conversion) AS cohort_date,
  media_source,
  COUNT(DISTINCT COALESCE(customer_user_id, appsflyer_id_value)) AS cohort_users
FROM end_user_events
WHERE event_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND platform = 'WEBSITE'
  AND unified_app_id = 'website-example.com'
  AND is_primary_attribution = true
GROUP BY cohort_date, media_source
ORDER BY cohort_date, cohort_users DESC
```

</Accordion>

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

次のフィールドは**Webデータでは非対応**で、常に空になります。

| 項目 | 説明 |
| --- | --- |
| `advertising_id_type`、`hardware_id_type`など | 両方 |
| `agency`、`site_id`、`ad_type` | 両方 |
| `platform_group` | conversions |
| `app_version__conversion` | end\_user\_events |
| `__assist_*`のすべてのフィールド | conversions |

<div id="see-also" />

## 関連情報

* <Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">Data Lockerのアドバンスレポートについて</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">マーケター向けData Locker</Anchor>

<div data-zendesk-anchors="about-the-data-locker-web-attribution-reports=web-performance-measurement%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KGM4FT90X1K2V8M8GJV6EW5K=web-performance-measurement%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01_select-web-performance-measurement-report=web-performance-measurement%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E select-a-web-performance-measurement-report=web-performance-measurement%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E report-fields=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE h_01KGM4FT90WP73N1D75WWNT2TE=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE report-timing-and-data-freshness=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 h_01KGM4FT90B6W7KBS9K1FSSETD=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 here%E2%80%99s-how-each-batch-works=%E5%90%84%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86%E3%81%AF%E6%AC%A1%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E5%8B%95%E4%BD%9C%E3%81%97%E3%81%BE%E3%81%99 h_01KGM4FT91MCGCBYSHE18JHQ96=%E5%90%84%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86%E3%81%AF%E6%AC%A1%E3%81%AE%E3%82%88%E3%81%86%E3%81%AB%E5%8B%95%E4%BD%9C%E3%81%97%E3%81%BE%E3%81%99 when-will-these-events-appear-in-the-report=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%8C%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E5%8F%8D%E6%98%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 h_01KGM4FT91XF7HCM8E8TQ56D0D=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%8C%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E5%8F%8D%E6%98%A0%E3%81%95%E3%82%8C%E3%82%8B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 example-what-the-1000-am-batch-does=%E4%BE%8B--%E5%8D%88%E5%89%8D10%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86 h_01KGM4FT91D90DWYGSE3SES2ZY=%E4%BE%8B--%E5%8D%88%E5%89%8D10%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86 download-report-data-from-your-cloud-bucket=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%8B%E3%82%89%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89 h_01KGM4FT91NECKXMDW60A4B9X5=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E3%81%8B%E3%82%89%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89 bi-developer-considerations=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 h_01KGM4FT91C2KP050ZAYW6K8FD=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 filter-summary-table=%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E4%B8%80%E8%A6%A7 h_01KGM4FT91MSN2SN7TKNJZ54V4=%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E4%B8%80%E8%A6%A7 example-count-distinct-users=%E4%BE%8B--%E3%83%A6%E3%83%8B%E3%83%BC%E3%82%AF%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%95%B0%E3%81%AE%E9%9B%86%E8%A8%88 h_01KGM4FT91VDR0FWTMAPW6GM83=%E4%BE%8B--%E3%83%A6%E3%83%8B%E3%83%BC%E3%82%AF%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%95%B0%E3%81%AE%E9%9B%86%E8%A8%88 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KGM4FT91QZR30KJAQ87AG691=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01_web-perf-see-also=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1 see-also=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
