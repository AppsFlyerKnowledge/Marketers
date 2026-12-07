---
title: お知らせ ｜ APIトークンの変更
metadata:
  keywords:
    - Agencies
    - Developers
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
  created_at: '2023-01-23T15:35:25Z'
  edited_at: '2026-11-18T14:56:37Z'
  id: 12399683708305
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/12399683708305
---
| **変更内容** | APIをより安全かつ安定して利用できるよう、APIのURLに含めていたAPI V1トークンを廃止し、API V2トークンに移行しました。V2はJWTベースのトークンで、Bearer認証のヘッダーで渡します。<br /><br />API V1トークンと、それを使用するAPIは、2023年9月18日以降利用できません。 |
| --- | --- |
| **適用日** | 2023年9月18日 |
| **前提条件** | AppsFlyerの管理画面で<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens#トークンの取得">API V2トークンを取得</Anchor>できるのは、管理者のみです。 |
| **APIトークンの更新が必要なユーザー** | API V1トークンを引き続き使用している広告主と代理店は、いずれもトークンの更新が必要です。 |
| **API V1トークンの確認方法** | <Anchor target="_blank" href="/marketers/ja/docs/audit-log">監査ログ</Anchor> を使用し、現在も使用されているAPI V1トークンを絞り込んで確認します。確認したデータは、以下の手順でCSVファイルとしてダウンロードできます。<ol><li>[監査ログダッシュボード](https://hq1.appsflyer.com/audit-reader/dashboard)に移動します。</li><li>検索バーに「API Token V1」と入力します。</li><li>**サービス** フィルターで **API呼び出し**のみを選択し、結果を絞り込みます。</li><li>ページ右上のダウンロードアイコンをクリックします。<br />アプリID、使用したサービス、API呼び出しのURLを含むCSVファイルがダウンロードされます。</li></ol> |
| **必要な対応** | **以下のAPIをAPI V2トークンに対応するよう更新します。**<ol><li><Anchor target="_blank" href="https://hq1.appsflyer.com/account/api-tokens">APIトークンのページ</Anchor>に移動します。</li><li>API token V2.0の下にある<strong>「クリップボードにコピー」</strong>アイコンをクリックします。</li><li>以下の各APIについて、次の対応を行います。<ul><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/master_api_get">Master API V2</Anchor></li><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-11">集計データのPull API V2</Anchor></li><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-5">ローデータのPull API V2</Anchor></li></ul><ol><li>API V1のURLを、上記のドキュメントに記載されたURLに置き換えます。</li><li>コピーしたトークンを、Bearer認証ヘッダーに貼り付けます。<br />![token_v2_bearer.png](https://files.readme.io/edab36cc4a091da5b8e08d6b9a446f03e364398dbec2984a83212320a8bac5f0-15407883767313.png)</li><li>**OpenDSR API**では、リクエストのBearerヘッダーにトークンを貼り付けます。<br />`'Authorization': 'Bearer %AuthTokenV2%'`</li></ol></li></ol> |
| **APIトークンについて** | **APIトークンの詳細は、以下を参照してください。**<ul><li><Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">APIトークンの管理</Anchor><ul><li><Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/pull-api-aggregate-data">集計データのPull API</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/pull-api-raw-data">ローデータ</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/send-opendsr-api-requests#gdprリクエストの形式">OpenDSR API</Anchor></li></ul></li></ul> |