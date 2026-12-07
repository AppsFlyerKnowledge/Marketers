---
title: お知らせ ｜ Data LockerとPush APIに新しいフィールド・値を追加
metadata:
  keywords:
    - Data Locker
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2022-12-04T20:34:01Z'
  edited_at: '2026-11-18T14:58:06Z'
  id: 11135475316113
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/11135475316113
---
| **変更内容** | <ul><li>Data LockerとPush APIのSKAdNetworkレポートに、SKAN 4に対応する新しいフィールドが追加されます。<ul><li>**skad\_postback\_sequence\_index**：SKANの期間を示す整数で、値は`0`、`1`、`2`のいずれかです。 SKAN 3では、値は`0`です。</li><li>**skad\_coarse\_conversion\_value**：値は`low`、`medium`、`high`のいずれかです。 SKAN 3では、値は`null`です。</li><li>**skad\_source\_identifier**：値は最大4桁の文字列です。 SKAN 3では、値は`null`です。</li><li>**skad\_source\_domain**：アトリビューション可能なWeb広告の配信元を示す文字列です。 SKAN 3では、値は`null`です。</li><li>**ad\_network\_creative**：アドネットワークから受信した補完データに基づく文字列です。 SKAN 3では、値は`null`です。</li></ul></li><li>メディアソースがMeta Adsの場合、すべてのレポートにFacebookではなく`Facebook Ads`と表示されます。</li></ul> |
| --- | --- |
| **適用日** | レポートのスキーマは2023年1月9日に変更されます。これらのフィールドへのデータの反映は、AppsFlyerのSKAN 4対応のリリース時に開始します（近日提供予定）。 |
| **対象** | 以下のレポートが対象です。<ul><li>新しいSKAN 4のフィールド：<ul><li>**skad\_installs**（Data LockerとPush API）</li><li>**skad\_redownloads**（Data LockerとPush API）</li><li>**skad\_inapps**（Data LockerとPush API）</li><li>**skad\_postbacks**（Data Locker）</li><li>**skad\_postbacks\_copy**（ad\_network\_creativeフィールドを含まない）（Data Locker）</li><li><Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQJzfkXrrdYU15SkRoEx2HlgezlNar76MHFMP1JWqNnGrtYuHFNz4Mf8u0diflSx-5-k0zfsMEzsuLS/pub?output=xlsx">サンプルレポートのスキーマを確認</Anchor></li></ul></li><li>Meta Adsのメディアソース名：すべてのレポート</li></ul> |