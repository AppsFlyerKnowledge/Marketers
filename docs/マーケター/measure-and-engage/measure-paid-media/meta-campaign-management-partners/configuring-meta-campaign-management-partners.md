---
title: Metaキャンペーン管理パートナーの設定
metadata:
  keywords:
    - Facebook
    - FMP
    - Advertisers
    - Partners
    - facebook marketing partner
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2018-03-18T12:43:51Z'
  edited_at: '2026-11-18T18:28:09Z'
  id: 360000562569
  locale: ja
  section: Meta campaign management partners
  section_id: 6551188365457
  url: https://support.appsflyer.com/hc/ja/articles/360000562569
---
> **概要：** Kenshoo、Bidalgo、SmartlyなどのMetaキャンペーン管理パートナー（旧称：Facebook Marketing Partners）を使用して、Meta Adsのキャンペーンを最適化します。設定を完了すると、AppsFlyerからパートナーにポストバックが送信されます。

<div id="configure-meta-campaign-management-partners" />

## Metaキャンペーン管理パートナーの設定

**前提条件：** パートナーのアカウントが必要です。アカウントがない場合は、連携を設定する前にパートナーへ連絡し、開設してください。

**新しい連携を設定するには、次の手順に従ってください。**

1. AppsFlyerで、**連携 > パートナー連携 > Marketplace**タブに移動します。  
   （**既存の連携を編集する場合：連携 > パートナー連携 > 有効な連携**タブに移動します。）
2. 対象のアプリを選択します。
3. パートナーを検索し、**連携**を選択します。
4. **連携**タブで、<strong>「パートナーを有効化」</strong>のトグルをオンにします。   
   注意：**パートナーとの連携中は、このトグルを常にオン（有効）にしておく必要があります**。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">詳しくはこちら</Anchor>
5. 以下の説明に従って、設定を完了します。

<div id="in-app-event-postback-setup" />

## アプリ内イベントのポストバックの設定

**前提条件**：

パートナーがポストバックを受信できるよう、キャンペーン名の先頭には、**必ず**Metaキャンペーン管理パートナー名を付けてください。たとえば、Metaキャンペーン管理パートナー名が*Mcmpexample*、セグメントが*Young\_Segment*の場合、キャンペーン名を*mcmpexample\_Young\_Segment*に設定します。  
**注意：** Metaキャンペーン管理パートナー名は、**大文字と小文字が区別されます**。

**アプリ内イベントのポストバックを設定するには、次の手順に従ってください**。

<Image align="center" alt="in-app_event_mapping.png" src="https://files.readme.io/ced254c1aa0ad454c1876cfc0bc85de20d275824efb34c9665ca144dabffaa2a-14050539243793.png" />

1. **アプリ内イベントのポストバック**を有効にします。
2. <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#マッピング方法">マッピング方法</Anchor>に応じて、必要なパラメータを設定します。

   

| パラメータ名 | 説明 |
| --- | --- |
| <span id="appsflyer-event"></span>**AppsFlyerイベント** | アプリに実装したSDK、またはサーバー間（S2S）のイベント送信でAppsFlyerが受信するイベント名。<br />**ヒント**：目的のイベントが表示されない場合は、次の方法をお試しください。<ul><li>非オーガニックインストールのデバイスでイベントを発生させ、再度確認します。</li><li><strong>「AppsFlyerイベント」</strong>にイベント名を入力し、<strong>「カスタムイベントを作成」</strong>をクリックします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>の詳細を参照してください。</li></ul> |
| <span id="mapped-to-partner-event"></span>**パートナー側のイベント名／ID** | パートナー側で定義されている、各イベントの一意の名前またはID。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#マッピング方法">以下の方法でマッピングできます</Anchor>。<ul><li>**テキストフィールド：** 対応するイベントIDをパートナーから取得します。</li><li>**ドロップダウンリスト：** 定義済みのパートナーイベントから、最も適したものを選択します。</li><li>**そのまま送信**：イベント名をマッピングせず、そのまま送信します。</li></ul> |
| <span id="for-users-from"></span>**対象ユーザーの流入元** | イベントを送信する条件を選択します。<ul><li>**このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。つまり、そのパートナーから流入したユーザーが実行したイベントが対象です。</li><li>**オーガニックを含むすべてのメディアソース**：アトリビューション先のパートナーにかかわらず、すべてのイベント（オーガニックを含む）のポストバックを送信します。つまり、すべてのメディアソースから流入したユーザーのイベントが対象です。</li></ul> |
| <span id="including"></span>**送信するデータ** | ポストバックでパートナーと共有する<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックに含めるデータ">イベントデータ</Anchor>を選択します。<ul><li>**値なし・収益なし**：パラメータ（値や収益）を含めず、イベントの発生のみを送信します。</li><li>**収益を除く値**：収益額を**除く**、すべてのパラメータを送信します。</li><li>**値と収益**：収益額がイベントにある場合は、その値を**含む**、すべてのイベントパラメータを送信します。</li></ul> |

3. ［任意］![conditional-iae-postbacks-icon.png](https://files.readme.io/5345c5ebe95b3f1a0d0858b88ce29f9965178ce750df86c04cb131a93d006a5e-14050481317393.png)をクリックし、特定のアプリ内イベントをパートナーに送信する<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件を設定</Anchor>します。
4. ［任意］<strong>「イベントを追加」</strong>をクリックし、別のSDKまたはサーバー間（S2S）のイベントをリストに追加します。
5. <strong>「連携を保存」</strong>をクリックします。

<div id="important-notes" />

> 📘 **重要な注意**
>
> * Meta Adsのアトリビューションを無効にすると、Metaキャンペーン管理パートナーへのポストバックは送信されません。
> * Metaキャンペーン管理パートナーとのアプリ内イベントのマッピングの有無は、広告主アカウントからMeta Adsに直接送信するアプリ内イベントには影響しません。
> * アプリ内イベントのマッピングに必要な設定パラメータは、Metaキャンペーン管理パートナーによって異なる場合があります。
> * Meta AdsとX Adsのキャンペーン名は、AppsFlyerで定義されているMetaキャンペーン管理パートナーのアカウント名と、アンダースコア「\_」で始める必要があります。この命名規則に従わないキャンペーンは、広告主には表示されますが、Metaキャンペーン管理パートナーには表示されません。 Metaキャンペーン管理パートナー名は、**大文字と小文字が区別されます**。

<div data-zendesk-anchors="configuring-facebook-marketing-partners=meta%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E7%AE%A1%E7%90%86%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HGFQCBT217ZV0R6E2YHTV88N=meta%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E7%AE%A1%E7%90%86%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A inapp-event-postback-setup=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HGFQCBT3R7HH8M5SQJK1EPSP=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HGFQCBT3HGZVFHCC1S04MVQW=%E9%87%8D%E8%A6%81%E3%81%AA%E6%B3%A8%E6%84%8F" />
