---
title: Web Performance Measurementの導入
metadata:
  keywords:
    - Attribution
    - Agencies
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T19:35:31Z'
  edited_at: '2026-11-18T18:25:26Z'
  id: 43529798016401
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43529798016401
---
> **概要：** このガイドの導入手順に従って、Web Performance Measurementを設定します。設定が完了すると、Webサイトの訪問やWebイベントを流入元の成果として計測し、サイト上の重要な成果につながる要因を把握できます。また、クロスプラットフォームの計測にも対応します。

<div id="about-web-performance-measurement" />

## Web Performance Measurementについて

Web Performance Measurementは、訪問やWebイベントなど、Webサイト上での行動を、その行動につながった流入元に紐付けるためのソリューションです。ユーザーをサイトに誘導し、その後の行動に影響を与えたメディアソースとキャンペーンを把握できるため、パフォーマンスの計測とROIの最適化に役立ちます。

<div id="create-a-web-app-in-appsflyer" />

### AppsFlyerでのWebアプリの作成

<Embed title="Web Performance Measurementの導入" typeOfEmbed="youtube" url="https://www.youtube.com/embed/MOn_UsirYCU" providerUrl="https://www.youtube.com" />

<div id="set-up-network-integrations-postbacks-and-cost-measurement" />

### アドネットワーク連携・ポストバック・コスト計測の設定

<Embed title="Web Performance Measurementの導入" typeOfEmbed="youtube" url="https://www.youtube.com/embed/-sYIv3YQEwo" providerUrl="https://www.youtube.com" />

AppsFlyerでWebサイトの訪問とWebイベントの計測を開始するには、次のWeb Performance Measurement設定チェックリストに従って導入を進めてください。

<div id="web-performance-measurement-setup-checklist" />

## Web Performance Measurement設定チェックリスト

次の表で、必要な主な設定作業、担当者、作業順序を確認し、AppsFlyerでWeb訪問とWebイベントの収集を開始します。

