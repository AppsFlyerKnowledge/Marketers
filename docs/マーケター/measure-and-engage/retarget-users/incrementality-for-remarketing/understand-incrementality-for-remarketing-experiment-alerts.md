---
title: リマーケティング向けIncrementalityの検証アラート
metadata:
  keywords:
    - Premium Feature
    - Marketers
    - Incrementality
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-niv-klein
    - Marketers
    - Incrementality
  created_at: '2023-03-05T12:31:35Z'
  edited_at: '2026-11-26T15:01:39Z'
  id: 13479545385489
  locale: ja
  section: Incrementality for remarketing
  section_id: 6551378485649
  url: https://support.appsflyer.com/hc/ja/articles/13479545385489
---
> **概要**　アラートの内容と対処方法を確認し、検証結果の精度を確保します。

<Image align="center" alt="exp_alerts_doctored.jpg" src="https://files.readme.io/3981e4a4bd66206d9b5986cc1b573f67e1ab836042a1f73518f48a1ea17b6568-35266706078481.jpg" />

<div id="about-experiment-alerts" />

## 検証アラートについて

<Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment">Incrementalityの検証を設定</Anchor>すると、Incrementalityダッシュボードにアラートが表示されることがあります。アラートは、検証結果の信頼性や精度を損なうおそれのある問題を特定するためのものです。問題の詳細と対処方法が表示されます。対処することで、検証結果の精度を保てます。この記事では、アラートの種類と、それぞれの問題への推奨対応を説明します。

<div id="alert-types" />

## アラートの種類

検証アラートは、以下のカテゴリに分かれています。

<div id="experiment-setup" />

<Accordion title="検証の設定">

<div id="audience-deletion-or-control-group-removal" />

#### オーディエンスまたはコントロールグループの削除

連携したオーディエンスが削除された検証、または分割済みオーディエンスからコントロールグループが削除された検証が対象です。どちらの場合も、検証ページを開くと404エラーが表示されます。

**問題を解消して検証結果を復元するには**  
**オーディエンスを削除した場合**は、担当のカスタマーサクセスマネージャーにご連絡ください。手動で復元します。  
**コントロールグループを削除した場合**は、オーディエンスを再度分割し、コントロールグループの割合を削除前とまったく同じ値に設定してください。

<div id="more-suitable-campaign-srns-only" />

#### より適したキャンペーンの候補 （SRNのみ）

このアラートは、セルフレポーティングネットワーク（SRN）のみが対象です。検証にキャンペーンが紐づいていて、対象オーディエンスへの配信にさらに適したキャンペーンがあることをデータが示している場合に表示されます。  
「より適したキャンペーン」とは、検証期間中に稼働しており、現在設定しているキャンペーンよりもテストグループへの配信が多く、コントロールグループを配信対象に含めていないキャンペーンです。

**対処方法**　正しいキャンペーンが紐づいているか確認してください。

**注意**　ほかのキャンペーンのターゲティング設定に、同じオーディエンスが含まれていないことも確認することをおすすめします。

<div id="no-impressions-non-srns-only" />

#### インプレッションがない（SRN以外のみ）

SRN以外のアドネットワークで配信したキャンペーンの純増効果を正確に算出するには、AppsFlyerにユーザーのインプレッションデータが必要です。インプレッションがない場合、検証ページに結果は表示されません。

このアラートは、何らかの理由で紐づけたキャンペーンのインプレッションデータを受信できていない場合に表示されます。

**対処方法**　メディアパートナーからインプレッションデータを受信していることと、検証対象のキャンペーンが稼働し、広告を配信していることを確認してください。

</Accordion>

<div id="experiment-background-environment" />

<Accordion title="検証に影響する他のキャンペーン">

<div id="background-campaign-one-or-multiple" />

#### バックグラウンドキャンペーン（1件以上）

検証に含まれていない大規模なキャンペーンが、設定したキャンペーンよりも対象オーディエンスに大きな影響を与えている場合に表示されます。

主な原因  
他のキャンペーンが同時に稼働することは珍しくありません。ただし、予算や配信規模が大きいと、設定したキャンペーンの効果が埋もれ、検証結果にも影響が出ます。

**対処方法**

