---
title: お知らせ ｜ AppsFlyerがSKAN 4に対応
metadata:
  keywords:
    - iOS
    - Marketers
    - SKAN
    - SKAdNetwork (SKAN)
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2023-01-05T12:36:02Z'
  edited_at: '2026-11-18T14:58:38Z'
  id: 11938810583825
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/11938810583825
---
| **概要** | AppsFlyerのSKAdNetworkソリューションがSKAN 4に対応しました。 SKAN Conversion Studioに加え、SKANのダッシュボードとレポートにも大幅な変更が含まれます。 |
| --- | --- |
| **適用日** | <ul><li>2023年2月15日：ネイティブiOS SDK V6.10以降で対応。</li><li>2月からV6.10を使用している場合も、最新のV6.12以降への更新をお勧めします。<ul><li>変更の一覧は<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-ios-sdk-release-notes">こちら</Anchor>をご確認ください。</li></ul></li><li>近日対応予定：その他のAppsFlyer SDKとプラグイン</li></ul> |
| **前提条件** | iOSのSKAN 4データを正しく記録するには、以下の要件を満たす必要があります。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/appsflyer-ios-sdk-release-notes">AppsFlyer SDKバージョンV6.12.1以降。</Anchor></li><li>アドネットワークが、SKAdNetwork V4の広告署名を生成すること。</li><li>アプリ内に表示する広告では、広告を表示するアプリがiOS 16.1 SDK以降でビルドされていること。</li><li>Web広告では、Safari 16.1以降を使用すること。</li><li>広告対象のアプリがApp Storeの署名付きで、iOS 16.1以降のデバイスで動作していること。</li></ul> |
| **必要な対応** | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/appsflyer-ios-sdk-release-notes">AppsFlyer SDKをV6.12.1以降にアップグレード</Anchor>します。</li><li>AppsFlyerのSKAN Conversion Studioで、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#skan-4">SKAN 4の計測モード</Anchor>にアップグレードし、3つのSKAN期間のコンバージョン値を設定します。デフォルト設定を維持することもできます。</li></ul>**注意：** SKAN 4にアップグレードすると、以下が適用されます。<ul><li>SKAN 4より前のインストールのアクティビティタイマーは48時間になります。</li><li>以前のSKANバージョンには戻せません。</li></ul> |
| **<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#skan-4">SKAN Conversion Studio</Anchor>の変更** | 3つのSKAN期間を設定できる、新しいSKAN 4計測モード。 |
| **<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">ダッシュボード</Anchor>の変更** | <ul><li>SKANオーバービューダッシュボードに、3つのSKAN期間のイベント数と収益を示す新しいフィールドが追加されます。表の設定で選択できます。<ul><li>イベント数 D0–D2</li><li>イベント数 D0–D2（モデル化）</li><li>イベント数 D3–D7</li><li>イベント数 D8–D35</li><li>収益 D0–D2（$）</li><li>収益 D0–D2（$）（モデル化）</li><li>収益 D3–D7（$）</li><li>収益 D8–D35（$）</li></ul></li><li>SSOTのダッシュボードビューでは、アクティビティ期間（AW）に代わり、D2のデータフィールドが表示されます。 SKAN 3のデータでは、アクティビティ期間が2日より長い場合も短い場合も、期間全体のデータがこのフィールドに表示されます。</li></ul> |
| **<Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports">レポート</Anchor>の変更** | <ul><li>SKAdNetworkレポートに、SKAN 4対応のための以下のフィールドが追加されます。<ul><li>**skad\_postback\_sequence\_index**：SKANの期間を示す整数で、値は`0`、`1`、`2`のいずれかです。 SKAN 3では、値は`0`です。</li><li>**skad\_coarse\_conversion\_value**：値は`low`、`medium`、`high`のいずれかです。 SKAN 3では、値は`null`です。</li><li>**skad\_source\_identifier**：値は最大4桁の文字列です。 SKAN 3では、値は`null`です。</li><li>**skad\_source\_domain**：アトリビューション可能なWeb広告の配信元を示す文字列です。 SKAN 3では、値は`null`です。</li><li>**ad\_network\_creative**：アドネットワークから受信した補完データに基づく文字列です。 SKAN 3では、値は空になります。</li></ul></li><li>以下のData LockerとPush APIのレポートが対象です。</li></ul><ul><li>**skad\_installs**（Data LockerとPush API）</li><li>**skad\_redownloads**（Data LockerとPush API）</li><li>**skad\_inapps**（Data LockerとPush API）</li><li>**skad\_postbacks**（Data Locker）</li><li>**skad\_postbacks\_copy**（ad\_network\_creativeフィールドを含まない）（Data Locker）</li><li><Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQJzfkXrrdYU15SkRoEx2HlgezlNar76MHFMP1JWqNnGrtYuHFNz4Mf8u0diflSx-5-k0zfsMEzsuLS/pub?output=xlsx">サンプルレポートのスキーマを確認</Anchor></li></ul><ul><li>SKANの集計ポストバック到着日APIと集計パフォーマンスレポートAPIに、SKAN 4のフィールドが含まれます。**注意**：SKAN 4では、V2 APIトークン用のパスを使用する必要があります。</li></ul> |