---
title: データコラボレーションプラットフォーム（DCP） ｜ ダイナミッククエリの実行
deprecated: false
hidden: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-10-15T11:14:42Z'
  edited_at: '2026-11-18T15:01:54Z'
  id: 51953788887569
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/51953788887569
---
> **概要：** ダイナミッククエリでは、データコラボレーションプラットフォーム（DCP）のデータに対して、独自のSQLクエリを直接実行できます。自社のデータ、自社のAppsFlyerアトリビューションデータ、またはコラボレーション内で共有されたデータを照会し、レポートを設定せずに知りたい情報を取得できます。

<div id="about-dynamic-query" />

## ダイナミッククエリについて

ダイナミッククエリでは、DCPのデータに対して必要に応じた独自のクエリをリアルタイムで実行し、コラボレーションに関する具体的な疑問への答えを迅速かつ効率的に取得できます。

* 連携相手がオーディエンスを作成する前に、自社のデータをより適切にセグメント化できるようにします。
* ダイナミッククエリで、独自のキャンペーン計測ロジックを構築できます。

ダイナミッククエリの動作は、自社のデータを照会する場合と、コラボレーション内で共有されたデータを照会する場合で異なります。

<div id="before-you-start" />

## 開始前の準備

クエリを実行する前に、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">出力先のクラウドバケットを設定</Anchor>してください。どのクエリも自社のクラウドバケットに対して実行され、結果が自社のストレージに直接書き込まれるため、この設定が必要です。 AppsFlyerはクエリ結果を保存しないため、データは自社のクラウド環境内に保持されます。

<div id="run-a-query-on-your-own-data" />

## 自社データに対するクエリの実行

