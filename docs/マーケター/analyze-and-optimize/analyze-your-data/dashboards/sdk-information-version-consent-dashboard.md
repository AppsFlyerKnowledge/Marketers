---
title: SDK情報ダッシュボード ｜ バージョンと同意状況
metadata:
  keywords:
    - SDK Information
    - Advertisers
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2017-02-15T09:32:15Z'
  edited_at: '2026-11-26T18:36:43Z'
  id: 115000805366
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/115000805366
---
> **概要：** SDKやOS（iOS、Android）のバージョン別の利用状況と、iOSのATT同意に関する指標をダッシュボードで確認できます。

<div id="version-adoption-and-att-consent-dashboard" />

## バージョン別の利用状況とATT同意状況のダッシュボード

ダッシュボードのデータはaf\_open（セッション）イベントに基づいており、インストールイベントとは関係ありません。ダッシュボードは、主に以下のセクションで構成されています。 

* SDKのバージョン情報：すべてのプラットフォーム（Android、iOS）で利用可能
* ATT同意に関する指標と、SKAN 4データを取得できる可能性があるiOS 16.1以降の利用状況

**SDK情報ダッシュボードを表示するには：**

1. AppsFlyerのサイドメニューで、**設定** > 「**SDK情報**」を選択します。
2. アクティビティの日付範囲を設定します。   
   表示される指標については、以下のセクションで説明します。

<div id="sdk-information-ios-and-android" />

<Accordion title="SDK情報（iOS、Android）">

iOSアプリとAndroidアプリでは、直近のアプリ起動日を基準に、以下のバージョン別指標を確認できます。

| ユーザーの分類項目 | 例 |
| --- | --- |
| アプリバージョン | 2021年5月20日にアプリバージョンV1.4.28が導入されたことがわかります。<br /><br />![UsersByAppVersion__1_.png](https://files.readme.io/87bbf8aba8295e44430098c7c6fe4dc290cafca229e271a4185c763c609e9833-4402595560337.png) |
| SDKバージョン | 2021年5月20日にSDK V6.1.4が導入されたことがわかります。<br /><br />![UsersBySDKVersion.png](https://files.readme.io/df7b4a1f380cd10162b3a13efc5da1ccc4b96e47d994e4c42b2674bfd4930bb6-4402589094033.png) |
| OSバージョン | ![UsersByOsVersion.png](https://files.readme.io/d56f8b43155bb226adaa1a276e00634fe721a01b74b5114d273ae66e74034dd9-4402589093521.png) |
| デバイスタイプ | ![UsersByDevice.png](https://files.readme.io/2f320f91d6a5a9f4bca0e3715cd33dfff2ac971af29e961592b4494bafe721f0-4402595560977.png) |

</Accordion>

<div id="att-metrics-ios-14" />

<Accordion title="iOSとATTの指標">

ユーザーが利用するiOSのバージョンによって、取得できるデータが異なります。例えば、iOS 16.1以降を利用している場合は、SKAN 4データを取得できる可能性があります。

<Anchor target="_blank" href="/marketers/ja/docs/att-implications-ios-14-and-deprecation-of-lat">ATTステータス</Anchor>はiOSによって設定され、アプリからAppsFlyerにレポートされます。 ATTステータスには、以下の値があります。

* **許可**：ユーザーがトラッキングに明示的に同意している
* **拒否**：ユーザーがトラッキングへの同意を明示的に拒否している、またはiOS 14以降へのアップグレード前にLATが有効だった
* **未決定**：ATTの許可ダイアログが表示されていない、またはユーザーが回答していない
* **制限あり**：Appleがそのユーザーのトラッキングを許可していない

**以下の点に留意してください。**

* グラフの指標は、各日のアプリ起動イベントをユニークユーザー単位で集計したものです。その日にアプリを起動していないユーザーは、その日の指標には含まれません。
* iOSとATTの指標には、<Anchor target="_blank" href="/marketers/ja/docs/att-implications-ios-14-and-deprecation-of-lat#appleが定義するattの値">Appleが定義したATTの値</Anchor>のみが含まれます。AppsFlyerが独自に定義した追加の値は含まれません。
* 同意率は次の式で算出します。許可 /（許可 + 拒否）× 100

<div id="att-and-ios-adoption-metrics-for-ios-apps" />

#### iOSアプリのATT同意とiOSバージョン別の利用状況に関する指標

| グラフ | 例と補足 |
| --- | --- |
| アプリ起動時のATTステータス | ![AttStatusByDate.png](https://files.readme.io/8e41e1602125903267e91a71b49305d43ca018aec77a2a991d0af08cb396825a-4402691807377.png)<br /><br />各日にアプリを起動した、iOS 14以降のユーザーが対象です。つまり、各日付におけるユーザーのATTステータスが指標に反映されます。 |
| アプリバージョン別の同意状況 | ![ATTAppVersion.png](https://files.readme.io/1f19917998f142180d0fdfb5448c90b280b2d6536844c63ce630d3656719f656-4402589092113.png) |
| 同意状況の推移 | ![ConsentTrend.png](https://files.readme.io/bae0c55c603e83b87fa50ba6d16c628443d565417c1aceee4536a5b96dd9435e-4402589093265.png) |
| iOS 16.1の利用率 | ![iso_user_adoption_rate.png](https://files.readme.io/2a29749fd968354f9836595cf20f07954be1aedce97df140d1d14452eb7306b3-15478514320529.png) |

</Accordion>

<div data-zendesk-anchors="version-adoption-and-att-consent-dashboard=%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%88%A9%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%A8att%E5%90%8C%E6%84%8F%E7%8A%B6%E6%B3%81%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HGX98Q4FRVS2B35BVT683D5W=%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%88%A9%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%A8att%E5%90%8C%E6%84%8F%E7%8A%B6%E6%B3%81%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HGX98Q4F8PQYRSC0J2WE4RQX=sdk-information-ios-and-android h_01HGX98Q4FKWD5496P446FB31B=att-metrics-ios-14 att-and-ios-adoption-metrics-for-ios-apps=ios%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AEatt%E5%90%8C%E6%84%8F%E3%81%A8ios%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%88%A9%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E6%8C%87%E6%A8%99 h_01HGX98Q4G0C4XTC1DSVP96M19=ios%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AEatt%E5%90%8C%E6%84%8F%E3%81%A8ios%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%88%A9%E7%94%A8%E7%8A%B6%E6%B3%81%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E6%8C%87%E6%A8%99" />
