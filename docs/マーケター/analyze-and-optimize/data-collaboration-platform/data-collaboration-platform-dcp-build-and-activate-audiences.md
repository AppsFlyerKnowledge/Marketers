---
title: Data Collaboration Platform（DCP） ｜ オーディエンスの作成と広告配信への活用
metadata:
  keywords:
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2024-04-25T12:55:13Z'
  edited_at: '2026-11-18T15:03:11Z'
  id: 24522739719057
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/24522739719057
---
> **概要：** DCPのコラボレーションで共有データを使って価値の高いオーディエンスを作成し、メディアパートナーのサイトやクラウドサービスで活用して、キャンペーンの効果を最大化します。

<div id="about-dcp-audiences" />

## DCPのオーディエンスについて

DCPのコラボレーションでは、データセットを組み合わせて、情報を拡充したオーディエンスセグメントを作成し、特定の消費者層にアプローチできます。データソースの所有者が定めた権限に応じて、一方の連携相手のデータ、または双方のデータセットに共通するユーザーを基に、オーディエンスを作成できます。作成したオーディエンスは、広告配信に活用するためにメディアパートナーへ送信するか、クラウドストレージのバケットへ送信できます。

<div id="build-an-audience" />

## オーディエンスの作成

以下のツールを使用して、オーディエンスを作成できます。

