---
title: マーケター向けSSOT（Single Source of Truth）のData Lockerレポート
metadata:
  keywords:
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2024-07-08T14:14:21Z'
  edited_at: '2026-11-10T19:05:11Z'
  id: 26542697382417
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/26542697382417
---
> **概要：** Data LockerのSSOT（Single Source of Truth）レポートは、IDマッチングやSKANなど、異なるアトリビューション方法のデータを統合し、アプリキャンペーンのパフォーマンスを正確かつ一元的に把握できるようにします。  社内のBIシステムにデータを取り込み、分析とレポート作成を充実させることができます。

<span id="ssot-reports-in-data-locker"></span>注意：SSOTのData Lockerレポートには、アクティビティ基準ではなく、LTV基準のデータが含まれます。つまり、アプリ内での行動やイベントの発生日を基準としたデータではなく、すべてのタッチポイントを通じたユーザーのLTVを反映します。

<div id="what-is-data-locker" />

## Data Lockerとは

Data Lockerは、AWS、GCS、Snowflakeなどの主要なクラウドプラットフォームに、データを直接配信する安全なソリューションです。マーケターは社内のBIシステムにデータを簡単に取り込み、包括的な分析やレポート作成に活用できます。<Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports?query=data%20locker">詳細</Anchor>。

<div id="what-is-single-source-of-truth-ssot" />

## SSOT（Single Source of Truth）とは

SSOTは、IDマッチングやSKANなど、異なるアトリビューション方法のデータを統合することで、データの分散という課題を解決し、アプリキャンペーンのパフォーマンスを正確かつ一元的に把握できるようにするソリューションです。<Anchor target="_blank" href="/marketers/ja/docs/single-source-of-truth-ssot-guide-for-ios-attribution">詳細</Anchor>。

<div id="benefits-of-ssot-reports-in-data-locker" />

## Data LockerでSSOTレポートを利用するメリット

SSOTレポートのメリットは、以下のとおりです。

* **アトリビューション全体を正確に把握：** SSOTが異なるアトリビューション方法のデータを統合し、複数の方法でアトリビューションされたインストールの二重計上を防ぎます。これにより、実際のユーザー行動とアトリビューションを反映した正確なデータを提供します。
* **BIシステムへのデータ取り込み：** SSOTは、集計データを使用して社内BIシステムを構築するための、効率的で正確な手段を提供します。すべてのディメンションと指標にわたり、アトリビューション、アプリ内イベント、収益のデータを網羅します。このデータをBIシステムに取り込むことで、ユーザーのプライバシーを保ちながら、キャンペーンのパフォーマンスと最適化のプロセスを改善できます。
* **可能な限り細かな粒度**：SKAN特有のデータ欠損をモデリングで補完する場合でも、SSOTは可能な限り詳細なデータを提供します。この詳細なデータが、根拠に基づく的確な意思決定を支援します。

<div id="setting-up-data-locker" />

<Accordion title="Data Lockerの設定">

SSOTまたはSSOTレポートを有効にするには、以下のいずれかの手順を実行します。

| 現在、Data Lockerでデータを取得していますか？ | 手順 |
| --- | --- |
| はい | ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)Data Lockerにレポートを追加するには：<ol><li>AppsFlyerのサイドメニューで、**出力 > Data Locker**を選択します。</li><li>取得するレポートをすべて選択します。</li><li>**Save configuration**をクリックします。<br />翌日からレポートを取得できます。</li></ol> |
| いいえ | ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)**Data Lockerの設定**：<ol><li>Data Lockerの初回設定（<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#set-up-data-locker">広告主</Anchor> \| <Anchor target="_blank" href="/partners/ja/docs/data-locker-for-partners">パートナー</Anchor>）を完了します。</li><li>Data Lockerにレポートを追加します。<ol><li>AppsFlyerのサイドメニューで、**出力 > Data Locker**を選択します。</li><li>取得するレポートをすべて選択します。</li><li>**Save configuration**をクリックします。<br />翌日からレポートを取得できます。</li></ol></li></ol> |

</Accordion>

<div id="ssot-report-facts" />

<Accordion title="SSOTレポートの基本情報">

