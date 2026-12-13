---
title: Data Lockerでのコホート分析
metadata:
  keywords:
    - Advertisers
    - Premium Feature
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2021-10-14T08:46:00Z'
  edited_at: '2026-11-26T18:53:12Z'
  id: 4408945472529
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/4408945472529
---
> **概要**：Data Lockerのコホート分析では、広告階層のすべての要素を含む集計データを取得できます。レポートには、過去365日間にアトリビューションされたユーザーのデータが含まれます。このレポートは、ローデータ、Cohort API、またはその両方が契約に含まれている広告主が利用できます。このレポートを利用するために、Data Lockerの契約は必要ありません。

<div id="cohort-analytics-in-data-locker" />

## Data Lockerでのコホート分析

AppsFlyerでは、メディアソースのデータ共有ポリシーや、お客様の<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">プライバシー保護ポリシーにより、アトリビューションのローデータが</Anchor><Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">制限</Anchor>される場合があります。制限の対象には、キャンペーンや広告セットなど、アトリビューションに関連するすべてのフィールドが含まれます。コホートレポートでは、ローデータの代わりに利用できる集計データを取得できます。

<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQ8q_4xv83wHkl4fs6jndEffRu-RHsPobBRfxDG-bUNXb0pOnvJH4QT0nXKdWvi3JPtVUBegTFbxIEe/pub?output=xlsx">サンプルレポートのダウンロード</Anchor>

<div id="enable-data-locker" />

<Accordion title="Data Lockerの有効化">

このレポートは、Data Locker、Cohort API、ローデータのいずれかを契約している場合に利用できます。 <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">Data Locker</Anchor>でレポートを有効にするには、以下のいずれかの手順を実施してください。

| 現在、Data Lockerでデータを取得していますか？ | 手順 |
| --- | --- |
| はい | ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)Data Lockerにコホートレポートを追加するには、次の手順に従ってください。<ol><li>AppsFlyerのサイドメニューで、**レポート > Data Locker**を選択します。</li><li>**コホート分析**セクションのすべてのレポートを選択します。</li><li><strong>「設定を保存」</strong>をクリックします。<br />レポートは翌日の10:00 UTCまでに利用可能になります。</li></ol> |
| いいえ | ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)**Data Lockerを設定するには、次の手順に従ってください**。<ol><li>Data Lockerの初期設定（<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#set-up-data-locker">広告主向け</Anchor> \| <Anchor target="_blank" href="/partners/ja/docs/data-locker-for-partners">パートナー向け</Anchor>）を完了します。</li><li>Data Lockerにコホートレポートを追加します。<ol><li>AppsFlyerのサイドメニューで、**レポート > Data Locker**を選択します。</li><li>**コホート分析**セクションのすべてのレポートを選択します。</li><li><strong>「設定を保存」</strong>をクリックします。<br />レポートは翌日の10:00 UTCまでに利用可能になります。</li></ol></li></ol> |

</Accordion>

データをBIシステムに読み込み、キャンペーンのパフォーマンス分析や最適化に活用できます。

**利用可能な指標**

収益、イベントを実行したユニークユーザー数、イベント発生回数を取得できます。 ROIやROASなど、コストに関連する指標を算出するには、収益とコストの両方の指標が必要です。収益指標はコホートレポートで、コスト指標は<Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports">ROI360のコストETL</Anchor>で取得できます。

<div id="facts" />

<Accordion title="コホート分析の仕様">

