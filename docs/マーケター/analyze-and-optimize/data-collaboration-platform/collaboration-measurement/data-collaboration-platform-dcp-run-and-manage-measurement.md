---
title: データコラボレーションプラットフォーム（DCP） ｜ 計測の実行と管理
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
  created_at: '2026-03-04T10:59:23Z'
  edited_at: '2026-11-18T15:01:44Z'
  id: 44427723216017
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/44427723216017
---
> **概要：** オンサイトまたはオフサイトの計測を設定したら、ライブ計測または過去データの計測として実行します。パフォーマンスを継続的に計測するか、特定の期間の結果を検証するか、目的に合ったモードを選択してください。

<div id="about-the-measurement-run-modes" />

## 計測の実行モードについて

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-configure-collaboration-measurement#オンサイトとオフサイトのキャンペーン計測の設定">オンサイトまたはオフサイトの計測を設定</Anchor>したら、計測の実行方法を選択できます。

次の2つの実行モードを利用できます。

* **ライブ計測**：一定の間隔で更新される継続的な計測です。ライブダッシュボードに新しいデータが追加されるたびに、パフォーマンスを継続して確認できます。
* **過去データの計測**：特定の期間を対象に1回実行する計測です。過去データのダッシュボードで結果を確認・分析できます。

<div id="live-vs-historical-measurements" />

### ライブ計測と過去データの計測の比較

| 項目 | 過去データの計測 | ライブ計測 |
| --- | --- | --- |
| 実行タイミング | **必要に応じて**手動で実行 | 日次で**自動実行** |
| データソース | **アップロードした過去データ**を使用 | **SDK / ETLの設定**が必要。あらかじめ定義された間隔で実行 |
| 対応するソースの種類 | <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">追加</Anchor>および<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">上書き（スナップショット）</Anchor> | <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">追加方式のカスタムソース</Anchor> |
| 対象期間の選択 | 利用可能なデータから<strong>「開始日と終了日」</strong>を選択 | <strong>「開始日のみ」</strong>を選択（有効化時にプラットフォームが過去データの対象期間を算出し、その後もデータを蓄積） |
| 計測あたりの数 | 複数 | 1つ |

<div id="choose-the-measurement-you-need" />

### 目的に合った計測の選択

以下を参考に、目的に合った計測を選択してください。

**ライブ計測が適している場合**

* 新しいデータが届くたびに更新される計測を行いたい
* ダッシュボードでパフォーマンスを継続的に確認したい
* 単発の分析ではなく、長期にわたって常時稼働する計測を設定したい

**過去データの計測が適している場合**

* 特定の期間を対象に、1回限りの計測を実行したい
* キャンペーン終了後にパフォーマンスを分析したい
* ルックバック期間を変更し、アトリビューションへの影響をシミュレーションしたい

**ヒント：** 設定のテストや特定の期間の検証から始める場合は、まず**過去データの計測**を使用してください。継続的に確認する準備ができたら、**ライブ計測**に切り替え、結果を継続して更新します。

<div id="run-a-live-measurement" />

## ライブ計測の実行

**開始前の準備：** <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-configure-collaboration-measurement#オンサイトとオフサイトのキャンペーン計測の設定">計測設定ページで、オンサイトまたはオフサイトの計測対象キャンペーンを設定</Anchor>してください。

1. <strong>「計測設定」</strong>ページで、<strong>「今すぐ実行」</strong>をクリックします。

   **今すぐ実行**が無効な場合、計測タスクが完了していません。計測を実行するには、必要な設定タスクをすべて完了してください。
2. <strong>「実行の準備」</strong>ダイアログで、<strong>「ライブダッシュボード」</strong>を選択します。

   <div id="note" />

   > 📘 **注意**
   >
   > * <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources#step-3-set-source-update-method">上書き</Anchor>方式のソースを使用する計測では、**過去データのダッシュボード**のみを利用できます。**ライブダッシュボード**を自動更新するには、**追加方式**のソース、またはAppsFlyer SDKのアプリ内イベントが必要です。
   > * 1つのコラボレーションで同時に実行できる**ライブ計測は1つのみ**です。別のライブ計測が実行中に新しいライブ計測を開始すると、既存の計測を一時停止するよう求められます。

3. ダッシュボード名を変更するか、デフォルト名をそのまま使用します。
4. <strong>「計測の開始日」</strong>を選択します。デフォルトは当日ですが、日付ピッカーから過去の日付を選択できます。（データソースに存在する日付のみ選択できます。）
5. <strong>「開始」</strong>をクリックして、ライブ計測を開始します。コラボレーション計測ページに移動します。
6. コラボレーション計測ページで、自動検証が正常に完了したら、<strong>「今すぐ実行」</strong>をクリックします。

