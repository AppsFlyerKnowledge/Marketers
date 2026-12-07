---
title: Amazon AdsとAppsFlyerのアトリビューションの差異
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2024-09-18T04:28:03Z'
  edited_at: '2026-11-18T18:27:02Z'
  id: 28461159218449
  locale: ja
  section: Amazon Ads
  section_id: 28703975923729
  url: https://support.appsflyer.com/hc/ja/articles/28461159218449
---
> **At a glance:** Amazon AdsとAppsFlyerのアトリビューションモデルの違いについて説明します。

<div id="overview" />

## 概要

モバイルアプリのユーザー獲得を支えるAmazon AdsとAppsFlyerは、それぞれ異なるアトリビューションモデルを使用しています。そのため、両者のダッシュボードに差異が生じる場合があります。 AppsFlyerはAmazon Adsと緊密に連携し、差異の最小化に取り組んでいますが、広告主の皆様にも、差異が生じる主な原因をご理解いただく必要があります。

<div id="differences-in-attribution-models" />

## アトリビューションモデルの違い

Amazon AdsとAppsFlyerのダッシュボードに差異が生じる主な原因は、以下のとおりです。

| 原因 | Amazon Adsマネージャー | AppsFlyer |
| --- | --- | --- |
| <span id="multichannel-source-attribution"></span>複数チャネル間のアトリビューション | Amazon Adsは、他のメディアソースにかかわらず、自社にインストールをアトリビューションします。 | AppsFlyerはラストクリックアトリビューションを使用します。  <br /><Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">AppsFlyerのアトリビューションモデル</Anchor>の詳細をご確認ください。 |
| <span id="different-timezones"></span>タイムゾーンの違い | Amazon Adsのタイムゾーン（日付範囲の横に表示）は変更できません。広告アカウントの作成時に設定されたものが使用されます。 | AppsFlyerのアプリのデフォルトタイムゾーンは、UTC+0です。 Amazon Adsのタイムゾーンに合わせるには、<Anchor target="_blank" href="/marketers/ja/docs/app-settings#localization-time-zone">アプリ設定ページ</Anchor>で、アプリのタイムゾーンを変更してください。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01J81NN4J4A1KWBXJQD9SM2AWH=%E6%A6%82%E8%A6%81 differences-in-attribution-models=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84 h_01J81NN4J4WSJBFHBARKTQ9JG5=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84 reducing-discrepancies=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84 h_01J81NN4J4EJQH47YJF0H5M97G=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84" />
