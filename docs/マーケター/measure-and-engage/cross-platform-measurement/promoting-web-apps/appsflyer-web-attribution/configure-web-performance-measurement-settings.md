---
title: Web Performance Measurementの設定
metadata:
  keywords:
    - Web Attribution
    - Web Attribution SDK
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
  created_at: '2026-02-05T08:47:53Z'
  edited_at: '2026-11-18T18:25:14Z'
  id: 43541863890961
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43541863890961
---
> **概要：** Webアトリビューションを設定し、Webサイトの訪問、コンバージョン、ユーザーのアクティビティを、どのようにマーケティングキャンペーンの成果として計測するかを指定します。設定には、アトリビューション期間、ユーザー獲得イベント、リエンゲージメントのルール、除外ドメインが含まれます。

<div id="overview" />

## 概要

Webアトリビューションの設定は、AppsFlyerがWebサイト上のユーザーの行動をどのように計測・アトリビューションするかを定義します。これらの設定で、次の内容が決まります。

* ユーザー獲得とみなすイベント。
* その後のイベントを流入元の成果として計測する期間。
* ユーザーを再訪問（リエンゲージメント）または再獲得とみなす条件。
* アトリビューションから除外するドメイン。

<div id="who-should-configure-these-settings" />

### 設定の担当者

通常は、マーケティングチームやグロース担当者が、ビジネス目標に基づいて設定します。 SDKの実装やドメイン設定には、技術チームの協力が必要になる場合があります。

<div id="accessing-web-attribution-settings" />

### Webアトリビューション設定へのアクセス

Webアプリのアトリビューション設定を開くには：

1. AppsFlyerで［**マイアプリ**］に移動します。
2. リストからWebアプリを選択します。
3. ［**アプリ設定**］＞［**アトリビューション**］に移動します。

<div id="quick-reference" />

## 設定一覧

| 設定項目 | デフォルト | 選択肢 | 編集可否 | 設定の対象 |
| --- | --- | --- | --- | --- |
| アプリ名 | ユーザーが入力 | 1～100文字 | はい | AppsFlyerでの表示名 |
| 完全なURL（プライマリドメイン） | ユーザーが入力 | 1～500文字 | いいえ | アプリの識別子と主な除外ドメイン |
| Web SDK ID | 自動生成 | 1～550文字 | いいえ | イベント収集用のSDK識別子 |
| 通貨 | ユーザーが選択 | ISOコード | はい | 収益とROIのレポート |
| タイムゾーン | ユーザーが選択 | IANAタイムゾーン | 一部のみ | レポートのタイムスタンプ |
| ユーザー獲得イベント | 初回訪問 | イベント名 | はい | ユーザーを獲得したとみなすタイミング |
| ルックバック期間（UA） | 30日 | 1時間～90日 | はい | ユーザー獲得につながったタッチポイントを探す期間 |
| リエンゲージメント期間 | 30日 | 1時間～90日 | はい | リターゲティングの成果として計測する期間 |
| 休眠期間（リエンゲージメント） | 無効 | 0～30日 | はい | リターゲティングの対象となる最短の休眠期間 |
| アトリビューション期間 | 無期限 | 用意された選択肢から選択 | はい | イベントをユーザー獲得元の成果として計測する期間 |
| 休眠期間（再獲得） | 90日 | 1～180日 | はい | ユーザーを離脱したとみなすタイミング |
| 再獲得イベント | 訪問 | イベント名 | はい | 離脱したユーザーの復帰を判断するイベント |
| 除外ドメイン | プライマリのみ | 最大100件 | はい | アトリビューションで無視するドメイン |

**制約：**  
リエンゲージメントの休眠期間は、再獲得の休眠期間**以下**に設定する必要があります。この条件を満たさないと、リターゲティングの対象になる前にユーザーが再獲得される可能性があります。

<div id="basic-settings" />

## **基本設定**

Webアプリの基本設定は次のとおりです。

* アプリ名
* 完全なURL
* Web SDK ID
* 通貨
* タイムゾーン

詳細は、<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer#web">AppsFlyerへのアプリの追加</Anchor>をご覧ください。

<div id="user-acquisition-settings" />

## ユーザー獲得の設定

ユーザー獲得（UA）の設定は、ユーザーを初めて獲得したタイミングの識別方法と、その獲得をどの流入元の成果として計測するかを定義します。