* 検証対象のキャンペーンの予算を増やし、そのキャンペーンの影響を高めます。
* 検証対象のオーディエンスと、バックグラウンドキャンペーンの配信対象が重複していないか確認します。Audiencesのパートナー間の重複を確認する機能を利用できます。
* 検証対象のオーディエンスが、検証に含まれていないバックグラウンドキャンペーンの対象と重複していないか確認します。
* 検証対象のオーディエンスの条件を絞り込みます。
* バックグラウンドキャンペーンの影響を抑えるために対策を行った場合は、検証開始日を変更後の日付に設定します。

**注意** 検証対象のオーディエンスに他のキャンペーンが配信されることを極力避けてください。

</Accordion>

<div id="linked-campaign-performance" />

<Accordion title="紐づけたキャンペーンの配信状況">

<div id="audience-overlap" />

#### オーディエンスの重複

紐づけたキャンペーンが、重複するオーディエンスを配信対象にしています。キャンペーンのターゲティング設定に、複数のオーディエンスが含まれています。  
さらに、検証対象のキャンペーンに設定した複数のオーディエンスが互いに重複しています。その結果、テストグループ以外のユーザーに配信され、検証対象オーディエンスのコントロールグループにも配信されます。

**対処方法**  
配信対象を検証対象のオーディエンスだけに変更し、追加のオーディエンスを削除します。

<div id="control-group-is-targeted" />

#### コントロールグループへの広告配信

テストグループのみに配信する予定のキャンペーンが、コントロールグループにも配信されていることを示すアラートです。

**主な原因**

* 検証に別のキャンペーンが紐づいています。
* メディアパートナー側で、指定のオーディエンス以外のユーザーにも配信するようにキャンペーンが設定されています。FacebookとGoogleの<Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment#check-for-audience-expansion-features">オーディエンス拡張機能</Anchor>を参照してください。
* アドネットワークがターゲティング設定を配信に反映していません。

**対処方法**  
上記の原因を確認してください。判断がつかない場合は、担当のカスタマーサクセスマネージャーにお問い合わせください。コントロールグループのユーザーへの配信規模によっては、既存の検証を修正できず、Incrementalityで新しい検証を作成する必要があります。

コントロールグループへの配信が比較的少ない場合は、同グループへの配信が止まったことを確認するだけで十分です。検証画面で警告の状態を追い、数日後にもアラートが表示されているか確認してください。

<div id="detailed-targeting-toggle-is-enabled" />

#### 詳細ターゲティングが有効

詳細ターゲティングは、一部のアドネットワークで広告の配信対象を細かく設定できる機能です。キャンペーンの詳細ターゲティングのトグルが有効な場合に表示されます。有効にすると、設定したオーディエンス以外のユーザーもキャンペーンの配信対象に含まれます。

**対処方法**  
パートナー側のキャンペーン設定で、詳細ターゲティングが無効になっていることを確認します。

<div id="low-activity" />

#### 広告配信が少ない

対象オーディエンスへの広告配信がないか、配信量がごく少ない状態です。

**対処方法**　メディアパートナー側で、広告が配信されていない原因を調査してください。

<div id="multiple-audiences-connected" />

#### 複数のオーディエンスが紐づいている

キャンペーンのターゲティング設定に複数のオーディエンスが含まれています。検証対象のオーディエンス以外やコントロールグループへの配信につながり、検証結果に影響する可能性があります。

**対処方法**  
Incrementalityの検証では、対象キャンペーンの配信先を1つのオーディエンスに絞ることをおすすめします。

<div id="out-of-audience-targeting" />

#### オーディエンス外への広告配信

検証対象のキャンペーンが、対象オーディエンスのテストグループ以外のユーザーにも配信されています。キャンペーン費用の一部が、検証対象のオーディエンスに属さず、Incrementalityの検証にも含まれないユーザーへの広告配信に使われています。

そのため、対象外のユーザーへの配信に費用をかけると、iROASやCPiAなど、キャンペーン費用を使う指標に偏りが生じます。これらの指標では、オーディエンス外への配信費用を含むキャンペーン費用の全額を使いますが、オーディエンス外のユーザーのコンバージョンは集計しません。

**主な原因**