<div id="run-a-historical-measurement" />

## 過去データの計測の実行

**開始前の準備：** <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-configure-collaboration-measurement#オンサイトとオフサイトのキャンペーン計測の設定">計測設定ページで、オンサイトまたはオフサイトの計測対象キャンペーンを設定</Anchor>してください。

1. **計測設定**で、<strong>「今すぐ実行」</strong>をクリックします。  
   **今すぐ実行**が無効な場合、計測タスクが完了していません。計測を実行するには、必要な設定タスクをすべて完了してください。
2. <strong>「実行の準備」</strong>ダイアログで、<strong>「過去データのダッシュボード」</strong>を選択します。
3. ダッシュボード名を変更するか、デフォルト名をそのまま使用します。
4. <strong>「計測期間」</strong>を選択します（データソースに存在する日付のみ選択できます）。
   * **開始日**を設定します。
   * **終了日**を設定します。
5. <strong>「開始」</strong>をクリックして、過去データの計測を開始します。コラボレーション計測ページに移動します。
6. コラボレーション計測ページで、自動検証が正常に完了したら、<strong>「今すぐ実行」</strong>をクリックします。

<div id="manage-measurements" />

## 計測の管理

計測を設定・実行した後は、コラボレーション計測ページの計測パネルで管理します。ライブ計測の一時停止や再開、日付の調整、過去データの計測の再実行、計測の複製による新しい計測の作成が可能です。

<div id="the-collaboration-measurement-page" />

### コラボレーション計測ページ

<Image align="center" alt="" src="https://files.readme.io/f1ff9677dcae50df83fe32a8c54925c52ea91f5a2f7f133bc6bce3041fe0341d-44437720904209.png" />

<div id="pause-or-restart-live-measurement" />

<Accordion title="ライブ計測の一時停止と再開">

<div id="legend" />

#### 凡例

* **A**：計測パネル
* **B**：選択した計測
* **C**：「共有」トグル
* **D**：オプションメニュー

