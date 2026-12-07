---
title: Data Collaboration Platform（DCP） ｜ Salesforce Data Cloudとの連携
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Data Clean Room
  created_at: '2024-02-29T14:30:51Z'
  edited_at: '2026-11-18T15:03:26Z'
  id: 22977208909969
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/22977208909969
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** Salesforce Data Cloudと連携すると、ボタン操作だけでファーストパーティデータをAppsFlyerのData Collaboration Platformに取り込めます。

<div id="before-you-begin" />

> 🚧 **開始前の準備**
>
> Salesforce Data Cloudと連携する前に、Salesforce AppExchangeから**AppsFlyerアプリ拡張機能をインストール**する必要があります。この操作は、AppExchangeパッケージをダウンロードする権限を持つSalesforceの管理者が行ってください。
>
> 1. Salesforce AppExchangeの<Anchor target="_blank" href="https://appexchange.salesforce.com/appxListingDetail?listingId=6c756ddf-777c-42fc-9eaf-d96ca36ed2e3">AppsFlyerの掲載ページ</Anchor>を開きます。
> 2. 「**今すぐ入手**」をクリックします。
> 3. <Anchor target="_blank" href="https://developer.salesforce.com/docs/atlas.en-us.appExchangeInstallGuide.meta/appExchangeInstallGuide/appexchange_install_installation.htm">アプリケーションのインストールガイド</Anchor>に記載された手順に従います。
>
> インストールが正常に完了すれば、準備は完了です。パッケージの追加設定は必要ありません。

<div id="set-up-the-integration" />

## 連携の設定

Salesforce Data Cloudへの接続を作成し、その後ソースを作成します。 Salesforceアカウントの認証に必要な接続は1つだけです。この接続を使用して、Salesforceのテーブルを基に複数のソースを作成できます。

<div id="note" />

> 📘 **注意**
>
> Salesforce Data Cloudへの接続をすでに設定している場合は、別の接続を作成することはできません。

<div id="create-a-salesforce-data-cloud-connection" />

### Salesforce Data Cloudへの接続の作成

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。
2. ページ右上の**接続を管理** > 「**+ 新規接続**」をクリックします。
3. 「**新規接続**」ダイアログで、**データプロバイダー** > 「**Salesforce Data Cloud**」を選択します。  

   <Image align="center" alt="salesforce-data-cloud-new-connection.jpg" src="https://files.readme.io/6b240e0cff3f0bc9e6b7f6eaf45520a78252e1619769a696855e8d68d322ce60-23301617982353.jpg" width="517px" />
4. 「**Salesforceにログイン**」をクリックします。
5. 認証手順を進め、SalesforceからAppsFlyerへのアクセスを許可します。   
   **注意：** 認証に失敗すると、再試行できるように「**新規接続**」ダイアログに戻ります。
6. 認証が完了すると、「**新規接続**」ダイアログに戻り、Salesforceへの接続が有効であることが表示されます。続いて、ソースを作成できます。
7. 「**ソースを作成**」をクリックし、[以下の手順](#salesforce-data-cloudのソースの作成)に従ってSalesforce Data Cloudのソースを作成します。

<div id="create-a-salesforce-data-cloud-source" />

### Salesforce Data Cloudのソースの作成

Salesforceアカウントの認証とSalesforce Data Cloudへの接続設定が完了したら、次にソースを作成します。更新を行うたびに、これらのソースから必要なデータがAppsFlyerに提供されます。

以下のいずれかの方法で、「**ソース**」タブにアクセスします。

* 前の手順の完了後に、「**ソースを作成**」をクリックします。
* AppsFlyerのサイドメニューから**コラボレーション** > 「**Data Clean Room**」を開き、ページ右上の「**+ 新規ソース**」をクリックします。

<div id="note-1" />

> 📘 **注意**
>
> ソースの作成時は、送信が制限されているデータがAppsFlyerに送られないようにしてください。

**ソースを作成するには：**

1. **ソース名の設定：** <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#1-name-the-source">ソースの名前</Anchor>を入力し、「**次へ**」をクリックします。
2. **ソースの保存場所の設定：**
   * **接続の選択：** 接続を追加すると、Salesforce Data Cloudが自動入力されます。自動入力されない場合は、接続リストから選択してください。
   * **テーブルまたはビュー：** Salesforce Data Cloudへの接続を選択すると、Salesforceアカウントのテーブル名とビューが自動的に表示されます。テーブルまたはビューを選択し、「**次へ**」をクリックします。  

     <Image align="center" alt="create-source-sf-3-steps.jpg" src="https://files.readme.io/44549ef1cd59b99610944c604c1cdfd4d598352cd106877fab3a301ce14650f8-23306070497169.jpg" />
3. **ソーススキーマの設定：** テーブルまたはビューを選択すると、フィールド名とフィールドタイプが自動入力されます。フィールドタイプは編集できます。不要なフィールドは、行の末尾にあるごみ箱アイコンを選択して削除できます。  
   **注意：** 少なくとも1つのフィールドタイプを識別子として設定してください。例えば、CUID、プラットフォームID、AppsFlyer ID、SHA256でハッシュ化したIDなどが該当します。
4. 「**保存**」をクリックします。作成したソースが既存のソース一覧に表示されます。

<div data-zendesk-anchors="h_01HPKB2ERPGD2PS4JBSDGYW3MC=%E9%96%8B%E5%A7%8B%E5%89%8D%E3%81%AE%E6%BA%96%E5%82%99 set-up-the-integration=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A 01HRW9TK3YZV32CXRM6Q2HCHS4=%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A 01HRSFKVQNJ264M16A9X9AEP53=%E6%B3%A8%E6%84%8F create-a-salesforce-data-cloud-connection=salesforce-data-cloud%E3%81%B8%E3%81%AE%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 h_01HRSDCVMHQ6C5R6R4S5XRT5KQ=salesforce-data-cloud%E3%81%B8%E3%81%AE%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90 create-a-salesforce-data-cloud-source=salesforce-data-cloud%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HRSG0P4Q38WHGQWBY3S3D11W=salesforce-data-cloud%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HRVPJ801B0VC879APZCGKDNE=%E6%B3%A8%E6%84%8F-1" />
