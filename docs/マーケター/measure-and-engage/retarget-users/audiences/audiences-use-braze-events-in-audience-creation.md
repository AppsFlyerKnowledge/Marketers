---
title: Audiences ｜ オーディエンス作成でのBrazeイベントの活用
metadata:
  keywords:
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
  created_at: '2021-11-17T09:55:26Z'
  edited_at: '2026-11-18T18:31:17Z'
  id: 4411130243217
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/4411130243217
---
> **At a glance:** BrazeのメッセージエンゲージメントイベントをAppsFlyer Audiencesに送信し、オーディエンスの条件をより細かく定義できます。

BrazeアカウントとAppsFlyer Audiencesの間に受信接続を設定すると、BrazeのメッセージエンゲージメントイベントデータをAudiencesに取り込めます。このデータを、オーディエンスを定義する際の<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#ルールセットについて">ルールセット</Anchor>で使用できます。

> 🚧 **Important**
>
> **前提条件**
>
> * アプリにBraze SDKとAppsFlyer SDKの両方が実装されている必要があります。
> * Brazeの**Currents**機能の契約が必要です。

<div id="set-up-the-braze-incoming-connection" />

## Brazeからの受信接続の設定

Brazeからの受信接続は、以下の3つの手順で設定します。

1. [AppsFlyer SDKの設定](/docs/audiences-use-braze-events-in-audience-creation#set-up-the-appsflyer-sdk)
2. [AppsFlyerでの受信接続の作成](/docs/audiences-use-braze-events-in-audience-creation#create-an-incoming-braze-connection-in-appsflyer)
3. [BrazeでのCurrentの作成](/docs/audiences-use-braze-events-in-audience-creation#create-a-current-in-braze)

<Accordion title="AppsFlyer SDKの設定">

Brazeからの受信接続を作成するには、各ユーザーの**Braze External ID**をAppsFlyerに送信するよう、アプリのAppsFlyer SDKを設定する必要があります。以下のいずれかを使用できます。

* Braze External IDパラメータ
* CUIDフィールド

<div id="using-a-braze-external-id-parameter" />

#### **Braze External IDパラメータの使用**

AppsFlyer SDKの`setPartnerData`関数を使用し、Braze External IDを送信する専用パラメータを設定できます。以下に使用例を示します。

<Tabs>
<Tab title="Android">

```java
Map<String, Object> brazeData = new HashMap<>();
brazeData.put("external_user_id", "some-braze-external-id-value");
AppsFlyerLib.getInstance().setPartnerData("braze_int", brazeData);
```

</Tab>

<Tab title="iOS">

```objectivec
NSDictionary *brazeInfo = @{
@"external_user_id":@"some-braze-external-id-value"
};
[[AppsFlyerLib shared] setPartnerDataWithPartnerId:@"braze_int"
partnerInfo:brazeInfo];
```

</Tab>
</Tabs>

<div id="using-the-cuid-field" />

#### **CUIDフィールドの使用**

以下の条件を満たす場合は、Braze External ID専用のパラメータを設定する必要はありません。

* ユーザーごとの<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">CUID</Anchor>をAppsFlyerに送信するよう、SDKを設定している
* CUIDとBraze External IDの値が同じ

この場合、[Brazeからの受信接続を作成](/docs/audiences-use-braze-events-in-audience-creation#create-an-incoming-braze-connection-in-appsflyer)する際に、SDKパラメータで［**CUID**］を選択するだけで設定できます。

</Accordion>

<Accordion title="AppsFlyerでのBrazeからの受信接続の作成">

**以下の手順でAppsFlyerに受信接続を作成します。**

1. AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。
2. Audiencesページで［**接続＞受信**］**タブ**に移動します。
3. ［**新しい受信接続**］ボタンをクリックします。
4. 利用可能なパートナーのリストからBrazeを選択します。
5. ［**保存**］ボタンをクリックし、接続を作成します。  
   ［**接続認証情報**］ダイアログが開きます。
6. Braze側でAppsFlyer Audiencesへの接続を設定するため、以下の接続認証情報をコピーします。
   * アクセスキーID
   * シークレットアクセスキー
   * バケット名
   * フォルダーパス
7. Braze External IDの送信に使用するSDKパラメータを選択します。
   * Braze External ID
   * CUID

</Accordion>

<Accordion title="BrazeでのCurrentの作成">

**以下の手順でBrazeにCurrentを作成します。**

1. 左側メニューの［**Integration**］セクションに移動します。
2. ［**Currents**］をクリックします。
3. ［**Create Current**］ボタンをクリックします。
4. ［**Amazon S3 Data Export**］を選択します。
5. ［**Create Currents Integration**］で以下を行います。
   1. Currentの名前を入力します（例：AppsFlyer Audiences）。
   2. Currentの認証情報に問題が発生した際にBrazeから通知を受ける、チームメンバーのメールアドレスを入力します。
6. ［**Credentials**］で以下を行います。
   1. ［**AWS Secret Access Key**］を選択したままにします（デフォルト値です）。
   2. AppsFlyerからコピーした認証情報を、それぞれの欄に入力します。
   3. ［**Enable Encryption**］はオフのままにします。
7. ［**General Settings**］の［**Include events from anonymous users**］はオンのままにします。
8. ［**Message Engagement Events**］で、BrazeからAppsFlyerに送信するイベントを選択します。対応イベントの一覧は、[後述の表](/docs/audiences-use-braze-events-in-audience-creation#対応イベント)を参照してください。
9. ［Customer Behavior and User Events］で、［**Track Customer Behavior and User Events**］をオフのままにします。
10. ［**Launch Current**］ボタンをクリックして設定を保存し、BrazeのメッセージエンゲージメントイベントのAudiencesへの送信を開始します。

<div id="supported-events" />

#### 対応イベント

> 📘 **Note**
>
> **対応するBrazeイベント**
>
> * サブスクリプショングループの状態変更
> * メールのクリック
> * メールの開封
> * メールの送信
> * メールの配信完了
> * メールの迷惑メール報告
> * メールの配信停止
> * メールのバウンス
> * メールのソフトバウンス
> * プッシュ通知の開封
> * プッシュ通知の送信
> * プッシュ通知のバウンス
> * iOSフォアグラウンドプッシュ通知
> * SMS・MMSの送信

</Accordion>

<div id="using-braze-data-in-audiences" />

## AudiencesでのBrazeデータの使用

Brazeからの受信接続を設定すると、指定したエンゲージメントイベントが、オーディエンス定義用の<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#ruleset-filters">ルールセットのフィルター</Anchor>の選択肢に表示されます。

<Image align="center" alt="audiences_braze_ruleset.png" src="https://files.readme.io/71bc269433c38ba40517d54bb214bf77c3334c8b0ba1f2bd2beabb90772714b9-30205809793937.png" />

**注意：** BrazeでCurrentを開始してから、メッセージエンゲージメントイベントがAppsFlyerで利用可能になるまで、約24時間かかります。

<div data-zendesk-anchors="set-up-the-braze-incoming-connection=braze%E3%81%8B%E3%82%89%E3%81%AE%E5%8F%97%E4%BF%A1%E6%8E%A5%E7%B6%9A%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HKW0BS5H1ANWAJZTVBWDQHJH=braze%E3%81%8B%E3%82%89%E3%81%AE%E5%8F%97%E4%BF%A1%E6%8E%A5%E7%B6%9A%E3%81%AE%E8%A8%AD%E5%AE%9A using-a-braze-external-id-parameter=braze-external-id%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HKW0BS5HGB2RYGWNXT1M163C=braze-external-id%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8 using-the-cuid-field=cuid%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HKW0BS5HQJZRR60VKBCWGHQB=cuid%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8 supported-events=%E5%AF%BE%E5%BF%9C%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HKW0BS5JM8A9XFVX22KWFE3H=%E5%AF%BE%E5%BF%9C%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 using-braze-data-in-audiences=audiences%E3%81%A7%E3%81%AEbraze%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HKW0BS5JTZQ71HFE305ZT1CS=audiences%E3%81%A7%E3%81%AEbraze%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E7%94%A8" />
