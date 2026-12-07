---
title: PC版Google Play GamesとAppsFlyerの連携
metadata:
  keywords:
    - Marketers
    - cross-platform
    - PC & Console Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - PC & Console Attribution
  created_at: '2023-09-05T13:06:17Z'
  edited_at: '2026-11-18T18:25:00Z'
  id: 18315431772817
  locale: ja
  section: Promoting Desktop apps
  section_id: 15329004312593
  url: https://support.appsflyer.com/hc/ja/articles/18315431772817
---
> **概要：** PC版Google Play Games / AndroidのゲームまたはアプリをAppsFlyerと連携し、これらのアプリを宣伝するキャンペーンのパフォーマンスを計測します。

<div id="about-google-play-games-for-pc-attribution" />

## PC版Google Play Gamesのアトリビューションについて

Google Play Gamesは、一部のAndroidモバイルゲームをWindowsのデスクトップPCやノートPCで探してダウンロードし、プレイできるPCアプリケーションです。 Google Play Gamesは、Windows PCで動作します。

Google Play Gamesで動作するアプリは、ほかのAndroidアプリと同じ仕組みです。 PCでも利用できるAndroidのモバイルゲームに相当します。ほかのAndroidモバイルアプリと同様に、AppsFlyer Android SDKを使用してそのままAppsFlyerと連携できます。これにより、アトリビューションデータとパフォーマンスの計測結果を取得し、アプリの起動やアプリ内イベントにつながった流入元とキャンペーンを把握できます。マーケターはこれらのデータを活用して、マーケティング施策の効果を計測・最適化します。

AppsFlyerは、Google Play Gamesで動作するアプリに対して、Androidモバイルアプリと同じアトリビューションの仕組みを使用します。

<div id="integration-procedures" />

## 連携手順

Google Play GamesアプリをAppsFlyerと連携するために必要な作業を、次の表に示します。

| 作業 | 対応内容 | 担当者 |
| --- | --- | --- |
| アプリの設定 | <ul><li><Anchor target="_blank" href="https://www.appsflyer.com/get-started/">AppsFlyerアカウントの作成</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/user-management">適切な権限を付与したアカウントユーザーの追加</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyerへのAndroidアプリの追加</Anchor></li></ul> | マーケター |
| アプリへのSDK実装 | <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk">AppsFlyer Android SDK</Anchor>を実装します。 | アプリ開発者 |
| クロスプラットフォーム向けランディングページの設定 | **推奨**：AppsFlyer Smart Scriptを実装したクロスプラットフォーム向けランディングページを使用すると、Webからアプリへのアトリビューションを行えます。 EpicやSteamなど、ほかのプラットフォームでも提供しているアプリを宣伝するキャンペーンでは、特にこの方法を推奨します。<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts#landing-page">クロスプラットフォーム向けランディングページについて詳しく見る</Anchor><br /><br /><Anchor target="_blank" href="/marketers/ja/docs/cross-platform-landing-pages-with-smart-script">クロスプラットフォーム向けランディングページの設定方法</Anchor> | マーケター（開発者のサポートが必要な場合があります） |
| リンクの設定 | クロスプラットフォーム向けランディングページを使用しない場合は、ダイレクトアトリビューションリンクを作成して広告に設定できます。 Google Play Gamesアプリのマーケティングキャンペーンでは、AppsFlyerでモバイルアプリ向けに作成するアトリビューションリンクと同様のリンクを使用します。<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">リンクの作成方法</Anchor> | マーケター |
| レポートの設定・データの確認 | Google Play Gamesアプリ向けのAppsFlyerのダッシュボードとレポートは、モバイルアプリ向けのものと同様です。<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/analyze-your-data">AppsFlyerのダッシュボードとレポートについて詳しく見る</Anchor> | マーケター / データエンジニア |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-attribution-concepts">CTV・PC・コンソールの基本概念</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/google-ads-web-integration-for-pc-and-console-apps">PC・コンソールアプリ向けGoogle Ads Web連携</Anchor>

<div data-zendesk-anchors="about-steam-attribution=pc%E7%89%88google-play-games%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01H7Z1DJRW1KPJQ4CZ6T85ASRK=pc%E7%89%88google-play-games%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 integration-procedures=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 01H7Z1DJRWX54DN2SNS21GPGXB=%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 h_01HDP2XBSEJVQ5G0MD0V5R05CM=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
