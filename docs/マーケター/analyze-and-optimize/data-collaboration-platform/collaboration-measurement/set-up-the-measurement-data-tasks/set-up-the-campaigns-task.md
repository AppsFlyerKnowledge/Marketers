---
title: 「キャンペーン」タスクの設定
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
  created_at: '2025-08-18T11:31:27Z'
  edited_at: '2026-11-18T15:00:21Z'
  id: 38190881693969
  locale: ja
  section: Set up the measurement data tasks
  section_id: 38035061674769
  url: https://support.appsflyer.com/hc/ja/articles/38190881693969
---
> **概要：** オンサイト、オフサイト、または両方を併用する場合のキャンペーンソースの設定方法を説明します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#campaign-mapping">キャンペーンソース</Anchor>は、オンサイトのコンバージョンイベントを、対応するオフサイト、オンサイト、または両方を併用するキャンペーンに紐付け、正確なアトリビューションとパフォーマンスレポートの作成を可能にします。コンバージョンやエンゲージメントなど、DCPの他のタスクとは異なり、**「キャンペーン」タスクの設定はオンサイトとオフサイトで共通です**。キャンペーンの種類にかかわらず、同じ手順で設定します。

<div id="prerequisites" />

## 前提条件

「キャンペーン」タスクを設定する前に、コラボレーションのオーナーが、コンバージョンイベントの発生元となるプラットフォームを所有するコラボレーターにタスクを割り当てる必要があります。詳しくは、設定タスクの割り当てを参照してください。

<div id="set-up-the-campaigns-task" />

## 「キャンペーン」タスクの設定

キャンペーンソースは、オンサイト、オフサイト、または両方を併用するキャンペーンにおいて、内部のコンバージョンイベントをキャンペーンIDなどのキャンペーン単位の識別子に紐付けます。このタスクで設定するキャンペーン情報は、カスタムデータソースを介してDCPに送信されます。

<div id="1-prepare-campaign-data" />

<Accordion title="1. キャンペーンデータの準備">

DCPでキャンペーンソースを設定する前に、キャンペーンのカスタムソースを準備し、クラウドサービスにアップロードしてください。マッピングスキーマと、キャンペーンソースをクラウド環境に読み込む方法については、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンソースの準備</Anchor>を参照してください。

DCPでキャンペーンソースを設定するには、次の手順に従います。

1. <strong>「コラボレーション計測」</strong>ページを開きます。
2. <strong>「キャンペーン」</strong>をクリックします。
3. <strong>「キャンペーン」</strong>ダイアログで、<strong>「+ 新しいキャンペーンソース」</strong>をクリックします。
4. <strong>「新しいキャンペーンソース」</strong>ダイアログの<strong>「ソース名」</strong>フィールドに、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#要件とガイドライン">要件とガイドライン</Anchor>に従って名前を入力します。
5. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="2-open-campaigns-settings" />

<Accordion title="2. キャンペーン設定を開く">

<strong>「計測設定」</strong>ページでは、コラボレーションの設定の一環として、キャンペーンの収集方法、アトリビューション、およびメディアパートナーのデータとの紐付けを設定します。

<strong>「計測設定」</strong>ページを開くには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、設定するコラボレーションを選択します。
3. コラボレーションページの下部で、<strong>「計測の設定」</strong>をクリックします。
   * リンクが無効な場合は、コラボレーションの<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データソース</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンス</Anchor>を設定してください。
4. <strong>「計測設定」</strong>ページで、<strong>「キャンペーン」</strong>パネルをクリックし、<strong>「キャンペーン」</strong>ダイアログを開きます。

   <div id="note" />

   > 📘 **注意**
   >
   > * <strong>「キャンペーン」</strong>ダイアログがロックされている場合、<strong>「キャンペーン」</strong>タスクは連携相手に割り当てられており、内容を表示できません。コラボレーションのオーナーであれば、タスクを自分に割り当て直すことでロックを解除できます。ただし、それまでの設定は削除され、タスクはリセットされます。
   > * <strong>「キャンペーン」</strong>パネルがグレー表示されている場合は、コラボレーションのオーナーに「キャンペーン」タスクの割り当てを依頼してください。


</Accordion>

<div id="3-set-campaign-data-provision-method" />

<Accordion title="3. キャンペーンデータの提供方法の設定">

キャンペーンデータは、クラウドに保存したカスタムソースファイルでDCPに提供します。

DCPでキャンペーンデータの提供方法を設定するには、次の手順に従います。

