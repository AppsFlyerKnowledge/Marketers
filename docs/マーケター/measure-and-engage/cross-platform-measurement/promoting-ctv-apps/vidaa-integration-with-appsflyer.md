---
title: VidaaとAppsFlyerの連携
metadata:
  keywords:
    - CTV
    - Marketers
    - CTV Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - CTV Attribution
  created_at: '2022-11-06T08:13:09Z'
  edited_at: '2026-11-18T18:24:51Z'
  id: 10400222972433
  locale: ja
  section: Promoting CTV apps
  section_id: 15328952633489
  url: https://support.appsflyer.com/hc/ja/articles/10400222972433
---
> **概要：** VidaaのコネクテッドTV（CTV）アプリをAppsFlyerと連携し、Vidaaのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-vidaa-ctv-attribution" />

## VidaaのCTVアトリビューションについて

ストリーミング向けのVidaa OSは、すべてのVidaa製テレビで動作します。

Vidaaでストリーミングを行うCTVアプリは、APIを使用してAppsFlyerと連携できます。これにより、アトリビューションデータとパフォーマンスの計測結果を取得し、アプリの起動やアプリ内イベントにつながった流入元（オーガニック）とキャンペーンを把握できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

Vidaa APIによる連携は、次に対応しています。

* VidaaのスマートTV。
* CTVからCTVへのアトリビューションとイベントの記録。ユーザーのVidaaデバイス上でアトリビューションと記録を行います。

<div id="integration-procedures" />

## 連携手順

VidaaのCTVアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。進捗の記録には、こちらの<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vSFsuk9liZ_z34w3kHMyOFzASh5PBDtdn_HxgMqxAYY0wEt5RxCdrXeyLvteC5Cp-x-6ESwO5YbJ0n-/pub?output=xlsx">スプレッドシート</Anchor>をダウンロードしてご利用ください。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのVidaaのCTVアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのAPI実装（S2S） | <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer CTV APIをCTVアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、インストールを送信する必要があります。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li><li>`device_ids`パラメータの種類には、`vidaaid`を選択してください。</li></ul>オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。 | アプリ開発者 |
| リンクの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| 非オーガニックの流入元 | 近日対応予定 |
| リターゲティング | 現在、対応していません。 |
| コストデータ | コストデータは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式で送信する必要があります。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <span id="overview"></span><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-vidaa-ctv-attribution=vidaa%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z180QRR77E1GBQ0P0RHVN5=vidaa%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z180QR6HT4R3N9DYSM8WB9=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z180QR0QQ0HK3N5N1G4ENZ=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
