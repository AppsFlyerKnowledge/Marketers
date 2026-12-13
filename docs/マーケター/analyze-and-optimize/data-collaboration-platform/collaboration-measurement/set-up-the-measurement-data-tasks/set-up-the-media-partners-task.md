---
title: 「メディアパートナー」タスクの設定
metadata:
  keywords:
    - Marketers
    - Data Management
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Data Management
  created_at: '2025-08-18T11:36:01Z'
  edited_at: '2026-11-18T15:00:32Z'
  id: 38191067035153
  locale: ja
  section: Set up the measurement data tasks
  section_id: 38035061674769
  url: https://support.appsflyer.com/hc/ja/articles/38191067035153
---
> **概要：** オフサイトキャンペーンのメディアパートナーを設定する方法を説明します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#off-site-campaigns">オフサイトキャンペーン</Anchor>のメディアパートナーと対象のコンバージョンを共有し、その集計パフォーマンスデータを受信するには、まずキャンペーンを配信する媒体アカウントとDCPを接続する必要があります。この接続により、AppsFlyerがメディアパートナーへのコンバージョンデータの送信方法を識別します。

<div id="prerequisites" />

## 前提条件

「メディアパートナー」タスクを設定する前に、コラボレーションのオーナーが、FacebookやGoogleなどの外部アカウントを所有するコラボレーターにタスクを割り当てる必要があります。詳しくは、設定タスクの割り当てを参照してください。

<div id="create-a-media-partner-connection" />

<Accordion title="メディアパートナー接続の作成">

<div id="note" />

> 📘 **注意**
>
> タスクが<strong>「計測設定」</strong>ページに表示されるのは、データの提供方法にカスタムソースを使用する<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#off-site-campaigns">オフサイトキャンペーン</Anchor>を設定した場合のみです。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#set-conversion-data-provision-method">コンバージョンデータの提供方法の設定</Anchor>を参照してください。

メディアパートナー接続を選択または作成するには、次の手順に従います。

1. <strong>「計測設定」</strong>ページで、<strong>「メディアパートナー」</strong>タスクをクリックします。

   <div id="note-1" />

   > 📘 **注意**
   >
   > * <strong>「メディアパートナー」</strong>ダイアログがロックされている場合、<strong>「メディアパートナー」</strong>タスクは連携相手に割り当てられており、内容を表示できません。コラボレーションのオーナーであれば、ロックを解除してタスクを自分に割り当て直すことができます。ただし、それまでの設定は削除され、タスクはリセットされます。
   > * <strong>「メディアパートナー」</strong>パネルがグレー表示されている場合は、コラボレーションのオーナーに「メディアパートナー」タスクの割り当てを依頼してください。

2. メディアパートナーダイアログで、<strong>「+ メディアパートナーを接続」</strong>をクリックします。
3. <strong>「メディアパートナーを接続」</strong>ダイアログで、キャンペーンを配信する媒体アカウントへのメディアパートナー接続を作成または選択します。
   * **既存の接続がある場合は、次の手順で選択します。**
     * <strong>「接続の選択」</strong>ドロップダウンで、既存の接続を選択します。
   * **接続がない場合は、次の手順で作成します。**
     1. <strong>「+ 新しい接続」</strong>をクリックします。
     2. **新しいメディアパートナー接続**ウィンドウで、**Meta Ads**や**Google Ads**などのメディアパートナーを選択します。
     3. <strong>「接続名」</strong>フィールドに、新しい接続の名前を入力します。
     4. <strong>「[Media Partner]にログイン」</strong>をクリックし、メディアパートナーのログインウィンドウで認証を完了します。
     5. 認証が完了したら、<strong>「保存」</strong>をクリックします。保存すると、<strong>「メディアパートナーを接続」</strong>ダイアログの<strong>「接続の選択」</strong>ドロップダウンで、新しい接続が自動的に選択されます。

</Accordion>

<div id="set-the-google-ads-conversion-action-id-parameter" />

<Accordion title="Google AdsのコンバージョンアクションIDパラメータの設定">

メディアパートナーがGoogle Adsの場合は、コンバージョンアクションIDパラメータをDCPに提供します。コンバージョンアクションIDはGoogle Adsアカウントから取得し、Google Adsに送信するコンバージョンデータに含めます。 コンバージョンアクショ**ン**のタイプは`UPLOAD_CLICKS`である必要があります。

Google Adsのコンバージョンアクションについては、<Anchor target="_blank" href="https://support.google.com/google-ads/answer/12216226?hl=en">Google Adsのドキュメント</Anchor>を参照してください。

Google AdsのコンバージョンアクションIDを設定するには、次の手順に従います。