| 作業 | 必要な対応 | 関連情報 | 担当者 |
| --- | --- | --- | --- |
| 1. Webアプリの作成 | ［**アプリ設定**］ページ：<ul><li>［**Web SDK ID**］をコピーして開発者に共有します。</li><li>レポートの［**タイムゾーン**］と［**通貨**］を設定します。</li><li>［**除外ドメイン**］を選択します。</li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer#web">Webアプリの設定</Anchor></li></ul> | マーケター |
| 2. ［任意］クロスプラットフォームのLTV計測用のプロダクトラインの作成 | クロスプラットフォームアトリビューションとユーザージャーニー全体の生涯価値（LTV）計測を有効にするには、プロダクトラインを作成して対象のアプリ・Webプロパティを紐付けるか、既存のプロダクトラインにWebアプリを追加します。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/product-line-group-apps-for-cross-platform-attribution">プロダクトラインの作成</Anchor></li></ul> | マーケター |
| 3. Web SDKの実装と設定 | WebサイトにAppsFlyer Web SDKを実装します。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/integrate-appsflyer-web-sdk">WebサイトへのWeb SDKの実装</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/use-the-web-sdk-test-page">Web SDK実装のテスト</Anchor></li></ul> | 開発者 |
| 4. S2S APIによるWebデータの送信 | S2S（サーバー間）APIを使用し、サーバーから直接AppsFlyerにWeb訪問とイベントを送信します。 Web SDKと併用して計測範囲を広げ、イベントデータに情報を追加することも、S2S APIのみで完全なサーバーサイド連携を構築することも可能です。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/server-to-server-s2s-api-for-web-performance-measurement">Web Performance Measurement向けS2S APIの設定</Anchor></li></ul> | ビジネスインテリジェンス（BI）エンジニア |
| 5. Webアプリのアトリビューション設定 | ［**アプリ設定**］ページで、ルックバック期間やユーザー獲得イベントなど、Webアプリのアトリビューションを設定します。  <br />**注意：** カスタムユーザー獲得イベントを選択できるのは、WebサイトにWeb SDKを実装した後です。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings">Webアプリのアトリビューション設定</Anchor></li></ul> | マーケター |
| 6. Web Performance Measurement用URLの作成 | 適切なアトリビューションパラメータを使用してURLを作成し、より正確で詳細なアトリビューション結果を取得します。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/choose-attribution-parameters-for-landing-page-urls">ランディングページURLのアトリビューションパラメータの選択</Anchor></li></ul> | マーケター |
| 7. 対応パートナーとの連携設定 | パートナーを有効にし、送信するポストバックを設定します。<br />対応パートナー：<ul><li>Google Ads</li><li>Meta Ads</li><li>TikTok Ads</li><li>Snapchat Ads</li></ul> | 次の媒体でWebサイトアプリ向けのWebキャンペーンを作成します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-create-web-campaigns-for-website-apps">Google Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/meta-ads-create-web-campaigns-for-website-apps">Meta Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-create-web-campaigns-for-website-apps">TikTok Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/snapchat-create-web-campaigns-for-website-apps">Snapchat Ads</Anchor></li></ul> | マーケター |
| 8. Data LockerからのWeb Performance Measurementデータの出力 | BIチームや分析チームがWebのユーザージャーニーを分析できるよう、Web Performance Measurementのローデータレポート用に**Data Locker**を設定します。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/export-web-performance-measurement-report-data-from-data-locker">Data LockerからのWeb Performance Measurementデータの出力</Anchor></li></ul> | マーケター / BIエンジニア |
| 9. クロスプラットフォームダッシュボードでのWebデータの確認 | Webのセッションとイベントが、クロスプラットフォームダッシュボードでどのように表示されるかを確認します。 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/my-dashboards#クロスプラットフォームダッシュボードでのwebアトリビューション">クロスプラットフォームダッシュボードのWebアトリビューション</Anchor></li></ul> | マーケター |
| 10. Webサイトキャンペーンのコスト計測<br /><br />**（ROI360のみ）** | ［**コスト設定**］で、対応するセルフレポーティングネットワーク（SRN）のGoogle、Meta（Facebook）、Snapchat、TikTokのコスト連携にWebアプリを接続します。  <br />  <br />接続すると、Webキャンペーンのコスト、クリック数、インプレッション数が、コストETLレポートとマイダッシュボードにほぼリアルタイムで表示されます。  <br />  <br />**ROI360アドバンスパッケージ**の場合は、コストETLの設定ページで対象アプリのリストにWebアプリを追加します。  <br />  <br />**注意：** アトリビューションリンクのランディングページURLには、キャンペーンIDが必要です。 | Webアプリを次のコスト連携に接続します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-create-web-campaigns-for-website-apps#webコストを利用したweb-performance-measurementのデータ分析">Google Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/meta-ads-create-web-campaigns-for-website-apps#webのコストデータとアトリビューションデータを組み合わせた計測">Meta Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/snapchat-create-web-campaigns-for-website-apps#ウェブコストでウェブ帰属データを測定する">Snapchat Ads</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl">コストETLの設定</Anchor></li></ul> | マーケター / BIエンジニア |

<div data-zendesk-anchors="about-appsflyer-web-attribution=web-performance-measurement%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KGN43TYPKCQ7H3SRRHHPT387=web-performance-measurement%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 how-to-create-a-web-app-in-appsflyer=appsflyer%E3%81%A7%E3%81%AEweb%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 h_01KVSNN9H462X8DVYBS6TJ8JXQ=appsflyer%E3%81%A7%E3%81%AEweb%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 how-to-set-up-network-integrations-postbacks-and-cost-measurement=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E9%80%A3%E6%90%BA%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%82%B3%E3%82%B9%E3%83%88%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KVSNSSZ7QY090JVWVTRF88ND=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E9%80%A3%E6%90%BA%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%82%B3%E3%82%B9%E3%83%88%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A appsflyer-web-attribution-setup-checklist=web-performance-measurement%E8%A8%AD%E5%AE%9A%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%83%AA%E3%82%B9%E3%83%88 h_01KGN43TYP1EV5KFQ37FC4SM0C=web-performance-measurement%E8%A8%AD%E5%AE%9A%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%83%AA%E3%82%B9%E3%83%88" />
