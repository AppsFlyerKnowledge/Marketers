---
title: 金融・銀行アプリの推奨イベント
metadata:
  keywords:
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
  created_at: '2021-04-27T12:58:44Z'
  edited_at: '2026-11-10T19:07:44Z'
  id: 360019598337
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019598337
---
> **概要：** 金融・銀行アプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-finance-and-banking" />

## <Image alt="banking.png" src="https://files.readme.io/260638f807a43f42c6ff99bb72b8d4113b2df09436b9322a820888ad3f8a01ae-20659476893969.png" width="100px" /> 金融・銀行

金融・銀行アプリでは、クレジットカードの新規申し込みや融資の申し込みなど、金融に関する幅広い手続きを行えます。記録をおすすめする代表的なイベントは、口座開設、クレジットカードの申し込み、融資の申し込みです。

イベントの記録を、次のような分析や施策に活用できます。

* ユーザーに最も求められる口座の種類の把握と、リターゲティング施策の検討
* ユーザーがクレジットカードに求める特典
* ユーザーが資金を必要とする目的と希望金額

<div id="important" />

> 🚧 **重要**
>
> * **法務からの注意事項**：健康データは「制限対象データ」に該当し、多くの法域で特別なカテゴリのデータとして扱われます。そのため、お客様がそのようなデータをAppsFlyerに送信することは禁止されています。
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=finance_banking">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=finance_banking&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events finance_banking_app_user_journey" src="https://files.readme.io/722d2a3df606df1c61f86c7e8e1524566de8fbfd0ceb48e4cd5913a0b3ac9283-360020063337.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、金融・銀行業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="login-af_login" />

<Accordion title="ログイン（af_login）">

**目的**

登録済みユーザーの継続利用状況の把握

**送信タイミング**

ユーザーがログインに成功したとき

**イベントパラメータ**

追加のパラメータなしで送信できます。

</Accordion>

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数や、ユーザーに好まれる登録方法を把握します。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | Email, Facebook |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="registration-verified-registration_verified" />

<Accordion title="登録の確認完了（registration_verified）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、登録を申し込んだものの、承認されなかったユーザー数を把握できます。 

**送信タイミング**

登録の確認が完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| submit\_registration | 確認が完了した登録方法の種類。個人を特定できる情報（PII）は入力しないでください。 | Email, Facebook |

</Accordion>

<div id="submit-account-application-submit_account_application" />

<Accordion title="口座開設の申し込み（submit_account_application）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、登録したものの、口座開設を申し込まなかったユーザー数を把握できます。

**送信タイミング**

ユーザーが口座開設の申し込みを完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| account\_type | 申し込んだ口座の種類 | savings |
| application\_method | 申し込みを行った場所・チャネル | app |
| PII\_type | 申し込み時に使用した本人確認書類の種類 | passport |

</Accordion>

<div id="open-account-success-open_account_success" />

<Accordion title="口座開設完了（open_account_success）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。たとえば、口座開設を申し込み、承認されたユーザー数を把握して、口座開設までの流れの改善や、そのユーザーへの後日のリターゲティングに活用できます。

**送信タイミング**

ユーザーの申し込みが承認され、口座が開設されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| account\_type | 開設した口座の種類 | savings |
| application\_method | 申し込みを行った場所・チャネル | app |
| PII\_type | 申し込み時に使用した本人確認書類の種類 | identification card |

</Accordion>

<div id="open-account-rejected-open_account_rejected" />

<Accordion title="口座開設申し込みの不承認（open_account_rejected）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。たとえば、口座開設を申し込んだものの、承認されなかったユーザー数を把握して、口座開設までの流れの改善や、そのユーザーへの後日のリターゲティングに活用できます。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| account\_type | 申し込んだ口座の種類 | savings |

</Accordion>

<div data-zendesk-anchors="finance-and-banking=-%E9%87%91%E8%9E%8D%E9%8A%80%E8%A1%8C h_01HGTAXN8PV7TPNRBWD593BR4K=-%E9%87%91%E8%9E%8D%E9%8A%80%E8%A1%8C h_01HGTAXN8Q652HG7412X583KWX=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAXN8QWEWD86FMF6GEZNZD=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAXN8Q3K0EFGXZ41XZH438=login-af_login h_01HGTAXN8Q6KFDPB8XSVT3F9E8=complete-registration-af_complete_registration recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAXN8Q47F6CXXBEVCDPSBA=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAXN8QB911JMER3EV7RGTM=registration-verified-registration_verified h_01HGTAXN8QCYR0BQ3Q3VN0EQ9X=submit-account-application-submit_account_application h_01HGTAXN8QJ4DKQS2FY9KY0AX4=open-account-success-open_account_success h_01HGTAXN8QK1P5QYEN5SNBQ5ED=open-account-rejected-open_account_rejected" />
