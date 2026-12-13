---
title: Audiences ｜ 社内システムからのオーディエンスセグメントのインポート
metadata:
  keywords:
    - Developers
    - Premium
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2020-09-15T10:45:43Z'
  edited_at: '2026-11-18T18:31:14Z'
  id: 360013291857
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/360013291857
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** BIやCRMなどの社内システムで定義したオーディエンスセグメントをAppsFlyer Audiencesにインポートすると、Audiencesを使って広告パートナーとの接続やセグメントの維持・更新を行えます。

<div id="why-import-audiences" />

## オーディエンスをインポートする理由

社内システムですでにオーディエンスセグメントを定義している場合があります。デバイス識別子やユーザー識別子のリストとしてこれらをAppsFlyerにインポートすると、Audiencesを通じて、すべてのオーディエンスセグメントと広告パートナーの接続を一元的に管理・維持できます。識別子のマッチングやデータの補完、接続先のキャンペーン指標など、Audiencesのほかの機能も活用できます。

以下に例を示します。

<div id="examples" />

> 📄 **例**
>
> ユーザーの誕生月に、特典などのプロモーションを配信する場合。
>
> Audiencesでは、以下のように対応できます。
>
> 1. 社内CRMで、誕生日情報を含むユーザーリストを作成します。
> 2. 誕生月ごとにリストを分割し、それぞれ広告IDのリストとして出力します。
> 3. 各リストをオーディエンスとしてAppsFlyerにインポートし、プロモーションを実施するパートナーに接続します。
> 4. 対象のパートナーでキャンペーンを設定し、それぞれのオーディエンスに配信します。
>
> **新たなユーザーの獲得**
> 自社のアプリ開発スタジオが別のスタジオを買収した場合。買収したスタジオが保有する、過去にアプリをインストールしたユーザーのデバイスIDを使い、自社の既存アプリのインストールを促します。
>
> Audiencesでは、以下のように対応できます。
>
> 1. 買収したスタジオからデバイスIDのリストを取得し、オーディエンスとしてAppsFlyerにインポートします。
> 2. キャンペーンを実施するパートナーにオーディエンスを接続します。
> 3. 対象のパートナーでキャンペーンを設定し、該当ユーザーに配信します。

<div id="audiences-import-v20" />

## AudiencesインポートV2.0

この記事では、新しいAudiencesインポート機能V2.0（CSVとAPIによるインポートに対応）の概念と手順を説明します。

<div id="imported-audience-types" />

## インポートするオーディエンスの種類

オーディエンスをインポートする際は、2種類のいずれかを指定します。この指定により、AppsFlyerでの処理方法とパートナーへのアップロード方法が決まります。**種類は初回インポート時に指定し、後から変更することはできません。**

**標準のインポートオーディエンス：**

* 識別子のマッチングとデータ補完を行います。この処理では、インポートした識別子を、Audiencesのデータベースにある同じアプリの同じユーザーの識別子と照合し、パートナーにアップロードするオーディエンスデータを補完します。
* アカウントのユーザー識別子の共有ポリシーに従って、パートナーにアップロードします。
* この記事で説明するV2.0のインポート機能を使用する必要があります。

**インポートしたままのオーディエンス：**

* 識別子のマッチングやデータ補完を行いません。
* アカウントのユーザー識別子の共有ポリシーを参照せず、インポートしたすべての識別子をパートナーにアップロードします。
* この記事で説明するV2.0のインポート機能を使用できます。

<div id="important" />

> 🚧 **重要**
>
> * 2021年11月23日時点で存在するすべてのオーディエンスは、<strong>インポートしたままのオーディエンスに指定されており、標準オーディエンスには変更できません。</strong>これらのオーディエンスは、この記事で説明するV2.0のインポート機能で引き続き更新できます。
> * 同時に有効にできるインポートオーディエンスは、最大500件です。
> * 新しいインポートオーディエンスを「インポートしたまま」に指定できるのは、管理者のみです。
> * CUIDを識別子に使用してインポートする場合、関連デバイスとの完全な紐付けとデバイス識別子（GAID、IDFA）によるデータ補完を行うには、インストール時にAppsFlyerがCUIDの関連付け情報を受信している必要があります。インストール後のイベントだけで送信しても不十分です。<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">詳細はこちら</Anchor>

<div id="audience-import-procedures" />

## オーディエンスのインポート手順

CSVファイルのアップロード、またはImport Audience APIを使ってインポートします。

<div id="import-a-csv-file" />

<Accordion title="CSVファイルのインポート">

