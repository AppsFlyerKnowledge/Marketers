---
title: People-Based AttributionとGoogle Analyticsの比較
metadata:
  keywords:
    - Google Analytics
    - People Based Analysis
    - People Based Attribution
    - People Based Attribution SDK
    - Developers
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-03-28T07:22:04Z'
  edited_at: '2026-11-18T18:25:56Z'
  id: 360001305617
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360001305617
---
> **概要：** People-Based Attribution（PBA）とGoogle Analyticsの違いを説明します。

<div id="pba-compared-to-google-analytics" />

## PBAとGoogle Analyticsの比較

PBAとGoogle Analyticsは、Web分析とコンバージョン計測のためのソリューションです。それぞれ、計測で重視する点が異なります。 PBAには、さらに以下のようなメリットがあります。

* PBAは、アトリビューション計測を専門とする、独立した中立的なアトリビューション基盤です。 PBAは、Webサイトにユーザーを誘導したメディアソースやキャンペーンに、コンバージョンと収益をアトリビューションします。
* Google Analyticsは、Web分析に重点を置いています。ユーザー行動に関するデータを収集、分析、集計します。 Google Analyticsでは、たとえばユーザー行動、ファネル、Webイベントなどを分析できます。

<div id="benefits-of-pba-over-google-analytics" />

### Google Analyticsと比較したPBAのメリット

Google Analyticsと比較したPBAのメリットは、以下のとおりです。

* PBAでは、以下を利用できます。
  * Web-to-App計測。この指標から、Webサイトからアプリに移行したユーザー数がわかります。また、Webサイト訪問後にアプリをインストールしたユーザーを、どのメディアソースやキャンペーンがWebサイトに誘導したのかも把握できます。
  * 自社のBIシステムに取り込める、<Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">コンバージョンとイベントのローデータ</Anchor>。これにより、独自の分析を柔軟に行えます。

<div id="reasons-for-differences" />

### データに差異が生じる原因

PBAとGoogle Analyticsのデータを比較する際は、以下に示すデータ差異の原因を確認してください。

<div id="sdk-implementation" />

#### SDKの実装

PBAとGoogle Analyticsの実装方法によって、収集されるデータが異なる場合があります。

<div id="google-analytics-shows-more-sessions-and-visitors" />

<Accordion title="Google Analyticsのセッション数と訪問者数が多い">

<div id="cause" />

#### 原因

Google AnalyticsがWeb SDKより先に読み込まれると、すぐに離脱したユーザーや滞在時間が短いユーザーが、PBAでは計上されない場合があります。そのため、セッション数と訪問者数に差異が生じます。

<div id="solution" />

#### 解決方法

Web SDKができるだけ早く読み込まれるように配置することを強く推奨します。

<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#webサイトへのweb-sdkの実装">SDKを直接読み込む場合も、Google Tag Manager経由で読み込む場合も</Anchor>、読み込みの遅れによって大きな差異が生じる可能性があります。

</Accordion>

<div id="google-analytics-shows-more-data-for-sessions-campaign-and-conversions" />

<Accordion title="Google Analyticsのセッション、キャンペーン、コンバージョンのデータが多い">

<div id="cause-1" />

#### 原因

Web SDKが一部のページにしか実装されていません。一方、Google Analyticsはすべてのページに実装されています。この場合、Google AnalyticsはWebサイト全体のデータを収集しますが、Web SDKは一部のページのデータしか収集しません。そのため、セッション、訪問者、キャンペーン、コンバージョンのデータに差異が生じます。

<div id="solution-1" />

#### 解決方法

WebサイトのすべてのページにWeb SDKを実装してください。

</Accordion>

<div id="dashboard-settings" />

### ダッシュボードの設定

タイムゾーンやデータフィルターなどのダッシュボード設定によって、データの表示が異なる場合があります。

<div id="timezone-settings-discrepancies-in-data" />

<Accordion title="タイムゾーン設定によるデータの差異">

<div id="cause-2" />

#### 原因

Google AnalyticsとPBAダッシュボードのタイムゾーン設定が異なると、データに差異が生じる場合があります。

