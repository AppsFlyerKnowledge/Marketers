---
title: Cohort API
metadata:
  keywords:
    - API
    - Advertisers
    - Partners
    - Developer
    - Premium
    - Gray
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2020-01-14T07:04:32Z'
  edited_at: '2026-11-26T18:53:15Z'
  id: 360004799057
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/360004799057
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** Cohort APIを使用すると、広告主はプログラムからコホートデータを取得できます。 APIを使用して、コホートデータをBIシステムやマーケティングオートメーションシステムに取り込めます。

## Cohort API

Cohort APIは、AppsFlyerからコホート別のキャンペーンパフォーマンスデータを取得するためのAPIです。機能面では、<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホートダッシュボード</Anchor>と同等です。

コホートとリテンションを利用するには、確認したいデータを指定します。アプリのユーザーを選択し、コンバージョン時刻に基づいてセグメント化します。収益、ROI、イベントのコンバージョン率などのコホート指標を取得できます。キャンペーンやメディアソースなどのディメンションでコホートを分類し、比較できます。結果はCSVまたはJSONファイルで返されます。結果を使用して、ユーザーやキャンペーンのライフサイクルにおけるパフォーマンスの傾向や変化を把握できます。

<Anchor target="_blank" href="https://www.appsflyer.com/blog/cohort-report-mobile-marketing-kpis/?utm_campaign=Blog%20Subscription%2003-2019&utm_source=hs_email&utm_medium=email&utm_content=76370689&_hsenc=p2ANqtz-8SX49xuEw2WX_Vrlh11_zxlDFvlfMpBzSQm1I-nFhc0WbZDf0ACC-VEi4qmKhesHCsUNdhU50Oinl-urwnGAOZMwwHSTp6UgdChCi7ARayJFUFTus&_hsmi=76370689">コホートのユースケース</Anchor>を参照してください。

**Cohort APIを使用するには**：

1. ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">APIトークン</Anchor>を取得します。トークンは管理者が取得する必要があります。
2. 開発者にAPIトークンを渡し、認証ヘッダーで使用してもらいます。
3. 以下の各セクションに従い、API呼び出し時に指定する[パラメータ](#filtering-and-grouping-parameters)を開発者に伝えます。パラメータによって、レポートの対象、構成、対象期間が決まります。
4. 開発者には、デベロッパーハブの<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_app-id">Cohort APIの手順</Anchor>に従うよう伝えてください。

<div id="filtering-and-grouping-parameters" />

<Accordion title="Cohort APIのパラメータ">

以下のパラメータを使用して、必要なデータを取得します。

| パラメータ名 | 説明 | 必須 |
| --- | --- | --- |
| <span id="bearer"></span>bearer | APIの認証ヘッダーに使用するAPIトークン。 | はい |
| <span id="cohort-_type"></span>cohort \_type | コホートのアトリビューション（コンバージョン）の種類。`user_acquisition`、`retargeting`、`unified`のいずれかです。<ul><li>統合では、ユーザー獲得とリターゲティングのキャンペーンのパフォーマンスをまとめて集計します。</li><li>イベントがユーザー獲得とリターゲティングの両方のキャンペーンに紐付く場合、返されるKPIにはリターゲティングのイベントのみが含まれます。つまり、is\_primary=trueです。</li><li>形式：文字列</li><li>例：`"cohort_type": "user_acquisition"`</li></ul> | はい |
| <span id="min_cohort_size"></span>min\_cohort\_size | ユーザー数の少ないコホートを除外し、返されるレコード数を減らすための、コホートサイズの最小値。 「users」KPIの値が、指定した値以上のコホートが対象になります。<ul><li>形式：整数</li><li>指定できる最小値：1。 0（ゼロ）は送信しないでください。</li><li>デフォルト：1</li><li>例：`"min_cohort_size": 50`</li></ul> | いいえ |
| <span id="from"></span>from | LTVアトリビューションの日付範囲の開始日。指定できる最も古い日付は、当日の720日前です。<ul><li>形式：yyyy-mm-dd形式の文字列</li><li>例：`"from": "2020-01-02"`</li></ul> | はい |
| <span id="to"></span>to | LTVアトリビューションの日付範囲の終了日。<ul><li>指定できる期間：1〜31日間</li><li>1日分を指定する場合、`from`と`to`を同じ値にします。</li><li>形式：yyyy-mm-dd</li><li>例：`"from": "2020-01-01", "to": 2020-01-31`は31日間です。</li></ul> | はい |
| <span id="granularity"></span>granularity | `"granularity": "hour"`を設定し、`from`と`to`に時刻を含む範囲を指定すると、過去72時間のデータを時間単位の粒度で取得できます。<ul><li>形式：yyyy-mm-dd hh:mm:ss</li><li>例：</li></ul>`"granularity": "hour", "from": "2021-12-01 14:00:00", "to": "2021-12-03 11:00:00",` | いいえ |
| <span id="partial_data"></span>partial\_data | データの歪みや誤解を避けるため、コホートでは、1日分が揃ったデータを返します。ただし、1日分が揃っていない日のデータが役立つ場合もあります。<br /><br />クエリで取得できる、全ユーザーのデータが揃ったコホートの日数は、当日の日付と*to*の日付との差で計算します。<ul><li>［デフォルト］falseの場合、データが揃った日のみを返します。</li><li>trueの場合、データが揃っていない日を含め、最大180日分のコホートデータを返します。</li><li>形式：真偽値</li><li>管理画面での設定値：false</li></ul>**例**：5月10日に、4月1日〜30日にコンバージョンしたユーザーを対象とする場合、全ユーザーのデータが揃ったコホートの日数は10日です。<ul><li>false（デフォルト）の場合、コホート日0〜9のデータが返されます。これは、最後のコンバージョン日から当日までの日数（10日間）です。</li><li>trueの場合、コホート日1〜40のデータが返されます。コホート日11〜40はデータが一部しか揃っていないため、返されません。たとえば、4月20日からは20日間しか経過していない、といった違いがあるためです。</li></ul>**注意**：データが揃っていない日を含められるのは、集計方法が累積の場合のみです。 | いいえ |
| <span id="filters"></span>filters | 返すデータと経過日数を絞り込みます。 [フィルターに使用できるディメンションの一覧](/docs/cohort-api#list-of-group-by-and-filter-by-dimensions)から選択します。<ul><li>形式：ネストされたJSON内の文字列。値は配列で指定する必要があります。</li><li>**特定の地域に絞り込む例：**`"filters": {"geo": ["US"]}`では、米国にアトリビューションされたユーザーのみが含まれます。</li><li>**経過日数（コホート日数）の例**：`period`フィルターで、指標を返す対象の日数を設定します。指定できる値：0〜180。</li><li>デフォルト：periodフィルターを設定しない場合、コホート日0〜30、60、90、180のデータが返されます。 [periodを指定したフィルターの例](/docs/cohort-api#using-period-filters)</li></ul> | いいえ |
| <span id="groupings"></span>groupings | <ul><li>グループ化のパラメータを使用して列を追加し、レポートの粒度を粗くします。</li><li>[グループ化に使用できるディメンションの一覧](/docs/cohort-api#list-of-group-by-and-filter-by-dimensions)から、1〜7個を選択します。</li><li>形式：文字列の配列</li><li>例：`"groupings": ["af_ad", "c", "af_c_id", "af_prt"]`</li></ul> | はい |
| <span id="kpis"></span>kpis | KPIは、アプリの動向を把握するための指標です。 [KPIの選択方法と形式の指定](/docs/cohort-api#selecting-and-formatting-kpis) | はい |
| <span id="preferred_currency"></span>preferred\_currency | 返されるKPIの形式を設定するパラメータ。 [KPIの形式の指定](/docs/cohort-api#kpi関数の形式の指定) | いいえ |
| <span id="preferred_timezone"></span>preferred\_timezone | 返されるKPIの形式を設定するパラメータ。 [KPIの形式の指定](/docs/cohort-api#kpi関数の形式の指定) | いいえ |
| <span id="aggregation_type"></span>aggregation\_type | 返されるKPIの形式を設定するパラメータ。 [KPIの形式の指定](/docs/cohort-api#kpi関数の形式の指定) | はい |
| <span id="per_user"></span>per\_user | 返されるKPIの形式を設定するパラメータ。 [KPIの形式の指定](/docs/cohort-api#kpi関数の形式の指定) | いいえ |

</Accordion>

<div id="selecting-and-formatting-kpis" />

<Accordion title="KPIの選択と形式の指定">

* 以下の表に、利用可能なKPIと、そのKPIに対応する関数を示します。 KPIを指定すると、対応するすべての関数の値が返されます。
* users、ecpi、costのKPIは常に返されます。
* 呼び出しごとに、追加のKPIを1つ選択します。
* リクエストした各KPIについて、すべての関数の値が返されます。
* 形式：文字列の配列
  * 例A：`"kpis": ["sessions"]`
  * 例B：`"kpis": ["event_name"]`

<table><thead><tr><th> </th><th> </th><th colspan="5">関数</th></tr><tr><th rowspan="2">デフォルト / 任意 </th><th rowspan="2">KPI（ディメンション名） </th><th>件数</th><th>cvr（コンバージョン率）</th><th>率</th><th>合計</th><th>ユニークユーザー</th></tr><tr><th>数値</th><th>パーセント</th><th>パーセント</th><th>数値</th><th>数値</th></tr></thead><tbody><tr><td>常に含む</td><td>users</td><td><span>Y</span></td><td>-</td><td>-</td><td>-</td><td>-</td></tr><tr><td>常に含む</td><td>ecpi</td><td>-</td><td>-</td><td>-</td><td><span>Y</span></td><td>-</td></tr><tr><td>常に含む</td><td>cost</td><td>-</td><td>-</td><td>-</td><td><span>Y</span></td><td>-</td></tr><tr><td>任意</td><td> <code>"event_name"</code>（4） </td><td><span>Y</span></td><td><span>Y</span></td><td>-</td><td><span>Y（3）</span></td><td><span>Y</span></td></tr><tr><td>任意</td><td>revenue</td><td><span>Y</span></td><td>-</td><td>-</td><td><span>Y</span></td><td>-</td></tr><tr><td>任意</td><td>roas</td><td>-</td><td>-</td><td><span>Y</span></td><td>-</td><td>-</td></tr><tr><td>任意</td><td>roi</td><td>-</td><td>-</td><td><span>Y</span></td><td>-</td><td>-</td></tr><tr><td>任意</td><td>sessions</td><td><span>Y</span></td><td>-</td><td><span>Y</span></td><td>-</td><td><span>Y（1）</span></td></tr><tr><td>任意</td><td>uninstalls（2）</td><td><span>Y</span></td><td>-</td><td><span>Y</span></td><td>-</td><td>-</td></tr><tr><td colspan="7"><p>（1）<em>aggregation_type=on_day</em>の場合、ユニークセッションが返されます。</p><p>（2）cohort_type=unifiedの場合は取得できません。 </p><p>（3）合計は、イベントから発生した総収益を意味します。レポートでは、<code>sum_event_name"</code>と表示されます。</p><p>（4）注意イベント名は大文字と小文字を区別します。</p></td></tr></tbody></table>

<div id="formatting-kpi-functions" />

#### KPI関数の形式の指定

以下のパラメータで、返されるKPIの形式を設定します。

| パラメータ | 値 | 必須 |
| --- | --- | --- |
| preferred\_currency | KPIの収益の通貨<ul><li>trueの場合、管理画面で設定した<Anchor target="_blank" href="/marketers/ja/docs/app-settings#localization-currency">アプリ固有の通貨</Anchor>で収益を返します。</li><li>［デフォルト］falseの場合、USDで結果を返します。</li><li>形式：真偽値</li><li>管理画面での設定値：true</li></ul> | いいえ |
| preferred\_timezone | **日付範囲のタイムゾーン**<ul><li>trueの場合、管理画面で設定した<Anchor target="_blank" href="/marketers/ja/docs/app-settings#localization-time-zone">アプリ固有のタイムゾーン</Anchor>で時刻を表します。</li><li>［デフォルト］falseの場合、UTCで時刻を表します。</li><li>形式：真偽値</li><li>管理画面での設定値：true</li></ul> | いいえ |
| aggregation\_type | <ul><li>`cumulative`</li><li>`on_day`</li></ul>`"aggregation_type": "cumulative"`<br /><br />`形式：文字列` | はい |
| per\_user | KPI関数の値を、アプリユーザー数で割ります。対応するKPIにのみ適用されます。<ul><li>trueの場合、KPIの値をコホート内のユーザー数で割ります。</li><li>falseの場合、KPIの値をユーザー数で割りません。</li><li>形式：真偽値</li><li>trueの場合の例：総収益が$1,000、アプリユーザー数が500の場合、返される値は$2です。</li></ul> | いいえ |

</Accordion>

<div id="list-of-group-by-and-filter-by-dimensions" />

<Accordion title="グループ化と絞り込みに使用するディメンション">

<table><thead><tr><th>ディメンション名 </th><th>ディメンションのAPI値</th><th>グループ化</th><th>フィルター</th></tr></thead><tbody><tr><td>広告</td><td>af_ad</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>広告ID</td><td>af_ad_id</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>キャンペーン</td><td>c</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>キャンペーンID</td><td>af_c_id</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>チャネル</td><td>af_channel</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>メディアソース</td><td>pid</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>サブパラメータ1</td><td>af_sub1</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>キーワード</td><td>af_keywords</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>代理店</td><td>af_prt</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>コンバージョンの種類（1） </td><td>cohort_type</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>サイトID</td><td>site_id</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>収益の種類（2）</td><td>revenue_type</td><td><span>x </span></td><td><span>Y</span></td></tr><tr><td>アトリビューションされた接触の種類（3）</td><td>attributed_touch_type</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>広告セット</td><td>af_adset</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>広告セットID</td><td>af_adset_id</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>国</td><td>geo</td><td><span>Y</span></td><td><span>Y</span></td></tr><tr><td>日付（選択したcohort_typeに応じたインストール日 / リアトリビューション日 / リエンゲージメント日） </td><td>date</td><td><span>Y</span></td><td><span>x </span></td></tr><tr><td>経過日数</td><td><p>period</p><p><a href="./cohort-api#using-period-filters">詳しい説明</a></p></td><td><span>x</span></td><td><span>Y</span></td></tr><tr><td colspan="4"><p>注意： </p><p>ディメンションの選択肢：</p><p>（1）コンバージョンの種類：<code>user_acquisition</code>、<code>retargeting</code>（<code>re-engagement</code>と<code>re-attribution</code>）、<code>unified</code></p><ul><li>データ出力時の表示：<ul><li> <code>re-engagement</code>は<code>retargeting</code>と表示されます。 </li><li> <code>re-attribution</code>は<code>reattr</code>と表示されます。 </li></ul></li></ul><p>（2）収益の種類：<code>regular</code>、<code>ad_monetization</code><span></span></p><p>（3）アトリビューションされた接触の種類：<code>click</code>、<code>impression</code>、<code>TV</code>、<code>pre-installed</code></p></td></tr></tbody></table>

</Accordion>

<div id="additional-information" />

## 追加情報

<div id="using-period-filters" />

<Accordion title="periodフィルターの使用">

periodはアトリビューション後の経過日数で、period 0がアトリビューション当日です。たとえば、ユーザーが1月1日にアプリをインストールしたとします。この日がアトリビューション日です。 period 0で購入した場合、購入日は1月1日です。 period 3で購入した場合、購入日は1月4日です。同様に、1月11日にインストールしたユーザーにとっては、1月11日がperiod 0です。 1月14日に購入した場合は、period 3となります。

レポートの日付範囲が1月1日〜1月11日の場合、その期間にアトリビューション（インストール）されたユーザーがレポートに含まれます。それ以外のデータは含まれません。

* periodには、0〜180の値を1つ以上指定できます。例：0、1、2、30、180。
* periodを指定しない場合、デフォルトで0〜30、60、90、180のデータが返されます。

<div id="example-period-filter" />

> 📄 **periodフィルターの例**
>
> * 以下の例では、JSONのクエリパラメータ、ローデータ、結果のCSVファイルを示します。
> * このクエリは*periodの0、1、2に絞り込み*、KPIとして*revenue*を選択しています。
> * 集計方法には"cumulative"を指定しています。各日のデータを取得する場合は、"on\_day"に変更してください。
> * その結果、次のデータが返されます。
>   * 常に返されるusers、cost、ecpiの指標
>   * period 0、1、2それぞれのsumとcountから成る収益指標。
>
> **クエリ**
>
> ```json
> {
>     "cohort_type": "user_acquisition",
>     "min_cohort_size": 1,
>     "preferred_timezone": false,
>     "from": "2019-12-01",
>     "to": "2020-01-01",
>     "filters": {
>         "period": [
>             0,
>             1,
>             2
>         ]
>     },
>     "aggregation_type": "cumulative",
>     "per_user": false,
>     "groupings": [
>         "pid"
>     ],
>     "kpis": [
>         "revenue"
>     ]
> }
> ```
>
> **ローデータ**
>
> **![mceclip1.png](https://files.readme.io/846aade481d3b5fa72536817533bc3edad721f1ce6015edcb48bd500461342b9-32131110606865.png)**
>
> **結果**
>
> <Image align="center" alt="mceclip0.png" src="https://files.readme.io/c284e5133e4e811b9416c850e399ddefb3c5bfcfcf879f469556b7a6bc0062c6-32131110607249.png" />

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="仕様と制限">

| 項目 | 補足 |
| --- | --- |
| アドネットワークによるアクセス | 不可 |
| 代理店によるアクセス | 不可 |
| アプリ固有のタイムゾーン | 対応 |
| アプリ固有の通貨 | 対応 |
| サイズ制限 | なし |
| 呼び出し頻度の制限 | <ul><li>API呼び出し頻度の上限：アカウントごとに1分間60回、1日50,000回</li><li>クエリで返される行数は最大30,000行</li></ul> |
| オーガニックデータ | 利用可能 |
| 非オーガニックデータ | 利用可能 |
| コストデータの制限 | <ul><li>コストデータを取得できるのは、1件以上のインストールが記録されたキャンペーンのみです。</li><li>AppsFlyerのコホートレポートとCohort APIでは、大文字を含むキーワードのコストデータは報告されません。</li><li>一部のグループ化の組み合わせは、コストと併用できません。たとえば、Meta Adsではgeoとchannelのいずれかでグループ化できますが、両方を同時には使用できません。使用できる具体的な組み合わせは、アドネットワークによって異なります。</li></ul> |
| データの更新頻度 | データの更新頻度は、[partial\_data](/docs/cohort-api#partial_data)によって次のように異なります。<ul><li>［デフォルト］falseの場合、<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#daily">日次</Anchor></li><li>trueの場合、<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#continuous-aka-realtime">継続（リアルタイム）</Anchor></li><li>コストとアンインストールの指標は、設定にかかわらず日次で更新されます。</li></ul> |
| 過去データ | 日次コホート：2年間 |
| アカウントユーザーによるアクセス | 認証トークンは、管理画面で管理者ユーザーが取得できます。 |
| 広告収益 | af\_ad\_revenueイベントのユニークユーザー指標は、集計方法が次の場合には取得できません。<ul><li>累積。</li><li>「各日の値」で、対象日が2022年10月5日〜2023年2月16日の場合。</li></ul> |
| 週次・月次のグループ化 | Cohort APIでは、週次・月次のディメンションでグループ化できません。コホートダッシュボードを使用してください。 |
| Cohort APIの経過期間 | <ul><li>コンバージョンが発生した期間を0（Hour 0またはDay 0）とします。その次の期間は1（Hour 1またはDay 1）となり、以降も同様に続きます。</li><li>AppsFlyerのコホートの期間は、インストールの正確なタイムスタンプを起点とはしません。時間単位のコホートは最も近い正時に切り捨て、日単位のコホートは暦日に基づきます。他のネットワークでは、正確なインストール時刻を起点に、1時間をその時刻から60分、1日をその時刻から24時間としてコホートの期間を定める場合があります。この違いにより、AppsFlyerのコホートデータと比較すると差異が生じることがあります。</li></ul> |
| 日付 | <ul><li>日付や日付範囲はライフタイムバリュー（<Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV）</Anchor>の日付、つまりユーザーがアトリビューション（コンバージョン）された日を指し、アクティビティ自体が発生した日ではありません。</li><li>指定できる最も古い日付：当日の730日前。つまり2年間です。</li><li>クエリで指定できる最長期間：60日間。</li></ul> |
| 再インストール | <ul><li>再インストール後のイベントを、未アトリビューションのオーガニックとして扱う場合：<ul><li>2024年5月26日以降のイベントのみが含まれます。<Anchor target="_blank" href="/marketers/ja/docs/bulletin-cohort-data-includes-unattributed-sessions-and-events">詳細はこちら</Anchor></li><li>インストール時刻は、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary#device-info::dfd9504e">device\_download\_time</Anchor>フィールドに基づきます。</li><li>ユニークユーザーとリテンションの計測には含まれません。</li></ul></li><li>再インストール後のイベントが初回インストールに紐付けられる場合は、常に含まれます。<Anchor target="_blank" href="/marketers/ja/docs/unique-users">詳細はこちら</Anchor></li></ul> |
| パートナー向けCohort API | マーケティングパートナーによるCohort APIへのアクセスは、2024年9月15日以降、廃止の対象となっています。マーケティングパートナーは、顧客データへのアクセスを継続できるよう、<Anchor target="_blank" href="/partners/ja/docs/data-locker-reports-for-api-partners">Data Lockerを有効化</Anchor>することをお勧めします。 |

</Accordion>

<div data-zendesk-anchors="cohort-reporting-api=cohort-api 01H7WFZR41YAQX4MFPBMJD1MBP=cohort-api 01H7WFZR42H3CA0CSB4E3XED3H=filtering-and-grouping-parameters 01H7WFZR42XV4JY46GY11KT3CF=selecting-and-formatting-kpis presentation-of-kpi-functions=kpi%E9%96%A2%E6%95%B0%E3%81%AE%E5%BD%A2%E5%BC%8F%E3%81%AE%E6%8C%87%E5%AE%9A 01H7WFZR43HFF65TSWG1AN0JTB=kpi%E9%96%A2%E6%95%B0%E3%81%AE%E5%BD%A2%E5%BC%8F%E3%81%AE%E6%8C%87%E5%AE%9A 01H7WFZR43BJ8E6KVHSGV4CDDP=list-of-group-by-and-filter-by-dimensions additional-information=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HMY09W324E54VPZWPJVS2KB8=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 01H7WFZR440NTXWWQ2T4P2ANWK=using-period-filters 01H7WFZR44RCXA56CXSCEZ0KXH=period%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E3%81%AE%E4%BE%8B 01H7WFZR45VC96KYW1W9A8PBFT=traits-and-limitations" />
