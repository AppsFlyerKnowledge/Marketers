---
title: CTV・PC・コンソールのダイレクトアトリビューションリンク
metadata:
  keywords:
    - Advertiser
    - Marketers
    - CTV Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - CTV Attribution
  created_at: '2023-05-10T10:21:14Z'
  edited_at: '2026-11-18T16:46:28Z'
  id: 15199908310801
  locale: ja
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/ja/articles/15199908310801
---
> **概要：** CTV、PC、コンソール向けのAppsFlyerアトリビューションリンクの構造とパラメータを説明します。**注意**：Android PCゲームを含むAndroid・iOSアプリについては、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">モバイル向けアトリビューションリンクの手順</Anchor>をご覧ください。

<div id="overview" />

## 概要

CTV、PC、コンソールのダイレクトアトリビューションリンクを使用すると、広告主はユーザーのクリック後にリダイレクトを行い、データを収集できます。ダイレクトアトリビューションリンクは、**単一のプラットフォーム上の特定のアプリ**に対して、リダイレクトとアトリビューションを行うAppsFlyerのリンクです。リダイレクト先は、リンクに含まれるaf\_rパラメータの値で指定します。

**注意**：Android PCゲームを含むAndroid・iOSアプリについては、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">モバイル向けアトリビューションリンクの手順</Anchor>をご覧ください。

アトリビューションリンクは、ご自身で直接作成して広告に設定できます。作成方法は、この記事の手順に従ってください。

また、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_click-app-platform-app-id">Engagements API</Anchor>を使用して、S2S経由でリンクを作成することも可能です。この方法では、開発者による作業が必要です。**注意**：S2S経由で作成したリンクでは、インプレッションデータも収集できます。

<div id="attribution-link" />

### アトリビューションリンク

