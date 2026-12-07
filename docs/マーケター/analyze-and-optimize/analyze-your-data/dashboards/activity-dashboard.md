---
title: アクティビティダッシュボード
metadata:
  keywords:
    - activity report
    - Advertisers
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2016-01-12T15:50:15Z'
  edited_at: '2026-11-26T18:36:07Z'
  id: 207602503
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/207602503
---
> **概要：** 指定した期間のアプリのアクティビティ、エンゲージメント、アプリ内の指標を確認できます。当日の指標はリアルタイムで更新されます。

<Image align="center" alt="ActivityDB.png" src="https://files.readme.io/8150eafc018c83ae2b1030702129bda12419dfac60eb8664187c2acd66136df3-4420170646289.png" />

<div id="activity-dashboard" />

## アクティビティダッシュボード

* オーガニックと非オーガニックのトラフィックが含まれます。
* 日付範囲はイベントの発生日に適用され、<Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTVベースではありません</Anchor>。
* データの更新頻度：
  * **当日**：<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#continuous-aka-realtime">継続</Anchor>。例：DAU、セッション数、収益
  * **平均値：** 日次。例：MAU、平均DAU、平均MAU
* 地域フィルターは、インストール時のユーザーの所在地に適用されます。

<div id="tip" />

> 👍 **ヒント**
>
> アクティビティダッシュボードについて、さらに詳しく知りたいですか？ <Anchor target="_blank" href="https://elevate.appsflyer.com/learn/course/7802/play/18621/the-activity-dashboard">AppsFlyer Learning Portalの短い解説コース</Anchor>をご覧ください。

<div id="dashboard-features-and-layout" />

## ダッシュボードの機能と構成

<div id="metric-definitions" />

<Accordion title="指標の定義">

<Table>
  <thead>
    <tr>
      <th>
        指標
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="dau"></span>
        DAU
      </td>
      <td>
        * 日次アクティブユーザー数：その日にアプリを1回以上起動したユニークユーザーの数。
        * DAUはセッションに基づいて集計されます。
        * <Anchor target="_blank" href="/marketers/ja/docs/unique-users">ユニークユーザーの詳細</Anchor>
      </td>
    </tr>
    <tr>
      <td><span id="average-dau"></span>
        平均DAU
      </td>
      <td>
        選択した期間における、1日あたりの日次アクティブユーザー数の平均。

        例：平均DAUの計算

        > 📄
        >
        > |  | 日曜日 | 月曜日 | 火曜日 |
        > | --- | --- | --- | --- |
        > | <span id="daily-active-unique-users"></span>日次アクティブユニークユーザー数 | 10 | 12 | 8 |
        >
        >
        >
        > **平均DAU** = (10+12+8)/3= 10。
      </td>
    </tr>
    <tr>
      <td><span id="mau"></span>
        MAU
      </td>
      <td>
        月次アクティブユーザー数：

        * **詳細：** 過去31日間にアプリを1回以上起動したユニークユーザーの数。同じユーザーは1回のみカウントします。
        * **全体概要：** 暦月内にアプリを1回以上起動したユニークユーザーの数。同じユーザーは1回のみカウントします。
      </td>
    </tr>
    <tr>
      <td><span id="daumau-rate"></span>
        DAU/MAU率
      </td>
      <td>
        * ユーザーが繰り返しアプリを利用している度合いを示す指標です。 DAU/MAU率が50%の場合、平均的なユーザーが過去31日のうち15日間アプリを起動したことを意味します。
        * DAU/MAU率は、ユーザーのアプリへの定着度を表し、リテンションの状況を把握するのに役立ちます。
      </td>
    </tr>
    <tr>
      <td><span id="revenue"></span>
        収益
      </td>
      <td>
        選択した期間に発生した収益。アプリ内購入の収益（レポートされている場合）と広告収益で構成されます。
      </td>
    </tr>
    <tr>
      <td><span id="arpdau"></span>
        ARPDAU
      </td>
      <td>
        日次アクティブユーザーあたりの平均収益。  
        計算式：（Day [n]の収益 / Day [n]のDAU）の全日分の合計 / 日数。

        <div id="h_01HHYHP1HFZBRTWB8MJ1F6XKZS" />

        > 📄 **例：ARPDAUの計算**
        >
        > | 日 | その日の収益（$） | DAU | 1日あたりの平均ユーザー収益（$） |
        > | --- | --- | --- | --- |
        > | <span id="day-1"></span>1日目 | 10 | 5 | 2 |
        > | <span id="day-2"></span>2日目 | 16 | 4 | 4 |
        > | <span id="day-3"></span>3日目 | 30 | 5 | 6 |
        > |  |  | 合計： | 12 |
        > |  <span id="::4eb0b020"></span>|  | 日数 | 3 |
        > |  <span id="::b35cc38c"></span>|  | **ARPDAU** | 4 |
      </td>
    </tr>
    <tr>
      <td><span id="sessions"></span>
        セッション数
      </td>
      <td>
        選択した日付範囲内のセッション数（アプリからレポートされている場合）
      </td>
    </tr>
    <tr>
      <td><span id="installs"></span>
        インストール数
      </td>
      <td>
        指定した日付範囲内のインストール数
      </td>
    </tr>
    <tr>
      <td><span id="average-ecpi"></span>
        平均eCPI
      </td>
      <td>
        インストールあたりの平均コスト。注意：インストール数はUAのインストール数ですが、コストはUAとリターゲティングを統合した値です。
      </td>
    </tr>
    <tr>
      <td><span id="conversion-rate"></span>
        コンバージョン率
      </td>
      <td>
        クリックからインストールに至った割合。**注意**：インストール数はUAのインストール数ですが、クリック数はUAとリターゲティングを統合した値です。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="detailed-tab" />

