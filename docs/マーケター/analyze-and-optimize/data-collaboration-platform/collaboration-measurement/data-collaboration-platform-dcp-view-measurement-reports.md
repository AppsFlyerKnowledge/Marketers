---
title: データコラボレーションプラットフォーム（DCP） ｜ 計測レポートの確認
metadata:
  keywords:
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Data Clean Room
  created_at: '2025-04-03T14:39:29Z'
  edited_at: '2026-11-18T15:01:49Z'
  id: 34060852331153
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/34060852331153
---
> **概要：** レポートのフィールド、集計レベル、スケジュール、クラウド接続を設定し、計測レポートをカスタマイズします。

データコラボレーションプラットフォーム（DCP）の計測レポートでは、キャンペーンごとのクリック数、インプレッション数、ROASなどの主要指標を確認できます。付与されたアクセス権に応じて、追加の指標やディメンションが含まれる場合もあります。

レポートは、接続済みのクラウドストレージやデータウェアハウスに直接送信されます。あらかじめ定義された形式で受信することも、必要な指標とディメンションを含めてカスタマイズすることもできます。

<div id="what-are-dimensions-and-metrics" />

<Accordion title="ディメンションと指標について">

コラボレーション計測レポートは、個々のレコードをグループ化・結合してデータをまとめる集計レポートです。ユーザー単位のローデータではなく、全体的な傾向や結果を把握できます。

レポートのフィールドは、*ディメンション*と*指標*の2種類に分かれます。それぞれ、さらに*基本フィールド*と*計算フィールド*に分かれます。

<div id="dimensions" />

### ディメンション

ディメンションは、イベント単位のデータをレポートのレコードに集約する際のグループ分けの基準です。たとえば、メディアソースをレポートのディメンションとして選択すると、各行には、そのメディアソースに紐付くすべてのイベントの集計データが表示されます。行数は、メディアソースの数と一致します。

ディメンションを追加すると、グループ分けの粒度が細かくなります。たとえば、イベント日、メディアソース、キャンペーンを選択すると、これらのフィールドの組み合わせごとに1行が作成されます。

<div id="metrics" />

### 指標

指標は、選択したディメンションに基づいてグループ化される数値データです。

たとえば、指標に収益を選択し、ディメンションがメディアソースのみの場合、レポートにはメディアソース別の収益合計が表示されます。

イベント日、メディアソース、キャンペーンなど、複数のディメンションを選択すると、それらのフィールドの組み合わせごとに収益がグループ化されます。

指標を選択する際は、集計関数も選択します。たとえば、収益指標には**SUM**関数を選択します。

<div id="what-are-basic-and-calculated-fields" />

### 基本フィールドと計算フィールドについて

ディメンションと指標には、基本フィールドと計算フィールドがあります。

* **基本フィールド：** ソースやアプリ内イベントのローデータを含むフィールドです。
* **計算フィールド：** 定義した関数を使用し、基本フィールドから値を計算するフィールドです。

</Accordion>

<div id="create-a-predefined-report" />

## 定義済みレポートの作成

定義済みレポートを生成するには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、該当するコラボレーションを選択します。
3. コラボレーションページで、<strong>「レポートを作成」</strong>をクリックします。
4. 表示されたダイアログで、<strong>「レポートを承認」をクリックします。</strong>あらかじめ定義された名前とスケジュールで、接続済みのクラウドサービスにレポートが送信されます。

<div id="create-a-custom-report" />

## カスタムレポートの作成

カスタムレポートを作成するには、次の手順に従います。

<div id="1-open-the-new-report-page" />

<Accordion title="1. 新しいレポートページを開く">

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、該当するコラボレーションを選択します。
3. 計測ダッシュボードで、<Image alt="" src="https://files.readme.io/ed483d2c2b845f1274b3cf84887ea15e0b0384a5f1cf3a5148b1fb8458cd6ec9-34061156892177.png" width="25%" /> <strong>「レポートを作成」</strong>をクリックします。
4. 表示されたダイアログで、<Image alt="" src="https://files.readme.io/317ded6d0dbe6b0acfee8d3b8c7898dbab1c9b7ae621802fa867f2a6069f5d79-34061156893457.png" width="25%" /> <strong>「カスタマイズ」</strong>をクリックします。
5. <strong>「新しいレポート」</strong>ページで、表示されたステップを実行します。

