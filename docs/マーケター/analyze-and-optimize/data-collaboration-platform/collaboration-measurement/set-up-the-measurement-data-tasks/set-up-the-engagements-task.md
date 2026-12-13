---
title: 「エンゲージメント」タスクの設定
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
  created_at: '2025-08-18T10:19:20Z'
  edited_at: '2026-11-18T15:00:27Z'
  id: 38188042548113
  locale: ja
  section: Set up the measurement data tasks
  section_id: 38035061674769
  url: https://support.appsflyer.com/hc/ja/articles/38188042548113
---
> **概要：** オンサイトキャンペーンと、オンサイト・オフサイトを併用するキャンペーンのエンゲージメントイベントを設定する方法を説明します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#engagements">エンゲージメントイベント</Anchor>は、コンバージョンの前に発生した広告の表示やクリックなどのユーザー操作を記録します。オンサイトキャンペーンを単独で実施する場合、またはオフサイトキャンペーンと併用する場合にのみ設定します。オフサイトキャンペーンのエンゲージメントデータは、MetaやGoogleなどの外部パートナーから直接提供されます。この記事では、キャンペーンの種類に応じてエンゲージメントを設定する方法を説明します。

<div id="prerequisites" />

## 前提条件

「エンゲージメント」タスクを設定する前に、コラボレーションのオーナーが、エンゲージメントイベントの発生元となるプラットフォームを所有するコラボレーターにタスクを割り当てる必要があります。詳しくは、設定タスクの割り当てを参照してください。

<div id="set-up-engagements-for-on-site-or-combined-campaigns" />

## オンサイトキャンペーンまたは併用キャンペーンのエンゲージメント設定

オンサイトキャンペーンと併用キャンペーンでは、すべてのエンゲージメントイベントが、連携相手のアプリ、Webサイト、店舗内システムなどの自社環境で発生します。これらのエンゲージメントイベントは、通常、AppsFlyer SDKで収集するか、カスタムデータソースを介して送信し、オンサイトのユーザー行動のみに紐付けます。

<div id="1-prepare-engagement-data" />

<Accordion title="1. エンゲージメントデータの準備">

DCPでカスタムエンゲージメントソースを設定する前に、次のいずれかの方法でエンゲージメントデータを用意します。

* **カスタムソースファイル：** エンゲージメントソースファイルを作成し、クラウドサービスにアップロードします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-engagement-source-scheme">エンゲージメント用カスタムソースファイルの準備</Anchor>を参照してください。
* **AppsFlyer SDK：** アプリにAppsFlyer SDKを実装し、アプリ内のエンゲージメントイベントをDCPに自動送信します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-engagement-inapp-events">エンゲージメント用アプリ内イベントの準備</Anchor>を参照してください。

</Accordion>

<div id="2-open-engagement-settings" />

<Accordion title="2. エンゲージメント設定を開く">

<strong>「計測設定」</strong>ページでは、コラボレーション計測の設定の一環として、エンゲージメントの収集方法とアトリビューションを設定します。

<strong>「計測設定」</strong>ページを開くには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、設定するコラボレーションを選択します。
3. コラボレーションページの下部で、<strong>「計測の設定」</strong>をクリックします。
   * リンクがグレー表示されている場合は、コラボレーションの<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データソース</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンス</Anchor>を設定してください。
4. <strong>「計測設定」</strong>ページで、<strong>「エンゲージメント」</strong>パネルをクリックし、<strong>「エンゲージメント」</strong>ダイアログを開きます。

   <div id="note" />

   > 📘 **注意**
   >
   > * <strong>「エンゲージメント」</strong>ダイアログがロックされている場合、「エンゲージメント」タスクは連携相手に割り当てられており、内容を表示できません。コラボレーションのオーナーであれば、タスクを自分に割り当て直すことでロックを解除できます。ただし、それまでの設定は削除され、タスクはリセットされます。
   > * <strong>「エンゲージメント」</strong>パネルがグレー表示されている場合は、コラボレーションのオーナーに「エンゲージメント」タスクの割り当てを依頼してください。


</Accordion>

<div id="3-set-data-provision-method" />

<Accordion title="3. データの提供方法の設定">

エンゲージメントデータは、アプリ内イベント、カスタムソース、またはその両方でDCPに提供します。

* **アプリ内イベント**：モバイルアプリに実装したAppsFlyer SDKが、エンゲージメントイベントデータの提供元です。ユーザーが定義済みの操作を行うたびに、SDKがアプリからエンゲージメントイベントをリアルタイムで送信します。
* **カスタムソース**：クラウドに保存したカスタムソースファイルが、エンゲージメントイベントの提供元です。

DCPでエンゲージメントの提供方法を設定するには、次の手順に従います。

