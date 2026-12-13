---
title: アドバンスレポートでの従来のレポートの再現
metadata:
  keywords:
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2026-06-15T08:16:54Z'
  edited_at: '2026-11-10T19:05:08Z'
  id: 47741416390161
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/47741416390161
---
> **概要：** Data Lockerの従来のローデータレポート（Classic reports）から移行する場合に、<Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">アドバンスレポート</Anchor>で各レポートを再現するためのフィルター設定を説明します。

<div id="overview" />

## 概要

従来のData Lockerでは、ユーザージャーニーが多数の個別トピックのレポートに分かれていました。アドバンスレポートは、これらをデータプロダクトごとに1つのレポートに統合し、レポート単位のフィルターで対象を絞り込みます。

3種類のアドバンスレポートと、それぞれが置き換える従来のトピックは以下のとおりです。

* **エンゲージメント**の**アドバンスレポート**は、従来のクリックとインプレッションのトピックに代わるものです。
* **コンバージョン**の**アドバンスレポート**は、従来のインストール、リターゲティングコンバージョン、CTVインストールのトピックに代わるものです。
* **エンドユーザーイベント**の**アドバンスレポート**は、従来のアプリ内イベント、セッション、CTVアプリ内イベント、CTVセッション、アンインストールのトピックに代わるものです。

特定の従来のレポートを再現するには、以下の各セクションで説明するレポート単位のフィルターを適用します。各レポートで利用できるすべてのフィルターは、<Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports#レポート単位のフィルター">レポート単位のフィルター</Anchor>を参照してください。

<div id="recreate-classic-reports-in-the-engagements-advanced-report" />

## エンゲージメントのアドバンスレポートでの再現

エンゲージメントのアドバンスレポートで、**Campaign type**フィルターを従来のレポートのカテゴリ（User acquisitionまたはRetargetingなど）に、**Engagement type**フィルターをイベントの種類（ClicksまたはImpressionsなど）に合わせて設定します。

| 従来のレポート | Campaign typeフィルター | Engagement typeフィルター |
| --- | --- | --- |
| ユーザー獲得 ｜ クリック | ユーザー獲得 | `Click` + `Engaged click` |
| ユーザー獲得 ｜ インプレッション | ユーザー獲得 | `View` + `Engaged view` |
| リターゲティング ｜ クリック | リターゲティング | `Click` + `Engaged click` |
| リターゲティング ｜ インプレッション | リターゲティング | `View` + `Engaged view` |

<div id="recreate-classic-reports-in-the-conversions-advanced-report" />

## コンバージョンのアドバンスレポートでの再現

コンバージョンのアドバンスレポートで、**Conversion type**フィルターを従来のレポートのカテゴリ（User acquisitionまたはRetargetingなど）に、**Platform group**フィルターをプラットフォーム（MobileまたはCTVなど）に合わせて設定します。

| 従来のレポート | Conversion typeフィルター | Platform groupフィルター | 備考 |
| --- | --- | --- | --- |
| ユーザー獲得 ｜ インストール | ユーザー獲得 | Mobile | <ul><li>`conversion_name`フィールドの値は`INSTALL`です。</li><li>オーガニックと非オーガニックのインストールが含まれます。</li></ul> |
| リターゲティング ｜ コンバージョン | リターゲティング | Mobile | <ul><li>`conversion_name`フィールドの値は`RE-ENGAGEMENT`または`RE-ATTRIBUTION`です。</li><li>非オーガニックのみが含まれます。</li></ul> |
| CTV ｜ インストール | ユーザー獲得 | CTV | <ul><li>`conversion_name`フィールドの値は`INSTALL`です。</li><li>オーガニックと非オーガニックのインストールが含まれます。</li></ul> |

<div id="recreate-classic-reports-in-the-end-user-events-advanced-report" />

## エンドユーザーイベントのアドバンスレポートでの再現

エンドユーザーイベントのアドバンスレポートで、**Conversion type**フィルターを従来のレポートのカテゴリ（User acquisitionまたはRetargetingなど）に、**Platform group**フィルターをプラットフォーム（MobileまたはCTVなど）に合わせて設定します。

| 従来のレポート | End user event typeフィルター | Conversion typeフィルター | Platform groupフィルター | 備考 |
| --- | --- | --- | --- | --- |
| ユーザー獲得 ｜ アプリ内イベント | `In-app` | ユーザー獲得 | Mobile | <ul><li>オーガニックと非オーガニックのアプリ内イベントが含まれます。</li></ul> |
| リターゲティング ｜ アプリ内イベント | `In-app` | リターゲティング | Mobile | <ul><li>非オーガニックのみが含まれます。</li><li>複数回配信されたリターゲティングイベントの重複を排除するには、**Is primary attribution**を`True`に設定します。</li></ul> |
| ユーザー獲得 ｜ セッション | `Session` | ユーザー獲得 | Mobile | <ul><li>オーガニックと非オーガニックのセッションが含まれます。</li></ul> |
| リターゲティング ｜ セッション | `Session` | リターゲティング | Mobile | <ul><li>非オーガニックのみが含まれます。</li></ul> |
| CTV ｜ アプリ内イベント | `In-app` | 任意の値 | CTV |  |
| CTV ｜ セッション | `Session` | 任意の値 | CTV |  |

<div id="traits-and-limitations" />

## 特徴と制限事項

| 項目 | 説明 |
| --- | --- |
| 再現できないレポート | クロスプラットフォームのエンゲージメント、再インストール、オーガニック再インストールは、アドバンスレポートでは再現できません。 |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">Data Lockerのアドバンスレポートについて</Anchor>

<div data-zendesk-anchors="about-recreating-classic-reports=%E6%A6%82%E8%A6%81 h_01KV55PGFSSE3GWZ9ZW0TXSVNB=%E6%A6%82%E8%A6%81 reproduce-classic-reports-in-the-engagements-advanced-report=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE h_01KV55PGFSBHV59ZA7KFVQVM1S=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE reproduce-classic-reports-in-the-conversions-advanced-report=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE h_01KV55PGFSK35M9XC7EHVDX53X=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE reproduce-classic-reports-in-the-end-user-events-advanced-report=%E3%82%A8%E3%83%B3%E3%83%89%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE h_01KV55PGFSCD4AQQWRBY0MHJGK=%E3%82%A8%E3%83%B3%E3%83%89%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E5%86%8D%E7%8F%BE traits-and-limitations=%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KV55PGFSF8QVSBAWA3XN7A8W=%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KV8SEHV9KVY6R5HQA6K2M2JZ=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
