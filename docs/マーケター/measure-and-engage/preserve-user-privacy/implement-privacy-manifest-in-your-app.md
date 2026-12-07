---
title: アプリへのプライバシーマニフェストの組み込み
metadata:
  keywords:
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
  created_at: '2024-01-15T10:17:30Z'
  edited_at: '2026-11-26T15:05:33Z'
  id: 21677433322641
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/21677433322641
---
> **概要：** AppleはWWDC23で、新たにプライバシーマニフェストを発表しました。プライバシーマニフェストを利用すると、アプリ開発者は、アプリのプライバシーに関する取り組みをより正確に説明できます。 AppsFlyerは、AppsFlyer SDK用のプライバシーマニフェストを作成しています。以下でその内容を説明します。

<div id="background" />

## 背景

プライバシーマニフェストには、アプリが独自に収集するデータに加え、アプリ内で使用するサードパーティSDKなどの外部コンポーネントを通じて収集するデータの種類も記録できます。この情報は、ユーザーに表示するプライバシーラベルなどを通じて、アプリのプライバシーに関する取り組みを正確に説明するうえで役立ちます。

アプリ開発者は、サードパーティSDKが収集するデータや、各SDKがデータを使用する目的を把握できていないことが少なくありません。プライバシーマニフェストにより、サードパーティSDKはこうした情報をアプリ開発者に簡単に伝えられるため、正確なプライバシーラベルの作成に役立ちます。

<div id="what-are-nutrition-labels" />

### プライバシーラベルとは？

プライバシーラベルは、アプリのプライバシーに関する取り組みを、読みやすく分かりやすい形式で示すものです。エンドユーザーは、アプリがどのデータを、何の目的で収集しているかを、より明確に把握できます。プライバシーラベルの詳細は、<Anchor target="_blank" href="/marketers/ja/docs/preparing-for-the-app-store-review-nutrition-labels">こちら</Anchor>をご覧ください。

<div id="what-is-in-the-appsflyer-privacy-manifest" />

## AppsFlyerのプライバシーマニフェストに含まれる内容

<div id="important" />

> 🚧 **重要**
>
> AppsFlyer SDKに関する情報に加え、自社のアプリや他のSDKによるデータ収集、使用理由の申告が必要なAPIの使用、およびデータの使用状況を確認し、プライバシーラベルで申告する必要があります。

AppsFlyer SDK 6.14.0には、AppsFlyerのプライバシーマニフェストが含まれています。内容は以下のとおりです。