<div id="user-acquisition-event" />

<Accordion title="ユーザー獲得イベント">

ユーザー獲得のトリガーとなるイベントです。ユーザーを実際に「獲得した」とみなすタイミングを定義する、ビジネス上の重要なアクションです。

<div id="why-customize" />

#### カスタマイズする理由

デフォルトの**初回訪問**だけでは、ユーザーの価値を十分に判断できない場合があります。広告の誤クリックや、訪問直後の離脱も考えられるためです。この設定をカスタマイズすると、単に興味を持ってクリックしただけではなく、意味のある行動につながった流入元に長期的な価値（LTV）を計上できます。

**デフォルト：** 初回訪問（Webサイトへの初回訪問時にユーザーを獲得したとみなします）

<div id="common-alternatives-by-industry" />

#### 業種別の主な代替イベント

| **業種** | **推奨するユーザー獲得イベント** |
| --- | --- |
| 銀行・金融 | registrationまたはfirst\_time\_deposit |
| Eコマース | sign\_upまたはfirst\_purchase |
| フードデリバリー | first\_order |
| SaaS・サブスクリプション | subscription\_start |
| ゲーム | sign\_up、tutorial\_complete、first\_purchaseのいずれか |

<div id="how-it-works" />

#### 動作の仕組み

**初回訪問**に設定した場合：

* ユーザーは、Webサイトへの初回訪問時にその場で獲得したとみなされます。
* 初回訪問からアトリビューションを開始します。

**カスタムイベント**（sign\_upなど）に設定した場合：

* 初回訪問から対象イベントを実行するまでが、**ユーザー獲得前の期間**となります。
* 獲得前のイベントは、ルックバック期間内の最後の非オーガニックタッチポイントの成果として計測されます（ラストタッチアトリビューション）。
* カスタムUAイベントが発生すると、**ユーザー獲得コンバージョン**が作成され、長期的なアトリビューションを開始します。

<div id="example-scenario-ua-event--sign_up" />

#### 例（UAイベント＝sign\_up）：

* **0日目：** Facebook広告から訪問→ユーザー獲得前の期間が開始
* **2日目：** Google広告から訪問→最後のタッチポイントであるGoogleに成果の計上先が変更
* **3日目：** ユーザーが登録→ユーザー獲得をGoogle広告の成果として計測

**10日目：** ユーザーが購入→LTV計測のため、購入をGoogleの成果として計測

</Accordion>

<div id="lookback-window-user-acquisition" />

<Accordion title="ルックバック期間（ユーザー獲得）">

ユーザー獲得につながったタッチポイントを特定するために、AppsFlyerがさかのぼる期間です。

この期間により、マーケティングのタッチポイントをどのくらいの間「記憶」するかが決まります。広告経由で訪問したユーザーが後からUAイベントを完了した場合に、その広告の成果として計測できるかどうかを、この設定で決めます。

**デフォルト：** 30日

**設定範囲：** 1時間～90日

<div id="how-it-works-1" />

#### 動作の仕組み

ユーザーがUAイベント（sign\_upなど）を実行すると、この期間内で最も新しい非オーガニックタッチポイントを探し、その流入元の成果としてユーザー獲得を計測します。

<div id="example-1-30-day-lookback" />

#### 例1（ルックバック期間が30日）：

* **0日目：** ユーザーがFacebook広告をクリックしてWebサイトを訪問
* **25日目：** ユーザーがサイトを直接再訪問し、sign\_upイベントを完了
* **結果：** ユーザー獲得をFacebookの成果として計測（30日のルックバック期間内）

<div id="example-2-window-expired" />

#### 例2（期間外）：

* **0日目：** ユーザーがFacebook広告をクリックしてWebサイトを訪問
* **40日目：** ユーザーがサイトを直接再訪問し、sign\_upイベントを完了

**結果：** ユーザー獲得をオーガニックとして記録（30日のルックバック期間外）

</Accordion>

<div id="re-engagement-settings" />

## リエンゲージメントの設定

リエンゲージメントの設定では、獲得済みのユーザーがリターゲティングキャンペーンを通じてサイトに戻ってきた際のアクティビティを、どのようにアトリビューションするかを指定します。

<div id="reengagement-window-item" />

<Accordion title="リエンゲージメント期間">

リエンゲージメントコンバージョン後、そのタッチポイントの成果としてイベントを計測し続ける期間です。

