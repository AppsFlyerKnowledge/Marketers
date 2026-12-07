---
title: SamsungとAppsFlyerの連携
metadata:
  keywords:
    - Advertisers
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
  created_at: '2022-05-03T09:19:48Z'
  edited_at: '2026-11-18T18:24:46Z'
  id: 5860544738065
  locale: ja
  section: Promoting CTV apps
  section_id: 15328952633489
  url: https://support.appsflyer.com/hc/ja/articles/5860544738065
---
> **At a glance:** SamsungのコネクテッドTV（CTV）アプリをAppsFlyerと連携し、Samsungのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-samsung-ctv-attribution" />

## SamsungのCTVアトリビューションについて

ストリーミング向けのSamsung Tizen OSは、すべてのSamsung製テレビで動作します。

Samsungでストリーミングを行うCTVアプリは、APIを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元（オーガニックおよび非オーガニック）とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

Samsung APIによる連携は、次に対応しています。

* SamsungのスマートTV。
* CTVからCTVへのアトリビューションとイベントの記録。ユーザーのSamsungデバイス上でアトリビューションと記録を行います。

<div id="samsung-attribution-flow" />

### Samsungのアトリビューションの流れ

<Image align="center" alt="［要確認：SamsungのCTVアトリビューションの流れ。インストール、セッション、アプリ内イベントのデータが、S2S APIまたはSDK経由でSamsungアプリからAppsFlyerに送信される様子を示す図］" src="https://files.readme.io/a1031878e8aced81da5762d06ae0163770cd73b9a7c91224ea7665aa142d2ce8-7215151128209.png" />

<div id="integration-procedures" />

## 連携手順

SamsungのCTVアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | SamsungのCTVアプリをAppsFlyerと連携するには：<ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのSamsungのCTVアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのAPI実装（S2SまたはSDK） | 連携方法には、S2S（サーバー間）とSDKの2種類があります。<br /><br />S2S方式では、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/pc-console-ctv-api-overview">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**<span id="h_01M349521V96NRS5CJKXZKMA6P"></span>注意**<ul><li>アプリ内イベントやセッションより先に、インストールを送信してください。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝え、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li></ul><br /><br />オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPI</Anchor>を実装してください。<br /><br />SDK方式については、開発者向けの<Anchor target="_blank" href="https://github.com/AppsFlyerSDK/appsflyer-html5-ctv-sdk">Samsungドキュメント</Anchor>をご覧ください。 | アプリ開発者 |
| パートナー連携 | AppsFlyerで、Samsungをアドネットワーク（連携済みパートナー）として追加します。<ol><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#a-activate-partner">パートナーを有効にする</Anchor></li><li>［任意］［<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#e-install-attribution">**ビュースルーアトリビューション**</Anchor>］をオンにします。</li></ol> | マーケター |
| リンクの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| コストデータ | <Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>の**メール**アップロード方式で、コストデータをインポートします。 Google、Meta、TikTokのデータは、**API経由**で取得することも可能です。 |
| 対応地域 | CTVキャンペーンとプリロードキャンペーンの対応範囲は、地域によって次のように異なります。<ul><li>AppsFlyerは、Samsungのデマンドサイドプラットフォーム（DSP）との連携（`samsungdsp_int`）を通じたSamsungへのポストバック共有を含むコネクテッドTV（CTV）キャンペーンに、米国でのみ対応しています。</li><li>EMEA（欧州・中東・アフリカ）地域では、Samsung EMEA DSPとの連携（`samsungemea_int`）を通じ、Samsungへのポストバック共有を伴わないCTVキャンペーンに対応しています。</li><li>その他の地域では、CTVキャンペーンに対応していません。</li><li>プリロードキャンペーンには、全世界で対応しています。</li></ul> |

<div data-zendesk-anchors="about-samsung-ctv-attribution=samsung%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z17A1QPJQH9R5MRBVTMG37=samsung%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 samsung-attribution-flow=samsung%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C 01H7Z17A1Q03CEJT848FRFHDPQ=samsung%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z17A1QQN4FYJXZFS5FP2NY=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 01H7Z17A1QVW58B2FZE7SDJHHJ=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