<Accordion title="詳細タブ">

詳細分析タブは、主要指標、アクティビティの推移、アクティビティの概要の各セクションで構成されます。

<table><tbody><tr><td colspan="2"><h4><strong><span id="headline-metrics"></span>主要指標</strong></h4></td></tr><tr><td> </td><td><img alt="ActivityHeadLines_us-en__1_.png" src="https://files.readme.io/a4f1a5316eeacf0f635bbeadf52d490dd0276bb8a1fe9c0e32db7008d11d044b-360012584838.png"/></td></tr><tr><td> </td><td><p><strong>平均アクティブユーザー数</strong></p><ul><li>平均DAU：指定した期間における、日次アクティブユーザー数の平均。</li><li>平均MAU：指定した期間における、月次アクティブユーザー数の平均。選択した期間の各日から過去31日間を対象に値を求め、その移動平均として算出します。注意：3月など特定の月のMAUを確認する場合は、日付範囲をその月の最終日（例：3月31日）のみに設定し、平均MAUの値を確認してください。</li></ul></td></tr><tr><td> </td><td> <strong>総インストール数：</strong>オーガニックと非オーガニックに分けて表示されるインストール数</td></tr><tr><td> </td><td> <strong>総セッション数</strong>：オーガニックユーザーと非オーガニックユーザーに分けて表示されるセッション数</td></tr><tr><td> </td><td> <strong>総収益</strong>：オーガニックユーザーと非オーガニックユーザーのそれぞれに紐づく収益</td></tr><tr><td colspan="2"><h4> <br/><strong><span id="activity-trends"></span>アクティビティの推移</strong><br/> </h4></td></tr><tr><td> </td><td><p> <strong>比較線付きの推移グラフ</strong></p><p><img alt="TrendLinWithComp_us-en.png" src="https://files.readme.io/b9edb3e409dc13bc72aebdccdc499fa2dcd9abf4549fb0170bf0cdc7036eee15-360012507997.png"/></p><ul><li>推移グラフには、KPIまたはアプリ内イベントに関連する指標が表示されます。</li><li>「<strong>前の期間と比較</strong>」を有効にすると、比較用の推移線を追加できます。比較する期間は、日、週、月、四半期、年から選択できます。</li><li>例えば「月」を選択すると、グラフ内の各日の値を前月の同じ日と比較します。 </li></ul><p>利用できるKPI：</p><ul><li><span>DAU</span></li><li><span>MAU</span></li><li><span>収益</span></li><li><span>ARPDAU</span></li><li><span>セッション数</span></li><li><span>DAU/MAU率</span></li></ul><p><span>利用できるアプリ内イベントの指標： </span></p><ul><li><span>回数</span></li><li><span>ユニークユーザー数</span></li><li><span>収益</span></li></ul></td></tr><tr><td colspan="2"><h4> <br/><strong><span id="activity-summary-table"></span>アクティビティの概要テーブル</strong> </h4></td></tr><tr><td> </td><td><p>アクティビティの概要テーブルには、以下の特徴があります。</p><ul><li>インプレッション数、クリック数、インストール数などのデータを、最大50件のメディアソースについて表示します。（すべてのデータを取得するには、<a href="./master-api-user-acquisition-metrics-via-api" target="_blank">Master API</a>または<a href="./pivot-table-user-metrics" target="_blank">Pivotを使用してください。）</a> </li><li>セッション数に基づいて並べ替えられます。</li><li>キャンペーン単位まで詳細を確認できます。それより下の階層に掘り下げることはできません。</li><li>DAUのうち、新規ユーザーと既存ユーザー（DAUからインストール数を引いた数）がそれぞれどのくらいを占めるかを確認するのに役立ちます。</li></ul><p><span>概要テーブルを使用するには：</span></p><ul><li><span>フィルターとグループ化のフィールドを使用して、表示データを絞り込みます。</span></li><li><span>列見出しをクリックすると、その列で並べ替えられます。</span></li><li> <strong>アプリ内イベント</strong>のフィルターで、特定のアプリ内イベントに絞り込めます。</li><li>表示タイプは、以下から切り替えられます。<ul><li> <strong>概要：</strong>選択したすべてのアプリ内イベントの合計</li><li> <strong>アプリ内イベント：</strong>アプリ内イベント別の内訳</li></ul></li></ul></td></tr></tbody></table>

