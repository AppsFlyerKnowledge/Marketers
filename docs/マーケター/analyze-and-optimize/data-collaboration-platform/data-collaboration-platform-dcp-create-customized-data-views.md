---
title: Data Collaboration Platform（DCP） ｜ カスタムデータビューの作成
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
  created_at: '2024-11-22T12:57:55Z'
  edited_at: '2026-11-18T15:03:21Z'
  id: 30296051098897
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/30296051098897
---
> **概要：** SQLや専門的な技術知識がなくても、既存のソースデータから必要な部分を抽出し、独自のデータセットを作成できます。データビューでは、データの加工、絞り込み、集計を行い、必要な情報だけを連携相手と共有できます。

<div id="about-data-views" />

## データビューについて

**データビュー**では、元のデータセットを変更せずに、既存のデータソースから独自のサブセットを作成し、コラボレーションで共有できます。データを加工・絞り込み・集計する機能を使って、必要な情報だけをわかりやすく共有し、それ以外のデータは非公開のまま安全に保護できます。専門的な技術知識がない方にも使いやすい設計で、SQLの知識やデータの専門家・エンジニアは不要です。

<div id="data-view-functions" />

### データビューの機能

データビュービルダーでは、以下の主な機能でデータを整えられます。

* 期間、カテゴリ、独自のパラメータなどの条件でデータセットを**絞り込み**、必要な情報に注目できます。
* **計算フィールド**では、以下を行えます。
  * データの構造、形式、値を**変換**し、新しい列を生成して、既存のフィールドから知見を得る。
  * Sum、Average、Count、Min、Maxなどの関数でレコードを**集計**し、意味のある概要データを作成する。
* **フィールドを選択**し、データビューに必要な列だけを含めて、目的に合った出力データを作成する。

<div id="the-data-view-builder" />

## データビュービルダー

**<Image alt="New data view - Default.png" src="https://files.readme.io/b34b61b2fbc092884270ce0daab9a86deae6b423775bcc648ee0eba6f319e8e5-41945719130897.png" width="1598px" />**

<div id="create-a-data-view" />

## データビューの作成

以下の手順でデータビューを作成します。

**前提条件**

DCPへのアクセス権があるAppsFlyer<Anchor target="_blank" href="https://www.appsflyer.com/sign-up/">アカウント</Anchor>。

<div id="set-the-data-view-general-details" />

<Accordion title="ステップ1. データビューの基本情報の設定">

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。

   <Image align="center" alt="Click Data Clean Room.png" src="https://files.readme.io/2dc54e035b17aafa17b7eb4c526643284aa7979919f8caa0add13b7e6ae19e0c-41945704690065.png" width="34.74%" />
2. 上部のメインの**ソース**タブで、データビューの基にするソースにカーソルを合わせ、行末の<Image alt="ellipsis.png" src="https://files.readme.io/d3e33f1864edb1d9d2f8e18c9c7887454018a67e9f7fed054e7134231dba60a2-30296671836433.png" width="0.6%" />（メニューアイコン）をクリックします。
3. 「**データビューを作成**」を選択します。**新規データビュー**ページが開きます。

   <Image align="center" alt="Create a data view w arrow.png" src="https://files.readme.io/f9fbcacabb560da996e1dc009e6cd2c5b78d3ccd42e89e2a3c37e71882577e18-41945719135889.png" width="1500px" />
