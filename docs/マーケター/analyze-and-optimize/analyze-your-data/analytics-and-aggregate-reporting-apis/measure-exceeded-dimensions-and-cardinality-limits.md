---
title: ディメンション値の種類数の上限と、上限超過時のデータ表示
metadata:
  keywords:
    - performance reports
    - Advertisers
    - exceeded
    - reports
    - faq
    - Agencies
    - Exceeded_Events_Limit
    - Exceeded Events Limit
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
    - Agencies
  created_at: '2017-10-08T15:20:55Z'
  edited_at: '2026-11-26T18:53:23Z'
  id: 115005099063
  locale: ja
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/ja/articles/115005099063
---
> **概要：** 集計データの一部のディメンションが*exceeded*と表示される理由と、値の種類数が上限に達するのを防ぐ方法を説明します。

<div id="what-are-exceeded-dimensions" />

## ディメンションの上限超過について

AppsFlyerは、インストールとイベントのデータを収集し、集計します。集計では、各ディメンションに含まれる値の種類ごとにデータをまとめます。ディメンションに含まれる値の種類数を、カーディナリティと呼びます。大半の分析・集計レポートツールには、ディメンションごとに値の種類数の上限があります。ディメンションの値の種類数が上限を超えると、上限を超えた分のデータは*exceeded*グループにまとめられます。また、メディアソースのディメンションで値の種類数が上限を超えると、上限を超えたメディアソースのデータ**と、それらのメディアソースに基づくすべてのディメンション**が*exceeded*グループにまとめられます。

以下の例で、値の種類数とレポートへの影響を説明します。

<div id="example" />

> 📄 **例**
>
> **例A：キャンペーンIDの種類数の上限**
>
> キャンペーンIDの種類数の上限は3,000です。ある日に報告されたキャンペーンIDが3,000種類を超えると、上限を超えたキャンペーンIDはExceeded\_CampaignID\_Limitにまとめられます。
>
> **例B：イベントの種類数の上限**
>
> * イベントの種類数の上限を3とします。
> * ある日にA、B、C、D、E、F、Gという7種類のイベントが報告されました。この場合、イベントのカーディナリティは7です。
> * 集計レポートでは、イベントA、B、Cは個別に表示されます。イベントD、E、F、Gは、Exceeded\_Events\_Limitにまとめられます。

ディメンションの上限超過と値の種類数の上限は、以下の集計データに影響します。

* オーバービューダッシュボード
* 集計データ出力とPull APIレポート
* Master APIレポート
* アクティビティダッシュボードとカスタムダッシュボードのクリック・インプレッションデータ
* Protect360ダッシュボード

ローデータは、値の種類数の上限による影響を受けません。

データの大部分が*exceeded*グループにまとめられると、そのデータの内訳を確認できなくなります。その結果、分析レポートの精度が低下する可能性があります。必要に応じて、ローデータを使用し、値の種類数の上限に制約されずにグループ化してください。

以下の表に、アプリごとの1日あたりの値の種類数の上限を示します。

