---
title: リマーケティング向けIncrementalityの概要
metadata:
  keywords:
    - Analytics
    - Audiences
    - Advertisers
    - Premium
    - Marketers
    - Incrementality
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-niv-klein
    - Marketers
    - Incrementality
  created_at: '2020-05-29T19:29:03Z'
  edited_at: '2026-11-26T15:01:33Z'
  id: 360009360978
  locale: ja
  section: Incrementality for remarketing
  section_id: 6551378485649
  url: https://support.appsflyer.com/hc/ja/articles/360009360978
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要**　リターゲティングキャンペーンが生み出した純増効果を、Incrementalityでどのように計測するかを説明します。

<div id="what-is-incrementality" />

## Incrementalityとは

純増効果の分析を具体例で見てみましょう。

最近、リマーケティングキャンペーンを実施したとします。話を簡単にするため、利用したアドネットワークは1社とします。キャンペーンのコンバージョン率は5%でした。

キャンペーンの成果を評価するには、次のような重要な問いに答える必要があります。いずれも簡単には判断できません。

* このキャンペーンで、5%というコンバージョン率は良い結果でしょうか。
* キャンペーンによって実際にコンバージョンが増えたかどうかは、どうすれば分かるでしょうか。
* 費用に見合う成果は得られたでしょうか。

これらの問いに偏りなく正確に答えるには、計測されたコンバージョン以外の要素も考慮する必要があります。リマーケティングキャンペーンに接触しなくても、オーガニックでコンバージョンしていたと考えられるユーザーの数も考慮します。

コンバージョンの総数と、キャンペーンがなくても発生していたと見込まれるコンバージョン数の差を、**純増効果**（単に<strong>「リフト」</strong>と呼ぶ場合もあります）といいます。キャンペーンの実際の価値を判断するうえで重要です。この効果を計測するのは難しい場合がありますが、そのための機能がAppsFlyerのIncrementalityです。

<div id="incrementality-experiments" />

### Incrementalityによる検証

Incrementalityでは、条件の近いグループ同士の行動を比較する科学的に妥当な検証を設計し、純増効果を計測できます。グループ間で異なる条件はキャンペーンの配信有無だけです。配信対象とするグループを<strong>「テストグループ」</strong>、配信対象から外す1つのグループを<strong>「コントロールグループ」</strong>と呼びます。

<Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment">Incrementality検証の作成と実施について詳しく見る</Anchor>

<div id="calculation-methodology" />

## 算出方法

Incrementalityダッシュボードに表示する数値の算出方法を説明します。

<div id="lift" />

<Accordion title="リフト">

AppsFlyerのIncrementalityでは、次の2つの方式でリフトを算出します。

* ITT方式（Intent-to-treat）
* リーチベース

キャンペーンの成果を評価するには**リーチベースが適しています**が、その算出に必要なデータを提供していないアドネットワークもあります。そうしたアドネットワークにはITT方式を使用します。

<div id="note" />

> 📘 **注意**
>
> 2021年12月16日より前は、ITT方式のみでリフトを算出していました。それ以前のデータも、適用可能な場合はリーチベースのリフトに更新されています。過去の検証も、新しい算出方式に基づいて結果を見直せます。

<div id="itt-based-lift" />

#### ITT方式のリフト

ITT（Intent-to-treat）は、医学研究に由来する検証手法です。 ITT方式では、対象者を無作為に、治療を行わないコントロールグループと、治療を行う予定のテストグループに割り付けます。両グループの結果を比較して、治療の有効性を評価します。テストグループの参加者が*実際に*治療を受けたかどうかは考慮しません。

リマーケティングでも同様に、リフトでキャンペーンの効果を評価します。 純増効果の算出では、キャンペーンの配信対象として割り付けられたことを基準とするため、テストグループのユーザーが*実際に*キャンペーンに接触したか（治療に相当）は問いません。つまり、テストグループの全ユーザーがキャンペーンに接触したものとして結果を算出します。

