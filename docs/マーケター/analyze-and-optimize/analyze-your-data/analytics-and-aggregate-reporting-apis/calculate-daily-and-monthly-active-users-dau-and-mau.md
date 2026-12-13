---
title: 日次・月次アクティブユーザー（DAU・MAU）の算出
metadata:
  keywords:
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2025-09-15T15:49:21Z'
  edited_at: '2026-11-26T18:53:06Z'
  id: 39071744864657
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/39071744864657
---
> **概要：** 日次・月次アクティブユーザーを算出し、キャンペーンの分析に役立てる方法を説明します。

<div id="overview" />

## 概要

日次アクティブユーザー（DAU）と月次アクティブユーザー（MAU）は、アプリのエンゲージメントとユーザー行動全体を把握するための重要な指標です。ユーザーの定着度、キャンペーンのパフォーマンス、時系列での成長傾向など、アクティブユーザーに関する有用な情報を得られます。

この記事では、ユーザー獲得とリターゲティングのトラフィックを記録する、Data Lockerの2つの**プレミアム**ローデータテーブル（`sessions`と`sessions_retargeting`）に対してクエリを実行し、DAUとMAUを算出する方法を説明します。

<div id="note" />

> 📘 **注意**
>
> 2025年2月以降、AppsFlyerのアクティビティダッシュボードには、デフォルトで統合データ（UAとリターゲティング）が表示されます。<Anchor target="_blank" href="/marketers/ja/docs/activity-metrics-in-my-dashboards#仕様と制限事項">承認済みのアルゴリズム調整</Anchor>により、ローデータとダッシュボードの数値にわずかな差が生じる場合があります。

<div id="querying-for-active-unique-users" />

### アクティブなユニークユーザーを取得するクエリ

ユニークユーザーを算出する際は、クエリの主要な識別子として`advertising_id`を使用します。 `advertising_id`が取得できない場合は、代わりに`appsflyer_id`を使用します。この方法は、<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#attributed-to-the-first-install">初回インストールモード</Anchor>を設定したアプリにのみ適用されます。

このモードを使用していないアプリでは、代わりに`count(distinct appsflyer_id)`を使用することをお勧めします。

<div id="calculate-daily-active-users-dau" />

## 日次アクティブユーザー（DAU）の算出

以下のクエリを使用し、日ごとのユニークユーザーの総数を算出します。

<div id="query-for-dau---user-acquisition-ua" />

<Accordion title="DAUのクエリ ｜ ユーザー獲得（UA）">

指定した日のアクティブなUAユーザーを抽出します。

```sql
WITH sessions_cleaned AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions
    WHERE app_id = 'your.app.id.here'                      -- Replace with your app ID
		    AND SUBSTR(event_time, 1, 10) = 'YYYY-MM-DD'       -- Target date                 
)

SELECT COUNT(DISTINCT user_id) AS dau_ua
FROM sessions_cleaned;
```

</Accordion>

<div id="query-for-dau---retargeting" />

<Accordion title="DAUのクエリ ｜ リターゲティング">

指定した日のアクティブなリターゲティングユーザーを抽出します。

```sql
WITH sessions_retargeting_cleaned AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions_retargeting
    WHERE app_id = 'your.app.id.here'                      -- Replace with your app ID
		    AND SUBSTR(event_time, 1, 10) = 'YYYY-MM-DD'   -- Target date                 
)
SELECT COUNT(DISTINCT user_id) AS dau_retargeting
FROM sessions_retargeting_cleaned;
```

</Accordion>

<div id="query-for-dau---unified-ua-retargeting" />

<Accordion title="DAUのクエリ ｜ 統合（UAとリターゲティング）">

指定した日のアクティブなUAユーザーとリターゲティングユーザーを抽出します。

アクティブユーザーを漏れなく集計するには、`sessions`テーブルと`sessions_retargeting`テーブルを**UNIONで結合**する必要があります。通常は`app_id`、`event_time`、`advertising_id`、`appsflyer_id`を基準に、フィールドの対応を揃えてください。必要に応じてスキーマを正規化し、両テーブルの列名を統一します。

```sql
WITH ua_sessions AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions
    WHERE app_id = 'your.app.id.here'                 -- Replace with your app ID
      AND SUBSTR(event_time, 1, 10) = 'YYYY-MM-DD'    -- Target date           
      AND is_primary_attribution = TRUE
),

retargeting_sessions AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions_retargeting
    WHERE app_id = 'your.app.id.here'                  -- Same app
      AND SUBSTR(event_time, 1, 10) = 'YYYY-MM-DD'     -- Same date
),

all_sessions AS (
    SELECT * FROM ua_sessions
    UNION ALL
    SELECT * FROM retargeting_sessions
)

SELECT COUNT(DISTINCT user_id) AS dau_unified
FROM all_sessions;
```

</Accordion>

<div id="calculate-monthly-active-users-mau" />

## **月次アクティブユーザー（MAU）の算出**

AppsFlyerのダッシュボードでは、MAUを次の2つの方法で表示します。

1. **過去31日間のアクティブユーザー**：過去31日間にアクティブだったユニークユーザーの数。
2. **暦月のMAU**：特定の暦月にアクティブだったユニークユーザーの数。

以下のクエリは、前者のMAUを算出する例です。暦月のMAUを算出する場合は、日付範囲を対象の月に合わせて変更してください。

