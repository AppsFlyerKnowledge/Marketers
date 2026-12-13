---
title: Master API ｜ APIによるユーザー獲得指標の取得
metadata:
  keywords:
    - Master API
    - Customizable
    - Aggregated Data
    - Advertisers
    - Developers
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
  created_at: '2016-09-27T15:10:38Z'
  edited_at: '2026-11-26T18:53:20Z'
  id: 213223166
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/213223166
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** LTV、アクティビティ、リテンション、コホート、Protect360のキャンペーンパフォーマンスKPIから選択したものを、APIでCSVまたはJSON形式で取得します。アプリを1つ以上選択します。

<div id="master-apiuser-acquisition-metrics-via-api" />

## Master API ｜ APIによるユーザー獲得指標の取得

Master APIの特長：

* LTV、アクティビティ、リテンション、コホート、Protect360のキャンペーンパフォーマンスKPIから選択して取得できます。オーバービュー、アクティビティ、リテンション、コホート、Protect360の各ダッシュボードと同等のKPIを利用できます。
* データは日次で計算されます。更新後のデータは、アプリ固有のタイムゾーンに応じて24〜48時間以内に取得できるようになります。
* AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/pivot-table-user-metrics">ピボットテーブル</Anchor>を支える基盤です。

Master APIを使用するには、<Anchor target="_blank" href="/marketers/ja/docs/pull-api-aggregate-data">Pull API</Anchor>と同様に、確認したいデータを指定します。結果はCSVまたはJSONファイルで返されます。

**Master APIを使用するには**：

1. ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">APIトークン</Anchor>を取得します。トークンは管理者が取得する必要があります。
2. 開発者にAPIトークンを渡し、認証ヘッダーで使用してもらいます。
3. 以下の各セクションに従い、API呼び出し時に指定するパラメータを開発者に伝えます。パラメータによって、レポートの対象、構成、対象期間が決まります。
4. 開発者には、デベロッパーハブの<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-9">Master APIの手順</Anchor>に従うよう伝えてください。
5.
   <div id="api-parameters" />

   <Accordion title="APIのパラメータ">

   | パラメータ | 値 | 必須 |
   | --- | --- | --- |
   | app\_id | * AppsFlyerに表示されるアプリの識別子。<br />* AppsFlyerに表示されるとおりに、アプリIDを正確に入力してください。<br />* iOSアプリのIDの先頭には、**id**を付けます。<br />* すべてのアプリを照会するには、**すべてのアプリID**を使用します。 | はい |
   | from | LTVアトリビューションの日付範囲の開始日。<br /><br />* 形式：yyyy-mm-dd形式の文字列<br />* 例：`from: 2020-01-02` | はい |
   | to | LTVアトリビューションの日付範囲の終了日。<br /><br />* 指定できる期間：1〜31日間<br />* 1日分を指定する場合、`from`と`to`を同じ値にします。<br />* 形式：yyyy-mm-dd<br />* 例：`from: 2021-01-01, to: 2021-01-31`は31日間です。 | はい |
   | [グループ化](/docs/master-api-user-acquisition-metrics-via-api#groupings) | グループ化に使用するパラメータをカンマ区切りで指定します。指定できる項目は、グループ化の表を参照してください。 <br /><br />例：`groupings=pid,geo` | はい |
   | [KPI](/docs/master-api-user-acquisition-metrics-via-api#kpis) | 含めるKPIをカンマ区切りで指定します。 KPIの一覧は、以下のKPIの表を参照してください。<br /><br />例：`kpis=installs,clicks, impressions,sessions,retention_day_7` | はい |
   | [フィルター](/docs/master-api-user-acquisition-metrics-via-api#filters-optional) | 1つ以上のフィルターオプションでデータを絞り込めます。 | いいえ |
   | [通貨](/docs/master-api-user-acquisition-metrics-via-api#localization) | アプリ固有の通貨でデータを返すには、currency=preferredを設定します。 | いいえ |
   | [タイムゾーン](/docs/master-api-user-acquisition-metrics-via-api#localization) | アプリ固有のタイムゾーンでデータを返すには、timezone=preferredを設定します。  [通貨とタイムゾーンの設定ルール](/docs/master-api-user-acquisition-metrics-via-api#localization)を参照してください。 | いいえ |
   | 形式 | デフォルトでは、応答データはCSVファイル形式で返されます。 JSON形式で取得する場合は、`format=json`を選択します。 | いいえ |

   </Accordion>

   <div id="groupings" />

   <Accordion title="グループ化">

   これらのディメンションでデータをグループ化し、情報をより簡単かつ正確に確認できます。各フィールドの説明は<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">こちら</Anchor>を参照してください。

   <table><thead><tr><th>グループ化の<br/>API名</th><th>グループ化の表示名</th><th>LTVのKPI</th><th>リテンションのKPI</th><th>アクティビティのKPI</th><th>Protect360</th><th>コホート</th></tr></thead><tbody><tr><td>app_id</td><td>アプリID</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td></tr><tr><td>pid</td><td>メディアソース</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td></tr><tr><td>af_prt</td><td>代理店</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td></tr><tr><td>c</td><td>キャンペーン</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td></tr><tr><td>af_adset</td><td>広告セット</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td><td>いいえ</td></tr><tr><td>af_ad</td><td>広告</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td><td>いいえ</td></tr><tr><td>af_channel</td><td>チャネル</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td></tr><tr><td>af_siteid</td><td>パブリッシャーID</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td></tr><tr><td>af_keywords</td><td>キーワード</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td><td>いいえ</td></tr><tr><td>is_primary</td><td>プライマリアトリビューションかどうか</td><td>はい</td><td>いいえ</td><td>はい</td><td>はい</td><td>いいえ</td></tr><tr><td>af_c_id</td><td>キャンペーンID</td><td>はい</td><td>いいえ</td><td>はい</td><td>はい</td><td>いいえ</td></tr><tr><td>af_adset_id</td><td>広告セットID</td><td>はい</td><td>いいえ</td><td>はい</td><td>いいえ</td><td>いいえ</td></tr><tr><td>af_ad_id</td><td>広告ID</td><td>はい</td><td>いいえ</td><td>はい</td><td>いいえ</td><td>いいえ</td></tr><tr><td>install_time</td><td>インストール時刻</td><td>はい</td><td>はい</td><td>はい\*</td><td>はい</td><td>はい</td></tr><tr><td>attributed_touch_type</td><td>接触の種類</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>いいえ</td></tr><tr><td>geo</td><td>地域</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td><td>はい</td></tr><tr><td colspan="7">\* アクティビティKPIでは、インストール時刻をイベント時刻として扱ってください。 </td></tr></tbody></table>

   </Accordion>

   <div id="kpis" />

   <Accordion title="KPI">

   KPIは、アプリの動向を把握するための指標です。以下の各セクションでは、KPIを種類別に説明します。

   <div id="ltv" />

   <Accordion title="LTV">

   ライフタイムバリュー：インストール日でユーザーを分類し、当日までのイベントを集計します。

   | KPIのAPI名 | 説明 |
   | --- | --- |
   | impressions | 選択した期間内のインプレッション数 |
   | clicks | 選択した期間内のクリック数 |
   | installs | 選択した期間内のインストール数 |
   | cr | コンバージョン率 |
   | sessions | 選択した期間内にインストールしたユーザーが発生させたセッション数 |
   | loyal\_users | 選択した期間内にインストールしたロイヤルユーザーの数 |
   | loyal\_users\_rate | ロイヤルユーザー数 / インストール数 |
   | cost | 選択した期間内の総コスト。[制限事項](/docs/master-api-user-acquisition-metrics-via-api#limitations)を参照してください。 |
   | revenue | 選択した期間内にインストールしたユーザーから発生したライフタイム収益 |
   | roi | 指定した期間の投資収益率 |
   | arpu\_ltv | 選択した期間内にインストールしたユーザーの、ユーザーあたりの平均収益 |
   | average\_ecpi | 指定した期間の実効インストール単価（eCPI）。呼び出しにcostとinstallsの両方を含めた場合のみ取得できます。 |
   | uninstalls | 選択した期間内にインストールし、その後アンインストールしたユーザーの数 |
   | uninstalls\_rate | アンインストール率 |
   | event\_counter\_[event\_name] | イベントの発生回数 |
   | unique\_users\_[event\_name] | イベントを実行したユニークユーザーの数 |
   | sales\_in\_usd\_[event\_name] | イベントデータとして報告された収益 |

   </Accordion>

   <div id="retention" />

   <Accordion title="リテンション">

   リテンションは、既存ユーザーのうち、アプリをアクティブに利用しているユーザーがどれだけいるかを示す指標です。

   **注意：**

   * リテンション日数の上限は、インストール後30日です。インストール当日を0日目とします。 [x]の値は30以下にする必要があります。
   * その日のデータを取得できるようになる前にretention\_day\_1をリクエストすると、1日前にインストールしたユーザーの指標が返されます。たとえば、1月2日に、1月1日にインストールしたユーザーのretention\_day\_1をリクエストしたとします。この指標はまだ取得できないため、12月31日にインストールしたユーザーの指標が返されます。

   | KPI | 説明 |
   | --- | --- |
   | retention\_day\_[x] | X日目に継続利用しているユーザーの数 |
   | retention\_rate\_day\_[x] | インストールしたユーザーのうち、X日目に継続利用しているユーザーの割合 |

   </Accordion>

   <div id="activity" />

   <Accordion title="アクティビティ">

   選択した日付範囲に発生した、アプリ内のアクティビティ。**注意**：アクティビティKPIには、UAとリターゲティングを合わせた統合データが含まれます。

   | KPI | 説明 |
   | --- | --- |
   | activity\_average\_dau | 選択した期間内の平均日次アクティブユーザー数（DAU） |
   | activity\_average\_mau | 選択した期間内の平均月次アクティブユーザー数（MAU）。MAUの各日の値は、その前の30日間のユニークユーザー数を表します。 |
   | activity\_average\_dau\_mau\_rate | DAU / MAU比率の平均 |
   | activity\_average\_arpdau | 日次アクティブユーザーあたりの平均収益。その日の総収益を、その日のユニークユーザー数で割った平均値。 |
   | activity\_sessions | 選択した期間内に発生したセッション数 |
   | activity\_revenue | 選択した期間内に報告された収益 |
   | activity\_event\_counter\_[event\_name] | 選択した期間内にユーザーが発生させたイベント数 |
   | activity\_sales\_in\_usd\_[event\_name] | 選択した期間内のイベントデータとして報告された収益 |
   | activity\_average\_unique\_users\_[event\_name] | 選択した期間内に特定のイベントを実行したユニークユーザー数の平均 |

   </Accordion>

   <div id="cohort" />

   <Accordion title="コホート">

   AppsFlyerのコホートでは、さまざまな期間にわたる複数のコホートの指標を確認・比較できます。

   **注意：**

   * **丸め誤差：** コホートのユーザーあたりのKPIは、小数点以下4桁で計算します。計算したユーザーあたりの値が0.0001未満の場合は、0と表示されます。たとえば、ユーザー数が100,000、総収益が$9の場合です。ユーザーあたりの収益は9 / 100000 = 0.00009となります。 0.00009は0.0001未満のため、表示される値は0です。
   * **コホート日数**：コホート日数の上限はインストール後90日です。インストール当日を0日目とします。コホート日の値[x]は、1〜90の範囲で指定する必要があります。  **注意**：コホートダッシュボードではcohort\_day\_0を使用できますが、Master APIでは使用できません。
   * **Master APIと、Cohort APIおよび**<Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">**コホートダッシュボードの違い：**</Anchor>再インストールの処理やタイミングの違いにより、結果が異なる場合があります。

   **セッション**

   | KPI | 説明 |
   | --- | --- |
   | cohort\_day\_[x]\_total\_sessions\_per\_user | コホートx日目：x日目まで（x日目を含む）のユーザーあたりの累積セッション数 |
   | cohort\_day\_[x]\_sessions\_per\_user | コホートx日目：コホートのユーザーがx日目に発生させた、当日のユーザーあたりのセッション数 |
   | cohort\_[x]\_days\_total\_sessions\_per\_user | URLでCohort\_day\_1\_total\_sessions\_per\_userからCohort\_day\_x\_total\_sessions\_per\_userまでを個別に指定する代わりに使用します。<br /><br />例：URLにcohort\_3\_days\_total\_sessions\_per\_userを指定すると、レポートに次の3列が生成されます。  <br />Cohort\_day\_1\_total\_sessions\_per\_user+ Cohort\_day\_2\_total\_sessions\_per\_user+Cohort\_day\_3\_total\_sessions\_per\_user |

   **収益**

   | KPI | 説明 |
   | --- | --- |
   | cohort\_day\_[x]\_total\_revenue\_per\_user | コホートx日目：x日目まで（x日目を含む）のユーザーあたりの累積収益 |
   | cohort\_day\_[x]\_revenue\_per\_user | コホートx日目：コホートのユーザーからx日目に発生した、当日のユーザーあたりの平均収益（ARPU） |
   | cohort\_[x]\_days\_total\_revenue\_per\_user | Cohort\_day\_1\_total\_revenue\_per\_userからCohort\_day\_x\_total\_revenue\_per\_userまでを個別に指定する代わりに使用します。<br /><br />例：URLにcohort\_3\_days\_total\_revenue\_per\_userを指定すると、レポートに次の3列が生成されます。  <br />Cohort\_day\_1\_total\_revenue\_per\_user+ Cohort\_day\_2\_total\_revenue\_per\_user+Cohort\_day\_3\_total\_revenue\_per\_user |
   | cohort\_day\_[x]\_total\_event\_[eventname]\_revenue\_per\_user | コホートx日目：特定のアプリ内イベントによる、ユーザーあたりの累積収益 |
   | cohort\_day\_[x]\_event\_[eventname]\_revenue\_per\_user | コホートx日目：特定のアプリ内イベントによる、当日のユーザーあたりの収益 |

   **イベント**

   | KPI | 説明 |
   | --- | --- |
   | cohort\_day\_[x]\_total\_event\_[eventname]\_per\_user | コホートx日目：x日目まで（x日目を含む）のユーザーあたりの累積イベント数 |
   | cohort\_day\_[x]\_event\_[eventname]\_per\_user | コホートx日目：コホートのユーザーがx日目に発生させた、当日のユーザーあたりのイベント数 |
   | cohort\_[x]\_days\_total\_event\_[eventname]\_per\_user | イベントのKPIをCohort\_day\_x\_total\_events\_per\_userまで個別に指定する代わりに使用します。<br /><br />例：URLにcohort\_3\_days\_total\_events\_per\_userを指定すると、レポートに次の3列が生成されます。  <br />Cohort\_day\_1\_total\_events\_per\_user+ Cohort\_day\_2\_total\_events\_per\_user+Cohort\_day\_3\_total\_events\_per\_user |

   </Accordion>

   <div id="protect360" />

   <Accordion title="Protect360">

   **Protect360のKPI**

   | 説明 | KPI |
   | --- | --- |
   | **インストール** |  |
   | 合計 | protect360\_total\_installs |
   | ブロック | blocked\_installs |
   | ブロック率 | blocked\_installs\_rate |
   | ポストアトリビューション | post\_attribution\_installs |
   | ポストアトリビューションの割合 | post\_attribution\_installs\_rate |
   | 不正インストール総数 | total\_fraudulent\_installs |
   | 不正インストール率 | fraudulent\_installs\_rate |
   | **偽インストール** |  |
   | リアルタイムブロック | real\_time\_fake\_installs |
   | ポストアトリビューション不正 | post\_attribution\_fake\_installs |
   | **インストールハイジャック** |  |
   | リアルタイムブロック | real\_time\_hijacked\_installs |
   | ポストアトリビューション不正 | post\_attribution\_installs\_hijacked\_installs |
   | **検証ルール** |  |
   | ブロックされたインストール | validation\_rules\_blocked\_installs |
   | ブロックされたアトリビューション | validation\_rules\_blocked\_attribution |
   | **偽インストールのブロック理由別内訳** |  |
   | サイトIDの拒否リストによるブロック | blocked\_installs\_siteid\_blacklist |
   | サイトIDの拒否リストによるポストアトリビューション検出 | post\_attribution\_installs\_siteid\_blacklist |
   | ボットとしてブロックされたインストール | blocked\_installs\_bots |
   | ポストアトリビューションで検出されたボット | post\_attribution\_installs\_bots |
   | 異常な行動によるブロック | blocked\_installs\_behavioral\_anomalies |
   | ポストアトリビューションで検出された異常な行動 | post\_attribution\_installs\_behavioral\_anomalies |
   | インストール検証によるブロック | blocked\_installs\_install\_validation |
   | **インストールハイジャックのブロック理由別内訳** |  |
   | ブロックされたインストールハイジャック | blocked\_installs\_install\_hijacking |
   | ポストアトリビューションで検出されたインストールハイジャック | post\_attribution\_installs\_installs\_hijacking |
   | CTITの異常によるブロック | blocked\_installs\_ctit\_anomalies |
   | ポストアトリビューションで検出されたCTITの異常 | post\_attribution\_installs\_ctit\_anomalies |
   | クリック洪水によるブロック | blocked\_installs\_click\_flood |
   | ポストアトリビューションで検出されたクリック洪水 | post\_attribution\_installs\_click\_flood |
   | **クリック** |  |
   | 合計 | protect360\_total\_clicks |
   | ブロック | blocked\_clicks |
   | % | blocked\_clicks\_rate |
   | **アプリ内イベント** |  |
   | 合計 | protect360\_total\_in\_apps |
   | ブロック | blocked\_in-app-events |
   | % | blocked\_in-app-events\_rate |
   | デバイスファームの指標 ｜ 新規デバイス |  |
   | インストール | install\_fraud\_new\_devices\_total |
   | インストール率 | install\_fraud\_new\_devices\_total\_installs\_rate |
   | ロイヤルユーザー率 | install\_fraud\_new\_devices\_total\_loyal\_user\_rate |
   | **デバイスファームの指標 ｜ LATデバイス** |  |
   | インストール | install\_fraud\_lat\_devices\_total |
   | インストール率 | install\_fraud\_lat\_devices\_total\_installs\_rate |
   | ロイヤルユーザー率 | install\_fraud\_lat\_devices\_total\_loyal\_user\_rate |
   | **クリック洪水の指標** |  |
   | コンバージョン率 | conversion\_rate |
   | **クリック洪水の指標 ｜ CTIT** |  |
   | 60分超 | click\_flood\_over\_1\_hour\_rate |
   | 5時間超 | click\_flood\_over\_5\_hours\_rate |

   </Accordion>

   <div id="calculated-kpis" />

   #### 計算KPI

   前述のKPIに加えて、Master APIレポートには計算KPIを追加できます。独自に計算した指標を、Master APIレポートに含められます。

   計算KPIの数式には、組み込みのKPIオブジェクトを任意の数だけ使用できます。各計算KPIオブジェクトは、キーと値で構成されます。キーはKPIに付ける名前、値はそのKPIの計算式です。

   標準的な四則演算を使用できます。加算（+）は%2b、除算（/）は%2fにエンコードします。減算（-）と乗算（*）も使用できます。

   計算KPIのフィールドキーは、**必ず**「calculated\_kpi\_」で始め、その後に有効な文字列を続けてください。例：「calculated\_kpi\_purchaserate」。

   <div id="example" />

   > 📄 **例**
   >
   > ```http
   > kpis=installs,loyal_users_rate&calculated_kpi_3days_retention=
   > retention_day_1%2Bretention_day_2%2Bretention_day_3
   > ```
   >
   > **インプレッションあたりの平均収益**
   >
   > ```http
   > kpis=installs&calculated_kpi_rev_per_impression=revenue%2Fimpression
   > ```
   >
   > **コホート7日目のROI**
   >
   > ```http
   > kpis=installs,roi,arpu_ltv,cost,revenue&calculated_kpi_roi_day_7=
   > (cohort_day_7_total_revenue_per_user-average_ecpi)%2Faverage_ecpi
   > ```

   </Accordion>

   <div id="filters-optional" />

   <Accordion title="フィルター（任意）">

   | パラメータ | 説明 | 例 | 必須 |
   | --- | --- | --- | --- |
   | pid | * 指定したメディアソースが表示される行を選択します。<br />* カンマ区切りで複数指定できます。 | pid=organic,applovin\_int | いいえ |
   | c | * キャンペーン名で絞り込みます。<br />* カンマ区切りで複数指定できます。 | c=my\_sample\_campaign | いいえ |
   | af\_prt | * 代理店名で絞り込みます。<br />* カンマ区切りで複数指定できます。 | af\_prt=moburst | いいえ |
   | af\_channel | * チャネル名で絞り込みます。<br />* カンマ区切りで複数指定できます。 | af\_channel=Instagram | いいえ |
   | af\_siteid | * パブリッシャーIDで絞り込みます。<br />* カンマ区切りで複数指定できます。 | af\_siteid=12345678 | いいえ |
   | geo | * 国で絞り込みます。<br />* カンマ区切りで複数指定できます。 | geo=US,DE | いいえ |

   </Accordion>

   <div id="localization" />

   <Accordion title="通貨とタイムゾーンの設定">

   現地通貨とアプリ固有のタイムゾーンは、<Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定ページ</Anchor>で設定します。 Master APIでは、システムのデフォルトの通貨・タイムゾーン、またはアプリ固有の通貨・タイムゾーンでデータを取得できます。

   次のルールが適用されます。

   * アプリ固有のタイムゾーンや通貨を使用できるのは、対象のすべてのアプリで、それぞれの設定が同じ場合のみです。それ以外の場合は、UTCとUSDを使用します。タイムゾーンと通貨は、個別に判定されます。たとえば、すべてのアプリの通貨が同じでもタイムゾーンが異なる場合、アプリ固有の通貨は使用できますが、アプリ固有のタイムゾーンは使用できません。
   * リクエストした期間内に管理画面で優先タイムゾーンを変更した場合、生成されるレポートには、最後にタイムゾーンを変更した時点以降の値が含まれます。

   以下のパラメータで、アプリ固有の設定を選択します。**注意**：preferredを指定しない場合、通貨はUSD、タイムゾーンはUTCというデフォルト設定になります。

   | パラメータ | 説明 | 例 | 必須 |
   | --- | --- | --- | --- |
   | currency | 金額をアプリ固有の通貨で表します。 | currency=preferred | いいえ |
   | timezone | アプリ固有のタイムゾーンを使用します。 | timezone=preferred | いいえ |

   </Accordion>

<div id="additional-information" />

## 追加情報

<div id="limitations" />

<Accordion title="仕様と制限">

| 項目 | 補足 |
| --- | --- |
| コストデータ | <ul><li>広告セット、広告、地域、チャネル、サイトIDといったコストのディメンションを取得できるかどうかは、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークによって異なります</Anchor>。</li><li>eCPIを取得するには、コストデータが取得可能な場合に、呼び出しにinstallsとcostの両方を含めてください。</li><li>通常、オウンドメディアを含め、AppsFlyerのリンクを使用し、リンクにコストパラメータを設定しているソースは、リクエストしたディメンションにかかわらず、コストデータに完全に対応しています。独自のAPIを持つセルフレポーティングネットワークでは、通常、取得可能なディメンションのうち一部のみでコストデータに対応しています。 たとえば、<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-faq#what-are-the-limitations-of-facebook-cost-data-in-master-api">Meta Ads</Anchor>では、1回の呼び出しで地域とチャネルの両方を使用してグループ化することはできません。それぞれを個別に使用してグループ化することは可能です。</li><li>コストデータがあっても、直近の約7日間にインストールデータがないキャンペーンは、Master APIでは取得できません。</li></ul> |
| グループ化 | 一部のグループ化項目は、LTV、アクティビティ、リテンションの特定のKPIでのみ使用できます。特定のKPIのデータがない場合、APIはN/Aを返します。たとえば、af\_channelでグループ化してretention\_rate\_day\_7をリクエストすると、N/Aが返されます。 |
| ディメンション | コホートデータでは、アトリビューションに代理店が関与している場合、メディアソースとして代理店名が返されます。 |
| レポートごとの最大行数 | 20万行 |
| イベント名 | Master APIは現在、スラッシュ`/`を含むイベント名に対応していません。この制限を回避するには、イベント名に`/`を使用しないでください。 |
| 処理時間 | 複数のアプリを選択すると、処理時間が長くなり、応答に時間がかかる場合があります。 |
| 日付範囲 | 対象期間の粒度は日次です。 |
| 代理店 | Master APIは利用不可 |
| アドネットワーク | Master APIは利用不可 |
| 過去データ | <ul><li>LTVデータ：25か月（2年1か月）</li><li>コホートデータ（日次コホート）：2年間</li><li>アクティビティデータ：3年間</li></ul> |
| リターゲティング | <ul><li>未対応。</li><li>例外：2025年2月1日以降のトラフィックに関するアクティビティKPIには、UAとリターゲティングを合わせた統合データが含まれます。</li></ul> |

</Accordion>

<div data-zendesk-anchors="master-api%E2%80%94user-acquisition-metrics-via-api=master-api--api%E3%81%AB%E3%82%88%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E6%8C%87%E6%A8%99%E3%81%AE%E5%8F%96%E5%BE%97 h_01JJVMXKACJ2V4YZFGYXVB8FQF=master-api--api%E3%81%AB%E3%82%88%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E6%8C%87%E6%A8%99%E3%81%AE%E5%8F%96%E5%BE%97 h_01JJVMXKACZDXPQG4271HFYWCE=api-parameters h_01JJVMXKAEXMKQQRT0RT6N8P74=groupings h_01JJVMXKAEHM0871GBQHZENRXA=kpis h_01JK2ZEH32Y92Y553540XDYZFA=ltv h_01JK2ZEH32A08EEDZEWFSX3ZFS=retention h_01JK2ZEH3219694E4PFPZ8ZXZF=activity h_01JK2ZEH32NCWZWKTDS0J6DFS2=cohort h_01JK2ZEH32Q7B6RCQYXNHM8KGK=protect360 calculated-kpis=%E8%A8%88%E7%AE%97kpi h_01JJVMXKAFW1TEE35GK9B20TRP=%E8%A8%88%E7%AE%97kpi h_01JJVMXKAFZDPNXKAZCBQ27DBD=%E4%BE%8B h_01JJVMXKAFWA4D47MH7VSXKN14=filters-optional h_01JJVMXKAFSBXJ9EJJ16BF8H7Q=localization additional-information=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01JJVMXKAFFW2G3N7188DHYCB8=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01JJVMXKAF25YX092NE9DV9862=limitations" />
