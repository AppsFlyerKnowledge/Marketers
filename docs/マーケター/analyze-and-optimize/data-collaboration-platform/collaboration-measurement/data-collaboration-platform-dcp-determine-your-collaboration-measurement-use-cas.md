---
title: データコラボレーションプラットフォーム（DCP） ｜ コラボレーション計測のユースケースの特定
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
  created_at: '2025-02-25T15:52:06Z'
  edited_at: '2026-11-18T15:01:38Z'
  id: 32964487756561
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/32964487756561
---
> **概要：** 自社に該当するコラボレーションのシナリオを特定し、提供するデータ、準備の担当者、送信形式を確認します。

<div id="overview" />

## 概要

DCPは、オンサイトとオフサイトのさまざまなユースケースに対応しています。ユースケースごとに必要な設定が異なり、各データソースの準備を担当するコラボレーターと、データを用意する形式を指定します。

この記事では、コマースメディアネットワーク（CMN）と広告主（ブランド）が、自社に該当するユースケースを特定する方法を説明します。該当するユースケースが決まったら、コラボレーションのオーナーが、必要な準備・設定タスクを各コラボレーターに割り当てられます。タスクの割り当てについては、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-configure-collaboration-measurement#configuration-task-assignment">設定タスクの割り当て</Anchor>を参照してください。

ユースケースの特定には、以下の判断フローを使用します。条件に沿って選択肢を辿ることで、ユースケースを特定し、対応する準備手順を確認できます。

<div id="how-does-the-decision-tree-help" />

## 判断フローで確認できること

構成によって、一方のコラボレーターがコンバージョンとキャンペーンのタスクの準備・設定を担当し、もう一方がエンゲージメントやメディアパートナーのタスクを担当する場合があります。判断フローでは、コラボレーションのオーナーが各タスクをどちらのコラボレーターに割り当てるかを判断でき、対応する手順へのリンクも確認できます。

<div id="which-decision-tree-do-i-need-on-site-or-off-site" />

### オンサイトとオフサイトのどちらの判断フローを使用するか

オンサイトキャンペーン用とオフサイトキャンペーン用の、2つの判断フローがあります。どちらを使用するかは、**広告が配信される場所**と、**コンバージョンが発生する場所**に基づいて判断します。