| 利用可能なレポート | 以下のレポートをダウンロードできます。レポートの種類については、<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard#cohort-principles">コホートダッシュボード</Anchor>で詳しく説明しています。<ul><li>**ユーザー獲得：** ユーザー獲得メディアソースにアトリビューションされたデータです。リエンゲージメント期間中に発生したLTVも含まれます。</li><li>**リターゲティング：** 以下のイベントについて、リターゲティングメディアソースにアトリビューションされたデータです。<ul><li>リエンゲージメント期間中に発生したイベント</li><li>リアトリビューションに伴って発生したイベント</li></ul></li><li>**統合：** AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">二重アトリビューション</Anchor>ルールに従い、ユーザーを最後に誘導したメディアソースにデータを表示します。つまり、リエンゲージメント中に発生したLTVは、ユーザー獲得メディアソースではなく、リターゲティングメディアソースに表示されます。</li></ul> |
| --- | --- |
| レポートの対象期間 | 過去365日間にコンバージョンしたユーザーが対象です。各日のレポートには、その日から過去365日間にコンバージョンしたユーザーが含まれます。 |
| レポートの構造 | 各レポートのスキーマ（含まれるディメンションと指標）は固定されており、編集できません。[レポートの構造](/docs/cohort-analytics-via-data-locker#report-structure)を参照してください。 |
| レポートの配信 | [Data Lockerでのコホートレポートの有効化](/docs/cohort-analytics-via-data-locker#enable-data-locker)を参照してください。 |
| データの更新頻度 | <ul><li>日次です。</li><li>指標は、UTCの午前0時の時点で利用可能なデータを使用して算出します。つまり、1日の終了時点のデータに基づきます。</li><li>レポートは10:00 UTCまでに、Data Lockerの日付・時刻（dt）フォルダで利用可能になります。たとえば、月曜日のデータは、火曜日の10:00 UTCに月曜日のフォルダで利用可能になります。</li></ul> |
| パートナーのデータ保持ポリシーの影響 | パートナーによっては、データ保持ポリシーが適用されます。この場合、保持期間の終了後に発生したイベントは、コホートレポートではオーガニックとして扱われます。<br /><br />例：SRN Aのデータ保持期間が180日の場合 180日目までのユーザーイベントはSRN Aにアトリビューションされ、180日を過ぎて発生したイベントはオーガニックとして扱われます。 |

</Accordion>

<div id="report-structure" />

<Accordion title="レポートの構造">

レポートはディメンションと指標で構成されます。

フィールドの形式は以下のとおりです。

* **ディメンション**：文字列。文字列の最大長は可変で、ほとんどの場合、広告階層の各要素に設定する値によって決まります。
* **指標**：数値。**注意：** selected\_currencyフィールドの形式は文字列です。

<div id="dimensions" />

#### ディメンション

<Table>
  <thead>
    <tr>
      <th>
        フィールド名
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        app\_id
      </td>
      <td>
        --
      </td>
    </tr>
    <tr>
      <td>
        media\_source
      </td>
      <td>
        --
      </td>
    </tr>
    <tr>
      <td>
        conversion\_type
      </td>
      <td>
        指定可能な値：install、install\_unified（統合レポート内のインストールを表す）、re-engagement、re-attribution
      </td>
    </tr>
    <tr>
      <td>
        attributed\_touch\_type
      </td>
      <td>
        指定可能な値：click、impressions、pre-install、unknown、tv、null
      </td>
    </tr>
    <tr>
      <td>
        days\_post\_attribution
      </td>
      <td>
        * コンバージョン日からの経過日数です。個々のコンバージョンのタイムスタンプを基準とした日数ではありません。
        * ヒントリテンションや経過日数別のKPIの算出に利用できます。
      </td>
    </tr>
    <tr>
      <td>
        event\_date
      </td>
      <td>
        * ユーザーがイベントを実行した日付です。
        * 形式：yyyy-mm-dd
        * 例：ユーザーがアプリ内イベントを実行した日付。コンバージョンの場合も同様です。
        * 注意 event\_nameがaf\_conversionの場合、イベント日とコンバージョン日は同じになります。
      </td>
    </tr>
    <tr>
      <td>
        conversion\_date
      </td>
      <td>
        * コンバージョンが発生した日付です。
        * 形式：yyyy-mm-dd
        * 例：インストール日。
      </td>
    </tr>
    <tr>
      <td>
        event\_name
      </td>
      <td>
        イベントを識別します。固有の意味を持つイベント名と、広告主がアプリに設定したアプリ内イベントの名前があります。 

        | event\_name | ユーザーのアクション |
        | --- | --- |
        | af\_conversion | コンバージョン。インストール、リエンゲージメント、リアトリビューションのいずれに該当するかは、conversion\_typeで判別します。 |
        | af\_session | アプリの起動 |
        | cohort\_uninstalls | アプリのアンインストール |
        | 広告主が定義したアプリ内イベント | アプリ内イベントの実行 |
      </td>
    </tr>
    <tr>
      <td>
        campaign
      </td>
      <td>
        キャンペーン階層。

        注意：キャンペーン名の変更には対応していません。そのため、1つのキャンペーンIDに複数の名前が紐づく場合があります。
      </td>
    </tr>
    <tr>
      <td>
        campaign\_id
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        adset
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        adset\_id
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        ad
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        ad\_id
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        channel
      </td>
      <td>
        キャンペーン階層。

        ［2021年10月27日更新］現在、Meta AdsはGoogle Install Referrer経由で提供するデータにchannelを設定しません。
      </td>
    </tr>
    <tr>
      <td>
        site\_id
      </td>
      <td>
        キャンペーン階層。
      </td>
    </tr>
    <tr>
      <td>
        is\_primary\_attribution
      </td>
      <td>
        リターゲティングデータの識別と重複排除に使用します。
      </td>
    </tr>
    <tr>
      <td>
        geo
      </td>
      <td>
        ユーザーのIPアドレスから判定したISO国コードです。
      </td>
    </tr>
    <tr>
      <td>
        agency
      </td>
      <td>
        * 運用媒体の開示設定に対応しています。
        * 運用媒体を開示していない代理店の場合、広告主と代理店が同じ名前のキャンペーンをそれぞれ運用していると、同じキャンペーン名を含む行が複数表示される場合があります。これは問題ありません。行の重複ではありません。
      </td>
    </tr>
    <tr>
      <td>
        install\_app\_store
      </td>
      <td>
        Androidアプリのみ：アプリをダウンロードしたAndroidストアです。<Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution">複数のAndroidストアに対応したアトリビューション</Anchor>を実装している広告主の場合に値が設定されます。空欄の場合は、Google Playストアを意味します。
      </td>
    </tr>
    <tr>
      <td>
        keywords
      </td>
      <td>
        ユーザーのオンライン検索で使用された語句です。アドネットワークから報告された値が設定されます。
      </td>
    </tr>
    <tr>
      <td>
        keyword\_id
      </td>
      <td>
        ［2022年4月27日以降に利用可能］アドネットワークから返されたキーワードIDです。
      </td>
    </tr>
  </tbody>
</Table>

<div id="metrics" />

#### 指標

| フィールド名 | 説明 | 形式 |
| --- | --- | --- |
| unique\_users | その日にイベントを実行したユニークユーザーの数です。 | 数値 |
| revenue\_usd | <ul><li>米ドル単位の収益額です。たとえば、100.56米ドルは100.56と表示されます。</li><li>小数点以下は最大2桁です。</li></ul> | 数値 |
| event\_count | イベントの発生回数です。 | 数値 |
| selected\_currency | アプリ設定で指定した3文字の通貨コード（USD、EURなど）です。 <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">ISO-4217</Anchor>形式です。管理画面のコホート分析で収益の表示に使用される通貨と同じです。 | 文字列 |
| revenue\_selected\_currency | <ul><li>選択した通貨での収益額です。たとえば、選択した通貨がEURの場合、€1234.56は1234.56と表示されます。</li><li>小数点以下は最大2桁です。</li></ul> | 数値 |

</Accordion>

<div id="bi-developer-considerations" />

<Accordion title="BI開発者向けの留意事項">

**レポートに含まれるデータの範囲**

レポートには、ユーザー獲得のインストール、リターゲティングのリアトリビューションとリエンゲージメント、およびそれらに関連するアプリ内イベントが含まれます。

統合、ユーザー獲得、リターゲティングの各レポートは、個別にBIに読み込むことも、まとめて読み込むこともできます。まとめて読み込み、表示内容を独自にフィルタリングする場合は、以下の条件を使用してください。

* 統合データには、is\_primary\_attribution=trueまたはnullを使用します。
* ユーザー獲得データには、conversion\_type=Installを使用します。
* リターゲティングデータには、conversion\_type=re-engagementまたはre-attributionを使用します。

データの読み込み時に統合ビューのみを使用する場合は、条件を設定して、ユーザー獲得（インストール）とリターゲティング（リエンゲージメント）にデータを分けることができます。 conversion\_typeの値であるinstall、install\_unified、re-engagement、re-attributionを使用してください。<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">リターゲティングイベントの二重アトリビューション</Anchor>を参照してください。

**フィールド単位の留意事項**

* アトリビューション後の経過日数を使用すると、リテンション指標を簡単に算出できます。
* キャンペーン名とキャンペーンIDのディメンションを使用したユニークユーザー数の算出：キャンペーン名ごとの内訳が不要な場合は、キャンペーンIDごとのユニークユーザー数を合算しても、正しい指標値を得られます。
* キャンペーン階層のフィールドを使用してデータを集計できます。
* 米ドル単位の収益は、イベント発生日の為替レートで換算されます。
* 広告収益イベントも、データが利用可能な場合は含まれます。ただし、反映までに最大3日の遅延が生じる場合があります。

**全般的な留意事項**

すべてのアプリのデータが1つのファイルで提供されます。 App IDフィールドを使用してアプリごとにデータを分けるか、Data Lockerでアプリごとに分割するよう設定してください。

</Accordion>

<div id="use-cases" />

<Accordion title="活用例">

以下では、BI開発者がData Lockerから取得できるコホートデータの、代表的な活用例を紹介します。各例にはSQL文とExcelでの表示例を掲載しています。

<div id="1-calculating-retention" />

#### **1. リテンションの算出**

以下の例では、次の処理を行います。

* キャンペーンと広告ごとに、1日目と7日目のリテンション、および総インストール数を算出します。
* `event_name`を`af_conversion`に絞り込み、コンバージョンイベントの発生回数を合算します。
* 統合レポートのユーザー獲得キャンペーンを分析するため、`conversion_type IN (install, install_unified)`を満たすデータに絞り込みます。

**SQL文**

```sql
select
    campaign_id, ad_id,
    sum(if(event_name = 'af_conversion', event_count,0)) as installs,
    sum(if(event_name = 'af_session' and days_post_attribution = 1, unique_users,0)) / sum(if(event_name = 'af_conversion', event_count,0)) as retention_day1,
    sum(if(event_name = 'af_session' and days_post_attribution = 7, unique_users,0)) / sum(if(event_name = 'af_conversion', event_count,0)) as retention_day7
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2023-06-01' and '2023-06-08'
    and app_id = YOUR_APP
group by 1,2
```

**Excelでの表示例**

| キャンペーンID | 広告ID | インストール数 | 1日目のリテンション | 7日目のリテンション |
| --- | --- | --- | --- | --- |
| 12345678 | 987654 | 100 | 30% | 10% |
| 98765432 | 123456 | 200 | 25% | 15% |
| 07315466 | 613770 | 300 | 20% | 12% |

<div id="2-calculating-arpu-of-multiple-in-app-events" />

#### **2. 複数のアプリ内イベントのARPUの算出**

以下の例では、次の処理を行います。

* キャンペーンごとに、複数のアプリ内イベントのARPUを算出します。
* リターゲティングキャンペーンを分析するため、`conversion_type=re-engagement`または`conversion_type=re-attribution`に該当するデータに絞り込みます。
* `event_name`を`af_conversion`に絞り込み、コンバージョンイベントの発生回数を合算します。
* 複数のイベント（この例では`af_purchase`と`af_coins`）の収益を合算します。
* データ処理の負荷を抑えるため、`days_post_attribution`を必要最小限の値（この例では7）に設定します。

**SQL文**

```sql
select
    campaign_id,
    sum(if(days_post_attribution <= 1 and event_name in ('af_purchase', 'af_coins') , revenue_usd, 0)) / sum(if(event_name = 'af_conversion', event_count, 0)) as ARPU_day1,
    sum(if(days_post_attribution <= 3 and event_name in ('af_purchase', 'af_coins') , revenue_usd, 0)) / sum(if(event_name = 'af_conversion', event_count, 0)) as ARPU_day3,
    sum(if(days_post_attribution <= 7 and event_name in ('af_purchase', 'af_coins') , revenue_usd, 0)) / sum(if(event_name = 'af_conversion', event_count, 0)) as ARPU_day7
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2023-06-01' and '2023-06-08'
    and days_post_attribution <= 7
    and conversion_type in ('re-engagement', 're-attribution')
    and app_id = YOUR_APP
group by 1
```

**Excelでの表示例**

| キャンペーンID | コンバージョンタイプ | ARPU<br /><br />1日目 | ARPU<br /><br />3日目 | ARPU<br /><br />7日目 |
| --- | --- | --- | --- | --- |
| 12345678 | re-engagement | 6.23 | 5.11 | 2.34 |
| 98765432 | re-engagement | 3.57 | 1.34 | 4.86 |
| 07315466 | re-attribution | 7.41 | 6.79 | 5.29 |

<div id="3-calculating-in-app-event-conversion-rate-for-a-specific-cohort-day" />

#### **3. 特定のコホート経過日におけるアプリ内イベントのコンバージョン率の算出**

以下の例では、次の処理を行います。

* 複数のディメンション（この例ではコンバージョン日、地域、キャンペーン、広告、サイトID）別に、0日目のアプリ内イベントのコンバージョン率を算出します。
* 統合データ（ユーザー獲得とリターゲティングの両キャンペーン）を分析するため、`is_primary_attribution=true`を満たすデータに絞り込みます。
* `event_name`を`af_conversion`に絞り込み、コンバージョンイベントの発生回数を合算します。
* データ処理の負荷を抑えるため、`days_post_attribution`を必要最小限の値（この例では7）に設定します。

**SQL文**

```sql
select
    conversion_date, geo, campaign_id, ad_id, site_id,
    sum(if(days_post_attribution = 0 and event_name = 'af_complete_tutorial', unique_users, 0)) / sum(if(event_name = 'af_conversion', event_count, 0)) as day0_af_tutorial_conversion
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2023-06-01' and '2023-06-08'
    and is_primary_attribution = true
    and app_id = YOUR_APP
group by 1,2,3,4,5
```

**Excelでの表示例**

| コンバージョン日 | 地域 | キャンペーンID | 広告ID | サイトID | 0日目のaf\_complete\_tutorial |
| --- | --- | --- | --- | --- | --- |
| 2022-11-07 | US | 12345678 | 123456 | site\_123 | 45% |
| 2022-11-05 | UK | 98765432 | null | site\_654 | 70% |
| 2022-10-31 | KR | 07315466 | null | null | 63% |

<div id="4-calculating-daily-installs" />

#### **4. 日次インストール数の算出**

以下の例では、次の処理を行います。

* アプリID、コンバージョン日、メディアソース、イベント名、コンバージョンタイプごとにインストール数を算出します。
* 統合レポートでユーザー獲得のインストール（リターゲティングを除く）を表示するには、`conversion_type`を`install`または`install_unified`に設定してデータを絞り込みます。
* `event_name`を`af_conversion`に設定して、インストール数を合算します。

**SQL文**

```sql
select
    app_id,
    conversion_date,
    media_source,
    event_name,
    conversion_type,
    sum(events_count) as total
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2023-06-01' and '2023-06-08'
    // If you're querying data from unified reports, edit the line below to: and conversion_type IN ('install', 'install_unified')
    and conversion_type = 'install'
    and event_name = 'af_conversion'
    and app_id = YOUR_APP
group by 1,2,3,4,5
```

**Excelでの表示例**

| アプリID | コンバージョン日 | メディアソース | イベント名 | 合計 |
| --- | --- | --- | --- | --- |
| id123456789 | 2022-11-07 | adnet1\_int | af\_conversion | 105 |
| id123456789 | 2022-11-05 | adnet2\_int | af\_conversion | 216 |
| id123456789 | 2022-10-31 | adnet3\_int | af\_conversion | 327 |

<div id="5-calculating-revenue-from-facebook-ads" />

#### **5. Facebook Adsからの収益の算出**

以下の例では、次の処理を行います。

* コンバージョン日とアプリIDごとに、Facebookからの3日目までの収益を算出します。
* Facebookのデータを分析するため、`media_source='Facebook Ads'`を満たすデータに絞り込みます。
* データ処理の負荷を抑えるため、`days_post_attribution`を必要最小限の値（この例では3）に設定します。

**SQL文**

```sql
select
    conversion_date,
    app_id,
    media_source,
    sum(if(days_post_attribution <= 3, revenue_usd, 0)) as revenue_day3
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2022-06-01' and '2023-05-31'
    and days_post_attribution <= 3
    and media_source = 'Facebook Ads'
    and app_id in (APP_ID1, APP_ID2, ...)
group by 1,2,3
```

**Excelでの表示例**

| コンバージョン日 | アプリID | メディアソース | 収益<br /><br />3日目 |
| --- | --- | --- | --- |
| 2022-11-07 | id123456789 | adnet1\_int | 400.45 |
| 2022-11-05 | id123456789 | adnet2\_int | 99.23 |
| 2022-10-31 | id123456789 | adnet3\_int | 13.34 |

<div id="6-calculating-arpu-per-asa-keyword-id-for-up-to-365-cohort-days" />

#### **6. コホート365日目までのASAキーワードID別ARPUの算出**

以下の例では、次の処理を行います。

* Apple Search Adsについて、キーワードIDごとにコホート365日目までのARPUを算出します。
* Apple Search Adsのデータを分析するため、`media_source='Apple Search Ads'`を満たすデータに絞り込みます。
* `event_name`を`af_conversion`に絞り込み、コンバージョンイベントの発生回数を合算します。

**SQL文**

```sql
select
    media_source,
    keyword_id,
    sum(if(days_post_attribution <= 365, revenue_usd,0)) / sum(if(event_name = 'af_conversion', event_count, 0)) as ARPU_day365
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2022-06-01' and '2023-05-31'
    and media_source = 'Apple Search Ads'
    and app_id = YOUR_APP
group by 1
```

**Excelでの表示例**

| メディアソース | キーワードID | ARPU<br /><br />365日目 |
| --- | --- | --- |
| adnet1\_int | 123456 | 57,019.93 |
| adnet2\_int | 987654 | 64,867.84 |
| adnet3\_int | 666854 | 48,160.02 |

<div id="7-calculating-arpu-days-7-by-attribution-time-per-geo" />

#### **7. 地域別・アトリビューション日時別の7日目ARPUの算出**

以下の例では、<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard#trend-type%E2%80%94kpi-by-attribution-time">アトリビューション日時別のKPI</Anchor>の使い方を示します。この例では、次の処理を行います。

* 地域ごとに、アトリビューション日別の7日目ARPUを算出します。
* コンバージョン数の多い順に並べ、上位20地域を表示します。
* `conversion_type='install'`を満たすデータに絞り込みます。
* 1列目には地域を表示します。 2列目には合計コンバージョン数を表示します。それ以降の列には、クエリで行として指定した各日付の7日目までの収益を表示します。

**SQL文**

```sql
select
    geo,
    sum(if(event_name = 'af_conversion', event_count, 0)) total_conversions,
    sum(if(cohort_day = '2023-07-11' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-11' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_11,
    sum(if(cohort_day = '2023-07-12' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-12' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_12,
    sum(if(cohort_day = '2023-07-13' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-13' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_13,
    sum(if(cohort_day = '2023-07-14' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-14' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_14,
    sum(if(cohort_day = '2023-07-15' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-15' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_15,
    sum(if(cohort_day = '2023-07-16' and days_post_attribution <= 7, revenue_usd, 0)) / sum(if(cohort_day = '2023-07-16' and event_name = 'af_conversion', event_count, 0)) as ARPU_day7_2023_07_16
from YOUR_DATA_LOCKER_REPORT
where
    conversion_date between '2023-07-11' and '2023-07-16'
    and days_post_attribution <= 7
    // If you're querying data from unified reports, edit the line below to: and conversion_type IN ('install', 'install_unified')
    and conversion_type = 'install'
    and app_id = 'YOUR_APP'
group by 1
order by 2 desc
limit 20
```

**Excelでの表示例**

| 地域 | 合計コンバージョン数 | 2023-07-11の7日目ARPU | 2023-07-12の7日目ARPU | 2023-07-13の7日目ARPU | 2023-07-14の7日目ARPU | 2023-07-15の7日目ARPU | 2023-07-16の7日目ARPU |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 韓国 | 120,660 | $7,798.89 | $6,997.37 | $8,258.95 | $9,050.21 | $10,018.04 | $13,765.73 |
| カナダ | 35,099 | $64,867.84 | $7,050.19 | $5,656.33 | $9,553.75 | $8,632.41 | $11,308.06 |
| チリ | 26,750 | $48,160.02 | $21,249.55 | $22,584.57 | $24,033.07 | $31,118.91 | $41,145.22 |

</Accordion>

<div id="additional-information" />

## 補足情報

<div id="traits-and-limitations" />

<Accordion title="仕様と制限">

| 項目 |  |
| --- | --- |
| コストデータ | <ul><li>利用できません。<Anchor target="_blank" href="/marketers/ja/docs/set-up-and-use-roi360-cost-etl-reports">コストETLを使用</Anchor>してください。</li><li><Anchor target="_blank" href="/marketers/ja/docs/combine-cost-etl-and-cohort-reports-via-data-locker">コストETLとコホートレポートの組み合わせ</Anchor>も参照してください。</li></ul> |
| キャンペーン名の変更 | 対応していません。 |
| データの更新頻度 | UTC基準で日次更新されます。レポートは、対象日の翌日10:00 UTCまでに、Data Locker内の対象日の日付・時刻（dt）フォルダで利用可能になります。 |
| 広告収益 | <ul><li>利用できます。</li><li>af\_ad\_revenueイベントについては、2022年10月5日～2023年2月16日のユニークユーザー数の指標を利用できません。</li></ul> |
| 通貨 | 各行で米ドルとアプリ固有の通貨の両方を利用できます。 |
| タイムゾーン | <ul><li>UTC</li><li>アプリ固有のタイムゾーンは、<Anchor target="_blank" href="/marketers/ja/docs/advanced-aggregated-reports-in-data-locker">アドバンス集計レポートのコホートレポート（タイムゾーン対応・バージョン管理）</Anchor>で利用できます。</li></ul> |
| オーガニックデータ | 利用できます。 |
| コンバージョン（インストール、リアトリビューション、リエンゲージメント）後の日数 | <ul><li>インストール後365日分のデータを利用できます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/advanced-aggregated-reports-in-data-locker">アドバンス集計レポート</Anchor>では1,095日分を利用できます。</li></ul> |
| 運用媒体の開示設定 | <ul><li>対応しています。</li><li>X AdsとMeta Adsのデータは、常に運用媒体が開示されます。</li></ul> |
| アプリごとの分割 | 対応しています。 |
| SKANデータ | 含まれません。ここでいうSKANデータとは、iOSのポストバックで提供されるデータです。 |
| 再インストール | <ul><li>再インストール後のイベントを、アトリビューションされていないオーガニックとして扱う場合：<ul><li>2024年5月26日以降のイベントのみ含まれます。<Anchor target="_blank" href="/marketers/ja/docs/bulletin-cohort-data-includes-unattributed-sessions-and-events">詳細はこちら</Anchor></li><li>インストール日時は<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary#device-info::dfd9504e">device\_download\_time</Anchor>フィールドに基づきます。</li><li>ユニークユーザー数とリテンションの計測には含まれません。</li></ul></li><li>再インストール後のイベントを初回インストールにアトリビューションする場合は、常に含まれます。<Anchor target="_blank" href="/marketers/ja/docs/unique-users">詳細はこちら</Anchor></li></ul> |

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/combine-cost-etl-and-cohort-reports-via-data-locker">コストETLとコホートレポートの組み合わせ</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホートダッシュボード</Anchor>

<div data-zendesk-anchors="cohort-analytics-in-data-locker=data-locker%E3%81%A7%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E5%88%86%E6%9E%90 01H7WG3CA1DDAN79D1PBPE0RJ3=data-locker%E3%81%A7%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E5%88%86%E6%9E%90 01H7WG3CA1ZMNTGZ5B8FNXNC4A=enable-data-locker 01H7WG3CA179D6VCWYPCJ1G49M=facts 01H7WG3CA1R3PZCKSGWC90E7RC=report-structure dimensions=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3 01H7WG3CA14PQ2PJ58FX8TE6ZH=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3 metrics=%E6%8C%87%E6%A8%99 01H7WG3CA24VQKFVP99S82GCXZ=%E6%8C%87%E6%A8%99 01H7WG3CA2C3HV8YT5ZMP9E0QY=bi-developer-considerations 01H7WG3CA2YF03SC6RBMCJYYVX=use-cases 1-calculating-retention=1-%E3%83%AA%E3%83%86%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZWN54HBQ0ZTY0VFNFM=1-%E3%83%AA%E3%83%86%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E7%AE%97%E5%87%BA 2-calculating-arpu-of-multiple-inapp-events=2-%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AEarpu%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZWHZ77RYWYAQEJV7X5=2-%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AEarpu%E3%81%AE%E7%AE%97%E5%87%BA 3-calculating-inapp-event-conversion-rate-for-a-specific-cohort-day=3-%E7%89%B9%E5%AE%9A%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E7%B5%8C%E9%81%8E%E6%97%A5%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E7%8E%87%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZW7VA6T6MQY7BY1JZT=3-%E7%89%B9%E5%AE%9A%E3%81%AE%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88%E7%B5%8C%E9%81%8E%E6%97%A5%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E7%8E%87%E3%81%AE%E7%AE%97%E5%87%BA 4-calculating-daily-installs=4-%E6%97%A5%E6%AC%A1%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%95%B0%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZWARZFAQ9R4VF56YN3=4-%E6%97%A5%E6%AC%A1%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%95%B0%E3%81%AE%E7%AE%97%E5%87%BA 5-calculating-revenue-from-facebook-ads=5-facebook-ads%E3%81%8B%E3%82%89%E3%81%AE%E5%8F%8E%E7%9B%8A%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZW74HWW6Z3VDWDMGRF=5-facebook-ads%E3%81%8B%E3%82%89%E3%81%AE%E5%8F%8E%E7%9B%8A%E3%81%AE%E7%AE%97%E5%87%BA 6-calculating-arpu-per-asa-keyword-id-for-up-to-365-cohort-days=6-%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88365%E6%97%A5%E7%9B%AE%E3%81%BE%E3%81%A7%E3%81%AEasa%E3%82%AD%E3%83%BC%E3%83%AF%E3%83%BC%E3%83%89id%E5%88%A5arpu%E3%81%AE%E7%AE%97%E5%87%BA h_01HMTZ0DZWSN83V0TEHVM2H5XS=6-%E3%82%B3%E3%83%9B%E3%83%BC%E3%83%88365%E6%97%A5%E7%9B%AE%E3%81%BE%E3%81%A7%E3%81%AEasa%E3%82%AD%E3%83%BC%E3%83%AF%E3%83%BC%E3%83%89id%E5%88%A5arpu%E3%81%AE%E7%AE%97%E5%87%BA calculating-arpu-days-0-7-by-attribution-time-per-geo=7-%E5%9C%B0%E5%9F%9F%E5%88%A5%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%97%A5%E6%99%82%E5%88%A5%E3%81%AE7%E6%97%A5%E7%9B%AEarpu%E3%81%AE%E7%AE%97%E5%87%BA 01H8XYTJVQ1YFBHPWVPP9D7MJ8=7-%E5%9C%B0%E5%9F%9F%E5%88%A5%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%97%A5%E6%99%82%E5%88%A5%E3%81%AE7%E6%97%A5%E7%9B%AEarpu%E3%81%AE%E7%AE%97%E5%87%BA additional-information=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 01H7WG3CA255TG9HW150RW1QTX=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 01H7WG3CA2Y59D2EVMN3YFFY1W=traits-and-limitations h_01HDNZ8A0QH74CGSEG6TKKARJP=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
