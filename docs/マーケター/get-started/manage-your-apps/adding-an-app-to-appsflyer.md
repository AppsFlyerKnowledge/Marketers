---
title: AppsFlyerへのアプリの追加
metadata:
  keywords:
    - Add App
    - adding an app
    - Advertisers
    - could not add app
    - security reasons
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2016-01-20T08:57:00Z'
  edited_at: '2026-11-26T18:58:56Z'
  id: 207377436
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/207377436
---
> **概要：** AppsFlyerにアプリを追加し、インストールとアプリ内イベントのアトリビューションデータを取得する方法を説明します。取得したデータは、AppsFlyerの各種ツールで分析できます。

<div id="overview" />

## 概要

まだ管理画面にアプリを追加していない場合、AppsFlyerにログインするとアプリの初期設定ページが表示されます。アプリの初期設定では、アプリの追加からアトリビューションの準備まで、必要な手順が順番に案内されます。

<div id="entering-the-wizard-for-adding-an-app" />

### アプリ追加ウィザードの開き方

管理画面からアプリ追加ウィザードを開くか、アプリの初期設定ページからアプリを追加できます（初期設定ページからの追加はAndroidアプリとiOSアプリのみ）。

**アプリの初期設定ページからウィザードを開くには：**

* <strong>［アプリの追加］</strong>のステップで<strong>［アプリを追加］</strong>をクリックし、表示される手順に従ってアプリを追加します。

<div id="note" />

> 📘 **注意**
>
> 初期設定ページが開いていない場合は、上部メニューバーのメールアドレスのドロップダウンから<strong>［アプリの初期設定］</strong>をクリックします。

<Image align="center" alt="onboarding page.png" src="https://files.readme.io/8903839c25f12df28e1c4b488699670e2dadca83af9ddfebfc0cf4eacd2ce744-33198275479953.png" />

**管理画面からアプリ追加ウィザードを開くには：**

* 上部メニューバーの<strong>［マイアプリ］</strong>で、<strong>［＋アプリを追加］</strong>をクリックします。
* AppsFlyerのホームページで、<strong>［＋アプリを追加］</strong>をクリックします。
* 上部バーのアカウントメニュー（メールアドレスのドロップダウン）を開き、<strong>［アプリの初期設定］</strong>で<strong>［＋別のアプリを初期設定］</strong>をクリックします。

<Image align="center" alt="add an app (1).png" src="https://files.readme.io/894b7b76c1da76e2308b110266cbffeb579c551033ce302ade182c1d63fd9384-33198275483793.png" width="593px" />

<div id="adding-an-app" />

## アプリの追加

