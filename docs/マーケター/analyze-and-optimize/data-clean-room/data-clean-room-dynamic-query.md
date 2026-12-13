---
title: Data Clean Room ｜ ダイナミッククエリ
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2023-09-20T10:05:34Z'
  edited_at: '2026-11-10T18:56:34Z'
  id: 18704719821329
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/18704719821329
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** AppsFlyer内のアトリビューションデータ、カスタムソース、または両者を組み合わせたデータに対して、独自のDCRクエリをリアルタイムに実行します。クエリ結果はプレビューするか、全件をダウンロードできます。

<div id="overview" />

## 概要

<div id="why-use-dynamic-query" />

### ダイナミッククエリを利用するメリット

ダイナミッククエリでは、DCRデータに対して、その都度必要なクエリをリアルタイムに実行し、マーケティング上の具体的な疑問に迅速かつ効率的に答えられます。

* SQLの機能と柔軟性を活用し、他の方法では難しい高度な調査や複雑な計算を行えます。通常はアクセスできないデータにも、独自のビジネスロジックを適用できます。
* また、レポートを設定しなくても、単発・不定期の分析課題に効率よく対応できます。継続的なデータの取得・取り込みには、引き続き<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-reports">従来のDCRレポート</Anchor>が適しています。

ダイナミッククエリは**すべてのDCRのお客様**が利用でき、DCRプランのクレジットを消費せずに、クエリの実行と結果のプレビューを行えます。クレジットが消費されるのは、結果全件をダウンロードする場合のみです。費用が発生する前に、クエリの設定が正しく、必要な結果を得られることを確認できます。

<div id="query-language-and-dialect" />

### クエリ言語とSQLの方言

ダイナミッククエリはSQL<strong>（Spark SQLの方言）</strong>を使用し、以下に対応しています。

* <Anchor target="_blank" href="https://spark.apache.org/docs/3.2.1/sql-ref-syntax-qry-select.html">SELECT文</Anchor>
* <Anchor target="_blank" href="https://spark.apache.org/docs/3.2.1/api/sql/">標準SQL関数</Anchor>
* ユーザー定義関数（UDF）：お客様のリクエストに応じて対応
  * 標準以外のSQL関数が必要な場合は、担当のCSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせください。可能な限り追加に対応します。

<div id="available-sources" />

### 利用可能なソース

ダイナミッククエリでは、以下のデータソースに対して独自のクエリを実行できます。