<table><tbody><tr><th>ディメンション</th><th>上限超過時のグループ名</th><th>上限の適用単位</th><th>1日あたりの値の種類数の上限 </th><th>Protect360の1日あたりの値の種類数の上限</th></tr><tr><td>広告</td><td>Exceeded_Ad_Limit</td><td>メディアソース</td><td>1000</td><td>-</td></tr><tr><td>広告ID</td><td>Exceeded_AdID_Limit</td><td>メディアソース</td><td>1000</td><td>-</td></tr><tr><td>広告セット</td><td>Exceeded_AdSet_Limit</td><td>メディアソース</td><td>1000</td><td>-</td></tr><tr><td>広告セットID</td><td>Exceeded_AdSetID_Limit</td><td>メディアソース</td><td>1000</td><td>-</td></tr><tr><td>キャンペーン</td><td>Exceeded_Campaign_Limit</td><td>メディアソース</td><td>3000</td><td><ul><li>インストール / アプリ内イベント：3,000</li><li>インプレッション / クリック：100 </li></ul></td></tr><tr><td>キャンペーンID</td><td>Exceeded_CampaignID_Limit</td><td>メディアソース</td><td>3000</td><td><ul><li>インストール / アプリ内イベント：3,000</li><li>インプレッション / クリック：100 </li></ul></td></tr><tr><td>チャネル</td><td>Exceeded_Channels_Limit</td><td>メディアソース</td><td>20</td><td>20</td></tr><tr><td>サイトID</td><td>Exceeded_SiteID_Limit</td><td>メディアソース</td><td>1,000\*\*</td><td><ul><li>インストール / アプリ内イベント / インプレッション / クリック：1,000\*\*</li></ul></td></tr><tr><td>イベント</td><td>Exceeded_Events_Limit</td><td>アプリ </td><td>300</td><td>インストール / アプリ内イベント：300</td></tr><tr><td>キーワード</td><td>Exceeded_Keywords_Limit</td><td>メディアソース</td><td>1000</td><td>-</td></tr><tr><td>メディアソース名\*</td><td>Exceeded_MediaSource_Limit</td><td>アプリ</td><td>1000</td><td><ul><li>インストール / アプリ内イベント：1,000</li><li>インプレッション / クリック：100 </li></ul></td></tr><tr><td colspan="5"><p>\* <span>メディアソースのディメンションで値の種類数が上限を超えると、上限を超えたメディアソースのデータ</span><strong>と、それらのメディアソースに基づくすべてのディメンション</strong><span>が</span><em>exceeded</em><span>グループにまとめられます。</span></p><p><span>\*\* 詳細と上限については、<a href="./measure-exceeded-dimensions-and-cardinality-limits#exceeded_siteid_limit">Exceeded_SiteID_Limit</a>を参照してください。</span></p></td></tr></tbody></table>

<div id="cardinality-limits-per-dimension" />

## ディメンション別の値の種類数の上限

<div id="exceeded_adset_limit-and-exceeded_ad_limit" />

<Accordion title="Exceeded_AdSet_LimitとExceeded_Ad_Limit">

* メディアソースごとに、最大1,000種類の広告セット名と1,000種類の広告名を使用できます。
  * ある日の1,001種類目以降の広告セットの情報は、**Exceeded\_AdSet\_Limit**というソースにまとめられます。 **Exceeded\_Ad\_Limit**というソースにも同じルールが適用されます。

<div id="tip" />

> 👍 **ヒント**
>
> 階層を分けて管理します。汎用的な広告セット名を少数（50種類以内を推奨）に絞り、従来の各広告セット名を個別の広告として設定します。 AppsFlyerのアトリビューションリンクで**af\_sub**パラメータを使用する方法もあります。これにより、次のことが可能になります。
> 1. **Exceeded\_AdSet\_Limit**や**Exceeded\_Ad\_Limitの表示を防ぐ。**
> 2. 主要な広告セットや広告のトラフィックに基づいて効率的に最適化する。
> 3. ローデータの広告セット名と広告名に基づいて詳細に分析する。

</Accordion>

<div id="exceeded_adsetid_limit-and-exceeded_adid_limit" />

<Accordion title="Exceeded_AdSetID_LimitとExceeded_AdID_Limit">

* メディアソースごとに、最大1,000種類の広告セットIDと1,000種類の広告IDを使用できます。
  * ある日の1,001種類目以降の広告セットIDの情報は、**Exceeded\_AdSetID\_Limit**というソースにまとめられます。 **Exceeded\_AdID\_Limit**というソースにも同じルールが適用されます。

</Accordion>

<div id="exceeded_campaign_limit" />

<Accordion title="Exceeded_Campaign_Limit">

