---
title: Audiences ｜ ユーザー属性データを活用したオーディエンス作成
metadata:
  keywords:
    - Advertisers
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
  created_at: '2020-06-11T06:13:55Z'
  edited_at: '2026-11-18T18:31:11Z'
  id: 360009775517
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/360009775517
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** ユーザーの特徴に関する自社データをAudiencesに追加すると、目的に合ったグループにユーザーをより細かく分類できます。

<Image align="center" alt="UserAttributionNavigationXL3_us-en.png" src="https://files.readme.io/d308c590f656a155845af5c181322a3876d2e4dd7df458f4899861954dbd4de7-33375683032465.png" />

<div id="about-user-attributes" />

## ユーザー属性について

ユーザー属性は、イベントに基づくデータとは異なり、ユーザーがお客様に提供する一般的な特徴を表します。性別、年齢、誕生日、国などの変わりにくい情報と、ゲームのスコアなど、変化する情報があります。

ユーザー属性データには、以下の特徴があります。

* CSVファイルのインポート、またはAPI経由のJSONで更新します。
* ハッシュ化した形式で保存します。
* どのオーディエンスのルールセットでも使用できます。

ユーザー属性データは、**広告パートナーには共有されません**。

この記事で説明するとおり、ユーザー属性はアプリ単位またはアカウント単位で管理します。アプリ単位の属性を管理・使用するには、アカウントのユーザーに<Anchor target="_blank" href="/marketers/ja/docs/user-management#概要">アプリへのアクセス権限</Anchor>が必要です。

以下のシナリオで、ユーザー属性の使い方を詳しく説明します。

<div id="scenario-app-marketer-requirements" />

<Accordion title="シナリオ ｜ アプリマーケターの要件">

アプリマーケターとして、以下の業務を担当しているとします。

* 2つのゲームアプリ、game\_aとgame\_bの運営。
* game\_cのリリース。
* 次の属性を持つ既存アプリのユーザーへのアプローチ。
  * 好きなスポーツ：クリケット
  * 現在のゲームスコア：既存ゲームのいずれかで15以上

この表には、CRMに保存されているユーザー属性データが記載されています。オーディエンスのルールセットで、このデータを参照する必要があります。   
<Image align="center" alt="UserAttributuesExample_us-en.png" src="https://files.readme.io/6f86d8659ef089ac82bb8401b4af650fbc590d2293ac93de30e6f9b4fc2ceb86-33375683035281.png" />

**ルールセットでのCRMデータの使用**

Audiencesでユーザー属性（好きなスポーツとゲームスコア）を作成します。これにより、ルールセットからCRMのデータを参照できます。

<div id="scenario-user-attributes" />

#### シナリオで使用するユーザー属性

| 名前 | 形式 | 管理単位 |
| --- | --- | --- |
| <span id="game-score"></span>ゲームスコア | **数値**：「*ScoreGameBが29より大きい*」などのルールを設定できます。 | **アプリ単位**：プレイしたゲームごとにユーザーのスコアを記録します。<br /><br />具体例：ScoreGameA、ScoreGameB。 |
| <span id="favorite-sport"></span>好きなスポーツ | **文字列：** 「*好きなスポーツがテニスである*」などのルールを設定できます。<br /><br />注意値は大文字と小文字を区別します。 | **アカウント単位**：ユーザーの好きなスポーツは、アプリにかかわらず同じです。<br /><br />注意：アカウント単位の属性では、ユーザーに紐付けられる値は1つだけです。 |

**ルールセットでのユーザー属性の使用**

ユーザー属性は、Audiencesのルールセットでフィルターとして機能します。この例では、マーケターが設定した条件（好きなスポーツとゲームスコア）を使用します。

<Image align="center" alt="UserAttributedExample.jpg" src="https://files.readme.io/4ca398cc713653f6fc5e38bdd7d5a549a98b20d611aeef699a3f7c31f72f9b99-30205926953745.jpg" width="276px" />

</Accordion>

<div id="implement-user-attributes" />

## ユーザー属性の設定と運用

