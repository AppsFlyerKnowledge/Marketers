---
title: PBA ｜ Web経由のインストール
metadata:
  keywords:
    - People Based Attribution
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-10-03T08:08:37Z'
  edited_at: '2026-11-26T18:36:38Z'
  id: 360002669837
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/360002669837
---
> **概要：** PBAのWeb経由のインストールダッシュボードでは、Webマーケティングがモバイルアプリのインストールに与える影響を把握し、Webキャンペーンの成果向上に活用できます。

**Web経由のインストールの活用例**

<Image align="center" alt="web_to_app_image.png" src="https://files.readme.io/9977aee19e1284e156252cf622fc3770bc730b91e5788c86f4c2977cb101ae36-360009607477.png" />

<div id="web-assisted-installs-analysis" />

## Web経由のインストールの分析

Web経由のインストールでは、アプリのインストールを促すWebマーケティング施策の効果を計測します。広告主は、インストールイベントに至るまでのWebの関与を確認し、Webサイトへの訪問からアプリのインストールにつながったメディアソースを特定できます。 Web経由のインストールをより正確に把握するには、アプリと<Anchor target="_blank" href="/marketers/ja/docs/onboarding-guide-to-people-based-attribution#2">Webサイト</Anchor>の両方でCUIDを設定してください。 

<div id="web-assisted-installs-headline-metrics" />

### Web経由のインストールの主要指標

主要指標には、アプリの総インストール数と、そのうちWebサイトが関与したインストール数が表示されます。Webサイトが関与したインストールは、オーガニックと非オーガニックに分けて表示されます。

<Image align="center" alt="WAIHeadline_en-us.png" src="https://files.readme.io/65310759fd91879aee94495a6ee4736e0e50afa81cfb1935d0f8c2eea6a1d79b-4408021659665.png" />

以下の表に示すシナリオを、Web経由のインストールの分析にお役立てください。

| インストールタイプ | インストールまでの経路 | 分析の観点 |
| --- | --- | --- |
| 総インストール数 | インストールに至るまでのいずれかの時点で、Webのメディアソースとのエンゲージメントがあったすべてのインストール。 | <ul><li>アプリの全インストールに対して、Webマーケティングはどの程度貢献しているか？</li><li>Webマーケティング施策は、各メディアソースやチャネルにどのように分布しているか？</li><li>Smart Bannersは貢献しているか？貢献している場合、その程度はどのくらいか？</li></ul> |
| オーガニックインストール | モバイルのメディアソースとのエンゲージメントを伴わないアプリインストール。 | <ul><li>Webからの流入だけで発生したオーガニックインストールはあるか？ある場合、その割合はどのくらいか？</li><li>主に貢献しているメディアチャネルはどれか？</li><li>ペイドメディア、オウンドメディア、アーンドメディアの割合はどうか？</li></ul> |
| 非オーガニックインストール | ユーザージャーニーはWebから始まります。 その後、モバイルキャンペーンとのエンゲージメントを経て、アプリがインストールされます。 | <ul><li>Webが影響した非オーガニックインストールはどのくらいあるか？</li><li>どのWebメディアチャネルやメディアタイプが、非オーガニックインストールに影響しているか？</li><li>有料のモバイルメディアソースとWebのメディアソースに重複はあるか？</li></ul> |

<div id="web-assisted-installs-dashboard" />

## Web経由のインストールダッシュボード

**Web経由のインストールダッシュボードを開くには：**

| 方法1 | 方法2 |
| --- | --- |
| <ol><li>AppsFlyerの上部メニューで、**マイアプリ** > 「**ブランドバンドルを表示**」を選択します。</li><li>PBAダッシュボードをクリックします。</li><li>「**Web経由のインストール**」タブを開きます。</li></ol> | <ol><li>AppsFlyerのサイドメニューで、**分析** > 「**People-based Attribution**」を選択します。</li><li>「**Web経由のインストール**」タブを開きます。</li></ol> |

<div id="website-assisted-installs-and-reinstalls" />

<Accordion title="Webサイトが関与したインストールと再インストール">

<Image align="center" alt="30day_us-en.png" src="https://files.readme.io/8ed154e962fb82a6381de81b19e7e4da1b258962427ec48a9e2b86ee576958eb-360009706598.png" />

Webサイトへの訪問から30日以内に発生したインストールは、Webサイトの影響を受けたものとみなされます。 インストールと再インストールには、リターゲティングによるインストール（リアトリビューション）も含まれ、オーガニックと非オーガニックの両方が対象です。

データの更新頻度については、<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#pba-daily">PBAの日次更新</Anchor>をご覧ください。

</Accordion>

<div id="dashboard-features" />

<Accordion title="ダッシュボードの機能">

ダッシュボードの各機能を使用すると、以下を行えます。

