---
title: クロスプラットフォームコンバージョンレポート
metadata:
  keywords:
    - Marketers
    - Data Locker
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Data Locker
    - Cross-Platform Measurement
  created_at: '2026-09-02T07:11:54Z'
  edited_at: '2026-11-18T16:46:33Z'
  id: 50451304393617
  locale: ja
  section: Cross platform reports
  section_id: 50467263168657
  url: https://support.appsflyer.com/hc/ja/articles/50451304393617
---
> **At a glance:** クロスプラットフォームコンバージョンレポートでは、最後のタッチポイントだけでなく、コンバージョンをアシストした一連のエンゲージメントと収益に関する情報を含め、クロスプラットフォームの各コンバージョンに至るユーザージャーニーの全体像を確認できます。

<div id="about-the-report" />

## レポートの概要

クロスプラットフォームコンバージョンレポートは、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/set-customer-user-id">顧客ユーザーID（CUID）</Anchor>を使用してプラットフォーム間のデータを紐付け、ユーザー単位のコンバージョン記録を提供するローデータレポートです。これにより、最後のタッチポイントだけでなく、コンバージョンに至るユーザージャーニー全体を分析できます。

ユーザーベースのアトリビューションの流れと設定については、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-attribution">ユーザーベースのクロスプラットフォームアトリビューション</Anchor>をご覧ください。

<div id="report-fields" />

## レポートの項目

レポートに含まれる項目を確認するには、<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRTFg6HXtHNYwegAjMysjybPbRk4IO8uflwvbGvR_xb11BcCrCWQ7i3xZD_Y2iiYSsx_MjTPN0E_Bmk/pub?gid=670907846&single=true&output=csv">レポートのサンプル</Anchor>をダウンロードしてください。

サンプルには、レポートのすべての項目と値が含まれています。各項目の定義については、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">項目の定義一覧</Anchor>をご覧ください。

レポートの項目は、次の3つのグループに分かれています。

* **クロスプラットフォームコンバージョンの項目：** メディアソース、キャンペーン、広告、地域、デバイス、CUID、コンバージョンタイプ、収益、クロスプラットフォームコンバージョンのタイムスタンプ、および関連する識別子。
* **アシストの項目（1、2、3）：** 3つのアシストそれぞれに対応するメディアソース、キャンペーン、広告セット、広告、代理店、チャネル、エンゲージメントのタイプとサブタイプ、サイトID、イベント時刻。これらの項目名には、`<field>__assist_1`、`<field>__assist_2`、`<field>__assist_3`という命名規則を使用します。
* **付加情報の項目：** ユーザー単位の生涯価値（LTV）の分析と、イベント単位の分析に使用できます。たとえば、これらの項目をユーザーのコンバージョン記録と結合すると、プラットフォームをまたいだユーザーごとのLTVを確認できます。

<div id="report-data-freshness" />

## レポートデータの更新頻度

このレポートは、4時間ごとにバッチ処理を実行します。各バッチ処理では、直前の4時間枠にデータベースに取り込まれたイベントを処理します。たとえば、午前8時のバッチ処理では、午前3時から午前7時までにデータベースに取り込まれたイベントを処理します。

バッチ処理では、イベントを対応する1時間ごとのレポートに振り分けます。たとえば、午前3時から午前4時までにデータベースに取り込まれたイベントは、午前3時分のレポートに含まれます。

> 📘 **Note**
>
> 通常、イベントが実際に発生してからデータベースに取り込まれるまでには、わずかな遅延があります。このレポートでは、時間帯ごとに正確かつ一貫した分類を行うため、データベースへの取り込み時刻を使用します。

<div id="example-the-8-am-batch-run" />

### 例 ｜ 午前8時のバッチ処理

| 日付 | レポートの対象時間帯 | 利用可能になる時刻 | 対象イベントの発生時間帯 | 対象イベントのデータベース取り込み時間帯 |
| --- | --- | --- | --- | --- |
| 2025-10-01 | 3:00 | 9:00 | 2:00-4:00 | 3:00-4:00 |
| 2025-10-01 | 4:00 | 9:00 | 3:00-5:00 | 4:00-5:00 |
| 2025-10-01 | 5:00 | 9:00 | 4:00-6:00 | 5:00-6:00 |
| 2025-10-01 | 6:00 | 9:00 | 5:00-7:00 | 6:00-7:00 |

