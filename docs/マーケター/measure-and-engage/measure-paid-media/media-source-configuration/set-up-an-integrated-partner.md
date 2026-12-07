---
title: 連携済みパートナーの設定
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2021-11-08T08:02:46Z'
  edited_at: '2026-11-12T11:58:12Z'
  id: 4410395957521
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/4410395957521
---
> **概要：** AppsFlyerとパートナーの接続を設定し、アトリビューション計測、パートナーへのポストバック送信、その他の連携機能を有効にします。

<div id="overview" />

## 概要

パートナー、メディアソース、サードパーティプラットフォームは、APIを介してAppsFlyerと連携します。この記事では、連携の有効化と設定に関する共通の手順を説明します。非SRNのアドネットワーク向けにアトリビューションリンクを作成する方法も含まれます。

* このガイドは、SRNには適用されません。 <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">SRN</Anchor>ごとの専用記事をご覧ください。
* 一部のアドネットワークには、専用の記事があります。
* 設定を開始する前に、パートナーに連絡し、パートナー側のアカウントを開設してください。

<div id="partner-types-in-the-ecosystem" />

<Accordion title="エコシステムにおけるパートナーの種類">

次の図は、アトリビューションのエコシステムを構成するパートナーの種類を示しています。

<Image align="center" alt="Ecosystem.jpg" src="https://files.readme.io/9377db3a6a6effd7ff8139994e2e8ed8dea04331588b5df2a31f1acd643afd9f-4411031173265.jpg" />

**関連記事**：<Anchor target="_blank" href="https://www.appsflyer.com/performance-index/">AppsFlyer Performance Index</Anchor>では、カテゴリ別・地域別にモバイルメディアソースのランキングを掲載しています。

| パートナーの種類 | 説明 |
| --- | --- |
| アドネットワーク | 広告主に代わってキャンペーンを運用します。 |
| 代理店 | 専門知識を活用して広告主に代わってキャンペーンを運用し、質の高いユーザーを獲得します。<Anchor target="_blank" href="/marketers/ja/docs/view-agency-data">代理店のデータ</Anchor>について詳しくはこちらをご覧ください。 |
| マーケティングパートナー | マーケティングパートナーは、特定のアドネットワークでの運用を専門としています。例：Metaのキャンペーン管理パートナー、Apple Adsのマーケティングパートナー、Xのマーケティングパートナー。 |
| リターゲティングネットワーク | リターゲティングキャンペーンの運用を専門とするアドネットワークです。 |
| サードパーティプラットフォーム | 分析やマーケティングオートメーションのプラットフォームなど、BI関連サービスを提供します。 |
| 不正検出 | AppsFlyerの不正対策ソリューションProtect360には含まれない、外部のサードパーティの不正対策システムです。 |

</Accordion>

<div id="partners-in-the-marketplace" />

<Accordion title="［パートナー連携］で確認できるパートナー">

AppsFlyerと連携しているすべてのパートナー、メディアソース、その他のプラットフォームは、［パートナー連携］ページで確認できます。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">有効なパートナーと無効なパートナー</Anchor>の両方を確認したり、新たに接続するパートナーを検索したりできます。

**［パートナー連携］ですべてのパートナー、メディアソース、その他のプラットフォームを検索・絞り込みするには：**

* AppsFlyerのサイドメニューから［**連携**］>［**パートナー連携**］を選択します。各種の検索フィルターを利用できます。

<div id="invite-new-partners-to-appsflyer" />

#### AppsFlyerへの新しいパートナーの招待

利用しているパートナーがまだAppsFlyerと連携していない場合は、<Anchor target="_blank" href="/marketers/ja/docs/partner-integrations#appsflyerへの新しいパートナーの招待">招待リンクを送信</Anchor>できます。

</Accordion>

<div id="your-integrated-partners" />

<Accordion title="有効な連携済みパートナー">

［パートナー連携］の［有効な連携］タブには、連携済みパートナーのうち<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">有効なパートナー</Anchor>がすべて表示されます。このタブから、パートナーの情報を確認し、連携を管理できます。

<div id="note" />

> 📘 **注意**
>
> ［**有効な連携**］タブに表示されるパートナーは、選択中のアプリによって異なります。左上のアプリ名をクリックして別のアプリを選択すると、そのアプリに接続されているパートナーを確認できます。

**有効なパートナーをすべて確認するには：**

* AppsFlyerのサイドメニューから［**連携**］>［**パートナー連携］>**［**有効な連携**］タブを選択します。

</Accordion>

<div id="about-the-integrated-partner-page" />

<Accordion title="パートナーの設定ページについて">

ページは次のように構成されています。

* **ヘッダー**：次の情報が表示されます。
  * パートナー名
  * パートナー専用記事へのリンク。専用記事がない場合は、この記事が表示されます。
  * 連携ステータス
  * 選択中のアプリ
* **設定タブ**：表示されるタブは、パートナーの種類と対応機能によって異なります。
* **フッター**：
  * **一覧に戻る**：前回選択したフィルターを適用した状態で、［有効な連携］の一覧に戻ります。
  * **ステータスメッセージ：** タブ内のデータの状態が表示されます（保存中、保存済み、エラー、未保存の変更あり、など）。
  * **変更を破棄：** 直前の変更を保存せずに取り消します。
  * **保存：** 現在のタブの設定のみを保存します。

<div id="applicable-settings-tabs-per-partner-type" />

#### パートナーの種類ごとに利用できる設定タブ

<table><thead><tr><th> </th><th colspan="2">設定タブ</th><th> </th></tr><tr><th>パートナーの種類</th><th>連携 </th><th>権限</th><th>補足</th></tr></thead><tbody><tr><td>メディアソース</td><td>Y</td><td>Y</td><td><p><strong>追加で利用できるタブ</strong>：コスト、広告収益、アトリビューションリンク</p><p>アドネットワーク、アフィリエイトネットワーク、ダイレクトパブリッシャー、プログラマティック広告、中国国内のアドネットワーク、リターゲティングネットワークが含まれます。<br/>SRNには、［アトリビューションリンク］タブは適用されません。</p></td></tr><tr><td>代理店 </td><td>N</td><td>Y</td><td>アドネットワークとしての機能を持たない、独立した代理店</td></tr><tr><td>サードパーティプラットフォーム</td><td>Y</td><td>N</td><td>分析やマーケティングオートメーションのプラットフォーム</td></tr><tr><td>マーケティングパートナー </td><td>Y</td><td>N</td><td> </td></tr></tbody></table>

</Accordion>

<div id="set-up-a-partner-non-srn" />

## パートナーの設定（非SRN）

<div id="important" />

> 🚧 **重要**
>
> パートナー連携を有効にすると、広告IDやIPアドレスなどの個人情報を含む一部のデータが、デフォルトでパートナーに共有されます。このデータの共有に必要な法的根拠と権利を有していることを確認してください。パートナーへのデータ共有は、<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）のフレームワーク</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/apply-privacy-preserving-sdk-methods">SDKでプライバシーを保護する方法</Anchor>の記事に記載された手順で制限できます。

**設定画面を開き、パートナーとのキャンペーンを設定するには：**