以下の仕様に従ってCSVファイルを作成します。

**形式**

* アップロードするユーザー識別子ごとに1列
* 各列の識別子名をすべて小文字で記載したヘッダー行
* 空行なし
* 最大行数：100万行
* Excelで作成する場合は、以下の画像のように、<strong>CSV（コンマ区切り）（\*.csv）</strong>形式で保存してください。

<Image align="center" alt="CSV.jpg" src="https://files.readme.io/863505596fd525ff0750f05db70413e9aaee51beb208bd0fbc8ab718ad4e4576-32897281151633.jpg" width="339px" />

<div id="identifier-hash" />

#### 識別子のハッシュ

<div id="note" />

> 📘 **注意**
>
> このCSV形式は、オーディエンスセグメントのインポート用です。ユーザー属性データをインポートする場合は、<Anchor target="_blank" href="/marketers/ja/docs/audiences-create-better-audiences-with-user-attribute-data">ユーザー属性データを活用したオーディエンス作成</Anchor>を参照してください。ヘッダー行のない、別のCSV形式を使用します。

**列と識別子**

* ヘッダー行で各列のデータを識別するため、以下のように指定できます。
  * 列の順序は任意です。
  * アップロードしない識別子の列は不要です。
  * 以下で説明する必須の識別子を各行に含めれば、1つのCSVファイルに複数の識別子を含められます。
* 利用可能な識別子：
  * app\_id
  * idfv
  * idfa
  * gaid
  * oaid
  * imei
  * cuid
  * emails
  * phone
  * phone\_e164
  * braze\_id
  * amplitude\_id  

    **注意：** emailsやphoneなどの追加識別子は、SHA256でハッシュ化するか、空欄にする必要があります。
* 必須の識別子：
  * Androidオーディエンス：**app\_id**と、**gaid**、**oaid**、**imei**、**cuid**、**braze\_id**、**amplitude\_id**のいずれか1つ
  * iOSオーディエンス：**app\_id**と、**idfv**、**cuid**、**braze\_id**、**amplitude\_id**のいずれか1つ
* Googleによる2024年3月6日の<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy#eu-digital-markets-act">デジタル市場法（DMA）</Anchor>への対応に伴い、「インポートしたままのオーディエンス」をインポートする際には、AppsFlyerの同意に関する列を2つ追加する必要があります。追加する列は、以下のとおりです。

| AppsFlyerの同意に関する列 | Googleのフィールド | 値 | 項目の意味 |
| --- | --- | --- | --- |
| <span id="ad_personalization"></span>ad\_personalization\_enabled | ad\_personalization | true/false | データをパーソナライズ広告に使用することについて、ユーザーがGoogleに同意したか。 |
| <span id="ad_user_data"></span>ad\_user\_data\_enabled | ad\_user\_data | true/false | ユーザーデータをGoogleに送信することについて、ユーザーが同意したか。 |

同意フィールドに値がない場合は「Unspecified」としてGoogleに送信され、Google側のオーディエンスには含まれない可能性が高くなります。これらを入力することで、<Anchor target="_blank" href="https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:European_Economic_Area_(EEA)">欧州経済領域（EEA）</Anchor>のユーザーをGoogleのオーディエンスに最大限含めることができます。

**CSVファイルの例：**

<Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=15VdUYhcXqBJfaf32TI8XH9xBwt32eaDZ">new-import-android-example.csv</Anchor>  
<Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=1PR9myc0ac2F8EXOugWLJoo6NkKxIS9_Z">new-import-ios-example.csv</Anchor>

<span id="01ECF4ZD0RB90HZC6ZFNTKMDSG"></span>**CSVファイルで新しいオーディエンスを作成・インポートするには：**

1. AppsFlyerの左側のメニューで［**Engage**］＞［**Audiences**］に移動します。
2. ［**新しいオーディエンス**］をクリックします。
3. ［**オーディエンスをインポート**］を選択します。  
   ［**オーディエンスをインポート**］ウィンドウが開きます。
