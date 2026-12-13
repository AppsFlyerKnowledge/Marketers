---
title: SplitMetrics Acquire（旧SearchAdsHQ） ｜ 連携設定
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2019-08-15T08:21:04Z'
  edited_at: '2026-11-10T19:13:41Z'
  id: 360002249257
  locale: ja
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ja/articles/360002249257
---
> **概要：** SplitMetrics Acquireを利用して、Apple Adsキャンペーンを最適化します。設定すると、AppsFlyerからSplitMetrics Acquireにポストバックが送信されます。

<div id="enabling-apple-ads-attribution" />

## Apple Adsのアトリビューションの有効化

広告主と代理店のどちらも、Apple Adsのアトリビューションを有効にできます。

<div id="note" />

> 📘 **注意**
>
> 広告主または代理店がApple Adsのアトリビューションを無効にすると、そのアプリのアトリビューションと、Apple Adsマーケティングパートナーへのポストバック送信が停止します。

* **広告主**：以下の手順に従って、Apple Adsのアトリビューションを有効にしてください。
* **代理店**：<Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup#agency-setup">こちらの手順</Anchor>に従って、Apple Adsのアトリビューションを有効にしてください。

<div id="setting-up-splitmetrics-acquire-on-appsflyer" />

## AppsFlyerでのSplitMetrics Acquireの設定

<div id="getting-required-information-from-splitmetrics-acquire" />

### SplitMetrics Acquireからの必要情報の取得

AppsFlyerでSplitMetrics Acquireを設定する前に、**client\_id**と**Apple AdsのキャンペーングループID**を取得してください。

* client\_idは、SplitMetrics Acquireの管理画面で**Integrations（連携）** > **AppsFlyer**をクリックして確認します。表示されたポップアップでIDをコピーします。
* Apple AdsのキャンペーングループIDは、**Apple Adsの管理画面**で、SplitMetrics Acquireに対応するIDを取得します。 IDの確認場所は、以下のスクリーンショットを参考にしてください。  ![ASACGroupID.png](https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png)

<div id="setting-up-campaigns-on-appsflyer" />

### AppsFlyerでのキャンペーン設定

**SplitMetrics Acquireを設定する手順：**

1. **AppsFlyerでSplitMetrics Acquireを設定します。**
   1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
   2. SplitMetrics Acquireを検索します。  
      マーケティングパートナーの一覧が表示されます。
   3. SplitMetrics Acquireを選択します。
   4. <strong>［パートナーを有効化］</strong>をオンにします。
   5. **client\_id**欄にクライアントIDを入力します。
   6. SplitMetrics Acquireの<strong>［Apple Ads Campaign ID］</strong>欄に、先ほど取得したキャンペーングループIDを入力します。数字のみを入力してください。
   7. <strong>［保存］</strong>をクリックします。
2. Apple Adsのアトリビューションを記録する場合は、**Apple Adsとの連携も有効にします。**
   1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［Partner Marketplace］</strong>を選択します。
   2. 対象のパートナーを検索して選択します。パートナーの設定ページに移動します。
   3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。
   4. <strong>［連携を保存］</strong>をクリックします。

<div id="configuring-in-app-event-postbacks" />

#### アプリ内イベントのポストバックの設定

**アプリ内イベントの発生時にSplitMetrics Acquireへ送信するポストバックを設定する手順：**

1. client\_idを入力します。
2. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
3. <strong>［イベントを追加］</strong>をクリックし、SDKイベントを一覧に追加します。
4. 以下の項目を設定します。

   

| パラメータ名 | 説明 |
| --- | --- |
| SDKイベント名 | アプリに実装されたSDKまたはサーバー間（S2S）イベントから、AppsFlyerが受信したイベント名です。**ヒント：** 目的のイベントが一覧に表示されない場合は、非オーガニックインストールのデバイスでそのイベントを発生させ、再度確認してください。 |
| 収益の送信 | 「イベント値・収益なし」「イベント値のみ（収益なし）」「イベント値と収益」のいずれかを選択します。 |

5. <strong>［連携を保存］</strong>をクリックします。

<div data-zendesk-anchors="enabling-apple-search-ads-attribution=apple-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HBB5JWBAZMD5BHPGQYHYQY0Q=apple-ads%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HBB5JWBA612TQV90K56H319J=%E6%B3%A8%E6%84%8F setting-up-searchadshq-on-appsflyer=appsflyer%E3%81%A7%E3%81%AEsplitmetrics-acquire%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HBB5JWBA6QPV3ZN0FCBK0BHR=appsflyer%E3%81%A7%E3%81%AEsplitmetrics-acquire%E3%81%AE%E8%A8%AD%E5%AE%9A getting-required-information-from-searchadshq=splitmetrics-acquire%E3%81%8B%E3%82%89%E3%81%AE%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1%E3%81%AE%E5%8F%96%E5%BE%97 h_01HBB5JWBA6CGAAQAA9DZ4XMNS=splitmetrics-acquire%E3%81%8B%E3%82%89%E3%81%AE%E5%BF%85%E8%A6%81%E6%83%85%E5%A0%B1%E3%81%AE%E5%8F%96%E5%BE%97 setting-up-campaigns-on-appsflyer=appsflyer%E3%81%A7%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%AD%E5%AE%9A h_01HBB5JWBAMHKBAMQD4TTQSZ0H=appsflyer%E3%81%A7%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%AD%E5%AE%9A configuring-inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HBB5JWBBHMKT3Z9JKEQJAZZ7=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A" />
