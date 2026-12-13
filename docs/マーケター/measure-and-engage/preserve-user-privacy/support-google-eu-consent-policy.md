---
title: GoogleのEUユーザーの同意ポリシーへの対応
metadata:
  keywords:
    - Agencies
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2024-02-07T07:28:17Z'
  edited_at: '2026-11-26T15:05:42Z'
  id: 22310731147153
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/22310731147153
---
> **概要：** AppsFlyerは、マーケターによるデジタル市場法（DMA）への対応と、Googleでの広告効果の向上を支援しています。 DMAへの対応と広告効果の最適化に関する、よくある質問への回答をまとめています。

<div id="overview" />

## 概要

Googleは、<Anchor target="_blank" href="https://commission.europa.eu/strategy-and-policy/priorities-2019-2024/europe-fit-digital-age/digital-markets-act-ensuring-fair-and-open-digital-markets_en">デジタル市場法</Anchor>（DMA）の施行に向けて、<Anchor target="_blank" href="https://www.google.com/about/company/user-consent-policy/?sjid=15416941068016224808-NA">EUユーザーの同意ポリシー</Anchor>を更新しています。 AppsFlyerは、Googleの<Anchor target="_blank" href="https://ads.google.com/lp/appcampaigns/attribution/">App Attribution Partner</Anchor>としてポリシーの変更に対応し、広告主がGoogleでの広告効果を最大限に高められるよう支援しています。更新されたポリシーは、2024年3月6日から適用されています。

<div id="relevant-integrations-and-continued-use-of-google-features" />

## 対象となる連携とGoogleの機能の継続利用

<div id="which-integrations-are-involved" />

<Accordion title="どの連携が対象ですか？">

Googleの新しいEUユーザーの同意ポリシーの対象となる連携は、以下のとおりです。

* Google Ads（`googleadwords_int`）
* GMP DV360（`dv360_int`）

これらの連携の対象となるアプリのエンドユーザーが欧州経済領域（EEA）に居住している場合は、Googleの新しいEUユーザーの同意ポリシーに従うために必要な対応を行ってください。

<div id="note" />

> 📘 **注意**
>
> ［旧］Google Marketing Platform DV360/CM連携（`doubleclick_int`）は廃止予定であり、Googleの新しいEUユーザーの同意ポリシーには対応しません。この連携を使用している場合は、<Anchor target="_blank" href="/marketers/ja/docs/bulletin-google-marketing-platform-gmp-integration-transition">新しいDV360連携（dv360\_int）への移行</Anchor>を推奨します。

</Accordion>

<div id="what-must-i-do-to-continue-using-googles-features" />

<Accordion title="Googleの機能を引き続き利用するために必要な対応">

Google AdsやGMP DV360の計測、広告のパーソナライズ、リマーケティングに関する機能を引き続き利用するには、EEAのエンドユーザーから同意を取得する必要があります。

</Accordion>

<div id="updating-the-appsflyer-sdk" />

## AppsFlyer SDKの更新

<div id="what-steps-do-i-need-to-take-to-update-the-appsflyer-sdk" />

<Accordion title="AppsFlyer SDKを通じて同意データを送信するための実装手順">

AppsFlyer SDK（Android：v6.13.0以降、iOS：v6.13.1以降）は、Googleの要件を満たすために必要な同意データを、各イベントに含めて送信できます。

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/sdk-installation">SDKを最新版に更新</Anchor>してください（Android：v6.13.0以降、iOS：v6.13.1以降）。 AndroidアプリとiOSアプリが対象です。
* SDKを更新したら、<Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#send-consent-for-dma-compliance">こちら</Anchor>でDMAに対応するための実装手順をご確認ください。

</Accordion>

<div id="sending-consent-data" />

## 同意データの送信

<div id="how-do-i-send-consent-data-to-appsflyer" />

<Accordion title="AppsFlyerへの同意データの送信">

必要な同意データをAppsFlyerに送信する方法は、以下の2つです。

