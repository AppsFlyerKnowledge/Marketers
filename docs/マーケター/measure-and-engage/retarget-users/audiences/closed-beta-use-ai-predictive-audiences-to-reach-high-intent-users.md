---
title: ［Closed beta機能］AIを活用したPredictive Audiencesで購入意向の高いユーザーにアプローチ
metadata:
  keywords:
    - Premium
    - Beta
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2026-04-15T09:20:36Z'
  edited_at: '2026-11-18T18:31:06Z'
  id: 45762246838801
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/45762246838801
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** Predictive Audiencesは、購入などの重要なアクションを起こす可能性の高いユーザーをAIで予測し、オーディエンスを作成します。購入意向の高いユーザーにアプローチし、無駄な広告費を抑えながらキャンペーンの効果を最大化できます。

<Embed title="［Closed beta機能］AIを活用したPredictive Audiencesで購入意向の高いユーザーにアプローチ" typeOfEmbed="youtube" url="https://www.youtube.com/embed/LuEJrfARo5g" providerUrl="https://www.youtube.com" />

<div id="about-predictive-audiences" />

## Predictive Audiencesについて

AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiences</Anchor>の一部であるPredictive Audiencesでは、AIを活用し、重要なアクションを起こす可能性の高いユーザーのオーディエンスを作成できます。今後7日以内に購入する可能性の高いユーザーを予測し、そのユーザーにキャンペーンを集中させることで、効率を高められます。

予測確率の範囲を調整すると、購入意向の高いユーザーに絞り込むことも、対象を広げてリーチを拡大することもできます。作成したオーディエンスをパートナーに接続して、配信に活用します。作成後は日次で更新され、接続したパートナーに自動で継続的に送信されます。

<div id="create-a-predictive-audience" />

## 予測オーディエンスの作成

<div id="warning" />

### 前提条件

Predictive Audiencesを使い始めるには、以下の手順に従ってください。

* **前提条件：** AppsFlyer <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiences</Anchor>の契約。 Predictive Audiencesは現在Beta機能で、アカウントごとに有効化されます。利用を希望する場合は、担当のカスタマーサクセスマネージャー（CSM）にお問い合わせください。

<div id="step-1-define-the-goal" />

<Accordion title="ステップ1 ｜ 目標の定義">

このステップでは、アプリ、対象イベント、予測目標を選択し、Predictive Audiencesで何を予測するかを定義します。

**目標を定義するには：**

1. AppsFlyerのサイドメニューで［**Engage > Audiences**］をクリックし、Audiencesを開きます。
2. ［**Audiences**］で［**新しい予測オーディエンス**］をクリックします。
3. オーディエンス名を入力します。

   <Image align="center" alt="Define goal (values entered).png" src="https://files.readme.io/9dd260c4552be231e2f313db451d92501b6090664e6f7010c660357f9af71efb-45796747476497.png" width="1666px" />
4. アプリを選択します。
5. 対象イベントを選択します。
6. 予測目標として［**購入する可能性が高い**］を選択します。
7. ［**続行**］をクリックします。

</Accordion>

<div id="step-2-set-the-probability-range" />

<Accordion title="ステップ2 ｜ 予測確率の範囲の設定">

このステップでは、予測確率の範囲を設定し、精度とリーチのバランスを調整します。下限を高くすると、購入意向の高いユーザーに絞った小規模なオーディエンスになります。下限を低くすると、高いパフォーマンスを維持しながらリーチを拡大できます。

おすすめのプリセットを選択するか、グラフのマーカーをドラッグして範囲を調整できます。調整すると推定オーディエンスサイズがリアルタイムで更新され、規模とコンバージョンの見込みのバランスを確認できます。

**予測確率の範囲を設定するには：**

1. プリセット（［**購入意向を重視**］、［**バランス重視**］、［**リーチを最大化**］）を選択し、既定の範囲を設定します。［**バランス重視**］の選択を推奨します。

**または**

2. 範囲を独自に調整する場合は、グラフ上の下限と上限のマーカーをドラッグします。

   <Image align="center" alt="Set probability range Correct version.png" src="https://files.readme.io/8dd9b6368d86e5641e99e7fe66e137b1137adf8fdf7760d597826f7c2d5be745-45796825322385.png" width="1898px" />

   選択内容に応じて、［**推定オーディエンスサイズ**］がリアルタイムで更新されます。

<div id="compare-audiences-optional" />

#### オーディエンスの比較（任意）：

オーディエンスの比較は、予測オーディエンスと1つ以上の既存オーディエンスを比較できる任意の機能です。広告費用対効果（ROAS）やコンバージョン率など、主要業績評価指標（KPI）を基にパフォーマンスを比較できます。比較対象には任意のオーディエンスを選択できます。ただし、現在パフォーマンスデータを利用できるのは、Facebook、TikTok、Google、Snapに接続したキャンペーンのみです。

</Accordion>

<div id="step-3-connect-to-partners" />

<Accordion title="ステップ3 ｜ パートナーへの接続">

このステップでは、予測オーディエンスをパートナーに接続し、作成時に有効化してアップロードできるようにします。

**パートナーに接続してオーディエンスを有効化するには：**

1. 既存のパートナー接続を選択するか、新しい接続を追加します。

   <Image align="center" alt="Connect to partners.png" src="https://files.readme.io/3fd67bfe6d3fd760ad1569c8e0b360432f7874d152804cbef9a4925189837e0c-45796884976401.png" width="1633px" />
2. 右側の［**概要**］で選択内容を確認します。
3. ［**接続して完了**］をクリックします。

最初の予測オーディエンスは24時間以内に準備が整い、パートナー側で自動的に有効化されます。

作成した新しい予測オーディエンスは、［**Audiences**］の表に表示されます。

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| 提供状況 | アカウントごとに有効化するBeta機能で、明示的なオプトインが必要です。現在はEコマースアプリのみで利用できます。 |
| 予測対象期間 | 7日以内に購入する確率を予測します。 |
| オーディエンスごとにアプリは1つ | 複数のアプリを含む予測オーディエンスには対応していません。 |
| 選択条件とデータの制限 | 選択メニューに表示されるのは、必要なデータ量などの条件を満たすアプリとイベントのみです（例：直近30日間のアクティブユーザーが1,000人以上）。 |
| データの保護 | AIを活用したAudiencesの機能を提供するために、オーディエンスデータが処理される場合があります。アカウントのデータが共有されることはなく、内部モデルと予測の改善にのみ使用されます。 |
| 日次更新 | オーディエンスは日次で更新され、パートナーにアップロードされます。 |

<div data-zendesk-anchors="about-predictive-audiences=predictive-audiences%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KP871KNVB69BFATSZYVK9SMM=predictive-audiences%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 create-a-predictive-audience=%E4%BA%88%E6%B8%AC%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 h_01KP871KNVC3W8WNA9XVCFYCMA=%E4%BA%88%E6%B8%AC%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90 prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01KP871KNVHD2VK8BQMGQ42QX0=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01KP8835A2Z5QRHGJKR7BH6H1W=step-1-define-the-goal h_01KP8835A2746F64JRHCF9CVF2=step-2-set-the-probability-range compare-audiences-optional=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E6%AF%94%E8%BC%83%E4%BB%BB%E6%84%8F h_01KPJJH00TMZ2NQKPDN07RW1B1=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E6%AF%94%E8%BC%83%E4%BB%BB%E6%84%8F h_01KP8835A203NTEVCS3VPQDB0D=step-3-connect-to-partners traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KP871KNVWVAQMXYXNT6Q0D0P=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