この設定により、ユーザーのアクティビティをリターゲティングキャンペーンの成果として計測する期間が決まります。リターゲティング施策への成果計上と、元の獲得元への長期的なLTVの計上を両立させます。

**デフォルト：** 30日

**設定範囲：** 1時間～90日

<div id="how-it-works-2" />

#### 仕組み

獲得済みのユーザーが非オーガニックの流入元（リターゲティング広告など）を通じて戻り、リエンゲージメントの条件を満たすと、**リターゲティングコンバージョン**が作成されます。この期間内のイベントには、**二重アトリビューション**が適用されます。

1. **メインのアトリビューション**→リターゲティングキャンペーン
   * 目的：リターゲティングキャンペーンの成果として計上
2. **サブのアトリビューション**→元のユーザー獲得元
   * 目的：元の獲得元にユーザーの生涯価値（LTV）全体を計上する、UAビューでの分析に対応

<div id="example-within-window" />

#### 例（期間内）：

* **0日目：** Facebook広告でユーザーを獲得
* **50日目：** ユーザーがメールのリターゲティングキャンペーンをクリックして再訪問（リターゲティングコンバージョンが作成）
* **60日目：** ユーザーが100米ドルの商品を購入（リターゲティングから10日後）
* **結果 ｜ 二重アトリビューション：**
  * **メイン（リターゲティングビュー）：** 100米ドルの購入をメールキャンペーンの成果として計上
  * **サブ（UAビュー）：** ユーザーのLTVとして、Facebook広告にも100米ドルを計上
* **レポート：**
  * 統合ビュー：購入をメールの成果として表示
  * リターゲティングビュー：購入をメールの成果として表示
  * UAビュー：購入をFacebookの成果として表示

</Accordion>

<div id="inactivity-window-for-reengagement" />

<Accordion title="リエンゲージメントの休眠期間">

非オーガニックのタッチポイントによってリエンゲージメント（リターゲティング）コンバージョンが作成されるために必要な、最短の休眠期間です。

すでにWebサイトを活発に利用しているユーザーの行動が、リターゲティングキャンペーンの成果として計上されることを防ぎます。実際に休眠しているユーザーをキャンペーンの対象とすることで、リターゲティングの予算を最適化します。

**デフォルト：** 無効

**設定範囲：** 0（無効）～30日

<div id="how-it-works-3" />

#### 仕組み

**無効の場合：**

* 獲得済みユーザーの非オーガニックタッチポイントごとに、リターゲティングコンバージョンを作成します。

**有効の場合（例：7日）：**

* ユーザーが7日以上利用していない場合のみ、リターゲティングコンバージョンを作成します。
* 直近で利用しているユーザーの場合、訪問は元のユーザー獲得元の成果として計測されます。

**制約：**

* 再獲得の休眠期間を超えることはできません。

<div id="example-7-day-inactivity-window" />

#### 例（休眠期間が7日）：

* **0日目：** Facebook広告でユーザーを獲得
* **3日目：** ユーザーがオーガニックで訪問
* **5日目：** リターゲティング広告をクリック→**リターゲティングコンバージョンは作成されない**（休眠していたのは2日間のみ）
* **15日目：** リターゲティング広告をクリック→**リターゲティングコンバージョンを作成**（12日間の休眠）

</Accordion>

<div id="re-acquisition-settings" />

## 再獲得の設定

再獲得の設定では、休眠ユーザーを「離脱した」とみなすタイミングと、そのユーザーを再獲得する方法を定義します。

<div id="inactivity-window-reacquisition" />

<Accordion title="休眠期間（再獲得）">

アクティビティがまったくない状態がこの期間続くと、ユーザーを「離脱した」とみなします。離脱したユーザーは再獲得の対象となり、新しいユーザー獲得コンバージョンを作成できます。

この設定は、ビジネス上のユーザー離脱の基準を定義します。ユーザーを「離脱した」とみなし、再獲得の対象とするタイミングを決めます。これにより、復帰を促すキャンペーンに、離脱ユーザーを呼び戻した成果を計上できます。

**デフォルト：** 90日

**設定範囲：** 1～180日

<div id="how-it-works-4" />

#### 仕組み

**ユーザーが離脱したとみなされると：**

* 新しいイベントは、元のユーザー獲得元の成果として計測されなくなります。
* ユーザーは、再獲得を待つ「獲得前」の状態になります。
* 元の獲得時のアトリビューション期間は適用されなくなります。

