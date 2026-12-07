---
title: PBAダッシュボードの使い方
metadata:
  keywords:
    - pba
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2020-04-21T04:53:54Z'
  edited_at: '2026-11-26T18:36:52Z'
  id: 360007630318
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/360007630318
---
> **概要：** PBAダッシュボードの各機能を活用する方法を説明します。

<Image align="center" alt="AppsFlyer-People-Based-Attribution_us-en.png" src="https://files.readme.io/d2178dfedb2f67420e66626adbd72dd96ba9edc39fcb0be08648b01656fd2d4b-360010094118.png" />

<div id="pba-dashboards" />

## PBAダッシュボード

以下では、<Anchor target="_blank" href="/marketers/ja/docs/pba-website-attribution-dashboard">Webサイトアトリビューション</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/pba-web-assisted-installs">Web経由のインストール</Anchor>のダッシュボードについて説明します。

<div id="settings" />

## 設定

<div id="filtering-options" />

<Accordion title="フィルターのオプション">

（A）日付選択、（B）メインフィルター、（C）追加フィルターを使用すると、分析の目的に合わせてPBAダッシュボードの結果を絞り込めます。

<div id="filter-panel-in-pba-dashboards" />

#### PBAダッシュボードのフィルターパネル

<Image align="center" alt="PBAHeader_us-en.png" src="https://files.readme.io/aaa4040b69082c8507c604b530086404080d542b614fd20fcb0d5302221d7586-360019762657.png" />

**各項目の説明：**

（1）日付選択

（2）デフォルトのフィルター

（3）追加フィルター：「+」をクリックして、追加するフィルターを選択します。

**基本事項**

* フィルターパネルのデザインは、すべてのPBAダッシュボードで共通です。
* 利用できるフィルターは、以下の表のとおりダッシュボードによって異なります。
* 適用先の指定が必要なフィルター：表に示す一部のフィルターでは、どのデータに適用するかを指定する必要があります。例えば、Web経由のインストールダッシュボードの地域フィルターでは、Webとモバイルのどちらのメディアソースに適用するかを指定します。それぞれに地域フィルターを設定する場合は、適用先の異なるフィルターを2つ追加します。

<div id="available-filter-dimensions-per-dashboard" />

#### 各ダッシュボードで利用できるフィルター項目

<table><tbody><tr><th>フィルター</th><th>説明 / 値</th><th>Webサイトアトリビューション </th><th>Web経由のインストール</th><th>コンバージョン<br/>経路</th></tr><tr><td>日付選択</td><td><p>以下のいずれかのPBAコンバージョンイベントが発生した日付： </p><ul><li>アプリインストール</li><li>Webコンバージョン</li><li>モバイルコンバージョン</li></ul></td><td><p>Y</p></td><td><p>Y</p></td><td><p>Y</p></td></tr><tr><td>地域 </td><td><p>国・地域のリスト </p></td><td>Y</td><td><span>Y (1)</span></td><td><p><span>Y (2)</span></p></td></tr><tr><td>インストールタイプ</td><td>オーガニック、Smart Banners、カスタムリンク、有料</td><td>--</td><td><span>Y</span></td><td><span>--</span></td></tr><tr><td>メディアチャネル</td><td>広告、ダイレクト、メール、リファラル、オーガニック検索、ソーシャル</td><td>Y</td><td><span>Y</span></td><td><span>Y (2)</span></td></tr><tr><td>モバイルプラットフォーム</td><td>Android, iOS</td><td>--</td><td><span>Y</span></td><td><span>--</span></td></tr><tr><td>メディアソース </td><td><p>イベントのアトリビューション先メディアソース<span></span></p></td><td><p>Y</p></td><td><span>Y(1)</span></td><td><span> <font>Y (2)</font> </span></td></tr><tr><td><p>メディアタイプ</p></td><td><p>ペイドメディア、<a href="./owned-media-attribution" target="_blank">オウンドメディア</a>、アーンドメディア</p></td><td><p>Y</p></td><td>Y</td><td>Y (2)</td></tr><tr><td><p>コンバージョンイベント</p></td><td><p>コンバージョン経路で、指定したコンバージョンイベントに至る経路を表示</p></td><td><p>Y</p></td><td><p>--</p></td><td><p><span>Y</span></p></td></tr><tr><td><p>経路の長さ（ステップ数） </p></td><td><p>現在のコンバージョン経路ビューのステップ数：メディアソース、メディアチャネル、メディアタイプ</p></td><td><p>--</p></td><td><p>--</p></td><td><p>Y</p></td></tr><tr><td><p>経路の所要期間（日数）</p></td><td>最初のタッチポイントからコンバージョンまでの期間</td><td>--</td><td>--</td><td>Y</td></tr><tr><td colspan="5"><p><strong>（1）</strong>Web経由のインストールダッシュボードでは、フィルターの適用先としてWebまたはモバイルのメディアソースを指定します。同じ種類のフィルターを複数設定できます。設定例</p></td></tr></tbody></table>

</Accordion>

<div id="grouping-options" />

<Accordion title="グループ化のオプション">

**Web経由のインストール**と**Webサイトアトリビューション**のダッシュボードでは、グループ化のオプションを利用できます。

