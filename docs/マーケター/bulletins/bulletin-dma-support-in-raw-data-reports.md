---
title: お知らせ ｜ ローデータレポートのDMA対応
metadata:
  keywords:
    - Marketers
    - Raw Reports
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2024-05-29T16:52:12Z'
  edited_at: '2026-11-18T14:57:09Z'
  id: 25485269115793
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/25485269115793
---
| **変更内容** | AppsFlyerのローデータツールに、DMAの同意に関する以下のフィールドが追加されます。<ul><li>**gdpr\_applies：** ユーザーがDMAの適用対象かどうかを示します。対象の場合はtrue、対象外の場合はfalseです。</li><li>**ad\_user\_data\_enabled**：Googleがユーザーレベルのデータを計測とパーソナライズ広告に使用することに、ユーザーが同意したかどうかを示します。同意した場合はtrue、それ以外はfalseです。</li><li>**ad\_personalization\_enabled**：Googleがユーザーレベルのデータをパーソナライズ広告に使用することに、ユーザーが同意したかどうかを示します。同意した場合はtrue、それ以外はfalseです。</li><li>**raw\_consent\_data**：広告主からAppsFlyerに送信された、同意に関するローデータ全体を含むJSONオブジェクトを返します。このオブジェクト内の情報に基づいて、上記3フィールドの値が設定されます。<ul><li>このフィールドは、ローデータ出力とPull APIでは利用できません。</li></ul></li></ul> |
| --- | --- |
| **適用日** | <ul><li>ローデータ出力ページとPull API：2024年6月3日</li><li>Push APIとData Locker：2024年10月14日</li></ul> |
| **対象** | <ul><li>ローデータ出力ページ</li><li>Pull API</li><li>Push API</li><li>Data Locker</li></ul> |
| **対象者** | <ul><li>ローデータ出力ページ、Push API、Pull API、Data Lockerを使用して、AppsFlyerからイベントレベルのローデータを出力する広告主と代理店。</li></ul> |
| **必要な対応** | <ul><li>データの取り込みに使用するスキーマや関連処理を設定してください。</li><li>新しいフィールドを追加しても、Push APIとData Lockerのスキーマに問題が生じないことを確認してください。</li></ul> |
| **補足情報** | <Anchor target="_blank" href="/marketers/ja/docs/support-google-eu-consent-policy">GoogleのEUユーザー同意ポリシーへの対応</Anchor>の記事をご確認ください。 |