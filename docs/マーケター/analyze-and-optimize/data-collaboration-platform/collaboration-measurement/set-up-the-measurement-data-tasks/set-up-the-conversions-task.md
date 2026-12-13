---
title: 「コンバージョン」タスクの設定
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
  created_at: '2025-08-18T10:13:32Z'
  edited_at: '2026-11-18T15:00:24Z'
  id: 38187770114449
  locale: ja
  section: Set up the measurement data tasks
  section_id: 38035061674769
  url: https://support.appsflyer.com/hc/ja/articles/38187770114449
---
> **概要：** オンサイトとオフサイトのキャンペーンのコンバージョンイベントを設定する方法を説明します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#conversions">コンバージョンイベント</Anchor>は、さまざまなキャンペーン構成で、広告接触後の購入など、価値のあるユーザー行動を記録します。コンバージョンイベントの構造と内容は共通ですが、計測、アトリビューション、共有の方法は、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-campaigns">オンサイト</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#off-site-campaigns">オフサイト</Anchor>、または<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-and-off-site-campaigns">オンサイトとオフサイトの併用</Anchor>のいずれかによって異なります。この記事では、キャンペーンの種類ごとに「コンバージョン」タスクを設定する方法を説明します。

<div id="prerequisites" />

## 前提条件

「コンバージョン」タスクを設定する前に、コラボレーションのオーナーが、コンバージョンイベントの発生元となるプラットフォームを所有するコラボレーターにタスクを割り当てる必要があります。詳しくは、設定タスクの割り当てを参照してください。

<div id="set-up-on-site-campaign-conversions" />

## オンサイトキャンペーンのコンバージョン設定

オンサイトキャンペーンでは、すべてのコンバージョンイベントが、連携相手のアプリ、Webサイト、店舗内システムなどの自社環境で発生します。これらのコンバージョンイベントは、通常、AppsFlyer SDKで収集するか、カスタムデータソースを介して送信し、オンサイトのユーザーエンゲージメントのみに紐付けます。

オンサイトのコンバージョンを設定するには、次の手順に従います。

