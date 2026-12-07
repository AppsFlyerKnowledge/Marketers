---
title: PBAからWeb Performance Measurementへの移行
metadata:
  keywords:
    - Developers
    - Marketers
    - Web Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
  created_at: '2026-07-26T11:53:06Z'
  edited_at: '2026-12-03T16:33:49Z'
  id: 49156441281425
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/49156441281425
---
> **At a glance:** 従来のPeople-Based Attribution（PBA）は、AppsFlyerがWeb計測を強化した新しいソリューション、Web Performance Measurementに置き換わります。この記事では、移行に伴う変更点と手順、レポートやサーバー側連携で使う各フィールドの対応関係を説明します。

<div id="why-were-upgrading-your-web-measurement" />

## Web計測を強化する背景

Web計測の重要性は、これまで以上に高まっています。 Webサイトは、多くのユーザーがコンバージョンに至る場所であり、モバイルアプリへの導線の起点でもあります。ランディングページから、診断コンテンツ、ユーザーに合わせたオンボーディング、ペイウォール、Webストアまで、Webサイトはユーザー獲得のファネル全体を担います。利用意向の高いユーザーを、より低いコストで獲得できる場合もあります。

AppsFlyerは、Web計測をモバイル計測と同じ水準に引き上げます。従来のWeb計測製品であるPeople-Based Attribution（PBA）は、AppsFlyerの中核となるアトリビューションエンジンと統一データモデルを基盤とするWeb Performance Measurementに置き換わります。 Web Performance Measurementは、現在のPBAの機能をすべて備え、さらに次の機能を提供します。

* **信頼できるデータの一元化**：Webとモバイルアプリの計測を1か所にまとめ、コスト集計、最適化ポストバック、クリエイティブ最適化を組み合わせて利用できます。
* **予算配分の判断を改善**：ビジネスのロジックに合った柔軟なアトリビューションにより、実際に成果を上げているキャンペーンへの投資を強化できます。
* **ROASの向上**：アドネットワークへの最適化ポストバックを充実させるとともに、すべてをサーバー側で実装してより多くのコンバージョンを計測できます。これにより、アドネットワークはより質の高いシグナルに基づいて最適化できます。
* **クロスプラットフォームのROIを正確に把握**：Web、アプリ、その他あらゆるプラットフォームをまたぐユーザージャーニーを計測できます。
* **シンプルで統一されたレポート**：すべてのプラットフォームで1つのダッシュボードと共通のデータレポートを使用でき、データは毎時更新されます。

> 📘 **Note**
>
> Web SDKを入れ替える必要はありません。 Web Performance Measurementは同じSDKを使用するため、Webサイトのコード変更は不要です。切り替えに必要なその他の作業は、現在のデータの取得方法（ダッシュボード、Data Locker、サーバー間（S2S）API）によって異なります。

<div id="comparing-pba-and-web-performance-measurement" />

## PBAとWeb Performance Measurementの比較

このセクションでは、機能全般と流入元の判定の2つの観点で、PBAとWeb Performance Measurementを比較します。

<div id="web-performance-measurement-vs-pba" />

### Web Performance MeasurementとPBAの比較

以下の表は、データ、レポート、アトリビューションに関するPBAとWeb Performance Measurementの機能を比較したものです。

<table><tbody><tr><td>機能</td><td>説明</td><td>PBA</td><td>Web Performance Measurement</td></tr><tr><td colspan="4"><strong>データ</strong></td></tr><tr><td>データの反映速度</td><td>レポートでデータを利用できるまでの時間</td><td> <span>✗</span> 日次</td><td> <span>✓</span> レポートは1時間ごとに更新。データの反映まで約2時間</td></tr><tr><td>データモデル</td><td>モバイルのアトリビューションデータとスキーマが共通かどうか</td><td> <span>✗</span> モバイルとは異なる</td><td> <span>✓</span> モバイルと共通で、結合や分析が容易</td></tr><tr><td colspan="4"><strong>レポート</strong></td></tr><tr><td>アクティビティダッシュボード</td><td>イベントの発生時刻を基準とするダッシュボード</td><td> <span>✓</span> 対応</td><td> <span>✓</span> 対応</td></tr><tr><td>コホートダッシュボード</td><td>獲得コホートごとの成果の推移を分析</td><td> <span>✗</span> 非対応</td><td> <span>✓</span> 対応</td></tr><tr><td>Data Lockerのローデータ</td><td>Data Lockerから出力したアトリビューションのローデータを利用</td><td> <span>✓</span> 対応</td><td> <span>✓</span> 対応</td></tr><tr><td>広告単位の内訳</td><td>キャンペーンから広告単位までのレポートの内訳</td><td> <span>✗</span> ダッシュボードのみ。ローデータには含まれない</td><td> <span>✓</span> ダッシュボードとローデータの両方で、キャンペーンを詳細な単位まで確認可能</td></tr><tr><td>クロスプラットフォームのLTV</td><td>Webとモバイルのユーザージャーニーを紐づけ、LTVを一元的に把握</td><td> <span>✗</span> 非対応</td><td> <span>✓</span> 対応</td></tr><tr><td colspan="4"><strong>コストとシグナル</strong></td></tr><tr><td>Web広告のコスト</td><td>Webキャンペーンの広告費を取り込み、レポートに表示</td><td> <span>✗</span> 非対応</td><td> <span>✓</span> 対応</td></tr><tr><td>最適化ポストバック</td><td>最適化用のシグナルをアドネットワークに送信</td><td> <span>✗</span> 非対応</td><td> <span>✓</span> 対応</td></tr><tr><td colspan="4"><strong>実装</strong></td></tr><tr><td>Web SDK</td><td>Webサイトへの訪問とイベントを計測するクライアント側SDK</td><td> <span>✓</span> 対応</td><td> <span>✓</span> 同じSDKを使用。コード変更は不要</td></tr><tr><td>S2Sへの対応</td><td>訪問とイベントをすべてサーバー側で計測</td><td> <span>✗</span> イベントのみ</td><td> <span>✓</span> イベントと訪問。サーバー側だけで計測を実装可能</td></tr><tr><td colspan="4"><strong>アトリビューションエンジン</strong></td></tr><tr><td>アトリビューションに関する期間設定</td><td>ルックバック期間、アトリビューション期間、リエンゲージメント期間、休眠期間を設定可能</td><td> <span>✗</span> クリックルックバック期間のみ</td><td> <span>✓</span> 5種類の期間すべてを設定可能</td></tr><tr><td>カスタムUAイベント</td><td>初回訪問に加え、ユーザー獲得（UA）として扱うイベントを指定</td><td> <span>✗</span> 初回訪問のみ</td><td> <span>✓</span> 任意のカスタムイベント（新規登録、購入など）</td></tr><tr><td>UAとリターゲティング</td><td>新規獲得とリエンゲージメントを分けて計上</td><td> <span>✗</span> UAの概念はなく、イベントをラストタッチにアトリビューション</td><td> <span>✓</span> UAとリターゲティングの専用ビューを提供し、それぞれのビューに計上</td></tr></tbody></table>

