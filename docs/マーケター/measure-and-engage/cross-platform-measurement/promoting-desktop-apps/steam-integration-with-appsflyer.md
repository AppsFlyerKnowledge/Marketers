---
title: SteamとAppsFlyerの連携
metadata:
  keywords:
    - CTV
    - Marketers
    - PC & Console Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - PC & Console Attribution
  created_at: '2022-12-08T10:02:09Z'
  edited_at: '2026-11-18T18:25:05Z'
  id: 11241130508433
  locale: ja
  section: Promoting Desktop apps
  section_id: 15329004312593
  url: https://support.appsflyer.com/hc/ja/articles/11241130508433
---
> **概要：** Steamのゲーム・アプリをAppsFlyerと連携し、Steamのキャンペーンのアトリビューションデータとイベントデータを取得します。 Steam連携は、ユーザーのSteamデバイス上でのSteamアプリのアトリビューションとアプリ内イベントの記録に対応しています。

<div id="about-steam-attribution" />

## Steamのアトリビューションについて

Steamは、WindowsおよびMacのデバイス、Steam Deck、その他のSteam OSデバイスで動作します。

Steamで動作するアプリは、S2S APIまたはSDKを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

<div id="example-attribution-flow" />

### アトリビューションの流れの例

広告へのエンゲージメントからアトリビューションまでのユーザージャーニーについて、主要なステップを次の例で示します。この例には、AppsFlyerが推奨するクロスプラットフォーム向けランディングページが含まれています。**注意**：クロスプラットフォーム向けランディングページの使用を推奨しますが、ダイレクトアトリビューションリンクも使用できます。

<Image align="center" alt="Steam_user_journey.jpg" src="https://files.readme.io/4979821043af1ed3e662b55c84df10a17a863e79084d050c478fa31767ed8eaa-51473918246929.jpg" />

1. マーケティングのタッチポイント：ユーザーは、オンラインまたはオフラインのマーケティング接点を通じてブランドと接触します。メールやニュースレター、ソーシャルメディア、モバイルWebなどが該当します。
2. ゲームのランディングページ：ゲームのランディングページから、Steamのゲームページにユーザーを誘導します。このステップでは、UTMなどのURLパラメータを取得します。ユーザーのクリックやインストールを、元のメディアソースやオウンドメディアの成果として計測するために重要なステップです。  
   ランディングページには、ゲームに対応する各プラットフォームへのリンクをまとめて表示できるという利点もあります。たとえば、Xbox、Microsoft Store、Steamのページへのリンクを設置できます。  
   <Image align="center" alt="awesome_game.png" src="https://files.readme.io/37cabff10a2e0a721b4d2901e7df47f53a7dedff25bdac80b97003b60eaef430-51473918248465.png" />
3. <span id="marketing-touchpoint"></span>Steamのアプリページ：ユーザーがSteamアプリをダウンロードできる、Steamストアのページです。
4. ゲームのインストール：ユーザーがゲームをインストールすると、アトリビューションが行われ、アプリ内イベントとセッションの記録が開始されます。

<div id="integration-procedures" />

## 連携手順

SteamアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

