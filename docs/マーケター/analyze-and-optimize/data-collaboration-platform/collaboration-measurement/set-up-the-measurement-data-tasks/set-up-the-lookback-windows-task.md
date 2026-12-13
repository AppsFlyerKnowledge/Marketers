---
title: 「ルックバック期間」タスクの設定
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
  created_at: '2025-08-18T11:38:51Z'
  edited_at: '2026-11-18T15:00:29Z'
  id: 38191154658193
  locale: ja
  section: Set up the measurement data tasks
  section_id: 38035061674769
  url: https://support.appsflyer.com/hc/ja/articles/38191154658193
---
<div id="set-lookback-windows" />

## ルックバック期間の設定

> **概要：** オンサイトとオフサイトのキャンペーンでアトリビューション期間を設定し、コンバージョンに紐付けるユーザーのエンゲージメントをどこまで遡るかを指定します。

ルックバック期間は、ユーザーのエンゲージメント（クリックまたはビュー）から、その結果発生したコンバージョンまでの、アトリビューション対象となる最大の期間です。ルックバック期間の長さは、コラボレーションごとに設定できます。 Google AdsやMeta Adsなどのメディアパートナーでは、通常、この期間の設定にそれぞれ異なるルールが適用されます。この記事では、コラボレーター、およびGoogleとMetaのルックバック期間を設定する方法を説明します。

<div id="prerequisites" />

## 前提条件

オーナー以外のコラボレーターが「ルックバック期間」タスクを設定するには、オーナーが事前にその相手にタスクを割り当てる必要があります。詳しくは、設定タスクの割り当てを参照してください。

<div id="open-the-lookback-windows-task" />

## 「ルックバック期間」タスクを開く

<strong>「計測設定」</strong>ページの「ルックバック期間」タスクでは、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-vs-off-site-campaign-measurement">オンサイトとオフサイトのキャンペーン</Anchor>のルックバック期間を設定します。

「ルックバック期間」タスクを開くには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、設定するコラボレーションを選択します。
3. コラボレーションページの下部で、<strong>「計測の設定」</strong>をクリックします。
   * リンクがグレー表示されている場合は、コラボレーションの<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-and-manage-sources">データソース</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-build-and-activate-audiences">オーディエンス</Anchor>を設定してください。
4. <strong>「計測設定」</strong>ページで、<strong>「ルックバック期間」</strong>タスクのパネルをクリックし、<strong>「ルックバック期間」</strong>ダイアログを開きます。

   <div id="note" />

   > 📘 **注意**
   >
   > パネルがグレー表示されている場合は、コラボレーションのオーナーに「ルックバック期間」タスクの割り当てを依頼してください。


<div id="set-the-collaboration-lookback-window" />

## コラボレーションのルックバック期間の設定

コラボレーションのルックバック期間を設定するには、次の手順に従います。

1. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-and-off-site-campaigns">オンサイトとオフサイトを併用するキャンペーン</Anchor>を設定する場合は、<strong>「ルックバック期間」</strong>ダイアログで<Image alt="AppsFlyer.png" src="https://files.readme.io/2536fe45ebde303e110c7b90cb3b2a95fc28672a5fa095efff485cdebbd466df-38392816916369.png" width="2.61%" /> <strong>「CMNアトリビューション」</strong>パネルを展開します。それ以外の場合は、次のステップに進みます。
2. **クリックスルー**または**ビュースルールックバック期間**のスライダーで、ポインターをドラッグして日数を選択します。
3. <strong>「保存」</strong>をクリックします。

<div id="set-the-meta-ads-lookback-window" />

## Meta Adsのルックバック期間の設定

Meta Adsでオフサイトキャンペーンを実施する場合、「ルックバック期間」タスクにMeta Ads専用の設定が表示されます。 Meta Adsであらかじめ定義された期間から、クリックスルーとビュースルーのアトリビューション期間を個別に設定できます。

1. <strong>「ルックバック期間」</strong>パネルで、<Image alt="Meta.png" src="https://files.readme.io/4023aa4c9446f22aa46063ab349fc038d974638aeefcbb3288e04663896ec788-38392832989585.png" width="3.22%" /> <strong>「Meta Ads」</strong>パネルを展開します。
2. 次の選択肢から、**クリックスルー**と**ビュースルー**のアトリビューション期間を選択します。
   * **1日**
   * **7日**
   * **28日**

<div id="google-ads-lookback-window" />

## Google Adsのルックバック期間

Google Adsでオフサイトキャンペーンを実施する場合、「ルックバック期間」タスクにGoogle Adsへのリンクが表示されます。

1. <strong>「ルックバック期間」</strong>ダイアログで、<Image alt="Google-ads.png" src="https://files.readme.io/afa0e2cd15ea4214eba625da397dccd04118b564450c59993fd0e668c31f023b-38392832994321.png" width="2.86%" /> <strong>「Google Ads」</strong>パネルまでスクロールします。
2. <strong>「矢印アイコン」</strong>をクリックし、Google Adsの該当するコンバージョンアクションの設定ページを開きます。
3. Google Adsで、必要に応じてルックバック期間の設定を更新します。

<div data-zendesk-anchors="set-lookback-windows=%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3G9Q0G79BDATM6T80T6F6TX=%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K3G9Q0G7XSM1VS4VF9VCTWD0=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 open-the-lookback-windows-task=%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%82%BF%E3%82%B9%E3%82%AF%E3%82%92%E9%96%8B%E3%81%8F h_01K3G9Q0G7FM4MMR6CVWM4ATRA=%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%82%BF%E3%82%B9%E3%82%AF%E3%82%92%E9%96%8B%E3%81%8F h_01K3G9Q0G7DQRCX9FH9Q3N17N3=%E6%B3%A8%E6%84%8F set-the-collaboration-lookback-window=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3G9Q0G7X7FY6C0H4DQYSP3F=%E3%82%B3%E3%83%A9%E3%83%9C%E3%83%AC%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A set-the-meta-ads-lookback-window=meta-ads%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3G9Q0G71ADFQ9QHBXJBTEAA=meta-ads%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A google-ads-lookback-window=google-ads%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01K3G9Q0G7HEFS65XA6YD0V6YD=google-ads%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93" />
