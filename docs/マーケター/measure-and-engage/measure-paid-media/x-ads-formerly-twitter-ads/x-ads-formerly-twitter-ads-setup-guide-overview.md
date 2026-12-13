---
title: X Ads（旧Twitter Ads）設定ガイド ｜ 概要
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-11-09T09:31:36Z'
  edited_at: '2026-11-18T18:29:40Z'
  id: 4410464316049
  locale: ja
  section: X Ads (formerly Twitter Ads)
  section_id: 6551370375569
  url: https://support.appsflyer.com/hc/ja/articles/4410464316049
---
> **概要：** X AdsアカウントをAppsFlyerと連携する際の、基本的な仕組みを説明します。

<Image align="center" alt="X Ads logo.png" src="https://files.readme.io/cecae90650321943ad1cb6d22b7f27d3d28b0484f1706cb1be1a19099dfbb20d-20375448207377.png" width="167px" />

<div id="mobile-app-promotion-on-x-ads" />

## X Adsでのモバイルアプリのプロモーション

X Adsのモバイルアプリプロモーションは、X Ads上でアプリを宣伝する方法です。魅力的なアプリカードのデザインを使用して、インストール、アプリのエンゲージメント、ディープリンクを促進できます。ユーザーは、X Adsのタイムラインから直接、簡単にアプリをインストールし、利用できます。

<div id="x-ads-user-privacy" />

## X Adsのユーザープライバシー

X Adsのユーザーは、広告主との情報共有方法を制御できます。

* 広告主とエンゲージメント情報を共有しない設定にしているユーザーは、X Ads経由のインストールとアプリ内イベントがローデータから除外されます。ただし、アトリビューション先は引き続きX Adsとなります。
* 集計アトリビューションデータはAppsFlyerに正しく反映され、X Adsのポリシーの影響を受けません。
* そのため、X Adsの集計レポートとローデータレポートは一致しません。

2021年7月31日以降、X AdsのAdvanced Mobile Measurement（AMM）プログラムに参加していない広告主は、X AdsのMACTユーザーレベルデータを一切取得できなくなります。

AMMプログラムでは、広告主はX Adsに監査の権限を付与することで、より完全なユーザーレベルデータを取得できます。監査では、X Adsのデータが計測目的のみに使用されていることを確認します。これは、適用されるデータ保護法と、業界で一般的に行われている慣行に沿ったものです。  
**AMMプログラムに参加するには：** ads.twitter.com/help > **Mobile App, Conversion Tracking & Audience Manager**に移動し、**Advanced Mobile Measurement Program Agreement Form**を選択します。

AMMプログラムへの参加前に受信したユーザーレベルデータは、出力できません。

詳しくは、X Adsのアカウントマネージャーにお問い合わせください。

<div id="x-ads-and-appsflyer-skan-interoperation" />

## X AdsとAppsFlyerのSKAN連携

X Adsは、専用APIを通じてSKAdNetworkのポストバックデータを送信します。 X AdsのSKANデータは、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKANダッシュボード</Anchor>に表示されます。

X Adsは、SKANポストバックに以下のデータフィールドを追加します。

* キャンペーン名
* キャンペーンID
* 広告セット名
* 広告セットID

<div data-zendesk-anchors="mobile-app-promotion-on-twitter=x-ads%E3%81%A7%E3%81%AE%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01H9QR6TH7M0H5YMXRWVVAYRK9=x-ads%E3%81%A7%E3%81%AE%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 twitter-user-privacy=x-ads%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC h_01H9QR6TH74R50K00H7FYN61KC=x-ads%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC twitter-ads-and-appsflyer-skan-interoperation=x-ads%E3%81%A8appsflyer%E3%81%AEskan%E9%80%A3%E6%90%BA h_01H9QR6TH74PKBGM5RC4M118GE=x-ads%E3%81%A8appsflyer%E3%81%AEskan%E9%80%A3%E6%90%BA" />
