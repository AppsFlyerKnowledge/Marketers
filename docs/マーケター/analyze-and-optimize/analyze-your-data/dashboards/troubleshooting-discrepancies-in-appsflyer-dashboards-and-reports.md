---
title: AppsFlyerのダッシュボードとレポートのデータ差異の解消
metadata:
  keywords:
    - dashboard
    - activity
    - Advertisers
    - ltv
    - life time value
    - lifetime value
    - lifetime
    - Agencies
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
  created_at: '2017-11-07T12:42:27Z'
  edited_at: '2026-11-26T18:36:49Z'
  id: 115005600889
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/115005600889
---
> **概要：** 異なるダッシュボードやレポートのデータを比較したときに、差異が生じる理由を説明します。多くの場合、一方が生涯価値（LTV）データ、もう一方がアクティビティデータであることが原因です。 LTVデータは、指定した日付範囲内に発生したインストールに紐づくデータです。アクティビティデータは、指定した日付範囲内に発生したイベントのデータです。

<div id="about-data-differences-and-discrepancies" />

## データの違いと差異について

異なるダッシュボードやレポートを比較した際の差異は、一般に、同じ条件のデータを比較していないことによって生じます。以下を確認し、比較条件が揃っているかをチェックしてください。

* アプリのプラットフォーム（Android、iOS、CTVなど）は同じか？
* アプリIDは同じか？
* ダッシュボードやデータのフィルターは同じか？
* 通貨は同じか？
* タイムゾーンは同じか？
* <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support">データの更新頻度</Anchor>は同じか？
* 比較しているのは<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview#toolapi-comparison">集計データ</Anchor>か、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータ</Anchor>か？
* データはLTVベースか、アクティビティベースか？

特に多い原因の1つが、LTVベースのダッシュボードやレポートを、アクティビティベースのものと比較していることです。 LTVとアクティビティの違いについては、以下をご覧ください。

<div id="ltv-vs-activity" />

## LTVとアクティビティの違い

ユーザーのイベントデータを分析する方法には、2種類あります。イベントデータとは、アプリ内購入、登録、レベルのクリアなど、インストール後にユーザーが行ったアクションに関するデータです。 AppsFlyerでは、ユーザー獲得日またはイベント発生日でグループ化したイベントデータを利用できます。

* ユーザー獲得日でグループ化したインストール後のイベントデータを、生涯価値（LTV）データと呼びます。
* イベント発生日でグループ化したインストール後のイベントデータを、アクティビティデータと呼びます。

**注意**：インストール自体は、LTVとアクティビティのどちらにも該当しません。

どちらも広告主に役立つデータですが、用途が異なります。そのため、両方を利用できます。

<div id="ltv-data" />

### LTVデータ

* LTVデータは、指定した日付範囲内にコンバージョンまたはインストールしたユーザーが、その後の利用期間全体で実行したイベントのデータです。日付範囲はユーザーがインストールした期間を指し、そのユーザーが顧客としてどの程度の価値をもたらしたかを示します。指定した日付より前にコンバージョンまたはインストールしたユーザーの場合、指定した日付範囲内にイベントを実行していても、LTVベースのダッシュボードやレポートには表示されません。
* LTVデータでは、メディアソースごとに**獲得したユーザーの質**を確認できます。キャンペーンの最適化には、LTVデータが欠かせません。

<div id="activity-data" />

### アクティビティデータ

* アクティビティデータは、指定した日付範囲内のユーザー行動を示します。つまり、指定した日付範囲内に、アプリのアクティブユーザーがどのイベントを実行したかを示すデータです。ユーザーのコンバージョン日やインストール日が、指定した日付範囲外であっても対象となります。
* アクティビティデータでは、発生したイベントを時系列で確認できるため、特定の日付範囲内のメディアソース全体の成果を計測するのに役立ちます。例えば、特定の月に、アプリの全ユーザーが実行した購入イベントの数を確認できます。
* 当月と過去の月のユーザー行動を比較する際にも利用できます。

