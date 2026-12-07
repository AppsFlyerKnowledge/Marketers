---
title: ローデータレポートの概要
metadata:
  keywords:
    - LTV
    - raw data
    - uninstalls
    - AFI
    - Advertisers
    - Agencies
    - Premium Feature
    - Gray
    - Marketers
    - Raw Reports
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Agencies
    - Raw Reports
  created_at: '2016-03-21T08:32:06Z'
  edited_at: '2026-11-10T19:02:15Z'
  id: 209680773
  locale: ja
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/ja/articles/209680773
---
> **概要：** 行単位のデータ（ローデータ）には、インストール、アプリ内イベント、Webサイト訪問、Protect360でブロックされたインストール、広告収益の発生、パートナーに送信されたユーザーに関するポストバックなど、ユーザーに関連するイベントが記録されます。ローデータレポートは、ダウンロード、API、Data Lockerで取得できます。

<div id="raw-data-reportingtools-and-reports" />

## ローデータレポート ｜ 取得ツールとレポートの種類

ローデータレポートを使用すると、ユーザーの行動やジャーニーの分析、アドネットワークとのデータ照合、CRMやBIシステムのデータ拡充を行えます。ローデータを活用することで、アプリのパフォーマンスをより詳しく分析し、最適化・改善できます。

レポートは、各種の取得ツールを通じて提供されます。ツールごとに特性が異なり、適した用途も異なります。例えば、特定のアドネットワークのアカウントとデータを照合する場合は、必要に応じてデータ出力ページからレポートをダウンロードします。ユーザーのパフォーマンスデータをBIシステムに取り込む場合は、Data LockerやPull APIを使用してプログラムで取得します。

<div id="tip" />

> 👍 **ヒント**
>
> ローデータについて、さらに詳しく学びたい場合は、 <Anchor target="_blank" href="https://elevate.appsflyer.com/learn/course/7806/play/18629/viewing-and-understanding-your-raw-data">AppsFlyer Learning Portalの短い解説コース</Anchor>をご覧ください。

<div id="reporting-tools-characteristics-and-features" />

<Accordion title="レポート取得ツールの特性と機能">

このセクションに記載されているツールで、レポートを取得できます。

留意点：

* レポートの日付範囲は、イベントが実際に発生した日（アクティビティ日）を基準とします。集計レポートの日付範囲が<Anchor target="_blank" href="/marketers/ja/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV基準</Anchor>である点とは異なります。
* 各フィールドの説明は、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">データフィールド一覧</Anchor>を参照してください。

<div id="reporting-tools" />

#### レポート取得ツール

<table><thead><tr><th>ツール</th><th>説明</th><th>複数 / 単一アプリ（1）</th><th>データの更新頻度・反映時間（2）</th><th>スクリプトへの組み込み</th><th>タイムゾーン</th><th>通貨</th></tr></thead><tbody><tr><td><a href="./raw-data-export-page" target="_blank">ローデータ出力ページ</a></td><td><ul><li>管理画面からレポートをダウンロード</li><li>形式：CSVファイル</li></ul></td><td>単一</td><td>継続的に更新</td><td><span><strong>x</strong></span></td><td>アプリ固有</td><td>アプリ固有</td></tr><tr><td><a href="./pull-api-raw-data" target="_blank">Pull API\*</a></td><td><ul><li>API呼び出しでレポートをダウンロード。</li><li>形式：CSVファイル</li></ul></td><td>単一</td><td>継続的に更新</td><td><span>✓</span></td><td><ul><li>選択可能</li><li>デフォルト：UTC</li></ul></td><td><ul><li>選択可能</li><li>デフォルト：USD</li></ul></td></tr><tr><td> <a href="./data-locker-for-marketers" target="_blank">Data Locker</a> <span><strong>P</strong></span> </td><td><ul><li> <a href="./data-locker-cloud-service-setup" target="_blank">クラウドのバケット</a>にデータをストリーミング配信 </li><li>データ量の制限なし</li><li>データ取得可能期間：14日間。</li><li>形式：CSVまたはparquet</li></ul></td><td>複数</td><td>数時間の遅延で継続的に更新</td><td><span>✓</span></td><td>UTC</td><td>USD </td></tr><tr><td> <a href="./push-api-streaming-raw-data" target="_blank">Push API<span></span></a> <span><strong>P</strong></span> </td><td><ul><li>ユーザージャーニーのデータ（インストール、アプリ内イベント、リターゲティング、SKAN）を自社サーバーにリアルタイムで送信。</li><li>形式：JSONまたはクエリパラメータ</li></ul></td><td>同じエンドポイントを使用可能</td><td>AppsFlyerでイベントが記録されてから数分後</td><td><span>✓</span></td><td>UTC + アプリ固有</td><td>USD + アプリ固有</td></tr><tr><td> <a href="./conversion-data-payloads-and-scenarios" target="_blank">SDKのコンバージョンデータ</a>（3）</td><td><ul><li>アプリ内でアトリビューションのコンバージョンデータを取得。</li><li>形式：JSON</li></ul></td><td>該当なし</td><td>SDKのコンバージョンデータでは、アプリの初回起動から最大8秒でユーザーのアトリビューションデータを取得します（AppsFlyerのサーバーで最大5秒、それに加えて通信経路全体のネットワーク遅延）。</td><td><span>✓</span></td><td>UTC</td><td>該当なし</td></tr><tr><td colspan="7"> <strong>注意と略語：</strong><br/>（1）複数アプリへの対応。<br/>（2）一部のレポートは日次更新のため、実際の更新頻度・反映時間はレポートによって異なります。<br/>（3）SDKのコンバージョンデータでは、アプリの初回起動から最大8秒でユーザーのアトリビューションデータを取得します（AppsFlyerのサーバーで最大5秒、それに加えて通信経路全体のネットワーク遅延）。そのため、この方法は最も精度が低くなります。<br/><span><strong>（P）</strong></span><span>プレミアム機能</span><br/><a href="./report-generation-quotas-rate-limitations" target="_blank">（\*）レポート生成数の上限が適用されます</a> </td></tr></tbody></table>

