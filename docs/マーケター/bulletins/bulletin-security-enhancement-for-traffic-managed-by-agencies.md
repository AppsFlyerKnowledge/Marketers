---
title: お知らせ ｜ 代理店が運用するトラフィックのセキュリティ強化
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - Platform essentials
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
    - Agencies
    - Ad Networks
  created_at: '2024-06-09T14:08:35Z'
  edited_at: '2026-11-18T14:58:35Z'
  id: 25770412740369
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/25770412740369
---
| **変更内容** | データを安全に保護し、不正を減らすため、広告主に代わってアドネットワークでキャンペーンを運用する代理店向けのセキュリティ対策を強化します。適用日以降、アドネットワークが承認した代理店のトラフィックのみが、AppsFlyerで記録・計測されます。未承認の代理店は連携を設定できなくなり、パートナー設定画面はグレー表示になります。また、未承認の代理店からのトラフィックに対して、AppsFlyerは403（Forbidden）を返します。代理店をリストに追加すると、承認はアカウント全体に適用され、そのアドネットワークのすべてのアプリでキャンペーンを実施できるようになります。<br /><br />**注意：**<ul><li>アトリビューションリンクのaf\_prtパラメータが空の場合も対象です。</li><li><Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">SRN</Anchor>と連携する代理店には適用されません。</li></ul> |
| --- | --- |
| **適用日** | 2024年7月31日 |
| **対象** | <ul><li>**代理店：** 連携ページ</li><li>**アドネットワーク：** セキュリティセンター</li></ul> |
| **留意事項** | <ul><li>**代理店：** パートナーに連絡し、代理店ID（<Anchor target="_blank" href="/partners/ja/docs/about-agency-accounts#af_prtパラメータ">af\_prt名</Anchor>）が承認済み代理店リストに追加されていることを確認してください。</li><li>**パートナー：** <Anchor target="_blank" href="/partners/ja/docs/set-up-your-list-of-authorized-agencies">新しい承認済み代理店セクション</Anchor>に、すべての代理店ID（af\_prt）を追加してください。</li></ul> |
| **影響** | 指定日以降、アドネットワークの承認済みリストにない代理店のトラフィックは記録・計測されなくなります。そのアドネットワークでキャンペーンを実施するすべてのアプリについて、連携ページにもアクセスできなくなります。 |