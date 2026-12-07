---
title: お知らせ ｜ 既存ユーザーのディープリンクで取得できるパラメータを追加
metadata:
  keywords:
    - SDK
    - deep link
    - deep linking
    - Developers
    - Marketers
    - OneLink
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - OneLink
  created_at: '2022-04-27T09:49:22Z'
  edited_at: '2026-11-18T14:56:27Z'
  id: 5733303620113
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/5733303620113
---
> **概要：** UDLメソッドで既存ユーザーをディープリンクする際に、追加のパラメータを取得できるようになります。

| **変更内容** | AppsFlyer SDK V6.6以降では、UDLメソッドで既存ユーザー（アプリをインストール済みのユーザー）をディープリンクする際に、追加のパラメータを返せるようになります。 |
| --- | --- |
| **適用日** | 2022年4月27日 |
| **対象** | アプリをインストール済みの既存ユーザーをディープリンクするUDLメソッド |
| **変更点** | **変更前：** 既存ユーザーのディープリンクでは、UDLメソッドが返すのは`deep_link_value`と`deep_link_sub1-10`のパラメータのみでした。<br /><br />**変更後：** UDLメソッドは、以下を含む、リンク内のすべてのパラメータを返します。<ul><li>`c`</li><li>`pid`</li><li>`path`</li><li>`scheme`</li><li>`host`</li><li>`af_c_id`</li><li>`af_adset`</li><li>`af_adset_id`</li><li>`af_ad`</li><li>`af_ad_id`</li><li>`af_ad_type`</li><li>`af_channel`</li><li>`af_dp`</li><li>`esp_name`</li><li>`link`</li></ul> |
| **留意事項** | **推奨事項**：既存ユーザーのディープリンクでこれらのパラメータを取得できるようになりますが、新しいリンクを作成する場合は、<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#onelinkリンクの作成">ディープリンクガイド</Anchor>に従い、`deep_link_value`と`deep_link_sub1-10`のパラメータのみを使用することをお勧めします。<ul><li>この変更は、従来のディープリンク方式を使用する既存のリンクをお持ちのお客様を対象としています。リンクを変更せずにUDLメソッドを実装し、追加のパラメータを使用して既存ユーザーをディープリンクできるようになります。新しいリンクを作成する必要はありません。</li><li>AppsFlyer SDK V6.6以降が必要です。</li></ul> |