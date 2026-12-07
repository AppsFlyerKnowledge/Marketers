---
title: データコラボレーションプラットフォーム（DCP） ｜ コラボレーション計測の設定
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
  created_at: '2025-01-27T09:58:46Z'
  edited_at: '2026-11-18T15:01:35Z'
  id: 32147174933905
  locale: ja
  section: Collaboration measurement
  section_id: 38034865098641
  url: https://support.appsflyer.com/hc/ja/articles/32147174933905
---
**概要：** コンバージョン、エンゲージメント、キャンペーンマッピングのデータを使用し、SKU単位のアトリビューションを実行するためのDCPの設定方法を説明します。

<div id="overview" />

## 概要

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-prepare-collaboration-measurement">コンバージョン、エンゲージメント、キャンペーンマッピングのデータを準備</Anchor>したら、DCPで次の設定を行い、計測とアトリビューションに使用します。

1. [**キャンペーンの種類の指定**](#キャンペーンの種類の選択オンサイトオフサイトまたは両方)：オンサイト、オフサイト、または両方の併用を選択します。この選択により、DCPでのデータ処理方法と必要な設定タスクが決まります。
2. [**タスクの割り当て**](#設定タスクの割り当て)：オーナーが、関連データにアクセスできるコラボレーターに各設定タスクを割り当てます。
3. [**タスクの設定**](#オンサイトとオフサイトのキャンペーン計測の設定)：コラボレーターがコンバージョン、エンゲージメント、キャンペーンマッピングを設定します。オンサイトとオフサイトのキャンペーンを設定し、すべてのデータを接続・マッピングして、アトリビューションに使用できる状態にします。
4. <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-run-and-manage-measurement">**計測の実行と管理**</Anchor>：ライブ計測や過去データの計測を実行し、複製、再実行、対象範囲の変更を行います。

<div id="start-the-measurement-setup" />

## 計測設定の開始

計測の設定を開始するには、次の手順に従います。

1. AppsFlyerのサイドメニューで、**連携** > **Data Clean Room**を開きます。
2. <strong>「データコラボレーションプラットフォーム」</strong>ページで、設定するコラボレーションを選択します。
3. コラボレーションページで、次の**いずれか**の操作を行います。
   * コラボレーションで初めて計測を設定する場合は、<strong>「計測の設定」</strong>をクリックします。<strong>「計測を作成」</strong>ページが表示されます。
   * コラボレーションに設定済みの計測がある場合は、計測の選択パネルにあるプラス記号をクリックします。<strong>「計測を作成」</strong>ページが表示されます。

<Image align="center" alt="start-measurement.png" src="https://files.readme.io/c87bae214a48e807c085d192fd1b2132559a23a0954ea4fedae57b8d18372cae-44433074460305.png" />

<div id="select-campaign-type-on-site-off-site-or-both" />

## キャンペーンの種類の選択：オンサイト、オフサイト、または両方

オンサイトとオフサイトでは、エンゲージメントの発生場所とアトリビューションの処理方法が異なるため、コラボレーションのオーナーは、コラボレーション計測の設定前にキャンペーンの種類を指定する必要があります。詳しくは、 <Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-vs-off-site-campaign-measurement">オンサイトとオフサイトのキャンペーン計測の違い</Anchor>を参照してください。

キャンペーンの種類を選択するには、次の手順に従います。

1. [計測の設定を開始](#計測設定の開始)します。
2. <strong>「計測を作成」</strong>ページで、次の項目から選択します。  <Image alt="on-site icon.png" src="https://files.readme.io/c9ff0bb1e2c31527ee38a9403a6180e3ecd4c3ad105935fb59ed14c2474f6039-32148924980113.png" width="3.27%" /> **オンサイト、 <Image alt="off-site icon.png" src="https://files.readme.io/6de5841985237de221c74d427ad06f719572000aafe8077c7cef64e53ee8caf5-32156666763921.png" width="3.3%" />オフサイト**、または両方。次の**いずれか**に進みます。
   * [オンサイトキャンペーンの設定](#オンサイトとオフサイトのキャンペーン計測の設定)
   * [オフサイトキャンペーンの設定](#configure-offsite-campaign-measurement)
   * [オンサイトとオフサイトを併用するキャンペーンの設定](#configure-combined-onsite-and-offsite-campaign-measurement)

<div id="assign-configuration-task" />

## 設定タスクの割り当て

計測設定ページには、コンバージョン、エンゲージメント、キャンペーンマッピング、メディアパートナー、ルックバック期間という5つの主要な設定タスクがあります。

DCPアカウントのオーナーは、データのプライバシーを守り、責任分担に合わせてコラボレーターにタスクを割り当てられます。たとえば、一方がエンゲージメントデータを担当し、もう一方がコンバージョンを担当できます。コラボレーターがアクセスできるのは、割り当てられたタスクのみです。

<div id="assign-a-configuration-task-to-a-collaborator" />

<Accordion title="コラボレーターへの設定タスクの割り当て">

上記のタスクを割り当てるには、次の手順に従います。

1. [計測設定を開きます](#計測設定の開始)。
2. 上記の4つのタスクそれぞれについて、<strong>「担当者」</strong>リストから担当するコラボレーターを選択します。
   * **「コンバージョン」タスク：** コンバージョンが発生するプラットフォームを所有するコラボレーターに割り当てます。
   * **「キャンペーン」タスク：** コンバージョンが発生するプラットフォームを所有するコラボレーターに割り当てます。
   * **「エンゲージメント」タスク：** ユーザーのエンゲージメントが発生する環境を所有するコラボレーターに割り当てます。
   * **「メディアパートナー」タスク：** オフサイトキャンペーンで使用するメディアパートナーのアカウントを所有するコラボレーターに割り当てます。
   * **「ルックバック期間」タスク**：コラボレーションのオーナーに自動的に割り当てられます。必要に応じて、もう一方のコラボレーターに割り当てることもできます。

</Accordion>

<div id="remove-the-configuration-task-assignment-from-a-collaborator" />

<Accordion title="コラボレーターへの設定タスクの割り当ての解除">

コラボレーターへの設定タスクの割り当てを解除する必要がある場合もあります。コラボレーションのオーナーが割り当てを解除すると、次のことが起こります。

* そのコラボレーターは、割り当てを解除されたタスクに直ちにアクセスできなくなります。
* そのタスクでコラボレーターが行った設定は、すべて破棄されます。
* コラボレーション計測が停止します。

設定タスクの割り当てを解除するには、次の手順に従います。

1. コラボレーション計測を開きます。計測設定を開くを参照してください。
2. 該当する設定ステップの<strong>「担当者」</strong>リストから、割り当て済みのコラボレーターを削除します。

</Accordion>

<div id="configure-on-site-and-off-site-campaign-measurement" />

## オンサイトとオフサイトのキャンペーン計測の設定

計測設定で、キャンペーン計測を設定します。オンサイト、オフサイト、または両方を併用するかに応じて、以下の手順に従ってください。

<div id="configure-onsite-campaign-measurement::4f9b35af" />

<Accordion title="オンサイトキャンペーン計測の設定">

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-campaigns">オンサイトキャンペーン</Anchor>を設定するには、次の手順に従います。

1. [計測の設定を開始](#計測設定の開始)します。
2. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor>
3. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task">「コンバージョン」タスクの設定</Anchor>
4. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor>
5. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor>

</Accordion>

<div id="configure-offsite-campaign-measurement" />

<Accordion title="オフサイトキャンペーン計測の設定">

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#off-site-campaigns">オフサイトキャンペーン</Anchor>を設定するには、次の手順に従います。

1. [計測の設定を開始](#計測設定の開始)します。
2. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor>
3. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task">「コンバージョン」タスクの設定</Anchor>
4. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor>
5. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor>

</Accordion>

<div id="configure-combined-onsite-and-offsite-campaign-measurement" />

<Accordion title="オンサイトとオフサイトを併用するキャンペーン計測の設定">

<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-collaboration-measurement-overview#on-site-and-off-site-campaigns">オンサイトとオフサイトを併用するキャンペーン</Anchor>を設定するには、次の手順に従います。

1. [計測の設定を開始](#計測設定の開始)します。
2. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-campaigns-task">「キャンペーン」タスクの設定</Anchor>
3. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-conversions-task">「コンバージョン」タスクの設定</Anchor>
4. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-engagements-task">「エンゲージメント」タスクの設定</Anchor>
5. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-media-partners-task">「メディアパートナー」タスクの設定</Anchor>
6. <Anchor target="_blank" href="/marketers/ja/docs/set-up-the-lookback-windows-task">「ルックバック期間」タスクの設定</Anchor>

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01K3EHANCCZ703MMMM5PTEF68B=%E6%A6%82%E8%A6%81 open-measurement-settings=%E8%A8%88%E6%B8%AC%E8%A8%AD%E5%AE%9A%E3%81%AE%E9%96%8B%E5%A7%8B h_01JJKK3CQ8F9Q7VM7MM9AFKNN5=%E8%A8%88%E6%B8%AC%E8%A8%AD%E5%AE%9A%E3%81%AE%E9%96%8B%E5%A7%8B select-campaign-type-onsite-offsite-or-both=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E7%A8%AE%E9%A1%9E%E3%81%AE%E9%81%B8%E6%8A%9E%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%BE%E3%81%9F%E3%81%AF%E4%B8%A1%E6%96%B9 h_01K3EHANCCW8PQ8NWC6ZHWCMGT=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E7%A8%AE%E9%A1%9E%E3%81%AE%E9%81%B8%E6%8A%9E%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%BE%E3%81%9F%E3%81%AF%E4%B8%A1%E6%96%B9 assign-configuration-task=%E8%A8%AD%E5%AE%9A%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%AE%E5%89%B2%E3%82%8A%E5%BD%93%E3%81%A6 h_01K3EHANCCW97TV88ECVMQKF2N=%E8%A8%AD%E5%AE%9A%E3%82%BF%E3%82%B9%E3%82%AF%E3%81%AE%E5%89%B2%E3%82%8A%E5%BD%93%E3%81%A6 h_01K3EHANCD71R47V88DR61CTMV=assign-a-configuration-task-to-a-collaborator h_01K3EHANCDF1HMTV8X35Q1RHTS=remove-the-configuration-task-assignment-from-a-collaborator configure-onsite-campaign-measurement=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K3EHANCD936QN2MKFY5QSDBZ=%E3%82%AA%E3%83%B3%E3%82%B5%E3%82%A4%E3%83%88%E3%81%A8%E3%82%AA%E3%83%95%E3%82%B5%E3%82%A4%E3%83%88%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KJWCMN3XRTS3361N08RT1SD6=configure-onsite-campaign-measurement::4f9b35af h_01KJWCMN3XRXW6A71P5678AHH1=configure-offsite-campaign-measurement h_01KJWCMN3XKD8YJVPQEZ53K819=configure-combined-onsite-and-offsite-campaign-measurement" />
