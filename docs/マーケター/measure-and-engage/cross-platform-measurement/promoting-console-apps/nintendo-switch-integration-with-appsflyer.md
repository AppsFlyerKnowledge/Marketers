---
title: Nintendo SwitchとAppsFlyerの連携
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
  created_at: '2023-05-02T10:50:43Z'
  edited_at: '2026-11-18T18:24:30Z'
  id: 14988397864593
  locale: ja
  section: Promoting Console apps
  section_id: 15329052471057
  url: https://support.appsflyer.com/hc/ja/articles/14988397864593
---
> **概要：** Nintendo SwitchのゲームまたはアプリをAppsFlyerと連携し、Nintendo Switchのキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-nintendo-switch-attribution" />

## Nintendo Switchのアトリビューションについて

Nintendo Switchで動作するアプリは、S2S APIを使用してAppsFlyerと連携できます。これにより、アトリビューションデータとパフォーマンスの計測結果を取得し、アプリの起動やアプリ内イベントにつながった流入元とキャンペーンを把握できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

<div id="example-attribution-flow" />

### アトリビューションの流れの例

広告へのエンゲージメントからアトリビューションまでのユーザージャーニーについて、主要なステップを次の例で示します。この例には、AppsFlyerが推奨するクロスプラットフォーム向けランディングページが含まれています。 **注意**：クロスプラットフォーム向けランディングページの使用を推奨しますが、ダイレクトアトリビューションリンクも使用できます。

<Image align="center" alt="User_windows.jpg" src="https://files.readme.io/ce8489a16998ffbc4720fe2aae4496393db921cc582a331f59edb775a59b1331-small-22325350590097.jpg" />

1. <span id="marketing-touchpoint"></span>マーケティングのタッチポイント：ユーザーは、オンラインまたはオフラインのマーケティング接点を通じてブランドと接触します。メールやニュースレター、ソーシャルメディア、モバイルWebなどが該当します。
2. ゲームのランディングページ：ゲームのランディングページから、アプリをダウンロードできるページにユーザーを誘導します。このステップでは、UTMなどのURLパラメータを取得します。ユーザーのクリックやインストールを、元のメディアソースやオウンドメディアの成果として計測するために重要なステップです。  
   ランディングページには、ゲームに対応する各プラットフォームへのリンクをまとめて表示できるという利点もあります。たとえば、Xbox、Microsoft Store、Steamのページへのリンクも設置できます。
3. アプリページ：ユーザーがアプリをダウンロードできるNintendo SwitchのアプリページのURLです。
4. ゲームのインストール：ユーザーがゲームをインストールすると、アトリビューションが行われ、アプリ内イベントとセッションの記録が開始されます。

<div id="integration-procedures" />

## 連携手順

Nintendo SwitchアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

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
        * <Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのNintendo Switchアプリの追加</Anchor>
      </td>
      <td>
        マーケター
      </td>
    </tr>
    <tr>
      <td>
        アプリへのAPI実装（S2S）
      </td>
      <td>
        <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/pc-console-ctv-api-overview">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。

        * 初回起動
        * アプリ内イベント
        * セッション

        **注意**：

        * アプリ内イベントやセッションより先に、アプリの初回起動を送信する必要があります。
        * `device_ids`パラメータの種類には、`custom`を選択してください。
          * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_first-open-app-platform-app-id">初回起動</Anchor>用に生成した`custom`のIDは、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_inapp-app-platform-app-id">アプリ内イベント</Anchor>と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_session-app-platform-app-id">セッション</Anchor>で使用するIDと一致させてください。
          * APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。

        オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。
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

        Nintendo Switchでは、次のパラメータが必須です。

        * **platform**  
          switch
        * **nintendo\_app\_id**  
          アプリページのID。  

          アプリ固有のIDは、アドレスバーのURLからコピーするか、<Anchor target="_blank" href="https://www.nintendo.com/store/products/octopath-traveler-ii-switch/">https://www.nintendo.com/store/products/</Anchor>でゲームを検索して確認できます。例：

          ```http
          https://www.nintendo.com/store/products/app-id-switch/
          ```

          **app-id** は、アプリ固有のIDです。
        * **media\_source**

        次のパラメータは必須ではありませんが、指定することを推奨します。

        * **campaign**
        * **ad**
        * **ad\_set**
        * **storefront\_redirect\_url**  
          **nintendo\_app\_id**を含む、Nintendo Switchストアのアプリページの完全なURL。  
          例：

          ```http
          https://www.nintendo.com/store/products/app-id-switch/
          ```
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

<div data-zendesk-anchors="about-nintendo-switch-attribution=nintendo-switch%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z1HPD0AB0VP6REMBF2HCR8=nintendo-switch%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 example-attribution-flow=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B h_01HP1QDGDAXV0Y7MVJYHW3H4SQ=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C%E3%81%AE%E4%BE%8B 01H7Z19FJ54WZ7XV91Y36EKYQ6=marketing-touchpoint integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1HPD0VAMPEHBPN8MAT3ST=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1HPD0CS7CTX2KS2RVD3VA=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