</Accordion>

<div id="highlevel-tab-previous-twelvemonths" />

<Accordion title="全体概要タブ ｜ 過去12か月">

<Image align="center" alt="ActivityHiLevel.png" src="https://files.readme.io/42636f5b13dca3a2209ea295c02e784175dfc92a2523c861220b87baed859541-4420194466065.png" />

過去12か月間のアプリのアクティビティの成果を概観できるタブです。以下のグラフが表示されます。 

* アクティブユーザー数と収益
* 月次の粗利益：収益、コスト、粗利益

</Accordion>

<div id="specifications-and-limitations" />

## 仕様と制限事項

| 仕様 | 補足 |
| --- | --- |
| データの更新頻度 | <ul><li>**指標：** リアルタイム。以下の画像を参照してください。</li><li>**平均値の指標**：日次。以下の画像を参照してください。**注意**：1日分のデータが揃っていないことによる平均値の偏りを避けるため、平均値の指標はリアルタイムでは算出されません。日付範囲に当日が含まれる場合は、以下のようになります。<ul><li>当日のみを選択した場合：平均値は表示されません。</li><li>当日を含む期間を選択した場合：当日のデータを除いて平均値が算出されます。</li></ul></li><li>**前日のデータ処理：** 前日分のデータ処理は、UTCの午前0時に開始されます。 UTCより遅いタイムゾーン（UTC-）を使用するアプリでは、処理開始時点で現地の1日がまだ終わっていないため、最初に表示されるデータが不完全になる場合があります。残りのデータは翌日に処理され、反映されます。</li><li>**広告収益：** <Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution#data-freshness">記録に時間差があり</Anchor>、以下の日付でレポートされます。<ul><li>集計レベルのデータ：Day 1（データを取得した日）。</li><li>ユーザーレベルのデータ：Day 0（広告が表示された日）。</li></ul></li></ul>![Whats_realtime.png](https://files.readme.io/39969fe7395e1b22910aed5d6ca61f6b5603171650f0d0ce88218a2491c02cc5-4407209143953.png) |
| アンインストール | 非対応 |
| リターゲティング | 2025年2月1日以降、すべてのアクティビティ指標は、UAとリターゲティングを統合したデータです。ただし、2025年2月1日より前の以下の指標には、UAトラフィックのデータのみが含まれます。<ul><li>総セッション数</li><li>DAU</li><li>MAU</li><li>DAU/MAU</li><li>ARPDAU</li><li>コスト</li><li>クリック数</li><li>インプレッション数</li><li>コンバージョン率</li><li>eCPI</li></ul>利用できるのは統合ビューのみです。UAのみ、またはリターゲティングのみに切り替えることはできません。 |
| ARPDAU | アクティビティダッシュボードとPivotでは、ARPDAUに差異が生じる場合があります。 |
| 過去データ | <ul><li>3年間</li><li>全体概要タブ：1年間</li></ul> |
| 表示範囲 | <ul><li>最大2か月。それより長い期間を指定すると、2か月に短縮され、メッセージが表示されます。</li></ul> |
| 地域別のグループ化 | <ul><li>地域別の集計は、インストールが発生した地域に基づきます。</li><li>最大62の地域が表示されます。アクティビティのセッション数が多い順に選ばれます。</li></ul> |
| キャンペーン別のグループ化 | このグループ化は、特定のメディアソースを選択した後にのみ利用できます。 |
| ディメンションの値 | メディアソース、キャンペーン名、アセット名などのディメンションの値では、大文字と小文字が区別されます。例えば、結果を絞り込む際、「Facebook」と「facebook」は別々の項目として扱われます。大文字と小文字を区別せずに結果を確認するには、<Anchor target="_blank" href="/marketers/ja/docs/pivot-table-user-metrics">Pivotテーブル</Anchor>を使用してください。 |
| 代理店 | 代理店はアクティビティダッシュボードにアクセスできません。<Anchor target="_blank" href="/marketers/ja/docs/manage-data-access-permissions">詳細はこちら</Anchor> |
| 平均DAUと平均MAU | 平均DAUと平均MAUでは、同じユーザーが複数のグループにカウントされる場合があります。例えば、ネットワークA経由でアプリをインストールし、その後ネットワークB経由でエンゲージメントしたユーザーは、メディアソースやキャンペーンでグループ化すると、両方のネットワークに表示されます。このため、各値をそのまま合計すると重複が生じる可能性があります。正確な平均DAUや平均MAUの合計値は、テーブルの値を合計するのではなく、KPIの指標を参照してください。 |
| アドネットワーク | 一部のアドネットワークでは、アクティビティテーブルに1行ではなく2行表示される場合があります。その場合は、以下のように集計してください。<ul><li>インプレッション数、クリック数、コスト、コンバージョン数は、両方の行を合計します。</li><li>アクティビティのセッション数、アクティビティの収益、平均DAU、平均MAU、平均DAU/MAU率、ARPDAUは、どちらか一方の行の値のみを使用します。</li></ul> |
| 従来の「アトリビューションされないオーガニックのアプリ内イベント」モード | アプリで従来の**アトリビューションされないオーガニックのアプリ内イベント**モードを使用している場合、リアルタイムの**オーガニックのアクティブユーザー数**が想定より少なく表示されることがあります。当日が終了すると、値は自動的に修正されます。リアルタイムで最も正確な値を確認するには、**初回インストールモード**への切り替えを推奨します。  <br /><Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#unattributed-organic-inapps">アトリビューションされないオーガニックのアプリ内イベントモード</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#attributed-to-the-first-install">初回インストールモード</Anchor>の詳細をご確認ください。 |