| 名前 | 説明 |
| --- | --- |
| 利用可能なレポート | 以下のレポートを利用できます。<ul><li>ユーザー獲得：コンバージョンをユーザー獲得チャネルにアトリビューションします。リエンゲージメント期間中に発生したインストール後のアクティビティも含まれます。</li><li>リターゲティング：以下のイベントのコンバージョンを、リターゲティングチャネルにアトリビューションします。<ul><li>リアトリビューションに伴って発生したイベント。</li><li>リエンゲージメント期間中に発生したイベント。</li></ul></li><li>統合：AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">二重アトリビューション</Anchor>のルールに従い、最後に接触したチャネルにコンバージョンをアトリビューションします。そのため、リエンゲージメント中に発生したインストール後のアクティビティは、UAのメディアソースではなく、リターゲティングのメディアソースに表示されます。</li></ul> |
| レポートの対象期間 | インストール後30日までのコホート収益指標（D7、D14、D21、D30）を提供します。注意：D7を超える期間では、収益指標のみに対応しています。 |
| ディレクトリ構造 | ディレクトリは、インストール日ごとに整理されます。インストール日ごとのフォルダーには、日次で作成される複数のバージョンが含まれます。各バージョンは、そのインストール日の最新の累積データを反映します。そのため、取得できる最新バージョンのみを処理してください。[詳細](/docs/single-source-of-truth-ssot-data-locker-report-for-marketers#ディレクトリ構造) |
| レポートの構造 | レポートのスキーマ（含まれるディメンションと指標）は固定されており、変更できません。 |
| タイムゾーン | UTC |
| データの更新頻度・反映時間 | <ul><li>日次。</li><li>指標は、1日の終わりである00:00 UTC時点で利用可能なデータを使用して計算されます。</li><li>SLA：新しいレポートは、16:00 UTCまでにData Lockerで取得できます。毎日、直近15日分のインストール日について、新しいバージョンが作成されます。[詳細を表示](/docs/single-source-of-truth-ssot-data-locker-report-for-marketers#report-folder-hierarchy)</li></ul> |

</Accordion>

<div id="directory-structure" />

## ディレクトリ構造

<div id="report-folder-hierarchy" />

<Accordion title="レポートのフォルダー階層">

* 最上位のフォルダーは、レポートの種類ごとに整理されます。指定可能な値：
  * ssot\_unified
  * ssot\_retargeting
  * ssot\_user\_acquisition
* その中のサブフォルダーは、インストール日ごとに整理されます。

**バージョン管理**

* 各インストール日のフォルダーには、日次で作成される複数のバージョンが含まれます。
* 各バージョンは、そのインストール日の最新の累積データを反映します。
* レポートには、そのインストール日について取得可能なすべてのデータが含まれます。 例えば、4月18日時点の各インストール日の最新バージョンには、4月18日のその時点までのすべてのデータが含まれます。
* ヒント：正確性を保つため、常に取得可能な最新バージョンを処理してください。

各インストール日につき、最大31バージョンです。 31日後には、すべての指標が確定し、データが完全になります。 [詳細](/docs/single-source-of-truth-ssot-data-locker-report-for-marketers#partial-data)。

</Accordion>

<div id="directory-and-filename-structure" />

<Accordion title="ディレクトリとファイル名の構造">

レポートのパスは、以下の形式です。

`<bucket-name>`/t=`<ssot_unified OR ssot_retargeting OR ssot_user_acquisition>`/install\_date=`<yyyy-mm-dd>`/version=`<unix timestamp>`/`<parquet file number>`

広告主のバケット内のフォルダー階層の例：

```
bucket
|
└── t=ssot_unified
    |
    ├── install_date=2024-05-05
    |   |
    |   └── version=1714890235
    |   |    |
    |   |    ├── part-00000-4762858-d62a-446e-b499-dd05f2d5434d-c000.csv.gz
    |   |    |
    |   |    ├── part-00001-4762858-d62a-446e-b499-dd05f2d5434d-c000.csv.gz
    |   |    │
    |   |    └── part-00002-4762858-d62a-446e-b499-dd05f2d5434d-c000.csv.gz
    |   |
    |   |
    |   └── version=1714890286
    |        |
    |        ├── part-00000-1d295376-d024-4321-8d34-1fbb37cbb58d-c000.csv.gz
    |        |
    |        ├── part-00001-1d295376-d024-4321-8d34-1fbb37cbb58d-c000.csv.gz
    |        │
    |        └── part-00002-1d295376-d024-4321-8d34-1fbb37cbb58d-c000.csv.gz
    |   |
    .   . 
    .   .
```

凡例：

* t：レポートのトピック（種類）。
* install\_date：アプリのインストール日。インストール後のアクティビティは、ユーザーが行動した日ではなく、アプリをダウンロードしたインストール日に基づいて表示されます。
* version：バージョンの作成日時を示すUnixタイムスタンプ。

</Accordion>

<div id="report-structure" />

## レポートの構造

レポートは、ディメンションと指標で構成されます。

指標には、アトリビューション、収益、イベントを実行したユニークユーザーのデータが含まれます。コスト関連の指標（ROIやROASなど）を計算するには、収益とコストの両方の指標が必要です。収益指標はSSOTレポートに、コスト指標はROI360のコストETLに含まれます。

<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/1e32M7XW7Lr7s7LTZUKO4EGwm4VrbbfwT/pub?output=xlsx">サンプルレポートをダウンロード</Anchor>

<div id="field-formats" />

<Accordion title="フィールドの形式">

<Table>
  <thead>
    <tr>
      <th>
        形式名
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        文字列［n］
      </td>
      <td>
        文字列の最大長。通常、データの受信時にフィールド長の制限は適用しませんが、その後にデータが切り詰められる場合があります。
      </td>
    </tr>
    <tr>
      <td>
        時刻の文字列
      </td>
      <td>
        文字列の形式：

        ```
        yyyy-mm-dd hh:mm:ss。
        ```

        例：

        ```
        2019-09-17 00:09:25
        ```
      </td>
    </tr>
    <tr>
      <td>
        列挙型［n］
      </td>
      <td>
        列挙型フィールドには、特定の値のみを指定できます。例えば、selected\_currencyは3文字で、指定された通貨コードのみを格納できます。
      </td>
    </tr>
    <tr>
      <td>
        タイムスタンプ
      </td>
      <td>
        10桁のUNIXタイムスタンプ。例：  
        2020年8月4日の07:25 UTCは、以下のようになります。

        ```
         "timestamp": "1596525944"
        ```
      </td>
    </tr>
    <tr>
      <td>
        真偽値
      </td>
      <td>
        フィールドの値は、*TRUE*または*FALSE*です。
      </td>
    </tr>
    <tr>
      <td>
        整数
      </td>
      <td>
        整数
      </td>
    </tr>
    <tr>
      <td>
        浮動小数点数
      </td>
      <td>
        小数点以下の値を持つことができる浮動小数点数。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="dimensions" />

<Accordion title="ディメンション">

<Table>
  <thead>
    <tr>
      <th>
        フィールド名
      </th>
      <th>
        説明
      </th>
      <th>
        形式
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        af\_ad\_id
      </td>
      <td>
        広告の識別子。キャンペーン階層。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        af\_ad
      </td>
      <td>
        広告名。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        af\_adset\_id
      </td>
      <td>
        広告セットの識別子。キャンペーン階層。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        af\_adset
      </td>
      <td>
        広告セット名。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        app\_id
      </td>
      <td>
        IDプレフィックスを含むアプリID（広告主のアプリ）。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        attribution\_method
      </td>
      <td>
        イベントのアトリビューションに使用された仕組み。 AppsFlyerのアトリビューション方法、SKAdNetwork（SKAN）、オーガニックなどがあります。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        attributed\_touch\_type
      </td>
      <td>
        指定可能な値：click、impression、null。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        campaign
      </td>
      <td>
        アドネットワークからAppsFlyerに送信されたキャンペーン名。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        af\_c\_id
      </td>
      <td>
        キャンペーンの識別子。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        days\_post\_attribution
      </td>
      <td>
        コンバージョンが発生した日からの経過日数（コンバージョンの発生時刻からの経過時間ではありません）。  
        ヒントリテンションやKPIの対象日数の計算に使用します。
      </td>
      <td>
        整数
      </td>
    </tr>
    <tr>
      <td>
        event\_name
      </td>
      <td>
        イベントを識別します。特定の意味を持つイベント名と、広告主がアプリ内で設定したアプリ内イベントの名前があります。

        | event\_name | ユーザーの行動 |
        | --- | --- |
        | af\_conversion | ユーザーがコンバージョンしました。 conversion\_typeで、インストール、再ダウンロード、リアトリビューション、リエンゲージメントのいずれかを識別します。 |
        | 広告主が定義したアプリ内イベント | アプリ内イベントを実行しました。 |
        | af\_ssot\_organic | すべてのイベントのオーガニック収益の集計に使用します。  <br />  <br />注意：af\_ssot\_organicは、SKANの全体収益の計測スキーマを使用するアプリについて、すべてのオーガニック収益データを集計する、システムが生成するイベントです。 SKANの制限により、アプリ内イベント別の詳細な収益が取得できない場合に表示されます。イベント単位でレポートできない場合でも、オーガニック収益の合計を確認できるようにします。 |
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        geo
      </td>
      <td>
        ISO国コード。 AppsFlyerの従来のアトリビューション方法ではユーザーのIPアドレスから取得し、SKANではアドネットワークからのデータ補完またはモデリングで取得します。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        install\_date
      </td>
      <td>
        アプリのインストール日。   

        SKAN：ポストバックの到着時刻に基づき、AppsFlyerが推定します。   

        AppsFlyerのアトリビューション方法：  
        ・ユーザー獲得：インストール後の初回起動  
        ・リターゲティング：リエンゲージメントまたはリアトリビューション後の初回起動  

        注意：`install_date`が列として提供されるのは、BigQueryやSnowflakeなどのデータウェアハウス接続のみです。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        is\_primary\_attribution
      </td>
      <td>
        UA：true。

        リターゲティング：リエンゲージメント期間中は、元のメディアソース（リエンゲージメント前）とリエンゲージメントのメディアソースの両方にアトリビューションされます。イベントがリエンゲージメント期間内に発生した場合：元のメディアソースはFALSE（プライマリアトリビューションではない）になります。リエンゲージメントのメディアソースはTRUEになります。
      </td>
      <td>
        真偽値
      </td>
    </tr>
    <tr>
      <td>
        media\_source
      </td>
      <td>
        イベントのアトリビューション先のアドネットワーク。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        selected\_currency
      </td>
      <td>
        アプリ設定で指定した、3文字の通貨コード（USD、EURなど）。 ISO-4217形式。 SSOTの管理画面で収益を表示する際と同じ通貨です。
      </td>
      <td>
        文字列
      </td>
    </tr>
    <tr>
      <td>
        conversion\_type
      </td>
      <td>
        指定可能な値：  
        インストール：ユーザーが初めてアプリをダウンロードして開いた場合。  
        リアトリビューション：ユーザーがアプリを再インストールし、新しいキャンペーンにアトリビューションされた場合。  
        再ダウンロード（SKAN）：ユーザーがアンインストール後に再びアプリをインストールした場合。  
        リエンゲージメント：ユーザーがリターゲティング広告に接触した後、再びアプリを開いた場合。
      </td>
      <td>
        文字列
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="metrics" />

<Accordion title="指標">

| Data Lockerで使用する名前 | 説明 | 形式 |
| --- | --- | --- |
| revenue\_selected\_currency | 選択した通貨での累積収益額。小数点以下2桁まで。  <br />例：event\_name=purchase、days\_post\_attribution=2の場合、インストール後2日以内の購入イベントの収益合計を表します。2日目だけの収益ではありません。 | 倍精度浮動小数点数 |
| revenue\_usd | 米ドルでの累積収益額。  <br />例：event\_name=purchase、days\_post\_attribution=2の場合、インストール後2日以内の購入イベントの収益合計を表します。2日目だけの収益ではありません。 | 倍精度浮動小数点数 |
| skan\_duplicates | SKANとAppsFlyerの他の方法で重複してアトリビューションされたインストールは、SSOTデータでの二重計上を防ぐために除外されます。 | 長整数 |
| uninstalls\_count | アプリをインストールした後に、アンインストール（削除）したユーザー数（ユーザー獲得のみが対象）。 | 長整数 |
| unique\_users | イベントを実行したユニークユーザー数。値は累積値です。  <br />例：event\_name=purchase、days\_post\_attribution=2の場合、インストール後2日以内に購入したユニークユーザー数を表します。2日目だけの人数ではありません。 | 整数 |

</Accordion>

<div id="modeled-data" />

<Accordion title="モデリングされたデータ">

AppsFlyerは、SKAdNetworkの基本レポートでは取得できないデータをモデリングで補完します。

* Nullのコンバージョン値（CV）：SKANでは、ユーザーのプライバシーを保護するために、Appleが実際のデータを「Null」に置き換える場合があります。データの欠落を防ぐため、SSOTはこれらのNull値をモデリングで補完します。<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#null-conversion-values">詳細</Anchor>。
* インストール後の長期指標：SKANでは、インストール後の最初の2日間を超える期間のデータ粒度が限られるため、正確性に影響する場合があります。データの品質を保つため、days\_post\_attributionが2を超える期間の収益と、アプリ内イベントを実行したユニークユーザー数をモデリングします。<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#revenue-ltv">詳細</Anchor>。

地域データ：SKANではデータの粒度が制限され、地域データを取得できないことがよくあります。その場合、効率的にパフォーマンスを分析できるように、データをモデリングします。<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#geo">詳細</Anchor>。

**初回バージョンのオーガニック地域データ**

* SSOTのData Lockerレポートは、同じ`install_date`について複数の**バージョン**が生成されます。
* **初回バージョン**では、地域別分布のモデリング結果がまだ利用できないため、**オーガニックの地域データが**`null`になる場合があります。
* **後続のバージョン**では、追加のSKANポストバックの処理後に地域別分布のモデリング結果が利用可能になり、オーガニックの地域データが入力される場合があります。

</Accordion>

<div id="partial-data" />

<Accordion title="不完全なデータ">

最近のインストール日を分析する場合、インストール後の長い期間（7日間など）の指標は、データがまだ出そろっていない場合があります。この場合も指標は表示されますが、一部のデータのみを反映した値になります。

目安は、以下のとおりです。

* 取得可能になったデータから、順次レポートに表示されます。
* 5日後には、インストール後2日間の指標がそろいます*。
* 7日後には、インストール後7日間の指標がそろいます。モデルによる値の調整は、インストール後15日まで続く場合があります。

データが不完全になる理由：

* データの蓄積：インストール日からの経過日数が分析対象の期間より短い場合、データは蓄積途中であり、まだそろっていません。
* SKANの遅延：SKANデータはランダムな遅延を伴って受信されます。例えば、インストール後の最初の2日間のアクティビティは、インストールから最大96時間（4日）後に受信される場合があります。
* モデリングのタイミング：インストール後2日間を超える期間のSKANデータは、モデリングで補完されます。モデルによる最初の推定値は、7日後に生成されます。この期間（2～7日目）は、AppsFlyerの従来のアトリビューション方法のデータは利用できますが、モデリングされたSKANデータはまだ利用できません。

例（インストール日を1月1日とした場合）：

* 1月2日：SKANデータは、まだ受信されていません。インストール後2日間のデータと7日間のデータは同じ値で、どちらもAppsFlyerの従来のアトリビューション方法のデータのみからなる、不完全なデータです。
* 1月3日：SKANデータの一部を受信しています。インストール後2日間のデータはまだ不完全ですが、SKANデータが一部含まれるようになります。インストール後7日間のデータには、モデリングされたSKANデータはまだ含まれません（最初の推定値はインストールから7日後に利用可能になります）。そのため、インストール後2～7日目には、7日間の値が2日間の値より小さくなる場合があります。
* 1月6日：最大遅延のポストバックも含め、インストール後の最初の2日間のSKANデータをすべて受信しています。インストール後2日間の指標がそろいます。この時点では、インストール後7日間の指標はまだそろっていません。
* 1月8日：インストール後7日間のモデリングされたSKANデータがそろいます。モデルによる値の調整は、1月16日まで続きます。

注意：SKANの14日、21日、30日のデータにも同じ考え方が適用されます。つまり、day[X]の指標（[X]は7、14、21、30）は、インストール日から[X]日が経過して初めて利用可能になります。

</Accordion>

<div id="bi-developer-considerations" />

## BI開発者向けの留意点

**レポートに含まれるデータの範囲：**

ユーザー獲得のインストール、リターゲティングのリアトリビューション（SKANでは再ダウンロード）、リエンゲージメントと、それぞれに関連するアプリ内イベントが含まれます。

<div id="loading-reports" />

<Accordion title="レポートの取り込み">

統合、ユーザー獲得、リターゲティングのレポートは、個別に、またはまとめてBIシステムに取り込めます。まとめて取り込んだ後、自社でビューを絞り込む場合：

* 統合レポート：is\_primary\_attributionがtrueまたはnullのデータを使用します。
* ユーザー獲得レポート：conversion\_type=Installを使用します。
* リターゲティングレポート：conversion\_type=re-engagementまたはre-attributionを使用します。
* 統合ビュー：取り込み処理で統合ビューを使用する場合、キャンペーンの種類ごとにデータを分けられます。

* conversion\_type=install、re-engagement、re-attribution（SKANでは再ダウンロード）を使用します。
* 詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">リターゲティングイベントの二重アトリビューション</Anchor>を参照してください。

</Accordion>

<div id="days-postattribution" />

<Accordion title="アトリビューション後の経過日数">

<div id="important" />

> 🚧 **重要**
>
> レポートにはdays\_post\_attributionディメンションが含まれ、インストール後の経過日数に応じて収益とユニークユーザーのデータを分類します。

* アトリビューション（インストール、リエンゲージメントなど）の場合、値は0です。
* 収益とアプリ内イベントのデータは、事前に定義されたコホートに分類されます。現在は、インストール後「2」日間と「7」日間に限られます。

<strong>アプリ内イベントと収益を正確に分析するには、days\_post\_attributionディメンションで絞り込む必要があります。</strong>以下のクエリ例を参照してください。

よくある誤りは、特定のディメンションの組み合わせについて、収益列を単純に合計してしまうことです。この方法では、一部の収益がdays\_post\_install=2とdays\_post\_install=7で二重計上されるため、誤った数値になります。特定のアプリ内イベントのユニークユーザー数を分析する場合も同様です。

</Accordion>

<div id="considerations" />

<Accordion title="ヒント">

* 最新バージョン：各インストール日について、取得可能な最大のバージョン番号を選択してください。これが最新のデータです。バージョン番号はUnixタイムスタンプ形式のため、値が最大のものが最新バージョンです。これにより、最も正確で新しい情報を使用して分析できます。
* 収益の計算：米ドルでの収益は、イベント発生日の為替レートで計算されます。
* アトリビューションの分析：event\_name=af\_conversionのレコードは、アトリビューション（インストール、リアトリビューション〈SKANでは再ダウンロード〉、リエンゲージメント）を表します。アトリビューション数はユニークユーザー指標に表示され、これらのレコードの収益指標は空欄になります。 days\_post\_attributionの値は0です。
* ダッシュボードとの比較：Data Lockerのデータとダッシュボードのインストール数を比較する際は、コンバージョンの種類が`install`のデータと`re-download`のデータを合計します。ダッシュボードのインストール指標には、両方のコンバージョンの種類が含まれます。個別のData Lockerレポートから両方を取得するには、`install`のコンバージョンをユーザー獲得レポートから、SKANの`re-download`のコンバージョンをリターゲティングレポートから取得します。
* アプリ内イベントの分析：event\_nameが「af\_conversion」以外のレコードは、アプリ内イベントを表します。イベントを実行したユニークユーザー数はユニークユーザー指標に、イベントによる収益は収益指標に表示されます。
* コンバージョンの種類：このディメンションで、ユーザー獲得とリターゲティングのコンバージョンを区別します。 SKANデータでは、インストールと再ダウンロードをさらに分けて確認できます。 SSOTダッシュボードとの比較では、どちらもインストールとして扱われます。
* 広告収益イベント：取得可能な場合に含まれます。
* データの分割：すべてのアプリのデータが1つのファイルで提供されます。アプリごとにデータを分けるには、App IDフィールドを使用するか、Data Lockerでアプリ別の分割を設定してください。
* コスト、クリック、インプレッションなど、アトリビューション前のデータはコストETLレポートから取得してください。

</Accordion>

<div id="example-use-cases" />

<Accordion title="活用例">

以下に、BI開発者がData Lockerで取得したデータを活用する、代表的で実用的な例を示します。各例に、SQL文とExcelでの表示例を記載しています。

<div id="calculating-total-attributions-per-campaign" />

<Accordion title="キャンペーン別のアトリビューション合計の計算">

このクエリでは、以下を行います。

* インストール日ごとに、キャンペーン別のユニークなアトリビューション数を合計します。
* イベント名「af\_conversion」と特定のキャンペーンID（af\_c\_id）でコンバージョンを絞り込みます。

```sql
SELECT install_date, SUM(unique_users) AS total_attributions
FROM ssot_unified
WHERE event_name = 'af_conversion'
    AND af_c_id = '4475903638579'  -- Change to your specific campaign
    AND app_id = 'YOUR_APP'
GROUP BY install_date;
```

</Accordion>

<div id="calculating-conversions-installs-redownloads-to-compare-to-the-installs-in-the-dashboard-per-unique-campaign" />

<Accordion title="ダッシュボードのインストール数と比較するためのコンバージョン（インストールと再ダウンロード）の計算">

このクエリでは、以下を行います。

* キャンペーンとインストール日ごとに、新規インストールと再ダウンロードを区別してコンバージョン数を集計します。
* コンバージョンの種類が「install」と「re-download」の両方を含む、ダッシュボードのインストール指標と比較します。

```sql
SELECT install_date, conversion_type, SUM(unique_users) AS total_conversions
FROM ssot_unified
WHERE event_name = 'af_conversion'
    AND af_c_id = '4475903638579'  -- Change to your specific campaign
    AND conversion_type IN ('install', 're-download')  
-- The dashboard sums both under the install field
    AND app_id = 'YOUR_APP'
GROUP BY install_date, conversion_type;
```

注意：Data Lockerのデータとダッシュボードのインストール数を比較する際は、installとre-downloadの両方のコンバージョンを含めてください。ダッシュボードのインストール指標には、新規インストールとSKANの再ダウンロードの両方が含まれます。 SSOTのData Lockerの個別レポートでは、conversion\_type=installはユーザー獲得レポートに、SKANの再ダウンロードはリターゲティングレポートに含まれます。個別のレポートをダッシュボードのインストール数と比較するには、ユーザー獲得とリターゲティングの両方のレポートを取得してください。

</Accordion>

<div id="calculating-retargeting-conversions-per-geo" />

<Accordion title="地域別のリターゲティングコンバージョンの計算">

このクエリでは、以下を行います。

* リターゲティングキャンペーンのコンバージョンを、地域別に集計します。
* 対象となるコンバージョンの種類は、「re-attribution」と「re-engagement」です。

```sql
SELECT install_date, conversion_type, geo, SUM(unique_users) AS total_conversions
FROM ssot_unified
WHERE event_name = 'af_conversion'
    AND conversion_type IN ('re-attribution', 're-engagement')  
-- Both types are relevant for re-targeting
    AND app_id = 'YOUR_APP'
GROUP BY install_date, conversion_type, geo;
```

</Accordion>

<div id="calculating-installs-by-attribution-method-per-media-source" />

<Accordion title="メディアソースごとのアトリビューション方法別インストール数の計算">

このクエリでは、以下を行います。

* アトリビューション方法（SKAN、AppsFlyerのアトリビューション方法、オーガニック）別に、メディアソースごとのインストール数を集計します。
* イベント名が「af\_conversion」、コンバージョンの種類が「install」のイベントに絞り込みます。

```sql
SELECT install_date, attribution_method, media_source, SUM(unique_users) 
AS total_installs
FROM ssot_unified
WHERE event_name = 'af_conversion'
    AND conversion_type = 'install'
    AND app_id = 'YOUR_APP'
GROUP BY install_date, attribution_method, media_source;
```

</Accordion>

<div id="calculating-cumulative-revenue-of-7-days-postinstall-for-facebook-per-adset" />

<Accordion title="Facebookの広告セット別のインストール後30日間の累積収益の計算">

このクエリでは、Facebookで配信された広告について、インストール後30日間の累積収益を計測します。

```sql
SELECT install_date,
       af_adset,
       SUM(revenue_usd) AS total_revenue_day_30
FROM ssot_unified
WHERE media_source = 'facebook'
    AND days_post_attribution = 30  -- Choose a specific post-install period (cohort)
    AND app_id = 'YOUR_APP'
GROUP BY install_date, af_adset;
```

</Accordion>

<div id="calculating-cumulative-revenue-for-selected-postinstall-periods" />

<Accordion title="選択したインストール後の期間ごとの累積収益の計算">

このクエリでは、以下を行います。

* インストール後の複数の対象期間について累積収益を計算し、2日間と7日間の合計をそれぞれ算出します。
* 過去7日以内のインストールを分析する場合、インストール後7日間のデータは不完全な可能性があります。[詳細](/docs/single-source-of-truth-ssot-data-locker-report-for-marketers#partial-data)

```sql
SELECT install_date,
       SUM(IF(days_post_attribution = 2, revenue_usd, 0)) AS total_revenue_day2,
       SUM(IF(days_post_attribution = 7, revenue_usd, 0)) AS total_revenue_day7
FROM ssot_unified
WHERE app_id = 'YOUR_APP'
GROUP BY install_date;
```

</Accordion>

<div id="calculating-revenue-from-a-specific-inapp-event-purchase-per-media-source" />

<Accordion title="メディアソース別の特定のアプリ内イベント（購入）の収益計算">

このクエリでは、以下を行います。

* 特定のアプリ内イベント（「af\_purchase」など）の収益を計測し、メディアソースごとに合計します。
* 二重計上を避けるため、対象となるインストール後の経過日数で絞り込みます。

```sql
SELECT install_date, media_source, SUM(revenue_usd) AS total_purchase_revenue
FROM ssot_unified
WHERE event_name = 'af_purchase'  -- Change to your specific event
    AND days_post_attribution = 7  -- Choose a specific post-install period (cohort)
    AND app_id = 'YOUR_APP'
GROUP BY install_date, media_source;
```

</Accordion>

<div id="calculating-inapp-event-conversion-rate-for-2-days-postinstalls" />

<Accordion title="インストール後2日間のアプリ内イベントのコンバージョン率の計算">

このクエリでは、全インストール数に対する特定のアプリ内イベント（「af\_complete\_tutorial」など）のコンバージョン率を計算します。

```sql
SELECT install_date,
  SUM(IF(days_post_attribution = 2 AND 
event_name = 'af_complete_tutorial', unique_users, 0)) 
  / SUM(IF(event_name = 'af_conversion', unique_users, 0)) 
AS conversion_rate_day2_af_tutorial_conversion
FROM ssot_unified
WHERE conversion_type = 'install'  
-- Choose the conversion types for the sample group you want to measure
    AND app_id = 'YOUR_APP'
GROUP BY install_date;
```

</Accordion>

<div id="calculating-arpu-for-7-days-and-2-days-postinstall-per-campaign-id" />

<Accordion title="キャンペーンID別のインストール後7日間・2日間のARPUの計算">

このクエリでは、以下を行います。

* キャンペーンごとに、インストール後2日間と7日間のユーザーあたり平均収益（ARPU）を計算します。
* 過去7日以内のインストールを分析する場合、インストール後7日間のデータは不完全な可能性があります。[詳細](/docs/single-source-of-truth-ssot-data-locker-report-for-marketers#partial-data)

```sql
SELECT install_date,
       af_c_id,
       SUM(IF(days_post_attribution = 2, revenue_usd, 0)) 
       / SUM(IF(event_name = 'af_conversion', unique_users, 0)) AS ARPU_day2,
       SUM(IF(days_post_attribution = 7, revenue_usd, 0)) 
       / SUM(IF(event_name = 'af_conversion', unique_users, 0)) AS ARPU_day7
FROM ssot_unified
WHERE conversion_type = 'install'  
       -- Choose the conversion types for the sample group you want to measure
    AND app_id = 'YOUR_APP'
GROUP BY install_date, af_c_id;
```

</Accordion>

<div id="calculating-amount-of-duplicates-per-media-source-in-this-query" />

<Accordion title="メディアソース別の重複数の計算（クエリ）">

このクエリでは、アトリビューションの重複が多い可能性のあるメディアチャネルを把握するため、メディアソースとインストール日ごとにユーザーのアトリビューションの重複数を合計します。

```sql
SELECT install_date, media_source, SUM(skan_duplicates)
FROM ssot_unified
WHERE app_id = 'YOUR_APP'
    AND event_name = 'af_conversion'
GROUP BY install_date, media_source;
```

```sql
SELECT install_date, media_source, SUM(skan_duplicates)
FROM ssot_unified
WHERE app_id = 'YOUR_APP'
GROUP BY install_date, media_source;
```

<div id="nonorganic-d7-revenue" />

<Accordion title="非オーガニックのD7収益">

非オーガニックインストール（`AF Model` + `SKAN`）の7日間の収益合計を、インストール日別に返します。

```sql
SELECT install_date,
       SUM(revenue_usd) AS total_revenue_day_7
FROM ssot_unified
WHERE attribution_method IN ('AF Model','SKAN')
  AND days_post_attribution = 7 
  AND app_id = 'YOUR_APP'
GROUP BY install_date;
```

</Accordion>

<div id="organic-d7-revenue" />

<Accordion title="オーガニックのD7収益">

オーガニックインストールの7日間の収益合計を、インストール日別に返します。  
以下の2つのクエリは、どちらを使用しても同じ結果が返されます。

**方法1：**`attribution_method`を使用

```sql
SELECT install_date,
       SUM(revenue_usd) AS total_revenue_day_7
FROM ssot_unified
WHERE attribution_method = 'Organic'
  AND days_post_attribution = 7 
  AND app_id = 'YOUR_APP'
GROUP BY install_date;
```

**方法2：**`event_name`を使用

```sql
SELECT install_date,
       SUM(revenue_usd) AS total_revenue_day_7
FROM ssot_unified
WHERE event_name = 'af_ssot_organic'
  AND days_post_attribution = 7 
  AND app_id = 'YOUR_APP'
GROUP BY install_date;
```

</Accordion>

</Accordion>

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特徴と制限事項">

| 名前 | 説明 |
| --- | --- |
| コストデータ | <ul><li>コストデータは含まれません。代わりに<Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports">コストETL</Anchor>を使用できます。</li><li>SSOTレポートにコストを追加するには、**Campaign ID**ディメンションを使用して、コストETLのデータを結合します。</li></ul> |
| 日付ごとのレポートの提供条件 | 各インストール日の終了時点でSSOTのトグルがオンになっている場合にのみ、その日付のSSOTレポートが提供されます。 |
| インストール後2日間の指標 | <ul><li>Conversion StudioでSKAN 4を使用している場合：インストール後2日間のデータ。</li><li>Conversion StudioでSKAN 3を使用している場合：設定したSKANのアクティビティ期間に基づくデータ。<br />例：アクティビティ期間が24時間の場合、その期間内に発生したイベントは、翌日（Day X+1）に発生していても計上されます。</li></ul> |
| アプリ内イベントの取得条件 | Window 1の期間内に発生したイベントのみが対象です。 |
| SKANの再ダウンロードの内訳 | 利用可能。 SSOTダッシュボードでは、この内訳は表示されず、インストールと再ダウンロードの両方がインストール指標に含まれます。 |
| SKAN Conversion Studioの設定変更 | SKAN Conversion Studioの設定を変更すると、変更前のスキーマでエンコードされたインストールのポストバックが引き続き到着するため、約96時間にわたりSSOTデータの正確性に影響する場合があります。 |
| タイムゾーン | アプリ固有のタイムゾーンは利用できません。 |
| オーガニックデータ | <ul><li>インストール後30日まで（D7～D30）の指標を取得できます。</li></ul> |
| コンバージョン（インストール、リアトリビューション、リエンゲージメント）後の経過日数別データ | 収益指標はD7、D14、D21、D30で取得できます。 D14～D30は、SSOTのData Lockerレポートでのみ提供されます。 |
| 運用媒体の開示設定 | 対応。 X AdsとMeta adsのデータは、常に開示されます。 |
| キャンペーン名の変更 | 非対応。キャンペーン名が変更された場合は、キャンペーンIDでグループ化や絞り込みを行ってください。 |
| アドネットワーク | <ul><li>以下の条件を満たす場合、自社のメディアソースにアトリビューションされたデータを、SSOTのData Lockerレポートで確認できます。<ul><li>広告主がConversion StudioでSSOTを有効にしている。</li><li>アドネットワークがSKANキャンペーンを配信している。</li><li>アドネットワークが、集計データへのアクセスに必要な<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限</Anchor>を広告主から付与されている。</li></ul></li></ul> |
| 代理店のアクセス | 利用不可。代理店ユーザーは、SSOTダッシュボードでSSOTデータを確認できます。 |
| D7指標 | <ul><li>オーガニックトラフィックのD7指標は、2025年2月16日以降のデータで利用できます。</li><li>以下の場合、D7指標が欠落したり、D2指標を下回ったりすることがあります。<ul><li>日付範囲に、まだ8日間が経過していない日付が含まれる。</li><li>モデリングされたデータが利用できない（収益データが14日分に満たない場合など）。<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#revenue-ltv">詳細</Anchor>。</li><li>過去14日以内に、SKAN Conversion Studioの設定が変更された。</li><li>特定の日付のインストール数が10件未満。</li></ul></li></ul> |
| 事前定義されたイベント名 | 「af\_conversion」は複数のコンバージョンの種類を示すイベント名として使用されるため、アプリ側に同じ名前のイベントがある場合は、その元のイベントが「af\_conversion\_event」に変更されます。 |
| 現地通貨での差異 | SSOTダッシュボードとSSOTのData Lockerレポートは同時に計算されないため、ダッシュボードの現地通貨での収益と、レポートの選択通貨での収益を比較すると、わずかな差異が生じる場合があります。データの計算時点で使用される為替レートが、わずかに異なるためです。 |
| SKANのD7の不完全なデータ | SKANのD7データはモデリングされ、初回バージョンはインストールから7日後に生成されます。そのため、過去7日以内の日付のD7指標を分析する場合、データは不完全です。アトリビューション方法がSKANのレコードでは、D7指標がD2指標より小さくなります。 |
| D7の収益・アプリ内イベント指標の粒度制限 | インストール後7日間の収益と、イベントを実行したユニークユーザーの指標は、広告セット、広告、コンバージョンの種類の粒度では取得できません。 SKANでは通常、この粒度のデータが提供されないため、モデルはこれらのディメンションを考慮しません。 |
| 広告収益データの反映時間 | 広告収益データには、1日の遅延があります。<br /><br />例えば、7月3日の朝に作成されたレポートには、7月1日分までの広告収益データが含まれます。 |
| イベント指標 | D7を超える期間では、収益指標のみに対応しています。 |
| SSOTダッシュボード | ダッシュボードに表示されるのは、D2とD7の収益のみです。長期の収益コホート（14日 / 21日 / 30日）は、現在、SSOTのData Locker出力でのみ取得できます。 |

</Accordion>

<div data-zendesk-anchors="h_01J454K90GWKME8F4JCDQKM3CK=data-locker%E3%81%A8%E3%81%AF what-is-single-source-of-truth-ssot=ssotsingle-source-of-truth%E3%81%A8%E3%81%AF h_01J454K90GRCFR3PSAQRTX98B4=ssotsingle-source-of-truth%E3%81%A8%E3%81%AF benefits-of-ssot-reports-in-data-locker=data-locker%E3%81%A7ssot%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88 h_01J454PANH9J6ZZ069RS6FVWZM=data-locker%E3%81%A7ssot%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88 h_01J46BV63AM52S5NFRJQ0CTG4M=setting-up-data-locker h_01J29BTC9CESJF592P616WMK46=ssot-report-facts directory-structure=%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E6%A7%8B%E9%80%A0 h_01J29MB7B7Q3PJ9YWFQESWN0KD=%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E6%A7%8B%E9%80%A0 h_01J29MCSH4V41CPB7ZG41751QW=report-folder-hierarchy h_01J29MCSH40ATHNAJMY8KR7ANZ=directory-and-filename-structure report-structure::673746b9=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A7%8B%E9%80%A0 h_01J29CQ5K4JBEP4X8YQ0V32WYR=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%A7%8B%E9%80%A0 h_01J29CHBX2QNFTAQSA1W01PFH0=field-formats h_01J29BTC9CJ8GZDDCHK9NBZ4YX=dimensions h_01J29BTC9C86YMVEY17QQZNZCV=metrics h_01J29BTC9CH3DAA7ZRHG8C04MF=modeled-data h_01J29M72WAPH3KEW9N60JHTT3W=partial-data bi-developer-considerations=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E7%95%99%E6%84%8F%E7%82%B9 h_01J29MS6XV7XYTA9Q81454WEQN=bi%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E7%95%99%E6%84%8F%E7%82%B9 h_01J2F4HG8YHDGYFKHBBC5KSN2G=loading-reports h_01J2F4HG8YKNEVGEWTR91ADSDS=days-postattribution h_01J3YT1X908JVMDXKRQBCRD1JR=%E9%87%8D%E8%A6%81 h_01J2F4HG8YAAE0E04Y6Q9Z62NZ=considerations h_01J3A82HZF14CCS027FE991M0T=example-use-cases h_01J3A883DQFQE0WTTY4FMX3AQ4=calculating-total-attributions-per-campaign h_01J3A883DQ82K71XY408M2BW0B=calculating-conversions-installs-redownloads-to-compare-to-the-installs-in-the-dashboard-per-unique-campaign h_01J3A883DQ5QAVH6AX7CGCBSWG=calculating-retargeting-conversions-per-geo h_01J3A883DQE25X31SPPF166BRH=calculating-installs-by-attribution-method-per-media-source h_01J3A883DQ8QVR8WKPPX1QF414=calculating-cumulative-revenue-of-7-days-postinstall-for-facebook-per-adset h_01J3A883DQ51T3Z6H239P5JDJ1=calculating-cumulative-revenue-for-selected-postinstall-periods h_01J3A883DQXRCQ4NWY0BCX886E=calculating-revenue-from-a-specific-inapp-event-purchase-per-media-source h_01J3A883DQRR62BWQ6JBTZ7238=calculating-inapp-event-conversion-rate-for-2-days-postinstalls h_01J3A883DRPEVDQCWKCT9M3EC1=calculating-arpu-for-7-days-and-2-days-postinstall-per-campaign-id h_01J3A883DRRZ9Y8F3KNAAPZT2S=calculating-amount-of-duplicates-per-media-source-in-this-query h_01JR7TG1QB16TAKGE22HB4XAF8=nonorganic-d7-revenue h_01JR7TG1QCEDHS9NCRJCSJWSB2=organic-d7-revenue h_01J29MV69M667QDHMS5WGYKPCZ=traits-and-limitations" />