<div id="tool-limitations" />

#### ツールの制限事項

<table><thead><tr><th>制限事項 </th><th>Pull API（\*）</th><th>Push API</th><th>Data Locker</th><th>SDKの<br/>コンバージョンデータ</th></tr></thead><tbody><tr><td>データ量の上限</td><td>1回の呼び出しにつき100万行</td><td>該当なし</td><td>該当なし</td><td>該当なし</td></tr><tr><td>データの選択項目</td><td>データの種類を選択。フィールドの選択肢は限定的</td><td>データの種類、フィールド、アプリ内イベントを選択</td><td>データの種類、フィールド、アプリ内イベントを選択</td><td>なし</td></tr><tr><td>データ取得可能期間</td><td>90日間</td><td>該当なし</td><td>14日間 </td><td>ユーザーのライフタイム全体（SDKで取得可能）</td></tr><tr><td colspan="5"><a href="./report-generation-quotas-rate-limitations" target="_blank">（\*）レポート生成数の上限が適用されます</a></td></tr></tbody></table>

<div id="integration-considerations" />

#### 導入時の検討事項

| 検討事項 | Pull API | Push API | Data Locker | SDKの  <br />コンバージョンデータ |
| --- | --- | --- | --- | --- |
| サーバー側の開発 | 任意 | 必須 | 任意 | 任意 |
| データ処理の必要性 | 任意 | 必須 | 任意 | 任意 |
| データ損失のリスク | なし | あり（受信サーバーが停止した場合） | なし | 小（アドネットワークの応答が遅延した場合） |
| クライアント・サーバーの処理コスト | なし | 高い | 低い | なし（サーバーにデータを送信する場合を除く） |
| クライアント・サーバーの保守 | なし | 高い | 低い | なし（サーバーにデータを送信する場合を除く） |
| データ形式 | CSVファイル | JSONまたはクエリパラメータ | CSVまたはparquet | JSON |

</Accordion>

ローデータのレコードは、発生した文脈に応じてレポートにまとめられます。例えば、非オーガニックインストールやオーガニックアプリ内イベントなどです。ここでは、説明のためにレポートを以下のように分類します。

* **ユーザージャーニー：** ユーザーのアプリ利用の流れやエンゲージメントを追跡するために使用します。  
  例：クリック > インストール > アプリ内イベント > アンインストール。
* **機能別：** 特定のAppsFlyer機能に関連する、主要なユーザージャーニーには含まれないレポートです。例えば、アドネットワークへのポストバック、不正・検証ルールのレポート、ユーザーレベルの広告収益レポートなどがあります。

<div id="report-fields" />

<Accordion title="レポートのフィールド">

<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">ローデータ</Anchor>のフィールド一覧には、ユーザージャーニーレポートのフィールドと、一部の機能別レポートのフィールドが含まれます。それぞれの基本的な構成は、以下のとおりです。

* **ユーザージャーニー：**
  * 共通のフィールドで構成されます。
  * 値が入力されるフィールドは、ユーザージャーニーの文脈によって異なります。例えば、非オーガニックのレポートには、ユーザーの獲得元としてアトリビューションされたメディアソースが含まれます。 オーガニックのレポートにはメディアソースがないため、アトリビューション関連のフィールドには値が入力されません。
* **機能別**：独自のフィールドで構成されるか、ユーザージャーニーのフィールドに、その機能に関連するフィールドが追加されます。例えば、SKAdNetworkレポートには独自のフィールドがあります。一方、ポストバックレポートには、ユーザージャーニーのフィールドに加えて、パートナーへのポストバック送信に関するフィールドが含まれます。

**ヒント**レポートを理解するには、実際のレポートを見るのが効果的です。<Anchor target="_blank" href="/marketers/ja/docs/raw-data-export-page">データ出力ページ</Anchor>からレポートをダウンロードできます。

分かりやすくするため、ユーザージャーニーのフィールドは文脈ごとにグループ分けしています。

<div id="user-journey-raw-data-field-groups" />

#### ユーザージャーニーのローデータフィールドグループ

