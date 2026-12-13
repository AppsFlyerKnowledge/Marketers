---
title: データコラボレーションプラットフォーム（DCP） ｜ コラボレーション計測の概要
metadata:
  keywords:
    - Marketers
    - Retail Media Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Retail Media Measurement
  created_at: '2025-01-27T08:21:27Z'
  edited_at: '2026-11-18T15:01:33Z'
  id: 32143318560017
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/32143318560017
---
> **概要：** コラボレーション計測の基本的な概念とデータの流れを説明します。

<div id="the-three-data-sources-of-measurement" />

## 計測に使用する3つのデータソース

DCPの計測モデルは、コラボレーション内で発生したエンゲージメントイベントにコンバージョンイベントを紐付けます。この処理には、コンバージョン、エンゲージメント、キャンペーンマッピングという3つの主要なデータソースが必要です。各ソースは、アトリビューションの処理で重要な役割を果たします。

<div id="conversions" />

<Accordion title="コンバージョン">

コンバージョンデータには、購入などのユーザー行動と、関連するSKU（商品管理単位）やCPG（消費財）に関する情報が含まれます。各レコードは1件のコンバージョンイベントを表し、SKU、ユーザーID、イベント日時などを記録します。

**コンバージョンパラメータの例**

| **フィールド** | **値** |
| --- | --- |
| `app_id` | FoodDelivery |
| `user_id` | 5abe2ddccca43000af58f0b |
| `event_time` | 2024-08-21T16:06:32.393Z |
| `event_name` | purchase |
| `sku` | 8711327623057 |
| `sku_revenue` | 6.94 |
| `sku_quantity` | 1 |

AppsFlyerは、アプリに実装したAppsFlyer SDK、またはコラボレーターが提供するカスタムデータソースを介して、アプリのコンバージョンにアクセスします。 Webや店舗内のコンバージョンイベントも、カスタムデータソースを使用して提供できます。

</Accordion>

<div id="engagements" />

<Accordion title="エンゲージメント">

エンゲージメントソースには、クリックやインプレッションなど、広告に対するユーザーの反応に関する情報が含まれます。各レコードは1件のエンゲージメントイベントを表し、キャンペーンID、メディアソース、接触の種類（クリックやインプレッションなど）の属性を含みます。

**エンゲージメントパラメータの例**

| **フィールド** | **値** |
| --- | --- |
| `appsflyer_id` | 1727548724223 |
| `media_source` | google |
| `campaign` | grc\_web\_ftu\_seq |
| `attributed_touch_time` | 2024-09-28T17:05:34 |
| `attributed_touch_type` | impression |
| `event_name` | start\_game |

