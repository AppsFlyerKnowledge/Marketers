---
title: TikTok for Business ｜ PC・コンソールアプリ向けWeb連携の設定
metadata:
  keywords:
    - Marketers
    - PC & Console Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - PC & Console Attribution
  created_at: '2025-10-31T13:58:16Z'
  edited_at: '2026-11-12T12:00:17Z'
  id: 40500157955601
  locale: ja
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ja/articles/40500157955601
---
> **概要：** PC・コンソールアプリ向けにTikTok WebとAppsFlyerを連携し、TikTok Webでキャンペーンを設定する方法を説明します。

<div id="warning" />

> ❗️ **警告**
>
> この連携は、Steam、Epic、Native PCなどのPC・コンソールアプリでのみ利用できます。モバイルアプリについては、<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">TikTok Ads連携の設定</Anchor>をご覧ください。

<div id="overview" />

## 概要

この記事では、PC・コンソールアプリ向けにTikTok WebとAppsFlyerを連携し、利用するための情報と手順を説明します。

<div id="prerequisite" />

### 前提条件

TikTok Web連携を有効にする前に、TikTok Ads Managerでビジネスアカウントを用意してください。

<div id="activating-partner-in-appsflyer" />

## AppsFlyerでのパートナーの有効化

**パートナー連携を有効にする手順：**

1. AppsFlyerのサイドメニューから、<strong>［連携］</strong> > <strong>［パートナー連携］ > ［Marketplace］</strong>タブを開きます。
2. **TikTok Web**（`tiktokweb_int`）を検索します。
3. <strong>［連携する］</strong>をクリックします。設定ページに移動します。
4. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。パートナーを利用している間は、トグルをオン（<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">有効</Anchor>）にしておく必要があります。
5. 次のセクションの説明に従って、該当するタブで設定を完了します。

<div id="setting-up-tiktok-web-in-appsflyer" />

## AppsFlyerでのTikTok Webの設定

この設定では、TikTok Events API経由でTikTok Webに送信するポストバックも設定できます。 TikTok Web（tiktokweb\_int）連携では、TikTok Adsが提供するEvents APIを使用します。このAPIにより、広告主は**PC・コンソールアプリ**のデータをTikTokのサーバーに直接送信できます。送信できるデータには、モバイル以外のプラットフォーム（Webサイトやアプリ）で発生した購入、登録、その他のコンバージョンなど、ユーザーの行動が含まれます。 TikTok Adsはこのデータを、広告ターゲティングの最適化、広告成果の計測、リターゲティング用のカスタムオーディエンスの作成に使用します。

TikTok Web連携で送信できるポストバックは、インストールとアプリ内イベントのみです。

<div id="integration-tab" />

<Accordion title="［連携］タブ">

<strong>［連携］</strong>タブは、以下のセクションで構成されています。

<div id="activate-partner" />

#### パートナーを有効化

連携を設定するには、まず<strong>［パートナーを有効化］</strong>をオンにする必要があります。

<div id="general-settings" />

#### 一般設定

