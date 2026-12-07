---
title: Audiencesのユーザー識別子の共有ポリシー
metadata:
  keywords:
    - IDFA
    - Audiences
    - Advertisers
    - Premium Feature
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2020-12-23T15:39:55Z'
  edited_at: '2026-11-18T18:31:34Z'
  id: 360016791118
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/360016791118
---
> **概要：** ユーザー識別子の共有ポリシーを設定し、Audiences経由で広告パートナーに送信する識別子をアカウント単位で制御できます。

<div id="about" />

## 概要

オーディエンスを定義すると、構成ユーザーの識別子を、選択した<Anchor target="_blank" href="/marketers/ja/docs/audiences-partner-connections">広告パートナー</Anchor>に送信できます。パートナーは、これらのユーザーだけに広告を配信できます。

iOS 14.5のプライバシー要件やその他のユーザープライバシーへの配慮に対応するため、Audiencesでは以下の単位で、パートナーに送信する識別子を完全に制御できます。

* アカウント単位
* パートナー接続単位

この記事では、アカウント単位のユーザー識別子の共有ポリシーの管理方法を説明します。パートナー接続単位で共有する識別子の管理方法は、Audiencesガイドの<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#manage-connections">接続の管理</Anchor>を参照してください。

<div id="user-identifiers" />

## ユーザー識別子

パートナーに共有できる識別子を説明します。

<div id="shared-identifiers" />

<Accordion title="識別子のデフォルト設定">

Audiencesでは、デフォルトで以下の識別子をパートナーに送信するよう設定されています。

* **iOS：** IDFA（iOS 14.5以降では、ユーザーが共有を許可した場合のみ利用可能）
* **Android：** GAID

対応するパートナーには、以下の識別子も送信するよう設定できます。

* メールアドレス（ハッシュ化済み）
* 電話番号（ハッシュ化済み）
* OAIDとIMEI（Google Play以外のAndroidストアのみ）

以下の識別子は広告パートナーには送信されませんが、CRMや分析などの社内処理用に設定できます。

* CUID
* IDFV（iOSのみ）

AppsFlyerで各識別子を使用するための要件など、詳細は以下の識別子の表を参照してください。

</Accordion>

<div id="identifiers-table" />

<Accordion title="識別子一覧">

<table><thead><tr><th>識別子</th><th>OS</th><th>デフォルトで共有されるか</th><th>使用要件・<br/>注意事項<br/><br/> </th></tr></thead><tbody><tr><td>IDFA</td><td>iOS</td><td>右側の注意を<br/>参照</td><td>デフォルトでは、<a href="./audiences-user-identifier-policy#ios">ATTステータスがauthorizedまたはnot determined</a>のユーザーのみ共有 </td></tr><tr><td>GAID</td><td>Android</td><td>はい</td><td>なし</td></tr><tr><td>OAID</td><td>Android<br/>（Google Play以外）</td><td>いいえ</td><td> AppsFlyer SDKで<a href="./android-oaid-implementation-in-the-sdk" target="_blank">設定が必要</a> </td></tr><tr><td>IMEI</td><td>Android<br/>（Google Play以外）</td><td>いいえ</td><td> AppsFlyer SDKで<a href="./android-oaid-implementation-in-the-sdk" target="_blank">設定が必要</a> </td></tr><tr><td>CUID</td><td>iOS<br/>Android</td><td>いいえ</td><td><ul><li>広告主が生成し、AppsFlyerのAPIまたはSDKで<a href="./customer-user-id-field-cuid" target="_blank">AppsFlyerに送信</a> </li><li>広告パートナーには共有されませんが、社内用途に活用できます。</li><li> <a href="https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm">追加識別子の利用規約</a>が適用されます。 </li></ul></td></tr><tr><td>IDFV</td><td>iOS</td><td>いいえ</td><td><ul><li>広告パートナーには共有されませんが、社内用途に活用できます。</li><li> <a href="https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm">追加識別子の利用規約</a>が適用されます。 </li></ul></td></tr><tr><td>メールアドレス（ハッシュ化済み）</td><td>iOS<br/>Android</td><td>いいえ</td><td rowspan="2"><ul><li> AppsFlyer SDKまたはS2S-mobile APIで<a href="./audiences-configure-additional-identifiers-for-partner-audience-creation" target="_blank">設定が必要</a> </li><li>SHA256でハッシュ化する必要があります。</li><li> <a href="https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm">追加識別子の利用規約</a>が適用されます。 </li></ul></td></tr><tr><td>電話番号（ハッシュ化済み）</td><td>iOS<br/>Android</td><td>いいえ</td></tr></tbody></table>

