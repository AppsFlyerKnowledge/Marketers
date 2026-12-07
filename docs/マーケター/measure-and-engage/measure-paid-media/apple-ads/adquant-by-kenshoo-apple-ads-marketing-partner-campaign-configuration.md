---
title: Adquant by Kenshoo（Apple Adsマーケティングパートナー） ｜ キャンペーンの設定
metadata:
  keywords:
    - kenshoo
    - Advertisers
    - apple search ads
    - Agencies
    - adquant
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2018-09-20T07:53:06Z'
  edited_at: '2026-11-10T19:12:18Z'
  id: 360001491269
  locale: ja
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ja/articles/360001491269
---
> **概要：** Adquant by Kenshooを利用して、Apple Adsキャンペーンを最適化します。設定すると、AppsFlyerからAdquantにポストバックが送信されます。

<div id="enabling-sending-postbacks-to-adquant-apple-ads-marketing-partner" />

## Adquant（Apple Adsマーケティングパートナー）へのポストバック送信の有効化

広告主と代理店のどちらも、Apple Adsのアトリビューションを有効にできます。

<div id="note" />

> 📘 **注意**
>
> 広告主または代理店がApple Adsのアトリビューションを無効にすると、そのアプリのアトリビューションと、Apple Adsマーケティングパートナーへのポストバック送信が停止します。

* **広告主：** 以下の手順に従って、Apple Adsのアトリビューションを有効にしてください。
* **代理店：** <Anchor target="_blank" href="/marketers/ja/docs/apple-ads-integration-setup#agency-setup">こちらの手順</Anchor>に従って、Apple Adsのアトリビューションを有効にしてください。

<div id="configuring-adquant-by-kenshoo" />

### Adquant by Kenshooの設定

**Adquantを設定する手順：**

1. 必要に応じて、**Apple Adsとの連携を有効にします。**
   1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［Partner Marketplace］</strong>を選択します。
   2. 対象のパートナーを検索して選択します。パートナーの設定ページに移動します。
   3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。
   4. <strong>［連携を保存］</strong>をクリックします。
2. **Apple Adsの管理画面**で、Adquantに対応するApple AdsのキャンペーングループIDを取得します。 IDの確認場所は、以下のスクリーンショットを参考にしてください。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **AppsFlyerでAdquantを設定します。**
   1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［パートナー連携］</strong>を選択します。
   2. Adquant by Kenshoo Apple Ads marketing partnerを検索します。  
      マーケティングパートナーの一覧が表示されます。
   3. Adquant by Kenshoo Apple Ads marketing partnerを選択します。
   4. <strong>［パートナーを有効化］</strong>をオンにします。
   5. Adquantの<strong>［Apple Ads Campaign ID］</strong>欄に、先ほど取得したキャンペーングループIDを入力します。数字のみを入力してください。
   6. **action\_identifier**に、ポストバック送信先のドメインを入力します。
   7. ［任意］**ユーザーの位置情報の共有を停止する場合：Disable\_Country\_Sending**に`1`を入力します。
   8. <strong>［保存］</strong>をクリックします。

<div id="default-postbacks" />

### デフォルトのポストバック

パートナーを有効にすると、表示されているポストバックが自動的に送信されます。

<div id="configuring-in-app-events-postback" />

### アプリ内イベントのポストバックの設定

**アプリ内イベントのポストバックを設定する手順：**

1. action\_identifierを入力します。
2. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
3. <strong>［イベントを追加］</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントを一覧に追加します。
4. 以下の項目を設定します。

   

| パラメータ名 | 説明 |
| --- | --- |
| <span id="appsflyer-event"></span>**AppsFlyerイベント** | アプリに実装されたSDKまたはサーバー間（S2S）イベントから、AppsFlyerが受信したイベント名です。<br />**ヒント**：目的のイベントが表示されない場合は、以下を確認してください。<ul><li>非オーガニックインストールのデバイスでそのイベントを発生させ、再度確認してください。</li><li><strong>［AppsFlyerイベント］</strong>にイベント名を入力し、<strong>［カスタムイベントを作成］</strong>をクリックします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>をご覧ください。</li></ul> |
| <span id="mapped-to-partner-event"></span>**パートナー側のイベント名／ID** | パートナー側で定義されている、各イベント固有の名前またはIDです。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#マッピング方法">マッピング方法</Anchor>は次のとおりです。<ul><li>**テキストフィールド：** 対応するイベントIDをパートナーから取得します。</li><li>**ドロップダウン：** あらかじめ定義されたパートナーイベントから、最も適切なものを選択します。</li><li>**イベント名をそのまま送信**：イベント名のマッピングを行わず、そのまま送信します。</li></ul> |
| <span id="for-users-from"></span>**対象ユーザーの流入元** | イベントの送信対象を選択します。<ul><li>**このパートナーのみ**：このパートナーにアトリビューションされたイベント、つまり、このパートナー経由で流入したユーザーのイベントのみポストバックを送信します。</li><li>**オーガニックを含むすべての媒体**：すべてのパートナーにアトリビューションされたイベントとオーガニックイベント、つまり、流入元にかかわらずすべてのユーザーのイベントについてポストバックを送信します。</li></ul> |
| <span id="including"></span>**送信するデータ** | ポストバックでパートナーに共有する<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックに含めるデータ">イベントデータ</Anchor>を選択します。<ul><li>**イベント値・収益なし**：パラメータ（イベント値や収益）を含めず、イベント自体のみを送信します。</li><li>**イベント値のみ（収益なし）**：収益値を**除く**すべてのパラメータを送信します。</li><li>**イベント値と収益**：収益値がイベントに含まれている場合は、それを**含めた**すべてのイベントパラメータを送信します。</li></ul> |

5. <strong>［連携を保存］</strong>をクリックします。

<div data-zendesk-anchors="enabling-sending-postbacks-to-adquant-apple-search-ads-marketing-partner=adquantapple-ads%E3%83%9E%E3%83%BC%E3%82%B1%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E9%80%81%E4%BF%A1%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0AW61TW7TGPB4KX4XYVCB=adquantapple-ads%E3%83%9E%E3%83%BC%E3%82%B1%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E9%80%81%E4%BF%A1%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HKW0AW61RDVXCB37PAFKAXW3=%E6%B3%A8%E6%84%8F configuring-adquant-by-kenshoo=adquant-by-kenshoo%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0AW61QT8823TXVYB7JWTC=adquant-by-kenshoo%E3%81%AE%E8%A8%AD%E5%AE%9A default-postbacks=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HKW0AW61EKKGK1NSKBDXSDJC=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF configuring-inapp-events-postback=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0AW6184ZH4H6JEJPBNXSH=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A" />