<div id="example" />

> 📄 **例**
>
> AppsFlyerダッシュボードがUTC、Google Analytics（GA）ダッシュボードがUTC+13に設定されているとします。この場合、GAダッシュボードはAppsFlyerダッシュボードより1日先の日付になります。
>
> そのため、AppsFlyerダッシュボードで3月2日に表示されるデータをGAダッシュボードで表示するには、期間フィルターで3月3日を選択する必要があります。

<div id="solution-2" />

#### 解決方法

AppsFlyerとGoogle Analyticsのタイムゾーン設定を揃えてください。

</Accordion>

<div id="data-filters--discrepancies-in-data" />

<Accordion title="データフィルターによるデータの差異">

<div id="issue" />

#### 問題

AppsFlyerとGoogle Analyticsはどちらも、日付、アトリビューション先のメディアソース、キャンペーン、イベントでデータを絞り込めます。 AppsFlyerとGoogle Analyticsで異なるフィルターを適用すると、同じデータでも表示内容が異なる場合があります。

<div id="solution-3" />

#### 解決方法

2つのダッシュボードのデータを比較する際は、データにフィルターが適用されていないことを確認してください。

</Accordion>

<div id="conversions-and-events" />

### コンバージョンとイベント

アトリビューションモデル、ルックバック期間、イベントの送信方法、Cookie設定の違いは、いずれもデータの収集や処理に影響する場合があります。

<div id="lookback-window-discrepancies-in-conversion-measurement" />

<Accordion title="ルックバック期間によるコンバージョン計測の差異">

<div id="cause-3" />

#### 原因

Google AnalyticsとPBAでルックバック期間が異なると、アトリビューションデータに差異が生じる場合があります。

<div id="solution-4" />

#### 解決方法

PBAのルックバック期間は、常に30日です。 Google Analyticsで<Anchor target="_blank" href="https://support.google.com/analytics/answer/1665189">アトリビューションモデルを選択する</Anchor>際は、ルックバック期間を30日に設定してください。

</Accordion>

<div id="attribution-model--discrepancies-in-conversion-measurement" />

<Accordion title="アトリビューションモデルによるコンバージョン計測の差異">

<div id="cause-4" />

#### 原因

PBAとGoogle Analyticsでアトリビューションモデルが異なると、アトリビューションデータに差異が生じる場合があります。

<div id="solution-5" />

#### 解決方法

Google Analyticsでは、複数の<Anchor target="_blank" href="https://support.google.com/analytics/answer/1665189?hl=en">デフォルトのアトリビューションモデル</Anchor>から選択できます。一方、PBAは、直接流入を除く最後のタッチを採用し、ルックバック期間を30日とするアトリビューションモデルを使用します。 Google Analyticsでも、直接流入を除く最後のタッチを採用するアトリビューションモデルを選択してください。

</Accordion>

<div id="sending-events" />

<Accordion title="イベントの送信">

<div id="issue-1" />

#### 問題

Google Analytics SDKとWeb SDKは、どちらもイベントを送信できます。 Google AnalyticsとPBAでイベント送信のロジックが異なると、差異が生じる場合があります。

<div id="solution-6" />

#### 解決方法

イベントの送信時は、以下を確認してください。

* 両方に同じトリガーを適用していること。
* Google AnalyticsとPBAの両方にイベントを送信していること。

Web SDKでイベントを送信する方法は、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#イベント記録の仕組み">こちら</Anchor>を参照してください。

</Accordion>

<div id="cookies" />

<Accordion title="Cookie">

PBAとGoogle Analyticsは、どちらもCookieを使用してユーザーを識別します。

<div id="cookie-settings-in-google-analytics" />

#### Google AnalyticsのCookie設定

Cookie設定はGoogle Analytics SDKに自動管理させることを推奨しますが、<Anchor target="_blank" href="https://developers.google.com/analytics/devguides/collection/analyticsjs/cookies-user-id">設定を手動で変更する</Anchor>こともできます。 Cookie設定を変更すると、差異が生じる場合があります。

<div id="setting-cookie-expiration" />

