---
title: VizioとAppsFlyerの連携
metadata:
  keywords:
    - Developers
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
  created_at: '2022-03-27T15:48:04Z'
  edited_at: '2026-11-18T18:24:53Z'
  id: 5045234293777
  locale: ja
  section: Promoting CTV apps
  section_id: 15328952633489
  url: https://support.appsflyer.com/hc/ja/articles/5045234293777
---
> **概要：** VizioのコネクテッドTV（CTV）アプリ（チャネル）をAppsFlyerと連携し、Vizioのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-vizio-ctv-attribution" />

## VizioのCTVアトリビューションについて

ストリーミング向けのVizio SmartCast OSは、すべてのVizio製テレビで動作します。

Vizioでストリーミングを行うCTVアプリは、APIを使用してAppsFlyerと連携できます。これにより、アトリビューションデータとパフォーマンスの計測結果を取得し、アプリの起動やアプリ内イベントにつながった流入元（非オーガニックまたはオーガニック）と有料キャンペーンを把握できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

Vizio APIによる連携は、次に対応しています。

* VizioのスマートTV。
* CTVからCTVへのアトリビューションとイベントの記録。ユーザーのVizioデバイスで発生したアプリの初回起動（インストールに相当）とイベントについて、アトリビューションと記録を行います。

<div id="vizio-attribution-flow" />

### Vizioのアトリビューションの流れ

<Image align="center" alt="CTV_attribution_flow_-_Vizio__1_.png" src="https://files.readme.io/f4ab4b6c9e045fe00b537814fa9f10746b525a5512e5805e62eb0c2e4c9a8615-6318406872337.png" />

<div id="integration-procedures" />

## 連携手順

VizioのCTVアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのVizioのCTVアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのAPI実装（S2S） | <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer CTV APIをCTVアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、インストールを送信する必要があります。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li></ul>オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。 | アプリ開発者 |
| パートナー連携 | AppsFlyerで、Vizioをアドネットワーク（連携済みパートナー）として追加します。<ol><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#a-activate-partner">パートナーを有効にする</Anchor></li><li>［任意］［**<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#e-install-attribution">ビュースルーアトリビューション</Anchor>］をオンにします。**</li></ol> | マーケター |
| リンクの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| ビュースルーアトリビューション | デフォルトは24時間です。 |
| コストデータ | コストデータは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式で送信する必要があります。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <span id="overview"></span><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-vizio-ctv-attribution=vizio%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z16QWWCPR309JDKV7H0469=vizio%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 vizio-attribution-flow=vizio%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C 01H7Z16QWW3GJEAGV0F3JHTKE1=vizio%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z16QWW1WX5F947WPH9HBQX=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z16QWX24K8QCEJVBX1SQEA=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
