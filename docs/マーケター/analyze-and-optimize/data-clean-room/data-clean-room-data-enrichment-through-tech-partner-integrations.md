---
title: Data Clean Room ｜ テクノロジーパートナー連携によるデータの拡充
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2023-03-26T08:07:17Z'
  edited_at: '2026-11-10T18:56:11Z'
  id: 14035927509137
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/14035927509137
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

<Image align="center" alt="［Beta機能］" src="https://files.readme.io/d57432ddeb4d168760f9acd97f4287473658a8528edc1114ecee8ee2f8e9c9b2-16484830033425.png" />

> **概要：** 連携済みテクノロジーパートナーのデータで自社データを拡充し、Data Clean Room（DCR）レポートの分析に役立てます。

<div id="try-out-this-new-feature" />

> 📘 **新機能をお試しください**
>
> テクノロジーパートナー連携機能は、現在オープンベータとして提供しています。利用可能な連携の有効化をご希望の場合は、担当のCSMにお問い合わせください。皆様からのフィードバックをお待ちしています。

<div id="overview" />

## 概要

DCRの中心となる機能はコンバージョンデータとカスタムソースデータの照合ですが、活用の幅はそれだけにとどまりません。テクノロジーパートナーとの連携により、分析の焦点を絞り、キャンペーンの成果向上に役立てられます。

<div id="cost-considerations" />

> 📘 **費用に関する注意事項**
>
> テクノロジーパートナー連携を利用する際は、主に次の2つの費用を考慮する必要があります。
>
<div id="data-access" />

> * **データへのアクセス：** 費用はパートナーによって異なります。詳細は以下の各タブで説明します。追加料金がかかるデータについても、多くの場合は無料トライアル期間を設けており、試してから利用を検討できます。
> * **DCRクレジット：**
>
>    ベータ期間中は、テクノロジーパートナーのデータはレポート実行時の処理行数に**加算されず**、クレジット使用量の計算にも影響しません。レポート実行ごとのクレジットは、通常どおり消費されます。データアクセスの無料トライアル期間中も同様です。

<div id="available-integrations" />

## 利用可能な連携

パートナー名をクリックすると、有効化の詳細を確認できます。