4. 以下のフィールドを設定します。
   * **データビュー名：** データビューの名前を入力します。識別しやすい、一意の名前を設定してください。以下の[命名要件とガイドライン](#命名要件とガイドライン)をご覧ください。
   * **説明：** 説明を入力します（任意）。**ソース**タブでデータビュー名にカーソルを合わせると、この説明がツールチップに表示されます。主な目的や、データに対して行う加工の内容を記載することをお勧めします。

<div id="naming-requirements-and-guidelines" />

#### 命名要件とガイドライン

* 名前は、アカウント内の他のすべてのソースやサブソースと重複しないようにしてください。重複する場合、保存できません。
* クラウド連携の場合は、ファイル名と同じ名前にする必要はありません。
* 名前の要件：
  * 文字数：2～80文字
  * 使用できる文字：
    * 英字（A-Z、a-z）
    * 数字（0-9）。*ただし、名前の先頭には使用できません。*
  * 使用できない文字：
    * スペース
    * アンダースコア
    * 上記以外のすべての記号・特殊文字

</Accordion>

<div id="h_01K4SDE8H7R9YZYXMRVXV5GZSV" />

<Accordion title="ステップ2. データの絞り込み（任意）">

選択した属性でフィルターを適用し、必要なデータに絞り込めます。

**フィルターを適用するには：**

1. **フィルター**で、「**データを絞り込み**」をクリックします。
2. 「**列を選択**」をクリックし、ドロップダウンメニューから対象の列を選択します。
3. 演算子を**選択**します。
4. 値を入力します。
5. ［任意］「**+ 条件**」をクリックして、フィルターに条件を追加します。

<div id="note" />

> 📘 **注意**
>
> * ANDとORを使用して、必要な数だけ条件を追加できます。
> * 複数の条件は、通常の論理演算の優先順位に従って処理されます。ANDがORより優先されます。
> * 日付型のフィールド（列）に関数やフィルターを使用する際は、日付の値が、選択した関数の対応する日付形式に合っていることを確認してください。形式が一致していないと、提示される選択肢から適切に選択できなくなる場合があります。

</Accordion>

<div id="transform-aggregate-and-filter-data" />

<Accordion title="ステップ3. 計算フィールドの作成（任意）">

計算フィールドでは、関数を使って、フィールドの追加、データ形式や値の変更、論理式・計算・集計によるレコードの統合を行えます。

**計算フィールドを作成するには：**

1. **計算フィールド**で、「**+ 新規フィールド**」をクリックします。
2. **新しいフィールド名**を入力します。
3. 「**関数を設定**」をクリックし、[関数一覧](#list-of-functions-and-use-case-examples)から関数を選択します。必要な情報を入力するフィールドが、自動的に追加されます。
4. **集計**フィールドの場合、**グループ化**セクションが自動的に開き、集計データのグループ化に使用するフィールドを選択できます。
5. ［任意］「**+ 新規フィールド**」をクリックし、**変換**または**集計**のフィールドを追加します。必要な数だけ追加できます。

<div id="group-by" />

#### **グループ化**

集計時に、意味のあるカテゴリでデータをグループ化します。集計関数を追加すると、グループ化セクションが自動的に開き、グループ化の基準となるフィールドを選択できます。例えば、国、ユーザーID、プロダクトラインでグループ化し、グループごとの合計や件数を算出できます。

<Image align="center" alt="Group by.png" src="https://files.readme.io/40fc355847acf7269c6fcd2b505ed182b407d4c668f717612b53c5fd88506443-41967849623057.png" width="58.2%" />

**グループ化するフィールドを選択するには：**  
「**+ フィールド**」をクリックして追加します。  
**注意：** 最初に選択されるのは、元のソースで識別子に設定したフィールドです。

作成した新しいフィールドは、以下に追加されます。

* **計算フィールド**セクション。
* すべての関数・フィルターで利用できるフィールドの一覧。
* [フィールドの選択](#select-fields)セクションのフィールド一覧。

<div id="zd-list-of-functions-and-use-case-examples" />

<div id="list-of-functions-and-use-case-examples" />

#### 関数一覧と活用例

<div id="transformation-functions" />

#### **変換関数**

* **IF：** 指定した条件が真か偽かに応じて、異なる処理を実行する条件式。
* **CONCAT：** 2つの文字列を結合します。
* **CONST：** CONCAT関数のパラメータを返します。
* **LEAST：** 2つの値のうち、小さい方を返します。
* **GREATEST：** 2つの値のうち、大きい方を返します。

<div id="example-transformation" />

#### **例：変換**

他の連携ブランドの購入情報を伏せたまま、連携相手の商品が購入されたことを示す場合に使用します。

<div id="aggregate-functions" />

#### **集計関数**

* **COUNT：** 行数を返します。
* **SUM：** すべての値の合計を返します。
* **AVG：** すべての値の平均を返します。
* **MIN：** 2つの数値の最小値を返します。
* **MAX：** 2つの数値の最大値を返します。

<div id="example-aggregation" />

#### **例：集計**

ユーザーごとの総購入回数と支払総額を求める場合に使用します。

<div id="example-aggregation-with-a-condition" />

#### 例：条件付きの集計

ドイツに所在し、P&Gの商品を購入したユーザーについて、最新の購入データを取得する場合に使用します。

</Accordion>

<div id="select-fields" />

<Accordion title="ステップ4. フィールドの選択（任意）">

データビューの構造には、元のデータソースのフィールドと、データビュービルダーで作成した独自のフィールドが含まれます。ここでフィールドを削除したり、順序を変更したりできます。ただし、データビューには少なくとも1つの識別子フィールドを残す必要があります。

<div id="note-1" />

> 📘 **注意**
>
> * フィールドタイプを変更できるのは元のソースのみです。データビューからは変更できません。
> * 集計関数を使う新しいフィールドを作成した場合、選択できるのは、その関数の**グループ化**に含まれるフィールドのみです。
> * 選択済みのフィールドからあるフィールドを削除しても、集計関数の結果には影響しません。

<div id="adjust-field-types" />

<Accordion title="フィールドタイプの変更">

各フィールドを確認し、横のドロップダウンリストで適切なデータタイプを選択して変更します。

</Accordion>

<div id="remove-fields" />

<Accordion title="フィールドの削除">

どのフィールドも削除できます。識別子フィールドが複数ある場合は、1つを残して他を削除できます。データビューには、少なくとも1つの識別子フィールドが必要です。

**フィールドを削除するには：**

1. 削除するフィールドの右側にカーソルを合わせます。
2. 表示されたごみ箱アイコンをクリックします。フィールドが**削除済み**セクションに移り、「**復元**」ボタンで元に戻せるようになります。
3. 「[保存](#save-your-data-view)」をクリックします。

</Accordion>

<div id="restoring-temporarily-removed-fields" />

<Accordion title="一時的に削除したフィールドの復元">

一覧から削除したフィールドは、**削除済み**セクションに移動します。元のソースに含まれているフィールドであれば、いつでも復元できます。

</Accordion>

</Accordion>

<div id="save-your-data-view" />

<Accordion title="ステップ5. データビューの確認と保存">

**サイドパネル**

ページ右側のサイドパネルには、元のソースと、そこから作成したデータビューの2組のデータが表示されます。それぞれに、テーブル名と説明、フィールド数、行数、および5行のサンプルデータを含むテーブルが表示されます。データビューに関数やフィルターを適用すると、変更がサイドパネルに反映されます。加工しながらデータを検証し、元のデータと比較できます。

<Image align="center" alt="Data view - side panel.png" src="https://files.readme.io/c1dae932618bf2ded68a30853474ce9d6107fdb09541a5d12ac3ddcf4def0101-41945719138577.png" />

データビューは、どの段階でも保存できます。保存すると、ソース一覧の元のデータソースの配下に追加され、[編集・共有・削除](#データビューの管理)を行えます。

**データビューを保存するには：**

ページ下部の「**保存**」をクリックします。

</Accordion>

<div id="h_01JVSEG13462Z4XXD1NE8GW1HE" />

<Accordion title="ステップ6. コラボレーションでのデータビューの共有（任意）">

<Anchor target="_blank" href="You%20can%20share%20(associate)%20your%20data%20view%20in%20a%20collaboration,%20enabling%20a%20brand%20collaborator%20to%20view%20and%20perform%20actions%20with%20it%20(based%20on%20the%20permissions%20you%20set).">データビューをコラボレーションに関連付ける</Anchor>と、設定した権限に応じて、連携するブランドがデータビューを閲覧・操作できるようになります。  
**注意：** データビューをコラボレーションに関連付けるには、そのコラボレーションの作成者、または招待された参加者である必要があります。

<div id="note-2" />

> 📘 **注意**
>
> オーディエンス作成用にトランザクションソースを集計したデータビューは、対象のコラボレーションに必ず関連付けてください。集計したデータビューをオーディエンスビルダーでソースとして使用するには、事前にコラボレーションに関連付ける必要があります。<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-a-collaboration">コラボレーションへのソースの関連付け方法</Anchor>をご確認ください。

</Accordion>

<div id="use-cases" />

## 活用例

データビューの主な活用例を紹介します。

<div id="common-use-cases" />

<Accordion title="主な活用例">

データビューは、利用者やビジネスの目的に応じてデータを調整し、アクセスを管理する場合に役立ちます。代表的な場面は、以下のとおりです。

* **ブランド別のレポート**  
  複数のブランドで1つのデータソースを使用する場合、ブランドごとにデータビューを作成し、関係するデータだけを表示できます。これにより、共有するデータを明確に絞り、プライバシーや競合関係に応じた情報共有の範囲を守れます。
* **社内での共同作業**  
  マーケティング、製品、営業などのチームごとにデータビューを調整し、業務に関係するフィールドとレコードだけを共有できます。混乱を避け、各チームが適切な範囲のデータを使用できるようになります。
* **顧客とのデータ共有**  
  顧客や外部パートナーにレポートや分析結果を共有する際、機密情報や無関係な情報を除き、重要なデータを十分に確認できるようにします。
* **カテゴリや地域での絞り込み**  
  国、プロダクトライン、その他のディメンションで絞り込んだビューを作成できます。無関係なデータでレポートを複雑にせず、特定の市場セグメントや事業部門に注目できます。
* **データの要約**  
  集計を使って、地域別の総購入数やユーザーのアクティビティの推移など、主要指標をまとめられます。連携相手はローデータではなく、全体像を把握できる分析結果を確認できます。
* **トランザクションデータの準備**  
  ソースに購入、注文、イベントなど、1ユーザーあたり複数のレコードを持つトランザクションデータが含まれる場合、オーディエンス作成用に共有する前に、データビューでユーザー単位のデータセットに集計します。これにより、オーディエンス規模の過大評価を防ぎ、正確にセグメント分けできます。以下の[トランザクションデータのソースの利用](#h_transactional-data-sources)をご覧ください。

</Accordion>

<div id="transactional-data-sources" />

<Accordion title="トランザクションデータのソース">

トランザクションデータとは、購入、注文、イベントなど、1ユーザーあたり複数のレコードを含むソースのデータです。オーディエンスビルダーでトランザクションデータのソースを使用するには、ユーザー単位のデータセットに集計する必要があります。

<div id="note-3" />

> 📘 **注意**
>
> トランザクションデータのソースを直接開いた場合や、オーディエンスビルダーからこの画面に移動した場合は、集計が必要であることを示すバナーが表示されます。集計したデータビューをオーディエンスビルダーのソースとして利用できるようにするには、対象のコラボレーションに関連付ける必要もあります。

**集計が必要な理由**

トランザクションデータセットには、1ユーザーあたり複数のレコードが含まれる場合があります。そのままオーディエンス作成に使用すると、カウントが不正確になったり、規模が過大になったり、想定外のセグメント分けになる可能性があります。集計によって1ユーザーにつき1行にまとめることで、オーディエンス作成の処理に適したデータになります。

**以下の手順で、オーディエンスビルダーで使用するトランザクションデータを準備します。**

1. トランザクションソースからデータビューを作成します。上記の[データビューの作成](#データビューの作成)をご覧ください。
2. Count、Sum、Average、Min、Maxなどの集計関数を適用し、1ユーザーにつき1行にまとめます。
3. 必要に応じてフィルターを適用し、データセットを絞り込みます。
4. 集計したデータビューをコラボレーションに関連付けます。上記の[ステップ6](#h_01JVSEG13462Z4XXD1NE8GW1HE)をご覧ください。
5. オーディエンスビルダーで、集計済みのデータビューをソースに使用します。

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンスの作成方法</Anchor>

</Accordion>

<div id="manage-data-views" />

## データビューの管理

データビューは、**ソース**タブで、元のソースの配下に表示されます。関数・フィルター・フィールドの編集、データビューの削除、連携相手との共有を行えます。

<div id="edit-details" />

<Accordion title="データビューの編集">

データビューの説明や、その説明で使用するラベルを変更できます。

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。
2. **ソース**タブで、ソース名をクリックします。関連するデータビューが表示されます。
3. 変更するデータビューにカーソルを合わせ、行末の[<Image alt="edit-subdomain.png" src="https://files.readme.io/ffe3da7d1c065a806a44c607bcf1231e06bf7e7478ca50187e57cb5ab876ae72-30192959751185.png" width="2.39%" />](/docs/data-collaboration-platform-dcp-create-customized-data-views#share-a-data-view)（編集アイコン）をクリックします。
4. 説明や適用したラベルを編集します。

</Accordion>

<div id="delete-a-data-view" />

<Accordion title="データビューの削除">

**データビューを削除するには：**

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」を選択します。
2. **ソース**タブで、ソース名をクリックします。関連するデータビューが表示されます。
3. 変更するデータビューにカーソルを合わせ、行末の「**ソースを削除**」をクリックします。

コラボレーションからデータビューを削除することもできます。

**注意：**  
データビューを削除すると、以下のようになります。

* 連携相手は、コラボレーションで共有・関連付けされたデータビューにアクセスできなくなります。
* そのデータビューを基にしたオーディエンスは、利用できなくなります。

</Accordion>

<div id="share-a-data-view" />

<Accordion title="データビューの共有">

データビューを連携相手と共有し、必要な権限を付与します。

1. Data Collaboration Platformで、**コラボレーション**タブから対象のコラボレーションを開きます。
2. コラボレーションダッシュボードの右上の操作メニュー > **関連付け済みのソース**をクリックします。

   <Image align="center" alt="Associate source new UI.png" src="https://files.readme.io/3730b39bb5754260b74632591dffe3fcf54e6c73ff114ba0a8853f277e1e709a-43751907286161.png" width="1539px" />
3. ドロップダウンメニューからデータビュー（ソース）を選択し、コラボレーションに関連付けます。  

   <Image align="center" alt="select data view.png" src="https://files.readme.io/f1681e5a4096459cbc570531494a8a7be8e4f835d95e4435217b0e8e15715772-43751923329937.png" width="783px" />
   続いて、「**保存**」をクリックします。
4. **任意：** データビューのソースに独自のデータ権限を設定します。

   全体のデータ権限ポリシーとは異なる、独自の権限を設定できます。**データビューのソースに独自のデータ権限を設定するには：**

   データビューのソースの横にある3点メニューで、「**権限を編集**」をクリックします。  

   <Image align="center" alt="Edit permissions new.png" src="https://files.readme.io/58c785d7fdda52aa159153676d5875e718ceae2f31f987706b79509eb8251151-43752564819985.png" width="1330px" />
5. 希望する権限を設定し（<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#grant-permissions-for-your-source">権限の詳細</Anchor>）、「**保存**」をクリックします。

<div id="note-4" />

> 📘 **注意**
>
> 関連付けられるのは、自社のソースから作成したデータビューのみです。

</Accordion>

<div data-zendesk-anchors="overview=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 01JD9Z4WKKDWS2EQND0SY7EADZ=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 data-view-functions=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E6%A9%9F%E8%83%BD 01JD9Z4WKMTZ18E13E6V3KZYB3=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E6%A9%9F%E8%83%BD the-data-view-builder=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%83%93%E3%83%AB%E3%83%80%E3%83%BC 01JD9Z4WKNREMCMB9PNSVVQ024=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%83%93%E3%83%AB%E3%83%80%E3%83%BC set-a-data-view=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90 01JD9Z4WKRD4V4A07WT5YG42RZ=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E4%BD%9C%E6%88%90 01JD9Z4WKWQJJE9Q8EMQY8NCMD=set-the-data-view-general-details naming-requirements=%E5%91%BD%E5%90%8D%E8%A6%81%E4%BB%B6%E3%81%A8%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 01JD9Z4WKX3BGN7V9V1V1YBYWT=%E5%91%BD%E5%90%8D%E8%A6%81%E4%BB%B6%E3%81%A8%E3%82%AC%E3%82%A4%E3%83%89%E3%83%A9%E3%82%A4%E3%83%B3 01JDEVRX2EV64YQN2JE901CEK8=%E6%B3%A8%E6%84%8F 01JD9Z4WM1EQVKS9B4EHMTHW41=transform-aggregate-and-filter-data group-by=%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 h_01KC69N1HAVXE2NVB6DZRJG91N=%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E5%8C%96 01JD9Z4WMDV8B7P8W5E13J7HNJ=list-of-functions-and-use-case-examples transformation-functions=%E5%A4%89%E6%8F%9B%E9%96%A2%E6%95%B0 h_01JDA45VWKH2ZKVBTK87VFVKTB=%E5%A4%89%E6%8F%9B%E9%96%A2%E6%95%B0 example-transformation=%E4%BE%8B%E5%A4%89%E6%8F%9B h_01JDA4611HFFEA17352NSNCJYX=%E4%BE%8B%E5%A4%89%E6%8F%9B aggregate-functions=%E9%9B%86%E8%A8%88%E9%96%A2%E6%95%B0 h_01JDA467NV99FDAXJCXYSD5PBF=%E9%9B%86%E8%A8%88%E9%96%A2%E6%95%B0 example-aggregation=%E4%BE%8B%E9%9B%86%E8%A8%88 h_01JDA46DWD6G3S4S5FM48KWQXA=%E4%BE%8B%E9%9B%86%E8%A8%88 example-aggregation-with-a-condition=%E4%BE%8B%E6%9D%A1%E4%BB%B6%E4%BB%98%E3%81%8D%E3%81%AE%E9%9B%86%E8%A8%88 01JDETVS9XQ9XCNEFVCSC8GAJR=%E4%BE%8B%E6%9D%A1%E4%BB%B6%E4%BB%98%E3%81%8D%E3%81%AE%E9%9B%86%E8%A8%88 01JD9Z4WMJ9XFBXPJAM6RNRP96=select-fields 01JD9Z4WMJJGXG9XXSW6Q6S5KE=%E6%B3%A8%E6%84%8F-1 01JD9Z4WMKA2J94AYW9VXKKVKQ=adjust-field-types 01JD9Z4WMM4QQDP749R7H93Z67=remove-fields 01JD9Z4WMNHXCP4Q66C1TN67Y4=restoring-temporarily-removed-fields 01JD9Z4WMQGY8DCEWMPGX8FC2Y=save-your-data-view h_transactional_share_note=%E6%B3%A8%E6%84%8F-2 use-cases=%E6%B4%BB%E7%94%A8%E4%BE%8B h_01JVSHYGNEFEKP713NNYSSZPS2=%E6%B4%BB%E7%94%A8%E4%BE%8B h_01JVSHX282XSCWMN2JRZJ593KN=common-use-cases h_01KT964QX4EW74REN13T1TBKGN=transactional-data-sources h_transactional_banner_note=%E6%B3%A8%E6%84%8F-3 manage-data-views=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E7%AE%A1%E7%90%86 01JD9Z4WMRFS0S408ZJ2YKBZF3=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AE%E7%AE%A1%E7%90%86 01JD9Z4WMT7GG4JV91JE5KAJ4X=edit-details 01JD9Z4WMZGV916XJ77V3NR1HK=delete-a-data-view 01JD9Z4WN3VX56JDWK937D1WXH=share-a-data-view 01JDA2A87RG8V8RZW4EB1B2K56=%E6%B3%A8%E6%84%8F-4" />
