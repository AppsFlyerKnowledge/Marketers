---
title: SearchAds.com（MobileAction） ｜ 連携設定
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-06-20T13:34:38Z'
  edited_at: '2026-11-10T19:13:20Z'
  id: 4402846897041
  locale: ja
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ja/articles/4402846897041
---
> **概要：** MobileActionのSearchAds.comを利用して、Apple Adsキャンペーンを最適化します。設定すると、AppsFlyerからSearchAds.comにポストバックが送信されます。

<div id="enabling-apple-ads-attribution" />

## Apple Adsのアトリビューションの有効化

SearchAds.comにポストバックを送信するには、先にApple Adsのアトリビューションを有効にする必要があります。広告主と代理店のどちらでも設定できます。

<div id="note" />

> 📘 **注意**
>
> 広告主または代理店がApple Adsのアトリビューションを無効にすると、SearchAds.comおよび他のApple Adsマーケティングパートナーへのポストバック送信が停止します。

* **広告主**：以下の手順に従って、Apple Adsのアトリビューションを有効にしてください。
* **代理店**：<Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup#agency-setup">こちらの手順</Anchor>に従って、Apple Adsのアトリビューションを有効にしてください。

<div id="setting-up-searchadscom-in-appsflyer" />

## AppsFlyerでのSearchAds.comの設定

<div id="getting-required-information-from-searchadscom" />

### SearchAds.comからの必要情報の取得

AppsFlyerでSearchAds.comを設定する前に、**api\_key**と**Apple AdsのキャンペーングループID**を取得してください。

* api\_keyは、SearchAds.comの管理画面で**Integrations（連携）** > **AppsFlyer**をクリックして確認します。表示されたポップアップでIDをコピーします。 ![SearchAds.comのAPIキー](https://files.readme.io/1acc061c44fe616a4485b576251d1ad64cb05607f4727bbd21b0bf6871720b40-4402869972241.png)
* Apple AdsのキャンペーングループIDは、**Apple Adsの管理画面**で、対象のキャンペーングループのIDを取得します。

  <Image align="center" alt="apple-search-ads-campaign-group-id.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />

<div id="setting-up-campaigns-in-appsflyer" />

### AppsFlyerでのキャンペーン設定

**SearchAds.comを設定する手順：**

1. 必要に応じて、**Apple Adsとの連携を有効にします。**
   1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［Partner Marketplace］</strong>を選択します。
   2. 対象のパートナーを検索して選択します。パートナーの設定ページに移動します。
   3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。
   4. <strong>［連携を保存］</strong>をクリックします。
2. **AppsFlyerでSearchAds.comを設定します。**
   1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
   2. SearchAds.com（by MobileAction）を検索します。  
      マーケティングパートナーの一覧が表示されます。
   3. SearchAds.com（by MobileAction）を選択します。
   4. <strong>［パートナーを有効化］</strong>をオンにします。
   5. **api\_key**欄にAPIキーを入力します。
   6. SearchAds.comの<strong>［Apple Ads Campaign ID］</strong>欄に、取得したキャンペーングループIDを入力します。数字のみを入力してください。
   7. <strong>［保存］</strong>をクリックします。

<div id="configuring-in-app-event-postbacks" />

#### アプリ内イベントのポストバックの設定

**アプリ内イベントの発生時にSearchAds.comへ送信するポストバックを設定する手順：**

1. **api\_key**を入力します。
2. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
3. <strong>［すべてのイベントを送信］</strong>を選択します。
4. <strong>［収益の送信］</strong>で、<strong>［イベント値と収益］</strong>を選択します。
5. <strong>［連携を保存］</strong>をクリックします。

<div data-zendesk-anchors="enabling-apple-search-ads-attribution=apple-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0B2AZ40F0N9A7YYGTHCE0=apple-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0B2AZ411647BAS75M5BG6=%E6%B3%A8%E6%84%8F setting-up-searchadscom-in-appsflyer=appsflyer%E3%81%A7%E3%81%AEsearchadscom%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0B2AZWC9AQBAYDWFPAKQN=appsflyer%E3%81%A7%E3%81%AEsearchadscom%E3%81%AE%E8%A8%AD%E5%AE%9A getting-required-information-from-searchadscom=searchadscom%E3%81%8B%E3%82%89%E3%81%AE%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1%E3%81%AE%E5%8F%96%E5%BE%97 h_01HKW0B2AZ49R66CMJ747M485M=searchadscom%E3%81%8B%E3%82%89%E3%81%AE%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1%E3%81%AE%E5%8F%96%E5%BE%97 setting-up-campaigns-in-appsflyer=appsflyer%E3%81%A7%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HKW0B2AZ419YS071HNXHPZXY=appsflyer%E3%81%A7%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%AD%E5%AE%9A configuring-inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0B2AZ4GHJE5SQHB3ZSZ8D=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A" />
