---
title: Google Marketing Platform ｜ Display & Video 360（DV360）連携
metadata:
  keywords:
    - Advertisers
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
  created_at: '2021-02-02T17:40:13Z'
  edited_at: '2026-11-18T18:27:30Z'
  id: 360017595598
  locale: ja
  section: Google Marketing Platform (GMP)
  section_id: 6551212604305
  url: https://support.appsflyer.com/hc/ja/articles/360017595598
---
> **概要：** Google Marketing PlatformのDisplay & Video 360（GMP-DV360）は、広告と分析を統合する、AppsFlyerのセルフレポーティングネットワーク（SRN）パートナーです。 GMP-DV360連携（dv360\_int）は、広告と分析を統合することで、顧客とのつながりを強化し、インサイトの発見とマーケティング成果の向上を支援します。

<div id="important" />

> 🚧 **重要**
>
> <Anchor target="_blank" href="/marketers/ja/docs/bulletin-supporting-the-new-google-eu-consent-policy">Googleの新しいEUユーザー同意ポリシーへの対応</Anchor>に関するお知らせを参照してください。

<Image align="center" alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/doubleclick.png" width="121px" />

<div id="overview" />

## 概要

GMP-DV360連携では、リンクIDを使用してコンバージョンを計測します。 GMP-DV360と直接連携する場合、代理店経由で連携する場合、両方を併用する場合に、以下の連携を使用できます。