1. [コンバージョンデータの準備](#prepare-conversion-data)
2. [コンバージョン設定を開く](#open-conversion-settings)
3. [データの提供方法の設定](#set-conversion-data-provision-method)
4. [ソースの保存場所の設定](#set-conversion-source-location)
5. [オンサイトのコンバージョンソースフィールドのマッピング](#map-onsite-conversion-source-fields)

<div id="set-up-off-site-campaign-conversions" />

## オフサイトキャンペーンのコンバージョン設定

オフサイトキャンペーンでは、コンバージョンイベントは連携相手のアプリ、Webサイト、店舗内システムなどの自社環境で発生しますが、アトリビューションはMetaやGoogleなどの外部プラットフォームでのエンゲージメントに基づきます。

オフサイトのコンバージョンを設定するには、次の手順に従います。

1. [コンバージョンデータの準備](#prepare-conversion-data)
2. [コンバージョン設定を開く](#open-conversion-settings)
3. [データの提供方法の設定](#set-conversion-data-provision-method)
4. [ソースの保存場所の設定](#set-conversion-source-location)
5. [オフサイトのコンバージョンソースフィールドのマッピング](#map-offsite-conversion-source-fields)

<div id="set-up-on-site-and-off-site-conversions" />

## オンサイトとオフサイトを併用する場合のコンバージョン設定

オンサイトとオフサイトを併用するキャンペーンでは、連携相手の自社環境で発生したコンバージョンが、オンサイトまたはオフサイトのいずれのエンゲージメントにも紐付く可能性があります。

オンサイトとオフサイトのコンバージョンを設定するには、次の手順に従います。

1. [コンバージョンデータの準備](#prepare-conversion-data)
2. [コンバージョン設定を開く](#open-conversion-settings)
3. [データの提供方法の設定](#set-conversion-data-provision-method)
4. [ソースの保存場所の設定](#set-conversion-source-location)
5. [オンサイトのコンバージョンソースフィールドのマッピング](#map-onsite-conversion-source-fields)
6. [オフサイトのコンバージョンソースフィールドのマッピング](#map-offsite-conversion-source-fields)

<div id="configuration-activities" />

## 設定手順

<div id="prepare-conversion-data" />

<Accordion title="コンバージョンデータの準備">

DCPでカスタムコンバージョンソースを設定する前に、次のいずれかの方法でコンバージョンデータを用意します。

* **カスタムソースファイル：** コンバージョンソースファイルを作成し、クラウドサービスにアップロードします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョン用カスタムソースファイルの準備</Anchor>を参照してください。
* **AppsFlyer SDK：** アプリにAppsFlyer SDKを実装し、アプリ内のコンバージョンイベントをDCPに自動送信します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベントの準備</Anchor>を参照してください。

</Accordion>

<div id="open-conversion-settings" />

<Accordion title="コンバージョン設定を開く">

<strong>「計測設定」</strong>ページでは、オフサイトのコラボレーションの設定の一環として、コンバージョンとエンゲージメントの収集方法、アトリビューション、およびメディアパートナーとの共有方法を設定します。

<strong>「計測設定」</strong>ページを開くには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、設定するコラボレーションを選択します。
3. コラボレーションページの下部で、**「計測の設定」をクリックします。** （リンクが無効な場合は、コラボレーションの<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データソース</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンス</Anchor>を設定してください。）
4. <strong>「計測設定」</strong>ページで、<strong>「コンバージョン」</strong>パネルをクリックし、<strong>「コンバージョン」</strong>ダイアログを開きます。

   <div id="note" />

   > 📘 **注意**
   >
   > * <strong>「コンバージョン」</strong>ダイアログがロックされている場合、<strong>「コンバージョン」</strong>タスクは連携相手に割り当てられており、内容を表示できません。コラボレーションのオーナーであれば、タスクを自分に割り当て直すことでロックを解除できます。ただし、それまでの設定は削除され、タスクはリセットされます。
   > * <strong>「コンバージョン」</strong>パネルがグレー表示されている場合は、コラボレーションのオーナーに「コンバージョン」タスクの割り当てを依頼してください。


</Accordion>

<div id="set-conversion-data-provision-method" />

<Accordion title="コンバージョンデータの提供方法の設定">

コンバージョンデータは、アプリ内イベント、カスタムソース、またはその両方でDCPに提供します。

* **アプリ内イベント**：モバイルアプリに実装したAppsFlyer SDKが、コンバージョンイベントデータの提供元です。ユーザーがコンバージョンに該当する行動を取るたびに、SDKがアプリからコンバージョンイベントをリアルタイムで送信します。
* **カスタムソース**：クラウドに保存したカスタムソースファイルが、コンバージョンイベントの提供元です。

DCPでコンバージョンの提供方法を設定するには、次の手順に従います。

1. <strong>「コンバージョン」</strong>ダイアログで、コンバージョンの提供方法として、アプリ内イベント、カスタムソースファイル、またはその両方を選択します。
2. 提供方法に応じて、次の情報を入力します。
   * **アプリ内イベント：**
     1. コンバージョンデータを含むアプリ内イベントを送信するアプリを選択します。
     2. <strong>「コンバージョンイベントを選択」</strong>リストで、AppsFlyer SDKが送信するアプリ内イベントのうち、コンバージョンイベントに該当するものを選択します。
     3. <strong>「広告対象の商品（SKU）」</strong>フィールドで、コンバージョンイベントのSKUを含むパラメータを選択します。
   * **カスタムソース：**
     1. + <strong>「新しいコンバージョンソース」</strong>をクリックします。
     2. <strong>「新しいコンバージョンソース」</strong>ダイアログの<strong>「ソース名」</strong>フィールドに、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#要件とガイドライン">要件とガイドライン</Anchor>に従ってコンバージョンソースの名前を入力します。
3. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="set-conversion-source-location" />

<Accordion title="コンバージョンソースの保存場所の設定">

カスタムソースでコンバージョンイベントを提供する場合は、次の手順でDCPからアクセスできるようにします。

1. <strong>「ソースの保存先を設定」</strong>ステップで、ソースへのアクセスに使用する接続を選択します。
   * アカウントに接続が設定されていない場合は、<strong>「新しい接続」</strong>ダイアログが開き、接続の作成を求められます。
   * 既存の接続があっても新しい接続を使用する場合は、<strong>「接続の選択」</strong>リストを開き、<strong>「+ 新しい接続」</strong>を選択します。
2. クラウドサービスに応じて、ソースへのアクセス情報を設定します。
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#bigqueryのソースの保存場所">BigQuery</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#snowflakeのソースの保存場所">Snowflake</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#クラウドストレージのバケット内のソースの保存場所">Amazon S3とGCS</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#ローカルファイルを使用するソースの保存場所">ローカルファイルシステム</Anchor>
3. 新しいデータの処理方法を選択します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">ソースの同期方法の設定</Anchor>を参照してください。
4. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="map-onsite-conversion-source-fields" />

<Accordion title="オンサイトのコンバージョンソースフィールドのマッピング">

カスタムソースでDCPにコンバージョンイベントを提供する場合は、オンサイトのカスタムコンバージョンソースのフィールドを、対応するDCPフィールドにマッピングします。

<div id="note-1" />

> 📘 **注意**
>
> **DCPのコンバージョンイベントデータベース**には、現在のコラボレーションのすべてのコンバージョンイベントが統一スキーマで保存されます。**アプリ内イベント**や、オンサイト・オフサイトを併用するキャンペーンの場合は**オフサイトキャンペーン**のコンバージョンイベントも含まれます。

**コンバージョンソースのフィールドの読み込み**

コンバージョンソースのフィールドがまだ読み込まれていない場合、DCPフィールドにマッピングするために、手動で読み込む必要がある場合があります。

コンバージョンソースのフィールドを読み込むには、次の手順に従います。

1. <strong>「ソースフィールドをマッピング」</strong>ステップで、<strong>「ソースから項目を読み込む」</strong>をクリックします。
2. 手動でのフィールドの読み込みについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#1-ソースフィールドの読み込み">ソースフィールドの読み込み</Anchor>を参照してください。

**コンバージョンフィールドの自動マッピング**

コンバージョンソースのフィールドを読み込むと、DCPが対応するDCPフィールドに自動でマッピングします。自動マッピングには最大10秒かかる場合があります。マッピング結果がバナーに表示されます。マッピングされたフィールド数と、一致するフィールドが見つからなかったソース列を確認できます。

自動マッピングを再実行するには、<strong>「マッピングを更新」</strong>をクリックします。

**コンバージョンフィールドのマッピング**

コンバージョンソースのフィールドが読み込まれていれば、DCPフィールドにマッピングできます。

コンバージョンのカスタムソースフィールドをマッピングするには、次の手順に従います。

1. **併用型のオンサイト・オフサイトキャンペーン**を設定する場合は、<strong>「オンサイトアトリビューション用データ」</strong>を展開します。それ以外<strong>は、</strong>次のステップに進みます。
2. <strong>「必須」</strong>にあるフィールドをすべてマッピングします。
3. （任意）<strong>「追加データ（任意）」</strong>を展開し、追加のフィールドをマッピングします。

   <div id="note-5" />

   <div id="note-2" />

   > 📘 **注意**
   >
   > オフサイトキャンペーンと併用する場合に、オフサイトチャネルですでにマッピングされているフィールド（イベントIDなど）をマッピングすると、<strong>フィールドを上書きしますか？</strong>という メッセージが表示されます。<strong>「はい、続行」</strong>をクリックして確定すると、チャネル間でマッピングが適用されます。

4. <strong>「保存」</strong>をクリックします。 **`{source name}`ソースを作成しました**というメッセージが表示されます。<Image alt="" src="https://files.readme.io/7741040e43860b110ad1ffa63a55dc08c51cf595717c2fde28f8e7501a1fddfc-38345272613265.png" width="40.33%" />

</Accordion>

<div id="map-offsite-conversion-source-fields" />

<Accordion title="オフサイトのコンバージョンソースフィールドのマッピング">

カスタムソースでオフサイトキャンペーンのコンバージョンイベントを提供する場合は、オフサイトのカスタムコンバージョンソースのフィールドを、対応するDCPフィールドにマッピングします。

<div id="note-3" />

> 📘 **注意**
>
> **DCPのコンバージョンイベントデータベース**には、現在のコラボレーションのすべてのコンバージョンイベントが統一スキーマで保存されます。**アプリ内イベント**や、オンサイト・オフサイトを併用するキャンペーンの場合は**オンサイトキャンペーン**のコンバージョンイベントも含まれます。

**コンバージョンソースのフィールドの読み込み**

コンバージョンソースのフィールドがまだ読み込まれていない場合、DCPフィールドにマッピングするために、手動で読み込む必要がある場合があります。

コンバージョンソースのフィールドを読み込むには、次の手順に従います。

1. <strong>「ソースフィールドをマッピング」</strong>ステップで、<strong>「ソースから項目を読み込む」</strong>をクリックします。
2. 手動でのフィールドの読み込みについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#1-ソースフィールドの読み込み">ソースフィールドの読み込み</Anchor>を参照してください。

**コンバージョンフィールドの自動マッピング**

コンバージョンソースのフィールドを読み込むと、DCPが対応するDCPフィールドに自動でマッピングします。自動マッピングには最大10秒かかる場合があります。マッピング結果がバナーに表示されます。マッピングされたフィールド数と、一致するフィールドが見つからなかったソース列を確認できます。

自動マッピングを再実行するには、<strong>「マッピングを更新」</strong>をクリックします。

**コンバージョンフィールドのマッピング**

コンバージョンソースのフィールドが読み込まれていれば、DCPフィールドにマッピングできます。 MetaやGoogleなどの外部プラットフォームとコンバージョンデータを共有する際、AppsFlyerは、各パートナーが自社のキャンペーンのエンゲージメントイベントとコンバージョンを照合するために必要なフィールドのみを送信します。

ここに表示されるフィールドは、設定時に選択したコンバージョンソースの種類によって異なります。

1. **併用型のオンサイト・オフサイトキャンペーン**を設定する場合は、<strong>「オフサイトアトリビューション用データ」</strong>を展開します。それ以外<strong>は、</strong>次のステップに進みます。
2. データソースに応じて、**Meta Ads**または**Google Ads**を有効にします。

   <div id="note-4" />

   > 📘 **注意**
   >
   > MetaやGoogleなどの外部プラットフォームとコンバージョンデータを共有する際、AppsFlyerは、各パートナーが自社のキャンペーンのエンゲージメントイベントとコンバージョンを照合するために必要なフィールドのみを送信します。


   **Meta Adsのフィールドマッピング**

   **ソースフィールド**の各フィールドを、**DCPフィールド**の対応するフィールドにマッピングします。ここに表示されるDCPフィールドは、Meta Adsの必須パラメータに対応しています。

   * <strong>「必須」</strong>にある6つのフィールドをすべてマッピングします。
   * <strong>「追加データ（任意）」</strong>を展開し、名、IDFA、メールアドレスなどの追加フィールドをマッピングします。

   **Google Adsのフィールドマッピング**

   **ソースフィールド**の各フィールドを、**DCPフィールド**の対応するフィールドにマッピングします。ここに表示されるDCPフィールドは、Google Adsの必須パラメータに対応しています。

   * <strong>「必須」</strong>にある5つのフィールドをすべてマッピングします。
   * <strong>「少なくとも1つ必須」</strong>にある識別子を1つ以上マッピングします。
   * <strong>「追加データ（任意）」</strong>を展開し、収益、クライアントのユーザーエージェント、ハッシュ化された識別子などの推奨フィールドをマッピングします。

   > 📘 **注意**
   >
   > オンサイトキャンペーンと併用する場合に、オンサイトチャネルですでにマッピングされているフィールド（イベントIDなど）をマッピングすると、<strong>フィールドを上書きしますか？</strong>という メッセージが表示されます。<strong>「はい、続行」</strong>をクリックして確定すると、チャネル間でマッピングが適用されます。

3. <strong>「保存」</strong>をクリックして、ソースの設定を完了します。

</Accordion>

<div data-zendesk-anchors="prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K38T7G97M4403CPYYVG4F0SG=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 set-up-onsite-campaign-conversions=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01K38T7G970AVGNTPN6JN7E5SC=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A set-up-offsite-campaign-conversions=%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01K38T7G97KP9NHFPPFG3F4992=%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A set-up-onsite-and-offsite-conversions=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E4%BD%B5%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A h_01K38T7G97ZXZZQ48ZRY4A019F=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E4%BD%B5%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A configuration-activities=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01K38T7G975KF5036EZTNA4NYJ=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01K38T7G974NCK1XE35KG4CF79=prepare-conversion-data h_01K38T7G97156TM1AJD7HTNZ2K=open-conversion-settings h_01K38T7G97VGR60QBE1YP565XQ=%E6%B3%A8%E6%84%8F h_01K38T7G975CFGND94MK9B4PZS=set-conversion-data-provision-method h_01K38T7G979CKD39QCFV7ZESY5=set-conversion-source-location h_01K38T7G97XNE4AS4YE64QWK80=map-onsite-conversion-source-fields h_01K38T7G9738EZBAM1XVMASGK0=%E6%B3%A8%E6%84%8F-3 h_01K38T7G97HV111FQ6CQCQMXHH=%E6%B3%A8%E6%84%8F-2 h_01K38T7G976GHY5W6YDHJD1DY7=map-offsite-conversion-source-fields h_01K38T7G97WFBS0HHX1ASR2F5W=%E6%B3%A8%E6%84%8F-3 h_01K38T7G97MZF6RYY3YRG2EVPQ=%E6%B3%A8%E6%84%8F-4 h_01K38T7G976MJZWGDYMK6EB76A=%E6%B3%A8%E6%84%8F-5" />