#### Cookieの有効期限の設定

Google Analyticsでは、Cookieの有効期限を設定できます。 Google AnalyticsのCookieがWeb SDKのCookieより早く期限切れになるように設定すると、差異が生じる場合があります。

<div id="example-1" />

> 📄 **例**
>
> Markさんは1年以上にわたりWebサイトを継続的に訪問しており、有料コンテンツへの登録を検討しています。
>
> 開発者は、Google AnalyticsのCookieの有効期限を1年に設定しています。一方、Web SDKのCookieの有効期限は2年です。
>
> Markさんが登録してコンバージョンが記録される時点では、Google AnalyticsのCookieはすでに期限切れとなり、新しいCookieが設定されます。
>
> その結果、Google Analyticsでは、どちらもMarkさんである2人のユーザーが記録され、そのうち1人にだけコンバージョンが関連付けられます。一方、PBAではMarkさんを1人のユーザーとして記録し、そのユーザーにコンバージョンを関連付けます。
>
> このため、Google Analyticsのコンバージョン率は、PBAより低くなります。

<div id="setting-cookie-subdomain" />

#### Cookieのサブドメイン設定

Google AnalyticsではサブドメインにCookieを設定できますが、PBAではトップレベルのドメインにのみCookieを設定します。

<div id="example-2" />

> 📄 **例**
>
> サブドメイン**store.mywebsite.com**にCookieを設定しているとします。 SharonさんがWebサイトを訪問した後、**store.mywebsite.com**のオンラインストアに移動します。 Google Analyticsでは、Sharonさんを**2人の異なるユーザー**として扱います。
>
> PBAはトップレベルのドメイン**mywebsite.com**にのみCookieを設定するため、**mywebsite.com**と**store.mywebsite.com**のSharonさんを同一ユーザーとして扱います。
>
> その結果、Google Analyticsでは2人、PBAでは1人のユーザーとして計上されます。

</Accordion>

<div data-zendesk-anchors="pba-compared-to-google-analytics=pba%E3%81%A8google-analytics%E3%81%AE%E6%AF%94%E8%BC%83 benefits-of-pba-over-google-analytics=google-analytics%E3%81%A8%E6%AF%94%E8%BC%83%E3%81%97%E3%81%9Fpba%E3%81%AE%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88 reasons-for-differences=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%B7%AE%E7%95%B0%E3%81%8C%E7%94%9F%E3%81%98%E3%82%8B%E5%8E%9F%E5%9B%A0 sdk-implementation=sdk%E3%81%AE%E5%AE%9F%E8%A3%85 cause=%E5%8E%9F%E5%9B%A0 solution=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95 cause::49d3e519=%E5%8E%9F%E5%9B%A0-1 solution::447e7ac9=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-1 dashboard-settings=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E8%A8%AD%E5%AE%9A cause::30244d2c=%E5%8E%9F%E5%9B%A0-2 solution::f1a0e066=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-2 data-filters-%C2%A0discrepancies-in-data=data-filters--discrepancies-in-data issue=%E5%95%8F%E9%A1%8C solution::df8f3921=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-3 conversions-and-events=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%A8%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 cause::b346571c=%E5%8E%9F%E5%9B%A0-3 solution::4bb14ac9=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-4 attribution-model%C2%A0-discrepancies-in-conversion-measurement=attribution-model--discrepancies-in-conversion-measurement cause::2296f6c1=%E5%8E%9F%E5%9B%A0-4 solution::b2be4a33=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-5 issue::b412f5ba=%E5%95%8F%E9%A1%8C-1 solution::39b4d7d6=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95-6 cookie-settings-in-google-analytics=google-analytics%E3%81%AEcookie%E8%A8%AD%E5%AE%9A setting-cookie-expiration=cookie%E3%81%AE%E6%9C%89%E5%8A%B9%E6%9C%9F%E9%99%90%E3%81%AE%E8%A8%AD%E5%AE%9A setting-cookie-subdomain=cookie%E3%81%AE%E3%82%B5%E3%83%96%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E8%A8%AD%E5%AE%9A" />
