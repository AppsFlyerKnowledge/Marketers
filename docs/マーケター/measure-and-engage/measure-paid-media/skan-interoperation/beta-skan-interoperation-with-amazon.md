---
title: ［Beta機能］AmazonとのSKAN連携
metadata:
  keywords:
    - Marketers
    - Beta feature
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2024-08-15T09:36:46Z'
  edited_at: '2026-11-12T11:58:55Z'
  id: 27548444974353
  locale: ja
  section: SKAN interoperation
  section_id: 6552115163153
  url: https://support.appsflyer.com/hc/ja/articles/27548444974353
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **概要：** SKAN連携により、AmazonからAppsFlyerにSKANポストバックを共有し、AppsFlyerからAmazonにコンバージョン値の計測マッピングを共有できます。

<div id="note" />

> 📘 **注意**
>
> このクローズドベータへの参加を希望する場合は、Amazonの担当者にお知らせください。

<div id="skan-interoperability-appsflyer---amazon" />

## AppsFlyerとAmazonのSKAN連携

複数のアドネットワークパートナーを利用している場合は、AppsFlyerでSKAN連携を設定することをおすすめします。これにより、コストなどの指標を組み合わせたSKANのパフォーマンス指標を、AppsFlyer上で確認できます。

<div id="scope-of-skan-interoperability-with-amazon" />

### AmazonとのSKAN連携でできること

この連携により、AppsFlyerで設定したSKANコンバージョン値のマッピングを、AppsFlyerとAmazonの間で共有できます。そのため、両方のプラットフォームでパフォーマンス指標を確認できます。 Amazonが対応している項目については、<Anchor target="_blank" href="/marketers/ja/docs/skan-integrated-partners-list">付加情報の項目一覧</Anchor>をご覧ください。

<div id="amazon-dsp-app-install-ads-guidance" />

### Amazon DSPのアプリインストール広告に関するガイダンス

Amazon DSPのiOSアルファプログラムでは、AppsFlyerのユーザーがAmazonのプラットフォームとAppleのSKAdNetworkを活用して、iOSアプリのダウンロードキャンペーンを実施できます。プライバシーに配慮したパフォーマンス計測が可能です。このプログラムは、iOSアプリのユーザーを効果的に獲得し、エンゲージメントを促進したい広告主を対象としています。設定手順は次のとおりです。

**前提条件**

* <Anchor target="_blank" href="/marketers/ja/docs/sdk-integration-overview">AppsFlyer SDK</Anchor>が最新バージョンであることを確認してください。
* AppsFlyerでのSKAdNetworkの設定
  * アプリにAppsFlyer SDKを実装します。
  * AppsFlyerのConversion Studioで、SKAdNetworkのコンバージョン値スキーマを設定します。
  * SKAdNetworkが有効で、コンバージョンスキーマが正しく設定されていることを確認します。
* Amazonの広告主向け利用規約への同意

  * **運用代行サービスを利用する場合：** Amazonの担当者がAdvertiser Audience Agreement（広告主向けオーディエンス契約）への同意手続きをサポートします。
  * **セルフサービスを利用する場合：**
    * Amazon Adsアカウントにログインします。
    * Amazon DSP > Campaign Manager（キャンペーンマネージャー）> Events Manager（イベントマネージャー）> Conversions（コンバージョン）タブに移動します。
    * 規約への同意を求められた場合は、同意して次に進みます。

  **利用開始の手順**
