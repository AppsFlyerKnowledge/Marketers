---
title: 電子ウォレットアプリの推奨イベント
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
  created_at: '2021-06-10T11:36:07Z'
  edited_at: '2026-11-10T19:07:42Z'
  id: 4402425586065
  locale: ja
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/ja/articles/4402425586065
---
> **概要：** 電子ウォレットアプリで推奨アプリ内イベントを記録し、ユーザーの一連の行動に基づいてユーザーの質を評価します。

<div id="-ewallet" />

## <Image alt="InApp_Events_eWallet.png" src="https://files.readme.io/4d2ed4994bbe8e8eca7009b8ec8f5dbf22a626421a7a1efb213ddb4a12c7b487-4402543191825.png" width="67px" /> 電子ウォレット

電子ウォレットアプリでは、ユーザーがデバイスからデジタル決済や購入を行えます。記録をおすすめする代表的なイベントは、チャージ、コンテンツの閲覧、加盟店の選択、プロモーションの閲覧、決済の完了です。

これらのイベントの記録を、次のような分析や施策に活用できます。

* ユーザーに人気のコンテンツやプロモーションを把握し、類似商品や関連商品を提案
* 料金の支払いに電子ウォレットがよく利用されるサービスの種類
* 最も人気のある加盟店

<div id="important" />

> 🚧 **重要**
>
> * アプリ内イベントの実装に関するマーケター向けの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">手順</Anchor>を必ずお読みください。
> * 実装を効率よく進めるには、<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=ewallet">アプリ内イベント生成ツール</Anchor>を利用してください。このツールには、本記事で紹介する代表的なアプリ内イベントがすべて含まれており、ビジネス上の要件に合わせて変更できます。イベントの設定が完了したら、生成したファイルを開発者に共有してください。
> * 本記事の各推奨イベントには、iOS、Android、Unityの開発者向けの<Anchor target="_blank" href="http://evgen.appsflyer.com/?vertical=ewallet&view=code">コードサンプル</Anchor>があります。
> * 開発者向けの詳しい手順は、**<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk#understanding-event-structure-definitions">AppsFlyerの開発者向けドキュメント</Anchor>で確認できます**。
>
> アプリ内イベントの記録については、<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントガイド</Anchor>を参照してください。

<Image align="center" alt="Flowchart_for_recommended_events e-Wallet_app_user_journey" src="https://files.readme.io/cf1f91f9c89d1f45448a6172e48b7f59fdce767f00c893d91b12a5f2d043945f-4404610923409.png" />

<div id="recommended-structures-for-predefined-events" />

## 定義済みイベントの推奨構成

以下に、電子ウォレット業界で一般的に使用されるイベント構成を示します。各構成には、定義済みのイベント名と、使用を推奨するイベントパラメータが含まれています。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="complete-registration-af_complete_registration" />

<Accordion title="登録完了（af_complete_registration）">

**目的**

アプリをインストールして登録を完了したユーザー数や、ユーザーに好まれる登録方法を把握します。

**送信タイミング**

ユーザーが登録を完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| af\_registration\_method | 登録方法の種類 | Email, Facebook, Google |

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

<div id="content-view-af_content_view" />

<Accordion title="コンテンツの閲覧（af_content_view）">

**目的**

特定のコンテンツの閲覧率を把握します。このイベントを使用すると、次のことができます。

* ユーザーに人気のあるコンテンツの種類の把握と、その情報に基づくマーケティングキャンペーンの最適化
* 閲覧されたアイテムと、そのアイテムを提供する加盟店の関連性の把握

**送信タイミング**

ユーザーが特定のアイテムまたはカテゴリのコンテンツを閲覧したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| item | アイテムの種類 | cinema ticket |
| merchant\_name | 加盟店名 | cineplex |

</Accordion>

<div id="recommended-structures-for-custom-events" />

## カスタムイベントの推奨構成

以下に、カスタムイベント名と使用を推奨するイベントパラメータを含むイベント構成を示します。アプリ内イベントには、ビジネス上の要件に合う任意のイベントパラメータを含められます。

<div id="wallet-complete-topup-wallet_complete_topup" />

<Accordion title="ウォレットへのチャージ完了（wallet_complete_topup）">

**目的**

チャージした資金は、アプリ内で提供されるパッケージ商品やその他のサービスの購入に使用できます。このイベントを記録し、他のデータと比較することで、ユーザーへの理解を深められます。たとえば、ユーザーがアカウントにいくら入金するかを把握し、チャージ金額をもとに、そのユーザーの予算に合ったキャンペーンを配信できます。

**送信タイミング**

ユーザーが銀行口座またはクレジットカードから電子ウォレットアプリへのチャージを完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| top\_up\_amount | チャージ金額 | 100 |
| top\_up\_method | チャージ方法 | bank transfer |

</Accordion>

<div id="payment-transaction-completed-payment_transaction_completed" />

<Accordion title="決済完了（ payment_transaction_completed ）">

**目的**

このイベントを使用すると、次のことができます。