<div id="the-train-analogy" />

> 📄 **列車に例えた説明**
>
> 列車に例えると、アクティビティデータとLTVデータの違いを理解しやすくなります。
>
> **アクティビティ：** 目の前を列車が通り過ぎる場面を想像してください。列車が通り過ぎる間だけ、乗客が行うアクションを観察できます。これがアクティビティデータです。
>
> <Image align="center" alt="activity_data.jpg" src="https://files.readme.io/70a37d5dc16f0817d137f9011be9af5360bd7c4d2469a8abf9430fe69b2671c3-360002436957.jpg" width="400px" />
>
> **LTV**：今度は、観察者として列車に乗り込む場面を想像してください。列車は複数の車両に分かれています。
>
> * 始発駅のホームから、他の乗客と一緒に1つの車両に乗り込みます。これがインストールにあたります。
> * 移動中、その車両の乗客が行うすべてのアクションを観察できます。乗客が列車を降りるまで、その人の行動を観察し続けます。降車がアンインストールにあたります。
> * 別の車両の乗客は、自分より前または後に乗車したため、その行動は観察できません。これがLTVデータです。
>
> <Image align="center" alt="ltv_data.jpg" src="https://files.readme.io/78925644f263b6d5ea5630a09e0b2155d153ce2c4b3060be5c8d7cb9ba0ce4e6-360002436977.jpg" width="400px" />

<div id="appsflyer-dashboards-and-reportsltv-or-activity" />

### AppsFlyerの各ダッシュボード・レポートのデータ種別

ダッシュボードでは、非オーガニックトラフィックを最適化できます。マーケターは一般にLTVベースで成果を計測するため、ほとんどのダッシュボードがLTVベースになっています。すべての集計データレポートはLTVベース、すべてのローデータレポートはアクティビティベースです。

各ダッシュボードとレポートのデータ種別は、以下のとおりです。

| データソース | データ種別 |
| --- | --- |
| オーバービューダッシュボード | LTV |
| マイダッシュボード | LTV |
| SKANオーバービュー | LTV |
| Protect360のインストール | LTV |
| Protect360のアプリ内イベント | アクティビティ |
| アクティビティダッシュボード | アクティビティ |
| イベントダッシュボード | LTV |
| カスタムダッシュボード | LTV |
| リテンション | LTV |
| コホート | LTV |
| 集計データのパフォーマンスレポート | LTV |
| ローデータレポート | アクティビティ |
| リターゲティングレポート | LTV |
| Protect360の不正防止レポート | アクティビティ |
| Master API｜キャンペーンの成果KPI | 両方 |
| Pivotテーブル | 両方 |

<div id="compare-data-between-different-dashboards-and-reports" />

## 異なるダッシュボード・レポート間のデータ比較

以下では、異なるダッシュボードやレポートのデータを比較する方法と、差異の原因を特定・解消して、効果的に比較条件を揃える方法を説明します。

<div id="compare-ltv-and-activity-data-in-appsflyer" />

<Accordion title="AppsFlyerのLTVデータとアクティビティデータの比較">

AppsFlyerのLTVデータとアクティビティデータを比較する際は、以下の2つの違いを考慮する必要があります。

1. アクティビティデータには、**日付範囲より前に発生したインストール**に紐づくイベントが含まれます。
2. LTVデータには、**日付範囲より後に発生したイベント**が含まれます。

正しく比較するには、この2つの違いを解消する必要があります。アクティビティデータからLTVデータを取り出すか、逆にLTVデータからアクティビティデータを取り出すことで、比較条件を揃えられます。**注意**：同様のデータソースであっても、レポートの生成時刻の違いによって、わずかな差異が生じる場合があります。

<div id="to-retrieve-ltv-data-out-of-raw-activity-data" />

#### アクティビティのローデータからLTVデータを取り出すには：

