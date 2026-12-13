---
title: ユーザーのプライバシーを保護するSDKメソッドの活用
metadata:
  keywords:
    - Advertisers
    - coppa
    - opt-out
    - opt out
    - consent management
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2018-08-20T11:14:36Z'
  edited_at: '2026-11-26T15:05:27Z'
  id: 360001422989
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/360001422989
---
> **At a glance:** AppsFlyer SDKが提供するメソッドを1つ、または複数組み合わせて、ユーザーのプライバシーを保護できます。

> 📘 **Note**
>
> **注意**
>
> この記事では、アプリ開発者が、アプリ所有者、アドネットワーク、ソーシャルネットワークへのユーザー関連データの共有を管理するために利用できるメソッドについてのみ説明します。**この記事は、COPPAやGDPRなどのプライバシー関連法令、または特定のプライバシー保護規制への準拠方法を案内するものではありません。**

AppsFlyer SDKには、アプリ所有者がユーザーのプライバシーを保護し、データを管理するためのメソッドが複数用意されています。この記事では、各メソッドがユーザーデータに与える影響と、アトリビューションを可能にしながらユーザーのプライバシーを保護するための使い方を説明します。

使用する方法を検討したうえで、Dev Hubの実装情報を開発担当者に共有してください。

以下で、それぞれのメソッドを説明します。

<div id="use-start-and-stop-methods" />

## startメソッドとstopメソッドの使用

SDKは、`start`メソッドが呼び出された後にのみ、インストールとアプリ内イベントをAppsFlyerに送信します。 `start`を呼び出す前に発生したイベントは、SDKから送信されません。また、`start`の呼び出し後に`stop`メソッドでSDKの動作を停止すると、それ以降のイベントは送信されません。

<div id="impact-on-attribution" />

### アトリビューションへの影響

以下の場合、アトリビューションは**行われません**。

* `start`メソッドが呼び出されていない場合。
* 開始済みのSDKを停止するために、`stop`メソッドが呼び出された場合。

<div id="common-use-cases" />

### 主な使用例

| 使用例 | 説明 |
| --- | --- |
| 起動時にデータ共有への同意を確認する場合 | 初回起動時にユーザーがデータ共有に同意した後で、`start`を呼び出します。  <br />ユーザーがデータ共有に同意しない場合は、  <br />`start`を呼び出しません。 |
| セッションごとにデータ共有への同意を確認する場合 | アプリのセッションごとに同意を確認し、その結果に応じて`start`を呼び出すかどうかを決めます。 |
| 同意済みのユーザーが、その後データ共有への同意を撤回した場合 | `stop`を呼び出し、それ以降のSDKからのイベント送信を停止します。 |

<div id="developer-reference" />

### 開発者向けリファレンス

startメソッドとstopメソッドの使い方は、以下の開発者向けリファレンスとドキュメントをご覧ください。

<Tabs>
<Tab title="Android">

