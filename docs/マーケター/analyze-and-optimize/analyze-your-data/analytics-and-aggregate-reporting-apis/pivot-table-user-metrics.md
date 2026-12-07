---
title: ピボットテーブル ｜ ユーザー指標
metadata:
  keywords:
    - Pivot
    - Advertisers
    - 透视表
    - Premium
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2017-03-16T13:11:23Z'
  edited_at: '2026-11-26T18:53:25Z'
  id: 115001421846
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/115001421846
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要**：LTV、アクティビティ、Protect360、リテンションに関するユーザー指標を確認します。結果をCSVファイルでダウンロードし、BIシステムに取り込めます。ピボットでは、1回のクエリで複数のアプリを対象にできます。 Master APIの呼び出しの生成にも使用できます。

<div id="about-pivot-reports-page" />

## ピボットレポートページについて

ピボットでは、ユーザー獲得の指標を含むカスタムレポートを作成できます。用意されている複数の定義済みレポートを基に、レポートをカスタマイズできます。アカウント内のユーザーが作成したレポートは、すべてのユーザーが利用できます。

次の定義済みピボットレポートを利用できます。

* 日付別のメディアソース
* 階層全体
* コスト分析

**注意**：ピボットにキャンペーンデータを表示するには、そのキャンペーンにインストールが必要です。

<div id="pivot-procedures" />

## ピボットの操作手順

管理画面で、ピボットを作成したり、既存のピボットを変更したりできます。以下の各セクションの手順に従ってください。

**ピボットを使用するには**：

* AppsFlyerのサイドメニューで、**分析** > **ピボット**を選択します。  
  設定済みのレポートの一覧が表示されます。

<div id="pivot-page-controls-and-options" />

<Accordion title="ピボットページ ｜ 操作項目とオプション">

<Table>
  <thead>
    <tr>
      <th>
        列 / オプション
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        名前
      </td>
      <td>
        レポート名を選択すると、そのピボットが表示されます。
      </td>
    </tr>
    <tr>
      <td>
        列のクリック
      </td>
      <td>
        管理画面に表示されるとおり、一部の列は列名をクリックすると並べ替えられます。
      </td>
    </tr>
    <tr>
      <td>
        最終更新日時
      </td>
      <td>
        レポートの構造を最後に変更した日時。
      </td>
    </tr>
    <tr>
      <td>
        更新者
      </td>
      <td>
        ピボットを変更したユーザーの名前。
      </td>
    </tr>
    <tr>
      <td>
        アプリ名
      </td>
      <td>
        * 対象が1つのアプリの場合：アプリ名
        * 対象が複数のアプリの場合：アプリ数
      </td>
    </tr>
    <tr>
      <td>
        アクション
      </td>
      <td>
        | 操作 | 補足 |
        | --- | --- |
        | 複製 | 既存のピボットレポートをコピーします。 |
        | 名前を変更 | レポート名を変更します。 |
        | 変更履歴を表示 | レポートの構造について、誰が、いつ、どのような操作をしたかを確認します。 |
        | Master APIリンクをコピー | <Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor>でデータを取得するためのURLを生成します。 Master APIを使用するには、認証ヘッダーに指定する<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">APIトークン</Anchor>を取得する必要があります（管理者権限が必要）。 |
        | 削除 | 選択したピボットを削除します。 |
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="add-a-pivot-report" />

<Accordion title="ピボットレポートの追加">

**ピボットレポートを追加するには**：

1. <strong>「ピボットを追加」</strong>をクリックします。  
   「新しいピボット」ウィンドウが開きます。
2. ピボット名を入力します。
3. <strong>「送信」</strong>をクリックします。  
   「ピボットテーブルを追加」ウィンドウが開きます。
4. アプリ、ディメンション、指標を選択します。フィルターと値の表示方法を設定します。

| セクション | 説明 |
| --- | --- |
| アプリ | ピボットに含めるアプリを1つ以上選択します。 |
| ディメンション | <Image alt="" src="https://files.readme.io/9b0fda106b5de3401a71ceaeb45bac5cc4215b164e263a1422bf6097a9320553-360002246845.png" width="221px" /><br /><br />ディメンションを使用して、ピボットレポートのグループ化、構成、並べ替えを行います。<br /><br />**ディメンションを選択するには**：<ol><li>**ディメンション**をクリックします。</li><li>ディメンションを選択し、セクションにドラッグします。ディメンションは、ピボットに次のように反映されます。<ul><li>**行**：行に配置したディメンションによって、グループ化の階層が決まります。</li><li>**列**：列に配置したディメンションの値ごとに、表全体の結果が展開されます。</li></ul></li></ol> |
| KPI | <Image alt="" src="https://files.readme.io/6b210b1bdc38ee96ef8b73dcacbac3389b914aaef76a680604e41d4becbad807-360000640109.png" width="294px" /><br /><br />KPIは、次の種類に分かれています。<ul><li>LTV</li><li><Anchor target="_blank" href="/marketers/ja/docs/activity-dashboard#仕様と制限事項">アクティビティ</Anchor></li><li>リテンション：リテンション日、リテンション率。 **注意**：リテンションのセクションを下にスクロールすると、リテンション率とProtect360を選択できます（Protect360は有効化済みのアカウントのみ）。</li><li><Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api#kpis">指標について。</Anchor></li></ul>通常は、KPIを値セクションに配置します。必要に応じて、KPIをディメンションとして使用することもできます。<br /><br />KPIを該当するセクションにドラッグ＆ドロップします。 |
| 値 | 各KPIの演算子を選択し、計算方法を設定します。<ul><li>合計</li><li>件数</li><li>最大値</li><li>最小値</li><li>率</li><li>平均</li></ul> |
| フィルター | 必要なフィルターをフィルターセクションに配置します。フィルターの指定方法を設定します。<ul><li>テキスト</li><li>複数選択</li></ul> |