<div id="traffic-source-resolution-pba-vs-web-performance-measurement" />

### 流入元の判定 ｜ PBAとWeb Performance Measurementの比較

メディアソース、チャネル、キャンペーンの値がPBAのレポートと異なる場合は、以下の判定ルールの変更が関係します。基本的な仕組みは共通です。Web訪問時のURLパラメータとリファラを優先順位に沿って確認し、最初に一致したルールでメディアソースを判定します。ただし、一部のルールが変わったため、レポートに表示される値も変わります。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules">PBAのメディアソースアトリビューションルール</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution">「流入元の判定について」</Anchor>を参照してください。

<Accordion title="メディアソースの値の変更">

| 判定条件 | PBAの値 | 新しい値 |
| --- | --- | --- |
| Googleのディスプレイ・動画広告（utm\_source=Google + utm\_medium= cpm / display/banner/video/listing） | `doubleclick_int` | `dv360_int` |
| UTM経由のTwitter（twitter + cpc） | X Ads | Twitter |

Web Performance Measurementでは、さらに多くのPID値が別の値や表示名に置き換わります。たとえば、`iossearchads_int`はApple Search Ads、`metweb_int`はFacebook Ads、`twitterweb_int`はTwitter、`tiktokweb_int`は`tiktokglobal_int`、`snapweb_int`は`snapchat_int`になります。従来の値を参照しているレポートは、新しい値に対応するよう更新してください。

Web Performance Measurementでは、一般のWebサイトからの参照流入について、ドメイン名の末尾もそのまま残します。たとえば、`m.facebook.com`からの流入は`facebook.com`、`shop.example.co.uk`からの流入は`example.co.uk`と判定します。検索、AIの回答、メール、広告に該当する場合は、それぞれに固有のリファラ判定ルールが優先されます。

</Accordion>

<Accordion title="対象クリックIDの拡大とdclidの除外">

PBAでは、3つのクリックIDを判定に使用していました。`gclid`は`googleadwords_int`、`dclid`は`doubleclick_int`、`msclkid`は`bingsearch_int`に対応していました。

Web Performance Measurementでは、より多くのIDを判定に使用します。`gclid`/`wbraid`/`gbraid`は`googleadwords_int`、`msclkid`は`bingsearch_int`、`twclid`はTwitter、`vmcid`は`yahoogemini_int`、`sccid`は`snapchat_int`、`li_fat_id`は`linkedin_int`、`ttclid`は`tiktokglobal_int`、`tbclid`は`taboola_int`、`ob_click_id`/`dicbo`は`outbrain_int`、`yclid`は`yandex_int`、`rdt_cid`は`reddit_int`に対応します。

> 🚧 **Important**
>
> 動作上の変更は2点です。dclidは単独では判定に使用されなくなり（PBAではdoubleclick\_intと判定）、fbclidは明示的に判定対象外となっています。

</Accordion>

<Accordion title="UTMカスタムルールの拡大">

Web Performance Measurementでは、`utm_source`と`utm_medium`を組み合わせたカスタムマッピングが拡充されています。PBAでは個別の限られたmedium値にのみ対応していましたが、新方式ではpaid、paid\_search、paid-searchなどの類似表現に加え、TikTok、Snapchat、Pinterestにも対応しています。一致するカスタムルールがない場合は、どちらも`utm_source`の生の値を使用します。

</Accordion>

<Accordion title="チャネル">

Web Performance Measurementでは、SNSやAIアシスタント経由の流入を、有料とオーガニックで別々のチャネルに分類します。このほか、メール、メッセージ、オーガニック検索、動画、参照流入、直接流入、有料広告などのチャネルがあります。

メディアソースを特定できる場合は、キャンペーンリンクに`af_channel`を追加して、独自のチャネル名を指定できます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution#ステップ4--チャネルの分類">チャネルの一覧とカスタムチャネルの設定手順</Anchor>を参照してください。

</Accordion>

<div id="migrate-to-web-performance-measurement" />

## Web Performance Measurementへの移行

移行の際、すべてのユーザーに共通する必須手順は1つです。その後、現在のPBAの設定に応じて、該当する手順を行います。

> 📘 **Note**
>
> **移行後の数値の違い（すべてのユーザーに共通）**
>
> 移行後の数値は、PBAの数値と完全には一致しません。 Web Performance Measurementのアトリビューションロジックは、より高度で柔軟です。 PBAでは独自のルールでメディアソースを判定していました。Web Performance Measurementでは流入元の判定方法が改善されています。移行後に想定される値については、「流入元の判定 ｜ PBAとWeb Performance Measurementの比較」を参照してください。セッションの記録ロジック自体は変わりません。引き続き、業界で一般的な30分のアクティビティを1つのセッションとして扱います。

<div id="step-1-create-a-web-app-required-everyone" />

### ステップ1. Webアプリの作成（全ユーザーに必須）

1. <Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer#web">新しいWebアプリを作成</Anchor>し、［**Web SDK ID**］で既存のWeb Dev Keyを選択します。これにより、Webサイトのコードを変更せず、そのまま使用できます。
2. 新しいアプリで<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings">アトリビューションを設定</Anchor>します。

<div id="step-2-if-you-send-events-through-the-s2s-api" />

### ステップ2. S2S APIでイベントを送信している場合

新しいS2S APIに移行します。