**![](https://files.readme.io/6b96713b7a7ef6dc781fdd6d8b61507788bf79b452cfe2a3aa6fd80d7be71e0b-115016680246.png)**

* 1日あたり最大3,000種類のキャンペーン名を使用できます。
  * ある日の3,001種類目以降のキャンペーンの情報は、**Exceeded\_Campaign\_Limit**というソースにまとめられます。

<div id="tip-1" />

> 👍 **ヒント**
>
> 汎用的なキャンペーン名を少数（300種類以内を推奨）に絞り、従来の各キャンペーン名を広告セットとして設定します。 AppsFlyerのアトリビューションリンクでは、**af\_adset**パラメータを使用します。これにより、次のことが可能になります。
> 1. **Exceeded\_Campaign\_Limit**の表示を防ぐ。
> 2. 主要な広告セットのトラフィックに基づいて効率的に最適化する。
> 3. ローデータのキャンペーン名と広告セット名に基づいて詳細に分析する。

</Accordion>

<div id="exceeded_campaignid_limit" />

<Accordion title="Exceeded_CampaignID_Limit">

* 1日あたり最大3,000種類のキャンペーンIDを使用できます。
  * ある日の3,001種類目以降のキャンペーンIDに関する情報はすべて、**Exceeded\_CampaignID\_Limit**というソースに紐付けられます。

</Accordion>

<div id="exceeded_channels_limit" />

<Accordion title="Exceeded_Channels_Limit">

* メディアソースごとに、1日あたり最大20種類のチャネル名を使用できます。 Protect360では、上限は1,000です。
  * ある日の21種類目以降のチャネルの情報はすべて、**Exceeded\_Channel\_Limit**というソースに紐付けられます。

</Accordion>

<div id="exceeded_events_limit" />

<Accordion title="Exceeded_Events_Limit">

* 1日あたり最大300種類のイベント名を使用できます。
  * ある日の301種類目以降のイベントの情報はすべて、**Exceeded\_Events\_Limit**というイベント名に紐付けられます。

<div id="tip-2" />

> 👍 **ヒント**
>
> **Exceeded\_Events\_Limit**の表示を防ぐには、次の方法を検討してください。
>
> * <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">詳細なアプリ内イベント</Anchor>。数百種類もの異なるイベントを報告する代わりに、汎用的なイベント名を少数（20種類以内を推奨）に絞ります。イベントの違いは、動的なイベント値で区別します。これにより、値のパラメータに基づく最適化や、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">アプリ内イベントのローデータレポート</Anchor>で取得できるイベント値に基づく分析ができます。
> * <Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud">検証ルール</Anchor>で、不要なアプリ内イベントをAppsFlyerから除外します。

<div id="example-1" />

> 📄 **例**
>
> たとえば、アプリcom.greatappが、販売する靴下の色ごとにbuy\_red\_socks、buy\_blue\_socks、buy\_white\_socksなどの購入アプリ内イベントを送信しているとします。イベントの種類が増えすぎないように、buy\_socksという1つのイベントにまとめ、色を<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">イベントパラメータ</Anchor>として含めます。

</Accordion>

<div id="exceeded_keywords_limit" />

<Accordion title="Exceeded_Keywords_Limit">

* メディアソースごとに、1日あたり最大1,000種類のキーワードを使用できます。
  * ある日の1,001種類目以降のキーワードの情報は、**Exceeded\_Keywords\_Limit**というソースにまとめられます。

</Accordion>

<div id="exceeded_mediasource_limit" />

<Accordion title="Exceeded_MediaSource_Limit">

* 1日あたり最大1,000種類のメディアソース名を使用できます。
  * ある日の1,001種類目以降のメディアソース名に関するキャンペーン情報は、**Exceeded\_MediasSource\_Limit**というソースにまとめられます。

</Accordion>

<div id="exceeded_siteid_limit" />

<Accordion title="Exceeded_SiteID_Limit">

サイトIDには、クリック、インプレッション、インストール、アプリ内イベントについて、1,000と5,000の2つのしきい値があります。

* 通常、メディアソースごとに、1日あたり最大1,000種類のサイトIDを使用できます。
  * ある日のメディアソースごとの1,001種類目以降のサイトIDの情報は、**Exceeded\_SiteID\_Limitという1つのサイトIDにまとめられます。** **Exceeded\_SiteID\_Limit**というサイトIDが表示される場合、そのメディアソースで使用しているサイトIDが多すぎることを意味します。サイトIDに基づく流入トラフィックの最適化は、精度と効果が低下します。
* 2024年8月19日以降、メディアソースごとの1日のサイトIDが5,000種類を超えると、10種類のサイトIDのみが表示されます。その他のサイトIDはすべて、**Exceeded\_SiteID\_Limit**という1つのサイトIDにまとめられます。

<div id="tip-3" />

> 👍 **ヒント**
>
> 階層を分けて管理します。メディアソースごとに数千ものサイトIDを使用すると集計データが歪むため、代わりにアトリビューションリンクの追加パラメータ**af\_sub\_siteid**を使用します。汎用的なサイトIDを少数（50種類以内を推奨）に絞り、従来の各サイトIDを、その下のサブサイトIDとして設定します。これにより、次のことが可能になります。
> 1. Exceeded\_SiteID\_Limit
> の表示を防ぐ。2. 主要なサイトIDのトラフィックに基づいて効率的に最適化する。
> 3. ローデータのサイトIDとサブサイトIDに基づいて詳細に分析する。

<div id="note" />

> 📘 **注意**
>
> リテンションレポートにはExceeded\_SiteID\_Limitは表示されませんが、すべてのサイトIDが表示されるわけでもありません。サイトIDが上限を超えた場合は、すべてを表示できないというUI上の制約があり、表示されるサイトIDはランダムに選ばれます。この問題を回避するには、Master APIからリテンションデータを取得してください。

</Accordion>

<div id="how-to-avoid-getting-exceeded-sources" />

## 上限超過のソースの発生を防ぐ方法

<div id="the-long-term-solution" />

### 長期的な対策

通常、広告主が手動で3,000件のキャンペーンを設定することはないため、大半の広告主に**Exceeded**ソースは発生しません。

**Exceeded**ソースが発生する場合、メディアソースのいずれかが、キャンペーン名、サイトID、広告セット名、広告名に動的な値を使用している可能性があります。アプリのコード内でアプリ内イベント名を動的に生成すると、**Exceeded\_Events\_Limit**ソースが表示される場合があります。

<div id="tip-4" />

> 👍 **ヒント**
>
> **Exceeded**ソースの発生を防ぐため、アプリ内イベント名、キャンペーン名、サイトID、広告セット名、広告名には固定値のみを使用してください。
>
> 上記の各**Exceeded**ソースに関する個別のヒントも確認してください。

<div id="the-short-term-solution" />

### 短期的な対策

長期的な対策をすべて実施するには、数日から数週間かかる場合があります。

今すぐデータを確認したい場合は、どうすればよいでしょうか。

前述のとおり、AppsFlyerが1日の間にN+1番目のクリックまたはイベントのソースを受信すると、**Exceeded**ソースが発生します。主要なメディアソースのデータがその日の後半に届くと、**Exceeded**ソースのデータにまとめられてしまう場合があります。以下の方法で、**Exceeded**ソースによる影響を抑えられます。

<div id="tip-5" />

> 👍 **ヒント**
>
> 当日のデータではなく、前日以前のデータを確認してください。日次の集計処理で前日のデータを再計算し、到着が遅かったソースではなく、規模の小さいソースだけを遡って**Exceeded**ソースにまとめ直します。これにより、クリック数の上限超過によるデータの歪みを最小限に抑えられます。

<div data-zendesk-anchors="what-are-exceeded-dimensions=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%B8%8A%E9%99%90%E8%B6%85%E9%81%8E%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01J1VY82KFVMRW99RK0SXWSEZ4=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%B8%8A%E9%99%90%E8%B6%85%E9%81%8E%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01J1VY82KFXYA0XCA1XFVTJ2DZ=%E4%BE%8B cardinality-limits-per-dimension=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%80%A4%E3%81%AE%E7%A8%AE%E9%A1%9E%E6%95%B0%E3%81%AE%E4%B8%8A%E9%99%90 h_01J1VY82KF5WP6PJQ1MKYPP7YY=%E3%83%87%E3%82%A3%E3%83%A1%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%B3%E5%88%A5%E3%81%AE%E5%80%A4%E3%81%AE%E7%A8%AE%E9%A1%9E%E6%95%B0%E3%81%AE%E4%B8%8A%E9%99%90 h_01J1VY82KF9XQ08EQ2BH89B6QK=exceeded_adset_limit-and-exceeded_ad_limit h_01J1VY82KFM4VAD4FG5CEKTQK6=%E3%83%92%E3%83%B3%E3%83%88 h_01J1VY82KFWMF6DN3XNFSWBFHH=exceeded_adsetid_limit-and-exceeded_adid_limit h_01J1VY82KFF7AWBCB54KRPJNS4=exceeded_campaign_limit h_01J1VY82KFBPK2PAHSSMCER6TW=%E3%83%92%E3%83%B3%E3%83%88-1 h_01J1VY82KF4TFVTGQ31RCE3QK7=exceeded_campaignid_limit h_01J1VY82KFXPX63XKKKTZ9AWN1=exceeded_channels_limit h_01J1VY82KFRDRVNEAG6S72Q1T4=exceeded_events_limit h_01J1VY82KFYXAXTJ613VAN1PXX=%E3%83%92%E3%83%B3%E3%83%88-2 h_01J1VY82KF48N1M8DZ89XQBJTD=%E4%BE%8B-1 h_01J1VY82KFAFK03F3SDJBA5ZNX=exceeded_keywords_limit h_01J1VY82KFV85460FCZB77EY1A=exceeded_mediasource_limit h_01J1VY82KFQG2ZGF91F80X2AAK=exceeded_siteid_limit h_01J1VY82KFMD2DJWDYXF8528CY=%E3%83%92%E3%83%B3%E3%83%88-3 h_01J1VY82KFQRVCAW82ZSNJ96G7=%E6%B3%A8%E6%84%8F how-to-avoid-getting-exceeded-sources=%E4%B8%8A%E9%99%90%E8%B6%85%E9%81%8E%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E7%99%BA%E7%94%9F%E3%82%92%E9%98%B2%E3%81%90%E6%96%B9%E6%B3%95 h_01J1VY82KFE9E2DNRNPBRQSW22=%E4%B8%8A%E9%99%90%E8%B6%85%E9%81%8E%E3%81%AE%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E7%99%BA%E7%94%9F%E3%82%92%E9%98%B2%E3%81%90%E6%96%B9%E6%B3%95 the-long-term-solution=%E9%95%B7%E6%9C%9F%E7%9A%84%E3%81%AA%E5%AF%BE%E7%AD%96 h_01J1VY82KFDBASKPRK2GJ16FDZ=%E9%95%B7%E6%9C%9F%E7%9A%84%E3%81%AA%E5%AF%BE%E7%AD%96 h_01J1VY82KFSWQ2Y4WSSASYDFWR=%E3%83%92%E3%83%B3%E3%83%88-4 the-short-term-solution=%E7%9F%AD%E6%9C%9F%E7%9A%84%E3%81%AA%E5%AF%BE%E7%AD%96 h_01J1VY82KFR7Z8422MYFK71ET8=%E7%9F%AD%E6%9C%9F%E7%9A%84%E3%81%AA%E5%AF%BE%E7%AD%96 h_01J1VY82KF83SADWJCESRNSJCJ=%E3%83%92%E3%83%B3%E3%83%88-5" />
