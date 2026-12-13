---
title: お知らせ ｜ Meta AdsとGoogle AdsのWeb・アプリレポートの統合
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2025-10-05T12:17:10Z'
  edited_at: '2026-11-18T14:57:02Z'
  id: 39686956300433
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/39686956300433
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | <ul><li>`metaweb_int`へのアトリビューションは、すべて`Facebook Ads`として報告されるようになります。</li><li>`googleads_int`へのアトリビューションは、すべて`googleadwords_int`として報告されるようになります。</li><li>この変更は、新しいアトリビューションにのみ適用されます。既存のアトリビューションが遡って変更されることはありません。</li><li>ダッシュボードやローデータ出力を含む、すべてのレポートツールが対象です。</li><li>「正式な」メディアソース名（Facebook Ads、Google Adwords\_intなど）への変換は、**バックエンドで自動的に行われます**。</li><li>Meta WebとGoogle WebのWebコスト全体は、ダッシュボードとコストETLで、それぞれメインPIDの`facebook_int`と`googleadwords_int`に計上されます。</li></ul> |
| **一般提供開始日** | 2025年11月2日 |
| **この変更のメリット** | MetaやGoogleなど、特定のアドネットワークのすべてのキャンペーンを、まとめて確認できます。モバイルとWebのコスト全体もレポートに含まれます。 |
| **必要な対応** | <ul><li>**キャンペーンの設定手順は変わりません**。引き続き、元のPID（`metaweb_int`と`googleads_int`）を使用してください。これにより、AppsFlyerは適切なWeb連携を通じて、正しくポストバックを送信できます。</li><li>**ローデータツールでは：**<ul><li>`original_url`フィールドには、広告で使用した元のPIDが引き続き表示されます。</li><li>アトリビューションのメディアソースフィールドには、変更後の名前が反映されます。</li></ul></li><li><strong>Webコストを取得するには、</strong>アトリビューションリンクにキャンペーンIDを含めてください。Meta WebとGoogle WebからWebコストを取得するために必要です。</li></ul> |
| **推奨事項** | <ul><li>分類しやすくするため、キャンペーン名にキャンペーンの種類を含めてください。</li><li>Webキャンペーンのコスト全体を取得するには、各メイン連携（Facebook Ads、googleadwords\_int）の「コスト」タブでアドネットワークのアカウントを接続してください。</li></ul> |
| **今後の対応予定** | <ul><li>AppsFlyerは、キャンペーンの種類（アプリまたはWeb）を示す新しいディメンション（`engagement_platform_group`）を導入する予定です。</li><li>CAPI連携向けに、以下のPIDが追加される予定です。</li></ul><ul><li>`snapweb_int` → **snapchat\_int**にマッピング</li><li>`tiktokweb_int` → **tiktokglobal\_int**にマッピング</li><li>`twitterweb_int` → **Twitter**にマッピング</li></ul>**<span id="h_01K6T5WZKJ2XP34V3T64TWG153"></span>注意**<br />これらのマッピングは既に有効です。連携機能が全面的に提供される前でも、上記PIDを使用するアトリビューションは、メインSRNのPIDに自動変換されます。 |