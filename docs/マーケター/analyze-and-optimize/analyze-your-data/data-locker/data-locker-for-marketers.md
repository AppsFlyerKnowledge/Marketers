---
title: マーケター向けData Locker
metadata:
  keywords:
    - Reports
    - Data Locker
    - Advertisers
    - Raw Data
    - Developers
    - Premium
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2019-02-03T12:20:08Z'
  edited_at: '2026-11-10T19:05:03Z'
  id: 360000877538
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/360000877538
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** Data Lockerは、BIシステムへの取り込みに使用するレポートデータをクラウドストレージに送信します。送信先には、AppsFlyer所有のAWSバケット、または自社所有のAWS、GCS、Yandex、BigQuery、Snowflakeのストレージを選択できます。 Data Lockerは、[複数の送信先](/docs/data-locker-for-marketers#multipleconnections-principles-more-than-one-destination)に対応しています。すべてのデータを複数の送信先に送信することも、送信先ごとにデータを分けることも、両方を組み合わせることも可能です。

## 概要

<Image align="center" alt="6133DataLockerForAdvertisers.png" src="https://files.readme.io/820fee89515ccdcdfac2043bcb9fde722ddc8ec852a140ec250378c581d9c375-32966274469649.png" />

Data Lockerで、AppsFlyerから選択したクラウドストレージに配信するデータに含めるアプリ、メディアソース、イベント、レポートを選択します。その後、プログラムを使用してストレージから自社システムにデータを取り込みます。

<div id="data-locker-features" />

<Accordion title="Data Lockerの機能">

| 機能 | 説明 |
| --- | --- |
| [ストレージの選択肢（クラウド）](/docs/data-locker-for-marketers#storage-options) | Data Lockerは、以下のクラウドサービスにデータを送信できます。<ul><li>AWS上のAppsFlyer所有のストレージ</li><li>以下のサービスの<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup">自社所有のストレージ</Anchor>：<ul><li>AWS</li><li>GCS</li><li>Azure Blob</li><li>［Beta機能］Yandex</li><li>BigQuery</li><li>Snowflake</li></ul></li></ul>Data Lockerには、複数の送信先を設定できます。すべて、または一部のデータを[複数の送信先](/docs/data-locker-for-marketers#multipleconnections-principles-more-than-one-destination)に送信できます。<br /><br />**例**<ul><li>レポートの種類ごとにデータを分ける。ローデータをGCSに、集計データをSnowflakeに送信する。</li><li>アプリごとにデータを分け、アプリグループ別に異なるバケットに送信する。</li></ul> |
| 複数アプリへの対応 | アカウント内の1つ、複数、またはすべてのアプリのデータを送信できます。アカウントに追加したアプリを、自動で対象に含めることもできます。 |
| データ取得可能期間 | 14日間 |
| [データの分割方法](/docs/data-locker-for-marketers#app-segregation) | バケット型のクラウドストレージでは、以下の分割方法を選択できます。<ul><li>［デフォルト］**統合：** すべてのアプリのデータをまとめます。データファイル内の各行にあるアプリIDフィールドで、アプリを識別します。</li><li>**アプリ別に分割：** アプリごとに別のフォルダーにデータを格納します。フォルダー名はアプリIDです。</li></ul> |
| データ形式の選択肢 | <ul><li>バケット型のクラウドストレージの場合：<ul><li>CSV</li><li>Parquet</li><li><Anchor target="_blank" href="/marketers/ja/docs/adobe-experience-platform-aep-integration-with-appsflyer-data-locker">Adobe</Anchor></li></ul></li><li>データウェアハウス</li></ul> |
| データの更新頻度・反映時間 | 更新頻度・反映時間は、レポートの種類によって異なります。<ul><li>**時間単位：** データが継続的に生成されます。例えば、インストールやアプリ内イベントのデータは、AppsFlyerがイベントを受信してから数時間以内に書き込まれます。</li><li>**日次：** アンインストールなどのレポートは日次で生成され、翌日に取得できます。</li><li>**バージョン管理対応：** 同じ期間のレポートが複数回生成される場合に、バージョンを管理します。</li></ul> |

</Accordion>

<div id="reports-available-via-data-locker" />

<Accordion title="Data Lockerで取得できるレポート">

<Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports">Data Lockerで取得できるレポート</Anchor>

</Accordion>

<div id="set-data-locker-report-settings" />

## Data Lockerのレポート設定

Data Lockerを設定するには、以下の手順でクラウドサービスに接続し、出力設定とレポートの内容を指定します。

<div id="1-set-up-your-cloud-service" />

<Accordion title="1. クラウドサービスの設定">

Data Lockerは、1つ以上のクラウドサービスに接続できます。 Data Lockerで使用するための設定手順は、以下を参照してください。

* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#aws-storage">AWS</Anchor>バケット
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#gcs-storage">GCS</Anchor>バケット
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#beta--azure-storage">Azure</Anchor> Blob
* ［Beta機能］<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#yandex">Yandex</Anchor>バケット
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#bigquery">BigQuery</Anchor>データウェアハウス
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#snowflake">Snowflake</Anchor>データウェアハウス

**注意** Data Lockerを契約せずにコホート分析やSKANのデータを取得する場合も、マーケター所有のクラウドストレージの設定手順を完了する必要があります。

</Accordion>

<div id="2-add-a-connection-to-your-cloud-service" />

<Accordion title="2. クラウドサービスへの接続の追加">

クラウドサービスのアカウントをData Lockerで使用できるよう設定したら（上記の「クラウドサービスの設定」を参照）、そのアカウントの認証情報でData Lockerに接続を作成します。接続は最大2つまで作成できます。

<div id="note" />

> 📘 **注意**
>
> デフォルトでは、アカウントごとに**Data Lockerの接続を最大2つ**作成できます。さらに接続が必要な場合は、担当のカスタマーサクセスマネージャー（CSM）にお問い合わせください。

クラウドサービスへの接続を作成するには、以下の手順を実行します。

1. AppsFlyerのサイドメニューから、**出力** > **Data Locker**に移動します。
2. 右側にある**New connection**をクリックします。
3. **Connection name**に接続名を入力します。半角英小文字、数字、ハイフンのみを使用してください。
4. 接続するクラウドサービスのアイコンをクリックします。
5. 選択したサービスに応じて、以下の接続情報を入力します。

   <div id="aws-cloud-bucket-connection" />

   <Accordion title="AWSクラウドバケットへの接続">

   AWSの接続を設定する前に、AWSバケットを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#aws-storage">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. AWS S3のバケット名を入力します。 `af-`プレフィックスは必須です。手動で入力してください。
   2. **Test connection**をクリックします。
   3. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   4. **Make this connection compatible with Adobe Experience Platform**を選択するかどうかを指定します。選択した場合は、**保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。
   5. **保存**をクリックします。

   </Accordion>

   <div id="gcs-cloud-bucket-connection" />

   <Accordion title="GCSクラウドバケットへの接続">

   GCSの接続を設定する前に、GCSでバケットを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#gcs-storage">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. **GCS bucket name**にGCSのバケット名を入力します。
   2. **Test connection**をクリックします。
   3. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   4. **Make this connection compatible with Adobe Experience Platform**を選択するかどうかを指定します。 選択した場合は、**保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。
   5. **保存**をクリックします。

   </Accordion>

   <div id="azure-cloud-bucket-connection" />

   <Accordion title="Azureクラウドバケットへの接続">

   Azureの接続を設定する前に、Azureでストレージアカウントを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#beta--azure-storage">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. **Connection name**、**Storage account name**、**Key**を入力します。
   2. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   3. **Make this connection compatible with Adobe Experience Platform**を選択するかどうかを指定します。 選択した場合は、**保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。
   4. **保存**をクリックします。

   </Accordion>

   <div id="yandex-cloud-bucket-connection" />

   <Accordion title="Yandex Cloudバケットへの接続">

   AWSの接続を設定する前に、Yandexでサービスアカウントを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#yandex">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. **Bucket name**、**Access key**、**Secret key**を入力します。
   2. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   3. **Make this connection compatible with Adobe Experience Platform**を選択するかどうかを指定します。 選択した場合は、**保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。
   4. **保存**をクリックします。

   </Accordion>

   <div id="bigquery-data-warehouse-connection" />

   <Accordion title="BigQueryデータウェアハウスへの接続">

   BigQueryの接続を設定する前に、BigQueryでデータセットを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#bigquery">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. BigQueryのプロジェクトIDとデータセット名を入力します。
   2. **Test connection**をクリックします。
   3. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   4. **保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。

   </Accordion>

   <div id="snowflake-data-warehouse-connection" />

   <Accordion title="Snowflakeデータウェアハウスへの接続">

   Snowflakeの接続を設定する前に、Snowflakeでアカウントを作成します。手順は<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#snowflake">こちら</Anchor>を参照してください。

   接続の設定手順：

   1. SnowflakeのリージョンとアカウントIDを入力します。
   2. **Test connection**をクリックします。
   3. バケットのパスが無効であることを示すエラーメッセージが表示されていないことを確認します。
   4. **保存**をクリックして、[全体に適用するフィルターの選択](#select-global-level-filters)に進みます。

   </Accordion>

6. **保存をクリックします。** **Report output settingsセクション**が表示されます。

<div id="note-1" />

> 📘 **注意**
>
> 接続の作成・更新・削除の有無と変更を行ったユーザーは、[監査ログ](#track-connection-changes-in-the-audit-log)で確認できます。

</Accordion>

<div id="3-set-the-report-output-settings" />

<Accordion title="3. レポート出力の設定">

クラウドサービスへの接続を設定したら、Data Lockerのレポート出力の全般設定を行います。**クラウドサービスがBigQueryまたはSnowflakeの場合、この手順は省略できます**。

1. **Report output settings**セクションで、フォルダー構造（[データの分割方法](/docs/data-locker-for-marketers#app-segregation)）を選択します。
   * <strong>Unified（</strong>デフォルト）：すべてのアプリのレコードをレポートファイルに含めます。
   * **Segregated by app：** アプリごとに専用のレポートファイルを作成します。
2. レポートのファイル形式を、Parquet（デフォルト）またはCSVから選択します。
3. レポートファイルの圧縮方式を選択します。
   * Snappy（Parquetファイルのみで利用可能）
   * GZIP
4. ファイルの最大行数を、1万、2万5千、5万、10万、20万、50万から選択します。 行数を多くするとファイル数は減りますが、ファイルサイズは大きくなります。

   <div id="note-2" />

   > 📘 **注意**
   >
   > **Expected path**で、レポートのパスのパターンを確認します。注意：実際のパスは、表示と異なる場合があります。


</Accordion>

<div id="select-global-level-filters" />

<Accordion title="4. 全体に適用するフィルターの選択">

全体に適用するフィルターでは、**アプリ、地域、メディアソースでレポートを絞り込めます**。これらのフィルターは、Data Lockerアカウント内のほとんどのレポートに適用されますが、レポート単位でも設定できます（後述の[レポート単位のフィルターの選択](#select-the-report-level-filters)を参照）。同じフィルターを両方に設定した場合は、レポート単位のフィルターが優先されます。

フィルターを適用するには、以下の手順を実行します。

1. **レポート**セクションでフィルターをクリックし、レポートに含める項目を選択します。 例えば、<Image alt="Untitled.png" src="https://files.readme.io/817568835d9f564c139dca673bf30f570f3f4984deb466b91509404b10634ef4-34623601353745.png" width="53px" />**Apps**フィルターをクリックし、レポートに含めるアプリを選択します。
2. 次に、Enter（⏎）ボタンをクリックします。

</Accordion>

<div id="5-select-the-report" />

<Accordion title="5. レポートグループの選択">

クラウドサービスで取得するレポートを選択します。レポートはグループごとに一覧表示されます。レポートグループ名をクリックすると、グループを展開・折りたたみできます。

* レポートを選択するには、 <Image alt="down.png" src="https://files.readme.io/3f59bcc54434374270c0099394a740cc650a3b4a1be0f3f34d298be1ebcad40c-34623601355409.png" width="20px" /> をクリックしてレポートグループを展開します。グループ内の各レポートについて、以下の情報が表示されます。
  * **Report Name：** レポートのタイトル。
  * **Dataset Name：** レポートのレコードが含まれるデータセットの名前。
  * **Data Freshness：** 新しいレコードによるレポートの更新頻度（時間単位、日次、バージョン管理方式など）。
  * **Fields：** 選択可能なフィールドの総数に対して、レポートに選択したフィールド（列）の数。

</Accordion>

<div id="customize-or-duplicate" />

<Accordion title="6. レポートのカスタマイズまたは複製">

レポートグループから1つ以上のレポートを選択したら、**元のレポートをカスタマイズ**するか、複製して**別のカスタマイズ用コピーを作成**できます。これにより、元のバージョンに影響を与えずに、用途に応じたフィールドとフィルターを設定できます。

**方法A：元のレポートをカスタマイズ**

1. レポート名の横にある<Image alt="customize.png" src="https://files.readme.io/35f4653b944cd5dc81c6de76f8dcacd9c3413ea49915ba2b5865a244ede3c4b6-35437232722833.png" width="20px" />**Customize**ボタンをクリックします。
2. レポートエディターが開き、フィールドの選択とフィルターの適用を行えます。
3. 変更内容は、元のレポートの設定に保存されます。

*注意：この操作により、クラウドストレージへのレポートの配信内容が変更されます。*

**方法B：レポートを複製**

* レポート名の横にある<Image alt="Untitled 2.png" src="https://files.readme.io/b3792460554dedede76f7d78346490280d3bfe00d38696a04c6d8f6f283e0f20-34623592674321.png" width="5px" />をクリックします。
* ドロップダウンメニューから<Image alt="duplicate2.png" src="https://files.readme.io/d8fbf09b3a8e3839f80a0a4fec90e0360dc1c2a4a066bf58438364c0d8a15c65-35439088509073.png" width="17px" />**Duplicate**を選択します。
* レポートのコピーが作成され、名前の先頭に`copy_of_`が付加されます。
* 複製したレポートは編集モードで開き、さらにカスタマイズできます。

*ヒント：用途に応じてレポートのバリエーションを作成する場合は、複製が便利です。*

カスタマイズまたは複製を選択したら、次の手順に従ってレポートのフィールドを設定します。

</Accordion>

<div id="6-select-the-report-fields" />

<Accordion title="7. レポートのフィールドの選択">

レポートをカスタマイズまたは複製した後は、含めるデータフィールドを指定します。各レポートには、利用可能なフィールドがすべて用意されています。分析や連携に必要なフィールドだけを選択できます。デフォルトではすべてのフィールドが選択されていますが、手動で必要なフィールドに絞り込めます。

レポートに含めるフィールドを選択するには：

1. 選択したレポートのダイアログで、**Fields**タブの各フィールドにカーソルを合わせると、説明を確認できます。

   <Image align="center" alt="HQ1_2024-08-26_15.44.23.png" src="https://files.readme.io/293d227464e3907982e0c82187915ee1b16386a4111e83ebd8db065ade64a48b-34623601367697.png" />
2. 含めるフィールドにチェックを入れ、除外するフィールドのチェックを外します。
3. **適用**をクリックして、設定を保存します。

**別のレポートからのフィールド選択のコピー**

別のレポートのフィールド選択をコピーし、それを基にフィールドを選択・解除して調整できます。

1. **Fields**タブで、任意のフィールドの選択を解除します。
2. **Pull schema from report**をクリックします。
3. フィールド選択のコピー元のレポートを選択します。
4. 引き続き、フィールドの選択・解除を行います。
5. レポートの元のフィールド選択に戻すには、<Image alt="Untitled 4.png" src="https://files.readme.io/dda26e3d18c52049cf92d7862a87ce7a46e6a00c349afd70dfe6d1809e00b89e-34623601369361.png" width="15px" />**Refresh**をクリックします。

</Accordion>

<div id="7-select-the-reportlevel-filters" />

<Accordion title="8. レポート単位のフィルターの選択">

レポート単位のフィルターでは、**アプリ、メディアソース、その他の項目で、個々のレポートを絞り込めます**。アカウント内のすべてのレポートに適用するフィルターも設定できます。[全体に適用するフィルターの選択](#select-global-level-filters)を参照してください。レポート単位のフィルターは、デフォルトでは全体のフィルター設定に従いますが、選択したレポートにのみ適用する個別の設定に変更できます。

特定のレポートに適用するフィルターを選択するには：

1. カスタマイズするレポートにカーソルを合わせます。
2. <Image alt="Untitled 2.png" src="https://files.readme.io/b3792460554dedede76f7d78346490280d3bfe00d38696a04c6d8f6f283e0f20-34623592674321.png" width="6px" />をクリックして操作メニューを開き、<Image alt="Untitled 3.png" src="https://files.readme.io/c27f864253e6749f883047b4529ad292153500db5aebd452568a6aa04407472e-34623601366033.png" width="20px" />**Edit report**を選択します。
3. **Filters**タブを開きます。全体のフィルター設定が反映されています。
4. フィルターをクリックし、レポートに含める項目を選択します。例えば、<Image alt="Untitled.png" src="https://files.readme.io/817568835d9f564c139dca673bf30f570f3f4984deb466b91509404b10634ef4-34623601353745.png" width="53px" />**Apps**フィルターをクリックし、レポートに含めるアプリを選択します。
5. Enter（⏎）ボタンをクリックします。選択内容は、全体の設定より優先されます。
6. （任意）**Inapps**レポートでは、**In-app event**フィルターを設定できます。選択するイベント名を正確に入力します。
7. **適用**をクリックして、設定を保存します。

</Accordion>

<div id="8-remove-legacy-fields" />

<Accordion title="9. 旧フィールドの削除">

旧フィールドとは、以前はレポートのスキーマに含まれていたものの、現在は除外されているフィールドです。レポートに必要な情報だけを含めるため、これらのフィールドの削除を推奨します。変更する前に、既存の処理や連携がそれらのフィールドに依存していないことを確認してください。

**特定の旧フィールドを削除するには：**

1. **Legacy fields**タブを開きます。
2. **Include legacy fields in the report**をオンにします。
3. 除外するフィールドの選択を解除します。
4. **適用**をクリックします。
5. 接続設定を保存します。

**すべての旧フィールドを削除するには：**

1. 旧フィールドのタブを開きます。
2. **Include legacy fields in the report**をオフにします。

<div id="note-3" />

> 📘 **注意**
>
> 旧フィールドを含めたいのに、一覧がグレーアウトしてロックされている場合は、担当のカスタマーサクセスマネージャーにお問い合わせください。

<div id="non-empty-legacy-fields" />

#### 値が入っている旧フィールド

旧フィールドのほとんどは、空欄または`null`です。ただし、一部には値が入っていても、以下のいずれかの理由で旧フィールドとして扱われるものがあります。

* 名前が変更され、別の名前でレポートに含まれている。
* 廃止され、レポートのスキーマから除外されている。

[値が入っている旧フィールドの一覧をダウンロード（CSV）。](https://docs.google.com/spreadsheets/d/e/2PACX-1vRzJr2IgKTHKq_6IFX-PFFv6_89ixtlbGZ9RNH134TniGlWa_M-85D1L2E7LhzQrDjictnSnNNnN2mm/pub?output=csv)

</Accordion>

<div id="9-save-the-connection" />

<Accordion title="10. 接続の保存">

**保存**をクリックすると、3時間以内にクラウドサービスへ初回のデータが書き込まれます。その後のデータ更新スケジュールは、レポートによって異なります。

<div id="important" />

> 🚧 **重要**
>
> Data Lockerの設定変更が反映されるまで、最大3時間かかります。

</Accordion>

<div id="set-user-permissions" />

## ユーザー権限の設定

適切な権限を持つ**管理者**と**チームメンバー**の両方が、Data Lockerにアクセスできます。

* **管理者**は、Data Lockerページへのアクセス、すべての接続の作成・管理、編集者の追加、既存の接続の所有者の割り当てを行えます。
* **チームメンバー**は、Data Lockerページにアクセスし、自分が所有する既存の接続を編集したり、新しい接続を作成したりできます。アカウント所有者であっても、所有者や編集者の設定といった所有権の管理は**できません**。

<div id="manage-data-locker-access-and-ownership-admins" />

### Data Lockerへのアクセスと所有権の管理（管理者）

<div id="give-data-locker-access" />

#### Data Lockerへのアクセス権限の付与

* チームメンバーにData Lockerへのアクセス権限を付与するには、Data Lockerが**Manage**に設定されたロールを割り当てます。

<div id="manage-ownership-and-editors" />

#### 所有者と編集者の管理

既存の接続の所有権を移譲するか、チームメンバーを編集者として追加するには：

1. 接続内の3点メニュー<Image alt="3 dots icon.png" src="https://files.readme.io/a43c9bec16ef919203a2535aee8aa1f284fb3db7851d5e61245163fe2d8b08cb-22469580700177.png" width="1.18%" />をクリックします。
2. **Manage ownership**を選択します。
3. 接続の所有者を変更するか、編集者を追加します。

<div id="review-filters-after-changing-ownership" />

#### 所有者変更後のフィルターの確認

Data Lockerの接続の所有者を、データアクセスに制限のあるユーザー（アプリ、メディアソース、代理店、国などの制限）に変更すると、既存の[全体のフィルター](#select-global-level-filters)または[レポート単位のフィルター](#7-select-the-reportlevel-filters)が、新しい所有者の権限に合わせてリセットされる場合があります。

所有権を移譲した後は、フィルターを確認し、接続のデータ範囲が意図したとおりになっていることを確認してください。

データアクセスの制限については、<Anchor target="_blank" href="/marketers/ja/docs/user-management#データへのアクセス">ユーザー管理 > データアクセス</Anchor>を参照してください。

<div id="note-4" />

> 📘 **注意**
>
> AF AWSの接続には、管理者であっても**Manage ownership**の選択肢がありません。AF AWSの接続を編集、削除、新規作成できるのは管理者のみであるためです。これは、バケットの認証情報の漏えいを防ぐための措置です。

<div id="data-storage-architecture" />

## データの保存構造

<div id="zd-overview" />

<div id="overview" />

<Accordion title="概要">

保存先がクラウドストレージかデータウェアハウスかによって、データの構造が異なります。ここで説明するフォルダー構造は、ストレージ（バケット）に適用されます。データウェアハウスでは、フォルダーへの言及はビューを指すものとしてお読みください。

データは、選択したストレージに書き込まれます。クラウドストレージの場合、AWS上のAppsFlyer所有のストレージ、またはAWS、GCS、Yandex上の自社所有のストレージを使用します。保存先はいつでも変更でき、すべて、または一部のデータを複数の保存先に送信することもできます。

クラウドバケット内のデータは、レポートの種類、日付、時刻に基づく階層的なフォルダー構造で整理されます。以下の図に、この構造の例を示します。

<Image align="center" alt="DLFolderOVerview.png" src="https://files.readme.io/78f360ec1df72253e5b2cd725f3eecf4e17548a7f06b544a94a75a2c319d77a0-18107910420369.png" />

各レポートのデータは、そのレポートに対応する時間別のhフォルダーに格納されます。

* 時間別フォルダーの数は、レポートの更新・反映方式（時間単位、日次、バージョン管理方式）によって異なります。
* データは、ParquetまたはCSV形式のファイルで提供され、Snappy圧縮、GZIP圧縮、非圧縮のいずれかとなります。
* データファイルは、列（フィールド）で構成されます。
* <Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports#user-journey">ユーザージャーニーレポート</Anchor>のスキーマ（フィールド構成）は共通で、選択したフィールドによって決まります。その他のレポートにはそれぞれ固有のフィールドがあり、スキーマレスレポートとも呼ばれます。利用可能なレポートと各レポートの仕様へのリンクは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports#user-journey">Data Lockerのマーケター向けレポート</Anchor>を参照してください。

</Accordion>

<div id="folder-structure" />

<Accordion title="フォルダー構造">

| フォルダー | 説明 |
| --- | --- |
| サブスクリプションID | <Image alt="DataLockerFolders.png" src="https://files.readme.io/0cda5728e48dab772878cad13ed3b81168f152e1bf01604ac45b700af804dd16-32966264039185.png" width="439px" /><ul><li>バケットの最上位フォルダーは、ストレージの所有者とクラウドサービスによって異なります。通常はサブスクリプションIDですが、Cyberduckなどを使用する場合は、IDがブックマークに設定され、フォルダー構造に表示されないことがあります。</li><li>*data-locker-hourly*フォルダーに、レポートのトピックが格納されます。この階層より上のフォルダーは、バケットの所有者とクラウドサービスによって異なります。</li></ul>**バケットの所有者とクラウドサービス別のフォルダー構造の例**<ul><li>**AppsFlyerのバケット**：&lt;af-ext-reports>/&lt;unique\_identifier>/&lt;data-locker-hourly></li><li>**自社のAWSバケット**：*&lt;af-datalocker-your bucket prefix>/&lt;generated-home-folder>&lt;subscription-id>*</li><li>**自社のGCSバケット：** &lt;your bucket name>/&lt;generated-home-folder>/&lt;subscription-id></li></ul> |
| トピック（t） | レポートの対象に応じた種類。 |
| 日付（dt） | 対象データの日付。ローデータでは、イベントが発生した日付を意味します。集計データでは、レポートの対象日を意味します。 |
| 時刻（hまたはversion） | 日付フォルダーは、レポートの種類に応じて<strong>時間別（h）</strong>または**version**フォルダーに分かれます。<br /><br />**<span id="hourly-folders"></span>時間別フォルダー**<br /><br />hフォルダーは、AppsFlyerがデータを受信した時刻に対応します。例えば、14:00～15:00 UTCに受信したインストールイベントは、h=14のファイルに書き込まれます。注意 AppsFlyerがデータを受信してからData Lockerにhフォルダーが書き込まれるまで、約1～3時間の遅延があります。例えば、h=14フォルダーは1時間後の15:00 UTCに書き込まれます。<br /><br />**時間別フォルダーの特徴**：<ul><li>0～23の番号が付いた、24個のhフォルダーがあります。例えば、h=0、h=1などです。</li><li>遅延データ用のh=lateフォルダーには、午前0時を過ぎて到着した前日のイベントが含まれます。翌日の00:00～02:00 UTCに到着したイベントが対象です。例えば、月曜日の08:00 UTCにアプリがインストールされ、そのイベントが火曜日の01:00 UTCに到着した場合、月曜日のlateフォルダーに書き込まれます。</li><li>02:00 UTCを過ぎて到着したデータは、実際の到着日時に対応するフォルダーに書き込まれます。</li><li>h=lateフォルダーのデータも、必ず取り込んでください。このデータは、他のフォルダーには含まれません。</li><li>\_temporaryフォルダー：hフォルダー内に、一時フォルダーが生成される場合があります。一時フォルダーとそのサブフォルダーは無視してください。例：/t=impressions/dt=2021-04-11/h=18/**\_temporary**。</li></ul>**日次レポート**<ul><li>日次更新のローデータレポートは、h=23フォルダーに保存されます。アンインストールレポートは通常h=2フォルダーに入りますが、他のフォルダーに入る場合もあります。</li><li>コホートとIncrementalityのレポートは、dtフォルダー直下に保存されます。</li><li>バージョン管理対応のレポートには、このセクションで説明する別の規則が適用されます。</li></ul>**UTC以外のタイムゾーンを使用するアプリの、時間別レポートに関する留意点。**<br /><br />特定の暦日のデータをすべて取得するには、以下のようにアプリのタイムゾーンでの1日に対応するフォルダーを取り込む必要があります。<ul><li>**東半球のタイムゾーン**：特定の暦日のデータをすべて取得するには、UTCの日時に対応するフォルダーを取り込みます。例：アプリのタイムゾーンがUTC+10（オーストラリアのシドニー）の場合。火曜日（シドニー）の時間別データをすべて取得するには、月曜日のh=14～23とlate、火曜日のh=0～13および14～15を取り込みます。火曜日のh=14～15も必要なのは、なぜでしょうか？一部のデータは遅れて到着する場合があります。そのため、h=14～15フォルダーには、遅れて到着したイベントが含まれる可能性があります。アプリのタイムゾーンでの暦日に合うように、UTCのevent\_timeを絞り込む必要があります。</li><li>**西半球のタイムゾーン：** 特定の暦日のデータをすべて取得するには、UTCの日時に対応するフォルダーを取り込みます。例：アプリのタイムゾーンがUTC-7（ロサンゼルス）の場合。火曜日（ロサンゼルス）の時間別データをすべて取得するには、火曜日のh=7～23とlate、水曜日のh=0～6および7～8を取り込みます。水曜日のh=7～8も必要なのは、なぜでしょうか？一部のデータは遅れて到着する場合があります。そのため、h=7～8フォルダーには、遅れて到着したイベントが含まれる可能性があります。アプリのタイムゾーンでの暦日に合うように、UTCのevent\_timeを絞り込む必要があります。</li></ul>**<span id="version-folders"></span>バージョンフォルダー**<br /><br />一部のレポートでは、バージョン管理に対応しています。同じ日付について、更新されたデータが複数回提供されます。遅れて到着するデータや、より正確なデータによって更新が続くことがあるため、同じレポートに複数のバージョンが存在し、最新のものが最も正確です。<br /><br />各日付のレポートは、その日付のバージョンフォルダーに格納されます。各バージョンは個別のフォルダーに入り、レポートを一意に識別するエポックタイムスタンプがフォルダー名に使用されます。<br /><br />データの取り込み処理では、過去の日付にデータが書き込まれる可能性を考慮する必要があります。例えば、1月14日に1月1日のフォルダーへデータが書き込まれる場合があります。自社所有のバケットを使用する場合は、クラウドサービスの通知を使って取り込み処理を開始することを検討してください（<Anchor target="_blank" href="https://docs.aws.amazon.com/AmazonS3/latest/userguide/NotificationHowTo.html">AWS</Anchor> \| <Anchor target="_blank" href="https://cloud.google.com/storage/docs/pubsub-notifications">GCS</Anchor>）。 |

</Accordion>

<div id="app-segregation" />

<Accordion title="アプリ別の分割">

バケット型のクラウドストレージでは、選択したすべてのアプリを含む統合データファイル、またはアプリごとに分かれたフォルダーでデータが提供されます。以下の表のように、hフォルダー内で分割されます。

| 分割方法 | 説明 |
| --- | --- |
| ［デフォルト］統合 | すべてのアプリのデータを、統合されたデータファイルで提供します。取り込み時には、各行のapp\_idフィールドでアプリを区別します。<br /><br /><strong>h=2フォルダー内のデータファイルの例</strong><br /><br />![UnifiedByApp.png](https://files.readme.io/dbc39c2ce99c1ff607fd553b9c9034e55728c102f31fd18a501cc00910267b28-18107874522513.png)<br /><br />データファイルの命名規則はunique\_id.gzです。<ul><li>データの取り込み処理では、以下を守ってください。<ul><li>\_SUCCESSフラグが設定された後に、データを取り込む。</li><li>フォルダー内の<em>.gz</em>拡張子を持つすべてのファイルを取り込む。パート番号に基づくロジックで取り込み処理を構築しない。</li></ul></li></ul> |
| アプリ別に分割 | フォルダー内に、アプリごとのサブフォルダーがあります。各アプリのデータファイルは、そのアプリのフォルダー内に格納されます。以下の図では、h=19フォルダー内にアプリごとのフォルダーがあります。各アプリフォルダーには、そのアプリのデータファイルが入っています。注意データファイルにはapp\_idが含まれないため、フォルダーからapp\_idを特定する必要があります。<br /><br />![DLSegregateByApp.png](https://files.readme.io/90639507da82f7dafacfa5bfb67fa96a8277747cd0eee226d74498bf5ff16869-32966264040977.png)<br /><br />各アプリフォルダー内の命名規則はunique\_id.gzです。<ul><li>データの取り込み処理では、以下を守ってください。<ul><li>\_SUCCESSフラグが設定された後に、データを取り込む。</li><li>フォルダー内の*.gz*拡張子を持つすべてのファイルを取り込む。パート番号に基づくロジックで取り込み処理を構築しない。</li></ul></li></ul>制限事項：この方法は、ユーザーベースのアトリビューションのレポートでは利用できません。 |

</Accordion>

<div id="data-files" />

<Accordion title="データファイル">

データファイルの構成は、分割方法によって異なります。

<table><thead><tr><th>内容</th><th colspan="2">詳細</th></tr></thead><tbody><tr><td>完了フラグ</td><td colspan="2"><p>特定のhフォルダーへのデータの書き込みがすべて完了すると、最終ファイル（完了）フラグが設定されます。 </p><ul><li>_SUCCESSフラグの存在を確認するまで、フォルダー内のデータを読み込まないでください。</li><li>書き込むデータがなく、フォルダーが空の場合も、_SUCCESSフラグは設定されます。</li><li>注意アプリ別に分割する場合、フラグは個々のアプリフォルダーではなく、hフォルダーに設定されます。前のセクションの図を参照してください。 </li></ul></td></tr><tr><td>ファイルの種類</td><td colspan="2"><ul><li>データは、ParquetまたはCSV形式のファイルで提供され、Snappy圧縮、GZIP圧縮、非圧縮のいずれかとなります。</li><li>解凍後のデータファイルは、設定に応じてParquetまたはCSV形式になります。</li></ul></td></tr><tr><td>列の順序（CSVファイル） </td><td colspan="2"><p>CSVファイルでは、レポート内のフィールドの順序は常に同じです。新しいフィールドは、既存のフィールドの右側に追加されます。 </p><p>関連する留意点： </p><ul><li>ユーザージャーニーレポートの列構成は共通です。そのため、異なる種類のレポートにも同様のデータ取り込み処理を使用できます。レポートに含めるフィールドは選択できます。各フィールドの意味は、<a href="./raw-data-field-dictionary" target="_blank">ローデータのフィールド一覧</a>に記載されています。</li><li>レポートの提供状況のセクションでFFと記載されたレポートは、共通の列構成には従いません。 </li></ul></td></tr><tr><td>フィールドへの値の入力に関する留意点</td><td colspan="2"><p><strong>空欄または空のフィールド：</strong>一部のフィールドは<em>null</em>または空欄になります。そのレポートの文脈では、表示するデータがないことを意味します。通常、<em>null</em>は、レポートとアプリの種類に照らして、そのフィールドに値が入力されないことを意味します。空欄「""」は、その文脈で該当するフィールドではあるものの、入力するデータが見つからなかったことを意味します。 </p><p>メディアソースがrestrictedの場合、制限対象のフィールドはnullになります。 </p><p>全体として、nullと空欄は、どちらも利用できるデータがないという意味で同じように扱ってください。 </p><p><strong>タイムゾーンと通貨</strong></p><p>アプリ固有のタイムゾーンと通貨の設定は、Data Lockerに書き込まれるデータには影響しません。以下が適用されます。 </p><ul><li> <strong>タイムゾーン</strong>：日付と時刻はUTCです。</li><li> <strong>通貨</strong>：event_revenue_usdフィールドはUSDです。</li></ul><p><strong>カンマを含む値</strong>：カンマを含む値は、<code>`"iPhone6,1"`</code>のように二重引用符`"`で囲まれます。</p></td></tr></tbody></table>

</Accordion>

<div id="storage-options" />

<Accordion title="ストレージの選択肢">

<div id="caution" />

> ❗️ **注意**
>
> マーケター所有のストレージを使用する場合：
>
> * GDPRなどのデータプライバシー規制、およびアドネットワーク / SRNのデータ保持ポリシーに準拠していることを確認してください。
> * マーケター所有のストレージを使用して、第三者にデータを送信しないでください。

* データは、以下のいずれかの所有者のストレージに書き込まれます。
  * AppsFlyerのストレージ
  * 顧客のストレージ（AWS、GCS、Azure、Yandex、BigQuery、Snowflake）
* ストレージの選択は、いつでも変更できます。
* ストレージを変更すると、以下の処理が行われます。
  * 1時間以内に、新たに選択したストレージへの書き込みが開始されます。
  * 7日間の移行期間中は、既存のストレージへの書き込みも継続します。移行期間の終了時刻は、管理画面に表示されます。移行期間中に、データの取り込み処理を更新してください。必要に応じて、移行期間を再開したり、AppsFlyerのバケットに戻したりできます。
  * **ストレージの変更**：複数ストレージの機能で複数の送信先に同時配信することで、ストレージ間の移行を行えます。移行とテストが完了したら、不要になった保存先を削除します。

|  | AppsFlyer所有のストレージ（AWS） | マーケター所有のストレージ（GCS、AWS、Azure、Yandex、BigQuery、Snowflake） |
| --- | --- | --- |
| バケット名 | AppsFlyerが設定 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#gcs-storage">GCS</Anchor>：制限なし</li><li><Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup#aws-storage">AWS</Anchor>：自社で設定。先頭にaf-が必要です。</li></ul>例：`af-datalocker-your-bucket-name` |
| ストレージの所有者 | AppsFlyer | マーケター |
| ストレージのプラットフォーム | AWS | AWS、GCS、Azure、Yandex、BigQuery、Snowflake |
| データにアクセスするための認証情報 | AppsFlyerアカウントの管理者が、Data Lockerの管理画面で確認可能 | AppsFlyerは保持しません。クラウドサービスから提供された認証情報を使用してください。 |
| データ保持期間 | 14日後にデータを削除 | マーケターの責任 |
| データ削除要求への対応 | AppsFlyerの責任 | マーケターの責任 |
| セキュリティ | AppsFlyerがストレージを管理します。顧客は読み取り権限を持ちます。 | マーケターがストレージを管理します。<ul><li>**AWS**：AppsFlyerには、バケットのGetObject、ListBucket、DeleteObject、PutObject権限が必要です。バケットはAppsFlyer専用にしてください。他の用途には使用しないでください。</li><li>**GCS**：<Anchor target="_blank" href="/marketers/ja/docs/data-locker-cloud-service-setup">GCSの設定記事</Anchor>を参照してください。</li></ul> |
| ストレージ容量 | AppsFlyerが管理 | マーケターが管理 |
| バケットポリシーによるVPCエンドポイントのアクセス制御 | 該当なし | ［任意］AWSでバケット単位のVPCエンドポイントセキュリティを設定する場合は、AppsFlyerのサーバーを許可リストに追加する必要があります。 |

<div id="notice-to-security-officers-in-the-case-of-customer-controlled-storage" />

#### **顧客が管理するストレージについての、セキュリティ担当者向けの説明**

留意点：

* バケットまたは送信先は、AppsFlyer専用です。同じ送信先に、他のサービスなどからデータを書き込まないでください。
* データは、AppsFlyerによる書き込みから25時間後に、送信先から削除できます。
* 送信先に書き込まれるデータは、AppsFlyerのサーバーにすでに存在するデータのコピーです。元のデータは、AppsFlyerの保持ポリシーに従ってサーバーに保持されます。
* 技術的な理由で、データを削除して再度書き込む場合があります。そのため、削除権限と一覧表示権限が必要です。どちらの権限も、お客様にとってセキュリティ上のリスクとはなりません。一覧表示については、このバケットに書き込むのはAppsFlyerのみです。削除については、AppsFlyerでデータを再生成できます。
* 詳しくは、[hello@appsflyer.com](mailto:hello@appsflyer.com)からセキュリティチーム、または担当のCSMにお問い合わせください。

</Accordion>

<div id="multipleconnections-principles-more-than-one-destination" />

<Accordion title="複数接続（複数の送信先）の基本的な仕組み">

Data Lockerでは、すべて、または一部のデータを2つの送信先（接続設定で指定）に送信できます。例えば、アプリAのデータをAWSに、アプリBのデータをGCSに送信できます。

各接続は、送信先を含むData Locker設定一式で構成されます。各接続の設定は、互いに独立しています。

接続の管理に関する留意点：

* Data Lockerの設定では、接続はタブで表示されます。各接続には専用の設定タブがあり、そこから接続を管理できます。各タブのアイコンは、ストレージの種類を表します。
* 接続の詳細の表示、複製、削除を行うには、⋮（オプション）をクリックします。

</Accordion>

<div id="additional-information" />

## 補足情報

<div id="track-connection-changes-in-the-audit-log" />

<Accordion title="監査ログでの接続変更の確認">

Data Lockerの接続変更は、AppsFlyer管理画面のセキュリティセンターにある監査ログで確認できます。変更の有無、変更日時、変更を行ったユーザーを確認できます。データの欠落や意図しない接続変更などを、サポートに問い合わせずに調査・解決する際に役立ちます。

以下の接続のライフサイクルイベントが記録されます。

* 新しい接続の作成
* 接続の更新
* 接続の無効化
* 接続の削除

**監査ログにアクセスするには：**

1. 上部のナビゲーションバーで、<Image alt="HQ1 2025-05-05 10.48.04.png" src="https://files.readme.io/b7020f3b633fb66e0e2d4988c7903426509b1fa871693cee602a39b8eb9d69d1-34955489919889.png" width="4.24%" />アカウントメニューを開きます。
2. **セキュリティセンター**を選択します。
3. **監査ログ**セクションで、**View audit** logをクリックします。
4. Serviceを**Datalocker**で絞り込み、関連する記録を表示します。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/audit-log">監査ログを参照してください。</Anchor>

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特徴と制限事項">

| **項目** | 備考 |
| --- | --- |
| アドネットワーク | アドネットワークは利用できません。 |
| 代理店 | 代理店は利用できません。 |
| アプリ固有のタイムゾーン | 該当なし。 Data Lockerのフォルダーは、UTCで時間ごとに分かれます。実際のイベント時刻もUTCです。必要に応じて、他のタイムゾーンに変換してください。アプリのタイムゾーンにかかわらず、イベントの発生からData Lockerに記録されるまでの遅延は同じです。 |
| アプリ固有の通貨 | 非対応 |
| サイズ制限 | 該当なし |
| データの更新頻度・反映時間 | データは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports#ローデータレポート">こちらの記事</Anchor>に記載されている各レポートの更新・反映タイミングに従って更新されます。 |
| 過去のデータ | 非対応。過去のデータが必要な場合、一部のレポートはPull APIで取得できますが、すべてではありません。 |
| 制限されるデータ | プライバシー上の制限により、一部のレポートではフィールドの取得が制限されます。<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">詳細</Anchor> |
| ユーザーアクセス | Data Lockerを設定できるのは、<Anchor target="_blank" href="/marketers/ja/docs/user-management">必要な権限を持つアカウントユーザー</Anchor>のみです。 |
| 単一アプリ / 複数アプリ | 複数アプリに対応。 Data Lockerはアカウント単位の機能です。 |
| 接続数の上限 | デフォルトでは、アカウントごとに**Data Lockerの接続を最大2つ**作成できます。追加の接続が必要な場合は、**担当のCSMにお問い合わせください**。 |

</Accordion>

<div id="troubleshooting" />

<Accordion title="トラブルシューティング">

* **症状**：AWS CLIでデータを取得できない。
* **エラーメッセージ**：An error occurred (AccessDenied) when calling the ListObjectsV2 operation: Access Denied
* **原因**：使用しているAWSの認証情報が、AppsFlyerのバケット用のものではありません。コンピューターに複数の認証情報や無効な認証情報がある場合に、この問題が発生することがあります。
* **対処方法**：
  1. CLI以外の方法（[Cyberduck](/docs/data-locker-for-marketers#cyberduck)など）で、バケットにアクセスしてください。使用している認証情報で接続できるかを確認するための操作です。 Cyberduckで接続できる場合は、認証情報のキャッシュに問題があることを示します。
  2. <Anchor target="_blank" href="https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html">AWSの認証情報のキャッシュを更新</Anchor>してください。  
     **AWSのスクリーンショット** ![mceclip0.png](https://files.readme.io/e6608b196c39cb71e0a02e0eabe95378f24659a1578a16fd381bfd0053ca309e-32966264043537.png)

</Accordion>

<div id="aws-data-retrieval" />

## AWSのデータ取得

任意のAWSデータ取得ツール、AWS CLI、または以下のセクションで説明するツールを使用してください。注意以下の具体的な手順は、AppsFlyer所有のバケット向けです。自社のバケットに接続する場合は、必要に応じて手順を調整してください。

<div id="aws-cli" />

<Accordion title="AWS CLI">

**始める前に**：

* コンピューターにAWS CLIをインストールします。
* AppsFlyerでData Lockerに移動し、認証情報パネルの情報を確認します。

**AWS CLIの使用手順**：

1. ターミナルを開きます。 Windowsでは、&lt;Windows>+&lt;R>を押して、**OK**をクリックします。  
   コマンドラインウィンドウが開きます。
2. **aws configure**を入力します。
3. 認証情報パネルに表示されるAWS Access Keyを入力します。
4. 認証情報パネルに表示されるAWS Secret Keyを入力します。
5. **eu-west-1**を入力します。
6. Enterを押します（None）。

必要に応じて、以下のCLIコマンドを使用してください。

以下のコマンドの`{home-folder}`の値は、次の場所で確認できます。

**バケット内のフォルダーを一覧表示するには：**

```bash
aws s3 ls s3://af-ext-reports/{home-folder}/data-locker-hourly/
```

<div id="listing-files-and-folders" />

### ファイルとフォルダーの一覧表示

Data Lockerのバケットには、3種類のフォルダーがあります。

* レポートの種類：`t=`
* 日付：`dt=`
* 時間：`h=`

特定の種類のレポートをすべて一覧表示するには：

```bash
aws s3 ls s3://af-ext-reports/{home-folder}/data-locker-hourly/t=installs/
```

特定の日付の、特定の種類のレポートをすべて一覧表示するには：

```bash
aws s3 ls s3://af-ext-reports/{home-folder}/data-locker-hourly/t=installs/dt=2019-01-17
```

特定の日付・時間の、特定のレポートをすべて一覧表示するには：

```bash
aws s3 ls s3://af-ext-reports/{home-folder}/data-locker-hourly/t=installs/dt=2019-01-17/h=23
```

特定の日付のファイルをダウンロードするには：

```bash
aws s3 cp s3://af-ext-reports/<home-folder>/data-locker-hourly/t=installs/dt=2020-08-01/h=9/part-00000.gz ~/Downloads/
```

</Accordion>

<div id="cyberduck" />

<Accordion title="Cyberduck">

**始める前に**：

* Cyberduckクライアントをインストールします。
* AppsFlyerでData Lockerに移動し、認証情報パネルの情報を確認します。

**Cyberduckの設定手順**：

1. CyberduckでActionをクリックします。
2. **New Bookmark**を選択します。ウィンドウが開きます。
3. 最初のフィールド（以下のスクリーンショットの［1］）で、**Amazon S3**を選択します。 ![DataDuckSmall2.png](https://files.readme.io/a2aba523ca9489315260f34c6c42571f67d37f7985d0f18b1eb0ed2a95b4b4ad-32966274482705.png)
4. 各フィールドに、以下の内容を入力します。
   * **Nickname：** 任意のテキスト
   * **Server：** s3.amazonaws.com
   * **Access Key ID：** AppsFlyerの認証情報パネルに表示されるAWS Access Keyをコピーします。
   * **Secret Access Key：** AppsFlyerの認証情報パネルに表示されるバケットのシークレットキーをコピーします。
   * **Path**：`{Bucket Name}/{Home Folder}`。例：**af-ext-reports/1234-abc-ffffffff**
5. ウィンドウを閉じます。右上のXをクリックしてください。
6. 接続を選択します。  
   データディレクトリが表示されます。

</Accordion>

<div id="amazon-s3-browser" />

<Accordion title="Amazon S3 Browser">

**始める前に**：

* Amazon S3 Browserをインストールします。
* AppsFlyerでData Lockerに移動し、認証情報パネルの情報を確認します。

**Amazon S3 Browserの設定手順**：

1. S3 Browserで、**Accounts** > **Add** **New Account**をクリックします。  
   Add New Accountウィンドウが開きます。 ![mceclip0.png](https://files.readme.io/f7ea8b02f27a5e7eaf89b578b177a9e1a9f34273eaa41d41652156a6dbb23d5c-32966274485009.png)
2. 各フィールドに、以下の内容を入力します。
   * **Account Name**：任意のテキスト。
   * **Access Key ID**：認証情報パネルに表示されるAWS Access Keyをコピーします。
   * **Secret Access Key**：認証情報パネルに表示されるバケットのシークレットキーをコピーします。
   * **Encrypt Access Keys**を選択し、パスワードを入力します。このパスワードを控えておいてください。
   * **Use secure transfer**を選択します。
3. **Save changes**をクリックします。
4. **Buckets** > **Add External Bucket**をクリックします。  
   Add External Bucketウィンドウが開きます。  
   <Image align="center" alt="mceclip2.png" src="https://files.readme.io/88dd43f62dbd68d0295b52a7f7b9b09449bd915e6a6d52703c24a50583e05a6e-32966264054929.png" width="433px" />
5. <strong>Bucket nameを入力します。</strong>バケット名の形式は`{Bucket Name}/{Home Folder}`です。バケット名とホームフォルダーに必要な値は、認証情報ウィンドウに表示されています。
6. **Add External bucket**をクリックします。バケットが作成され、ウィンドウの左側のパネルに表示されます。  
   これでData Lockerのファイルにアクセスできます。

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/data-locker-advertiser-reports">Data Lockerで取得できるレポート</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview#reporting-tools-characteristics-and-features">適切なローデータ取得ツールの選択</Anchor>

<div data-zendesk-anchors="data-locker=%E6%A6%82%E8%A6%81 h_01HE2S6FANNTNB580CMHNX34YA=%E6%A6%82%E8%A6%81 data-locker%E2%80%94features=data-locker-features h_01HE2S6FANQH2GZ11S8S87H0YH=data-locker-features h_01HE2S6FAN6BFPJSZJBEE9P5VK=reports-available-via-data-locker set-data-locker-report-settings=data-locker%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E8%A8%AD%E5%AE%9A h_01JS45N2DNWZBHP5PH8ZG6FBTF=data-locker%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E8%A8%AD%E5%AE%9A h_01JS45N2DNEZZJRF2RKG1RM9NK=1-set-up-your-cloud-service h_01JS45N2DNVA0SHBA49G42GNFE=2-add-a-connection-to-your-cloud-service h_01K22P5FWJ96CPFJPW0XDCHNNJ=%E6%B3%A8%E6%84%8F h_01JS4ASE6J6X1DD33PEGQAPXPA=aws-cloud-bucket-connection h_01JS4ASE6J587JPHAMCSBA2Z92=gcs-cloud-bucket-connection h_01JS4ASE6J4NC7M0TRFDT7F2X7=azure-cloud-bucket-connection h_01JS4ASE6JKFTM3FYAEKFHRW2M=yandex-cloud-bucket-connection h_01JS4ASE6JKV8WJG68RMHKVCE5=bigquery-data-warehouse-connection h_01JS4ASE6JBNE5BK04QDRM7CW4=snowflake-data-warehouse-connection h_01JTFRHNRRJB76JBXXT1TBNRBY=%E6%B3%A8%E6%84%8F-1 h_01JS45N2DN8JTMQCK76PDBBWA4=3-set-the-report-output-settings h_01JSBTCZ5569RCV6W6QWT400R7=%E6%B3%A8%E6%84%8F-2 h_01JS45N2DNMQAGFVHDDD5JGF2M=select-global-level-filters h_01JS45N2DN388YVP29DDBBBFBP=5-select-the-report h_01JVPJ9CG45JREBKP3ZQXKZWRZ=customize-or-duplicate h_01JS45N2DP4FK9EZYNTY2GX2GK=6-select-the-report-fields h_01JS45N2DPN7B73X0TRC82JW87=7-select-the-reportlevel-filters h_01JS45N2DPYYABS9NXFXP23ARA=8-remove-legacy-fields h_01JS45N2DPYNBG9VPCZJ481DFE=%E6%B3%A8%E6%84%8F-3 nonempty-legacy-fields=%E5%80%A4%E3%81%8C%E5%85%A5%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E6%97%A7%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01JSCC6KZNKJAVYSFCDDSE80YW=%E5%80%A4%E3%81%8C%E5%85%A5%E3%81%A3%E3%81%A6%E3%81%84%E3%82%8B%E6%97%A7%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01JS45N2DPH1QAREYGN5H20T8R=9-save-the-connection h_01JS45N2DPNPXAEZ74J0ETP7BS=%E9%87%8D%E8%A6%81 set-user-permissions=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%A8%A9%E9%99%90%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KH8D60TDTNS4EWNXJ4JPGXZ2=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%A8%A9%E9%99%90%E3%81%AE%E8%A8%AD%E5%AE%9A manage-data-locker-access-and-ownership-admins=data-locker%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E6%89%80%E6%9C%89%E6%A8%A9%E3%81%AE%E7%AE%A1%E7%90%86%E7%AE%A1%E7%90%86%E8%80%85 h_01KH8D60TEFX2MCW00JT94F9AQ=data-locker%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E3%81%A8%E6%89%80%E6%9C%89%E6%A8%A9%E3%81%AE%E7%AE%A1%E7%90%86%E7%AE%A1%E7%90%86%E8%80%85 give-data-locker-access=data-locker%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E6%A8%A9%E9%99%90%E3%81%AE%E4%BB%98%E4%B8%8E h_01KH8D60TE541XMXWCVK0HZTJA=data-locker%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E6%A8%A9%E9%99%90%E3%81%AE%E4%BB%98%E4%B8%8E manage-ownership-and-editors=%E6%89%80%E6%9C%89%E8%80%85%E3%81%A8%E7%B7%A8%E9%9B%86%E8%80%85%E3%81%AE%E7%AE%A1%E7%90%86 h_01KH8D60TF69FN7KMBPMZHBW27=%E6%89%80%E6%9C%89%E8%80%85%E3%81%A8%E7%B7%A8%E9%9B%86%E8%80%85%E3%81%AE%E7%AE%A1%E7%90%86 review-filters-after-changing-ownership=%E6%89%80%E6%9C%89%E8%80%85%E5%A4%89%E6%9B%B4%E5%BE%8C%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E3%81%AE%E7%A2%BA%E8%AA%8D h_01KH8D60TFYMEY8FEPR4YKJRYJ=%E6%89%80%E6%9C%89%E8%80%85%E5%A4%89%E6%9B%B4%E5%BE%8C%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC%E3%81%AE%E7%A2%BA%E8%AA%8D h_01KH8D60TGVN75TMS9QES0G6CQ=%E6%B3%A8%E6%84%8F-4 architecture=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E5%AD%98%E6%A7%8B%E9%80%A0 data-storage-architecture=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E5%AD%98%E6%A7%8B%E9%80%A0 h_01HE2S6FAN4H9DQ5HBTKSNJ72B=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E4%BF%9D%E5%AD%98%E6%A7%8B%E9%80%A0 h_01HE2S6FANY1FWEY6Y34T85GHM=overview h_01HE2S6FANDJ65MZ2H2FBAZYJR=folder-structure h_01HE2S6FAN7PBZ8M86FQVSN5KQ=hourly-folders h_01HE2S6FAN366V8HNCY4PFNTFG=version-folders h_01HE2S6FANHFZMCY3WZBZB9QMP=app-segregation h_01HE2S6FANVDFH9S9JN8E9J7ES=data-files h_01HE2S6FAN8ZDF5N4ECKKN1D1H=storage-options h_01HE2S6FAN2HY7V3G9NS9XCVE1=%E6%B3%A8%E6%84%8F-5 notice-to-security-officers-in-the-case-of-customercontrolled-storage=%E9%A1%A7%E5%AE%A2%E3%81%8C%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E6%8B%85%E5%BD%93%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E8%AA%AC%E6%98%8E h_01HE2S6FANRVGYPRWWFA50JAQ4=%E9%A1%A7%E5%AE%A2%E3%81%8C%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8B%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E6%8B%85%E5%BD%93%E8%80%85%E5%90%91%E3%81%91%E3%81%AE%E8%AA%AC%E6%98%8E h_01HE2S6FANBRXA0NS4E8SP3618=multipleconnections-principles-more-than-one-destination additional-information=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01HE2S6FAP4SA77B0SX7R8JMTY=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01JTFQMKN0046SNBB4YSRJMQG9=track-connection-changes-in-the-audit-log h_01HE2S6FAP6FKAJCW92JVWD828=traits-and-limitations h_01HE2S6FAPJC20G7YZSRWP5E34=troubleshooting aws-data-retrieval=aws%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97 h_01HE2S6FAPJMKX567HSAR16TCN=aws%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97 h_01HE2S6FAPB5MW09Y4HKFV3RM8=aws-cli listing-files-and-folders=%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E3%81%AE%E4%B8%80%E8%A6%A7%E8%A1%A8%E7%A4%BA h_01HE2S6FAP31H9NK6V870FGXZF=%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%A8%E3%83%95%E3%82%A9%E3%83%AB%E3%83%80%E3%83%BC%E3%81%AE%E4%B8%80%E8%A6%A7%E8%A1%A8%E7%A4%BA h_01HE2S6FAP2E2TW4F5PJ4226Q0=cyberduck h_01HE2S6FAP74NG5VNEWKWXXJX2=amazon-s3-browser h_01HE7RB5N99WJ3XP69Z69H81AD=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
