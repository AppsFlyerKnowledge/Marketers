---
title: Smart Scriptを使用したクロスプラットフォーム向けランディングページ
metadata:
  keywords:
    - CTV
    - Marketers
    - gaming
    - cross-platform
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Cross-Platform Measurement
  created_at: '2023-09-10T07:17:21Z'
  edited_at: '2026-11-18T16:46:22Z'
  id: 18440789126289
  locale: ja
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/ja/articles/18440789126289
---
> **概要：** AppsFlyer Smart Scriptを実装したクロスプラットフォーム向けランディングページを使用して、Webからアプリへのアトリビューションを行います。あらゆるメディアソースのWeb広告を見たユーザーを、CTV、PC、コンソール、モバイルのアプリ利用につなげられます。

<div id="overview" />

## 概要

AppsFlyer Smart Scriptを実装したクロスプラットフォーム向けランディングページを使用すると、Webからアプリへのアトリビューションを行えます。つまり、どのプラットフォームで発生したインストールでも、Webに表示された広告の成果として計測できます。

クロスプラットフォーム向けランディングページのSmart Scriptは、受信リンク（Web広告に設定されたリンク）を使用して、次の2つの処理を行います。これにより、インストールを元のメディアソースとWeb広告の成果として計測します。

* AppsFlyerにインプレッションを送信するクロスプラットフォームOneLinkリンクを生成します。
* アプリ・プラットフォームごとにダイレクトアトリビューションリンクを生成します。

<div id="setup" />

## 設定

<div id="scope-of-work" />

#### 作業範囲

| **担当者と役割**<ul><li>**広告主**：<ul><li>Smart Scriptの<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#arguments">引数</Anchor>に基づいて、生成する[クロスプラットフォームインプレッションリンク](#create-crossplatform-impression-link)と[ダイレクトアトリビューションリンク](#create-direct-attribution-links)に含める情報を決めます。受信URLの情報を加工するか、特定の値を指定して上書きすることで、送信URLに追加するアトリビューションデータを決定します。</li><li>Webサイトに誘導するすべてのキャンペーンで、受信URLにスクリプトが処理できるパラメータが含まれていることを確認します。</li><li><Anchor target="_blank" href="https://appsflyersdk.github.io/appsflyer-onelink-smart-script/examples/test_page.html">Smart Scriptをテストします</Anchor>。</li></ul></li><li>**Web開発者**：<ul><li>スクリプトに引数を追加し、ランディングページにSmart Scriptを実装します。</li><li>Smart Scriptをテストします。</li></ul></li></ul> |
| --- |
| **前提条件**<ul><li>アプリが1つ以上登録されているAppsFlyerアカウント。</li><li>インプレッションURL用：クロスプラットフォームアトリビューションを有効にした<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>。</li></ul> |

<div id="create-crossplatform-impression-link" />

<Accordion title="クロスプラットフォームインプレッションリンクの作成">

**AppsFlyerにインプレッションを送信するクロスプラットフォームOneLinkリンクを作成するには**：

1. 受信リンクのパラメータを、インプレッションリンクに含めるパラメータ（メディアソース、キャンペーン、広告名など）にマッピングします。
   * 受信URLを処理するスクリプトの<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#arguments">引数</Anchor>については、こちらをご覧ください。
   * Smart Scriptの<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#arguments">OneLinkURL引数</Anchor>の値には、クロスプラットフォームアトリビューションを有効にしたOneLinkテンプレートのドメイン＋IDを指定します。
2. 開発者に、Smart Scriptの引数を初期化し、Smart Scriptの`generateOneLinkURL`メソッドを呼び出すよう依頼します。<Anchor target="_blank" href="https://appsflyersdk.github.io/appsflyer-sample-app-smartscript-demo-page/">開発者向けのデモと手順をご覧ください</Anchor>。  
   **注意：** クロスプラットフォームアトリビューションを有効にするには、`af_xplatform=true`パラメータが必須です。

</Accordion>

<div id="create-direct-attribution-links" />

<Accordion title="ダイレクトアトリビューションリンクの作成">

1. 受信リンクのパラメータを、生成するダイレクトアトリビューションリンクに含めるパラメータ（メディアソース、キャンペーン、広告名など）にマッピングします。受信URLを処理するスクリプトの<Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#arguments">引数</Anchor>については、こちらをご覧ください。
2. 開発者に、Smart Scriptの引数を初期化し、Smart Scriptの`generateDirectClickURL`メソッドを実行するよう依頼します。これにより、プラットフォーム・アプリごとのリンクを生成します。開発者向けの<Anchor target="_blank" href="https://appsflyersdk.github.io/appsflyer-sample-app-smartscript-demo-page/">デモ</Anchor>と<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/create-direct-click-url">手順</Anchor>をご覧ください。  
   **注意：** 開発者は次のパラメータを追加する必要があります。  

| パラメータ / 引数 | 説明 | 設定値の記入欄（ご自身または開発者用） |
| --- | --- | --- |
| platform | プラットフォームを示す文字列です。次のいずれかを指定してください。<ul><li>smartcast</li><li>tizen</li><li>roku</li><li>webos</li><li>vidaa</li><li>playstation</li><li>android</li><li>ios</li><li>steam</li><li>quest</li><li>battlenet</li><li>nativepc</li></ul> |  |
| app\_id | <ul><li>アプリID</li><li>例：123456</li></ul> |  |
| redirectURL | <ul><li>プラットフォーム・アプリのユーザーをリダイレクトする先のURL。</li><li>例：`https://store.steampowered.com/app/123456/Team_Fortress_2/`</li></ul> |  |

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H8V0RV7X8JEVEJ36TJB1X43D=%E6%A6%82%E8%A6%81 setup=%E8%A8%AD%E5%AE%9A 01H8V0RV7X0K157JTDQMJSQYKF=%E8%A8%AD%E5%AE%9A scope-of-work=%E4%BD%9C%E6%A5%AD%E7%AF%84%E5%9B%B2 h_01H95PGMNWPBRHSZBPMKNJ2PS6=%E4%BD%9C%E6%A5%AD%E7%AF%84%E5%9B%B2 01H8EQ4KS75Q62Z7WVNSTDXBZX=create-crossplatform-impression-link 01H8EQ4KS7C6HADNKQZYNTTFMF=create-direct-attribution-links" />