* [**SDK**](#appsflyer-sdkの更新)**またはS2S（サーバー間）APIを通じた直接送信：** SDKを使用して、同意データをAppsFlyerに直接送信できます。 AndroidアプリとiOSアプリが対象です。
* **TCF文字列を通じた送信：** 同意管理プラットフォーム（CMP）を使用中、または使用予定の場合、IAB（Interactive Advertising Bureau）の標準であるTransparency and Consent Framework（TCF）の文字列（TCF V2.2/2.3）を通じて、データフィールドを送信できます。同意済みベンダーの一覧に、GoogleのベンダーID（755）を必ず含めてください。

AppsFlyerを介して、これらの同意シグナルをGoogleに送信できます。ただし、AppsFlyerはエンドユーザーの同意の取得、変更、管理を行わないことにご注意ください。 Googleを利用するマーケターには、必要な同意項目を取得する責任があります。

AppsFlyerに同意データを送信する方法は、<Anchor target="_blank" href="https://appsflyer.wistia.com/medias/0tnlyre8ai">こちらの動画</Anchor>をご覧ください。

</Accordion>

<div id="which-consent-values-does-appsflyer-send-to-google" />

<Accordion title="AppsFlyerからGoogleに送信される同意の値">

対象のAppsFlyer連携（`googleadwords_int`、`dv360_int`）では、以下のフィールドを使用してエンドユーザーの同意の値をGoogleに送信します。

| AppsFlyerのフィールド | Googleのフィールド（1） | 値 | フィールドの説明 |
| --- | --- | --- | --- |
| <span id="gdpr_applies"></span>gdpr\_applies | eea | true/false (2) | このユーザーにDMAが適用されるかどうか。 |
| <span id="ad_personalization"></span>ad\_personalization\_enabled | ad\_personalization | true/false | パーソナライズド広告のためにGoogleがデータを使用することに、ユーザーが同意したかどうか。 |
| <span id="ad_user_data"></span>ad\_user\_data\_enabled | ad\_user\_data | true/false | 自分のデータをGoogleに送信することに、ユーザーが同意したかどうか。 |

1. <Anchor target="_blank" href="https://support.google.com/tagmanager/answer/13802165?hl=en">Googleによる各フィールドの定義</Anchor>をご覧ください。
2. DMAが適用されないユーザーについては、`gdpr_applies=false`以外の同意フィールドを送信しないことをAppsFlyerは推奨しています。

</Accordion>

<div id="sending-consent-datafaq" />

### 同意データの送信｜よくある質問

<div id="do-i-have-control-over-consent-data-for-nonue-users" />

<Accordion title="Googleに同意データを送信しないようにできますか？">

AppsFlyerでは、エンドユーザーにDMAの要件が適用されないと判断した広告主（ユーザーがEU域外にいる場合など）が、Googleへの同意データの送信を停止できます。対象の連携ページで、切り替えスイッチを有効にすると設定できます。

<div id="important" />

> 🚧 **重要**
>
> この設定を使用する前に、自社のポリシーに沿っていることを確認するため、法務・プライバシー担当部門の承認を得ることを推奨します。用語の定義は、Googleの<Anchor target="_blank" href="https://support.google.com/tagmanager/answer/13802165?hl=en">同意モードに関する記事</Anchor>をご覧ください。

**Googleへの同意データの共有を停止する手順：**

1. AppsFlyerのサイドメニューから、［**連携**］>［**連携中のパートナー**］を選択します。
2. パートナーを検索し、［**連携を管理**］をクリックします。
3. 連携設定タブで、［**EU域外のユーザー**］を有効にします。

<Image align="center" alt="連携設定タブにある［EU域外のユーザー］の切り替えスイッチ" src="https://files.readme.io/fb141c0bd8885facd6574f3e73c5ec8ae8beb596de7fdf3dd8aed9d4e82686dd-22352319155985.png" width="595px" />

</Accordion>

<div id="is-consent-needed-for-mobile-web-events" />

<Accordion title="モバイルWebのイベントにも同意が必要ですか？">

現時点でGoogleに共有されるのはモバイルアプリのイベントのみのため、WebイベントについてAppsFlyerに同意情報を共有する必要はありません。ユーザーがWebからアプリに移動した場合は、その後アプリ内で同意を取得します。

</Accordion>

<div id="which-countries-does-googles-eu-consent-policy-cover" />

<Accordion title="GoogleのDMAに関する同意要件は、どの国に適用されますか？">

デジタル市場法（DMA）は、EUおよびEEA（欧州経済領域）内のユーザーに適用され、<Anchor target="_blank" href="https://www.gov.uk/eu-eea">こちらの地域</Anchor>が対象となります。**英国とスイス**はEU加盟国ではありませんが、Googleは独自の判断で、この2か国にも同意ポリシーの適用範囲を拡大しています。

</Accordion>

<div id="whats-the-recommended-way-to-ask-for-user-consent-in-a-compliant-way" />

<Accordion title="要件に従ってユーザーの同意を取得するには、どのような方法が推奨されますか？">

AppsFlyerは、DMAに準拠した方法で同意を取得するため、法務担当者に相談することを推奨しています。 <Anchor target="_blank" href="https://support.google.com/google-ads/answer/14009343?hl=en&sjid=3762335249108620505-NC#app-consent">Googleは一般的な手順を案内しています</Anchor>が、同意画面に表示する具体的な文言は提供していません。

</Accordion>

<div id="how-is-appsflyer-translating-tcf-strings-to-google-dma-consent-flags" />

<Accordion title="AppsFlyerは、TCF文字列をGoogleのDMA同意フラグにどのように変換しますか？">

AppsFlyerは、SDKまたはS2S経由でCMPからTCF文字列を受信すると、AppsFlyerサーバー上で処理・変換します。 Googleの推奨に従い、以下のように値を対応付けてGoogleに送信します。

| AppsFlyerが収集した文字列 | Googleの同意フラグ | 説明 |
| --- | --- | --- |
| `gdpr_applies=1/0` | `eea=1/0` | 対象のユーザーにDMAが適用されるかどうかを示します。 |
| `ad_user_data` | `ad_user_data=1` | 目的1についてGoogleへの同意があり、かつ目的7についてGoogleへの同意または正当な利益に基づく処理が認められている場合。 |
| `ad_user_data` | `ad_user_data=0` | 目的1についてGoogleへの同意がない場合、**または**目的7についてGoogleへの同意も正当な利益に基づく処理も認められていない場合。 |
| `ad_personalization` | `ad_personalization=1` `ad_personalization=0` | Googleに対し、目的3と目的4への同意がある場合。Googleに対し、目的3と目的4への同意がない場合。 |

</Accordion>

<div id="if-consent-data-is-sent-via-the-firebase-sdk-do-i-still-need-to-update-the-appsflyer-sdk" />

<Accordion title="同意データを送信するには、AppsFlyer SDKとFirebase SDKの両方を更新する必要がありますか？">

はい。 Googleは、Firebaseから受信したユーザーの同意データをAppsFlyerからのデータと統合しないため、AppsFlyerから送信する各イベントに同意データを含める必要があります。そのため、同意データをAppsFlyerに送信し、AppsFlyerからGoogleに転送する必要があります。同様に、AppsFlyerに同意データを共有するだけでは、Firebase SDKの要件を満たせません。つまり、AppsFlyerとFirebaseの両方にデータを送信する必要があります。

</Accordion>

<div id="preparing-for-the-upcoming-changes" />

## 今後の変更に向けた準備

<div id="how-can-i-prepare-for-the-upcoming-changes" />

<Accordion title="以下の準備を進めてください。">

<div id="address-user-consent-in-the-european-economic-area-eea" />

#### 欧州経済領域（EEA）のユーザーの同意への対応

自社の法務担当者と連携してください。 Googleなどのパートナーと共有するデータに、欧州のユーザー同意ポリシーがどのような影響を与えるかについて、助言を受けられます。必要に応じて、「プライバシー設定」「プライバシーに関する選択」などの同意画面を実装し、マーケティングや広告に関する同意シグナルをアプリユーザーから取得してください。

<div id="verify-cmp-compliance-and-tcf-2223-support" />

#### CMPの要件への準拠とTCF 2.2/2.3への対応の確認

使用する同意管理プラットフォーム（CMP）が、Transparency and Consent Framework（TCF）の最新バージョンであるTCF 2.2/2.3に対応していることを確認してください。また、CMPの提供元がGoogleの新しいEUユーザーの同意要件を十分に把握し、TCFを使った対応方法を案内できることも確認してください。

<div id="implement-the-newest-sdkserver-to-server-s2s-apis" />

#### 最新のSDKまたはS2S APIの実装

SDKまたはS2S APIを使って新しい同意フィールドを送信するため、以下の方法を検討してください。

* **SDKを使用する場合：**
  * iOSアプリとAndroidアプリに、最新のAppsFlyer SDKを実装します（Android：v6.13.0以降、iOS：v6.13.1以降）。
  * <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#send-consent-for-dma-compliance">同意データの送信方法</Anchor>を選択します。
* <Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile?">**S2S**</Anchor> **APIを使用する場合：**
  * AppsFlyerにアプリ内イベントを送信する前に、各イベントに`consent_data`オブジェクトを含めるよう、APIリクエストを更新します。<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/s2s-events-api3-post">具体的な手順</Anchor>をご覧ください。

<div id="transition-from-the-legacy-gmp-integration-doubleclick" />

#### 旧GMP連携（DoubleClick）からの移行

従来のAppsFlyer GMP連携（doubleclick\_int）を引き続き使用している場合は、現在利用可能な新しい連携（dv360\_int）に移行してください。旧連携は**EUユーザーの同意要件に対応しておらず**、まもなく廃止される予定です。詳細は<Anchor target="_blank" href="/marketers/ja/docs/bulletin-google-marketing-platform-gmp-integration-transition">こちら</Anchor>をご覧ください。

</Accordion>

<div id="impact-on-advertising-activityfaq" />

## 広告配信への影響｜よくある質問

<div id="how-will-the-upcoming-change-impact-my-remarketing-campaigns" />

<Accordion title="今後の変更は、キャンペーンのアトリビューションにどのような影響を与えますか？">

Googleが広告目的でデータを使用することを拒否したEUのユーザー（`ad_user_data=0`）については、Google AdsやDV360がアトリビューションの成果を主張しない場合があります。この場合、AppsFlyerではそのユーザーをアトリビューションできません。

Googleによるデジタル市場法（DMA）の解釈に基づき、`ad_user_data=0`の場合でも、GoogleとAppsFlyerがアトリビューションを行えるケースがあります。

</Accordion>

<div id="how-will-the-upcoming-change-affect-my-audiences" />

<Accordion title="今後の変更は、Audiencesにどのような影響を与えますか？">

この変更によって、オーディエンスに含まれ、Googleのリマーケティングキャンペーンの配信対象となるEEAのユーザー数に影響が出る可能性があります。 EEAのユーザーの情報をGoogleに共有するには、事前にユーザーの同意が必要です。同意しないユーザーはGoogle側のオーディエンスから除外され、キャンペーンの広告は配信されません。そのため、ユーザーからどのように同意を取得するか、また、それが事業や広告施策にどのような影響を及ぼすかを検討する必要があります。 <Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy#eu-digital-markets-act">Audiencesの変更に関する詳細</Anchor>をご覧ください。

</Accordion>

<div id="further-information-and-contact-details" />

## 詳細情報とお問い合わせ先

ご不明な点がある場合は、以下をご確認のうえ、お問い合わせください。

* Googleの要件や、今回の更新によるGoogleのデータへの影響については、<Anchor target="_blank" href="https://www.google.com/about/company/user-consent-policy-help/">Googleのヘルプ記事</Anchor>をご覧いただくか、Googleの担当者に直接お問い合わせください。
* AppsFlyerによるEUエンドユーザーの同意フィールドへの対応については、担当のAppsFlyer CSM、または[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせください。
* 用語の定義は、Googleの<Anchor target="_blank" href="https://support.google.com/tagmanager/answer/13802165?hl=en">同意モードに関する記事</Anchor>をご覧ください。

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide">SDK実装の補足ガイド</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/bulletin-google-marketing-platform-gmp-integration-transition">新しいDV360連携への移行</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">Audiencesのユーザー識別子ポリシー</Anchor>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HP195KV35FD6X67WTMXJWWSZ=%E6%A6%82%E8%A6%81 relevant-integrations-and-continued-use-of-google-features=%E5%AF%BE%E8%B1%A1%E3%81%A8%E3%81%AA%E3%82%8B%E9%80%A3%E6%90%BA%E3%81%A8google%E3%81%AE%E6%A9%9F%E8%83%BD%E3%81%AE%E7%B6%99%E7%B6%9A%E5%88%A9%E7%94%A8 h_01HP1M37V1CYW5T5E4K1ES3NQA=%E5%AF%BE%E8%B1%A1%E3%81%A8%E3%81%AA%E3%82%8B%E9%80%A3%E6%90%BA%E3%81%A8google%E3%81%AE%E6%A9%9F%E8%83%BD%E3%81%AE%E7%B6%99%E7%B6%9A%E5%88%A9%E7%94%A8 01HP1KN2H7NTS2V1S2PGF0C41N=which-integrations-are-involved h_01HP2HRPJR72Z0R5VEG5N36CN2=%E6%B3%A8%E6%84%8F h_01HP1K1088SJK60QRSTQF4WF6S=what-must-i-do-to-continue-using-googles-features updating-the-appsflyer-sdk=appsflyer-sdk%E3%81%AE%E6%9B%B4%E6%96%B0 h_01HP1Z2G2M56DDQS9T47GMCFHJ=appsflyer-sdk%E3%81%AE%E6%9B%B4%E6%96%B0 h_01HP1ZASRQGABCEFV67P961XAV=what-steps-do-i-need-to-take-to-update-the-appsflyer-sdk how-consent-data-is-sent=%E5%90%8C%E6%84%8F%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%80%81%E4%BF%A1 h_01HP1KPSMCH3EG373BWVQZM4ZT=%E5%90%8C%E6%84%8F%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%80%81%E4%BF%A1 h_01HP1JJ2AYHYJET9GYMXA93E86=how-do-i-send-consent-data-to-appsflyer h_01HP1JJ2AYWRBREW5GD0KPDF1R=which-consent-values-does-appsflyer-send-to-google sending-consent-data%E2%80%94faq=%E5%90%8C%E6%84%8F%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%80%81%E4%BF%A1%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HR1X08VZ5MEAV01E9X54KAQS=%E5%90%8C%E6%84%8F%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E9%80%81%E4%BF%A1%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HP1JJ2AYZ57G0GMR8QRDTEZ7=do-i-have-control-over-consent-data-for-nonue-users h_01HP2MRPFA2ECJGAZ93NQHVD2J=%E9%87%8D%E8%A6%81 01HVE9TVZWTRW3VQ8TSXWA13QM=is-consent-needed-for-mobile-web-events h_01JVYS49FCZT3Z91KNACNR6GET=which-countries-does-googles-eu-consent-policy-cover h_01HRXZYZJBDTP8CHJDHQ187CTN=whats-the-recommended-way-to-ask-for-user-consent-in-a-compliant-way 01HR6SD3PBWN5X9AHT66ZADQ3R=how-is-appsflyer-translating-tcf-strings-to-google-dma-consent-flags 01J2V4XRKRSEPA6KPJFMSTHE1F=if-consent-data-is-sent-via-the-firebase-sdk-do-i-still-need-to-update-the-appsflyer-sdk what-i-can-do-on-my-side=%E4%BB%8A%E5%BE%8C%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E6%BA%96%E5%82%99 01HR1XYXRDVEW6H9Q3WP17E2N3=%E4%BB%8A%E5%BE%8C%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E6%BA%96%E5%82%99 h_01HP1JJ2AYFHRRDYZS8YFYE6WP=how-can-i-prepare-for-the-upcoming-changes address-user-consent-in-the-european-economic-area-eea-and-in-the-uk=%E6%AC%A7%E5%B7%9E%E7%B5%8C%E6%B8%88%E9%A0%98%E5%9F%9Feea%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E5%90%8C%E6%84%8F%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C h_01HPGNBQCTJFVZR99BY6E5J2JF=%E6%AC%A7%E5%B7%9E%E7%B5%8C%E6%B8%88%E9%A0%98%E5%9F%9Feea%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E5%90%8C%E6%84%8F%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C verify-cmp-compliance-and-tcf-22-support=cmp%E3%81%AE%E8%A6%81%E4%BB%B6%E3%81%B8%E3%81%AE%E6%BA%96%E6%8B%A0%E3%81%A8tcf-2223%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C%E3%81%AE%E7%A2%BA%E8%AA%8D h_01HPGNC0HAMA7Z0B4DNV2QSFYG=cmp%E3%81%AE%E8%A6%81%E4%BB%B6%E3%81%B8%E3%81%AE%E6%BA%96%E6%8B%A0%E3%81%A8tcf-2223%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C%E3%81%AE%E7%A2%BA%E8%AA%8D implement-the-newest-sdkservertoserver-s2s-apis=%E6%9C%80%E6%96%B0%E3%81%AEsdk%E3%81%BE%E3%81%9F%E3%81%AFs2s-api%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HPGNCAG3M9XPHDTP03WHQQ9F=%E6%9C%80%E6%96%B0%E3%81%AEsdk%E3%81%BE%E3%81%9F%E3%81%AFs2s-api%E3%81%AE%E5%AE%9F%E8%A3%85 transition-from-the-legacy-gmp-integration-doubleclick=%E6%97%A7gmp%E9%80%A3%E6%90%BAdoubleclick%E3%81%8B%E3%82%89%E3%81%AE%E7%A7%BB%E8%A1%8C h_01HPGNCHP6SSFCVZ3P4AG0N1FB=%E6%97%A7gmp%E9%80%A3%E6%90%BAdoubleclick%E3%81%8B%E3%82%89%E3%81%AE%E7%A7%BB%E8%A1%8C impact-on-my-advertising-activity=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HP1PKNZN32TQYHGJNNM3JFVZ=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HP1PKNZN0VJGYAPFHR5JVV5H=how-will-the-upcoming-change-impact-my-remarketing-campaigns h_01HP4K2ZJW11BFSKNPRH7FA092=how-will-the-upcoming-change-affect-my-audiences further-information-and-contact-details=%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%81%A8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E5%85%88 h_01HQ2VJES04CYF4J8YBB4GQS73=%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%81%A8%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B%E5%85%88 h_01KZZYSDB33GZ47RSDRP9ACAH0=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