1. AppsFlyerのサイドメニューで、**レポート** > **ローデータ出力**を選択します。
2. 日付範囲の**終了日を当日に設定**します。これにより、違い2を解消できます。
3. アプリ内イベントのローデータレポートをダウンロードします。
4. **Install time**列で絞り込み、日付範囲の開始日より前に発生したインストールを除外します。これにより、違い1を解消できます。

<div id="to-retrieve-activity-data-out-of-ltv-data" />

#### LTVデータからアクティビティデータを取り出すには：

1. **AppsFlyerで、指定した日付範囲内にインストールの送信を開始したメディアソースを選択**します。これにより、違い1を解消できます。  
   これにより、指定した日付範囲より前のインストールに紐づく、期間内のイベントをアクティビティデータから除外できます。
2. **日付範囲の終了日を当日に設定**します。これにより、違い2を解消できます。  
   これにより、指定した日付範囲内のインストールに紐づく、期間終了後のイベントがLTVデータに含まれなくなります。

</Accordion>

<div id="compare-different-appsflyer-aggregated-data-dashboards-and-reports" />

<Accordion title="AppsFlyerの異なる集計データダッシュボード・レポートの比較">

AppsFlyerの異なる集計データダッシュボードやレポートのデータを比較する際も、LTVとアクティビティの違いが差異の原因になることがあります。

地域別に集計する場合は、地域の基準が差異の原因になることもあります。AppsFlyerのダッシュボードではインストールが発生した地域、ローデータレポートではイベントが発生した地域を基準に集計するためです。

ただし、それ以外の原因がある場合もあります。<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview#toolapi-comparison">詳細は、集計レポートの方式の比較をご覧ください。</Anchor>

</Accordion>

<div id="compare-appsflyer-data-with-external-data" />

<Accordion title="AppsFlyerデータと外部データの比較">

GoogleやAppleなど、大半のデータソースが表示するのは、LTVデータではなくアクティビティデータです。そのため、外部データとAppsFlyerデータを比較する場合は、通常、AppsFlyerのローデータレポートで利用できるアクティビティデータを使用します。

Meta Adsでは、インストール後28日間に限ったLTVデータが提供されている点に留意してください。

AppsFlyerデータと外部データの差異には、他の原因がある場合もあります。関連情報：

* <Anchor target="_blank" href="/marketers/ja/docs/google-analytics-integration-discrepancies">Google Analyticsとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/meta-ads-discrepancies">Meta Adsとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/snapchat-integration-discrepancies">Snapchatとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-faq-and-discrepancies">Google Adsとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/x-ads-formerly-twitter-ads-faq-and-discrepancies">X Adsとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/attribution-discrepancies-between-tiktok-for-business-and-appsflyer">TikTokとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/resolve-appsflyer-app-stores-discrepancies">アプリストアとのデータ差異</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/discrepancies-between-appsflyer-and-third-party-platforms">サードパーティプラットフォームとのデータ差異</Anchor>

</Accordion>

<div id="compare-inapp-event-raw-data-with-the-activity-view" />

<Accordion title="アプリ内イベントのローデータとアクティビティビューの比較">

アプリ内イベントは、ダッシュボードのLTVビューとアクティビティビューの両方に表示されます。ただし、それぞれのカウント方法が異なります。  
ローデータとイベント数を照合する際は、必ずアクティビティダッシュボードまたはマイダッシュボードのアクティビティビューと比較してください。これらのビューでは、イベントが発生した日の実行回数を確認できます。

ローデータの絞り込みが不適切な場合、特にリターゲティングイベントで差異が生じやすくなります。

<div id="reconcile-raw-data-with-activity-event-metrics" />

#### **ローデータとアクティビティのイベント指標の照合**

アプリ内イベントの合計を比較するには：

1. **必要なローデータレポートを抽出します。**

* 非オーガニックのアプリ内イベント
* リターゲティングのアプリ内イベント
* オーガニックのアプリ内イベント

