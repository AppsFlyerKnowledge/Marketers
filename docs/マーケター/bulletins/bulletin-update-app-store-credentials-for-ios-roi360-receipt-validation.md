---
title: お知らせ ｜ iOSのROI360レシート検証用App Store認証情報の更新
metadata:
  keywords:
    - Marketers
    - ROI360
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-08-28T09:24:00Z'
  edited_at: '2026-11-18T14:59:08Z'
  id: 27880822483985
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/27880822483985
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | Appleが現在のAPIを廃止するため、AppsFlyerはROI360のiOS検証処理を、Appleの新しいアプリ内購入検証APIに移行します。  <br />iOSの収益データを引き続き正確かつリアルタイムで検証するには、AppsFlyerでApp Storeの認証情報を更新する必要があります。  <br />アプリでAppleサーバー通知のバージョン1を使用している場合は、認証情報を更新する前に、バージョン2へ切り替える必要もあります。 |
| **更新日** | 02/04/2025 |
| **留意事項** | iOSのアプリ内購入とサブスクリプション収益の検証にROI360を使用しているアプリが対象です。<br />新しいiOSの検証処理に移行すると、以下の改善が適用されます。<ul><li>Appleの新しいエンドポイントを使用し、App Storeとのリアルタイム検証を強化します。</li><li>アプリ内イベントの構造やパラメータは変わりません。</li><li>AppsFlyer Purchase SDK Connectorの検証結果の応答が更新され、検証失敗時の新しいコード`store_status`が追加されます。</li><li>SDKの実装を変更する必要はありません。</li></ul>**注意：** StoreKit 2を使用したレシート検証に対応するのは、新しいApp Storeの認証情報のみです。 StoreKit 2を使用しているアプリは、検証を継続できるよう、必ず更新を完了してください。<br /><br />Appleはいつでも旧APIを廃止できるため、検証に支障が生じる前に認証情報を更新することを強くお勧めします。 |
| **必要な対応** | 設定を完了するには、次の手順に従ってください。<ol><li>App Store Connectで、アプリ内課金キーを生成します。</li><li>AppsFlyerの収益設定セクションで、新しいキーをアップロードします。</li></ol>Appleサーバー通知のバージョン1を使用している場合は、認証情報を更新する前に、バージョン2へ切り替えてください。この事前対応が必要なアプリには、収益設定ページにメッセージが表示されます。<br /><br />詳しい手順は、以下を参照してください。<ul><li>[ROI360のiOSレシート検証用App Store認証情報の更新](#get-ios-credentials)</li><li>[Appleサーバー通知のバージョン2の設定](#send-app-store-notifications-directly-to-appsflyer)</li></ul> |

<div id="send-app-store-notifications-directly-to-appsflyer" />

<Accordion title="Appleサーバー通知のバージョン2の設定">

これまでAppleサーバー通知のバージョン1を使用していた場合は、検証用の認証情報を更新する前に、App Store Connectでバージョン2へ切り替える必要があります。対象のアプリには、**収益設定**ページにメッセージが表示されます。

**Appleサーバー通知のバージョン2を設定するには、次の手順に従ってください。**

1. **App Store Connect**の**App情報**セクションで、**App Storeサーバ通知**まで下にスクロールします。

   <Image align="center" alt="image (24).png" src="https://files.readme.io/8e9c92cdf87303b58a6b604640b4f7adb3cf56c03e57df053e9d486b89345547-33812520143505.png" width="2009px" />
2. **製品版サーバURL**の<strong>「編集」</strong>をクリックします。
3. **製品版サーバURL**欄のURLは変更しないでください。

   <Image align="center" alt="image (25).png" src="https://files.readme.io/fc7737793f2e7982e3e92d30dec45d7def98ef8ec6c3186ebbdf32a78f217a3d-33812683240977.png" width="1182px" />
4. **通知バージョン**で、**バージョン2の通知**を選択します。
5. <strong>「保存」</strong>をクリックします。
6. **App Storeサーバ通知**セクションで、**SandboxサーバURL**の<strong>「編集」</strong>をクリックします。
7. 手順3〜5を繰り返します。

</Accordion>

<div id="get-ios-credentials" />

<Accordion title="ROI360のレシート検証用App Store認証情報の更新">

iOSのアプリ内購入APIの連携に必要な認証情報は、以下のとおりです。

* アプリ内課金キー
* キーID
* Issuer ID

**開始前の確認事項**：

* キーの更新には、App Store ConnectとAppsFlyerの両方での操作が必要です。設定中は、両方のタブを開いたままにしてください。
* AppsFlyerでキーを設定するには、管理者権限が必要です。

**iOSの認証情報を更新するには、次の手順に従ってください**。

1. App Store Connectで、**ユーザとアクセス**に移動します。<Image alt="" src="https://files.readme.io/34b3e97bf4401aa8896662a3a949b393bc7786b60762567cb6949ec615eddfde-33405937624849.png" width="486px" />
2. **ユーザとアクセス** > **統合**に移動し、**キー**の一覧から**アプリ内課金**を選択します。  
   <Image align="center" alt="" src="https://files.readme.io/8ca4e57e716ea28e4f72074bd5b927b3f1b99aadfbdf791565b31604644f3ed2-33372428310929.png" width="532px" />
3. +をクリックし、新しいアプリ内課金キーを生成します。  
   <Image align="center" alt="" src="https://files.readme.io/b9d59f9c1cdd2c232b8f21bff95b800c107e700095622b8fdd9d4e1fcd1f798f-33405937633297.png" width="384px" />
4. APIキーの名前を入力します。
5. <strong>「生成」</strong>をクリックします。
6. 作成したキーの横にある<strong>「アプリ内課金キーをダウンロード」</strong>をクリックし、キーをダウンロードします。**注意**：キーをダウンロードできるのは1回のみです。
7. **AppsFlyer**のサイドメニューで、**設定** > **収益設定**を選択します。
8. 一覧からアプリを選択します。
9. **購入とサブスクリプション**タブで、<strong>「キーを更新」</strong>をクリックします。 <Image alt="" src="https://files.readme.io/edcb9ef1c24f58b911792e924ca69173c487261e2ef35cf1a21270251c50e586-33405937635601.png" width="549px" />
10. **新しいキー**の**アプリ内課金キー**フィールドで、**アップロードアイコン**（<Image alt="upload-2.png" src="https://files.readme.io/33006d5242412a3e5d81196002067c119f188b28456634b898d1f10b44dad2be-27881642552593.png" width="15px" />）をクリックし、p8ファイルをアップロードします。
11. App Store Connectで作成したキーの**キーID**をコピーし、AppsFlyerの購入とサブスクリプション設定の**キーID**に貼り付けます。 <Image alt="" src="https://files.readme.io/681a546b5eaf3dd8304d82f01316281aed269982860528244b1954499f04b290-33405907545361.png" width="484px" />
12. App Store Connectの**Issuer ID**をコピーし、AppsFlyerの購入とサブスクリプション設定の**Issuer ID**に貼り付けます。**注意**：ページ上部に**Issuer ID**が表示されていない場合は、任意のアクセスレベルでApp Store Connect APIキーを作成してください。その後、アプリ内課金キーのページ上部にIssuer IDが表示されます。 

    <Image align="center" alt="" src="https://lh7-rt.googleusercontent.com/docsz/AD_4nXdmSumtIHlYN5qrkRKGp-CLtjQG42__uc9a8YOseildcyEryXdC6msP3rShuUN7ezOk7qMT0wgJ-xP1Z-qT31kufDyidX_l-FYbx4kSJblM1kl5On2aDXzR4xSOSydyIM8Mm5khQQ?key=2hTJo3FPQZul9a_zeStquw" width="474px" />
13. AppsFlyerの購入とサブスクリプション設定で、<strong>「キーを検証」</strong>をクリックし、入力したキーが正しいことを確認します。
14. <strong>「キーを更新」</strong>をクリックします。キーを更新すると、Appleの新しいiOS検証処理への移行が完了します。

</Accordion>

<div data-zendesk-anchors="h_01JP2XAKZABDJYB9ZQS4N3ST4Z=send-app-store-notifications-directly-to-appsflyer h_01J14M3C6WNXPJJQHVWVNFB4GS=get-ios-credentials" />
