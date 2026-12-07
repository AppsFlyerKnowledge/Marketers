---
title: Google Adsの自動タグ設定（gclid）によるキャンペーンデータのPBAへの連携
metadata:
  keywords:
    - PBA
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2020-08-02T05:47:05Z'
  edited_at: '2026-11-18T18:25:34Z'
  id: 360011487937
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360011487937
---
> **概要：** Google Adsと連携し、自動タグ設定のgclidから取得したキャンペーン情報をPBAデータに追加します。

<Image align="center" alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/googleadwords.png" />

<div id="integrating-google-ads-campaign-data-in-pba" />

## Google AdsキャンペーンデータのPBAへの連携

Google Adsアカウントを1つ以上、ブランドバンドルに接続します。 Google Adsのキャンペーンデータを追加することで、ダッシュボードでより詳しく分析でき、ローデータレポートの情報も充実します。

* Webサイトへの訪問時のURLに**gclid**が含まれている場合、PBAはGCLIDを使用してGoogleから以下のデータを取得します。注意： GCLIDを使用するこの仕組みはGoogle Adsの公式サポート対象ではなく、このパラメータは将来廃止される可能性があります。
* この連携により、以下の項目に情報が追加されます。利用できる項目は、PBAダッシュボードやローデータレポートによって異なります。
  * キャンペーン名とキャンペーンID
  * 広告セット名と広告セットID
  * 広告グループ名と広告グループID
* 連携で取得したデータが優先され、UTMフィールドから抽出されたキャンペーン名は上書きされます。キャンペーンとキャンペーンIDは、ローデータレポートで確認できます。
* Google Adsアカウントが複数ある場合は、Webサイトへの流入につながるキャンペーンを配信しているアカウントを接続してください。

**キャンペーン階層が表示されたWebサイトアトリビューションダッシュボード**

<Image align="center" alt="PBAWebSite.png" src="https://files.readme.io/46004298b827d3f4eaa4adae9fb2a8676867e6b5dde44a7ff087fe1bda07f054-4403138621713.png" />

キャンペーンと広告の階層データは、ダッシュボードとローデータで以下のように利用できます。

* **ダッシュボード**
  * **Webサイトアトリビューション：** キャンペーン > 広告セット > 広告の各階層に対応しています。
  * **Web経由のインストール：** キャンペーン単位
* **ローデータ：**
  * **Web-to-App：** web\_googleads\_campaign\_id、web\_googleads\_campaign\_name

**Google Adsに接続するには：**

1. AppsFlyerのサイドメニューで、**設定**> **ブランドバンドル**を選択します。
2. **Google Ads連携**タブを開きます。
3. ［アカウントを接続］  
   をクリックします。Google Adsのログインページが開きます。
4. Google Adsアカウントにログインします。手順に沿って、AppsFlyerにアクセス権を付与します。

**Google Ads接続の管理**

Google Ads連携ページでは、以下の操作が可能です。

* 接続の削除
* 接続の有効化 / 無効化

<div id="pbagoogle-ads-status-messages" />

### PBAとGoogle Adsの連携ステータスメッセージ

| ステータス | 意味 | 補足 / 必要な対応 |
| --- | --- | --- |
| 有効 | 接続が有効で、データを取得しています。 | 該当なし |
| 無効 | 接続が手動で無効にされています。 | 接続を有効にすると、データの取得が再開されます。 |
| 未同期 | 設定が完了しています。 | 設定が完了しています。 AppsFlyerがGoogle Adsから初めてデータを取得するまで、最大24時間かかる場合があります。 24時間以上このメッセージが表示される場合は、AppsFlyerサポートにお問い合わせください。 |
| データなし | 接続に成功しています。 | Google Adsへのクエリに対して、データが返されませんでした。関連するすべてのGoogle AdsアカウントがPBAに接続されていることを確認してください。 |
| 応答なし | Google Adsサーバーに接続できません。 | 現在、Google Adsサーバーに接続できません。 24時間以上この状態が続く場合は、AppsFlyerサポートにお問い合わせください。 |
| 認証情報が無効 | 認証情報が無効なため、AppsFlyerがデータを取得できません。 | Google Ads連携ページに正しい認証情報が設定されていることを確認してください。最新の認証情報を使用して、再接続をお試しください。問題が解消しない場合は、AppsFlyerサポートにお問い合わせください。 |
| 一般エラー |  | 24時間以上この状態が続く場合は、AppsFlyerサポートにお問い合わせください。 |

<div data-zendesk-anchors="integrating-google-ads-campaign-data-in-pba=google-ads%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AEpba%E3%81%B8%E3%81%AE%E9%80%A3%E6%90%BA h_01HKW2V24JE5V959999TJDR2RX=google-ads%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AEpba%E3%81%B8%E3%81%AE%E9%80%A3%E6%90%BA pba%E2%80%94google-ads-status-messages=pba%E3%81%A8google-ads%E3%81%AE%E9%80%A3%E6%90%BA%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 h_01HKW2V24KM85CCC2F0CZHY359=pba%E3%81%A8google-ads%E3%81%AE%E9%80%A3%E6%90%BA%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8" />