* 検証に別のキャンペーンが紐づいています。
* メディアパートナー側で、指定のオーディエンス以外のユーザーにも配信するようにキャンペーンが設定されています。FacebookとGoogleの<Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment#check-for-audience-expansion-features">オーディエンス拡張機能</Anchor>を参照してください。
* アドネットワークがターゲティング設定を配信に反映していません。

**対処方法**  
キャンペーンのターゲティング設定に検証対象のオーディエンスだけが含まれ、オーディエンス外のユーザーには配信されないことを確認します。

</Accordion>

<div data-zendesk-anchors="about-experiment-alerts=%E6%A4%9C%E8%A8%BC%E3%82%A2%E3%83%A9%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HNZPQJDA5D7Q04CDKMYCW763=%E6%A4%9C%E8%A8%BC%E3%82%A2%E3%83%A9%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 types-of-alerts=%E3%82%A2%E3%83%A9%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HE7R6CQ5R9HAYG83B3903AY8=%E3%82%A2%E3%83%A9%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HE7R6CQ5SNX6VYFD18501JYT=experiment-setup audience-deletion-or-control-group-removal=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%AE%E5%89%8A%E9%99%A4 h_01HE7R6CQ5DM1QNN1E55TGDKKH=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%BE%E3%81%9F%E3%81%AF%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%AE%E5%89%8A%E9%99%A4 more-suitable-campaigns-srns-only=%E3%82%88%E3%82%8A%E9%81%A9%E3%81%97%E3%81%9F%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%80%99%E8%A3%9C-srn%E3%81%AE%E3%81%BF h_01HE7R6CQ518RS50X87243M7BV=%E3%82%88%E3%82%8A%E9%81%A9%E3%81%97%E3%81%9F%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%80%99%E8%A3%9C-srn%E3%81%AE%E3%81%BF no-impressions-received-nonsrns-only=%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%8C%E3%81%AA%E3%81%84srn%E4%BB%A5%E5%A4%96%E3%81%AE%E3%81%BF h_01HE7R6CQ57DV8D642APE01JV0=%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%8C%E3%81%AA%E3%81%84srn%E4%BB%A5%E5%A4%96%E3%81%AE%E3%81%BF h_01HE7R6CQ5XFAE56PTX6RRZD5J=experiment-background-environment background-campaign-one-or-multiple=%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B31%E4%BB%B6%E4%BB%A5%E4%B8%8A h_01HE7R6CQ5AZW1RB7XJH4GEEBT=%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B31%E4%BB%B6%E4%BB%A5%E4%B8%8A h_01HE7R6CQ5C6009QZK6TQS6QGC=linked-campaign-performance audience-overlap=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E9%87%8D%E8%A4%87 h_01HE7R6CQ6X5C0D4E519W535PH=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E9%87%8D%E8%A4%87 control-group-is-targeted=%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%B8%E3%81%AE%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1 h_01HE7R6CQ5NFH58H8ZNRG6E4MG=%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%B8%E3%81%AE%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1 detailed-targeting-toggle-is-enabled=%E8%A9%B3%E7%B4%B0%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%8C%E6%9C%89%E5%8A%B9 h_01HKSTD08WK37RHM5DM922GGWF=%E8%A9%B3%E7%B4%B0%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%81%8C%E6%9C%89%E5%8A%B9 low-activity=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%8C%E5%B0%91%E3%81%AA%E3%81%84 h_01HE7R6CQ6C76SZEAN0R93H9QN=%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1%E3%81%8C%E5%B0%91%E3%81%AA%E3%81%84 multiple-audiences-connected=%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%8C%E7%B4%90%E3%81%A5%E3%81%84%E3%81%A6%E3%81%84%E3%82%8B h_01HKSTFSKDTD2Z8HKCCX2MWBJQ=%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%8C%E7%B4%90%E3%81%A5%E3%81%84%E3%81%A6%E3%81%84%E3%82%8B outofaudience-targeting=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E5%A4%96%E3%81%B8%E3%81%AE%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1 h_01HE7R6CQ6TVCGW5X8GBX0AJKS=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E5%A4%96%E3%81%B8%E3%81%AE%E5%BA%83%E5%91%8A%E9%85%8D%E4%BF%A1" />
