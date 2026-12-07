---
title: Data Clean Room ｜ アトリビューションデータレポートの作成
metadata:
  keywords:
    - Premium Feature
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2022-09-11T10:42:43Z'
  edited_at: '2026-11-10T18:54:39Z'
  id: 9035047905297
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/9035047905297
---
> **概要：** インストールやリターゲティングイベントのユーザーレベルデータと、自社システムのデータを照合するアトリビューションデータレポートを作成します。

<div id="creating-an-attribution-data-report" />

## アトリビューションデータレポートの作成

**以下の各タブに記載された手順に従って、アトリビューションデータレポートを作成します。**

**注意：** 読みやすさのため、手順を複数のタブに分けて説明しています。レポートを作成するには、すべての手順を完了する必要があります。

<div id="perform-preliminary-steps" />

<Accordion title="事前準備">

1. **DCR**の<strong>［レポート］</strong>タブに移動します。
2. <strong>［+ 新しいレポート］</strong>ボタンをクリックします。
3. ソースデータの種類として<strong>［アトリビューションデータ］</strong>を選択し、画面右下の<strong>［次へ］</strong>をクリックします。
4. レポート名を入力します。
   * DCR上でレポートを識別しやすい名前を指定してください。
   * **重要：** 同じアカウント内の他のレポートと異なる名前を指定してください。名前が重複していると、[レポートを保存](/docs/data-clean-room-creating-attribution-data-reports#set-the-report-destination-and-save-the-report)できません。
   * レポート名の要件：
     * 長さ：2～80文字
     * 使用できる文字：
       * 英字<strong>（A-Z、a-z）</strong>
       * 数字<strong>（0-9）</strong>。*名前の先頭には使用できません。*
       * ハイフン（-）。*名前の先頭には使用できません。*
     * 使用できない文字：
       * スペース
       * 上記以外の記号や特殊文字すべて

</Accordion>

<div id="select-sources" />

<Accordion title="ソースの選択">

レポートに使用するデータを指定します。

<div id="attribution-data-sources" />

#### **アトリビューションデータのソース**

* **アプリ：** AppsFlyerアカウント内のアプリを1つ以上選択します。
* **アトリビューションの種類：** レポートに使用するアトリビューションデータの種類を1つ以上選択します。

| インストール | ユーザーがモバイルアプリをダウンロード、インストールし、起動すると、インストールが記録されます。 |
| --- | --- |
| 再インストール | ユーザーがアプリをインストールした後にアンインストールし、リアトリビューション期間内に再度インストールすると、再インストールが記録されます。<ul><li>**注意：** リアトリビューション期間の長さは、［設定］ > ［アプリ設定］で設定します。</li></ul> |
| リエンゲージメント | 特定のアプリを利用していなかったユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを起動すると、リエンゲージメントが記録されます。 |
| リアトリビューション | 特定のアプリをアンインストールした過去のユーザーが、そのアプリのリターゲティングキャンペーンに接触し、その後アプリを再インストールすると、リアトリビューションが記録されます。 |
| オーガニックインストール | 特定の媒体にアトリビューションされないインストールです。<ul><li>**注意：** オーガニックインストールをレポートに含めると、スキャンする行数が大幅に増える場合があります。</li></ul> |

* **対象期間：** カスタムソースのイベントに一致するアトリビューションイベントをDCRが検索する際、何日前までのデータを対象にするかを1～180日で指定します。

<div id="custom-sources" />

#### **カスタムソース**

レポートの構成を定義する際は、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources">設定済みのカスタムソース</Anchor>のデータを選択して使用できます。

</Accordion>

<div id="join-sources" />

<Accordion title="ソースの結合">

ソース間のデータを照合するには、レポートで使用する各**カスタム**ソースに、アトリビューションデータの**照合キーとなる識別子**にマッピングされた<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services">識別子</Anchor>が必要です。

<div id="what-is-a-key-identifier" />

#### **照合キーとなる識別子とは**

アトリビューションデータの以下のいずれかの識別子を、**照合キー**としてマッピングできます。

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

カスタムソースを複数使用するレポートでは、いずれか1つをアトリビューションデータの照合キーに**直接**マッピングすれば構いません。他のカスタムソースは、次の例のように**直接または間接的に**マッピングできます。

<div id="example" />

> 📄 **例**
>
> <Image align="center" alt="dcr_mapping_identifiers_attribution_data.png" src="https://files.readme.io/18d1ddd8305f790dc621f871695b8cfb30f5e5a5d758c219e76ec7822ec18f2f-9969690360849.png" />
>
> 上図の例：
>
> * カスタムソース#1の識別子**AF**は、アトリビューションデータの照合キー**af\_id**に直接マッピングされています。
> * カスタムソース#2は、**user\_code** --> **AF** --> **af\_id**の順に間接的にマッピングされています。
> * カスタムソース#3は、より多くのソースを経由し、間接的にマッピングされています。
>   **user\_id** --> **user\_code** --> **AF** --> **af\_id**。
> * カスタムソース#4の識別子**ID**は、アトリビューションデータの照合キー**af\_id**に直接マッピングされています。
>   * カスタムソース#3の識別子**user\_id**を経由して間接的にマッピングすることもでき、どちらの方法でも問題ありません。
>
> ✓ すべてのカスタムソースが、アトリビューションデータの照合キー**af\_id**に直接または間接的にマッピングされているため、この方法で全ソース間のデータを照合できます。

</Accordion>

<div id="determine-treatment-of-multiple-matching-events" />

<Accordion title="一致するイベントが複数ある場合の処理の指定">

<div id="note" />

> 📘 **注意**
>
> 選択したアトリビューションの種類が**インストールとオーガニックインストールのいずれか、または両方のみ**の場合、この設定は不要です。[**「ディメンションの選択」**](/docs/data-clean-room-creating-attribution-data-reports#select-dimensions)に進んでください。

**再インストール、リエンゲージメント、リアトリビューション**を含める場合、指定した期間内のアトリビューションデータに、同じ照合キーを持つイベントが複数含まれる可能性があります。その場合は、一致するイベントのうち、どれをレポートに含めるかをDCRに指定する必要があります。

<div id="matching-all-events" />

#### **一致するすべてのイベントの照合**

最も包括的な方法では、一致するすべてのイベントをレポートに含められます。この方法を使用するには、レポートのカスタムソースのいずれかの識別子を、アトリビューションデータの識別子**install\_time**にマッピングする必要があります。

* install\_timeにマッピングするソースの識別子には、**yyyy-MM-dd HH:mm:ss**形式を使用してください。
* **注意：** 識別子の名前は`install_time`ですが、再インストール、リエンゲージメント、リアトリビューションについては、実際には**イベントの発生日時**を意味します。

<div id="matching-a-single-event" />

#### **一致するイベントを1件だけ選択**

再インストール、リエンゲージメント、リアトリビューションを含め、`install_time`に識別子をマッピングしない場合は、条件に一致する候補のうち1件のイベントのみを選択できます。

イベントを1件だけ選択する際の動作は、AppsFlyerのアトリビューションデータソースのみを使用する場合と、カスタムソースを結合する場合で異なります。

* アトリビューションデータソースのみを使用する場合、指定期間内に特定の照合キーに一致するイベントのうち、`event_time`が最も新しいものが選択されます。
* カスタムソースを結合する場合は、一致する**最後**または**最初**のイベントのどちらをレポートに使用するかを選択します。
  * **最後のイベント：** 指定期間内に特定の照合キーに一致するアトリビューションイベントのうち、`event_time`が最も新しいものを使用します。
  * **最初のイベント：** 指定期間内に特定の照合キーに一致するアトリビューションイベントのうち、`event_time`が最も古いものを使用します。

レポートから得たい知見に最も関連するイベントに基づいて選択してください。

<div id="note-1" />

> 📘 **注意**
>
> レコードが重複している場合、DCRは同じ`appsflyer_id`を持つレコードの重複を排除し、`event_time`に基づいて最新のイベントを選択します。

</Accordion>

<div id="select-dimensions" />

<Accordion title="ディメンションの選択">

DCRは、ユーザーレベルのデータをレポートとして出力できません。選択したディメンションでデータを集計・グループ化し、意思決定に必要な知見を提供します。

ディメンションとは、地域、インストール日、キャンペーンなど、アプリユーザーを分類するための属性です。

<div id="selecting-report-dimensions" />

#### **レポートのディメンションの選択**

アトリビューションデータレポートでは、以下をディメンションとして使用できます。

* [利用可能なアトリビューションデータのディメンション](/docs/data-clean-room-creating-attribution-data-reports#available-attribution-data-dimensions)
* レポートのカスタムソース内で<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#3-define-the-source-structure">ディメンションに分類した</Anchor>フィールド

**レポートに含めるディメンションを選択する手順：**

1. 左側の<strong>［ソースのディメンション］</strong>一覧で1つ以上選択し、画面中央の<strong>［追加］</strong>ボタンを使って<strong>［レポートのディメンション］</strong>一覧に追加します。  
   * 一覧内のディメンションは、検索バーで検索できます。
2. ディメンションを除外するには、<strong>［レポートのディメンション］</strong>一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［ソースのディメンション］</strong>一覧に戻します。
3. レポートに含めたいディメンションをすべて追加するまで、この操作を繰り返します。

**注意：** デフォルトでは、すべてのレポートがアトリビューションデータのディメンション<strong>media\_sourceでグループ化されます。</strong>このディメンションを使用しない場合は、<strong>［レポートのディメンション］</strong>一覧から除外できます。

<div id="optional-customizing-dimension-display-names" />

#### **［任意］ディメンションの表示名の変更**

デフォルトでは、アトリビューションデータまたはカスタムソース内のディメンション名が、そのままレポートに表示されます。レポート用にディメンション名を変更することもできます。

**ディメンションの表示名を変更する手順：**

1. <strong>［レポートのディメンション］</strong>一覧で、表示名を変更するディメンション名にカーソルを合わせます。
2. ディメンションの右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
3. レポートに表示する名前を入力します（最大50文字）。
4. <strong>［OK］</strong>で表示名を保存するか、<strong>［X］</strong>でキャンセルします。

<div id="preserving-privacy-while-grouping-by-dimension-regrouping" />

#### ディメンションでのグループ化とプライバシー保護（再グループ化）

データセットの規模や選択したディメンションの数などによっては、レポート内のグループに含まれるユーザー数が少なすぎて、出力できない場合があります。そのまま出力すると、ユーザーレベルデータの提供に関する制限に違反するためです。

* **重要：** 出力に必要な最小ユーザー数は媒体によって異なります。

DCRは、データをレポートから完全に削除・非表示にする代わりに、<strong>再グループ化（集計単位をまとめ直す処理）</strong>によって、プライバシーを保護しながら可能な限り詳細な情報を提供します。

<div id="regrouping-example" />

> 📄 **再グループ化の例**
>
> 以下のディメンションを、この順序で使用するレポートを設定したとします。
>
> * **アトリビューションデータのディメンション：**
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
> 再グループ化のロジックに従って、DCRはまず、最後に指定されているアトリビューションデータのディメンション（ここでは**ad\_id**）を集計単位から除外します。その後、データを再分析して、出力可能な行を確認します。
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
>   * 除外できるアトリビューションデータのディメンションがなくなった状態
>
> **注意：** デフォルトでは、再グループ化の対象は[**アトリビューションデータのディメンション**](/docs/data-clean-room-creating-attribution-data-reports#available-attribution-data-dimensions)のみで、カスタムソースのディメンションには適用されません。アトリビューションデータのディメンションでグループ化した結果、ユーザー数が**y**人未満になる行のデータは、RESTRICTEDとして出力されます。
>
> * *カスタムソースのディメンションにも再グループ化を適用する詳細設定については、以下をご覧ください。*

<div id="optional-managing-dimension-priority" />

#### **［任意］ディメンションの優先度の管理**

デフォルトでは、<strong>［レポートのディメンション］</strong>一覧の下から順に、アトリビューションデータのディメンションが除外されます。重要なディメンションを残せるよう、この順序を変更したり、選択したカスタムソースのディメンションにも再グループ化を適用したりできます。

**ディメンションを除外する順序を変更する手順：**

1. <strong>［ディメンション優先度を管理］</strong>ボタンをクリックします。
2. ディメンションを選択し、一覧内の目的の位置にドラッグします。右側の矢印ボタンでも移動できます。
   * 一覧の最上部にある<strong>［最も高い優先順位］</strong>のディメンションは、再グループ化が必要になった場合、最後に除外されます。
3. ［任意］カスタムソースのディメンションに再グループ化を適用する手順：
   1. <strong>［詳細設定で再グループ化を調整］</strong>をクリックします。
   2. 再グループ化を適用するカスタムソースのディメンションを選択します。
   3. 選択したディメンションが<strong>［ディメンション優先度を管理］</strong>の一覧に追加されます。
      * デフォルトでは、一覧の末尾に<strong>［最も低い優先順位］</strong>として追加されます。アトリビューションデータのディメンションと同様、前述の方法で並べ替えることができます。
4. <strong>［OK］</strong>をクリックして変更を保存します。
   * メイン画面の<strong>［レポートのディメンション］</strong>一覧の表示順は変わりませんが、変更した優先順位は保存されています。選択内容を確認・編集するには、<strong>［ディメンション優先度を管理］</strong>ボタンを再度クリックします。

</Accordion>

<div id="select-metrics" />

<Accordion title="指標の選択">

指標とは、収益、アプリの起動回数、LTVなど、アプリユーザーに関して収集した数値データです。ソース内で指標に分類した**数値**フィールドを使用できます。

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

デフォルトでは、アトリビューションデータまたはカスタムソース内の指標名が、そのままレポートに表示されます。レポート用に指標名を変更することもできます。

**指標の表示名を変更する手順：**

1. <strong>［レポート指標］</strong>一覧で、表示名を変更する指標名にカーソルを合わせます。
2. 指標の右側に表示される編集ボタン![edit_button.png](https://files.readme.io/4c3822661beac49fad247c7f5958a535e46031238e975a5323a5550722c89c8a-10753875375377.png)をクリックします。
3. レポートに表示する名前を入力します（最大50文字）。
4. <strong>［OK］</strong>で表示名を保存するか、<strong>［X］</strong>でキャンセルします。

<div id="optional-select-identifiers-to-count" />

#### **［任意］件数を集計する識別子の選択**

デフォルトでは、レポートの各行の末尾に、その行にまとめられたAppsFlyer IDのユニーク数を示す列が追加されます。

**ソース内の他の識別子についてもユニーク数の列を追加するには、以下の操作を行います。**

1. 左側の<strong>［ソースの識別子］</strong>一覧で1つ以上選択し、画面中央の<strong>［追加］</strong>ボタンを使って<strong>［ユニーク数を集計する識別子］</strong>一覧に追加します。
   * 一覧内の識別子は、検索バーで検索できます。
2. 識別子を除外するには、<strong>［ユニーク数を集計する識別子］</strong>一覧で選択し、<strong>［削除］</strong>ボタンを使って<strong>［ソースの識別子］</strong>一覧に戻します。
3. レポートで件数を集計したい識別子をすべて追加するまで、この操作を繰り返します。

</Accordion>

<div id="set-the-report-destination-and-save-the-report" />

<Accordion title="レポートの出力先の設定と保存">

DCRは、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">AppsFlyer Data Locker</Anchor>を使って、選択したクラウドサービスにレポートを配信します。そのため、出力先を指定する際は、Data Lockerのデータ接続を選択するか、新たに作成します。

* **注意：** DCRレポートを受信するために、Data Lockerのプレミアム契約は必要ありません。 Data Lockerで他のAppsFlyerレポートも受信したい場合は、担当のCSMに連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールでお問い合わせください。

**レポートの出力先を設定して保存する手順：**

1. AppsFlyerアカウントで利用できるData Lockerのデータ接続の一覧から選択します。
   * アカウントにデータ接続が設定されていない場合：
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って、データ接続を作成します。
   * 既存のデータ接続があっても、新たに作成する場合は、次の ![dcr_new_connection_data_locker_button.png](https://files.readme.io/9850a4b8ea4f40f6320903c545c51add7b90207538a27c83a3b02a41197ba567-14995870859281.png) ボタンをクリックします。
     * ブラウザーの新しいタブにAppsFlyerのData Lockerページが開きます。
     * <strong>［新しいデータ接続］</strong>ダイアログが開きます。<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-connections#接続設定の完了-1">こちらの手順</Anchor>に従って、データ接続を作成します。
   * データ接続を作成したら、ブラウザーのDCRのタブに戻り、Data Lockerの一覧から新しいデータ接続を選択します。
2. <strong>［保存］</strong>をクリックしてレポートを保存します。
3. **Data Clean Room**の<strong>［レポート］</strong>タブに、新しいレポートが表示されます。

</Accordion>

<div id="when-does-the-report-run" />

## レポートが実行されるタイミング

レポートを作成して保存すると、[使用するすべてのカスタムソース](/docs/data-clean-room-creating-attribution-data-reports#カスタムソース)の新しいバージョンが検出されるたびに実行されます。

* **データウェアハウス**（BigQuery、Snowflake）にあるソースでは、<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#table-columns">ソーステーブルの`v`列</Anchor>に新しい値が検出されると、新しいバージョンが作成されたと認識されます。
  * **重要：** レポートの完全性を確保するため、この列の値を変更する際は、必ずソーステーブルに一式のデータをすべて格納してください。
* 接続先のクラウドアカウントに<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#ソースの更新によるレポート処理の開始">ソースファイルの新しいバージョン</Anchor>と対応する\_SUCCESSファイルがアップロードされると、新しいバージョンが作成されたと認識されます。

AppsFlyerは、**当日とその2日前まで**のソースについて、新しいバージョンを継続的にスキャンします。

<div id="reference" />

## リファレンス

<div id="available-attribution-data-dimensions" />

<Accordion title="利用可能なアトリビューションデータのディメンション">

カスタムソースのディメンションに加え、以下のアトリビューションデータのディメンションでレポートをグループ化できます。

* media\_source（[*デフォルトでレポートのディメンションに含まれます*](#レポートのディメンションの選択)）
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
* contributor\_1\_campaign¹
* contributor\_1\_engagement\_type¹
* contributor\_1\_match\_type¹
* contributor\_1\_media\_source¹
* contributor\_1\_partner¹
* contributor\_1\_touch\_type¹
* contributor\_2\_campaign¹
* contributor\_2\_engagement\_type¹
* contributor\_2\_match\_type¹
* contributor\_2\_media\_source¹
* contributor\_2\_partner¹
* contributor\_2\_touch\_type¹
* contributor\_3\_campaign¹
* contributor\_3\_engagement\_type¹
* contributor\_3\_match\_type¹
* contributor\_3\_media\_source¹
* contributor\_3\_partner¹
* contributor\_3\_touch\_type¹
* conversion\_type
* country
* customer\_id
* device\_type
* dma
* engagement\_type
* geo\_region
* keywords
* match\_type
* media\_source
* model
* original\_url
* partner
* platform
* site\_id

¹ *リエンゲージメントとリアトリビューションでは、これらのフィールドは空欄になります。*

</Accordion>

<div data-zendesk-anchors="creating-an-attribution-data-report=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01HA9W4BCJSS2803JHV9K5KVP8=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90 h_01HA9W4BCJX9PJ2E4ADDC58GJ1=perform-preliminary-steps h_01HA9W4BCJNB64K3GZAKM7G0SS=select-sources attribution-data-sources=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W4BCJD51WM7504F94009R=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9 custom-sources=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W4BCJNRBD1NSWAH92B85V=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%BD%E3%83%BC%E3%82%B9 h_01HA9W4BCJW56NG637AZNP0DW0=join-sources what-is-a-key-identifier=%E7%85%A7%E5%90%88%E3%82%AD%E3%83%BC%E3%81%A8%E3%81%AA%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E3%81%AF h_01HA9W4BCJ6A5EVFVR6G2SHEQD=%E7%85%A7%E5%90%88%E3%82%AD%E3%83%BC%E3%81%A8%E3%81%AA%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%A8%E3%81%AF h_01HA9W4BCJ2GAZ96FHNN3HP6BY=%E9%87%8D%E8%A6%81 mapping-schemes-directindirect=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95%E7%9B%B4%E6%8E%A5%E9%96%93%E6%8E%A5 h_01HA9W4BCJ6ZT4DSE3J5364D2C=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95%E7%9B%B4%E6%8E%A5%E9%96%93%E6%8E%A5 h_01HA9W4BCJKA8AWQGEHGQ5JT4P=%E4%BE%8B h_01HA9W4BCJ6ZM47HQMARQ50ZQ1=determine-treatment-of-multiple-matching-events h_01HA9W4BCJE9ABACTWWTNJXVVQ=%E6%B3%A8%E6%84%8F matching-all-events=%E4%B8%80%E8%87%B4%E3%81%99%E3%82%8B%E3%81%99%E3%81%B9%E3%81%A6%E3%81%AE%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E7%85%A7%E5%90%88 h_01HA9W4BCJ6FPCNP8K8D2CR1ST=%E4%B8%80%E8%87%B4%E3%81%99%E3%82%8B%E3%81%99%E3%81%B9%E3%81%A6%E3%81%AE%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E7%85%A7%E5%90%88 matching-a-single-event=%E4%B8%80%E8%87%B4%E3%81%99%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%921%E4%BB%B6%E3%81%A0%E3%81%91%E9%81%B8%E6%8A%9E h_01HA9W4BCJ99Z4A16N05799VZS=%E4%B8%80%E8%87%B4%E3%81%99%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%921%E4%BB%B6%E3%81%A0%E3%81%91%E9%81%B8%E6%8A%9E 01JFZ2GJTJ566AWS3Z3KTWNMVE=%E6%B3%A8%E6%84%8F-1 h_01HA9W4BCKDVYTG08M2CWBWYC3=select-dimensions selecting-report-dimensions=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W4BCKWCDWB4W0HZM4Z6E7=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E9%81%B8%E6%8A%9E %5Boptional%5D-customizing-dimension-display-names=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HA9W4BCKEW1Z25ZXS9EXZYSA=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 preserving-privacy-while-grouping-by-dimension-regrouping=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%A8%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%BF%9D%E8%AD%B7%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 h_01HA9W4BCKA4248PEYNWZS87EW=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%A7%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%A8%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%BF%9D%E8%AD%B7%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 regrouping-example=%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%AE%E4%BE%8B h_01HA9W4BCK41W87486KG4RAAX8=%E5%86%8D%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96%E3%81%AE%E4%BE%8B %5Boptional%5D-managing-dimension-priority=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%84%AA%E5%85%88%E5%BA%A6%E3%81%AE%E7%AE%A1%E7%90%86 h_01HA9W4BCKHABH7K80DKAQDDTR=%E4%BB%BB%E6%84%8F%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%84%AA%E5%85%88%E5%BA%A6%E3%81%AE%E7%AE%A1%E7%90%86 h_01HA9W4BCK1G0A2HTYRDQTMF5B=select-metrics %5Boptional%5D-customizing-metric-display-names=%E4%BB%BB%E6%84%8F%E6%8C%87%E6%A8%99%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HA9W4BCKZTAP4AWMNJKEKX2E=%E4%BB%BB%E6%84%8F%E6%8C%87%E6%A8%99%E3%81%AE%E8%A1%A8%E7%A4%BA%E5%90%8D%E3%81%AE%E5%A4%89%E6%9B%B4 %5Boptional%5D-select-identifiers-to-count=%E4%BB%BB%E6%84%8F%E4%BB%B6%E6%95%B0%E3%82%92%E9%9B%86%E8%A8%88%E3%81%99%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W4BCK5Y97RFYEMT24BABV=%E4%BB%BB%E6%84%8F%E4%BB%B6%E6%95%B0%E3%82%92%E9%9B%86%E8%A8%88%E3%81%99%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E9%81%B8%E6%8A%9E h_01HA9W4BCKE1P7TBJANN0PD03D=set-the-report-destination-and-save-the-report when-does-the-report-run=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%8C%E5%AE%9F%E8%A1%8C%E3%81%95%E3%82%8C%E3%82%8B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 h_01HA9W4BCK3GX1KMVAXN5ZKA3A=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%8C%E5%AE%9F%E8%A1%8C%E3%81%95%E3%82%8C%E3%82%8B%E3%82%BF%E3%82%A4%E3%83%9F%E3%83%B3%E3%82%B0 reference=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HA9W4BCK0VHS90ZXX00BF80N=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%AC%E3%83%B3%E3%82%B9 h_01HA9W4BCMAYC661HFNRY3HWY2=available-attribution-data-dimensions" />
