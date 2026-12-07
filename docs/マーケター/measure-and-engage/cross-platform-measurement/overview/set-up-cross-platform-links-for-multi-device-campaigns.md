---
title: 複数デバイスを対象とするキャンペーン向けクロスプラットフォームリンクの設定
metadata:
  keywords:
    - Attribution
    - Advertisers
    - CTV
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Cross-Platform Measurement
  created_at: '2022-06-19T07:02:43Z'
  edited_at: '2026-11-18T16:46:30Z'
  id: 6966260647185
  locale: ja
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/ja/articles/6966260647185
---
> **概要：** あるプラットフォームで表示した広告から、別のプラットフォームのアプリインストールを促し、その成果をアトリビューション・計測する方法を説明します。たとえば、CTVで表示した広告からモバイルアプリのインストールにつなげる場合や、モバイルまたはPCのWeb上で表示した広告からコンソールアプリやCTVアプリのインストールにつなげる場合が該当します。

<div id="overview" />

## 概要

AppsFlyerのクロスプラットフォームアトリビューションリンク（インプレッションURL）を使用すると、あるプラットフォームで発生したインストールを、別のプラットフォームで表示された広告の成果として計測できます。同一世帯内の複数のインストールを、同じクロスプラットフォーム広告のインプレッションの成果として計測できます。

<div id="how-does-the-attribution-logic-work" />

### アトリビューションの仕組み

* AppsFlyerは、OneLinkテンプレートIDでインプレッションを識別し、そのテンプレートで設定された各プラットフォームに紐付けます。
* インストールは、アプリとプラットフォームで識別します。
* マッチングの仕組み：テンプレート単位のインプレッションを、確率モデリングによるアトリビューションで個々のアプリ起動と照合します。グループに含まれる、どのプラットフォーム版のアプリも照合の対象になります。

<div id="create-a-onelink-templatefor-cross-platform-attribution" />

## クロスプラットフォームアトリビューション用のOneLinkテンプレートの作成

1つのテンプレートで、複数のプラットフォームに展開するアプリをサポートできます。つまり、すべてのプラットフォームで同じテンプレートを使用できます。テンプレートには、モバイル、CTV、PC、コンソールなど、各プラットフォーム版のアプリをまとめて設定します。

1. クロスプラットフォームアトリビューション用の<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#create-a-onelink-template-with-redirection-logic-for-new-app-users">OneLinkテンプレート</Anchor>を作成、または編集します。
2. ［**クロスプラットフォームアトリビューション**］セクションで、［**編集**］→［**クロスプラットフォームアトリビューションを有効にする**］の順にクリックします。
3. 各プラットフォームのドロップダウンから、対象のアプリを選択します。**注意**：各アプリは、クロスプラットフォームアトリビューションが有効なOneLinkテンプレートのうち、1つにのみ追加できます。 <Image alt="Cross-platform attribution.png" src="https://files.readme.io/181eae8e98b26321c8aa46bab296f492ba543d645b4659af21e91fe976c08feb-24170762165521.png" width="476px" />

<div id="set-up-cross-platform-partner-integration" />

## クロスプラットフォームのパートナー連携の設定

クロスプラットフォームインプレッションURLを使用してクロスプラットフォームアトリビューションを設定するには、対象アプリごとにパートナー連携を設定します。

<div id="important" />

