---
title: P2Pレンディングアプリの推奨イベント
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
  created_at: '2021-04-28T09:01:59Z'
  edited_at: '2026-11-10T19:07:58Z'
  id: 360019614017
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/360019614017
---
> **概要：** P2P（ピアツーピア）レンディングアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-p2p-lending" />

## <Image alt="InApp_Events_lending.png" src="https://files.readme.io/e3465ee913a65a215f1c224db20d4f1fd61fd0bf488b798073c94b4e8387d252-20659507679889.png" width="100px" /> P2Pレンディング

P2Pレンディングは、個人や企業が互いに資金を貸し借りする仕組みです。記録を推奨する内容は、個々の貸し手と借り手の行動、提供される融資の種類、融資の承認率・不承認率です。

記録したイベントのデータから信頼できる借り手を特定し、より有利な金利を提示できます。同様に、最もアクティブな貸し手を把握し、手数料の引き下げを提示できます。さらに、ユーザーに最も人気のある融資の種類が分かれば、その層を対象とするマーケティングキャンペーンを実施できます。

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=p2p_lending">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=p2p_lending&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events P2P_lending_app_user_journey" src="https://files.readme.io/597a98cf1df450e9e14eb32d8bdc14df647551ca91a2baca78895ca740eb805c-360020063617.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、P2Pレンディング業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

登録後に実際に本人確認を完了したユーザー数を把握します。これらのユーザーを獲得したキャンペーンに紐づけることで、どのキャンペーンがアクティブなユーザーの獲得につながったかを把握できます。

**送信タイミング**

ユーザーの登録が承認されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | email, Facebook |

</Accordion>

<div id="login-af_login" />

<Accordion title="ログイン（af_login）">

**目的**

登録済みユーザーの継続利用状況の把握

**送信タイミング**

ユーザーがログインに成功したとき

**イベントパラメータ**

追加のパラメータなしで送信できます。

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="registration-submitted-registration_submitted" />

<Accordion title="登録申請の送信（registration_submitted）">

**目的**

P2Pレンディングは悪用される可能性があるため、ユーザーはまず本人確認を行う必要があります。そのために、登録申請を送信します。このイベントを使用すると、次のことができます。

* 登録を申し込んだものの、アカウントの本人確認を完了しなかったユーザー数の把握
* メール、Facebook、Googleなどの登録方法と、本人確認の完了率との関連性の把握

**送信タイミング**

ユーザーが登録申請を送信した後

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | Email, Facebook |

</Accordion>

<div id="fill-loan-form-fill_loan_form_form_name" />

<Accordion title="融資申し込みフォームへの入力（fill_loan_form_&lt;FORM_NAME>）">

**目的**

離脱率を把握し、融資申し込みを完了していない借り手をリターゲティングします。

このイベントを送信する際は、イベント名にフォーム名を含めてください。

**送信タイミング**

借り手がフォームを送信したとき

**イベントパラメータ**

追加のパラメータなしで送信できます。

<div id="note" />

> 📘 **注意**
>
> 融資と貸し手を紐づけることを強く推奨します。そのために、カスタマーユーザーIDを必ず設定してください。<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">カスタマーユーザーIDを設定</Anchor>すると、貸し手と、AppsFlyer上のアプリユーザー情報を対応付けられます。カスタマーユーザーIDを設定すると、すべてのイベントにカスタマーユーザーIDを含めて送信できます。

<div id="submit-loan-application-submit_loan_application" />

<Accordion title="融資申し込みの送信（submit_loan_application）">

**目的**

このイベントを使用すると、次のことができます。

* アプリ内での融資申し込み総数の把握
* 融資申し込み金額の最大値・最小値・平均値の把握
* 申し込まれた融資の種類の把握

**送信タイミング**

ユーザーが融資申し込みの送信に成功したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| loan\_amount | 希望する融資金額 | 1000 |
| loan\_type | 融資期間 | 3 months |

</Accordion>

<div id="loan-form-loan_form" />

<Accordion title="融資フォーム（loan_form）">

**目的**

借り手から提出された融資申し込みの審査

**送信タイミング**

借り手が融資申し込みの送信に成功したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| loan\_amount | 希望する融資金額 | 1000 |
| loan\_type | 融資期間 | 3 months |

</Accordion>

<div id="submit-credit-check-submit_credit_check" />