1. <strong>「キャンペーン」</strong>ダイアログで、+ <strong>「新しいキャンペーンソース」</strong>をクリックします。
2. <strong>「新しいキャンペーンソース」</strong>ダイアログの<strong>「ソース名」</strong>ステップで、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#要件とガイドライン">要件とガイドライン</Anchor>に従って、<strong>「ソース名」</strong>フィールドにキャンペーンソースの名前を入力します。
3. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="4-set-source-location" />

<Accordion title="4. ソースの保存場所の設定">

クラウドサービス内のキャンペーンソースの保存場所を設定します。

1. <strong>「ソースの保存先を設定」</strong>ステップで、ソースへのアクセスに使用する接続を選択します。
   * アカウントに接続が設定されていない場合は、<strong>「新しい接続」</strong>ダイアログが開き、接続の作成を求められます。
   * 既存の接続があっても新しい接続を使用する場合は、<strong>「接続の選択」</strong>リストを開き、<strong>「+ 新しい接続」</strong>を選択します。
2. クラウドサービスに応じて、アクセス情報を設定します。
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#bigqueryのソースの保存場所">BigQuery</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#snowflakeのソースの保存場所">Snowflake</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#クラウドストレージのバケット内のソースの保存場所">Amazon S3とGCS</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#ローカルファイルを使用するソースの保存場所">ローカルファイルシステム</Anchor>
3. 新しいデータの処理方法を選択します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">ソースの同期方法の設定</Anchor>を参照してください。
4. <strong>「次へ」</strong>をクリックします。

</Accordion>

<div id="5-map-campaign-fields" />

<Accordion title="5. キャンペーンフィールドのマッピング">

カスタムソースを使用してDCPにキャンペーンデータを提供する場合は、カスタムキャンペーンソースのフィールドを、対応するDCPフィールドにマッピングします。

**キャンペーンソースのフィールドの読み込み**

キャンペーンソースのフィールドがまだ読み込まれていない場合、DCPフィールドにマッピングするために、手動で読み込む必要がある場合があります。

キャンペーンソースのフィールドを読み込むには、次の手順に従います。

1. <strong>「ソースフィールドをマッピング」</strong>ステップで、<strong>「ソースから項目を読み込む」</strong>をクリックします。
2. 手動でのフィールドの読み込みについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#1-ソースフィールドの読み込み">ソースフィールドの読み込み</Anchor>を参照してください。

**キャンペーンフィールドの自動マッピング**

キャンペーンソースのフィールドを読み込むと、DCPが対応するDCPフィールドに自動でマッピングします。自動マッピングには最大10秒かかる場合があります。マッピング結果がバナーに表示されます。マッピングされたフィールド数と、一致するフィールドが見つからなかったソース列を確認できます。

自動マッピングを再実行するには、<strong>「マッピングを更新」</strong>をクリックします。

**キャンペーンフィールドのマッピング**

キャンペーンソースのフィールドが読み込まれていれば、DCPフィールドにマッピングできます。

キャンペーンのカスタムソースフィールドをマッピングするには、次の手順に従います。

1. **ソースフィールド**の各フィールドを、**DCPフィールド**の対応するフィールドにマッピングします。
   * フィールドの一覧と説明は、キャンペーンのスキーマを参照してください。
2. <strong>「保存」</strong>をクリックします。 **campaign\_mappingソースを作成しました**というメッセージが表示されます。

</Accordion>

<div id="5-align-collaborator-name" />

<Accordion title="6. コラボレーター名の統一">

「キャンペーン」タスクの完了後、最後にコラボレーター名を統一します。 DCPアカウントごとにキャンペーンソースは1つしかないため、この設定が必要です。アカウントのオーナーは異なる相手と複数のコラボレーションを作成できるため、DCPが現在のコラボレーションの連携相手を識別できるようにする必要があります。

コラボレーター名を統一するには、次の手順に従います。

* <strong>「キャンペーン」</strong>ダイアログの**コラボレーター名を統一**で、現在のコラボレーションの連携相手を選択します。

</Accordion>

<div data-zendesk-anchors="prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K3BEVMGMPENVYY18EB0ANQCP=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 set-up-the-campaigns-task=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3BEVMGM6EEP6DY54HDDVKTR=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3BEVMGMC9C09FJTRVMS2J32=1-prepare-campaign-data h_01K3BEVMGMT28RXKBN31EBAFYJ=2-open-campaigns-settings h_01K3BEVMGMGV8GVGKZFDCSC0DF=%E6%B3%A8%E6%84%8F h_01K3BEVMGM2D9TA52F9F36Z31W=3-set-campaign-data-provision-method h_01K3BEVMGM67JV6VT6TBXTYACC=4-set-source-location h_01K3BEVMGNNFYFF939RHB8Z8E1=5-map-campaign-fields h_01K3BEVMGN4MAV9B0HP2TK5XCC=5-align-collaborator-name" />