| フィールドグループ | オーガニックユーザーへの適用 | フィールドの例 |
| --- | --- | --- |
| アプリ | はい | アプリID、アプリ名、アプリのバージョン、SDKのバージョン、ATT |
| アトリビューション | インストール時刻を除き、適用されない | インストール時刻、アトリビューション対象のタッチ時刻、メディアソース、キャンペーン、広告セット、広告、パートナー、リターゲティングコンバージョンの種類 |
| アシストアトリビューション | なし | アシストしたパートナー、マッチタイプ |
| デバイス情報 | はい | 広告ID、GAID、OAID、デバイスの種類、顧客ユーザーID |
| デバイスの位置情報 | はい | IPアドレス、都市、国 |
| イベント | はい | アプリ内イベントレポートで値が入力されるフィールド：<br /><br />イベント名、イベント値、イベント収益 |

</Accordion>

<div id="user-journey-reports" />

## ユーザージャーニーレポート

<Image align="center" alt="Raw_data_-_User_acquisition_.png" src="https://files.readme.io/319da2a6a5567d6cfe4a74337279e67e0bdcdb063e62ecacde5eb4293a98a1a2-36317497158033.png" />

<div id="user-journey-basics" />

<Accordion title="ユーザージャーニーの基本">

ユーザージャーニーレポートには、ユーザーのライフタイム全体で発生したイベントの収集データが含まれます。データは、以下の基準でレポートに分けられます。

* ユーザーの流入元：オーガニックまたは非オーガニック
* ジャーニーの文脈：
  * アプリのインストール前に発生した広告エンゲージメント（インプレッションとクリック）
  * ユーザー獲得
  * リターゲティング

**ユーザー獲得（UA）レポートには、以下が含まれます。**

* 広告に接触した*見込みユーザー*による、インストール前のインプレッションとクリック。
* インストールイベント。
* その後にユーザーが実行したアプリ内イベント。

**リターゲティングレポートには、以下が含まれます。**

* ユーザーのリターゲティング時に発生したインプレッションとクリック。
* コンバージョンイベント：リエンゲージメントまたはリアトリビューション。
* リエンゲージメントの一環として、その後に実行されたアプリ内イベント。留意点：
  * リターゲティングデータは常に非オーガニックです。
  * リターゲティングのアプリ内イベントは、UAとリターゲティングの両方のアプリ内イベントレポートに含まれます。<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">リターゲティングの二重アトリビューション</Anchor>の仕組みを参照してください。

    <Image align="center" alt="Raw_data_-_Retargeting.png" src="https://files.readme.io/717f6e43ca3b224ead9e3e1c5f9b277d2f21dbc1fe3b4c217ebf4bdbc539bab7-36317470735249.png" />

ユーザージャーニーを追跡するには、インストールやアプリ内イベントなど、確認したい過程に関連するレポートを結合します。結合後、AppsFlyer ID、イベント時刻、レポートの種類で並べ替えます。これにより、特定のユーザーのイベントを時系列で確認し、ユーザージャーニーを把握できます。

</Accordion>

<div id="user-journey-report-availability" />

<Accordion title="ユーザージャーニーレポートの利用条件">

* 利用できるレポートは、ご契約のプランによって異なります。
* 各レポートには、表に示すとおり、オーガニックユーザー、非オーガニックユーザー、またはその両方が含まれます。
* 過去のローデータレポートには、取得ツールとデータの取得元に応じた保持ポリシーが適用されます。通常、過去90日分のデータを取得できます。**注意**集計データには保持ポリシーは適用されません。

<div id="user-journey-reports-1" />

#### ユーザージャーニーレポート

<table><thead><tr><th>カテゴリ</th><th>Data Locker限定</th><th>レポートの対象</th><th>オーガニック</th><th>非オーガニック</th></tr></thead><tbody><tr><td>ユーザー獲得</td><td><span>✓</span></td><td>クリック</td><td colspan="2">該当なし</td></tr><tr><td>リターゲティング</td><td><span>✓</span></td><td>リターゲティングキャンペーンのクリック </td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>ユーザー獲得</td><td><span>✓</span></td><td>インプレッション</td><td colspan="2">該当なし</td></tr><tr><td>リターゲティング</td><td><span>✓</span></td><td>リターゲティングキャンペーンのインプレッション</td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>ユーザー獲得</td><td>-</td><td>インストール </td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>ユーザー獲得</td><td>-</td><td>アプリ内イベント </td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>ユーザー獲得</td><td>-</td><td>アトリビューションされた広告収益</td><td>-</td><td><span>✓</span></td></tr><tr><td>ユーザー獲得</td><td>-</td><td>オーガニック広告収益</td><td><span>✓</span></td><td>-</td></tr><tr><td>リターゲティング</td><td>-</td><td>リターゲティング広告収益</td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>リターゲティング</td><td>-</td><td>リターゲティングコンバージョン（リエンゲージメントとリアトリビューション）</td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>リターゲティング</td><td>-</td><td>リターゲティングアプリ内イベント（リエンゲージメントとリアトリビューション）</td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>リターゲティング</td><td><span>✓</span></td><td>リターゲティングセッション（リエンゲージメントとリアトリビューション）</td><td colspan="2">リターゲティングは常に非オーガニック</td></tr><tr><td>ユーザー獲得</td><td><span>✓</span></td><td>セッション</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>ユーザー獲得</td><td>-</td><td>非オーガニックアンインストール </td><td>-</td><td><span>✓</span></td></tr><tr><td>ユーザー獲得</td><td>-</td><td>オーガニックアンインストール</td><td><span>✓</span></td><td>-</td></tr><tr><td>ユーザー獲得</td><td><span>✓</span></td><td>クロスプラットフォームのエンゲージメント</td><td><span>✓</span></td><td><span>✓</span></td></tr></tbody></table>