<Accordion title="信用調査の申請（submit_credit_check）">

**目的**

借り手の金融履歴（過去の借り入れ、返済状況、融資の種類など）を確認し、リスクの度合いを評価します。

**送信タイミング**

貸し手が融資の申し込みを受けた後

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| loan\_amount | 希望する融資金額 | 1000 |
| loan\_type | 融資期間 | 3 months |

</Accordion>

<div id="loan-accepted-loan_accepted" />

<Accordion title="融資の承認（loan_accepted）">

**目的**

融資の傾向やその他の指標を把握します。このイベントを使用すると、次のことを把握できます。

* 承認される融資の種類
* 承認された融資の申込金額
* 最も多くの融資を承認する貸し手

**送信タイミング**

融資が承認されたとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| loan\_amount | 希望する融資金額 | 1000 |
| loan\_type | 融資期間 | 3 months |

</Accordion>

<div id="loan-rejected-loan_rejected" />

<Accordion title="融資の不承認（loan_rejected）">

**目的**

融資が承認されない理由を把握します。融資金額、融資期間、不承認率の関連性を確認できます。融資が承認されなかったユーザーをリターゲティングし、より少額の融資を提案することもできます。

**送信タイミング**

貸し手が融資を承認しなかったとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |

</Accordion>

<div id="payment-payment" />

<Accordion title="返済（payment）">

**目的**

信頼できる借り手を特定するのに役立ちます。信頼できる借り手とは、融資を返済する義務を果たす借り手です。借り手を獲得したキャンペーンに紐づけることで、どのキャンペーンが信頼できる借り手の獲得につながったかを把握できます。さらに、このイベントから、返済金額の最小・最大・平均値のデータも収集できます。

**送信タイミング**

借り手が融資の返済を行ったとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| payment\_amount | 返済金額 | 100 |
| payment\_id | 返済のID | AE12SF |

</Accordion>

<div id="payment-completed-payment_completed" />

<Accordion title="完済（payment_completed）">

**目的**

借りた資金を完済し、返済義務を果たした借り手を特定します。そのような借り手をリターゲティングし、金利の引き下げやその他のプロモーションを提案することもできます。

**送信タイミング**

融資を完済したとき

**イベントパラメータ**

| フィールド名 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |

</Accordion>

<div id="payment-received-payment_received" />

<Accordion title="返済の受領（payment_received）">

**目的**

借り手が融資契約の条件に従って返済していることを確認します。

**送信タイミング**

借り手が融資の返済を行ったとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| loan\_id | 融資のID | 1735102 |
| payment\_amount | 返済金額 | 100 |
| payment\_id | 返済のID | AE12SF |

</Accordion>

</Accordion>

<div data-zendesk-anchors="p2p-lending=-p2p%E3%83%AC%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0 h_01HGTAY6DHKXCTP52P2EPHXN5H=-p2p%E3%83%AC%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0 h_01HGTAY6DHDDG3MVCXEM705MTK=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAY6DH1V6S5NKJEFCVW1PF=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAY6DHHGW3M6NQ0K3J6HTC=complete-registration-af_complete_registration h_01HGTAY6DHZTKJR94T8B6WEYZ6=login-af_login recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAY6DH00660DSP5RX3PA9C=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAY6DHETK285KPGW54YV5Z=registration-submitted-registration_submitted h_01HGTAY6DHCQKWMG4YRZDHBMZT=fill-loan-form-fill_loan_form_form_name h_01HGTAY6DHHNJ9EKV3FQ6BKKBF=%E6%B3%A8%E6%84%8F h_01HGTAY6DH4D6NV1NHV5717CDH=submit-loan-application-submit_loan_application h_01HGTAY6DHVWFEFJYB4TGK1B9W=loan-form-loan_form h_01HGTAY6DH7V1JSPCDHDTFR4YA=submit-credit-check-submit_credit_check h_01HGTAY6DH22HRQQJ5NQ2T71QM=loan-accepted-loan_accepted h_01HGTAY6DHTMJ22KQSXHNBJ8B3=loan-rejected-loan_rejected h_01HGTAY6DHD8A2H61XKFPXW589=payment-payment h_01HGTAY6DJWJDQBW52RPG7W7P4=payment-completed-payment_completed h_01HGTAY6DJE0K3VC0YNVWAXT29=payment-received-payment_received" />
