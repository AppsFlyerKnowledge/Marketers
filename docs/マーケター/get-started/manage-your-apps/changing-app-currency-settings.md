---
title: アプリの通貨設定の変更
metadata:
  keywords:
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2025-12-24T08:22:42Z'
  edited_at: '2026-11-26T18:59:04Z'
  id: 42223406543249
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/42223406543249
---
> **概要：** アプリの通貨設定を管理し、ビジネスのニーズに合った通貨で収益をレポートする方法を説明します。通貨の変更が過去および今後のデータに与える影響、変更を実施できる担当者、必要な承認手順について説明します。

<div id="about-changing-app-currency-settings" />

## **アプリの通貨設定の変更について**

AppsFlyerのダッシュボードでは、選択した現地通貨でデータが表示されます。アプリ自体の通貨設定を変更せずに、いつでも表示を米ドル（USD）に切り替えられます。

現地通貨が異なる複数のアプリのデータを表示する場合は、ダッシュボードの表示通貨が自動的にUSDになります。

<div id="who-can-change-the-app-currency" />

## **アプリの通貨を変更できる担当者**

通貨を変更できる担当者や方法は、アプリに既存のデータがあるかどうかによって異なります。

* **収益や広告費が記録されていないアプリ：** 通貨を直接変更できます。
* **収益や広告費が記録されているアプリ：** 変更できるのは**AppsFlyerの管理者**のみです。  
  通貨の変更を依頼するには：

1. AppsFlyerの担当者に連絡するか、サポートチケットを送信します。
2. アプリの詳細情報を伝えます。
3. レポートへの影響を了承する旨の承認書面を添付します。

<div id="how-currency-changes-impact-your-data" />

## **通貨の変更がデータに与える影響**

アプリの通貨を変更すると、収益データの表示と正確性に影響します。

<div id="future-data" />

<Accordion title="変更後のデータ">

通貨を変更すると、以降に発生するaf\_revenueパラメータを含むすべてのイベントに、新しい通貨が使用されます。変更後のレポートには新しい通貨が反映されますが、変更日をまたぐレポートでは複数の通貨が混在する場合があります。

</Accordion>

<div id="historical-data-accuracy" />

<Accordion title="過去のデータの正確性">

過去のデータは残りますが、正確性が損なわれます。

* 変更前の収益イベントには、従来の通貨が維持されます。
* 変更後の収益イベントには、新しい通貨が使用されます。
* このように通貨が混在することで、LTVやROASなどの指標が不正確になります。

影響の大きさは、次のように異なります。

* **過去の収益データが多い場合：** 大きな差異が生じます。
* **過去の収益データが少ない場合：** 影響は比較的小さくなります。

</Accordion>

<div id="example" />

### **例**

<div id="reporting-impacts" />

<Accordion title="レポートへの影響">

**10月1日**にアプリの通貨を変更した場合、収益レポートへの影響は次のとおりです。

| **レポート形式** | **10月1日より前** | **10月1日をまたぐ期間** | **10月1日より後** |
| --- | --- | --- | --- |
| **LTVとコホート（D0～180）** | 複数の通貨が混在（不正確） | 複数の通貨が混在（不正確） | 正確 |
| **アクティビティ** | 変更前の通貨で表示 | 複数の通貨が混在（不正確） | 正確 |
| **SSOT** | 変更日の7日前までのデータは正確 | 複数の通貨が混在（不正確） | 正確 |

</Accordion>

<div id="important" />

> 🚧 **重要！**
>
> * 通貨の変更は**恒久的なもの**です。
> * 過去のデータの**換算や復元はできません**。
> * 変更する前に、影響するすべての事項をAppsFlyerのアカウントマネージャーに確認してください。

<div data-zendesk-anchors="about-changing-app-currency-settings=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%9A%E8%B2%A8%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KD7Q6FR8VKG3HGXDJC6YB5J3=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%9A%E8%B2%A8%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 who-can-change-the-app-currency=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%9A%E8%B2%A8%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%A7%E3%81%8D%E3%82%8B%E6%8B%85%E5%BD%93%E8%80%85 h_01KD7Q6FR96NRV4SBRQ8YEW12X=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%9A%E8%B2%A8%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%A7%E3%81%8D%E3%82%8B%E6%8B%85%E5%BD%93%E8%80%85 how-currency-changes-impact-your-data=%E9%80%9A%E8%B2%A8%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%8C%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E4%B8%8E%E3%81%88%E3%82%8B%E5%BD%B1%E9%9F%BF h_01KD7Q6FRB9TCV2N0KT2N4599A=%E9%80%9A%E8%B2%A8%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%8C%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E4%B8%8E%E3%81%88%E3%82%8B%E5%BD%B1%E9%9F%BF h_01KD7QJQ4FF197R69RAD5Q6KKT=future-data h_01KD7QM57R8TJY5T10R36EB1P9=historical-data-accuracy example=%E4%BE%8B h_01KD7QW856FFEQ779153KNCYW6=%E4%BE%8B h_01KD7QG6CB2KFGXE6D4M46B65H=reporting-impacts h_01KD7QS7EYS21KX0Q9WB7ETV99=%E9%87%8D%E8%A6%81" />