</Accordion>

<div id="user-journey-report-descriptions" />

<Accordion title="ユーザージャーニーレポートの説明">

<div id="clicks-and-impressions" />

#### クリックとインプレッション

| レポート | 特徴 |
| --- | --- |
| 発生する状況 | ユーザーがキャンペーンに接触し、広告をクリックまたは閲覧します。 |
| 特徴 | ユーザーが広告をクリックまたは<Anchor target="_blank" href="/marketers/ja/docs/measure-view-through-engagements#set-impression-links">閲覧</Anchor>した際のアトリビューションリンクとHTTPヘッダーが記録されます。 |
| 活用例 | <ul><li>アプリの起動（インストール、リアトリビューション、リエンゲージメント）につながっていないキャンペーンを最適化する。</li><li>別のキャンペーンで、これらのユーザーをリターゲティングする。</li></ul> |
| レポートのサンプル | <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRcNRnKgPP5ZRL51o3b9PDhbFv6VFG7xe9xHqCsIC7HwqO2ERLV5dh4bS7pr-WONxpUXvsCc64eTzzN/pub?gid=1036692270&single=true&output=csv">クリック</Anchor> |
| 備考 | SRNのデータは利用できません。 |
| データが制限されるユーザー | プライバシー上のルールにより、インプレッションやクリックのデータが制限される（ユーザー識別子が含まれない）場合や、データ自体を取得できない場合があります。取得の可否は、メディアソースとプラットフォームによって異なります。 |

<div id="installs-and-retargeting-conversions" />

#### インストールとリターゲティングコンバージョン

<table><thead><tr><th rowspan="2">レポート名 </th><th rowspan="2"><p>ユーザー獲得：インストール</p></th><th rowspan="2">リターゲティング：コンバージョン</th></tr></thead><tbody><tr><td>発生する状況</td><td><p>ユーザーがアプリを初めて開いたとき。</p></td><td><p>ユーザーがリターゲティング広告に接触し、その後にアプリを開いたとき。リターゲティングコンバージョンには、リエンゲージメントとリアトリビューションがあります。</p><a href="./retargeting-attribution-guide#retargeting-reports-and-raw-data" target="_blank">リターゲティングのアトリビューションガイドを参照してください。</a> </td></tr><tr><td>活用例</td><td><ul><li>AppsFlyerの分析ツールでは利用できないフィールドを使用して、集計レポートを作成する。</li><li>他のレポートと組み合わせて、複数の切り口から詳しく分析する。</li><li>都市や都市圏など、さまざまな軸でパフォーマンスを分析する。 </li><li>ターゲティングのために、国、都市、言語でユーザーをセグメント化する。</li><li>リターゲティングのために、ユーザーのデバイスIDを取得する。</li></ul></td><td>インストールと同様。</td></tr><tr><td>オーガニックと非オーガニックの違い</td><td><ul><li> <strong>非オーガニック：</strong>アトリビューションとアシストアトリビューションのフィールドグループに値が入力されます。</li><li> <strong>オーガニック：</strong>メディアソースのフィールドは、空欄、null、organicのいずれかになります。自社システムにデータを取り込む際は、この点を考慮してください。 </li></ul></td><td>該当なし</td></tr><tr><td>レポートのサンプル</td><td><a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vR2yvNGmZp8ataHBj89CFq856PmDixnyjKK75O8fQcS9TjT8J2jBAnJoTn3350NV-7pCSlaT0oh8ebs/pub?output=csv" target="_blank">インストール</a></td><td>リターゲティングコンバージョンレポートの構造は、インストールレポートと同じです。一部のフィールドには、リターゲティングの文脈に応じた値が入力されます。<a href="./retargeting-attribution-guide#retargeting-reports-and-raw-data" target="_blank">リターゲティングのローデータ</a>を参照してください。 </td></tr></tbody></table>

<div id="in-app-events" />

#### アプリ内イベント

