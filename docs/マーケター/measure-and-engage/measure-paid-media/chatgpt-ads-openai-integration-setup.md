---
title: ChatGPT Ads（OpenAI） ｜ 連携設定
metadata:
  keywords:
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-07-05T13:42:23Z'
  edited_at: '2026-11-18T18:30:04Z'
  id: 48439655791249
  locale: ja
  section: Measure paid media
  section_id: 6550990672401
  url: https://support.appsflyer.com/hc/ja/articles/48439655791249
---
> **概要：** ChatGPT AdsはOpenAIの広告プラットフォームであり、AppsFlyerの連携済みパートナーです。連携を設定すると、ChatGPT Adsキャンペーンによるモバイルアプリのインストール、アプリ内イベント、Webサイトのコンバージョンを計測し、アトリビューションを行えます。

<div id="about-the-integration-with-chatgpt-ads" />

## ChatGPT Adsとの連携について

AppsFlyerとChatGPT Ads（OpenAI）を連携すると、ChatGPT Adsキャンペーンによるアプリのインストール、アプリ内イベント、Webサイトのコンバージョンを計測し、アトリビューションを行えます。モバイルアプリとWebサイトの両方の計測に対応しています。

* **モバイルアプリ：** AppsFlyerがインストールとリエンゲージメントをChatGPT Adsキャンペーンにアトリビューションし、アプリ内イベントのポストバックを送信します。
* **Webサイト：** ChatGPT AdsのJavaScriptピクセルと併用するか、その代わりにAppsFlyer Web SDKを使用して、ページ閲覧、コンテンツ閲覧、購入などのWebイベントを取得し、ChatGPT AdsのConversions API（CAPI）に転送します。

WebサイトでChatGPT Adsピクセルも使用している場合、ChatGPT Adsは共通のイベントIDを使って、Conversions API（CAPI）経由で送信されるサーバー側のイベントとピクセル経由のイベントの重複を排除します。これにより、コンバージョン数を重複してカウントすることなく、CAPIとピクセルを併用できます。