この例に関する注意点：

* 各イベントに関連するCUIDを付加する時間を確保するため、バッチ実行直前の1時間に取り込まれたイベントは、そのバッチでは処理しません。上の例では、午前8時のバッチ処理で、午前3時から午前7時までにデータベースに取り込まれたイベントを処理します。午前7時から午前8時までにデータベースに取り込まれたイベントは、このバッチでは処理されません。
* バッチ実行後の1時間に内部処理でバッチが更新されるため、レポートはバッチ実行の1時間後に利用可能になります。上の例では、午前8時のバッチ処理のレポートは午前9時に利用可能になります。

<div id="subscribe-to-the-report" />

## レポートの出力設定

レポートの出力を有効にするには：

1. AppsFlyerのサイドメニューで、［**データ出力**］＞［**Data Locker**］を選択します。
2. ［**Data Lockerの出力内容**］の領域で、［**アドバンスレポート**］セクションまでスクロールします。
3. ［**クロスプラットフォームコンバージョン**］を選択します。

<div id="access-the-report-data-in-your-cloud-bucket" />

## クラウドバケット内のレポートデータへのアクセス

レポートのパスは、次のフォルダー階層で構成されます。

```text
<bucket-name>/<DataLocker connection name>/t=conversions_user_level_cross_platform/dt=<yyyy-mm-dd>/h=<hour>/
```

<div id="business-intelligence-bi-developer-considerations" />

## ビジネスインテリジェンス（BI）開発者向けの注意事項

このレポートにデータベースやダッシュボードを接続する場合は、次の点に注意してください。

* 1時間ごとのレポートには、それぞれ重複のないコンバージョン記録が含まれます。すべてのレポートを、1時間ごと、または1日ごとに取得してください。
* アシストの項目（`__assist_1`、`__assist_2`、`__assist_3`）には、基となるコンバージョンデータに基づき、各コンバージョンをアシストしたエンゲージメントが記録されます。これらを使用して、各コンバージョンに至るタッチポイントの順序を再現できます。
* このレポートでは、収益を3つの通貨で提供します。`revenue_usd`（米ドルに換算）、`revenue_value_original`（イベント報告時の通貨。`revenue_currency_original`を参照）、`revenue_value_customer`（指定した通貨。`currency_customer`を参照）です。レポートの用途に合うものを使用してください。
* このレポートには、コスト関連の項目（コスト、クリック数、インプレッション数）は含まれません。これらは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports">コストETLレポート</Anchor>から取得してください。
* このレポートでは、すべてのアプリのデータを1つのファイルで提供します。アプリIDの項目を使用してアプリごとにデータを分けるか、Data Lockerでアプリごとに出力するように設定してください。<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#app-segregation">全アプリをまとめて出力する方式</Anchor>を推奨します。

<div data-zendesk-anchors="h_01=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A6%82%E8%A6%81 about-the-report=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A6%82%E8%A6%81 h_02=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE report-fields=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E9%A0%85%E7%9B%AE h_03=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 report-data-freshness=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%9B%B4%E6%96%B0%E9%A0%BB%E5%BA%A6 h_07=%E4%BE%8B--%E5%8D%88%E5%89%8D8%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86 example-8am-batch-run=%E4%BE%8B--%E5%8D%88%E5%89%8D8%E6%99%82%E3%81%AE%E3%83%90%E3%83%83%E3%83%81%E5%87%A6%E7%90%86 h_04=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E8%A8%AD%E5%AE%9A subscribe-to-the-report=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E8%A8%AD%E5%AE%9A h_05=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 access-report-data-cloud-bucket=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_06=%E3%83%93%E3%82%B8%E3%83%8D%E3%82%B9%E3%82%A4%E3%83%B3%E3%83%86%E3%83%AA%E3%82%B8%E3%82%A7%E3%83%B3%E3%82%B9bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 bi-developer-considerations=%E3%83%93%E3%82%B8%E3%83%8D%E3%82%B9%E3%82%A4%E3%83%B3%E3%83%86%E3%83%AA%E3%82%B8%E3%82%A7%E3%83%B3%E3%82%B9bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85" />
