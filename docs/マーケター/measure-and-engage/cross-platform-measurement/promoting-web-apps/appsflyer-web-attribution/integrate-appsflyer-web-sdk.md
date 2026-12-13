---
title: AppsFlyer Web SDKの実装
metadata:
  keywords:
    - Agencies
    - Web Attribution
    - Web Attribution SDK
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-03T15:23:52Z'
  edited_at: '2026-11-18T18:25:20Z'
  id: 43485611331473
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43485611331473
---
**概要：** WebサイトにAppsFlyer Web SDK（ピクセルとも呼ばれます）を実装すると、ユーザーの訪問やイベントをAppsFlyerに送信できます。永続的なカスタマーユーザーID（CUID）を設定することで、プラットフォームをまたぐユーザージャーニーを紐付けられます。

<div id="overview" />

## 概要

Web SDKは、Webサイトでのユーザーの行動を記録し、その情報をAppsFlyerに送信します。サイズは40〜60KBで、Webサイトへの訪問やサイト上の操作をAppsFlyerに送信するプラグインモジュールです。

<div id="integrate-the-sdk-manually" />

### SDKの手動実装

 以下の手順に従い、Web SDKのインストールから動作確認、プライバシー設定までを行います。

1. [キーの取得](#1-キーの取得)： Web SDK ID（Web Dev Keyとも呼ばれます）を取得します。
2. [コードスニペットの選択](#2-コードスニペットの選択)：実装方法とセキュリティ要件に合ったスニペットを選択します。
3. [Web SDKの設置](#3-スニペットの設置)：スニペットの直接追加、Google Tag Manager、Adobe Launch Tag Managerのいずれかの方法でSDKを設置します。
4. [SDKの動作確認](#4-sdkの動作確認)：ブラウザの開発者ツールでネットワーク通信を確認し、SDKがリクエストを送信していることを検証します。
5. [イベントの設定と記録](#5-イベントの設定と記録)： JavaScriptまたはGoogle Tag Managerを使用してカスタムイベントを定義し、ページの読み込み時やユーザーの操作時に送信します。
6. [カスタマーユーザーIDの設定](#6-カスタマーユーザーidの設定)：永続的なCUIDを設定して、Web上の行動を他のプラットフォームでの行動と紐付けます。
7. [プライバシー管理](#7-プライバシー管理)：計測のオプトイン・オプトアウトを制御し、セキュリティとデータのフィルタリング（Content Security Policyとクエリパラメータの破棄）を設定します。
8. [Web SDKのCookie一覧](#web-sdkのcookie一覧)： Web SDKが設定または使用するCookieについて、用途、有効期間、適用範囲を確認します。

<div id="integrate-the-sdk-with-an-ai-coding-agent" />

#### AIコーディングエージェントによるSDKの実装

Web SDKを手動で実装する代わりに（手順は後述）、AIコーディングツール（Cursor、Claude Code、Codex、Copilot）を使って実装全体を行えます。プロンプトをコピーし、2つのプレースホルダーを置き換えてからAIコーディングツールに貼り付けてください。

この方法なら、以下の手順をまとめて効率よく進められます。ただし、実装後にはSDKの動作確認とプライバシー設定の確認が必要です。

プロンプトをコピーする前に、以下を置き換えてください。

* `<WEB_SDK_ID>`：AppsFlyerで［**アプリ設定**］を開き、Webアプリ（Webサイトのドメインに「website-」が付いたアプリ）を選択します。［**SDK認証**］から［**Web SDK ID**］をコピーします。
* `<PRODUCTION_URL>`：本番サイトのURLです。デプロイ後の検証に使用します。

> 📘 **Note**
>
> AIツールはコードベースを調べてイベントの実装計画を作成し、承認を得てから実装に進みます。計画を確認する際は、収益と通貨の値が、実際に収益が発生するイベントにのみ設定されていることを確認してください。また、プロンプトに記載されたデプロイ後の検証手順に従って、結果を確認してください。

<Accordion title="AI実装用プロンプト">

```markdown
# **AppsFlyer Web SDK ｜ AI実装用プロンプト**

以下のプロンプトを、プロジェクトを編集できるAIコーディングツール（Cursor、Claude Code、Codex、Copilot）に貼り付けてください。コピーする前に、2つのプレースホルダーを置き換えてください。

  - <WEB_SDK_ID>：AppsFlyerの［マイアプリ］でWebアプリ（ドメインにwebsite-が付いたアプリ）を選択し、［SDK認証］からWeb SDK ID（Web Dev Keyとも呼ばれます）をコピーします。
  - <PRODUCTION_URL>：本番サイトのURLです。デプロイ後の検証に使用します。

このWebサイトにAppsFlyer Web SDK（Webアトリビューションピクセル）を実装してください。マーケティングの効果計測に必要なイベントも実装してください。

Web SDK ID：<WEB_SDK_ID>

本番サイトのURL：<PRODUCTION_URL>

## ステップ0 ｜ 設定情報の確認

上記のWeb SDK IDが未入力、またはプレースホルダーのままの場合は、IDを尋ねる短いメッセージのみを返し、作業を停止してください（AppsFlyerの［マイアプリ］＞「website-」が付いたアプリ＞［SDK認証］＞［Web SDK ID］）。 IDが提供されるまでコードを書かないでください。本番サイトのURLも未入力の場合は、同じ返信で確認してください。デプロイ後の検証に必要です。

変更は最小限にしてください。リポジトリからファイルの場所を特定し、この実装に必要な箇所のみを変更して、プロジェクトの既存の実装パターンを維持してください。

## ステップ1 ｜ サイトの事前分析

コードを書く前にコードベースを確認し、イベントの実装計画を作成してください。イベントの一覧を私に尋ねないでください。

1. フレームワーク（HTML、React、Next.js、Vueなど）と、ドキュメントの<head>を管理している場所を特定してください。

2. コードからコンバージョンにつながる操作を見つけてください。信頼性の高い順に、以下を確認してください。

   - 既存のアナリティクス呼び出し：gtag()/GA4イベント、Segmentのanalytics.track()、fbq('track')、dataLayer.push（ecommerceオブジェクトを含む）。これらから、対象の操作と、金額・通貨・注文IDの値を取得している場所を確認できます。

   - コマース関連の処理：チェックアウト・カートのモジュール、注文確認ページやサンクスページとそのルート、決済成功時のコールバック。

   - 認証関連の処理：新規登録・ログインのフローと、クライアント側のコードで内部ユーザーIDを取得できるタイミング。

   - フォームとCTA：リード獲得フォーム、サブスクリプションや無料トライアルの開始、ダウンロード。

   - コマース以外のサービスやツール：サイトに購入、カート、チェックアウト、新規登録、ログインのフローがない場合、コマースや認証のイベントを独自に追加しないでください。実際の製品内の操作（生成、コピー、出力、ダウンロード、共有、テンプレート選択、パラメータ編集など）を特定し、内容がわかるカスタムイベント名にマッピングしてください。

3. 見つけた各操作を、AppsFlyerの標準イベント名にマッピングしてください。

   - 注文完了 / "Order Completed" / purchase_success -> af_purchase（eventRevenueを設定）

   - 新規登録 / 登録 / アカウント作成 -> af_complete_registration

   - ログイン / サインイン -> af_login

   - カートに追加 / "Product Added" -> af_add_to_cart（af_priceを設定し、eventRevenueは設定しない）

   - チェックアウト開始 / "Checkout Started" -> af_initiated_checkout（af_priceを設定し、eventRevenueは設定しない）

   - 商品またはコンテンツの閲覧 -> af_content_view

   - サブスクリプション開始 -> af_subscribe、無料トライアル開始 -> af_start_trial

   - 検索 -> af_search

   対応する標準イベントがない場合は、内容がわかるカスタムイベント名を使用してください。

4. 各イベントについて、実際の請求額（af_purchaseの場合）、通貨、注文ID・取引ID、ユーザーIDの取得元をコード内で特定してください。既存のアナリティクスが参照しているデータソースを再利用してください。

5. OneTrustやDidomiなど、既存の同意管理プラットフォーム（CMP）があるか確認してください。サイト独自の同意切り替え機能や保存済みのプライバシー設定も確認し、それによって計測をどう制御するかは独断で決めず、私に確認してください。

注意：既存のアナリティクスは調査の参考にのみ使用してください。AppsFlyerのイベントはAF()を直接呼び出して実装し、SegmentやGA4を経由してそれらのイベント名で転送しないでください。

その後、イベントの実装計画を表形式（AppsFlyerのイベント名、トリガーとファイル、収益・af_priceの取得元、重複排除用IDの取得元）で提示し、私の承認を得てから実装してください。値の取得元を見つけられないイベントは、推測せずに明示してください。

## ステップ2 ｜ SDKスニペットの設置

すべてのページの<head>の先頭近くに、私のWeb SDK IDを指定して以下のスニペットを追加してください。

<script>

!function(t,e,n,s,a,c,i,o,p){t.AppsFlyerSdkObject=a,t.AF=t.AF||function(){

(t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},

t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,

o.src="https://websdk.appsflyer.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),

p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "<WEB_SDK_ID>"}})

</script>

必ず守る事項：

- スニペットはそのまま使用してください。独自のコンポーネントやラッパーモジュールに書き換えないでください。 SDKをラッパーで囲むと、カスタムイベントは送信できても、自動訪問イベント（SDKのLOADイベント）が発生しないことがあります。その場合、サイトの訪問数は0になり、アトリビューションもできなくなります。

- SDKの読み込みは、ページの読み込み1回につき必ず1回にしてください。 ReactやNext.jsでは、再レンダリングや二重マウントによる重複読み込みを防いでください。たとえば、再マウントされるコンポーネント内ではなく、ルートのHTMLテンプレートやドキュメントテンプレートで読み込みます。複数回読み込むと、SDKが動作しなくなることがあります。

- タグマネージャー（GTM）経由ですでにAppsFlyer SDKを読み込んでいる場合は、コードにも追加しないでください。読み込み元は1つにしてください。既存のAppsFlyerタグが見つかった場合は、私に知らせてください。

- ページビューイベントや訪問イベントを手動で実装しないでください。 SDKは読み込み時に訪問を自動で記録します。独自に実装した「page_view」イベントは、訪問としてカウントされません。

- 設定キーはwebAppIdです（appIdではありません）。

- サイトがnonceを使用する厳格なContent Security Policyを適用している場合は、インラインスニペットのタグにnonceを追加し、ポリシーに'strict-dynamic'が含まれていることも確認してください。スニペットはSDKスクリプトを動的に挿入するため、nonceのみのポリシーでは、'strict-dynamic'がないとブロックされます。

## ステップ3 ｜ イベントの実装

イベント呼び出しの形式：

AF('pba', 'event', {

  eventType: 'EVENT',            // always the literal string 'EVENT'

  eventName: 'af_purchase',

  eventRevenue: 49.99,           // top level - only on realized revenue

  eventRevenueCurrency: 'USD',   // top level - 3-letter ISO code, defaults to USD if omitted

  eventValue: {                  // JSON metadata, max 1000 characters

    "af_order_id": "TXN-12345",

    "af_customer_event_id": "evt-abc-001"

  }

});

イベントのルール（必ず従ってください）：

1. クロスプラットフォームレポートやファネルのイベントを揃えるため、AppsFlyerの標準イベント名を使用してください：af_purchase、af_complete_registration、af_login、af_add_to_cart、af_initiated_checkout、af_content_view、af_subscribe。モバイルアプリがある場合は、モバイルSDKと同じイベント名を使用してください。 「_web」など、プラットフォームを示す接尾辞を付けないでください。

   例外として、サイトで明確に異なる商品プランやカテゴリを販売しており、ダッシュボードで個別の内訳が必要な場合（2種類のサブスクリプション商品など）は、共通のイベント1つにまとめず、分けたイベント名（af_purchase_<tier>）を計画に含め、その理由を示してください。 eventValueだけで分類しても、標準のダッシュボードにはその内訳は表示されません。同じ購入について、プラン別のイベントと共通のイベントの両方を送信しないでください。データが重複します。

2. 収益は必ず最上位のeventRevenueフィールドに設定し、実際に金銭の授受が発生したイベント（購入完了、サブスクリプション契約完了、予約確定）にのみ含めてください。 eventValue内の値（af_revenue、revenue、price、amount、total）は、収益としてカウントされません。ここに収益を入れることは最も多い実装ミスで、すべての購入の収益が$0になります。

3. 通貨がUSD以外の場合は、必ずeventRevenueとともにeventRevenueCurrencyを送信してください。省略すると、すべての金額がUSDとして記録されます。

4. 1回の取引で実際に請求された金額を、数値のみで送信してください。通貨記号やセント単位での表記は使用せず、カートの合計金額と商品金額の二重計上や、生涯価値の設定を避けてください。

5. 実際の収益ではない金額（カート追加時の金額、チェックアウト開始時の金額、閲覧した商品の価格）には、eventRevenueを設定しないでください。 eventValue内の"af_price"に金額、"af_currency"に通貨を設定してください。 af_initiated_checkoutとaf_purchaseの両方にeventRevenueを送信すると、収益が二重計上されます。

6. 購入イベントでは、eventValue内に"af_order_id"（取引ID）を含めてください。その時点のコードで実際の取引IDを取得できない場合は、プレースホルダーで代用せず、実装計画にその旨を記載してください。

7. すべてのコンバージョンイベントで、eventValue内に一意の"af_customer_event_id"を含めてください。同じイベント名と同じIDの組み合わせで2回送信しないでください。IDは操作ごとに生成し、SPAの再レンダリングでハンドラーが2回実行されないようにしてください。このIDは、同じコンバージョンをサーバー間（S2S）通信でも送信する場合の重複排除にも使用されます。

8. ユーザーの操作1回につきイベントは1つにしてください。同じ操作について2つのイベント名で送信したり、AppsFlyerへの直接送信と転送レイヤー経由の送信で異なる名前を使ったりしないでください。

9. 複数商品が入ったカートでは、eventValue内に"af_order_info"配列を追加してください。商品ごとに1つのオブジェクトを作成し、キーとしてsku、revenue（単価）、qty、content_name、content_type、content_category、brandを含めます。購入イベントの最上位のeventRevenueには、注文の合計金額を設定します。

10. イベントは、ページでSDKスニペットが読み込まれてから送信してください。確認ページやサンクスページへの遷移で完了するコンバージョンは、そのページの読み込み時に送信してください。ページ内の操作（SPAでのボタンクリック）は、操作ハンドラーから送信します。

11. ペイロードは必要なフィールドだけにしてください。

    - 実際に金銭の授受が発生したイベント以外では、eventRevenueとeventRevenueCurrencyを含めないでください。念のためにeventRevenue: 0やデフォルトの通貨を送信することは避けてください。

    - eventCategory、eventLabelなど、GAやSegmentの形式に固有のフィールドは含めないでください。これらはAppsFlyer Web SDKのイベントAPIの項目ではありません。

    - eventValue内で値が空文字列、null、undefined、falseのキーは省略してください。ただし、そのプロパティでfalse自体に意味がある場合は除きます。

    - 特定のイベントに関係のないパラメータは、ペイロードに含めないでください。該当するフィールドだけを含む最小限のオブジェクトにしてください。

    - AppsFlyerレポートで収益や通貨の列が空でも、クライアントからゼロやデフォルト値を送る必要はありません。そのフィールドは省略してください。

## ステップ4 ｜ カスタマーユーザーID（CUID）の設定

ユーザーのログイン・新規登録直後、および認証済みユーザーのページ読み込み時に、以下を呼び出してください。

AF('pba', 'setCustomerUserId', '<the user's internal ID, as a string>');

ルール：

- モバイルアプリがある場合は、モバイルアプリがsetCustomerUserIdに渡す識別子と同じものを使用してください。この識別子で、Webとモバイルをまたぐユーザージャーニーを紐付けます。

- 値から意味を読み取れない内部IDを使用してください。メールアドレス、電話番号、その他の個人を特定できる情報（PII）は使用しないでください。

- 可能な限り早く呼び出してください。呼び出し前に送信したイベントにはCUIDが含まれません。

- setCustomerUserIdを呼び出すだけでは、レポートに表示されるイベントは作成されません。 CUIDを設定してから、新規登録時にはaf_complete_registration、ログイン時にはaf_loginも送信し、これらのイベントにCUIDが含まれるようにしてください。

## ステップ5 ｜ 同意（CMPがある場合のみ）

サイトで同意管理プラットフォームを使用している場合：

- 計測をオフにしてSDKを初期化します：{pba: {webAppId: "<WEB_SDK_ID>", measurementStatus: false}}

- 同意取得時：window.AF_SDK.PLUGINS.PBA.enableMeasurement()

- 同意撤回時：window.AF_SDK.PLUGINS.PBA.disableMeasurement()

注意：

- これらのプラグインメソッドは、SDKスクリプトの読み込み完了後にのみ使用できます。すぐに利用できるキュー用のスタブであるAF()とは異なります。この実行順序を考慮してください。

- 計測をオフにして開始した場合、同意が得られるまで訪問は記録されません。実装前に、この影響を明確に説明してください。

CMPがない場合は、通常のスニペットを使用してください（計測はデフォルトでオンです）。

## ステップ6 ｜ 検証

### 6a. ローカル環境での検証（実装中）

プロジェクトを起動し、ブラウザを操作して（Playwright/Puppeteer、または利用可能なブラウザツールを使用）、AppsFlyerドメインへのすべての呼び出しでリクエストのペイロードとHTTPレスポンスステータスの両方を記録してください。以下を確認してください。

- SDKローダーのリクエストが200を返し、ページの読み込み1回につき1回だけ発生すること。ページ間の移動やコンポーネントの再レンダリングを行い、二重読み込みがないことを確認します。

- ページの読み込み時に、eventTypeが"LOAD"でafWebUserIdが入力されたリクエストが発生し、2xxが返ること。これが訪問の記録であり、これがないとアトリビューションできません。

- 実装した各コンバージョンでイベントリクエストが1回だけ発生し、いずれも2xxを返すこと。購入ではeventRevenueとeventRevenueCurrencyが最上位にあり、af_customer_event_idが入力され、値が一意であること。

- ログインをシミュレーションした後のリクエストに、カスタマーユーザーIDが含まれること。

リクエストを記録できただけでは、成功の証拠になりません。 4xxが返ったイベントは拒否されており、レポートには表示されません。送信したすべてのイベントのステータスコードを報告し、ステータスコードを確認していないイベントを検証済みとしないでください。

ブラウザを実行できない場合は、コード上で確認してください。スニペットの挿入箇所が1つだけで二重マウントされないこと、各イベントハンドラーが1回の操作につき1回だけ実行されること、収益と通貨が最上位のフィールドにあること、すべての認証済みアクセス経路でsetCustomerUserIdを呼び出せることを確認します。レスポンスステータスを確認できなかったことを明記してください。

### 6b. 本番ドメインでのデプロイ後の検証（必須）

ローカルでの実行で確認できるのはコードの処理経路であり、本番ページの動作ではありません。ビルドパイプラインやアセット処理によって、インラインスクリプトが削除されたり、実行を遅らされたり、配置を変えられたりするため、ソースファイルの確認だけでは不十分です。デプロイ後：

- 本番URLを取得し、実際に配信されるHTMLにスニペットが含まれることを確認してください。

- 本番ページをブラウザで開き、6aのすべての確認を本番ページでも行ってください。

- 送信リクエストのaf_idクエリパラメータがWeb SDK IDと完全に一致することを確認してください。IDが誤っていたり途中で切れていたりすると、アカウントに存在しないIDにイベントが送信され、通知されることなく処理されません。

- QA専用のカスタマーユーザーID（例：qa_<yyyymmdd>_01）を使用し、後でローデータから今回の実行分を抽出できるようにしてください。

まだデプロイしていない場合は、6bが未実施であることを伝え、デプロイ後に実行する具体的なコマンドと確認事項を示してください。

### 6c. QAの記録

後でAppsFlyerのローデータと照合できるよう、検証結果をイベントごとに1行の表にまとめてください。項目は、UTCタイムスタンプ、イベント名、CUID、af_order_id、af_customer_event_id、HTTPステータスです。検証全体の開始時刻と終了時刻をUTCで示し、わかる場合はデプロイ時刻もUTCで示してください。

## ステップ7 ｜ データの確認方法

訪問とコンバージョンは異なる種類のレコードで、混同しやすいため、AppsFlyerでイベントを確認する具体的な手順をレポートに含めてください。

- 訪問は自動で記録され、イベントレベルのデータではイベント名が空欄、収益がゼロのSESSION行として表示されます。これはスキーマの仕様であり、不具合ではありません。初回訪問と再訪問は、名前の付いたイベントとしてではなく、コンバージョンレベルのデータ（FIRST_VISIT / REVISIT）に表示されます。セッションを対象とした出力には、実装が正しくてもアプリ内イベントは含まれません。

- 実装したコンバージョンは、イベント名（af_purchase、af_loginなど）が入力された個別の行として表示され、収益は購入の行にのみ記録されます。

- デプロイ前の期間のデータを取得しても、新しいイベントは含まれません。デプロイ時刻をUTCで示し、それ以降の期間のみをクエリするよう伝えてください。アトリビューション時刻のフィールドは、イベントの発生時刻よりはるかに古い場合があり、今回の検証ではなく過去の訪問を示すことを説明してください。

- レポートに反映されるまでの想定所要時間を示し、その時間内にレポートが空でも失敗と判断しないよう注意してください。

- 6cのQA実行分を抽出する正確なフィルター（期間とQA用CUID）と、正常な結果の例を示してください。

- イベントに2xxが返っているのに反映所要時間を過ぎても表示されない場合は、コードの不具合ではなく、アカウント側の問題（Webアプリでイベントが有効になっていない、レポートの対象範囲、データアクセス権限）であることを明確にし、AppsFlyerのUIで確認すべき項目を挙げてください。

## 出力

完了後、以下を提示してください。

- 実装したすべてのイベントの表：イベント名、トリガーの場所（ファイル）、収益の処理方法、重複排除用ID。

- スニペットの設置場所と、読み込みが1回に限られることを保証する方法。

- setCustomerUserIdの呼び出し箇所。

- 6cのQA記録表。自ら検証した内容（レスポンスステータスを含む）と、私が手動で確認すべき内容（開くページ、行う操作、想定されるリクエストとステータス）を明確に分けてください。

- ステップ7のデータ確認ガイド。

- 実装できなかった事項や私からの情報が必要な事項（ユーザーIDの保存場所、最終請求総額に該当する購入金額のフィールド、推測を避けた値の取得元など）。

ここに記載されたAppsFlyer Web SDKの実装以外は行わないでください。
```

</Accordion>

<div id="1-obtain-your-keys" />

## 1. キーの取得

**Web SDK ID（Web Dev Keyとも呼ばれます）を取得します。**

1. AppsFlyerの上部メニューから［**アプリ設定**］を開きます。
2. ページ上部のアプリ選択メニューから、Webアプリ（Webサイトのドメインに「website-」が付いたアプリ）を選択します。
3. ［**SDK認証**］で［**Web SDK ID**］をコピーします。

**必要に応じてSmart Bannerキーを取得します。**

1. AppsFlyerのサイドメニューから［**Engage**］＞［**Web to App**］＞［**Smart Banners**］を開きます。
2. 必要なSmart Bannerキーをコピーします。

<div id="2-select-a-code-snippet" />

## 2. コードスニペットの選択

実装方法とセキュリティ要件に合ったスニペットを選択します。以下の2つの選択肢があります。

* [標準のWeb SDK](#標準のweb-sdk)：標準的な実装方法です。
* [Advanced SDK Verification](#advanced-sdk-verification)：Web SDKのサプライチェーンを保護する、セキュリティを強化した実装方法です。 CDNの侵害、DNSハイジャック、中間者攻撃に対する保護を強化する場合に使用します。

> ❗️ **Warning**
>
> 標準のWeb SDKからAdvanced SDK Verificationに切り替える場合は、既存のスニペットを新しいものに置き換えてください。既存のスニペットを残したまま、新しいスニペットを追加しないでください。

<div id="standard-web-sdk" />

### 標準のWeb SDK

標準のWeb SDKを実装するには、このスニペットを使用します。 SDKを読み込むすべてのページの`<head>`タグの先頭近くに貼り付けてください。

<Accordion title="Smart Bannersなし">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Inject SDK
  var o = document.createElement("script"),
      p = document.getElementsByTagName("script")[0];
  o.async = 1;
  // Replace WEB_DEV_KEY with your Web SDK ID
  o.src = "https://websdk.appsflyersdk.com?" + "st=pba&af_id=WEB_DEV_KEY";
  p.parentNode.insertBefore(o, p);
</script>
```

</Accordion>

<Accordion title="Smart Bannersあり">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Inject SDK
  var o = document.createElement("script"),
      p = document.getElementsByTagName("script")[0];
  o.async = 1;
  // Replace WEB_DEV_KEY with your Web SDK ID
  o.src = "https://websdk.appsflyersdk.com?" + "st=pba,banners&af_id=WEB_DEV_KEY";
  p.parentNode.insertBefore(o, p);
  AF('banners', 'showBanner');
</script>
```

</Accordion>

### Advanced SDK Verification

Advanced SDK Verificationは、Web SDKのサプライチェーンを保護します。ユーザーのブラウザで実行されるコードが、AppsFlyerが公開したコードと完全に一致することを検証します。 SDKのソースコード自体は標準の実装と同じで、配信と検証の仕組みのみが異なります。

Advanced SDK Verificationには、以下の特徴があります。

* CDNの侵害、DNSハイジャック、中間者攻撃に対する保護を強化します。
* SDKの読み込み時間が約250ミリ秒長くなります。

Advanced SDK Verificationの使用は任意です。標準の実装も引き続き完全にサポートされており、サードパーティのアナリティクスピクセルで一般的に採用されている方式です。 Advanced SDK Verificationは、その標準方式に追加の保護を提供します。

Webサイトでnonceを使用したContent Security Policy（CSP）を適用している場合は、「プライバシー管理」の[Content Security Policy（CSP）](#content-security-policycsp)を参照し、nonceに対応したスニペットを使用してください。

<Accordion title="Smart Bannersなし">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["pba"]
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<Accordion title="Smart Bannersあり">

```html
<script>
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["banners", "pba"]
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="3-deploy-the-snippet" />

## 3. スニペットの設置

ステップ2で選択したスニペットを、以下のいずれかの方法で設置します。ページの読み込み1回につき、SDKが1回だけ読み込まれるようにしてください。

<Accordion title="方法A：Webサイトに直接追加">

すべてのページで、以下を行います。

1. ステップ2のスニペット内の`WEB_DEV_KEY`をWeb SDK IDに置き換えます。該当する場合は`YOUR_BANNER_KEY`も置き換えます。
2. Webサイトの`<head>`タグの先頭近くにスニペットを貼り付けます。

</Accordion>

<Accordion title="方法B：Google Tag Manager（GTM）経由で設置">

ページの読み込み1回につきSDKが1回だけ読み込まれるようにし、GTMの優先順位設定を使って、ページの読み込み開始後すぐにSDKが読み込まれるようにしてください。

1. Google Tag Managerを開きます。
2. AppsFlyer Web SDK用の新しいタグを作成します。
3. タグの種類として［**Custom HTML**］を選択します。
4. 用途がわかるタグ名を付けます。
5. ［**Tag Configuration**］にステップ2のスニペットを貼り付けます。
6. ［**Save**］をクリックします。
7. トリガーを追加します。
   * すべてのページを対象とする場合：
     1. ［**Add Trigger**］をクリックします。
     2. ［**All Pages**］を選択します。
     3. ［**Save**］をクリックします。
     4. タグ名を入力し、［**Save**］をクリックします。
   * 特定のページを対象とする場合：
     1. ［**Save Tag**］をクリックします。
     2. GTMのメイン画面で［**Triggers**］を選択します。 ［**New**］をクリックします。
     3. 鉛筆アイコンをクリックします。
     4. トリガーの種類として［**Page View**］を選択します。
     5. ［**Some Page Views**］を選択します。
     6. 必要に応じて、ページとトリガーの条件を設定します。
     7. ［**Save**］をクリックします。
     8. トリガーをAppsFlyer Web SDKのタグに紐付けます。
        1. <span class="af-ol-a"></span> **GTM**のメイン画面で［**Tags**］を選択します。
        2. 作成したタグを選択します。
        3. トリガーのパネルで鉛筆アイコンをクリックします。
        4. 作成したページビュートリガーを選択します。
        5. ［**Save**］をクリックします。

> 📘 **Note**
>
> GTMのカスタムテンプレートはAdvanced SDK Verificationに対応していません。サンドボックス環境の制約により、検証に必要なintegrity属性を設定できないためです。代わりに［**Custom HTML**］タグを使用してください。

</Accordion>

<Accordion title="方法C：Adobe Launch Tag Manager経由で設置">

<div id="create-a-property-in-adobe-experience-cloud" />

#### Adobe Experience Cloudでプロパティを作成

1. Adobe Experience Cloud＞Launchを開きます。
2. Adobe Experience Cloud Launchで［**Go to Launch**］をクリックします。
3. ［**New Property**］をクリックします。
4. プロパティ名を付けます。
5. ［**Platform**］で［**Web**］を選択します。
6. Webサイトのドメインを入力します。
7. ［**Save**］をクリックします。

<div id="add-the-snippet-to-the-adobe-launch-property" />

#### Adobe Launchのプロパティにスニペットを追加

1. ［**My web property**］ページで［**Rules**］タブを選択します。
2. ルール名を付けます。推奨名：Load web SDK。
3. ［**IF**］セクションの［**Events**］で［**Add**］をクリックします。
   * ［**Event Type**］で［**Core – DOM Ready**］を選択します。
   * ［**Keep Changes**］をクリックします。
4. ［**THEN**］セクションの［**Actions**］で［**Add**］をクリックします。
   * ［**Action Type**］で［**Custom Code**］を選択します。
   * ［**JavaScript**］＞［**Open Editor**］を選択し、ステップ2のスニペットを貼り付けます（コードを囲む行は除きます）。
   * ［**Keep Changes**］をクリックしてコードエディターを閉じます。
5. ［**Save**］をクリックします。

<div id="add-the-adobe-launch-tag-to-the-website" />

#### WebサイトにAdobe Launchタグを追加

1. ［**My web property**］ページで［**Environments**］タブを選択します。
2. 公開する環境（開発または本番）の行を探します。
3. 該当する行の［**Install**］列にあるボックスアイコンをクリックします。
4. ［**Web Install Instructions**］ダイアログでスクリプトのコードスニペットをコピーし、ダイアログを閉じます。
5. Webサイトのheadセクションにコードスニペットを貼り付けます。

<div id="publish-the-adobe-launch-environment" />

#### Adobe Launchの環境を公開

1. ［**My web property**］ページで［**Publishing**］タブを開きます。
2. ［**Development**］セクションで［**Add New Library**］をクリックします。
   * ライブラリ名を付け、環境を選択します。
   * ［**RESOURCE CHANGES**］で［**Add a Resource**］をクリックします。
   * ［**Rules**］＞［**Load web SDK**］＞［**Latest**］＞［**Select & Create a New Revision**］をクリックします。
   * ［**Save**］をクリックします。
3. ［**Development**］セクションで以下を行います。
   * 新しく作成したライブラリの横にある操作メニュー（3点アイコン）をクリックし、［**Build for Development**］を選択します。
   * 操作メニューをもう一度クリックし、［**Submit for Approval**］を選択します。
4. ［**Submitted**］セクションで以下を行います。
   * 操作メニューをクリックし、［**Build for Staging**］を選択します。
   * 操作メニューをもう一度クリックし、［**Approve for Publishing**］を選択します。
5. ［**Approved**］セクションで以下を行います。
   * 操作メニューをクリックし、［**Build & Publish to Production**］を選択します。

</Accordion>

<div id="4-make-sure-the-sdk-is-working" />

## 4. SDKの動作確認

インストール後、ブラウザの開発者ツールでネットワークリクエストを調べ、SDKがリクエストを送信していることを検証します。

<Image align="center" alt="DevToolsのスクリーンショット" src="https://files.readme.io/a1bb1f22e9d30059830239e7a4d13d7cde106a3363502cb9e8a054d6e8d65dff-43492318562833.png" width="1015px" />

**SDKの動作を確認するには、以下の手順に従います。**

1. Webサイトを開きます。
2. ブラウザの開発者ツールを開きます。
3. （A）［**Network**］タブを開きます。
4. ページを再読み込みします。
5. （B）`appsflyer`で絞り込みます。以下の2つのリクエストが表示される場合があります。
   * **SDKローダー**：リクエストURLが`https://websdk.appsflyersdk.com`で始まります。 SDKスクリプトが正常に読み込まれたことを確認できます。
   * **イベントデータ**：リクエストURLが`https://wa.appsflyer.com/events`で始まります。 SDKがAppsFlyerにイベントデータを送信していることを確認できます。
6. （C）［**events**］のメッセージ（`wa.appsflyer.com`への呼び出し）を選択します。
7. ［Headers］の（D）で以下を確認します。
   * リクエストURLが`https://wa.appsflyer.com/events?site-id=`で始まること。
   * `site_id`クエリパラメータが`WEB_DEV_KEY`と一致すること。
   * ステータスコードが200であること。
8. `site_id`が、AppsFlyerの上部メニューの［**マイアプリ**］にある`WEB_DEV_KEY`と一致することを確認します。
9. SDKが1回だけ読み込まれていることを確認します。 SDKを複数回読み込むと、動作しなくなることがあります。

> 📘 **Note**
>
> Web SDKのインストール状況やイベントが正しく発生することを、リアルタイムに画面で確認するには、Web SDKテストページを使用してください。

<div id="5-set-and-record-events" />

## 5. イベントの設定と記録

Web SDKの初期化後は、基本的な訪問の計測に加えて、ユーザーの具体的な操作も記録できます。このセクションでは、**JavaScript**または**Google Tag Manager**を使って、購入や新規登録などのカスタムイベントを定義し、記録する方法を説明します。

<Accordion title="イベントの設定">

イベントはWeb計測の基本となる要素で、ビジネスにとって価値のあるユーザーの具体的な操作を表します。これらの操作を記録するには、各イベントの処理とパラメータを定義し、収益やカスタムメタデータなどの適切なイベントパラメータがAppsFlyerに送信されるようにする必要があります。

**イベントの例（収益を伴う購入イベント）**

```javascript
AF('pba', 'event', {eventType: 'EVENT', eventName: 'purchase', eventRevenue: 12, eventValue: {"key1": 123, "key2": "name", "af_customer_event_id": "evt-abc-001"}});
```

<div id="web-sdk-event-parameters-table" />

<Accordion title="Web SDKのイベントパラメータ一覧">

| パラメータ名 | 必須 | 説明 |
| --- | --- | --- |
| `eventType` | はい | イベントの種類。形式：文字列。このパラメータには、常に`EVENT`を設定します。例：`eventType: "EVENT"` |
| `eventName` | はい | イベント名。形式：文字列。例：Purchase、Subscription |
| `eventRevenue` | いいえ | コンバージョンイベントに計上する収益。形式：浮動小数点数。 |
| `eventRevenueCurrency` | いいえ | 収益の通貨。 ISO 4217に準拠した3文字の通貨コード。デフォルト：USD。形式：文字列。 |
| `eventValue` | いいえ | イベントの詳細を表すパラメータのマップ。商品SKUや商品ごとの価格など、詳細なアプリ内イベント情報を送信するために使用します。形式：JSON。例：`{"sku": "ABC123", "color": "blue", "unit_price": 3.99, "currency": "USD"}`。上限：3,000文字（超過分は切り捨てられます）。 |

</Accordion>

</Accordion>

<Accordion title="ページの読み込み時にイベントを記録">

**サンクスページ**や確認ページなど、リダイレクトで完了するコンバージョンに使用する標準的な方法です。

**JavaScript**にウィンドウの読み込みメソッドを追加するか、**Google Tag Manager**でページビュートリガーを設定して実装できます。

> 🚧 **Important**
>
> 以下のコードは説明用のサンプルです。**そのまま使用せず**、サイトの構造に合わせて調整してください。

<div id="example-record-event-via-af-web-sdk" />

<Accordion title="例：AF Web SDKでイベントを記録">

ニュースレター登録後のサンクスページなど、リダイレクトによって発生するコンバージョンの記録に適した方法です。

**使用例：** ユーザーがニュースレターへの登録を完了し、確認ページにリダイレクトされます。そのページが表示された時点で、登録イベントを記録します。

**JavaScriptでのページ読み込みの例：**

```javascript
window.onload = function(){
  AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category': 'holiday_promotion'}, eventName: 'subscription'});
}
```

**処理の流れ：**

1. ページに必要なコンテンツが読み込まれます。
2. ウィンドウの読み込みが完了すると（`window.onload`）、スクリプトが`AF()`メソッドを自動で呼び出します。
3. **subscription**イベントが、関連するメタデータ（カテゴリとラベル）とともにAppsFlyerに直接送信されます。

</Accordion>

<div id="example-record-event-via-gtm" />

<Accordion title="例：GTMでイベントを記録">

サンクスページの読み込み時にタグを発火させることで、ニュースレター登録などのコンバージョンの完了を記録します。

<div id="1-set-up-a-thank-you-page" />

#### 1. サンクスページの設定

以下のHTML構造ではGTMを読み込み、GTM経由でWeb SDKを読み込みます。関数や`localStorage`を使ってGTMにデータを渡す方法も示しています。

```html
<html>
<head>
    <script>
        // Google Tag Manager loads the Web SDK
        (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
        new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
        j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
        'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
        })(window,document,'script','dataLayer','GTM-XXXX');
    </script>
    <script>
        function getResponseFromServer() {
            return JSON.stringify({ action: 'subscribe', category: 'site actions', label: userEmail })
        }
        localStorage.setItem('data', JSON.stringify({ action: 'subscribe', category: 'site actions', label: 'user@email.com' }));
    </script>
</head>
<body>
    <h1>Thank You for Subscribing to Our Newsletter</h1>
</body>
</html>
```

<div id="2-configure-the-gtm-tag" />

#### 2. GTMタグの設定

1. GTMで新しいタグを作成し、タグの種類として［**Custom HTML**］を選択します。
2. 区別しやすい名前（例：AF Subscription Event）を付けます。
3. HTMLの入力欄に以下のスクリプトを貼り付けます。

   ```javascript
   AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'subscription'});
   ```
4. ［**Advanced Settings**］＞［**Tag Sequencing**］を展開します。メインのWeb SDK初期化タグの後に発火するよう設定されていることを確認します。
5. サンクスページの［**Page View**］で、このタグが発火するトリガーを設定します。

</Accordion>

</Accordion>

<Accordion title="ユーザーの操作時にイベントを記録">

ページの再読み込みを伴わない操作（ボタンクリック、ダウンロード、カートへの追加）の計測に使用します。

通常は、**HTML要素**にクリックリスナーを紐付けるか、**Google Tag Manager**の変数を使って対象の要素IDやCSSセレクターを特定し、操作を計測します。

> 🚧 **Important**
>
> 以下のコードは説明用のサンプルです。**そのまま使用せず**、サイトの構造に合わせて調整してください。

<div id="example-record-event-via-af-web-sdk-interaction" />

<Accordion title="例：AF Web SDKでイベントを記録">

**Checkout**ボタンや**Download**ボタンのクリックなど、ページ上の特定の操作を計測する場合に使用します。

**使用例：** ECサイトで、ユーザーがカート内の［**Checkout**］ボタンをクリックした瞬間に、**checkout**イベントを記録します。

**JavaScriptでのユーザー操作の例：**

```html
<html>
<head>
    <script>
        window.onload = function () {
            document.getElementById('checkout').addEventListener('click', function () {
                AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'checkout'});
            });
        }
    </script>
</head>
<body>
    <h1>Shopping Cart</h1>
    <button id='checkout'>Checkout</button>
</body>
</html>
```

**処理の流れ：**

1. ページの読み込み時に、スクリプトがID`checkout`の要素に**click**イベントリスナーを紐付けます。
2. ユーザーがボタンをクリックすると、コールバック関数が呼び出されます。
3. 関数は必要なデータ（例：`localStorage`のデータ）を取得し、`AF()`メソッドに渡すことができます。
4. SDKが**checkout**イベントをAppsFlyerに送信します。

</Accordion>

<div id="example-record-event-via-gtm-interaction" />

<Accordion title="例：GTMでイベントを記録">

GTMの組み込み変数とトリガーを使って、［**Checkout**］ボタンのクリックなど、特定の操作を記録します。

<div id="1-set-up-a-checkout-page" />

#### 1. チェックアウトページの設定

```html
<html>
<head>
    <script>
        (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
        new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
        j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
        'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
        })(window,document,'script','dataLayer','GTM-XXXX');
    </script>
</head>
<body>
    <h1>Shopping Cart</h1>
    <button id='checkout'>Checkout</button>
</body>
</html>
```

<div id="2-configure-gtm-variables-and-triggers" />

#### 2. GTMの変数とトリガーの設定

1. <span class="af-ol-a"></span>GTMで［**Variables**］＞［**Configure**］をクリックし、組み込み変数の一覧で［**Click Element**］を有効にします。
2. 新しいユーザー定義変数を作成します（種類：［**All Elements**］）。
3. 新しい**トリガー**を作成します。
   * トリガーの種類：［**Click - All Elements**］。
   * 発火条件：［**Some Clicks**］。
   * 条件：［**Click Element**］がCSSセレクター`#checkout`に一致すること。

<div id="3-create-the-interaction-tag" />

#### 3. 操作時に発火するタグの作成

1. <span class="af-ol-a"></span>チェックアウト操作用の新しい［**Custom HTML**］タグを作成します。
2. 操作時に実行するスクリプトを貼り付けます。

   ```html
   <script>
     AF('pba', 'event', {eventType: 'EVENT', eventValue: {'category' : 'holiday_promotion'}, eventName: 'checkout'});
   </script>
   ```
3. 前の手順で作成した「Checkout Click」トリガーを割り当てます。

</Accordion>

</Accordion>

<Accordion title="イベント実装のベストプラクティス">

データを正確に記録し、正常に送信するため、以下の技術要件を確認してください。

* **読み込み順序：** イベントを呼び出す前に、Web SDKの関数タグがページ内で完全に読み込まれていることを確認してください。
* **データ形式：** イベントの値に特殊文字を含めないでください。たとえば、収益には通貨記号を含めず数値を使用します（`$10.50`ではなく`10.50`）。
* **文字数制限：**`eventValue`の文字列は簡潔にしてください。3,000文字を超えた部分は切り捨てられます。
* **イベントの重複排除：**`eventValue`内で`af_customer_event_id`を送信し、イベントごとに一意の値を設定することを推奨します。特に、同じイベントをWeb SDKとサーバー間（S2S）APIの両方で送信する場合に重要です。 AppsFlyerはこの値をアドネットワークに転送します。アドネットワークは、AppsFlyerから受信したサーバー側イベントと、自社のピクセルから受信した同じイベントとの重複排除に使用します。
* **収益の設定先：**`eventRevenue`は、購入やサブスクリプションの確定など、実際に金銭の授受が発生したイベントにのみ設定してください。金額を伴っていても実際の収益ではないイベント（カート追加、チェックアウト開始、コンテンツ閲覧など）では、eventValue内のaf\_priceとaf\_currencyを使用します。チェックアウトと購入の両方で`eventRevenue`を送信すると、すべてのレポートで収益が二重計上されます。
* **イベント名：** イベント名に`_web`など、プラットフォームを示す接尾辞を付けないでください。ダッシュボードやローデータでは、プラットフォームはすでに分析軸として用意されています。クロスプラットフォームレポートを統一するため、モバイルアプリと同じイベント名を使用してください。

</Accordion>

<div id="6-set-customer-user-id" />

## 6. カスタマーユーザーIDの設定

イベント計測の実装後、`setCustomerUserId`で永続的な識別子を設定し、Web上の行動を他のプラットフォーム（モバイル、PC、CTV）と紐付けます。これにより、プラットフォームをまたぐユーザージャーニーを一元的に把握できます。

**主なルール**

* **一貫性：** モバイルアプリの実装と同じCUIDを使用してください（モバイルの`setCustomerUserId`については、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/integrate-ios-sdk">iOS</Anchor>、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/integrate-android-sdk#setting-the-customer-user-id">Android</Anchor>、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/basicintegration#set-customer-user-id">Unity</Anchor>を参照）。
* **設定タイミング：** CUIDは、ログイン後や新規登録後など、どの段階でも送信できます。 CUIDを取得できたら、可能な限り早く設定してください。多くの場合、ログインや新規登録によってユーザーを識別できるようになるまで待つ必要があります。
* **構文：** 値は引用符で囲んだ文字列として送信してください。**例：**`AF('pba', 'setCustomerUserId', '663274')`
* **プライバシー：** メールアドレスや電話番号など、個人を特定できる情報（PII）を含めないでください。

<Accordion title="例：新規登録後のCUIDの設定（JavaScript）">

以下のコードは参考用です。そのまま使用しないでください。コードの使用方法が不明な場合は、Web開発者に相談してください。

前提：イベント送信前にWeb SDKがページに読み込まれているものとします。再度読み込まないでください。

シナリオ：

* ユーザーがWebサイトで新規登録します。
* Webサイトのコードがユーザー情報を収集し、サーバーに送信します。
* サーバーがユーザーに一意のCUIDを発行します。
* 新規登録後のサンクスページで、サーバーに新しいCUIDを問い合わせます。
* サーバーのレスポンスを使い、Web SDKの`setCustomerUserId()`メソッドでAppsFlyerのCUIDを設定します。

<div id="a-sign-up-form-example" />

#### 新規登録フォームの例

以下のコードは、簡単な新規登録フォームの例です。フォームが送信されると、メールアドレスが`localStorage`に保存されます。サンクスページへの移動後、ユーザーのメールアドレスをサーバーに送信し、そのアドレスに対応する一意のCUIDを取得します。

```html
<html>
<head>
    <script>
!function(t,e,n,s,a,c,i,o,p){t.AppsFlyerSdkObject=a,t.AF=t.AF||function(){
(t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},
t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,
o.src="https://websdk.appsflyersdk.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),
p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "WEB_DEV_KEY"}})
    </script>
    <script>
        function storeUserEmail() {
            var userEmail = document.getElementById('email').value;
            localStorage.setItem('user_email', userEmail);
        }
    </script>
</head>
<body>
    <h1>Sign Up</h1>
    <form onsubmit="storeUserEmail()" action="/signup" method="post">
        <div><label>Name</label><input type="text" name="name" id="name"></div>
        <br/>
        <div><label>Email</label><input type="email" name="email" id="email"></div>
        <br/>
        <input type="submit" id="submit">
    </form>
</body>
</html>
```

<div id="a-thank-you-page-example" />

#### サンクスページの例

このコードはFetch APIを使用します。ユーザーが入力したメールアドレスをサーバーに送信します。サーバーが新規登録時に一意のCUIDを持つユーザーを作成している場合は、メールアドレスを送信すると、そのユーザーの一意のCUIDが返されます。サーバーから返された一意のCUIDを、`setCustomerUserId`メソッドに渡します。

```html
<html>
<head>
    <script>
!function(t,e,n,s,a,c,i,o,p){t.AppsFlyerSdkObject=a,t.AF=t.AF||function(){
(t.AF.q=t.AF.q||[]).push([Date.now()].concat(Array.prototype.slice.call(arguments)))},
t.AF.id=t.AF.id||i,t.AF.plugins={},o=e.createElement(n),p=e.getElementsByTagName(n)[0],o.async=1,
o.src="https://websdk.appsflyersdk.com?"+(c.length>0?"st="+c.split(",").sort().join(",")+"&":"")+(i.length>0?"af_id="+i:""),
p.parentNode.insertBefore(o,p)}(window,document,"script",0,"AF","pba",{pba: {webAppId: "WEB_DEV_KEY"}})
    </script>
    <script>
        window.onload = function () {
            var userEmail = localStorage.getItem('user_email');
            fetch('users/' + userEmail).then(function (res) {
                res.text().then(function (id) {
                    console.log(id);
                    AF('pba', 'setCustomerUserId', id);
                });
            });
        }
    </script>
</head>
<body>
    <h1>Thank You for Signing Up!</h1>
</body>
</html>
```

</Accordion>

<Accordion title="例：新規登録後のCUIDの設定（Google Tag Manager）">

1. 新規登録ページを設定します。

   以下のコードは、簡単な新規登録フォームの例です。フォームが送信されると、メールアドレスが`localStorage`に保存されます。サンクスページへの移動後、ユーザーのメールアドレスをサーバーに送信し、そのアドレスに対応する一意のCUIDを取得します。

   ```html
   <html>
   <head>
       <script>
           (function (w, d, s, l, i) {
               w[l] = w[l] || []; w[l].push({ 'gtm.start': new Date().getTime(), event: 'gtm.js' });
               var f = d.getElementsByTagName(s)[0], j = d.createElement(s),
                   dl = l != 'dataLayer' ? '&l=' + l : ''; j.async = true;
               j.src = 'https://www.googletagmanager.com/gtm.js?id=' + i + dl;
               f.parentNode.insertBefore(j, f);
           })(window, document, 'script', 'dataLayer', 'GTM-5VJ6C7R');
           function storeUserEmail() {
               var userEmail = document.getElementById('email').value;
               localStorage.setItem('user_email', userEmail);
           }
       </script>
   </head>
   <body>
       <h1>Sign Up</h1>
       <form onsubmit="storeUserEmail()" action="/signup" method="post">
           <div><label>Name</label><input type="text" name="name" id="name"></div>
           <br />
           <div><label>Email</label><input type="email" name="email" id="email"></div>
           <br />
           <input type="submit" id="submit">
       </form>
   </body>
   </html>
   ```
2. 新規登録したユーザー向けのサンクスページを設定します。以下のコードは、GTMトリガーを使って、ユーザーが登録フォームに入力したメールアドレスをサーバーに送信するサンクスページの例です。新規登録時にサーバーが一意のCUIDを持つユーザーを作成している場合は、メールアドレスを送信すると、そのユーザーの一意のCUIDが返されます。サーバーから返された一意のCUIDを、`setCustomerUserId()`メソッドで送信します。

   ```html
   <script>
       window.onload = function () {
           var userEmail = localStorage.getItem('user_email');
           fetch('users/' + userEmail).then(function (res) {
               res.text().then(function (id) {
                   console.log(id);
                   AF('pba', 'setCustomerUserId', id);
               });
           });
       }
   </script>
   ```
3. サンクスページの読み込み後に登録のアトリビューションを行うための新しいタグを追加します。

   <Image align="center" alt="CUIDコンバージョンイベント用の新しいGTMタグの追加" src="https://files.readme.io/c85a3cbc6c9675e4bfa762ff0a9930d58b1e02b13f147342a11b433e1d211b11-360002750309.png" />
4. 区別しやすいタグ名を付け、タグの種類として［**Custom HTML**］を選択します。

   <Image align="center" alt="GTMでのタグ名の設定とCustom HTMLタグの選択" src="https://files.readme.io/beab3305bc50c44c291997fa9b77bf4df7dd5dd9207a1bf766c2e1702e314d2c-360016246418.jpg" />

   ```html
   <script>
       var userEmail = localStorage.getItem('user_email');
       fetch('users/' + userEmail).then(function (res) {
           res.text().then(function (id) {
               console.log(id);
               AF('pba', 'setCustomerUserId', id);
           });
       });
   </script>
   ```
5. 入力欄の下にある［**Advanced Settings**］、続いて［**Tag Sequencing**］を展開し、タグの実行後にコンバージョンが発火するよう設定されていることを確認します。

   <Image align="center" alt="GTMでのコンバージョンタグのTag Sequencing設定" src="https://files.readme.io/67ab225ab5ddfe97da782fe6a0d659b609d930d3cd5e2b4478a19c250968f676-360002902065.png" />
6. コンバージョンタグの発火タイミングを指定するトリガーを設定します。以下の例では、サンクスページの読み込み時に発火します。

   <Image align="center" alt="サンクスページの読み込み時にコンバージョンタグを発火させるGTMトリガーの設定" src="https://files.readme.io/25fd3944971abc811cbe6192cec8c73bb31b3b3c3715a1b8918a71d7f8bf72b1-360002902185.png" />

</Accordion>

<div id="7-manage-privacy" />

## 7. プライバシー管理

イベント計測の実装後、組織内や地域の基準に従うため、セキュリティやプライバシーに関する制限の適用が必要になる場合があります。

<Accordion title="イベント送信のオプトイン・オプトアウト">

計測は以下の2つの方法で制御できます。

<div id="sdk-initial-state-setting-in-the-snippet" />

#### SDKの初期状態の設定（スニペット内）

Webページの初回読み込み時にSDKがイベントの送信を開始するか、明示的な開始指示があるまで待機するかを決定します。この設定はWebスニペット内で定義します。

* イベントを送信する：`{pba: {webAppId: "...", measurementStatus:true}}`
* イベントを送信しない：`{pba: {webAppId: "...", measurementStatus:false}}`

> 📘 **Note**
>
> measurementStatusが空またはNULLの場合、AppsFlyerはmeasurementStatus:trueとして扱います。

<div id="explicit-control" />

#### 明示的な制御

明示的な制御は初期状態の設定より優先され、永続的なファーストパーティCookieを使用します。このCookieには、以下の特徴があります。

* Webサイトのドメインに設定されます。
* Web SDKまたはブラウザが定める期間後に失効します。
* 常にブラウザのCookie設定の影響を受けます。

**コマンド**

* イベント送信を開始する（オプトイン）：`window.AF_SDK.PLUGINS.PBA.enableMeasurement()`
* イベント送信を停止する（オプトアウト）：`window.AF_SDK.PLUGINS.PBA.disableMeasurement()`

</Accordion>

<Accordion title="データの保護とフィルタリング">

Webサイトで厳格なセキュリティやデータプライバシーの規約が求められる場合は、以下の仕組みで、Web SDKとサイト環境・データとの連携方法を設定してください。

<div id="content-security-policy-csp" />

#### Content Security Policy（CSP）

WebサイトでCSPによるJavaScriptの保護が必要な場合、CSPの設定とステップ2で選択したスニペットに応じて、以下の2つの方法を利用できます。

* **selfを使用するCSP**：`script-src`の許可リストに`https://websdk.appsflyersdk.com`を追加します。標準のWeb SDKとAdvanced SDK Verificationのどちらでも使用できます。
* **nonceを使用するCSP**：ポリシーに`script-src 'nonce-...'`を使用している場合は、以下のnonce対応版のAdvanced SDK Verificationを使用します。検証処理に必要な3つすべてのscriptタグにnonceが渡されます。 `{{CSP_NONCE}}`を、リクエストごとにサーバーで生成するnonceの値に置き換えてください。

以下の表は、nonce対応版と各CSPポリシーの互換性を示しています。

| ポリシー | 動作可否 | 補足 |
| --- | --- | --- |
| `script-src 'self'` | いいえ | 外部CDNのオリジンが許可されず、インラインスクリプトもブロックされます。 |
| `script-src 'self' https://websdk.appsflyersdk.com` | 一部のみ | ローダーとSDKは許可されますが、インラインの設定スクリプトはブロックされます。 |
| `script-src 'nonce-...' https://websdk.appsflyersdk.com` | はい | nonceがインラインスクリプトとローダーに適用され、ローダーからSDKのタグにも渡されます。 |
| `script-src 'nonce-...' 'strict-dynamic'` | はい（推奨） | nonceがインラインスクリプトとローダーに適用され、`strict-dynamic`により動的に挿入されるSDKタグにも信頼が引き継がれます。 CDNのオリジンを許可リストに追加する必要はありません。 |

CSPポリシーの互換性

<div id="advanced-sdk-verification-with-csp-nonce-snippets" />

#### CSP nonceを使用するAdvanced SDK Verificationのスニペット

<div id="nonce-without-smart-banners" />

<Accordion title="Smart Bannersなし">

```html
<script nonce="{{CSP_NONCE}}">
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config — nonce forwarded to the injected SDK <script> tag
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["pba"],
    nonce: "{{CSP_NONCE}}"
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.nonce = "{{CSP_NONCE}}";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="nonce-with-smart-banners" />

<Accordion title="Smart Bannersあり">

```html
<script nonce="{{CSP_NONCE}}">
  // Queue — buffers AF() calls until the SDK is ready
  window.AppsFlyerSdkObject = "AF";
  window.AF = window.AF || function() {
    (window.AF.q = window.AF.q || []).push([Date.now()].concat(Array.prototype.slice.call(arguments)));
  };
  // Replace WEB_DEV_KEY with your Web SDK ID
  window.AF.id = window.AF.id || { pba: { webAppId: "WEB_DEV_KEY" }, banners: { key: "YOUR_BANNER_KEY" } };
  window.AF.plugins = {};

  // Manifest loader config — nonce forwarded to the injected SDK <script> tag
  window.AF_LOADER_CONFIG = {
    baseUrl: "https://websdk.appsflyersdk.com",
    plugins: ["banners", "pba"],
    nonce: "{{CSP_NONCE}}"
  };

  // Inject manifest loader
  var loaderScript = document.createElement("script");
  loaderScript.src = "https://websdk.appsflyersdk.com/manifestLoader.v1.js";
  loaderScript.integrity = "sha384-Uncl2YwvjFpFz0PwEfl3bL/0JsOQcDFEpwXHzcN0MBavn9vvFEx5pZxADTq8h+CV";
  loaderScript.crossOrigin = "anonymous";
  loaderScript.nonce = "{{CSP_NONCE}}";
  loaderScript.async = true;
  document.head.appendChild(loaderScript);
</script>
```

</Accordion>

<div id="discard-query-parameters" />

#### クエリパラメータの破棄

URLのクエリパラメータに機密情報が含まれる場合は、AppsFlyerに破棄させることができます。URL、リファラ、`header_referer`が対象です。

* **すべて**のクエリパラメータを破棄する：`af_url=true`を追加します。
* **特定**のパラメータを破棄する：`af_url_mask=param`を使用します。複数のパラメータは`;`で区切ります。

例：

* 元の値：`param1=value1&param2=value2&param3=value3&af_url_mask=param2;param3`
* 結果：`param1=value1&af_url_mask=param2;param3`

</Accordion>

<div id="web-sdk-cookies-reference" />

## Web SDKのCookie一覧

Web SDKは、以下のCookieを設定または使用します。

| Cookie名 | ドメイン | 有効期間 | 使用する条件 | 詳細 |
| --- | --- | --- | --- | --- |
| afUserid | Webサイトのドメイン | 395日 | Accelerated Mobile Pages以外のページ | Webページの読み込みやページ間の移動時にユーザーを識別します。 |
| AF\_SYNC | Webサイトのドメイン | 1週間 | Accelerated Mobile Pages以外のページ | 最終的なユーザー識別子が設定されたことを示します。サイトの読み込み時間を短縮するために使用します。 |
| af\_id | <Anchor target="_blank" href="http://appsflyer.com/">appsflyer.com</Anchor> | 395日 | サードパーティCookieが許可されている、Accelerated Mobile Pages以外のページ | アプリの起動や画面間の移動時にユーザーを識別します。 |
| af\_id | <Anchor target="_blank" href="http://onelink.me/">onelink.me</Anchor> | 395日 | サードパーティCookieが許可されている、Accelerated Mobile Pages以外のページ | リンクバナーやOneLink、またはその両方のエンゲージメントをアプリの起動イベントに紐付けます。 |
| amp-afUserid | AMP CDNまたはWebサイトのドメイン | 1年 | Accelerated Mobile Pages |  |
| AF\_DEFAULT\_MEASUREMENT\_STATUS | Webサイトのドメイン | 395日 | Accelerated Mobile Pages以外のページ | 同意の状態を保存します。ユーザーが同意するまでSDKの動作を停止します。デフォルトでは設定されません。<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#sending-events-optinoptout">同意に基づく制御</Anchor>を設定している場合にのみ使用します。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01KGJCGCPZDJ446QHW80H9Z4C3=%E6%A6%82%E8%A6%81 h_01M11M9ZXB0PFFPKVDCGVD0RFT=sdk%E3%81%AE%E6%89%8B%E5%8B%95%E5%AE%9F%E8%A3%85 ai-prompt=ai%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AB%E3%82%88%E3%82%8Bsdk%E3%81%AE%E5%AE%9F%E8%A3%85 h_01UJZDE8GXD6NCF10EPF91DH=ai%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%AB%E3%82%88%E3%82%8Bsdk%E3%81%AE%E5%AE%9F%E8%A3%85 step-1-obtain-your-keys=1-%E3%82%AD%E3%83%BC%E3%81%AE%E5%8F%96%E5%BE%97 h_01KP11XJV8B56W7FK2KAAFH0NE=1-%E3%82%AD%E3%83%BC%E3%81%AE%E5%8F%96%E5%BE%97 step-2-select-a-code-snippet=2-%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E h_01KP11XJV8RDV378GMFF0DVZ8V=2-%E3%82%B3%E3%83%BC%E3%83%89%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E standard=%E6%A8%99%E6%BA%96%E3%81%AEweb-sdk h_01KP11XJV8MN64YV17D1M0T5B9=%E6%A8%99%E6%BA%96%E3%81%AEweb-sdk h_01KP11XJV8ZGF4SDXJH6FKX18E=advanced-sdk-verification step-3-deploy-the-snippet=3-%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E8%A8%AD%E7%BD%AE h_01KP11XJV8JQ5S2BBS18RV2H2R=3-%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%81%AE%E8%A8%AD%E7%BD%AE create-a-property-in-adobe-experience-cloud=adobe-experience-cloud%E3%81%A7%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%82%92%E4%BD%9C%E6%88%90 h_01KP11XJV9RWY4TTWACW69YGJH=adobe-experience-cloud%E3%81%A7%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%82%92%E4%BD%9C%E6%88%90 add-the-snippet-to-the-adobe-launch-property=adobe-launch%E3%81%AE%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AB%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%82%92%E8%BF%BD%E5%8A%A0 h_01KP11XJV9ZHMP9M85S3KG0V6R=adobe-launch%E3%81%AE%E3%83%97%E3%83%AD%E3%83%91%E3%83%86%E3%82%A3%E3%81%AB%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E3%82%92%E8%BF%BD%E5%8A%A0 add-the-adobe-launch-tag-to-the-website=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%ABadobe-launch%E3%82%BF%E3%82%B0%E3%82%92%E8%BF%BD%E5%8A%A0 h_01KP11XJVBV5J9E0HV5DM9HS7B=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%ABadobe-launch%E3%82%BF%E3%82%B0%E3%82%92%E8%BF%BD%E5%8A%A0 publish-the-adobe-launch-environment=adobe-launch%E3%81%AE%E7%92%B0%E5%A2%83%E3%82%92%E5%85%AC%E9%96%8B h_01KP11XJVB0Y4RCBS9QCFBAKRD=adobe-launch%E3%81%AE%E7%92%B0%E5%A2%83%E3%82%92%E5%85%AC%E9%96%8B 2-make-sure-the-sdk-is-working=4-sdk%E3%81%AE%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D h_01KGJCGCPZ38XZAY8SXB48YWBD=4-sdk%E3%81%AE%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D 3-set-and-record-events=5-%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%A8%E8%A8%98%E9%8C%B2 h_01KGJCGCPZMPX1FH58MVGM9VQS=5-%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%A8%E8%A8%98%E9%8C%B2 h_01KP3CJBZXV66CCP4N0482DG1N=web-sdk-event-parameters-table h_01KP3CJBZXB328CABH2QCRXTHX=example-record-event-via-af-web-sdk h_01KP3CJBZXM3WK0JYB6S8P6SMQ=example-record-event-via-gtm 1-set-up-a-thank-you-page=1-%E3%82%B5%E3%83%B3%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGJCGCPZQDP9KVBSE1Z1GT48=1-%E3%82%B5%E3%83%B3%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E8%A8%AD%E5%AE%9A 2-configure-the-gtm-tag=2-gtm%E3%82%BF%E3%82%B0%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGJCGCPZ2YVRY6VYJ0BTC14N=2-gtm%E3%82%BF%E3%82%B0%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KP3CJBZXD6MPTQ0KCPMTM1Y9=example-record-event-via-af-web-sdk-interaction h_01KP3CJBZX53G1HABG3TKN2X6S=example-record-event-via-gtm-interaction 1-set-up-a-checkout-page=1-%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%82%A2%E3%82%A6%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGJCGCQ0858AAJC82Y2G0GNP=1-%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%82%A2%E3%82%A6%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E8%A8%AD%E5%AE%9A 2-configure-gtm-variables-and-triggers=2-gtm%E3%81%AE%E5%A4%89%E6%95%B0%E3%81%A8%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGJCGCQ0GGYDQBP9CJNM9AXQ=2-gtm%E3%81%AE%E5%A4%89%E6%95%B0%E3%81%A8%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A 3-create-the-interaction-tag=3-%E6%93%8D%E4%BD%9C%E6%99%82%E3%81%AB%E7%99%BA%E7%81%AB%E3%81%99%E3%82%8B%E3%82%BF%E3%82%B0%E3%81%AE%E4%BD%9C%E6%88%90 h_01KGJCGCQ0EV557QF3CGZ6YB4X=3-%E6%93%8D%E4%BD%9C%E6%99%82%E3%81%AB%E7%99%BA%E7%81%AB%E3%81%99%E3%82%8B%E3%82%BF%E3%82%B0%E3%81%AE%E4%BD%9C%E6%88%90 4-set-customer-user-id=6-%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%83%BC%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCid%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGJCGCQ0RNBW7V5T4PXVXQW1=6-%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%83%BC%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BCid%E3%81%AE%E8%A8%AD%E5%AE%9A a-sign-up-form-example=%E6%96%B0%E8%A6%8F%E7%99%BB%E9%8C%B2%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E4%BE%8B h_01KGJCGCQ0M0ESXFMK45PJ3SX9=%E6%96%B0%E8%A6%8F%E7%99%BB%E9%8C%B2%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E4%BE%8B a-thank-you-page-example=%E3%82%B5%E3%83%B3%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BE%8B h_01KGJCGCQ0FMKFKM2SWV2794T5=%E3%82%B5%E3%83%B3%E3%82%AF%E3%82%B9%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E4%BE%8B 5-manage-privacy=7-%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E7%AE%A1%E7%90%86 h_01KGJCGCQ01PQWT44ZWE329DWX=7-%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E7%AE%A1%E7%90%86 sdk-initial-state-setting-in-the-snippet=sdk%E3%81%AE%E5%88%9D%E6%9C%9F%E7%8A%B6%E6%85%8B%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E5%86%85 h_01KGJCGCQ0AQM3Y9NNCJF2XP9G=sdk%E3%81%AE%E5%88%9D%E6%9C%9F%E7%8A%B6%E6%85%8B%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88%E5%86%85 explicit-control=%E6%98%8E%E7%A4%BA%E7%9A%84%E3%81%AA%E5%88%B6%E5%BE%A1 h_01KGJCGCQ07KKYGN5JZF41A6W7=%E6%98%8E%E7%A4%BA%E7%9A%84%E3%81%AA%E5%88%B6%E5%BE%A1 content-security-policy-csp=content-security-policycsp h_01KGJCGCQ0QB7NK6YNZT5XJVJY=content-security-policycsp advanced-sdk-verification-with-csp-nonce-snippets=csp-nonce%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8Badvanced-sdk-verification%E3%81%AE%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 h_01KP11XJV88YB2NSBZJTX9K7ZQ=csp-nonce%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8Badvanced-sdk-verification%E3%81%AE%E3%82%B9%E3%83%8B%E3%83%9A%E3%83%83%E3%83%88 h_01KP3CJBZXQ4D538H0T7N9FZ6Z=nonce-without-smart-banners h_01KP3CJBZX8K3WK6RHQMB029VN=nonce-with-smart-banners discard-query-parameters=%E3%82%AF%E3%82%A8%E3%83%AA%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A0%B4%E6%A3%84 h_01KGJCGCQ010K4RMFMGHD5NDC3=%E3%82%AF%E3%82%A8%E3%83%AA%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A0%B4%E6%A3%84 web-sdk-cookies-reference=web-sdk%E3%81%AEcookie%E4%B8%80%E8%A6%A7 h_01KGJCGCQ03A1H7NA5ZGPSGKP3=web-sdk%E3%81%AEcookie%E4%B8%80%E8%A6%A7" />