<table><thead><tr><th colspan="2">パートナー</th><th>データの種類と活用上のメリット</th></tr></thead><tbody><tr><td><a href="#braze">Braze</a></td><td><img alt="braze_logo.png" src="https://files.readme.io/bbe30eb298ddc9c70bd993ca88bcd100cb02f3eecf7dc4563b2ef9b5e3c394d1-14036503933841.png"/></td><td><p>Brazeを使うと、アプリのインストール後のユーザーエンゲージメントとコンバージョンを管理・計測できます。</p><p>DCRとBrazeのデータを接続することで、メール、プッシュ通知、アプリ内メッセージなどのオウンドメディアでのユーザー行動を踏まえ、キャンペーンの成果を分析できます。</p><p>たとえば、あるキャンペーンで獲得したユーザーが、プッシュ通知を受け取った後に商品を購入したり、サブスクリプションに登録したりしているかを確認できます。</p><p><strong>注意：</strong>ベータ版では<strong>プッシュ通知の開封</strong>イベントに対応しています。計測している他のBrazeイベントへの対応も、すぐに追加できます。お気軽にご相談ください。</p></td></tr><tr><td><a href="#startio">Start.io</a></td><td><img alt="start.io_logo.png" src="https://files.readme.io/3aa0db6ddf43d1999bf7014648aa163aa5c535da4d289b039be35a44b97b5aef-14036504920081.png"/></td><td><p><span>Start.ioは、ユーザーの興味・関心に関する情報を含む、大規模なプロフィールデータベースを保有しています。</span></p><p><span>DCRをこのデータベースに接続すると、獲得したユーザーの興味・関心を把握し、実施中のキャンペーンで期待する成果を得られるかを分析できます。</span></p><p><span>たとえば、カジノゲームアプリで獲得したユーザーは、主にカジノゲームに関心を持っているでしょうか？それとも、ロールプレイングゲームへの関心が高いでしょうか？カジノゲームをあまり利用しないユーザーであれば、キャンペーンのROIは期待に届くでしょうか？</span></p><p><span><strong>注意：</strong></span></p><ul><li> <span>利用できる興味・関心の分類は、</span><a href="https://www.start.io/syndicated-segments/" target="_blank"><span>Start.ioのWebサイト</span></a><span>をご覧ください。</span> </li><li><span>Start.ioのデータは、米国のユーザーについてのみ利用できます。</span></li></ul></td></tr><tr><td><a href="#techsalerator">Techsalerator</a></td><td><img alt="techsalerator" src="https://files.readme.io/072a1b27e4121f8edc15ad478ca16fc35f3e090f110b7761055bd44b14522b0d-16487439752849.png"/></td><td><p><span>Techsaleratorは、144か国で現地から収集した消費者データの広範なデータベースを保有しています。人口統計属性、ライフスタイル、行動などの情報が含まれます。</span></p><p>DCRをこのデータベースに接続すると、キャンペーンで獲得したユーザーや、リエンゲージメントしたユーザーについて詳しく把握できます。得られた知見をキャンペーンの最適化に活用できます。</p><p>たとえば、キャンペーンで獲得したユーザーやリエンゲージメントしたユーザーの多くが、想定していたターゲットとは異なる年齢層に属していないでしょうか？他の年齢層にもターゲットを広げたいとお考えでしょうか？</p><p><span><strong>注意：</strong></span></p><ul><li> <span>利用可能なデータフィールドは、Techsaleratorの</span><a href="https://www.techsalerator.com/data-catalog" target="_blank"><span>データカタログ</span></a><span>の<strong>［Individual］</strong>タブをご覧ください。</span> </li><li> <span>国別のデータフィールドの提供状況は、</span><a href="https://www.techsalerator.com/data-marketplace" target="_blank"><span>国別のデータマーケットプレイス</span></a><span>をご覧ください。</span> </li></ul></td></tr><tr><td><a href="#evorra">Evorra</a></td><td><img alt="evorra.png" src="https://files.readme.io/4b45749fb072fef75ddccec4be35f6231a6d28fee2614d58244fe3e071aa7126-17613191508241.png"/></td><td><p><span>Evorraは、世界の35を超えるプロバイダーから、10億人を超えるユーザーのIDを集めた、Cookieを使用しないデータマーケットプレイスです。すべてのデータは同意を取得済みで、プライバシー要件に準拠しています。</span></p><p><span>Evorraは、主要な地域の多くで、ハッシュ化したメールアドレスによる高いマッチ率を実現しています。人口統計、社会経済的属性、小売、興味・関心や意向、エンターテインメント、スポーツ、ビジネス、テクノロジー、自動車などの属性を、自社のユーザーデータに追加できます。</span><br/> </p><p><span>このデータを使い、キャンペーンが想定したオーディエンスに届いているかを評価・最適化できます。たとえば、家族旅行の航空券を購入しようとしているユーザーを対象に、リターゲティングキャンペーンを実施したとします。実際にそのユーザーに接触できたでしょうか？それとも、一人旅向けのクルーズを予約しようとしているユーザーに届いていたでしょうか？</span></p><p><span><strong>注意：</strong></span></p><ul><li> <span>Evorraで利用できる幅広いユーザー属性</span>について詳しくは、担当のCSMまたは<a href="mailto:hello@appsflyer.com">hello@appsflyer.com</a>にお問い合わせください。 </li></ul></td></tr></tbody></table>

<div id="getting-started" />

## はじめに

以下の各タブの手順に従って、利用する連携を有効にしてください。

<div id="braze" />

<Accordion title="Braze">

<div id="prerequisites" />

> 🚧 **前提条件**
>
> Braze連携は、Snowflake経由のデータ共有を利用します。利用には以下が必要です。
>
> * SnowflakeとのSecure Data Sharingを含むBrazeの契約
> * アプリへのBraze SDKとAppsFlyer SDKの両方の実装

<div id="activating-the-integration" />

#### 連携の有効化

**Braze連携を有効にする手順：**