<div data-zendesk-anchors="activity-dashboard=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HHYHP1HE8G5VA6GSAVTQDDDN=%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HHYHP1HEJHKQKCNC5R26ZE3J=%E3%83%92%E3%83%B3%E3%83%88 dashboard-features-and-layout=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E6%A9%9F%E8%83%BD%E3%81%A8%E6%A7%8B%E6%88%90 h_01HHYHP1HEBTACW6Q3MJ3QJJ95=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E6%A9%9F%E8%83%BD%E3%81%A8%E6%A7%8B%E6%88%90 h_01HHYHP1HESQBPYJWK81ZHQDVH=metric-definitions h_01HHYHP1HFZBRTWB8MJ1F6XKZS=%E4%BE%8Barpdau%E3%81%AE%E8%A8%88%E7%AE%97 h_01HHYHP1HFF92WQMQAFKWWNDJK=detailed-tab h_01HHYHP1HFNDXC2E55Q7PDE9WY=headline-metrics h_01HHYHP1HFZR9JN2H0RNAG1QTK=activity-trends h_01HHYHP1HFV8AZ2FYKJ300488A=activity-summary-table h_01HHYHP1HF6FCXPS2SHTH0RBXC=highlevel-tab-previous-twelvemonths specifications-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HHYHP1HFNJF4JJZY4CSVZ3GY=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