ユーザー属性の設定、追加、管理、削除の方法を説明します。

<div id="set-up" />

<Accordion title="設定">

**前提条件**：

アプリ単位の属性を管理するには、アカウントのユーザーにアプリへのアクセス権限が必要です。

**ユーザー属性を設定するには、以下の手順に従います。**

1. [ユーザー属性を追加します。](/docs/audiences-create-better-audiences-with-user-attribute-data#add)
2. [次のいずれかを行います。](/docs/audiences-create-better-audiences-with-user-attribute-data#import-data-by-csv)
   * [CSVでユーザー属性データをインポートします。](/docs/audiences-create-better-audiences-with-user-attribute-data#import-data-by-csv)
   * [APIでユーザー属性データをインポートします。](/docs/audiences-create-better-audiences-with-user-attribute-data#import-data-by-api)
3. <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#user-attributes">ルールセットにユーザー属性を設定します。</Anchor>

</Accordion>

<div id="add" />

<Accordion title="追加">

**ユーザー属性を追加するには：**

1. AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。
2. ［ユーザー属性］タブをクリックします。
3. ［**ユーザー属性を追加**］をクリックします。

   <Image align="center" alt="UserAttributeAdd.png" src="https://files.readme.io/6c7f25bb23d47e67aaef34264029daa9ab058f08e218a441ab9dde8240b0b384-33375683046033.png" />
4. 各項目を入力します。各項目の要件は、以下の表を参照してください。
   * **属性名**
   * **形式**
   * **管理単位**
5. ［**保存**］をクリックします。

| 項目 | 要件 |
| --- | --- |
| <span id="attribute-name"></span>属性名 | <ul><li>英字のみ</li><li>句読点や特殊文字は使用不可</li><li>アプリ単位とアカウント単位の両方で同じ名前を使用することはできません。</li><li>アプリ単位では同じ名前を使用**できます**。たとえば、上記のシナリオではScoreGameAとScoreGameBを使用しています。</li></ul> |
| <span id="format"></span>形式 | <ul><li>テキスト：属性値が、指定したルールの値と**等しい**か、**等しくない**かを判定します。例：クリケットである、またはクリケットではない。</li><li>数値：属性値が、指定したルールの値より大きい、小さい、または等しいかを判定します。例：スコアが15より大きい。</li></ul> |
| <span id="level"></span>管理単位 | <ul><li>アカウント単位：アプリに依存しない属性です。<br />例：性別、好きなスポーツ。</li><li>アプリ単位：アプリに関連する属性です。属性に紐付けるアプリを選択します。</li></ul> |

**ユーザー属性の設定項目**

</Accordion>

<div id="manage" />

<Accordion title="管理">

ユーザー属性を管理するには、［**Audiences**］＞［**ユーザー属性**］タブに移動します。

<Image align="center" alt="AudiencesUserAttributes_us-en.png" src="https://files.readme.io/3a999b4ed99f665a761ddeaed5921260a7973ec82d913f99a1191b0b8241aaf6-30205882472721.png" />

| 機能 | 説明 |
| --- | --- |
| <span id="search-and-filter"></span>検索と絞り込み | 属性名、アプリ名、属性の管理単位で検索・絞り込みができます。 |
| <span id="sort-by"></span>並べ替え | 列の見出しをクリックして、表の行を並べ替えます。 |
| <span id="zd-import-data"></span><span id="note"></span><span id="import-data"></span>データのインポート | <ul><li>[CSVでのデータのインポート](/docs/audiences-create-better-audiences-with-user-attribute-data#import-data-by-csv)</li><li>[APIでのデータのインポート](/docs/audiences-create-better-audiences-with-user-attribute-data#import-data-by-api)</li></ul> |
| <span id="change-api-import-key"></span>APIインポートキーの変更 | **APIインポートキーを変更するには：**<ol><li>［**データをインポート**］をクリックします。</li><li>［**API**］を選択します。</li><li>［**インポートキーを更新**］をクリックします。</li></ol>**注意**スクリプトにキーを埋め込んでいる場合は、新しいキーに更新してください。 |

ユーザー属性の管理

</Accordion>

<div id="delete" />

<Accordion title="削除">

![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) 属性を削除できるのは管理者のみです。

**ルールセットで使用している属性を削除するには：**

1. ルールセットから属性を削除します。
2. 属性を削除します。

</Accordion>

## データのインポート

<div id="import-field-specifications" />

<Accordion title="インポートする項目の仕様">

| 項目 | 内容 | 形式 | CSVでの  <br />データの追加 | CSVでのデータの削除 |
| --- | --- | --- | --- | --- |
| <span id="device_id"></span>device\_id | 以下のユーザーIDのいずれかを含めます。<ul><li>IDFA</li><li>GAID</li></ul> | テキスト | **device\_id**か**customer\_id**のいずれかが必須 | **device\_id**か**customer\_id**のいずれかが必須<br /><br />既存データを削除する場合は送信しない |
| <span id="customer_id"></span>customer\_id | <Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">カスタマーユーザーID</Anchor> | テキスト | **device\_id**か**customer\_id**のいずれかが必須 | **device\_id**か**customer\_id**のいずれかが必須<br /><br />既存データを削除する場合は送信しない |
| <span id="app_id"></span>app\_id | **アプリ単位の属性：** 管理画面に表示されるアプリID。<br /><br />iOSアプリでは、接頭辞*ID*を含めます。<br /><br />**アカウント単位の属性**：常に*を設定 | テキスト | 必須 | 必須 |
| <span id="attribute_key"></span>attribute\_key | ユーザー属性タブに表示されるとおりのユーザー属性名。 | テキスト | 必須 | 必須 |
| <span id="attribute_value"></span>attribute\_value | 設定する値<br /><br />[*制限事項を参照](/docs/audiences-create-better-audiences-with-user-attribute-data#limitations) | テキストまたは数値 | 必須 | 送信しない |

ユーザー属性の項目一覧

</Accordion>

<div id="import-data-by-csv" />

<Accordion title="CSVでのデータのインポート">

CSVファイルで、ユーザー属性データを追加・削除します。以下の図とCSVファイルの例は、この記事で機能を説明するために使用したシナリオに対応しています。

<Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=1N_QhyE0hle4VVCNze14ukaHmg90aR0yy">User-attribute-example.csv</Anchor>

<Image align="center" alt="FileForAttributes.png" src="https://files.readme.io/2a9075ab7f900648aeebe3b5fca807c6b931ba5295f35708ee6c48d345f681b9-33375704847633.png" />

**CSVファイルの要件**

* ヘッダー行なし
* 上記の表に記載されたすべての列を含めます。

<div id="note" />

> 📘 **注意**
>
> このCSV形式は、ユーザー属性データのインポート用です。オーディエンスセグメントをインポートする場合は、<Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems">社内システムからのオーディエンスセグメントのインポート</Anchor>を参照してください。ヘッダー行が必要な、別のCSV形式を使用します。

**CSVファイルをインポートするには：**

1. ［**Audiences**］＞［**ユーザー属性**］タブに移動します。
2. ［**データをインポート**］をクリックします。
3. ［**CSV**］を選択します。
4. 次の**いずれか**を選択します。
   * **データを追加**
   * **データを削除**
5. インポートするCSVファイルを選択します。
6. ［**アップロード**］をクリックすると、アップロードのステータスメッセージが表示されます。

**注意：** ユーザー属性をインポートすると、カスタマーユーザーIDに紐付く既知のデバイスすべてにも、その属性が割り当てられます。たとえば、customer\_idを使って10台のデバイスに「ゲームスコア」属性をインポートし、そのうち1つのcustomer\_idに2台のデバイス（同じCUIDを持つ2つのGAID）が紐付いている場合、インポートされるユーザー属性のレコードは11件になります。

</Accordion>

<div id="import-data-by-api" />

<Accordion title="APIでのデータのインポート">

この方法でインポートするには、リクエストURLと、ユーザー属性データを含むJSONが必要です。

1. 管理画面で、あらかじめ用意されたAPIリクエストとJSONテンプレートを取得します。
2. [項目の仕様](/docs/audiences-create-better-audiences-with-user-attribute-data#import-field-specifications)に従い、JSONテンプレートにデータを入力します。

**APIリクエストURLとJSONテンプレートを生成するには：**

1. ［**データをインポート**］をクリックします。
2. ［**API**］を選択します。
3. 操作を選択します。  
   * ユーザー属性を更新：上書きまたは追加します。
   * ユーザー属性を削除します。
   * ユーザーデータを削除：特定ユーザーに関連するすべてのデータを削除します。ユーザーはAppsFlyer IDで識別します。
   * アプリデータを削除：アプリ単位のすべてのデータを削除します。
4. 生成されたAPIリクエストURLをコピーします。
5. 生成されたAPIリクエスト本文をコピーします。
6. 指定の形式で、ユーザー属性データを含むJSONを作成します。アカウント単位の属性では、"app\_ids": ["*"]を設定します。
7. URLとリクエスト本文を使用してAPI呼び出しを作成します。
8. プログラムからリクエストを送信します。

**リクエストとJSONの例**

```json
https://hq1.appsflyer.com/api/user-attributes-import-api/set-user-data
{
  "import_key": "c733e4d7-b538-4d12-a2ef-ffffffffffff",
  "attributes_values": [
    {
      "device_id": "",
      "customer_id": "",
      "app_ids": [],
      "attributes": [
        {
          "attribute_key": "",
          "attribute_value": ""
        }
      ]
    }
  ]
}
```

<div id="note-1" />

> 📘 **注意**
>
> <Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens#広告主">APIトークンV2.0</Anchor>を指定したAuthorization Bearerヘッダーで、リクエストを認証する必要があります。

**複数のデバイスID、属性キー、属性値を指定する例**

```json
{
    "import_key": "c733e4d7-b538-4d12-a2ef-ffffffffffff",
    "attributes_values": [
        {
            "device_id": "0bcfc579-f1f3-4452-9111f",
            "customer_id": "2222222",
            "app_ids": ["game.a.demo"],
            "attributes": [
                {
                    "attribute_key": "score",
                    "attribute_value": 5
                }
                ,
                {
                    "attribute_key": "favorite_sport",
                    "attribute_value": "cricket"
                }
            ]
        }
        ,
        {
            "device_id": "555555-d1d1-d1d1-555-fffffffff",
            "customer_id": "111111",
            "app_ids": ["game.a.demo"],
            "attributes": [
                {
                    "attribute_key": "order",
                    "attribute_value": 7
                }
                ,
                {
                    "attribute_key": "number",
                    "attribute_value": 8
                }
            ]
        }]
}
```

**1つのデバイスIDと複数の属性キー・値を指定する例**

```json
{
    "import_key": "c733e4d7-b538-4d12-a2ef-ffffffffffff",
    "attributes_values": [
        {
            "device_id": "0bcfc579-f1f3-4452-9111f",
            "customer_id": "12345678",
            "app_ids": ["game.a.demo"],
            "attributes": [
                {
                    "attribute_key": "score",
                    "attribute_value": 90
                }
                ,
                {
                    "attribute_key": "favorite-sport",
                    "attribute_value": "cricket"
                }
                ,
                {
                    "attribute_key": "orderNumber",
                    "attribute_value": 93
                }
                ,
                {
                    "attribute_key": "netPromoterScore",
                    "attribute_value": 94
                }
            ]
        }
    ]
}
```

**注意：** ユーザー属性をインポートすると、カスタマーユーザーIDに紐付く既知のデバイスすべてにも、その属性が割り当てられます。たとえば、customer\_idを使って10台のデバイスに「ゲームスコア」属性をインポートし、そのうち1つのcustomer\_idに2台のデバイス（同じCUIDを持つ2つのGAID）が紐付いている場合、インポートされるユーザー属性のレコードは11件になります。 CSVインポートの制限

</Accordion>

<div id="limitations" />

<Accordion title="制限事項">

<div id="general-limitations" />

#### 全般的な制限

* CSV・APIでインポートする数値データは、整数のみ使用できます。浮動小数点数（小数）には対応していません。**例：** 「score」属性の値は90にできますが、90.5にはできません。
* ユーザー属性データは印刷・ダウンロードできません。
* #### <span id="attribute-value-limitations"></span>属性値の制限：

  * 属性値にカンマ、ピリオド、その他の特殊文字は使用できません。
  * 文字列の属性値の長さは、最大40文字です。
  * 属性値を0で始めることはできません。

<div id="api-import-limitations" />

#### APIインポートの制限

* APIリクエストは毎分最大350件です。フラットなペイロードで最大10,000デバイスまで指定できます（1属性なら10,000デバイス、2属性なら5,000デバイスなど）。
* すべてのインポート呼び出しで、`device_id`と`customer_id`の両方のキーが必須です。一方の識別子のみで属性をインポートする場合も、もう一方の識別子のキーを含め、値を空文字列にする必要があります。たとえば、`device_id`のみを指定し、`customer_id`を指定しない場合は、以下の形式で呼び出します。

```json
"attributes_values": [
{
"device_id": "39e123.......",
"customer_id": "",
```

<div id="csv-import-limitations" />

#### CSVインポートの制限

* ユーザー属性の値を追加する場合、CSVファイル1つにつき最大1,000万行まで指定できます。

</Accordion>

<div data-zendesk-anchors="user-attributes=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HDNZH1XVX5BYQBPG848M8QZM=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 scenario%E2%80%94app-marketer-requirements=scenario-app-marketer-requirements h_01HDNZH1XV8AWVVGNYVA9G4PAG=scenario-app-marketer-requirements scenario-user-attributes=%E3%82%B7%E3%83%8A%E3%83%AA%E3%82%AA%E3%81%A7%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7 h_01HDNZH1XW32ZJJRSANBQCTBV0=%E3%82%B7%E3%83%8A%E3%83%AA%E3%82%AA%E3%81%A7%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7 implement-user-attributes=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%A8%E9%81%8B%E7%94%A8 h_01HDNZH1XWPBVDHJ7AGPT5ZM9W=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%A8%E9%81%8B%E7%94%A8 h_01HDNZH1XWYA9TQZ1B342A661R=set-up h_01HDNZH1XW0PPJF78EVFQTW3R7=add h_01HDNZH1XWGZ04TQXD5D50771A=manage h_01HDNZH1XWP8P1ZVJX11AXCS2P=delete import-data::b50dc884=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNZH1XWCXV89YJV7EBJXNK5=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88 h_01HDNZH1XW87W1PV4C3PMY9QD6=import-field-specifications h_01HDNZH1XW3XC893Q8BQZQW2AG=import-data-by-csv h_01M45D4VCXXKXV25MQNAKW53ZW=%E6%B3%A8%E6%84%8F h_01HDNZH1XX7PMGNTD683DD2B49=import-data-by-api h_01HDNZH1XXF6DSNKG19ZRZ01AZ=%E6%B3%A8%E6%84%8F-1 h_01HDNZH1XX61DVGK96C2TDSYW9=limitations general-limitations=%E5%85%A8%E8%88%AC%E7%9A%84%E3%81%AA%E5%88%B6%E9%99%90 h_01HDNZH1XXZZFA3WHZEE5N24AB=%E5%85%A8%E8%88%AC%E7%9A%84%E3%81%AA%E5%88%B6%E9%99%90 attribute-value-limitations=%E5%B1%9E%E6%80%A7%E5%80%A4%E3%81%AE%E5%88%B6%E9%99%90 h_01GZTGPK2FTHTV4NQ2HKV1HK00=%E5%B1%9E%E6%80%A7%E5%80%A4%E3%81%AE%E5%88%B6%E9%99%90 api-import-limitations=api%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%88%B6%E9%99%90 h_01HDNZH1XX4JWSMSF4672ENWNS=api%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%88%B6%E9%99%90 csv-import-limitations=csv%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%88%B6%E9%99%90 h_01J3APYQ8MXG1SGREVN638R75N=csv%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%88%B6%E9%99%90" />