**離脱ユーザーが戻ってくると：**

* 再獲得イベントを実行した場合→新しいUAコンバージョンを作成
* 復帰を促したキャンペーンに、新しい獲得元として成果を計上します。
* レポート上は、まったく新しいユーザー獲得として扱います。

<div id="example-90-day-window" />

#### 例（休眠期間が90日）：

* **0日目：** Google広告でユーザーを獲得
* **50日目：** 最後のアクティビティ
* **140日目：** ユーザーが離脱したと判定（90日間の休眠）
* **145日目：** 復帰を促すメールキャンペーンをクリック

**146日目：** 再獲得イベントを実行→**新しいUAコンバージョン**をメールキャンペーンの成果として計測

</Accordion>

<div id="reacquisition-event" />

<Accordion title="再獲得イベント">

離脱ユーザーの再獲得のトリガーとなるイベントです。再獲得の対象となるのは、離脱したユーザーのみです。

sign\_upやfirst\_purchaseなど、多くのユーザー獲得イベントは、一度しか実行できません。この設定では、離脱ユーザーの復帰を示す、繰り返し実行可能なイベントを定義できます。

**デフォルト：** visit（離脱ユーザーの初回再訪問時に、**その場で再獲得**します）

**主な代替イベント：** sign\_inまたはpurchase

<div id="how-it-works-5" />

#### 仕組み

**カスタムイベント（例：sign\_in）に設定した場合：**

* 離脱ユーザーが再獲得されるには、指定したイベントを実行する必要があります。
* 再獲得が発生する前に、複数回訪問することもあります。
* 実際に再獲得できたかどうかを、より厳密な条件で判断できます。

<div id="example-re-acquisition-event--sign_in" />

#### 例（再獲得イベント＝sign\_in）：

* 90日間の休眠後に、ユーザーが離脱したと判定
* 復帰を促すメールキャンペーンをクリックして訪問→まだ再獲得にはならない
* 翌日にサインイン→再獲得コンバージョンを作成し、メールキャンペーンの成果として計測

</Accordion>

<div id="attribution-window" />

## アトリビューション期間

<div id="time-period" />

<Accordion title="期間">

ユーザー獲得後、そのコンバージョンに対してイベントをアトリビューションする最大期間です。

**デフォルト：** 無期限

**選択肢：** なし、1日、7日、30日、60日、90日、180日、365日、無期限（データ保持期間の制限あり）

</Accordion>

<div id="excluded-domains" />

## 除外ドメイン

アトリビューションから除外するドメインです。指定したドメインとWebサイトの間をユーザーが移動する際に、訪問やイベントをアトリビューションすることを防ぎます。

**目的：**

1. **自サイトへのアトリビューションを防止：** 自社のドメインを除外します。
2. **外部サービスへの遷移を除外：** 決済ゲートウェイや認証サービスを除外します。

<div id="domain-types" />

<Accordion title="ドメインの種類">

<div id="primary-required-automatic" />

#### PRIMARY（必須・自動）

* Webサイトのメインドメイン（アプリ作成時に設定）
* 自動的に追加され、削除できません。
* Webアプリごとに、プライマリドメインは必ず1つです。
* **サブドメインの自動除外：** プライマリドメインを設定すると、そのすべてのサブドメインも自動的に除外されます。
  * 例：example.comを指定すると、shop.example.comやblog.example.comなども自動的に除外されます。
* **除外の効果：** 自サイトへのアトリビューションを行いません。

<div id="internal-optional" />

#### INTERNAL（任意）

* プライマリドメインに含まれない、自社ブランドのほかのドメイン。
* 追加できるのは最大99ドメインです。
* 例：example.co.uk、example.inなど、トップレベルドメインが異なるもの。
* **除外の効果：** 自サイトへのアトリビューションを行いません。

<div id="external-optional" />

#### EXTERNAL（任意）

外部ドメインの除外には、次の2種類があります。

<div id="external-listed-by-you" />

#### 外部ドメイン（お客様が指定）

* Webサイトで直接利用する、自社ブランドに属さないドメイン。
* 決済ゲートウェイ、決済処理サイト、認証サービスなどが該当します。
* 追加できるのは最大99ドメインです。
* 例：auth0.com、okta.com、facebook.com、google.com
* **除外の効果：** 訪問を無視します。

