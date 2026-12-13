---
title: Native PCとAppsFlyerの連携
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
  created_at: '2023-06-20T05:52:13Z'
  edited_at: '2026-11-18T18:25:03Z'
  id: 16308237781649
  locale: ja
  section: Promoting Desktop apps
  section_id: 15329004312593
  url: https://support.appsflyer.com/hc/ja/articles/16308237781649
---
> **概要：** PCのゲームまたはアプリをAppsFlyerと連携し、PC向けキャンペーンのアトリビューションデータとイベントデータを取得します。 Native PC連携は、PCアプリのアトリビューションとアプリ内イベントの記録に対応しています。ユーザーのPC上でアトリビューションと記録を行います。

<div id="about-native-pc-attribution" />

## Native PCのアトリビューションについて

Native PCアプリは、拡張子が.EXEまたは.MSIのファイルをインストールすることで、Windowsデバイス上で動作します。

Microsoft App Storeからのインストール、Windows Phone、UWPを対象とする<Anchor target="_blank" href="/marketers/ja/docs/windows-sdk-integration-for-developers">AppsFlyer Windows SDK 2.4.1</Anchor>とは異なります。

PCで動作するアプリは、S2S APIまたはSDKを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

<div id="example-attribution-flow" />

### アトリビューションの流れの例

広告へのエンゲージメントからアトリビューションまでのユーザージャーニーについて、主要なステップを次の例で示します。この例には、AppsFlyerが推奨するクロスプラットフォーム向けランディングページが含まれています。 **注意**：クロスプラットフォーム向けランディングページの使用を推奨しますが、ダイレクトアトリビューションリンクも使用できます。

<Image align="center" alt="User_windows.jpg" src="https://files.readme.io/33c9138ef2064832a0bd5d08d52c84bea3e70efb674af362a8ef0d3e5d505db1-small-16332549715217.jpg" />

1. <span id="marketing-touchpoint"></span>マーケティングのタッチポイント：ユーザーは、オンラインまたはオフラインのマーケティング接点を通じてブランドと接触します。メールやニュースレター、ソーシャルメディア、モバイルWebなどが該当します。
2. ゲームのランディングページ：ゲームのランディングページから、アプリをダウンロードできるページにユーザーを誘導します。このステップでは、UTMなどのURLパラメータを取得します。ユーザーのクリックやインストールを、元のメディアソースやオウンドメディアの成果として計測するために重要なステップです。  
   ランディングページには、ゲームに対応する各プラットフォームへのリンクをまとめて表示できるという利点もあります。たとえば、Xbox、Microsoft Store、Steamのページへのリンクも設置できます。
3. アプリページ：ユーザーがNative PCアプリをダウンロードできるアプリページのURLです。
4. ゲームのインストール：ユーザーがゲームをインストールすると、アトリビューションが行われ、アプリ内イベントとセッションの記録が開始されます。

<div id="integration-procedures" />

## 連携手順

PCアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

**注意：** チームメンバーの追加とData Lockerでのレポート設定は、必須ではありません。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのPCアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのSDK実装（S2SまたはSDK） | 連携方法には、S2SとSDKの2種類があります。<br /><br />S2S方式では、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。<ul><li>初回起動</li><li>アプリ内イベント</li><li>セッション</li></ul>**注意**：<ul><li>アプリ内イベントやセッションより先に、アプリの初回起動を送信する必要があります。</li><li>`device_ids`パラメータの種類には、`custom`を選択してください。<ul><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_first-open-app-platform-app-id">初回起動</Anchor>用に生成した`custom`のIDは、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_inapp-app-platform-app-id">アプリ内イベント</Anchor>と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_session-app-platform-app-id">セッション</Anchor>で使用するIDと一致させてください。</li></ul></li><li>APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。</li><li>オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。</li></ul>SDK方式には、ネイティブ<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/nativepc-vanilla">C++</Anchor>版、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unreal-nativepc">Unreal</Anchor>版、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unity-nativepc">Unity</Anchor>版の3種類があります。<br /><br />**注意**：<br /><br />既存ユーザーがいるため、初回セッションをインストールではなくセッションとして扱いたい場合は、開発者が`skipFirst=true`メソッドを使用できます。 | アプリ開発者 |
| クロスプラットフォーム向けランディングページの設定 | **推奨**：AppsFlyer Smart Scriptを実装したクロスプラットフォーム向けランディングページを使用すると、Webからアプリへのアトリビューションを行えます。 EpicやSteamなど、ほかのプラットフォームでも提供しているアプリを宣伝するキャンペーンでは、特にこの方法を推奨します。<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#landing-page">クロスプラットフォーム向けランディングページについて詳しく見る</Anchor><br /><br /><Anchor target="_blank" href="/marketers/ja/docs/cross-platform-landing-pages-with-smart-script">クロスプラットフォーム向けランディングページの設定方法</Anchor><br /><br />Native PCでは、次のパラメータが必須です。<ul><li>**アプリ名**</li><li>**app\_id**<br />AppsFlyerで使用するアプリIDが必要です。 Native PCアプリのアプリIDには特定の規則がないため、開発者が任意のアプリIDを作成して使用できます。**推奨**：ご自身が識別しやすく、ほかのアプリでは使われていないと思われるIDを選んでください。例：`app-name-is-the-best`。</li><li>**af\_media\_source**</li><li>**af\_campaign\_id**</li><li>**platform**<br />例：steam</li></ul>次のパラメータは必須ではありませんが、指定することを推奨します。<ul><li>**campaign**</li><li>**ad**</li><li>**ad\_set**</li></ul> | マーケター（開発者のサポートが必要な場合があります） |
| ダイレクトアトリビューションリンクの設定 | <ul><li>クロスプラットフォーム向けランディングページを使用しない場合は、ダイレクトアトリビューションリンクを作成して広告に設定できます。</li><li>クロスプラットフォーム向けランディングページを使用する場合も、各プラットフォームの専用ボタンにダイレクトアトリビューションリンクを設定することを推奨します。</li><li><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor></li></ul> | マーケター |
| レポートの設定・データの確認 | <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="removing-appsflyer-data-when-uninstalling-the-app" />

### アプリのアンインストール時のAppsFlyerデータの削除

アプリのアンインストール時にAppsFlyer SDKのデータをすべて削除するには、[こちら](https://dev.appsflyer.com/hc/docs/nativepc-vanilla#deleting-appsflyer-data-on-uninstall)の手順に従うよう開発者に依頼してください。

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| コストデータ | <Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>の**メール**アップロード方式で、コストデータをインポートします。 Google、Meta、TikTokのデータは、**API経由**で取得することも可能です。 |

<div id="see-also" />

> 📄 **関連情報**
>
> * <span id="overview"></span><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-steam-attribution=native-pc%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z19FJ5J1CB4ESE55Z32C1C=native-pc%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 flow=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B 01H7Z19FJ5R869054GDRKHTBJ8=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B 01H7Z19FJ54WZ7XV91Y36EKYQ6=marketing-touchpoint integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z19FJ5KKPJ88KAQM49FNVA=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 removing-appsflyer-data-when-uninstalling-the-app=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%99%82%E3%81%AEappsflyer%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4 h_01J3349MAA4J231B6FJ74V3PTB=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%99%82%E3%81%AEappsflyer%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HF9W8YG149TMQE1F57BG0ZS7=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