**適用されるケース**

AppsFlyerのIncrementalityは、SRNのリフトをITT方式で算出します。

ここではリーチベースを優先しますが、ITTも科学的に妥当な検証手法であり、リーチベースで算出できない場合に有効な結果が得られます。

**結果の読み方**

キャンペーンがテストグループの全ユーザーに届いたと仮定するため、コンバージョン率が低くなり、それに伴ってリフトも小さくなる傾向があります。

<div id="reach-based-lift" />

#### リーチベースのリフト

リーチベースの算出では、テストグループのユーザーにコンバージョン前に*キャンペーン広告が実際に表示されたか*を考慮します。この方式では追加のデータが必要です。また、統計的に妥当な比較を行うにはコントロールグループに数学的な補正を施す必要があり、算出も複雑になります。これらの補正を通じて、「反実仮想」のコントロールグループを作成します。

**適用されるケース**

AppsFlyerのIncrementalityは、SRN以外のアドネットワーク（計測リンクを使用するネットワーク）のリフトをリーチベースで算出します。

リフトの算出にはリーチベースを優先します。この方式を使うには、アドネットワークからAppsFlyerに次のデータが報告されている必要があります。

* インプレッションデータ
* キャンペーンID（計測リンクから取得）

これらのデータが報告されていない場合、純増効果を計測できず、Incrementalityダッシュボードには**N/A**と表示されます。

**結果の読み方**

リーチベースでは、実際に広告が表示されたテストグループのユーザーだけを対象とするため、この方式で計測するネットワークでは、プラスのリフトはより大きく、マイナスのリフトはよりマイナスに振れる傾向があります。

<div id="best-practices" />

#### ベストプラクティス

2つの算出方式では結果に大きな差が出ることがあります。結果を適切に読み取るために、次の方法をおすすめします。

* 検証を作成する際は、コントロールグループと、次のいずれか一方の種類に属する1つ以上のネットワークだけに分割したオーディエンスを選びます。
  * リーチベースで算出する場合は、計測リンクを使用するネットワーク（SRN以外）
  * ITT方式で算出する場合は、SRN
* 最初の検証では、オーディエンスを1つのネットワークとコントロールグループだけに分けることを検討してください。こうすることで、算出方式が異なる2つ以上のネットワークを比較する可能性を抑えられます。

</Accordion>

<div id="statistical-significance" />

<Accordion title="統計的有意性">

Incrementality検証の妥当性を評価するには、**統計的有意性**、すなわちリフトが偶然に生じた結果ではないと、どの程度確信できるかを考慮します。

Incrementalityダッシュボードでは、統計的有意性をメディアソースごとにパーセンテージで表示します。

* この値は、同様の条件で検証を再度行った場合に、そのメディアソースで同じ結果が得られる可能性を示します。
* 統計的有意性が60%未満と判定された場合は、パーセンテージの代わりに<strong>［信頼性の低い結果］</strong>と表示されます。
* 統計的有意性は、オーディエンスの規模、検証期間、メディアソースの成果によって変わります。

</Accordion>

<div id="scaled-control-group" />

<Accordion title="規模を補正したコントロールグループ">

