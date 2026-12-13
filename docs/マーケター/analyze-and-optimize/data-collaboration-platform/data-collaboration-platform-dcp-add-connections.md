---
title: Data Collaboration Platform（DCP） ｜ 接続の追加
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
  created_at: '2024-04-28T13:26:59Z'
  edited_at: '2026-11-18T15:03:08Z'
  id: 24603890457617
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/24603890457617
---
> **概要：** DCPの接続を設定し、データソースの接続やデータの拡充、クラウドストレージやメディアパートナーへのオーディエンス出力を行います。

<div id="about-dcp-connections" />

## DCPの接続について

接続では、DCPへのデータの取り込み方法と、オーディエンスの出力方法を定めます。<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">クラウドサービスの設定</Anchor>後、「**接続を管理**」画面でDCPに接続します。以下の接続タイプを利用できます。

* [**ソース接続**](#create-source-connections)：クラウドストレージやデータウェアハウスから、ファーストパーティデータをDCPに取り込むための接続です。
* [**クラウドストレージ接続**](#create-cloud-storage-connections)：Amazon S3やGoogle Cloud Storage（GCS）のバケットに、オーディエンスを出力するための接続です。
* [**メディアパートナー接続**](#create-media-partner-connections)：広告プラットフォームにオーディエンスを送信し、広告配信に活用するための接続です。
* [**Data & Identity接続**](#create-data-identity-connections)：分散したユーザーデータを統合し、マッチ率を高めてパートナー側のオーディエンスを拡大するための接続です。

DCPで対応するクラウドサービスは、接続の方向によって異なります。接続タイプごとに利用できるサービスは、以下の表で確認できます。

| クラウドサービス | ソース（受信） | クラウドストレージへの出力（送信） |
| --- | --- | --- |
| Amazon S3 | ✓ | ✓ |
| Google Cloud Storage (GCS) | ✓ | ✓ |
| BigQuery | ✓ | - |
| Snowflake | ✓ | - |
| Salesforce Cloud/CRM | ✓ | - |

Amazon S3とGoogle Cloud Storageでは、1つの接続がソース（受信）とクラウドストレージへの出力先（送信）の両方の役割を担います。 S3またはGCSへのソース接続を作成すると、対応するクラウドストレージ（出力）接続も自動作成されます。逆の場合も同様です。

<div id="create-source-connections" />

<Accordion title="ソース接続の作成">

ファーストパーティデータをDCPに取り込むためのソース接続を作成します。

**ソース接続を作成するには：**

1. AppsFlyerで、**コラボレーション** > 「**Data Clean Room**」を開きます。
2. 右上の「**接続を管理**」をクリックします。
3. 「**ソース**」タブを開き、「**+ 新規接続**」をクリックします。  
   <Image align="center" alt="2026-07-27_13-30-46.png" src="https://files.readme.io/dec879432c0b9d6ba4eeec2c175dfce145c99652ccabb02d37f3434627f9310f-49189748198289.png" width="529px" />
4. 続いて、以下の[ソースデータ用のクラウドサービス接続の手順](#ソースデータ用のクラウドサービス接続)に進みます。

ソースの設定時に、ソース接続を直接作成することもできます。手順は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">ソースの作成と管理</Anchor>をご覧ください。

<div id="note" />

> 📘 **注意**
>
> Amazon S3またはGCSへの受信用のソース接続を作成すると、対応する送信用のクラウドストレージ接続も自動作成されます。逆の場合も同様です。 Amazon S3またはGCSの接続を削除すると、もう一方の接続も自動的に削除されます。実際には1つの接続を共有しているため、どちらかのタブで削除すると、その接続を使用しているすべての場所から削除されます。

<div id="cloud-service-connections-for-source-data" />

#### ソースデータ用のクラウドサービス接続

ソース接続は、データソースをDCPに安全に接続するために使用します。「**新規接続**」ダイアログでクラウドサービスを選択し、プロバイダーに応じて以下の情報を入力します。

**BigQuery：** 「**新規接続**」ダイアログに、ソースデータが含まれるBigQueryプロジェクトの「**プロジェクトID**」を入力します。プロジェクトIDは、Google CloudコンソールのBigQueryページで確認できます。

**Snowflake：** 「**新規接続**」ダイアログに、ソースデータが含まれるアカウントの**SnowflakeアカウントID**と「**リージョン**」を入力します。これらの情報は、Snowflakeコンソールの左下にあるアカウント名をクリックして確認します。

**ACCOUNTADMIN** > **Account** > 対象アカウントにカーソルを合わせる > **Copy account identifier**の順に操作します。詳細は、<Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/admin-account-identifier#finding-the-organization-and-account-name-for-an-account">Snowflakeのドキュメント</Anchor>をご覧ください。

<div id="important" />

> 🚧 **重要！**
>
> **Locator**と表示されているIDを確認してください。これは、Snowflakeの送信用接続を作成する際に使用するIDとは**異なります**。

**Amazon S3とGCS：** 「**新規接続**」ダイアログに、AppsFlyerのData Clean Room（DCR）専用として<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services#cloud-storage-buckets-inbound">作成したバケット</Anchor>の名前を入力します。

**Salesforce Cloud/CRM：** <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-integration-with-salesforce-data-cloud">Salesforce接続の設定方法</Anchor>をご覧ください。

<div id="local-file-connection" />

#### ローカルファイル接続

ローカルファイルシステム接続では、コンピューターからDCPにデータファイルを直接アップロードできます。通常はテスト専用の選択肢であり、継続的なデータ取り込みや大規模なデータ取り込みには推奨されません。

<div id="set-up-a-local-file-connection" />

<Accordion title="ローカルファイル接続の設定">

ローカルファイル接続は、サンプルファイルを使ってプラットフォームをテストするために使用します。データの共有を開始する前に、DCPの機能を試して操作に慣れることができます。データの共有には推奨されず、データ保持期間は14日間に制限され、自動化処理には対応していない点に留意してください。

ローカルファイル接続は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#ローカルファイルを使用するソースの保存場所">ソースの作成時に設定</Anchor>できます。

</Accordion>

</Accordion>

<div id="create-cloud-storage-connections" />

<Accordion title="クラウドストレージ接続の作成">

クラウドストレージ接続では、DCPのオーディエンスが更新されるたびに、Amazon S3またはGoogle Cloud Storage（GCS）のバケットへ自動出力できます。

**クラウドストレージ接続を作成するには：**

1. AppsFlyerで、**コラボレーション** > 「**Data Clean Room**」を開きます。
2. 右上の「**接続を管理**」をクリックします。
3. 「**クラウドストレージ**」タブを開き、「**+ 新規接続**」をクリックします。  
   <Image align="center" alt="2026-07-27_13-30-34.png" src="https://files.readme.io/1da10127617317d0ff466433c89712d78c104b6a943b4b669e1d7180d22df958-49189843742609.png" width="533px" />
4. 「**新しいクラウドストレージ接続**」画面が開きます。
5. 「**新しいクラウドストレージ接続**」画面で、クラウドプロバイダーとして**Google Cloud Storage**または「**Amazon Simple Storage**」を選択します。
6. バケット名を入力します。
   * **GCS：**`gs://my-bucket`の形式でGCSバケット名を入力します。
   * **S3：** S3バケット名を入力します。
7. 「**接続をテスト**」をクリックし、DCPからバケットに接続できることを確認します。
8. 「**保存**」をクリックします。新しい接続が、「**クラウドストレージ**」タブの「**自分のクラウドストレージ接続**」に表示されます。

オーディエンスビルダーから、クラウドストレージ接続を直接作成することもできます。手順は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンスの作成と広告配信への活用</Anchor>をご覧ください。

<div id="understand-export-path" />

<Accordion title="出力先パスについて">

オーディエンスを出力するたびに、DCPは以下の固定形式のパスを使用してバケットに書き込みます。

```
<bucket>/dcp-output/audiences/<collaboration-id>/t=<audience_name>_<id>/dt=<YYYY-MM-DD>/v=<version>/<file>.csv
```

**1回の配信で作成されるフォルダの内容例：**

```
s3://af-dcr-example-bucket/dcp-output/audiences/8f3a1c02-44b1-4e9a-9c7d-2b6e1a0f5d3e/t=example_audience_6148a3/dt=2026-07-18/v=1/
  ├── part-00000-a1b2c3d4-e5f6-47a8-9b0c-1d2e3f4a5b6c-c000.csv
  ├── part-00001-a1b2c3d4-e5f6-47a8-9b0c-1d2e3f4a5b6c-c000.csv
  └── _SUCCESS
```

| パスの要素 | 意味 |
| --- | --- |
|  | 接続済みのS3またはGCSバケット。 |
| dcp-output/audiences/ | すべてのオーディエンス出力用に、DCPが自動作成する固定のフォルダ。 |
|  | オーディエンスが属するコラボレーションの一意のID。 DCP内のコラボレーションのURLで確認できます。 |
| t=\_ | オーディエンス名（スペースと特殊文字はアンダースコアに置換）に、一意のIDを付けたもの。これにより、同じ名前のオーディエンスを削除して再作成しても、過去のファイルを上書きしたり、ファイルが競合したりすることはありません。 |
| dt= | 配信日。 |
| v= | このオーディエンスの出力のバージョン番号。新たに配信されるたびに増加します。 |
| part-NNNNN--c000.csv | 今回の配信に含まれる出力ファイルの1つ。以下の「ファイル形式と分割」を参照してください。 |
| \_SUCCESS | すべての分割ファイルの書き込みが完了した時点で作成される、空のマーカーファイル。 |

<div id="note-1" />

> 📘 **注意**
>
> このフォルダ構造は自動的に作成・管理されます。手動で名前や構造を変更しないでください。これらのファイルを読み込む自動処理は、このパスの形式に沿って構築してください。また、不完全な配信データを読み込まないよう、\_SUCCESSが作成されてから分割ファイルを処理してください。

**ファイル形式と分割**

* オーディエンスは常に非圧縮のCSVファイルとして出力されます。列は、`value`（識別子）と`taxonomy`（識別子タイプ）の2つです。
* 規模の大きいオーディエンスは、1つのファイルではなく、`part-00000`、`part-00001`などの連番を付けた複数ファイルで配信される場合があります。デフォルトでは、1ファイルに含まれる行数は最大約500,000行です。
* 1つのファイル内の同じ行に複数タイプの識別子が混在することがあります。必要な識別子は、`taxonomy`列で絞り込んでください。主なtaxonomyの値には、`customer_id`、`mobile_ad_id`、`hashed_email`、`hashed_phone_number_without_plus_sha256`があります。

**例：**

```
value,taxonomy
6f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c,customer_id
1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d,mobile_ad_id
b7e2c9a1f4d6e8b0a2c4d6e8f0a1b3c5d7e9f1a3b5c7d9e0f2a4b6c8d0e2f4a6,hashed_email
c1d3e5f7a9b1c3d5e7f9a1b3c5d7e9f1a3b5c7d9e1f3a5b7c9d1e3f5a7b9c1d3,hashed_phone_number_without_plus_sha256
```

</Accordion>

</Accordion>

<div id="create-media-partner-connections" />

<Accordion title="メディアパートナー接続の作成">

送信用のメディアパートナー接続では、DCPのオーディエンスを対応するメディアパートナーに安全に接続し、各プラットフォームで対象に合わせたキャンペーンを実施できます。メディアパートナーは、オーディエンスの主な配信活用先です。<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-media-partner-connections">各メディアパートナーへの接続の設定方法</Anchor>をご確認ください。

**メディアパートナー接続を作成するには：**

1. AppsFlyerで、**コラボレーション** > 「**Data Clean Room**」を開きます。
2. 右上の「**接続を管理**」をクリックします。
3. 「**メディアパートナー**」タブを開き、「**+ 新規接続**」をクリックします。既存の接続がある場合は、「**メディアパートナー**」に一覧表示されます。
4. 「**新しいメディアパートナー接続**」ダイアログで、対象のメディアパートナーを選択します。
5. 接続名を入力します。
6. 認証情報を使用してメディアパートナーのアカウントにログインし、パートナー側の手順に従ってAppsFlyerのアクセスを許可します。
7. 「**アカウントIDを選択**」をクリックし、この接続で使用するアカウントを選択します。
8. 「**保存**」をクリックします。新しい接続がパートナーの一覧に追加されます。

オーディエンスビルダーから、メディアパートナー接続を直接作成することもできます。手順は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンスの作成と広告配信への活用</Anchor>をご覧ください。

</Accordion>

<div id="create-data-identity-connections" />

<Accordion title="Data & Identity接続の作成">

Data & Identity接続は、分散したユーザーデータを統合し、配信先パートナーとのマッチ率を高めます。これにより、パートナー側のオーディエンス規模を拡大し、キャンペーンの効果を高められます。

#### ID5

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-enrich-sources-with-id5">ファーストパーティデータにID5識別子を付加</Anchor>することで、分散したユーザーデータを統合し、配信先パートナーとのマッチ率を高め、パートナー側のオーディエンスを拡大できます。

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">DCP ｜ クラウドサービスの設定</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">DCP ｜ オーディエンスの作成と広告配信への活用</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-media-partner-connections">DCP ｜ メディアパートナー接続</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-enrich-sources-with-id5">DCP ｜ ID5によるソースへの識別子の付加</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-guide">Data Collaboration Platform（DCP）ガイド</Anchor>

</Accordion>

<div data-zendesk-anchors="about-dcp-connections=dcp%E3%81%AE%E6%8E%A5%E7%B6%9A%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KXX80P91T92MH8KEGHVG3QP1=dcp%E3%81%AE%E6%8E%A5%E7%B6%9A%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KXX80P913HRREW60M6S316PP=create-source-connections h_01KY4HCGBBCD5FZD9RYNNVDYRC=%E6%B3%A8%E6%84%8F source-cloud-service-connections=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E7%94%A8%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E6%8E%A5%E7%B6%9A cloud-service-connections-for-source-data=%E3%82%BD%E3%83%BC%E3%82%B9%E3%83%87%E3%83%BC%E3%82%BF%E7%94%A8%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A6%E3%83%89%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E6%8E%A5%E7%B6%9A h_01KXX80P914VFMH1T6FQF9KC31=%E9%87%8D%E8%A6%81 local-file-connection=%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E6%8E%A5%E7%B6%9A h_01KXX80P91EFCGH3MYV729TGTH=%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E6%8E%A5%E7%B6%9A h_01KXX80P91HG17YTWE15ZWTBZ8=set-up-a-local-file-connection h_01KXX80P91F8TG9FR1XQ7QVNCY=create-cloud-storage-connections h_01KYEP2MX3KQ3BAP7VRSGYTFBB=understand-export-path h_01KYEP2MX3SHFCECTSTHV9RMS4=%E6%B3%A8%E6%84%8F-1 h_01KXX80P91BMB45ETZQSKWJWZB=create-media-partner-connections h_01KXX80P91PS35EG5P5YJB9EHC=create-data-identity-connections h_01KXX80P92BXD3B7ZVT1FC5HCF=id5 h_01KXX80P92WMPPRGD7321TBS7Y=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
