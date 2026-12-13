---
title: TikTok for BusinessとのSKAN連携
metadata:
  keywords:
    - Advertisers
    - ios14
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2021-03-14T12:05:58Z'
  edited_at: '2026-11-12T11:59:10Z'
  id: 360018499098
  locale: ja
  section: SKAN interoperation
  section_id: 6552115163153
  url: https://support.appsflyer.com/hc/ja/articles/360018499098
---
> **概要：** SKAN連携により、TikTokからAppsFlyerにSKANポストバックを共有し、AppsFlyerからTikTokにコンバージョン値の計測マッピングを共有できます。

<div id="skan-interoperability-appsflyer---tiktok" />

## AppsFlyerとTikTokのSKAN連携

複数のアドネットワークパートナーを利用している場合は、AppsFlyerでSKAN連携を設定することをおすすめします。これにより、コストなどの指標を組み合わせたSKANのパフォーマンス指標を、AppsFlyer上で確認できます。

<div id="scope-of-skan-interoperability-with-tiktok" />

### TikTokとのSKAN連携でできること

この連携により、AppsFlyerで設定したSKANコンバージョン値のマッピングを、AppsFlyerとTikTokの間で共有できます。そのため、両方のプラットフォームでパフォーマンス指標を確認できます。 TikTok for Businessとの連携（従来の連携、または<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">アドバンスSRN</Anchor>連携）を有効にすると、最適化に使用するイベントがAppsFlyerからTikTokに送信されます。 TikTokが対応している項目については、<Anchor target="_blank" href="/marketers/ja/docs/skan-integrated-partners-list">付加情報の項目一覧</Anchor>をご覧ください。

<div id="tiktok-for-business-guidance" />

### TikTok for Businessのガイダンス

TikTok for Businessのキャンペーンを設定する際は、TikTokの<Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10000858">iOS 14 Impact & Guidance（iOS 14の影響とガイダンス）</Anchor>を読み、以下の点を考慮してください。

* <Anchor target="_blank" href="/marketers/ja/docs/sdk-integration-overview">AppsFlyer SDK</Anchor>が最新バージョンであることを確認してください。
* TikTok for Businessで広告を配信するアプリごとに、[TikTok App IDを設定](https://ads.tiktok.com/help/article?aid=10001060)します。
  * TikTok App IDはTikTok Ads Managerで生成される一意のコードで、TikTokがアプリの所有者である広告主を確認するために使用します。
  * 必須ではありませんが、すべてのアプリのApp IDを入力することをおすすめします。  
    これにより、TikTok for Businessのデータをより適切に管理し、追加のプロダクトを利用できるようになります。
  * **複数のTikTok App IDを追加する手順：**
    1. 最初のTikTok App IDを入力します。
    2. <strong>［Enter］</strong>キーを押します。
    3. 次のTikTok App IDを入力します。
  * TikTok App IDを設定しても、AppsFlyerのデータには影響しません。
  * 詳しくは、[iOS 14向けのTikTok App IDの要件](https://ads.tiktok.com/help/article?aid=10001070)をご覧ください。
* bytedanceglobal\_intとtiktokglobal\_intの[コンバージョンイベントのマッピングを完了](/docs/skan-interoperation-with-tiktok-for-business#3)します。
* キャンペーン数の制限と、アカウント・キャンペーンの統合に関するガイダンスを確認してください。

SKANの設定と戦略については、TikTok for Businessのアカウント担当者と直接ご相談ください。

TikTokは、以下のSKAN機能に対応しています。

* コンバージョン計測APIによる計測と最適化。
* TikTok for BusinessにおけるiOS 14専用キャンペーンのレポート。

<div id="campaign-limits-for-dedicated-ios-14-campaigns" />

### iOS 14専用キャンペーンの上限

SKAN APIの制限により、TikTok for BusinessでiOS 14専用キャンペーンを作成する場合には、以下の制限があります（アプリインストール広告、およびアプリの新規ユーザー獲得向けダイナミックプロダクト広告が対象）。

* iOSアプリでは、キャンペーンは最大15件、広告グループはキャンペーンごとに5件に制限されます。
* iOS 14専用キャンペーンには、以下の制限もあります。
  * 複数の広告アカウントから作成できますが、有効なキャンペーンは合計15件までです。
  * 対象となるすべてのキャンペーン目的が、この上限（15件）の対象です。上限に達した場合は、いずれかのキャンペーンを一時停止・無効化・削除してから少なくとも72時間待ち、キャンペーンの作成枠が空いてから、新しいキャンペーンを開始する必要があります。

<div id="3" />

<div id="2" />

<div id="1" />

<div id="enabling-interoperation" />

### 連携の有効化

AppsFlyerとTikTok for Businessの管理画面で設定すると、連携が有効になります。アプリ自体で連携のための作業や変更を行う必要はありません。

**AppsFlyerとTikTok for BusinessのSKAN連携を有効にする手順：**

| 手順 | 項目 | 詳細 |
| --- | --- | --- |
| 1 | アプリの前提条件 | <ul><li>アプリに最新のAppsFlyer SDKを実装します。</li></ul> |
| 2 | SKAN設定の確認 | AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKANソリューション</Anchor>を設定し、有効にします。<br /><br />**SKAN設定を確認する手順**：<ol><li>AppsFlyerで、**［設定］** > <strong>［SKAN Conversion Studio］</strong>に移動します。</li><li>オプション（⋮）をクリックし、<strong>［SKAN計測］</strong>がオンになっていることを確認します。<br />![skan-settings.png](https://files.readme.io/5a5b9b8b8a809336055340a14e49dacc16c5c0e95cda62c6dfb2ca9a11618d71-27548444964497.png)</li><li>使用する計測モードを選択します。<br />詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>をご覧ください。</li><li>設定したイベント名を、表記を変えずに正確に控えておきます。次の手順で使用します。</li></ol> |
| 3 | アプリ内イベントのマッピング | TikTok for Business向けのアプリ内イベントのマッピングを確認し、必要に応じて変更します。<br /><br />**アプリ内イベントのマッピングを確認・設定する手順**：<ol><li>AppsFlyerで、**［設定］** > <strong>［有効な連携］</strong>に移動します。</li><li><strong>［TikTok for Business］</strong>を検索して選択します。</li><li><strong>［連携］</strong>タブで、<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">TikTok for Businessとの連携が有効になっており、設定が完了している</Anchor>ことを確認します。</li><li><strong>［アプリ内イベントのポストバック］</strong>セクションで、次の設定を行います。<ol><li>［必須］<strong>［アプリ内イベントのポストバック］</strong>がオフの場合は、オンにします。</li><li><Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>で設定したアプリ内イベントが、TikTok for Businessのイベント名、または<Anchor target="_blank" href="/marketers/ja/docs/skan-cv-decode-map-your-cv-to-events">カスタムコンバージョンマップ</Anchor>内のイベントにマッピングされていることを確認します。<br />**注意：** SKANコンバージョンスキーマで収益全体を計測する場合にのみ、`af_skad_revenue`をTikTokの`Purchase`イベントにマッピングします。<br />![](https://files.readme.io/a5b5f9cccacd4cc531a09413e4e5040a8214abc3a8a7f795fbec678e81ab603e-25706935571217.jpg)</li></ol></li><li><strong>［連携を保存］</strong>をクリックします。</li></ol> |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyer SKANソリューションガイド</Anchor>