AppsFlyerに送信するイベントのペイロードに、この共通IDを`af_customer_event_id`として含めてください。詳しくは、後述の[Webサイトの連携](#webサイトの連携)を参照してください。

<div id="set-up-the-integration" />

## 連携の設定

計測するモバイルアプリとWebサイトごとに、個別に連携を設定します。それぞれの設定には、ChatGPT Ads（OpenAI）の広告マネージャーアカウントで取得したピクセルIDとAPIキーが必要です。

**事前準備：**

* 連携を設定する前に、ChatGPT Adsのアカウントを開設してください。
* AppsFlyerにモバイルアプリとWebサイトアプリを登録しておいてください。<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">詳細はこちら</Anchor>

**連携の設定手順：**

1. **連携を有効にする場合：** AppsFlyerのサイドメニューから、**連携** > **パートナー連携** > **Marketplace**タブを選択します。  
   **設定を編集する場合：** AppsFlyerのサイドメニューから、**連携** > **パートナー連携** > **有効な連携**タブを選択します。
2. 連携する対象に応じて、以下の設定を行います。

* [**モバイルアプリ**](#モバイルアプリの連携)：インストール、リエンゲージメント、アプリ内イベントをChatGPT Adsキャンペーンにアトリビューションします。
* [**Webサイト**](#webサイトの連携)：WebコンバージョンイベントをChatGPT AdsのConversions APIに転送し、ChatGPT Adsピクセル経由のイベントとの重複を排除します。

<div id="integrate-your-mobile-app" />

## モバイルアプリの連携

以下の手順で、モバイルアプリにおけるChatGPT Adsのアトリビューションとアプリ内イベントのポストバックを設定します。

**モバイルアプリの連携手順：**

1. AppsFlyerのサイドメニューから、**連携** > **パートナー連携** > **Marketplace**タブを選択します。
2. ドロップダウンメニューからモバイルアプリを選択します。  
   **注意：** Androidアプリ、iOSアプリなど、アプリが対応するプラットフォームごとに、この手順を繰り返す必要があります。
3. <strong>ChatGPT Ads（OpenAI）</strong>を検索し、**連携**をクリックします。
4. 以下の説明に沿って、各タブの設定を行います。

<div id="integration-tab" />

<Accordion title="「連携」タブ">

<div id="activate-partner" />

#### パートナーの有効化

**連携を有効にするには：**

<strong>「パートナーを有効にする」</strong>をオンにします。

**重要な注意：** ChatGPT Adsを利用している間は、この設定を**常にオンにしておく必要があります**。連携を無効にすると、キャンペーンのアトリビューションとポストバックの送信が停止します。  
詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーの有効化</Anchor>を参照してください。

<div id="general-settings" />

#### 一般設定

以下の認証情報を入力します。

* **ピクセルID：** ChatGPT Adsの広告マネージャーでピクセルを作成します。広告マネージャーアカウントのコンバージョンタブから取得してください。
* **APIキー：** Events APIの呼び出しを認証するために必要です。 ChatGPT Adsの広告マネージャーアカウントのコンバージョンタブから取得してください。   
  **注意：** 必要な権限があるのはCAPI用のキーです。広告管理用ではなく、必ずコンバージョンAPI用のAPIキーを使用してください。

<div id="advanced-privacy" />

##### **高プライバシーモード**

高プライバシーモード（AP）のオン・オフによって、広告主側またはパブリッシャー側でIDFAを提供していないiOS 14.5以降のユーザーについて、OpenAIへのイベントの送信方法が変わります。

* 高プライバシーモードが**無効**の場合：IDFAが利用できない場合でも、IPアドレスやユーザーエージェントなど、利用可能なすべてのユーザー識別子を含めてイベントを送信します。
* 高プライバシーモードが**有効**の場合：`openai_int`にアトリビューションされたイベントのみを送信します。これらのポストバックには、アトリビューションデータのみが含まれます。送信前に、ユーザーレベルの識別子をすべてポストバックから削除します。

> 📘 **Note**
>
> OpenAIはiOSデバイスのIDFAを収集・共有しないため、アトリビューションされていないイベントのポストバックを確実に送信するには、高プライバシーモードをオフにする必要があります。

<div id="advanced-matching-data-sharing" />

##### **詳細マッチングデータの共有**

オンにすると、AppsFlyerに送信されたイベント情報に詳細マッチング用のフィールドが含まれている場合、そのフィールドをChatGPT Adsと共有します。対象には、ハッシュ化されたメールアドレス、電話番号、名、姓などがあります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/advanced-matching-data-sharing">詳細マッチングデータの共有</Anchor>を参照してください。

<div id="default-postbacks" />

#### デフォルトのポストバック

ポストバックとは、インストールやアプリ内での操作など、アトリビューションされたイベントを報告するために、AppsFlyerからChatGPT Adsへサーバー間で送信する通知です。このセクションには、ポストバックの設定が表示されます。設定方法については、<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">インストールとリアトリビューションのポストバックの設定</Anchor>を参照してください。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#default-postbacks">デフォルトのポストバック設定</Anchor>を参照してください。

<div id="in-app-event-settings" />

#### アプリ内イベント設定

ChatGPT Adsにアプリ内イベントのポストバックを送信するには、以下の認証情報を入力します。

* ピクセルID
* APIキー

詳しくは、前述の[一般設定](#一般設定)を参照してください。

<div id="in-app-event-postbacks" />

#### アプリ内イベントのポストバック

ChatGPT Adsに送信するアプリ内イベントのポストバックを設定します。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">詳細はこちら</Anchor>

**アプリ内イベントのポストバックを有効にするには：**

<strong>「アプリ内イベントのポストバック」</strong>をオンにします。

**アプリ内イベントのポストバック期間**

インストール、リアトリビューション、リエンゲージメントの発生後、AppsFlyerからChatGPT Adsにアプリ内イベントのポストバックを送信する期間を設定します。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">詳細はこちら</Anchor>

**イベントのマッピング**

送信するイベントをChatGPT Ads側の対応するイベントに紐付けるため、イベント名をマッピングします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#イベントのマッピング">詳細はこちら</Anchor>

ChatGPT Adsは以下の標準イベントに対応しています。該当する標準イベントがない場合は、**Custom**を使用できます。

| ChatGPT Adsのイベント名 | 使用するタイミング |
| --- | --- |
| page\_viewed | ユーザーが重要なページにアクセスしたとき、またはそのページを閲覧したとき。 |
| contents\_viewed | ユーザーが特定の商品、掲載情報、記事、その他の個別コンテンツを閲覧したとき。 |
| items\_added | ユーザーがカート、セット、または選択リストに1つ以上のアイテムを追加したとき。 |
| checkout\_started | ユーザーが購入手続きを開始したとき。 |
| order\_created | 購入が完了したとき。 |
| registration\_completed | ユーザーがアカウント登録またはイベントへの参加登録を完了したとき。 |
| lead\_created | ユーザーが見込み顧客情報を入力するフォームを送信したとき、または連絡を希望したとき。 |
| appointment\_scheduled | ユーザーがミーティング、デモ、相談を予約したとき。 |
| trial\_started | 無料トライアルが開始されたとき。 |
| subscription\_created | 有料サブスクリプションが開始されたとき。 |
| app\_opened | モバイルアプリが起動されたとき。 |
| custom | 標準イベントの分類に当てはまらないイベント。 |

**イベントの重複排除**

WebサイトでChatGPT Adsピクセルも使用している場合は、AppsFlyerがイベントの重複を排除できるよう、AppsFlyerとChatGPT Adsの両方に同じイベントIDを送信します。

* AppsFlyerに送信するイベントのペイロードに、`af_customer_event_id`を含めます。Web SDKではeventValue内、S2S（サーバー間）APIではevent\_value内に指定します。
* 対応するピクセルイベントにも同じ値を指定して送信します。

AppsFlyerは、この値をイベントIDとしてChatGPT Adsに転送します。 ChatGPT AdsはこのIDを使い、AppsFlyerから受信したサーバー側のイベントとピクセルイベントの重複を排除します。これにより、AppsFlyerではコンバージョンが1回だけカウントされます。

`af_customer_event_id`を送信しない場合、AppsFlyerがイベントIDを自動生成します。このIDは、ピクセルイベントのIDとは一致しません。

詳しくは、「AppsFlyer Web SDKの実装」を参照してください。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="「アトリビューションリンク」タブ">

ChatGPT Ads（OpenAI）はアトリビューションリンクに対応しています。

<div id="choose-your-attribution-type" />

#### アトリビューション方法の選択

以下のどちらの方法を使用するかを決めます。

1. ユーザーをアプリストアに直接誘導する。この場合、キャンペーンの要件とターゲティング設定に応じて、単一プラットフォーム向けのアトリビューションリンクまたは<Anchor target="_blank" href="/marketers/ja/docs/onelink-guide">OneLink</Anchor>を作成し、最終URLとして使用します。   

   または
2. 広告のリンク先をランディングページにし、そこから<Anchor target="_blank" href="/marketers/ja/docs/onelink-smart-script-overview">Smart Script</Anchor>または<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor>を使って、アトリビューションに必要なリンクを生成しながら、ユーザーをApp StoreまたはGoogle Playに誘導する。

<div id="select-parameters" />

#### パラメータの選択

アトリビューションリンクに含めるパラメータを選択します。

* **キャンペーン名**や**サイトID**など、アトリビューションリンクに含めるパラメータを選択し、**クリックスルールックバック期間**を設定します。AppsFlyerが推奨するデフォルト値は7日間です。 ChatGPT Adsキャンペーンで使用するアトリビューションリンクが、AppsFlyerによって自動生成されます。
* 以下の動的URLマクロを使用すると、ChatGPTが対応する値をURLパラメータに自動入力できます。
  * `af_partner_account_id={ad_account_id}`
  * `af_c_id={campaign_id}`
  * `af_adset_id={ad_group_id}`
  * `af_ad_id={ad_id}`
  * `clickid={oppref}`
* 名称を取得するマクロには対応していません。

<div id="important" />

> 🚧 **重要**
>
> * 広告からApp StoreまたはGoogle Playに直接誘導する場合は、AppsFlyerがChatGPT AdsのクリックIDを取得してChatGPT Adsに返せるよう、必ず`clickid={oppref}`を使用してください。広告のリンク先がSmart Scriptを設置したランディングページの場合は、受信URLの`oppref`パラメータを必ず取得し、送信URLの`clickid`にマッピングしてください。
> * ChatGPT Adsでは、`{campaign_id}`などのマクロが実際の値に置き換えられるのは、パラメータを**トラッキングパラメータ**欄に入力した場合のみです。**広告のリンク先URL**欄では置き換えられません。 `af_c_id={campaign_id}`などのクエリパラメータは**トラッキングパラメータ**欄に貼り付け、**広告のリンク先URL**欄にはリンク先のURLのみを入力してください。

**注意：** 生成されたリンクには、`openai_int`（AppsFlyerにおけるChatGPT Adsの連携ID）が含まれます。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#attribution-link-tab">アトリビューションリンク</Anchor>を参照してください。

</Accordion>

<div id="cost-tab" />

<Accordion title="「コスト」タブ">

現在、ChatGPT AdsとのコストAPI連携には対応していません。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="「広告収益」タブ">

ChatGPT Adsから広告収益データを取得することはできません。キャンペーンの最適化に向けて広告収益データを共有するには、ポストバックまたはUAシグナルを使用してください。

</Accordion>

<div id="permissions-tab" />

<Accordion title="「権限」タブ">

ChatGPT Adsのチームメンバーにデータへのアクセス権を付与するには、<strong>「アドネットワークの権限」</strong>をオンにします。オンにしたら、連携の設定、リテンションレポートやコホートレポートへのアクセス、コンバージョンと収益の集計データの閲覧など、付与する権限を個別に選択します。 ChatGPT Adsのアトリビューションを無効にしていても、権限を付与できます。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限</Anchor>を参照してください。

</Accordion>

<div id="integrate-your-website" />

## Webサイトの連携

以下の手順で、Webサイトのイベントをサーバー経由でChatGPT Adsに転送する設定を行います。

**Webサイトの連携手順：**

1. AppsFlyerのサイドメニューから、**連携** > **パートナー連携** > **Marketplace**タブを選択します。
2. ドロップダウンメニューからWebサイトアプリを選択します。
3. <strong>ChatGPT Ads（OpenAI）</strong>を検索し、**連携**をクリックします。
4. 以下の説明に沿って、「連携」タブの設定を行います。

<div id="integration-tab::2739744d" />

<Accordion title="「連携」タブ">

<div id="activate-partner-1" />

#### パートナーの有効化

**連携を有効にするには：**

<strong>「パートナーを有効にする」</strong>をオンにします。

**重要な注意：** ChatGPT Adsを利用している間は、この設定を**常にオンにしておく必要があります**。連携を無効にすると、Webサイトのイベントの転送が停止します。  
詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーの有効化</Anchor>を参照してください。

<div id="in-app-event-settings-1" />

#### アプリ内イベント設定

ChatGPT Adsにイベントのポストバックを送信するには、以下の認証情報を入力します。

* **ピクセルID：** ChatGPT Adsの広告マネージャーでピクセルを作成します。広告マネージャーアカウントのコンバージョンタブから取得してください。
* **APIキー：** Events APIの呼び出しを認証するために必要です。 ChatGPT Adsの広告マネージャーアカウントのコンバージョンタブから取得してください。

**詳細マッチングデータの共有：** オンにすると、AppsFlyerに送信されたイベント情報に詳細マッチング用のフィールドが含まれている場合、そのフィールドをChatGPT Adsと共有します。対象には、ハッシュ化されたメールアドレス、電話番号、名、姓などがあります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/advanced-matching-data-sharing">詳細マッチングデータの共有</Anchor>を参照してください。

<div id="in-app-event-postbacks-1" />

#### アプリ内イベントのポストバック

ChatGPT Adsに送信するイベントのポストバックを設定します。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">詳細はこちら</Anchor>

**イベントのポストバックを有効にするには：**

<strong>「アプリ内イベントのポストバック」</strong>をオンにします。

**イベントのマッピング**

送信するイベントをChatGPT Ads側の対応するイベントに紐付けるため、イベント名をマッピングします。 ChatGPT Adsが対応しているイベントについては、前述の標準イベントの表を参照してください。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#イベントのマッピング">詳細はこちら</Anchor>

</Accordion>

<div id="h_01KWVSPJ9WATTRLNK" />

<Accordion title="「アトリビューションリンク」タブ">

ChatGPT Ads（OpenAI）のWebサイト連携では、外部のアトリビューションリンクは使用しません。 AppsFlyer Web SDKでWebイベントを計測し、ChatGPT AdsのConversions APIに直接転送するため、リンクを使ったアトリビューションの設定は不要です。

</Accordion>

<div id="h_01KWVSPJ9WCOST" />

<Accordion title="「コスト」タブ">

ChatGPT AdsとのWebサイト連携では、コストデータは利用できません。

</Accordion>

<div id="h_01KWVSPJ9WADREV" />

<Accordion title="「広告収益」タブ">

ChatGPT AdsとのWebサイト連携では、広告収益データは利用できません。

</Accordion>

<div id="h_01KWVSPJ9WPERM" />

<Accordion title="「権限」タブ">

ChatGPT AdsとのWebサイト連携では、権限は利用できません。

</Accordion>

<div id="traits-and-limitations" />

## 特性と制限事項

| 項目 | 説明 |
| --- | --- |
| 対応国 | ChatGPT Adsの広告マネージャーを利用できる国については、<Anchor target="_blank" href="https://help.openai.com/en/articles/20001245-ads-manager-availability">対応国の一覧</Anchor>を参照してください。 |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner">パートナー連携</Anchor>

<div data-zendesk-anchors="about-the-integration=chatgpt-ads%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KWS8SS8RE2VQ275MFB7CT39J=chatgpt-ads%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 set-up-the%20integration=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01H95QTA3Z5HXW39AHAF8FMFWH=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A integrate-your-mobile-app=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%A3%E6%90%BA h_01KWVBQG0G85W6QJ8AT2520GTX=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E9%80%A3%E6%90%BA h_01KWVK5J7FBA81238JD4AD0219=integration-tab activate-partner=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01H95QTA3ZGEM34HY1A7NC8NX7=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 general-settings=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A h_01KWVKHV36H34XCHYBFRHNF8TB=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A h_01M39MMERMEBK470T0NDCVRN2E=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%A2%E3%83%BC%E3%83%89 h_01M39MP266X5KME19RBVQZRDE6=%E8%A9%B3%E7%B4%B0%E3%83%9E%E3%83%83%E3%83%81%E3%83%B3%E3%82%B0%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%85%B1%E6%9C%89 default-postbacks=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01KWVKZJ7AZ8Z4CFM8J0PV071A=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF inapp-event-settings=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01JTDP2T0BFP5WP03X5EMXVAWA=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01KWVMZC74AQSN7BDQP2QQWBT4=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01KWVK5J7FE0ZF74NGXKSASMBV=attribution-link-tab h_01_choose-your-attribution-type=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%96%B9%E6%B3%95%E3%81%AE%E9%81%B8%E6%8A%9E choose-your-attribution-type=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%96%B9%E6%B3%95%E3%81%AE%E9%81%B8%E6%8A%9E h_01_select-parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E select-parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E h_01M254BFC0V68RJ6B903D8XKD3=%E9%87%8D%E8%A6%81 h_01KWVK5J7FK8BAQKEMNA35ABPY=cost-tab h_01KWVK5J7FQRYXQ9FGCWHWY16T=ad-revenue-tab h_01KWVK5J7G3E8NSNDG4CR9FA7N=permissions-tab integrate-your-website=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA h_01KWVSJRYSQEH12C5RH7BN4CC2=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E9%80%A3%E6%90%BA h_01KWVSPJ9WJERF84ZNGTS7P0HZ=integration-tab::2739744d activate-partner::3c5a91e7=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-1 h_01KWVSPJ9WBQ2AS5JZPTJZPTRG=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96-1 inapp-event-settings::a3adef08=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A-1 h_01KWVSPJ9WV7ZQZD00ZB7T639X=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A-1 inapp-event-postbacks::c3d06354=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF-1 h_01KWVSPJ9WA7Q1M281Q5NBYHV7=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF-1 attribution-link-tab::3e2b1646=h_01KWVSPJ9WATTRLNK cost-tab::c486dc3c=h_01KWVSPJ9WCOST ad-revenue-tab::84884d8a=h_01KWVSPJ9WADREV permissions-tab::6f805250=h_01KWVSPJ9WPERM traits-and-limitations=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KX3DAS0FBTKGKE7CZJTDTY2X=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KWVT1XJ2FKP1CACRV24C1R8E=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