[テストグループ全体の指標](/docs/incrementality-for-remarketing-overview#::2c5f08ec)では、[ユーザーあたりの指標](/docs/incrementality-for-remarketing-overview#::6143ff4f)と異なり、**規模を補正したコントロールグループ**を使ってリフトを算出します。 つまり、各メディアソースのコントロールグループの規模に合わせて、コントロールグループの規模を補正します。

<div id="example" />

> 📄 **例**
>
> 次のケースを考えます。
>
> * ネットワークAのテストグループの人数 = 100人
> * コントロールグループの人数 = 90人
> * 検証結果
>   * ネットワークAのコンバージョン数は40件
>   * コントロールグループのコンバージョン数は20件
> * コントロールグループが100人だったと仮定し、その規模に合わせてコンバージョン総数を補正します。
>   * 仮定の人数 - 実際の人数 = 100 - 90 = 11%
>      実際の人数      90
>   * 実際の純増コンバージョン数 + 11% = 20 x 1.11 = 22
>
> 規模を100人に補正したコントロールグループと、純増コンバージョン数22件を使ってリフトを算出します。

</Accordion>

<div id="incrementality-dashboard" />

## Incrementalityダッシュボード

<Image align="center" alt="New_Incrementality_Guide_image.jpg" src="https://files.readme.io/a14fa7ae346177dbdd7de5fde4917d7300cbc148097a2239e29460a67eacd9a6-15317247527569.jpg" />

<div id="accessing-the-dashboard" />

<Accordion title="ダッシュボードを開く">

Incrementalityはプレミアム機能です。ご利用にあたっては、担当のカスタマーサクセスマネージャーにご相談いただくか、[hello@appsflyer.com](mailto:hello@appsflyer.com)までお問い合わせください。契約後、Incrementalityダッシュボードを利用できます。

**Incrementalityダッシュボードを開くには、次の手順に従います。**

1. AppsFlyerのサイドメニューで、**［最適化］** > <strong>［Incrementality］</strong>を選択します。
2. 検証の一覧で、ダッシュボードを表示する検証の行をクリックします。

</Accordion>

<div id="a-tour-of-the-dashboard" />

<Accordion title="ダッシュボードの見方">

<Table>
  <thead>
    <tr>
      <th>

      </th>
      <th>
        コンポーネント
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        ![A.png](https://files.readme.io/66b5bb0c4ea35f232f65dbc8dcbdfd6a91c12cf94915b19d33dae44834127058-31237653543313.png)
      </td>
      <td>
        フィルターバー
      </td>
      <td>
        **［指標］**　ダッシュボードに表示する指標を選択します。

        * **コンバージョン数**　選択したイベントを実行したユニークユーザー数
        * **収益**　選択したイベントでコンバージョンしたユーザーによる収益
        * **イベント数**　コンバージョンしたユーザーが選択したイベントを実行した回数

        <strong>［指標］</strong>フィルターの選択内容に応じて、ダッシュボード全体に表示する指標が決まります。

        **［イベント］**　ダッシュボードにデータを表示するアプリ内イベントを選択します。

        **［メディアソース］**　検証対象のメディアソースを1つ以上選んで、ダッシュボードの表示を絞り込みます。

        **［期間］**　選択した期間で、オーディエンスの純増効果分析を絞り込みます。
      </td>
    </tr>
    <tr>
      <td>
        ![B.png](https://files.readme.io/f63914d3fefb55b627559c6e4c7d7cdef89239c0376a14c25c713a0a76dbad1b-31237653544337.png)
      </td>
      <td>
        <span id="::3b361a96"></span>検証サマリー
      </td>
      <td>
        検証全体の結果をひと目で確認できます。
      </td>
    </tr>
    <tr>
      <td>
        ![C.png](https://files.readme.io/b428e77b299e10fe0701b7850cea1da8942905ad38d7b30c32f99f0240b22a63-5397303804945.png)
      </td>
      <td>
        <span id="::6ba593ae"></span>統計的有意性のタイル
      </td>
      <td>
        ダッシュボードに表示されている結果の[統計的有意性](/docs/incrementality-for-remarketing-overview#statistical-significance)を表示します。
      </td>
    </tr>
    <tr>
      <td>
        ![D.png](https://files.readme.io/9d9abd09fc45ec65fc52cbc1c8011117b555629d243444d076a392b4245effdd-5397362181265.png)
      </td>
      <td>
        <span id="::4c3ffd21"></span>主要指標のタイル
      </td>
      <td>
        表示する指標は、以下の表のとおり［指標］フィルターの選択内容で決まります。

        | ［指標］フィルターの選択内容 | 表示する主要指標 |
        | --- | --- |
        | <span id="conversionsevents"></span>コンバージョン数 / イベント数 | 純増アクションあたりのコスト（CPiA）<br /><br />* キャンペーンのコストに基づく、純増イベント1件あたりの平均コスト |
        | <span id="revenue"></span>収益 | 純増広告費用対効果（iROAS）<br /><br />* キャンペーンに投じた1ドルあたりに得られた純増収益の割合 |

        **注意**　主要指標のタイルに表示する指標の算出には、コストデータが必要です。 そのため、これらの指標は<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview">ROI360</Anchor>の契約者のみ利用できます。上記などの理由で必要なコストデータや収益データを取得できない場合、該当する指標は**N/A**と表示されます。
      </td>
    </tr>
    <tr>
      <td>
        ![E.png](https://files.readme.io/28563cf0057cdd6ccfd8ebb5b727ae80bef81ec66697f8e11eadc698f72e7acd-5397355189777.png)
      </td>
      <td>
        <span id="::c0b74d1b"></span>対象ユーザー数とリーチのタイル
      </td>
      <td>
        **対象ユーザー数**　検証期間中に初めてオーディエンスに追加されたユニークユーザー数を、メディアソースごとに示します。

        * 円グラフの内側のリング（濃い色）にも表示されます。

        **リーチ**　対象ユーザーのうち、該当するメディアソースのキャンペーン広告が実際に表示されたユーザーの割合です。

        * 円グラフの外側のリング（薄い色）にも表示されます。
      </td>
    </tr>
    <tr>
      <td>
        ![F.png](https://files.readme.io/99f2fb8f45215ddebf9582f215e3647bc35f5a812015733b3f6e3cb8d2784bd7-5397365201809.png)
      </td>
      <td>
        <span id="::2c5f08ec"></span>テストグループ全体のリフトのタイル
      </td>
      <td>
        純増指標の**合計値**とリフトを、**テストグループ全体**についてメディアソースごとに表示します。

        * 全体のリフトは、[規模を補正したコントロールグループ](/docs/incrementality-for-remarketing-overview#scaled-control-group)を使って算出します。
        * 表示される指標は、以下の表のとおり［指標］フィルターの選択内容で決まります。

        | ［指標］フィルターの選択内容 | 表示する指標 |
        | --- | --- |
        | <span id="conversions"></span>コンバージョン数 | 純増コンバージョン数の合計 |
        | <span id="events"></span>イベント数 | 純増イベント数の合計 |
        | <span id="revenue::3f000a8e"></span>収益 | 純増収益の合計 |
      </td>
    </tr>
    <tr>
      <td>
        ![G.png](https://files.readme.io/7301cda39a8a6bcd08d199097ff9b11d496c5f01ab34422364a4e467a752338a-5397303963409.png)
      </td>
      <td>
        <span id="::6143ff4f"></span>ユーザーあたりのリフトのタイル
      </td>
      <td>
        **ユーザーあたり**の純増指標とリフトを、メディアソースごとに表示します。

        * ユーザーあたりのリフトは、テストグループとコントロールグループそれぞれの実際のユーザー数を使って算出します。
        * 表示される指標は、以下の表のとおり［指標］フィルターの選択内容で決まります。

        | ［指標］フィルターの選択内容 | 表示する指標 |
        | --- | --- |
        | <span id="conversions::b51393dc"></span>コンバージョン数 | 純増コンバージョン率 |
        | <span id="events::3b4fa416"></span>イベント数 | ユーザーあたりの純増イベント数 |
        | <span id="revenue::b432caf"></span>収益 | ユーザーあたりの純増収益 |
      </td>
    </tr>
    <tr>
      <td>
        ![H.png](https://files.readme.io/36085f38ba02d718acc766af3865073bf13960b2a1c755bd48302ab5415ff89a-5397355274513.png)
      </td>
      <td>
        <span id="::a6a95657"></span>推移グラフ
      </td>
      <td>
        選択した**ユーザーあたり**の純増指標やリフトの推移を、検証期間全体にわたって表示します。

        * 表示される指標は［指標］フィルターの選択内容で決まり、**ユーザーあたりのリフトのタイル**と同じです。
        * グラフの点線は、その日のデータがまだ一部しか集計されておらず、今後発生するイベントによって数値が変わる可能性があることを示します。
        * 表示形式やダウンロード内容は、以下で説明する**推移グラフの表示設定**で選択できます。
      </td>
    </tr>
    <tr>
      <td><span id="::64e4f3f6"></span>
        <Image alt="I.jpg" src="https://files.readme.io/19ab5c305d3eb2609031a1a88f6f4069015b6eefe9ef4f1501613f62e5024739-15317326904465.jpg" width="29px" />
      </td>
      <td>
        推移グラフの表示設定
      </td>
      <td>
        表示設定では、**推移グラフ**の表示やダウンロードについて、以下のオプションを選べます。

        * 累計値または日別値（On-day）
        * グラフ形式または表形式

        <strong>［エクスポート］</strong>ボタンをクリックすると、データをCSVレポートとしてダウンロードできます。

        * ダウンロードするデータは、表示設定の<strong>［累計］</strong>と<strong>［日別］</strong>のどちらを選択したかで決まります。

        **レポート用語の説明**

        | 用語 | 説明 |
        | --- | --- |
        | 未補正の指標値 | インプレッションの有無を問わず、テストグループで発生したコンバージョン数、イベント数、収益の合計です。分割設定で各ユーザーに割り当てられたネットワークのみに基づきます。 |
        | リーチありの指標値 | 選択したキャンペーンのインプレッションが、対象イベントの発生前に記録されたテストグループのユーザーについて、コンバージョン数、イベント数、収益を集計した値です。 |
        | リーチなしの指標値 | 未補正の指標値からリーチありの指標値を引いた値です。 対象イベントの発生前にインプレッションがなかったテストグループのユーザーについて、コンバージョン数、イベント数、収益を集計した値です。 |
        | ユーザーあたりの指標値 | 選択したネットワークがリーチに対応しているかどうかに応じて、テストグループのリーチありまたは未補正の指標値を、同グループのリーチ人数または全体の人数で割った値です。 |
        | コントロールグループの未補正の指標値 | コントロールグループで発生したコンバージョン数、イベント数、収益の合計です。 |
        | コントロールグループのリーチありの指標値 | コントロールグループで発生したコンバージョン数、イベント数、収益を、テストグループのリーチに合わせて補正した値です。同じ条件で比較するための反実仮想の値です。 |
        | コントロールグループのリーチなしの指標値 | 未補正の指標値から、反実仮想のリーチありの指標値を引いた値です。コントロールグループで発生したコンバージョン数、イベント数、収益の合計を表す指標です。 |
        | コントロールグループのユーザーあたりの指標値 | 選択したネットワークがリーチに対応しているかどうかに応じて、コントロールグループの反実仮想のリーチありまたは未補正の指標値を、同グループの反実仮想のリーチ人数または全体の人数で割った値です。 |
        | 純増指標の合計値 | テストグループのリーチありの指標値から、コントロールグループの反実仮想のリーチありの指標値を引いた値です。 |
        | ユーザーあたりの純増指標値 | ユーザーあたりの指標値から、コントロールグループのユーザーあたりの指標値を引いた値です。 |
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="raw-data-reports" />

## ローデータレポート

Incrementalityのローデータレポートでは、リマーケティングキャンペーンに対するユーザーの反応を分析できます。

* **内容**　Incrementalityの検証対象ユーザーに関する行単位のデータ
* **提供方法**
  * <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers">Data Locker</Anchor>で提供
  * データ更新時刻　毎日19:00～23:00（UTC）

<Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=1JwSdVfGHvsGLknWBSbNyuhDVqo-kpZ0V">Incrementalityローデータのサンプルファイルをダウンロード</Anchor>

<div id="available-reports" />

<Accordion title="利用できるレポート">

<table><thead><tr><th>カテゴリ</th><th>レポート名 </th><th>Data Lockerフォルダー</th></tr></thead><tbody><tr><td>初回検出</td><td>初回検出ユーザー</td><td>incrementality_first_seen_users</td></tr><tr><td rowspan="3">アプリ内イベント</td><td>オーガニックのアプリ内イベント</td><td>incrementality_organic_inapps</td></tr><tr><td>ノンオーガニックのアプリ内イベント</td><td>incrementality_inapps</td></tr><tr><td>リアトリビューションのアプリ内イベント</td><td>incrementality_inapps_reattr</td></tr><tr><td rowspan="3"><p>セッション</p></td><td>オーガニックのセッション</td><td>incrementality_organic_sessions</td></tr><tr><td>ノンオーガニックのセッション</td><td>incrementality_sessions</td></tr><tr><td>リアトリビューションのセッション</td><td>incrementality_sessions_reattr</td></tr><tr><td>アンインストール</td><td>アンインストール<br/>（現在データは入力されません） </td><td>incrementality_uninstalls</td></tr></tbody></table>

</Accordion>

<div id="report-logic" />

<Accordion title="レポートの構成">

レポートは次の仕組みに基づいて構成されます。

* **検証に参加するユーザー（初回検出レポート）**
  * Audiencesで、検証の対象となるユーザーの条件を設定します。
  * 条件に一致するユーザーが見つかると、そのイベントが*first\_seen*レポートに記録されます。
    * ユーザーはテストグループかコントロールグループに無作為に割り付けられます。割り付け先は*is\_control\_group*フィールドで確認できます。
    * テストグループのユーザーには、リターゲティングを行うメディアソース（*pid\_destination*）が割り当てられます。
* **アプリ内でのユーザーエンゲージメント**　検証期間中のアプリ利用状況は、内容に応じたレポートに記録されます。
  * **エンゲージメントタイプ**　セッションまたはアプリ内イベント
  * **ユーザーのアトリビューション状態**（初回検出時点）　オーガニック、ノンオーガニック、またはリアトリビューションのいずれかです。たとえば、過去にアプリをインストールし、オーガニックと判定されたユーザーを考えます。このユーザーの検証中のアトリビューション状態は、オーガニックです。
* **アンインストール**　検証期間中にアプリをアンインストールしたユーザーが対象です。アンインストール計測が有効になっている必要があります。

</Accordion>

<div id="data-characteristics-and-fields" />

<Accordion title="データの特性とフィールド">

利用できるフィールドは、以下のとおりレポートの種類によって異なります。

<div id="fields-unique-to-incrementality-per-report-type" />

#### Incrementality固有のフィールド（レポートの種類別）

| フィールド | 説明 | 初回検出 | アプリ内イベント | セッション | アンインストール |
| --- | --- | --- | --- | --- | --- |
| <span id="is_control_group"></span>is\_control\_group | trueの場合、ユーザーはコントロールグループに属します。 | Y | Y | Y | Y |
| <span id="pid_destination"></span>pid\_destination | ユーザーの振り分け先となるメディアソース | Y | Y | Y | Y |
| <span id="audience_id"></span>audience\_id | 一意の識別子 | Y | Y | Y | Y |
| <span id="joined_audience_date"></span>joined\_audience\_date | ユーザーが初めてオーディエンスに追加された日付 | Y | Y | Y | Y |
| <span id="audience_name"></span>audience\_name | オーディエンス名（重複する場合があります） | Y | Y | Y | Y |
| <span id="tm"></span>tm | 時刻（時） |  | Y | Y | Y |
| <span id="timestamp"></span>timestamp | イベントのタイムスタンプ（YYYY-MM-DD HH:MM） |  | Y | Y |  |
| <span id="app_ids"></span>app\_ids | オーディエンスのルールに紐づくアプリID | Y |  |  |  |

<div id="other-incrementality-report-fields-per-report-type" />

#### その他のIncrementalityレポートのフィールド（レポートの種類別）

<table><thead><tr><th>フィールド</th><th>表示名\*</th><th>初回検出</th><th>アプリ内イベント</th><th>セッション</th><th>アンインストール</th></tr></thead><tbody><tr><td><span id="advertising_id"></span>advertising_id</td><td>広告ID（GAID）</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="android_id"></span>android_id</td><td>Android ID</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="app_id"></span>app_id</td><td>アプリID</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="app_name"></span>app_name</td><td>アプリ名</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="app_version"></span>app_version</td><td>アプリバージョン</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="appsflyer_id"></span>appsflyer_id</td><td>AppsFlyer ID</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="revenue_alt"></span>revenue_alt</td><td>アプリ固有の通貨</td><td> </td><td>Y</td><td> </td><td> </td></tr><tr><td><span id="bundle_id"></span>bundle_id</td><td>バンドルID</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="country"></span>country</td><td>国コード</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="currency"></span>currency</td><td>通貨コード</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="customer_user_id"></span>customer_user_id</td><td>カスタマーユーザーID</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="brand"></span>brand</td><td>デバイスのブランド</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="device_category"></span>device_category</td><td>デバイスのカテゴリ</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="model"></span>model</td><td>デバイスのモデル</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="device_model"></span>device_model</td><td>デバイスのモデル</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="device_type"></span>device_type</td><td>デバイスの種類</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="event_name"></span>event_name</td><td>イベント名</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="event_revenue"></span>event_revenue</td><td>イベント収益</td><td> </td><td>Y</td><td> </td><td> </td></tr><tr><td><span id="event_revenue_currency"></span>event_revenue_currency</td><td>イベント収益の通貨</td><td> </td><td>Y</td><td> </td><td> </td></tr><tr><td><span id="event_revenue_u_s_d"></span>event_revenue_u_s_d</td><td>イベント収益（USD）</td><td> </td><td>Y</td><td> </td><td> </td></tr><tr><td><span id="event_time"></span>event_time</td><td>イベント発生時刻</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="event_value"></span>event_value</td><td>イベント値</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="idfa"></span>idfa</td><td>IDFA</td><td>Y</td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="idfv"></span>idfv</td><td>IDFV</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="imei"></span>imei</td><td>IMEI</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="is_purchase_validated"></span>is_purchase_validated</td><td>レシート検証の有無</td><td> </td><td>Y</td><td> </td><td> </td></tr><tr><td><span id="os_version"></span>os_version</td><td>OSバージョン</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td><span id="platform"></span>platform</td><td>プラットフォーム</td><td> </td><td>Y</td><td>Y</td><td>Y</td></tr><tr><td><span id="sdk_version"></span>sdk_version</td><td>SDKバージョン</td><td> </td><td>Y</td><td>Y</td><td> </td></tr><tr><td colspan="6"><span id="-according-to-raw-data-specification"></span>\* <a href="./raw-data-field-dictionary#data-fields-dictionary" target="_blank">ローデータの仕様</a>に準拠 </td></tr></tbody></table>

</Accordion>

<div id="incrementality-specifications-and-limitations" />

## Incrementalityの仕様と制限事項

| 項目 | 補足 |
| --- | --- |
| アカウントユーザーのアクセス | 可能（アカウントの権限による） |
| アドネットワークのアクセス | 利用不可 |
| 代理店のアクセス | 利用不可。 Incrementalityは広告主アカウントでのみ利用できます。 |
| 運用媒体の開示設定 | 運用媒体の開示設定が有効な代理店が運用するキャンペーンは計測できます。 |
| 通貨 | USD |
| データ更新時刻 | ダッシュボード　毎日18:00（UTC）に前日分を更新<br /><br />Data Lockerのローデータレポート　毎日19:00～23:00に前日分を更新 |
| 履歴データ | N/A |
| ノンオーガニックデータ | 対応 |
| オーガニックデータ | 対応 |
| S2Sイベント | Incrementalityで計測するには、<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile#モバイル向けサーバー間イベントapi">S2Sイベント</Anchor>のペイロードに広告ID（iOSの場合はIDFA、Androidの場合はGAID）を含める必要があります。 |
| タイムゾーン | UTC |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiencesガイド</Anchor>
> * <Anchor target="_blank" href="https://www.appsflyer.com/blog/tips-strategy/incrementality-testing-for-marketers/">マーケター向けの純増効果の検証（ブログ）</Anchor>
> * <Anchor target="_blank" href="https://www.appsflyer.com/blog/topic/incrementality/">Incrementalityに関するブログ</Anchor>

<div data-zendesk-anchors="what-is-incrementality=incrementality%E3%81%A8%E3%81%AF h_01HB86QVQ0TM91XB8VSZYD42ZA=incrementality%E3%81%A8%E3%81%AF incrementality-experiments=incrementality%E3%81%AB%E3%82%88%E3%82%8B%E6%A4%9C%E8%A8%BC h_01HB86QVQ0HR436K24V3SQXVXT=incrementality%E3%81%AB%E3%82%88%E3%82%8B%E6%A4%9C%E8%A8%BC calculation-methodology=%E7%AE%97%E5%87%BA%E6%96%B9%E6%B3%95 h_01HB86QVQ0FYTCEVATBEC91ZC1=%E7%AE%97%E5%87%BA%E6%96%B9%E6%B3%95 h_01HB86QVQ0SMJFEPJ8048NBQTN=lift h_01HB86QVQ1MREDW50YTKSY2KZJ=%E6%B3%A8%E6%84%8F ittbased-lift=itt%E6%96%B9%E5%BC%8F%E3%81%AE%E3%83%AA%E3%83%95%E3%83%88 h_01HB86QVQ1NGWZM604A45K03TA=itt%E6%96%B9%E5%BC%8F%E3%81%AE%E3%83%AA%E3%83%95%E3%83%88 reachbased-lift=%E3%83%AA%E3%83%BC%E3%83%81%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%AA%E3%83%95%E3%83%88 h_01HB86QVQ1N67SFWKRG1BKZE5A=%E3%83%AA%E3%83%BC%E3%83%81%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AE%E3%83%AA%E3%83%95%E3%83%88 best-practices=%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9 h_01HB86QVQ1RDMFT5FH53BYDNSV=%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9 h_01HB86QVQ1K2SPBXTG67B5PV33=statistical-significance h_01HB86QVQ1CAZ0ZDJDKPC1B36S=scaled-control-group h_01HB86QVQ16EZVAATG4DPTDVTQ=%E4%BE%8B incrementality-dashboard=incrementality%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HB86QVQ10C1YHC8HZ9Z8T089=incrementality%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HB86QVQ1ECVT0BT4GYC81DH4=accessing-the-dashboard h_01HB86QVQ1JN8SPHXJGHT4NFSB=a-tour-of-the-dashboard raw-data-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HB86QVQ27FXXBRSH2V8ZK78X=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HB86QVQ24932F7CHY666730J=available-reports h_01HB86QVQ2YXRVFKEE20E787BK=report-logic h_01HB86QVQ2VK6TX3CSA4S6QSKZ=data-characteristics-and-fields fields-unique-to-incrementality-per-report-type=incrementality%E5%9B%BA%E6%9C%89%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E%E5%88%A5 h_01HB86QVQ2CAN02B8GWEZTTTVW=incrementality%E5%9B%BA%E6%9C%89%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E%E5%88%A5 other-incrementality-report-fields-per-report-type=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AEincrementality%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E%E5%88%A5 h_01HB86QVQ221QK6WYRZQ3MJDSY=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AEincrementality%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E%E5%88%A5 incrementality-specifications-and-limitations=incrementality%E3%81%AE%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HB86QVQ2W6X5Z485WM371GGE=incrementality%E3%81%AE%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HE7RBMSE1RHVSJC7B7FZG8SJ=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
