---
title: 過去の集計データの取得可能期間
metadata:
  keywords:
    - Aggregated Data
    - Advertisers
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2023-05-24T08:38:43Z'
  edited_at: '2026-11-26T18:53:17Z'
  id: 15557418667537
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/15557418667537
---
> **概要：** AppsFlyerの各集計ダッシュボードやレポートで、過去のデータをどこまで取得できるかを確認します。

<div id="historical-aggregate-data-availability" />

## 過去の集計データの取得可能期間

以下の表に、AppsFlyerの各集計ダッシュボードやレポートで、過去のデータをどこまで取得できるかを示します。

2026年4月1日以降、クリック、インプレッション、インストールを含むLTV集計データの保持期間は、5年間から25か月（2年1か月）に変更されています。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/bulletin-aggregated-ltv-data-availability">お知らせ ｜ LTV集計データの取得可能期間</Anchor>を参照してください。

<table><thead><tr><th>レポート取得方法</th><th>過去データの取得可能期間</th></tr></thead><tbody><tr><td>オーバービューダッシュボード</td><td>25か月（2年1か月）</td></tr><tr><td>Master API</td><td><ul><li>LTVデータ：25か月（2年1か月）</li><li>コホートデータ（日次コホート）：2年間</li><li>アクティビティデータ：3年間</li></ul></td></tr><tr><td><p>Pull API</p><p>（集計レポート）</p></td><td>25か月（2年1か月）</td></tr><tr><td><p>データ出力ページ</p><p>（集計レポート）</p></td><td>25か月（2年1か月）</td></tr><tr><td>SKANオーバービュー</td><td>取得できる最も古いコンバージョンデータ：2020年11月1日</td></tr><tr><td>SKAN集計データAPI</td><td>取得できる最も古いコンバージョンデータ：2020年11月1日</td></tr><tr><td>Protect360ダッシュボード</td><td>Protect360の契約開始時点からのデータを取得可能</td></tr><tr><td>アクティビティダッシュボード</td><td><ul><li>3年間</li><li>概要タブ：1年間</li></ul></td></tr><tr><td>イベント</td><td>25か月（2年1か月）</td></tr><tr><td>リテンション</td><td>2年間</td></tr><tr><td>コホートダッシュボード</td><td><ul><li>日次コホート：2年間</li><li>週次・月次コホート：3年間</li></ul></td></tr><tr><td>Cohort API</td><td>日次コホート：2年間</td></tr><tr><td>コホートData Locker</td><td>該当なし\*</td></tr><tr><td>カスタムダッシュボード</td><td>25か月（2年1か月）</td></tr><tr><td>ピボットレポート</td><td><ul><li>LTVデータ：25か月（2年1か月）</li><li>アクティビティデータ：3年間</li></ul></td></tr><tr><td>コストETL</td><td>該当なし\*\*</td></tr><tr><td colspan="2"><p>\* Data Lockerのレポートは日次で送信され、過去1年間（Beta機能では3年間）にコンバージョンしたユーザーのコンバージョン、セッション、イベントを含みます。</p><p>\*\* コストETLのレポートは、1日に複数回送信されます。当日とその前の6日間（この記事では合わせて7日間と表記）に加え、14日前、29日前、88日前のコストデータを提供します。過去のデータを再取得することで、コストデータの更新や修正をレポートに反映できます。</p></td></tr></tbody></table>

<div data-zendesk-anchors="historical-aggregate-data-availability=%E9%81%8E%E5%8E%BB%E3%81%AE%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 h_01KYPDRP64DHB3RN8E51NTGPFE=%E9%81%8E%E5%8E%BB%E3%81%AE%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93" />