<Table>
  <thead>
    <tr>
      <th>
        レポート
      </th>
      <th>
        特徴
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="report-context"></span>
        レポートの対象となる状況
      </td>
      <td>
        アトリビューション（インストール、リアトリビューション、リエンゲージメント）後のユーザーの行動を時系列で記録したもの。
      </td>
    </tr>
    <tr>
      <td><span id="characteristics"></span>
        特徴
      </td>
      <td>
        * レポートの構造とフィールドは、インストールレポートと同様です。
        * イベントの詳細は、専用のフィールドに記録されます。イベント名、イベント値、イベント収益、イベント時刻などが含まれます。
      </td>
    </tr>
    <tr>
      <td><span id="use-case"></span>
        活用例
      </td>
      <td>
        以下の目的でレポートを活用できます。

        * ユーザーのライフタイム全体のジャーニーを観察して、行動を把握する。
        * インストールとアプリ内イベントのローデータを結合して、ユーザージャーニー全体を追跡する。
      </td>
    </tr>
    <tr>
      <td><span id="event-values"></span>
        イベント値
      </td>
      <td>
        **イベント値フィールド**

        イベント値フィールドには、イベントに関連するすべてのデータがJSON形式で含まれます。 BIシステムに取り込んで、さらに分析できます。

        **ヒント** <Anchor target="_blank" href="https://docs.microsoft.com/en-us/power-query/parse-json-xml">Microsoft ExcelのPower Query</Anchor>を使用すると、JSON文字列からイベントパラメータを解析できます。

        ```json
        {"af_level":"10","af_user_journey":"3387","arena":"7","char_type":"paladin"}
        ```

        **収益のレポート**

        AppsFlyerの収益とROIのデータは、イベントで送信されたaf\_revenueに基づきます。

        アプリ内イベントでaf\_revenueパラメータが送信されると、AppsFlyerはその値をイベント収益フィールドに入力します。このフィールドの値を使用して、ダッシュボードと集計レポートを更新します。

        注意 af\_revenueパラメータは、**実際に収益が発生したことを示すアプリ内イベントにのみ使用してください。** add\_to\_cartなど、収益に関係していても確定していないイベントには、af\_priceなどの別のパラメータを使用してください。
      </td>
    </tr>
    <tr>
      <td><span id="example-report"></span>
        レポートのサンプル
      </td>
      <td>
        <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQhOF-g3HeqZt3rXx7WZVQnB54p7ALW_IEpnJ9xtAkrcb9XzZwweiNCZzEmuX7q0i1g6yYMxYtuuX1c/pub?output=csv">アプリ内イベント</Anchor>
      </td>
    </tr>
    <tr>
      <td><span id="remarks"></span>
        備考
      </td>
      <td>
        * リターゲティングのアプリ内イベントは、UAとリターゲティングの両方のアプリ内イベントローデータレポートに<Anchor target="_blank" href="/marketers/ja/docs/resolve-retargeting-double-attribution">重複して記録</Anchor>されます。
        * アプリ内イベントには、起動（af\_app\_opened）イベントは含まれません。起動イベントは、<Anchor target="_blank" href="/marketers/ja/docs/measure-sessions">セッション</Anchor>のローデータレポートで取得できます。
        * 位置情報：イベント実行時のユーザーのIPアドレスから判定されます。
      </td>
    </tr>
  </tbody>
</Table>

<div id="sessions" />

#### セッション

| レポート | 特徴 |
| --- | --- |
| 発生する状況 | ユーザーがアプリを開くと、セッションイベントがAppsFlyerに送信されます。<Anchor target="_blank" href="/marketers/ja/docs/measure-sessions">セッション間の最小時間</Anchor>のしきい値を超えた場合に、イベントが記録されます。 |
| 特徴 | レポートの構造は、アプリ内イベントレポートと同じです。セッションイベントは件数が多いため、別のレポートで提供されます。 |
| 活用例 | ユーザーのアプリへのエンゲージメントを把握する。 |
| レポートのサンプル | セッションレポートは、アプリ内イベントレポートと同様です。注意：ローデータでは、セッションのイベント名は*launch*です。 |

<div id="uninstalls" />

#### アンインストール

| レポート | 特徴 |
| --- | --- |
| 発生する状況 | アプリをアンインストールしたユーザーの記録。 |
| 特徴 | <ul><li>他のユーザージャーニーレポートのような継続的な更新ではなく、日次で更新されます。</li><li>レポートのイベント時刻は、実際にアンインストールされた時刻ではなく、AppsFlyerがアプリのアンインストールを判定した時刻です。アンインストール計測を参照してください。</li></ul> |
| 取得できるフィールド | <ul><li>非オーガニックのメディアソースから流入したユーザーの場合、メディアソース関連のフィールドに値が入力されます。</li><li>アンインストールイベントは、ユーザーがアンインストールしたと判定された後に、AppsFlyerのサーバーで生成されます。そのため、多くのフィールドには値が入力されません。</li><li>取得できるユーザー識別子は、インストール時に記録されたものです。 CUIDは取得できません。</li><li>位置情報関連のフィールドには、メディアソースとのエンゲージメント（クリックまたはインプレッション）時のユーザーの位置情報が入力されます。エンゲージメント時の位置情報を取得できない場合は、インストールイベントの位置情報を使用します。</li></ul> |
| レポートのサンプル | <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRcNRnKgPP5ZRL51o3b9PDhbFv6VFG7xe9xHqCsIC7HwqO2ERLV5dh4bS7pr-WONxpUXvsCc64eTzzN/pub?gid=1558773473&single=true&output=csv">アンインストール</Anchor>。注意：サンプルの2行目には、分かりやすいように、関連データがある場合に値が入力されるフィールドを示しています。 |
| 活用例 | <ul><li>アンインストールイベント、デバイス、ユーザーの特性を分析する。</li><li>リターゲティング用に、アンインストールしたユーザーのオーディエンスを作成する。</li></ul> |