| 項目 | 値 |
| --- | --- |
| ベースURL | engagements.appsflyer.com/v1.0/c2s/click/app/ |
| 必須のパスパラメータ | <ul><li>platform<br />例：steam</li><li>app\_id<br />例：123456</li></ul> |
| 必須のクエリパラメータ | <ul><li>af\_media\_source</li><li>af\_campaign\_id</li></ul> |
| その他のパラメータ | [すべてのパラメータを見る](/docs/ctv-pc-and-console-platform-direct-attribution-links#パラメータ) |
| URL構造 | `https://engagements.appsflyer.com/v1.0/c2s/click/app/{platform}/{app_id}?af_media_source={media_source}&af_campaign_id={campaign_id}&af_r={app_store_url}` |
| URLの例 | `https://engagements.appsflyer.com/v1.0/c2s/click/app/steam/123456?af_media_source=aloha&af_campaign_id=1234&af_r=https%3A%2F%2Fstore.steampowered.com%2Fapp%2F440%2FTest_app2%2F%3Futm_term%3Dhello` |

<div id="parameters" />

### パラメータ

| パラメータ | ローデータ出力およびPull APIでの表示名 | 説明 | データ型 |
| --- | --- | --- | --- |
| platform | プラットフォーム | <ul><li>アプリのプラットフォームを指定するパスパラメータ。</li><li>指定可能な値：<ul><li>smartcast</li><li>tizen</li><li>roku</li><li>webos</li><li>vidaa</li><li>playstation</li><li>steam</li><li>quest</li><li>battlenet</li><li>epic</li><li>switch</li><li>xbox</li><li>nativepc</li></ul></li></ul> | 文字列 |
| app\_id | アプリID | <ul><li>送信対象のアプリのアプリIDを指定するパスパラメータ。</li><li>例：`ap123456`</li><li>アプリIDの値にプラットフォームのプレフィックスを追加しないでください。たとえば、アプリIDが`ap123456`、プラットフォームが`platformX`の場合、`platformX_ap123456`を`app_id`の値に指定しないでください。</li></ul> | 文字列 |
| af\_media\_source | メディアソース | AppsFlyerで定義されているパートナー固有の識別子。  <br />次の特殊文字は使用できません：;, *, !, @, #, ?, $, ^, :, &, ~, \`, =, +, ’, >, &lt;, /, \{, \}, %。 | 文字列 |
| af\_campaign | キャンペーン | キャンペーン名 | 文字列 |
| af\_campaign\_id | キャンペーンID | キャンペーンID | 文字列 |
| af\_request\_id | N/A | パートナーからのリクエストを一意に識別するID。 | 文字列 |
| af\_adset | 広告セット | 広告セット名 | 文字列 |
| af\_adset\_id | 広告セットID | 広告セットID | 文字列 |
| af\_ad | 広告 | 広告名 | 文字列 |
| af\_ad\_id | 広告ID | 広告ID | 文字列 |
| af\_campaign\_type | キャンペーンタイプ | 次のいずれか：<ul><li>user\_acquisition</li><li>retargeting</li></ul> | 文字列 |
| af\_prt | パートナー | <ul><li>インストールを代理店の成果として計測するための、代理店アカウント名。</li><li>**注意**：**代理店の権限**が有効になっていることを確認してから、このパラメータを使用してください。</li></ul> | 文字列 |
| af\_siteid | サイトID | <span id="query-getImpressionAppPlatformApp_id_af_siteid__description"></span>広告を表示するパブリッシャーを一意に識別するID。 | 文字列 |
| af\_sub\_siteid | サブサイトID | <span id="query-getImpressionAppPlatformApp_id_af_sub_siteid__description"></span>広告サブネットワーク / パブリッシャーのID | 文字列 |
| af\_click\_id | N/A | <span id="query-getImpressionAppPlatformApp_id_af_click_id__description"></span>アドネットワーク固有のトランザクションID | 文字列 |
| af\_lookback\_window | N/A | <ul><li>アトリビューションのルックバック期間を日数または時間数で設定します。指定可能なパラメータ値：<ul><li>クリック：1d～7d（日単位）。</li><li>インプレッション：1d～7d（日単位）、または1h～23h（時間単位）。</li></ul></li><li>入力形式：上記の形式で最大3文字。</li><li>デフォルト値は、インプレッションが24時間、クリックが7日です。</li></ul> | 文字列 |
| af\_ad\_placement | N/A | <span id="query-getImpressionAppPlatformApp_id_af_ad_placement__description"></span>アドネットワーク固有のトランザクションID | 文字列 |
| af\_ad\_type | 広告タイプ | <ul><li>広告の種類。次の命名規則に従って指定してください。<ul><li>**text：** 検索結果など、テキストのみで構成される広告ユニット</li><li>**banner：** デバイス画面の上部または下部に表示される基本的な広告形式</li><li>**interstitial：** コンテンツの利用中、区切りのタイミングで表示される全画面広告</li><li>**video：** リワードを伴わない通常の動画広告</li><li>**rewarded\_video：** 動画の視聴と引き換えにアプリ内報酬を提供する広告ユニット</li><li>**playable：** アプリの操作を試せるインタラクティブなプレビューを含む広告ユニット</li><li>**audio：** 音声広告</li></ul></li><li>大文字と小文字は区別されます。</li></ul> | 文字列 |
| af\_channel | チャネル | <span id="query-getImpressionAppPlatformApp_id_af_channel__description"></span>広告が配信されるメディアソース内のチャネル。例：UAC\_Search、UAC\_Display、Instagram、Meta Audience Networkなど。 | 文字列 |
| af\_model | デバイスモデル | デバイスのモデル | 文字列（64文字） |
| af\_os\_version | N/A | <ul><li>デバイスのOSバージョン</li><li>数字とドットのみ使用できます。</li><li>例：8.1.0</li></ul> | 文字列 |
| af\_device\_id\_type | N/A | <span id="query-getImpressionAppPlatformApp_id_af_device_id_type__description"></span>デバイス識別子の種類。次のいずれか：<ul><li>vida</li><li>tifa</li><li>rida</li><li>lgudid</li><li>fire</li><li>advertising\_id</li><li>fire</li><li>custom</li></ul> | 文字列 |
| af\_device\_id\_value | N/A | <span id="query-getImpressionAppPlatformApp_id_af_device_id_value__description"></span>デバイス識別子の種類 | 文字列 |
| af\_r | N/A | <ul><li>対応するアプリストアまたはランディングページへのリンクを指定します。</li><li>af\_rパラメータに含まれる値は、すべてエンコードする必要があります。 UTMパラメータを追加する場合は、その値もエンコードの対象です。</li></ul>**注意：** af\_rに指定するURLのドメインが、<Anchor target="_blank" href="/marketers/ja/docs/set-up-your-domain-redirect-allowlist">リダイレクト許可リスト</Anchor>に含まれていることを確認してください。 | 文字列 |

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| 代理店へのアトリビューション | <ul><li>CTV・PC・コンソールからモバイルへの誘導では、代理店へのアトリビューションに対応しています。</li><li>モバイルからCTV・PC・コンソールへの誘導では、代理店へのアトリビューションに対応していません。</li></ul> |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H7Z1003GTTMRY072BXWDFNP0=%E6%A6%82%E8%A6%81 attribution-link=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF 01H7Z1003G0WYBCK3530064WM1=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF attribution-link-parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF 01H7Z1003GNC551PDCKKFQMPVN=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HVED5DJPFR5XCWYDSYCHMCR6=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