<div id="external-listed-by-appsflyer" />

#### 外部ドメイン（AppsFlyerが指定）

* AppsFlyerが自動的に除外するドメイン：

  **決済サービス**

  * PayPal（決済）
  * Stripe（決済）
  * Adyen（決済）
  * Klarna（決済）
  * Braintree（決済ゲートウェイ）
  * Square（決済）
  * Paddle（決済）
  * Mollie（決済）
  * Alipay（決済）
  * Razorpay（決済）
  * Paytm（決済）
  * PayU（決済）
  * Mercado Pago（決済）
  * Yandex Pay（決済）
  * Naver Pay（決済）

  **OAuth・SSOによるサインイン**

  * Google Sign-In（Googleアカウントのログイン）
  * Apple ID（Appleアカウントのログイン）
  * Microsoft（Microsoft 365 / Entraアカウントのログイン）
  * Microsoft Live（Outlook / Liveアカウントのログイン）
  * Facebook Login（Facebookのサインイン用ドメインのみ）
  * Yandex Login（Yandexアカウントのログイン）
  * Kakao Login（Kakaoアカウントのログイン）
  * Naver Login（Naverアカウントのログイン）
  * LINE Login（LINEアカウントのログイン）
  * Weixin Login（WeChatのOAuthサインイン）
  * VK Login（VKアカウントのログイン）
  * Daum Login（Daumアカウントのログイン）
* 自動除外ドメインのリストは編集できません。
* **除外の効果：** 訪問を無視します。

</Accordion>

<div id="adding-excluded-domains" />

<Accordion title="除外ドメインの追加">

**ドメインを追加するには：**

1. Webアプリの設定で［アトリビューション］に移動します。
2. ［除外ドメイン］セクションに移動します。
3. ［**ドメインを追加**］をクリックします。
4. ドメイン名を入力します（例：custom-gateway.com）。
5. ドメインの種類として、内部または外部を選択します。
6. ［**保存**］をクリックします。

**注意事項：**