</Accordion>

<div id="user-journey-report-availability-per-tool" />

<Accordion title="ツール別のユーザージャーニーレポートの対応状況">

<div id="ad-engagement-report-by-tool" />

#### ツール別の広告エンゲージメントレポート

<table><thead><tr><th>レポート</th><th>データ出力</th><th>Pull API</th><th>Data Locker</th><th>Push API</th><th>SDKの<br/>コンバージョンデータ</th></tr></thead><tbody><tr><td>インプレッション（1）</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>クリック（1）</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td colspan="6">（1）クリックとインプレッションのデータは、非SRNから提供されます。 SRNは、これらのデータを提供しません。</td></tr></tbody></table>

<div id="user-acquisition-reports-by-tool" />

#### ツール別のユーザー獲得レポート

| レポート | データ出力 | Pull API | Data Locker | Push API | SDKのコンバージョンデータ |
| --- | --- | --- | --- | --- | --- |
| インストール | ✓ | ✓ | ✓ | ✓ | ✓ |
| セッション | - | - | ✓ | - | - |
| アプリ内イベント | ✓ | ✓ | ✓ | ✓ | - |
| アンインストール | ✓ | ✓ | ✓ | - | - |

<div id="retargeting-raw-data-reports-by-tool" />

#### ツール別のリターゲティングローデータレポート

<table><thead><tr><th>レポート</th><th>データ出力</th><th>Pull API</th><th>Data Locker</th><th>Push API</th><th>SDKの<br/>コンバージョンデータ</th></tr></thead><tbody><tr><td>クリック（1）</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>コンバージョン（リアトリビューション + リエンゲージメント）</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>インプレッション（1）</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>セッション</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>アプリ内イベント</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td>-</td></tr><tr><td colspan="6">（1）クリックとインプレッションのデータは、非SRNから提供されます。 SRNは、これらのデータを提供しません。</td></tr></tbody></table>

</Accordion>

<div id="faq" />

<Accordion title="よくある質問">

| 詳細 |
| --- |
| **各タイムスタンプには、どのような違いがありますか？**<br /><br />タイムスタンプは、すべてのレポートで共通です。そのため、異なるレポートを結合できます。<br /><br />主なタイムスタンプは、以下のとおりです。<ul><li>**Attributed touch time**：ユーザーが広告に接触した時刻。</li><li>**Install** **time**：アプリの初回起動時刻。</li><li>**Event time**：イベントが発生した時刻。</li></ul>留意点：<ul><li>インストールレポートでは、インストール時刻とイベント時刻は同じです。</li><li>アプリ内イベントレポートでは、インストール時刻とイベント時刻が異なります。この差から、アプリの起動後、ユーザーがアプリ内で行動するまでの経過時間を確認できます。</li></ul> |
| **contributorフィールドの用途は何ですか？**<br /><br />contributorフィールドには、貢献したメディアソースが記載されます。<Anchor target="_blank" href="/marketers/ja/docs/measure-assisted-installs#アシストインストールのレポート">アシストインストール</Anchor>と呼ばれることもあります。 Protect360では、<Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports#ハイジャックされたインストールのアトリビューション修正">ハイジャックされたインストールのアトリビューション修正</Anchor>にも使用されます。 |
| **keywordsフィールドとは何ですか？すべての非オーガニックインストールで取得できないのはなぜですか？**<br /><br />Google AdsまたはApple Adsにアトリビューションされたインストールには、インストールにつながった広告のキーワードやキーワードIDが含まれる場合があります。 |

</Accordion>

<div id="install-report-tips" />

<Accordion title="インストールレポートの活用のヒント">

**ユーザージャーニーの理解**

ユーザージャーニーとは、商品の購入や航空券の予約など、ユーザーが目標を達成するまでの一連の行動です。ユーザージャーニーの分析では、一定期間にユーザーがアプリ内で何をしたか、どの程度活発に利用したか、どのような価値をもたらしたかを確認します。

AppsFlyer IDを使用すると、ユーザージャーニーを特定し、詳しく確認できます。 IDは、デバイスごとのアプリのインストール単位で生成されます。ユーザーのライフサイクル全体（インストールからアンインストールまで）を通して、IDは変わりません。ユーザーがデバイスIDをリセットしても、AppsFlyer IDは維持されます。

インストールレポートとアプリ内イベントレポートは同じ構造のため、1つのレポートに結合できます。結合したレポートでは、AppsFlyer IDや顧客ユーザーID（取得できる場合）で集計・絞り込みを行い、ユーザージャーニーを分析できます。