[startを使用してインストールイベントのみを共有する方法](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-android#use-start-to-share-only-the-install-event)

</Tab>

<Tab title="iOS">

[startを使用してインストールイベントのみを共有する方法](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-ios#use-start-to-share-only-the-install-event)

</Tab>
</Tabs>

<div id="prevent-sharing-data-with-networks" />

## アドネットワークへのデータ共有の停止

アドネットワークやSelf-Reporting Network（SRN）との連携時に、そのパートナーとユーザーレベルの情報を共有するかどうかを選択できます。 SDKでは、`setSharingFilterForPartners`メソッドを使い、**エンドユーザーの意向に応じて**、すべてのパートナー、または一部のパートナーへのデータ共有をさらに制限できます。

このメソッドを使用すると、AppsFlyerは、除外したパートナーへのユーザーデータの共有を、ポストバック、API、ローデータレポートなど、すべての手段で停止します。

<div id="impact-on-attribution-1" />

### アトリビューションへの影響

* <strong>除外したアドネットワーク（SRN以外）</strong>からのインストールはAppsFlyerでアトリビューションされますが、そのアドネットワークには、いかなる方法でも通知されません。
* **除外したSRN**からのインストールはアトリビューションされず、そのデータは連携済みパートナーに共有されません。この制限は**アドバンスSRN**には適用されず、アトリビューションは引き続き可能です。ただし、共有フィルターにより、インストール、リエンゲージメント、アプリ内イベントはそのSRNに送信されません。

  > 📘 **Note**
  >
  > **注意**
  >
  > AppsFlyerは、データの共有先から除外されたSRNのエンゲージメントデータをアトリビューションに使用できません。


<div id="developer-reference-1" />

### 開発者向けリファレンス

サードパーティへのデータ共有を停止する方法は、以下の開発者向けリファレンスとドキュメントをご覧ください。

<Tabs>
<Tab title="Android">

[サードパーティへのデータ共有の停止](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-android#prevent-sharing-data-with-third-parties)

</Tab>

<Tab title="iOS">

[サードパーティへのデータ共有の停止](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-ios#prevent-sharing-data-with-third-parties)

</Tab>
</Tabs>

<div id="anonymize-user-information" />

## ユーザー情報の匿名化

SDKの`anonymizeUser`メソッドを使うと、ユーザーを識別できるすべての情報を除去するようAppsFlyerに指示できます。この場合、SDKはインストールとアプリ内イベントをAppsFlyerに送信し、AppsFlyer側で識別情報を以下のように削除またはハッシュ化します。

* **削除：** 個人識別子（GAID、IDFA、IDFV、CUID）
* **ハッシュ化：** AppsFlyer ID、IPアドレス

以下の画像は、匿名化（削除およびハッシュ化）後のローデータの1行を示した例です。

<Image align="center" alt="匿名化後に削除・ハッシュ化されたフィールドを示すローデータの行の例" src="https://files.readme.io/5cae15ee0e38c84b2f9876d0dca2145543e83e624933ca138017da5206e7a834-35847868223633.png" />

<div id="impact-on-attribution-2" />

### アトリビューションへの影響

`start`を呼び出す前に`anonymizeUser`を呼び出すと、アトリビューションにデバイス識別子やデバイスのIPアドレスを使用できなくなります。そのため、これらの識別子に基づく通常のアトリビューションは行われません。

ただし、デバイス識別子に依存しない以下の方法では、引き続きアトリビューションが可能です。

* <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#アトリビューション">Self-Reporting Network（SRN）によるアトリビューション</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング（PMOD）</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#install-referrer-android-only">リファラに基づくアトリビューション</Anchor>

通常の識別子を使ってインストールイベントをアトリビューションするには、**SDKがインストールイベントをAppsFlyerに送信できたことを確認してから**、`anonymizeUser`を呼び出してください。

この順序で処理すると、以下のようになります。

* インストールイベントは通常どおりアトリビューションできます。
* `anonymizeUser`の呼び出し後に発生したアプリ内イベントは、**識別子を含めずに**送信されます。

その結果、これらのアプリ内イベントは、レポートの取得方法に応じて**オーガニック**として集計されるか、**集計対象外**になります。

> 📘 **Note**
>
> **注意**
>
> 匿名化モードでは、<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#アトリビューション">SRN</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング（PMOD）</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#install-referrer-android-only">リファラに基づくアトリビューション</Anchor>がサポートされています。対象には、<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#google-play-install-referrer">Google Play Install Referrer</Anchor>、その他のストアのリファラ（<Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#referrer-implementation-thirdparty-android-app-stores">Xiaomi、Huawei、</Anchor><Anchor target="_blank" href="/marketers/ja/docs/set-up-appsflyer-preload-referrer-attribution#samsungのプリロードリファラ">Samsung</Anchor>など）、<Anchor target="_blank" href="/marketers/ja/docs/set-up-appsflyer-preload-referrer-attribution?utm_source=chatgpt.com">AppsFlyerのプリロードリファラ</Anchor>が含まれます。

<div id="developer-reference-2" />

### 開発者向けリファレンス

ユーザー情報を匿名化する方法は、以下の開発者向けリファレンスとドキュメントをご覧ください。

<Tabs>
<Tab title="Android">

[ユーザー情報の匿名化](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-android#anonymize-user-information)

</Tab>

<Tab title="iOS">

[ユーザー情報の匿名化](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-ios#anonymize-user-information)

</Tab>
</Tabs>

<div id="remove-specific-device-identifiers" />

## 特定のデバイス識別子の収集・送信の停止

特定のデバイス識別子をSDKが収集してAppsFlyerに送信しないように設定できます。 `anonymizeUser`メソッドとは異なり、個別の識別子を無効にする方法では、どの識別子を保持するかを選べます。

SDK APIには、識別子を無効にするための以下のメソッドがあります。

<div id="android-identifiers" />

### Androidの識別子

| メソッド | 無効になる識別子 |
| --- | --- |
| [`setdisableadvertisingIdentifiers`](https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setdisableadvertisingidentifiers) | <ul><li>Google広告ID（GAID）</li><li>Open Anonymous Device Identifier（OAID）</li><li>Amazon広告ID（AAID）</li></ul> |
| [`setcollectoaid`](https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setcollectoaid) | Open Anonymous Device Identifier (OAID) |

<div id="ios-identifiers" />

### iOSの識別子

| メソッド | 無効になる識別子 |
| --- | --- |
| [`disableAdvertisingIdentifier`](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#disableadvertisingidentifier) | IDFA（iOS 13以前） |
| [`disableIDFVCollection`](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#disableidfvcollection) | IDFV |

<div id="developer-reference-3" />

### 開発者向けリファレンス

特定のデバイス識別子の収集・送信を停止する方法は、以下の開発者向けリファレンスとドキュメントをご覧ください。

<Tabs>
<Tab title="Android">

[識別子の無効化](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-android#disable-ids)

</Tab>

<Tab title="iOS">

[識別子の無効化](https://dev.appsflyer.com/hc/docs/preserve-user-privacy-ios#disable-ids)

</Tab>
</Tabs>

> 📘 **Note**
>
> **AppsFlyerのプライバシーに関するお問い合わせ**
>
> お客様とAppsFlyerの間のプライバシーに関する取り決めは、[AppsFlyerのデータ処理に関する声明](https://www.appsflyer.com/legal/processing-customer-data/)に基づきます。この声明に関するご質問やデータ保護責任者へのご連絡は、[dpo@appsflyer.com](mailto:dpo@appsflyer.com)までメールでお問い合わせください。

<div data-zendesk-anchors="use-start-and-stop-methods=start%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%A8stop%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HKD1N2C8V0SP1NG8W2EJPRQZ=start%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%A8stop%E3%83%A1%E3%82%BD%E3%83%83%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8 impact-on-attribution=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF h_01HKD1N2C80QAJSNE83SD45DJA=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF common-use-cases=%E4%B8%BB%E3%81%AA%E4%BD%BF%E7%94%A8%E4%BE%8B h_01HKD1N2C8YHWYARRAGX1TD6DM=%E4%B8%BB%E3%81%AA%E4%BD%BF%E7%94%A8%E4%BE%8B developer-reference=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HKM6VNJFCW77F2268XXDF65Q=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 prevent-sharing-data-with-networks=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%B8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%85%B1%E6%9C%89%E3%81%AE%E5%81%9C%E6%AD%A2 h_01HKD1N2C8ASV10XWY33R972MC=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%B8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%85%B1%E6%9C%89%E3%81%AE%E5%81%9C%E6%AD%A2 impact-on-attribution::aa0a9f9e=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF-1 h_01HKD1N2C8RA34M4TSWYCW3A9F=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF-1 developer-reference::f2007ab7=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-1 h_01HKM6VNJFP8C7KCFSV1046H0B=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-1 anonymize-user-information=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%83%85%E5%A0%B1%E3%81%AE%E5%8C%BF%E5%90%8D%E5%8C%96 h_01HKD1N2C8CWSWK0VSXZ39MQ3D=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%83%85%E5%A0%B1%E3%81%AE%E5%8C%BF%E5%90%8D%E5%8C%96 anonymize-impact=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF-2 h_01KK93D18X4QYG87CFMZWNHSBA=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF-2 developer-reference::e4cacf1f=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-2 h_01HKM6VNJF7XPZ9ME61JG4KM9Z=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-2 remove-specific-device-identifiers=%E7%89%B9%E5%AE%9A%E3%81%AE%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E5%8F%8E%E9%9B%86%E9%80%81%E4%BF%A1%E3%81%AE%E5%81%9C%E6%AD%A2 h_01HKD1N2C8S3Y73AZ9J7JFDKQE=%E7%89%B9%E5%AE%9A%E3%81%AE%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E5%8F%8E%E9%9B%86%E9%80%81%E4%BF%A1%E3%81%AE%E5%81%9C%E6%AD%A2 android-identifiers=android%E3%81%AE%E8%AD%98%E5%88%A5%E5%AD%90 h_01HKD1N2C8HZ61XHMBC0JNTK7S=android%E3%81%AE%E8%AD%98%E5%88%A5%E5%AD%90 ios-identifiers=ios%E3%81%AE%E8%AD%98%E5%88%A5%E5%AD%90 h_01HKD1N2C8AHK4EYANG6N6ST06=ios%E3%81%AE%E8%AD%98%E5%88%A5%E5%AD%90 developer-reference::4e0971d1=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-3 h_01HKM6VNJFV0YJWV8KT23VTKKH=%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9-3" />