* 取引の支払いを完了したユーザーの特定
* 高額な取引の特定と、多額のチャージを行うユーザーへのリターゲティング

**送信タイミング**

特定の購入に対する決済が完了したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| item | 支払い対象のアイテム | prepaid card reload |
| quantity | 支払い金額 | 1 |
| transaction\_amount | 取引金額 | 50 |

</Accordion>

<div id="bill-payment-success-bill_payment_success" />

<Accordion title="料金の支払い成功（bill_payment_success）">

**目的**

このイベントでは、電子ウォレットでの支払いが多い料金やサービスの種類（水道料金、電気料金、クレジットカードの利用代金など）を把握できます。

**送信タイミング**

ユーザーが電子ウォレットで、料金やクレジットカードの利用代金、映画のチケット代などを支払うとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| merchant\_name | 加盟店名 | Electricity provider |
| payment\_amount | 支払い金額 | 100 |
| category | サービスの種類 | Electricity |

</Accordion>

<div id="promo-promo" />

<Accordion title="プロモーション（promo）">

**目的**

このイベントを使用すると、次のことを把握できます。

* 提供しているプロモーションの人気度
* プロモーションが他の商品のクロスセルに役立っているかどうか

**送信タイミング**

ユーザーがアプリ内のプロモーションを選択したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| promo\_type | 提供しているプロモーションの種類 | 30% off |

</Accordion>

<div id="voucher-redeem-voucher_redeem" />

<Accordion title="クーポンの利用（voucher_redeem）">

**目的**

このイベントを使用すると、次のことを把握できます。

* プロモーションコードを利用したユーザー数
* ユーザーが好むクーポンや割引の種類

**送信タイミング**

ユーザーがプロモーションコードを利用したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| voucher\_ID | クーポンのID | 1735103 |
| merchant\_name | 加盟店名 | cineplex |

</Accordion>

<div id="select-merchant-select_merchant" />

<Accordion title="加盟店の選択（ select_merchant ）">

**目的**

このイベントでは、最も人気のある加盟店を把握し、類似する加盟店に電子ウォレットサービスへの参加を促す際に、そのデータを活用できます。

**送信タイミング**

ユーザーが利用可能な加盟店の一覧から加盟店を選択したとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| merchant\_name | 加盟店名 | cineplex |
| type | 業種 | cinema |
| amount | 広告主が使用する通貨 | USD |
| merchant\_ID | 取引に関わる決済処理システムが、送金する資金とその送金先を識別するための、加盟店固有のID | 123456 |

</Accordion>

<div id="scan-barcode-success-scan_barcode_success" />

<Accordion title="バーコードの読み取り成功（ scan_barcode_success ）">

**目的**

このイベントを使用すると、次のことができます。

* ユーザーが加盟店との特定の取引を完了したタイミングの把握
* 最も人気のある加盟店の把握

**送信タイミング**

ユーザーが電子ウォレットアプリを使用して、訪問した各加盟店のQRコードを読み取ったとき

**イベントパラメータ**

| 名前 | 説明 | 値の例 |
| --- | --- | --- |
| merchant\_name | 加盟店名 | cineplex |
| merchant\_ID | 取引に関わる決済処理システムが、送金する資金とその送金先を識別するための、加盟店固有のID | 123456 |

</Accordion>

<div data-zendesk-anchors="ewallet=-%E9%9B%BB%E5%AD%90%E3%82%A6%E3%82%A9%E3%83%AC%E3%83%83%E3%83%88 h_01HGTAEVWFZXCA7AV0P35W992F=-%E9%9B%BB%E5%AD%90%E3%82%A6%E3%82%A9%E3%83%AC%E3%83%83%E3%83%88 h_01HGTAEVWFR4QS6XAT1T28N1R5=%E9%87%8D%E8%A6%81 recommended-structures-for-predefined-events=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAEVWF8SVYTQMQ12219HX0=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAEVWFBA3CD7ZA40VCER95=complete-registration-af_complete_registration h_01HGTAEVWGDBN8B3P2YHQJ5RYF=login-af_login h_01HGTAEVWGYFYEZBD3ZED7GGFG=content-view-af_content_view recommended-structures-for-custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAEVWG39P9A84P926BG3VE=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E6%8E%A8%E5%A5%A8%E6%A7%8B%E6%88%90 h_01HGTAEVWGNYC5Z0ACHV8CFVNQ=wallet-complete-topup-wallet_complete_topup h_01HGTAEVWG36K4V4Z0NN8QYDNV=payment-transaction-completed-payment_transaction_completed h_01HGTAEVWG136M86GM1JPV74RH=bill-payment-success-bill_payment_success h_01HGTAEVWG34EXM28GW2ZN0NRC=promo-promo h_01HGTAEVWG0EHESWPQHCX4P3SH=voucher-redeem-voucher_redeem h_01HGTAEVWGKGC7N8ZB0MMQJ4YE=select-merchant-select_merchant h_01HGTAEVWG20101JC5VVK29Y0E=scan-barcode-success-scan_barcode_success" />
