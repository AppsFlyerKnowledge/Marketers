---
title: Amazon Vega OSとAppsFlyerの連携
metadata:
  keywords:
    - Marketers
    - CTV Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - CTV Attribution
  created_at: '2026-01-19T07:36:38Z'
  edited_at: '2026-11-18T18:24:38Z'
  id: 42971481283601
  locale: ja
  section: Promoting CTV apps
  section_id: 15328952633489
  url: https://support.appsflyer.com/hc/ja/articles/42971481283601
---
> **概要：** Amazon Vega OSのコネクテッドTV（CTV）アプリをAppsFlyerと連携し、Amazon Vega OSのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-amazon-vega-os-ctv-attribution" />

## **Amazon Vega OSのCTVアトリビューションについて**

ストリーミング向けのAmazon Vega OSは、すべてのAmazon Vega OSデバイスで動作します。

Amazon Vega OSでストリーミングを行うCTVアプリは、APIを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元（オーガニック）とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

Amazon Vega OS APIによる連携は、次に対応しています。

* Amazon Vega OS搭載のスマートTV。
* CTVからCTVへのアトリビューションとイベントの記録。ユーザーのAmazon Vega OSデバイス上でアトリビューションと記録を行います。

<div id="integration-procedures" />

## **連携手順**

Amazon Vega OSのCTVアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。進捗の記録には、こちらの[スプレッドシート](https://docs.google.com/spreadsheets/d/e/2PACX-1vSFsuk9liZ_z34w3kHMyOFzASh5PBDtdn_HxgMqxAYY0wEt5RxCdrXeyLvteC5Cp-x-6ESwO5YbJ0n-/pub?output=xlsx)をダウンロードしてご利用ください。

| **作業** | **対応内容** | **担当者** |
| --- | --- | --- |
| アプリの設定 | <ul><li>[AppsFlyerアカウントの作成](https://www.appsflyer.com/get-started/)</li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer#amazon-vega-os">Amazon VegaのアプリIDの形式</Anchor>に従って、<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerにAmazon Vega OSのCTVアプリを追加</Anchor>します。</li></ul> | マーケター |
| アプリへのAPI実装（S2S） | [AppsFlyer CTV APIをCTVアプリに実装](https://dev.appsflyer.com/hc/reference/overview-4)し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、インストールを送信する必要があります。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li><li>`device_ids`パラメータの種類には、`vegaid`を選択してください。</li><li>オウンドメディアのエンゲージメントを送信するには、[インプレッションエンゲージメントAPIを実装](https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id)してください。</li></ul> | アプリ開発者 |
| リンクの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| 非オーガニックの流入元 | 近日対応予定 |
| リターゲティング | 現在、対応していません。 |
| コストデータ | コストデータは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式で送信する必要があります。 |

<div id="see-also" />

### **関連情報**

* <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-amazon-vega-os-ctv-attribution=amazon-vega-os%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KFAJYYX01B4E6CDMCH6REGY9=amazon-vega-os%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 h_01KFAJYYX0WZY682B0SSWJM40V=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KFAJYYX0E95XEYQCQPCTN700=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 see-also=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1 h_01KFAJYYX00K3RKMYB9QX6KXKN=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
