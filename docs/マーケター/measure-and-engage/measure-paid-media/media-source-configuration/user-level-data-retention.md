---
title: ユーザーレベルのデータ保持
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - SRN
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2020-02-23T15:35:57Z'
  edited_at: '2026-11-12T11:58:15Z'
  id: 360006091197
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/360006091197
---
> **概要：** ユーザーレベルのデータ（ローデータ）の保持・利用ポリシーは、AppsFlyerの規定、適用法令、SRN（以下「**パートナー**」）の利用規約によって定められます。

<div id="caution" />

> ❗️ **注意**
>
> この記事に記載するデータ制限の説明は、情報提供のみを目的としています。  *記載内容は、いずれも法的助言を構成するものではありません。お客様の参考情報として提供しています。*

<div id="data-retention-and-deletion-obligations" />

## データの保持と削除に関する義務

AppsFlyerは、アプリ、パートナー、その他のソースから、ユーザーレベルのデータを受信します。

<div id="availability-of-user-level-data-to-advertisers" />

### 広告主がユーザーレベルのデータを取得できる期間

契約プランにローデータが含まれている場合、通常、広告主は90日間のアクセス可能期間中に、ローデータのレポートツールからユーザーレベルのデータを取得できます（<Anchor target="_blank" href="/marketers/ja/docs/data-availability-windows">データの取得可能期間</Anchor>を参照）。場合によっては、<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">ローデータに関する制限</Anchor>も適用されます。

<div id="data-retention" />

### データの保持

AppsFlyerは、ユーザーレベルのデータを一定期間保持します。ローデータの保持期間は、配信方法やパートナーの要件によって異なります。原則は次のとおりです。

* **ユーザーレベルのローデータ**の保持期間は、連携の種類とパートナーの要件によって決まります。
* **集計データ**は最長25か月間保持されます。

保持期間中に発生したユーザーのイベントは、そのユーザーを獲得したメディアソースにアトリビューションされます。保持期間の終了後に発生したユーザーのイベントは、オーガニックに分類されます。

保持期間は、次の規定に基づいて決まります。

* <Anchor target="_blank" href="https://www.appsflyer.com/legal/processing-customer-data/">AppsFlyerサービスのプライバシーポリシー</Anchor>
* 法令による指示、要請、または許容範囲
* パートナーの利用規約と、下表に記載する保持期間

次の点にご留意ください。

* アクセス可能期間と保持期間は、異なる場合があります。
* AppsFlyerは、場合によってアクセス可能期間を延長することがあります。
* 保持期間は、ユーザーを獲得したパートナーによって異なる場合があります。
* 一部のユーザーレベルのデータでは、<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">メディアソースがrestrictedとして扱われ</Anchor>、ローデータにアトリビューションデータが含まれません。これは、次の場合に発生することがあります。
  * パートナーのデータ共有ポリシーによる制限がある場合
  * <Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）</Anchor>がオンの場合

<div id="partner-data-retention-periods" />

#### パートナーごとのデータ保持期間

| SRN / パートナー | パートナーID（PID） | インストールからデータ削除までの期間（月） |
| --- | --- | --- |
| Amazon Ads | amazondsp\_int | 12 |
| Apple Search Ads | Apple Search Ads | 無期限 |
| Discord | discord\_int | 6 |
| DV360 | dv360\_int, doubleclick\_int | 6 |
| Google Ads* | googleadwords\_int（すべてのチャネル） | 6 |
| Hotstar | hotstar\_int | 6 |
| Meta ads* | facebook\_int（すべてのチャネル） | 6 |
| Microsoft | microsoftdisplay\_intおよびbingsearch\_int | 13 |
| Pinterest | pinterest\_int | 6 |
| Samsung DSP | samsungdsp\_int | 3 |
| Snapchat*（<Anchor target="_blank" href="https://businesshelp.snapchat.com/en-US/article/attribution-terms">利用規約</Anchor>） | snapchat\_int | 6 |
| TikTok for Business* | tiktokglobal\_int | 13 |
| X Ads（旧Twitter） | twitter\_int | 3 |
| Walmart | walmart\_int | 6 |

<div id="note" />

> 📘 **注意***
>
> SRNについては、この表の保持期間は、SRNから直接提供されたデータにのみ適用されます。 AppsFlyerのW2Aアトリビューションリンク（`googleads_int`、`metaweb_int`、`tiktokweb_int`、`snapweb_int`）を介したアトリビューションには適用されません。

<div data-zendesk-anchors="h_01H95FY07TRAAD3K0A0TSG3RB6=%E6%B3%A8%E6%84%8F data-retention-and-deletion-obligations=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E6%8C%81%E3%81%A8%E5%89%8A%E9%99%A4%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%BE%A9%E5%8B%99 h_01H95FY07TABPC769R7TYGY5DD=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E6%8C%81%E3%81%A8%E5%89%8A%E9%99%A4%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%BE%A9%E5%8B%99 availability-of-userlevel-data-to-advertisers=%E5%BA%83%E5%91%8A%E4%B8%BB%E3%81%8C%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%83%AC%E3%83%99%E3%83%AB%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8B%E6%9C%9F%E9%96%93 h_01H95FY07T2Q9QAGW5A5S6KP6J=%E5%BA%83%E5%91%8A%E4%B8%BB%E3%81%8C%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%83%AC%E3%83%99%E3%83%AB%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%92%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8B%E6%9C%9F%E9%96%93 data-retention=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E6%8C%81 h_01H95FY07TXS63FVDJC2NEFXYC=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E6%8C%81 partner-data-retention-periods=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%94%E3%81%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E4%BF%9D%E6%8C%81%E6%9C%9F%E9%96%93 h_01H95FY07TZ4N0RRJRGJ6FN2EK=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%94%E3%81%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E4%BF%9D%E6%8C%81%E6%9C%9F%E9%96%93 h_01KRKAWSHH2WFZT9Q5M0FSBBAB=%E6%B3%A8%E6%84%8F-1" />