> 📄 **例**
>
> #### <span id="engaged-userstrong"></span>エンゲージメントが高いユーザー
>
> * あるユーザーが8月20日の09:31にアプリをインストールしました。
> * 結合したレポートから、このユーザーが8月20日の10:31、8月22日の15:22、8月25日の16:47に購入したことが分かります。
> * このことから、エンゲージメントが高いユーザーだと判断できます。アプリの起動から1時間後に購入し、インストール後も別の日に継続して購入しています。
>
> #### <span id="engaged-userweak"></span>エンゲージメントが低いユーザー
>
> * あるユーザーが7月30日にアプリをインストールしました。結合したレポートでは、8月15日に商品をカートに追加していますが、その後の購入イベントはありません。
> * 購入を迷っていると考えられるため、カートに追加した商品でリターゲティングする、といった対応が可能です。
>
> #### <span id="analyzing-the-user-journey-for-campaign-optimization"></span>キャンペーン最適化のためのユーザージャーニー分析
>
> * 旅行アプリのユーザー獲得（UA）担当者が、インストールとアプリ内イベントのレポートをダウンロードして結合します。
> * アプリ内のユーザージャーニーを確認するため、AppsFlyer IDで絞り込みや集計を行います。
> * あるAppsFlyer IDのユーザーが12か月前にアプリをダウンロードし、その数日後に航空券を予約したことが分かりました。
> * その後、そのユーザーはいくつかの航空券のお得な情報を閲覧したものの、予約していません。さらに調べると同じ行動パターンのユーザーが複数見つかり、担当者は詳しい分析を進めます。
> * その結果、これらのユーザーの多くが、**メディアソースC**で配信された**キャンペーンB**の**広告A**から流入したと分かりました。この広告とキャンペーンは、特定の目的地への旅行を希望するユーザーを対象としていました。
> * ユーザージャーニーの分析から、キャンペーンの対象が狭すぎたため、アプリへの十分なエンゲージメントにつながらなかった可能性があると判断できます。

</Accordion>

<div id="feature-reports" />

## 機能別レポート

AppsFlyerで利用できる追加機能に関するレポート

* <Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution#ad-revenue-raw-data">広告収益</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#ローデータレポート">Incrementality</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports">SKAdNetwork</Anchor>

<div id="postbacks" />

<Accordion title="ポストバック">

ポストバックレポートでは、アドネットワークに送信されたデータのコピーを確認できます。例えば、データの差異の調査に使用できます。これらのレポートは情報確認用であり、アドネットワークとの連携に必須ではありません。

* レポートに含まれるもの：
  * アトリビューション先のメディアソースに送信されたポストバックのコピー。
  * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">ローデータのフィールド</Anchor>と、このセクションに記載する追加フィールド。
* レポートに含まれないもの：
  * SRNのインストール。
  * Meta ads、X Ads、Apple Adsに関連するアプリ内イベント。
  * アトリビューション先以外のパートナーへのポストバック。<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">任意のパートナーにアトリビューションされたイベント、またはオーガニックイベント</Anchor>を参照してください。
  * オーガニックユーザー。<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#default-postbacks">オーガニックインストールの説明</Anchor>を参照してください。
* 2021年3月以降、フィールドへの値の入力は、ネットワークの高プライバシーモードの設定に従います。高プライバシーモードが有効な場合、ユーザー識別子など一部のフィールドは含まれません。<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#advanced-privacy-postback-specification">アドネットワーク向け高プライバシーモードのポストバック仕様</Anchor>を参照してください。
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_app-id-postbacks-v5">Pull APIでのポストバックレポートの取得</Anchor>

<div id="postback-reports-available-via-the-export-data-page-and-pull-api" />

#### ポストバックレポート（データ出力ページおよびPull APIで取得可能）

| レポートの対象 | アトリビューション先のメディアソースに送信されるイベント |
| --- | --- |
| インストール | 非オーガニック（UA）インストール |
| アプリ内イベント | 非オーガニックアプリ内イベント |
| リターゲティングコンバージョンのポストバック | リターゲティング（リエンゲージメントとリアトリビューション） |
| リターゲティングアプリ内イベント | リターゲティングアプリ内イベント |

<div id="additional-fields-in-postback-reports" />

#### ポストバックレポートの追加フィールド

| フィールド | 備考 |
| --- | --- |
| Postback URL | 収益などの値が対応するフィールドに表示されない場合でも、**Postback** URLで確認できます。 |
| Postback method |  |
| Postback HTTP response code | 200：アドネットワークでポストバックが受信されたことを示します。 |
| Postback error message |  |

</Accordion>

<div id="protect360-fraud-and-validation-rules" />

<Accordion title="Protect360の不正・検証ルール">

* <Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports">Protect360</Anchor>および<Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud#outcomes">検証ルール</Anchor>のローデータレポートを参照してください。
* アドネットワークと代理店がProtect360と検証ルールのレポートにアクセスするには、広告主からの<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#access-protect360-dashboard-raw-data">権限付与</Anchor>が必要です。

**連携済みパートナーにProtect360へのアクセス権限を付与するには：**

1. **Collaborate** > **Active Integrations**に移動します。
2. 連携済みパートナーを選択します。
3. **Permissions**タブで、**Access your Protect360 dashboard & raw data via API**をオンにします。
4. アプリ内イベント（CPA）ダッシュボードへのアクセス権限を付与するには、**Access aggregate in-app events data**をオンにします。

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview">集計レポートと分析</Anchor>

