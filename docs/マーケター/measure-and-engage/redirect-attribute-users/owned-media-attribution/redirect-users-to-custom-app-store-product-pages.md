---
title: ストアのカスタムページへのユーザー誘導
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Marketers
    - OneLink
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Agencies
    - OneLink
  created_at: '2021-08-26T07:25:53Z'
  edited_at: '2026-11-26T15:00:43Z'
  id: 4406217556625
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/4406217556625
---
> **概要：** ユーザーを、Google Playのストアのカスタム掲載情報や、App Storeのカスタムプロダクトページに誘導します。ストアのカスタムページに関するAppsFlyerのデータを活用して、キャンペーンを最適化します。

<div id="overview" />

## 概要

Google Playの「ストアのカスタム掲載情報」とAppleのApp Storeの「カスタムプロダクトページ」（この記事では、両者を「ストアのカスタムページ」と総称します）を使用すると、アプリの所有者は、Google PlayやApp Storeの通常のページとは別に、アプリ内のさまざまな機能やコンテンツを紹介するページを作成できます。ストアのカスタムページには、通常のストアページとは異なるプロモーション用テキスト、スクリーンショット、プレビューを掲載できます。

Google Playでは、最大50個のカスタムページを作成できます。 App Storeでは、最大35個まで作成できます。

AppsFlyerのOneLink URLや単一プラットフォーム用の計測リンクで、ユーザーをストアのカスタムページへ誘導できます。ターゲット層に応じて、ユーザーの関心や状況に合った体験を提供できます。

ストアのカスタムページに関するデータは、AppsFlyer管理画面とローデータレポートで確認できます。確認方法は、次のセクションで説明します。このデータを活用して、A/Bテストを実施し、キャンペーンやプロダクトページを最適化できます。

<div id="data-availability" />

## データの確認方法

<div id="dashboard" />

<Accordion title="ダッシュボード">

App Storeのカスタムプロダクトページの集計データは、Overview dashboardで確認できます。 Google Playのストアのカスタム掲載情報のデータにも、近日中に対応予定です。

**データの確認手順**：

* Overview dashboardで、グループ化のディメンションに［**ストアプロダクトページ**］を追加します。  
  ダッシュボードのグラフや表に、ストアのカスタムページ別のデータが表示されます。

</Accordion>

<div id="raw-data" />

<Accordion title="ローデータ">

ローデータは、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview#reporting-tools-characteristics-and-features">AppsFlyerのレポートツール</Anchor>から取得できます。

レポートでは、`store_product_page`フィールドに、ユーザーが誘導されたカスタムページが表示されます。

</Accordion>

<div id="setup" />

## 設定

<div id="google-play" />

<Accordion title="Google Play">

Google Playのストアのカスタム掲載情報へのリダイレクトは、次のいずれかの方法で設定できます。

* OneLink管理画面を使用します。
* OneLink URLまたは単一プラットフォーム用の計測リンクに`af_android_store_csl`パラメータを追加し、Google Consoleで選択したストアのカスタム掲載情報に対応する値を設定します。例：`af_android_store_csl=abc123`

<span id="use-the-onelink-ui-google-play"></span>**注意：** Google Chromeなど一部のブラウザのシステム変更により、ストアのカスタム掲載情報へのリダイレクト時に、Google Playのアプリ版ではなくWeb版で、その掲載情報が表示される場合があります。

<div id="use-the-onelink-uigoogle-play" />

#### OneLink管理画面での設定｜Google Play

前提条件：

* Google Consoleでストアのカスタム掲載情報が作成済みであること。  
  **注意**：Google Consoleでは、固有のURLパラメータを使用してアクセスするように、ストアのカスタム掲載情報を設定する必要があります。
* <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#onelinkリンクの作成">OneLinkカスタムリンク</Anchor>

**OneLinkカスタムリンクに、ストアのカスタム掲載情報へのリダイレクトを追加する手順**：

1. OneLinkカスタムリンクの［**ディープリンクとリダイレクト**］セクション**に移動します。**
2. 下にスクロールし、［**アプリがインストールされていない場合**］の設定に移動します。  
   <Image align="center" alt="android_cpp.png" src="https://files.readme.io/d354feb4d47171b14f0612011b7a52b579bd9062a87544095df226ba58c57ec6-11591784334865.png" />