* 除外設定は**1時間**以内に有効になります。
* 変更は**変更後のデータにのみ**適用され、過去のデータには影響しません。
* 一般的な決済サービスやOAuth・SSOのサインイン用ドメインは、自動的に除外されます。一覧は、[外部ドメイン（AppsFlyerが指定）](#外部ドメインappsflyerが指定)をご覧ください。手動で追加する必要はありません。

</Accordion>

<div id="requirements-and-validation" />

<Accordion title="要件と入力チェック">

<div id="domain-format" />

#### ドメインの形式：

* ドメイン名のみを指定し、プロトコル、パス、ポートは含めません。
* 1ドメインにつき最大500文字。
* プロトコル（https://）は自動的に削除され、小文字に変換されます。

<div id="examples" />

#### 例：

* example.com ✅
* shop.example.com ✅（ただし、example.comがプライマリドメインの場合は不要）
* [https://example.com](https://example.com)→example.com ✅（プロトコルを削除）
* example.com/path ❌（パスは指定不可）
* example.com:8080 ❌（ポートは指定不可）

<div id="limits" />

#### 上限：

* プライマリ1件を含め、合計で最大100ドメイン。

</Accordion>

<div id="migrating-from-people-based-attribution-pba" />

## People-Based Attribution（PBA）からの移行

<div id="key-differences" />

<Accordion title="主な違い">

| **比較項目** | **PBA（従来版）** | **新しいWeb Performance Measurement** |
| --- | --- | --- |
| **設定単位** | ブランドバンドル単位 | Webアプリ単位 |
| **カスタムUAイベント** | 利用不可 | 自由にカスタマイズ可能 |
| **期間設定** | 設定範囲に制限あり | 自由に設定可能（1時間～無期限） |

</Accordion>

<div id="migration-steps" />

<Accordion title="移行手順">

1. 新しいWebアプリを作成
   1. ［マイアプリ］＞［アプリを追加］＞［Webサイト］に移動します。
2. Web SDK IDを選択  
   Webサイトのコードを変更せずに済むよう、既存のPBAのdev keyを再利用することを推奨します。
3. 設定内容を指定  
   PBAの設定を新しいWebアトリビューション設定に対応付けます。
4. 除外ドメインを追加  
   PBA（ブランドバンドル）の除外ドメインを、新しいWebアトリビューション設定に対応付けます。

**注意：** 各PBAのdev keyを割り当てられる新しいWebアプリは、1つだけです。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01KGPFHN8MKTPX5VYDEV30M9A7=%E6%A6%82%E8%A6%81 who-should-configure-these-settings=%E8%A8%AD%E5%AE%9A%E3%81%AE%E6%8B%85%E5%BD%93%E8%80%85 h_01KGPFK1RNA7ZTJRACJ6M97EAB=%E8%A8%AD%E5%AE%9A%E3%81%AE%E6%8B%85%E5%BD%93%E8%80%85 accessing-web-attribution-settings=web%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_01KGPFM0DJDMVDXZC2B6G6DVX5=web%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%AD%E5%AE%9A%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 quick-reference=%E8%A8%AD%E5%AE%9A%E4%B8%80%E8%A6%A7 h_01KGPFT1W65R724WCNDPBHY3F6=%E8%A8%AD%E5%AE%9A%E4%B8%80%E8%A6%A7 basic-settings=%E5%9F%BA%E6%9C%AC%E8%A8%AD%E5%AE%9A h_01KGPGJG092S1TEDB1T9JNBASE=%E5%9F%BA%E6%9C%AC%E8%A8%AD%E5%AE%9A user-acquisition-settings=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGPGE592EK59XXVKTTFDGX16=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E7%8D%B2%E5%BE%97%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGPGRTEFA0PJ3DB7MR4W85EB=user-acquisition-event why-customize=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 h_01KGPHMJWF6Z1VV0KH301TYAS5=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 common-alternatives-by-industry=%E6%A5%AD%E7%A8%AE%E5%88%A5%E3%81%AE%E4%B8%BB%E3%81%AA%E4%BB%A3%E6%9B%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01KGPHMSEDGJ2E6NSB1ZCR5CCW=%E6%A5%AD%E7%A8%AE%E5%88%A5%E3%81%AE%E4%B8%BB%E3%81%AA%E4%BB%A3%E6%9B%BF%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 how-it-works=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KGPHN5M5GBBMPBYRMYHB9F0E=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF example-scenario-ua-event-sign_up=%E4%BE%8Bua%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88sign_up h_01KGPHQES3SF5AKBNYD8CY3RG8=%E4%BE%8Bua%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88sign_up h_01KGPGRTEFYRAZD7Z9NYDKV907=lookback-window-user-acquisition how-it-works::69b3417c=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF-1 h_01KGPHX2JNAWZ8VJZ25CRWP1ER=%E5%8B%95%E4%BD%9C%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF-1 example-1-30day-lookback=%E4%BE%8B1%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%8C30%E6%97%A5 h_01KGPHX8JMG7FMRS1MYFYS6JRV=%E4%BE%8B1%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%81%8C30%E6%97%A5 example-2-window-expired=%E4%BE%8B2%E6%9C%9F%E9%96%93%E5%A4%96 h_01KGPHXT83JHJ6J0APVN7NRJ3E=%E4%BE%8B2%E6%9C%9F%E9%96%93%E5%A4%96 reengagement-settings=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGPJ1ZMXXJJNCBB52CHY95Z2=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A reengagement-window%C2%A0item=reengagement-window-item h_01KGPJ58N3712E1NZ4E6JVGAY2=reengagement-window-item how-it-works::dafb60ec=%E4%BB%95%E7%B5%84%E3%81%BF h_01KGPJFG3X578XCP5X353RRVR1=%E4%BB%95%E7%B5%84%E3%81%BF example-within-window=%E4%BE%8B%E6%9C%9F%E9%96%93%E5%86%85 h_01KGPJG6WSYX2R0VVQYXXWZSMA=%E4%BE%8B%E6%9C%9F%E9%96%93%E5%86%85 h_01KGPJ58N3QH9RKXTVZXCZ1WGW=inactivity-window-for-reengagement how-it-works::4a4cf0f=%E4%BB%95%E7%B5%84%E3%81%BF-1 h_01KGPJK3H2JF7PV1ATQB3TE9AX=%E4%BB%95%E7%B5%84%E3%81%BF-1 example-7day-inactivity-window=%E4%BE%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%8C7%E6%97%A5 h_01KGPJKDMY4FRAJSMHE19GGJCA=%E4%BE%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%8C7%E6%97%A5 reacquisition-settings=%E5%86%8D%E7%8D%B2%E5%BE%97%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGPJMJDX83SBA77A7BSRZ87V=%E5%86%8D%E7%8D%B2%E5%BE%97%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KGPJPC0QXYFD6Q09XF7T3XA9=inactivity-window-reacquisition how-it-works::9c91010b=%E4%BB%95%E7%B5%84%E3%81%BF-2 h_01KGPJV8EJR94H1P7GZXMP8HSR=%E4%BB%95%E7%B5%84%E3%81%BF-2 example-90day-window=%E4%BE%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%8C90%E6%97%A5 h_01KGPJVHCNBZHD9ZXW288CGG9H=%E4%BE%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%8C90%E6%97%A5 h_01KGPJPC0QY2726Z583AQ7G5W2=reacquisition-event how-it-works::587eebec=%E4%BB%95%E7%B5%84%E3%81%BF-3 h_01KGPJY5PA9907PXBRC2QHNJ6T=%E4%BB%95%E7%B5%84%E3%81%BF-3 example-reacquisition-event-sign_in=%E4%BE%8B%E5%86%8D%E7%8D%B2%E5%BE%97%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88sign_in h_01KGPJYWG31QJ1G5A09QC00AMY=%E4%BE%8B%E5%86%8D%E7%8D%B2%E5%BE%97%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88sign_in attribution-window=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%9F%E9%96%93 h_01KGPK8H7P5AT59S0GQ9ZK0F01=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E6%9C%9F%E9%96%93 h_01KGPK1CSV5XGKHX3XVS37QFKS=time-period excluded-domains=%E9%99%A4%E5%A4%96%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3 h_01KGPKA56KQRJKRS54HBR50NJN=%E9%99%A4%E5%A4%96%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3 h_01KGPKCY1EBCMYDDYS6SZEK1ZR=domain-types primary-required-automatic=primary%E5%BF%85%E9%A0%88%E8%87%AA%E5%8B%95 h_01KGPKJQ7M82KW5VE9ESYNNFEQ=primary%E5%BF%85%E9%A0%88%E8%87%AA%E5%8B%95 internal-optional=internal%E4%BB%BB%E6%84%8F h_01KGPKJV9B2BHDR64JD24VHH1X=internal%E4%BB%BB%E6%84%8F external-optional=external%E4%BB%BB%E6%84%8F h_01KGPKJZQYZESHHH3D0NA2WC9F=external%E4%BB%BB%E6%84%8F external-listed-by-you=%E5%A4%96%E9%83%A8%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%8A%E5%AE%A2%E6%A7%98%E3%81%8C%E6%8C%87%E5%AE%9A h_01KGPKK4THXQ88AXT58GZ2MHHE=%E5%A4%96%E9%83%A8%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%8A%E5%AE%A2%E6%A7%98%E3%81%8C%E6%8C%87%E5%AE%9A external-listed-by-appsflyer=%E5%A4%96%E9%83%A8%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3appsflyer%E3%81%8C%E6%8C%87%E5%AE%9A h_01KGPKK96ZAZSKVPBX60FC888X=%E5%A4%96%E9%83%A8%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3appsflyer%E3%81%8C%E6%8C%87%E5%AE%9A h_01KGPKCY1ETKF1NQ2BP6Z3JH4T=adding-excluded-domains h_01KGPKCY1EE01631ZEYGC6FEJH=requirements-and-validation domain-format=%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%AE%E5%BD%A2%E5%BC%8F h_01KGPKKXRA59A4RDY4QE1M0Q66=%E3%83%89%E3%83%A1%E3%82%A4%E3%83%B3%E3%81%AE%E5%BD%A2%E5%BC%8F examples=%E4%BE%8B h_01KGPKM213203KA8CEBHZ9KJP3=%E4%BE%8B limits=%E4%B8%8A%E9%99%90 h_01KGPKM8AMQ5BA88ZCSTRJ2JV7=%E4%B8%8A%E9%99%90 migrating-from-peoplebased-attribution-pba=people-based-attributionpba%E3%81%8B%E3%82%89%E3%81%AE%E7%A7%BB%E8%A1%8C h_01KGPKPGSF3VSBTQJR6JN80BF4=people-based-attributionpba%E3%81%8B%E3%82%89%E3%81%AE%E7%A7%BB%E8%A1%8C h_01KGPKQPWC1GYYGYYD6PCDWX29=key-differences h_01KGPKQPWD00B08Z76ZYGRP4AT=migration-steps" />