* Amazon Adsへのアプリの登録
  * **運用代行サービスを利用する場合：** アプリのiTunes App IDとアプリ名をAmazonの担当者に伝えます。
  * **セルフサービスを利用する場合：**
    * advertising.amazon.comにログインします。
    * Amazon DSP > Campaign Manager（キャンペーンマネージャー）> Events Manager（イベントマネージャー）> Apps（アプリ）タブに移動します。
    * <strong>［Add App（アプリを追加）］</strong>をクリックし、モバイル計測パートナーとして<strong>［AppsFlyer］</strong>を選択して、次の情報を入力します。
      * Platform（プラットフォーム）：iOS
      * App Name（アプリ名）：対象アプリの名前
      * iTunes App ID：Apple App StoreのアプリURLに含まれるID（例：123456789）。
  * <strong>［SKAdNetwork measurement（SKAdNetwork計測）］</strong>を有効にして保存します。
  * Conversions（コンバージョン）タブで、Amazonがコンバージョンスキーマを認識していることを確認します。表示されないイベントがある場合は、Amazonの担当者にお問い合わせください。

**次のステップ**

* 運用代行サービスを利用する場合：利用開始の手続きが完了したら、Amazonの担当者にお知らせください。
* セルフサービスを利用する場合：Amazonのキャンペーン設定ガイドに沿って、キャンペーンの作成を開始します。

**プログラムの主な特徴**

* キャンペーンの種類：iOSアプリのユーザー獲得キャンペーン。
* 計測の仕組み：SKAdNetwork 2.0～4.0。
* 広告の配信先：Amazonのサービス、および一部の外部広告エクスチェンジにおけるアプリ内広告枠。
* レポート：AppsFlyerを通じて、キャンペーンの状況をリアルタイムで把握できます。

<div id="3" />

<div id="2" />

<div id="1" />

<div id="enabling-interoperation" />

### 連携の有効化

AppsFlyerとAmazonの管理画面で設定すると、連携が有効になります。アプリ自体で連携のための作業や変更を行う必要はありません。

**AppsFlyerとAmazonのSKAN連携を有効にする手順：**

| 手順 | 設定項目 | 詳細 |
| --- | --- | --- |
| 1 | アプリの前提条件 | <ul><li>アプリに最新のAppsFlyer SDKを実装します。</li></ul> |
| 2 | SKAN設定の確認 | AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKANソリューション</Anchor>を設定し、有効にします。<br /><br />**SKAN設定を確認する手順**：<ol><li>AppsFlyerで、**［設定］** > <strong>［SKAN Conversion Studio］</strong>に移動します。</li><li>オプション（⋮）をクリックし、<strong>［SKAN計測］</strong>がオンになっていることを確認します。<br />![skan-settings.png](https://files.readme.io/5a5b9b8b8a809336055340a14e49dacc16c5c0e95cda62c6dfb2ca9a11618d71-27548444964497.png)</li><li>使用する計測モードを選択します。<br />詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>をご覧ください。</li><li>設定したイベント名を、表記を変えずに正確に控えておきます。次の手順で使用します。</li></ol> |
| 3 | アプリ内イベントのマッピング | Amazon向けのアプリ内イベントのマッピングを確認し、必要に応じて変更します。 Amazonがスキーマを取得して連携を完了できるようにするには、**少なくとも1つのアプリ内イベントをAmazonにマッピングする必要があります**。<br /><br />**アプリ内イベントのマッピングを確認・設定する手順**：<ol><li>AppsFlyerで、**［設定］** > <strong>［有効な連携］</strong>に移動します。</li><li><strong>［Amazon Ads］</strong>を検索して選択します。</li><li><strong>［アプリ内イベントのポストバック］</strong>セクションで、次の設定を行います。<ol><li>［必須］<strong>［アプリ内イベントのポストバック］</strong>がオフの場合は、オンにします。</li><li><Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>で設定したアプリ内イベントが、Amazonのイベント名、または<Anchor target="_blank" href="/marketers/ja/docs/skan-cv-decode-map-your-cv-to-events">カスタムコンバージョンマップ</Anchor>内のイベントにマッピングされていることを確認します。<br />**注意：**`af_skad_revenue`を、Amazonのイベント名`OFF_AMAZON_purchases`にマッピングします。</li></ol></li><li><strong>［連携を保存］</strong>をクリックします。</li></ol> |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyer SKANソリューションガイド</Anchor>