4. 一意の［**オーディエンス名**］を入力します。  
   **注意：** オーディエンス名には、以下の特殊文字を使用できません(" ’ # % & * + / : ; `< = >` ? ( ) [ ] `{ }` \ | ~)
5. オーディエンスのプラットフォームとして、**Android**または**iOS**を選択します。
6. [**標準**オーディエンスか、**インポートしたままの**オーディエンス](/docs/audiences-import-audience-segments-from-internal-systems#インポートするオーディエンスの種類)かを指定します。
7. 標準オーディエンスの場合は、チェックボックスをオフのままにします。
8. インポートしたままのオーディエンスの場合は、チェックボックスをオンにします。（**注意：** この選択肢は管理者のみ利用できます。）
9. ［**オーディエンスを保存して続行**］をクリックします。  
   ［**インポート**］タブが表示されます。
10. 新しいオーディエンスのため、［**CSVでインポート**］の設定はデフォルトの［**新しいデバイス・ユーザーを追加**］のままにします。
11. アップロードするCSVファイルを選択します。  
    確認メッセージ［**アップロードが完了しました**］が表示されるまで待ちます。
12. ［**次へ**］をクリックします。  
    ［**接続**］タブが表示されます。
13. **［任意］**<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#connect-an-audience-to-media-partners">オーディエンスをパートナーに接続する手順</Anchor>に従います。
14. ［**完了**］をクリックします。

オーディエンスがインポートされ、パートナーに接続されて、Audiencesの管理画面に表示されます。ただし、インポートしたオーディエンスの処理は<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#eod">日次更新</Anchor>のため、この時点ではパートナーへのアップロードにまだ使用できません。

**CSVファイルで既存のオーディエンスを更新するには：**

1. AppsFlyerの左側のメニューで［**Engage**］＞［**Audiences**］に移動します。
2. 更新するオーディエンスの名前をクリックします。  
   ［**オーディエンスを編集**］画面が開き、［**定義**］タブが表示されます。
3. オーディエンス名を変更する場合は、ここで編集できます。変更しない場合は、［**インポート**］タブを選択し、新しいCSVファイルをアップロードします。
4. ［**CSVでインポート**］で、アップロードするリストの処理を選択します。
5. **新しいデバイス・ユーザーを追加：** 既存オーディエンスにデバイス識別子・ユーザー識別子を追加
6. **既存オーディエンスからデバイス・ユーザーを削除：** アップロードしたリストのデバイス識別子・ユーザー識別子を、オーディエンスから削除
7. **新しいデバイス・ユーザーで既存オーディエンスを上書き：** オーディエンス全体をアップロードしたリストに置き換え
8. アップロードするCSVファイルを選択します。  
   確認メッセージ［**アップロードが完了しました**］が表示されるまで待ちます。
9. ［**次へ**］をクリックします。  
   ［**接続**］タブが表示されます。
10. 必要に応じて、このオーディエンスの<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#connect-an-audience-to-media-partners">パートナー接続</Anchor>を変更します。
11. ［**完了**］をクリックします。

CSVファイルでオーディエンスが更新されます。ただし、インポートしたオーディエンスの処理は<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#eod">日次更新</Anchor>のため、この時点では変更後のリストはまだパートナーにアップロードされていません。

<div id="error-messages" />

### エラーメッセージ

| メッセージ | 原因 | 対処方法 |
| --- | --- | --- |
| デバイスリストに問題があります | デバイスリストに1つ以上の問題がある | CSVファイルが以下の条件を満たすことを確認してください。<ul><li>デバイスとGAID・IDFA識別子が正しい形式で入力されている</li><li>必須の識別子を含んでいる</li><li>正しい形式のヘッダーを含むヘッダー行がある</li><li>空行がない</li><li>app\_idにAudiencesで使用する正しいアプリが設定されている</li></ul> |
| デバイスリストが空のようです。デバイスIDを追加して、もう一度お試しください | CSVファイルが空 | CSVに少なくとも1つのデバイスIDが含まれることを確認してください。 |
| 1つ以上のデバイスIDを認識できませんでした。 | <ul><li>CSV形式が正しくない</li><li>アップロードしたファイルがCSVではない</li><li>CSVを適切に編集できるソフト（例： Microsoft Excel）以外でファイルを編集・保存した</li><li>1つ以上のデバイスIDの形式が正しくない</li></ul> | <ul><li>CSVが指定の形式になっていることを確認してください。</li><li>すべてのデバイスIDが正しい形式になっていることを確認してください。</li><li>Excelを使用した場合は、前述のCSV形式で保存してください。</li></ul> |
| オーディエンスにアカウントのポリシーを適用している場合、インポートV1は使用できません。 | [標準オーディエンス](/docs/audiences-import-audience-segments-from-internal-systems#インポートするオーディエンスの種類)用のCSVファイルを、V1.0の形式でアップロードしている標準オーディエンスは、V2.0形式のCSVでアップロードする必要があります。 | 上記の形式、列、識別子を使用するようCSVファイルを修正してください。 |
| 一時的な接続の問題により、ファイルをアップロードできませんでした。もう一度お試しください。 | ネットワークエラーの可能性 | CSVファイルを再度アップロードしてください。 |

</Accordion>

<div id="use-the-import-audience-api" />

<Accordion title="Import Audience APIの使用">

Import Audience APIは、オーディエンスへのデバイスの追加・削除に使用します。

**APIで新しいオーディエンスをインポートするには：**

1. AppsFlyerの左側のメニューで［**Engage**］＞［**Audiences**］に移動します。
2. ［**新しいオーディエンス**］をクリックします。
3. ［**オーディエンスをインポート**］を選択します。  
   ［**オーディエンスをインポート**］ウィンドウが開きます。
4. 一意の［**オーディエンス名**］を入力します。  
   **注意：** オーディエンス名には、以下の特殊文字を使用できません(" ’ # % & * + / : ; `< = >` ? ( ) [ ] `{ }` \ | ~)
5. オーディエンスのプラットフォームとして、**Android**または**iOS**を選択します。
6. [**標準**オーディエンスか、**インポートしたままの**オーディエンス](/docs/audiences-import-audience-segments-from-internal-systems#インポートするオーディエンスの種類)かを指定します。
   * **標準オーディエンス**の場合は、チェックボックスをオフのままにします。
   * **インポートしたままのオーディエンス**の場合は、チェックボックスをオンにします（この選択肢は管理者のみ利用できます）。 Googleによる2024年3月6日のデジタル市場法（DMA）への対応に伴い、「インポートしたままのオーディエンス」のインポートには、<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy#オーディエンスのインポート">2つの同意フィールドの追加</Anchor>が必要です。これらを入力することで、<Anchor target="_blank" href="https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Glossary:European_Economic_Area_(EEA)">欧州経済領域（EEA）</Anchor>のユーザーをGoogleのオーディエンスに最大限含めることができます。
7. ［**保存**］をクリックします。  
   インポートページが表示されます。
8. 新しいオーディエンスのため、［**APIでインポート**］の設定はデフォルトの［**新しいデバイス・ユーザーを追加**］のままにします。
9. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/audience-import-post">新しいオーディエンスのインポートAPI</Anchor>のページから、APIリクエストURLをコピーします（APIトークンはすでに含まれています）。
10. 続いて、APIリクエスト本文をコピーして貼り付けます。
11. ［**完了**］をクリックします。  
    ［**接続**］タブが表示されます。
12. **［任意］**<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#connect-an-audience-to-media-partners">オーディエンスをパートナーに接続する手順</Anchor>に従います。
13. ［**完了**］をクリックします。
14. ユーザー識別子・デバイス識別子を含むAPIリクエストを作成し、AppsFlyerにPOSTします。

**APIで既存のオーディエンスを更新するには：**

1. AppsFlyerの左側のメニューで［**Engage**］＞［**Audiences**］に移動します。
2. 更新するオーディエンスの名前をクリックします。  
   ［**オーディエンスを編集**］画面が開き、［**定義**］タブが表示されます。
3. オーディエンス名を変更する場合は、ここで編集できます。変更しない場合は、［**インポート**］タブを選択します。
4. ［**APIでインポート**］で、アップロードするリストの処理を選択します。
5. **新しいデバイス・ユーザーを追加：** 既存オーディエンスにデバイス識別子・ユーザー識別子を追加します。
6. **既存オーディエンスからデバイス・ユーザーを削除：** 既存オーディエンスからデバイス識別子・ユーザー識別子を削除します。
7. <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/audience-import-post">新しいオーディエンスのインポートAPI</Anchor>のページから、［**APIリクエストURL**］をコピーします（APIトークンはすでに含まれています）。**注意：** この選択肢を変更すると、コピーするコード内のエンドポイントのパスも変わります。今回と今後のAPIリクエストでは、実行する操作に対応した正しいエンドポイントを使用してください。
8. 続いて、［**APIリクエスト本文**］をコピーします。
9. ［**次へ**］をクリックします。  
   ［**接続**］タブが表示されます。
10. 必要に応じて、このオーディエンスの<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#connect-an-audience-to-media-partners">パートナー接続</Anchor>を変更します。
11. ［**完了**］をクリックします。
12. ユーザー識別子・デバイス識別子を含むAPIリクエストを作成し、AppsFlyerにPOSTします。

**注意：** APIでインポートした場合、オーディエンスの更新まで24時間かかります。

<div id="response-codes" />

### レスポンスコード

| コード | メッセージ | 説明 |
| --- | --- | --- |
| 200 | リクエストが成功しました | オーディエンスのインポートが完了 |
| 400 | オーディエンスのプラットフォームが無効です。このオーディエンスはすでにAndroid/iOS用に設定されています。別のプラットフォームを使用する場合は、UIで新しいオーディエンスを作成してください | リクエスト本文のプラットフォームが、オーディエンス作成時の設定と一致しない |
| 400 | X行以上でアプリIDが指定されていません。各行にアプリIDを指定する必要があります。 | 各行に**app\_id**が必要<ul><li>**注意：** 旧V1.0機能でインポートする[インポートしたままのオーディエンス](/docs/audiences-import-audience-segments-from-internal-systems#インポートするオーディエンスの種類)では、app\_idは不要です。</li></ul> |
| 400 | X行以上で有効な一意の識別子が指定されていません | すべてまたは一部の行で、以下のいずれかの識別子が有効な形式で指定されていない<ul><li>Androidオーディエンス：**gaid**、**oaid**、**imei**、**cuid**、**braze\_id**、**amplitude\_id**のいずれか</li><li>iOSオーディエンス：**idfv**、**cuid**、**braze\_id**、**amplitude\_id**のいずれか</li></ul> |
| 400 | 1リクエストでY台を超えるデバイスは処理できません（このリクエストにはn台含まれています） | リクエスト本文のデバイスIDが10,000件を超えている |
| 400 | デバイスリストは空にできません | リクエスト本文のデバイスリストが空<br /><br />1リクエストにつき、少なくとも1つのデバイスIDが必要です |
| 400 | 1つ以上のデバイスIDを認識できませんでした | すべてまたは一部のデバイスIDの形式が無効 |
| 400 | 削除対象のX台以上で、デバイスごとに複数の識別子が指定されています | デバイスごとに複数の識別子を指定した削除リクエストが送信されている |
| 403 | アクセスが拒否されました | 未認証のリクエスト：インポートキーが正しくないか、指定されていない |
| 429 | リクエスト数が多すぎます | リクエストは毎分350件まで |
| 500 | リクエストを解析できませんでした | リクエスト本文の形式が無効（想定したJSON構造ではない、またはJSONではない）<br /><br />上記のリクエスト例を参照してください |

**APIの制限**

* 1リクエストでデバイスを追加できるオーディエンスは1つのみです。
* 1リクエストでデバイスを削除できるオーディエンスは1つのみです。
* 1リクエストで送信できるデバイスIDは最大10,000件です。
* リクエストは毎分最大350件まで送信できます。

</Accordion>

<div id="imported-audience-management-api" />

<Accordion title="Imported Audience Management API">

<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-2">Imported Audience Management API</Anchor>では、インポートオーディエンスの作成・設定、パートナーへの接続、パートナーへのアップロードなどを行えます。

</Accordion>

<div data-zendesk-anchors="why-import-audiences=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%82%92%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 h_01HA4M61P4H5AVXQFA5ETABA67=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%82%92%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 01ECF4ZD0QQ5JJNH624D0E9WRF=%E4%BE%8B audiences-import-v20=audiences%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88v20 h_01HA4M61P41RSJMKSJ2V9WJH8W=audiences%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88v20 imported-audience-types=%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HA4M61P4TEBNF264RNFC57YP=%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HA4M61P4NVDJ393HA4V75PQV=%E9%87%8D%E8%A6%81 audience-import-procedures=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86 h_01HA4M61P4EEYGJNZ3N2D0KXS5=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E6%89%8B%E9%A0%86 01ECF4ZD0RHJAQ31NKFCX8QEWW=import-a-csv-file identifier-hash=%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%8F%E3%83%83%E3%82%B7%E3%83%A5 h_01HA4M61P4BJZKN97ZTT8TKRBK=%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E3%83%8F%E3%83%83%E3%82%B7%E3%83%A5 h_01M45CYAAKF4MV0S3Z89NW6PQS=%E6%B3%A8%E6%84%8F confirmation-messages=%E3%82%A8%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 h_01HA4M61P57TMZRK4XX7ARK896=%E3%82%A8%E3%83%A9%E3%83%BC%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 h_01HA4M61P5XZR7C20Y5D3XX4K9=use-the-import-audience-api response-codes=%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89 h_01HA4M61P5YGX4QP2PDSVW7D3G=%E3%83%AC%E3%82%B9%E3%83%9D%E3%83%B3%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89 h_01HA4M61P6CE4RBCVTA3KE15VN=imported-audience-management-api" />
