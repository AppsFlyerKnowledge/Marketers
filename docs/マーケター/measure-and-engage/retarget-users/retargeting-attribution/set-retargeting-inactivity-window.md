---
title: リターゲティング向けの休眠期間の設定
metadata:
  keywords:
    - Agencies
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Ad Networks
  created_at: '2020-05-31T13:56:38Z'
  edited_at: '2026-11-10T19:11:30Z'
  id: 360009305817
  locale: ja
  section: Retargeting attribution
  section_id: 6551326229265
  url: https://support.appsflyer.com/hc/ja/articles/360009305817
---
> **概要：** 休眠ユーザーをリターゲティングし、広告による純増効果を高めます。休眠期間は媒体ごとに設定します。

<div id="inactivity-period" />

## 休眠期間

広告主は、休眠ユーザーへのリターゲティングによって、アプリの再利用を促します。こうしたキャンペーンは通常、コンバージョン率が高く、高いROASにつながります。しかし、多くのリターゲティングキャンペーンでは、アクティブユーザーを除外していないため、十分な成果を得られていません。リターゲティングキャンペーンによる純増効果を高めるには、**最短休眠期間**を設定して、アクティブユーザーを計測対象から除外します。

最短休眠期間を設定すると、アクティブユーザーはリターゲティングのアトリビューション対象から除外されます。たとえば、最短休眠期間が3日の場合、過去3日間にアクティブだったユーザーはアトリビューションされません。 4日以上アプリを使用していないユーザーは、アトリビューションされます。休眠期間は、リアトリビューションとリエンゲージメントの両方に適用されます。リアトリビューションの場合、最後のアクティビティは、アンインストール前の最後のセッションです。

**休眠期間の適用ルール**

* **アトリビューションの対象：** アプリを使用していない期間が、設定された休眠期間を超えている休眠ユーザー。リターゲティングによるリエンゲージメントと再インストールがアトリビューションされます。
* **アトリビューションの対象外**：設定した最短休眠期間内にアプリを起動したアクティブユーザーは、リターゲティングキャンペーンにアトリビューションされません。

<div id="retargeting-inactivity-terminology" />

### リターゲティングの休眠期間に関する用語

| 用語 | 定義 |
| --- | --- |
| 上限値 | 30日 |
| デフォルト値 | 0（なし）  <br />媒体の**休眠期間**の機能は、デフォルトでは無効です。 |
| ユーザーアクティビティ | SDKまたはS2S経由で報告されたインストールまたはセッション。 |
| 移行済みデバイス | 移行日時が、最後のアクティビティ日時になります。 |

<div id="scenarios" />

## シナリオ

以下のリターゲティングのシナリオでは、媒体ごとに休眠期間を設定しています。

<div id="reattribution" />

<Accordion title="リアトリビューション">

ユーザーの行動は、以下の図のとおりです。ユーザーは次のように行動します。

* アプリをアンインストールし、利用を停止します。
* 媒体が実施するリターゲティングキャンペーンに接触します。
* アプリを再インストールします。

<Image align="center" alt="re-attribution_1_en-us.png" src="https://files.readme.io/7d9fa957758b19a7bd61a9f92428118009f0380d703e1641a15f0e531ce08a8a-10298371408017.png" />

| シナリオ | 設定した休眠期間 | ユーザーがアプリを使用していない期間 | 結果 |
| --- | --- | --- | --- |
| A | 7日 | 8日。<br /><br />**ユーザーはアプリを使用しておらず**、その期間は設定した休眠期間を超えていました。 | <ul><li>**リアトリビューション**（リターゲティング経由の再インストール）</li><li>リターゲティング媒体Aにアトリビューションされます。</li></ul> |
| B | 14日 | 5日<br /><br />ユーザーはアクティブでした。 | <ul><li>**オーガニックの再インストール**</li><li>**非オーガニックの再インストール：** ユーザーがUA媒体に接触していた場合。</li><li>休眠期間の条件を満たさないため、リターゲティング媒体Aにはアトリビューションされません。</li></ul> |

</Accordion>

<div id="reengagement" />

<Accordion title="リエンゲージメント">

ユーザーの行動は、以下の図のとおりです。ユーザーは次のように行動します。

* アプリをインストールします。
* 数日間、アプリを使用しません。
* その後、リターゲティングキャンペーンに接触します。このキャンペーンは媒体が実施しており、ユーザーは接触後にアプリを起動します。

<Image align="center" alt="Re-engagement_scenarios_en-us.png" src="https://files.readme.io/dd527f12caa8b197fe0d1145ff0175a92d48ab4e7e4851e15f56faa617fe9e2e-10124778806929.png" />

| シナリオ | 媒体Aで設定した休眠期間 | ユーザーがアプリを使用していない期間 | 結果 |
| --- | --- | --- | --- |
| A | 7日 | 8日<br /><br />**ユーザーはアプリを使用しておらず**、その期間は設定した休眠期間を超えていました。 | <ul><li>媒体Aにアトリビューションされる**リエンゲージメント**</li></ul> |
| B | 7日 | 4日<br /><br />設定した休眠期間内に、**ユーザーはアプリを使用していました**。 | <ul><li>**通常のセッション**</li><li>リターゲティング媒体Aにはアトリビューションされません。</li></ul> |