</Accordion>

<div id="2-set-the-report-type" />

<Accordion title="2. レポートの種類の設定">

<strong>「レポートの種類」</strong>ステップで、<Image alt="" src="https://files.readme.io/c94890451d831a5a3f1f12b6f42c1c86de1453c175c40cc450e915f6f1f128ad-34061156898449.png" width="3.47%" /> <strong>「コマースメディア計測」</strong>を選択し、<strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="3-set-the-report-scope" />

<Accordion title="3. レポートの対象範囲の設定">

<strong>「フィルターとデータソース」</strong>ステップで、次の設定を行います。

1. <strong>「レポート名」</strong>ボックスに、レポートの名前を入力します。
   * DCRプラットフォームでレポートを識別しやすい名前を指定してください。
   * **重要：** アカウント内の他のレポートと異なる名前にしてください。同じ名前では<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-creating-attribution-data-reports#set-the-report-destination-and-save-the-report">レポートを保存</Anchor>できません。
   * レポート名の要件：
     * 長さ：2〜80文字
     * 使用できる文字：
       * 英字<strong>（A〜Z、a〜z）</strong>
       * 数字<strong>（0〜9）</strong>。*名前の先頭には使用できません*。
       * ハイフン（-）。*名前の先頭には使用できません*。
     * 使用できない文字：
       * スペース
       * その他すべての記号や特殊文字
2. <strong>「コラボレーション名」</strong>ボックスで、該当するコラボレーションを選択します。
3. <strong>「対象期間」</strong>スライダーで、レポートの対象日数（1〜180日）を設定します。選択した期間内に発生した、アトリビューション済みのコンバージョンイベントのみがレポートに表示されます。対象期間は、レポートの日付から遡って計算します。
4. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="4-set-the-report-dimensions-and-metrics" />

<Accordion title="4. レポートのディメンションと指標の設定">

