---
title: お知らせ ｜ Meta Adsのアプリ所有権の確認
metadata:
  keywords:
    - Facebook
    - Advertisers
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
  created_at: '2022-04-12T09:40:58Z'
  edited_at: '2026-11-18T14:57:44Z'
  id: 5410285239313
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/5410285239313
---
| **告知日** | 2022年4月7日 |
| --- | --- |
| **変更内容** | **<span id="h_01HG5TS8MTCHDMF3J56ADXX466"></span>重要**<br />2023年上半期中に、新規アプリと**既存アプリ**の両方について、すべてのアプリ所有者に、AndroidまたはiOSモバイルアプリの所有権の確認が義務付けられる予定です。アプリの所有権が確認されていない場合、モバイルアプリのインストールに向けたアプリ広告の最適化ができなくなります。<br /><br /><br /><br />2022年4月7日以降、Meta Adsに新しく追加するアプリの所有者は、所有権を確認する必要があります。 Facebook、Instagram、Messenger、FANなど、Metaのすべての広告プラットフォームと、すべてのOSが対象です。<br /><br />**所有権を確認しない場合、プラットフォームへのアクセスやその他のアプリ機能に支障が生じる可能性があり、以下ができなくなります。**<ul><li>**モバイルアプリのインストールを目的とするキャンペーンの実施**</li><li>**モバイルアプリのインストールに向けたアプリ広告の配信最適化**</li></ul> |
| **必要な対応** | Meta Adsでは、新しいアプリを追加する場合、または4月7日以降に追加したアプリを編集する場合に、広告主によるアプリ所有権の確認が必要です。まず、アプリストアの掲載情報に指定したWebサイトのドメインで、<br />app-ads.txtファイルを更新します。次に、Meta for Developersのアプリダッシュボードに移動し、アプリIDを入力して所有権を確認します。<br />Meta Adsが、指定したドメインURLにapp-ads.txtファイルがあることを確認し、アプリの所有権を検証します。<ul><li>**所有権の確認方法は、<Anchor target="_blank" href="https://www.facebook.com/business/help/441531361057663">詳しい手順</Anchor>を参照してください。**</li><li>**app-ads.txtに問題がある場合は、<Anchor target="_blank" href="https://developers.facebook.com/docs/audience-network/optimization/best-practices/troubleshoot-app-ads">トラブルシューティングガイド</Anchor>を参照してください。**</li><li>**<Anchor target="_blank" href="https://iabtechlab.com/wp-content/uploads/2019/03/app-ads.txt-v1.0-final-.pdf?fbclid=IwAR2U1W8QXLcH3OGdB-yLpkH6irqyCijwhYH-gf52BbsRHUu3hpnS4IDlWac">app-ads.txtに必要な仕様</Anchor>もご確認ください。**</li></ul> |
| **よくある質問** | <ul><li>**認証していないアプリも、引き続き広告を配信できますか？**<br />4月7日以降に追加した未認証のアプリで広告を継続するには、対応するアプリストアのリンクを追加し、アプリインストール向けの最適化を使用しないようにする必要があります。アプリ認証によって制限されるのはアプリインストール向けの最適化のみで、広告全体ではありません。</li><li>**app-ads.txtを追加した後、PlayストアやApp StoreでSDKを再公開する必要はありますか？**<br />はい。開発者のWebサイトにapp-ads.txtを追加した後、新しい開発者のWebサイトを反映するため、Playストア（Android）とApp Store（iOS）の掲載情報を更新する必要があります。これは、アプリストアの掲載情報に開発者のWebサイトが記載されていなかった場合にのみ必要です。注意：開発者のWebサイトの記載は、App StoreやPlayストアの必須要件ではありません。アプリストアの掲載情報の承認には、約1週間かかります。</li></ul> |