3. Androidの［**リダイレクト先**］がGoogle Playに設定されていることを確認します。
4. ［**ストアのカスタム掲載情報**］テキストボックスに、Google Consoleでその掲載情報用に定義した固有のURLパラメータの値を入力します。例：abc123
5. ［**リンクを更新**］をクリックします。
6. ［推奨］Androidの複数のブラウザでリンクをテストし、想定どおりに動作することを確認します。

</Accordion>

<div id="app-store" />

<Accordion title="App Store">

App Storeのカスタムプロダクトページへのリダイレクトは、次のいずれかの方法で設定できます。

* OneLink管理画面を使用します。
* OneLink URLまたは単一プラットフォーム用の計測リンクに`af_ios_store_cpp`パラメータを追加し、カスタムプロダクトページのIDを値として設定します。例：`af_ios_store_cpp=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`  
  **注意：** ローデータレポートと集計レポートでは、`af_ios_store_cpp`の値はクリックについてのみ記録され、インプレッションについては記録されません（表示名：store\_product\_page）。

<div id="use-the-onelink-uiapp-store" />

#### OneLink管理画面での設定｜App Store

前提条件：

* App Store Connectでカスタムプロダクトページが作成済みであること
* <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#onelinkリンクの作成">OneLinkカスタムリンク</Anchor>

**OneLinkカスタムリンクに、カスタムプロダクトページへのリダイレクトを追加する手順**：

1. OneLinkカスタムリンクの［**ディープリンクとリダイレクト**］セクション**に移動します。**
2. 下にスクロールし、［**アプリがインストールされていない場合**］の設定に移動します。  
   <Image align="center" alt="ios_cpp.png" src="https://files.readme.io/76f6b46644efc478dc27cb373b3de4a4a80600936db5d7e6725fdb4b9182f6bb-11591824202641.png" />
3. iOSの［**リダイレクト先**］がApp Storeに設定されていることを確認します。
4. ［**カスタムプロダクトページ**］テキストボックスに、App Store Connectで設定したカスタムプロダクトページのID（ppid）を入力します。例：xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
5. ［**リンクを更新**］をクリックします。

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特長と制限事項">

| 項目 | 補足 |
| --- | --- |
| ブラウザ | <ul><li>Naver Blogは、Google Playのストアのカスタム掲載情報に対応していません。</li></ul> |

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01J851YT6WHWEA6RTBFP1S9FT8=%E6%A6%82%E8%A6%81 data-availability=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95 h_01J851YT6XG2A6VETQ3XSNZWVX=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95 h_01J851YT6XXTZVMPQFK4YDMACC=dashboard h_01J851YT6XHR6Y3KB30AMMGZXS=raw-data setup=%E8%A8%AD%E5%AE%9A h_01J851YT6XWVEMRG9R5DYKJ70N=%E8%A8%AD%E5%AE%9A h_01J851YT6X21X787WNDFGAW5EZ=google-play use-the-onelink-ui%E2%80%94google-play=use-the-onelink-ui-google-play h_01J851YT6XSVG70DX841NKVGDY=onelink%E7%AE%A1%E7%90%86%E7%94%BB%E9%9D%A2%E3%81%A7%E3%81%AE%E8%A8%AD%E5%AE%9Agoogle-play h_01J851YT6XYQG2FGWBEPAJ686X=app-store use-the-onelink-ui%E2%80%94app-store=onelink%E7%AE%A1%E7%90%86%E7%94%BB%E9%9D%A2%E3%81%A7%E3%81%AE%E8%A8%AD%E5%AE%9Aapp-store h_01J851YT6XJ9NBK5KKHV1Y07M4=onelink%E7%AE%A1%E7%90%86%E7%94%BB%E9%9D%A2%E3%81%A7%E3%81%AE%E8%A8%AD%E5%AE%9Aapp-store h_01J851YT6XE6P2FDE9KEMH9SYN=traits-and-limitations" />