* [データの使用](#データの使用)
* [使用理由の申告が必要なAPI（Required Reason APIs）](#使用理由の申告が必要なapi)
* [トラッキングドメイン](#トラッキングドメイン)

<div id="data-usage" />

### データの使用

Appleは、アプリとSDKの開発者に、アプリやサードパーティSDKが収集するデータの種類と、その収集理由を記録するよう求めています。

アプリ開発者は、その情報をもとに、収集するデータの内容をまとめたプライバシーレポートをXcodeで作成できます。

AppsFlyer SDKが収集し、プライバシーマニフェストに記載されているデータの種類は、以下のとおりです。

<div id="note" />

> 📘 **注意**
>
> 以下は、AppsFlyerをデフォルト設定で使用することを前提としています。アプリ開発者の責任で、AppsFlyer SDKの実際の設定や利用方法に合わせて、自社のマニフェストを調整してください。

| 名前 | NSPrivacyCollectedDataType | NSPrivacyCollectedDataTypeLinked | NSPrivacyCollectedDataTypeTracking | NSPrivacyCollectedDataTypePurposes |
| --- | --- | --- | --- | --- |
| デバイスID（IDFA、IDFV） | NSPrivacyCollectedDataTypeDeviceID | はい | はい | NSPrivacyCollectedDataTypePurposeThirdPartyAdvertising |
| サービスの操作（起動） | NSPrivacyCollectedDataTypeProductInteraction | いいえ | いいえ | NSPrivacyCollectedDataTypePurposeAnalytics |

<div id="required-reason-apis" />

### 使用理由の申告が必要なAPI

Appleは、使用理由の申告が必要なAPIの一覧を公開しています。これらのAPIを使用するアプリやSDKでは、プライバシーマニフェストのRequired Reason APIセクションに詳細を記載する必要があります。これらのAPIは、<Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api?language=objc">Appleが示す分類</Anchor>に従い、機能や提供する情報に応じてカテゴリに分けられています。 AppsFlyer SDK 6.14.0のプライバシーマニフェストに含まれるAPIは、以下のとおりです。

* <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278393">ファイルのタイムスタンプに関するAPI</Anchor>
* <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278401">ユーザーデフォルトに関するAPI</Anchor>

これらのAPIの使用状況を明らかにするため、アプリ開発者は、APIのカテゴリと使用理由を申告する必要があります。 AppsFlyerで使用するAPIと、その用途を以下に示します。

<div id="sdk-version-6140-and-above" />

<Accordion title="SDK 6.14.0以降">

| APIカテゴリ | APIカテゴリの種類 | 使用理由 | 補足 |
| --- | --- | --- | --- |
| <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278393">ファイルのタイムスタンプに関するAPI</Anchor> | NSPrivacyAccessedAPICategoryFileTimestamp | C617.1 | SDKは、<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=objc">NSFileCreationDate</Anchor>と<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilemodificationdate?language=objc">NSFileModificationDate</Anchor>のAPIを使用して、アプリのインストール日と更新日を取得します。 |
| <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278401">ユーザーデフォルトに関するAPI</Anchor> | NSPrivacyAccessedAPICategoryUserDefaults | CA92.1 | SDKは、動作に必要なデータを保存します。たとえば、アプリの起動回数の記録などが該当します。 |

</Accordion>

<div id="sdk-versions-6130-and-earlier" />

<Accordion title="SDK 6.13.x以前">

| APIカテゴリ | APIカテゴリの種類 | 使用理由 | 補足 |
| --- | --- | --- | --- |
| <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278393">ファイルのタイムスタンプに関するAPI</Anchor> | NSPrivacyAccessedAPICategoryFileTimestamp | C617.1 | SDKは、<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=objc">NSFileCreationDate</Anchor>と<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilemodificationdate?language=objc">NSFileModificationDate</Anchor>のAPIを使用して、アプリのインストール日と更新日を取得します。 |
| <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278394">システムの起動時刻に関するAPI</Anchor> | NSPrivacyAccessedAPICategorySystemBootTime | 35F9.1 | SDKのパフォーマンスの計測（リクエストの実行にかかった時間など） |
| <Anchor target="_blank" href="https://developer.apple.com/documentation/bundleresources/privacy_manifest_files/describing_use_of_required_reason_api#4278401">ユーザーデフォルトに関するAPI</Anchor> | NSPrivacyAccessedAPICategoryUserDefaults | CA92.1 | SDKは、動作に必要なデータを保存します。たとえば、アプリの起動回数の記録などが該当します。 |

以下のコードには、上記の使用理由が含まれています。コピーしてPrivacyInfo.xcprivacyファイル内に貼り付けて利用できます。

```xml
<key>NSPrivacyAccessedAPITypes</key>
<array>
    <dict>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
            <string>CA92.1</string>
        </array>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategoryUserDefaults</string>
    </dict>
    <dict>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
            <string>C617.1</string>
        </array>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategoryFileTimestamp</string>
    </dict>
    <dict>
        <key>NSPrivacyAccessedAPITypeReasons</key>
        <array>
            <string>35F9.1</string>
        </array>
        <key>NSPrivacyAccessedAPIType</key>
        <string>NSPrivacyAccessedAPICategorySystemBootTime</string>
    </dict>
</array>
```

</Accordion>

<div id="tracking-domains" />

### トラッキングドメイン

アプリやサードパーティSDKで使用するトラッキングドメインは、すべてプライバシーマニフェストに記録する必要があります。ユーザーがApp Tracking Transparency（ATT）で許可しない場合、iOSはそのドメインへのすべての送信トラフィックをブロックします。 AppsFlyer SDKは、サーバーにリクエストを送信する前に必ずユーザーのATTステータスを確認し、同意の有無に応じてリクエストを実行します。

<div id="faq" />

## よくある質問

<div id="do-i-have-to-update-my-appsflyer-sdk" />

<Accordion title="AppsFlyerに、プライバシーマニフェストに対応したSDKはありますか？">

はい。SDK 6.14.0以降で、プライバシーマニフェストに完全に対応しています。

</Accordion>

<div id="do-i-have-to-report-my-own-data-collection" />

<Accordion title="自社で行っているデータ収集についても申告が必要ですか？">

はい。AppsFlyerや他のSDKに関する情報に加えて、自社によるデータの収集と使用状況を確認し、プライバシーラベルで申告する必要があります。AppsFlyer SDKのデフォルト設定を変更している場合（アプリ内イベントの計測など）は、その変更内容も含めてください。

</Accordion>

<div data-zendesk-anchors="background=%E8%83%8C%E6%99%AF h_01HCY4D9EKHYB5B3YNWRCB53F4=%E8%83%8C%E6%99%AF what-are-nutrition-labels=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A9%E3%83%99%E3%83%AB%E3%81%A8%E3%81%AF h_01HCY4ZASEAR69RT3YMHMSE4NP=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A9%E3%83%99%E3%83%AB%E3%81%A8%E3%81%AF what-to-consider-when-getting-your-app-ready-to-ios17=appsflyer%E3%81%AE%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%9E%E3%83%8B%E3%83%95%E3%82%A7%E3%82%B9%E3%83%88%E3%81%AB%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E5%86%85%E5%AE%B9 h_01HCY4D9EKTKB50BSZD7RBMMYB=appsflyer%E3%81%AE%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%9E%E3%83%8B%E3%83%95%E3%82%A7%E3%82%B9%E3%83%88%E3%81%AB%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E5%86%85%E5%AE%B9 h_01HQ5C9WGW669HBWSG4WQMJTGP=%E9%87%8D%E8%A6%81 data-usage=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HQ03P71BG159MCE3VQY4GTMH=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HT9QHRQSKDQ8GR17N7X5QB8N=%E6%B3%A8%E6%84%8F required-reason-apis=%E4%BD%BF%E7%94%A8%E7%90%86%E7%94%B1%E3%81%AE%E7%94%B3%E5%91%8A%E3%81%8C%E5%BF%85%E8%A6%81%E3%81%AAapi h_01HQ03NV880VHFTXQDE8R6ZRZH=%E4%BD%BF%E7%94%A8%E7%90%86%E7%94%B1%E3%81%AE%E7%94%B3%E5%91%8A%E3%81%8C%E5%BF%85%E8%A6%81%E3%81%AAapi h_01HSZSWW6Y91BTY1GNXMMVJCEQ=sdk-version-6140-and-above h_01HT9QVD9KZVN7RXWP03XCH8JZ=sdk-versions-6130-and-earlier required-reasons-api=%E3%83%88%E3%83%A9%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3 h_01HQ03NV88SJPYKBM66S7X6GP8=%E3%83%88%E3%83%A9%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3 faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F 01HQQXSN96D4QTTYHG8CBE8695=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HCY5XRA96XAYYGB4XCZ8EXXG=do-i-have-to-update-my-appsflyer-sdk h_01HDDQV25KC9XWF7CJ7QBH4XW2=do-i-have-to-report-my-own-data-collection" />