</Accordion>

<div id="setting-account-level-user-identifier-policy" />

## アカウント単位のユーザー識別子の共有ポリシーの設定

ユーザー識別子の共有ポリシーを設定できるのは、管理者のみです。

**以下の手順でポリシーを設定・変更します。**

1. AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。
2. 右上の設定アイコン（歯車）をクリックします。
3. ［**ユーザー識別子の共有ポリシー**］ウィンドウで、自社のプライバシーポリシーに従って設定を選択します。
   * IDFA、GAID、OAID以外の識別子の送信を有効にするには、先に[追加識別子の利用規約](https://drive.google.com/uc?export=download&id=1zhgHG6aFOxTO51PVbAN3Rseymd2im_Cm)を確認し、同意する必要があります。
   * 既存のパートナー接続でアップロードしている識別子を許可しない設定に変えると、アップロードを停止するか確認を求められます。
4. ［**保存**］をクリックします。

<div id="privacy-regulations" />

## プライバシー規制

ユーザー識別子の共有に影響するプライバシー規制を説明します。

<div id="ios" />

<Accordion title="iOS">

iOS 14.5以降、すべてのアプリは、広告目的でのデバイスのIDFAの共有を許可・拒否する選択肢をユーザーに提示する必要があります（App Tracking Transparency）。この選択肢（ATTの同意ダイアログ）をユーザーが確認し、回答したかどうかによって、<Anchor target="_blank" href="/marketers/ja/docs/att-implications-ios-14-and-deprecation-of-lat">ATTステータス</Anchor>が決まります。

AudiencesでのiOSの識別子の共有設定は、ユーザーの最新のATTステータスに基づきます。共有設定には、以下の選択肢があります。

| 共有ポリシーの選択肢 | 対応するATTステータス |
| --- | --- |
| アップロードしない | この識別子はパートナーにアップロードされません。 |
| ATTステータスがauthorizedのみ | 最新のATTステータスが**authorized**または**af\_authorized**の場合にアップロードします。 |
| ATTステータスがauthorizedまたはnot determined | 最新のATTステータスが**authorized**、**af\_authorized**、**not\_determined**、**af\_unavailable**のいずれかの場合にアップロードします。  <br />  <br />*AppleによるiOS 14.5のリリース以降、IDFAのデフォルト設定です。* |
| 常にアップロード | ATTステータスにかかわらずアップロードします。アプリの利用規約に従っていることを確認してください。  <br />  <br />*IDFAでは選択できません。* |

**注意：** Audiencesは、新規ユーザーがATTの同意ダイアログを確認して回答するまで、ATTステータスを**not determined**として扱います。

ATTステータスの詳しい定義は、以下を参照してください。

* <Anchor target="_blank" href="https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/">AppleのATTステータスの定義</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/att-implications-ios-14-and-deprecation-of-lat#attの値">AppsFlyerのATTステータスの定義</Anchor>（af\_authorized、af\_unavailable）

また、欧州経済領域（EEA）のすべてのユーザーは、Googleによる[デジタル市場法（DMA）](/docs/audiences-user-identifier-policy#eu-digital-markets-act)への対応の対象です。

</Accordion>

<div id="android" />

<Accordion title="Android">

欧州経済領域（EEA）のAndroidユーザーは、Googleによる[デジタル市場法（DMA）](/docs/audiences-user-identifier-policy#eu-digital-markets-act)への対応の対象です。

</Accordion>

<div id="eu-digital-markets-act" />

<Accordion title="EUデジタル市場法">

Googleは、2024年3月6日のデジタル市場法（DMA）への対応に伴い、EUユーザーの同意ポリシーを更新しています。 AppsFlyerはGoogleのアプリアトリビューションパートナーとして、広告主がGoogle Adsのマーケティングチャネルの価値を最大限活用できるようにしつつ、Googleのポリシー要件に対応するための変更を行います。<Anchor target="_blank" href="https://www.appsflyer.com/hubs/dma/">詳細はこちら</Anchor>

**Audiencesへの影響は、以下のとおりです。**

* **新しいAppsFlyer SDK**  
  最新のAppsFlyer SDKは、ユーザーデータをGoogleに共有できるよう、アプリ所有者から<Anchor target="_blank" href="https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:European_Economic_Area_(EEA)">欧州経済領域（EEA）</Anchor>のユーザーの同意情報を収集します。 AppsFlyerで作成したカスタムオーディエンスやおすすめオーディエンスでは、SDKが収集した同意情報が自動的にAudiencesに共有され、さらにGoogleに共有されます。最新のSDKに更新すると、この処理は自動で行われます。
* **Googleに接続したオーディエンス**
  * **同意あり**：情報をGoogleに共有することに同意したEEAユーザーのデバイスを、AppsFlyerが送信します。
  * **同意なし**：共有を拒否したEEAユーザーのデバイスは、AppsFlyerから送信しません。
  * **同意不明**：共有に同意も拒否もしていないEEAユーザーのデバイスを、「Unspecified」として送信します。 Google側では、これらのデバイスはオーディエンスに含まれない可能性が高くなります。  

    詳細は、Googleの<Anchor target="_blank" href="https://support.google.com/google-ads/answer/14310715">よくある質問</Anchor>を参照してください。
* **既存のオーディエンス**  
  2024年3月6日より前にGoogleのオーディエンスに含まれていたデバイスには影響せず、引き続きオーディエンスに含まれます。新しいオーディエンス、または既存のオーディエンスに追加する新しいEEAのデバイスのみ、同意情報を含めてGoogleにアップロードされます。
* **オーディエンスのアップロードサイズ**  
  同意・拒否したユーザー数によって、推定サイズと実際のアップロードサイズに影響する場合があります。
* #### <span id="importing-audiences"></span>**オーディエンスのインポート**

  * **標準オーディエンスのインポート**：AppsFlyer SDKで収集した同意データを追加し、同意のないデバイスや同意不明のデバイスを削除してから、Googleに送信します。
  * **インポートしたままのオーディエンスのインポート**：<Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems#import-a-csv-file">CSV</Anchor>または<Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems#use-the-import-audience-api">API</Anchor>でインポートする際、同意に関するフィールドを2つ追加する必要があります。追加するフィールドは、以下のとおりです。

| AppsFlyerのフィールド（1） | Googleのフィールド（2） | 値 | 項目の意味 |
| --- | --- | --- | --- |
| <span id="ad_personalization"></span>ad\_personalization\_enabled | ad\_personalization | true/false | パーソナライズ広告へのデータ使用について、ユーザーがGoogleに同意したか。 |
| <span id="ad_user_data"></span>ad\_user\_data\_enabled | ad\_user\_data | true/false | ユーザーデータのGoogleへの送信について、ユーザーが同意したか。 |

同意フィールドに値がない場合は、「Unspecified」としてGoogleに送信されます。

<div id="note" />

> 📘 **注意**
>
> Googleによるデジタル市場法（DMA）への対応は、AndroidとiOSの両方に適用されます。

</Accordion>

<div data-zendesk-anchors="background=%E6%A6%82%E8%A6%81 h_01HKA2FS9VBCSV8FP8FH79H4R0=%E6%A6%82%E8%A6%81 user-identifiers=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90 h_01HKA2FS9VSVJD54R14GC7G0P4=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90 h_01HNZH99Z8NA9607VHSYH5XVW0=shared-identifiers h_01HKA2FS9V1KBK9BJAJ63FP6CV=identifiers-table setting-accountlevel-user-identifier-policy=%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E5%8D%98%E4%BD%8D%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E5%85%B1%E6%9C%89%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKA2FS9WNGGRP3NX5NKV15SK=%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E5%8D%98%E4%BD%8D%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E5%85%B1%E6%9C%89%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A user-identifier-policy-options=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E8%A6%8F%E5%88%B6 h_01HKA2FS9W5NSKKRK2VCZARG15=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E8%A6%8F%E5%88%B6 h_01HNZJ1ET6F87AHHVQK17QHZDD=ios h_01HNZJ1ET67JQQCPYSM3H6Y9VW=android h_01HNZN8MWETDCMGWKJ0MMM8JK4=eu-digital-markets-act importing-audiences=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88 h_01HPGV1GYT8DW0GYWTC031TNVH=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88 h_01HNZEAJT00KKEBDPR7FD0TJNR=%E6%B3%A8%E6%84%8F" />
