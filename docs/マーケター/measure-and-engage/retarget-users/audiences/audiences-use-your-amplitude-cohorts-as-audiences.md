---
title: Audiences ｜ Amplitudeのコホートをオーディエンスとして使用
metadata:
  keywords:
    - Audiences
    - Premium
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2022-02-23T14:27:13Z'
  edited_at: '2026-11-18T18:31:19Z'
  id: 4470658876817
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/4470658876817
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** AmplitudeのコホートをインポートオーディエンスとしてAppsFlyerに同期し、ファーストパーティデータを活用できます。

<div id="about-the-amplitude-integration" />

## Amplitude連携について

**AppsFlyer AudiencesとAmplitudeの連携**により、Amplitudeアカウントで定義したコホートを、<Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems">インポートオーディエンス</Anchor>としてAppsFlyerに直接同期できます。 AppsFlyerを通じて、これらのセグメントとパートナーの接続の管理・維持、接続先のキャンペーン指標の確認を一元的に行えます。また、AmplitudeとAppsFlyerのファーストパーティデータを紐付け、両方の強みを活用できます。

同期は1回のみ、または日次・毎時の定期同期に設定できます。

<div id="setting-up-the-integration" />

## 連携の設定

AudiencesとAmplitudeの連携は、Amplitude側で設定します。

<div id="define-appsflyer-data-destinations" />

### AppsFlyerのデータ送信先の定義

<strong>Amplitudeで以下の手順を行い、AppsFlyerのデータ送信先を定義します。</strong><em>注意：AppsFlyerにオーディエンスをインポートするアプリごとに、個別のデータ送信先を定義する必要があります。</em>

1. Amplitudeの［**Data Destinations**］で［**AppsFlyer**］タイルを選択します。
2. ［**Cohort Destinations**］で［**AppsFlyer**］を選択します。
3. ［**Connect to AppsFlyer**］ダイアログに以下の情報を入力します。

   **重要：** Amplitudeアカウントに既存のAppsFlyerデータ送信先がある場合、ダイアログには既存の送信先をすべて表示するスクロール可能なリストが表示されます。新しい送信先を作成するには、リストの末尾までスクロールし、［**Add another destination**］をクリックします。

   <Image align="center" alt="" src="https://files.readme.io/ba47fc9a411bd55d84ad34ccd5c1d74fecb1648f8f7aed3ae713965bef616ae8-33375708375441.png" />

   

| 項目 | 説明 |
| --- | --- |
| 名前 | 送信先の名前を入力します。<br /><br />1つのAmplitudeプロジェクトに複数のAppsFlyer送信先を作成する場合（プロジェクトに複数のアプリがある場合など）は、後で簡単に識別できる名前にしてください。 |
| AppsFlyer APIトークンV2.0 | **以下の手順でAppsFlyer APIトークンを取得します。**<ol><li>上部メニューバーから、右上のメールアドレスのドロップダウンでユーザーメニューを開きます。</li><li>［**セキュリティセンター**］を選択します。</li><li>［**AppsFlyer APIトークン**］で、［**AppsFlyer APIトークンの管理**］をクリックします。</li><li>［**V2.0**］トークンをコピーします。</li></ol> |
| AppsFlyerのアプリID | この送信先の対象アプリのアプリIDを、AppsFlyerの管理画面に表示されるとおりに入力します。<br /><br />![amplitude_app_id_from_appsflyer_dashboard.png](https://files.readme.io/2e7da9a20f0c4b59e58f51823dd9753ecc36b77e84622821cb3cb65e4f7b2743-33375708378385.png) |
| プラットフォーム | アプリのプラットフォーム（iOSまたはAndroid）を選択します。 |
| 識別子 | 左側でAmplitudeのユーザープロパティ、右側で対応するAppsFlyerのキーを選択し、両者のデータの紐付け方法を指定します。 AppsFlyerのキーは、以下のいずれかを選択してください。<ul><li>**iOSオーディエンス：** iOS Advertiser ID、Amplitude User ID、AppsFlyer Customer User ID</li><li>**Androidオーディエンス：** Google Advertiser ID、Amplitude User ID、AppsFlyer Customer User ID</li></ul> |

4. ［**Save**］をクリックし、新しいAppsFlyer送信先を保存します。

<div id="sync-amplitude-cohorts-to-appsflyer-destinations" />

### AmplitudeのコホートとAppsFlyer送信先の同期

**次に、以下の手順でAmplitudeのコホートをAppsFlyerの送信先に同期します。**

1. Amplitudeの［**Cohorts**］で、AppsFlyerオーディエンスを作成する対象のコホートを選択します。新しいコホートを作成することもできます。
2. ［**Click to view the cohort details**］リンクをクリックします。
3. ［**Cohort Definition**］ページで［**Sync to…**］ボタンをクリックします。
4. AppsFlyerタイルを選択し、［**Next**］をクリックします。

   ［**Define Destination and Cadence**］ダイアログが開きます。

   <Image align="center" alt="amplitude_define_destination_and_cadence_dialog.png" src="https://files.readme.io/100b1ca87308baa4405c2961f2a77afc97c34b7bc3a4e6a1afe39f040300d1f9-4562247577489.png" />
5. ［**Select an API target to sync to**］リストから、対象のAppsFlyer送信先の名前を選択します。
6. このコホートを1回だけ同期するか、定期的に同期するかを選択します。定期同期の場合は、日次または毎時を選択します。
7. ［**Sync**］ボタンをクリックし、同期を開始します。

初回の同期が正常に完了すると、Audiencesの管理画面の［Audiences］タブに、このコホートの新しいオーディエンスが表示されます。

デフォルトのオーディエンス名は、同期したAmplitudeコホートの名前に英数字の識別子を付けたものです。必要に応じて、Audiencesの管理画面でオーディエンス名を変更できます。

<Image align="center" alt="amplitude_imported_audience.png" src="https://files.readme.io/067f140a58f45557cb11b3845ec341d438273fcabbdf6f5c21d753071ceeeb3f-4562234292113.png" />

<div data-zendesk-anchors="overview=amplitude%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HNZP6HDVC5RBMKTCZY81HG4M=amplitude%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 setting-up-the-integration=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HNZP6HDVZH6Q1KGJE7FXSPMT=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A define-appsflyer-data-destinations=appsflyer%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E9%80%81%E4%BF%A1%E5%85%88%E3%81%AE%E5%AE%9A%E7%BE%A9 h_01HNZP6HDVV3GSEPARCY1VABX8=appsflyer%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E9%80%81%E4%BF%A1%E5%85%88%E3%81%AE%E5%AE%9A%E7%BE%A9 sync-amplitude-cohorts-to-appsflyer-destinations=amplitude%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E3%81%A8appsflyer%E9%80%81%E4%BF%A1%E5%85%88%E3%81%AE%E5%90%8C%E6%9C%9F h_01HNZP6HDV6EFPCM5FE5XBAS78=amplitude%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E3%81%A8appsflyer%E9%80%81%E4%BF%A1%E5%85%88%E3%81%AE%E5%90%8C%E6%9C%9F" />