* Webからの流入を促すキャンペーンがアプリインストールに与える影響を把握し、最適化する。
* 非オーガニックのアプリインストールキャンペーンとWebマーケティングの連携を強化する。

| 機能 | 説明 |
| --- | --- |
| 日付選択とフィルター | ![Headfilter_us-en.jpg](https://files.readme.io/f86fd4671a8b2013bb2635f8553ba1bcb55bdade079da7ffbe1c5db55c29a832-360009607497.jpg)<ul><li>日付範囲を設定します。その期間中のアプリインストールが対象となります。</li><li>フィルター適用後のデータには、インストール前の直近のWebサイト訪問が含まれます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/using-pba-dashboards">フィルターとグループ化の設定方法</Anchor>をご確認ください。</li></ul> |
| フィルター | メディアソースのフィルターを使用し、Webサイト訪問時、アプリインストール時、またはその両方のメディアソースでインストールを絞り込めます。メディアソースのフィルターは複数設定できます。<br /><br /><Image alt="WebAssistMediaSource.jpg" src="https://files.readme.io/601e7ebf05da3a01f6d210ebd7fad9b2cc0e38bfe244457b84908e7cca07f2bf-360019757857.jpg" width="245px" /><br /><br />例：Webサイト訪問時のメディアソースをGoogle Searchに絞り込みます。<br /><br />**メディアソースのフィルターをGoogle Searchに設定するには：**<ol><li>「+」から、フィルタータイプとして「**メディアソース**」を追加します。</li><li>「**コンバージョン**」を選択します。</li><li>「**Google Search**」を選択します。</li></ol> |
| 主要指標 | 主要指標には、アトリビューション元別（オーガニックまたは非オーガニック）のアプリインストール数が表示されます。<br /><br />指標は、以下の区分で表示されます。<ul><li>オーガニック：有料のモバイルメディアソースとのエンゲージメントを伴わずに発生したインストール。</li><li>非オーガニック：有料のモバイルメディアソースとのエンゲージメント後に発生したインストール。</li></ul> |
| Webのメディアチャネル | ![W2Amediachannel_us-en.jpg](https://files.readme.io/bb7417b789c5d12dc663794027098343cea3e9f1941dd3bc355c634ca1621518-360009607557.jpg)<ul><li>インストールにつながったWebの<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules#media-source-channel">メディアチャネル</Anchor>の貢献度を示します。</li><li>フィルターを適用すると、各メディアチャネルの効果を評価できます。</li></ul> |
| Webのメディアソース | ![W2Amediasource.jpg](https://files.readme.io/fd623e449a9c47a7cf933c2c760ce98917497db138975082fd677bb0e7d89aa9-360009607577.jpg)<br /><br />アプリのインストールを促したWebのメディアソースの貢献度を示します。 |
| Web経由のインストールの推移 | ![W2Atable.jpg](https://files.readme.io/0b649fb448027a4597140fd86b90f59af76b5a0618d41c8acee35f54152f32f7-360009706658.jpg)<br /><br />メディアソースまたはメディアチャネルの表示を選択して、Webのアクティビティの推移を確認できます。 |
| インストールテーブル | ![WebsiteAttributionTable_us-en.png](https://files.readme.io/be34ee2977015735fd2d83560e2f5559e5fe96c1b74dd99864124af54cc345f1-4402586301585.png)<ul><li>Webとモバイルのメディアソースの関係を示すテーブルです。</li><li>Webとモバイルのメディアソースの組み合わせごとの指標から、Webのメディアソースが果たした役割を把握できます。<ul><li>**インストール数：** そのWebメディアソースからの訪問が、インストール前の最後の非ダイレクト訪問とみなされたインストールの数です。</li><li>Webまたはモバイルのメディアソースを選択すると、キャンペーン単位の詳細を確認できます。</li></ul></li></ul> |
| CSV出力 | 「**CSV出力**」をクリックして、インストールテーブルを出力します。 |

</Accordion>

<div data-zendesk-anchors="webassisted-installs-analysis=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%AE%E5%88%86%E6%9E%90 h_01HJR78C5VWASD9M52NR43DKG6=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%AE%E5%88%86%E6%9E%90 webassisted-installs-headline-metrics=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%AE%E4%B8%BB%E8%A6%81%E6%8C%87%E6%A8%99 h_01HJR78C5VXJPYP6P2A6BKGVN2=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%AE%E4%B8%BB%E8%A6%81%E6%8C%87%E6%A8%99 webassisted-installs-dashboard=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HJR78C5WQGENPBB5EBMHJ383=web%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HJR78C5XY39JFNWRYNP3CR65=website-assisted-installs-and-reinstalls h_01HJR78C5X4AEEX0S34YY08XF6=dashboard-features" />