</Accordion>

<div id="partner-setup" />

## パートナーの設定

<div id="zd-srn" />

<Accordion title="SRN">

休眠期間に対応したSRNでは、［連携］タブでこの機能を設定できます。

**リターゲティングに対応したセルフレポーティングネットワーク（SRN）で、休眠期間を設定する手順：**

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
2. 対象のSRNを選択します。
3. <strong>［連携］</strong>タブを開き、下にスクロールします。休眠期間による計測の除外を有効にするには、<strong>［リターゲティングCVの計測対象からアクティブユーザーを除外］</strong>をオンにします。
4. <strong>［休眠期間］</strong>を設定します。 （1～30日）
5. <strong>［連携を保存］</strong>をクリックします。

<Image align="center" alt="Inactivity_window_SRN.png" src="https://files.readme.io/a3a6dfb2270790a28b71581264c924ba1e4146d4975f64d3cee43a9e0ff3f172-36539146170897.png" />

</Accordion>

<div id="nonsrn-click-ad-networks" />

<Accordion title="非SRN（クリック型アドネットワーク）">

**リターゲティングに対応した非SRNで、休眠期間を設定する手順：**

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
2. 対象のアドネットワークを選択します。
3. <strong>［計測リンク］</strong>タブを開き、下にスクロールします。休眠期間による計測の除外を有効にするには、<strong>［リターゲティングCVの計測対象からアクティブユーザーを除外］</strong>をオンにします。
4. <strong>［休眠期間］</strong>を設定します。 （1～30日）  
   計測リンクに**休眠期間**のパラメータ`af_inactivity_window`が追加されます。例："&af\_inactivity\_window=7d"。この機能を無効にすると、計測リンクにこのパラメータは含まれません。

<Image align="center" alt="" src="https://files.readme.io/cec66a07874832ecd93d26a7275b81cd4cae2842b34d04c93427bb6344edd651-36538331525521.png" />

</Accordion>

<div id="agencies" />

<Accordion title="代理店">

#### SRN

代理店（広告主から権限が付与されている場合）

**休眠期間の設定を開く手順：**

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
2. 対象のSRNを選択します。
3. <strong>［連携］</strong>タブで、以下の表に従って設定します。

| SRN | 代理店 |
| --- | --- |
| DoubleClick | <ul><li>リターゲティングの有効化／無効化が可能</li><li>休眠期間の設定が可能</li></ul> |
| Google Ads | <ul><li>リターゲティングの有効化／無効化は不可</li><li>権限が付与されている場合は、代理店で休眠期間を設定可能</li></ul> |
| Meta ads / X Ads / Snapchat | リターゲティングと**休眠期間**の設定にはアクセス不可 |

<div id="non-srn" />

#### 非SRN

パートナー（リターゲティングに対応している場合）

**リターゲティングに対応した非SRNで、休眠期間を設定する手順：**

1. AppsFlyerのサイドメニューから、**［連携］** > **［パートナー連携］** > <strong>［有効な連携］</strong>を選択します。
2. 非SRNのアドネットワークを選択し、<strong>［計測リンク］</strong>タブを開きます。

</Accordion>

<div id="traits-and-limitations" />

## 機能の特徴と制限事項

| 項目 | 補足 |
| --- | --- |
| リンクのテスト | 登録済みのテストデバイスを使用する場合は、テスト用リンクから`af_inactivity_window`パラメータを必ず削除してください。削除しないと、インストールがテスト用リンクにアトリビューションされず、誤って*オーガニック*として扱われる場合があります。 |

<div data-zendesk-anchors="inactivity-period=%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93 h_01H9JS3QKW5S7VP9YW05CB6STR=%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93 retargeting-inactivity-terminology=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%94%A8%E8%AA%9E h_01H9JS3QKXMBS95RG06A9JXGT0=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%AE%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E7%94%A8%E8%AA%9E scenarios=%E3%82%B7%E3%83%8A%E3%83%AA%E3%82%AA h_01H9JS3QKXWDX8Y58GX1G5HNYY=%E3%82%B7%E3%83%8A%E3%83%AA%E3%82%AA h_01H9JS3QKXN0E0MGD35173C9FR=reattribution h_01H9JS3QKXNS77EFYBZP94YQMT=reengagement partner-setup=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01H9JS3QKXGNFM8499G52458B2=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A srn=zd-srn h_01H9JS3QKXCAHG91VS6VSVJTTT=zd-srn h_01H9JS3QKX8R8AXHQWKX7FR9GZ=nonsrn-click-ad-networks h_01H9JS3QKXSDXA5Z7TWN2A7S5K=agencies srn::bd853114=srn h_01H9JS3QKX88HQYJ5881W7VXF2=srn nonsrn=%E9%9D%9Esrn h_01H9JS3QKXRJ8W9H89JBVSZ3R3=%E9%9D%9Esrn traits-and-limitations=%E6%A9%9F%E8%83%BD%E3%81%AE%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01J6S6HS0H0M6GQ81WGZ3XT0P9=%E6%A9%9F%E8%83%BD%E3%81%AE%E7%89%B9%E5%BE%B4%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
