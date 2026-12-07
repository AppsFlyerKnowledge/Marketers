---
title: TikTok for Business ｜ アドバンスSRN連携設定
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2022-06-09T16:49:57Z'
  edited_at: '2026-11-12T12:00:08Z'
  id: 6722785184913
  locale: ja
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ja/articles/6722785184913
---
> **At a glance:** TikTok for Business（tiktokglobal\_int）はアドバンスSRNで、アプリ所有者はAppsFlyerを使ってクリックと広告閲覧に基づくモバイルアトリビューションを計測できます。アプリ向けキャンペーンと非モバイルのTikTokキャンペーンによるアプリインストールが対象です。

> 📘 **Note**
>
> 2023年1月30日に、新しいTikTok for Business（アドバンスSRN）連携`tiktokglobal_int`が追加されました。［旧連携］TikTok for Businessの`bytedanceglobal_int`は段階的に終了し、2024年3月20日に正式に廃止されました。移行はTikTokが管理し、旧連携を削除できる時期をお知らせします。データの欠損を防ぐため、移行期間中は必ず両方の連携を有効にしておいてください。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/bulletin-tiktok-for-business-advanced-srn">お知らせ</Anchor>をご覧ください。
>
> AppsFlyerは、[アプリ向け以外のキャンペーン](#web-to-app--アプリ向け以外のキャンペーンによるアプリ内アクティビティの計測)によるアプリ内アクティビティの計測にも対応しています。

<Image align="center" alt="TTFB_logo__4C_stacked_black_1.png" src="https://files.readme.io/f876dca1810a33266ad93de7822354d3a9aeb41a1e064a1f85f7120f713e699d-23689976309905.png" width="218px" />

<div id="overview" />

## 概要

アドバンスSRN連携では、広告IDを含むすべてのトラフィックが、通常のSRNトラフィックとしてアトリビューションされ、レポートされます。広告IDを取得できない場合は、プライバシー上の制限に従い、TikTokのクリックとインプレッションに基づいてアトリビューションを計測します。

<div id="set-up-tiktok-for-business" />

## TikTok for Businessの設定

**前提条件：** 連携を設定する前に、<Anchor target="_blank" href="/marketers/ja/docs/partner-integrations#contact-details">パートナーに連絡</Anchor>してアカウントを開設してください。

**連携を有効化または編集する手順：**

1. **有効化する場合：** AppsFlyerのサイドメニューから、**［連携］** > <strong>［Partner Marketplace］</strong>を選択します。  
   **編集する場合：** AppsFlyerのサイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
2. **TikTok for Business**を検索して選択します。
3. <strong>［連携を設定］</strong>をクリックします。連携設定ページに移動します。
4. <strong>［連携］</strong>タブで対象のアプリを選択し、<strong>［パートナーを有効化］</strong>をオンにします。  
   **注意：** パートナーを利用している間は、トグルをオン（<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">有効</Anchor>）にしておく必要があります。
5. 以下の説明に従って、該当する各タブで設定を完了します。

設定画面には、［連携］［計測リンク］［コスト］［広告収益］［権限］の各タブがあります。 TikTok for Businessでは<strong>［計測リンク］</strong>タブは利用できません。その他のタブは任意で設定します。

> 📘 **Note**
>
> 一部の設定は、iOSとAndroidで異なります。
>
> キャンペーン名の先頭や末尾にスペースを入れると、ダッシュボードやレポートの差異につながる場合があるため、使用しないでください。詳しくは、<Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=9535">TikTokでのキャンペーン設定方法</Anchor>をご覧ください。
>
> <Anchor target="_blank" href="https://www.tiktok.com/business/en/blog/introducing-tiktok-search-ads-toggle">TikTok Search Ads Toggle</Anchor>による広告も、TikTok全体のアトリビューションに含まれます。 AppsFlyerは、具体的な検索語句やキーワードのデータを受信しません。

<Accordion title="［連携］タブ">

<strong>［連携］</strong>タブには、以下のセクションがあります。

<div id="activate-partner" />

#### パートナーを有効化

連携を設定するには、最初に<strong>［パートナーを有効化］</strong>トグルをオンにする必要があります。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation#パートナー連携の有効化">パートナーの有効化と無効化</Anchor>の詳細は、連携に関する記事をご覧ください。

<div id="advanced-data-sharing" />

#### 拡張データ共有

iOSアプリのみ：**拡張データ共有**（ADS）を使って、AppsFlyerからTikTokに共有するインストール、再インストール、ポストバックのデータを制御します。ポストバックや<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">レポート</Anchor>を通じてパートナーと共有するデータの制御範囲は、拡張データ共有（iOS 14.5以降）トグルの状態によって異なります。

| 拡張データ共有：オン | 拡張データ共有：オフ |
| --- | --- |
| AppsFlyerは、すべてのインストールと再インストールをTikTokに共有します。 | AppsFlyerは、同意したユーザーのインストールと再インストールのみを共有します。 |
| ポストバックは、次の設定に従って送信されます。<ul><li>**オーガニックを含むすべての媒体**</li><li>**このパートナーのみ**</li></ul> | ポストバックは、次のテンプレートで送信されます。<ul><li>**同意したユーザー：** 通常のテンプレートを使用します。</li><li>**同意していないユーザー：** <Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks">高プライバシーモードのテンプレート</Anchor>を使用します。</li></ul> |

> 📘 **Note**
>
> 連携（`tiktokglobal_int`）を有効にすると、<strong>［拡張データ共有］</strong>トグルはデフォルトでオフになります。

<div id="advanced-matching-data-sharing" />

#### 詳細マッチングデータの共有

<strong>［詳細マッチングデータの共有］</strong>をオンにすると、AppsFlyerに送信するイベント情報に含まれる詳細マッチングの項目（ハッシュ化したメールアドレス、電話番号、名、姓など）が、TikTokに共有されます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/advanced-matching-data-sharing">詳細マッチングデータの共有</Anchor>をご覧ください。

<div id="general-settings" />

#### 一般設定

**TikTok App ID**

TikTok Ads Managerで生成される一意のコードで、TikTokがアプリの所有者である広告主を確認するために使用します。必須ではありませんが、アプリごとにApp IDを入力することをおすすめします。これにより、TikTok for Businessのデータをより適切に管理し、追加のプロダクトを利用できるようになります。

**App IDを追加する手順：**

1. ［任意］TikTok Adsの管理画面で確認できる<Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001060">TikTok App ID</Anchor>を入力します。
2. ［任意］App IDを追加する場合：
   1. 最初のApp IDを入力した後、Enterキーを押します。
   2. 次のTikTok App IDを入力します。

> 📘 **Note**
>
> TikTok App IDを設定しても、AppsFlyerのデータには影響しません。
>
> 新しい連携（`tiktokglobal_int`）に移行すると、旧連携（`bytedanceglobal_int`）の値がこのフィールドに自動入力されます。
>
> 詳しくは、<Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001070">iOS 14向けTikTok App IDの要件</Anchor>をご覧ください。

<div id="default-postbacks" />

#### デフォルトのポストバック

アプリの**インストール**について、ポストバックの送信方法を設定します。**ブロックされたインストール**と**リエンゲージメント**のポストバックは、TikTok for Businessにのみ送信されます。

* **このパートナーのみ**［デフォルト］：このパートナーにアトリビューションされたイベント、つまり、このパートナー経由で流入したユーザーのイベントのみポストバックを送信します。
* **オーガニックを含むすべての媒体**：すべてのパートナーにアトリビューションされたイベントとオーガニックイベント、つまり、流入元にかかわらずすべてのユーザーのイベントについてポストバックを送信します。 TikTok for Businessは、最適化の精度を高めるため、<strong>［オーガニックを含むすべての媒体］</strong>への変更を推奨しています。

<div id="share-organicnon-organic-indication" />

> 📘 **Note**
>
> iOSアプリのみ：ポストバックや<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">レポート</Anchor>を通じてパートナーと共有するデータの制御範囲は、<strong>［拡張データ共有］トグル（iOS 14.5以降）</strong>によって異なります。
>
> 旧連携（`bytedanceglobal_int`）から移行して新しい連携（`tiktokglobal_int`）を有効にすると、移行前の状態にかかわらず、インストールポストバックのデフォルト設定は<strong>［このパートナーのみ］</strong>になります。

<div id="install-attribution" />

#### インストール計測

広告を閲覧・クリックするなど、広告に接触したユーザーの新規インストール（初回起動）をアトリビューションするため、各種期間を設定します。 TikTok for Businessにアトリビューションされるのは、ルックバック期間内のインストールのみです。

1. <strong>［インストールのクリックスルールックバック期間］</strong>を、1～23時間または1～30日に設定します。**注意：** TikTok for Businessは、自社の設定と揃えるため、インストールのクリックスルールックバック期間を7日に設定することを推奨しています。

> 📘 **Note**
>
> クリックスルールックバック期間を設定すると、エンゲージビューとエンゲージクリックのルックバック期間も決まります。

1. ［任意］<strong>［インストールのビュースルーアトリビューション］</strong>をオンにし、次のルックバック期間を設定します。
   * **［インストールのビュースルールックバック期間］**：1～24時間。**注意：** TikTok for Businessは、自社の設定と揃えるため、インストールのビュースルールックバック期間を1日に設定することを推奨しています。

> 📘 **Note**
>
> TikTok for Businessは、サービス利用者を保護するため、データプライバシー対策を強化しています。 2021年10月23日以降、広告主に提供されるデバイスレベルのビュースルーアトリビューションデータは制限されています。ローデータレポート、Push APIメッセージ、Pull APIレポート、データエクスポートページ、Data Lockerなど、ユーザーレベルのデータソースでは、以下のフィールドにのみ値が入ります。
>
> * 媒体（bytedanceglobal\_int）
> * チャネル
> * Attributed touch type（impression）
> * Attributed touch time（日付のみ、"dd/mm/yyyy"形式でレポート）
> * キャンペーンは"restricted"としてレポートされます。このデータはGCDでは取得できません。集計データのレポートでは、引き続きビュースルーコンバージョンが表示されます。
>
> 旧連携（`bytedanceglobal_int`）から移行して新しい連携（`tiktokglobal_int`）を有効にすると、移行前の状態にかかわらず、クリック・ビュースルーのルックバック期間は**デフォルト値**になります。これらの設定は変更できます。

<div id="reinstall-attribution" />

#### 再インストール計測

再インストール計測では、リアトリビューション期間内にアプリを再インストールしたユーザーを計測し、条件を満たすTikTokのクリックやインプレッションにアトリビューションできます。

オンにすると、再インストールがTikTokキャンペーンの新しいコンバージョンとしてカウントされ、既存のインストールのアトリビューション設定と同じ条件でレポートされます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls">再インストールの計測</Anchor>をご覧ください。

* 新しい連携では、<strong>［再インストール計測］</strong>トグルはデフォルトでオンです。

> 📘 **Note**
>
> 再インストール専用のルックバック期間を設定する必要はありません。再インストール計測では、インストール計測と同じクリックスルー・ビュースルーの有効／無効設定およびルックバック期間が使用されます。
>
> 有効にすると、対象となる再インストールのポストバックがTikTokに送信されます。

<div id="re-engagement-attribution" />

#### リエンゲージメント計測

広告を閲覧・クリックするなど、広告に接触した既存ユーザーのリエンゲージメントをアトリビューションするため、各種期間を設定します。 TikTok for Businessにアトリビューションされるのは、ルックバック期間内のリエンゲージメントのみです。

1. <strong>［リエンゲージメントのクリックスルールックバック期間］</strong>を、1～23時間または1～30日に設定します。**注意：** TikTok for Businessは、自社の設定と揃えるため、リエンゲージメントのクリックスルールックバック期間を7日に設定することを推奨しています。

> 📘 **Note**
>
> リエンゲージメントのクリックスルールックバック期間を設定すると、エンゲージビューとエンゲージクリックのリエンゲージメントのルックバック期間も決まります。

1. ［任意］<strong>［リエンゲージメントのビュースルーアトリビューション］</strong>をオンにし、次のルックバック期間を設定します。
   * **［リエンゲージメントのビュースルールックバック期間］**：1～24時間。**注意：** TikTok for Businessは、自社の設定と揃えるため、リエンゲージメントのビュースルールックバック期間を1日に設定することを推奨しています。
2. <strong>［リエンゲージメント期間］</strong>を、1～23時間、1～90日、または<strong>［ライフタイム］</strong>に設定します。

> ❗️ **Warning**
>
> 旧連携（`bytedanceglobal_int`）から移行して新しい連携（`tiktokglobal_int`）を有効にすると、移行前の状態にかかわらず、<strong>［リエンゲージメント］</strong>トグルはデフォルトでオフになります。旧連携で<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティングキャンペーン</Anchor>を実施していた場合は、継続して計測できるよう、新しい連携でも必ず有効にしてください。

詳しくは、リエンゲージメントの<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#reengagement-rules-and-windows">ルールと各種期間</Anchor>をご覧ください。

<div id="ignore-active-users-for-retargeting" />

#### リターゲティング計測に適用する休眠期間の設定

設定した期間内にアプリを起動したユーザーの<Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window#休眠期間">リエンゲージメントとリアトリビューションを計測対象から除外</Anchor>するため、期間を指定します。この期間の対象ユーザーによるこれらのアクティビティは、AppsFlyerに記録されません。

> 📘 **Note**
>
> 設定した期間中に**休眠していた**ユーザーのリエンゲージメントとリアトリビューションのコンバージョンは、**記録されます**。

1. 休眠期間に基づいて計測対象を絞り込むには、<strong>［リターゲティングCVの計測対象からアクティブユーザーを除外］</strong>をオンにします。
2. ［休眠期間］を設定します。

<div id="in-app-event-postbacks" />

#### アプリ内イベントのポストバック

ポストバックで送信するアプリ内イベントを、TikTok for Businessのイベントにマッピングします。

1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
2. <strong>［イベントを追加］</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントを一覧に追加します。以下の表に、設定する項目を示します。

| パラメータ名 | 説明 |
| --- | --- |
| **AppsFlyerイベント** | AppsFlyerが受信したイベント名です。アプリに実装されたSDKまたはサーバー間（S2S）イベントから送信されます。<br />**ヒント**：目的のイベントが表示されない場合は、以下を確認してください。<ul><li>非オーガニックインストールのデバイスでそのイベントを発生させ、再度確認してください。</li><li><strong>［AppsFlyerイベント］</strong>にイベント名を入力し、<strong>［カスタムイベントを作成］</strong>をクリックします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>をご覧ください。</li></ul> |
| **パートナー側のイベント名／ID** | パートナー側で定義されている、各イベント固有の名前またはIDです。マッピング方法は次のとおりです。<ul><li>**ドロップダウン：** あらかじめ定義されたTikTokイベントから、最も適切なものを選択します。</li><li>**イベント名をそのまま送信**：ドロップダウンで<strong>［カスタム］</strong>を選択すると、TikTokの定義済みイベントにマッピングせず、そのままイベントを送信します。ただし、TikTokはカスタムイベントを最適化には使用せず、レポートのみに使用するため、この設定を推奨していません。 TikTokの標準イベントとカスタムイベントについては、<Anchor target="_blank" href="https://ads.tiktok.com/help/article/standard-events-parameters">TikTokのドキュメント</Anchor>をご覧ください。</li></ul> |
| **対象ユーザーの流入元** | イベントの送信対象を選択します。<ul><li>**このパートナーのみ**（デフォルト）：このパートナーにアトリビューションされたイベントのみポストバックを送信します。</li><li>**オーガニックを含むすべての媒体**：すべてのパートナーにアトリビューションされたイベントとオーガニックイベントのポストバックを送信します。 TikTok for Businessは、最適化の精度を高めるため、<strong>［オーガニックを含むすべての媒体］</strong>を推奨しています。</li></ul> |
| **送信するデータ** | <ul><li>**イベント値・収益なし**（デフォルト）：イベント値を含めず、イベント自体のみを送信します。</li><li>**イベント値のみ（収益なし）**：収益値を除くすべてのパラメータを送信します。</li><li>**イベント値と収益**：収益値がイベントに含まれている場合は、それを含めたすべてのイベントパラメータを送信します。 TikTok for Businessは、最適化の精度を高めるため、<strong>［イベント値と収益］</strong>を推奨しています。</li></ul> |

3. ［任意］<strong>［条件を追加］</strong>アイコン<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />をクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">送信条件を設定</Anchor>します。
4. <strong>［連携を保存］</strong>をクリックします。
5. ［任意］連携を保存した後、その設定ページで他のアプリも同じパートナーと連携できます。
   1. 左上のパートナー名の下にあるアプリ名をクリックし、アプリ一覧を開きます。
   2. ドロップダウンから別のアプリを選択します。
   3. 選択したアプリについて、連携手順を繰り返します。

> 📘 **Note**
>
> iOSアプリのみ：ポストバックや<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">レポート</Anchor>を通じてパートナーと共有するデータの制御範囲は、**拡張データ共有（iOS 14.5以降）**[トグル](#拡張データ共有)によって異なります。
>
> 新しい連携（`tiktokglobal_int`）に移行すると、旧連携（`bytedanceglobal_int`）で設定したすべてのポストバックイベントが、同じ設定で自動入力されます。
>
> * ［旧連携］TikTok for Businessの**Pay**イベントにマッピングされたイベントは、新しい連携への移行時にPurchaseへ自動的に変更されます。

</Accordion>

<Accordion title="［計測リンク］タブ">

<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">SRN</Anchor>およびアドバンスSRNでは、計測リンクは使用しません。

SRNは自社のプラットフォームでアトリビューションを行います。アドバンスSRNでは、[［連携］タブ](#integration-tab)で設定したアトリビューション条件を使い、SRNの広告接触データとAppsFlyerのデータを組み合わせてアトリビューションを行います。

</Accordion>

<Accordion title="［コスト］タブ（コスト、クリック数、インプレッション数）">

この連携では、キャンペーン、広告セット、広告、地域・国別のコスト、クリック数、インプレッション数の集計データを取得できます。対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧</Anchor>をご覧ください。

**注意：** この連携には、クリック数とインプレッション数のデータが含まれます。ただし、**コストデータの取得には**<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview?query=xpend">**ROI360**</Anchor>**の契約が必要です**。

**TikTok for Businessのコスト、クリック数、インプレッション数のAPI接続を有効にする手順：**

1. <strong>［コスト］</strong>タブに移動し、<strong>［コストデータを取得］</strong>をオンにします。
2. <strong>［TikTok Adsにログイン］</strong>をクリックします。
3. 表示されたTikTokのウィンドウで、TikTokアカウントにログインし、必要な権限を確認します。
4. TikTokのウィンドウに成功メッセージが表示されたら、閉じます。<strong>［接続済みアカウント］</strong>に、TikTokアカウントの詳細が表示されます。
5. **［広告主アカウントID］** > <strong>［広告主ID］</strong>で、TikTokの広告主アカウントIDを入力し、<strong>［追加］</strong>をクリックします。

> 📘 **Note**
>
> TikTokのビジネスアカウントで<strong>Advertiser ID（広告主ID）</strong>を確認するには、**Users（ユーザー）** > <strong>Members（メンバー）</strong>に移動します。広告主アカウントの下にIDが表示されます。
>
> データは手順2で接続したアカウントから収集されるため、追加する**広告主ID**がその**TikTokアカウント**に紐づいていることを確認してください。
>
> 少なくとも1つの**広告主ID**を接続してください。最大30件追加できます。

1. <strong>［コスト設定を保存］</strong>をクリックします。

<div id="for-roi360-subscribers" />

#### ROI360をご契約のお客様

* 旧連携`bytedanceglobal_int`と現在の連携`tiktokglobal_int`の両方でコストAPIを有効にしている広告主・代理店には、コストデータが重複して表示される場合があります。これを防ぐには、`bytedanceglobal_int`連携の<strong>［コスト］</strong>タブに移動し、トグルをオフにしてください。ただし、新しいコスト連携を有効にすると、移行日の前日から5日前までのコストデータが自動的に取得されます。このため、新しい連携では、その5日分のコストデータが重複することが想定されます。たとえば、1月15日に旧コスト連携を無効にし、同日に新しい連携を有効にすると、新しい連携を有効にしたのは1月15日でも、1月10～14日分のコストデータが重複して表示されます。
* 対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧</Anchor>をご覧ください。
* コスト（および広告収益）の連携ステータスダッシュボード、または各アドネットワークのダッシュボードで、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiのステータス">コストAPIのステータス</Anchor>と、対応するコストデータをAppsFlyerが最後に取得できた日時を確認します。
* 詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">コストAPIの有効化</Anchor>をご覧ください。

</Accordion>

<Accordion title="［広告収益］タブ">

UA最適化のために広告収益データをTikTokに送信するには、<Anchor target="_blank" href="/marketers/ja/docs/share-ad-revenue-data-with-partners">広告収益ポストバックまたはUAシグナル</Anchor>を設定できます。

Pangleから広告収益データを取得するには、Pangle（広告収益）のパートナー連携を使用してください。

</Accordion>

<Accordion title="［権限］タブ">

このセクションでは、TikTok for Businessにデータへのアクセスや各種操作を許可する権限を選択できます。

連携を<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">無効化</Anchor>した後も、<strong>［TikTok for Businessの権限］</strong>トグルによる権限付与は継続する点に注意してください。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限の付与</Anchor>をご覧ください。

</Accordion>

<div id="deep-linking-with-tiktok-for-business" />

## TikTok for Businessのディープリンク

キャンペーン、広告グループ、広告を作成する際、TikTokでは複数のキャンペーン目的について、広告単位で<Anchor target="_blank" href="https://ads.tiktok.com/help/article/understanding-deeplinks-and-deferred-deeplinks?lang=en">ディープリンクと遅延ディープリンクを設定できます</Anchor>。特定のコンテンツに誘導するディープリンクを作成すると、TikTok広告へのユーザーの接触に応じたコンテンツを提供できます。

<div id="access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking" />

### AppsFlyerのGCD APIによるTikTokコンバージョンデータの取得とディープリンクへの活用

AppsFlyerは、遅延ディープリンク向けに以下のソリューションを提供しています。

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#implement-unified-deep-linking-udl">**UDL（統合ディープリンク）**</Anchor>：広告にディープリンクが設定されている場合、TikTokのクリックには<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#deep_link_value">deep\_link\_value</Anchor>フィールドが含まれ、UDLで処理できます。
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#recommended-implement-extended-deferred-deep-linking">**GCD（Get Conversions Data）API**</Anchor>：SDKレベルで直接、TikTokユーザーのコンバージョンデータをリアルタイムに取得するための推奨方法です。 GCD APIの返すデータには、実際のディープリンク先（アプリ内の遷移先）を指定する<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#af_dp">`af_dp`</Anchor>パラメータが含まれます。
* <strong>コンバージョンデータのパラメータを使うと、</strong>キャンペーン名、広告セット名など、TikTok経由のインストールのアトリビューションデータに含まれる各種フィールドに基づいて、ユーザーをコンテンツに誘導する独自のロジックを作成できます。

<div id="web-to-app-measure-app-activity-for-non-app-campaigns" />

## Web-to-App ｜ アプリ向け以外のキャンペーンによるアプリ内アクティビティの計測

AppsFlyerとTikTokの連携では、TikTok for Businessにアトリビューションされるアプリ向け以外のキャンペーンについても、インストール、リエンゲージメント、アプリ内イベントなどを包括的に計測できます。

たとえば、広告の遷移先がWebランディングページでもアプリインストールを計測でき、Web-to-App（W2A）のユーザージャーニーを把握できます。

TikTok Ads Managerで以下の手順を実施すると、アプリ向け以外のTikTokキャンペーンから発生したアプリ内アクティビティを計測し、ユーザーの行動を詳しく把握できます。 <Anchor target="_blank" href="https://ads.tiktok.com/help/article/how-to-measure-app-activity-for-non-app-promotion-campaigns?lang=en">TikTokのドキュメント</Anchor>もご覧ください。

1. TikTokの広告キャンペーンページに移動し、<strong>Edit ad（広告を編集）</strong>を選択します。
2. **Tracking（トラッキング）** > <strong>App events（アプリイベント）</strong>で、対象のアプリを選択します。
3. <strong>［保存］</strong>をクリックします。
4. キャンペーン内の該当するすべての広告で、この手順を繰り返します。

<div id="set-up-tiktok-for-business-for-agencies" />

## 代理店向けTikTok for Businessの設定

広告主に代わって運用する代理店は、TikTok for Business連携を有効にして、自社キャンペーンのアトリビューションを取得できます。ただし、代理店には一部の制限があります。

<div id="agency-limitations" />

### 代理店の制限事項

この連携を利用する代理店には、以下の制限が適用されます。

| 項目 | 説明 |
| --- | --- |
| アクセスには広告主側の有効化が必要 | 代理店がTikTok for Business連携にアクセスできるのは、取引先の広告主が自社側で連携を有効にした後のみです。 |
| アトリビューションのパラメータは閲覧のみ | 2024年1月1日以降、代理店の連携ページに表示されるアトリビューションのパラメータは、広告主の連携設定を引き継ぎ、**閲覧専用**になります。代理店は、広告主が設定したアトリビューションのルックバック期間を確認できますが、独自に変更することはできません。 |
| 拡張データ共有の操作は不可 | 代理店は、権限を付与されていても拡張データ共有をオンにできません。この設定を行えるのは広告主のみです。 |
| アプリ内イベントのポストバック設定 | 広告主の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#configure-inapp-event-postbacks::8743ba60">許可</Anchor>があれば、代理店はアプリ内イベントのポストバックを設定できます。 |
| マッピング設定の統一を推奨 | アプリ内イベントのポストバックをマッピングする際は、代理店と広告主で同じ設定にすることをおすすめします。 |

**代理店向けにTikTok for Businessを設定する手順：**

1. AppsFlyerで、<strong>［設定］</strong>から<strong>［Partner Marketplace］</strong>に移動します。
2. **TikTok for Business**を検索して選択します。
3. **TikTok App ID**を入力します。
4. 代理店の**TikTok Account ID**を入力します。このIDで、代理店のトラフィックを広告主のトラフィックと区別します。
5. <strong>［連携を保存］</strong>をクリックします。

   <Image align="center" alt="tiktok.png" src="https://files.readme.io/b13ee9cd005b97c37019154a0caa10e03b846e7405777d9fc0e3db11bfb233b4-33379202036369.png" width="664px" />

> 🚧 **Important**
>
> TikTok for BusinessのアカウントIDを、広告主と代理店で共有しないでください。共有すると、広告主のすべてのインストールが、代理店のダッシュボードに自動的にアトリビューションされます。

<div id="send-complex-in-app-events-to-tiktok" />

## 複数の商品を含むアプリ内イベントのTikTokへの送信

複数の商品を含む複合的なアプリ内イベントをTikTokに送信するには、新しい`af_order_info`イベントオブジェクトを使用することをおすすめします。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/item-level-order-data-for-ad-networks-af-order-info">アドネットワーク向けの商品単位の注文データ（af\_order\_info）</Anchor>をご覧ください。

TikTokは、このオブジェクト内の最大7項目に対応しており、イベントに含まれる各商品の複数のデータを共有できます。

<div id="smart-plus-campaigns-reporting" />

## Smart Plusキャンペーンのレポート

Smart Plusは、同じ広告ユニット内で複数のクリエイティブを自動テストし、パフォーマンスの最適化を支援するTikTokの新しいキャンペーンタイプです。

詳しくは、<Anchor target="_blank" href="https://ads.tiktok.com/help/article/about-smart-plus-campaign?lang=en">Smart Plusキャンペーン</Anchor>をご覧ください。

<div id="how-smart-plus-campaigns-are-structured" />

### Smart Plusキャンペーンの構造

通常のTikTokキャンペーンはキャンペーン・広告グループ・広告の3階層ですが、Smart Plusには4つ目の階層としてクリエイティブが加わります。

1. キャンペーン
2. 広告セット
3. 広告
4. クリエイティブ

<div id="how-smart-plus-data-is-reported-in-appsflyer" />

### AppsFlyerでのSmart Plusデータのレポート方法

AppsFlyerは、TikTok Smart Plusのキャンペーンデータを次のようにマッピングします。

| TikTokの階層 | 対応するAppsFlyerの階層 | 補足 |
| --- | --- | --- |
| キャンペーン | キャンペーン | そのままマッピング |
| 広告グループ | 広告セット | そのままマッピング |
| 広告 | 該当なし | AppsFlyerではマッピングされません。 |
| クリエイティブ | 広告 | AppsFlyerの広告階層にマッピング |

<div id="note-13" />

> 📘 **Note**
>
> AppsFlyerのSmart Plusのマッピング構造は、TikTok Ads Managerと異なります。 TikTok Ads Managerでは、広告階層までのレポートが表示され、クリエイティブ単位の内訳はありません。一方、AppsFlyerはTikTokのクリエイティブデータを広告階層に直接マッピングします。このため、AppsFlyerとTikTokでパフォーマンスデータを比較すると、差異が生じる場合があります。

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H8VVCC8G3ZXZJMHSMJ67GMG4=%E6%A6%82%E8%A6%81 set-up-tiktok-for-business-integration=tiktok-for-business%E3%81%AE%E8%A8%AD%E5%AE%9A 01H8VVCC8GPY4SEFGK30Q1BJZ6=tiktok-for-business%E3%81%AE%E8%A8%AD%E5%AE%9A activate-partner=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 01H8VVCC8G0KR4AA2HD9S8QBKD=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 advanced-data-sharing=%E6%8B%A1%E5%BC%B5%E3%83%87%E3%83%BC%E3%82%BF%E5%85%B1%E6%9C%89 01H8VVCC8G0Z6ZHC10KVY9CGGQ=%E6%8B%A1%E5%BC%B5%E3%83%87%E3%83%BC%E3%82%BF%E5%85%B1%E6%9C%89 h_01_advanced-matching-data-sharing=%E8%A9%B3%E7%B4%B0%E3%83%9E%E3%83%83%E3%83%81%E3%83%B3%E3%82%B0%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%85%B1%E6%9C%89 advanced-matching-data-sharing=%E8%A9%B3%E7%B4%B0%E3%83%9E%E3%83%83%E3%83%81%E3%83%B3%E3%82%B0%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%85%B1%E6%9C%89 general-settings=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A 01H8VVCC8GSDPSNN0AJPVZPR8P=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A default-postbacks=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF 01H8VVCC8GW677RN6R6CV35KGG=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF install-attribution=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%88%E6%B8%AC 01H8VVCC8GK8VFPBEPAMVHCAWM=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%88%E6%B8%AC reinstall-attribution=%E5%86%8D%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%88%E6%B8%AC h_01K6D37PG96P2MG99BETK25GYA=%E5%86%8D%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E8%A8%88%E6%B8%AC reengagement-attribution=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%88%E6%B8%AC 01H8VVCC8HHG5290PYF0BT29QA=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E8%A8%88%E6%B8%AC ignore-active-users-for-retargeting=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E8%A8%88%E6%B8%AC%E3%81%AB%E9%81%A9%E7%94%A8%E3%81%99%E3%82%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HNWSTJZPFQVQ5C8M0JA1J0T5=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E8%A8%88%E6%B8%AC%E3%81%AB%E9%81%A9%E7%94%A8%E3%81%99%E3%82%8B%E4%BC%91%E7%9C%A0%E6%9C%9F%E9%96%93%E3%81%AE%E8%A8%AD%E5%AE%9A inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF 01H8VVCC8HHZRFQ2T1X478YZMP=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF for-roi360-subscribers=roi360%E3%82%92%E3%81%94%E5%A5%91%E7%B4%84%E3%81%AE%E3%81%8A%E5%AE%A2%E6%A7%98 01H8VVCC8HWDC9A03FRY5BC87Y=roi360%E3%82%92%E3%81%94%E5%A5%91%E7%B4%84%E3%81%AE%E3%81%8A%E5%AE%A2%E6%A7%98 deep-linking-with-tiktok-for-business=tiktok-for-business%E3%81%AE%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF h_01JJM8MPX2X37WVR86S7786S06=tiktok-for-business%E3%81%AE%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking=appsflyer%E3%81%AEgcd-api%E3%81%AB%E3%82%88%E3%82%8Btiktok%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E3%81%A8%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%B8%E3%81%AE%E6%B4%BB%E7%94%A8 h_01HVQR1TC5WVRDS24R9ZKD2HW2=appsflyer%E3%81%AEgcd-api%E3%81%AB%E3%82%88%E3%82%8Btiktok%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E3%81%A8%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%B8%E3%81%AE%E6%B4%BB%E7%94%A8 measure-app-activity-for-nonapp-campaigns=web-to-app--%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91%E4%BB%A5%E5%A4%96%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E8%A8%88%E6%B8%AC h_01J7MYAMBQ8M0JN005FSXQDZNS=web-to-app--%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91%E4%BB%A5%E5%A4%96%E3%81%AE%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%93%E3%83%86%E3%82%A3%E3%81%AE%E8%A8%88%E6%B8%AC set-up-tiktok-for-business-for-agencies=%E4%BB%A3%E7%90%86%E5%BA%97%E5%90%91%E3%81%91tiktok-for-business%E3%81%AE%E8%A8%AD%E5%AE%9A 01H8VVCC8HVNNQ9PJS4ZQCVDNS=%E4%BB%A3%E7%90%86%E5%BA%97%E5%90%91%E3%81%91tiktok-for-business%E3%81%AE%E8%A8%AD%E5%AE%9A agency-limitations=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HHVGS94CB9XC0T63VFDZ18JS=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 send-complex-in-app-events-to-tiktok=%E8%A4%87%E6%95%B0%E3%81%AE%E5%95%86%E5%93%81%E3%82%92%E5%90%AB%E3%82%80%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AEtiktok%E3%81%B8%E3%81%AE%E9%80%81%E4%BF%A1 h_01M22GT5M1VJ691TX74VN18SYX=%E8%A4%87%E6%95%B0%E3%81%AE%E5%95%86%E5%93%81%E3%82%92%E5%90%AB%E3%82%80%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AEtiktok%E3%81%B8%E3%81%AE%E9%80%81%E4%BF%A1 smart-plus-campaigns-reporting=smart-plus%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01K9AGYS6XCDS3193ZAK7Z208F=smart-plus%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 how-smart-plus-campaigns-are-structured=smart-plus%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E6%A7%8B%E9%80%A0 h_01K9AGYS6XSXJ9DD6XYDHVYMYK=smart-plus%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E6%A7%8B%E9%80%A0 how-smart-plus-data-is-reported-in-appsflyer=appsflyer%E3%81%A7%E3%81%AEsmart-plus%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E6%96%B9%E6%B3%95 h_01K9AGYS6XYT763ST1H1T4SXT8=appsflyer%E3%81%A7%E3%81%AEsmart-plus%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E6%96%B9%E6%B3%95" />