* **ピクセルID：** ピクセルIDを入力します。[こちら](https://business-api.tiktok.com/portal/docs?id=1771100865818625)の手順に従って、TikTok Ads ManagerでピクセルIDを生成するか、既存のIDを取得できます。
* **アクセストークン：** アクセストークンを入力します。生成または取得の方法は、[こちらの手順](https://business-api.tiktok.com/portal/docs?id=1771100865818625)をご覧ください。
* **［TikTok Adsによるユーザーの個人情報の利用を制限（CCPA）］：** <Anchor target="_blank" href="/marketers/ja/docs/send-opendsr-api-requests">データ保護法</Anchor>に対応するには、この設定をオンにします。

  <div id="note" />

  > 📘 **注意**
  >
  > CCPAのプライバシー規制に対応すると、カリフォルニア州や、個人情報の取り扱いに特に配慮が必要な米国のその他の州に居住するTikTok Adsユーザーのデータが制限されます。


<div id="enable-view-through-attribution" />

#### ビュースルーアトリビューションの有効化

AppsFlyerは、確率論的モデリング（PMOD）と、<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors">Smart Script</Anchor>または<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor>を設置したランディングページを使用して、TikTok Webキャンペーンのビュースルーアトリビューションに対応しています。これにより、ユーザーが広告を閲覧した後、直接クリックせずにアプリをインストールした場合でも、プラットフォームをまたいでインストールのアトリビューションを行えます。

ユーザーがTikTok Web広告をクリックし、<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors">Smart Script</Anchor>または<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor>を設置したランディングページに移動すると、AppsFlyerはその後のアプリインストールのアトリビューションを行えます。 `ttclid`を取得できる場合は、TikTokに送信するポストバックにも含めることで、アトリビューションの精度を高めます。

ビュースルーアトリビューションを有効にする手順：

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > **［有効な連携］** > <strong>［TikTok web ads］</strong>を開きます。
2. <strong>［連携］</strong>タブで、<strong>［インストール計測］</strong>セクションまでスクロールします。
3. <strong>［インストールのビュースルーアトリビューション］</strong>をオンにします。
4. <strong>［任意］［クロスプラットフォームの同等アトリビューション優先度］</strong>をオンにし、ルックバック期間を設定します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-cross-platform-links-for-multi-device-campaigns#step-3-enable-equal-priority-for-crossplatform-impressions">クロスプラットフォームのインプレッションに同等の優先度を設定する方法</Anchor>**をご覧ください。**
5. <strong>［計測リンク］</strong>タブを開きます。
6. <strong>［ビュースルーアトリビューション］</strong>セクションまでスクロールし、**ビュースルールックバック期間**を設定します（最大24時間）。
7. <strong>［連携を保存］</strong>をクリックして設定を適用します。

<div id="default-postbacks" />

#### デフォルトのポストバック

インストールのポストバックは、TikTok Webにのみ自動送信されます。

<div id="in-app-event-postbacks" />

#### アプリ内イベントのポストバック

TikTok Webに送信するアプリ内イベントのポストバックのマッピングを設定します。これらのイベントは、TikTok Ads Managerで確認できます。

1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
2. <strong>［イベントを追加］</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントを一覧に追加します。以下の表に、設定する項目を示します。

| **パラメータ名** | **説明** |
| --- | --- |
| AppsFlyerイベント | アプリに実装したSDKまたはサーバー間イベントを通じて、AppsFlyerが受信したイベント名です。<ul><li>［項目を追加］をクリックし、イベント名を入力して確定します。</li></ul> |
| パートナー側のイベント名／ID | パートナー側で定義されている、各イベント固有の名前またはIDです。<ul><li>ドロップダウンから、事前定義されたパートナーイベントのうち最も適切なものを選択します。</li></ul> |
| 対象ユーザーの流入元 | このパートナーのみ：このパートナーから流入したユーザーが実行した、このパートナーにアトリビューションされたイベントについてのみ、アプリ内イベントのポストバックを送信します。 |
| 送信するデータ | イベント値と収益：収益値（イベントに含まれる場合）を含むすべてのイベントパラメータをポストバックで送信します。 |

3. ［任意］<strong>［条件を追加］</strong>アイコンをクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">送信条件を設定</Anchor>します。
4. 必要に応じて<strong>［アプリ内イベントのポストバック送信期間］</strong>を設定します（詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#アプリ内イベントのポストバック期間">アプリ内イベントのポストバック送信期間の設定</Anchor>をご覧ください）。
5. <strong>［連携を保存］</strong>をクリックします。
6. ［任意］連携を保存した後、設定ページから移動せずに、他のアプリについてもこのパートナーとの連携を設定できます。
   1. <span class="af-ol-a"></span>左上のパートナー名の下にあるアプリ名をクリックして、アプリ一覧を開きます。
   2. ドロップダウンから別のアプリを選択します。
   3. 選択したアプリで、連携手順を繰り返します。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="［計測リンク］タブ">

現在、AppsFlyerのUIでアトリビューションリンクを生成することはできません。 Smart Scriptを使ったクロスプラットフォーム向けランディングページを使用するか、アプリ用の直接アトリビューションリンクを作成してください（以下の表を参照）。

<Table>
  <thead>
    <tr>
      <th>
        方法
      </th>
      <th>
        作業内容
      </th>
      <th>
        担当者
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        クロスプラットフォーム向けランディングページ
      </td>
      <td>
        **推奨：** EpicとSteamなど、複数のプラットフォームで提供しているアプリをキャンペーンで宣伝する場合に適しています。  
        <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#landing-page">クロスプラットフォーム向けランディングページについて</Anchor>  
        <Anchor target="_blank" href="/marketers/ja/docs/cross-platform-landing-pages-with-smart-script">クロスプラットフォーム向けランディングページの設定方法</Anchor>

        * 後でSmart Scriptが取得する、必要なURLパラメータがすべて広告URLに追加されていることを確認します。
        * スクリプトが受信URLからTTCLIDを取得し、生成するリンクに追加することを確認します。つまり、送信URLのttclidパラメータに、受信URLのttclidパラメータをマッピングします。 **注意**！ AppsFlyerのローデータレポートに表示するには、受信URLのttclidパラメータを、送信URLの`af_sub[1-5]`のいずれかにもマッピングする必要があります。
        * 任意：値を手動で固定して設定する代わりに、TikTokの動的URLマクロを使用できます。 [詳細はこちら](https://ads.tiktok.com/help/article/track-offsite-web-events-with-utm-parameters)
      </td>
      <td>
        マーケター（開発者のサポートが必要な場合があります）
      </td>
    </tr>
    <tr>
      <td>
        直接アトリビューションリンク
      </td>
      <td>
        単一のプラットフォームで1つのアプリのみを提供しているため、クロスプラットフォーム向けランディングページを使用しない場合は、広告のリンク先として使用する直接アトリビューションリンクを作成できます。   
        <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">直接アトリビューションリンクの作成方法</Anchor>

        * 以下の必須パラメータがリンクに含まれていることを確認します。
          * `af_media_source`
          * `af_campaign_id`
          * `af_r`
        * `af_os_version`パラメータには、以下の推奨マクロを使用します。
          * クリック：`__OS_VERSION__`
          * インプレッション：`__TPL_OS_VERSION__`

        TikTok Web広告のリンク用テンプレート：

        ```http
        https://engagements.appsflyer.com/v1.0/c2s/click/app/{platform}/{app_id}?af_media_source=tiktokweb_int&af_campaign_id=__CAMPAIGN_ID__&af_campaign=__CAMPAIGN_NAME__&af_adset=__AID_NAME__&af_adset_id=__AID__&af_ad=__CID_NAME__&af_ad_id=__CID__&af_r={encoded landing page and URL params}&af_os_version=__TPL_OS_VERSION__
        ```

        Steamに誘導するTikTok Web広告のリンク例：

        ```http
        https://engagements.appsflyer.com/v1.0/c2s/click/app/steam/123456?af_media_source=tiktokweb_int&af_campaign_id=__CAMPAIGN_ID__&af_campaign=__CAMPAIGN_NAME__&af_adset=__AID_NAME__&af_adset_id=__AID__&af_ad=__CID_NAME__&af_ad_id=__CID__&af_r=https%3A%2F%2Fstore.steampowered.com%2Fapp%2F440%2FTest_app2%2F%3Futm_term%3Dhello&af_os_version=__OS_VERSION__
        ```

        **注意**：テンプレートには、TikTokが対応している動的URLパラメータがいくつか含まれています。必要に応じて、これらを実際の値に手動で置き換えることもできます。
      </td>
      <td>
        マーケター
      </td>
    </tr>
  </tbody>
</Table>

<div id="tip" />

> 👍 **ヒント**
>
> キャンペーンを分析しやすくするため、キャンペーン名の先頭または末尾に種類（Webまたはモバイル）を含めてください（例：campaign-name\_web）。

</Accordion>

<div id="cost-tab" />

<Accordion title="［コスト］タブ">

TikTok Webではコストデータを利用できません。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="［広告収益］タブ">

TikTok Webでは広告収益データを利用できません。

</Accordion>

<div id="permissions-tab" />

<Accordion title="［権限］タブ">

現在、TikTok Webには権限を付与できません。

</Accordion>

<div id="setting-up-campaigns-in-tiktok-web-for-pc-and-console-apps" />

## PC・コンソールアプリ向けTikTok Webキャンペーンの設定

新しいキャンペーンを設定する際は、以下のように指定します。

* コンバージョンの発生場所として<strong>［Webサイト］</strong>を選択します。
* TikTokのコンバージョンピクセルに名前を付ける際は、*AppsFlyerのPartner Marketplace*で`tiktokweb_int`に入力したものと同じピクセルIDを入力します。
* 広告のリンク先としてWebサイトのURLを入力する際は、以下のいずれかのURLを使用します。
  * Webランディングページ（複数のプラットフォームでアプリを提供している場合に推奨）
  * ストアのURL（単一のプラットフォームの1つのアプリストアでアプリを提供している場合に推奨）

<div id="view-web-to-app-attribution-data" />

## Web-to-Appアトリビューションデータの確認

Web経由のコンバージョンイベントは、元のPIDである`tiktokweb_int`としてTikTokに送信されますが、AppsFlyerのダッシュボードとローデータレポートでは`tiktokglobal_int`としてレポートされます。これは、主なコンバージョンイベントと、コンバージョンをアシストしたイベントの両方に適用されます。

このようにレポートが統合されるため、Webとモバイルのコストも含め、Webキャンペーンとアプリキャンペーンの成果を一か所で分析できます。

<div id="view-in-the-dashboard" />

### ダッシュボードでの確認

TikTokのWeb-to-Appアトリビューションはすべて、オーバービューダッシュボードとアクティビティダッシュボードで`tiktokglobal_int`として表示されます。これにより、プラットフォームをまたぐキャンペーンの成果をまとめて確認できます。通常のフィルターや内訳を使用して、TikTok Adsデータ内のアプリとWebのトラフィックを比較します。

<div id="view-in-raw-data-and-api-reports" />

### ローデータおよびAPIレポートでの確認

ローデータのエクスポートとAPIレスポンスでは、TikTokのWebでのアクティビティの`media_source`フィールドに、PIDとして`tiktokglobal_int`が含まれます。 Webキャンペーンの設定内容を確認するには、`original_url`フィールドを参照してください。このフィールドには、Webキャンペーンの作成時に使用したPIDである`tiktokweb_int`が表示されます。

<div id="traits-and-limitations" />

## 機能と制限

| 項目 | 説明 |
| --- | --- |
| クリックとインプレッション（一時的な制限） | PC・コンソールアプリを対象とするキャンペーンのクリックとインプレッションは、一時的にTikTok SRNから取得できません。 |

<div data-zendesk-anchors="h_01K8X90869H29Q9N873FAT8BM4=%E8%AD%A6%E5%91%8A overview=%E6%A6%82%E8%A6%81 h_01K8X90869QTX2RG0KHHM8EHAT=%E6%A6%82%E8%A6%81 prerequisite=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K8X9086AJ6B9BKNF0EZQASCJ=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 activating-partner-in-appsflyer=appsflyer%E3%81%A7%E3%81%AE%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01K8X9086ADTE56DR3MK8MXAFR=appsflyer%E3%81%A7%E3%81%AE%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 setting-up-tiktok-web-in-appsflyer=appsflyer%E3%81%A7%E3%81%AEtiktok-web%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X9086AMHZR7GADTH8N07DZ=appsflyer%E3%81%A7%E3%81%AEtiktok-web%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X9086AHN8761VPM4QA7E6S=integration-tab activate-partner=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 h_01K8XAAM5SH1XXNX0DNGGS5NHT=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 general-settings=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A h_01K8XAATC3M5NW722QD93DRN94=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A h_01K8X9086A2FFDCRE2JHXQHGET=%E6%B3%A8%E6%84%8F enable-viewthrough-attribution=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01K8XAB2SK68WTGYZY7EGHR4SZ=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 default-postbacks=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01K8XABK08NCFQSRN41ASKQ7SY=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01K8XAC3NAYY8S012K2W60TKBJ=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01K8X9086A001XKD94G50XY708=attribution-link-tab h_01K88N0TDSFDX5J22YWZPF2J1N=%E3%83%92%E3%83%B3%E3%83%88 h_01K8X9086AFH7J75J9K1QRV1DR=cost-tab h_01K8X9086ACM5WBH6GW243A0PZ=ad-revenue-tab h_01K8X9086AEHV42XZZKA0ATBH2=permissions-tab setting-up-campaigns-in-tiktok-web-for-pc-and-console-apps=pc%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91tiktok-web%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8X9086AARVTEDRMQW32BABF=pc%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91tiktok-web%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A TikTok-view=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D view-webtoapp-attribution-data-from-november-2-2025=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFNEYBZNR18133NMRP9=web-to-app%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D view-in-the-dashboard=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFNMHCVZ0C34E3D7AST=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D view-in-raw-data-and-api-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8A%E3%82%88%E3%81%B3api%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D h_01K88J8JFN8W2572N92466YFZQ=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8A%E3%82%88%E3%81%B3api%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AE%E7%A2%BA%E8%AA%8D traits-and-limitations=%E6%A9%9F%E8%83%BD%E3%81%A8%E5%88%B6%E9%99%90 h_01KB58BEK7MDZGT7G7RQ9VK9MZ=%E6%A9%9F%E8%83%BD%E3%81%A8%E5%88%B6%E9%99%90" />