[アプリ追加ウィザードを開いたら](#アプリ追加ウィザードの開き方)、次の手順を実行します。

1. [アプリの詳細を入力](#アプリの詳細の入力)します。
2. [追加情報を入力](#追加情報の入力webアプリは対象外)します。
3. <strong>［アプリを追加］</strong>をクリックします。
4. <Anchor target="_blank" href="/marketers/ja/docs/getting-started-onboarding-for-marketers#ステップ2sdk--api実装">SDK実装</Anchor>で使用するDev keyをコピーします（後から<Anchor target="_blank" href="/marketers/ja/docs/app-settings#general-app-settings">アプリ設定</Anchor>ページでも確認できます）。
5. <strong>［完了］</strong>をクリックします。続けてアプリを追加する場合は、<strong>［＋別のアプリを追加］</strong>をクリックします。さらにアプリを追加する場合は、同じ手順を繰り返します。

<div id="note-1" />

> 📘 **注意**
>
> * アプリを追加できるのは、管理者と<Anchor target="_blank" href="/marketers/ja/docs/user-management">必要な権限を持つアカウントユーザー</Anchor>のみです。
> * 以下のアプリ追加手順では、それまでに選択した内容に応じて、表示される選択肢が異なります。

登録したアプリは管理画面に表示されます。インストールとアプリ内イベントを記録し、正しいメディアソースに成果を紐づけるには、次の操作が必要です。

* SDKを実装します。
* Partner Marketplaceで、アプリとパートナーを連携します。

初期設定を完了するための<Anchor target="_blank" href="/marketers/ja/docs/getting-started-onboarding-for-marketers">すべての手順</Anchor>を確認してください。

<div id="enter-app-details" />

### アプリの詳細の入力

アプリのプラットフォームを選択し、以下に示す必要事項を入力します。

<div id="android-androidtv-fire" />

<Accordion title="Android、AndroidTV、Fire">

このオプションは、次のプラットフォームで使用します。

* Android（モバイル）
* AndroidTV
* Amazon Fire
* Amazon Fire TV
* Kindle

<Table>
  <thead>
    <tr>
      <th>
        Google Playでの公開状況
      </th>
      <th>
        選択するケース
      </th>
      <th>
        必要な情報
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="in-store"></span>
        公開済み
      </td>
      <td>
        アプリがGoogle Playストアで公開されている場合
      </td>
      <td>
        **Google Play URL**（Google Playからコピー）

        * **例：** https://play.google.com/store/apps/details?id=com.appsflyer.adNetworkTest&hl=en&gl=GB
        * **重要！**
          * アプリが米国のGoogle Playストアで公開されて**いない**場合：
            * 上記の例のように、アプリが公開されているストアの国コードをURLに含める必要があります：**&gl=`{country_code}`**。国コードを含めないと、アプリの追加時にエラーが発生します。
            * 言語コードの指定は任意です：**&hl=`{language_code}`**
          * アプリが米国のGoogle Playストアで公開されて**いる**場合、国コードと言語コードはいずれも任意です。
      </td>
    </tr>
    <tr>
      <td><span id="pending-approval-not-published"></span>
        承認待ち／未公開
      </td>
      <td>
        アプリが未公開、またはGoogle Playの承認待ちの場合
      </td>
      <td>
        **Androidのパッケージ名**

        * **例：** com.appsflyer.adNetworkTest
        * **注意：** パッケージ名は大文字と小文字を区別します。
        * **形式：**
          * 2つ以上のセグメントで構成されていること（ドットが1つ以上あること）
          * 各セグメントの先頭が英字であること
          * 使用できる文字は英数字とアンダースコアのみ（a-z、A-Z、0-9、\_）
          * 最大100文字

        詳細は、<Anchor target="_blank" href="https://developer.android.com/studio/build/application-id">Androidの開発者向けドキュメント</Anchor>を参照してください。
      </td>
    </tr>
    <tr>
      <td><span id="third-party-store-out-of-store"></span>
        サードパーティストア／ストア外
      </td>
      <td>
        アプリがGoogle Play以外のAndroidアプリストアで公開されている、またはアプリストア以外の場所からダウンロードできる場合
      </td>
      <td>
        * **Androidのパッケージ名：** 詳しい要件は、上の行を参照してください。
        * **アプリURL：** （サードパーティのアプリストア、またはストア外の配信元からコピー）
        * **チャネル名（任意）：** そのストアや配信元用に用意したAPKのAndroidManifest.xmlに設定する一意の名前です。例：my\_apk。名前には次の条件があります。
          * 大文字と小文字を区別します。
          * <Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#dashboard-per-store-adding-the-app">アプリ追加時に**チャネル名**フィールドに入力した名前</Anchor>と一致している必要があります。

        ```xml
        <application>
             ...
             <meta-data android:name="CHANNEL" android:value="my_apk"/>
             ...
        </application>
        ```

        <div id="note-2" />

        > 📘 **注意**
        >
        > マルチストアアトリビューションでchannelパラメータを使用することは推奨していません。よりシンプルで標準的な実装にするには、代わりにaf\_storeパラメータを使用してください。

        <div id="important" />

        > 🚧 **重要！**
        >
        > アプリを複数の配信元で提供している場合（Google Play、サードパーティストア、ストア外の配信元を組み合わせている場合）は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution">Androidのマルチストアアトリビューションの設定方法</Anchor>を検討することが重要です。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="ios-tvos-macos" />

<Accordion title="iOS、tvOS、macOS">

このオプションは、次のプラットフォームで使用します。

* iOS
* tvOS
* MacOS

| App Storeでの公開状況 | 選択するケース | 必要な情報 |
| --- | --- | --- |
| <span id="in-store::f93cfa22"></span>公開済み | アプリがApp Storeで公開されている場合 | **App Store URL**（App Storeからコピー）<ul><li>**例：** https://apps.apple.com/us/app/partner-integrations/id1543229303</li><li>**注意：**<ul><li>URLには、ストアの2文字の国コードを必ず含めてください（上記URLの**us**など）。</li><li>2019年6月14日より前にApp Storeに追加されたアプリでは、URLにapps.apple.comではなくitunes.apple.comが含まれている場合があります。</li></ul></li></ul> |
| <span id="pending-approvalnot-published"></span>承認待ち／未公開 | アプリが未公開、またはApp Storeの承認待ちの場合 | アプリを申請したApp Storeの**国**<br /><br />App Storeから割り当てられた**アプリID**（先頭のidを除く）<ul><li>**例：** 1543229303</li><li>**形式：** 0～9の数字で構成される9桁または10桁の値</li></ul> |

</Accordion>

<div id="windows-xbox" />

<Accordion title="Windows">

このオプションは、次のプラットフォームで使用します。

* Windows Phone
* Windows（デスクトップ）

| Microsoft Storeでの公開状況 | 選択するケース | 必要な情報 |
| --- | --- | --- |
| 公開済み | アプリがMicrosoft Storeで公開されている場合 | **Microsoft Store URL**（Microsoft Storeからコピー）<ul><li>**例：** https://www.microsoft.com/en-us/p/wordament/9wzdncrfhwfg</li><li>**注意：** 上記URLはWindows Phoneアプリの例です。 Windowsデスクトップアプリでは、URLの形式が異なります。</li></ul>**アプリID：** 最大150文字。 |
| 承認待ち／未公開 | アプリが未公開、またはストアの承認待ちの場合 | Microsoft Storeから割り当てられた**アプリID**<ul><li>**最大文字数：** 150文字</li><li>**例：** 9wzdncrfhwfg</li><li>**注意：** アプリIDは大文字と小文字を区別します。</li></ul> |

</Accordion>

<div id="web-pba" />

<Accordion title="Web (PBA)">

<div id="note-3" />

> 📘 **注意**
>
> Webアプリは、People-Based Attribution（PBA）機能のブランドバンドルに含めるWebサイトを定義するものです。
>
> * このオプションを利用できるのは、PBAをご契約のお客様のみです。
> * PBAでは、Web訪問、Webイベント、Webサイト経由のインストールのアトリビューションを行い、チャネル、プラットフォーム、デバイスをまたぐカスタマージャーニーを一元的に把握できます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/people-based-attribution-pba-overview">こちら</Anchor>を参照してください。

**完全なURL：** トラフィックを計測するWebサイトの完全なURL。 <Anchor target="_blank" href="/marketers/ja/docs/onboarding-guide-to-people-based-attribution#2">PBA Web SDK</Anchor>を実装済み、または実装予定のWebサイトを指定します。

<Image align="center" alt="URL_diagram" src="https://files.readme.io/4824e5d8cceb8d2b55841e142f698d8afd6de43bac0dc2f25258288fc704a63d-30306774125457.png" width="377px" />

含める要素：

* スキーム
* サブドメイン［任意］
* ドメイン名
* トップレベルドメイン
* パス［任意］：Webサイト内の特定のディレクトリやページのアドレス

**アプリ名：** アプリに付ける名前

* 最大文字数：100文字
* XSSタグは使用不可

<div id="important-1" />

> 🚧 **重要！**
>
> Webアプリの作成後にプロパティ（URLとアプリ名）を変更するには、アプリを削除して作成し直す必要があります。**そのため、そのアプリが属する**<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#what-happens-if-i-delete-a-bundle">**ブランドバンドルも削除**</Anchor>**する必要があります。**

**次のステップ：**

* 作成したWebアプリを<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings">PBAブランドバンドル</Anchor>に追加すると、PBAダッシュボードに表示されます。
  * バンドルの作成前に、ブランドバンドルに含めるすべてのモバイルアプリがアカウントに追加されていることを確認してください。
* Webアプリに指定したWebサイトに<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide">PBA Web SDKを実装</Anchor>して、計測データの送信を開始します。

</Accordion>

<div id="web" />

<Accordion title="Web">

Webプラットフォームを選択して新しいWebアプリを作成すると、Web Performance MeasurementでWebサイトへの訪問とコンバージョンを計測できます。

<div id="before-you-begin" />

#### **事前準備**

* 従来のPeople-Based Attribution（PBA）のWebアプリは、**Web (PBA)** に「従来版」と表示されます。
* 従来のPBA Webアプリから移行する場合は、既存のPBA Web Dev Keyを使用できます。

<div id="to-add-a-web-app" />

#### **Webアプリを追加するには**

1. **［マイアプリ］**＞<strong>［アプリを追加］</strong>に移動します。
2. <strong>［Webサイト］</strong>を選択します。
3. 次の項目を入力します。

**アプリ名**：Webアプリに付ける名前。

* **文字数：** 1～100文字
* **使用できる文字：** 文字（すべての言語）、数字、スペース（先頭と末尾を除く）、および次の記号：. - \_ :
* **使用できない文字：**; \`{ }\` $ &lt; > \` \

**例：** My Online Store、Corporate Website 2024、E-Commerce\_Production

**プライマリドメイン（完全なURL）**：Webサイトのプライマリドメイン。 Webアプリの作成時に設定する項目で、後から変更することはできません。

* **形式：** 有効なドメイン名のみ（プロトコル、パス、ポートを除く）
* **文字数：** 最大500文字
* **処理：** AppsFlyerは次の処理を自動的に行います。
  * http://またはhttps://を削除
  * 末尾のスラッシュを削除
  * ドメインを小文字に変換
* **変更の可否：** アプリ作成後は編集不可

**重要：** プライマリドメインを変更するには、Webアプリを削除して作成し直す必要があります。その場合、過去のデータとの連続性が失われます。

**例：**

* [https://shop.example.com/checkout](https://shop.example.com/checkout)→shop.example.comとして保存→アプリID：website-shop.example.com
* example.com/→example.comとして保存→アプリID：[website-example.com](http://website-example.com)

**アプリID**：プライマリドメインを基に、AppsFlyerがWebアプリ用に作成する一意のID。

* 次の形式で自動生成されます：website-`<primary_domain>`
* 例：website-shop.example.com

**Web SDK ID**：Web SDKがアトリビューションに使用する識別子（以前の名称はweb\_dev\_key）。

アプリの作成時には、次の2つのオプションがあります。

**オプション1：新規生成（デフォルト）**

* 新しいWeb SDK IDを自動的に作成します。
* 形式：website-`{yourdomain.com}`
* 例：website-shop.example.com
* **用途：** Webアトリビューションを新規に実装する場合

**オプション2：既存のPBA Dev keyを再利用**

* 既存のPBA（People-Based Attribution）WebアプリのDev keyをドロップダウンから選択します。
* Webサイトのコードを変更せずに移行できます。
* **用途：** 従来のPBAから新しいWebアトリビューションソリューションに移行する場合

**注意：** PBA Dev Keyを再利用すると、**Webサイト側の実装を変更せずに、PBAから新しいWebアプリへ移行できます。**

各PBA Dev keyを割り当てられるWebアプリは**1つのみ**です。あるWebアプリに使用したPBA Dev keyは、他のWebアプリでは使用できなくなります。

* **文字数：** 1～550文字
* **変更の可否：** アプリ作成後は変更不可
* **PBAからの移行：** ドロップダウンには、このアカウントのPBA WebアプリのDev keyのみが表示されます。

**通貨**：アプリのレポートに使用する通貨。

* ISO 4217の標準通貨コード（例：USD、EUR、GBP、ILS）
* ドロップダウンから選択
* 必須項目

**［タイムゾーン］**：アプリのレポートに使用するタイムゾーン。

* IANAタイムゾーン形式（例：America/New\_York、Europe/London、Asia/Tokyo）
* ドロップダウンから選択
* 必須項目

4. <strong>［アプリを作成］</strong>をクリックします。

**制限事項**

* アプリを作成した後は、**プライマリドメインを変更できません**。
* プライマリドメインは、種類が**PRIMARY**のドメインとして<strong>［除外ドメイン］</strong>に自動的に追加されます。

従来の**Web Dev Keyを再利用できる新しいWebアプリは、1つのみ**です。

<div id="note-4" />

> 📘 **注意**
>
> Webアトリビューションの設定について詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings">こちら</Anchor>を参照してください。

</Accordion>

<div id="roku" />

<Accordion title="Roku">

**アプリ名：** <Anchor target="_blank" href="https://developer.roku.com/developer">Roku Developer Dashboard</Anchor>からコピーしたチャネル名。

* **例：** My Roku channel
* **形式：**
  * 最大100文字
  * XSSタグは使用不可

**チャネルID：** Rokuがチャネルに割り当てた数値のID。

* **形式：**
  * 数字（0～9）
  * 最大文字数：50文字
* **確認方法**
  * <Anchor target="_blank" href="https://developer.roku.com/developer">Roku Developer Dashboard</Anchor>で、AppsFlyerに追加するチャネルの名前をクリックします。そのチャネルのPreview & Publishページが開きます。
  * ページURLの末尾にある数字がチャネルIDです。

    <Image align="center" alt="" src="https://files.readme.io/89f6513eee03558a9dc8e465fe67953780074477fc0fe20675b721d8116671af-33198275490577.png" />

</Accordion>

<div id="amazon-vega-os" />

<Accordion title="Amazon Vega OS">

**アプリ名：** アプリに付ける名前。

**アプリID：** アプリのID。逆DNS表記を使用します：`<tld>`.`<company_name>`.`<app_name>`  
2つ以上のセグメントが必要です。各セグメントは英字で始まり、その後に次の文字を使用できます：`A-Z` `a-z` `0-9.` `-`  

例：com.company.my\_app

詳細は、<Anchor target="_blank" href="https://developer.amazon.com/docs/vega/0.21/manifest-package.html#fields">Amazon Vega OSのドキュメント</Anchor>の「id」フィールドを参照してください。

</Accordion>

<div id="vizio-smartcast" />

<Accordion title="Vizio SmartCast">

**アプリ名：** アプリに付ける名前。

**アプリID：** Vizioで認識されるアプリのID。 `vizio.`で始まります。その後に、次の文字で構成される2～10文字の文字列が続きます：`A-Z` `a-z` `0-9.` `-`。アプリIDの確認が必要な場合は、Vizioの担当者にお問い合わせください。

</Accordion>

<div id="samsung-tizen" />

<Accordion title="Samsung Tizen">

**アプリ名：** アプリに付ける名前。

**アプリID：** Samsungがアプリに割り当てたバンドルID。英字の`G`で始まり、その後に8～15桁の数字が続きます。アプリIDを取得するには：

1. こちらの[リンク](https://developer.samsung.com/tv-seller-office/guides/overview.html)からSamsung TV Seller Officeにログインします。

   1. 開発者URLを入力します。
2. バンドルIDが自動生成され、表示されます。このIDを使用して、アプリストアのURLにアクセスできます。
3. 問題がある場合は、Seller OfficeのIssue Boardでチケットを作成してください。

注意：アプリ固有のストアWebページにアクセスするには、URL「[https://www.samsung.com/us/appstore/app/](https://www.samsung.com/us/appstore/app/)」の末尾にバンドルIDを追加します。

例えば、バンドルIDが「G15147002586」の場合、ページのURLは「[https://www.samsung.com/us/appstore/app/G15147002586/](https://www.samsung.com/us/appstore/app/G15147002586/)」になります。そのページのメタデータに、開発者URL、バンドルID、アプリストアIDが表示されます。

<Image align="center" alt="" src="https://files.readme.io/ee4b192abab24e064013a4a034bda38fb3ed49497ae333e327e1b78dd05d5349-33198275491729.png" />

</Accordion>

<div id="lg-webos" />

<Accordion title="LG WebOS">

**アプリ名：** アプリに付ける名前。

**アプリID：** LG WebOSのアプリID。

* **形式：**
  * 最大50文字
  * `A-Z` `a-z._`の文字を使用した、バンドルIDのような形式。先頭は英字である必要があります。
* **例：** com.my-company.app

アプリIDの確認が必要な場合は、LB WebOSの担当者にお問い合わせください。

</Accordion>

<div id="playstation" />

<Accordion title="PlayStation">

**アプリ名：** アプリに付ける名前。

**アプリID：** PlayStationのコンセプトID。ゲームやその他のコンテンツのコンセプトに割り当てられる一意の識別子です。 PlayStation StoreのURLに、5～9桁の数字として含まれています。アプリのストアURLの末尾で確認できます。

<Image align="center" alt="playstation_app_id_url.png" src="https://files.readme.io/df92705244e55e7adc44a88076556609983ec3dff89c03df77e19f0f1a061bbb-33198323434513.png" />

</Accordion>

<div id="vidaa" />

<Accordion title="Vidaa">

**アプリ名：** アプリに付ける名前。

**アプリID：** VidaaのアプリID。最大50文字。

</Accordion>

<div id="steam" />

<Accordion title="Steam">

**アプリ名：** アプリに付ける名前。

**アプリID：** SteamのアプリID。 SteamストアのURLに含まれる5～8桁の数字です。

<Image align="center" alt="steam_store_app_url.png" src="https://files.readme.io/4976c0323eab0c08b61d4a1a7a75ebf7ea9fcd819176ff574421f0de4d8c614c-33198275497617.png" />

</Accordion>

<div id="meta-quest" />

<Accordion title="Meta Quest (Oculus)">

**アプリ名：** アプリに付ける名前。

**アプリID：** Meta QuestのアプリID。アプリのダウンロード元となるMetaのアプリストアURLの末尾に含まれています。次の文字で構成される3～50文字の値です：`A-Z` `a-z0-9._-`。

<Image align="center" alt="" src="https://files.readme.io/1938b3f89b866ebdd3452367d7410c423ce57372544a801ca3d1b409f3bff541-33198323442449.png" width="397px" />

</Accordion>

<div id="nintendo-switch" />

<Accordion title="Nintendo Switch">

**アプリ名：** アプリに付ける名前。

**アプリID：** Nintendo SwitchのアプリID。アプリのダウンロード元となるストアURLの末尾に含まれています。 14桁の数字で構成されます。

* **例：** 70010000012345

</Accordion>

<div id="xbox" />

<Accordion title="Xbox">

**アプリ名：** アプリに付ける名前。

**アプリID：** XboxのアプリID。アプリのダウンロード元となるXboxストアのURLの末尾に含まれています。 12文字の英数字のみで構成されます（`A-Z` `a-z0-9`）。

<Image align="center" alt="" src="https://files.readme.io/c33ffcb35d4488b9340cfa8b475097eab7b79bfeaf94e8cf8ce6478dda07d341-33198275505041.png" />

**注意：** アプリIDは大文字と小文字を区別します。

</Accordion>

<div id="epic-games" />

<Accordion title="Epic Games">

**アプリ名：** アプリに付ける名前。

**アプリID：** Epic GamesのアプリID。アプリのダウンロード元となるストアに表示されています。次の文字で構成される3～50文字の値です：`A-Z` `a-z0-9._-`。

<Image align="center" alt="" src="https://files.readme.io/81d1f043c8a7ef5e367a62d564f8c6241c6057445363b21286e3f72ad4210cf6-33198275508497.png" />

</Accordion>

<div id="native-pc" />

<Accordion title="Native PC">

**アプリ名：** アプリに付ける名前。

**アプリID：** ネイティブPCアプリのID。次の文字で構成される3～50文字の値です：`A-Z` `a-z0-9._-`。

</Accordion>

<div id="enter-additional-information-not-applicable-to-web-apps" />

### 追加情報の入力（Webアプリは対象外）：

<Image align="center" alt="" src="https://files.readme.io/561aea51bbfaa733721040706cac2b9520e35cfe71027fa34d08ed7890baf00c-33198323448081.png" width="559px" />

<div id="select-currency" />

#### **通貨の選択**

このアプリのデータを管理画面に表示する際の通貨を選択します。収益や広告費のイベントは、イベント発生時の為替レートを使用して、この通貨に換算されます。アプリの通貨設定とその影響については、<Anchor target="_blank" href="/marketers/ja/docs/app-settings#localization-currency">こちら</Anchor>を参照してください。

<div id="important-2" />

> 🚧 **重要！**
>
> アプリで使用する通貨は慎重に選択してください。広告費や収益が記録された後は、変更できません。

<div id="select-timezone" />

#### **タイムゾーンの選択**

ここで選択するタイムゾーンを、他のアトリビューションパートナー（Meta広告やGoogle広告など）で設定したタイムゾーンに合わせてください。これにより、AppsFlyer管理画面のレポートデータと、各パートナーから取得するデータの差を最小限に抑えられます。

<div id="note-5" />

> 📘 **注意**
>
> * タイムゾーンを設定すると、翌日まで設定がロックされ、変更できなくなります。
> * アプリのタイムゾーン設定とその影響については、<Anchor target="_blank" href="/marketers/ja/docs/changing-app-time-zone-settings">こちら</Anchor>を参照してください。

<div id="define-app-audience" />

#### **アプリの対象ユーザーの設定**

アプリが子ども向け、または子どもと大人の両方を対象としているかどうかを、<strong>［はい］</strong>または<strong>［いいえ］</strong>で選択します。  
<strong>［はい］</strong>を選択した場合：

1. 子ども向けアプリのコンプライアンス対応に関する<Anchor target="_blank" href="https://www.appsflyer.com/gatedpdfs/KidsAppsComplianceGuide_03_22.pdf">ガイド</Anchor>を開いてお読みください。
2. ガイドを読み、記載されている対策を実施することを確認するチェックボックスを選択します。

<div id="note-6" />

> 📘 **注意**
>
> * アプリを追加してから2週間後に、子ども向けアプリのプライバシー保護対策を実施したことを確認する通知が届きます。確認を行うと、確認完了のメッセージが表示されます。確認完了のメッセージは通知センターからいつでも確認できます。確認の詳細は<Anchor target="_blank" href="/marketers/ja/docs/audit-log">監査ログ</Anchor>でも確認できます。
> * <Anchor target="_blank" href="/marketers/ja/docs/child-directed-apps-faq">子ども向けアプリに関するよくある質問</Anchor>を参照してください。

<div id="manage-your-apps-in-bulk-via-api" />

#### APIによるアプリの一括管理

アカウント管理者は、管理画面の主な機能に対応した専用APIを使用して、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/app-management-v2-overview">複数のアプリを一括管理</Anchor>できます。アプリの追加・削除、アプリ設定の更新などに対応しています。 APIにも、管理画面と同じエラーチェックの仕組みが組み込まれています。

<div id="note-7" />

> 📘 **注意**
>
> 現時点でAPIによるアプリの追加とアプリ設定の更新に対応しているのは、モバイルアプリのみです。アプリの削除は、すべてのプラットフォームで可能です。

<div id="add-a-debug-or-testing-app" />

### デバッグ用・テスト用アプリの追加

開発者が**デバッグ用**、**サンドボックス用**、または**テスト用のアプリ**を作成した場合は、そのアプリを管理画面に追加する必要があります。開発者がアプリのテストを開始すると、そのアプリのダッシュボードにデータが表示されます。

<div id="note-8" />

> 📘 **注意**
>
> App Storeでまだ公開されておらず、有効なApp Store IDがないiOSアプリでも、**仮のiOS App Store ID**を使用してアプリを追加すれば、SDKのテストを進められます。これにより、App Storeに実際に掲載しなくてもSDKの実装とテストが可能になります。

デバッグ用アプリの作成と管理画面への追加に関する開発者向けの手順は、以下を参照してください。

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/testing-android#creating-an-android-debug-app">Android向けの手順</Anchor>
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/testing-ios#creating-an-ios-debug-app">iOS向けの手順</Anchor>

<div id="about-pending-apps" />

## 保留中のアプリについて

AppsFlyer SDKの動作確認のためにデバッグを行う際は、保留中のアプリを利用すると便利です。

管理画面上のアプリのステータスが保留中であっても、データの収集と計測には影響しません。アプリがストアで公開済みか保留中かにかかわらず、ユーザーがアプリをインストールして利用すると、インストールとアプリ内イベントのデータが同じように管理画面に記録されます。

保留中のアプリが公開されると、AppsFlyerが検知してステータスを自動更新するため、アプリを追加し直す必要はありません。保留中のアプリと、必要に応じてステータスを手動更新する手順については、<Anchor target="_blank" href="/marketers/ja/docs/why-is-my-app-still-pending">こちら</Anchor>を参照してください。

<div id="troubleshooting" />

## トラブルシューティング

よくある問題の解決方法を紹介します。

<div id="app-wasnt-added" />

<Accordion title="アプリが追加されなかった">

このエラーが発生した場合は、担当のCSMにお問い合わせいただくか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールをお送りください。

</Accordion>

<div id="app-not-in-the-store" />

<Accordion title="ストアにアプリが見つからない">

アプリ名やIDが正しいこと、およびストアのURLを正しくコピーしていることを確認してください。

</Accordion>

<div id="cant-access-marketplace" />

<Accordion title="ストアにアクセスできない">

米国以外のストアからAndroidアプリを追加する際に、このエラーが発生する場合があります。解決するには、次の手順を実行します。

1. 上記の手順に従い、ステータスを<strong>［承認待ち／未公開］</strong>としてアプリを追加します。
2. AppsFlyerの<strong>［アプリ設定］</strong>ページに移動します。
3. <strong>［アプリストアの国］</strong>を正しい国（日本など）に変更します。

</Accordion>

<div id="something-went-wrong" />

<Accordion title="問題が発生しました。もう一度お試しください。">

このエラーの原因として、Androidアプリを国コードなしで追加しようとしている可能性があります（米国のGoogle Playストアで公開されて**いない**アプリの場合）。解決方法の詳細は、[上記](/docs/adding-an-app-to-appsflyer#in-store)を参照してください。

</Accordion>

<div id="my-ios-app" />

<Accordion title="iOSアプリがApp Storeから削除されました。それでもインストールが記録されるのはなぜですか？">

以前そのアプリを端末にインストールしたことがあるユーザーは、OSを通じて再インストールできるためです。 App Storeでの提供が終了していても、ユーザーがアプリをインストールできる場合があり、そのインストールはAppsFlyerでカウントされます。

</Accordion>

<div id="other-information" />

## その他の情報

<div id="product-line" />

<Accordion title="プロダクトライン">

アプリをプロダクトラインに追加したり、プロダクトラインから除外したりできます。プロダクトラインと利用できる機能について詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/product-line-group-apps-for-cross-platform-attribution">こちら</Anchor>を参照してください。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H8Y09SSKZS2RHM35JT16ESKM=%E6%A6%82%E8%A6%81 entering-the-wizard-for-adding-an-app=%E3%82%A2%E3%83%97%E3%83%AA%E8%BF%BD%E5%8A%A0%E3%82%A6%E3%82%A3%E3%82%B6%E3%83%BC%E3%83%89%E3%81%AE%E9%96%8B%E3%81%8D%E6%96%B9 01H8Y0K9EHWH05DB5K02ASJG11=%E3%82%A2%E3%83%97%E3%83%AA%E8%BF%BD%E5%8A%A0%E3%82%A6%E3%82%A3%E3%82%B6%E3%83%BC%E3%83%89%E3%81%AE%E9%96%8B%E3%81%8D%E6%96%B9 01H8F2TENNWXADKVZFHY9SE8JC=%E6%B3%A8%E6%84%8F adding-an-app=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 01H8ECFB7V0DCNE0ZKPZ2GCVMP=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 01H81661SR41SQFZZ0AW6K2EDM=%E6%B3%A8%E6%84%8F-1 enter-app-details=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%A9%B3%E7%B4%B0%E3%81%AE%E5%85%A5%E5%8A%9B 01H815FE64VZZS9WGJSC8VY74D=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%A9%B3%E7%B4%B0%E3%81%AE%E5%85%A5%E5%8A%9B 01H815FE64CXEHWTV40NVYQHGJ=android-androidtv-fire h_01KRB930DZ2NRYBZSERSG7WB3A=%E6%B3%A8%E6%84%8F-2 01H815FE641Q6N5JY5846QE59Y=%E9%87%8D%E8%A6%81 01H815FE64X0SPA71TBQ9T4ZVB=ios-tvos-macos 01H815FE64ZZA2N1XQFBRXVF41=windows-xbox 01H815FE64XZKDJW1CX5R1JE1T=web-pba 01H815FE646GWA7KJ83KTGHH05=%E6%B3%A8%E6%84%8F-3 01H815FE65R1Z06TJR0DNC8PFY=%E9%87%8D%E8%A6%81-1 h_01KGEPG8V7ZZ6V2EYYPES0QM77=web before-you-begin=%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99 h_01KGPM33BA6AJSX32CTN808AXM=%E4%BA%8B%E5%89%8D%E6%BA%96%E5%82%99 to-add-a-web-app=web%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01KGPM3GTYJJ0ARD3R1XHVAQ8F=web%E3%82%A2%E3%83%97%E3%83%AA%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01KGPM5TTNSECSWEAQY5VH7DTY=%E6%B3%A8%E6%84%8F-4 01H815FE65X37H40AN99EZJ940=roku h_01KDJP1G4QZHAKH13M5D3CD793=amazon-vega-os 01H815FE654W6D4FCANR1DET8A=vizio-smartcast 01H815FE65J6T610QQXWJS0CJS=samsung-tizen 01H815FE65CRW81AD1006KHGV4=lg-webos 01H815FE65ESQZ56C8B4HG9P8M=playstation 01H815FE65483DV8MD4STH3QTR=vidaa 01H815FE655PZS1H9YW95X1R53=steam 01H815FE655XP075WYRVVFKD4F=meta-quest 01H815FE65XJEVHNT45SHGWJS4=nintendo-switch 01H815FE6598PD87PNBE7MFEQ8=xbox 01H815FE658WJCB1ZCPGAD4GGS=epic-games 01H815FE652P3HCWY2PEDJJARM=native-pc enter-additional-information-not-applicable-to-web-apps=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1%E3%81%AE%E5%85%A5%E5%8A%9Bweb%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AF%E5%AF%BE%E8%B1%A1%E5%A4%96 01H815FE65AWE8VKV9FYJ7N8MV=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1%E3%81%AE%E5%85%A5%E5%8A%9Bweb%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AF%E5%AF%BE%E8%B1%A1%E5%A4%96 select-currency=%E9%80%9A%E8%B2%A8%E3%81%AE%E9%81%B8%E6%8A%9E h_01HHCFD94K6PGQRED6Z6KXKRQF=%E9%80%9A%E8%B2%A8%E3%81%AE%E9%81%B8%E6%8A%9E 01H815FE65X7BCFKH1EEFA91GQ=%E9%87%8D%E8%A6%81-2 select-timezone=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E h_01HHCFDE25S92GZ9TPGQW4PXHV=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E h_01HMNSSBP2EFXCVW290MKW1EFV=%E6%B3%A8%E6%84%8F-5 define-app-audience=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E5%AF%BE%E8%B1%A1%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HHCFDRNFDERZZV3TT8BVXMB4=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E5%AF%BE%E8%B1%A1%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01H9MYF17VNBETQ0HS745EJ85H=%E6%B3%A8%E6%84%8F-6 manage-your-apps-in-bulk-via-api=api%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%B8%80%E6%8B%AC%E7%AE%A1%E7%90%86 h_01HR3Z81NXCAZKK26HWCN5VD9D=api%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%B8%80%E6%8B%AC%E7%AE%A1%E7%90%86 h_01HR3ZJW7YD4B8WV0NW9MX6EVP=%E6%B3%A8%E6%84%8F-7 add-debug-or-testing-app=%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E7%94%A8%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 h_01K2F8JX66F614HF8D5MWQ26P7=%E3%83%87%E3%83%90%E3%83%83%E3%82%B0%E7%94%A8%E3%83%86%E3%82%B9%E3%83%88%E7%94%A8%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 ios-dummy-app-id-note=%E6%B3%A8%E6%84%8F-8 h_01K2F8JX662XEY0A47DZG6DHWQ=%E6%B3%A8%E6%84%8F-8 about-pending-apps=%E4%BF%9D%E7%95%99%E4%B8%AD%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H815FE65MYPABC3DTVEMA8E9=%E4%BF%9D%E7%95%99%E4%B8%AD%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 troubleshooting=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 01H815FE655HS8EA4R00D0VCYD=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 01H815FE65V2GYP0Q612512DE0=app-wasnt-added 01H815FE65A0HPTVVCT42QQA6M=app-not-in-the-store 01H815FE65EN3PBSH5BKRGNNXD=cant-access-marketplace 01H815FE65FR4ATDA4CVX2FW9N=something-went-wrong h_01JNK9HB2ZWQ78XK9B33QWHV49=my-ios-app other-information=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%83%85%E5%A0%B1 h_01K7KSRWCB1Y89T21JFJR42VAJ=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%83%85%E5%A0%B1 h_01K7KSPDSSG8CRCQB5V545Y12Z=product-line" />