レポートをカスタマイズする場合は、レポートの[ディメンションと指標](#what-are-dimensions-and-metrics)を選択できます。レポートのフィールド一覧は、この記事の[レポートのスキーマ](#レポートのスキーマ)を参照してください。

レポートのディメンションと指標を設定するには、次の手順に従います。

1. <strong>「構造」</strong>ステップの<strong>「ソースのディメンション」</strong>リストから、レポートに含めるフィールドを選択します。
2. [計算フィールド](#基本フィールドと計算フィールドについて)を作成する場合は、<strong>「+ 計算フィールド」</strong>をクリックします。この記事の[計算フィールドの作成](#計算フィールドの作成)を参照してください。
3. フィールドは、ディメンションまたは指標としてレポートに含められます。
   * ディメンションとして含めるには、<strong>「ディメンションとして設定」</strong>をクリックします。
   * 指標として含めるには、<strong>「指標として設定」</strong>をクリックします。
4. 指標として設定する場合は、集計関数を選択します。
   * **合計：** レポートのレコードにまとめられた、イベント単位の値の合計です。たとえば、収益指標は、そのレコードにグループ化されたすべてのイベントの`sku_revenue`を合計した値です。
   * **件数：** レポートのレコードにまとめられた、イベント単位の値の件数です。たとえば、コンバージョン指標は、そのグループ化されたレコードに含まれるすべてのコンバージョンの件数です。
   * **ユニーク件数**：レポートのレコードにグループ化されたイベントの、特定のフィールドの値を重複を除いて数えた件数です。たとえば、`sku`のユニーク件数を指標に選択し、グループ化されたレコードに4種類のSKUを含む10件のイベントがある場合、指標の値は**4**です。
5. フィールドの表示名を変更するには、フィールドにカーソルを合わせ、<strong>「表示名を編集」</strong>をクリックします。

<div id="create-calculated-field" />

#### 計算フィールドの作成

計算フィールドには、指定した関数を使用して基本値から計算した値が含まれます。

計算フィールドを作成または編集するには、次の操作を行います。

1. 計算フィールドを作成または編集するには、次のいずれかの操作を行います。
   * **作成**：<strong>「+ 計算フィールド」</strong>をクリックします。
   * **編集**：計算フィールドにカーソルを合わせ、アクションメニュー → 「計算フィールドを編集」をクリックします。
2. **編集**または<strong>「新しい計算フィールド」</strong>ダイアログで、次の操作を行います。
   1. <span class="af-ol-a"></span> <strong>「フィールド」</strong>ボックスにフィールド名を入力します。
   2. <strong>「関数を設定」</strong>リストで、新しい値の計算に使用する関数を選択します。
3. 次の表に従って関数を設定します。

| **関数** | **説明** | **計算例** | **例の説明** |
| --- | --- | --- | --- |
| `ADD` | 2つの数値の合計 | `Clicks + Impressions` | 接触回数の合計（クリック数 + 広告インプレッション数）。 |
| `ARRAY SIZE` | JSON文字列配列を、その要素数に変換します。 | `ARRAY_SIZE(Products_Clicked)` | キャンペーンでユーザーがクリックした商品の数（JSONから取得）。 |
| `CASE WHEN` | 最初に条件を満たした値を返します。該当しない場合はELSEの値を返します。 | `CASE WHEN Conversions > 0 THEN 'Successful' ELSE 'Failed' END` | コンバージョンに基づいてキャンペーンのパフォーマンスを分類します。 |
| `CONCAT` | 2つの文字列の連結 | `CONCAT(Campaign_Name, ' - ', Region)` | レポート用にキャンペーン名と地域を結合します。 |
| `CONST` | パラメータの値を返します。 | `CONST('Marketing Budget Cap: $5000')` | 予算の参照用に定数を返します。 |
| `DATETIME DIFF` | `start`と`end`の間の期間を、選択した単位で返します。 | `DATETIME_DIFF(End_Date, Start_Date, 'day')` | キャンペーンの期間を日数で計算します。 |
| `MAX` | 2つの数値のうち大きい方の値 | `MAX(Click_Through_Rate, Conversion_Rate)` | CTRとコンバージョン率のうち、大きい方の値を取得します。 |
| `MIN` | 2つの数値のうち小さい方の値 | `MIN(Budget_Remaining, Daily_Spend_Limit)` | 支出が1日の予算を超えないようにします。 |
| `MULTIPLY` | 2つの数値の乗算 | `Conversions * Avg_Order_Value` | コンバージョンからの総収益を計算します。 |
| `REGEX EXTRACT` | 正規表現に一致する最初のグループを抽出します。 | `REGEX_EXTRACT(Ad_Text, 'PromoCode: (\\w+)')` | 正規表現を使用して広告文からプロモーションコードを抽出します。 |
| `SUBSTRING` | 文字列のインデックス`start`から`end`までの部分文字列 | `SUBSTRING(Campaign_ID, 0, 5)` | キャンペーンIDの先頭5文字を抽出します。 |
| `SUBTRACT` | 2つの数値の減算 | `Budget_Allocated - Budget_Spent` | キャンペーンの予算残額を計算します。 |


</Accordion>

<div id="5-manage-dimension-priority" />

<Accordion title="5. ディメンションの優先順位の管理">

ユーザー単位のイベントが極めて少ないディメンショングループは、データプライバシー規制に抵触する可能性があります。

この問題に対応するため、**DCRは小さなグループを大きなグループに統合**します。その際、最も詳細なディメンションを除去します。

デフォルトでは、<strong>「レポートのディメンション」</strong>リストの下にあるものから順に除去します。この順序は変更できます。再グループ化の優先順位を調整して、特に重要なディメンションを残すことができます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-creating-attribution-data-reports#ディメンションでのグループ化とプライバシー保護再グループ化">再グループ化の例</Anchor>を参照してください。

**ディメンションの優先順位を変更するには、次の手順に従います。**

1. <strong>「ディメンションの優先順位を管理」</strong>ステップで、<strong>「ディメンションの優先順位を管理」</strong>をクリックします。
2. ディメンションをドラッグして、順序を並べ替えます。
   * リストの先頭にある**最優先**のディメンションは、再グループ化が必要な場合に最後に除去されます。
3. ［任意］カスタムソースのディメンションに再グループ化を適用するには、次の手順に従います。
   1. <span class="af-ol-a"></span> <strong>「詳細オプションで再グループ化を調整」</strong>をクリックします。
   2. 再グループ化を適用するカスタムソースのディメンションを選択します。
   3. 選択したディメンションが、<strong>「ディメンションの優先順位を管理」</strong>リストに追加されます。
      * デフォルトでは、リストの末尾に、再グループ化における**優先順位が最も低い**ディメンションとして追加されます。上記の手順で、アトリビューションデータのディメンションと同様に順序を変更できます。
4. <strong>「次へ」</strong>をクリックして変更を保存します。
   * メイン画面の<strong>「レポートのディメンション」</strong>リストの表示順は変わりませんが、変更後の優先順位は保存されています。（選択内容を確認・編集するには、<strong>「ディメンションの優先順位を管理」</strong>ボタンを再度クリックします。）

</Accordion>

<div id="6-set-the-report-schedule-and-destination" />

<Accordion title="6. レポートのスケジュールと出力先の設定">

DCPは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">AppsFlyer Data Locker</Anchor>を使用して、選択したクラウドサービスにレポートを配信します。そのため、レポートの出力先を指定する際は、Data Lockerの接続を選択または作成します。

**レポートのスケジュールと出力先を設定するには、次の手順に従います。**

1. <strong>「設定」</strong>ステップの<strong>「スケジュール」</strong>セクションで、レポートの配信スケジュール（日次、週次、月次）を選択します。
2. 選択した頻度に応じて、配信時刻、曜日、または月を選択します。
3. <strong>「出力先」</strong>セクションで、AppsFlyerアカウント内のData Locker接続の一覧から選択します。
   * アカウントに接続が設定されていない場合：
     * ブラウザーの新しいタブに、AppsFlyer Data Lockerページが開きます。
     * <strong>「新しい接続」</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って接続を作成します。
   * 既存の接続があっても新しい接続を使用する場合は、<strong>「+ Data Lockerで新しい接続を作成」</strong>をクリックします。
     * ブラウザーの新しいタブに、AppsFlyer Data Lockerページが開きます。
     * <strong>「新しい接続」</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って接続を作成します。
     * 接続を作成したら、ブラウザーのDCPタブに戻り、Data Locker接続の一覧から新しい接続を選択します。
4. APIでレポートのステータス通知を受け取るには、<strong>「レポートのステータス通知」</strong>をオンにし、APIエンドポイントのボックスにAPIのURLを入力します。
5. <strong>「保存」</strong>をクリックして、レポートを保存します。
6. 新しいレポートが<strong>「レポート」</strong>タブに表示されます。

</Accordion>

<div id="report-scheme" />

## レポートのスキーマ

レポートには、計算フィールドとアトリビューションフィールドに分類される、次のディメンションと指標が含まれます。

<div id="calculated-fields" />

<Accordion title="計算フィールド">

| **フィールド** | **説明** |
| --- | --- |
| `clicks` | 広告のクリック総数。 |
| `ctr` | クリック率（クリック数をインプレッション数で割った値）。 |
| `event_date` | イベントが発生した日付。 |
| `impressions` | 広告が表示された回数。 |
| `total_revenue` | すべてのイベントから発生した総収益。 |
|  |  |

</Accordion>

<div id="attribution-fields" />

<Accordion title="アトリビューションフィールド">

| **フィールド** | **説明** |
| --- | --- |
| `ad_id` | 広告の一意の識別子。 |
| `ad_name` | 広告名。 |
| `ad_type` | 広告の種類（バナー、動画など）。 |
| `adset_id` | 広告セットの一意の識別子。 |
| `adset_name` | 広告セット名。 |
| `advertising_id` | ユーザーがリセットできるデバイスID（GAIDなど）。 |
| `android_id` | Androidデバイスの永続的なID。 |
| `app_id` | アプリの一意の識別子。 |
| `app_name` | アプリ名。 |
| `app_version` | アプリのバージョン。 |
| `appsflyer_id` | AppsFlyerが割り当てる一意のID。 |
| `campaign_id` | キャンペーンの一意の識別子。 |
| `campaign_name` | キャンペーン名。 |
| `channel` | メディアソースのチャネル（YouTubeなど）。 |
| `city` | IPアドレスの位置情報に基づく、ユーザーの市区町村。 |
| `country_code` | ISO 3166-1 alpha-2形式の国コード（US、GBなど）。 |
| `cuid` | 顧客またはユーザーの一意の識別子。 |
| `device_category` | デバイスの種類（スマートフォン、タブレットなど）。 |
| `event_name` | イベント名（install、purchaseなど）。 |
| `event_revenue` | イベントから発生した収益。 |
| `idfa` | ユーザーがリセットできるiOSの広告ID。 |
| `idfv` | iOSが割り当てるベンダーID。 |
| `platform` | プラットフォーム（iOS、Androidなど）。 |
| `region` | IPアドレスの位置情報に基づく、ユーザーの地域。 |
| `sku_revenue` | 特定のSKUに関連する収益。 |
| `state` | IPアドレスの位置情報に基づく、ユーザーの州・都道府県。 |

</Accordion>

<div id="scheme-fields" />

<Accordion title="スキーマのフィールド">

| **フィールド** | **説明** | **オンサイトでの利用可否** | **オフサイトでの利用可否** |
| --- | --- | --- | --- |
| conversions | コンバージョン数 | TRUE | FALSE |
| Count\_AFID | ユニークユーザーの総数 | TRUE | TRUE |

</Accordion>

<div data-zendesk-anchors="h_01JQY1FA02JN6VR67HJ5118SFF=what-are-dimensions-and-metrics dimensions=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3 h_01JR5NBE6NQ22QCFZG9XRVGM45=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3 metrics=%E6%8C%87%E6%A8%99 h_01JR5NC59TQ45QPWP7JG6BQKXX=%E6%8C%87%E6%A8%99 what-are-basic-and-calculated-fields=%E5%9F%BA%E6%9C%AC%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%A8%E8%A8%88%E7%AE%97%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01JQY33FZ2H59YZVVXBN9J61RE=%E5%9F%BA%E6%9C%AC%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%A8%E8%A8%88%E7%AE%97%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 create-a-predefined-report=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01JQY1FA03AXH588Z5C9HCJHMS=%E5%AE%9A%E7%BE%A9%E6%B8%88%E3%81%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 create-a-custom-report=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01JQY1FA038V0V1PKBF1CC0B5J=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01JQY1FA035K7VWX4BDC796SVT=1-open-the-new-report-page h_01JQY1FA03Z0W8N8PFVGEC3HRM=2-set-the-report-type h_01JQY1FA03CWP0GSJY46CEJRJY=3-set-the-report-scope h_01JQY1FA03WA8NNB4RT1VBK0F5=4-set-the-report-dimensions-and-metrics create-calculated-field=%E8%A8%88%E7%AE%97%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E4%BD%9C%E6%88%90 h_01JQY1FA03PA40NCTZXHWGQ86C=%E8%A8%88%E7%AE%97%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E4%BD%9C%E6%88%90 h_01JQY1FA03TMN4N7V3F83EK4EY=5-manage-dimension-priority h_01JQY1FA03PRSGHSKNTKNV4NH3=6-set-the-report-schedule-and-destination report-scheme=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E h_01JQY1FA03S41J7TR5HAF6G8PW=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E h_01JQY1FA0494AK29M0R7ZRJ4DT=calculated-fields h_01JQY1FA0486WK4GHV5G3TZ77V=attribution-fields h_01JQY1FA04DTN2C6A541J25RZJ=scheme-fields" />
