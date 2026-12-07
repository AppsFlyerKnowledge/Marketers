---
title: App Store審査への準備｜プライバシーラベル
metadata:
  keywords:
    - iOS
    - iTunes
    - Apple
    - IDFA
    - Guidelines
    - IFA
    - Ad Tracking
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2014-04-12T13:28:26Z'
  edited_at: '2026-11-26T15:05:36Z'
  id: 207032086
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/207032086
---
> **概要**：iOS 14以降、アプリ開発者は、App Storeにアプリを提出する際、プライバシーに関する取り組みの情報を提供する必要があります。 App Storeでは、その取り組みが*プライバシーラベルとして公開されます。*

<strong>法務担当者からのご案内：</strong><em>ここに記載する内容は、法的助言ではありません。情報提供と利便性のために掲載しています。 Appleのポリシーが自社にどのように適用されるかを、法務担当者やその他の専門家と十分に確認してください。</em>

<div id="nutrition-labels-and-the-app-store-review" />

## プライバシーラベルとApp Store審査

* アプリ開発者は、プライバシーラベルを作成するため、App Store Connectにアプリを提出する際に、以下の項目を含む質問票に回答する必要があります。
  * 収集するデータの種類
  * [データを収集する目的](/docs/preparing-for-the-app-store-review-nutrition-labels#データの使用目的)
  * [データがユーザー本人に関連付けられるかどうか](/docs/preparing-for-the-app-store-review-nutrition-labels#ユーザー本人に関連付けられるデータ)
  * データをトラッキングに使用するかどうか（アプリに組み込まれたサードパーティサービスやSDKによる使用も含む）
* アプリ開発者は、以下の点にご留意ください。
  * AppsFlyerの実装方法や設定、収集するデータとその使用方法は、すべてアプリ開発者側で管理できます。
  * AppsFlyerの設定方法や、収集対象として選択したデータ項目によって、質問票への回答は大きく異なる場合があります。
* AppsFlyerによるAppleのポリシーの解釈では、AppsFlyerは*トラッキングを行いません*。ただし、アプリ開発者は、実際の利用方法とパートナー連携に沿って質問票に回答する必要があります。
* 収集したデータをトラッキングに使用する場合は、ATTの許可ダイアログを実装する必要があります。
* 以下は、AppsFlyerをデフォルト設定で使用することを前提としています。アプリ開発者の責任で、実際の設定や利用方法に合わせて回答を調整してください。

<div id="data-types-collected" />

#### 収集するデータの種類

| **データの種類** | **AppsFlyerによるデータ収集** | **補足** |
| --- | --- | --- |
| **連絡先情報**<ul><li>氏名</li><li>メールアドレス（ハッシュ化したものを含む）</li><li>電話番号（ハッシュ化したものを含む）</li><li>住所</li><li>ユーザーのその他の連絡先情報</li></ul> | いいえ | 連絡先情報は収集しないでください。ただし、ハッシュ化したメールアドレスや電話番号を送信するようにアプリを設定している場合は、その内容に合わせてApp Storeの質問票に回答してください。 |
| **フィットネス** | いいえ | 収集しないでください。 |
| **財務情報**<ul><li>支払い情報</li><li>信用情報</li><li>その他の財務情報</li></ul> | いいえ | 収集しないでください。 |
| **位置情報**<ul><li>正確な位置情報</li><li>おおよその位置情報</li></ul> | 補足を参照 | <ul><li>正確な位置情報：収集しません。</li><li>おおよその位置情報：収集します。収集したIPアドレスから、おおよその地理的位置を特定します。</li></ul> |
| **機密情報** | いいえ | 収集しないでください。 |
| **連絡先** | いいえ | 収集しないでください。 |
| **ユーザーコンテンツ**<ul><li>メールまたはテキストメッセージ</li><li>写真・動画</li><li>音声データ</li></ul> | いいえ | 収集しないでください。 |
| **閲覧履歴** | いいえ | 収集しないでください。 |
| **検索履歴** | いいえ | 収集しないでください。 |
| **識別子**<ul><li>ユーザーID</li><li>デバイスID（IDFA）</li></ul> | 任意 | <ul><li>ユーザーID：アプリ開発者がユーザーID（CUID）を設定して送信できます。</li><li>デバイスID：広告ID（IDFA）は、取得可能な場合にのみ収集されます。</li></ul> |
| **購入**<ul><li>購入履歴</li></ul> | 任意 | アプリ開発者は、計測するアプリ内購入イベントを選択して設定できます。 |
| **使用状況データ**<ul><li>サービスの操作</li><li>広告データ</li><li>その他の使用状況データ</li></ul> | <ul><li>はい</li><li>任意</li><li>いいえ</li></ul> | <ul><li>サービスの操作：アプリの起動と、アプリ開発者が設定したその他のユーザー操作が計測されます。</li><li>広告データ：アプリ開発者がAppsFlyerの広告収益モジュールを使用している場合に受信します。</li></ul> |
| **診断データ**<ul><li>クラッシュデータ</li><li>パフォーマンスデータ</li><li>その他の診断データ</li></ul> | <ul><li>いいえ</li><li>はい</li><li>いいえ</li></ul> | 不正検出のために、起動時間やバッテリー残量を受信する場合があります。 |
| **その他のデータ**<ul><li>その他のデータの種類</li><li>IDFV</li></ul> | はい | <ul><li>AppsFlyerは、デバイスの技術情報（OS、デバイスの種類、言語、画面サイズなど）や、ネットワーク情報（IPアドレス、HTTPユーザーエージェントなど）を受信します。</li><li>AppsFlyerは、アプリのインストールごとに、AF IDと呼ばれるインストールIDを付与します。</li><li>IDFVは収集されます。</li></ul> |

<div id="data-use-purposes" />

### データの使用目的

Appleは、アプリ開発者が選択するデータの使用目的を、以下の表のように定めています。実際の利用方法に合わせて、データの種類ごとに該当する使用目的を選択してください。

| データの使用目的 | AppsFlyerのデータの使用方法に応じた選択 |
| --- | --- |
| サードパーティ広告 | アプリ内にサードパーティの広告を表示するために、その種類のデータをサードパーティと共有する場合に選択します。 |
| デベロッパーの広告またはマーケティング | アプリ内で自社広告を表示するため（自社広告の表示を目的としたサードパーティへの共有を含む）、またはその他のマーケティング目的で使用する場合に選択します。 |
| 分析 | はい |
| サービスのパーソナライズ | サービスや商品のパーソナライズにデータを使用する場合に選択します。 |
| アプリの機能 | はい |
| その他の目的 | 上記以外の目的でデータを使用する場合に選択します。 |

<div id="data-linked-to-an-identity" />

### ユーザー本人に関連付けられるデータ

AppsFlyerを通じて収集されるデータは、通常、取得可能なデバイスIDや、設定されている場合は顧客が発行するIDなどの識別子に関連付けられます。

そのため、データがユーザー本人に関連付けられるかどうかという質問には、［**はい**］を選択してください。

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="https://www.appsflyer.com/services-privacy-policy/">AppsFlyerサービスプライバシーポリシー</Anchor>：AppsFlyerによるデータの取り扱いと使用について。
> * <Anchor target="_blank" href="https://developer.apple.com/app-store/app-privacy-details/">AppleによるApp Storeでのアプリのプライバシー情報</Anchor>。

<div data-zendesk-anchors="nutrition-labels-and-the-app-store-review=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A9%E3%83%99%E3%83%AB%E3%81%A8app-store%E5%AF%A9%E6%9F%BB h_01HE7T7J409620K5KX5XKPEQVZ=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A9%E3%83%99%E3%83%AB%E3%81%A8app-store%E5%AF%A9%E6%9F%BB data-types-collected=%E5%8F%8E%E9%9B%86%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HE7T7J4004XVJTMF6S964DVB=%E5%8F%8E%E9%9B%86%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A8%AE%E9%A1%9E data-use-purposes=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E7%9B%AE%E7%9A%84 h_01HE7T7J4098NNW8D0BCD3EFBJ=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8%E7%9B%AE%E7%9A%84 data-linked-to-an-identity=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%9C%AC%E4%BA%BA%E3%81%AB%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91%E3%82%89%E3%82%8C%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HE7T7J41BJG9GTBWMVKG7031=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%9C%AC%E4%BA%BA%E3%81%AB%E9%96%A2%E9%80%A3%E4%BB%98%E3%81%91%E3%82%89%E3%82%8C%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HE7TES34MEF1XR4B6BDEMJW4=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
