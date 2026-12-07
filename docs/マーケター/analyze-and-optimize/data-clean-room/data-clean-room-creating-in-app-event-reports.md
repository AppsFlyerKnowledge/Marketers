---
title: Data Clean Room ｜ アプリ内イベントレポートの作成
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2022-09-22T12:03:40Z'
  edited_at: '2026-11-10T18:55:40Z'
  id: 9312610473233
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/9312610473233
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** アプリのインストール後のユーザー行動に着目したアプリ内イベントレポートを作成します。アプリ内イベントのローデータから特定のイベントパラメータを抽出し、必要に応じてカスタムソースと照合したうえで、集計形式に処理して出力します。

<div id="creating-an-in-app-event-report" />

## アプリ内イベントレポートの作成

**以下の各タブに記載された手順に従って、アプリ内イベントレポートを作成します。**

**注意：** 読みやすさのため、手順を複数のタブに分けて説明しています。レポートを作成するには、すべての手順を完了する必要があります。*カスタムソースを使用しないレポートには、一部の手順は不要です。該当する箇所に明記しています。*

<div id="perform-preliminary-steps" />

<Accordion title="事前準備">

1. **DCR**の<strong>［レポート］</strong>タブに移動します。
2. <strong>［+ 新しいレポート］</strong>ボタンをクリックします。
3. ソースデータの種類として<strong>［アプリ内イベント］</strong>を選択し、画面右下の<strong>［次へ］</strong>をクリックします。
4. レポート名を入力します。
   * DCR上でレポートを識別しやすい名前を指定してください。
   * **重要：** 同じアカウント内の他のレポートと異なる名前を指定してください。名前が重複していると、[レポートを保存](/docs/data-clean-room-creating-in-app-event-reports#configure-report-settings-and-save-the-report)できません。
   * レポート名の要件：
     * 長さ：2～80文字
     * 使用できる文字：
       * 英字 **(A-Z, a-z)**
       * 数字 **(0-9)**。*名前の先頭には使用できません。*
       * ハイフン（-）。*名前の先頭には使用できません。*
     * 使用できない文字：
       * スペース
       * 上記以外の記号や特殊文字すべて

</Accordion>

<div id="select-sources" />

<Accordion title="ソースの選択">

レポートに使用するソースデータを指定します。

<div id="in-app-event-sources" />

#### **アプリ内イベントのソース**

* **アプリ：** AppsFlyerアカウント内のアプリを1つ以上選択します。
* **対象期間：** DCRがアプリ内イベントを検索する際、何日前までのデータを対象にするかを1～30日で指定します。
* **イベント：** レポートに含めるアプリ内イベントを1つ以上選択します。
  * **選択したアプリ**のアプリ内イベントのうち、SDKまたはサーバー間API（S2S）でAppsFlyerにデータを送信するよう設定されたものをすべて選択できます。
* **ソースの種類：** アプリ内イベントデータの種類を1つ以上選択します。 

| インストール | インストールのアトリビューションに紐づくアプリ内イベント<ul><li>ユーザーがモバイルアプリをダウンロード、インストールし、起動すると、インストールが記録されます。</li></ul> |
| --- | --- |
| リエンゲージメント | リエンゲージメントに紐づくアプリ内イベント<ul><li>特定のアプリを利用していなかったユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを起動すると、リエンゲージメントが記録されます。</li></ul> |
| リアトリビューション | リアトリビューションに紐づくアプリ内イベント<ul><li>特定のアプリをアンインストールした過去のユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを再インストールすると、リアトリビューションが記録されます。</li></ul> |

<div id="data-sources" />

#### **データソース**

1. ［任意］レポートに使用するソースを追加します。ソースを追加するかどうかを決める際は、カスタムソースを**使用する**レポートと**使用しない**レポートの違いに注意してください。
   * カスタムソースを**使用しない**レポートでは、アプリ内イベントのローデータから特定のイベントパラメータと値を抽出します。
   * カスタムソースを**使用する**レポートでは、アプリ内イベントのローデータから特定のイベントパラメータと値を抽出した後、カスタムソースのユーザーレベルデータ（BI・CRMシステムのデータなど）と照合します。
2. カスタムソースを使用するかどうかに応じて、次の手順に進んでください。
   * カスタムソースを**使用しない**場合は、**[「ディメンションの選択」](/docs/data-clean-room-creating-in-app-event-reports#select-dimensions)** に進み、以降のすべてのタブの手順を実施します。
   * カスタムソースを**使用する**場合は、次の[**「ソースの結合」**](#join-sources-only-for-reports-containing-custom-sources)タブと、以降のすべてのタブの手順を実施します。

</Accordion>

次の手順は、**カスタムソースを使用するレポートのみ**に必要です。

<div id="join-sources-only-for-reports-containing-custom-sources" />

<Accordion title="ソースの結合（カスタムソースを含むレポートのみ）">

ソース間のデータを照合するには、レポートで使用する各**カスタム**ソースに、アプリ内イベントデータの**照合キーとなる識別子**にマッピングされた<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services">識別子</Anchor>が必要です。

* アプリ内イベントレポートには、指定期間内に照合キーと一致する、選択したイベントが**すべて**含まれます。

<div id="what-is-a-key-identifier" />

#### **照合キーとなる識別子とは**

アプリ内イベントデータの以下のいずれかの識別子を、**照合キー**としてマッピングできます。

* **AppsFlyer ID（af\_id）：** アプリのインストール時にAppsFlyerが生成する、一意の識別子です。
  * AppsFlyerが記録するすべてのイベントに含まれます。
  * アプリを削除して再インストールすると、新しいAppsFlyer IDが生成されます。
* **顧客ユーザーID（CUID）：** 通常、ユーザー登録時にアプリ所有者が生成・設定する、ユーザー固有の識別子です。
  * CUIDでデータをマッピングするには、SDKまたはサーバー間API（S2S）を通じて<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">CUIDをAppsFlyerに送信</Anchor>するよう、アプリを設定する必要があります。

<div id="important" />

> 🚧 **重要**
>
> CUIDによる照合を許可していない媒体もあります。 AppsFlyer IDの使用を強くおすすめします。

<div id="mapping-schemes-directindirect" />

#### **マッピング方法（直接／間接）**

カスタムソースを複数含むレポートでは、いずれか1つをアプリ内イベントの照合キーに**直接**マッピングすれば構いません。他のカスタムソースは、次の例のように**直接または間接的に**マッピングできます。

<div id="example" />

> 📄 **例**
>
> <Image align="center" alt="dcr_mapping_identifiers_in-app events.png" src="https://files.readme.io/73d0e929663bda4e6f142c64d0228fdf1eeec3b02ef1560f6f03f2a089d00664-9969546429713.png" />
>
> 上図の例：
>
> * カスタムソース#1の識別子**AF**は、アプリ内イベントの照合キー**af\_id**に直接マッピングされています。
> * カスタムソース#2は、**user\_code** --> **AF** --> **af\_id**の順に間接的にマッピングされています。
> * カスタムソース#3は、より多くのソースを経由し、間接的にマッピングされています。
>   **user\_id** --> **user\_code** --> **AF** --> **af\_id**。
> * カスタムソース#4の識別子**ID**は、アプリ内イベントの照合キー**af\_id**に直接マッピングされています。
>   * カスタムソース#3の識別子**user\_id**を経由して間接的にマッピングすることもでき、どちらの方法でも問題ありません。
>
> ✓ すべてのカスタムソースが、アプリ内イベントの照合キー**af\_id**に直接または間接的にマッピングされているため、この方法で全ソース間のデータを照合できます。

</Accordion>

以降のタブの手順は、カスタムソースの有無にかかわらず、**すべてのアプリ内イベントレポート**に必要です。

<div id="select-dimensions" />

<Accordion title="ディメンションの選択">

DCRは、ユーザーレベルのデータをレポートとして出力できません。選択したディメンションでデータを集計・グループ化し、意思決定に必要な知見を提供します。

ディメンションとは、地域、インストール日、キャンペーンなど、アプリユーザーを分類するための属性です。

<div id="extracting-dimensions-from-event_value" />

#### **event\_valueからのディメンションの抽出**

SDKまたはS2S APIでAppsFlyerにアプリ内イベントを送信する際、ローデータの多くは<strong>event\_valueという1つのフィールドに格納されます。</strong>この構造化データフィールドには、アプリからAppsFlyerに送信するイベント用に設定した、個々のアプリ内イベントパラメータが含まれています。

アプリ内イベントレポートの大きな利点の1つは、選択したイベントの**event\_value**フィールドから、特定のパラメータと値を抽出できることです。

**DCRレポートで使用するディメンションをevent\_valueから抽出する手順：**

1. <strong>［ソースのディメンション］</strong>一覧で、次の <Image alt="extract_dimension_button.png" src="https://files.readme.io/c238da4a1d2a15fe2249070747fa6247db63ab4129b1c72804b84550675214f3-10754426767761.png" width="123px" /> ボタンをクリックします。

   <strong>［event\_valueからフィールドを抽出］</strong>ウィンドウが開きます。
2. <strong>［レポートフィールド］</strong>欄に、抽出したディメンションをレポートに表示する際の名前を入力します。
3. <strong>［event\_valueのパラメータ］</strong>一覧で、手順2で定義したレポートフィールド（ディメンション）にデフォルトでマッピングするアプリ内イベントパラメータを選択します。
   * **選択中のアプリ**で、**指定したアプリ内イベント**に設定されているパラメータを選択できます。
4. デフォルトのマッピングは、アプリやイベントによって異なる場合があります。その場合は、以下の操作を行います。
   1. <strong>［例外を追加］</strong>ボタンをクリックします。
   2. レポートフィールドのマッピングを変更するアプリとイベントを選択します。
   3. このアプリとイベントの組み合わせで、レポートフィールドにマッピングするアプリ内イベントパラメータを選択します。
   4. 設定する例外の数だけ、この操作を繰り返します。
5. 抽出するディメンションのマッピングを設定したら、event\_valueから別のディメンションも抽出する場合は<strong>［保存してさらに追加］</strong>を、メイン画面に戻る場合は<strong>［保存］</strong>をクリックします。

**抽出したディメンションを編集する手順：**

1. <strong>［ソースのディメンション］</strong>または<strong>［レポートのディメンション］</strong>一覧で、編集するディメンション名にカーソルを合わせます。
2. ディメンションの右側に表示される<Image alt="more_options_button.png" src="https://files.readme.io/d52908bc376b10d60f12ec401b8ba13adf1946ca4ef27cb7a588fae33a603384-10755347815441.png" width="21px" />ボタンをクリックします。
3. <strong>［抽出したフィールドを編集］</strong>を選択します。
4. 必要に応じて、<strong>［レポートフィールド］</strong>の名前やパラメータのマッピングを変更します。
5. <strong>［保存］</strong>をクリックして変更を保存します。

**抽出したディメンションを削除する手順：**

1. <strong>［ソースのディメンション］</strong>または<strong>［レポートのディメンション］</strong>一覧で、削除するディメンション名にカーソルを合わせます。
2. ディメンションの右側に表示される<Image alt="more_options_button.png" src="https://files.readme.io/d52908bc376b10d60f12ec401b8ba13adf1946ca4ef27cb7a588fae33a603384-10755347815441.png" width="21px" />ボタンをクリックします。
3. <strong>［フィールドを削除］</strong>を選択します。
   * <strong>注意：［レポートのディメンション］</strong>一覧から抽出したフィールドを削除すると、そのフィールドの定義も削除されます。定義を残してレポートからのみ除外するには、フィールドを選択し、<strong>［削除］</strong>ボタンで一覧から戻してください。

<div id="selecting-report-dimensions" />

#### **レポートのディメンションの選択**

アプリ内イベントレポートでは、以下をディメンションとして使用できます。

* event\_valueから抽出したディメンション
* [デフォルトのアプリ内イベントディメンション](/docs/data-clean-room-creating-in-app-event-reports#default-inapp-event-dimensions)
* レポートのカスタムソース内で<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#3-define-the-source-structure">ディメンションに分類した</Anchor>フィールド（該当する場合）

**レポートに含めるディメンションを選択する手順：**

1. 左側の<strong>［ソースのディメンション］</strong>一覧で1つ以上選択し、画面中央の<strong>［追加］</strong>ボタンを使って<strong>［レポートのディメンション］</strong>一覧に追加します。
   * 一覧内のディメンションは、検索バーで検索できます。
2. ディメンションを除外するには、<strong>［レポートのディメンション］</strong>一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［ソースのディメンション］</strong>一覧に戻します。
3. レポートに含めたいディメンションをすべて追加するまで、この操作を繰り返します。

**注意：** デフォルトでは、すべてのレポートがアプリ内イベントのディメンション**media\_source**でグループ化されます。このディメンションを使用しない場合は、<strong>［レポートのディメンション］</strong>一覧から除外できます。

<div id="optional-customizing-dimension-display-names" />

#### **［任意］ディメンションの表示名の変更**

デフォルトでは、アプリ内イベントデータまたはカスタムソース内のディメンション名が、そのままレポートに表示されます。レポート用にディメンション名を変更することもできます。

**ディメンションの表示名を変更する手順：**

1. <strong>［レポートのディメンション］</strong>一覧で、表示名を変更するディメンション名にカーソルを合わせます。
2. ディメンションの右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
3. レポートに表示する名前を入力します（最大50文字）。
4. <strong>［OK］</strong>で表示名を保存するか、<strong>［X］</strong>でキャンセルします。

**注意：抽出したディメンション**の名前を変更する場合は、前述の編集手順を使用してください。

<div id="preserving-privacy-while-grouping-by-dimension-regrouping" />

#### **ディメンションでのグループ化とプライバシー保護（再グループ化）**

データセットの規模や選択したディメンションの数などによっては、レポート内のグループに含まれるユーザー数が少なすぎて、出力できない場合があります。そのまま出力すると、ユーザーレベルデータの提供に関する制限に違反するためです。

DCRは、データをレポートから完全に削除・非表示にする代わりに、<strong>再グループ化（集計単位をまとめ直す処理）</strong>によって、プライバシーを保護しながら可能な限り詳細な情報を提供します。

<div id="regrouping-example" />

> 📄 **再グループ化の例**
>
> 以下のディメンションを、この順序で使用するレポートを設定したとします。
>
> * **アプリ内イベントのディメンション：**
>   * media source
>   * campaign
>   * adset\_name
>   * ad\_id
> * **カスタムソースのディメンション：**
>   * user\_type
>
> **再グループ化前**
>
> DCRが最初にデータを分析すると、以下のように分類されます。
>
>
>
> | 媒体 | キャンペーン | 広告セット  <br />名 | 広告  <br />ID | ユーザー  <br />種別 | 収益  <br />D0 | 収益  <br />D7 | 件数 | 出力可能？ |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | media\_source | UA\_100 | green | kjh867 | buyer | 1 | 4 | 120 | ✓ |
> | media\_source | UA\_101 | green | jkj987 | ultra | 2 | 23 | 220 | ✓ |
> | media\_source | UA\_200 | green | lkh123 | beg | 6 | 7 | x | **X** |
> | media\_source | UA\_200 | green | ilk945 | beg | 3 | 21 | x | **X** |
> | media\_source | UA\_200 | green | plm654 | beg | 8 | 17 | x | **X** |
>
>
>
> このままでは、最後の3行はそれぞれのユーザー数が少なすぎるため、出力できません。（この媒体では、出力に最低**y**人のユーザーが必要です。ここでは**x**人しかいません。）
>
> 再グループ化のロジックに従って、DCRはまず、最後に指定されているアプリ内イベントのディメンション（ここでは**ad\_id**）を集計単位から除外します。その後、データを再分析して、出力可能な行を確認します。
>
> **再グループ化後**
>
> 再グループ化のロジックを適用すると、レポートは以下のようになります。
>
>
>
> | 媒体 | キャンペーン | 広告セット  <br />名 | 広告  <br />ID | ユーザー  <br />種別 | 収益  <br />D0 | 収益  <br />D7 | 件数 | 出力可能？ |
> | --- | --- | --- | --- | --- | --- | --- | --- | --- |
> | media\_source | UA\_100 | green | kjh867 | buyer | 1 | 4 | 120 | ✓ |
> | media\_source | UA\_101 | green | jkj987 | ultra | 2 | 23 | 220 | ✓ |
> | media\_source | UA\_200 | green | RESTRICTED | beg | 17 | 45 | y (x+x+x) | ✓ |
>
>
>
> **結果：**
>
> * 最後の行に、元の3行のデータがまとめられています。統合した行のユーザー数は**y**人となり、出力できるようになります。
> * 除外したディメンションの値は、RESTRICTEDとして表示されます。
> * 出力できない行（ユーザー数が**y**人未満の行）が残る場合、DCRはディメンションを1つずつ除外しながら分析を繰り返し、以下のいずれかの状態になるまで続けます。
>   * すべての行を出力できる状態
>   * 除外できるアプリ内イベントのディメンションがなくなった状態
>
> **注意：** デフォルトでは、再グループ化の対象は **[デフォルトのアプリ内イベントディメンション](/docs/data-clean-room-creating-in-app-event-reports#default-inapp-event-dimensions)** のみで、抽出したアプリ内イベントやカスタムソースのディメンションには適用されません。デフォルトのアプリ内イベントディメンションでグループ化した結果、ユーザー数が**y**人未満になる行のデータは、RESTRICTEDとして出力されます。
>
> * *カスタムソースのディメンションにも再グループ化を適用する詳細設定については、以下をご覧ください。*

<div id="optional-managing-dimension-priority" />

#### **［任意］ディメンションの優先度の管理**

デフォルトでは、<strong>［レポートのディメンション］</strong>一覧の下から順に、アプリ内イベントのディメンションが除外されます。重要なディメンションを残せるよう、この順序を変更したり、選択したカスタムソースのディメンションにも再グループ化を適用したりできます（該当する場合）。

**ディメンションを除外する順序を変更する手順：**

1. <strong>［ディメンション優先度を管理］</strong>ボタンをクリックします。
2. ディメンションを選択し、一覧内の目的の位置にドラッグします。右側の矢印ボタンでも移動できます。
   * 一覧の最上部にある<strong>［最も高い優先順位］</strong>のディメンションは、再グループ化が必要になった場合、最後に除外されます。
3. ［任意］カスタムソースのディメンションに再グループ化を適用する手順（カスタムソースを使用するレポートのみ）：
   1. <strong>［詳細設定で再グループ化を調整］</strong>をクリックします。
   2. 再グループ化を適用するカスタムソースのディメンションを選択します。
   3. 選択したディメンションが<strong>［ディメンション優先度を管理］</strong>の一覧に追加されます。
      * デフォルトでは、一覧の末尾に<strong>［最も低い優先順位］</strong>として追加されます。アプリ内イベントのディメンションと同様、前述の方法で並べ替えることができます。
4. <strong>［OK］</strong>をクリックして変更を保存します。
   * メイン画面の<strong>［レポートのディメンション］</strong>一覧の表示順は変わりませんが、変更した優先順位は保存されています。選択内容を確認・編集するには、<strong>［ディメンション優先度を管理］</strong>ボタンを再度クリックします。

</Accordion>

<div id="select-metrics" />

<Accordion title="指標の選択">

指標とは、収益、アプリの起動回数、LTVなど、アプリユーザーに関して収集した数値データです。ソース内で指標に分類した数値フィールドを使用できます。

<div id="extracting-metrics-from-event_value" />

#### **event\_valueからの指標の抽出**

[レポートのディメンション](/docs/data-clean-room-creating-in-app-event-reports#select-dimensions)と同様、**event\_value**からアプリ内イベントパラメータを抽出し、レポートの指標として使用できます。

**DCRレポートで使用する指標をevent\_valueから抽出する手順：**

1. <strong>［ソースの指標］</strong>一覧で、次の <Image alt="extract_metric_button.png" src="https://files.readme.io/93ca5970968816d452331df4ce5ff4cfb678cbb24f65eb99fe01bd3bb3016959-10755235273233.png" width="102px" /> ボタンをクリックします。

   <strong>［event\_valueからフィールドを抽出］</strong>ウィンドウが開きます。
2. <strong>［レポートフィールド］</strong>欄に、抽出した指標をレポートに表示する際の名前を入力します。
3. <strong>［event\_valueのパラメータ］</strong>一覧で、手順2で定義したレポートフィールド（指標）にデフォルトでマッピングするアプリ内イベントパラメータを選択します。
   * **選択中のアプリ**で、**指定したアプリ内イベント**に設定されているパラメータを選択できます。
4. デフォルトのマッピングは、アプリやイベントによって異なる場合があります。その場合は、以下の操作を行います。
   1. <strong>［例外を追加］</strong>ボタンをクリックします。
   2. レポートフィールドのマッピングを変更するアプリとイベントを選択します。
   3. このアプリとイベントの組み合わせで、レポートフィールドにマッピングするアプリ内イベントパラメータを選択します。
   4. 設定する例外の数だけ、この操作を繰り返します。
5. 抽出する指標のマッピングを設定したら、event\_valueから別の指標も抽出する場合は<strong>［保存してさらに追加］</strong>を、メイン画面に戻る場合は<strong>［保存］</strong>をクリックします。

**抽出した指標を編集する手順：**

1. <strong>［ソースの指標］</strong>または<strong>［レポート指標］</strong>一覧で、編集する指標名にカーソルを合わせます。
2. 指標の右側に表示される<Image alt="more_options_button.png" src="https://files.readme.io/d52908bc376b10d60f12ec401b8ba13adf1946ca4ef27cb7a588fae33a603384-10755347815441.png" width="21px" />ボタンをクリックします。
3. <strong>［抽出したフィールドを編集］</strong>を選択します。
4. 必要に応じて、<strong>［レポートフィールド］</strong>の名前やパラメータのマッピングを変更します。
5. <strong>［保存］</strong>をクリックして変更を保存します。

**抽出した指標を削除する手順：**

1. <strong>［ソースの指標］</strong>または<strong>［レポート指標］</strong>一覧で、削除する指標名にカーソルを合わせます。
2. 指標の右側に表示される<Image alt="more_options_button.png" src="https://files.readme.io/d52908bc376b10d60f12ec401b8ba13adf1946ca4ef27cb7a588fae33a603384-10755347815441.png" width="21px" />ボタンをクリックします。
3. <strong>［フィールドを削除］</strong>を選択します。
   * <strong>注意：［レポート指標］</strong>一覧から抽出したフィールドを削除すると、そのフィールドの定義も削除されます。定義を残してレポートからのみ除外するには、フィールドを選択し、<strong>［削除］</strong>ボタンで一覧から戻してください。

<div id="select-report-metrics" />

#### **レポート指標の選択**

**レポートに含める指標を選択する手順：**

1. 左側の<strong>［ソースの指標］</strong>一覧で1つ以上選択し、画面中央の<strong>［追加］</strong>ボタンを使って<strong>［レポート指標］</strong>一覧に追加します。
   * 一覧内の指標は、検索バーで検索できます。
2. <strong>［レポート指標］</strong>一覧の各指標について、以下のいずれかの集計方法を選択します。
   * 数値の合計
   * 重複を除いた値の件数
3. 指標を除外するには、<strong>［レポート指標］</strong>一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［ソースの指標］</strong>一覧に戻します。
4. レポートに含めたい指標をすべて追加するまで、この操作を繰り返します。

<div id="optional-customizing-metric-display-names" />

#### **［任意］指標の表示名の変更**

デフォルトでは、アプリ内イベントデータまたはカスタムソース内の指標名が、そのままレポートに表示されます。レポート用に指標名を変更することもできます。

**指標の表示名を変更する手順：**

1. <strong>［レポート指標］</strong>一覧で、表示名を変更する指標名にカーソルを合わせます。
2. 指標の右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
3. レポートに表示する名前を入力します（最大50文字）。
4. <strong>［OK］</strong>で表示名を保存するか、<strong>［X］</strong>でキャンセルします。

**注意：抽出した指標**の名前を変更する場合は、前述の編集手順を使用してください。

<div id="optional-select-identifiers-to-count" />

#### **［任意］件数を集計する識別子の選択**

デフォルトでは、レポートの各行の末尾に、その行にまとめられたAppsFlyer IDのユニーク数を示す列が追加されます。

**ソース内の他の識別子についてもユニーク数の列を追加するには、以下の操作を行います。**

1. 左側の<strong>［ソースの識別子］</strong>一覧で1つ以上選択し、画面中央の<strong>［追加］</strong>ボタンを使って<strong>［ユニーク数を集計する識別子］</strong>一覧に追加します。
   * 一覧内の識別子は、検索バーで検索できます。
2. 識別子を除外するには、<strong>［ユニーク数を集計する識別子］</strong>一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［ソースの識別子］</strong>一覧に戻します。
3. レポートで件数を集計したい識別子をすべて追加するまで、この操作を繰り返します。

</Accordion>

<div id="configure-report-settings-and-save-the-report" />

<Accordion title="レポート設定と保存">

<div id="schedule-only-for-reports-without-custom-sources" />

#### **スケジュール（カスタムソースを使用しないレポートのみ）**

カスタムソースを使用しないレポートは、指定したスケジュールに従って実行されます。

**レポートのスケジュールを設定する手順：**

1. 日次で実行するか、毎週指定した1つ以上の曜日に実行するかを選択します。
2. 実行する時刻を選択します（タイムゾーンはUTC）。

<div id="important-1" />

> 🚧 **重要**
>
> カスタムソースを使用するレポートでは、スケジュール設定は無効になります。このレポートは、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-creating-attribution-data-reports#カスタムソース">使用するすべてのカスタムソース</Anchor>の新しいバージョンが検出されるたびに実行されます。
>
> * **データウェアハウス**（BigQuery、Snowflake）にあるソースでは、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#table-columns">ソーステーブルの`v`列</Anchor>に新しい値が検出されると、新しいバージョンが作成されたと認識されます。
>   * **重要：** レポートの完全性を確保するため、この列の値を変更する際は、必ずソーステーブルに一式のデータをすべて格納してください。
> * **クラウドストレージのバケット**（Amazon S3、GCS）にあるソースでは、対応する\_SUCCESSファイルとともに<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#ソースの更新によるレポート処理の開始">ソースファイルの新しいバージョンがアップロードされた</Anchor>ことを検出すると、新しいバージョンが作成されたと認識されます。
>
> AppsFlyerは、**当日とその2日前まで**のソースについて、新しいバージョンを継続的にスキャンします。

<div id="report-destination" />

#### **レポートの出力先**

DCRは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">AppsFlyer Data Locker</Anchor>を使って、選択したクラウドサービスにレポートを配信します。そのため、出力先を指定する際は、Data Lockerのデータ接続を選択するか、新たに作成します。

* **注意：** DCRレポートを受信するために、Data Lockerのプレミアム契約は必要ありません。 Data Lockerで他のAppsFlyerレポートも受信したい場合は、担当のCSMに連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールでお問い合わせください。

**レポートの出力先を設定して保存する手順：**

1. AppsFlyerアカウントで利用できるData Lockerのデータ接続の一覧から選択します。
   * アカウントにデータ接続が設定されていない場合：
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って、データ接続を作成します。
   * 既存のデータ接続があっても、新たに作成する場合は、次の![dcr_new_connection_data_locker_button.png](https://files.readme.io/9850a4b8ea4f40f6320903c545c51add7b90207538a27c83a3b02a41197ba567-14995870859281.png)ボタンをクリックします。
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って、データ接続を作成します。
   * データ接続を作成したら、ブラウザーのDCRのタブに戻り、Data Lockerの一覧から新しいデータ接続を選択します。
2. <strong>［保存］</strong>をクリックしてレポートを保存します。
3. **Data Clean Room**の<strong>［レポート］</strong>タブに、新しいレポートが表示されます。

</Accordion>

<div id="reference" />

## リファレンス

<div id="default-inapp-event-dimensions" />

<Accordion title="デフォルトのアプリ内イベントディメンション">

**event\_value**から抽出したディメンションや、カスタムソースのディメンション（該当する場合）に加え、以下のアプリ内イベントディメンションでレポートをグループ化できます。

* media\_source*（[デフォルトでレポートのディメンションに含まれます](#レポートのディメンションの選択)）*
* ad
* ad\_id
* ad\_type
* adset\_id
* adset\_name
* app\_id
* app\_version
* attributed\_touch\_type
* brand
* campaign
* campaign\_id
* channel
* city
* conversion\_type
* country
* device\_type
* dma
* engagement\_type
* event\_name
* event\_revenue\_currency
* geo\_region
* is\_attributed
* keywords
* match\_type
* model
* partner
* platform
* site\_id

</Accordion>

<div id="default-inapp-event-metrics" />

<Accordion title="デフォルトのアプリ内イベント指標">

**event\_value**から抽出した指標や、カスタムソースの指標（該当する場合）に加え、以下のアプリ内イベント指標をレポートに含められます。

* event\_revenue
* event\_revenue\_u\_s\_d

</Accordion>

<div data-zendesk-anchors="creating-an-inapp-event-report=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01HA9W7NP4CR9CVXY9CXENYSPF=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01HA9W7NP4B55Y2SB6ADKE06JV=perform-preliminary-steps h_01HA9W7NP4A7YK5JFYNFXFY6ZJ=select-sources inapp-event-sources=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W7NP4G0S2TQT9W2RK1QBA=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9 custom-sources=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W7NP46D57Q7H8611K4KBB=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W7NP4K2055TXTE98HWTAW=join-sources-only-for-reports-containing-custom-sources what-is-a-key-identifier=%E7%85%A7%E5%90%88%E3%82%AD%E3%83%BC%E3%81%A8%E3%81%AA%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E3%81%AF h_01HA9W7NP4WTBJ83MY73JQ2ESH=%E7%85%A7%E5%90%88%E3%82%AD%E3%83%BC%E3%81%A8%E3%81%AA%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E3%81%AF h_01HA9W7NP5N8W4X8H1WRN1183Z=%E9%87%8D%E8%A6%81 mapping-schemes-directindirect=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95%E7%9B%B4%E6%8E%A5%E9%96%93%E6%8E%A5 h_01HA9W7NP51HWA36BBP1JC3HMW=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95%E7%9B%B4%E6%8E%A5%E9%96%93%E6%8E%A5 h_01HA9W7NP5V1SV5PGF277G5P6T=%E4%BE%8B h_01HA9W7NP56M09TF9CB7FCBPBR=select-dimensions extracting-dimensions-from-event_value=event_value%E3%81%8B%E3%82%89%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%8A%BD%E5%87%BA h_01HA9W7NP5BV7GJXMEMS57HNJ9=event_value%E3%81%8B%E3%82%89%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%8A%BD%E5%87%BA selecting-report-dimensions=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W7NP5S6EWDE38Q6T42QEB=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E %5Boptional%5D-customizing-dimension-display-names=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HA9W7NP5YC8E3B05GV7J1Z5V=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 preserving-privacy-while-grouping-by-dimension-regrouping=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%A8%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%BF%9D%E8%AD%B7%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 h_01HA9W7NP5XJGK4CXNHK02NYT4=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%A8%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%BF%9D%E8%AD%B7%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 h_01HA9W7NP596RGHA1BES64GSK1=%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%AE%E4%BE%8B %5Boptional%5D-managing-dimension-priority=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%84%AA%E5%85%88%E5%BA%A6%E3%81%AE%E7%AE%A1%E7%90%86 h_01HA9W7NP5781HV31T5DAYSMMT=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%84%AA%E5%85%88%E5%BA%A6%E3%81%AE%E7%AE%A1%E7%90%86 h_01HA9W7NP6WCSRSH157P78QEQF=select-metrics extracting-metrics-from-event_value=event_value%E3%81%8B%E3%82%89%E3%81%AE%E6%8C%87%E6%A8%99%E3%81%AE%E6%8A%BD%E5%87%BA h_01HA9W7NP6JEXE67A935BJ93AQ=event_value%E3%81%8B%E3%82%89%E3%81%AE%E6%8C%87%E6%A8%99%E3%81%AE%E6%8A%BD%E5%87%BA select-report-metrics=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W7NP6EF23ZDGZHDKVTS7V=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%B8%E6%8A%9E %5Boptional%5D-customizing-metric-display-names=%E4%BB%BB%E6%84%8F%E6%8C%87%E6%A8%99%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HA9W7NP6X584YAXT030A6BEY=%E4%BB%BB%E6%84%8F%E6%8C%87%E6%A8%99%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 %5Boptional%5D-select-identifiers-to-count=%E4%BB%BB%E6%84%8F%E4%BB%B6%E6%95%B0%E3%82%92%E9%9B%86%E8%A8%88%E3%81%99%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W7NP6YETQ1ND0K8XZTZZ0=%E4%BB%BB%E6%84%8F%E4%BB%B6%E6%95%B0%E3%82%92%E9%9B%86%E8%A8%88%E3%81%99%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W7NP6ZH3KRN7YNWCPFZC9=configure-report-settings-and-save-the-report schedule-only-for-reports-without-custom-sources=%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%AA%E3%81%84%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%81%BF h_01HA9W7NP62DCR2SWD8X4M61R7=%E3%82%B9%E3%82%B1%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%AA%E3%81%84%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%81%BF h_01HA9W7NP6XQE1MN0J08FE89V4=%E9%87%8D%E8%A6%81-1 report-destination=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E5%85%88 h_01HA9W7NP6BQYAF3RMZSW747HH=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E5%87%BA%E5%8A%9B%E5%85%88 reference=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HA9W7NP6BS0TE332GNPTW9M1=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HA9W7NP606HF0MSPQ4S09YRS=default-inapp-event-dimensions h_01HA9W7NP6A1N25KQ947J3EJW3=default-inapp-event-metrics" />
