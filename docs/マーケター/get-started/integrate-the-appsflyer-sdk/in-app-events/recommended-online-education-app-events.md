---
title: オンライン教育アプリの推奨イベント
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
  created_at: '2021-04-28T12:35:57Z'
  edited_at: '2026-11-10T19:07:55Z'
  id: 360019794378
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019794378
---
> **概要：** オンライン教育アプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-online-education" />

## <Image alt="education.png" src="https://files.readme.io/fb036c8f3b0cb4cc06a5284c26089bbb361273ab628bc5b740692bc49e7a2c40-20659493109393.png" width="100px" /> オンライン教育

オンライン教育アプリでは、ユーザーが遠隔で学習できます。記録を推奨する代表的なイベントは、登録、チュートリアルの完了、コースの修了、修了証の取得です。

イベントの記録を、次のような分析や施策に活用できます。

* ユーザーに最も求められるコースの把握と、ターゲティング施策の検討
* コース修了に必要なチュートリアルが残っており、リターゲティングで受講を促せるユーザー
* 最も需要のあるコースと修了証

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=online_education">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=online_education&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">**AppsFlyerの開発者向けドキュメント**</Anchor>**で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events_online_education_app_user_journey" src="https://files.readme.io/a913f14a20a52d7d70a96be7601fd264650f790337ceb83b9c53fd0006afc8e1-360020170478.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、オンライン教育業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="login-af_login" />

<Accordion title="ログイン（af_login）">

**目的**

登録済みユーザーの継続利用状況の把握

**送信タイミング**

ユーザーがログインに成功するたび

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
| af\_registration\_method | 登録方法の種類 | email, facebook |

</Accordion>

<div id="tutorial-completion-af_tutorial_completion" />

<Accordion title="チュートリアル完了（af_tutorial_completion）">

**目的**

このイベントの記録を、次のような分析や改善に活用できます。

* ユーザーがつまずきやすい内容
* 十分な効果が得られていないチュートリアルの特定と改善
* ユーザー全体の行動と、収益などの指標との関連性の把握

**送信タイミング**

* ユーザーがチュートリアルを完了したとき
* ユーザーがチュートリアルを開始したものの、完了せずに終了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_success | ユーザーがチュートリアルを完了したかどうか | yes |
| af\_tutorial\_id | チュートリアルのID | 3 |
| af\_content | チュートリアルの名前 | algebra |

</Accordion>

<div id="purchase-af_purchase" />

<Accordion title="購入（af_purchase）">

**目的**

ユーザーのアプリ内購入を記録すると、次のことができます。

* アドネットワーク別・広告代理店別のユーザーLTVとキャンペーンROIの把握
* ユーザーに最も人気のある講座や受講プランの把握
* キャンペーンと購入内容を照合し、キャンペーンのターゲティングを最適化

このイベントの記録と検証については、<Anchor target="_blank" href="/marketers/ja/docs/purchase-and-subscription-validation-overview">購入とサブスクリプションの検証</Anchor>を参照してください。

**送信タイミング**

購入が正常に完了し、ユーザーがサンクスページにアクセスしたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#revenue-events">af\_revenue</Anchor> | 購入による推定収益 | 250.99 |
| af\_currency | 通貨コード | USD |
| af\_content\_id | アイテムのID | 001, 092 |
| order\_id | 注文ID | 9277 |
| af\_receipt\_id | レシートID | 9277 |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-exercise-complete_excercise" />

<Accordion title="演習の完了（complete_excercise）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、演習を開始したものの、完了しなかったユーザー数を把握できます。

**送信タイミング**

ユーザーが演習を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| course\_name | コース名 | algebra |
| exercise\_name | 演習名 | 2 |

</Accordion>

<div id="course-completed-course_completed" />

<Accordion title="コースの修了（course_completed）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、コースを開始したものの、修了しなかったユーザー数を把握できます。

**送信タイミング**

ユーザーがコースを修了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| course\_name | コース名 | algebra |
| course\_completed | コースを修了したかどうか | yes |

</Accordion>

<div id="certificate-issued-certificate_issued" />

<Accordion title="修了証の発行（certificate_issued）">

**目的**

このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。例えば、コースを修了したユーザー数を把握し、次のコースの案内でリターゲティングできます。

**送信タイミング**

ユーザーに修了証が発行されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| course\_name | コース名 | algebra |
| certificate\_received | 修了証が発行されたかどうか | yes |

</Accordion>

<div data-zendesk-anchors="online-education=-%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E6%95%99%E8%82%B2 h_01HGTAYQ9V4Z5YEWTNCZPVMVMF=-%E3%82%AA%E3%83%B3%E3%83%A9%E3%82%A4%E3%83%B3%E6%95%99%E8%82%B2 h_01HGTAYQ9VJ6GS1XVQPG198C8Z=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAYQ9VS0DYFSFNEPDCDVTG=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAYQ9VX44FA5HHBT6DGA2R=login-af_login h_01HGTAYQ9VR78MHTJZFVFCKCV4=complete-registration-af_complete_registration h_01HGTAYQ9VE8ZBF1DJ2AAA1HFF=tutorial-completion-af_tutorial_completion h_01HGTAYQ9VSXMR0J1T0KN6WK2G=purchase-af_purchase recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAYQ9V93HET4AZ7XGE0E3V=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAYQ9VBZZJ5TC1W2S0MK3P=complete-exercise-complete_excercise h_01HGTAYQ9WQJBBEYKDJ8DP9E31=course-completed-course_completed h_01HGTAYQ9WVXX20FNDZWHGDNZ2=certificate-issued-certificate_issued" />