<div id="query-for-mau---user-acquisition-ua" />

<Accordion title="MAUのクエリ ｜ ユーザー獲得（UA）">

指定した月のアクティブなUAユーザーを抽出します。

```sql
WITH sessions_cleaned AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions
    WHERE app_id = 'your.app.id.here'  -- Replace with your app ID
			AND DATE_DIFF('day', TRY_CAST(SUBSTR(event_time, 1, 10) AS DATE), DATE('YYYY-MM-DD')) <= 31  -- Replace with target end date 
)
SELECT COUNT(DISTINCT user_id) AS mau_ua
FROM sessions_cleaned;
```

</Accordion>

<div id="query-for-mau---retargeting" />

<Accordion title="MAUのクエリ ｜ リターゲティング">

指定した月のアクティブなリターゲティングユーザーを抽出します。

```sql
WITH sessions_cleaned AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions_retargeting
    WHERE app_id = 'your.app.id.here'  -- Replace with your app ID
			AND DATE_DIFF('day', TRY_CAST(SUBSTR(event_time, 1, 10) AS DATE), DATE('YYYY-MM-DD')) <= 31  -- Replace with target end date 
)

SELECT COUNT(DISTINCT user_id) AS mau_retargeting
FROM sessions_cleaned;
```

</Accordion>

<div id="query-for-mau---unified-ua-retargeting" />

<Accordion title="MAUのクエリ ｜ 統合（UAとリターゲティング）">

指定した月のアクティブなUAユーザーとリターゲティングユーザーを抽出します。

アクティブユーザーを漏れなく集計するには、`sessions`テーブルと`sessions_retargeting`テーブルを**UNIONで結合**する必要があります。通常は`app_id`、`event_time`、`advertising_id`、`appsflyer_id`を基準に、フィールドの対応を揃えてください。必要に応じてスキーマを正規化し、両テーブルの列名を統一します。

```sql
WITH ua_sessions AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions
    WHERE app_id = 'your.app.id.here'                        -- Replace with your app ID
      AND DATE_DIFF('day', TRY_CAST(SUBSTR(event_time, 1, 10) AS DATE), DATE('YYYY-MM-DD')) <= 31  -- Replace with target end date        
      AND is_primary_attribution = TRUE
),

retargeting_sessions AS (
    SELECT DISTINCT
        app_id,
        COALESCE(advertising_id, appsflyer_id) AS user_id
    FROM sessions_retargeting
    WHERE app_id = 'your.app.id.here'                        -- Same app 
      AND DATE_DIFF('day', TRY_CAST(SUBSTR(event_time, 1, 10) AS DATE), DATE('YYYY-MM-DD')) <= 31  -- Replace with target end date
),

all_sessions AS (
    SELECT * FROM ua_sessions
    UNION ALL
    SELECT * FROM retargeting_sessions
)

SELECT COUNT(DISTINCT user_id) AS mau_unified
FROM all_sessions;
```

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01K58WFCYQJE3JVR6Q4G5P1T3V=%E6%A6%82%E8%A6%81 h_01K58WFCYQSX0YTSGWBC02TCG1=%E6%B3%A8%E6%84%8F querying-for-active-unique-users=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%81%AA%E3%83%A6%E3%83%8B%E3%83%BC%E3%82%AF%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA h_01K58WFCYQ942VY9P70GHVG6SH=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%81%AA%E3%83%A6%E3%83%8B%E3%83%BC%E3%82%AF%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA calculate-daily-active-users-dau=%E6%97%A5%E6%AC%A1%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCdau%E3%81%AE%E7%AE%97%E5%87%BA h_01K58WFCYQ406CW66EEYPP5GFJ=%E6%97%A5%E6%AC%A1%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCdau%E3%81%AE%E7%AE%97%E5%87%BA query-for-dau-%E2%80%93-user-acquisition-ua=query-for-dau---user-acquisition-ua h_01K58WFCYQVXBZN97BWHA8FC3C=query-for-dau---user-acquisition-ua query-for-dau-%E2%80%93-retargeting=query-for-dau---retargeting h_01K58WFCYQ4XNKQ9CW4D3KV2E2=query-for-dau---retargeting query-for-dau-%E2%80%93-unified-ua-retargeting=query-for-dau---unified-ua-retargeting h_01K58WFCYQ0NM0E44531YDJBCH=query-for-dau---unified-ua-retargeting calculate-monthly-active-users-mau=%E6%9C%88%E6%AC%A1%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCmau%E3%81%AE%E7%AE%97%E5%87%BA h_01K58WFCYQ251WMSNSD0EYXV69=%E6%9C%88%E6%AC%A1%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCmau%E3%81%AE%E7%AE%97%E5%87%BA query-for-mau-%E2%80%93-user-acquisition-ua=query-for-mau---user-acquisition-ua h_01K58WFCYQAV6T3S7SABSTMYKS=query-for-mau---user-acquisition-ua query-for-mau-%E2%80%93-retargeting=query-for-mau---retargeting h_01K58WFCYQ4H5CFQPPC5JQKHTJ=query-for-mau---retargeting query-for-mau-%E2%80%93-unified-ua-retargeting=query-for-mau---unified-ua-retargeting h_01K58WFCYQA1W91CHM1PN31MFG=query-for-mau---unified-ua-retargeting" />
