---
title: Data Collaboration Platform（DCP） ｜ ソースの作成と管理
metadata:
  keywords:
    - Marketers
    - Audience Activation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Audience Activation
  created_at: '2024-05-02T13:56:27Z'
  edited_at: '2026-11-18T15:03:18Z'
  id: 24740010687249
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/24740010687249
---
> **At a glance:** ソースを作成・管理し、ファーストパーティデータを連携相手と安全に共有します。

<div id="about-dcp-sources" />

## DCPのソースについて

Data Collaboration Platform（DCP）のソースとは、通常クラウドストレージからAppsFlyerにアップロードするデータセットです。ソースはコラボレーションの基盤となり、連携相手がオーディエンスの作成や広告配信への活用に使用するデータを提供します。この記事では、以下を含め、ソースの作成と管理に必要な情報を説明します。

* [ソースデータの要件](#ソースデータの要件)
* [ソースの作成](#ソースの作成)
* [ソースの管理](#ソースの管理)

<div id="source-data-requirements" />

## ソースデータの要件

連携相手とのデータセット間のマッチ率を高め、コラボレーションの成果を最大化するため、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-source-data-for-ingestion">ソースデータを事前に準備</Anchor>することをお勧めします。また、すべてのソースは**以下の要件を満たす必要があります**。

<Accordion title="データ形式 （すべてのソースに適用）">

ソース内のデータは、以下の要件を満たす必要があります。

* **日付**のみ：yyyy-mm-dd（例：`2023-04-18`）
* **日時：**
  * **形式：** yyyy-MMM-dd hh:mm:ss （*例*：`2023-APR-18 15:30:35`）
  * **タイムゾーン：** UTC
* **数値：** 小数点以下は最大2桁
* **文字列の長さ：** 最大256文字
* **文字の制限：**
  * **フィールド名（列見出し）：** スペース・特殊文字は使用不可
  * **その他のデータ：** 制限なし（すべての文字を使用可能）

</Accordion>

<Accordion title="テーブルの列 （データウェアハウス内のソースにのみ適用）">

BigQueryやSnowflakeのソーステーブルには、処理用に共有するデータに加えて、**日付**と**バージョン**の2列が必要です。

* **日付：**
  * **列見出し：**`dt`
  * **列タイプ：** date
  * **データ形式：** yyyy-mm-dd（*例*：`2023-04-18`）
  * **追加要件：** BigQueryテーブルは、この列で<Anchor target="_blank" href="https://cloud.google.com/bigquery/docs/partitioned-tables">パーティション分割</Anchor>する必要があります。
* **バージョン：**
  * **列見出し：**`v`
  * **列タイプ：** string
  * **データ形式：** 数値（例：`1`、`2`、`3`、`10`）
  * **重要！** DCRがこの列の新しい値を検出するたびに、新しいバージョンのレポートの生成が開始されます。レポートに不足が生じないよう、この列の値を変更するたびに、ソーステーブルに完全なデータ一式を格納してください。

</Accordion>

<Accordion title="ファイル名と形式 （クラウドストレージのバケット内のソースにのみ適用）">

Amazon S3やGCSに保存するソースファイルは、以下のファイル名・形式の要件を満たす必要があります。

* ファイル名は<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>に従うこと
* CSVまたはGZIP形式
  * GZIPで圧縮する元のファイルは、CSV形式である必要があります。
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections#snowflake-outbound">データフォルダ</Anchor>あたりのデータソースファイル数：
  * **CSV：** 最大1ファイル
  * **GZIP：** 単一パートのファイルは最大1ファイル。複数パートのGZIPファイルは、`filename_part01.csv.gz`、`filename_part02.csv.gz`などの名前にすると使用できます。

</Accordion>

<div id="create-a-source" />

## ソースの作成

**前提条件：** ソースの作成前に、AppsFlyer DCPがソースデータの取得に使用する<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">クラウドサービスを設定</Anchor>してください。接続を設定していない場合は、ソースの作成中に設定を求められます。

**以下の手順でDCPにソースを作成します。**

<Accordion title="ステップ1：DCPのソースへのアクセス">

1. AppsFlyerのサイドメニューで、**コラボレーション** > **Data Clean Room**を選択します。

   <Image align="center" alt="Click Data Clean Room.png" src="https://files.readme.io/2dc54e035b17aafa17b7eb4c526643284aa7979919f8caa0add13b7e6ae19e0c-41945704690065.png" width="644px" />
2. メインページまたは**ソース**タブで、「**+ 新規ソース**」をクリックします。

   <Image align="center" alt="sources empty state cropped.png" src="https://files.readme.io/629d8c7c68bfbce7c2307306128b0d0cc430886dc2a58200cb635bc0044d2bd7-33193030142609.png" width="482px" />
3. **新規ソース**の設定手順に進みます。

</Accordion>

<Accordion title="ステップ2：ソース名の設定">

ソース名を入力します。ソースを識別しやすい、一意の名前を設定してください。内容がわかるよう、任意の説明（例：「2025年の全購入データ」）も追加できます。

<div id="requirements-and-guidelines" />

#### 要件とガイドライン

* **ソース名**は、アカウント内の他のすべてのソースと重複しない名前にしてください。重複する場合、ソースを保存できません。
* クラウド連携の場合は、ファイル名と同じ名前にする必要はありません。
* ソース名の要件：
  * 文字数：2～80文字
  * 使用できる文字：
    * 英字`(A-Z, a-z)`
    * 数字`(0-9)`、*ただし、名前の先頭には使用できません。*
    * アンダースコア`"_"`
  * 使用できない文字：
    * スペース
    * 上記以外のすべての記号・特殊文字

</Accordion>

<Accordion title="ステップ3：ソースの保存場所の設定">

**ソースの保存場所を指定するには：**

1. ソースを作成する場所、または作成済みの場所への<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#overview">接続</Anchor>を選択します。
   * アカウントに接続が設定されていない場合、**新規接続**ダイアログが開き、接続の作成を求められます。<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-add-connections">こちらの手順</Anchor>に従って作成します。
   * 既存の接続があっても、新しい接続を使う場合は、「**+ 新規接続**」をクリックし、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections">こちらの手順</Anchor>に従って作成します。
2. ソースデータの保存場所に応じて、以下の手順に進みます。

**注意：** データ量が多い場合、処理性能を最適化するため、一部のデータを別途保存する場合があります。このデータはソースの更新時に更新され、ソースの削除時に削除されます。

<div id="source-locations-in-bigquery" />

#### BigQueryのソースの保存場所

**BigQueryのソースの保存場所の指定を完了するには：**

1. ソーステーブルが含まれるデータセットを選択します。
2. ソースデータが含まれるテーブルを選択します。

それぞれのリストには、接続の作成時に指定したBigQueryプロジェクトで利用できるデータセットとテーブルが表示されます。

<div id="source-locations-in-snowflake" />

#### Snowflakeのソースの保存場所

**Snowflakeのソースの保存場所の指定を完了するには：**

1. ソースデータが含まれる共有を選択します。
2. ソーステーブルが含まれるスキーマを選択します。
3. ソースデータが含まれるテーブルを選択します。

それぞれのリストには、接続の作成時に指定したSnowflakeアカウントの共有、スキーマ、テーブルが表示されます。

<div id="source-locations-in-cloud-storage-buckets" />

#### クラウドストレージのバケット内のソースの保存場所

Amazon S3やGCSでは、接続で指定したクラウドストレージのバケットと、その配下のフォルダパスがソースの保存場所になります。DCRは更新のたびに、そのパスからソースファイルを読み込みます。

接続を指定すると、ソースの作成中に、必要な配下のフォルダパスをAppsFlyerで自動生成できます。

* AppsFlyerによるフォルダの自動生成を利用すると、設定が簡単になります。ただし、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">こちらの手順</Anchor>に従って手動で作成することもできます。

AppsFlyerでフォルダを生成する場合、追加で必要なのは**ソースフォルダ**に付ける名前だけです。これは、新しいバージョンのレポートを生成するたびにソースを更新する、最上位のフォルダです。ソースフォルダを親フォルダの配下に作成するかどうかも指定できます。親フォルダには通常、**inputという名前を使用します。**

**クラウドストレージのバケット内の保存場所の指定を完了するには、ソースフォルダ名を入力します。**

* デフォルトで表示されるソースフォルダ名には、以下の特徴があります。
  * [設定したソース名](#h_01K1ZHNZEQWRP7ZBK7XJP5F9HA)に基づいています。 <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>を満たす範囲で、必要に応じてフォルダ名を変更できます。
  * <strong>inputという親フォルダの配下に生成されることが示されます。</strong>このフォルダは、DCRにアップロードするすべてのソースの親フォルダになります。
    * **input**フォルダは必須ではありません。削除することも、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>に従って別の名前に変更することもできます。
    * 必須ではありませんが、**input**フォルダ、または別名の同等のフォルダを設けることをお勧めします。特に、同じクラウドストレージのバケットをデータファイルのアップロード（入力）とレポートの受信（出力）の両方に使用する場合は、作成を強くお勧めします。

<div id="important" />

> 🚧 **重要！**
>
> フォルダパスを手動で作成した場合、**ソースの保存場所**で入力する接続とパスが、手動で作成したパスと一致することを確認してください。


<div id="source-location-as-local-files" />

#### ローカルファイルを使用するソースの保存場所

ローカルファイルからソースデータをアップロードすることもできます。ただし、**ソースの保存場所にはクラウドサービスを設定することを強くお勧めします**。大規模なデータセットや自動更新では特に重要です。ローカルファイルは、主にテストや、プラットフォームの機能を試すために使用します。

**ローカルファイルからソースデータをアップロードするには：**

ソースの保存場所を選択する際に、「**ローカルファイルシステム**」、「**次へ**」をクリックすると、デバイス内のローカルファイルをアップロードできるようになります。

<Image align="center" alt="Select Local file system.png" src="https://files.readme.io/08f4797196c915b73a543c7152b5090913287c61b12fefe893d3893ca76fc4d5-33193021989393.png" width="731px" />

<div id="note" />

> 📘 **注意**
>
> * 対応するファイル形式：.CSV、.GZ（最大サイズ5GB）。
> * ローカルファイルからアップロードしたデータは、180日間保存されます。
> * 更新は手動で行う必要があります。

</Accordion>

<Accordion title="ステップ4. ソースの更新方法の設定">

Data Collaboration Platform（DCP）でソースを設定する際は、そのソースの更新を処理する方法を選択する必要があります。 DCPは、**スナップショット**と**追記**の2つの同期方法に対応しています。用途やデータの流れに合わせて選択してください。

* **スナップショット**：ソースの更新時にデータセット全体をアップロードし、毎回、以前のデータセットを新しいものに完全に置き換える方法です。アップロードするファイルに、常に最新の完全なデータセットが含まれる場合にのみ選択してください。
* **追記**：データ全体ではなく、新規または変更されたデータのみをアップロードする方法です。以前のデータセットは削除・更新されません。日次・週次レポートなど、定期的なアップロードに適しています。アップロード量の削減（クラウドストレージのコスト削減につながる場合があります）、アップロードの高速化、レコード管理の簡素化などのメリットがあります。

<Image align="center" alt="Delta Generate folders.png" src="https://files.readme.io/105f55ff555565e97b82ecf86d58cfd2cf2a0340f83d6261fd3bd1c084b13889-38096875288977.png" width="637px" />

<div id="important-1" />

> 🚧 **重要！**
>
> 選択する前に、どちらの方法が適しているかを検討してください。オプションを選択して「**フォルダを生成**」をクリックすると、選択したクラウドサービス内にファイルパスと、データのアップロード方法を示す手順が作成されます。フォルダの重複やエラーを防ぐため、**同期方法を変更できるのは、最初の選択後に1回だけ**です。


<div id="snapshot-upload-requirements" />

#### スナップショット方式のアップロード要件

ソースを更新するたびに、以前のデータセットを完全に置き換える、必要なデータをすべて含んだファイルをアップロードする方式です。

<span id="h_01K2A7MAWT05K506384QHYA0FN"></span>**対応するクラウドサービス**

* Amazon S3
* Google Cloud Storage (GCS)
* BigQuery
* Snowflake

**<span id="h_01K2A7MAWTCYF3VAWJRRRJFNN5"></span>スナップショット方式の更新では、以下のガイドラインに従ってください。**

1. **ソースフォルダのパス**

   DCPにクラウドストレージのソースを登録すると、そのソースのルートパス（例：`input/my_source_folder/`）が定義されます。データセットを更新するたびに、すべての現行レコードを含む**完全なスナップショット**を、このフォルダにアップロードします。これにより、DCPは常に、最新かつ完全なデータを処理できます。
2. <span id="h_01K2A7MAWTPJ621MGBBG40N8H4"></span>**完全なスナップショットファイルのアップロード**

| ガイドライン | 重要な理由 | 対応方法 |
| --- | --- | --- |
| **完全なデータセット** | DCPで以前の状態を完全に置き換える必要があるため | 変更分だけでなく、すべてのレコードを含む出力ファイルを生成します。 |
| **日付別のフォルダ（**`dt=`） | 日付範囲での絞り込みと保持期間の管理を可能にするため | 各スナップショットを`dt=YYYY‑MM‑DD/`の配下に配置します。 |
| **バージョンのサブフォルダ（**`v=`） | 同じ日に複数のスナップショットを作成できるようにするため | 最初は`v=1/`にアップロードし、再試行時は`v=2/`、`v=3/`などを使用します。 |
| `data/`**サブフォルダ** | ファイルを整理するため | このフォルダにParquet / CSV / Avroファイルを保存します。 |
| `_SUCCESS`**マーカー** | DCPによる取り込みの開始を通知するため | すべてのデータファイルの配置が完了したら、`v=`フォルダに`_SUCCESS`という名前の空ファイルをアップロードします。 |
| **対応するファイル形式とサイズ** |  | <ul><li>対応するファイル形式：.csvまたは.gz</li><li>最大ファイルサイズ：5GB</li></ul> |

<div id="important-2" />

> 🚧 **重要！**
>
> 完全なスナップショットファイル（以下の画面のBI-data.csv）は、次の場所に配置する必要があります。
>
> ```
> /v=1/data/
> ```
>
> データファイルのアップロードが完了したら、次の場所に空の`_SUCCESS`ファイルを配置します。
>
> ```
> /v=1/
> ```

**フォルダ構造：**

```
s3://af-dcr-xyz/abcd9876/input/source_name1/dt=2025-mm-dd/v=1/data/
└ bucket ┘ └ tenant ┘ └ingestion┘ └source┘└snapshot date┘└ver┘└files┘
```

| 要素 | 説明 | 用途 |
| --- | --- | --- |
| `af-dcr-xyz` | S3 / GCSバケット | DCPのすべてのデータを格納する最上位のコンテナ |
| `abcd9876/` | テナント / ワークスペースID | 顧客ごとのデータを分離するため |
| `input/` | 取り込み領域 | 処理前のアップロードデータの保存先 |
| `source_name1/` | ソース名 | DCPに登録した論理データセット |
| `dt=2025-mm-dd/` | スナップショットの日付 | その日時点のデータセットの完全な状態を表します。 |
| `v=1/` | バージョン（任意） | 再試行や追加のスナップショットに対応するため |
| `data/` | ファイル | Parquet / CSV / Avro形式のスナップショットファイル |

<span id="h_01K2A7MAWTYFHBANCV9F2NKNCV"></span>**2日分のスナップショットの構造例：**

```
source_name1/
  dt=2025-08-10/
    v=1/
      data/
        snapshot.parquet
      _SUCCESS
  dt=2025-08-11/
    v=1/
      data/
        snapshot.parquet
      _SUCCESS
```

2日分のソースファイルの完全なスナップショットをアップロードし、日付・バージョン・データ用の各フォルダと\_SUCCESSファイルをプログラムで作成すると、バケットとフォルダは以下のような構造になります。

<Image align="center" alt="Snapshot example bucket.png" src="https://files.readme.io/a96762b43bbcae3d1265aa407e725ba885e27c3a83433d017aa30d7afaf31e37-38096860329233.png" width="219px" />


<div id="append-upload-requirements" />

#### 追記方式のアップロード要件

前回のアップロード以降に変更・追加されたデータのみをアップロードする方式です。

追記方式を使用する理由

* **効率性**：アップロード量の削減
* **データの整合性**：時系列分析のために、変更履歴をすべて保持
* **プライバシーへの対応**：レコードの削除と同意管理を簡素化

**対応するクラウドサービス：** AWS S3、Google Cloud Storage（GCS）  
**注意：** BigQueryとSnowflakeは追記方式に対応していないため、スナップショット方式を使用する必要があります。

**追記方式の更新では、以下のガイドラインに従ってください。**

<span id="h_01K2A7MAWT8E6AX95VG86APXBB"></span>1. **ソースフォルダの設定**

| ステップ | 説明 |
| --- | --- |
| **バケットの作成・割り当て** | 既存のS3 / GCSバケットを使用するか、AppsFlyerで新しく用意します。 |
| **ルートパスの定義** | テナント単位のパス（例：`s3://af‑dcr‑xyz/abcd1234/`）を、入力ディレクトリとして設定します。 |
| **セキュリティ** | サービスユーザーには、このパスに対する書き込み権限のみを付与します。 |

<span id="h_01K2A7MAWT86J2S65D99BC66PQ"></span>2. **追記用（差分）ファイルのアップロード**

| ガイドライン | 重要な理由 | 対応方法 |
| --- | --- | --- |
| **アップロード頻度** | 転送コストと運用負担を抑えるため | 毎日アップロードするか、7日分のフォルダをまとめて週次でアップロードします。 |
| **1日につき1フォルダ** | 日付で絞り込めるようにし、大量のデータのスキャンを避けるため | 各日の差分データを`dt=YYYY‑MM‑DD/`に配置します。 |
| **一意のファイル名** | 意図しない上書きを防ぐため | 次の形式を参考に、一意のファイル名を付けます。`events_2025‑08‑04.parquet` `events_2025‑08‑05.parquet` |
| **必須の列** | 変更を追跡できるようにするため | ファイルには、以下を含める必要があります。<ul><li>レコードをレポートの対象期間と関連付けるための日付列。<ul><li>データの改訂を追跡するためのバージョン列。</li></ul></li></ul>**注意：** これらの列がないファイルは、DCPでの読み込みエラーになります。 |

<span id="h_01K2A7MAWTV3FY1GZSXQFNX4JS"></span>**フォルダ構造：**

```
s3://af-dcr-xyz/abcd1234/input/source_name/dt=2025-08-10/
└ bucket ┘ └ tenant ┘ └ ingestion ┘ └ source ┘ └ day partition ┘
```

| 要素 | 用途 |
| --- | --- |
| `af-dcr-xyz` | 顧客のS3/GCSバケット |
| `abcd1234/` | テナントまたはワークスペースID |
| `input/` | 取り込み待ちのアップロードデータ |
| `source_name/` | DCPの論理ソース（例：CRM\_Events） |
| `dt=2025-08-10/` | 日次パーティションのフォルダ |

<span id="h_01K2A7MAWTRSYFTTDKG4G0TPZR"></span>**週次でアップロードする差分フォルダの構造例：**

```
source_name/
  dt=2025-08-04/
  dt=2025-08-05/
  dt=2025-08-06/
  dt=2025-08-07/
  dt=2025-08-08/
  dt=2025-08-09/
  dt=2025-08-10/
```

<span id="h_01K2A7MAWT5NDJQAYD16NRZSAQ"></span>**要件の早見表：**

| 要件 | 理由 | 例 |
| --- | --- | --- |
| **週次バッチ（任意）** | データの粒度を維持しつつ、送信回数を減らすため | 同じ階層の`dt=`フォルダ7個を、1つのバッチとしてアップロードします。 |
| **日次パーティション** | クエリやUIフィルターを高速化するため | `s3://your‑bucket/source/ dt=2025‑08‑04/ ... dt=2025‑08‑10/` |

**ポイント：** 週次でアップロードする場合も、データは必ず日付別の`dt=YYYY‑MM‑DD`フォルダに整理してください。

</Accordion>

<Accordion title="ステップ5：ソースフィールドのマッピング">

ソースのフィールドをDCPのフィールドにマッピングし、テストしたうえで設定済みのデータを保存します。

1. [ソースフィールドの読み込み](#1-ソースフィールドの読み込み)
2. [ソースフィールドの設定](#2-ソースフィールドの設定)
3. [EUユーザーが含まれるかの確認](#3-euユーザーが含まれるかの確認)
4. [ソースデータのテスト](#4-ソースデータのテスト)
5. [ソースの保存](#5-ソースの保存)

<div id="1-load-your-source-fields" />

#### 1. ソースフィールドの読み込み

ソースフィールドは自動的に読み込まれます。手動で読み込む必要がある場合は、ソースの保存場所に応じて以下の手順に従ってください。

**データウェアハウスのソース**

データウェアハウス（BigQuery、Snowflake）内のソースのフィールドを読み込むには、「**ソースからフィールドを読み込み**」をクリックします。

<div id="important-3" />

> 🚧 **重要！**
>
> 選択したソーステーブルに必須の[日付列とバージョン列](#h_01HPKB2ERPJ5PVQ2QM5XCYZE0D)が含まれていない場合、エラーになります。

**クラウドストレージのバケットのソース**

クラウドストレージのバケット（Amazon S3、GCS）内のソースからフィールドを読み込むには、ソースファイルのサンプルをアップロードする必要があります。

ソースのフィールドをDCPのフィールドにマッピングするため、以下のいずれかを行います。

* ソースファイルのサンプルを、ローカルファイルからアップロードします。
  * この方法では、AppsFlyerが常にソースフォルダのパスを自動作成します。

                                                                または

* 接続済みのクラウドバケットから、ソースファイルのサンプルを直接アップロードします。
  * この場合は、さらに以下のいずれかを選択します。
    * AppsFlyerで、ソースファイル用のクラウドフォルダを自動生成する。
    * [ソースファイル用のクラウドフォルダを手動で作成する。](#h_01HPKB2ERVZ88MJ35JC66YDPAB)

**サンプルのソースファイルをアップロードするには、該当するタブの手順に従ってください。**

<Tabs>
<Tab title="ローカルファイル">

1. **ソースフィールドのマッピング**セクションで、「**ソースからフィールドを読み込み**」をクリックします。
2. 開いた画面で、「**ローカルファイルをアップロード**」を選択します。
3. アップロードするCSVまたはGZIPファイルを指定し、OKをクリックします。

</Tab>

<Tab title="接続（自動作成）">

**接続済みのクラウドバケットからファイルを読み込み、AppsFlyerでソースファイル用のクラウドフォルダを生成するには：**

1. **ソースフィールドのマッピング**セクションで、「**ソースからフィールドを読み込み**」をクリックします。
2. 開いた画面で、「**クラウドバケットから読み込み**」を選択します。
3. 「**フォルダを生成**」リンクをクリックします。
   * 指定した接続とソースフォルダ名を使用して、AppsFlyerが必要なフォルダ構造とクラウド上のソースフォルダを自動生成します。
4. ソースのフォルダ構造が作成されると、ソースフォルダへのリンクを含む確認メッセージが表示されます。表示されたリンクをクリックし、ソースフォルダにサンプルファイルをアップロードします。
5. アップロードが完了したら、「**OK**」をクリックします。

</Tab>

<Tab title="接続（手動作成）">

**手動で作成したフォルダ構造からソースファイルをアップロードするには：**

1. **ソースフィールドのマッピング**セクションで、「**ソースからフィールドを読み込み**」をクリックします。
2. 開いた画面で、「**クラウドバケットから読み込み**」を選択します。
3. 「**フォルダを生成**」は**クリックしないでください**。 代わりに、[作成済みのソースフォルダ](#h_01HPKB2ERVZ88MJ35JC66YDPAB)にファイルを直接アップロードします。
4. アップロードが完了したら、「**OK**」をクリックします。

</Tab>
</Tabs>

<div id="2-configure-the-source-fields" />

#### 2. ソースフィールドの設定

ソースフィールドを読み込むと、各ソースフィールド（列）にDCPのフィールドが併せて表示されます。各ソースフィールドを確認し、横のドロップダウンリストから適切なDCPフィールドを選択してマッピングします。以下の点に留意してください。

<div id="note-1" />

> 📘 **注意**
>
> * 双方がソースデータを共有する場合、ソース間でユーザーレベルのデータを照合するには、**少なくとも1つのフィールドを識別子に設定する必要があります**。識別子とは、アプリユーザーを一意に識別するフィールドです。例えば、CUID、AppsFlyer ID、ハッシュ化メールアドレスなどがあります。
> * アップロードしたすべてのソースフィールド（列）の設定は必須ではありません。ただし、データの分類や解釈、オーディエンスの作成、分析の提案、検証を効果的に行うため、設定することが重要です。

<div id="ai-assisted-field-type-detection" />

#### AIを使用したフィールドタイプの検出

DCPは、列名に基づいて、各ソース列に適したDCPフィールドをAIで提案できます。

**AIによる検出を有効にするには：**

1. **ソースフィールドのマッピング**セクションで、「フィールドをすばやくマッピングするためのサポートが必要ですか？ **DCP AI Assistantを有効にする**」というバナーを探します。 「**DCP AI Assistantを有効にする**」をクリックします。
2. フィールドの読み込みが完了したら、「**フィールドタイプを自動検出**」をクリックします。 DCPが各列名を評価し、対応するDCPフィールドを提案します。
3. 保存する前に、各提案を確認してください。提案をそのまま採用することも、他のフィールドと同様に手動でマッピングを変更することもできます。

各フィールドは、以下のいずれかの状態になります。

* **マッピング済み：** AIが、確度の高い一致候補を1つ見つけた状態です。内容を確認して採用するか、手動で変更してください。
* **マッピング不可：** AIがフィールドを判定できなかった状態です。手動でマッピングするか、未設定のままにします。

<div id="limitations" />

#### 制限事項

* **列数の上限：** AIによる検出は、1ソースにつき最大100列に対応しています。列数が多すぎるソースには、上限を超えたことを示すメッセージが表示されます。
* **フィールド名の長さ：** AIによる検出は、100文字を超える列名には対応していません。

<div id="important-4" />

> 🚧 **重要！**
>
> 手動で追加したフィールドと同様に、AIの提案で[List of...タイプ](#重要-5)を使用する場合、ソースファイルはParquet形式でアップロードまたは接続する必要があります。 CSVとGZIPのファイルは、配列型の列に対応していません。

**フィールドを削除するには：**

* 削除するフィールドの右側にカーソルを合わせ、表示されるごみ箱アイコンをクリックします。

**フィールドを手動で追加するには：**

データソースにまだ存在しないフィールドを、オーディエンスに含めることができます。

1. 「**+ 新規フィールド**」をクリックします。空のフィールドが追加されます。
2. フィールド名を入力し、タイプを選択します。

<Image align="center" alt="NewField.png" src="https://files.readme.io/8dfb70dcac2cc9a2257c6e092bc2185de74a3804bd608878eaaadf09cd903331-43749881081745.png" width="760px" />

**フィールドタイプには、以下があります。**

* [**識別子**](#識別子と識別子のリストの違い)
  * Android ID
  * AppsFlyer ID
  * CUID
  * メールアドレス
  * ハッシュ化メールアドレス
  * ハッシュ化メールアドレス（ドットなし）
  * IDFA
  * IPアドレス
  * ID5 ID
  * MediaMath ID
  * モバイル広告ID
  * 電話番号
  * ハッシュ化電話番号（+なし）
  * プラットフォームID
  * SHA256でハッシュ化したID
  * SHA256でハッシュ化した電話番号
  * ZIP+5コード
  * ZIP+4コード
  * LUID
  * Person ID
* [**識別子のリスト**](#識別子と識別子のリストの違い)
  * ハッシュ化メールアドレスのリスト（ドットなし）
  * ハッシュ化電話番号のリスト（+なし）
  * ハッシュ化メールアドレスのリスト
  * ハッシュ化電話番号のリスト
  * メールアドレスのリスト
  * 電話番号のリスト
  * ID5 IDのリスト
  * MediaMath IDのリスト
  * モバイル広告IDのリスト
  * IDFAのリスト
  * Android IDのリスト
  * IPアドレスのリスト
* 真偽値
* 日時
  * 日時
  * 日付
* DMA
  * 広告パーソナライズの有効化
  * 広告ユーザーデータの有効化
  * EU DMAの適用
* 数値
  * 倍精度浮動小数点数
  * 数値のリスト
  * 長整数
  * 数値
* テキスト
  * テキスト
  * アプリID
  * テキストのリスト

<div id="identifier-vs-list-of-identifiers" />

#### **識別子と識別子のリストの違い：**

識別子タイプは、1行につき1つの値を保持します。例えば、1行に1つのメールアドレスやCUIDを格納します。識別子のリストタイプは、1行につき値の配列を保持します。例えば、1行に複数のハッシュ化メールアドレスやデバイスIDを格納できます。1レコード内の複数の識別子で照合する必要があるソースに使用してください。

<div id="important-5" />

> 🚧 **重要！**
>
> ソースに、**List of...** のタイプ（識別子のリスト、数値のリスト、テキストのリスト）にマッピングしたフィールドが含まれる場合、ソースファイルはParquet形式でアップロードまたは接続する必要があります。 CSVとGZのファイルは配列型の列に対応していないため、これらの形式ではリストフィールドが正しく取り込まれない場合があります。

<div id="reload-source-fields" />

#### ソースフィールドの再読み込み

データファイルの構成が変わった場合は、ソースファイルを更新して変更を反映できます。

<div id="note-2" />

> 📘 **注意**
>
> ソースを再読み込みすると、ソース内の列名が更新後のファイル名に合わせてリセットされます。これにより、リスト内のフィールド名とそのタイプが上書きされます。

**ファイルから更新後のフィールドを再読み込みするには：**

1. 「**フィールドを再読み込み**」をクリックします。
2. ファイルの保存場所を選択します。
   * ローカルファイルの場合：ファイルをアップロードします。
   * クラウドサービスのファイルの場合：「**クラウドバケットから読み込み**」をクリックし、手順に従います。
3. 「**OK**」をクリックします。更新後のファイルが表示されます。

<div id="3-verify-eu-user-inclusion" />

#### 3. EUユーザーが含まれるかの確認

* 「**EU DMA規制の対象となる欧州のユーザーがソースに含まれますか？**」という質問に対して、「**はい**」または「**いいえ**」を選択します。

EUデジタル市場法に関するプライバシー規制の詳細をご確認ください。

<div id="4-test-the-source-data" />

#### 4. ソースデータのテスト

* ［任意］「**テスト**」をクリックし、ソースフィールドの形式や値の妥当性にエラーがないかを確認します。

<div id="5-save-the-source" />

#### 5. ソースの保存

* 「**保存**」をクリックして、ソースを保存します。

確認後、新しいソースが**ソース**タブに追加されます。

<div id="note-3" />

> 📘 **注意**
>
> ローカルファイルからソースをアップロードした場合は、保存時にフォルダ構造が自動作成され、確認メッセージにソースフォルダへのリンクが表示されます。

</Accordion>

<div id="manage-your-sources" />

## ソースの管理

作成したソースは、**ソース**タブに表示されます。ここでは、ソース名や構造の編集、連携相手との共有、削除を行えます。ただし、すでにオーディエンスで使用されているソースは削除できません。

<Accordion title="ソースの編集">

1. **Data Clean Room**の**ソース**タブを開きます。
2. ソース一覧で編集するソースにカーソルを合わせ、行末の編集アイコン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
3. 「**ソースを編集**」ページで、以下の説明に従って対象のフィールドを編集します。
4. 「**保存**」をクリックします。

<div id="edit-the-source-name" />

#### ソース名の編集

ソース名を編集する際は、[命名要件](#要件とガイドライン)に従ってください。

<div id="edit-the-source-location" />

#### ソースの保存場所の編集

1. 「**ソースを編集**」ページの「**ソースの保存場所**」で、別のデータ接続を選択します。
2. 該当する保存場所の詳細を選択します。
3. ［任意］[ソースをテスト](#4-ソースデータのテスト)します。
4. 「**保存**」をクリックします。

<div id="edit-the-field-mapping" />

#### フィールドのマッピングの編集

1. フィールドのマッピングを開き、フィールドの変更や、対応するDCPフィールドの更新など、必要な変更を行います。
2. 「**保存**」をクリックします。

<div id="important-6" />

> 🚧 **重要！**
>
> このソースを使用するレポートにも、新しいソース構造に合わせた変更を忘れずに反映してください。
>
> * 削除、マッピング解除、マッピング先の変更を行ったフィールドは、そのフィールドを使用しているレポートから自動的に削除されます。
> * 追加またはマッピングした新しいフィールドは、レポートの定義を編集して含めるまで、既存のレポートには自動追加されません。

</Accordion>

<Accordion title="ソースの削除">

オーディエンスで使用されていないソースは削除できます。使用中の場合は、そのソースを使用しているオーディエンスを示す通知が表示されます。ソースを削除するには、先に関連するオーディエンスを削除する必要があります。他者から共有されたソースを削除できるのは、ソースの所有者のみです。

1. **Data Clean Room**の**ソース**タブを開きます。
2. ソース一覧で削除するソースの行にカーソルを合わせます。
3. 行の右側に表示される削除アイコン![delete_button.png](https://files.readme.io/10fbd4d4f09ddb56823a2824629f8bb9362b34c95038b3d9e747ffcde7b30381-24740010666129.png)をクリックします。
4. ダイアログで「**削除**」をクリックし、削除を確定します。

</Accordion>

<div id="sharing-permissions" />

## 共有権限

ソースデータの閲覧・利用権限は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-a-collaboration">コラボレーションの作成</Anchor>時に連携相手に付与します。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-sharing-permissions">共有権限</Anchor>をご覧ください。

<div id="additional-information" />

## 追加情報

補足資料と役立つ情報を紹介します。

<Accordion title="ストレージバケットのフォルダ構造の手動作成（任意）">

通常は、ソースの作成中に必要なフォルダ構造をAppsFlyerで自動生成する方法が最も簡単です。ただし、手動で作成する場合は、以下の手順で行えます。

<div id="create-a-dcr-key-folder" />

#### DCRキーフォルダの作成

安全性を最大限に確保するため、バケット直下のフォルダ（DCRキーフォルダ）の名前には、アカウントに割り当てられた英数字8文字の**DCRキー**（例：`01bcc5fb`）を使用する必要があります。*これは、AppsFlyerアカウントに紐づく他のパスワードやキーとは異なります。*

DCRキーフォルダは、通常、選択したクラウドサービスの画面で手動作成します。

**アカウントのDCRキーを取得するには：**

* 右上の操作メニュー（3点メニュー）をクリックし、**DCRキー**を選択します。

<Image align="center" alt="DCR key.png" src="https://files.readme.io/b892831ad68cffb5b8084949d759f402780536c7176aa27733c867aff6560684-43750165616657.png" width="1141px" />

DCRキーフォルダの作成後は、バケットとフォルダが以下のような構造になります。

<Image align="center" alt="dcr_file_structure_dcr_key_folder.png" src="https://files.readme.io/a57ba8076a2af5ef1f5a8339ac6b24e1ab6f8ff60956013a0a6547320a13072f-16571304308497.png" width="308px" />

<div id="top-level-input-folder" />

#### 最上位の入力フォルダ

必須ではありませんが、DCRキーフォルダの直下に最上位の入力フォルダを作成することをお勧めします。このフォルダは、DCRにアップロードするファイル専用にします。

最上位の入力フォルダは、通常、選択したクラウドサービスの画面で手動作成します。

* 特に、同じバケットをデータファイルのアップロード（入力）とレポートの受信（出力）の両方に使用する場合は、この構成を強くお勧めします。
* <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#dcr-naming-requirements">DCRの命名要件</Anchor>を満たせば、フォルダ名は任意に設定できます。識別しやすいよう、通常は`input/`という名前にします。

最上位の入力フォルダの作成後は、バケットとフォルダが以下のような構造になります。

<Image align="center" alt="dcr_file_structure_input_folder.png" src="https://files.readme.io/cb7249ee0cbc0b4721c701f7d735c73eb7acc0a2a9e73de102b5a5ec9a6a79fd-16571312292753.png" width="308px" />

<div id="second-level-folder-for-each-data-source" />

#### 各データソース用の第2階層のフォルダ

さまざまなデータソースファイルを、定期的にDCRにアップロードして処理できます。データソースごとに、個別のフォルダ（データソースフォルダ）を割り当てる必要があります。

例えば、毎日*BI-data.csv*と*CRM-data.gzip*の2ファイルをDCRにアップロードして処理する場合は、それぞれのデータソースにフォルダを割り当てます。フォルダ名には、例えば`BI-data/`と`CRM-data/`を使用できます。

データソースフォルダは、通常、選択したクラウドサービスの画面で手動作成します。

2つのデータソースフォルダを作成すると、バケットとフォルダが以下のような構造になります。

<Image align="center" alt="dcr_file_structure_source_folders.png" src="https://files.readme.io/f4624a213b79978d8ec080551649fae72d04d2f58a78344fc9df74a859881549-16571312297361.png" width="307px" />

各データソースフォルダの配下には、ソースの更新のたびに[日付別・バージョン別のサブフォルダ](#nested-subfolders-for-each-date-and-version)を作成する必要があります。

</Accordion>

<div id="privacy-regulations" />

## プライバシー規制

現行のプライバシー規制に関する重要な情報を説明します。

<Accordion title="GoogleのEUユーザーの同意ポリシーとその影響">

Googleは、デジタル市場法（DMA）への対応の一環として、2024年3月6日付でEUユーザーの同意ポリシーを更新しました。 AppsFlyerは、Googleのアプリ・アトリビューション・パートナーとして、広告主がGoogle Adsのマーケティングチャネルの価値を最大限に引き出せるようにしながら、ポリシー要件に対応するための変更を行いました。

<div id="note-4" />

> 📘 **注意**
>
> * Googleによるデジタル市場法（DMA）への対応は、すべてのプラットフォームに適用されます。
> * 詳細は、以下をご覧ください。
>   * <Anchor target="_blank" href="https://www.appsflyer.com/hubs/dma/">デジタル市場法に関する情報と参考資料</Anchor>
>   * <Anchor target="_blank" href="https://support.google.com/google-ads/answer/14310715">Googleのよくある質問</Anchor>

<div id="adding-consent-fields" />

#### 同意フィールドの追加

Googleでの広告配信に活用するソースを設定する際、「**EU DMA規制の対象となる欧州のユーザーがソースに含まれますか？**」という質問に「**はい**」と回答した場合は、以下の表の追加の同意フィールドが、ソースファイルに含まれていることを確認してください。これにより、広告配信への活用時に必要な情報を、AppsFlyerからGoogleに送信できます。

**追加の同意フィールドと回答値：**

<table><thead><tr><th>フィールド名</th><th>回答値</th><th>フィールドの説明</th></tr></thead><tbody><tr><td><span id="eea"></span><code>eea</code></td><td>true/false</td><td>ユーザーは、DMAが適用されるEEA（欧州経済領域）内に所在していますか？</td></tr><tr><td><span id="ad_personalization"></span><code>ad_personalization</code></td><td>\*true/false</td><td>ユーザーは、Googleがパーソナライズド広告のためにデータを使用することに同意しましたか？</td></tr><tr><td><span id="ad_user_data"></span><code>ad_user_data</code></td><td>\*true/false</td><td>ユーザーは、自身のユーザーデータをGoogleに送信することに同意しましたか？ </td></tr><tr><td colspan="3"><span id="when--true--appsflyer-sends-user-identifiers-for-users-who-have-granted-consent-to-google--when--false--appsflyer-abstains-from-sending-them"></span>\*「<strong>true</strong>」の場合、同意したユーザーについて、送信されたユーザー識別子をAppsFlyerが含めます。<br/>   「<strong>false</strong>」の場合、AppsFlyerに送信されていないため、識別子は含めません。</td></tr></tbody></table>

<div id="potential-impact-on-the-audience-size" />

#### オーディエンス規模への影響

Googleに送信する実際のオーディエンス規模と推定規模は、同意したユーザー数や拒否したユーザー数によって変わる場合があります。

</Accordion>

<div data-zendesk-anchors="introduction=dcp%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HPKB2ERNRQG73AFA0X7XEDEF=dcp%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 source-format=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A6%81%E4%BB%B6 h_01HPKB2ERPANE0CAXFP9RG5YEH=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A6%81%E4%BB%B6 creating-a-source=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01HPKB2ERPX2T413N3T93YBBZB=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 requirements-and-guidelines=%E8%A6%81%E4%BB%B6%E3%81%A8%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 h_01K1ZHNZEQ3NSN3V7NQ34G8VC8=%E8%A6%81%E4%BB%B6%E3%81%A8%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 source-locations-in-bigquery=bigquery%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 01HX49VY7D8KG5DCB82BP69BXV=bigquery%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 source-locations-in-snowflake=snowflake%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 01HX49VY7DXH5YN8FF0NFAJBC2=snowflake%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 source-locations-in-cloud-storage-buckets=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 01HX49VY7D3CSF4SQ79Q7CZKWX=%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AE%E3%83%90%E3%82%B1%E3%83%83%E3%83%88%E5%86%85%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 01HX49VY7D307DT5VTMGHPF3WA=%E9%87%8D%E8%A6%81 local-file-system=%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HX4SKEGE9NVCA6VYSR77S2DK=%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01K1FW3AW2AW4TPDS0ZGPQCMX3=%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80 h_01HX4T0H6SFQJEWFETKFD1CY6S=%E6%B3%A8%E6%84%8F h_01K29ETW94GQM9YYF5A4Y6DKB6=%E9%87%8D%E8%A6%81-1 overwrite-method-specifications=%E3%82%B9%E3%83%8A%E3%83%83%E3%83%97%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 snapshot-upload-requirements=%E3%82%B9%E3%83%8A%E3%83%83%E3%83%97%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 h_01K1G33RX95KP9TJ4002DDJBCE=%E3%82%B9%E3%83%8A%E3%83%83%E3%83%97%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 h_01K2A7MAWS5KR16QV0Y8AE39GW=%E3%82%B9%E3%83%8A%E3%83%83%E3%83%97%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 h_01K2CC62XGAVTD5JH5DYXP0947=%E9%87%8D%E8%A6%81-2 data-title=%E8%BF%BD%E8%A8%98%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 append-delta-upload-requirements=%E8%BF%BD%E8%A8%98%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 h_01K2A7MAWT7CRHY1TV5J41MM0D=%E8%BF%BD%E8%A8%98%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 h_01K2C6QNJSAH9D3M48T02JHQ3R=%E8%BF%BD%E8%A8%98%E6%96%B9%E5%BC%8F%E3%81%AE%E3%82%A2%E3%83%83%E3%83%97%E3%83%AD%E3%83%BC%E3%83%89%E8%A6%81%E4%BB%B6 load-the-source-fields=1-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF h_01HPKB2ERQTJPGG68FSEBHVVJA=1-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF h_01HPKB2ERRZNPYVVD8GHD7PBPE=%E9%87%8D%E8%A6%81-3 configure-the-source-fields=2-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HX64YHGHMK352E3RXHBFV0B5=2-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%A8%AD%E5%AE%9A 01HX6HVZ6DK2WH71JVB0J9WPBF=%E6%B3%A8%E6%84%8F-1 h_01K5AI0D3TFIELDTYPEDETECT=ai%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%82%BF%E3%82%A4%E3%83%97%E3%81%AE%E6%A4%9C%E5%87%BA ai-assisted-field-type-detection=ai%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%82%BF%E3%82%A4%E3%83%97%E3%81%AE%E6%A4%9C%E5%87%BA h_01K5AI0D3TLIMITATIONS=%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 limitations=%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01K5AI0D3TIMPORTANT=%E9%87%8D%E8%A6%81-4 identifier-vs-list-of-identifiers=%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E9%81%95%E3%81%84 h_01KYSMJKRA2E13PH2QS671BSKG=%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E9%81%95%E3%81%84 h_01KYSJNEWS5QY5Q13Z11TNJHX1=%E9%87%8D%E8%A6%81-5 reload-source-fields=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E5%86%8D%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF h_01HX6TDNEMJFQM5FA95Y3C1QHD=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E5%86%8D%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF h_01HX6WF7YC014Z7ZX359RB5ZRZ=%E6%B3%A8%E6%84%8F-2 verify-eu-user-inclusion=3-eu%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%8C%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E3%81%8B%E3%81%AE%E7%A2%BA%E8%AA%8D 01HZKZ2T33TYCQ8J59YGDYN7DK=3-eu%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%8C%E5%90%AB%E3%81%BE%E3%82%8C%E3%82%8B%E3%81%8B%E3%81%AE%E7%A2%BA%E8%AA%8D test-the-source-data=4-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 h_01HX6WGD421PCWEWTN5YJ7V42H=4-%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 save-the-source=5-%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98 h_01HYX92EXSJNM5B2PDXEAEBNFS=5-%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98 h_01HYXC06K3ZWQE867NKBT95RFH=%E6%B3%A8%E6%84%8F-3 working-with-existing-sources=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E7%AE%A1%E7%90%86 h_01HPKB2ERS5PK2P2XTC4ZMPCMC=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E7%AE%A1%E7%90%86 edit-the-source-name=%E3%82%BD%E3%83%BC%E3%82%B9%E5%90%8D%E3%81%AE%E7%B7%A8%E9%9B%86 01J1SMACQHFEVAR8ZC6W8T0BAV=%E3%82%BD%E3%83%BC%E3%82%B9%E5%90%8D%E3%81%AE%E7%B7%A8%E9%9B%86 edit-the-source-location=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80%E3%81%AE%E7%B7%A8%E9%9B%86 h_01J1SM789AFJBSD0NG826P98Q4=%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E4%BF%9D%E5%AD%98%E5%A0%B4%E6%89%80%E3%81%AE%E7%B7%A8%E9%9B%86 edit-the-source-structure=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%81%AE%E7%B7%A8%E9%9B%86 h_01J1SNB66WQMBV1GQE4PDQ0NW4=%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%81%AE%E7%B7%A8%E9%9B%86 h_01HPKB2ERTYP6BFAESN3MHZSQG=%E9%87%8D%E8%A6%81-6 permissions=%E5%85%B1%E6%9C%89%E6%A8%A9%E9%99%90 h_01HZHBDPZ8FFQCB9DZ2Q8XSC2R=%E5%85%B1%E6%9C%89%E6%A8%A9%E9%99%90 reference=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HPKB2ERV1KK3J8YX918GCF3M=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 creating-a-dcr-key-folder=dcr%E3%82%AD%E3%83%BC%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%81%AE%E4%BD%9C%E6%88%90 h_01HPKB2ERV7MQJ9CK44T92GK2G=dcr%E3%82%AD%E3%83%BC%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%81%AE%E4%BD%9C%E6%88%90 toplevel-input-folder=%E6%9C%80%E4%B8%8A%E4%BD%8D%E3%81%AE%E5%85%A5%E5%8A%9B%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80 h_01HPKB2ERVPG4R9FHWZPQ8TCZQ=%E6%9C%80%E4%B8%8A%E4%BD%8D%E3%81%AE%E5%85%A5%E5%8A%9B%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80 secondlevel-folder-for-each-data-source=%E5%90%84%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E7%94%A8%E3%81%AE%E7%AC%AC2%E9%9A%8E%E5%B1%A4%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80 h_01HPKB2ERVVFMP81RE8ATZ6SZ8=%E5%90%84%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E7%94%A8%E3%81%AE%E7%AC%AC2%E9%9A%8E%E5%B1%A4%E3%81%AE%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80 privacy-regulations-eu-digital-markets-act=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E8%A6%8F%E5%88%B6 h_01HZHBF0NZDTXAA3MY1A0BPE5E=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E8%A6%8F%E5%88%B6 h_01HZM4EFRJD483NARKDPPPPXCY=%E6%B3%A8%E6%84%8F-4 adding-consent-fields=%E5%90%8C%E6%84%8F%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%BF%BD%E5%8A%A0 h_01HZHBF0NZSDGDYG2ZWNW4KQYD=%E5%90%8C%E6%84%8F%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%81%AE%E8%BF%BD%E5%8A%A0 -when-%E2%80%9Ctrue%E2%80%9D-appsflyer-sends-user-identifiers-for-users-who-have-granted-consent-to-google%C2%A0-when-%E2%80%9Cfalse%E2%80%9D-appsflyer-abstains-from-sending-them=when--true--appsflyer-sends-user-identifiers-for-users-who-have-granted-consent-to-google--when--false--appsflyer-abstains-from-sending-them potential-impact-on-the-audience-size=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E8%A6%8F%E6%A8%A1%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF h_01HZHBF0NZJBSXNBDFZH4YKNSH=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E8%A6%8F%E6%A8%A1%E3%81%B8%E3%81%AE%E5%BD%B1%E9%9F%BF" />