> 🚧 **重要**
>
> OneLinkテンプレートで選択したすべての対象アプリで、次の手順に従ってパートナー連携を有効にしてください（[前のセクション](#クロスプラットフォームアトリビューション用のonelinkテンプレートの作成)を参照）。対象アプリのいずれかで連携が無効になっていると、クロスプラットフォームアトリビューションは行われません。

<div id="h_01K2HBXDWSG3R1WZXT5RB0W48D" />

<Accordion title="ステップ1：パートナー連携の対象アプリの選択">

1. AppsFlyerのサイドメニューで、［**連携**］＞［**パートナー連携**］＞［**有効な連携**］を選択します。
2. 連携済みパートナーを選択します。
3. ［**連携**］タブで、［**アプリ**］のドロップダウンから対象アプリを選択します。

</Accordion>

<div id="step-2-enable-viewthrough-attribution" />

<Accordion title="ステップ2：ビュースルーアトリビューションの有効化">

連携済みパートナーが使用するリンクでは、ビュースルーアトリビューションを有効にします。

1. ［**連携**］タブで、［**インストールのビュースルーアトリビューション**］をオンにします。
2. ［**連携を保存**］をクリックします。

</Accordion>

<div id="step-4-create-an-attribution-link-crossplatform-impression-url" />

<Accordion title="ステップ3：アトリビューションリンク（クロスプラットフォームインプレッションURL）の作成">

連携済みアドネットワーク用の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#attribution-link-tab">アトリビューションリンク</Anchor>（クロスプラットフォームインプレッションURL）を作成するには：

1. AppsFlyerのサイドメニューで、［**連携**］＞［**パートナー連携**］＞［**有効な連携**］を選択し、連携済みパートナーを選択します。
2. ［**アトリビューションリンク**］タブで<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#attribution-link-tab">OneLinkリンク</Anchor>を作成する際に、［OneLinkを使用］を選択します。
3. ［**OneLinkテンプレートを選択**］のリストで、[クロスプラットフォームアトリビューション用に作成したOneLinkテンプレート](#クロスプラットフォームアトリビューション用のonelinkテンプレートの作成)を選択します。
4. ［**ビュースルーアトリビューション**］までスクロールします。![](https://files.readme.io/0db03066a7f7c14c68d36a019d9791dfea44e6df3e8f5bdb6f5e4b71d5e78a08-12602245845649.png)
5. ［**クロスプラットフォームアトリビューション**］をオンにします。これにより、インプレッションアトリビューションリンクに`af_xplatform=true`パラメータが追加され、クロスプラットフォームアトリビューションが有効になります。このパラメータがない場合、URLは通常のインプレッションURLとして機能し、複数のインストールを同じインプレッションの成果として計測できません。
6. ［**クロスプラットフォームのビュースルーアトリビューションのルックバック期間**］を設定します。これにより、インプレッションアトリビューションリンクに`af_xplatform_vt_lookback`パラメータが追加されます。このパラメータは、インプレッションの発生後、アプリのインストールをそのインプレッションの成果として計測できる時間数（最大72時間）を指定します。
7. 必要に応じて、その他のアトリビューションパラメータを追加します。クロスプラットフォームのアプリキャンペーンを識別できる命名規則を使用してください。 データや指標を追加するために使用できるパラメータについては、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">こちら</Anchor>をご覧ください。リンクの例：

   ```http
   https://impressions.onelink.me/{template_id}?pid=__media_source__&af_xplatform=true&af_xplatform_vt_lookback=24h&af_siteid=__CSITE__&c=__ctv_to_mobile__&af_channel=__PLACEMENT__&af_c_id=__CAMPAIGN_ID__&af_adset=__AID_NAME__&af_adset_id=__AID__&af_ad=__CID_NAME__&af_ad_id=__CID__&af_source_platform=__source_platform__&af_source_device_category=__device_category__&af_ad_type=__CTYPE__&redirect=false
   ```
8. リンクをアドネットワークに渡し、CTV、PC、コンソールに表示する広告に設定してもらいます。

<div id="important-1" />

> 🚧 **重要**
>
> オウンドメディアや未連携のパートナーでは、必要に応じてパラメータを追加します。  データや指標を追加するために使用できるパラメータについては、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">こちら</Anchor>をご覧ください。

</Accordion>

<div id="equal-priority-advanced-setting" />

<Accordion title="詳細設定 ｜ 同等の優先度の設定（任意）">

クロスプラットフォームアトリビューションでは、クリックとインプレッションに**同等の優先度**を設定できます。この詳細設定を使用すると、AppsFlyerは、CTVやコンソールなどで発生したインプレッションを、クリックと同じアトリビューション優先度で扱います。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#アトリビューション方法の判定優先順位">アトリビューション方式の優先順位</Anchor>をご覧ください。

**同等の優先度を有効にするには：**

1. ［クロスプラットフォーム設定］セクションで、［**同等の優先度**］チェックボックスを選択します。
2. ［**保存**］をクリックします。

<div id="note" />

> 📘 **注意**
>
> 同等の優先度を有効にすると、AppsFlyerが他のソースよりも自社のアトリビューション結果を優先する場合があります。アトリビューション戦略全体との整合性を確認したうえで、慎重に使用してください。

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| <span id="attribution-window"></span>アトリビューション期間 | ルックバック期間を指定するパラメータ`af_xplatform_vt_lookback`に応じて、1～72時間です（デフォルトは24時間）。 |
| <span id="retargeting"></span>リターゲティング | <ul><li>リアトリビューション：他のプラットフォームからモバイルへの誘導で対応しています。モバイル以外のプラットフォームへの誘導には対応していません。</li><li>リエンゲージメント：対応していません。</li></ul> |
| <span id="attribution-method"></span>アトリビューション方式 | 確率モデリングを使用したビュースルーアトリビューション |
| <span id="household-attribution"></span>世帯単位のアトリビューション | 対応しています。同一世帯内の複数のインストールを、同じクロスプラットフォーム広告のインプレッションの成果として計測できます。 |
| <span id="reporting"></span>レポート | <ul><li>クロスプラットフォームのインストールは、通常のAppsFlyerのダッシュボードとレポートで確認できます。<ul><li>集計データの<Anchor target="_blank" href="/marketers/ja/docs/getting-started-with-appsflyer-dashboards">ダッシュボード</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview">レポート</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータレポート</Anchor></li></ul></li><li>クロスプラットフォームのインプレッションは、アプリ単位のダッシュボードには表示されません。ただし、Data Lockerの<Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports#user-journey">クロスプラットフォームエンゲージメントレポート</Anchor>で確認できます。</li><li>クロスプラットフォームキャンペーンを簡単に識別できるパラメータの命名規則を使用してください。</li></ul> |
| <span id="ip-masking"></span>IPマスキング | IPマスキングはアプリ単位の機能であるため、クロスプラットフォームエンゲージメントには対応していません。 `ip_masking`が設定されている場合、インストールはクロスプラットフォームエンゲージメントの成果として計測されません。 |
| <span id="ctvto-mobile"></span>CTVからモバイルへの誘導 | CTVからモバイルへのアトリビューションは、クロスプラットフォームキャンペーンの実施を許可された[連携済みパートナー](/docs/set-up-cross-platform-links-for-multi-device-campaigns#list-of-ad-networks)のみが利用できます。 |
| <span id="cross-platform-attribution-links-in-mobile-devices"></span>モバイルデバイス上のクロスプラットフォームアトリビューションリンク | クロスプラットフォームアトリビューションリンクがモバイルデバイスで表示された場合、アトリビューションには通常のモバイル向け確率モデリングのロジックを使用します。<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#tv-screens">CTV</Anchor>、PC、コンソール向けのクロスプラットフォームアトリビューションの仕組みは適用されません。そのため、モバイルで発生したインプレッションには、クロスプラットフォームのインプレッションで利用できる[同等の優先度](#step-3-enable-equal-priority-for-crossplatform-impressions)、[延長されたルックバック期間](#attribution-window)、[世帯単位のアトリビューション](#household-attribution)は適用されません。 |
| <span id="agency-permissions"></span>代理店の権限 | 代理店側で「クロスプラットフォームのアトリビューション優先度を同等にする」のオン・オフを切り替えることはできません。この設定は、該当アドネットワークに対する広告主の設定がそのまま適用されます。 |

<div id="discrepancies" />

## データの差異

AppsFlyerとtvScientificでは、アトリビューションモデルが異なります。このため、tvScientificとAppsFlyerのダッシュボードに差異が生じる場合があります。差異が生じる理由を次の表に示します。

| 要因 | tvScientific | AppsFlyer |
| --- | --- | --- |
| 基本モデル | 成果への貢献度を分配するアトリビューションモデル | ラストタッチアトリビューションモデル |
| ルックバック期間 | 最大30日 | 最大72時間 |
| リターゲティング | 新規ユーザー（インストール）と既存ユーザー（リエンゲージメント）の両方をアトリビューション | 新規ユーザー（インストール）のみをアトリビューション |
| コストの割り当て | OSを問わずインプレッションにコストを割り当て | iOSとAndroidのシステムで、それぞれ別にインプレッションにコストを割り当て |

<div id="faq" />

## よくある質問

<div id="does-enable-viewthrough-attribution-via-probabilistic-modeling-need-to-be-turned-on" />

<Accordion title="「確率モデリングによるビュースルーアトリビューションを有効にする」をオンにする必要はありますか？">

いいえ。クロスプラットフォームのビュースルーアトリビューションを利用するために、アプリ設定の「確率モデリングによるビュースルーアトリビューションを有効にする」をオンにする必要はありません。

</Accordion>

<div id="why-don-t-i-see-impressions-for-my-crossplatform-campaigns-in-the-dashboard" />

<Accordion title="クロスプラットフォームキャンペーンのインプレッションがダッシュボードに表示されないのはなぜですか？">

クロスプラットフォームのインプレッションは、アプリ単位のダッシュボードには表示されません。これは、CTVの1つのインプレッションから、異なるアプリで複数のコンバージョンが発生することがあり、インプレッション数をアプリごとに正確に配分できないためです。インプレッションデータは、<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-data-via-data-locker#レポートの種類と利用条件">Data Lockerのクロスプラットフォームエンゲージメントレポート</Anchor>で確認できます。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H8V0RV7X8JEVEJ36TJB1X43D=%E6%A6%82%E8%A6%81 app-group-vs-individual-app-%E2%80%93-attribution-logic=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KANVNVCY6JFTJ1SVK3DGM54C=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF step-1-create-or-edit-a%C2%A0onelink-template%C2%A0for-crossplatform-attribution=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E7%94%A8%E3%81%AEonelink%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01HVECG1TZ8B5GH28CZM2186BF=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E7%94%A8%E3%81%AEonelink%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 set-up-crossplatform-attribution=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HVECG1TZSDTP0WBG7XYM509G=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A 01JEKG3V0C75G782RC7CE9DAV2=%E9%87%8D%E8%A6%81 h_01HVECG1TZKNG17STSN5XJAF9C=step-2-enable-viewthrough-attribution step-4-create-an%C2%A0attribution-link%C2%A0crossplatform-impression-url=step-4-create-an-attribution-link-crossplatform-impression-url h_01HVECG1TZ6WP257R9D8A105FR=step-4-create-an-attribution-link-crossplatform-impression-url h_01HVECG1TZ3K1EFA22716K2B9X=%E9%87%8D%E8%A6%81-1 h_01K2HBZKX0EJHSVCXJJ97NMVXZ=equal-priority-advanced-setting equal-priority-impact-note=%E6%B3%A8%E6%84%8F h_01K2HBZKX0ECJPTQMPPXC3JBVC=%E6%B3%A8%E6%84%8F traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HVED5DJPFR5XCWYDSYCHMCR6=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 discrepancies=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 h_01HVED5DJPMP3AQDTN3GM77T2F=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HVED5DJPBPDSZ0AAY1RG8NEZ=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01K4AC2J63B4MBTDGZHH7ACRCG=does-enable-viewthrough-attribution-via-probabilistic-modeling-need-to-be-turned-on why-don%E2%80%99t-i-see-impressions-for-my-crossplatform-campaigns-in-the-dashboard=why-don-t-i-see-impressions-for-my-crossplatform-campaigns-in-the-dashboard h_01K4AC2J63KBF8X20DMNPW1GTK=why-don-t-i-see-impressions-for-my-crossplatform-campaigns-in-the-dashboard" />