以下では、自社が所有するデータにアクセスし、クエリを実行する方法を説明します。この画面のソースパネルには、自社が所有するソースのみが表示されます。連携相手のソースは追加できません。コラボレーションで共有されたデータを照会する場合は、[コラボレーションデータに対するクエリの実行](#)を参照してください。

<div id="access-dynamic-query" />

### ダイナミッククエリを開く

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「ダイナミッククエリ」</strong>タブを選択します。

<div id="write-your-query-on-your-own-data" />

### 自社データに対するクエリの作成

1. ソースパネルで、ソースのフィールドを確認します。フィールドをクリックすると、重複を除いた値をプレビューできます。

   <div id="note" />

   > 📘 **注意**
   >
   > クエリを作成する前に実際の値を確認し、データに合ったフィルターを設定できます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データコラボレーションプラットフォーム（DCP） ｜ ソースの作成と管理</Anchor>を参照してください。

2. ローデータ単位でも集計単位でも、自由にクエリを作成できます。ここにあるソースはすべて自社が所有しているため、権限チェックはなく、GROUP BYも必須ではありません。

   <div id="note-1" />

   > 📘 **注意**
   >
   > AppsFlyerをご利用の場合は、自社のAppsFlyerアトリビューションデータも同じ方法で照会できます。ただし、自社のデータであっても、結果は集計データのみです。


<div id="run-a-query-with-collaboration-data" />

## コラボレーションデータに対するクエリの実行

以下では、コラボレーションで共有されたデータにアクセスし、クエリを実行する方法を説明します。自社が所有するデータのみを照会する場合は、[自社データに対するクエリの実行](#)を参照してください。

<div id="access-dynamic-query-in-a-collaboration" />

### コラボレーション内でダイナミッククエリを開く

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「コラボレーション」</strong>タブを選択し、該当するコラボレーションを選択します。
3. <strong>「ダイナミッククエリ」</strong>タブを選択します。

コラボレーションで共有されたデータを照会する場合、ダイナミッククエリは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-a-collaboration#step-4-associate-sources-optional">そのコラボレーションに追加された</Anchor>すべてのソースにアクセスできます。

<div id="write-your-query-with-collaboration-data" />

### コラボレーションデータに対するクエリの作成

1. ソースパネルで、ソースのフィールドを確認します。フィールドをクリックすると、重複を除いた値をプレビューできます。

   <div id="note-2" />

   > 📘 **注意**
   >
   > クエリを作成する前に実際の値を確認し、データに合ったフィルターを設定できます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データコラボレーションプラットフォーム（DCP） ｜ ソースの作成と管理</Anchor>を参照してください。

2. クエリに結合が必要かどうかは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-sharing-permissions">ソースの権限の種類を確認</Anchor>して判断します。権限には、次の2種類があります。

   

| 権限の種類 | 結合の要否 | 結果の粒度 |
| --- | --- | --- |
| 重複データ | 必要。自社のソースと結合する必要があります。 | 集計データのみ |
| すべてのデータ | 不要。自由に照会できます。 | 集計データのみ |

3. GROUP BY句、または`COUNT(*)`などの集計関数を使用してクエリを作成します。

   <div id="important" />

   > 🚧 **重要**
   >
   > 自社が所有していないソースの結果は、共有権限の種類にかかわらず、常に集計データになります。ローデータ単位の結果を取得できるのは、自社が所有するソースのみです。


<div id="explore-sample-queries" />

## サンプルクエリの確認

以下の例で、各権限の実際の使用方法を説明します。

<div id="h_01M56WAZ8WGKHMG3BJYXNYHJT4" />

<Accordion title="コラボレーション候補のブランドの特定">

このクエリは「すべてのデータ」権限を使用し、過去60日間の顧客数と収益に基づいて、コラボレーション内の上位ブランドを特定します。

```sql
SELECT
    t.brand_name,
    COUNT(DISTINCT t.hashed_email) AS total_clients,
    COUNT(*) AS total_purchases,
    SUM(t.revenue) AS total_revenue
FROM <collaborator_transactions_table> t
WHERE t.event_time BETWEEN DATE_SUB(current_date(), 60) AND current_date()
GROUP BY t.brand_name
ORDER BY total_revenue DESC
LIMIT 20;
```

</Accordion>

<div id="h_01M56WAZ8WWJ78CQCK17FXWCWF" />

<Accordion title="ロイヤルティ会員向けリターゲティングセグメントの作成">

このクエリは「重複データ」権限を使用します。過去30日間の自社のロイヤルティ会員データと連携相手の購入データを結合し、国別に集計します。

```sql
SELECT
    t.country,
    COUNT(DISTINCT l.hashed_email) AS loyalty_members,
    COUNT(*) AS total_purchases,
    SUM(t.revenue) AS total_revenue
FROM <collaborator_transactions_table> t
JOIN <my_loyalty_club_table> l ON l.hashed_email = t.hashed_email  -- required join satisfies intersection permission
WHERE t.event_time BETWEEN DATE_SUB(current_date(), 30) AND current_date()
    AND t.brand_name = '<collaborator_brand_name>'
GROUP BY t.country
ORDER BY total_revenue DESC
LIMIT 20;
```

</Accordion>

<div id="h_01M56WAZ8W6KN04JZN06T75A9A" />

<Accordion title="ユーザー獲得（UA）キャンペーンに向けたオーディエンスの探索">

このクエリは「すべてのデータ」権限を使用し、連携相手の取引を国別・カテゴリ別にセグメント化します。ユーザー獲得用のオーディエンスを作成する前に、価値の高いオーディエンスを見つけられます。

```sql
SELECT
    t.country,
    t.category,
    COUNT(DISTINCT t.hashed_email) AS total_buyers,
    COUNT(*)                       AS total_purchases,
    SUM(t.revenue)                 AS total_revenue,
    AVG(t.revenue)                 AS avg_order_value
FROM <collaborator_transactions_table> t
WHERE t.event_time BETWEEN DATE_SUB(current_date(), 30) AND current_date()
GROUP BY t.country, t.category
ORDER BY total_buyers DESC
LIMIT 20;
```

</Accordion>

<div id="view-and-download-query-results" />

## クエリ結果の確認とダウンロード

以下では、クエリの実行と結果の管理について説明します。

<div id="h_01M56WAZ8WXC0X46H2P3AY3GFX" />

<Accordion title="ダイナミッククエリの実行モード">

各クエリは、次のいずれかのモードで実行されます。

* **サンプルデータ**（デフォルト）：データの一部を使用して実行します。データセット全体に対して実行する前に、クエリを調整できます。
* **すべてのデータ**：ソース全体に対して実行します。<strong>「ダウンロード」</strong>ボタンを利用できるのは、このモードのみです。

<div id="note-3" />

> 📘 **注意**
>
> 実行モードの**すべてのデータ**と、権限の種類の**すべてのデータ**を混同しないでください。権限の種類は、連携相手がアクセスできる範囲を制御します。実行モードは、クエリの実行対象となるデータ量を制御します。

</Accordion>

<div id="h_01M56WAZ8W2E7P4S60T0WJ4NNF" />

<Accordion title="クエリ履歴">

タブやワークシートを切り替えても、クエリと結果は保持されます。複数のワークシートを開き、異なるクエリを同時に操作できます。

<strong>「すべての実行（All runs）」</strong>を選択すると、サンプルデータまたはすべてのデータの各モードで実行したクエリの履歴を、実行ごとのステータスと所要時間とともに確認できます。

</Accordion>

<div id="h_01M56WAZ8WCVEVWRQK68736H02" />

<Accordion title="結果の上限とダウンロード">

結果は1ページ100行、最大10ページ（合計1,000行）まで表示されます。結果をすべて確認するには、ダウンロードしてください。表示上限を超えていても、結果の合計件数は表示されます。この件数表示の上限は1,000万件です。実際の結果が2,000万件でも、表示される件数は1,000万件です。

最大100万行を直接ダウンロードできます。結果がこの上限を超える場合は、ダイナミッククエリから<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">クラウドバケット</Anchor>へ案内されます。クラウドバケットには、最大1,000万行を保存できます。上限の拡張が必要な場合は、担当のカスタマーサクセスマネージャー（CSM）にお問い合わせください。

</Accordion>

<div id="privacy-and-query-restrictions" />

## プライバシー保護とクエリの制限

ダイナミッククエリでは、複数のレベルでプライバシーを保護します。

* 自社が所有していないソースの結果は、常に集計データです。[コラボレーションデータに対するクエリの実行](#)を参照してください。
* AppsFlyer ID、Android ID、IDFA（広告識別子）など、キー型の識別子フィールドは、クエリ結果では常にハッシュ化された値で返されます。
* ソースパネルでは、AppsFlyer IDやAndroid IDなど、キーに分類されるフィールドについて、重複を除いた値を確認することはできません。

<div id="traits-and-limitations" />

## 特性と制限事項

| 特性 | 説明 |
| --- | --- |
| 結果の表示上限 | 1,000行（1ページ100行、最大10ページ） |
| ダウンロード上限 | 直接ダウンロードは100万行、クラウドバケット経由は1,000万行。拡張は担当CSMにお問い合わせください。 |
| クラウドバケットの設定 | ダウンロード前だけでなく、クエリを実行する前に必須 |
| 実行モード | サンプルデータ（デフォルト、ダウンロード不可）と、すべてのデータ（ソース全体、ダウンロード可能） |

<div id="see-also" />

## 関連情報

* <Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-dynamic-query">Data Clean Roomのダイナミッククエリ</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-guide">データコラボレーションプラットフォーム（DCP）ガイド</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-sharing-permissions">データコラボレーションプラットフォーム（DCP）の共有権限</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-a-collaboration#step-4-associate-sources-optional">データコラボレーションプラットフォーム（DCP） ｜ コラボレーションの作成</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">ローデータのフィールド定義</Anchor>

<div data-zendesk-anchors="h_01M56WAZ8VZKYM6TP7AYGKQA52=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01M56WAZ8VQ4D6NHCNJ463ZJE4=%E9%96%8B%E5%A7%8B%E5%89%8D%E3%81%AE%E6%BA%96%E5%82%99 h_01M56WAZ8VPZPM8P1H0DNVTTA6=%E8%87%AA%E7%A4%BE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E5%AE%9F%E8%A1%8C h_01M56WAZ8VQ4NNZEYAX4ZAZCFZ=%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%82%92%E9%96%8B%E3%81%8F h_01M56WAZ8VPG7QEAPSSBG11N11=%E8%87%AA%E7%A4%BE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 h_01M56WAZ8VDWA030BB53YP1TR2=%E6%B3%A8%E6%84%8F h_01M56WAZ8VBVRQV8B7J0TA21ZM=%E6%B3%A8%E6%84%8F-1 h_01M56WAZ8V82DRQ92ZPC3KFZYJ=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E5%AE%9F%E8%A1%8C h_01M56WAZ8VK33RR50SWQYV7KE0=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%86%85%E3%81%A7%E3%83%80%E3%82%A4%E3%83%8A%E3%83%9F%E3%83%83%E3%82%AF%E3%82%AF%E3%82%A8%E3%83%AA%E3%82%92%E9%96%8B%E3%81%8F h_01M56WAZ8WXRM23PDCTA11APA2=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AB%E5%AF%BE%E3%81%99%E3%82%8B%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 h_01M56WAZ8WM0ZHFDKTT7AZ1CG8=%E6%B3%A8%E6%84%8F-2 h_01M56WAZ8W01XKEQDYVZCQ23ZZ=%E9%87%8D%E8%A6%81 h_01M56WAZ8W348ZTS79F23MAP3C=%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E7%A2%BA%E8%AA%8D h_01M56WAZ8WZ23RCK7TYQC2FPZD=%E3%82%AF%E3%82%A8%E3%83%AA%E7%B5%90%E6%9E%9C%E3%81%AE%E7%A2%BA%E8%AA%8D%E3%81%A8%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89 h_01M56WAZ8WK936BRP4F7VHG954=%E6%B3%A8%E6%84%8F-3 h_01M56WAZ8W471Z9B14ZJ3V41VC=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%BF%9D%E8%AD%B7%E3%81%A8%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E5%88%B6%E9%99%90 h_01M56WAZ8WCVFPD8JMHQ39HMEJ=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01M56WAZ8WBY66ZBNHSNGFAJKD=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
