---
title: プッシュ通知によるリエンゲージメントキャンペーンの計測
metadata:
  keywords:
    - Re-Engagement
    - push
    - notifications
    - Advertisers
    - Developers
    - Marketers
    - OneLink
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - OneLink
  created_at: '2016-01-18T10:03:11Z'
  edited_at: '2026-11-26T15:00:35Z'
  id: 207364076
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/207364076
---
> **At a glance:** iOSとAndroidの両方で、プッシュ通知キャンペーンを計測できます。

<div id="overview" />

## 概要

AppsFlyerでは、プッシュ通知配信サービスを問わず、プッシュ通知キャンペーンを計測できます。Firebase Cloud MessagingまたはApple Push Notification Services（APNS）を直接利用して実装したキャンペーンも計測できます。

連携の実装方法は2つあります。

* OneLinkリンクを使用する方法（推奨）
* プッシュ通知のペイロードに、`af`キーを持つJSONオブジェクトを含めて送信する方法

コンバージョンは、オーバービューダッシュボードの［リターゲティング］ビューまたは［統合］ビューで確認できます。

<div id="how-does-it-work" />

## 計測の仕組み

この記事の手順を完了すると、アプリは以下の流れで動作します。

1. ペイロードにOneLinkリンク**または**`af`キーを含むプッシュ通知を送信します。
2. ユーザーがプッシュ通知を受け取り、タップします。
3. アプリが起動し、AppsFlyer SDKが動作を開始します。
4. SDKが、アプリの起動元となったプッシュ通知のペイロードを処理します。
5. SDKがアトリビューションデータを抽出し、AppsFlyerに送信します。

OneLinkを使用する場合、ユーザーをアプリ内の特定の画面に誘導するように設定していると、ディープリンクの処理が開始されます。

<div id="prerequisites" />

## 前提条件

作業を始める前に、アプリに<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide">AppsFlyer SDKが実装されており</Anchor>、**かつ**プッシュ通知を受信できることを確認してください。

<div id="steps" />

## 設定手順

プッシュ通知の計測を設定するには、以下の手順を実施します。