* [ビジュアルオーディエンスビルダー](/docs/data-collaboration-platform-dcp-build-and-activate-audiences#visual-audience-builder)：専門的な技術知識やSQLのスキルがなくても、使いやすい画面でオーディエンスセグメントを作成できるツールです。グラフィカルな画面を操作して、詳細なセグメント分けを行えます。
* [SQLオーディエンスビルダー](#sql-audience-builder)（SQLの専門知識が必要）：SQLクエリを使って、制限なくデータを検索できます。 SQLの専門知識が必要です。

<div id="ai-audience-builder" />

<div id="supported-sources-and-transactional-data" />

<div id="summary-panel" />

<div id="example-prompts" />

<div id="note" />

<div id="key-features" />

#### 主な機能

| ビジュアルオーディエンスビルダー | SQLオーディエンスビルダー |
| --- | --- |
| <span id="supports-using-one-source-from-each-collaborating-party"></span>双方から1つずつのソースを使用する方法と、一方から複数のソースを使用する方法に対応 | 双方から複数のソースを使用可能 |
| <span id="supports-using-overlapping-data-only"></span>双方から1つずつのソースを使用する場合は、重複するデータのみを使用可能 | すべてのデータへのクエリに対応 |
| <span id="supports-retrieving-values-within-the-selected-attribute-range"></span>選択した属性の範囲内の値の取得に対応 | 属性の範囲を超える値へのクエリに対応 |

データセット間のマッチ率を高めるため、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-source-data-for-ingestion">ソースデータの準備方法</Anchor>をご確認ください。

<div id="visual-audience-builder" />

<Accordion title="ビジュアルオーディエンスビルダー">

**以下の手順で、ビジュアルオーディエンスビルダーを使用してオーディエンスを作成します。**

<div id="note-1" />

> 📘 **注意**
>
> オーディエンスを作成するための<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-sharing-permissions">権限</Anchor>として、「オーディエンスの作成」が付与されていることを確認してください。

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。

   <Image align="center" alt="Click Data Clean Room.png" src="https://files.readme.io/2dc54e035b17aafa17b7eb4c526643284aa7979919f8caa0add13b7e6ae19e0c-41945704690065.png" width="245px" />
2. **コラボレーション**タブで、対象のコラボレーションをクリックします。

   <Image align="center" alt="Click the relevant collaboration.png" src="https://files.readme.io/6a23e891cad8929b084759a83773943905fda8d6d0ef262ac6d8f0c3475eb062-32455804434449.png" width="947px" />
3. コラボレーション内で、**新規オーディエンス** > **ビジュアルオーディエンスビルダー**をクリックします。  
   **注意：** オーディエンスを作成するには、少なくとも1つのソースを関連付けておく必要があります。

   <Image align="center" alt="New Aud Visual audience builder.png" src="https://files.readme.io/31458edec870140b9c4eb0805aef0175ca5f3c698b6faa380f979398046eb58b-32455804445201.png" width="355px" />
4. 以下の**オーディエンスビルダー**の設定手順に進みます。

<div id="step-1-details-and-sources" />

#### ステップ1：詳細とソース

一方の連携相手のデータだけを使用するか、双方から1つずつのソースを組み合わせたデータソースを使用して、オーディエンスを作成できます。

<Image align="center" alt="New aud.png" src="https://files.readme.io/c110dcda7524ddcb4ce255ac5eb1f33ffec61103219e35f54f1d5687135cf915-35683488156433.png" />

1. **オーディエンス名：** コラボレーションで使用するオーディエンスに名前を付けます。
2. **ソースの選択：** ドロップダウンリストからソースを選択します。
   * 一方のデータのみを使用する場合：自社または連携相手のソースを選択します。
   * 双方のデータを使用する場合：自社と連携相手のソースを、それぞれ1つずつ選択します。

     <div id="note-2" />

     > 📘 **注意**
     >
     > * 双方のソースに共通するユーザーがいる場合、右側のパネルに重複の概要が表示され、両方に含まれるユーザーの推定数を確認できます。
     > * トランザクションデータのソースは、ソースのドロップダウンに表示されません。以下の[トランザクションデータのソースの扱い](#トランザクションデータのソースの扱い)をご覧ください。

3. **データの組み合わせ方法：** オーディエンスの作成に使用するデータを選択します。
   * **共通するユーザー**：自社と連携相手の両方のソースに含まれるユーザーのみを対象にします。
   * **自社のソースにのみ含まれるユーザー**：自社のソースに固有のユーザーのみを対象にします。連携相手のソースにも含まれるユーザーは、すべて除外します。
   * **連携相手のソースにのみ含まれるユーザー**：連携相手が関連付けたソースに固有のユーザーのみを対象にします。自社のソースにも含まれるユーザーは、すべて除外します。  

     **注意：** すべての選択肢を利用できるのは、ソースの権限で「**オーディエンスの作成**」 > 「**すべてのデータを利用可能** - **全体データセット**」を有効にしている場合のみです。<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#共有権限">ソースの権限の詳細</Anchor>  

     <Image align="center" alt="can use all data permision enabled w arrow.png" src="https://files.readme.io/6f386c2383c75bf42da6cfdc4d662be0fdf7d623588480825e4a70f453d1f94c-46848627186065.png" width="1556px" />
4. 「**次へ**」をクリックします。

<div id="step-2-define-the-audience" />

#### ステップ2：オーディエンスの定義

データソースを選択したら、オーディエンスに含める属性と値を指定します。

1. 「**列を選択**」をクリックして、ソースの属性一覧を表示します。
2. 属性、演算子、属性の値を選択します。
   * **数値・日付の属性**は、以下の演算子で絞り込めます。  
     等しい、等しくない、より大きい、より小さい、以上、  
     以下、範囲内、過去「X」日間（当日を含めることも可能）
   * **テキストの属性**は、以下の演算子で絞り込めます。  
     等しい、等しくない

     <div id="note-3" />

     > 📘 **注意**
     >
     > * 属性を選択しない場合、デフォルトではすべての属性が含まれます。
     > * 属性の値を選択すると、オーディエンスの規模が調整されます。

3. ［任意］「**+ 条件**」をクリックして、別の属性とその値を追加します。  
   必要に応じて繰り返します。
4. 「**次へ**」をクリックします。
5. 次の[オーディエンスの送信](#広告配信への活用に向けたオーディエンスの送信)に進み、広告配信に活用します。

<Image align="center" alt="Definetheaudience.png" src="https://files.readme.io/70c93dbb737563f7b62e8a8ba111e7d5e7e1a0fa2697a2be69d5caa579bbf3dc-34588602544017.png" width="75.57%" />

<div id="summary-right-side-preview-pane" />

#### 概要（右側のプレビューパネル）

オーディエンスの定義中は、概要パネルがリアルタイムで更新されます。選択したデータソースに含まれる識別子と、その重複に基づいて、広告配信に活用できる**ユニークユーザー数の推定範囲**が表示されます。  
広告配信に使用される識別子は、メディアパートナーが実行時に選ぶ識別子によって決まります。このため、オーディエンスの規模は単一の数値ではなく、範囲で表示されます。

**ソースの行数とユニークユーザー数**

ソースデータには、1ユーザーあたり複数の行が含まれる場合があります。  
例えば、以下の理由で同じ人物が複数回登場することがあります。

* 複数のイベント
* 複数のデバイス
* 複数の識別子（例：CUID、メールアドレス、電話番号）

  DCPのオーディエンス規模の推定は、常にユニークユーザー数に基づき、元の行数は基準にしません。

**識別子とユーザー数の推定範囲**

1つのソースには、同じユーザーの複数の識別子（例：CUIDとハッシュ化メールアドレス）が含まれる場合があります。パートナーによって対応する識別子が異なり、広告配信への活用時にどれが使用されるかをDCPでは予測できないためです。

DCPでは、オーディエンス規模を最小値から最大値の範囲で推定します。

* **最小値：** 識別子間で、可能な限り多くのユーザーが重複していると仮定した値
* **最大値：** それぞれの識別子が異なるユーザーを表すと仮定した値

実際に広告配信に活用されるオーディエンスの規模は、パートナーの機能と識別子のマッチングに応じて、この範囲内の値になります。

**概要パネルの見方：**

**総ユーザー数**  
重複を考慮する前の、選択したすべてのソースで利用可能なユニークユーザー数の最大値です。

**ソースの寄与**  
各ソースが提供するユニークユーザーの数と、他のソースとの重複を示します。

**推定データプール**  
ソース間に共通するユニークユーザーの推定数を、以下の形式で示します。

* ユーザー数の範囲
* 自社のソースが提供するユーザー数に対する割合

このプールによって、共同で広告配信に活用できるオーディエンスの最大規模が決まります。

**推定オーディエンス規模**  
オーディエンスの定義に一致し、広告配信に活用できると見込まれるユニークユーザー数の範囲を示します。この範囲は、以下を考慮しています。

* 識別子の重複
* 該当する場合は、ソース間のユーザーの重複
* フィルター、ソース、ルールの変更に応じた動的な調整

<Image align="center" alt="image (20).png" src="https://files.readme.io/0ba94f26978e2d3f984bd0c8c2fa8e60159420f5765cff358cdd80d6f05e271c-43432443225489.png" />

<div id="note-4" />

> 📘 **注意**
>
> メディアパートナーごとのマッチ率の違いにより、パートナー側で実際に活用できるオーディエンスは、送信したものより小さくなる場合があります。

<div id="working-with-transactional-data-sources" />

#### トランザクションデータのソースの扱い

購入、注文、イベントなど、1ユーザーにつき複数レコードがあるトランザクションデータのソースは、ビジュアルオーディエンスビルダーで直接使用できません。集計せずに使用すると、オーディエンスのカウントが不正確になったり、規模が過大になったり、想定外のセグメント分けになる可能性があるためです。

オーディエンス作成にトランザクションデータを使用するには、まずデータビューツールで、ユーザー単位のデータセットに集計する必要があります。**集計するには：**

1. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-customized-data-views">**データビュー**</Anchor>ツールを開き、トランザクションデータのソースからデータビューを作成します。
2. Count、Sum、Averageなどの集計関数を適用し、1ユーザーにつき1行にまとめます。
3. 集計したデータビューをコラボレーションに関連付けます。
4. オーディエンスビルダーで、集計済みのデータビューをソースに使用します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-customized-data-views#transactional-data-sources">データビューでトランザクションデータを集計する方法</Anchor>

</Accordion>

<div id="sql-audience-builder" />

<Accordion title="SQLオーディエンスビルダー">

**以下の手順で、SQLオーディエンスビルダーを使用してオーディエンスを作成します。**

<div id="note-5" />

> 📘 **注意**
>
> オーディエンスを作成するための権限として、「<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#grant-permissions-for-your-source">オーディエンスの作成</Anchor>」が付与されていることを確認してください。

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。

   <Image align="center" alt="Click Data Clean Room.png" src="https://files.readme.io/2dc54e035b17aafa17b7eb4c526643284aa7979919f8caa0add13b7e6ae19e0c-41945704690065.png" width="40.57%" />
2. **コラボレーション**タブで、対象のコラボレーションをクリックします。

   <Image align="center" alt="Click the relevant collaboration.png" src="https://files.readme.io/6a23e891cad8929b084759a83773943905fda8d6d0ef262ac6d8f0c3475eb062-32455804434449.png" width="947px" />
3. コラボレーション内で、**新規オーディエンス** > **SQLオーディエンスビルダー**をクリックします。

   <Image align="center" alt="New Aud SQL audience builder.png" src="https://files.readme.io/e955bdd8a90a92dff5bb695cd64621860e79413f42ac8a8efaefc3cb80d061a5-32455799682193.png" width="355px" />
4. **オーディエンスビルダー**の設定手順に進みます。

<div id="set-details" />

#### 詳細の設定

オーディエンス名を設定し、「**次へ**」をクリックします。

<div id="build-query" />

#### クエリの作成

1. エディターをクリックして、[SQLビルダー](#sql-audience-builder)を開きます。
2. SQLクエリを記述して、オーディエンスを作成します。結合したソース、または一方のソースのみを使用できます。

<div id="note-6" />

> 📘 **注意**
>
> クエリにトランザクションデータのソースが含まれる場合、オーディエンス作成に使用する前に1ユーザーにつき1行に集約するため、COUNT、SUM、AVG、MIN、MAXなどの集計処理を含める必要があります。トランザクションデータを集計せずに使用するクエリには対応していません。以下の[対応するクエリと非対応のクエリのパターン](#sqlクエリでのトランザクションデータの扱い)をご覧ください。

3. 「**テスト**」をクリックし、クエリ文の下に表示される結果（オーディエンスのサンプル）を確認します。
4. 「**続行**」、「**次へ**」をクリックして**オーディエンスビルダー**の次の手順に進みます。または、「**下書きとして保存**」を選択して後で再開できます。
5. [オーディエンスの送信](#広告配信への活用に向けたオーディエンスの送信)に進みます。

<div id="the-sql-audience-builder" />

#### SQLオーディエンスビルダー

SQLビルダーでデータにクエリを実行し、オーディエンスを作成します。ビルダーの各セクションは、以下のとおりです。

| セクション | 説明 |
| --- | --- |
| <span id="left-pane"></span>左側のパネル | オーディエンスの作成に使用できるすべてのソースを表示します。自社のソースと、共有されたソースが含まれる場合があります。閲覧できるのは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#grant-permissions-for-your-source">**オーディエンスの作成**</Anchor>権限を持つソースのみです。<br /><br />ソースを選択すると展開され、対応する列が表示されます。 |
| <span id="topmiddle-section-text-editor"></span>中央上部（クエリエディター） | SQL文を記述するためのクエリエディターです。 |
| <span id="bottommiddle-section-context-panel"></span>中央下部（詳細情報パネル） | 左側のパネルで選択した項目に応じて、以下の詳細が動的に表示されます。<ul><li>**ソースを選択した場合：** 列名（フィールド名）と、対応するタイプ（タイプ）が表示されます。</li><li>**列を選択した場合：** 列の値（重複を除いた値）と、各値の行数（件数）が表示されます。</li><li>**クエリの実行後：** クエリ結果のサンプルが表示されます。<br />**注意：** プライバシー保護のため、メールアドレスやIDなどのハッシュ化された値は、結果のテーブルに表示されません。これらの値には「制限あり」と表示されます。</li></ul> |
| <span id="right-pane"></span>右側のパネル | 選択した項目に応じて、以下の詳細が動的に表示されます。<ul><li>**ソースを選択した場合：** そのソースに付与された権限が表示されます。</li><li>**SQLクエリの記述中：**<ul><li>ページ右上に、クエリの有効性を示すステータスが表示されます。以下のいずれかのステータスになります。</li><li>**実行可能：** 問題が見つからない状態です。クエリをテストし、次の手順に進めます。</li><li>**構文エラー：** 構文のエラーが検出され、解決方法が表示されます。</li><li>**権限エラー：** 必要な権限が不足している状態です。ツールチップで、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#view-permissions-for-collaborator%E2%80%99s-source">ソースに付与されているアクセス権</Anchor>の詳細を確認できます。</li><li>ページ右上に「**テスト**」ボタンが表示されます。クエリを記述したら、意図したオーディエンスが正しく得られるかを確認するため、必ずテストしてください。<br />「**テスト**」をクリックし、クエリをテストして結果を確認します。</li></ul></li></ul> |

<div id="transactional-data-in-sql-queries" />

#### SQLクエリでのトランザクションデータの扱い

SQLビルダーでトランザクションデータのソースを扱う場合、以下のクエリのパターンが適用されます。

**対応するクエリのパターン**

| パターン | 説明 |
| --- | --- |
| <span id="single-transactional-source-with-aggregation"></span>集計を行う単一のトランザクションソース | トランザクションデータのソースを、1ユーザーにつき1行に集計するクエリ。例えば、購入レコードを集計して、ユーザーごとの総購入回数を算出します。 |
| <span id="transactional-source-joined-to-a-profileuserlevel-source"></span>トランザクションソースと、プロフィール・ユーザー単位のソースの結合 | トランザクション側を先に集計したうえで結合する場合は使用できます。例えば、購入履歴をユーザー別に集計し、その結果を顧客プロフィールのデータセットと結合します。 |
| <span id="aggregated-transactional-output-in-downstream-joins"></span>集計したトランザクションデータの、後続の結合での利用 | ユーザー単位に集計した結果は、後続の結合やオーディエンス作成の処理で使用できます。プロフィール単位のデータセットと同様に扱われます。 |

**非対応のクエリのパターン**

| パターン | 説明 |
| --- | --- |
| <span id="transactional-source-joined-directly-to-another-transactional-source"></span>トランザクションソース同士の直接結合 | 購入データと注文データを結合するなど、2つのトランザクションデータセットの直接結合には対応していません。レコード数の増大、誤ったオーディエンス結果、トランザクションデータの膨張を招くため、実行前にブロックされます。 |
| <span id="nonaggregated-transactional-query"></span>集計しないトランザクションクエリ | トランザクションレコードを集計せず、直接使用するクエリには対応していません。 |

</Accordion>

<div id="send-an-audience-for-activation" />

## 広告配信への活用に向けたオーディエンスの送信

オーディエンスを作成したら、成果につながる送信先で活用します。キャンペーンのターゲティング用のメディアパートナーや、後続の処理用のクラウドストレージのバケットを送信先に選択します。DCPは、最新のソースデータと<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#共有権限">権限</Anchor>に基づいて、オーディエンスを日次で更新・送信します。

* [**オーディエンスをメディアパートナーに接続**](#connect-an-audience-to-media-partners)：Meta Ads、Google Adsなど、さまざまなメディアパートナーのプラットフォームに対応しています。有料キャンペーン、リマーケティング、類似オーディエンスの拡張を行う場合は、メディアパートナーに接続します。
* [**オーディエンスをクラウドストレージに出力**](#export-to-cloud-storage)：BIモデル、CDP、社内のデータ拡充処理などでファイルを使用する場合は、クラウドストレージに接続します。

<div id="note-7" />

> 📘 **注意**
>
> * オーディエンスは、ユーザーIDのリストとして、広告配信への活用先に送信されます。このリストは継続的に更新され、選択した送信先へ日次で送信されます。
> * ソースデータが更新されるたびに、オーディエンスが自動更新され、選択した送信先へ送られます。

<div id="connect-an-audience-to-media-partners" />

<Accordion title="オーディエンスのメディアパートナーへの接続">

Meta Adsや<Anchor target="_blank" href="https://support.google.com/google-ads/answer/10010286?hl=en">Google Ads</Anchor>など、利用するメディアパートナーのプラットフォームに、オーディエンスを直接送信して広告配信に活用できます。ユーザーIDのCSVが転送され、パートナーが必要とする場合は自動的にハッシュ化されます。

<div id="note-8" />

> 📘 **注意**
>
> * 連携相手のソースデータでオーディエンスを作成する場合、選択できる活用先は、その相手が付与した<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-sharing-permissions">権限</Anchor>によって決まります。そのソースに対して連携相手が許可した配信先パートナーのみを選択できます。
> * 連携相手からオーディエンスの公開・出力権限を付与されていない場合でも、広告配信への活用をリクエストできます。この場合、リクエストが連携相手に送られ、相手側で処理を行います。

**オーディエンスをメディアパートナーに接続するには：**

1. オーディエンスビルダーで、「**オーディエンスをメディアパートナーに接続**」を有効にします。  

   <Image align="center" alt="Connect audience to media partners.png" src="https://files.readme.io/d1e6558183eed8f239f1d61efd81cd71db7a2c7f6acfdef7e1c029dea51af172-37184169230097.png" />
2. 「**+ パートナー接続**」をクリックします。
3. パートナー接続をまだ設定していない場合は、新しく作成します。
   1. 「**+ 接続を追加**」をクリックします。
   2. 対象のメディアパートナー（Meta Ads、Google Ads、Pinterest、TikTok、DV360、The Trade Desk）を選択します。
   3. 接続名を入力します。
   4. 「**[partner name]でログイン**」をクリックします。パートナーのログインページが開きます。オーディエンスを受信するアカウントを選択します。ダイアログ画面に戻ります。
   5. 「**アカウントIDを選択**」をクリックし、該当するアカウントIDを選択します。
   6. 「**保存**」をクリックします。
4. 「**保存して送信**」をクリックします。

<Image align="center" alt="image (21).png" src="https://files.readme.io/bb7785936d3e79e18adffe31ca8121b5c0a65392508ef0aea76c7dc75e9ce9eb-43432561109777.png" />

</Accordion>

<div id="export-to-cloud-storage" />

<Accordion title="クラウドストレージへの出力">

オーディエンスをクラウドストレージのバケットに直接送信します。オーディエンスが更新されるたびに、DCPが最新バージョンを選択した送信先に自動出力します。いつでもCSVファイルとしてダウンロードすることもできます。

<div id="note-9" />

> 📘 **注意**
>
> 出力前に、クラウドストレージのバケットが設定済みで、DCPに接続されていることを確認してください。手順は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">クラウドサービスの設定</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections">接続の追加</Anchor>をご覧ください。

**オーディエンスをクラウドストレージに出力するには：**

1. オーディエンスビルダーで、「**クラウドストレージに出力**」を有効にします。
2. **クラウドストレージ接続**のドロップダウンから、既存の接続を選択します。
   * 接続がまだない場合は、「**+ 新規クラウド接続**」をクリックします。 DCPを離れることなく、このページ内で接続ダイアログが開きます。設定を完了し、「**保存**」をクリックします。新しい接続が自動選択されます。
3. 「**保存して送信**」をクリックします。

</Accordion>

<div id="manage-audiences" />

## オーディエンスの管理

コラボレーションに関連付けたオーディエンスを閲覧・管理します。

<div id="access-audience-management" />

<Accordion title="オーディエンス管理へのアクセス">

**コラボレーションに関連付けたオーディエンスを閲覧・管理するには：**

1. DCPで**コラボレーション**タブを開き、対象のコラボレーションをクリックします。
2. **オーディエンス**セクションをクリックします。  
   <Image align="center" alt="Audiences section new UI.png" src="https://files.readme.io/8f8170d6848da0158c7db76938bdb4fa64cb3a9702218fe549e6b6e859d64140-small-43777994824977.png" width="2836px" />

**このページでは、以下を行えます。**

* **オーディエンスの検索：** ソース名またはオーディエンス名で検索します。
* **オーディエンスの並べ替え：** 列見出しをクリックして並べ替えます。
* **オーディエンスの詳細の表示：** 連携相手の名前、重複ユーザーの統計、[オーディエンスのステータス](#view-audience-statuses)、広告配信への活用先などを確認します。
* **その他の操作：** オーディエンスカードの3点メニューをクリックすると、以下の操作が表示されます。
  * [**編集：**](#edit-the-audience-activation-destination)広告配信への活用先を変更します。
  * **複製：** オーディエンスの独立したコピーを作成します。
    * ソースとデータの組み合わせ方法は引き継がれ、変更できません。フィルターと活用先も入力済みの状態で引き継がれますが、自由に編集できます。
    * SQLオーディエンスビルダーで作成したオーディエンスと、ステータスが「無効」のオーディエンスでは、複製は利用できません。
  * **履歴の表示：** オーディエンスの活用履歴を確認します。接続や活用時のステータスなどの詳細が表示されます。
  * [**削除：**](#delete-an-audience)オーディエンスを削除します。
  * **オーディエンスを一時停止：** データソースの変更時に、オーディエンスが更新・再送信されるのを防ぎます。

</Accordion>

<div id="edit-the-audience-activation-destination" />

<Accordion title="オーディエンスの活用先の編集">

作成中のオーディエンスは下書きとして保存し、後から戻って活用先を編集できます。編集できる範囲は権限によって異なります。

**オーディエンスの活用先を編集するには：**

1. **コラボレーション**タブで、対象のコラボレーションをクリックします。
2. **オーディエンス**セクションをクリックし、対象のオーディエンスを探します。
3. オーディエンスにカーソルを合わせて表示される3点メニュー > **編集**をクリックします。
4. オーディエンスページ下部の**接続と出力**で、該当するトグルを有効にします。

   * [メディアパートナーに接続](#connect-an-audience-to-media-partners)
   * [クラウドストレージに出力](#export-to-cloud-storage)

</Accordion>

<div id="delete-an-audience" />

<Accordion title="オーディエンスの削除">

自社のアカウントで作成したオーディエンスは削除できます。削除すると、アカウントから完全に削除されます。

**オーディエンスを削除するには：**

1. **コラボレーション**タブで、対象のコラボレーションをクリックします。
2. **オーディエンス**セクションをクリックし、対象のオーディエンスを探します。
3. オーディエンスにカーソルを合わせて表示される3点メニュー > **削除**をクリックします。
4. 削除を確定します。

</Accordion>

<div id="view-audience-statuses" />

<Accordion title="オーディエンスのステータスの確認">

コラボレーションに関連付けられたオーディエンスの**最終アップロードのステータス**を確認できます。

<Image align="center" alt="image (26).png" src="https://files.readme.io/5659a3e30aac91226ecf8d1cf08618b698f063d1412522f2c231459fdfc7fb03-43541066537105.png" width="860px" />

オーディエンスには、以下のステータスがあります。

* **有効：** 送信先のプラットフォームへの送信が成功し、キャンペーンで利用できる状態です。
* **下書き：** 下書きとして保存され、接続・出力・送信がまだ行われていない状態です。
* **無効：** 使用しているソースやデータビューが期限切れ、削除済み、コラボレーションから削除済み、または有効な権限を失っている状態です。
* **送信待ち：** 広告配信への活用のために連携相手に送られ、処理を待っている状態です。
* **一時停止中：** 手動で一時停止されており、新しいデータが利用可能になっても送信されない状態です。
* **停止中：** コラボレーションと、それに関連付けられたオーディエンスが停止されている状態です。

オーディエンスの**アップロード履歴**のステータスも確認できます。

**アップロード履歴を表示するには：**

対象のオーディエンスの横にあるドロップダウンをクリックし、「**履歴を表示**」を選択します。

<Image align="center" alt="View history doctored .png" src="https://files.readme.io/7840f05fd8f6a98445c29e5a59813776378d842dd54fab4e3f66111c34dd89dd-36573637043089.png" />

**アップロード履歴には、以下のステータスがあります。**

* **処理中：** オーディエンスの準備が進行中です。
* **成功：** すべての接続への送信に成功しました。
* **一部失敗：** いずれかの接続（1つ以上）への送信に失敗しました。
* **失敗：** データの不一致、プラットフォームの制限・エラーなどにより、オーディエンスの処理中に問題が発生しました。
* **N/A：** オーディエンスが下書きまたは保留中の状態です。アップロード履歴のステータスは適用されません。

</Accordion>

<div data-zendesk-anchors="overview=dcp%E3%81%AE%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HWG1P909NHBXC5VF23BDVVPH=dcp%E3%81%AE%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 key-features=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HWG5B2MEJH7M8E9BWA3FQFQ2=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 01KFDX0R4BYSTE1V5G7ATQ6FZS=%E4%B8%BB%E3%81%AA%E6%A9%9F%E8%83%BD h_01HWG62BA9X4VRRDXAEKA07FTJ=visual-audience-builder h_01HZMBFKV40PHFN1B8PVVCMWQQ=%E6%B3%A8%E6%84%8F step-1-join-sources=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971%E8%A9%B3%E7%B4%B0%E3%81%A8%E3%82%BD%E3%83%BC%E3%82%B9 h_01HWFRRGP99KKGBSQ6QB10RD26=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971%E8%A9%B3%E7%B4%B0%E3%81%A8%E3%82%BD%E3%83%BC%E3%82%B9 h_01KT94AC4N81MBE0DAT7TX2QA7=%E6%B3%A8%E6%84%8F-1 step-2-build-audiences=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E5%AE%9A%E7%BE%A9 h_01HWFRRPFTCFGEHY1AW8G4VMY4=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E5%AE%9A%E7%BE%A9 h_01JSEPSRF3FFJJ4S20GJJPJVWF=%E6%B3%A8%E6%84%8F-2 summary-rightside-preview-pane=%E6%A6%82%E8%A6%81%E5%8F%B3%E5%81%B4%E3%81%AE%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%83%91%E3%83%8D%E3%83%AB h_01KBMPR7BHCTTVE8DR1TCRYAHJ=%E6%A6%82%E8%A6%81%E5%8F%B3%E5%81%B4%E3%81%AE%E3%83%97%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC%E3%83%91%E3%83%8D%E3%83%AB h_01KBMPK2HXMZ6YNQMJTST9BD8Y=%E6%B3%A8%E6%84%8F-3 h_transactional-data-visual-builder=%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B6%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%89%B1%E3%81%84 working-with-transactional-data-sources=%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B6%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E6%89%B1%E3%81%84 h_01HWG62BAAD46MTK385756T4AQ=sql-audience-builder h_01HZM8X9RZ1A9CKWYNM61QW515=%E6%B3%A8%E6%84%8F-4 step-1-set-details=%E8%A9%B3%E7%B4%B0%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HWG9VX0QB3GFZDARAT5QKHV0=%E8%A9%B3%E7%B4%B0%E3%81%AE%E8%A8%AD%E5%AE%9A step-2-build-query=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 h_01HWG9Y6B9X3T1FFM9ZR8TVBVC=%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90 h_01KT6SCS53699DZXE4EF92WC44=%E6%B3%A8%E6%84%8F-5 the-sql-audience-builder=sql%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%83%93%E3%83%AB%E3%83%80%E3%83%BC h_01HZM9P2GNCPGJDEA51HCV1Y99=sql%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%83%93%E3%83%AB%E3%83%80%E3%83%BC h_transactional-data-sql-patterns=sql%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%A7%E3%81%AE%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B6%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%89%B1%E3%81%84 transactional-data-in-sql-queries=sql%E3%82%AF%E3%82%A8%E3%83%AA%E3%81%A7%E3%81%AE%E3%83%88%E3%83%A9%E3%83%B3%E3%82%B6%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%89%B1%E3%81%84 send-audience-for-activation=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%B8%E3%81%AE%E6%B4%BB%E7%94%A8%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E9%80%81%E4%BF%A1 h_01HZMCHKMVXRWK7RXZ7NN65JQX=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%B8%E3%81%AE%E6%B4%BB%E7%94%A8%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E9%80%81%E4%BF%A1 h_01HZMCRJBBXFEV6JXEHGFXZDZW=%E6%B3%A8%E6%84%8F-6 h_01KFG12R13ADFBY4XBDRGE956V=connect-an-audience-to-media-partners h_01HZMDXEEABQRQE8XMZNE86SRF=%E6%B3%A8%E6%84%8F-7 h_01KFG12R13R9B6ATHTBTKAVAMX=export-to-cloud-storage h_01KY2FJV90NYBVTQBN6K63K9DS=%E6%B3%A8%E6%84%8F-8 manage-audiences=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E7%AE%A1%E7%90%86 h_01HZPWTG23YQ5Y1GAPXT65DK07=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E7%AE%A1%E7%90%86 h_01KFBA379S9ZZAKN7FC7X2S297=access-audience-management h_01KFB4HVDZZ0MA4Q69DXKH4YY7=edit-the-audience-activation-destination h_01KFB4HVDZJ08STDXGA7ZP8MM3=delete-an-audience h_01KFB4HVDZFCJNYG6VVWTWVAQ8=view-audience-statuses" />
