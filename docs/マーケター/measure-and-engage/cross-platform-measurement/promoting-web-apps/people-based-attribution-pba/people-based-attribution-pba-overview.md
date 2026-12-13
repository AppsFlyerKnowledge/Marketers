---
title: People-Based Attribution（PBA）｜概要
metadata:
  keywords:
    - People Based Analysis
    - People Based Attribution
    - People Based Attribution SDK
    - Developers
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-08-19T11:53:56Z'
  edited_at: '2026-11-18T18:25:54Z'
  id: 360002274017
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360002274017
---
> **概要：** People-Based Attribution（PBA）は、チャネル、プラットフォーム、デバイスを横断したカスタマージャーニーを一元的に把握するためのソリューションです。

<Image align="center" alt="PBANoSilos_us-en.gif" src="https://files.readme.io/1ac3614eb1b9d4c01bffbe904f1a060d1facd681ff32c274b12f0a15612a2e4a-360009359798.gif" />

<div id="pba-principles" />

## PBAの基本的な仕組み

* PBAはWebサイトとモバイルアプリのデータを統合し、ブランドの各種デジタル接点におけるキャンペーンのパフォーマンスを総合的に把握できるようにします。広告主はPBAを使用することで、デバイス単位ではなく、人を軸にカスタマージャーニーを理解できます。
* PBAダッシュボードやローデータレポートのデータは、マーケティング分析やキャンペーンの最適化に利用できます。
* Webサイトへの訪問やユーザーイベントのデータは、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide">SDKやAPIを使用して取得します。</Anchor>
* Webサイトへの訪問ごとに、その訪問につながったメディアソースを判定します。訪問の結果として発生したイベント（コンバージョン）は、その訪問をもたらしたメディアソースに<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules">アトリビューションされます</Anchor>。

<div id="pba-analytics-dashboards-and-raw-data" />

### PBAの分析ダッシュボードとローデータ

* PBAデータは、以下の分析ダッシュボードとレポートで確認できます。
  * Webサイトアトリビューション
  * Web経由のインストール
  * ローデータレポート
* ダッシュボードのデータは、モバイルプラットフォーム、メディアチャネル、メディアタイプなどのディメンションで<Anchor target="_blank" href="/marketers/ja/docs/using-pba-dashboards">絞り込みやグループ化</Anchor>ができ、詳しく掘り下げて分析できます。

<div id="website-attribution" />

### <Anchor target="_blank" href="/marketers/ja/docs/pba-website-attribution-dashboard">Webサイトアトリビューション</Anchor>

<Image align="center" alt="WebsiteAttributionTable_us-en.jpg" src="https://files.readme.io/46f03ee216dc23f3f184663aeef7d6b64ae6fb9a64e7a161ff0482e4d2eab204-360013057757.jpg" />

Webサイトへの訪問やコンバージョンにつながる流入元と、マーケティングキャンペーンを分析できます。広告単位まで掘り下げて、パフォーマンスの違いを把握できます。リンク内のすべてのAppsFlyerクエリパラメータに対応しており、ユーザーをAppsFlyerサーバーにリダイレクトする必要はありません。

<div id="web-assisted-installs" />

### <Anchor target="_blank" href="/marketers/ja/docs/pba-web-assisted-installs">Web経由のインストール</Anchor>

<Image align="center" alt="AppsFlyer-Web-to-App_us.en.gif" src="https://files.readme.io/4a278b57379c999d80fd7f1dfea750049f56c03ed32051f9af92577b2a51742a-360009705058.gif" />

Web経由のインストールを使用して、Webマーケティング施策がモバイルアプリのインストールに与える影響と成果を確認できます。

* ペイド・オウンド・アーンドといったメディアタイプ、直接流入・ソーシャルメディア・自然検索といったメディアチャネル、各メディアソースが、どのように相互に作用し、ユーザー獲得全体に貢献しているかを把握できます。
* Web施策によって発生したオーガニックインストールのアトリビューションを行えます。
* Web施策と非オーガニックインストールの関係も確認できます。

<div id="raw-data" />

### <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">ローデータ</Anchor>

ローデータレポートは、Data Lockerで利用できます。ユーザーをWebサイトに誘導したアトリビューション先のメディアソースなど、詳細な分析に役立つ情報が含まれています。

* **Web訪問：** Webサイトへの訪問
* **Webイベント**：サブスクリプションの登録や購入など、Webサイト上で行われた操作
* **Web経由のインストール**では、ジャーニー全体のデータが提供されます。
* BIツールを使ってデータを分析すると、さらに詳しい知見を得られます。
* <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">PBAのローデータの詳細</Anchor>を参照してください。

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/onboarding-guide-to-people-based-attribution">PBAの導入ガイド</Anchor>

<div data-zendesk-anchors="pba-principles=pba%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E4%BB%95%E7%B5%84%E3%81%BF 01ECF26CMJ8TB4ADT6VN277EMQ=pba%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E4%BB%95%E7%B5%84%E3%81%BF pba-analytics-dashboards-and-raw-data=pba%E3%81%AE%E5%88%86%E6%9E%90%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF 01ECF26CMJDA1HBC22DGRWY2EA=pba%E3%81%AE%E5%88%86%E6%9E%90%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF website-attribution=web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 01ECF26CMK0T5C9JKQ0SYMXQVM=web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 webassisted-installs=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB 01ECF26CMKDS16XWRBQ1SDAX2Q=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB raw-data=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF 01ECF26CMM4KHX9W94DND4BY8C=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF h_01HE0Y2KTXS06WHN57MQ91AD09=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