* AppsFlyer内の自社のアトリビューションデータ
  * アトリビューションデータのテーブルとクエリ方法については、[こちら](#querying-attribution-data)をご覧ください。
* DCRに設定した<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources">カスタムソース</Anchor>

ソースを個別に検索することも、**JOIN**文または**UNION**文で[2つ以上を組み合わせる](#combining-sources)こともできます。この柔軟性を活かし、たとえば次のような分析が可能です。

* アトリビューションデータのみを検索し、[アプリ横断の知見の取得](#obtain-crossapp-insights)、[データの整合性の確認](#explore-data-integrity)、[独自のアトリビューション指標の計算](#calculate-custom-attribution-metrics)を行う
* カスタムソースとアトリビューションデータを組み合わせて検索し、アトリビューションの知見で[自社データを拡充](#enrich-your-custom-data-with-attribution-insights)する

使用するソースの種類に応じて[ルールが適用され](#プライバシーの保護)、ユーザーのプライバシーが厳格に保護されます。

<div id="note" />

> 📘 **注意**
>
> 現在、ダイナミッククエリはMeta（Facebook、Instagramなど）のアトリビューションデータの検索や結果の取得には対応していません。このデータを検索するには、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-reports">DCRレポート</Anchor>を設定してください。

<div id="preserving-privacy" />

### プライバシーの保護

DCRのプライバシー基準を厳守するため、すべてのクエリに以下の要件が適用されます。

1. **アトリビューションデータ**を使用するクエリには、結果を集計するための**GROUP BY**文が必要です。
2. **UNION**文でカスタムソースとアトリビューションデータを組み合わせることは**できません。**
3. 以下のフィールドによるグループ化は**許可されません**。
   * **アトリビューションデータのフィールド：**
     * appsflyer\_id
     * idfa
     * idfv
     * advertising\_id
     * android\_id
     * customer\_user\_id
     * ip
   * 上記のいずれかに結合された**カスタムソースのフィールド**。
4. 以下の関数は、**集計前のアトリビューションデータ**に対しては**使用できません**。**集計済みのアトリビューションデータ**や**カスタムソースのデータ**に対しては**使用できます**。
   * collect\_list
   * collect\_set
   * last
   * last\_value
   * first
   * first\_value
   * max
   * min

クエリ作成時に*可能な操作*と*禁止される操作*については、[有効なクエリ](#クエリのサンプル)と[無効なクエリ](#無効なクエリ)の例および解説をご覧ください。

<div id="accessing-dynamic-query" />

### ダイナミッククエリへのアクセス

1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［Data Clean Room］</strong>を選択します。
2. 上部メニューで<strong>［ダイナミッククエリ］</strong>タブを選択します。

<div id="reference" />

## リファレンス

<div id="query-reference" />

### クエリのリファレンス

以下の各タブで、ダイナミッククエリ環境でのクエリ作成について詳しく説明します。

<div id="combining-sources" />

<Accordion title="ソースの結合 ｜ JOINとUNION">

**JOIN**文は、共通するフィールドの照合によってソースを結合します。

* アトリビューションデータのテーブル、カスタムソースなど、どのソースも組み合わせられます。
* 結合するソースの数に制限はありません。
* **主に、カスタムソースのデータをアトリビューションデータで拡充するために使用します。**

**UNION**文は、スキーマ（列とデータ型）が一致するテーブルの行を追加してまとめます。

* アトリビューションデータのテーブル同士、***または***カスタムソース同士は**組み合わせられます**が、アトリビューションデータのテーブル***と***カスタムソースを組み合わせることは**できません**。
* 結合するソースの数に制限はありません。
* **主に、**[**複数のアトリビューションデータのテーブル**](#querying-attribution-data)をまとめて検索する際に使用します。

</Accordion>

<div id="querying-attribution-data" />

<Accordion title="アトリビューションデータのテーブルへのクエリ">

AppsFlyer内のアトリビューションデータは、8種類のテーブルに格納されています。

* 各テーブルには、それぞれ異なる種類のアトリビューションイベントが含まれます。
* 検索できるデータの期間はテーブルによって異なります。
  * ダイナミッククエリのコンソールでクエリを作成する際、選択パネルのテーブル名にカーソルを合わせると、そのテーブルで利用できるデータの正確な日付範囲を確認できます。
* 以下の各グループ内のテーブルはスキーマが一致しているため、**UNION**文で複数のテーブルをまとめて検索できます。

**グループ1 ｜ アプリのインストールとリターゲティングイベント**

| テーブル名 | 説明 | 利用可能なデータの期間 |
| --- | --- | --- |
| installs | ユーザーがモバイルアプリをダウンロード、インストールし、起動したイベント | 過去180日間  <br />（当日を除く） |
| re\_installs | ユーザーがアプリをインストールした後にアンインストールし、リアトリビューション期間内に再インストールしたイベント | 過去180日間  <br />（当日を除く） |
| re\_engagements | アプリを利用していなかったユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを起動したイベント | 過去180日間  <br />（当日を除く） |
| re\_attribution | アプリをアンインストールした過去のユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを再インストールしたイベント | 過去180日間  <br />（当日を除く） |
| organic\_installs | 特定の媒体にアトリビューションされないインストール | 過去180日間  <br />（当日を除く） |

**グループ2 ｜ アプリ内イベント**

| テーブル名 | 説明 | 利用可能なデータの期間 |
| --- | --- | --- |
| in\_app\_events | アプリのSDKで計測を設定したインストール後のイベント | 前日と当日 |
| in\_app\_organic\_installs | オーガニックインストール後のアプリ内イベント | 前日と当日 |

**グループ3 ｜ インプレッション**

| テーブル名 | 説明 | 利用可能なデータの期間 |
| --- | --- | --- |
| impressions | アプリユーザーまたはWebサイト訪問者による広告の閲覧<ul><li>非SRNのアドネットワークのデータのみ利用可能</li></ul> | 過去5日間と当日 |

</Accordion>

<div id="sample-queries" />

### クエリのサンプル

以下は、ダイナミッククエリで実現できる分析の一例です。分析のアイデアを考えるための参考にすることも、独自のクエリを作成する出発点にすることもできます。

**サンプルを基にクエリを作成する手順：**

1. コピー＆ペースト：使用するSQLサンプルをコピーし、<strong>［ダイナミッククエリ］</strong>タブのワークシートに貼り付けます。
2. パラメータの置き換え：SQLコード内のパラメータを、検索するソースやフィールドに置き換えます。
3. 実行：<strong>［実行］</strong>ボタンをクリックして、クエリを実行し、結果をプレビューします。  
   * クエリの実行と結果のプレビューでは、クレジットは消費されません。
   * DCRプランのクレジットが消費されるのは、結果全件をダウンロードする場合のみです。

<div id="obtain-crossapp-insights" />

<Accordion title="アプリ横断の知見の取得">

過去3日間にSnapchat経由の再インストールが最も多かった3つのアプリの情報を取得します。

```sql
SELECT app_id, COUNT(*) AS reinstall_count
FROM re_installs
WHERE media_source = 'snapchat_int' AND dt BETWEEN DATE_SUB(current_date(), 3) AND current_date()
GROUP BY app_id
ORDER BY reinstall_count DESC
LIMIT 3;
```

</Accordion>

<div id="explore-data-integrity" />

<Accordion title="データの整合性の確認">

データの整合性を評価するため、過去7日間のインストール数が最も多い10媒体について、IDFAがNullとなっている割合を計算します。

```sql
SELECT media_source, COUNT(*) AS total_installs, ROUND((SUM(CASE WHEN idfa IS NULL THEN 1 ELSE 0 END) / COUNT(*)) * 100, 2) AS null_idfa_rate
FROM installs
WHERE dt BETWEEN DATE_SUB(current_date(), 3) AND current_date()
GROUP BY media_source
ORDER BY total_installs DESC
LIMIT 10;
```

</Accordion>

<div id="calculate-custom-attribution-metrics" />

<Accordion title="独自のアトリビューション指標の計算">

媒体・キャンペーンごとに、インストール日時とアトリビューション対象の広告接触日時の差（秒）の幾何平均を計算します。これにより、ユーザーのコンバージョンやアトリビューションまでの時間という観点で、各媒体の効率を把握できます。

```sql
SELECT media_source,campaign,geo_mean(GREATEST(1, unix_timestamp(install_time, "yyyy-MM-dd HH:mm:ss") - unix_timestamp(attributed_touch_time, "yyyy-MM-dd HH:mm:ss.SSS")))
FROM installs
GROUP BY 1,2
```

</Accordion>

<div id="enrich-your-custom-data-with-attribution-insights" />

<Accordion title="アトリビューションの知見による自社データの拡充">

アトリビューションデータを使って、カスタムソースCのスコア（c.score）を媒体別に集計します。独自の指標で、媒体間のパフォーマンスを比較できます。

```sql
SELECT media_source, sum(c.score)
FROM client_input c JOIN install i on i.appsflyer_id = c.appsflyer_id
GROUP BY media_source;
```

</Accordion>

<div id="complex-attribution-and-firstparty-data-join" />

<Accordion title="アトリビューションデータとファーストパーティデータの複雑な結合">

より複雑なデータ結合によって、さらに高度な知見を得る例です。まず、2つのアトリビューションテーブル（"install"と"installRetarget"）のデータを取得してまとめます。続いて、2つのファーストパーティのカスタムソースと結合し、コンバージョンの種類ごとに、独自のパフォーマンス指標（score）の集計値や年齢の最大値などを取得します。

```sql
SELECT conversion_type, SUM(sum_score), MAX(max_age)
FROM (SELECT media_source, conversion_type, SUM(score) as sum_score, MAX(age) as max_age
FROM (SELECT * from install union all select * FROM installRetarget) af
JOIN client_input c on c.appsflyer_id = af.appsflyer_id
JOIN client_age ca on ca.appsflyer_id = c.appsflyer_id
GROUP BY media_source, conversion_type)
GROUP BY conversion_type
```

</Accordion>

<div id="invalid-queries" />

### 無効なクエリ

以下は、ユーザープライバシー要件を守るためにダイナミッククエリが適用するルールの例です。 DCRのクエリ作成時に*可能な操作*と*禁止される操作*を理解するための参考にしてください。

<div id="no-group-by-statement" />

<Accordion title="GROUP BY文がない場合">

以下のクエリは、アトリビューションデータを使用しているにもかかわらず**GROUP BY**文がないため、無効です。

```sql
SELECT *
FROM install;
```

-----------------------------------------------------

```sql
SELECT media_source, appId
FROM client_input c
JOIN install af on af.appsflyer_id = c.appsflyer_id;
```

</Accordion>

<div id="grouped-by-nonpermitted-attribution-data-field" />

<Accordion title="グループ化が許可されていないアトリビューションデータのフィールドを使用">

以下のクエリは、グループ化が許可されていないアトリビューションデータのフィールド（appsflyer\_id）でグループ化するため、無効です。

```sql
SELECT appsflyer_id, count(*)
FROM install
GROUP BY appsflyer_id
```

-----------------------------------------------------

以下のクエリは、グループ化が許可されていないアトリビューションデータのフィールド（appsflyer\_id）でグループ化するため、無効です。関数内であっても、このフィールドの使用は許可されません。

```sql
SELECT substr(appsflyer_id, 0, 5), count(*)
FROM install
GROUP BY substr(appsflyer_id, 0, 5)
```

-----------------------------------------------------

以下のクエリは、グループ化が許可されていないアトリビューションデータのフィールド（appsflyer\_id）でグループ化するため、無効です。列の位置番号で指定している場合も、許可されません。

```sql
SELECT appsflyer_id, count(*)
FROM install
GROUP BY 1
```

</Accordion>

<div id="grouped-by-nonpermitted-custom-data-field" />

<Accordion title="グループ化が禁止されたアトリビューションデータのフィールドに結合されたカスタムソースのフィールドを使用">

以下のクエリでは、カスタムソースのフィールドmy\_idが、グループ化を許可されていないアトリビューションデータのフィールドappsflyer\_idに結合されています。このため、my\_idにも同じ制限が適用され、クエリは無効です。

```sql
SELECT my_id, count(*)
FROM installs
JOIN my_source on my_source.my_id = installs.appsflyer_id
GROUP BY my_id
```

</Accordion>

<div id="restricted-function" />

<Accordion title="使用が制限された関数">

以下のクエリは、**集計前**のアトリビューションデータにcollect\_list関数を実行しようとするため、**無効**です。

```sql
SELECT App_id, collect_list(appsflyer_id)
FROM install
GROUP BY app_id
```

-----------------------------------------------------

これに対し、以下は**集計済み**のアトリビューションデータにcollect\_list関数を実行する**有効**なクエリです。

```sql
SELECT app_id, collect_list(campaign)
FROM (select app_id, campaign
  FROM Install
  GROUP BY 1, 2)
GROUP BY app_id
```

-----------------------------------------------------

以下も、**カスタムソースのデータ**にcollect\_list関数を実行する**有効**なクエリです。

```sql
SELECT app_id, collect_list(c.score)
FROM client_input c
GROUP BY app_id
```

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HAS0VY179VDWWV6N5YY2578E=%E6%A6%82%E8%A6%81 why-use-dynamic-query=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88 h_01HF9G8TXGTAJDFZFVT8WS3QJE=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A1%E3%83%AA%E3%83%83%E3%83%88 query-language-and-syntax=%E3%82%AF%E3%82%A8%E3%83%AA%E8%A8%80%E8%AA%9E%E3%81%A8sql%E3%81%AE%E6%96%B9%E8%A8%80 h_01HF3KZXC2VHNG92YX25K9HX7Q=%E3%82%AF%E3%82%A8%E3%83%AA%E8%A8%80%E8%AA%9E%E3%81%A8sql%E3%81%AE%E6%96%B9%E8%A8%80 h_01HASGQZ5ATBPQ0HF28ETAGPMJ=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E3%82%BD%E3%83%BC%E3%82%B9 h_01HF45KMZNF95SC0K6DE7P4K1R=%E6%B3%A8%E6%84%8F preserving-privacy=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%81%AE%E4%BF%9D%E8%AD%B7 01HF3EJEN2KSRR56F9XF0VSPQF=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%81%AE%E4%BF%9D%E8%AD%B7 accessing-the-dynamic-query=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_01J3FBVTVW2NCNESK3SYR0G9Q8=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 reference=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HAS0X3NDFM136YMYSAG88JD7=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 query-reference=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HFKFTBD7BCVP8PT0FDNGVHXS=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HFM169F3W9FDZZ3A4SG7WW58=combining-sources h_01HFM169F3WECT4M32H1CVCMKS=querying-attribution-data sample-queries=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB h_01HF3TDC0A8N9ZXGJHY4MZE3Y6=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB h_01HF40PRZV7DBMYQRS6YJK2RM4=obtain-crossapp-insights h_01HF40PRZVFHY7B0R1G5S5PRTG=explore-data-integrity h_01HF40PRZVB5N2B14VEYW2CB3N=calculate-custom-attribution-metrics h_01HF40PRZVDXPZBDT25B9JK2EE=enrich-your-custom-data-with-attribution-insights h_01HF40PRZVM2HGQMX9TCK8WF7Y=complex-attribution-and-firstparty-data-join invalid-queries=%E7%84%A1%E5%8A%B9%E3%81%AA%E3%82%AF%E3%82%A8%E3%83%AA h_01HF3V03EFAVYR6M4WX0BHSVDK=%E7%84%A1%E5%8A%B9%E3%81%AA%E3%82%AF%E3%82%A8%E3%83%AA h_01HF40PRZVZWTSK4BJ6BQ1D7S0=no-group-by-statement h_01HF40PRZVY13XM4RVETNK7E6K=grouped-by-nonpermitted-attribution-data-field h_01HF40PRZVJ9G4BAXKGW5VZMJX=grouped-by-nonpermitted-custom-data-field h_01HF42A4B20727TQGPPMP20629=restricted-function" />
