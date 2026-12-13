---
title: アプリが保留中のままになっている理由
metadata:
  keywords:
    - Google Play
    - App Store
    - Advertisers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2018-10-14T07:22:04Z'
  edited_at: '2026-11-26T18:59:19Z'
  id: 360001533885
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/360001533885
---
> **概要：** アプリストアでの公開待ちのアプリのステータスを、AppsFlyer管理画面で確認する方法を説明します。

AppsFlyer管理画面に<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">新しいアプリを追加</Anchor>する際は、まず、そのアプリが保留中か公開済みかを選択します。

AppsFlyerでは、保留中のアプリも公開済みのアプリと同じように表示されます。ダッシュボードにアクセスでき、すべてのアトリビューション計測が機能します。異なるのはアプリのロゴだけで、実際のアプリのロゴの代わりにAppsFlyerのロゴが表示されます。

<Image align="center" alt="Pending_App.png" src="https://files.readme.io/fd280ea8dbcd280aae0a1328d1523f52c51d2f30dc163e7a62deb424ae5bc8ed-360001789338.png" />

<div id="whats-happening" />

## 保留中と表示される仕組み

AppsFlyerは、アプリのステータスを1日に数回、自動的に確認します。

AppsFlyerがステータスを確認した時点で、アプリがまだストアで公開されていない場合、管理画面には保留中と表示されます。アプリがiTunesまたはGoogleに申請されると、ステータスは有効に更新され、ロゴも本来のアプリのロゴに変わります。

管理画面上のアプリのステータスは、データの収集と計測に影響しません。アプリがGoogle PlayまたはApp Storeで公開されており、ユーザーがインストールして利用した場合は、インストールとアプリ内イベントのデータが通常どおり管理画面に表示されます。

<div id="refreshing-the-app-status" />

## アプリのステータス更新

AppsFlyerは、アプリのステータスを有効に変更するために、ストアでの公開状況を確認します。 Google PlayやiTunesで公開済みであることが確かなのに、管理画面では保留中と表示されている場合は、管理者が手動でステータスを確認できます。

**前提条件**：アカウント管理者が利用できます。

**アプリのステータスを手動で更新するには：**

1. 上部メニューバーの<strong>［マイアプリ］</strong>をクリックします。
2. 保留中のアプリの横にある<strong>［ステータスを更新］をクリックします。</strong>  
   アプリのステータスに変化がなければ、引き続き保留中と表示されます。ステータスが更新されると公開済みと表示され、ロゴも更新されます。  

   <Image align="center" alt="app-refersh-status.png" src="https://files.readme.io/d995ea3ee3523a8f0d4854f9ec116efc33c892694d56334c483b7d9fa6da8d64-360001704577.png" />

<div id="store-country" />

## ストアの国

アプリによっては、特定の国のGoogle PlayやiTunesでのみ提供されている場合があります。 AppsFlyerがステータスを確認・更新できるよう、**アプリの国を正しく設定することが重要です**。

### iOS

AppsFlyer管理画面に<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">iOSアプリを追加</Anchor>する際に、そのアプリが公開されているApple Storeの国を選択します。国の選択が誤っていると、アプリが公開済みでもAppsFlyerはステータスを更新できません。

Apple Storeの国を変更するには：

1. AppsFlyerのサイドメニューから、**［設定］**＞**［アプリ設定］を選択します。**
2. <strong>［アプリストアの国］</strong>で、正しい国を選択します。
3. 下にスクロールして<strong>［設定を保存］</strong>をクリックします。
4. 引き続き保留中と表示される場合は、[<strong>［ステータスを更新］</strong>をクリック](/docs/why-is-my-app-still-pending#アプリのステータス更新)します。

### Android

AppsFlyer管理画面に<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">Androidアプリを追加</Anchor>する際は、Google Playの国を選択するオプションがなく、デフォルトで米国に設定されます。米国のGoogle Playストアでアプリを公開していない場合は、AppsFlyerがステータスを確認・更新できるよう、アプリのストアを正しく設定することが重要です。

Google Playの国を変更するには：

1. AppsFlyerのサイドメニューから、**［設定］**＞**［アプリ設定］を選択します。**
2. <strong>［アプリストアの国］</strong>で、正しい国を選択します。
3. 下にスクロールして<strong>［設定を保存］</strong>をクリックします。
4. 引き続き保留中と表示される場合は、[<strong>［ステータスを更新］</strong>をクリック](/docs/why-is-my-app-still-pending#アプリのステータス更新)します。

<div data-zendesk-anchors="whats-happening=%E4%BF%9D%E7%95%99%E4%B8%AD%E3%81%A8%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF h_01HKW8NT3DWZMYVDYR13BDZDCT=%E4%BF%9D%E7%95%99%E4%B8%AD%E3%81%A8%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%82%8B%E4%BB%95%E7%B5%84%E3%81%BF refreshing-the-app-status=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E6%9B%B4%E6%96%B0 h_01HKW8NT3DY227ASKYX1RC3V5T=%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E6%9B%B4%E6%96%B0 store-country=%E3%82%B9%E3%83%88%E3%82%A2%E3%81%AE%E5%9B%BD h_01HKW8NT3DHSDAG9C9225TDNRE=%E3%82%B9%E3%83%88%E3%82%A2%E3%81%AE%E5%9B%BD h_01HKW8NT3DMWVGRB0RE3H3BQ36=ios h_01HKW8NT3D2V81Z1ZBVQKTYX8T=android" />
