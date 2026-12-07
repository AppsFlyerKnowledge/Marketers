---
title: Bidalgo（Apple Adsマーケティングパートナー） ｜ キャンペーンの設定
metadata:
  keywords:
    - Apple Search Ads
    - Advertisers
    - Bidalgo
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2018-07-26T10:33:54Z'
  edited_at: '2026-11-10T19:13:00Z'
  id: 360001340429
  locale: ja
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ja/articles/360001340429
---
> **概要：** Bidalgoを利用して、Apple Adsキャンペーンを最適化します。設定すると、AppsFlyerからBidalgoにポストバックが送信されます。

<div id="enabling-sending-postbacks-to-bidalgo-apple-ads-marketing-partner" />

## Bidalgo（Apple Adsマーケティングパートナー）へのポストバック送信の有効化

<div id="note" />

> 📘 **注意**
>
> 広告主または代理店がApple Adsのアトリビューションを無効にすると、そのアプリのアトリビューションと、Apple Adsマーケティングパートナーへのポストバック送信が停止します。

広告主と代理店のどちらも、Apple Adsのアトリビューションを有効にできます。

* **広告主：** 以下の手順に従って、Apple Adsのアトリビューションを有効にしてください。
* **代理店：** <Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup#agency-setup">こちらの手順</Anchor>に従って、Apple Adsのアトリビューションを有効にしてください。

<div id="configuring-bidalgo" />

### Bidalgoの設定

**Bidalgoを設定する手順：**

1. 必要に応じて、**Apple Adsとの連携を有効にします。**
   1. AppsFlyerのサイドメニューから、<strong>［連携］</strong> > <strong>［パートナー連携］ > ［Partner Marketplace］</strong>タブを選択します。
   2. 対象のパートナーを検索して選択します。パートナーの設定ページに移動します。
   3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。
   4. <strong>［連携を保存］</strong>をクリックします。
2. **Apple Adsの管理画面**で、Bidalgoに対応するApple AdsのキャンペーングループIDを取得します。 IDの確認場所は、以下のスクリーンショットを参考にしてください。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **AppsFlyerでBidalgoを設定します。**
   1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
   2. Bidalgo - Apple Ads Marketing Partnerを検索します。  
      マーケティングパートナーの一覧が表示されます。
   3. Bidalgo - Apple Ads Marketing Partnerを選択します。
   4. <strong>［パートナーを有効化］</strong>をオンにします。
   5. Bidalgoの<strong>［Apple Ads Campaign ID］</strong>欄に、先ほど取得したキャンペーングループIDを入力します。数字のみを入力してください。
   6. <strong>［保存］</strong>をクリックします。

<div id="default-postbacks" />

### デフォルトのポストバック

パートナーを有効にすると、インストールとリエンゲージメントが自動的に送信されます。

<div id="configuring-in-app-events-postbacks" />

### アプリ内イベントのポストバックの設定

**アプリ内イベントのポストバックを設定する手順：**

1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
2. <strong>［イベントを追加］</strong>をクリックし、SDKイベントを一覧に追加します。
3. 以下の項目を設定します。

   

| パラメータ名 | 説明 |
| --- | --- |
| SDKイベント名 | アプリに実装されたSDKまたはサーバー間（S2S）イベントから、AppsFlyerが受信したイベント名です。**ヒント：** 目的のイベントが一覧に表示されない場合は、非オーガニックインストールのデバイスでそのイベントを発生させ、再度確認してください。 |
| 収益の送信 | 「イベント値・収益なし」「イベント値のみ（収益なし）」「イベント値と収益」のいずれかを選択します。 |

4. <strong>［連携を保存］</strong>をクリックします。

<div data-zendesk-anchors="enabling-sending-postbacks-to-bidalgo-apple-search-ads-marketing-partner=bidalgoapple-ads%E3%83%9E%E3%83%BC%E3%82%B1%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E9%80%81%E4%BF%A1%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0AZ05126SWNF374821AAH=bidalgoapple-ads%E3%83%9E%E3%83%BC%E3%82%B1%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E9%80%81%E4%BF%A1%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0AZ05SXCVY0M3M7R07KG6=%E6%B3%A8%E6%84%8F configuring-bidalgo=bidalgo%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0AZ06QFMYPJF95XQRAK99=bidalgo%E3%81%AE%E8%A8%AD%E5%AE%9A default-postbacks=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HKW0AZ06SPXE8K9JQN60B8T2=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF configuring-inapp-events-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0AZ06F0169D59AWKQJN87=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A" />
