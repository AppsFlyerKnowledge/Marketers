---
title: データ取得可能期間
metadata:
  keywords:
    - Advertisers
    - Premium Feature
    - Marketers
    - Raw Reports
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2022-01-04T03:33:13Z'
  edited_at: '2026-11-10T19:02:07Z'
  id: 4415473374865
  locale: ja
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/ja/articles/4415473374865
---
> **概要：** 取得できるデータは、レポートの種類と定められたデータ取得可能期間によって異なります。

<div id="data-availability-windows" />

## データ取得可能期間

* **データ取得可能期間**と**データ保持期間**は、意味が異なります。<Anchor target="_blank" href="https://www.appsflyer.com/legal/services-privacy-policy/">データ保持期間</Anchor>は、AppsFlyerのサーバー上でローデータを保持する期間を指し、データ取得可能期間よりも長く設定されています。
* 期間の長さは、ご契約のプランによって異なります。
* この記事の内容は、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">Data Locker</Anchor>には適用されません。

<div id="raw-data-availability-window" />

### ローデータの取得可能期間

Pull APIとローデータ出力ページで取得できるローデータは、データ取得可能期間内のものに限られます。期間の長さは、以下の表のとおりレポートの種類によって異なります。

| レポートのイベント種別 | レポートの例 | デフォルトのデータ取得可能期間 |
| --- | --- | --- |
| アトリビューション | オーガニックインストール、非オーガニックインストール、リターゲティングコンバージョン、アンインストール | 過去90日間のうち60日分 |
| アプリ内イベント | オーガニックアプリ内イベント、非オーガニックアプリ内イベント、リターゲティングアプリ内イベント | 過去90日間のうち31日分 |

<div id="aggregated-data-availability-window" />

### 集計データの取得可能期間

Pull APIと集計データ出力ページで取得できるデータは、データ取得可能期間内のものに限られます。期間の長さは、以下の表のとおりレポートの種類によって異なります。

| レポート | データ取得可能期間 |
| --- | --- |
| 集計レポート | <Anchor target="_blank" href="/marketers/ja/docs/bulletin-aggregated-ltv-data-availability">アプリの初回インストールから25</Anchor>か月間（2年1か月） |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/report-generation-quotas-rate-limitations">レポート生成数の上限</Anchor>

<div data-zendesk-anchors="data-availability-windows=%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 h_01HE0FT9CNECNKYMVX9ZJJ9DNV=%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 raw-data-availability-window=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 h_01HE0FT9CNS4N1GD1AYRBSRWPF=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 aggregated-data-availability-window=%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 h_01HE0FT9CPW91ASDH9MEW083ZH=%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD%E6%9C%9F%E9%96%93 h_01HE7S7VH4PC6FQAYKP6A0G4YY=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