[オンサイトキャンペーン](/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#onsite-and-offsite-campaign-measurement)でエンゲージメントデータを取得するには、AppsFlyer SDKを使用して`event_value`パラメータにアトリビューションデータを含めた新しいアプリ内イベントを設定するか、カスタムソースでデータを共有します。

[オフサイトキャンペーンのエンゲージメントデータは外部のプラットフォームから受信します](/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#onsite-and-offsite-campaign-measurement)。アプリ内イベントやカスタムソースは使用しません。

</Accordion>

<div id="campaign-mapping" />

<Accordion title="キャンペーンマッピング">

キャンペーンマッピングソースにより、各コンバージョンのきっかけとなったエンゲージメントを特定できます。キャンペーンマッピングのレコードは、SKUやCPGとキャンペーンIDを対応付けることで、コンバージョンイベントとエンゲージメントイベントを紐付けます。このマッピングに基づき、DCPは特定のSKUを含むコンバージョンイベントを、対応するキャンペーンIDを含むエンゲージメントイベントに紐付けます。

**キャンペーンマッピングパラメータの例**

| **フィールド** | **値** |
| --- | --- |
| `collaborator_name` | fashion\_site |
| `collaborator_id` | 10079 |
| `campaign_id` | 49fd77a2-8b64-4c9d... |
| `campaign_name` | off\_season\_25\_1 |
| `conversion_targets` | 8711327621978, 8711327622289, 8711327623057 |

キャンペーンマッピング情報は、カスタムデータソースとしてAppsFlyerに提供します。

</Accordion>

<div id="on-site-vs-off-site-campaigns" />

## オンサイトとオフサイトのキャンペーンの違い

DCPでは、連携相手の自社サイト（オンサイト）か、メディアパートナーのプラットフォーム（オフサイト）かによって、キャンペーンの計測方法が異なります。この違いは、オーディエンスへのリーチ、データ収集、アトリビューションの方法に影響します。

<div id="offsite-campaigns" />

<Accordion title="オフサイトキャンペーン">

オフサイトキャンペーンでは、MetaやGoogleなどの外部プラットフォームでユーザーのエンゲージメントが発生します。コンバージョンは連携相手の自社環境で発生し、オフサイトのエンゲージメントに紐付けられます。

* **例：** ブランドが、CMNの顧客データをセグメント化してターゲットとするFacebook広告を配信します。ユーザーがFacebookで広告を見てクリックすると、CMNの商品ページに移動します。
* **アトリビューション：** DCPがコンバージョンイベントを外部プラットフォームと共有し、そのプラットフォームが自社のアトリビューションを実行します。その後、DCPが外部プラットフォームのレポートAPIを介して集計結果を取得します。

</Accordion>

<div id="onsite-campaigns" />

<Accordion title="オンサイトキャンペーン">

オンサイトキャンペーンでは、連携相手のアプリやWebサイトなどの自社環境内でユーザーのエンゲージメントとコンバージョンが発生し、コンバージョンがオンサイトのエンゲージメントに紐付けられます。

* **例：** ブランドが、コマースメディアネットワークのWebサイトで商品を宣伝します。オーディエンスには、カテゴリへの関心や購入履歴などのパラメータでセグメント化した、CMNプラットフォームでの購入経験があるユーザーが含まれます。ユーザーがキャンペーンのバナーを見てクリックすると、同じサイト内の商品詳細ページに移動します。
* **アトリビューション：** DCPが、連携相手のWebサイトやアプリのファーストパーティエンゲージメントデータを使用して、コンバージョンをオンサイトキャンペーンに直接紐付けます。

<div id="combined-onsite-and-offsite-campaigns" />

<Accordion title="オンサイトとオフサイトを併用するキャンペーン">

併用キャンペーンでは、オンサイトとオフサイトの両方でユーザーのエンゲージメントが発生します。コンバージョンは連携相手の自社環境で発生し、統合計測と重複排除により、いずれかのソースのエンゲージメントに紐付けられます。

* **例：** ブランドがCMNのWebサイトで商品を宣伝し、同時にCMNの顧客をターゲットとするFacebook広告も配信します。オンサイトキャンペーンとFacebookキャンペーンの両方のエンゲージメントとコンバージョンを記録し、重複を排除してまとめて計測します。
* **アトリビューション：** DCPがオンサイトとオフサイトの両チャネルのコンバージョンデータを共通のアトリビューションテーブルに統合し、重複排除のロジックを適用して、キャンペーン別・SKU別の統合指標を表示します。

</Accordion>

</Accordion>

<div id="the-dcp-measurement-process" />

## DCPの計測プロセス

DCPの計測プロセスでは、SDKのアプリ内イベントやカスタムソースファイルから取得したコンバージョンレコードを検証・正規化し、[オンサイトとオフサイトのキャンペーン](https://www.notion.so/Collaboration-measurement-Overview-255b7b13af5f80fa83d2dc77e337c960?pvs=21)のエンゲージメントと照合します。

<div id="onsite-measurement-flow" />

<Accordion title="オンサイト計測の流れ">

DCPのオンサイト計測では、CMNまたは広告主のモバイルアプリやWebサイトから収集したアプリ内イベントと、カスタムソースのレコードを処理します。 DCPが、AppsFlyerのアトリビューションロジックを使用して、これらのコンバージョンのアトリビューションを内部で処理します。

オンサイト計測では、次の2つの主要なソースから得られるコンバージョンデータとエンゲージメントデータを処理します。

* <strong>アプリ内イベント（IAE）</strong>は、連携相手のモバイルアプリに実装されたAppsFlyer SDKを介して収集します。
* **カスタムソースのイベントファイル**は、コラボレーターからAppsFlyerに送信されます。

どちらのイベントも統一構造に正規化し、同じアトリビューションエンジンで処理します。

<div id="1-configure-measurement-sources" />

### 1. 計測ソースの設定

コラボレーターがDCPのオンライン計測を設定します。

* **アプリ内イベント：** コラボレーターが、購入や登録などのアプリ内イベントのうち、コンバージョンまたはエンゲージメントとして計測するものを指定します。これらのイベントは、AppsFlyer SDKですでに収集されている必要があります。また、DCPの設定でアプリとイベント名を明示的に選択する必要があります。
* **カスタムソースのイベントファイル：** コラボレーターがBigQuery、S3、Snowflakeなどの外部データファイルへのアクセスを設定し、user\_id、campaign\_id、SKUなどの主要フィールドをDCPのスキーマにマッピングして、アトリビューションに使用できるようにします。

<div id="2-prepare-and-map-conversion-data" />

### 2. コンバージョンデータの準備とマッピング

コンバージョンイベントには、DCPがキャンペーンによって生じた行動を判別するために使用するSKUとユーザー識別子が含まれます。

* DCPが、キャンペーンマッピングのデータソースとコンバージョンイベント内のSKUを対応付け、計測対象のキャンペーンによって発生したコンバージョンを特定します。
* どのキャンペーンにも一致しないコンバージョンは、**オーガニック**として扱います。

<div id="3-link-conversions-to-engagements" />

### 3. コンバージョンとエンゲージメントの紐付け

DCPが、次の条件でコンバージョンをエンゲージメントに紐付けます。

* **ユーザーID**が共通している
* **キャンペーンID**が同じである

これにより、キャンペーンとエンゲージメントの両方のメタデータを付加した、アトリビューション済みのコンバージョンレコードが作成されます。

<div id="4-split-multi-sku-conversions" />

### 4. 複数SKUを含むコンバージョンの分割

コンバージョンイベントに複数のSKUが含まれる場合は、次のように処理します。

* DCPがレコードを、**SKUを1つずつ含む**複数のレコードに分割します。
* 各レコードには、1つの**コンバージョン対象**に関するアトリビューションが反映されます。

<div id="5-filter-non-target-skus" />

### 5. 対象外のSKUの除外

関連するコンバージョンのみを残すため、次のように処理します。

* DCPが、関連するキャンペーンのコンバージョン対象として定義されていないSKUのレコードを除外します。

<div id="6-deduplicate-conversion-events" />

### 6. コンバージョンイベントの重複排除

アトリビューションの前に、DCPが重複を排除します。

* 同じカスタムソースの重複レコード（繰り返しアップロードされたレコードなど）は破棄します。
* 一致するアプリ内イベント（IAE）が存在する場合は、カスタムソースのレコードより優先します。

<div id="7-apply-attribution-logic" />

### 7. アトリビューションロジックの適用

DCPが、次のルールでAppsFlyerのラストタッチアトリビューションモデルを適用します。

* **1件のコンバージョンに複数のエンゲージメントがある場合**：AppsFlyerの優先順位に基づいて<strong>「ラストタッチ」</strong>を選択します。
* **1件のエンゲージメントに複数のコンバージョンが紐付く場合**：**最初の**コンバージョンのみをそのエンゲージメントに紐付け、それ以降のコンバージョンは未アトリビューションのままにします。

> 詳しくは、「アトリビューション方式の優先順位（アトリビューションウォーターフォール）」を参照してください。

<div id="8-output-attributed-conversion-dataset" />

### 8. 出力：アトリビューション済みコンバージョンのデータセット

最終的な出力には、次の内容が含まれます。

* コンバージョンごとに、1つのキャンペーンのエンゲージメントへのアトリビューション
* 整理・検証済みのSKU単位のコンバージョンレコード
* DCPがアトリビューション済みのコンバージョンを集計し、コンバージョン総数などのインサイトを生成します。
* 分析ダッシュボードやデータ出力に利用できるコンバージョンレコード

</Accordion>

<div id="offsite-measurement-flow" />

<Accordion title="オフサイト計測の流れ">

**オフサイトのコンバージョンイベント**は、コラボレーターから**カスタムソースファイル**で提供されます。GoogleクリックID（`gclid`）やFacebookクリックID（`fbclid`）など、アトリビューションに必要な識別子を含める必要があります。これらのイベントをGoogleやMetaなどの外部プラットフォームと共有すると、各プラットフォームが自社のキャンペーンレコードと照合し、キャンペーン、広告セット、クリエイティブの識別子などの**追加のメタデータ**を返します。

<div id="1-prepare-conversion-data" />

### 1. コンバージョンデータの準備

コラボレーションの設定に基づき、コンバージョンレコードを標準化します。

* コラボレーターがカスタムフィールドを、DCPの統一コンバージョンスキーマにマッピングします。
* Google AdsとMeta Adsにはそれぞれ固有の必須フィールドがあります。次に進む前に、検証ルールによりマッピングが各パートナーの要件を満たしているか確認します。

<div id="2-deduplicate-conversion-events" />

### 2. コンバージョンイベントの重複排除

アトリビューションの前に、DCPが同じカスタムソースの重複レコード（繰り返しアップロードされたレコードなど）を破棄します。

<div id="3-filter-for-sharing-eligibility" />

### 3. 共有条件による絞り込み

DCPが、オフサイトのコンバージョンが次の共有条件を満たすか確認します。

* チャネル固有の有効な識別子（GCLID、FBCLIDなど）がある。
* 定義されたキャンペーンアクションまたはSKUに一致する。
* ルックバック期間内に発生している。
  * Meta：クリックスルー、ビュースルーともに1日、7日、または28日。
  * Google：プラットフォーム側で定義します。APIによる上書きはサポートしていません。

いずれかの条件を満たさないコンバージョンは、パートナーとの共有対象から除外します。

<div id="4-filter-according-to-last-touch-attribution" />

### 4. ラストタッチアトリビューションに基づく絞り込み

最も直近の接触に基づいてアトリビューション先を決定します。

* GoogleまたはMetaの有効なクリックIDがより直近の接触に該当する場合は、そのパートナーに紐付け、そのパートナーとのみ共有します。
* コンバージョンに両方のクリックIDがある場合は、より直近のものを採用します。

<div id="5-share-with-google-and-meta" />

### 5. GoogleおよびMetaとの共有

条件を満たすコンバージョンを、パートナーAPIを介して安全に共有します。

* **Meta：** Conversions API（CAPI）
* **Google：** Offline Conversion API（OCI）

各コンバージョンの送信先は、1つのパートナーのみです。コラボレーターは、送信先アカウント（MetaのデータセットIDまたはGoogleのコンバージョンアクションID）を設定する必要があります。

<div id="6-google-and-meta-response-enrichment" />

### 6. GoogleおよびMetaの応答によるデータの拡充

GoogleとMetaが、Insights APIを介して次の情報を含む追加のアトリビューションデータを返します。

* キャンペーンID
* 広告セットID
* 広告ID
* クリエイティブID

AppsFlyerが、情報を追加したレコードに基づいてアトリビューションを実行します。

<div id="7-output-attributed-conversion-dataset" />

### 7. 出力：アトリビューション済みコンバージョンのデータセット

最終的な出力には、次の内容が含まれます。

* 整理・検証済みのSKU単位のコンバージョンレコード
* DCPがアトリビューション済みのコンバージョンを集計し、コンバージョン総数などのインサイトを生成します。
* 分析ダッシュボードやデータ出力に利用できるコンバージョンレコード

</Accordion>

<div id="combined-onsite-and-offsite-measurement-flow" />

<Accordion title="オンサイトとオフサイトを併用する場合の計測の流れ">

以下は、AppsFlyerのデータコラボレーションプラットフォーム（DCP）が、次のような複数のソースから得られるコンバージョンデータを処理する流れです。

* **オンサイトのコンバージョン**：CMNまたは広告主のモバイルアプリやWebサイトから収集したアプリ内イベントとカスタムソースのレコードを含みます。 DCPが、AppsFlyerのアトリビューションロジックを使用して、これらのコンバージョンのアトリビューションを内部で処理します。
* **オフサイトのコンバージョン**：カスタムソースで提供されたコンバージョンデータを、GoogleやMetaなどの外部プラットフォームと共有します。各プラットフォームが自社のキャンペーンレコードと照合し、キャンペーン、広告セット、クリエイティブの識別子などの追加のメタデータを返します。

DCPは、オフサイトとオンサイトのすべてのコンバージョンデータに対して、重複排除、アトリビューション、情報の追加、結合を行い、統一されたパフォーマンスデータセットを生成します。

<Image align="center" alt="Notion 2025-08-25 16.10.35.png" src="https://files.readme.io/1552e0c84bf4ca98ef0fd9f96096f68bbf1a1f846f3fcc995e1aa0afe065a651-38422017654929.png" width="1622px" />

<div id="1-on-site-and-off-site-record-processing-is-performed" />

### 1. オンサイトとオフサイトのレコードの処理

コラボレーションの設定に基づき、コンバージョンレコードを標準化します。

* オンサイトでは、オンサイトアトリビューションのステップ6までを実行します。
* オフサイトでは、オフサイトアトリビューションのステップ4までを実行します。

<div id="2-apply-last-touch-attribution" />

### 2. ラストタッチアトリビューションの適用

最も直近の接触に基づいてアトリビューション先を決定します。

* CMN（オンサイト）のイベントが最も直近の場合は、コンバージョンをCMNに紐付け、MetaやGoogleとは共有しません。
* GoogleまたはMetaの有効なクリックIDがより直近の接触に該当する場合は、そのパートナーに紐付け、そのパートナーとのみ共有します。
* コンバージョンに両方のクリックIDがある場合は、より直近のものを採用します。

<div id="3-share-with-google-and-meta" />

### 3. GoogleおよびMetaとの共有

条件を満たすコンバージョンを、パートナーAPIを介して安全に共有します。

* **Meta：** Conversions API（CAPI）
* **Google：** Offline Conversion API（OCI）

各コンバージョンの送信先は、1つのパートナーのみです。広告主は、送信先アカウント（MetaのデータセットIDまたはGoogleのコンバージョンアクションID）を設定する必要があります。

<div id="4-off-site-response-enrichment" />

### 4. オフサイトの応答によるデータの拡充

GoogleとMetaが、Insights APIを介して次の情報を含む追加のアトリビューションデータを返します。

* キャンペーンID
* 広告セットID
* 広告ID
* クリエイティブID

<div id="5-on-site-and-off-site-conversion-merge" />

### 5. オンサイトとオフサイトのコンバージョンの統合

DCPは、これらのオフサイトのコンバージョンとオンサイトのコンバージョンを統合し、各コンバージョンが次の条件を満たす最終データセットを作成します。

* Google、Meta、CMNのいずれか1つのソースにアトリビューションされている
* キャンペーンのメタデータが付加されている
* ダッシュボード、データ出力、パフォーマンス分析に利用できる

</Accordion>

<div id="set-up-collaboration-measurement" />

## コラボレーション計測の設定

計測の設定は次の6つのステップに分かれており、それぞれに専用の記事があります。

1. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-determine-your-collaboration-measurement-use-cas">コラボレーション計測のユースケースの特定</Anchor>
2. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement">アトリビューション処理に使用するデータソースの準備</Anchor>
3. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-configure-collaboration-measurement">データソースへのアクセスとアトリビューションのためのDCPの設定</Anchor>
4. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-view-measurement-dashboard">ダッシュボードでのアトリビューション済み計測データの確認</Anchor>
5. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-view-measurement-reports">レポートでのアトリビューション済み計測データの確認</Anchor>
6. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-run-a-dynamic-query-in-dcp">ダイナミッククエリの実行</Anchor>

<div data-zendesk-anchors="the-three-data-sources-of-measurement=%E8%A8%88%E6%B8%AC%E3%81%AB%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B3%E3%81%A4%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9 h_01K3GNC7NFJV6W4NPEXJ4SKSKA=%E8%A8%88%E6%B8%AC%E3%81%AB%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B3%E3%81%A4%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9 h_01K3GNC7NF2ZASWHYZJCPYHF2D=conversions h_01K3GNC7NFMAQ8S8A0YN79YRM8=engagements h_01K3GNC7NG2QYKV3ZTGYEHMDYT=campaign-mapping onsite-vs-offsite-campaigns=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E9%81%95%E3%81%84 h_01K3GNC7NGP2FXZXQRAS5H8DE1=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E9%81%95%E3%81%84 h_01K3GNC7NGDDSBGTPD7WVH1H2N=offsite-campaigns h_01K3GNC7NGKHSC7W6B5GG3M10Y=onsite-campaigns h_01K3GNC7NGMG4CCSWVJAVEN24E=combined-onsite-and-offsite-campaigns the-dcp-measurement-process=dcp%E3%81%AE%E8%A8%88%E6%B8%AC%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9 h_01K3GNC7NG1S37JPMH31A6RRSR=dcp%E3%81%AE%E8%A8%88%E6%B8%AC%E3%83%97%E3%83%AD%E3%82%BB%E3%82%B9 h_01K3GNC7NGKJNH3BX53PJ9HQ90=onsite-measurement-flow 1-configure-measurement-sources=1-%E8%A8%88%E6%B8%AC%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3GPJQJC29ZJJTMM9BHA97H1=1-%E8%A8%88%E6%B8%AC%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A8%AD%E5%AE%9A 2-prepare-and-map-conversion-data=2-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01K3GNC7NGMSPQTGNNCRYVWWW4=2-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 3-link-conversions-to-engagements=3-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%A8%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E7%B4%90%E4%BB%98%E3%81%91 h_01K3GNC7NGJPNZ3EEMHQP5E04V=3-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%A8%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E7%B4%90%E4%BB%98%E3%81%91 4-split-multisku-conversions=4-%E8%A4%87%E6%95%B0sku%E3%82%92%E5%90%AB%E3%82%80%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E5%88%86%E5%89%B2 h_01K3GNC7NG6DX2B825C5B6TVS0=4-%E8%A4%87%E6%95%B0sku%E3%82%92%E5%90%AB%E3%82%80%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E5%88%86%E5%89%B2 5-filter-nontarget-skus=5-%E5%AF%BE%E8%B1%A1%E5%A4%96%E3%81%AEsku%E3%81%AE%E9%99%A4%E5%A4%96 h_01K3GNC7NGSED134G0PGDZGPDB=5-%E5%AF%BE%E8%B1%A1%E5%A4%96%E3%81%AEsku%E3%81%AE%E9%99%A4%E5%A4%96 6-deduplicate-conversion-events=6-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%87%8D%E8%A4%87%E6%8E%92%E9%99%A4 h_01K3GNC7NGBDJ2JCY0HQ61412X=6-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%87%8D%E8%A4%87%E6%8E%92%E9%99%A4 7-apply-attribution-logic=7-%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AD%E3%82%B8%E3%83%83%E3%82%AF%E3%81%AE%E9%81%A9%E7%94%A8 h_01K3GNC7NG7Y8XZ9VH3SK47DAR=7-%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AD%E3%82%B8%E3%83%83%E3%82%AF%E3%81%AE%E9%81%A9%E7%94%A8 8-output-attributed-conversion-dataset=8-%E5%87%BA%E5%8A%9B%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%B8%88%E3%81%BF%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88 h_01K3GNC7NGFY21QVJY8QRNHGVK=8-%E5%87%BA%E5%8A%9B%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%B8%88%E3%81%BF%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88 h_01K3GNC7NHG5GBRC0X4M5DZ6PP=offsite-measurement-flow 1-prepare-conversion-data=1-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%BA%96%E5%82%99 h_01K3GNC7NH3CP2HMZTFDK050FA=1-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%BA%96%E5%82%99 2-deduplicate-conversion-events=2-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%87%8D%E8%A4%87%E6%8E%92%E9%99%A4 h_01K3GNC7NHD0REAV4Q4EMEXPPX=2-%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%87%8D%E8%A4%87%E6%8E%92%E9%99%A4 3-filter-for-sharing-eligibility=3-%E5%85%B1%E6%9C%89%E6%9D%A1%E4%BB%B6%E3%81%AB%E3%82%88%E3%82%8B%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF h_01K3GNC7NHX6VN5XV5ADTH92CT=3-%E5%85%B1%E6%9C%89%E6%9D%A1%E4%BB%B6%E3%81%AB%E3%82%88%E3%82%8B%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF 4-filter-according-to-lasttouch-attribution=4-%E3%83%A9%E3%82%B9%E3%83%88%E3%82%BF%E3%83%83%E3%83%81%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E5%9F%BA%E3%81%A5%E3%81%8F%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF h_01K3GNC7NH598P4G6VVSBQNVTF=4-%E3%83%A9%E3%82%B9%E3%83%88%E3%82%BF%E3%83%83%E3%83%81%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E5%9F%BA%E3%81%A5%E3%81%8F%E7%B5%9E%E3%82%8A%E8%BE%BC%E3%81%BF 5-share-with-google-and-meta=5-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%A8%E3%81%AE%E5%85%B1%E6%9C%89 h_01K3GNC7NHAQMGXH6JJKEWHGV5=5-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%A8%E3%81%AE%E5%85%B1%E6%9C%89 6-google-and-meta-response-enrichment=6-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%AE%E5%BF%9C%E7%AD%94%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%8B%A1%E5%85%85 h_01K3GNC7NHVWVZ10A1Y4DW5M6G=6-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%AE%E5%BF%9C%E7%AD%94%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%8B%A1%E5%85%85 7-output-attributed-conversion-dataset=7-%E5%87%BA%E5%8A%9B%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%B8%88%E3%81%BF%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88 h_01K3GNC7NHFTD0CKQ2GSNNCE25=7-%E5%87%BA%E5%8A%9B%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%B8%88%E3%81%BF%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BB%E3%83%83%E3%83%88 h_01K3GNC7NHM6HAYCJ9Q1CX359B=combined-onsite-and-offsite-measurement-flow 1-onsite-and-offsite-record-processing-is-performed=1-%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E5%87%A6%E7%90%86 h_01K3GNC7NHW2M399S909QZE9H9=1-%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%83%AC%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E5%87%A6%E7%90%86 2-apply-lasttouch-attribution=2-%E3%83%A9%E3%82%B9%E3%83%88%E3%82%BF%E3%83%83%E3%83%81%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%A9%E7%94%A8 h_01K3GNC7NH3XJRK6N0PC8BWPXT=2-%E3%83%A9%E3%82%B9%E3%83%88%E3%82%BF%E3%83%83%E3%83%81%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%A9%E7%94%A8 3-share-with-google-and-meta=3-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%A8%E3%81%AE%E5%85%B1%E6%9C%89 h_01K3GNC7NHXMDC2CQQN8Q95DNH=3-google%E3%81%8A%E3%82%88%E3%81%B3meta%E3%81%A8%E3%81%AE%E5%85%B1%E6%9C%89 4-offsite-response-enrichment=4-%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E5%BF%9C%E7%AD%94%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%8B%A1%E5%85%85 h_01K3GNC7NHVGQNNVWMKZTAQ03D=4-%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E5%BF%9C%E7%AD%94%E3%81%AB%E3%82%88%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E6%8B%A1%E5%85%85 5-onsite-and-offsite-conversion-merge=5-%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E7%B5%B1%E5%90%88 h_01K3GNC7NH2PZ2KFBJHTG1ZZTE=5-%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%AE%E7%B5%B1%E5%90%88 set-up-collaboration-measurement-in-four-steps=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3GNC7NHSCW4C2845N0MVQZM=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A" />