</Accordion>

<div id="view-a-pivot-report" />

<Accordion title="ピボットレポートの表示">

<Image align="center" alt="" src="https://files.readme.io/cb549ba9b17e75f05d723cdb56335232dd40c419ebfe7ecad08b80a71be46296-360002246865.png" />

**ピボットレポートを表示するには**：

* ピボットページでレポートを選択すると、内容が表示されます。
* レポートの表示オプション：

| セクション | 説明 |
| --- | --- |
| （1）選択したディメンション | 最初の列には、レポートのグループ化に使用するディメンションが表示されます。ピボットの編集ページで指定した順序に従ってグループ化されます。上の例では、最上位のディメンションがアプリ名で、その下にメディアソース、最後にインストール日が続きます。 |
| （2）指標 | 残りの列には、ピボットの編集ページで**値**として選択したKPIが表示されます。上の例では、最初のKPIがインプレッションで、その後にクリック、インストールなどが続きます。 |
| （3）フィルター | ピボットの編集ページで設定したレポートのフィルターが表示されます。絞り込み用の文字列を入力するか、ドロップダウンから複数の項目を選択できます。<br /><br />**![](https://files.readme.io/e7f16a6e848b8e9f6942615dd14257b3c0e358cefabbdcfe86c498612fcaae26-115004149786.png)** |
| （4）選択した日付 | 日付セレクターを使用し、対象を特定の日付に絞り込めます。任意の日付範囲を選択するか、あらかじめ用意された日付範囲のボタンを使用します。 |
| （5）アクション | [ピボットレポートの一覧](/docs/pivot-table-user-metrics#view-a-pivot-report)と同じ操作を、各ピボットレポートでも行えます。 |

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限

<div id="traits-and-limitations::e6883df" />

<Accordion title="仕様と制限">

| 項目 | 補足 |
| --- | --- |
| アドネットワークによるレポートへのアクセス | 不可 |
| 代理店によるアクセス | 不可 |
| 運用媒体の開示設定 | 対応 |
| アプリ固有のタイムゾーン | 対応<br /><br />例外：以下のいずれかに該当する場合、AppsFlyerはアプリ固有のタイムゾーンを使用せず、デフォルトのUTC+0を使用します。<ul><li>レポートに複数のアプリのデータが含まれ、アプリごとにタイムゾーンが異なる場合。</li><li>すべてのアプリのタイムゾーンが同じでも、コホートレポートの対象期間中に、少なくとも1つのアプリのタイムゾーンが変更された場合。レポートの対象期間は、次のように決まります。<ul><li>開始日：コンバージョンの日付範囲の初日。</li><li>終了日：コンバージョンの日付範囲の最終日に、表示期間の日数を加えた日。例：最終日が2019年1月1日。レポートの表示期間は30日。終了日は2019年1月31日。</li></ul></li></ul> |
| アプリ固有の通貨 | 結果は常にUSDで返されます。 |
| オーガニックデータ | 含む |
| 非オーガニックデータ | 含む |
| データの更新頻度 | データの更新頻度：日次。データの更新頻度は<Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor>と同じです。 |
| アカウントユーザーによるアクセス | 可 |
| リターゲティングの収益 | 含む |
| キャンペーン名の変更 | ピボットでは、キャンペーン名ごとのコストを、最後に報告されたキャンペーン名に統合しません。使用したキャンペーン名ごとに、コストが紐付いたままになります。 |
| リターゲティングデータ | <ul><li>リターゲティングデータの確認には、通常、<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホート</Anchor>を使用してください。</li><li>2025年2月1日以降のトラフィックに関するアクティビティKPIには、UAとリターゲティングを合わせた統合データが含まれます。</li></ul> |
| コストデータ | AppsFlyerは主にコストAPIを介してコストデータを取得します。データは連携済みパートナーから提供されます。<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">連携済みパートナーごとのディメンション一覧。</Anchor> |
| リテンション率 | リテンション率を取得するには、レポートにインストールを含めてください。 |
| レポートごとの最大行数 | 20万行 |
| 過去データ | <ul><li>LTVデータ：25か月（2年1か月）</li><li>アクティビティデータ：3年間</li></ul> |
| 平均DAUと平均MAU | 平均DAUまたは平均MAUに合計の集計方法を適用し、メディアソースやキャンペーンなどの単位でグループ化すると、合計に同じユーザーが重複して計上される場合があります。選択した期間内に同じユーザーがインストールとリエンゲージメントの両方を行うと、複数のグループに含まれるためです。 |

</Accordion>

<div data-zendesk-anchors="pivot-reports-page=%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HJR8389QPFKR9X6V52N7PHMM=%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 pivot-procedures=%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%81%AE%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 h_01HJR8389QPNRX8Y26VQWN0ZXP=%E3%83%94%E3%83%9C%E3%83%83%E3%83%88%E3%81%AE%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 pivot-page%E2%80%94controls-and-options=pivot-page-controls-and-options h_01HJR8389QDDWR8ZKCSDZGVAGP=pivot-page-controls-and-options h_01HJR8389R2C1E42JN9NFMS4CJ=add-a-pivot-report h_01HJR8389SQ40HZ8EXQME4807S=view-a-pivot-report traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90 h_01HJR8389SPJZG6AYGABB17V1N=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90 h_01HJR8389S19TVMVR60ZYAJMAA=traits-and-limitations::e6883df" />