1. [PBA Web-S2Sから新しいS2S APIへの移行](#pba-web-s2sから新しいs2s-apiへの移行)を参照し、現在のPBA S2S実装との違い、エンドポイント、認証、ペイロードのフィールドを確認します。
2. Web Performance Measurement用の<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-s2s-api-for-web-performance-measurement">新しいS2S API</Anchor>を設定します。
3. サーバー側の連携を更新し、新しいエンドポイントにデータを送信します。

<div id="step-3-if-you-consume-pbas-raw-data-reports" />

### ステップ3. PBAのローデータレポートを利用している場合

新しいData Lockerレポートに切り替えます。新しいユーザーイベントレポートは、<Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">PBAのWebサイト訪問レポートとWebサイトイベントレポート</Anchor>に代わるものです。

1. Data Lockerを利用できることを確認します。利用できない場合は、アカウントへの追加または購入が必要です。
2. [ローデータのフィールド対応表](#ローデータのフィールド対応表)で、全フィールドの対応関係と、名前や定義が変わるフィールド、廃止されるフィールドを確認します。
3. <Anchor target="_blank" href="/marketers/ja/docs/export-web-performance-measurement-report-data-from-data-locker">Data LockerからのAppsFlyer Web Attributionレポートデータの出力</Anchor>に従って、新しいレポートを有効にします。
4. BIツールやETL処理で参照するレポートの保存先とフィールドを変更します。 SDKとS2Sのどちらでイベントを送信する場合も、この手順が必要です。どちらのイベントも同じローデータレポートに記録されます。

<div id="step-4-if-you-use-the-pba-brand-bundle-for-cross-platform-reporting" />

### ステップ4. クロスプラットフォームレポートにPBAのブランドバンドルを使用している場合

1. <Anchor target="_blank" href="/marketers/ja/docs/product-line-group-apps-for-cross-platform-attribution">プロダクトラインを作成</Anchor>します。
2. そのプロダクトラインにWebアプリと他のアプリをまとめると、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-attribution">クロスプラットフォームのユーザーLTVレポート</Anchor>を利用できます。

<div id="capabilities-being-discontinued" />

## 提供を終了する機能

| 機能 | 変更点 | 詳細 |
| --- | --- | --- |
| コンバージョン経路 | すでに廃止済みです。 | N/A |
| Webアシストインストール（後に発生したモバイルアプリのインストールに貢献したWebキャンペーンに計上する機能） | 専用の「Webアシストインストール」ビューはありません。 | Webからアプリに至るユーザージャーニーは、Smart ScriptとSmart Bannerで計測できます。クロスプラットフォームレポートでは、同じ結果にはなりませんが、これに近い分析ができます。 PBAと同様に、カスタマーユーザーID（CUID）を基準とします。<ul><li>従来オーガニックと報告されていたインストールを後押ししたWebキャンペーンは、ノンオーガニックのユーザー獲得として表示されます。アシストとしてではなく、Webキャンペーンがユーザーの獲得元として扱われます。</li><li>ノンオーガニックのインストールを後押しした場合、Webキャンペーンはユーザー獲得、モバイルアプリのインストールはクロスプラットフォームのリターゲティングとして扱われます。</li></ul> |
| 過去のデータの再計算 | デフォルトの待機時間である30分を過ぎると、過去のデータは再計算されません。 | ユーザーを識別するための時間を確保し、30分の待機後にアトリビューションを確定します。 |
| ローデータのフィールド | モバイル関連のフィールドは、Webでは廃止されます。一部のフィールドは名前が変わり、一部の値も変わります。 | 全フィールドの対応関係は、[ローデータのフィールド対応表](#ローデータのフィールド対応表)を参照してください。 |
| 遅れて届くS2Sイベント | イベントが発生した日の翌日00:30（UTC）を過ぎて届いたイベントも受け付けます。その場合、イベントの発生時刻はAppsFlyerの受信時刻に置き換わります。 | イベントは1日分をまとめてアップロードせず、リアルタイムに、できれば発生から30分以内に送信してください。アトリビューションの精度を保つには、イベントの発生から受信までの時間を短くする必要があります。 Webでも、従来のモバイルと同じ処理が適用されます。 |

<div id="raw-data-field-mapping" />

## ローデータのフィールド対応表

すでにPBAのWebサイト訪問・Webサイトイベントのローデータレポートを利用している場合は、以下の変更があります。レポートの提供先はData Lockerに変わります。以下は、<Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">PBAのローデータレポート</Anchor>を基準に、新しいユーザーイベントレポートとの対応関係をフィールドごとにまとめたものです。

> 📘 **Note**
>
> 各プラットフォームのローデータとクロスプラットフォームレポートは、Data Lockerでのみ利用できます。 Data Lockerをまだ利用できない場合は、上記のステップ3または4を参照してください。

* **変更なし**：フィールド名もデータも同じです。
* **名称変更**：データは同じで、列名が変わります。
* **定義変更**：名前は同じか似ていますが、データまたは値の形式が変わります（再利用には注意が必要です）。
* **廃止**：新しいレポートに対応するフィールドはありません。

| フィールド名 | 説明 | ステータス | 新しいフィールド・補足 |
| --- | --- | --- | --- |
| `advertising_id` | 広告ID（GAID） | 廃止 | PBAでは、モバイルデバイスの広告IDを使ってプラットフォーム間のデータを紐づけていました。クロスプラットフォームのLTVとユーザージャーニーのレポートはCUIDを基準とし、このフィールドは使用しません。 |
| `af_web_id` | Web SDKから送信されるCookie ID | 名称変更 | `appsflyer_id_value`。同じWeb Cookieです。 |
| `amazon_aid` | Amazon Fire TVの広告ID | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `android_id` | AndroidデバイスID | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `app_id` | 直近にインストールされたアプリのID | 廃止 | モバイルのクロスプラットフォーム用フィールドです。新しいレポートのWebアプリ識別子は`unified_app_id`（"website-`{domain}`"）であり、別の概念です。 |
| `app_name` | 直近のアプリ名 | 変更なし | `app_name`. |
| `app_version` | 直近のアプリバージョン | 廃止 | モバイルのクロスプラットフォーム用フィールドで、Webには関係しません。 |
| `appsflyer_id` | AppsFlyer（インストール）ID | 廃止 | モバイルのインストールIDです。新しい`appsflyer_id_value`はWeb Cookie（`af_web_id`）であり、別の識別子です。 |
| `attributed_touch_time` | アトリビューションの対象となったWeb訪問のタイムスタンプ | 名称変更 | `event_time__attribution`。アトリビューションの対象となった接触（エンゲージメント）の時刻です。 |
| `attributed_touch_type` | タッチポイントの種類。常に"web visit" | 廃止 | PBAでは定数でした。訪問かイベントかの区分は、`end_user_event_type`（SESSION / IN\_APP）で示されます。 |
| `bundle_id` | PBAのバンドルID | 廃止 | クロスプラットフォームレポートでは、プロダクトラインにまとめたWebアプリとモバイルアプリを使用します。 |
| `campaign` | Webサイト訪問のアトリビューション先 | 名称変更 | `campaign_name`. |
| `campaign_id` | Webサイト訪問のアトリビューション先 | 変更なし | `campaign_id`. |
| `city` | IPアドレスを使って判定 | 変更なし | `city`. |
| `country_code` | IPアドレスを使って判定 | 変更なし | `country_code`. |
| `customer_user_id` | カスタマーユーザーID（CUID） | 変更なし | `customer_user_id`. |
| `device_type` | デバイスの種類 | 名称変更 | `device_category`。値が異なります（"Desktop"に対し、"MOBILE\_PHONE" / "TV"など）。 |
| `dma` | IPアドレスを使って判定 | 変更なし | `dma`. |
| `event_name` | 訪問：常に"website visit"。イベント：送信されたイベント名 | 定義変更 | 訪問では空欄になります（PBAでは"website visit"）。イベントでは変更ありません。 |
| `event_revenue` | 購入時の通貨で表したイベントの収益額 | 名称変更 | `revenue_value_original`. |
| `event_revenue_currency` | `event_revenue`の3文字の通貨コード | 名称変更 | `revenue_currency_original`. |
| `event_revenue_usd` | `event_revenue`をUSDに換算した値 | 名称変更 | `revenue_usd`. |
| `event_source` | Web SDKまたはサーバー間通信 | 変更なし | `event_source`. |
| `event_time` | 訪問：訪問の時刻。イベント：イベントの発生時刻 | 変更なし | `event_time`. |
| `event_type` | 標準イベント / コンバージョンイベント / Webサイト訪問 | 定義変更 | コンバージョンイベントを示す区分は廃止されます。訪問かイベントかの区分は、`end_user_event_type`（SESSION / IN\_APP）で示されます。 |
| `event_url` | イベントが発生したWebページのURL（訪問の場合は元のURLと同じ） | 変更なし | `event_url`。URLのクエリパラメータ（UTMなど）の主な参照先にもなります。 |
| `event_value` | イベント：JSON形式のイベント詳細。訪問：null | 変更なし | `event_value`. |
| `idfa` | 広告識別子 | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `idfv` | 広告識別子 | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `imei` | デバイス識別子 | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `install_time` | 直近のアプリのインストール時刻 | 廃止 | モバイルのクロスプラットフォーム用フィールドです。 Webでのユーザー獲得（コンバージョン）時刻には、別のフィールドである`event_time__conversion`を使用します。 |
| `ip` | 訪問者のIPアドレス | 名称変更 | `ip_address_value`に同じ値が入り、ハッシュ化方式は`ip_address_type`に入ります。 |
| `language` | ユーザーエージェントが送信する値（例："English"） | 定義変更 | `language`。値はISO 639-1の言語コードと国コードで表します。 |
| `media_channel` | Webサイト訪問のアトリビューション先（"Ad"） | 名称変更 | `channel`。格納される値は変わります。 |
| `media_source` | Webサイト訪問のアトリビューション先 | 変更なし | `media_source`. |
| `media_type` | Webサイト訪問のアトリビューション先（"Paid"） | 廃止 | Webでは空欄です。オーガニックか有料かの区分は、真偽値の`is_organic`で示されます。 |
| `oaid` | 広告識別子 | 廃止 | モバイル・デバイスのIDで、Webには関係しません。 |
| `original_url` | アトリビューション対象の訪問で、ユーザーをリダイレクトしたURL | 名称変更 | `event_url`に統合されます（訪問の場合、`event_url`は元のURLと同じです）。単独の列はなくなります。 |
| `platform` | プラットフォーム（"macOS"、"Windows"） | 定義変更 | プラットフォームは常に"WEBSITE"です。 OSは`os_version` / `user_agent`に移ります。 |
| `postal_code` | IPアドレスを使って判定 | 変更なし | `postal_code`. |
| `query_params` | リダイレクトに使われたURLのクエリパラメータ（JSON形式） | 廃止 | 生のクエリ文字列は`event_url`に含まれます。解析済みJSONの列はなくなります。 |
| `referrer` | アトリビューションの対象となったWebサイト訪問のHTTPリファラ | 名称変更 | `http_referrer`. |
| `region` | IPアドレスを使って判定（"NA"） | 名称変更 | `continent`。大陸コードです（例："NA"）。 |
| `state` | IPアドレスを使って判定 | 変更なし | `state`. |

<Accordion title="Data LockerのETL移行用コーディングエージェント向けプロンプト">

移行を進めやすくするため、Claude CodeやCursorなどのAIコーディングエージェントですぐに使えるプロンプトを用意しました。エージェントが既存のETLコードを参照できるようにしてから、以下のプロンプトを貼り付けます。フィールドの対応関係と動作の変更点がすべて記載されています。エージェントはこのプロンプトに沿って、現在のパイプラインを把握し、新しいレポートに合わせて組み直します。

```
AppsFlyerの従来のPBA Data Lockerローデータレポート（Webサイト訪問とWebサイトイベント）を利用するETLパイプラインを、Web Performance MeasurementのData Lockerレポート（ユーザーイベント）に移行してください。構造上の変更、全フィールドの対応関係、検証手順など、必要な情報はすべてこのプロンプトに記載されています。ここに書かれていないことを推測しないでください。不明確な点があれば私に確認してください。

## ステップ1：現在のパイプラインの把握

コードを書く前に、既存のコードベースを調べ、以下を一覧にしてください。
1. 利用しているPBAレポート（Webサイト訪問、Webサイトイベント、またはその両方）と、その取り込み先。
2. 読み取っているすべてのPBAフィールドと、後続処理での用途（変換、結合、ダッシュボード、アラート、エクスポート）。
3. 読み込みの頻度とスケジュールの前提（PBAは日次で配信）。
4. 訪問の行とイベントの行を分離または結合する処理。
5. PBAフィールドの値に依存するフィルター、グループ化、ハードコードされた値（media_source名、チャネルラベル、event_type、platformの値など）。

一覧を提示し、私の確認を得てから次に進んでください。

## ステップ2：以下の質問を私に確認

1. AppsFlyerの管理画面で、新しいユーザーイベントレポートをData Locker向けに有効にしましたか？まだの場合は、先に私が有効にする必要があります。
2. 新しいWebアプリの統合アプリIDは何ですか？形式："website-{domain}"（例：website-www.example.com）。不明な場合は、作業を続ける前にAppsFlyerのダッシュボードで確認します。
3. 新旧のパイプラインを並行稼働させて出力を比較する期間を設けますか？ それとも一度に切り替えますか？並行稼働を推奨してください。
4. 新しいパイプラインには、コンバージョンレポート（アトリビューションごとに一意で、重複行なし）やクロスプラットフォーム・エンドユーザーイベントレポート（CUIDで重複排除した、Webとモバイルのユーザー単位のデータ）も取り込みますか？デフォルトの対象は、PBAレポートを直接引き継ぐプラットフォーム単位のユーザーイベントレポートです。

## 設計で考慮する構造上の変更

1. **2つのレポートを1つに統合。** PBAでは、訪問とイベントが別々のレポートでした。新しいユーザーイベントレポートには両方が含まれます。訪問はend_user_event_type = 'SESSION'の行、イベントはend_user_event_type = 'IN_APP'の行です。有効なevent_nameが入るのはIN_APPの行のみです。SESSIONの行ではevent_nameは空欄です（PBAでは"website visit"が入っていました）。
2. **すべてのプラットフォームで共通のスキーマ。** Webサイト、モバイル、CTV、PCが同じレポートを使用します。 Webデータを抽出するには、必ずplatform = 'WEBSITE'で絞り込んでください。
3. **二重計上を防ぐ。** 同じユーザーの行動が2行に記録される場合があります。1行は主となる計上先、もう1行は副次的な計上先（UAビューのLTVに使う元のUAソース）です。二重計上を避けるため、デフォルトではis_primary_attribution = trueで絞り込んでください。このフィルターを外すのは、conversion_typeを使ってUAビューとリターゲティングビューを個別に分析する場合だけにしてください。
4. **日次から毎時に変更。** 新しいレポートは毎時配信され、データの反映まで約2時間かかります。 1日1回の配信を前提とした差分取り込みを、1時間ごとのバッチに合わせて設計し直してください。
5. **オーガニックと有料の区分。** PBAのmedia_type（"Paid"）は廃止されます。真偽値のis_organicを使用し、media_sourceからオーガニックか有料かを推測しないでください。
6. **ユーザーの集計。** ユーザーの集計やデータの結合には COALESCE(customer_user_id, appsflyer_id_value) を使用します。安定したカスタマーユーザーIDを優先し、ない場合はCookieベースのIDを使います。
7. **空の値。** STRING型のフィールドでは空文字列（''）、NUMERIC型のフィールドではNULLです。

## フィールド別の対応関係（PBA → ユーザーイベント）

ステータスの凡例：変更なし＝名前もデータも同じ。名称変更＝データは同じで、新しい列名に変更。定義変更＝データまたは値の形式が変更（取り扱いに注意）。廃止＝対応するフィールドなし。

| PBAのフィールド | ステータス | 新しいフィールド・対応方法 |
|---|---|---|
| advertising_id | 廃止 | モバイル・デバイスID。クロスプラットフォームレポートはCUIDを基準とするため、削除してください。 |
| af_web_id | 名称変更 | appsflyer_id_value。同じWeb Cookieです。 |
| amazon_aid | 廃止 | モバイル・デバイスIDで、Webには関係しません。 |
| android_id | 廃止 | モバイル・デバイスIDで、Webには関係しません。 |
| app_id | 廃止 | モバイルのクロスプラットフォーム用フィールドです。新しいWebアプリ識別子はunified_app_id（"website-{domain}"）であり、名称変更ではなく別の概念です。 |
| app_name | 変更なし | app_name。 |
| app_version | 廃止 | モバイルのクロスプラットフォーム用フィールドです。 |
| appsflyer_id | 廃止 | モバイルのインストールIDです。注意：新しいappsflyer_id_valueはWeb Cookie（PBAのaf_web_id）であり、このフィールドとは異なります。 |
| attributed_touch_time | 名称変更 | event_time__attribution。 |
| attributed_touch_type | 廃止 | 定数でした。訪問かイベントかの区分は、end_user_event_typeで示されます。 |
| bundle_id | 廃止 | クロスプラットフォームレポートのプロダクトラインによるグループ化に置き換わります。 |
| campaign | 名称変更 | campaign_name。 |
| campaign_id | 変更なし | campaign_id。 |
| city | 変更なし | city。 |
| country_code | 変更なし | country_code。 |
| customer_user_id | 変更なし | customer_user_id。 |
| device_type | 名称変更と値の変更 | device_category。値が異なります（例："Desktop" → "MOBILE_PHONE" / "TV"の形式）。値に依存する処理を更新してください。 |
| dma | 変更なし | dma。 |
| event_name | 定義変更 | イベント：変更なし。訪問：空欄に変更（PBAでは"website visit"）。訪問の特定にはend_user_event_type = 'SESSION'を使用してください。 |
| event_revenue | 名称変更 | revenue_value_original。 |
| event_revenue_currency | 名称変更 | revenue_currency_original。 |
| event_revenue_usd | 名称変更 | revenue_usd。 |
| event_source | 変更なし | event_source。 |
| event_time | 変更なし | event_time。 |
| event_type | 定義変更 | "Conversion event"の区分は廃止されます。訪問かイベントかの区分は、end_user_event_type（SESSION / IN_APP）で示されます。 |
| event_url | 変更なし | event_url。URLのクエリパラメータ（UTMなど）の主な参照先にもなります。 |
| event_value | 変更なし | event_value。 |
| idfa / idfv / imei / oaid | 廃止 | モバイル・デバイスIDで、Webには関係しません。 |
| install_time | 廃止 | モバイル用フィールドです。 Webのユーザー獲得時刻はevent_time__conversionであり、別の概念です。 |
| ip | 名称変更 | ip_address_value（ハッシュ化の方式を示すip_address_typeを追加）。 |
| language | 定義変更 | language。形式がISO 639-1と国コードに変わります（従来は"English"など）。 |
| media_channel | 名称変更・値の変更 | channel。格納される値が変わる（後述の「アトリビューション関連の値の変更」を参照）。 |
| media_source | 変更なし | media_source（ただし、後述する値の変更を参照）。 |
| media_type | 廃止 | 代わりに真偽値のis_organicを使用してください。 |
| original_url | 名称変更 | event_urlに統合（訪問の場合、event_urlは元のURLと同じ）。単独の列はなくなります。 |
| platform | 定義変更 | platformは常に"WEBSITE"です。 OSはos_version / user_agentに移ります。 |
| postal_code | 変更なし | postal_code。 |
| query_params | 廃止 | 生のクエリ文字列はevent_urlに含まれ、解析済みJSONの列はなくなります。必要に応じて、event_urlからの解析を再実装してください。 |
| referrer | 名称変更 | http_referrer。 |
| region | 名称変更 | continent。大陸コードです（例："NA"）。 |
| state | 変更なし | state。 |

## アトリビューション関連の値の変更（フィルターとグループ化を更新）

アトリビューションエンジンの流入元の判定方法が異なるため、フィールド名が同じでも一部の値が変わります。
- media_sourceの値の変更：doubleclick_int → dv360_int（UTM経由のGoogleのディスプレイ・動画広告）、"X Ads" → "Twitter"（UTM経由のTwitter）。新たに置き換わるPID値もあります（例：iossearchads_int → Apple Search Ads、metweb_int → Facebook Ads、tiktokweb_int → tiktokglobal_int、snapweb_int → snapchat_int）。
- チャネルの値の変更：PBAのラベル（Direct、Organic search、Social media、Email、Ad、Referral、Other）は、Web Performance Measurementのチャネル（paid_ai、paid_social、paid、email、messaging、aeo、seo、organic_video、organic_social、referral、direct、other）に置き換わります。メディアソースを特定できる場合は、af_channel の値が使われます。
- 対象クリックIDの拡大（より多くのネットワークをクリックIDから判定）。dclidは単独では判定に使用されず、fbclidも使用されません。

コードベースを調べ、これらの従来の値に依存するフィルター、CASE、結合キー、ダッシュボードのグループ化を更新してください。

## ステップ3：構築

1. 新しいETLの設計（取り込み、スキーマ、毎時の差分処理、「構造上の変更」で示した必須のフィルター）を提案してください。
2. 私の承認後、既存の規約とインフラを活用して実装してください。
3. 一覧にある廃止フィールドのうち後続処理で使用中のものはすべて、利用先と対応案（削除、提示された代替への置き換え、業務担当者への確認）を示してください。

## ステップ4：検証

1. 同じ日付範囲で両方のパイプラインを実行し、訪問（SESSION行）とPBAのWebサイト訪問、イベント（IN_APP行）とPBAのWebサイトイベント、および収益の合計を比較してください。
2. 移行前後では数値に差が出ます。より高度なアトリビューションロジックを採用しているため、アトリビューションのディメンション（media_source、campaign）はPBAと完全には一致しません。セッションの集計ロジックは変わらないため（30分のアクティビティ）、訪問数はおおむね同程度になる想定です。
3. is_primary_attributionのフィルターがすべての箇所で適用されていることを確認してください。ない場合、イベント数が過大になります。
4. 簡潔な移行レポートを作成してください。マッピングした項目、削除した項目、値の変更点、業務担当者による確認が必要な未解決事項を含めます。
```

</Accordion>

<div id="pba-web-s2s-to-new-s2s-api-migration" />

## PBA Web-S2Sから新しいS2S APIへの移行

<Anchor target="_blank" href="/marketers/ja/docs/web-server-to-server-events-api-for-pba-web-s2s">Web Server-to-server events API（Web-S2S）</Anchor>でPBAにイベントを送信している場合は、<Anchor target="_blank" href="/marketers/ja/docs/server-to-server-s2s-api-for-web-performance-measurement">新しいS2S API</Anchor>に移行してください。新しいAPIは訪問とイベントの両方に対応しているため、Webサイトの計測をすべてサーバー側で実行できます。PBAのS2Sはイベントのみを受け付けます。

<Accordion title="エンドポイントと認証">

|  | PBA Web-S2S | 新しいS2S API |
| --- | --- | --- |
| ベースURL | `https://webs2s.appsflyer.com` | `https://events.appsflyer.com` |
| イベントの送信 | `POST /v1/{bundleId}/event` | `POST /v2.0/s2s/inapps/app/web/{appId}` |
| 訪問の送信 | 非対応（訪問はWeb SDK経由のみ） | `POST /v2.0/s2s/visits/app/web/{appId}` |
| 識別子の関連付け | `POST /v1/{bundleId}/setcuid`（CUIDとWebユーザーを関連付ける個別の呼び出し） | 該当するエンドポイントはありません。イベントや訪問を送信するたびに、`user_id`オブジェクトに識別子を含めます。 |
| アプリ識別子 | パス内の`bundleId`（ブランドバンドルID） | パス内の`appId`＝Webの`unified_app_id`（"website-`{domain}`"） |
| 認証 | 毎回の呼び出しのJSON本文内に`webDevKey`を設定 | S2S APIキーを含むAuthorizationヘッダー |
| コンテンツタイプ | `application/json` | `application/json` |
| 成功時のレスポンス | 200 OK | 202 Accepted |

</Accordion>

<Accordion title="ペイロードのフィールド対応表">

| PBA Web-S2Sのフィールド | 新しいS2Sのフィールド | 注意 |
| --- | --- | --- |
| `customerUserId` | `user_id.customer_user_id` | `user_id`オブジェクトの中に指定します。 |
| `afUserId` | `user_id.appsflyer_id` | `user_id`オブジェクトの中に指定します。 `customer_user_id`か`appsflyer_id`の少なくとも一方を送信し、ユーザーを識別できた場合は両方を送信してください。 |
| `webDevKey` | N/A | 本文から削除されます。認証はAuthorizationヘッダーに移り、アプリはパス内の`appId`で識別されます。 |
| `eventType`（常にEVENT） | N/A | 削除されます。エンドポイント（/inappsか/visitsか）によって種類が決まります。 |
| `eventName` | `event_name` | 1〜64文字。`@ = + -`は使用できません。 |
| `timestamp`（Unixミリ秒、13桁） | `timestamp`（Unixミリ秒） | 従来と同じ形式です。各リクエストで指定することを推奨します。省略すると、AppsFlyerの受信時刻が使用されます。 |
| `eventValue` | `event_value` | 自由形式で、`custom_parameters`サブオブジェクトに対応します。 |
| `eventRevenue` | `event_revenue` | 任意になりました（PBAではダッシュボード表示に必須）。 |
| `eventRevenueCurrency` | `event_revenue_currency` | 任意になりました（PBAではダッシュボード表示に必須）。 |
| `referrer` | `http_referrer` | フィールド名が変わります。 |
| `userAgent` | `user_agent` | フィールド名が変わります。 |
| `ip` | `ip` | 変更ありません。 |
| N/A | `event_url` | 新規追加。訪問では必須、イベントでは任意です。 |
| N/A | `customer_dedup_id` | 新規追加。 Web SDKなど別の経路から同じイベントが届いた場合に、重複を排除します。 |
| N/A | `email_hashed`, `phone_number_hashed`, `phone_number_e164_hashed`, `first_name_hashed`, `last_name_hashed` | 新規追加。識別子情報を補完するため、正規化した値をSHA256でハッシュ化したもの（64文字の小文字16進数）。 |

</Accordion>

<Accordion title="S2S APIに関する注意">

* **訪問をサーバー側で送信可能。** PBAのS2Sはイベントのみを受け付け、訪問はWeb SDKから送信する必要がありました。新しい/visitsエンドポイントでは、Webサイトの計測をすべてサーバー側で実装できます。
* **setcuidの呼び出しが不要。** PBAではWeb SDKが必須で、CUIDとWebユーザーを紐づけるには別途呼び出しが必要でした。新しいAPIでは、すべてのリクエスト内に識別子を含めて送信するため、この手順は不要です。
* <strong>遅延データの受付期限。</strong>イベントと訪問は、1日分をまとめてアップロードせずにリアルタイムで送信してください。発生から30分以内の送信を推奨します。イベントが発生した日の翌日00:30（UTC）を過ぎて届いたデータも受け付けます。その場合、イベントの発生時刻はAppsFlyerの受信時刻に置き換わります。

</Accordion>

<Accordion title="S2Sサービス移行用のコーディングエージェント向けプロンプト">

PBAのサーバー間APIでイベントを送信している場合は、Claude CodeやCursorなどのAIコーディングエージェントで以下のプロンプトを使えます。エージェントがAppsFlyerへのイベント送信サービスを参照できるようにしてから、以下のプロンプトを貼り付けます。エンドポイントとペイロードの全項目の対応関係が記載されています。エージェントはこのプロンプトに沿って、現在の実装を把握し、移行後の実装を構築します。

```
AppsFlyerの従来のPBA Web S2SイベントAPI（webs2s.appsflyer.com）とのサーバー側連携を、Web Performance Measurement用の新しいS2S API（events.appsflyer.com）に移行してください。エンドポイント、認証、ペイロードの全項目の対応関係、動作の変更点など、必要な情報はすべてこのプロンプトに記載されています。ここに書かれていないことを推測しないでください。不明確な点があれば私に確認してください。

## ステップ0：コードを変更する前に以下を私に確認

1. 既存のサービスを直接変更しますか。それとも、新しいサービスやモジュールを並行して作成しますか（並行稼働と円滑な切り替えが可能）？既存のものと並行して新しいモジュールを作成する方法を推奨してください。
2. 新しいWebアプリの統合アプリIDはわかっていますか？形式："website-{domain}"（例：website-www.example.com）。 URLパス内のPBAのバンドルIDに代わるものです。不明な場合は、作業を続ける前にAppsFlyerのダッシュボードで確認します。
3. 新しいS2S APIキーを取得していますか？認証は、リクエスト本文のwebDevKeyから、このキーを含むAuthorizationヘッダーに移ります。まだの場合は、AppsFlyerのダッシュボードから取得します。
4. PBAと同様にイベントのみを送信しますか。それとも、新しい訪問エンドポイントも使用しますか？新しいAPIはサーバー側からの訪問送信に対応し、Webサイトの計測をすべてサーバー側で実行できます。PBAはイベントのみを受け付けていました。
5. サイトでAppsFlyer Web SDKを引き続き使用していますか？（訪問をSDKから送信するか、SDKとS2S間のイベントの重複排除が必要かを判断するためです。）

## ステップ1：現在のサービスの把握

コードベースを調べ、以下を一覧にしてください。
1. webs2s.appsflyer.comへのすべての呼び出し箇所。/eventの呼び出しと、使用していれば/setcuidの呼び出しも含めます。
2. 各呼び出しで設定しているフィールド（customerUserId、afUserId、eventName、eventValue、eventRevenue、timestamp、referrer、userAgent、ipなど）と、それぞれの値の取得元。
3. 200 OKのレスポンスを基準とするエラー処理と監視。
4. 再試行、バッチ処理、キューイングの動作。

一覧を提示し、私の確認を得てから次に進んでください。

## エンドポイントと認証の変更点

|  | PBA Web-S2S（旧） | 新しいS2S API |
|---|---|---|
| ベースURL | https://webs2s.appsflyer.com | https://events.appsflyer.com |
| イベントの呼び出し | POST /v1/{bundleId}/event | POST /v2.0/s2s/inapps/app/web/{appId} |
| 訪問の呼び出し | 非対応 | POST /v2.0/s2s/visits/app/web/{appId} |
| 識別子の関連付けの呼び出し | POST /v1/{bundleId}/setcuid | なし。すべての呼び出しのuser_idオブジェクト内に識別子を含めて送信 |
| パス内のアプリ識別子 | bundleId（ブランドバンドルID） | appId＝Webの統合アプリID（"website-{domain}"） |
| 認証 | JSON本文内のwebDevKey | S2S APIキーを含むAuthorizationヘッダー |
| コンテンツタイプ | application/json | application/json（省略すると415） |
| 成功時のレスポンス | 200 OK | 202 Accepted |

## ペイロードのフィールド対応表

| PBAのフィールド | 新しいフィールド | 注意 |
|---|---|---|
| customerUserId | user_id.customer_user_id | user_idオブジェクト内にネストされます。 |
| afUserId | user_id.appsflyer_id | user_idオブジェクト内にネストされます。 customer_user_idかappsflyer_idの少なくとも一方を送信し、ユーザーを識別できた場合は両方を送信してください。 |
| webDevKey | （削除） | 認証はAuthorizationヘッダーに移り、アプリはパス内のappIdで識別されます。 |
| eventType（常に"EVENT"） | （削除） | エンドポイント（/inappsか/visitsか）によって種類が決まります。 |
| eventName | event_name | 1〜64文字。@ = + -は使用できません。 |
| timestamp（Unixミリ秒） | timestamp（Unixミリ秒） | 形式は同じです。各リクエストで指定することを推奨します。省略すると、AppsFlyerの受信時刻が使われます。 |
| eventValue | event_value | 自由形式で、custom_parametersサブオブジェクトに対応します。 |
| eventRevenue | event_revenue | 任意になりました（PBAではダッシュボード表示に必須）。 |
| eventRevenueCurrency | event_revenue_currency | 任意になりました（PBAではダッシュボード表示に必須）。 |
| referrer | http_referrer | 名称変更。 |
| userAgent | user_agent | 名称変更。 |
| ip | ip | 変更なし。 |
| （新規） | event_url | 訪問では必須、イベントでは任意です。 |
| （新規） | customer_dedup_id | 別のソース（Web SDKなど）から届く同じイベントとの重複を排除します。 |
| （新規） | email_hashed, phone_number_hashed, phone_number_e164_hashed, first_name_hashed, last_name_hashed | 識別子情報を補完するため、正規化した値をSHA256でハッシュ化したもの（64文字の小文字16進数）。 |

## 動作の変更点と注意事項

1. **appIdは統合アプリIDであり、"Web SDK ID"ではありません。** AppsFlyerのアプリ設定ページに表示される"Web SDK ID"はUUIDです（SDKを継続使用できるよう維持されている、従来のWeb Dev Key）。 S2Sのパスには必ず統合アプリID（"website-{domain}"）を設定し、そのUUIDを使用しないでください。 401の"app not found"は通常、パス内のappIdの誤り、またはAuthorizationヘッダーの欠落・無効を示します。
2. **成功時のステータスは202です。** ヘルスチェック、再試行、アラートを200から202に対応するよう更新してください。
3. **旧エンドポイントのレスポンスで検証しない。** 旧エンドポイントが引き続き200を返しても、Web Performance Measurementにデータが届いた証拠にはなりません。新しいWebアプリのデータに、イベントが実際に表示されることを必ず確認してください。
4. **setcuidの処理をすべて削除。** 各イベント・訪問のuser_idオブジェクト内に識別子を含めて送信します。
5. **イベントの前に訪問。** このシステムは、ユーザーのイベントに先立って訪問があることを前提としています。過去の訪問がないユーザーのイベントはオーガニックに分類されます。訪問はWeb SDK、または新しい/visitsエンドポイントから送信します。
6. **バッチではなくリアルタイムに送信。** 各イベントと訪問を発生時に、できれば発生から30分以内に送信してください。イベントが発生した日の翌日00:30（UTC）を過ぎて届いたデータも受け付けます。その場合、イベントの発生時刻は受信時刻に置き換わり、アトリビューションの精度に影響します。必ずtimestampを送信してください。なお、アトリビューションの確定までにかかる約30分は、AppsFlyerのサーバー側で行う別の待機処理です。こちらで実装する必要はありません。
7. **すべてをサーバー側で計測する場合（訪問も送信する場合）。** Web SDKを使わない場合は、自社のサーバーでWebユーザーの識別子を管理します。初回訪問者に対して安定したIDを生成し、サーバーからファーストパーティのHTTP Cookieとして保存します。JavaScriptではなくSet-Cookieヘッダーを使います（SafariではJavaScriptで設定したCookieの有効期間が約7日間に制限されます）。同じIDを各リクエストで再利用し、user_id.appsflyer_idとして送信してください。訪問のペイロードにはevent_urlが必須です。アトリビューションの精度のため、ip、user_agent、http_referrerも含めることを推奨します。
8. **SDKとS2Sの併用。** 両方から同じイベントを送信する場合は、customer_dedup_idを設定し、AppsFlyerが1件だけ保持するようにしてください。

## ステップ2：構築

1. 設計を提案してください。新しいクライアント・モジュール、設定（ベースURL、appId、シークレットマネージャーでのAPIキー保存。ハードコードは禁止）、イベント用ペイロードの生成処理（対象に含める場合は訪問用も）、202に対応するレスポンス処理と再試行処理を含めます。
2. 私の承認後、既存の規約に従って実装してください。
3. 一覧の全フィールドを上記のペイロード対応表に従ってマッピングし、現在送信していて新方式に対応するものがないフィールドは明示してください。

## ステップ3：検証

1. テストイベントを送信し（対象に含める場合は訪問も）、202が返ることを確認してください。
2. AppsFlyerの新しいWebアプリで、テストデータがダッシュボードまたはData Lockerに表示されることを確認してください。HTTPレスポンスではなく、これが実際の成功の判断基準です。
3. イベント名が新しい制限に従っていることを確認してください（1〜64文字、@ = + -は使用不可）。
4. 旧サービスと並行稼働する場合は、切り替え前に数日間、新旧のイベント数を比較してください。その後、setcuidを含む旧方式の呼び出しを廃止します。
```

</Accordion>

<div data-zendesk-anchors="why-were-upgrading-your-web-measurement=web%E8%A8%88%E6%B8%AC%E3%82%92%E5%BC%B7%E5%8C%96%E3%81%99%E3%82%8B%E8%83%8C%E6%99%AF h_01KYM7JM37WVTV7XHEHVTPKWM9=web%E8%A8%88%E6%B8%AC%E3%82%92%E5%BC%B7%E5%8C%96%E3%81%99%E3%82%8B%E8%83%8C%E6%99%AF comparing-pba-and-web-performance-measurement=pba%E3%81%A8web-performance-measurement%E3%81%AE%E6%AF%94%E8%BC%83 h_01KYM7JM3711FXC132MSC3B4A9=pba%E3%81%A8web-performance-measurement%E3%81%AE%E6%AF%94%E8%BC%83 web-performance-measurement-vs-pba=web-performance-measurement%E3%81%A8pba%E3%81%AE%E6%AF%94%E8%BC%83 h_01KYM7JM3711FXC132MSC3B4A8=web-performance-measurement%E3%81%A8pba%E3%81%AE%E6%AF%94%E8%BC%83 traffic-source-resolution-pba-vs-web-performance-measurement=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A--pba%E3%81%A8web-performance-measurement%E3%81%AE%E6%AF%94%E8%BC%83 h_01KYM7JM387R5YEYJK9CD0AQJ0=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A--pba%E3%81%A8web-performance-measurement%E3%81%AE%E6%AF%94%E8%BC%83 migrate-to-web-performance-measurement=web-performance-measurement%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C h_01KYM7JM37HG8YAX02XMSKBTPP=web-performance-measurement%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C h_01KYM7JM37HG8YAX02XMSKBTPP01=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971-web%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90%E5%85%A8%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AB%E5%BF%85%E9%A0%88 create-a-web-app=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971-web%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E4%BD%9C%E6%88%90%E5%85%A8%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AB%E5%BF%85%E9%A0%88 h_01KYM7JM37HG8YAX02XMSKBTPP02=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972-s2s-api%E3%81%A7%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%92%E9%80%81%E4%BF%A1%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 if-you-send-events-through-the-s2s-api=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972-s2s-api%E3%81%A7%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%92%E9%80%81%E4%BF%A1%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 h_01KYM7JM37HG8YAX02XMSKBTPP03=%E3%82%B9%E3%83%86%E3%83%83%E3%83%973-pba%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%82%92%E5%88%A9%E7%94%A8%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 if-you-consume-pbas-raw-data-reports=%E3%82%B9%E3%83%86%E3%83%83%E3%83%973-pba%E3%81%AE%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%82%92%E5%88%A9%E7%94%A8%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 h_01KYM7JM37HG8YAX02XMSKBTPP04=%E3%82%B9%E3%83%86%E3%83%83%E3%83%974-%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%ABpba%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 if-you-use-pba-brand-bundle-for-cross-platform-reporting=%E3%82%B9%E3%83%86%E3%83%83%E3%83%974-%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%ABpba%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%A6%E3%81%84%E3%82%8B%E5%A0%B4%E5%90%88 capabilities-being-discontinued=%E6%8F%90%E4%BE%9B%E3%82%92%E7%B5%82%E4%BA%86%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD h_01KYM7JM37JJ25D3RFE2V7BM4D=%E6%8F%90%E4%BE%9B%E3%82%92%E7%B5%82%E4%BA%86%E3%81%99%E3%82%8B%E6%A9%9F%E8%83%BD raw-data-field-mapping=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E5%AF%BE%E5%BF%9C%E8%A1%A8 h_01KYM7JM37Z7Z21FJ2G83T2WPG=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89%E5%AF%BE%E5%BF%9C%E8%A1%A8 pba-web-s2s-to-new-s2s-api-migration=pba-web-s2s%E3%81%8B%E3%82%89%E6%96%B0%E3%81%97%E3%81%84s2s-api%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C h_01KYM7JM38K9C01XDZY99KZVTX=pba-web-s2s%E3%81%8B%E3%82%89%E6%96%B0%E3%81%97%E3%81%84s2s-api%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C" />