<div data-zendesk-anchors="raw-data-reporting%E2%80%94tools-and-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88--%E5%8F%96%E5%BE%97%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HE7SRDXQ9TR0CRB2JC9XCQE2=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88--%E5%8F%96%E5%BE%97%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E7%A8%AE%E9%A1%9E h_01HE7SRDXQQJFMV9EJKPY34D00=%E3%83%92%E3%83%B3%E3%83%88 reporting-tools%E2%80%94characteristics-and-features=reporting-tools-characteristics-and-features h_01HE7SRDXQFJGMY05K1SV4TF63=reporting-tools-characteristics-and-features reporting-tools=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%8F%96%E5%BE%97%E3%83%84%E3%83%BC%E3%83%AB h_01HE7SRDXQ647XRQ8QVMPGH43B=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%8F%96%E5%BE%97%E3%83%84%E3%83%BC%E3%83%AB tool-limitations=%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HE7SRDXQWQAKR0G6CNKC5AMT=%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 integration-considerations=%E5%B0%8E%E5%85%A5%E6%99%82%E3%81%AE%E6%A4%9C%E8%A8%8E%E4%BA%8B%E9%A0%85 h_01HE7SRDXQN3HSMGAPBAX9S3MB=%E5%B0%8E%E5%85%A5%E6%99%82%E3%81%AE%E6%A4%9C%E8%A8%8E%E4%BA%8B%E9%A0%85 h_01HE7SRDXQRPD8MHC8M5916HTQ=report-fields user-journey-raw-data-field-groups=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97 h_01HE7SRDXQMGQEG1QWGWEESQER=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97 user-journey-reports=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXQZ50WMKCMYHZM7D92=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXQFN0P9QK8SKAZKVKP=user-journey-basics h_01HE7SRDXRS2B12Z67MYMH0QN9=user-journey-report-availability user-journey-reports::d286e1f5=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88-1 h_01HE7SRDXR7YQGWN4FNDXMNMX8=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88-1 h_01HE7SRDXRK6G27SDFK3CGDCRC=user-journey-report-descriptions clicks-and-impressions=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%81%A8%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3 h_01HE7SRDXRC9YKZ0P9ED0218SJ=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%81%A8%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3 installs-and-retargeting-conversions=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%A8%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3 h_01HE7SRDXRN60XE5BSDQY28N71=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%A8%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3 inapp-events=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HE7SRDXR3ZT39EDNW4MVZZTX=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 sessions=%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3 h_01HE7SRDXRY05XQCMZE6YPXGWQ=%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3 uninstalls=%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB h_01HE7SRDXRA7ESDD4ME51WWBPR=%E3%82%A2%E3%83%B3%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB h_01HE7SRDXRZYNFGK4CNP4VPAE0=user-journey-report-availability-per-tool ad-engagement-report-by-tool=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E5%BA%83%E5%91%8A%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXR171M74HMQBZJ2E8R=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E5%BA%83%E5%91%8A%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 user-acquisition-reports-by-tool=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXRMGEP5QB452ZKQ8X7=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 retargeting-raw-data-reports-by-tool=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXRXR4J3HTMYW2P233Y=%E3%83%84%E3%83%BC%E3%83%AB%E5%88%A5%E3%81%AE%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXRWW3JKNESSN2QA4DV=faq h_01HE7SRDXR61K28JGA8944D6HV=install-report-tips h_01HE7SRDXRKFR2WYGNF317CTRX=%E4%BE%8B engaged-user%E2%80%94strong=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%8C%E9%AB%98%E3%81%84%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC h_01HE7SRDXRW0CWHGQV75VF66DC=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%8C%E9%AB%98%E3%81%84%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC engaged-user%E2%80%94weak=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%8C%E4%BD%8E%E3%81%84%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC h_01HE7SRDXRNMDZEJQ32665T14F=%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%8C%E4%BD%8E%E3%81%84%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC analyzing-the-user-journey-for-campaign-optimization=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E6%9C%80%E9%81%A9%E5%8C%96%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E5%88%86%E6%9E%90 h_01HE7SRDXRRET0YN4Q8WYMENSR=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E6%9C%80%E9%81%A9%E5%8C%96%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AE%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E3%83%8B%E3%83%BC%E5%88%86%E6%9E%90 feature-reports=%E6%A9%9F%E8%83%BD%E5%88%A5%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXSVAHKBYQK0C71K6AR=%E6%A9%9F%E8%83%BD%E5%88%A5%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HE7SRDXSFWMVY61NBYFQ4XSM=postbacks postback-reports-available-via-the-export-data-page-and-pull-api=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E5%87%BA%E5%8A%9B%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%8A%E3%82%88%E3%81%B3pull-api%E3%81%A7%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD h_01HE7SRDXS6T4M4CRQN0ZTJETR=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E5%87%BA%E5%8A%9B%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%8A%E3%82%88%E3%81%B3pull-api%E3%81%A7%E5%8F%96%E5%BE%97%E5%8F%AF%E8%83%BD additional-fields-in-postback-reports=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E8%BF%BD%E5%8A%A0%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01HE7SRDXSYBDG0H2QEYBFWSRH=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E8%BF%BD%E5%8A%A0%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89 h_01HE7SRDXS8K4MB76WVBCBHASQ=protect360-fraud-and-validation-rules h_01HE7ST20N8ZBFNY2QXW5G44A1=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
