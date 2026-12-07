---
title: XboxとAppsFlyerの連携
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
  created_at: '2023-04-13T08:28:00Z'
  edited_at: '2026-11-18T18:24:35Z'
  id: 14504812967057
  locale: ja
  section: Promoting Console apps
  section_id: 15329052471057
  url: https://support.appsflyer.com/hc/ja/articles/14504812967057
---
> **概要：** XboxアプリをAppsFlyerと連携し、Xboxのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-xbox-attribution" />

## Xboxのアトリビューションについて

コンソールアプリとCTVアプリ向けのXbox OSは、すべてのXboxで動作します。

Xboxで動作するアプリは、S2S APIを使用してAppsFlyerと連携できます。これにより、アトリビューションデータとパフォーマンスの計測結果を取得し、アプリの起動やアプリ内イベントにつながった流入元（オーガニック）とキャンペーンを把握できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

Xbox APIによる連携は、次に対応しています。

* Xbox。
* Xboxアプリのアトリビューションとイベントの記録。ユーザーのXboxデバイス上でアトリビューションと記録を行います。

<div id="integration-procedures" />

## 連携手順

XboxアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのXboxアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのAPI実装（S2S） | <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、アプリの初回起動を送信する必要があります。</li><li>`device_ids`パラメータの種類には、`custom`を選択してください。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li></ul>オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。 | アプリ開発者 |
| レポートの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| コストデータ | コストデータは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式で送信する必要があります。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-playstation-attribution=xbox%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z1NEAJMRWKHS4K168V0753=xbox%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1NEAJJY4ZRVKY74ACXAAR=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1NEAJRA11P7NG05KRKR8Q=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