1. コラボレーション計測ページを開きます。
2. 計測パネル（[A](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）から<strong>「ライブダッシュボード」</strong>を選択します。
3. オプションメニュー（[D](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）を開き、<strong>「計測設定」</strong>をクリックします。
4. <strong>「計測設定」</strong>ページで、次のいずれかの操作を行います。
   * ライブアトリビューションを**一時停止**するには、<strong>「計測を有効化」</strong>をオフにし、<strong>「計測を一時停止しますか？」</strong>ダイアログで確定します。
   * ライブアトリビューションを**再開**するには、<strong>「計測を有効化」</strong>をオンにします。

</Accordion>

<div id="change-measurement-start-and-end-dates" />

<Accordion title="計測の開始日と終了日の変更">

次の日付を変更できます。

* ライブ計測の**開始日**、または
* 過去データの計測の**開始日と終了日**。

計測の開始日と終了日を変更するには、次の手順に従います。

1. コラボレーション計測ページを開きます。
2. 計測パネル（[A](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）から計測を選択します。
3. オプションメニュー（[D](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）を開き、<strong>「計測設定」</strong>をクリックします。
4. <strong>「計測設定」</strong>ページで、ペンのアイコンをクリックします。
5. 開始日または終了日をクリックします。
6. 日付ピッカーから新しい日付を選択します。

</Accordion>

<div id="rerun-a-historical-measurement" />

<Accordion title="過去データの計測の再実行">

過去データの計測を再実行すると、最新のデータを使用してアトリビューションを再計算します。現在の結果は、新しい結果に置き換えられます。

1. コラボレーション計測ページを開きます。
2. 計測パネル（[A](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）から計測を選択します。
3. オプションメニュー（[D](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）を開き、<strong>「再実行」</strong>をクリックします。
4. 確認メッセージで、<strong>「再実行」</strong>をクリックします。
5. コラボレーション計測ページで、自動検証が正常に完了したら、<strong>「今すぐ実行」</strong>をクリックします。

</Accordion>

<div id="duplicate-a-live-or-historical-measurement" />

<Accordion title="ライブ計測または過去データの計測の複製">

複製すると、既存の設定に基づく新しい計測が作成されます。設定を更新し、新しい計測として実行できます。

1. コラボレーション計測ページを開きます。
2. 計測パネル（[A](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）から計測を選択します。
3. オプションメニュー（[D](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）を開き、<strong>「複製」</strong>をクリックします。
4. 複製された<strong>「計測設定」</strong>ページで、目的に応じて設定を変更します。

</Accordion>

<div id="share-a-dashboard" />

<Accordion title="ダッシュボードの共有">

<strong>「共有」</strong>トグルをオンにすると、連携相手とダッシュボードを共有できます。**共有**がオンの場合、コラボレーション内の他のユーザーがダッシュボードとその計測結果を利用できます。

**共有**がオンの場合にコラボレーターが行える操作は、ダッシュボードに**割り当てられている**かどうかによって異なります。

* **割り当て済みのユーザーができること：**
  * ダッシュボードを開き、**内容を確認する**
  * **計測設定**を開き、**自分に割り当てられたタスクのみを編集する**

* **割り当て済みのユーザーができないこと：**
  * **共有**のオン・オフの切り替え（共有または共有解除）
  * 計測の**再実行**

* **割り当てられていないユーザー**は、ダッシュボードが共有されていても、利用範囲がさらに制限されます。たとえば、結果の概要が表示されない場合があり、再実行や共有もできません。

ダッシュボードを共有するには、次の手順に従います。

1. コラボレーション計測ページを開き、計測パネル（[A](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）から共有する<strong>「ダッシュボード」</strong>を選択します。
2. **共有**（[C](/docs/data-collaboration-platform-dcp-run-and-manage-measurement#コラボレーション計測ページ)）をオンにします。連携相手の計測ページでダッシュボードを利用できるようになります。
3. 共有を停止するには、<strong>「共有」</strong>をオフにします。共有をオフにすると、自分と適切な権限を持つユーザーのみがダッシュボードにアクセスできます。

</Accordion>

<div data-zendesk-anchors="about-the-measurement-run-modes=%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C%E3%83%A2%E3%83%BC%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KJW81RSZPK2Y1PSAF9FSMXB6=%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C%E3%83%A2%E3%83%BC%E3%83%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 live-vs-historical-measurements=%E3%83%A9%E3%82%A4%E3%83%96%E8%A8%88%E6%B8%AC%E3%81%A8%E9%81%8E%E5%8E%BB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A8%88%E6%B8%AC%E3%81%AE%E6%AF%94%E8%BC%83 h_01KJW81RSZBG5ZC8HE9WFXE34D=%E3%83%A9%E3%82%A4%E3%83%96%E8%A8%88%E6%B8%AC%E3%81%A8%E9%81%8E%E5%8E%BB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A8%88%E6%B8%AC%E3%81%AE%E6%AF%94%E8%BC%83 choose-the-measurement-you-need=%E7%9B%AE%E7%9A%84%E3%81%AB%E5%90%88%E3%81%A3%E3%81%9F%E8%A8%88%E6%B8%AC%E3%81%AE%E9%81%B8%E6%8A%9E h_01KJW81RSZQG21Z0MRHWPMD69F=%E7%9B%AE%E7%9A%84%E3%81%AB%E5%90%88%E3%81%A3%E3%81%9F%E8%A8%88%E6%B8%AC%E3%81%AE%E9%81%B8%E6%8A%9E run-a-live-measurement=%E3%83%A9%E3%82%A4%E3%83%96%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C h_01KJW81RT0Q1RWEHZP66B5141M=%E3%83%A9%E3%82%A4%E3%83%96%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C h_01KJW81RT0N37ARE5570X7MYJF=%E6%B3%A8%E6%84%8F run-a-historical-measurement=%E9%81%8E%E5%8E%BB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C h_01KJW81RT0QECMGBTRFSETA5A8=%E9%81%8E%E5%8E%BB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E8%A8%88%E6%B8%AC%E3%81%AE%E5%AE%9F%E8%A1%8C manage-measurements=%E8%A8%88%E6%B8%AC%E3%81%AE%E7%AE%A1%E7%90%86 h_01KJW81RT046RE5FVHPGEDMCC5=%E8%A8%88%E6%B8%AC%E3%81%AE%E7%AE%A1%E7%90%86 the-collaboration-measurement-page=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%83%9A%E3%83%BC%E3%82%B8 h_01KJWNTR04PRG54W0GZVGQY72X=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E3%83%9A%E3%83%BC%E3%82%B8 legend=%E5%87%A1%E4%BE%8B h_01KJWNF8NAJ9NT5T8NAVTCMZVA=%E5%87%A1%E4%BE%8B h_01KJW81RT0A148W49X0BR0V9YM=pause-or-restart-live-measurement h_01KJW81RT0GYDCZCXXV2G5EJD7=change-measurement-start-and-end-dates h_01KJW81RT054CCYMTKFN7TS1XV=rerun-a-historical-measurement h_01KJW81RT0RKQJRCTRVP36YBKV=duplicate-a-live-or-historical-measurement h_01KJW81RT0C3R95JQVPGSZ043B=share-a-dashboard" />