メディアソース、デバイス、国などの項目で、ダッシュボードのデータをグループ化できます。グループ化の項目を選択すると、結果のテーブルにデータ列が追加されます。項目を選択する順序によって、データの表示方法が変わります。

* デフォルトのグループ化項目：**メディアソース / キャンペーン**
* ドロップダウンで、1つ以上の項目を選択します。

<div id="example" />

> 📄 **例**
>
> Net\_AとNet\_Bで、同じターゲティングのキャンペーンを実施しています。
>
> **目的：** どちらのメディアソースの成果が高いかを確認します。
>
> <strong>方法：</strong><em>メディアソース</em>でグループ化し、同じオーディエンスを対象としたキャンペーンを確認します。

| グループ化項目 | 説明 | Web経由のインストール | Webサイトアトリビューション |
| --- | --- | --- | --- |
| デバイスタイプ | スマートフォン、タブレット、デスクトップ、TV、その他（認識されないデバイス） | Y | Y |
| 環境 | <ul><li>WebとモバイルのKPIを区別するために使用します。</li><li>Webサイトアトリビューションダッシュボード：OSとプラットフォームを組み合わせて表示します。例：Android/Web、iOS/Web、Windows/Web、Linux/Web</li><li>Web経由のインストール：iOS、Android、Windows</li></ul> | Y | N |
| 地域 | <ul><li>国別にトラフィックとエンゲージメントの傾向を確認します。</li><li>結果は、国ごとの投資判断に直接役立ちます。</li></ul> | Y | Y |
| メディアソース / キャンペーン | **メディアソース**<br /><br />コンバージョンのアトリビューション先メディアソース<ul><li>キャンペーンの詳細データを確認するには、キャンペーン > 広告セット > 広告の順に階層を掘り下げます。</li><li>確認できる階層は、メディアソースによって異なります。</li></ul>**キャンペーン名**<ul><li>URLパラメータに基づくキャンペーン名を利用できます。</li><li>キャンペーン名を利用できない場合もあります。</li></ul> | Y | Y |
| メディアチャネル | 広告、ダイレクト、メール、リファラル、オーガニック検索、ソーシャル | N | Y |
| メディアタイプ | ペイドメディア、<Anchor target="_blank" href="/marketers/ja/docs/owned-media-attribution">オウンドメディア</Anchor>、アーンドメディア | N | Y |
| プラットフォーム |  | N | Y |

</Accordion>

<div id="other-settings" />

<Accordion title="その他の設定">

| 設定 | 説明 |
| --- | --- |
| ブランドバンドル | PBAダッシュボードには、ブランドバンドル単位のデータが表示されます。バンドルは、Webサイト、Androidアプリ1本、iOSアプリ1本で構成されます。<ul><li>バンドルを構成するアプリの閲覧・編集ができる<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#よくある質問">権限</Anchor>があれば、そのバンドルを選択できます。</li><li>選択欄でバンドルを切り替えます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings">バンドルを作成・編集します。</Anchor></li></ul> |
| PBA設定 | <ul><li>コンバージョンイベントの設定</li><li>バンドル設定の変更</li></ul> |

</Accordion>

<div id="additional-information" />

## 追加情報

<div id="traits-and-limitations" />

<Accordion title="仕様と制限事項">

PBAのダッシュボードとレポートは、UTCを基準に<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#eod">日次</Anchor>で更新されます。

* 日次処理の対象は、前日に受信したイベントです。
* データの確定：
  * Web経由のインストールとWebサイトアトリビューションでは、コンバージョン後の最初の7日間に、PBAが追加の関連イベントを特定します。これにより、最終的にコンバージョンを促したと判断されるメディアソースが変わる場合があります。
  * 関連するローデータレポートでは、最初の7日間は*final\_data*フィールドがfalseになります。

PBAダッシュボードは現地通貨に対応しておらず、データはUSDで表示されます。

</Accordion>

<div data-zendesk-anchors="pba-dashboards=pba%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HNJGN4BYRH14QXS4SWQAHR8D=pba%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 settings=%E8%A8%AD%E5%AE%9A h_01HNJGN4BYF8NFYYWHG30RHEJH=%E8%A8%AD%E5%AE%9A h_01HNJGN4BYSHM9PFYQQ86ZR84X=filtering-options filter-panel-in-pba-dashboards=pba%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E3%83%91%E3%83%8D%E3%83%AB h_01HNJGN4BYVYY2MKK5G3RCS07W=pba%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E3%83%91%E3%83%8D%E3%83%AB filters-and-date-picker=%E5%90%84%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E9%A0%85%E7%9B%AE h_01HNJGN4BZ2KZAK120ZGT3B23W=%E5%90%84%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E9%A0%85%E7%9B%AE h_01HNJGN4BZV94W8W2GBXCZF563=grouping-options 01EDDQYQ8RWQZZTEZY9AVT1M64=%E4%BE%8B 01EDDQYQ8R5JPZE30ETV70FJVN=other-settings additional-information=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HNJGN4BZ9BMV7BQRQCKGYSSP=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HNJGN4BZFMG73SPZ1J4Z7TT5=traits-and-limitations" />