1. [プッシュ通知を作成します](/docs/measuring-push-notification-re-engagement-campaigns#1-creating-the-push-notification)。OneLinkリンクを値とするカスタムデータキー**または**JSONオブジェクトを値とする`af`キーを通知に含めます。
2. [カスタムキーを読み取るようにSDKを設定します](/docs/measuring-push-notification-re-engagement-campaigns#2-configuring-the-sdk)（アプリ開発者が担当します）。
3. プッシュ通知を送信して、[連携をテストします](/docs/measuring-push-notification-re-engagement-campaigns#3-testing-the-integration)。
4. ダッシュボードで[プッシュ通知キャンペーンの成果を確認します](/docs/measuring-push-notification-re-engagement-campaigns#4-viewing-push-notification-campaigns-in-the-dashboard)。

<Accordion title="1. プッシュ通知の作成">

まず、以下のいずれかの方法で、アトリビューションデータを含むプッシュ通知を作成します。

> 📘 **Note**
>
> **注意**
>
> 以下の例では、プッシュ通知配信サービスとしてFirebaseを使用します。サービスによって多少の違いがある場合もありますが、基本的に同じ手順で設定できます。詳しくは、お使いの配信サービスのドキュメントを参照してください。

<Tabs>
<Tab title="OneLinkを使用する方法（推奨）">

<div id="using-json-legacy" />

<div id="using-onelink-recommended" />

#### **OneLinkを使用する方法（推奨）**

AppsFlyerとプッシュ通知を連携する際は、この方法をおすすめします。

1. <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">OneLinkリンクを作成し、リターゲティング計測用に設定します</Anchor>。  
   **注意**　OneLinkの短縮URLと長いURLのどちらにも対応しています。
2. AppsFlyerに送信するアトリビューションデータを含むOneLinkを、プッシュ通知のカスタムデータに追加します。

> 📘 **Note**
>
> **Firebaseでの設定例**
>
> Firebaseでの設定は以下のとおりです。
>
>  ![appsflyer-push-custom-data-firebase.png](https://files.readme.io/b2a753e8ec88ef0d0e0a71fe222a8ecc4f03786297696d150f185720b8f4e248-49839256715025.png)

</Tab>

<Tab title="JSONを使用する方法">

<div id="using-json" />

#### **JSONを使用する方法**

> 📘 **Note**
>
> **注意**
>
> JSONを使ったAppsFlyerとプッシュ通知の連携は、後方互換性のために利用できます。設定方法は以下のとおりです。新規アプリを設定する場合は、[OneLinkを使った推奨の連携方法](/docs/measuring-push-notification-re-engagement-campaigns#onelinkを使用する方法推奨)で設定してください。

プッシュ通知のカスタムデータに、`af`という名前のカスタムキーを追加します。その値に、AppsFlyerに送信するアトリビューションデータをJSON形式で指定します。以下のアトリビューションパラメータは必須です。

* `pid`
* `is_retargeting`
* `c`

> 📘 **Note**
>
> **Firebaseでの設定例**
>
> Firebaseでの設定は以下のとおりです。
>
>  ![appsflyer-push-custom-data-firebase-json.png](https://files.readme.io/138aa2abb70cdb0b8a2c1a4b4ce0a8b83b2faae58e29f3223d5653a4d575012b-49839256716049.png)

</Tab>
</Tabs>

</Accordion>

<Accordion title="2. SDKの設定">

SDKを設定するには、アプリのコードを変更する必要があります。以下の手順に沿って設定してください。

* 推奨のOneLinkを使って実装する場合
  1. プッシュ通知に追加したカスタムキーの名前をアプリ開発者に伝えます。この例では、`af_push_link`です。
  2. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/push-notifications#integrating-appsflyer-with-push-notifications-using-onelink-recommended">SDKの設定手順</Anchor>をアプリ開発者に共有します。
* 従来のJSONを使って実装する場合は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/push-notifications#integrating-appsflyer-with-push-notifications-legacy">こちらのSDK設定手順</Anchor>をアプリ開発者に共有します。

</Accordion>

<Accordion title="3. 連携のテスト">

プッシュ通知の計測が正しく実装されているかを確認するには、手順1で設定したキャンペーンでプッシュ通知を送信します。

設定が正しければ、SDKは以下の処理を行います。

1. プッシュ通知を待ち受けます。
2. プッシュ通知に埋め込まれたアトリビューションデータを処理し、AppsFlyerに送信します。
3. OneLinkを使ってプッシュ通知の計測を実装している場合は、通常のディープリンク処理に進みます。

</Accordion>

<Accordion title="4. ダッシュボードでのプッシュ通知キャンペーンの確認">

プッシュ通知経由のデータは、<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#retargeting-dashboard">リターゲティングダッシュボード</Anchor>で確認できます。

**注意**　AppsFlyerは、重複したプッシュ通知データを除外します。同じペイロードを複数回受信した場合も、カウントされるのは1回だけです。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01J5XFSEG9DR31DP73KTAGQPFW=%E6%A6%82%E8%A6%81 how-does-it-work=%E8%A8%88%E6%B8%AC%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01J5XFSEG967HXNT3GFSC2AQYE=%E8%A8%88%E6%B8%AC%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01J5XFSEG91SER3JKB3RKK6B6G=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 steps=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01J5XFSEG9W3RTP62NW7SV4D0F=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 using-onelink-recommended=onelink%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%E6%8E%A8%E5%A5%A8 h_01J5XFSEG9W73JYPHH9VRZSTZ8=onelink%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%E6%8E%A8%E5%A5%A8 using-json-legacy=onelink%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%E6%8E%A8%E5%A5%A8 h_01J5XFSEG9V46T6XSG31J4AVET=onelink%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95%E6%8E%A8%E5%A5%A8" />