<Table>
  <thead>
    <tr>
      <th>
        作業
      </th>
      <th>
        対応内容
      </th>
      <th>
        担当者
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        アプリの設定
      </td>
      <td>
        * <Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor>
        * <Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor>
        * <Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのSteamアプリの追加</Anchor>
      </td>
      <td>
        マーケター
      </td>
    </tr>
    <tr>
      <td>
        アプリへのSDK実装（S2SまたはSDK）
      </td>
      <td>
        連携方法には、S2SとSDKの2種類があります。

        S2S方式では、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/pc-console-ctv-api-overview">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。

        * 初回起動
        * アプリ内イベント
        * セッション

        **注意**：

        * アプリ内イベントやセッションより先に、アプリの初回起動を送信する必要があります。
        * `platform`パラメータには、`steam`を選択してください。
        * `device_ids`パラメータの種類には、`custom`または`steamid`を選択してください。
          * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_first-open-app-platform-app-id">初回起動</Anchor>で使用する`custom`または`steamid`のIDは、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_inapp-app-platform-app-id">アプリ内イベント</Anchor>と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_session-app-platform-app-id">セッション</Anchor>で使用するIDと一致させてください。
        * APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。
        * オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。

        SDK方式には、ネイティブ<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/steam-vanilla">C++</Anchor>版、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unreal-steam">Unreal</Anchor>版、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unity-steam">Unity</Anchor>版の3種類があります。

        **注意**：

        既存ユーザーがいるため、初回セッションをインストールではなくセッションとして扱いたい場合は、開発者が`skipFirst=true`メソッドを使用できます。
      </td>
      <td>
        アプリ開発者
      </td>
    </tr>
    <tr>
      <td>
        クロスプラットフォーム向けランディングページの設定
      </td>
      <td>
        **推奨**：AppsFlyer Smart Scriptを実装したクロスプラットフォーム向けランディングページを使用すると、Webからアプリへのアトリビューションを行えます。 EpicやNative PCなど、ほかのプラットフォームでも提供しているアプリを宣伝するキャンペーンでは、特にこの方法を推奨します。

        <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#landing-page">クロスプラットフォーム向けランディングページについて詳しく見る</Anchor>

        <Anchor target="_blank" href="/marketers/ja/docs/cross-platform-landing-pages-with-smart-script">クロスプラットフォーム向けランディングページの設定方法</Anchor>

        **注意**：

        Steamでは、次のパラメータが必須です。

        * **platform**：steam
        * **steam\_app\_id**：アプリページのID。

          アプリ固有のIDは、アドレスバーのURLからコピーするか、<Anchor target="_blank" href="https://steamdb.info/">https://steamdb.info/</Anchor>でゲームを検索して確認できます。例：

          ```http
          https://store.steampowered.com/app/12345678/
          ```

          **12345678**は、アプリ固有のIDです。
        * **media\_source**

        次のパラメータは必須ではありませんが、指定することを推奨します。

        * **campaign**
        * **ad**
        * **ad\_set**
        * **storefront\_redirect\_url**：**steam\_app\_id**を含む、Steamストアのアプリページの完全なURL。例：`https://store.steampowered.com/app/12345678/`
      </td>
      <td>
        マーケター（開発者のサポートが必要な場合があります）
      </td>
    </tr>
    <tr>
      <td>
        リンクの設定
      </td>
      <td>
        クロスプラットフォーム向けランディングページを使用しない場合は、ダイレクトアトリビューションリンクを作成して広告に設定できます。

        <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">ダイレクトアトリビューションリンクの作成方法</Anchor>
      </td>
      <td>
        マーケター
      </td>
    </tr>
    <tr>
      <td>
        レポートの設定・データの確認
      </td>
      <td>
        <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#データの取得方法">ダッシュボードとレポートで取得できるデータについて詳しく見る</Anchor>
      </td>
      <td>
        マーケター / データエンジニア
      </td>
    </tr>
  </tbody>
</Table>

<div id="removing-appsflyer-data-when-uninstalling-the-app" />

### アプリのアンインストール時のAppsFlyerデータの削除

アプリのアンインストール時にAppsFlyer SDKのデータをすべて削除するには、[こちら](https://dev.appsflyer.com/hc/docs/steam-vanilla#deleting-appsflyer-data-on-uninstall)の手順に従うよう開発者に依頼してください。

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| リターゲティング | 現在、対応していません。 |
| コストデータ | <Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>の**メール**アップロード方式で、コストデータをインポートします。 Google、Meta、TikTokのデータは、**API経由**で取得することも可能です。 |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールのアトリビューション</Anchor>

<div data-zendesk-anchors="about-steam-attribution=steam%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z1DJRW1KPJQ4CZ6T85ASRK=steam%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 flow=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B 01H7Z1DJRWHB8TQC15WW4FVSHG=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1DJRWX54DN2SNS21GPGXB=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 removing-appsflyer-data-when-uninstalling-the-app=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%99%82%E3%81%AEappsflyer%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4 h_01J3349MAA4J231B6FJ74V3PTB=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%99%82%E3%81%AEappsflyer%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%89%8A%E9%99%A4 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HDEHMH0HF201TH4XDW691STH=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HDP1K6FDDEED5P2WNESST7GE=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