1. <strong>「接続の選択」</strong>ドロップダウンで、Google Adsの接続を選択します。
2. <strong>「メディアパートナーを接続」</strong>ダイアログで、次のフィールドの**少なくとも1つ**にGoogle AdsのコンバージョンアクションIDを入力します。**注意：** 複数のWebまたはモバイルのアセットに同じIDを使用できます。IDを割り当てないアセットがあっても構いません。ただし、コンバージョンアクションIDがないアセットはアトリビューションの対象外です。

   * **Webコンバージョンアクション：** 連携相手のWebサイトで発生したコンバージョンイベントに使用するコンバージョンアクションIDです。**コンバージョンアクション**のタイプは`UPLOAD_CLICKS`である必要があります。
   * **アプリのコンバージョンアクション（アプリごと）：** 連携相手のアプリで発生したコンバージョンイベントに使用するコンバージョンアクションIDです。対応するコンバージョンアクションIDを入力します。こちらもタイプは`UPLOAD_CLICKS`である必要があります。

   <div id="note-2" />

   > 📘 **注意**
   >
   > これらのコンバージョンアクションは**DCP計測専用**とし、他のトラフィックには使用しないでください。

3. <strong>「完了」</strong>をクリックし、メインダイアログに戻ります。
4. 接続が一覧に表示されていることを確認し、<strong>「保存」</strong>をクリックします。
5. <strong>「計測設定」</strong>ページで、メディアパートナーに緑色のチェックマークが付き、ステータスが**接続済み**になっていることを確認します。

</Accordion>

<div id="set-the-meta-ads-meta-pixel-and-dataset-id-parameters" />

<Accordion title="Meta AdsのMetaピクセルとデータセットIDパラメータの設定">

メディアパートナーがMeta Adsの場合は、MetaピクセルとデータセットIDパラメータをDCPに提供します。 MetaピクセルとデータセットIDはMeta Adsアカウントから取得し、Meta Adsに送信するコンバージョンデータに含めます。

<Anchor target="_blank" href="https://www.facebook.com/business/help/952192354843755?id=1205376682832142">Metaピクセル</Anchor>と<Anchor target="_blank" href="https://www.facebook.com/business/help/5818684664831465?id=490360542427371">データセットID</Anchor>については、Meta Adsのドキュメントを参照してください。

Meta AdsのMetaピクセルとデータセットIDを設定するには、次の手順に従います。

1. <strong>「接続の選択」</strong>ドロップダウンで、Meta Adsの接続を選択します。
2. <strong>「メディアパートナーを接続」</strong>ダイアログで、次のフィールドの**少なくとも1つ**にMetaまたはピクセルのIDを入力します。**注意：** IDを割り当てないアセットがあっても構いません。ただし、対応するIDがないアセットはアトリビューションの対象外です。

   * **Metaピクセル：** 連携相手のWebサイトで発生したコンバージョンイベントに使用するIDです。
   * **データセットID（アプリごと）：** 連携相手のアプリで発生したコンバージョンイベントに使用するIDです。

   <div id="warning" />

   > ❗️ **警告**
   >
   > データセットとMetaピクセルは、次の条件を満たす必要があります。
   >
   > * DCP専用に作成されていること。
   > * クライアントから**コンバージョンを直接受信しない**こと。
   > * MetaピクセルとデータセットIDは相互に置き換え可能です。


   <div id="note-3" />

   > 📘 **注意**
   >
   > DCPと認証情報を共有する**システムユーザー**は、次の条件を満たす必要があります。
   >
   > * データセットへの**アクセス権**があること。
   > * **ads\_read**権限が付与されていること。

3. <strong>「完了」</strong>をクリックし、メインダイアログに戻ります。
4. 接続が一覧に表示されていることを確認し、<strong>「保存」</strong>をクリックします。
5. <strong>「計測設定」</strong>ページで、メディアパートナーに緑色のチェックマークが付き、ステータスが**接続済み**になっていることを確認します。

</Accordion>

<div data-zendesk-anchors="prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K3G4VZX9X67EG0AA7GASSR51=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K3G4VZX9QBCX8NGQJ6GV02CS=create-a-media-partner-connection h_01K3G4VZX90X7GFX0S274EP5Y4=%E6%B3%A8%E6%84%8F h_01K3G4VZX9GX7JRZ7ZJPSG50VS=%E6%B3%A8%E6%84%8F-1 h_01K3G4VZX9S8V2DVCNGNBHEFAD=set-the-google-ads-conversion-action-id-parameter h_01K3G4VZX93P0K0B0R4DR1JMB3=%E6%B3%A8%E6%84%8F-2 h_01K3G4VZX9WC21793Q33431PCB=set-the-meta-ads-meta-pixel-and-dataset-id-parameters h_01K3G4VZX9KADAF2XXFEWVXG81=%E8%AD%A6%E5%91%8A h_01K3G4VZXAQBHPPE91WM7R2REH=%E6%B3%A8%E6%84%8F-3" />