[［パートナー連携］から](/docs/set-up-an-integrated-partner#partners-in-the-marketplace)、対象のパートナーを検索して選択します。

<div id="note-1" />

> 📘 **注意**
>
> すべてのパートナーで、［**連携**］タブの［[一般設定](#d-general-settings)］は必須です。非SRNのアドネットワークでは、［**アトリビューションリンク**］タブの設定も必要です。そのほかのタブの設定は任意です。

<div id="integration-tab" />

<Accordion title="［連携］タブ">

パートナーによって連携の要件が異なり、このセクションで説明するオプションの一部だけが表示されることがあります。 iOSとAndroidでは、一部の設定が異なります。

<Image align="center" alt="set_up_an_integrated_partner.png" src="https://files.readme.io/441ddfcd784a000099ae75acdb234d32bfe75ab598a34a88c7f9ed651fe8f7ec-15520850610449.png" />

必要に応じて各セクションを設定してください。

<div id="integration-sections" />

#### 連携設定の各セクション

次の表は、連携ページの各セクションを示しています。すべての連携で利用できるセクションと、特定の連携でのみ利用できるセクションがあります。

<Table>
  <thead>
    <tr>
      <th>
        セクション
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="a-activate-partner"></span>
        パートナーを有効化
      </td>
      <td>
        パートナーにアトリビューションリンクを共有する前に、［**パートナーを有効化**］をオンにし、［連携］タブの残りのセクションを設定する必要があります。

        * キャンペーンのアトリビューションを一時停止・停止するために、［**パートナーを有効化**］を使用しないでください。
        * パートナー連携を無効にすると、**実施中のキャンペーンに元に戻せない影響を与える可能性があります**。
        * <Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">パートナーの有効化</Anchor>と、無効化による影響について詳しくはこちらをご覧ください。

        **連携済みパートナーを有効にするには**：

        1. AppsFlyerのサイドメニューから［**連携**］>［**パートナー連携**］を選択します。
        2. 対象のパートナーを検索して選択します。パートナーの設定ページが開きます。
        3. ［<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">**パートナーを有効化**</Anchor>**］をオンにします。**
        4. ［**連携を保存**］をクリックします。
        5. ［任意］パートナーが<Anchor target="_blank" href="/marketers/ja/docs/manage-data-access-permissions">自社にアトリビューションされたデータを閲覧</Anchor>できるようにするには、［[権限](/docs/set-up-an-integrated-partner#permissions-tab)］タブの［[アドネットワークの権限](/docs/set-up-an-integrated-partner#アドネットワークの権限)］を必ずオンにしてください。
      </td>
    </tr>
    <tr>
      <td><span id="b-advanced-privacy"></span>
        高プライバシーモード（AP）
      </td>
      <td>
        iOSアプリのみ：  
        ［**高プライバシーモード（iOS 14.5以降）**］をオンにすると、ポストバックやレポートを通じてパートナーに<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">共有するデータを制御</Anchor>できます。これにより、パートナーに共有されるユーザー識別子が制限されます。［アプリ設定］で［<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）</Anchor>］をオンにすると、［**高プライバシーモード（iOS 14.5以降）**］もオンになり、変更できなくなります。
      </td>
    </tr>
    <tr>
      <td><span id="c-transaction-id"></span>
        トランザクションID
      </td>
      <td>
        iOSアプリのみ：  
        ［**SKANトランザクションIDを共有**］をオンにすると、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#sending-postbacks-to-integrated-partners">SKAdNetworkポストバックのトランザクションID</Anchor>がパートナーに共有されます。これにより、パートナーがお客様のSKAdNetworkコンバージョン値をデコードできるようになる可能性があります。
      </td>
    </tr>
    <tr>
      <td><span id="d-general-settings"></span>
        一般設定
      </td>
      <td>
        **パートナーID・認証情報**  
        AppsFlyerとの連携に認証情報が必要なパートナーもあります。このIDは、パートナーによってアプリID、アカウントID、ユーザーID、ネットワークIDなどと呼ばれています。このフィールドが表示される場合は、パートナーのダッシュボードでIDを取得し、入力してください。
      </td>
    </tr>
    <tr>
      <td><span id="non-eu-users"></span>
        EU域外のユーザー
      </td>
      <td>
        ［<Anchor target="_blank" href="/marketers/ja/docs/support-google-eu-consent-policy#do-i-have-control-over-consent-data-for-nonue-users">**EU域外のユーザー**</Anchor>］をオンにするかどうかを選択します。
      </td>
    </tr>
    <tr>
      <td><span id="e-install-attribution"></span>
        インストールアトリビューション
      </td>
      <td>
        広告を表示またはクリックしたユーザーの新規インストール（初回起動）をアトリビューションするために、アトリビューション期間を設定します。アトリビューションのルックバック期間は、広告のクリックまたは表示からインストールまでの、パートナーへのアトリビューション対象となる最長の時間です。

        * **インストールのクリックスルールックバック期間：** アプリへの誘導につながるクリックから、インストールをそのクリックにアトリビューションできる最長の時間を設定します。

        **インストールのビュースルーアトリビューション：広告を見たもののクリックはしなかったユーザーの新規インストールをアトリビューションするには、オンにします。**

        * **インストールのビュースルールックバック期間：** アプリへの誘導につながる広告表示から、インストールをその表示にアトリビューションできる最長の時間を設定します。

        <Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">ルックバック期間の詳細はこちら</Anchor>。
      </td>
    </tr>
    <tr>
      <td><span id="e-re-engagement-attribution"></span>
        リエンゲージメントアトリビューション
      </td>
      <td>
        既存ユーザーのリエンゲージメントをアトリビューションするには、オンにしてルックバック期間を設定します。非SRNでは、［連携］タブまたは［[アトリビューションリンク](/docs/set-up-an-integrated-partner#リターゲティング設定)］タブで設定できます。

        * **リエンゲージメントのクリックスルールックバック期間：** アプリへの誘導につながるクリックから、アプリ起動をそのクリックによるリエンゲージメントとしてアトリビューションできる最長の時間を設定します。

        **リエンゲージメントのビュースルーアトリビューション：** 広告を見たもののクリックはしなかった既存ユーザーのリエンゲージメントをアトリビューションするには、オンにします。

        * **リエンゲージメントのビュースルールックバック期間：** アプリへの誘導につながる広告表示から、アプリ起動をその表示によるリエンゲージメントとしてアトリビューションできる最長の時間を設定します。

        <Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">ルックバック期間の詳細はこちら</Anchor>。
      </td>
    </tr>
    <tr>
      <td><span id="reengagement-window"></span>
        リエンゲージメント期間
      </td>
      <td>
        アプリ内イベントの主なアトリビューション先を、リエンゲージメントコンバージョンとする期間を設定します。<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#setup-reengagement-window">詳細はこちら</Anchor>。
      </td>
    </tr>
    <tr>
      <td><span id="ignore-active-users"></span>
        リターゲティングでアクティブユーザーを除外
      </td>
      <td>
        指定期間内に利用実績があるアクティブユーザーのリターゲティングコンバージョンを記録しないように、休眠期間を設定します。<Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window">リターゲティングの休眠期間</Anchor>について詳しくはこちらをご覧ください。

        <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">**SRN**</Anchor>**の場合：**

        1. ［連携］タブで［**リエンゲージメントアトリビューション**］をオンにします。
        2. ［**リターゲティングでアクティブユーザーを除外**］をオンにします。
        3. ［**休眠期間**］を設定します。

        **非SRNの場合：**

        1. ［アトリビューションリンク］タブで［**リターゲティング設定**］をオンにします。
        2. ［**リターゲティングでアクティブユーザーを除外**］をオンにします。
        3. ［**休眠期間**］を設定します。
      </td>
    </tr>
    <tr>
      <td><span id="e-cross-platform-attribution"></span>
        クロスプラットフォームアトリビューション
      </td>
      <td>
        ［**クロスプラットフォームのアトリビューション優先度を同等にする**］をオンにすると、選択した期間内のクロスプラットフォームのインプレッションが、同等のアトリビューション優先度で扱われます。
      </td>
    </tr>
    <tr>
      <td><span id="f-preload-attribution"></span>
        プリロードアトリビューション
      </td>
      <td>
        ［**プリロードアトリビューション**］をオンにすると、インストールが<Anchor target="_blank" href="/marketers/ja/docs/measure-preload-campaigns-with-google-play-install">プリロードキャンペーン</Anchor>にアトリビューションされます。デバイスの有効化から、プリロードインストールをパートナーにアトリビューションできる期間を指定するには、［**プリロードのルックバック期間**］を設定します。
      </td>
    </tr>
    <tr>
      <td><span id="f-preload-equal-attribution-priority"></span>
        プリロードのアトリビューション優先度を同等にする
      </td>
      <td>
        ［**プリロードのアトリビューション優先度を同等にする**］をオンにすると、選択したルックバック期間内のプリロードエンゲージメントが、確定的なクリックと同じ<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#アトリビューション方法">アトリビューション優先度</Anchor>で扱われます。
      </td>
    </tr>
    <tr>
      <td><span id="advanced-data-sharing"></span>
        追加データの共有
      </td>
      <td>
        ［**追加データの共有**］をオンにすると、アトリビューションリンクを介して、追加のデータがパートナーに共有されます。  
        **注意：** この設定は、<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-aggregate-event-measurement-aem-for-ios#aemのデータ共有">Meta adsのAEMに関するAdvanced data sharing</Anchor>とは異なります。
      </td>
    </tr>
    <tr>
      <td><span id="default-postbacks"></span>
        デフォルトのポストバック
      </td>
      <td>
        パートナー連携をオンにすると、インストール、ブロックされたインストール、リエンゲージメントなど、アプリ起動前のユーザー行動に関するデフォルトのポストバックがパートナーに送信されます。

        <div id="01H80XGTBQ4MPGGKSZW0D9GG9H" />

        > 📘 **注意**
        >
        > * ブロックされたイベントとは、<Anchor target="_blank" href="/marketers/ja/docs/protect360-anti-fraud-guide">Protect360</Anchor>でブロックされたアプリ内イベントや、ターゲット検証で不適合と判定されたイベントです。ブロックされたイベントについては、パートナー側でAppsFlyerとのブロックイベント連携を有効にしているか、パートナーに確認してください。
        > * 技術パートナーは、インストールとリエンゲージメントのデフォルトのポストバックを受信できます。場合によっては、アプリ内イベントのポストバックも受信できます。

        **パートナーのデフォルトのポストバックを設定するには**、送信対象とするユーザーの流入元を指定します。

        * **このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。つまり、そのパートナー経由で流入したユーザーが実行したイベントが対象です。  
          **注意：** 次の場合、デフォルトのポストバックは常に［**このパートナーのみ**］に設定されます。
          * ブロックされたインストール
          * 代理店（[権限](/docs/set-up-an-integrated-partner#代理店の権限)が付与されている場合）
        * **オーガニックを含むすべてのメディアソース**：どのパートナーにアトリビューションされたイベントでも、オーガニックイベントも含め、ポストバックを送信します。つまり、ユーザーの流入元を問わず、イベントが送信対象となります。
        * **オフ**：このパートナーにデフォルトのポストバックを送信しません。
      </td>
    </tr>
    <tr>
      <td><span id="g-in-app-event-postback-configuration"></span>
        <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">アプリ内イベントのポストバック</Anchor>
      </td>
      <td>
        ポストバックで送信するAppsFlyerイベントを、パートナー側のイベントに<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#イベントのマッピング">マッピング</Anchor>します。ポストバックの送信を有効にすると、ブロックされたアプリ内イベント（Protect360でブロックされたイベントや、ターゲット検証ルールに適合しないと判定されたイベント）も送信対象に含まれます。

        **アプリ内イベントのポストバックを設定するには：**

        1. 必要な場合は、［**パートナーID**］を設定します。
        2. ［**アプリ内イベントのポストバック**］をオンにします。
        3. 必要に応じて［**アプリ内イベントのポストバック期間**］を設定します（<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#アプリ内イベントのポストバック期間">アプリ内イベントのポストバック期間の設定</Anchor>を参照）。
        4. ［**イベントを追加**］をクリックし、SDKイベントまたはサーバー間イベントを一覧に追加します。
        5. <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#マッピング方法">マッピング方法</Anchor>に応じて、必要なパラメータを設定します。
        6. ［任意］<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />をクリックし、特定のアプリ内イベントをパートナーに送信するための<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件を設定</Anchor>します。

        | パラメータ名 | 説明 |
        | --- | --- |
        | <span id="appsflyer-event"></span>**AppsFlyerイベント** | アプリに実装されたSDK、またはサーバー間イベントを通じてAppsFlyerが受信したイベント名です。  <br />**ヒント**：目的のイベントが表示されない場合は、次の方法をお試しください。<br /><br />* 非オーガニックインストールのデバイスでイベントを発生させ、再度確認してください。<br />* ［**AppsFlyerイベント**］にイベント名を入力し、［**カスタムイベントを作成**］をクリックします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピング</Anchor>について詳しくはこちらをご覧ください。 |
        | <span id="mapped-to-partner-event"></span>**パートナー側のイベント名／ID** | パートナー側で定義された、イベントごとの一意の名前またはIDです。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#マッピング方法">マッピングの設定方法</Anchor>には、次の種類があります。<br /><br />* **テキストフィールド：** 対応するイベントIDをパートナーから取得します。<br />* **ドロップダウン：** 定義済みのパートナーイベントから、最も適切なイベントを選択します。<br />* **そのまま送信**：イベント名をマッピングせずに、そのまま送信します。 |
        | <span id="for-users-from"></span>**対象ユーザーの流入元** | イベントの送信対象を選択します。<br /><br />* **このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。つまり、そのパートナー経由で流入したユーザーが実行したイベントが対象です。<br />* **オーガニックを含むすべてのメディアソース**：どのパートナーにアトリビューションされたイベントでも、オーガニックイベントも含め、ポストバックを送信します。つまり、ユーザーの流入元を問わず、イベントが送信対象となります。 |
        | <span id="including"></span>**送信するデータ** | ポストバックでパートナーに共有する<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックに含めるデータ">イベントデータ</Anchor>を選択します。<br /><br />* **イベント値・収益を送信しない**：イベントの発生のみを送信し、イベント値や収益などのパラメータは送信しません。<br />* **収益を除くイベント値を送信**：収益の値を**除く**すべてのパラメータを送信します。<br />* **イベント値・収益を送信**：収益の値がイベントに存在する場合は、その値を**含む**すべてのイベントパラメータを送信します。 |

         補足：

        * 特定のパートナーの［連携］タブでマッピングしたイベントは、通常のポストバックと<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#sending-postbacks-to-integrated-partners">SKANポストバック</Anchor>の両方に適用されます。
        * ポストバックは、リアルタイムでパートナーに送信されます。
        * AppsFlyerイベント名は、一覧から選択するか、直接入力できます。  
          直接入力する場合は、イベント名の前後にアンダースコア（\_）を付けることができます。ただし、AppsFlyerから送信されるイベント名にも、同じアンダースコアが付いている場合に限って使用してください。
        * **重要：** イベント名では大文字と小文字が区別されます。不一致を防ぐため、すべてのメディアソースとアプリのバージョンで、正しいイベント名を使用してください。
        * ［**連携**］タブに［**アプリ内イベントのポストバック**］セクションがない場合、パートナーが初期設定時にAppsFlyerとのアプリ内イベント計測の連携を完了していません。パートナーは、<Anchor target="_blank" href="https://af-static-content.s3.eu-west-1.amazonaws.com/marketplace/static/logo/Help_GIF_Final-min.gif">パートナーアシスタントウィジェット</Anchor>からAppsFlyerに問い合わせて、連携を完了できます。
        * 広告主が意図せずサードパーティプラットフォームに過剰な情報を共有することを防ぐため、2019年3月以降、サードパーティプラットフォームでは［**すべてのイベントを送信（アンインストール、セッション、af\_ad\_revenueを除く）**］の選択肢を廃止しました。それ以前に設定されたサードパーティプラットフォームでは、引き続きこの選択肢を利用できます。

        関連記事：

        * <Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">アプリ内イベントのポストバック</Anchor>の設定
        * <Anchor target="_blank" href="/marketers/ja/docs/share-ad-revenue-data-with-partners#ad-revenue-event-postbacks-for-ad-networks">広告収益イベントのポストバック</Anchor>の設定
      </td>
    </tr>
    <tr>
      <td><span id="h"></span>
        連携を保存
      </td>
      <td>
        変更後は、［**連携を保存**］をクリックします。
      </td>
    </tr>
    <tr>
      <td><span id="i-connect-more-apps-optional"></span>
        ほかのアプリの接続（任意）
      </td>
      <td>
        連携を保存した後、そのまま設定ページから、ほかのアプリとそのパートナーとの連携も設定できます。

        1. 左上のパートナー名の下にあるアプリ名をクリックし、アプリ一覧を開きます。
        2. ドロップダウンから別のアプリを選択します。
        3. 選択したアプリで、同じ連携手順を繰り返します。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="［アトリビューションリンク］タブ">

クリックを利用する非SRNのアドネットワーク向けに、アトリビューションリンクを作成・保存し、パートナーに送信します。これにより、特定のキャンペーン、広告セット、個別の広告へのアトリビューションが可能になります。

**注意：** SRNは広告主が作成したアトリビューションリンクを使用しないため、このタブはSRNキャンペーンには適用されません。

**アトリビューションリンクを作成するには**：

1. ［**単一プラットフォームのリンクを使用**］または［**OneLinkを使用**］を選択します。

   次のいずれかに該当する場合は、［**単一プラットフォームのリンクを使用**］を選択します。

   * アプリを開くために、<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#social-app-landing-page">URIスキーム</Anchor>のみを使用する予定である。
   * URLでディープリンクを実行する必要がない。

   次のいずれかに該当する場合は、［**OneLinkを使用**］を選択します。

   * AndroidアプリとiOSアプリの両方に対応する1つのリンクを使用したい。
   * Android App LinksまたはiOS Universal Linksでアプリを開きたい。
   * ディープリンク機能を利用したい。

   **注意**：OneLinkを選択すると、クリック計測リンクがアプリ固有のリンクから<Anchor target="_blank" href="/marketers/ja/docs/onelink-guide">OneLink URL</Anchor>に変わります。
2. ［**OneLinkを使用**］を選択した場合：
   1. アプリを開くために使用するOneLinkテンプレートを選択します。必要に応じて、ディープリンクにも使用します。
   2. ［任意］［**ディープリンク値**］を入力します。
   3. ［任意］［**追加のディープリンク値**］を入力します。
3. 必要に応じて、<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#android専用のパラメータ">Android</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#ios専用のパラメータ">iOS</Anchor>のパラメータを追加します。
4. ［任意］追加のアトリビューションパラメータを選択します。

<div id="attribution-link-parameters" />

#### アトリビューションリンクのパラメータ

<Image align="center" alt="attribution-link-parameters-en_us.png" src="https://files.readme.io/5f010d760295d53b8ff1891b58aaa57ac8171af7d08d7bc0df07b0998f81f666-4414306787601.png" />

アトリビューションリンクにパラメータを追加すると、詳細なドリルダウン分析が可能になります。リンクですでに定義されているパラメータも、ここでそのパラメータと新しい値を追加すれば編集できます。アトリビューションリンクを保存すると、このタブで設定したすべてのパラメータが保存されます。

アトリビューションリンクに追加するパラメータを選択します。

<div id="attribution-link-parameters-1" />

#### アトリビューションリンクのパラメータ

| 名前 | 説明 | アトリビューションリンクのパラメータ |
| --- | --- | --- |
| キャンペーン | **必須パラメータです。**  <br />そのメディアソースで実施するキャンペーン同士を比較できます。 | c |
| 広告セット | そのメディアソースの特定のキャンペーン内で、広告セット同士を比較できます。 | af\_adset |
| 広告名 | そのメディアソースの特定のキャンペーン・広告セット内で、クリエイティブ同士を比較できます。 | af\_ad |
| サイトIDとサブサイトID | **必須パラメータです。**<br /><br />サイトIDを設定すると、インストールを特定のパブリッシャーにアトリビューションできます。<br /><br />サイトIDは、次の理由から、アトリビューションリンクでAppsFlyerに渡す必要があります。<ul><li>パブリッシャーを明確にし、透明性を確保するため。</li><li>AppsFlyerが、不正なパブリッシャーやその他のトラフィック群の特定・排除に使用するため。</li></ul>なお、サイトIDがなくてもアトリビューション自体には影響しません。<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters#site-id-parameter">サイトIDパラメータ</Anchor>について詳しくはこちらをご覧ください。<br /><br />パブリッシャーの数が多い場合は、<Anchor target="_blank" href="/marketers/ja/docs/measure-exceeded-dimensions-and-cardinality-limits#exceeded_siteid_limit">サイトID数の上限を超えない</Anchor>よう、使用するサイトID数を抑え、サブサイトIDパラメータを併用することを推奨します。 | af\_siteidおよびaf\_sub\_siteid |
| サブパラメータ | 5つのサブパラメータのいずれかを使って、任意の有用な値を追加できます。これらのパラメータは解析されてローデータレポートに表示されるため、データの集計や絞り込みに役立ちます。 | af\_sub1, af\_sub2, af\_sub3, af\_sub4, af\_sub5 |

新しいパラメータ入力欄に入力することで、ほかのパラメータもアトリビューションリンクに追加できます。 <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">AppsFlyerで利用可能なURLパラメータ</Anchor>をすべて使用できます。アトリビューションリンクでエンコードされるのは、URIスキームとOneLinkのパラメータのみです。

<div id="retargeting-settings" />

#### リターゲティング設定

**リターゲティングがオンの場合**：アトリビューションリンクに`&is_retargeting=true`を追加することで、AppsFlyerはそのリンクをユーザー獲得用ではなく、<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティング</Anchor>用のアトリビューションリンクとして認識します。  
**アトリビューションリンクのパラメータ：** is\_retargeting

リンクをリターゲティングに使用するには：

1. ［**リターゲティング設定**］をオンにします。
2. ［任意］URIスキームでアプリを開く場合は、URIスキームを入力します。  
   **注意**：
   * Universal LinksやApp Linksでアプリを開けない場合の代替手段として、URIスキームの設定を推奨します。
   * ここでURIスキームを追加すると、OneLinkテンプレートに設定済みのURIスキームよりも、こちらの設定が優先されます。
   * URIスキームは、リンクのaf\_dpパラメータに追加されます。
3. ［任意］［**リターゲティングでアクティブユーザーを除外**］をオンにします。
4. 休眠期間を設定し、アクティブユーザーと休眠ユーザーを判別する基準を定めます。
5. リエンゲージメント後に、そのユーザーのアプリ内イベントをリターゲティングのメディアソースにアトリビューションする期間を、リエンゲージメント期間として設定します。
   * 日単位（1〜90日）、時間単位（最大23時間）、または無期限に設定できます。
   * リエンゲージメント期間は、リンクのaf\_reengagement\_windowパラメータに追加されます。

<div id="click-through-attribution" />

#### クリックスルーアトリビューション

この設定で、**クリックからインストールまでの最長時間**を指定します。ルックバック期間内に発生したインストール（初回起動）のみが、アトリビューションの対象となります。

設定可能な範囲：1〜23時間、または1〜30日。

**アトリビューションリンクのパラメータ：** af\_click\_lookback

<Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">クリックのルックバック期間</Anchor>について詳しくはこちらをご覧ください。

**クリックのアトリビューションリンク**

<Image align="center" alt="click-through-attribution-link_en-us.png" src="https://files.readme.io/aba15af3164c4f233625cd56f90aa4d1a18b834cfb151c4e7042fa099c8f9125-4411038599953.png" />

設定したすべての情報を含むアトリビューションリンクです。［**アトリビューションリンクを保存**］をクリックすると、後で参照できるようにリンクを保存できます。

**クリックのアトリビューションリンクをコピーするには：**

1. ［**アトリビューションリンクを保存**］をクリックします。
2. 作成されたリンクをコピーします。

リンクをパートナーに送信します。見込みユーザーが該当する広告をクリックした際に、このリンクが呼び出されるようにします。

<div id="view-through-attribution-lookback-window" />

#### ビュースルーアトリビューションのルックバック期間

**インプレッションからインストールまでの最長時間**を設定します。広告表示後、このルックバック期間内に発生したインストール（初回起動）のみが、そのパートナーにアトリビューションされます。ただし、関連するほかの広告クリックがない場合に限ります。

1〜24時間の範囲で設定できます。

**アトリビューションリンクのパラメータ：** af\_viewthrough\_lookback

<Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">ビュースルーアトリビューション</Anchor>について詳しくはこちらをご覧ください。

**インプレッションのアトリビューションリンク**

<Image align="center" alt="impressions-attribution-link_en-us.png" src="https://files.readme.io/76a2d084f66f3a279b281f60a465af5098e05de8de128cfd6f04a97fe52c4dc6-4411047429265.png" />

インプレッションのアトリビューションリンクには、クリック計測リンクと同様のアトリビューションデータが含まれます。ただし、ルックバック期間は異なります。［**アトリビューションリンクを保存**］をクリックすると、後で参照できるようにリンクを保存できます。

［アトリビューションリンクを保存］をクリックし、作成されたリンクをコピーします。

**インプレッションのアトリビューションリンクをコピーするには：**

1. ［**アトリビューションリンクを保存**］をクリックします。
2. 作成されたリンクをコピーします。

リンクをパートナーに送信します。該当する広告が通常1秒以上表示された際に、このリンクが呼び出されるようにします。

</Accordion>

<div id="cost-tab" />

<Accordion title="［コスト］タブ">

* 連携済みパートナーからのコストデータは、クリック時、またはCost APIを介して報告されます。
* Cost APIの実装を推奨します。利用にはROI360の契約が必要です。
* Cost APIには、クリックとインプレッションのレポートも含まれます。対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧表</Anchor>をご覧ください。

<div id="note-2" />

> 📘 **注意**
>
> 広告主が代理店にキャンペーン運用を委託する場合、対象パートナーとの連携は、広告主ではなく代理店が設定してください。広告主と代理店の両方が、同じアプリについて同じ認証情報でパートナーとの連携を設定すると、コストデータが重複します。

<div id="enabling-cost-data-by-api" />

#### APIによるコストデータ取得の有効化

**Cost APIを有効にするには**：

* <Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">こちらの連携手順</Anchor>に従ってください。

<div id="cost-data-sync-status" />

#### コストデータの同期ステータス

<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiのステータス">Cost APIのステータス</Anchor>と、対応するコストデータをAppsFlyerが最後に取得できた日時を、コスト（および広告収益）の連携ステータスダッシュボード、または各アドネットワークのダッシュボードで確認できます。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="［広告収益］タブ">

アプリ内に広告を表示するパブリッシャーの場合、広告収益機能を利用すると、ユーザーを獲得したメディアソースに広告収益をアトリビューションできます。<Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution">広告収益アトリビューションの詳細はこちら。</Anchor>

<div id="enable-ad-revenue-attribution" />

#### 広告収益アトリビューションの有効化

1. パートナーが、<Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution#list-of-ad-revenue-integrated-partners">集計レベルとユーザーレベルのどちらのアトリビューション</Anchor>に対応しているかを確認します。
2. <Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution#実装">広告収益連携ガイドに記載された、対応する方式の手順に従ってください。</Anchor>

<div id="ad-revenue-api-status-messages" />

#### 広告収益APIのステータスメッセージ

| ステータス | 補足 / 必要な対応 |
| --- | --- |
| 有効 | 接続は有効で、データを取得しています。 |
| 取得できるデータが見つかりませんでした。 | 接続に成功しました。パートナー側に、このアプリに関するデータがありませんでした。 |
| パートナーのAPIが応答しません。 AppsFlyerサポートにお問い合わせください。 | パートナーのサーバーがAppsFlyerに応答していません。 |
| 認証情報が無効です。最新の認証情報を入力してください。 |  |
| 問題が発生しました。 AppsFlyerサポートにお問い合わせください。 | 技術的な問題が発生しています。 |
| パートナーのデータがまだ準備できていません。問題が解消しない場合は、AppsFlyerサポートにお問い合わせください。 |  |
| データを処理中です。まもなく利用できるようになります。 | 現在、パートナーから受信したデータを処理しています。データはダッシュボードとレポートで利用できるようになります。 |
| これまでデータの取得に成功していません | この状態がさらに1時間続く場合は、AppsFlyerサポートにお問い合わせください。 |

</Accordion>

<div id="permissions-tab" />

<Accordion title="［権限］タブ">

アドネットワークや代理店に対して、データへのアクセスや各種の操作を行うための個別の権限を付与します。

* パートナーに権限を付与するために、そのパートナーとの連携をオンにする必要はありません。
* **代理店が設定したアドネットワーク：** 代理店がパートナーを設定した場合、広告主は、そのアドネットワークの有効化ステータスも、付与された権限も確認できません。
* そのパートナーを代理店としてのみ利用している場合は、［**アドネットワークの権限**］ではなく、［**代理店の権限**］を使用してください。［代理店の権限］をオンにすると、代理店が［アドネットワークの権限］を管理できるようになります。詳しくは、<Anchor target="_blank" href="/partners/ja/docs/getting-started-agency-onboarding#広告主からの権限付与で可能になること">広告主から権限を付与されることの意味</Anchor>に記載された注意事項をご覧ください。
* 権限は、現在選択しているアプリに対して付与されます。

<div id="ad-network-permissions" />

#### アドネットワークの権限

［**アドネットワークの権限**］をオンにすると、アドネットワークが広告主のダッシュボードにアクセスできるようになり、下表の追加権限も付与できるようになります。

<div id="note-3" />

> 📘 **注意**
>
> アクセス権限の対象は、そのアドネットワーク自身のデータに限定されます。

**アドネットワークとそのチームメンバーに権限を付与するには：**

1. ［**アドネットワークの権限**］をオンにします。

   * アドネットワーク側のダッシュボードに、広告主のアプリが表示されます。
   * アドネットワークの管理者は、<Anchor target="_blank" href="/marketers/ja/docs/manage-data-access-permissions">アプリの基本データを閲覧</Anchor>できるようになります。

   **注意：** アドネットワークのチームメンバーは、アドネットワーク自身が管理します。特定のチームメンバーにアクセス権を付与したい場合は、アドネットワークにお問い合わせください。<Anchor target="_blank" href="/partners/ja/docs/user-management-for-ad-networks#ユーザーの作成">詳細はこちら</Anchor>
2. アドネットワークに付与する追加の権限を選択します。

| **権限** | **許可される操作** |
| --- | --- |
| <span id="configure-integration"></span>連携の設定 | アドネットワークは、アプリ内イベントのポストバック設定を除き、［連携］タブのパラメータを変更できます。 |
| <span id="configure-inapp-event-postbacks"></span>アプリ内イベントのポストバック設定 | アドネットワークは、アプリ内イベントのポストバックを設定できます。ポストバック設定の作成、定義（マッピング）、変更が可能です。<br /><br />**注意**この権限と［**連携の設定**］の両方を有効にすると、アドネットワークはすべてのイベントにアクセスできるようになります。オーガニックトラフィックと、すべてのメディアソースからの非オーガニックトラフィックが含まれます。 |
| <span id="access-retention-report"></span>リテンション・コホートレポートへのアクセス | アドネットワークは、自社が獲得したユーザーによるリテンション / コホートデータにのみアクセスできます。 |
| <span id="access-aggregate-loyal-users-data"></span>ロイヤルユーザーの集計データへのアクセス | アドネットワークは、自社の<Anchor target="_blank" href="/marketers/ja/docs/about-a-loyal-user">ロイヤルユーザー</Anchor>指標にアクセスできます。 |
| <span id="access-aggregate-conversions-data"></span>コンバージョンの集計データへのアクセス | アドネットワークは、自社のコンバージョンイベント指標の集計レポートにアクセスできます。対象には、インストール、リエンゲージメント、再インストール、リアトリビューションが含まれます。例：<Anchor target="_blank" href="/partners/ja/docs/aggregated-campaign-performance-report-for-ad-networks">アドネットワーク向けキャンペーンパフォーマンス集計レポート</Anchor>。 |
| <span id="access-aggregate-inapp-events-data"></span>アプリ内イベントの集計データへのアクセス | アドネットワークは、次の操作を行えます。<ul><li>アプリ内イベントデータの集計レポートへのアクセス。選択中のアプリのすべてのアプリ内イベントデータにアクセスでき、Protect360のアプリ内イベントデータも含まれます。ポストバック設定でマッピングしたイベントだけに限定されません。</li><li>広告収益化データの集計レポートへのアクセス。このレポートには、ほかのメディアソースの広告収益化イベントが含まれる場合があります。</li></ul> |
| <span id="view-validation-rules"></span>検証ルールの表示 | アドネットワークは、<Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud">検証ルール</Anchor>の詳細を確認できます。 |
| <span id="access-aggregate-revenue-data"></span>収益の集計データへのアクセス | アドネットワークは、自社が獲得したユーザーにアトリビューションされた、アプリ内収益と広告収益の集計レポートにアクセスできます。**注意：** この権限だけでは、広告収益パートナーを直接特定することはできません。ただし、収益化イベント名にパートナー名を含めている場合、意図せず収益化に使用するアドネットワークを開示してしまう可能性があります。 |
| <span id="use-ad-spend-ingestion"></span>広告費の取り込みの利用 | アドネットワークは、次の操作を行えます。<ul><li>［<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">広告費の取り込み</Anchor>］画面へのアクセス。この画面には、権限を付与されたアプリのみが表示されます。</li><li>取り込み用の広告費ファイルの送信。</li></ul> |
| <span id="access-protect360-dashboard-raw-data"></span>Protect360ダッシュボードとローデータへのアクセス | アドネットワークは、次の操作を行えます。<ul><li>自社のProtect360ダッシュボード（<Anchor target="_blank" href="/marketers/ja/docs/basic-fraud-detection-and-insights-with-protectlite-dashboard-and-reporting">ProtectLITE</Anchor>を含む）へのアクセス。</li><li>契約プランに含まれている場合、Protect360、検証ルール、ローデータへのアクセス。 ProtectLITEには、ローデータへのアクセスは含まれません。</li></ul>**注意：** 広告主が<Anchor target="_blank" href="/marketers/ja/docs/protect360-anti-fraud-guide">Protect360</Anchor>を契約している場合、アドネットワークは完全版のダッシュボードを閲覧できます。 Protect360を契約していない場合は、簡易版のダッシュボードを閲覧できます。 |
| <span id="access-ad-revenue-raw-data"></span>広告収益ローデータへのアクセス | アドネットワークは、自社の<Anchor target="_blank" href="/partners/ja/docs/ad-revenue-signals-for-ua-ad-networks">広告収益データにアクセスし、UAの最適化に利用</Anchor>できます。   <br />**注意：** この権限は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview?query=xpend">ROI360</Anchor>を契約しているアプリでのみ利用できます。 |

<div id="agency-permissions" />

#### 代理店の権限

権限を付与された<Anchor target="_blank" href="/partners/ja/docs/getting-started-agency-onboarding#広告主からの権限付与で可能になること">代理店が行える操作</Anchor>について詳しくはこちらをご覧ください。

<div id="important-1" />

> 🚧 **重要**
>
> 代理店を利用している場合、連携済みパートナーを無効にしても、そのパートナーに紐づく代理店の一部のアトリビューション機能は、自動的には無効になりません。
>
> 代理店のこれらの機能を完全に無効にするには、広告主がパートナーを無効にする前に、次の設定を手動でオフにする必要があります。
>
> 1. インストールのビュースルーアトリビューション
> 2. クロスプラットフォームのアトリビューション優先度を同等にする
>
> これらのスイッチをオフにしてから、パートナーを無効にしてください。
>
> **注意：** これらの設定をオフにせずにパートナーを無効にすると、代理店は引き続きこれらのアトリビューション機能を使用できる場合があります。

**注意：** 代理店の権限が無効な間に発生したインストールは、代理店にアトリビューションされず、代理店のダッシュボードやデータにも表示されません。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation#代理店の権限">代理店の有効化</Anchor>について詳しくはこちらをご覧ください。

**代理店に権限を付与するには：**

1. ［**代理店の権限**］をオンにします。
2. 代理店に付与する権限を選択します。

| **権限** | **許可される操作** |
| --- | --- |
| <span id="change-advanced-privacy-configuration"></span>高プライバシーモード設定の変更 | 代理店は、アドネットワークの<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシーモードによるデータ共有</Anchor>の設定を変更できます。   <br />**注意：** この権限は、TikTok for BusinessとSnapchatには適用されません。これらの連携では、広告主の設定が反映され、高プライバシーモードの設定はグレーアウトされます。 |
| <span id="access-retention-and-cohort-reports"></span>リテンション・コホートレポートへのアクセス | 代理店は、自社が獲得したユーザーによるリテンション / コホートデータにのみアクセスできます。 |
| <span id="access-aggregate-organic-data"></span>オーガニックの集計データへのアクセス | 代理店は、オーガニックの集計データにアクセスできます。 |
| <span id="view-validation-rules::6872643b"></span>検証ルールの表示 | 代理店は、検証ルールの詳細を確認できます。 |
| <span id="add-validation-rules"></span>検証ルールの追加 | 代理店は、検証ルールを追加・編集できます。［**検証ルールの表示**］がオンの場合に利用できます。   <br />**注意**：代理店は、広告主が作成したルールを編集できません。 |
| <span id="access-rawdata-reports"></span>ローデータレポートへのアクセス | 代理店は、自社にアトリビューションされたトラフィックのローデータレポートにアクセスできます。広告主は、代理店がレポートで閲覧できるイベントを制限できません。 |
| <span id="access-protect360-dashboard-raw-data::dd9829fd"></span>Protect360ダッシュボードとローデータへのアクセス | 代理店は、次の操作を行えます。<ul><li>広告主のProtect360集計ダッシュボードへのアクセス。</li><li>契約プランに含まれている場合、Protect360、検証ルール、ローデータへのアクセス。</li></ul>**注意：** 代理店を通じてアドネットワークを利用している広告主が、アドネットワークと代理店の両方にデータへのアクセスを許可するには、AppsFlyerで両方との連携を設定し、両方にデータへのアクセス権を付与する必要があります。代理店との連携と権限付与のみを行った場合、アドネットワークはデータにアクセスできません。 |
| <span id="configure-inapp-event-postbacks::8743ba60"></span>アプリ内イベントのポストバック設定 | 代理店は、広告主が選択した特定のイベントについて、アプリ内イベントのポストバックを設定できます。<ul><li>**イベントを追加：** 代理店への権限付与を許可するイベントを、ドロップダウンから選択します。</li></ul>選択したイベントには、次のオプションが適用されます。<ul><li>**イベント収益の送信：** オンにすると、代理店は収益の値を含めてイベントを送信するように設定できます。</li><li>**送信対象：**<ul><li>**このパートナーのみ：** 選択すると、代理店は、自社が獲得したトラフィックにアトリビューションされたイベントについてのみ、ポストバックの送信を設定できます。</li><li>**オーガニックを含むすべてのメディアソース：** 選択すると、代理店は、ほかのすべてのメディアソースや代理店にアトリビューションされたイベント、およびオーガニックユーザーのイベントについて、ポストバックの送信を設定できます。</li></ul></li></ul> |

<Anchor target="_blank" href="/partners/ja/docs/about-agency-accounts#代理店による広告主データへのアクセス">代理店との連携</Anchor>について詳しくはこちらをご覧ください。

</Accordion>

<div id="test-the-integration" />

## 連携のテスト

パートナー連携の設定が完了したら、新しく追加したパートナーでキャンペーンを開始する前に、連携をテストすることが重要です。設定時は、特に間違いが生じやすい段階です。事前にテストすることで、多くのリソースを費やした後で、アトリビューションデータの欠落や誤りが判明するリスクを避けられます。 

<div id="note-4" />

> 📘 **注意**
>
> 連携をテストする前に、オーガニックインストールと非オーガニックインストールを含め、<Anchor target="_blank" href="/marketers/ja/docs/testing-the-sdk-integration-for-marketers">アプリの基本的なSDK実装をテスト</Anchor>してください。

<div id="test-the-attribution-link-for-nonsrns" />

<Accordion title="非SRNのアトリビューションリンクのテスト">

連携済みアドネットワークの99.5%を占める非SRNは、AppsFlyerのアトリビューションリンクを使用します。同様に、オウンドメディアのアトリビューションにもAppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">OneLinkリンク</Anchor>を使用します。

正確なアトリビューションには、アトリビューションリンクのパラメータが重要です。非SRNのアドネットワークやカスタムアトリビューションリンクを使ってキャンペーンを開始する前に、リンクをテストしてください。

**アトリビューションリンクをテストするには：**

1. [アトリビューションリンク](/docs/set-up-an-integrated-partner#attribution-link-tab)を作成します。
2. <Anchor target="_blank" href="/marketers/ja/docs/registering-test-devices">登録済み</Anchor>のテストデバイスに、新しいアトリビューションリンクをメールまたはQRコードで送信します。
3. リンクをクリックし、アプリストアにリダイレクトされることを確認します。
4. アプリをインストールします。
5. アプリを起動します。
6. AppsFlyerダッシュボードで、パートナーのメディアソース名の配下にインストールが表示されるかを確認します。インストールがダッシュボードに表示されるまで、最大30分かかる場合があります。
7. オーバービューページ上部の［**メディアソースフィルター**］でパートナーを選択し、キャンペーンレベルまで掘り下げて、正しいキャンペーン名の配下にインストールが表示されるかを確認します。
8. 必要に応じて、さらに広告セット、個別広告のレベルまで掘り下げて確認します。

</Accordion>

<div id="test-the-srn-integration" />

<Accordion title="SRN連携のテスト">

Meta ads、Apple Ads、Google AdsなどのSRNは、アトリビューションに外部のアトリビューションリンクを使用しません。代わりに、AppsFlyerからの問い合わせを受けて自社でアトリビューションを行い、その結果を返します。そのため、通常のアドネットワークのように、アドネットワークのシステムと切り離して連携をテストすることはできません。利用するSRNごとに、連携を個別にテストする必要があります。

**SRN連携をテストするには**[：](/docs/set-up-an-integrated-partner)

1. <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#appsflyerと連携しているsrn">SRNごとの設定ガイド</Anchor>に従って、AppsFlyer上のSRN設定をすべて完了します。
2. そのSRNパートナーで、少額予算の新しいキャンペーンを実施します。
3. パートナーのダッシュボードに新規インストールが表示されたら、AppsFlyerダッシュボードでも、パートナーのメディアソース名の配下に表示されるかを確認します。
4. オーバービューダッシュボードの［**メディアソースフィルター**］でパートナーを選択し、キャンペーンレベルまで掘り下げて、正しいキャンペーン名の配下にインストールが表示されるかを確認します。インストールがダッシュボードに表示されるまで、最大30分かかる場合があります。
5. 必要に応じて、さらに広告セット、個別広告のレベルまで掘り下げて確認します。

問題がなければ、そのパートナーで予算規模の大きい新しいキャンペーンを開始できます。連携テストは、SRNパートナーごとに1回実施すれば十分です。キャンペーンごとにテストする必要はありません。

</Accordion>

<div id="test-the-raw-data" />

<Accordion title="ローデータのテスト">

AppsFlyerの契約プランにローデータへのアクセスが含まれている場合は、ローデータもテストしてください。

**ローデータをテストするには**：

1. 前述のテストを実施した後、［**レポート**］>［<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">**データ出力**</Anchor>］を開きます。
2. テストしたメディアソースを選択します。
3. インストールから最大15分待って、インストールレポートをダウンロードします。
4. パートナー経由のインストール記録が存在し、メディアソース、キャンペーン名、タッチ日時と種類、デバイスID（該当する場合）、代理店名（レポートでは「パートナー」と表示）などのパラメータが含まれていることを確認します。

<div id="important-2" />

> 🚧 **重要**
>
> 一部のアドネットワークでは、ユーザーレベルのローデータ収集を有効にするために、特別な操作が必要です。
>
> ダッシュボードに新規インストールが表示されていても、ローデータに表示されない場合は、そのアドネットワーク専用のヘルプセンターガイド（例：<Anchor target="_blank" href="/marketers/ja/docs/x-ads-formerly-twitter-ads-faq-and-discrepancies#do-you-make-twitters-raw-data-available-to-agencies">X Ads</Anchor>）をご確認ください。

</Accordion>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 01H80XGTBQ6MAK3VG0X6QMAYMP=%E6%A6%82%E8%A6%81 01H80XGTBQPPZV7WR5JBHQFB0B=partner-types-in-the-ecosystem 01H80XGTBQ4CPMBRVSMM7TD4VD=partners-in-the-marketplace invite-new-partners-to-appsflyer=appsflyer%E3%81%B8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%8B%9B%E5%BE%85 01H80XGTBQRJ78XCGNZBTJVYEQ=appsflyer%E3%81%B8%E3%81%AE%E6%96%B0%E3%81%97%E3%81%84%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E6%8B%9B%E5%BE%85 01H80XGTBQ8VF6V9WARZRECWVR=your-integrated-partners 01H80XGTBQJQYD3R46H95WVVM0=%E6%B3%A8%E6%84%8F 01H80XGTBQ5BE24X219BVZBMDG=about-the-integrated-partner-page applicable-settings-tabs-per-partner-type=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E7%A8%AE%E9%A1%9E%E3%81%94%E3%81%A8%E3%81%AB%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E8%A8%AD%E5%AE%9A%E3%82%BF%E3%83%96 01H80XGTBQPP74G38YNNYVXWP2=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E7%A8%AE%E9%A1%9E%E3%81%94%E3%81%A8%E3%81%AB%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E8%A8%AD%E5%AE%9A%E3%82%BF%E3%83%96 set-up-a-partner-nonsrn=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%E9%9D%9Esrn 01H80XGTBQXNQ7SFXZ5PBQGS1V=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AE%E8%A8%AD%E5%AE%9A%E9%9D%9Esrn 01JDM949M75Q3BAG6M65DYMHZT=%E9%87%8D%E8%A6%81 01H80XGTBQZXZARZCM61CMG0K3=%E6%B3%A8%E6%84%8F-1 01H80XGTBQB9T22GQ7CSHS2S1X=integration-tab integration-tab-sections=%E9%80%A3%E6%90%BA%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%90%84%E3%82%BB%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3 01H80XGTBQ0531M2RS3DH7E4Z0=%E9%80%A3%E6%90%BA%E8%A8%AD%E5%AE%9A%E3%81%AE%E5%90%84%E3%82%BB%E3%82%AF%E3%82%B7%E3%83%A7%E3%83%B3 d-general%20settings=d-general-settings default%20postbacks=default-postbacks 01H80XGTBQ4MPGGKSZW0D9GG9H=%E6%B3%A8%E6%84%8F-2 01H80XGTBRT41FGP5107G96TWC=attribution-link-tab attribution-link-parameters=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF 01H80XGTBRPENCTCRK8PPYSCGX=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF attribution-link-parameters::3874dfb8=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF-1 01H80XGTBR8630SEV80K9RD6V9=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF-1 retargeting-settings=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E8%A8%AD%E5%AE%9A 01H80XGTBRT57QMPRENYSS81Z3=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E8%A8%AD%E5%AE%9A clickthrough-attribution=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 01H80XGTBREZTJ6B0Y08JCKN1E=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 viewthrough-attribution-lookback-window=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 01H80XGTBRXC1YYX4FW94NDR2Z=%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%83%AB%E3%83%83%E3%82%AF%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 01H80XGTBRERTJ9XHGDV416T7V=cost-tab 01H80XGTBR54TQ0DNY1JR36GXN=%E6%B3%A8%E6%84%8F-3 enabling-cost-data-by-api=api%E3%81%AB%E3%82%88%E3%82%8B%E3%82%B3%E3%82%B9%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 01H80XGTBRV6BHWS76HWHK933M=api%E3%81%AB%E3%82%88%E3%82%8B%E3%82%B3%E3%82%B9%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E5%8F%96%E5%BE%97%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 cost-data-sync-status=%E3%82%B3%E3%82%B9%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%90%8C%E6%9C%9F%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9 01H80XGTBRPWREFYFXA0A6VD47=%E3%82%B3%E3%82%B9%E3%83%88%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%90%8C%E6%9C%9F%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9 01H80XGTBRJ1AKX2Q7WPXFVA49=ad-revenue-tab enable-ad-revenue-attribution=%E5%BA%83%E5%91%8A%E5%8F%8E%E7%9B%8A%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 01H80XGTBRHE9PPRA9X46M4TGZ=%E5%BA%83%E5%91%8A%E5%8F%8E%E7%9B%8A%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 ad-revenue-api-status-messages=%E5%BA%83%E5%91%8A%E5%8F%8E%E7%9B%8Aapi%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 01H80XGTBRNT4K4ZNPKVV25ESJ=%E5%BA%83%E5%91%8A%E5%8F%8E%E7%9B%8Aapi%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8 01H80XGTBRGXS97JMG45QR4BEQ=permissions-tab ad-network-permissions=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 01H80XGTBRS9BTT2F8F95BCE9Z=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E6%A8%A9%E9%99%90 h_01HGFD78GRX9P2G58W21QZN4X7=%E6%B3%A8%E6%84%8F-4 agency-permissions=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 01H80XGTBRTVP407AAA77N090E=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 h_01KC9MDDRPTB05PV6NCGZVFRMJ=%E9%87%8D%E8%A6%81-1 test-the-integration=%E9%80%A3%E6%90%BA%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 01H80XGTBSEWPHCPQF29XD6Y4W=%E9%80%A3%E6%90%BA%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 01H80XGTBSTHG2FC2M31F83RGK=%E6%B3%A8%E6%84%8F-5 01H80XGTBS4P06757QXHDKYAHT=test-the-attribution-link-for-nonsrns 01H80XGTBS2K9SPQ1MTAV7GP2H=test-the-srn-integration 01H80XGTBSTBV4RC3V279WNNB1=test-the-raw-data 01H80XGTBSN0VAX76XW9Y77T04=%E9%87%8D%E8%A6%81-2" />
