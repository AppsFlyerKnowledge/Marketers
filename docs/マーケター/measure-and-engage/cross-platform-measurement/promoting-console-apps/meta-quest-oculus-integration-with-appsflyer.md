---
title: Meta Quest（Oculus）とAppsFlyerの連携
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
  created_at: '2022-12-08T10:10:00Z'
  edited_at: '2026-11-18T18:24:28Z'
  id: 11241398279569
  locale: ja
  section: Promoting Console apps
  section_id: 15329052471057
  url: https://support.appsflyer.com/hc/ja/articles/11241398279569
---
> **概要：** Meta Quest（Oculus）アプリをAppsFlyerと連携し、Meta Quest（Oculus）のキャンペーンのアトリビューションデータとイベントデータを取得します。

<div id="about-meta-quest-oculus-attribution" />

## Meta Quest（Oculus）のアトリビューションについて

ゲーム向けのMeta Quest（Oculus）OSは、すべてのMeta Quest（Oculus）デバイスで動作します。

Meta Questで動作するアプリは、S2S APIまたはSDKを使用してAppsFlyerと連携できます。これにより、アプリの起動やアプリ内イベントにつながった流入元とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

<div id="integration-procedures" />

## 連携手順

Meta Quest（Oculus）アプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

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
        * <Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのMeta Quest（Oculus）アプリの追加</Anchor>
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

        S2S方式では、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-4">AppsFlyer APIをアプリに実装</Anchor>し、次のイベントをAppsFlyerに送信する処理を組み込みます。

        * 初回起動
        * アプリ内イベント
        * セッション

        **注意**：

        * アプリ内イベントやセッションより先に、アプリの初回起動を送信する必要があります。
        * `device_ids`パラメータの種類には、`custom`を選択してください。
          * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_first-open-app-platform-app-id">初回起動</Anchor>用に生成した`custom`のIDは、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_inapp-app-platform-app-id">アプリ内イベント</Anchor>と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_session-app-platform-app-id">セッション</Anchor>で使用するIDと一致させてください。
          * APIを使用してイベントを送信します。送信するイベントを開発者に伝えてください。 APIの設定時に、AppsFlyerに送信するイベントの設定とマッピングが完了していることを確認してください。
          * オウンドメディアのエンゲージメントを送信するには、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_impression-app-platform-app-id">インプレッションエンゲージメントAPIを実装</Anchor>してください。

        SDK方式には、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/meta-quest2-unity">Unity</Anchor>版と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/meta-quest2-unreal">Unreal</Anchor>版の2種類があります。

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

        Meta Questでは、次のパラメータが必須です。

        * **platform**：quest
        * **QUEST\_APP\_ID**：QuestストアのアプリID。  
          Quest 2の場合は、ストアURLに含まれる次のような番号を指定します。

          ```http
          https://www.oculus.com/experiences/quest/XXXXXXXXXXXXXXXX/
          ```

          **XXXXXXXXXXXXXXXX**は、アプリ固有のIDです。
        * **media\_source**

        次のパラメータは必須ではありませんが、指定することを推奨します。

        * **campaign**
        * **ad**
        * **ad\_set**
        * **storefront\_redirect\_url**：**QUEST\_APP\_ID**を含む、Oculusストアのアプリページの完全なURL。例：`https://www.oculus.com/experiences/quest/XXXXXXXXXXXXXXXX/`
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
| コストデータ | <Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>の**メール**アップロード方式で、コストデータをインポートします。 Google、Meta、TikTokのデータは、**API経由**で取得することも可能です。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの概要</Anchor>

<div data-zendesk-anchors="about-meta-quest-attribution=meta-questoculus%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z1MK9JHA4C5CB7YME4AJMA=meta-questoculus%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1MK9JNRKAY9VNH5RTF03F=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1MK9KXFY4XVPCDSJPQ26N=traits-and-limitations h_01HE0T79YSNWGB3W4S7WEBW1B5=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