* 広告が自社の運営環境の外にある外部広告プラットフォーム（Facebook、Googleなど）に表示される場合は、[オフサイトキャンペーンの判断フロー](#オフサイトキャンペーンの判断フロー)を使用します。
* 広告が自社環境内で配信され、コンバージョンも自社のプラットフォームで発生する場合は、[オンサイトキャンペーンの判断フロー](#オンサイトキャンペーンの判断フロー)を使用します。

<div id="the-on-site-campaign-decision-tree" />

## オンサイトキャンペーンの判断フロー

オンサイトキャンペーンでは、CMNまたは広告主が所有・運営するプラットフォームでコンバージョンが発生します。そのため、オンサイトの判断フローでは、まずコンバージョンがCMNと広告主のどちらのプラットフォームで発生するかを確認します。

最初の質問に該当する選択肢を選び、その後も自社の条件に合う分岐を展開してください。

<div id="on-which-platform-does-the-conversion-take-place" />

#### **コンバージョンが発生するプラットフォームはどちらですか？**

<div id="the-conversions-take-place-on-the-cmn-platform" />

<Accordion title="CMNのプラットフォームでコンバージョンが発生する">

<div id="the-cmn-platform-is-an-app" />

<Accordion title="CMNのプラットフォームがアプリの場合">

CMNのプラットフォームがアプリの場合は、データの種類ごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オンサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| エンゲージメント | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-engagement-source-scheme">エンゲージメントソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-engagement-inapp-events">エンゲージメント用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor></li></ul> |

</Accordion>

**または**

<div id="the-cmn-platform-is-a-website" />

<Accordion title="CMNのプラットフォームがWebサイトの場合">

CMNのプラットフォームがWebサイトの場合は、データの種類ごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オンサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| エンゲージメント | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-engagement-source-scheme">エンゲージメントソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor></li></ul> |

</Accordion>

</Accordion>

**または**

<div id="the-conversions-take-place-on-the-advertiser-platform" />

<Accordion title="広告主のプラットフォームでコンバージョンが発生する">

<div id="the-advertiser-platform-is-an-app" />

<Accordion title="広告主のプラットフォームがアプリの場合">

広告主のプラットフォームがアプリの場合は、データの種類ごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オンサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| エンゲージメント | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-engagement-source-scheme">エンゲージメントソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-engagement-inapp-events">エンゲージメント用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor></li></ul> |

</Accordion>

**または**

<div id="the-advertiser-platform-is-a-website" />

<Accordion title="広告主のプラットフォームがWebサイトの場合">

広告主のプラットフォームがWebサイトの場合は、データの種類ごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オンサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| エンゲージメント | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-engagement-source-scheme">エンゲージメントソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor></li></ul> |

</Accordion>

</Accordion>

<div id="the-off-site-campaign-decision-tree" />

## オフサイトキャンペーンの判断フロー

オフサイトキャンペーンでは、FacebookやGoogleなどの外部広告プラットフォームに広告が表示されます。そのため、オフサイトの判断フローでは、まず外部広告プラットフォームのCMNと広告主のどちらのアカウントで広告を配信するかを確認します。

最初の質問に該当する選択肢を選び、その後も自社の条件に合う分岐を展開してください。

<div id="which-account-on-the-external-platform-displays-the-ad" />

#### **外部プラットフォームのどちらのアカウントで広告を配信しますか？**

<div id="the-cmn-external-platform-account" />

<Accordion title="CMNの外部プラットフォームアカウントで広告を配信する">

<div id="the-conversions-take-place-on-the-cmn-platform::e7b94fc0" />

<Accordion title="CMNのプラットフォームでコンバージョンが発生する">

<Accordion title="CMNのプラットフォームがアプリの場合">

CMNのプラットフォームがアプリの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

**または**

<Accordion title="CMNのプラットフォームがWebサイトの場合">

CMNのプラットフォームがWebサイトの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース（カスタム）</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

</Accordion>

**または**

<div id="the-conversions-take-place-on-the-advertiser-platform::aa9e89bf" />

<Accordion title="広告主のプラットフォームでコンバージョンが発生する">

<Accordion title="広告主のプラットフォームがアプリの場合">

広告主のプラットフォームがアプリの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

**または**

<Accordion title="広告主のプラットフォームがWebサイトの場合">

広告主のプラットフォームがWebサイトの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース（カスタム）</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

</Accordion>

</Accordion>

**または**

<div id="the-advertisers-external-platform-account" />

<Accordion title="広告主の外部プラットフォームアカウントで広告を配信する">

<div id="the-conversions-take-place-on-the-cmn-platform::7b0781d3" />

<Accordion title="CMNのプラットフォームでコンバージョンが発生する">

<div id="the-cmn-platform-is-an-app::76ead17" />

<div id="the-cmn-platform-is-an-app::413a6003" />

<Accordion title="CMNのプラットフォームがアプリの場合">

CMNのプラットフォームがアプリの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN / 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

**または**

<div id="the-cmn-platform-is-a-website::5144f168" />

<div id="the-cmn-platform-is-a-website::95667666" />

<Accordion title="CMNのプラットフォームがWebサイトの場合">

CMNのプラットフォームがWebサイトの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース（カスタム）</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | CMN | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

</Accordion>

**または**

<div id="the-conversions-take-place-on-the-advertiser-platform::51470bc6" />

<Accordion title="広告主のプラットフォームでコンバージョンが発生する">

<div id="the-advertiser-platform-is-an-app::d36436f5" />

<div id="h_01K3BAV1SP7RWP7K9TM7Y6MJVX" />

<Accordion title="広告主のプラットフォームがアプリの場合">

広告主のプラットフォームがアプリの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#prepare-conversion-inapp-events">コンバージョン用アプリ内イベント</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

**または**

<div id="the-advertiser-platform-is-a-website::b70163fb" />

<div id="the-advertiser-platform-is-a-website::8cb255ef" />

<Accordion title="広告主のプラットフォームがWebサイトの場合">

広告主のプラットフォームがWebサイトの場合は、タスクごとに以下の手順に従ってください。

| タスク | 準備・設定の担当者 | 準備手順 | 設定手順 |
| --- | --- | --- | --- |
| コンバージョン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#the-conversion-source-scheme">コンバージョンソース（カスタム）</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task#オンサイトキャンペーンのコンバージョン設定">オフサイトの「コンバージョン」タスクの設定</Anchor></li></ul> |
| キャンペーン | 広告主 | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement#キャンペーンマッピングソースの準備">キャンペーンマッピングソース</Anchor></li></ul> | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor></li></ul> |
| メディアパートナー | 広告主 | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor></li></ul> |
| ルックバック期間 | CMN | 該当なし | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">ルックバック期間の設定</Anchor></li></ul> |

</Accordion>

</Accordion>

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01JSKXR18RP691PT3Y5JGAJKF8=%E6%A6%82%E8%A6%81 how-does-the-decision-tree-help=%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC%E3%81%A7%E7%A2%BA%E8%AA%8D%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%93%E3%81%A8 h_01K3JR6NJ906S2HZC7YRWWFT2P=%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC%E3%81%A7%E7%A2%BA%E8%AA%8D%E3%81%A7%E3%81%8D%E3%82%8B%E3%81%93%E3%81%A8 which-decision-tree-do-i-need-onsite-or-offsite=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%81%A9%E3%81%A1%E3%82%89%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%81%8B h_01K3JR7AZFWJMTBZGAKYS4BFJS=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%81%A9%E3%81%A1%E3%82%89%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B%E3%81%8B the-onsite-use-case-decision-tree=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC h_01JSKXR18R4A4WFPTQVB1DVV5Y=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC on-which-platform-does-the-conversion-take-place=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%8C%E7%99%BA%E7%94%9F%E3%81%99%E3%82%8B%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AF%E3%81%A9%E3%81%A1%E3%82%89%E3%81%A7%E3%81%99%E3%81%8B h_01JSM17ZMGCF1FWQPM7T04C0MM=%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%81%8C%E7%99%BA%E7%94%9F%E3%81%99%E3%82%8B%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AF%E3%81%A9%E3%81%A1%E3%82%89%E3%81%A7%E3%81%99%E3%81%8B h_01JSKXR18RTDSJ6W40D5JVFSS5=the-conversions-take-place-on-the-cmn-platform h_01JSKXR18R9A9MCZ7TPJHXWMBC=the-cmn-platform-is-an-app h_01JSKXR18RWSJTR5AKDBRGP0QS=the-cmn-platform-is-a-website h_01JSKXR18R083C5FY5FTESJDAZ=the-conversions-take-place-on-the-advertiser-platform h_01JSKXR18RH3SCQJRJA7QBVS6Y=the-advertiser-platform-is-an-app h_01JSKXR18R3N816VYJ4910VYGA=the-advertiser-platform-is-a-website the-offsite-use-case-decision-tree=%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC h_01JSKXR18R38YJZ2S410J4EH43=%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E6%96%AD%E3%83%95%E3%83%AD%E3%83%BC which-account-on-the-external-platform-displays-the-ad=%E5%A4%96%E9%83%A8%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E3%81%A9%E3%81%A1%E3%82%89%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A7%E5%BA%83%E5%91%8A%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%97%E3%81%BE%E3%81%99%E3%81%8B h_01JSM18A2R9015RWB05BE0YK7Q=%E5%A4%96%E9%83%A8%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E3%81%A9%E3%81%A1%E3%82%89%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A7%E5%BA%83%E5%91%8A%E3%82%92%E9%85%8D%E4%BF%A1%E3%81%97%E3%81%BE%E3%81%99%E3%81%8B h_01JSKXR18R4EKMWCYKFTBAEPH9=the-cmn-external-platform-account h_01JSKXR18RCKD3E841EQ2RC03B=the-conversions-take-place-on-the-cmn-platform::e7b94fc0 h_01JSKXR18R5115TP1BYE07TJ7V=the-cmn-platform-is-an-app::76ead17 h_01JSKXR18RCBGH6F8SNSRN2CJG=the-cmn-platform-is-a-website::5144f168 h_01JSKXR18RGQX77NM72G4WAC08=the-conversions-take-place-on-the-advertiser-platform::aa9e89bf h_01JSKXR18R61CTQ0VMRKD184VE=the-advertiser-platform-is-an-app::d36436f5 h_01JSKXR18RSQC7MCYZ5JE2VP3B=the-advertiser-platform-is-a-website::b70163fb h_01JSKXR18SYFX87XBSBNPJXAFA=the-advertisers-external-platform-account h_01JSKXR18S6TQMNW6PD65G67AQ=the-conversions-take-place-on-the-cmn-platform::7b0781d3 h_01JSKXR18SCDQXAN5NFQ1W17K2=the-cmn-platform-is-an-app::413a6003 h_01JSKXR18SDCDQX4SJ24ADZA18=the-cmn-platform-is-a-website::95667666 h_01JSKXR18S123PXD3FN2N11GCN=the-conversions-take-place-on-the-advertiser-platform::51470bc6 h_01JSKXR18STJV3GGW83123W7XC=the-advertiser-platform-is-a-website::8cb255ef" />
