---
title: LGとAppsFlyerの連携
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
  created_at: '2022-07-03T10:31:42Z'
  edited_at: '2026-11-18T18:24:40Z'
  id: 7341725624081
  locale: ja
  section: Promoting CTV apps
  section_id: 15328952633489
  url: https://support.appsflyer.com/hc/ja/articles/7341725624081
---
> **概要：** LGのコネクテッドTV（CTV）アプリをAppsFlyerと連携し、LGのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-lg-ctv-attribution" />

## LGのCTVアトリビューションについて

ストリーミング向けのLG webOSは、すべてのLG製テレビで動作します。

LGでストリーミングを行うCTVアプリは、APIを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元（オーガニックおよび非オーガニック）とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

LG APIによる連携は、次に対応しています。

* LGのスマートTV。
* CTVからCTVへのアトリビューションとイベントの記録。ユーザーのLGデバイス上でアトリビューションと記録を行います。

<div id="integration-procedures" />

## 連携手順

LGのCTVアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのLGのCTVアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのAPI実装（S2SまたはSDK） | 連携方法には、S2SとSDKの2種類があります。<br /><br />S2S方式では、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、インストールを送信する必要があります。</li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li></ul>オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。<br /><br />SDK方式については、開発者向けの<Anchor target="_blank" href="https://github.com/AppsFlyerSDK/appsflyer-html5-ctv-sdk">LGドキュメント</Anchor>をご覧ください。 | アプリ開発者 |
| パートナー連携 | AppsFlyerで、LG Adsをアドネットワーク（連携済みパートナー）として追加します。<ol><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#a-activate-partner">パートナーを有効にする</Anchor></li><li>［任意］［<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#e-install-attribution">**ビュースルーアトリビューション**</Anchor>］をオンにします。</li></ol> | マーケター |
| リンクの設定 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="traits-and-limitations" />

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| コストデータ | コストデータは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式で送信する必要があります。 |
| アトリビューション | LG Adsのアトリビューションには確率モデリングを使用します。現在、IDマッチングには対応していません。 |
| 顧客ID | LG Adsから取得したLGの顧客ID（`cust_id`）を、このパラメータに入力します。 |
| 確定的アトリビューション | 広告IDの確定的マッチングによるアトリビューションを有効にするオプションがあります。有効にするには、次の要件を満たす必要があります。<ul><li>コンテンツパートナーのアプリで広告IDを取得できるようにするには、事前にLGによる法務審査が必要です。</li><li>この法務審査では、コンテンツパートナーがLG Electronicsと直接手続きを行い、両者が契約を締結する必要があります。</li><li>コンテンツパートナーのアプリにLGの広告IDを収集・送信する機能を実装し、ユーザー自身が更新するアプリのアップデートをリリースする必要があります。これにより、AppsFlyerへの広告IDの送信を開始します。</li><li>詳細は、AppsFlyerの担当CSMおよび[partnerships@lgads.tv](mailto:partnerships@lgads.tv)にお問い合わせください。</li></ul> |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-lg-ctv-attribution=lg%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z17N0YAAGTDPMGZ89F7AVB=lg%E3%81%AEctv%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z17N0Y8RE5PS15N2JG5NRH=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z17N0YCX89SYYJ1AMPM6W4=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