2. **リターゲティングイベントを絞り込み、重複カウントを防ぎます。**  
   リターゲティングでは、二重アトリビューションが発生します。 1つのアプリ内イベントが、以下の両方にアトリビューションされます。

* リターゲティングのメディアソース（**プライマリアトリビューション**）
* 最初のインストールを促したメディアソース（**セカンダリアトリビューション**）

レポート間で同じイベントを重複してカウントしないよう、ローデータで**Is primary attribution = True**を条件に絞り込みます。  
UAレポートを集計する前にこのフィルターを適用し、プライマリアトリビューションのレコードだけを含めます。これにより、リターゲティングイベントの重複によって合計値が過大になるのを防げます。

3. **イベントの合計を集計します。**  
   フィルター適用後の各データセットのイベント数を合計します。
4. **集計した合計値**を、**アクティビティダッシュボード**に表示されるイベント数と比較します。

</Accordion>

<div data-zendesk-anchors="ltv-vs-activity=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%95%E3%81%84%E3%81%A8%E5%B7%AE%E7%95%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HKA0R42YZMAM5Y20B7T2JCDZ=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%95%E3%81%84%E3%81%A8%E5%B7%AE%E7%95%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01J5WGZ13WPMNSB1NA0SMA77WJ=ltv%E3%81%A8%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E9%81%95%E3%81%84 ltv-data=ltv%E3%83%87%E3%83%BC%E3%82%BF h_01HKA0R42YQ2CJS67MDQSJHKEW=ltv%E3%83%87%E3%83%BC%E3%82%BF activity-data=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%87%E3%83%BC%E3%82%BF h_01HKA0R42Y987PJRM70M7DFJ98=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%87%E3%83%BC%E3%82%BF h_01J5WGZ13W5W8NJ1CRZQPHY939=%E5%88%97%E8%BB%8A%E3%81%AB%E4%BE%8B%E3%81%88%E3%81%9F%E8%AA%AC%E6%98%8E appsflyer-dashboards%E2%80%94ltv-or-activity=appsflyer%E3%81%AE%E5%90%84%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E7%A8%AE%E5%88%A5 h_01HKA0R42Y558BQ45Y9MFZHZM0=appsflyer%E3%81%AE%E5%90%84%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E7%A8%AE%E5%88%A5 compare-data-between-different-dashboards-and-reports=%E7%95%B0%E3%81%AA%E3%82%8B%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E9%96%93%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%AF%94%E8%BC%83 h_01J5WKA06A7XYFN07V60VQ4FY5=%E7%95%B0%E3%81%AA%E3%82%8B%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E9%96%93%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%AF%94%E8%BC%83 h_01J5WHVQSNEA2WK83RBRDM1GT3=compare-ltv-and-activity-data-in-appsflyer retrieving-ltv-data-out-of-raw-activity-data=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8B%E3%82%89ltv%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99%E3%81%AB%E3%81%AF h_01HKA0R42Z3ZSMEM7T5F0V3VM7=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8B%E3%82%89ltv%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99%E3%81%AB%E3%81%AF retrieving-activity-data-out-of-ltv-data=ltv%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99%E3%81%AB%E3%81%AF h_01HKA0R42ZHFM4RHG78GE51XK3=ltv%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E3%82%8A%E5%87%BA%E3%81%99%E3%81%AB%E3%81%AF h_01J5WK0AEN2N6J4P06CC3DMWPJ=compare-different-appsflyer-aggregated-data-dashboards-and-reports h_01J5WHVQSNZW66CQ4VGQGAKZB1=compare-appsflyer-data-with-external-data h_01KCNZWKFAWQ3KBJPCXP4BP8RM=compare-inapp-event-raw-data-with-the-activity-view reconcile-raw-data-with-activity-event-metrics=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E6%8C%87%E6%A8%99%E3%81%AE%E7%85%A7%E5%90%88 h_01KCNZXRJKTGPH104H5Y1QNTM9=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%A8%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E6%8C%87%E6%A8%99%E3%81%AE%E7%85%A7%E5%90%88" />