1. <Anchor target="_blank" href="https://www.braze.com/docs/partners/data_and_infrastructure_agility/data_warehouses/snowflake/#integration">Brazeのドキュメント</Anchor>に従ってBrazeチームと調整し、1つ以上のBrazeアプリグループから、AppsFlyerのSnowflakeアカウント`AEJUPNV.DCR_AWS_US_EAST_1_QA`へのデータ共有を設定します。
2. AppsFlyer SDKからユーザーごとの<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">CUID</Anchor>を送信するよう設定するか、<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S API</Anchor>でCUIDを送信してください。
   * 重要： CUIDは、Brazeの`external_user_id`と同じ値にする必要があります。
3. 担当のCSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)に、連携を有効にしたい旨をお知らせください。
   * データ共有元のBrazeの`app_group_id`を1つ以上お知らせください。

Braze側で必要な設定を完了すれば、AppsFlyer側で追加の[データアクセス](#費用に関する注意事項)料金は発生しません。

</Accordion>

<div id="startio" />

<Accordion title="Start.io">

<div id="activating-the-integration-1" />

#### 連携の有効化

**Start.io連携を有効にするには、AppsFlyerにご連絡ください。**

* このデータを使用するレポートを初めて実行した日から、30日間無料でStart.ioのデータにアクセスできます。
* 30日が経過すると、Start.ioと直接契約しない限り、このデータを使用するレポートは失敗します。担当のCSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせいただければ、手続きをサポートします。

</Accordion>

<div id="techsalerator" />

<Accordion title="Techsalerator">

<div id="activating-the-integration-2" />

#### 連携の有効化

**Techsalerator連携を有効にするには、AppsFlyerにご連絡ください。**

* レポートでTechsaleratorのデータを使用するには、事前にTechsaleratorと直接契約する必要があります。担当のCSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせいただければ、手続きをサポートします。
  * Techsaleratorのデータアクセスには、トライアル期間はありません。
* DCRでTechsaleratorのデータを有効にするまでに時間がかかる場合があります。利用開始予定日の少なくとも1週間前までにご連絡ください。

</Accordion>

<div id="evorra" />

<Accordion title="Evorra">

<div id="activating-the-integration-3" />

#### 連携の有効化

**Evorra連携を有効にするには、AppsFlyerにご連絡ください。**

* レポートでEvorraのデータを使用するには、事前にEvorraと直接契約する必要があります。担当のCSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせいただければ、手続きをサポートします。
  * Evorraのデータアクセスには、トライアル期間はありません。
* DCRでEvorraのデータを有効にするまでに時間がかかる場合があります。利用開始予定日の少なくとも1週間前までにご連絡ください。

</Accordion>

<div data-zendesk-anchors="h_01KSYY4VF60H3EYKV0W2B444SZ=%E6%96%B0%E6%A9%9F%E8%83%BD%E3%82%92%E3%81%8A%E8%A9%A6%E3%81%97%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84 overview=%E6%A6%82%E8%A6%81 h_01KSYY4VF6T66N55BTPY0M4H3H=%E6%A6%82%E8%A6%81 cost-considerations=%E8%B2%BB%E7%94%A8%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 h_01KSYY4VF6EBH1JN8FQS1VSBB9=%E8%B2%BB%E7%94%A8%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A0%85 available-integrations=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E9%80%A3%E6%90%BA h_01KSYY4VF6W8RV27NNFF6NBB6S=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E9%80%A3%E6%90%BA getting-started=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01KSYY4VF76KGFP82NER6VB0JB=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01KSYY4VF7PBN61GXX05HRFWBB=braze h_01KSYY4VF7CTZ4RYC69YP4NVX1=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 activating-the-integration-braze=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01KSYY4VF7EV5AEADD4F5XEGRG=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01KSYY4VF7DYKA6JQH02EG2NPD=startio activating-the-integration-startio=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-1 h_01KSYY4VF7J7SX4X40P9RD60W4=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-1 h_01KSYY4VF7BE2NAVWTM7XM1W64=techsalerator activating-the-integration-techsalerator=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-2 h_01KSYY4VF79H4J722SX3TFAK8F=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-2 h_01KSYY4VF76D2NMDVR710P0MFS=evorra h_01KSYY4VF7V0DRRJZ6Q6DNDS8Q=%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-3" />
