---
title: リターゲティング計測ガイド
metadata:
  keywords:
    - Attribution
    - Re-targeting
    - retargeting
    - Advertisers
    - reatribution
    - re-atribution
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2015-09-30T13:18:26Z'
  edited_at: '2026-11-10T19:10:49Z'
  id: 207033786
  locale: ja
  section: Retargeting attribution
  section_id: 6551326229265
  url: https://support.appsflyer.com/hc/ja/articles/207033786
---
> **概要：** リターゲティング（リマーケティング）キャンペーンは、ユーザーにアプリの起動と再利用を促したり、アプリを削除したユーザーに再インストールを促したりするためのキャンペーンです。

<div id="retargeting-fundamentals" />

## リターゲティングの基本

リターゲティングのアトリビューションは、ユーザーが[リターゲティング計測リンク](/docs/retargeting-attribution-guide#retargeting-attribution-links)または<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template">ディープリンク</Anchor>をクリックし、リターゲティングキャンペーンに接触した際に行われます。この接触により、次のいずれかのアトリビューションイベントが発生します。

* **リエンゲージメント：** デバイスにアプリがインストールされている場合は、ユーザーのアプリ起動につながった媒体にリエンゲージメントがアトリビューションされます。
* **リアトリビューション（リターゲティング経由の再インストール）**：デバイスにアプリがない場合（ユーザーがアンインストール済みの場合）は、リターゲティングキャンペーンへの接触によって、アプリの再インストールと起動が促されます。これが<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション期間</Anchor>内に行われると、リターゲティング媒体にリアトリビューションがアトリビューションされます。関連情報：<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#reinstalls">再インストール</Anchor>。

<Image align="center" alt="" src="https://files.readme.io/64b8d9f5040daa281ae13f0855749ab4a88a2e7e8616d6ada37975899db92c80-31937591646097.png" />

リターゲティングキャンペーンを実施する前に、以下のセクションでリエンゲージメントのルールと事例を確認し、「リターゲティングの運用」に記載された手順で設定してください。内容を理解しやすくするため、AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">アトリビューションモデル</Anchor>と、それに関連するアトリビューション期間についてもご確認ください。

<div id="tip" />

> 👍 **ヒント**
>
> リターゲティングについて、さらに詳しく知りたい場合は、要点を短時間で学べる<Anchor target="_blank" href="https://elevate.appsflyer.com/pages/142/remarketing">AppsFlyerラーニングポータルのコース</Anchor>をご活用ください。

<div id="reengagement-rules-and-windows" />

<Accordion title="リエンゲージメントのルールと各種期間">

* リターゲティングのアトリビューションルールは、イベントをリターゲティングイベントとして扱い、リターゲティング媒体にアトリビューションするかどうかを決定します。
* ユーザー獲得キャンペーンと同様に、SRNのリターゲティングによるリエンゲージメントはAPI経由で、非SRNの場合は計測リンクを通じてレポートされます。
* ユーザージャーニーに基づくルールには、次の期間が含まれます。
  * [計測対象期間](/docs/retargeting-attribution-guide#inclusion-windows)：リエンゲージメントを計測できる期間。
  * [計測除外期間](/docs/retargeting-attribution-guide#exclusion-windows)：リエンゲージメントを計測しない期間。
* リエンゲージメントがアトリビューションされると、リエンゲージメント期間中のアプリ内イベントは<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">二重計測</Anchor>されます。つまり、リターゲティング媒体と、初回のUA媒体（特定できる場合）の両方にアトリビューションされます。

以下の図は、リエンゲージメントのルールをまとめたものです。リターゲティングキャンペーンへの接触がリエンゲージメントとしてアトリビューションされるかを判断する際に、ご活用ください。

**リエンゲージメントのルール**

![](https://files.readme.io/e6643112f3e9969242c0dd394f6401406fbc837a9494cc4bb3825cff6365f36d-33563511578513.png) **参考 ｜ 計測対象期間と計測除外期間**

以下の表に、リターゲティングのアトリビューションに関係する各種期間の詳細を示します。

<div id="inclusion-windows" />

#### 計測対象期間

| 期間の種類 | 説明 |
| --- | --- |
| ビュースルー | ユーザーが広告を閲覧してからアプリを起動するまでに許容される最長期間です。<br /><br />**設定場所：** 計測リンク<br /><br />**期間**：<ul><li>デフォルト：1日</li><li>設定範囲：1～23時間 / 1～7日</li></ul> |
| クリックルックバック | ユーザーが広告をクリックしてからアプリを起動するまでに許容される最長期間です。<br /><br />**設定場所**：計測リンク<br /><br />**期間**：<ul><li>デフォルト：7日</li><li>設定範囲：1～23時間 / 1～30日</li></ul>**SRNに関する補足：** 各SRNのルックバック期間のポリシーについては、SRNにご確認ください。 |
| リエンゲージメント | リエンゲージメント期間については、以下の点を考慮してください。<ul><li>この期間は、ユーザーがリターゲティング媒体に接触した後、初めてアプリを起動した時点で開始します。</li><li>期間中のアプリ内イベントは、リターゲティング媒体とユーザー獲得媒体の両方にアトリビューションされます（<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">二重計測</Anchor>）。</li><li>期間の長さは、アプリの設定またはSRNによって決まります。</li><li>リエンゲージメント期間中にユーザーが別のリターゲティングキャンペーンに接触し、計測除外期間によるブロックの対象にならない場合は、現在のリエンゲージメント期間が即座に終了し、新しいリエンゲージメント期間が開始します。</li><li>リアトリビューションの場合、**アトリビューション期間**の長さは、インストールと同様に無期限です。ただし、新規インストール、再インストール、またはデータ保持期間の制限により、この期間は終了します。</li></ul>**設定場所：** 計測リンク<ul><li>デフォルト：30日</li><li>設定範囲：1～23時間 / 1～90日 / ライフタイム</li></ul>**SRNに関する補足**：SRNでも設定できます。<br /><br />期間の設定を変更すると、それ以降のリエンゲージメントに適用されます。既存のリエンゲージメントには影響しません。 |

<div id="exclusion-windows" />

#### 計測除外期間

| 期間の種類 | 説明 |
| --- | --- |
| リエンゲージメントの再計測までの最短時間 | 計測除外期間中は、リエンゲージメントを記録しません。<br /><br />**リエンゲージメントの再計測までの最短時間**<ul><li>リエンゲージメントが発生すると、アプリ内イベントをリターゲティングキャンペーン（プライマリ）とUAキャンペーン（非プライマリ）の両方にアトリビューションする期間が開始します。</li><li>これにより、リターゲティングキャンペーンのパフォーマンスを計測できます。</li><li>この期間中に別のネットワークまたはキャンペーンによってリエンゲージメントが発生すると、次のように処理されます。<ul><li>［デフォルト］既存のリエンゲージメント期間が終了し、新しいリエンゲージメントが記録されます。その後のアプリ内イベントは、最新のリエンゲージメントにアトリビューションされます。</li><li>これを防ぐには、リエンゲージメントの再計測までの最短時間を設定します。この場合、設定した最短時間が経過した後にのみ、次のリエンゲージメントを記録できます。</li></ul></li><li>リエンゲージメント期間がこの設定の期間より短い場合、この設定は影響しません。たとえば、リエンゲージメント期間が1日、この設定が4日の場合、この設定による影響はありません。</li><li>これらの設定は、インストールからリエンゲージメントまでの期間には影響しません。</li></ul>**設定場所**：アプリ設定ページ<br /><br />**期間**：<ul><li>デフォルト：なし</li><li>設定範囲：1～23時間 / 1～30日</li></ul> |
| <Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window">最短休眠期間</Anchor> | 計測除外期間中は、リエンゲージメントもリアトリビューションも記録しません。<br /><br />**設定場所：** 連携済みパートナーの設定ページの［連携］タブ<br /><br />**期間**：<ul><li>デフォルト：なし</li><li>0～30日</li></ul>**SRNに関する補足**：SRNには通常、独自の休眠期間のルールがあります。設定がSRN側と異なる場合、データに差異が生じることがあります。 |
| <Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション</Anchor> | リアトリビューション期間はリアトリビューションに適用され、リエンゲージメントには影響しません。<br /><br />リターゲティングキャンペーンに接触し、リアトリビューション期間内に再インストールしたユーザーは、リターゲティング媒体にアトリビューションされます。関連情報：<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#reinstalls">再インストール</Anchor><br /><br />**設定場所：** アプリ設定 |

<div id="example-flow-implementing-the-rules" />

#### **ルールを適用したフローの例**

<Image align="center" alt="" src="https://files.readme.io/f4b53c27319370434863c156bf29051db9c2c12fda2128d0faf0f8a6ca6b7002-33563511579537.png" />

クリックスルーおよびビュースルーアトリビューションのリエンゲージメントルール確認リスト：

| ルール | 条件 |
| --- | --- |
| A | ユーザーがリターゲティングキャンペーンに接触していること。つまり、リターゲティング広告として設定された広告を閲覧またはクリックしていること。 |
| B | 広告への接触が、クリックルックバック期間またはビュースルー期間の**範囲内**であること。 |
| C | ユーザーがアプリを使用していない期間が、最短休眠期間を超えていること。 |
| D | アプリ内イベントの場合は、リエンゲージメント期間中に発生していること。 |
| E | 前回のリエンゲージメントからの経過時間が、リエンゲージメントの再計測までの最短時間を超えていること。 |

</Accordion>

<div id="example-retargeting-scenarios" />

<Accordion title="リターゲティングのシナリオ例">

| **シナリオ1 ｜ リエンゲージメント期間の前・期間中・期間後の購入**<br /><br />ユーザージャーニー：<ul><li>ネットワークZの広告に接触し、アプリをインストールして、購入（A）を行います。</li><li>ネットワークYのリターゲティング広告に接触し、アプリを起動して、購入（B）を行います。</li><li>購入（C）を行います。</li></ul>![](https://files.readme.io/f4b53c27319370434863c156bf29051db9c2c12fda2128d0faf0f8a6ca6b7002-33563511579537.png)<br /><br />P/S列：<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">リターゲティングイベントの二重計測</Anchor>で説明している、プライマリまたはセカンダリを示します。 |
| --- |
| **シナリオ2 ｜ リエンゲージメントのアトリビューション期間中に発生する複数のコンバージョン**<br /><br />ユーザージャーニー：<ul><li>ネットワークZの広告に接触し、アプリをインストールして、購入（A）を行います。</li><li>ネットワークYのリターゲティング広告に接触し、アプリを起動して、購入（B）を行います。</li><li>購入（C）を行います。</li></ul>![](https://files.readme.io/bf57f8a9597bd56a89bb3f1be3700195e1b153b548cb11ee3d37c65d5382e711-33563474530321.png)<br /><br />P/S列：<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">リターゲティングイベントの二重計測</Anchor>で説明している、プライマリまたはセカンダリを示します。 |

</Accordion>

<div id="retargeting-operations" />

## リターゲティングの運用

<div id="retargeting-settings" />

<Accordion title="リターゲティングの設定">

シナリオに応じて、以下の設定が必要です。

| コンバージョンタイプ | SRN | 非SRN |
| --- | --- | --- |
| リエンゲージメント | <ol><li>AppsFlyerのサイドメニューから、**［設定］** > <strong>［アプリ設定］</strong>を選択します。</li><li><strong>［リエンゲージメント計測］</strong>がオンになっていることを確認します。</li><li>SRNごとに、以下を設定します。</li><li>サイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択し、対象のSRNを選択します。</li><li><strong>［リエンゲージメント計測］</strong>をオンにします。</li></ol> | <ol><li>AppsFlyerのサイドメニューから、**［設定］** > <strong>［アプリ設定］</strong>を選択します。</li><li><strong>［リエンゲージメント計測］</strong>がオンになっていることを確認します。</li><li>非SRNごとに、このセクションで説明するリターゲティングパラメータを計測リンクに追加します。</li></ol> |
| リアトリビューション | <ol><li>サイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。</li><li><strong>［再インストール計測］</strong>をオンにします。</li></ol> | <ol><li>個別に有効化する設定は不要です。</li><li>このセクションで説明するリターゲティングパラメータを計測リンクに追加します。</li></ol> |

<div id="01ECF12NKTE8W4K72VATN9RM2X" />

<div id="01ECF12NKTFH6Q2NH4B1WKSYF9" />

<div id="retargeting-dashboard" />

<div id="partner-level-retargeting-toggles" />

<div id="non-srn-settings" />

#### **非SRNの設定**

**アドネットワーク（非SRN）のリターゲティング連携を設定する手順**：

1. サイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
2. 対象のアドネットワークを選択します。
3. <strong>［リターゲティング設定を有効化］</strong>をオンにします。これにより、計測リンクに`is_retargeting=true`が追加され、リターゲティング用のURLになります。

   <Image align="center" alt="" src="https://files.readme.io/68b8939885439a4f0e6d1ec6601552185905d1afc817da9fb88ccfe043a83364-33563511582609.png" />
4. 次のいずれかを選択します。
   * 単一プラットフォーム（特定のアプリ）向けのリンクには、**標準の計測リンクを使用**します。
   * **OneLinkを使用**します。
     * 必要に応じて、<strong>［ディープリンクURL］</strong>を入力します（<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">ディープリンク</Anchor>ガイドを参照）。
5. 生成されたURLをコピーし、リターゲティングキャンペーンで使用できるようアドネットワークに渡します。  
   **注意**：URLは保持されず、保存できません。

</Accordion>

<Accordion title="リターゲティングダッシュボード">

オーバービューダッシュボードでは、ユーザー獲得指標に加えて、リターゲティング指標も確認できます。これらはLTVベースの指標で、リターゲティングキャンペーンに接触したユーザーに関するものです。

**リターゲティングデータを確認する手順**：

1. サイドメニューから、**［分析］** > <strong>［オーバービュー］</strong>を選択します。
2. <strong>［表示タイプ］</strong>をクリックし、<strong>［リターゲティング］</strong>を選択します。  
   リターゲティングデータが表示されます。  
   **注意**：リターゲティングデータは「統合」表示でも確認できます。詳しくは、ダッシュボードの表示タイプをご覧ください。

</Accordion>

<div id="retargeting-attribution-links" />

<Accordion title="リターゲティング計測リンク">

* リターゲティングリンクの仕組みは、通常のユーザー獲得リンクと似ています。
* 以下の用途で作成します。
  * リターゲティングに対応した非SRN。
  * <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">リンク管理</Anchor>ページを使用するオウンドメディア。

リターゲティング計測リンクのパラメータ

| パラメータ | 説明 | 必須 |
| --- | --- | --- |
| `is_retargeting` | 設定値：`is_retargeting=true` | はい |
| 広告ID | 可能な場合は、IDFA、OAID、IDFVなどの広告IDを送信してください。 <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">iOSアプリにおける確率論的モデリングの制限事項</Anchor>もご確認ください。 | いいえ |
| リターゲティングのクリックルックバック期間 | <ul><li>リターゲティングの<Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">クリックルックバック期間</Anchor>は、ユーザー獲得キャンペーンと同じ仕組みです。</li><li>ユーザーが広告をクリックしてからアトリビューションされるまでに許容される最長期間を指定します。</li><li>ルックバック期間は、`&af_click_lookback`パラメータで設定します。</li><li>デフォルトは7日です。</li></ul>**例**<br />クリックスルールックバック期間を14日に設定するには、リターゲティングキャンペーンの計測リンクに次を追加します：`&af_click_lookback=14d` | いいえ |
| リターゲティングのビュースルールックバック期間 | <ul><li>リターゲティングの<Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">ビュースルールックバック期間</Anchor>は、ユーザー獲得キャンペーンと同じ仕組みです。</li><li>ユーザーが広告を閲覧してからアトリビューションされるまでに許容される最長期間を指定します。</li><li>デフォルトは1日です。</li><li>ルックバック期間は、次のパラメータで設定します。</li></ul>`af_viewthrough_lookback={time}`<br /><br /><br /><br />**例**<br />ビュースルールックバック期間を5時間に設定するには、リターゲティングキャンペーンの計測リンクに次を追加します：`&af_viewthrough_lookback=5h` | いいえ |
| リエンゲージメント期間 | <ul><li>**リエンゲージメント期間**は、計測リンクの設定画面で指定できます。これにより、計測リンクに**af\_reengagement\_window**パラメータが設定されます。このパラメータは手動でも追加できます。</li><li>デフォルトは30日です。</li><li>リエンゲージメント期間には、以下の値を設定できます。</li><li>時間：1～23時間</li><li>日数：1～90日</li><li>ライフタイム：ユーザーがアプリをアンインストールするか、別のリエンゲージメントが発生するまで継続します。例：af\_reengagement\_window=lifetime</li></ul>たとえば、**af\_reengagement\_window=60d**を指定すると、リエンゲージメントから60日以内に報告されたイベントが、リターゲティング媒体にアトリビューションされます。 | いいえ |

<div id="retargeting-view-through-lookback-period" />

#### リターゲティングリンクの例

```http
https://app.appsflyer.com/id123456789?pid=remerge_int&af_dp=mydeeplink%3A%2F%2F&
clickid={clickid}&af_siteid={publisher}&idfa={device_id_raw}&sha1_idfa={device_id}
&af_sub1={creative_name}&is_retargeting=true&af_reengagement_window=60d
```

</Accordion>

<div id="retargeting-reports-and-raw-data" />

<Accordion title="リターゲティングレポートとローデータ">

* リターゲティングレポートは、UAの<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview">集計レポート</Anchor>や<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータレポート</Anchor>と同様に、レポートツールから利用できます。
* リターゲティングのアプリ内イベントとセッションは、<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">二重計測</Anchor>されます。

**リターゲティングコンバージョンレポート**

* リターゲティングコンバージョンレポートには、リエンゲージメントとリアトリビューションのローデータが含まれます。
* 一部のフィールドは、ユーザー獲得レポートとは意味が異なります。

リターゲティングのローデータレポートの読み方

| 列名 | **説明** |
| --- | --- |
| Event name（イベント名） | <ul><li>フィールドに入る値は、レポートの種類によって異なります。</li><li>アプリ内イベントレポート：アプリ内イベント名。</li><li>リターゲティングコンバージョンレポート：re-engagementまたはre-attribution。**注意**： Data Lockerでは、次の値が使用されます。<ul><li>installはリアトリビューションを示します。</li><li>retargetingはリエンゲージメントを示します。</li></ul></li></ul> |
| Attributed touch type（アトリビューションにつながった接触の種類） | 広告への接触の種類：<ul><li>Click（クリック）</li><li>Impression（インプレッション）</li></ul> |
| Attributed touch time（アトリビューションにつながった接触日時） | リターゲティング広告への接触日時 |
| Install time（インストール日時） | リエンゲージメントまたはリアトリビューションに伴う最初のアプリ起動日時。 |
| Event time（イベント日時） | イベントが発生した日時 |
| AppsFlyer ID | <ul><li>リアトリビューション：新しいAppsFlyer ID。</li><li>リエンゲージメント：変更なし。</li></ul> |
| Is retargeting（リターゲティングかどうか） | リターゲティングのコンバージョンとイベントではTRUE。 |
| Is primary attribution（プライマリのアトリビューションかどうか） | リターゲティングのコンバージョンとイベントではTRUE。 |
| Retargeting conversion type（リターゲティングコンバージョンの種類） | <ul><li>Re-engagement（リエンゲージメント）</li><li>Re-attribution（リアトリビューション）</li></ul> |
| Conversion type（コンバージョンタイプ） | コンバージョンの種類：<ul><li>Install（インストール）</li><li>Reinstall（再インストール）（1）</li><li>Re-engagement（リエンゲージメント）</li><li>Unknown（不明）（2）</li></ul>（1）conversion\_type= reinstallかつcampaign\_type=retargetingの場合、retargeting\_conversion\_type=re-attributionと同じ意味になります。<br /><br />（2）どの媒体にもアトリビューションされていないアプリ内イベント／セッション。 |
| Campaign type（キャンペーンタイプ） | ユーザーの流入元：<ul><li>UA</li><li>Organic（オーガニック）</li><li>Retargeting（リターゲティング）</li><li>Unknown（不明）</li></ul> |
| Attribution lookback（アトリビューションのルックバック期間） | リターゲティングのクリックスルールックバック期間 |
| Original URL（元のURL） | 次のいずれかが含まれます。<ul><li>リターゲティングリンク</li><li>ディープリンクのデータ</li><li>SRNの場合は空欄</li></ul> |
| 貢献媒体に関するフィールド | リエンゲージメントでは利用できません。 |

</Accordion>

<div id="retargeting-limitations" />

<div id="additional-information" />

## 追加情報

<div id="app-requirements" />

<Accordion title="アプリの要件">

リターゲティングキャンペーンを実施するには、アプリが以下の最低要件を満たす必要があります。

* iOS
  * 通常のAppsFlyer SDKの実装に加えて、アプリのデリゲートに追加のコードが必要です。<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#onelinkによるディープリンク">SDK実装</Anchor>の記事の計測リンクに関するセクションをご覧ください。
  * iOS 9では、Universal Linksでのアプリ起動用コードを実装する必要があります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">iOS 9のUniversal Links</Anchor>をご覧ください。
* Android：
  * ディープリンクでメインアクティビティ以外のアクティビティが開く場合は、<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#deep-linking">SDK実装</Anchor>の記事の計測リンクに関するセクションをご覧ください。

</Accordion>

<Accordion title="リターゲティングの制限事項">

* 2021年2月17日以降、リターゲティングで確率論的モデリングを利用できます。
* リターゲティングのキャンペーンコストは、オーバービューとコホートのダッシュボードおよびレポートの「統合」表示で確認できます。

</Accordion>

<div id="faq" />

<Accordion title="よくある質問">

| **リターゲティングクリックには何が含まれますか？**<ul><li>リターゲティングクリックには、リターゲティング対象のユーザーがAppsFlyerの計測リンクに接触した際のクリックが含まれます。</li><li>SRN経由のクリックや、<Anchor target="_blank" href="/marketers/ja/docs/measuring-push-notification-re-engagement-campaigns">プッシュ通知</Anchor>からのクリックはカウントされません。</li><li>一部のクリックは新規インストールにつながり、ユーザー獲得としてアトリビューションされます。これは、アプリを利用したことのないユーザー、または<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション期間</Anchor>が終了した過去のユーザーが、リターゲティングリンクに接触してインストールした場合に発生します。</li><li>リターゲティングクリックによってUniversal LinksまたはAndroid App Linksでアプリが起動しても、休眠期間などの条件によってリエンゲージメントがカウントされない場合、そのクリックも計測されません。</li></ul> |
| --- |
| **アトリビューションにつながった接触日時とインストール日時が同じになるのは、どのような場合ですか？**<ul><li>Universal LinksまたはAndroid App Linksでディープリンクを利用すると、ユーザーはAppsFlyerを経由せずにアプリへ直接移動します。</li><li>アプリが起動し、SDKが新しいリエンゲージメントを報告すると、AppsFlyerはアプリ起動と同じタイムスタンプでクリックデータを再現します。このため、広告への接触日時とアプリ起動日時が同じになります。</li></ul> |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">AppsFlyerのアトリビューションモデル</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiencesガイド</Anchor>