1. <strong>「エンゲージメント」</strong>ダイアログで、エンゲージメントの提供方法として、アプリ内イベント、カスタムソースファイル、またはその両方を選択します。
2. 提供方法に応じて、次の情報を入力します。
   * **アプリ内イベント：**
     1. エンゲージメントデータを含むアプリ内イベントを送信するアプリを選択します。
     2. <strong>「広告エンゲージメントイベントを選択」</strong>リストで、AppsFlyer SDKが送信するアプリ内イベントのうち、エンゲージメントイベントに該当するものを選択します。
     3. <strong>「広告対象の商品（SKU）を選択」</strong>リストで、アプリ内イベントのSKU値を含むパラメータを選択します。
   * **カスタムソース：**
     1. + <strong>「新しいエンゲージメントソース」</strong>をクリックします。
     2. <strong>「新しいエンゲージメントソース」</strong>ダイアログの<strong>「ソース名」</strong>フィールドに、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#要件とガイドライン">要件とガイドライン</Anchor>に従ってエンゲージメントソースの名前を入力します。
3. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="4-set-source-location" />

<Accordion title="4. ソースの保存場所の設定">

カスタムソースでDCPにエンゲージメントイベントを提供する場合は、DCPがクラウドサービス内のソースにアクセスするための情報を設定します。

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

<div id="5-map-engagement-source-fields" />

<Accordion title="5. エンゲージメントソースフィールドのマッピング">

カスタムソースでDCPにエンゲージメントイベントを提供する場合は、カスタムエンゲージメントソースのフィールドを、対応するDCPフィールドにマッピングします。

<div id="note-1" />

> 📘 **注意**
>
> **DCPのコンバージョンイベントデータベース**には、現在のコラボレーションのすべてのコンバージョンイベントが統一スキーマで保存されます。**アプリ内イベント**や、オンサイト・オフサイトを併用するキャンペーンの場合は**オフサイトキャンペーン**のコンバージョンイベントも含まれます。

**エンゲージメントソースのフィールドの読み込み**

エンゲージメントソースのフィールドがまだ読み込まれていない場合、DCPフィールドにマッピングするために、手動で読み込む必要がある場合があります。

エンゲージメントソースのフィールドを読み込むには、次の手順に従います。

1. <strong>「ソースフィールドをマッピング」</strong>ステップで、<strong>「ソースから項目を読み込む」</strong>をクリックします。
2. 手動でのフィールドの読み込みについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#1-ソースフィールドの読み込み">ソースフィールドの読み込み</Anchor>を参照してください。

**エンゲージメントフィールドの自動マッピング**

エンゲージメントソースのフィールドを読み込むと、DCPが対応するDCPフィールドに自動でマッピングします。自動マッピングには最大10秒かかる場合があります。マッピング結果がバナーに表示されます。マッピングされたフィールド数と、一致するフィールドが見つからなかったソース列を確認できます。

自動マッピングを再実行するには、<strong>「マッピングを更新」</strong>をクリックします。

**エンゲージメントフィールドのマッピング**

エンゲージメントソースのフィールドが読み込まれていれば、DCPフィールドにマッピングできます。

エンゲージメントのカスタムソースフィールドをマッピングするには、次の手順に従います。

1. **オンサイトとオフサイトを併用するキャンペーン**を設定する場合は、<strong>「ソースフィールドをマッピング」</strong>ステップで、<strong>「オンサイトアトリビューション用データ」</strong>を展開します。それ以外<strong>は、</strong>次のステップに進みます。
2. <strong>「必須」</strong>にあるフィールドをすべてマッピングします。
3. （任意）<strong>「追加データ（任意）」</strong>を展開し、追加のフィールドをマッピングします。
4. <strong>「保存」</strong>をクリックします。 **`{source name}`ソースを作成しました**というメッセージが表示されます。<Image alt="" src="https://files.readme.io/7741040e43860b110ad1ffa63a55dc08c51cf595717c2fde28f8e7501a1fddfc-38345272613265.png" width="40.62%" />

</Accordion>

<div data-zendesk-anchors="prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K3EFVGA56P7FB605JY1BQ34M=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 set-up-engagements-for-onsite-or-combined-campaigns=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%BE%E3%81%9F%E3%81%AF%E4%BD%B5%E7%94%A8%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01K3EFVGA6GT10BXJYE9SFM9TE=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%BE%E3%81%9F%E3%81%AF%E4%BD%B5%E7%94%A8%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A h_01K3EFVGA6NM4YKZ8MEEYXX58B=1-prepare-engagement-data h_01K3EFVGA65CFME4H3ZC89X471=2-open-engagement-settings h_01K3EFVGA618KT7PGSVQXF6JSV=%E6%B3%A8%E6%84%8F h_01K3EFVGA6BKGAS5GZR3GW2N2M=3-set-data-provision-method h_01K3EFVGA64CQTKZ8C227042PY=4-set-source-location h_01K3EFVGA6J7PX1QE8TRA42QEY=5-map-engagement-source-fields h_01K3EFVGA6E3WH7FEYCW09P74V=%E6%B3%A8%E6%84%8F-1" />
