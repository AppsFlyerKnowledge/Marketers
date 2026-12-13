---
title: AppsFlyerのSKAdNetwork（SKAN）オーバービューダッシュボード
metadata:
  keywords:
    - Advertisers
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2020-07-25T21:27:38Z'
  edited_at: '2026-11-26T18:36:47Z'
  id: 360011307357
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/360011307357
---
> **概要：** SKAdNetwork（SKAN）ダッシュボードには、iOSのSKANポストバックで報告されたキャンペーン指標と、ユーザーの初期計測期間における追加データが表示されます。 Nullコンバージョンを考慮したモデル推定指標も利用できます。データは、インストール日またはポストバック到着日を基準に表示されます。

<Image align="center" alt="SKAdHeadling8_us-en.png" src="https://files.readme.io/72c2eb452741cbd77c5828197f827f238c71c5097b8703528fa180dcafe2364c-360011831017.png" />

<div id="dashboard-principles" />

## ダッシュボードの基本的な仕組み

このダッシュボードにはSKANのキャンペーンパフォーマンスデータが含まれ、次の仕組みに基づいて表示されます。

* Appleは<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork">プライバシーしきい値の仕組み</Anchor>により、コンバージョン値（CV）を常に入力するとは限りません。このような値をNull CVと呼びます。 CVがNullの場合、記録されるのはインストールのみです。
* 指標は次のように計算されます。
  * 非オーガニック指標は、AppsFlyerが受信したSKANポストバックのデータを使用して計算されます。再ダウンロード、ソースアプリID、fidelity typeなどの指標を取得するには、<Anchor target="_blank" href="/marketers/ja/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">ポストバックのコピーをAppsFlyerに直接送信</Anchor>するようアプリを設定する必要があります。
  * オーガニック指標は、AppsFlyerのアトリビューションデータからSKANの非オーガニックアトリビューションデータを差し引いて計算されます。**注意**：オーガニック指標は、常に利用できるわけではありません。[詳しく見る](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#traits-and-limitations)。
    * インストールタイプのフィールドで、**新規インストール**を選択してフィルタリングしてください。
  * 収益やROASなどの一部の指標には、ポストバックから得た元の値と、コンバージョン値のNull率を考慮した[モデル推定値](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv)の両方があります。
* 代理店経由のトラフィックは、運用媒体を開示している代理店からのトラフィックとして扱われます。
* データの更新頻度：
  * 日次。
  * 各日に受信したポストバックは、その日の終了時（UTC）に処理されます。データは翌日の08:00（UTC）までに利用可能になります。たとえば、月曜日に受信したポストバックは、火曜日の朝にダッシュボードで確認できます。
  * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#timing-from-app-install-until-dashboard-and-reports-update">ダッシュボードの更新予定時刻</Anchor>を参照してください。

<div id="skan-dashboard-view-options" />

## SKANダッシュボードの表示オプション

データを[インストール日またはポストバック到着日](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#filter-options)に基づいて表示します。

**日付の表示方法を選択するには**、AppsFlyerのサイドメニューで、**分析** > <strong>SKANオーバービューを選択します。</strong>フィルターバーで、**表示基準**の日付オプションを選択します。

その他のフィルターと表示オプションは、以降のセクションで説明します。

<div id="dashboard-use" />

## ダッシュボードの使用方法

<div id="dashboard-settings" />

<Accordion title="ダッシュボード設定">

アプリで従来の<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#fixed-modes">固定モードのコンバージョン計測</Anchor>を使用している場合、ダッシュボード設定からコンバージョンイベントを選択できます。

**コンバージョンイベントを選択するには**：

1. ダッシュボード右上の**ダッシュボード設定**をクリックします。
2. コンバージョンイベントを選択します。
3. 適用をクリックします。  
   このイベントに基づいてコンバージョン指標が計算されます。  
   注意！この設定はダッシュボードの表示にのみ関係し、アプリのCV設定には影響しません。

</Accordion>

<div id="filter-options" />

<Accordion title="フィルターの選択肢">

フィルターを使用して、表示する情報を絞り込めます。

| **フィルター** | **補足** |
| --- | --- |
| 表示基準 | <ul><li>**インストール日**：ポストバックの到着時刻から次のように算出されます。<ul><li>SKAN V4のポストバックの場合、計算式は次のとおりです。インストール日 = ポストバック到着時刻 - ［計測期間の累積の長さ］- ［ポストバックの平均遅延時間］。<ul><li>ポストバック1：インストール日 = ポストバック到着時刻 - 48時間 - 36時間</li><li>ポストバック2：インストール日 = ポストバック到着時刻 - 168時間 - 84時間</li><li>ポストバック3：インストール日 = ポストバック到着時刻 - 840時間 - 84時間</li></ul></li><li>SKAN V3以前のポストバックの場合、計算式は次のとおりです。インストール日 = ポストバック到着時刻 - 36時間 - ［最終アクティブ時間の範囲の平均値］。<ul><li>［最終アクティブ時間の範囲の平均値］のデフォルトは12時間です。</li><li>コンバージョン値が0の場合、この平均値は0に設定されます。</li></ul></li></ul></li><li>**ポストバック到着日**：<ul><li>SKANローデータレポートのad\_network\_timestampフィールドの日付です。タイムスタンプは、アドネットワークによって異なります。<ul><li>Google Ads：推定クリック時刻。</li><li>Meta Ads：Meta APIが返すタイムスタンプ。</li><li>その他のすべてのアドネットワーク：AppleからSKANポストバックを受信した時刻のタイムスタンプ。</li></ul></li><li>AppsFlyerのSKANダッシュボードの指標をアドネットワークの指標と比較する際は、通常、アドネットワークはポストバック到着日を基準にデータを提供している点を考慮してください。</li><li>このオプションを選択した場合、オーガニック指標は利用できません。</li><li>Google Adsの場合、到着日とインストール日は同じです。</li></ul></li></ul> |
| 日付範囲 | <ul><li>アトリビューションされたインストールの日付です。この日付は、ポストバック到着時刻から算出されます。</li><li>インストール数が多い場合、時刻による誤差の影響は小さくなります。</li><li>インストールには再ダウンロードが含まれます。</li><li>日付範囲は90日以内に限られます。</li></ul> |
| メディアソース | <ul><li>インストールがアトリビューションされたアドネットワークです。</li><li>代理店経由のトラフィック：運用媒体の開示設定にかかわらず、実際のメディアソースが表示されます。そのため、見覚えのないメディアソースが表示される場合があります。</li></ul> |
| キャンペーン | <ul><li>アドネットワークが設定したキャンペーン名とIDです。</li><li>AppsFlyerは、ポストバックのキャンペーンIDを、アドネットワークのキャンペーンIDに変換します。</li><li>同じキャンペーンIDに複数のキャンペーン名が関連付けられている場合、すべての名前がダッシュボードに表示されます。注意！アドネットワークは、ポストバックごとにキャンペーンIDと名前を提供します。キャンペーンIDとキャンペーン名は、ローデータと集計SKANレポートの両方で利用できます。</li></ul> |
| サイトID | <ul><li>広告を表示したソースアプリです。</li><li>どのアプリが最も成果につながっているかを分析するために使用します。</li></ul> |
| 地域 | <ul><li>地域または国です。</li><li>地域は、アドネットワークから提供されたデータまたはデバイスのIPアドレスを使用して特定されます。</li><li>iOS 14.6以降、デバイスのIPアドレスはAppleのプロキシサーバーによってマスキングされます。そのため、デバイス自体ではなく、Appleサーバーの位置情報が反映されます。</li></ul> |
| インストールタイプ | <ul><li>インストール</li><li>アプリストアが報告した再ダウンロード</li></ul> |
| 広告セット | アドネットワークがこのデータを提供している場合に利用できます。 |
| 広告 | アドネットワークがこのデータを提供している場合に利用できます。 |
| バージョン | SKANのバージョン |

</Accordion>

<div id="headline-metrics" />

<Accordion title="主要指標">

| 指標 | 補足 |
| --- | --- |
| インストール数 | ユーザーがインストール前に広告に接触していない場合、SKANはインストールを報告しません。 AppsFlyerは、自社でアトリビューションしたインストール（LTVダッシュボード）に基づいてオーガニック指標を計算します。<ul><li>非オーガニック：有料のアプリ間キャンペーンのメディアソースにアトリビューションされ、SKANで報告されたインストールです。</li><li>AppsFlyerが算出するオーガニックには、次のものが含まれます。<ul><li>SKANでアトリビューションされなかったインストール、またはアドネットワークからポストバックを受信していないインストール。</li><li>App Clips</li></ul></li></ul>Apple Ads（メディアソース：iossearchads\_int）は、現在、非オーガニックのSKANトラフィックに表示されます。 |
| タッチポイント | アドネットワークは、クリックまたはAPI経由でインプレッション数とクリック数を報告します。 |
| 総収益 | <ul><li>収益モードが有効な場合に利用できます。</li><li><Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定ページ</Anchor>の設定に従い、米ドルまたはアプリ固有の現地通貨で表示されます。</li><li>オーガニック収益と非オーガニック収益に分かれています。</li><li>オーガニック収益は、すべての流入元の収益から非オーガニック収益を差し引いて算出されます。</li><li>同じ条件で比較できるように、オーガニックインストールと非オーガニックインストールには、同じ長さのインストール後の計測期間を使用します。</li><li><Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data#null-conversion-values">モデル推定データ</Anchor>を含みます。</li></ul>**注意**：オーガニック指標は、常に利用できるわけではありません。[詳しく見る](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#traits-and-limitations)。 |
| コスト | <ul><li>アドネットワークが報告したコストです。コストデータは、ROI360/Cost APIを使用してAppsFlyerに報告されます。コストは、<Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定ページ</Anchor>の設定に従い、米ドルまたはアプリ固有の現地通貨で表示されます。</li><li>キャンペーン名が変更された場合、コストは最後に使用されたキャンペーン名で表示されます。（複数のキャンペーン名がある場合）</li><li>コスト指標は、フィルターが「インストールタイプ = すべて」の場合のみ利用できます。この設定には、インストールと再ダウンロードの両方が含まれます。</li></ul> |
| クリックからインストールへのコンバージョン率 | クリックからインストールへのコンバージョン率です。 |
| 直前の期間との比較 | トレンドの値（%）は、現在の指標の値が、直前の同じ長さの期間に比べてどの程度変化したかを示します。たとえば、現在の期間が5月1～10日の場合、比較期間は4月21～30日です。 |

</Accordion>

<div id="charts" />

<Accordion title="グラフ">

利用できるグラフは、選択した計測タイプによって異なります。

<Table>
  <thead>
    <tr>
      <th>
        グラフの指標
      </th>
      <th>
        補足
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        ユーザー獲得の推移
      </td>
      <td>
        利用可能なディメンション：

        * オーガニック
        * 非オーガニック

        <Image alt="SKAdNetwork_Dashboard_AppsFlyer2_us-en.png" src="https://files.readme.io/5c46dc05b4df07f3f60ff6015f115b4bc89106a6eb594f43d777af2100fdf460-360010368477.png" width="201px" />
      </td>
    </tr>
    <tr>
      <td>
        接触からコンバージョンまで
      </td>
      <td>
        利用可能なビュー：

        * タッチポイントのディメンション：
          * インプレッション数
          * クリック数
        * クリックからインストールへのコンバージョン率

        <Image alt="SKAdNetwork_Dashboard_AppsFlyer3_us-en.png" src="https://files.readme.io/3e134f9411b356c8879dad8185b1762e6e039ed277da60fa9f67af351d8ab76d-360010368497.png" width="223px" />
      </td>
    </tr>
    <tr>
      <td>
        広告階層の要素でグループ化した日別インストール数
      </td>
      <td>
        利用可能な要素：メディアソース、キャンペーン、サイトID、広告セット、広告、バージョン<Image alt="SKAdNetwork_Dashboard_AppsFlyer4_us-en.png" src="https://files.readme.io/a9b80aaeb0f34a3054bfb97bb72ff2ab549ff88ae4f6af43bf1c5e1ab604d3d3-360010368537.png" width="206px" />
      </td>
    </tr>
    <tr>
      <td>
        広告階層の要素別の指標
      </td>
      <td>
        利用可能な要素：メディアソース、キャンペーン、サイトID、広告セット、広告、バージョン

        <Image alt="SKAdNetwork_Dashboard_AppsFlyer5_us-en.png" src="https://files.readme.io/f201592b110b3137329f7ad3c48c53e20639fb664383d76ceba2a347e969f6e4-360010368657.png" width="198px" />
      </td>
    </tr>
    <tr>
      <td>
        上位のイベント
      </td>
      <td>
        上位のイベントには、オーガニックユーザーと非オーガニックユーザーの両方が含まれます。ページ上部のメディアソースフィルターを使用すると、オーガニックと非オーガニック、または選択したメディアソースごとにユーザーを区別できます。

        <Image alt="SKAdNetwork_Dashboard_AppsFlyer6_us-en.png" src="https://files.readme.io/1a569224cec155b54a96433d6b2e36918c9c6f7924629cb09dcfc859358199c3-360010454658.png" width="245px" />
      </td>
    </tr>
    <tr>
      <td>
        上位の国
      </td>
      <td>
        <Image alt="mceclip1.png" src="https://files.readme.io/aba8db1a2aa7a90d5fd5c07e184eebd6d09762c5564f87f87f584d91686a59c6-360011169298.png" width="181px" />

        注意：このグラフは代理店のみが利用でき、広告主は利用できません。
      </td>
    </tr>
    <tr>
      <td>
        ポストバックのコピー
      </td>
      <td>
        このグラフは、iOS 15以降の<Anchor target="_blank" href="/marketers/ja/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">ポストバックのコピー</Anchor>をAppsFlyerに送信するようアプリを設定すると利用できます。グラフが表示されない場合は、次の点を確認してください。

        * アプリからのポストバックを受信していない、またはまだ受信していない可能性があります。 AppsFlyerのエンドポイントがアプリに設定されており、更新版のアプリがApp Storeに公開されていることを、アプリ開発者に確認してください。
        * 選択した日付にポストバックを受信していない（SKANインストールがない）か、2022年1月1日より前の日付を選択している可能性があります。

        注意：

        * ダッシュボードのその他の指標はすべて、アドネットワークからAppsFlyerに転送されたiOSポストバック、またはSRNから直接提供されたデータを使用して計算されます。ポストバックのコピーの指標とその他の指標には、差異が生じる場合があります。
        * ポストバックのコピーのグラフは、代理店は利用できません。

        <Image alt="PostbackCopy.png" src="https://files.readme.io/0f2d290817650c87b3719ce2cdd107fdf66f62f575d3b4b75fcdd1f8330a04a9-4417816656657.png" width="207px" />

        | ディメンション | 補足 |
        | --- | --- |
        | メディアソース | インストールがアトリビューションされたメディアソースです。 <br /><br />* 指標：<br />  * **再ダウンロード率：** SKAdNetwork V2.0以降のポストバックに関する指標です。<br />  * **アトリビューションされた接触の種類別の割合：** インストールにつながった接触の種類（ビューまたはクリック）です。 SKAdNetwork V2.2以降のポストバックに関する指標です。<br />* 注意：メディアソースIDが表示される場合、現時点でそのIDに名前が関連付けられていません。メディアソースに、AppsFlyerでSKAdNetwork IDを更新するよう依頼してください。 |
        | ソースアプリ | 広告パブリッシャーの名前、つまりユーザーが広告に接触したアプリの名前です。<br /><br />* 指標：<br />  * **インストール数**：パブリッシャーアプリ経由のインストール数です。<br />* 注意：<br />  * Appleがプライバシーしきい値によりソースアプリIDを開示しない場合、ソースアプリは*unknown*と表示されます。<br />  * アプリ名が見つからない場合は、アプリIDが表示されます。 |
        | ソースアプリID | 広告パブリッシャーのID、つまりユーザーが広告に接触したアプリのIDです。<br /><br />* 指標：<br />  * **インストール数**：パブリッシャーアプリID経由のインストール数です。 |
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="metrics" />

<Accordion title="指標">

* 利用可能な指標から選択します。[モデル推定指標](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv)は、コンバージョン値のNull率を考慮しています。
* 主となるグループと2つ目のグループのディメンションを設定すると、パフォーマンス指標をドリルダウンできます。

<Image align="center" alt="SKAdNetwork_Dashboard_AppsFlyer7_us-en.png" src="https://files.readme.io/434a848c7a33c052c80101788b066f4bdb90ef36423ea140f85c1cc59ace2ebf-360010368617.png" />

指標の表について：

* この表で、キャンペーンやメディアソースのパフォーマンスを比較できます。
* 最初は、インストール数の多い順に上位20件のメディアソースが表示されます。
* 列見出しをクリックすると、表を並べ替えられます。もう一度クリックすると、並び順が逆になります。
* コストに関連する指標（コスト、インプレッション、クリック）は、キャンペーンに少なくとも1件のインストールがある場合に利用できます。注意：
  * インストール数が0のキャンペーンは表示されません。
  * 一部のアドネットワークは、コストに関連する指標を広告セット・広告レベルで報告し、インストールをキャンペーンレベルで報告します。この場合、広告セットと広告のコスト関連指標は、インストール数が0の状態で表示されます。
* アトリビューションされた接触の種類のディメンションの制限：コストに関連する指標は分類できず、**不明**と表示されます。

表の指標：

<table><thead><tr><th>指標</th><th>計算式・補足</th></tr></thead><tbody><tr><td>インストール数</td><td><ul><li>総インストール数</li><li>クリックスルー数<ul><li>クリックスルーアトリビューションで獲得したユーザー</li><li>2021年12月22日以降に記録されたインストールで利用できます。</li></ul></li><li>ビュースルー数<ul><li>2021年12月22日以降に記録されたインストールで利用できます。</li><li>SKAdNetwork V2.2以降を実装しているアドネットワークが対象です。</li></ul></li></ul><p>このデータは、ポストバックのfidelity_typeフィールドから取得されます。</p></td></tr><tr><td>コンバージョン値のNull率</td><td>コンバージョン値がNullのポストバック数 / インストール数 × 100 </td></tr><tr><td>インプレッション数</td><td> </td></tr><tr><td>クリック数</td><td> </td></tr><tr><td>クリックからインストールへのコンバージョン率</td><td>インストール数 / クリック数 × 100</td></tr><tr><td>コンバージョンユーザー数</td><td><p>指定した計測イベントを実行したユニークユーザー数です。</p><ul><li>カスタムモード：常にaf_skad_revenueです（他のイベントを選択すると、コンバージョンユーザー数は空欄になります）。</li><li>SKAN 4モード：常にaf_skad_revenueです（他のイベントを選択すると、コンバージョンユーザー数は空欄になります）。</li><li>収益モード：常にaf_skad_revenueです。</li><li>コンバージョンモード：ダッシュボード設定で選択したアプリ内イベントです。</li><li>エンゲージメントモード：Conversion Studioで設定したアプリ内イベントです。<br/><br/> </li></ul><p><strong>オーガニック</strong>のコンバージョンユーザーのトラフィックは、SKANダッシュボードには表示されません。</p></td></tr><tr><td>コンバージョンユーザー数 / インストール数</td><td> </td></tr><tr><td>総収益</td><td>Null値のモデル推定データを含む収益です。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </td></tr><tr><td>総収益（モデル推定なし）</td><td>コンバージョン値を通じて報告された収益です。モデル推定データは含まれません。</td></tr><tr><td>収益D1～D2</td><td>SKANの計測期間1（変更しない限り1～2日目）の収益です。Null値のモデル推定データを含みます。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </td></tr><tr><td>収益D1～D2（モデル推定なし）</td><td>SKANの計測期間1（変更しない限り1～2日目）で得られた収益です。モデル推定データは含まれません。</td></tr><tr><td>収益D3～D7</td><td>SKANの計測期間2（変更しない限り3～7日目）の収益です。</td></tr><tr><td>収益D8～D35</td><td>SKANの計測期間3（変更しない限り8～35日目）の収益です。</td></tr><tr><td>コスト</td><td><ul><li>アドネットワークが報告したコストです。</li><li>キャンペーン名が変更された場合、コストは最後に使用されたキャンペーン名で表示されます。（複数のキャンペーン名がある場合）</li></ul></td></tr><tr><td>ARPU</td><td><ul><li>Null値のモデル推定データを含む、ユーザーあたりの平均収益です。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </li><li>計算式：収益（ドル）（モデル推定）/ インストール数</li></ul></td></tr><tr><td>ARPU（モデル推定なし）</td><td>モデル推定データを含まない、ユーザーあたりの平均収益です。</td></tr><tr><td>ROI</td><td><ul><li>Null値のモデル推定データを含む投資収益率です。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </li><li>計算式：（収益（ドル）（モデル推定）- コスト）/ コスト × 100</li></ul></td></tr><tr><td>ROI（モデル推定なし）</td><td>モデル推定データを含まない投資収益率です。</td></tr><tr><td>ROAS</td><td><ul><li>Null値のモデル推定データを含む広告費用対効果です。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </li><li>計算式：（収益（ドル）（モデル推定）/ コスト × 100</li></ul></td></tr><tr><td>ROAS（モデル推定なし）</td><td>モデル推定データを含まない広告費用対効果です。</td></tr><tr><td>eCPI</td><td> </td></tr><tr><td colspan="2"><strong>アプリ内イベントの指標</strong></td></tr><tr><td>アプリ内イベント名</td><td> </td></tr><tr><td>eCPA</td><td><ul><li>Null値のモデル推定データを含む、アクションあたりの実効コストです。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </li><li>計算式：コスト / イベントを実行したユニークユーザー数（モデル推定）</li></ul></td></tr><tr><td>eCPA（モデル推定なし）</td><td>モデル推定データを含まない、アクションあたりの実効コストです。</td></tr><tr><td>総イベント数</td><td>すべての計測期間のイベント発生回数の合計です。Null値のモデル推定データを含みます。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </td></tr><tr><td>総イベント数（モデル推定なし）</td><td>すべての計測期間のイベント発生回数の合計です。モデル推定データは含まれません。</td></tr><tr><td>イベント数D1～D2</td><td>計測期間1（変更しない限り1～2日目）のイベント発生回数です。Null値のモデル推定データを含みます。<a href="./skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv">詳しく見る</a> </td></tr><tr><td>イベント数D1～D2（モデル推定なし）</td><td>計測期間1（変更しない限り1～2日目）のイベント発生回数です。モデル推定データは含まれません。</td></tr><tr><td>イベント数D3～D7</td><td>計測期間2（変更しない限り3～7日目）のイベント発生回数です。</td></tr><tr><td>イベント数D8～D35</td><td>計測期間3（変更しない限り8～35日目）のイベント発生回数です。</td></tr><tr><td>イベントのユニークユーザー数D1～D2</td><td>計測期間1（1～2日目）にイベントを実行したユニークユーザー数です。</td></tr><tr><td>イベントのユニークユーザー数D1～D2（モデル推定なし）</td><td>計測期間1（変更しない限り1～2日目）にイベントを実行したユニークユーザー数です。モデル推定データは含まれません。</td></tr><tr><td>イベントのユニークユーザー数D3～D7（モデル推定なし）</td><td>計測期間2（変更しない限り3～7日目）にイベントを実行したユニークユーザー数です。モデル推定データは含まれません。</td></tr><tr><td>イベントのユニークユーザー数D8～D35（モデル推定なし）</td><td>計測期間3（変更しない限り8～35日目）にイベントを実行したユニークユーザー数です。モデル推定データは含まれません。</td></tr></tbody></table>

</Accordion>

<div id="modeled-metrics-and-null-cv" />

<Accordion title="モデル推定指標とNull CV">

SKAdNetwork（SKAN）のレポートには、次の制約があります。

* SKANのコンバージョン値（CV）は6ビットに制限されており、表現できる値は64種類（0～63）です。
* Appleは、ユーザーのプライバシー保護のために実際のCVを開示せず、Nullとして返す場合があります。
* データは計測期間内のものに限られ、完全なライフタイムバリュー（LTV）はわかりません。

SKANのモデル推定データは、次の情報を提供することで、これらの制約を補います。

* Null値に代わるモデル推定のコンバージョン値。
* モデル推定の収益とイベント発生回数。
* アプリとキャンペーンのLTVパフォーマンスの、より全体的な把握。

モデル推定指標には、次のものがあります。

* 収益
* イベント数
* eCPA
* ARPU
* ROI
* ROAS

<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data">SKANのモデル推定データについて詳しく見る</Anchor>

</Accordion>

<div id="appsflyer-attribution-vs-skan-attribution" />

<Accordion title="AppsFlyerアトリビューションとSKANアトリビューションの比較">

SKANの指標は、AppsFlyerのアトリビューションモデルで取得できる指標とは異なります。主な原因を次の表に示します。

定義：

* **時間：** デフォルトのアクティビティ期間を24時間とします（SKAN 4へのアップグレード後は48時間）。
* **SDK：** アプリに実装されたAppsFlyer SDK。
* **ルール**：<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">AppsFlyerのアトリビューションモデル</Anchor>

<div id="attribution-framework-differences" />

#### アトリビューションの仕組みの違い

| 項目 | SKAN | AppsFlyer |
| --- | --- | --- |
| 対応するアトリビューション方法 | AppleのSKANによる、クリックスルーアトリビューションとビュースルーアトリビューション。 SKANに対応するアドネットワークやSRNの、アプリ間キャンペーンのトラフィックが含まれます。 | <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">**AppsFlyerのアトリビューションモデル**</Anchor>**は、複数のアトリビューション方法やシナリオに対応しています。**<ul><li>モバイルWeb</li><li>ビュースルー</li><li>クリックスルー</li><li>App Clips</li><li>Webアトリビューション</li><li>Apple Search Ads</li><li>オウンドメディア</li><li>SRNのトラフィック（同意したユーザー）</li><li>その他</li></ul> |
| 主なデータソース | <ul><li>SKANポストバック</li><li>SDK</li></ul> | SDKと関連ソリューション。  例：サーバー間イベント。 |
| データの更新頻度 | <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#skan">SKANのデータ更新頻度。</Anchor> | ユーザーがアプリを起動・使用すると、リアルタイムで更新されます。 |
| タイムゾーン | UTC | アプリ固有のタイムゾーン。 |
| インストール時刻 | iOSポストバックの到着時刻から算出されます。 | SDKが報告します。 |
| アクティビティ期間 | アプリの起動から始まる、固定の計測期間内のユーザーアクティビティです。 | インストール日から現在までのLTVデータが含まれます。<br /><br />同程度の計測期間で比較するには、コホートを使用して、Day 0、Day 1、またはその両方にデータを限定します。<br /><br />コホートのDay 0のアクティビティ期間は、24時間未満になる点に注意してください。たとえば、ある日の18:00にインストールしたユーザーの場合、Day 0のアクティビティ期間は6時間です。 |
| インストールの報告元 | <ul><li>**SKAN**：非オーガニックのインストールと再ダウンロードのみが対象です。</li><li>**SDK**：すべてのインストールが報告されます。指標の計算には初回インストールのみがカウントされます。つまり、リアトリビューションは除外されます。</li></ul> | SDKはすべてのインストールを報告し、ルールに従って初回インストールとリターゲティングによる再インストール（リアトリビューション）に分類します。 |
| 広告データの粒度 | キャンペーン、広告セット、広告セットID、広告、広告ID。 | 全階層：キャンペーン、キャンペーンID、広告セット、およびチャネルやパートナーなどの追加パラメータ。 |
| 再ダウンロードと再インストールの違い | 再ダウンロードは、特定のApple IDのユーザーによる操作を指します。リアトリビューションと同義ではありません。 | リターゲティング（リエンゲージメントとリアトリビューション）は、リターゲティングダッシュボードに反映されます。再ダウンロードと同義ではありません。 |

<div id="metric-differences" />

#### 指標の違い

| 指標 | SKAN | 従来のアトリビューション |
| --- | --- | --- |
| 非オーガニックインストール | AppsFlyerが受信した、有効なiOSポストバックの数です。<br /><br />AppsFlyerとのSKAN連携が完了していないアドネットワークからは、ポストバックを受信しません。<br /><br />そのため、非オーガニックインストールが少なく、オーガニックインストールが多くカウントされる場合があります。 | <ul><li>SDKが報告します。</li><li>メディアソースにアトリビューションされます。</li><li>ルールに従ってカウントされます。</li></ul> |
| オーガニックインストール | SDKのインストール数からSKANのインストール数を差し引いた値です。 | <ul><li>SDKが報告します。</li><li>どのメディアソースにもアトリビューションされていません。</li><li>ルールに従ってカウントされます。</li></ul> |
| 収益 | **非オーガニック**：SKANポストバックで報告された収益です。<br /><br />**オーガニック：** SDKのアプリ内イベントで報告された収益から、非オーガニック収益を差し引いた値です。**注意**：オーガニック指標は、常に利用できるわけではありません。[詳しく見る](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#traits-and-limitations)。 | <ul><li>SDKとサーバー間APIが報告します。</li></ul> |
| 広告収益 | <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#recording-ad-revenue">利用可能</Anchor> | ユーザーレベルの広告収益は、IDFVに基づいてアトリビューションされます。 |
| ROI/ROAS | 計測期間中の収益です。 | <ul><li>LTV</li><li>ユーザー獲得キャンペーンとリターゲティングキャンペーンの指標です。</li></ul> |

</Accordion>

<div id="faq-skan-discrepancies" />

<Accordion title="よくある質問 ｜ SKANの差異">

| 理由 | 差異に関する質問と回答 |
| --- | --- |
| A | **質問：AppsFlyerのダッシュボードとアドネットワークのダッシュボードで、コンバージョン数が異なるのはなぜですか？**<br /><br />**回答**：差異には次の理由があります。<ul><li>**インストール日とポストバック到着日の違い：**<ul><li>AppsFlyer：iOSポストバックの到着時刻、計測期間の長さ、ポストバックの遅延時間を考慮した計算式で、インストール日を算出します。</li><li>アドネットワーク：通常、iOSポストバックの到着時刻を調整せず、そのままインストール日として使用します。</li><li>この違いを解消するには、ダッシュボードで**ポストバック到着日を基準に表示**するオプションを使用してください。</li></ul></li><li>**ポストバックの検証：** AppsFlyerは受信したiOSポストバックを検証し、Appleの署名が有効であることを確認します。アドネットワークが無効なポストバックを送信し、AppsFlyerがそれを除外している場合があります。</li><li>**ポストバックの欠落**：アドネットワークは、iOSポストバックをAppsFlyerに送信する必要があります。 AppsFlyerはデバイスからポストバックを直接受信しません。ポストバックが欠落していても、AppsFlyer側では検知できません。</li></ul> |
| B | **質問**：<Anchor target="_blank" href="/marketers/ja/docs/skan-aggregated-performance-report-api">**SKAN performance API**</Anchor>**とダッシュボードのデータは、**<Anchor target="_blank" href="/marketers/ja/docs/skan-aggregated-postback-arrival-date-api">**SKAN aggregate postback API**のデータとどのように異なりますか？</Anchor><br /><br />**回答**：postback APIの日付範囲は、AppsFlyerがポストバックを受信した日付に基づきます。 performance APIの日付範囲は、理由Aの説明に従って算出したインストール日に基づきます。 |
| C | **質問：すべてのアドネットワークが地域を報告しますか？**<br /><br />**回答：** いいえ。 |
| D | **質問：オーバービューダッシュボードとSKANダッシュボードで差異が生じるのはなぜですか？**<br /><br />**回答：** 差異の主な理由については、前のセクションを参照してください。 |

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特性と制限事項">

| 特性 | 補足 |
| --- | --- |
| モデル推定のイベント発生回数 | <ul><li>モデル推定イベントは、[モデル推定指標とNull CV](/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#modeled-metrics-and-null-cv)で説明した計算式に基づきます。</li><li>この計算式は、データの行ごとに適用されます。このため、あるメディアソースのモデル推定イベント数と、その配下のキャンペーンのモデル推定イベント数の合計に、差異が生じる場合があります。</li></ul> |
| ポストバック到着日 | 日付範囲の終了日として指定できるのは、最後のインストールが記録された日までです。 |
| オーガニックデータ | <ul><li>**オーガニック収益**は、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#fixed-modes">固定</Anchor>モードまたは従来のモードの「収益」でのみ利用できます。</li><li>**オーガニックのアプリ内イベント**は、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#fixed-modes">固定</Anchor>モードまたは従来のモードの「コンバージョン」でのみ利用できます。</li><li>**従来以外のモード**（<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#skan-4">SKAN4</Anchor>、カスタムエンコード、デコードの各モード）では、オーガニックデータはインストールのみ利用できます。</li><li>オーガニックデータの確認にはSSOTの使用をご検討ください。SSOTは、SKANでアトリビューションされたイベントと、AppsFlyerのモデルでアトリビューションされたイベントの重複を排除します。</li><li>AppsFlyerのアトリビューションデータ（オーガニックと非オーガニックの新規インストール）からSKANのアトリビューションデータ（非オーガニックインストール）を差し引いた結果がマイナスになる場合、SKANダッシュボードのオーガニックインストール数には0が表示されます。</li></ul> |
| 過去のデータ | 取得可能なコンバージョンデータ：2020年11月1日以降 |
| 通貨 | <Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定ページ</Anchor>の設定に従い、米ドルまたはアプリ固有の現地通貨で表示されます。 |
| タイムゾーン | SKANが報告したデータでは、インストールとイベントはUTCで表示されます。ただし、MetaとGoogleのSKANデータには、それぞれのMetaアカウントとGoogleアカウントで設定したタイムゾーンが使用されます。 |
| SKANバージョンによるフィルタリング | 一部のメディアパートナーでは、**不明**と表示されます。これは、現時点でそのフィールドが提供されていないためです。<ul><li>Google</li><li>Meta<br />その他：SKANダッシュボードは、コスト、クリック、インプレッションなどのアトリビューション前の指標にも対応しています。これらの指標はバージョン別に分類できないため、別の行に表示されます。</li></ul> |
| Apple Search Ads | Apple Search Adsは、キャンペーンレベルのデータを共有しません。プレフィックスを必要とする代理店キャンペーンは、代理店ビューに表示されません。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyerのSKANソリューションガイド</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/about-att-and-skan">AppsFlyerのiOS 14関連の変更点</Anchor>

<div data-zendesk-anchors="dashboard-principles=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E4%BB%95%E7%B5%84%E3%81%BF 01H81P8JPZM24J0536GKBPNFMJ=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E4%BB%95%E7%B5%84%E3%81%BF skan-dashboard-view-options=skan%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3 01H81P8JPZC5K0KZR64P084N4W=skan%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E8%A1%A8%E7%A4%BA%E3%82%AA%E3%83%97%E3%82%B7%E3%83%A7%E3%83%B3 dashboard-use=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 01H81P8JPZGSHQVMG27YEJPARH=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 01H81P8JPZ93G4EQY343SV2B1Q=dashboard-settings 01H81P8JPZV5F4VCZHR537HREH=filter-options 01H81P8JQ0KRGXWCVT82YW30CS=headline-metrics 01H81P8JQ0ETB0W3SGS56CBCX8=charts 01H81P8JQ0KK1NMRGFR0GBX4EK=metrics 01H81P8JQ0ZKGTRWNW95D015Z7=modeled-metrics-and-null-cv 01H81P8JQ18NGP8Z74D02DMQ7P=appsflyer-attribution-vs-skan-attribution attribution-framework-differences=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF%E3%81%AE%E9%81%95%E3%81%84 01H81P8JQ1VTYX3382WDXDMVT3=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF%E3%81%AE%E9%81%95%E3%81%84 metric-differences=%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%95%E3%81%84 01H81P8JQ1M8M9TSHF0C12Z2QE=%E6%8C%87%E6%A8%99%E3%81%AE%E9%81%95%E3%81%84 faq%E2%80%94skan-discrepancies=faq-skan-discrepancies 01H81P8JQ157YYNX9C527ES4C8=faq-skan-discrepancies 01H81P8JQ1T3DE29Y14VARKASK=traits-and-limitations h_01HE7SWGPWNWG26CEN40VSTA9J=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