* [広告主向けDV360連携](#advertiser-gmp-integration)：初回の設定が必須です。
* [代理店向けDV360連携](#setting-up-gmp-dv360-for-agencies)：代理店ごとに任意で設定します。

<div id="note" />

> 📘 **注意**
>
> 以下にご留意ください。
>
> * GMP-DV360連携は、2024年第2四半期末までに廃止予定の従来のGMP DV360/CM（doubleclick\_int）連携に代わるものです。
> * APIの利用については、GMP-DV360のアカウントマネージャーにお問い合わせください。

GMPの各連携方法は、以下のとおりです。

| GMPの構成 | 説明 | 連携に必要な対応 |
| --- | --- | --- |
| DV360 | DV360をAppsFlyerと連携し、dv360\_intのアトリビューションを計測します。 | [広告主向けの連携設定](#advertiser-gmp-integration)を完了します。 |
| CM360 & DV360 | CM360経由でDV360の広告枠を購入し、AppsFlyerではdv360\_intのアトリビューションとして計測します。 | [広告主向けの連携設定](#advertiser-gmp-integration)を完了します。 |
| CM360 & DV360以外のサードパーティメディアソース | サードパーティメディアソースの広告枠を購入し、そのトラフィックから発生するモバイルアプリのコンバージョンをCM360で計測します。 | <Anchor target="_blank" href="/marketers/ja/docs/gmp-use-case-of-traffic-measurement-from-3rd-parties-in-cmp360">CM360を使用したサードパーティトラフィックの計測</Anchor> |

<div id="data-sharing-between-appsflyer-and-gmp---dv360" />

### AppsFlyerとGMP-DV360間のデータ共有

**AppsFlyerから提供するデータ：** AppsFlyerは、コンバージョンとアプリ内イベントのポストバックをGMP-DV360に送信します。

**AppsFlyerに提供されるデータ：** GMP-DV360がコンバージョンのアトリビューションを申告する際に、メディアソースのパラメータをAppsFlyerに提供します。これらのパラメータは、分析レポートとローデータレポートに反映されます。 GMP-DV360とAppsFlyerのパラメータの対応は、以下のとおりです。

| GMP | AppsFlyer |
| --- | --- |
| `interaction type` | `attributed_touch_type` |
| `timestamp` | `attributed_touch_time` |
| `line_item_id` | `campaign_id` |
| `line_item_name` | `campaign_name` |
| `creative_id` | `ad_id` |
| `product_type` | `af_channel` |
| `external_customer_id` | `network_account_id` |
| `site_id` | `af_siteid` |
| `insertion_order_id` | `af_sub4` |

<div id="setting-up-gmp-dv360-for-advertisers" />

## 広告主向けGMP-DV360連携の設定

**前提条件**

連携の設定前に、以下を完了してください。

* <Anchor target="_blank" href="/marketers/ja/docs/partner-integrations#contact-details">パートナーに連絡</Anchor>し、アカウントを開設します。
* <Anchor target="_blank" href="https://support.google.com/displayvideo/answer/10956727">GMP-DV360のリンクIDを取得</Anchor>します。

  <div id="activate-partner::e4f2f638" />

  <div id="note-1" />

  > 📘 **注意**
  >
  > DV360のリンクIDは、以下の条件を満たす必要があります。
  >
  > * 数字と英字の両方を含むこと。
  > * 20文字より長いこと。
  > * AndroidとiOSで、それぞれ異なるリンクIDを使用すること。


**新しい連携を設定するには、次の手順に従ってください。**  
  
**前提条件：** パートナーのアカウントが必要です。アカウントがない場合は、連携を設定する前にパートナーへ連絡し、開設してください。

1. AppsFlyerで、**連携 > パートナー連携 > Marketplace**タブに移動します。  
   （**既存の連携を編集する場合：連携 > パートナー連携 > 有効な連携**タブに移動します。）
2. 対象のアプリを選択します。
3. パートナーを検索し、**連携**を選択します。
4. **連携**タブで、<strong>「パートナーを有効化」</strong>のトグルをオンにします。   
   **注意：パートナーとの連携中は、このトグルを常にオン（有効）にしておく必要があります**。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">詳しくはこちら</Anchor>
5. 以下の説明に従い、該当するタブで設定を完了します。<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner">パートナー連携の詳細もご確認ください。</Anchor>

<div id="integration-tab" />

<Accordion title="連携タブ">

AppsFlyerがGMP-DV360に問い合わせると、応答に含まれるパラメータが返されます。これらは、以下の表に従って、AppsFlyerのパラメータとローデータにマッピングされます。

| GMPの従来のパラメータ | GMP-DV360のパラメータ | AppsFlyerのパラメータ | URLパラメータ |
| --- | --- | --- | --- |
| プレースメントID | 広告申込情報名 | キャンペーン名 | c |
| プレースメントID | 広告申込情報ID | キャンペーンID | af\_c\_id |
| サイトID | サイトID | サイトID | af\_siteid |
| クリエイティブID | クリエイティブID | 広告ID | af\_ad\_id |

**連携**タブの各セクションについて、以下で説明します。

<div id="activate-partner" />

#### パートナーを有効化

連携を設定するには、まず<strong>「パートナーを有効化」</strong>のトグルをオンにする必要があります。パートナー連携の<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation#パートナー連携の有効化">有効化と無効化</Anchor>の詳細をご確認ください。

<div id="general-settings" />

#### 一般設定

**リンクID：** 前提条件で取得したリンクIDを入力します。

**EU域外のユーザー：** <Anchor target="_blank" href="/marketers/ja/docs/support-google-eu-consent-policy#do-i-have-control-over-consent-data-for-nonue-users">**EU域外のユーザー**</Anchor>を有効にするかどうかを選択します。

<Image align="center" alt="non eu usrs.png" src="https://files.readme.io/fb141c0bd8885facd6574f3e73c5ec8ae8beb596de7fdf3dd8aed9d4e82686dd-22352319155985.png" width="536px" />

<div id="install-attribution" />

#### インストールアトリビューション

広告を視聴またはクリックしたユーザーの新規インストール（初回起動）をアトリビューションするため、各アトリビューション期間を設定します。広告のクリック・視聴からインストールまでの、対象となる最長の期間を指定します。ルックバック期間内のインストールのみが、Google Marketing PlatformのDisplay & Video 360（DV360）にアトリビューションされる可能性があります。

1. **インストールのクリックスルールックバック期間**を、1〜23時間または1〜30日に設定します。
2. ［任意］**インストールのビュースルーアトリビューション**を有効にし、ルックバック期間を1〜23時間または1〜7日に設定します。

<div id="re-engagement-attribution" />

#### リエンゲージメントアトリビューション

広告を視聴またはクリックした既存ユーザーのリエンゲージメントをアトリビューションするため、各アトリビューション期間を設定します。ルックバック期間内のリエンゲージメントのみが、GMP-DV360にアトリビューションされる可能性があります。

1. **リエンゲージメントのクリックスルールックバック期間**を、1〜23時間または1〜30日に設定します。
2. ［任意］**リエンゲージメントのビュースルーアトリビューション**を有効にし、ルックバック期間を1〜23時間または1〜7日に設定します。

<div id="note-2" />

> 📘 **注意**
>
> DV360キャンペーンは、リアトリビューションに対応していません。

リエンゲージメントの<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#reengagement-rules-and-windows">ルールと期間</Anchor>の詳細をご確認ください。

<div id="re-engagement-window" />

#### リエンゲージメント期間

アプリ内イベントを、主にリエンゲージメントのコンバージョンにアトリビューションする期間を設定します。<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#setup-reengagement-window">詳しくはこちら</Anchor>。

* **リエンゲージメント期間**を、1〜23時間、1〜90日、または**ライフタイム**に設定します。

<div id="ignore-active-users-for-retargeting" />

#### リターゲティングCVの計測対象からアクティブユーザーを除外

一定期間内にアプリを起動したユーザーの<Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window#休眠期間">リエンゲージメントを計測対象から除外する</Anchor>ための期間を設定します。この期間内にアクティブだったユーザーの対象アクティビティは、AppsFlyerに記録されません。

<div id="note-3" />

> 📘 **注意**
>
> 設定した期間に**休眠していた**ユーザーのリエンゲージメントのコンバージョンは、**記録されます**。

1. <strong>「リターゲティングCVの計測対象からアクティブユーザーを除外」</strong>を有効にします。
2. 休眠期間を設定します。

<div id="in-app-event-postbacks" />

#### アプリ内イベントのポストバック

ポストバックで送信するアプリ内イベントを、GMP-DV360のイベントにマッピングします。

1. **アプリ内イベントのポストバック**を有効にします。
2. <strong>「イベントを追加」</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントをリストに追加します。設定するフィールドは、以下のとおりです。

| パラメータ名 | 説明 |
| --- | --- |
| **AppsFlyerイベント** | アプリに実装したSDK、またはサーバー間（S2S）のイベント送信でAppsFlyerが受信するイベント名。<br />**ヒント**：目的のイベントが表示されない場合は、次の方法をお試しください。<ul><li>非オーガニックインストールのデバイスでイベントを発生させ、再度確認します。</li><li><strong>「AppsFlyerイベント」</strong>にイベント名を入力し、<strong>「カスタムイベントを作成」</strong>をクリックします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>の詳細を参照してください。</li></ul> |
| **パートナー側のイベント名／ID** | パートナー側で定義されている、各イベントの一意の名前またはID。以下の方法でマッピングできます。<ul><li>**ドロップダウンリスト：** 定義済みのAppsFlyerイベントから、最も適したものを選択します。</li></ul>**注意：**<ul><li>リストから標準イベントを選択することをお勧めします。ただし、CUSTOMイベントを複数使用する場合は、CUSTOM\_1、CUSTOM\_2のように、それぞれ一意に指定することをお勧めします。 DV360 / CM360で、イベントを区別しやすくなります。</li><li>AppsFlyerのイベント（`af_purchase`など）は、常に`u`変数（例：`u24=`）とともに送信されます。これにより、カスタムイベントとして送信した場合も、CM360で識別できます。</li><li>CM360では、すべての標準イベントに加え、最大10個のカスタムイベントを使用できます。</li></ul> |
| **対象ユーザーの流入元** | イベントを送信する条件を選択します。<ul><li>**このパートナーのみ**（デフォルト）：GMP-DV360にアトリビューションされたイベントのみ、ポストバックを送信します。</li><li>**オーガニックを含むすべてのメディアソース**：アトリビューション先のパートナーにかかわらず、すべてのイベント（オーガニックを含む）のポストバックを送信します。</li></ul> |
| **送信するデータ** | <ul><li>**値なし・収益なし**（デフォルト）：イベントの値を含めず、イベントの発生のみを送信します。</li><li>**収益を除く値**：収益額を**除く**、すべてのパラメータを送信します。</li><li>**値と収益**：収益額がイベントにある場合は、その値を**含む**、すべてのイベントパラメータを送信します。</li></ul> |

3. ［任意］**「条件を追加」**<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />アイコンをクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件を設定</Anchor>します。
4. <strong>「連携を保存」</strong>をクリックします。
5. ［任意］連携を保存した後、設定ページを開いたまま、他のアプリもGMP-DV360と連携できます。
   1. 左上のパートナー名の下にあるアプリ名をクリックし、アプリの一覧を開きます。
   2. ドロップダウンリストから、別のアプリを選択します。
   3. 選択したアプリで、連携の設定手順を繰り返します。

<div id="note-4" />

> 📘 **注意**
>
> iOSアプリのみ：ポストバックと<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">レポート</Anchor>でパートナーと共有するデータの制御範囲は、<strong>高プライバシーモード（iOS 14.5以降）</strong>の[トグルの状態](#advanced-privacy)によって異なります。

<div id="u-parameter-mapping" />

#### Uパラメータのマッピング

AppsFlyerは、u26までの追加パラメータ（Uパラメータ）の送信に対応しています。 UパラメータはAppsFlyer側で事前にマッピングされており、固定されています。以下にご留意ください。

* これらのパラメータは事前にマッピングされているため、独自のUパラメータを追加設定することはできません。
* 特定のUパラメータのデータがない場合、AppsFlyerはそのパラメータを送信しません。たとえば、通信事業者のデータがない場合、U5は送信されません。

| Uパラメータ | 名前 | 値の例 |
| --- | --- | --- |
| u1= | AppsFlyerデバイスID | 1540995037437-2811776739500410055 |
| u2= | 顧客ユーザーID | eaf8a5f2.1836.4686 |
| u3= | **Android**：  <br />広告ID  <br />**iOS**：idfa | 9d9d03ab-f211-4e17-994e-d0afdf23ac01 |
| u4= | Wi-Fi | true |
| u5= | 通信事業者 | Jio%204G |
| u6= | 国コード | IN |
| u7= | 地域 | HR |
| u8= | 市区町村 | Gurgaon |
| u9= | デバイスタイプ | motorola::Moto G (4) |
| u10= | OSバージョン | 7 |
| u11= | SDKバージョン | v4.8.18 |
| u12= | アプリバージョン | 3.31.1 |
| u13= | インストールのタイムスタンプ | 1540995041 |
| u14= | クリック時刻 | 1546441586 |
| u15= | インプレッション時刻 | 1546441586 |
| u16= | キャンペーン名* | Appinstall\_campaign |
| u17= | キャンペーンID | 12345ABC |
| u18= | 広告セット名* | Appinstall\_adset |
| u19= | 広告セットID | 12345ABC |
| u20= | 広告名* | Appinstall\_ad |
| u21= | 広告ID | 1234567ABCDE |
| u22= | サイトID | site\_id\_123456 |
| u23= | イベント時刻 | 2019-01-04 12:56:35.707 |
| u24= | イベント名 | af\_purchase |
| u25= | イベント値 | `{"af_price":459,"af_content_id":"77147","af_revenue":4.59,"af_currency":"EUR"}` |
| u26= | 通貨 | EUR |

* GMP-DV360の応答に該当パラメータの名前が含まれない場合、AppsFlyerは対応するIDをフィールドに設定します。たとえば、広告セット名には、広告セットIDの`12345ABC`が表示されます。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="アトリビューションリンクタブ">

DV360で**AppsFlyerのアトリビューションリンクを使用できるのは、インプレッションとクリックの記録のみです**。これらのリンクはアトリビューションには使用しません。リンクに含まれる追加情報も解析されず、いかなる用途にも使用されません。

AppsFlyerでDV360のクリック数を計測する場合は、CM360を経由して、DV360の管理画面にAppsFlyerのアトリビューションURLを追加することをお勧めします。その際、正しいキャンペーンのクリックデータをAppsFlyerが取得・追加できるよう、可能であれば、アトリビューションURL内のキャンペーン名を、GMPの**広告申込情報名**と**完全に一致**させてください。

<div id="important-1" />

> 🚧 **重要**
>
> DV360でアトリビューションリンクを使用することは必須ではありません。
>
> **制限事項：**`af_prt`パラメータを含むDV360のアトリビューションリンクは、現時点では**代理店アカウントに対応していません**。

AppsFlyerで**クリック数**をカウントするには、以下のリンクを使用します。

```http
https://app.appsflyer.com/ADD-APP-ID?pid=dv360_int&af_siteid=${UNIVERSAL_SITE_ID}
&af_ad_id=${CREATIVE_ID}&c=${PLACEMENT_ID}&af_c_id=${PLACEMENT_ID}
```

AppsFlyerで**インプレッション数**をカウントするには、以下のリンクを使用します。

```http
https://impression.appsflyer.com/ADD-APP-ID?pid=dv360_int&af_siteid=%24{UNIVERSAL_SITE_ID}
&af_ad_id=${CREATIVE_ID}&c=${PLACEMENT_ID}&af_c_id=${PLACEMENT_ID}
```

</Accordion>

<div id="cost-tab-for-cost-clicks-and-impressions" />

<Accordion title="コストタブ（コスト・クリック・インプレッション）">

この連携では、ROI360でコスト、クリック、インプレッションを取得できます。

ROI360をご利用のお客様は、**コストタブ**と**コスト設定**でコスト連携を作成・編集できます。<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiの有効化">コスト連携を有効にする方法</Anchor>を参照してください。

2026年9月7日以降、クリックとインプレッションはアトリビューション経由では報告されなくなります。これらの指標を引き続き取得するには、DV360のSRN / コスト連携を設定してください。

<div id="note-5" />

> 📘 **注意**
>
> この連携のクリックとインプレッションは、以下で報告されます。
>
> * ダッシュボード
> * コストETLレポート（ROI360をご利用のお客様のみ）
> * AppsFlyerの集計API
>
> DV360連携を有効にする時期によっては、以下のとおり、一時的に差異が生じる場合があります。
>
> * 9月6日以前に有効化：この期間は、AppsFlyerのアトリビューションとDV360 APIの両方からクリックとインプレッションが報告され、二重計上による一時的な差異が生じる見込みです。
> * 9月12日までに有効化：DV360が過去7日分のデータを自動補完するため、一部の日付で差異が生じる見込みです。
> * 9月12日より後に有効化：差異は生じない見込みです。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="広告収益タブ">

この連携は広告収益に対応していません。

</Accordion>

<div id="setting-up-gmp-dv360-for-agencies" />

## 代理店向けGMP-DV360連携の設定

代理店は、広告主に代わってGMP-DV360のキャンペーンを運用できます。

<div id="agency-setup" />

#### 代理店の設定

| 操作するユーザー | 手順 |
| --- | --- |
| 広告主 | <ol><li>広告主向けGMP-DV360連携の設定が完了していることを確認します。</li><li>AppsFlyerのサイドメニューで、**連携** > **有効な連携**を選択します。</li><li>代理店を選択します。</li><li>**権限**タブに移動し、**代理店の権限**を有効にします。</li><li>［任意］**連携**タブで、**アプリ内イベントのポストバック**を有効にします。これにより、代理店側でポストバックの有効・無効を切り替えられます。</li></ol> |
| 代理店 | <ol><li>AppsFlyerのサイドメニューで、**連携** > **有効な連携**を選択します。</li><li><strong>Google Marketing Platform - Display & Video 360（DV360）</strong>を選択します。</li><li>**連携タブ**に移動します。<br />GMPとの連携ステータスが表示されます。 ![mceclip2.png](https://files.readme.io/153226084274c9e2bf0c5cfdca65f7d36076a2020c605e21177c8c71613b69f6-360017196637.png)</li><li><strong>「パートナーを有効化」</strong>が<strong>オンになっていることを確認します。</strong>オフの場合は、広告主が広告主向けGMP-DV360連携の設定を完了する必要があります。</li><li>ルックバック期間やアプリ内イベントのマッピングなど、その他の設定が正しいことを確認します。必要に応じて、広告主に設定の変更を依頼してください。</li><li>**DBM広告主ID**を1つ以上入力します。 IDは、<Anchor target="_blank" href="https://support.google.com/displayvideo/answer/11415707?hl=en">GMPの管理画面</Anchor>で確認できます。</li><li><strong>「保存」</strong>をクリックします。</li></ol> |

<div id="gmp-dv360-discrepancies" />

## GMP-DV360の差異

差異が生じる主な原因と、差異を最小限に抑える方法は以下のとおりです。

| 原因 | 説明 | AppsFlyerでの対応 |
| --- | --- | --- |
| ビュースルーアトリビューション期間 | GMP-DV360のビュースルーアトリビューション期間は14日ですが、AppsFlyerのデフォルトは1日です。 | 差異を減らすには、AppsFlyerのビュースルー期間を最大の7日に設定してください。 |
| マッピングの誤り | AppsFlyerとGMP-DV360間のマッピングが正しく設定されていません。 | <ul><li>リンクIDを確認します。</li><li>アプリ内イベントが正しくマッピングされていることを確認します。</li></ul> |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data">ROI360コストAPIを設定したコストデータの計測</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">AppsFlyerのリターゲティングアトリビューション</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">カスタムイベントのマッピング</Anchor>