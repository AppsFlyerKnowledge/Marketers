---
title: Apple Ads ｜ 連携設定
metadata:
  keywords:
    - cost
    - Advertisers
    - apple search ads
    - asa
    - apple ads
    - apple search advanced
    - apple search ads campaign group
    - apple keywords
    - apple searchads
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2016-08-31T09:04:38Z'
  edited_at: '2026-11-10T19:12:42Z'
  id: 213747963
  locale: ja
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ja/articles/213747963
---
> **At a glance:** Apple Adsは、AppsFlyerのセルフレポーティングネットワーク（SRN）パートナーです。キーワードを通じて、ユーザーがApp Storeでアプリを見つけられるようにします。

<Image align="center" alt="medium_originaljpeg_apple_ads_logo_blk_highres_720 (1) (1).jpg" src="https://files.readme.io/f89d1a5ec1a1de2ec2dfdec7465465fc2be73e0cf41ddd6be8b2e3f62de3c9e8-47598828154001.jpg" width="719px" />

App Storeの検索語句に対して広告が表示されるかどうかは、アプリの関連性によって決まります。広告に対するユーザーの反応は、その関連性を示すシグナルになります。 Apple Adsは、この反応を基に、表示頻度を高める広告を判断します。

<div id="set-up-apple-ads-integration" />

> 📘 **Note**
>
> * AppsFlyerは、Apple Adsのクリックに基づくモバイルアトリビューション、ユーザーのリターゲティング、およびAPI経由のコストデータ取得（ROI360の契約が必要）に対応しています。
> * 2025年3月27日からは、Apple Adsのインプレッションに基づくモバイルアトリビューションにも対応しています。
> * 2026年9月1日以降、Apple Adsは、iOSのすべてのアトリビューション申告情報に正確なタイムスタンプを追加します。

## Apple Ads連携の設定

<Accordion title="はじめに">

**前提条件**

* 最新バージョンのAppsFlyer iOS SDKが実装されていること

**AppsFlyerでApple Adsを設定する手順：**

設定は<strong>［有効な連携］</strong>ページで行います。新しいパートナーを探す場合は、先に<Anchor target="_blank" href="/marketers/ja/docs/partner-integrations">Partner Marketplace</Anchor>に移動してください。以下の説明に従って、該当する各タブで設定を完了します。

> 📘 **Note**
>
> 連携を設定する前に、パートナーに連絡してアカウントを開設してください。

</Accordion>

<Accordion title="［連携］タブ">

SRNであるApple Adsは、APIを介してAppsFlyerと連携します。そのため、ポストバックの設定項目はありません。アトリビューションの目的に応じて、以下の各セクションを設定します。

<table><thead><tr><th>セクション </th><th>詳細</th></tr></thead><tbody><tr><td>連携の有効化</td><td><p><strong>新しい連携を設定する手順：</strong></p><ol><li>AppsFlyerで、<strong>［連携］ &gt; ［パートナー連携］ &gt; ［Marketplace］</strong>タブに移動します。</li><li>対象のアプリを選択します。 </li><li>パートナーを検索し、<strong>［連携する］</strong>を選択します。</li><li> <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>トグルをオンにします。パートナーを利用している間は、オンのままにしてください。</li><li>以下の説明に従って、該当する各タブで設定を完了します。</li></ol><p><strong>既存の連携を編集する手順：</strong></p><p>AppsFlyerで、<strong>［連携］ &gt; ［パートナー連携］ &gt; ［有効な連携］</strong>タブに移動し、パートナーを検索して設定を変更します。</p></td></tr><tr><td>インストールのクリックスルーアトリビューション</td><td><ol><li><p><strong>インストールのクリックスルールックバック期間を設定</strong><br/>広告のクリックからインストールまでに許容される最長期間を設定します。これにより、ルックバック期間内のインストール（初回起動）をApple Adsにアトリビューションできます。</p><ul><li> <strong>設定範囲：</strong>1～30日</li><li> <strong>デフォルト：</strong>30日</li></ul><p>詳しくは、<a href="./set-up-lookback-windows" target="_blank">「ルックバック期間について」</a>をご覧ください。</p></li></ol><ol><li> <strong>事前登録（予約注文）キャンペーンの計測</strong><br/>iOSアプリの事前登録キャンペーンを実施する場合は、そのキャンペーンのルックバック期間を設定します。 <br/>このスライダーで、インストールを事前登録キャンペーンにアトリビューションするためのルックバック期間を指定します。<br/>事前登録のルックバック期間を設定すると、事前登録（予約注文）されたアプリのリリース時に発生するインストールを、元の広告接触にアトリビューションできます。 <ul><li> <strong>設定範囲：</strong>1～90日</li><li> <strong>デフォルト：</strong>90日</li></ul></li></ol></td></tr><tr><td>インストールのビュースルーアトリビューション</td><td><ol><li><p><span><strong>インストールのビュースルールックバック期間を設定</strong></span><br/>広告の閲覧からインストールまでに許容される最長期間を設定します。 AppsFlyerは、この期間内のインストール（初回起動）をApple Adsにアトリビューションします。<strong>注意：</strong>インストールのビュースルールックバック期間のスライダーは、時間単位でのみ設定できます（上限・デフォルトともに24時間）。 </p><ul><li> <strong>設定範囲：</strong>1～24時間</li><li> <strong>デフォルト：</strong>24時間</li></ul><p>詳しくは、<a href="./set-up-lookback-windows" target="_blank">「ルックバック期間について」</a>をご覧ください。</p></li><li> <strong>事前登録（予約注文）キャンペーンの計測</strong><br/>iOSアプリの事前登録キャンペーンを実施する場合は、そのキャンペーンのルックバック期間を設定します。<br/>このスライダーで、インストールを事前登録キャンペーンにアトリビューションするためのルックバック期間を指定します。<br/>事前登録のルックバック期間を設定すると、事前登録（予約注文）されたアプリのリリース時に発生するインストールを、元の広告接触にアトリビューションできます。<ul><li> <strong>設定範囲：</strong>1～61日</li><li> <strong>デフォルト：</strong>61日</li></ul></li></ol></td></tr><tr><td rowspan="2">再インストール </td><td><p><strong>再インストール計測</strong></p><p><strong>［再インストール計測］</strong>がオンの場合、AppsFlyerは再インストールをApple Adsにアトリビューションできます。</p><p>再インストールのルックバック期間には、インストールのアトリビューション設定が適用されます。</p><p>初回インストール時に設定された<a href="./set-up-re-attribution-window" target="_blank">リアトリビューション期間</a>内であれば、そのインストールは再インストールとしてApple Adsにアトリビューションされます。</p><p>この再インストールは、オーバービューダッシュボードのリターゲティング表示で確認できます。</p><p>ローデータの<strong>Store reinstall</strong>フィールドにはtrueが設定されます。 </p><p>現在、Apple Adsのリターゲティングはリエンゲージメントに対応していません。</p></td></tr><tr><td><p><strong>休眠期間</strong></p><p>リターゲティングキャンペーンの効果を調整するため、ユーザーの<a href="./set-retargeting-inactivity-window" target="_blank">最短休眠期間</a>を日数で設定します。 </p></td></tr><tr><td>ポストバック</td><td>現在、Apple Ads連携はポストバックに対応していません。  </td></tr></tbody></table>

</Accordion>

<Accordion title="［コスト］タブ">

コスト連携では、以下の集計データを取得できます。

* キャンペーン、広告セット、地域・国、キーワード別のコストデータ。対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧</Anchor>をご覧ください。  
  **注意：** コストデータの取得にはROI360の契約が必要です。
* クリック数、インプレッション数、および付加情報（キーワード、キャンペーン名、広告セット）のデータ。

<div id="agency-actions" />

<div id="advertiser-actions" />

<div id="configuration-steps-checklist" />

<div id="configuring-agencies-and-marketing-partners" />

<div id="agency-vs-marketing-partner" />

<div id="set-up-agencies-and-apple-ads-marketing-partners" />

> 📘 **Note**
>
> * 複数のApple Adsアカウントを利用できます。同じアプリのキャンペーンを異なるApple Adsアカウントで実施している場合も、すべてのアカウントからデータを取得できます。
> * 同じApple Adsアカウントの複数のユーザーが、それぞれ自分のApple Adsコスト連携を接続できます。 AppsFlyerは、各コスト連携を個別に管理します。同じAppleアカウントの別のユーザーが新しいコスト連携を作成しても、お客様の既存の接続は上書きされず、そのまま維持されます。各コスト連携は、ログインしたユーザーのApple Ads権限に基づいてコストデータを取得します。
> * Apple AdsのレポートAPIはキャンペーングループ単位のコストデータに対応していないため、AppsFlyerでもキャンペーングループのデータは確認できません。
> * Appleでサインインするには、Apple Adsの<strong>Campaign Group Manage（キャンペーングループ管理）</strong>権限が必要です。Account Read Only（アカウントの読み取り専用）またはAccount Read and Write（アカウントの読み取りと書き込み）のいずれかを付与してください。
> * Appleでサインインする際、Apple Adsのキャンペーングループの承認は累積されません。新しいアプリを連携すると、以前のアプリで選択したキャンペーングループの承認は、再度選択しない限り取り消されます。
> * Appleでサインインする際は、フェデレーションログインは利用できません。

**コスト、クリック数、インプレッション数、付加情報のデータ取得を有効にする手順：**

* <Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">こちらの連携手順</Anchor>に従って設定します。

コスト（および広告収益）の連携ステータスダッシュボード、または各アドネットワークのダッシュボードで、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiのステータス">コストAPIのステータス</Anchor>と、対応するコストデータをAppsFlyerが最後に取得できた日時を確認します。

</Accordion>

<Accordion title="［権限］タブ">

<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">アドネットワークと代理店の権限を設定します。</Anchor>

</Accordion>

## 代理店およびApple Adsマーケティングパートナーの設定

<Accordion title="基本方針">

**Apple Adsのマーケティングパートナーと代理店の違い**

広告主と代理店は、Apple Adsマーケティングパートナーを利用して、Apple Adsのキャンペーンをレポートし、最適化できます。

代理店とマーケティングパートナーの違いを、以下の表に示します。

#### 代理店とマーケティングパートナーの比較

|  | 代理店 | マーケティングパートナー |
| --- | --- | --- |
| AppsFlyerからのポストバック送信 | いいえ | はい |
| 技術面の役割 | 広告主に代わってキャンペーンを運用 | キャンペーンの最適化に役立つ付加価値のある技術ソリューションを提供 |

#### 代理店とマーケティングパートナーの設定

以下のチェックリストで、設定に必要なすべての手順を完了しているか確認してください。詳しい手順は、その後の各パートナー種別のセクションで説明します。

#### 設定手順のチェックリスト

| 設定者 | 代理店との連携 | マーケティングパートナーとの連携 |
| --- | --- | --- |
| 広告主 | <ol><li>AppsFlyerのApple Ads連携タブで、<strong>［パートナーを有効化］</strong>をオンにします。</li><li>代理店を選択し、［代理店権限］タブで<strong>［代理店の権限］</strong>をオンにします。</li></ol> | <ol><li>Apple Ads連携タブで、<strong>［パートナーを有効化］</strong>をオンにします。</li><li>Apple Adsの管理画面で、マーケティングパートナーの**キャンペーングループID**を取得します。</li><li>マーケティングパートナーの連携タブで、次を設定します。<ol><li><strong>［パートナーを有効化］</strong>をオンにします。</li><li>キャンペーングループを設定します。</li><li>アプリ内イベントのポストバックを設定します。</li></ol></li></ol> |
| 代理店 | Apple Ads連携タブで、**Apple Adsのキャンペーングループ**を設定します。 | <ol><li>Apple Ads連携タブで、<strong>［パートナーを有効化］</strong>をオンにします。</li><li>Apple Adsの管理画面で、マーケティングパートナーの**キャンペーングループID**を取得します。</li><li>マーケティングパートナーの連携タブで、次を設定します。<ol><li><strong>［パートナーを有効化］</strong>をオンにします。</li><li>キャンペーングループを設定します。</li><li>アプリ内イベントのポストバックを設定します。</li></ol></li></ol> |

</Accordion>

<Accordion title="マーケティングパートナーの設定">

**マーケティングパートナーを設定する手順：**

1. 必要に応じて、**Apple Adsとの連携を有効にします。**
   1. AppsFlyerで、**［設定］** > **［有効な連携済みパートナー］** > <strong>［Apple Ads］</strong>に移動します。
   2. <strong>［パートナーを有効化］</strong>をオンにします。
   3. <strong>［保存］</strong>をクリックします。
2. **Apple Adsの管理画面**で、マーケティングパートナーに対応するApple AdsのキャンペーングループIDを取得します。 IDの確認場所は、以下のスクリーンショットを参考にしてください。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **AppsFlyerでApple Adsマーケティングパートナーを設定します。**
   1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
   2. **Apple Ads***マーケティングパートナーを検索します。*  
      マーケティングパートナーの一覧が表示されます。
   3. マーケティングパートナーを選択します。
   4. <strong>［パートナーを有効化］</strong>をオンにします。
   5. パートナーの<strong>［Apple Ads Campaign Group ID］</strong>欄に、先ほど取得したキャンペーングループIDを入力します。数字のみを入力してください。
   6. <strong>［保存］</strong>をクリックします。
4. ［任意］アプリ内イベントのポストバックを設定します。
   1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
   2. <strong>［イベントを追加］</strong>をクリックし、SDKイベントを一覧に追加します。
   3. 以下の項目を設定します。
      1. **SDKイベント名**：アプリに実装されたSDKまたはサーバー間（S2S）イベントから、AppsFlyerが受信したイベント名です。**ヒント：** 目的のイベントが一覧に表示されない場合は、非オーガニックインストールのデバイスでそのイベントを発生させ、再度確認してください。
      2. **収益の送信：** 「イベント値・収益なし」「イベント値のみ（収益なし）」「イベント値と収益」のいずれかを選択します。
5. **［連携を保存］をクリック**します。

</Accordion>

<Accordion title="代理店の設定">

広告主は、代理店にApple Adsのキャンペーン運用を委任できます。このセクションの説明に従って、広告主と代理店の両方がAppsFlyerで設定を行います。

**前提条件**

AppsFlyerで代理店を設定する前に、代理店と広告主の双方がApple Adsで以下を実施する必要があります。

* **代理店：**
  1. 代理店アカウント内に、個別のキャンペーングループを作成します。
  2. 広告主をCampaign Group Manager（キャンペーングループ管理者）として、またはLink Accounts（アカウントのリンク）のロールで招待し、App Store Connectアカウントを接続します。
* **広告主：** アカウント連携の招待を受け取ったら、キャンペーングループを自社のApp Store Connectアカウントにリンクします。

詳しくは、Apple Adsの<Anchor target="_blank" href="https://searchads.apple.com/help/get-started/0012-link-app-store-connect-accounts">クライアントのApp Store Connectアカウントを代理店アカウントにリンクする方法</Anchor>をご覧ください。

**Apple Adsのキャンペーングループ**

* 代理店のキャンペーンと広告主のキャンペーンは、Apple Adsで別々のIDを持つキャンペーングループに分ける必要があります。
* グループ名に特殊文字やスペースを使用しないでください。
* Appleでサインインする際、Apple Adsのキャンペーングループの承認は累積されません。新しいアプリを連携すると、以前のアプリで選択したキャンペーングループの承認は、再度選択しない限り取り消されます。 <strong>Limited Access（アクセス制限）</strong>と、該当する各キャンペーングループ（広告主のために接続するアプリに関連するグループ）を選択する必要があります。

#### **広告主の操作**

**前提条件**：

<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#代理店の権限">代理店に権限を付与</Anchor>してください。

**Apple Adsのアトリビューションを有効にするため、広告主は次の操作を行います。**

1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
2. <strong>［Apple Ads］</strong>を選択します。
3. <strong>［連携］</strong>タブに移動し、<strong>［パートナーを有効化］</strong>をオンにします。
4. ［任意］リアトリビューション期間内にアプリを再インストールしたユーザーを計測する場合は、<strong>［再インストール計測］</strong>をオンにします。
5. <strong>［保存］</strong>をクリックします。

#### **代理店の操作**

1. **Apple Adsの管理画面**で、自社のキャンペーングループIDを取得します。 IDの確認場所は、以下のスクリーンショットを参考にしてください。数字の部分のみを取得します。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
2. AppsFlyerでアプリを選択します。
3. サイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
4. <strong>［Apple Ads］</strong>を選択します。
5. <strong>［Apple Ads Campaign ID］</strong>に、先ほど取得したキャンペーングループIDを入力します。注意：数字のみを入力してください。
6. <strong>［保存］</strong>をクリックします。

> 📘 **Note**
>
> 代理店がApple Adsマーケティングパートナーを利用する場合は、Apple Adsとマーケティングパートナーの両方の設定ページに、同じキャンペーングループIDを設定する必要があります。

<div id="cost-clicks-and-impressions-data" />

### コスト、クリック数、インプレッション数のデータ

コストAPIを有効にすると、AppsFlyerはApple AdsからAPI経由でコスト、クリック数、インプレッション数のデータを取得します。 対応するディメンション、指標、機能の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">アドネットワークのコスト連携一覧</Anchor>をご覧ください。 **注意**：コストデータの取得にはROI360の契約が必要です。 ROI360を契約していない場合は、クリック数とインプレッション数のみ取得できます。

**コストAPIを有効にする手順**：

* <Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">こちらの連携手順</Anchor>に従って設定します。 Apple Adsへのログインを求められたら、<strong>Select permissions（権限の選択）</strong>で、必ず次のいずれかを選択してください。
  * **Account Read and Write（アカウントの読み取りと書き込み）**
  * **Account Read Only（アカウントの読み取り専用）**  
    **注意**：Limited Access（アクセス制限）と特定のキャンペーングループを選択すると、データエラーが発生する場合があります。

コスト（および広告収益）の連携ステータスダッシュボード、または各アドネットワークのダッシュボードで、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data#広告費apiのステータス">コストAPIのステータス</Anchor>と、対応するコストデータをAppsFlyerが最後に取得できた日時を確認します。

<div id="before-september-1-2026" />

<div id="after-september-1-2026" />

<div id="additional-information" />

<div id="skan-and-aak-interoperability" />

<div id="skadnetwork-and-adattributionkit-integration" />

> 📘 **Note**
>
> SKANポストバックにはキャンペーン単位のデータが含まれないため、SKAdNetwork（SKAN）ダッシュボードおよびSKAN Pull APIでは、Apple Adsのコストデータを確認できません。ただし、SKANインストールデータと、従来のApple Ads連携で取得したコスト情報を組み合わせたSSOTレポートでは確認できます。

</Accordion>

<Accordion title="代理店とマーケティングパートナーの無効化">

**代理店またはマーケティングパートナー経由のApple Adsインストールについて、アトリビューションの記録を停止する手順：**

1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［有効な連携］</strong>を選択します。
2. 対象の代理店またはマーケティングパートナーを選択します。
3. **［Apple Ads Campaign Group ID］欄**の内容を削除します。
4. **［連携を保存］をクリックします。**

</Accordion>

## 追加情報

<Accordion title="Apple Adsのアトリビューション">

Apple AdsはSKAdNetworkとは独立して動作し、ATT（App Tracking Transparency）への同意の有無にかかわらず、ユーザーを確定的にアトリビューションします。このため、Apple Adsにアトリビューションされたユーザーには、AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">LTVアトリビューションモデル</Anchor>が提供するすべての機能と計測を利用できます。

Apple AdsのアトリビューションはIDFAに依存せず、デバイスから取得したトークンを使用します（確定的なアトリビューション）。

#### 2026年9月1日以降

ATTの状態にかかわらず、クリック日時とインプレッション日時を取得できます。ルックバック期間は広告主が設定し、AppsFlyerはその広告接触にラストタッチのアトリビューションルールを適用します。

#### 2026年9月1日より前

クリック・インプレッション日時の取得可否とルックバック期間は、ATTへの同意の有無によって異なります。

| **ATTへの同意** | **クリック・インプレッション日時の取得** | **クリック・インプレッションのルックバック期間** | **補足** |
| --- | --- | --- | --- |
| はい | はい | 広告主が設定 | AppsFlyerのラストタッチアトリビューションルールを適用 |
| いいえ | いいえ | クリック：30日（Apple Adsが設定）、インプレッション：24時間 | クリック日時もインプレッション日時も提供されません。確定的に識別されたアトリビューション候補を優先 |

</Accordion>

<Accordion title="データの差異">

AppsFlyerとApple Adsではアトリビューションのロジックが異なるため、両プラットフォームの数値に差異が生じます。 SRNである<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#アトリビューション">Apple Ads</Anchor>は、API経由で新規インストールをレポートします。

**Apple AdsからAppsFlyerへのAPI経由のレポート**

* キャンペーンは地域別に集計されます。
* あるキャンペーンのインプレッション数が100件未満の地域については、インプレッション数、タップ数、コストがレポートされません。
* AppsFlyerで地域別にグループ化すると、データを取得できない地域は表示されず、その合計が「N/A」に表示されます。

<div id="retargeting-related-discrepancies" />

### リターゲティングに関する差異

AppsFlyerのリターゲティングアトリビューションにより、広告主はユーザー獲得キャンペーンに加え、リターゲティングキャンペーンも計測・分析できます。

以下の図は、Apple Adsのリターゲティングキャンペーンで差異が生じる仕組みを示しています。リターゲティングの制御設定にかかわらず、差異が生じることがあります。

**リターゲティングがオンの場合**

 <Image align="center" alt="ASA R Enabled2.jpg" src="https://files.readme.io/0d26cc4844aa97adb793a266cb2a51961a1345e71a24eec305fcc16539d86027-31197524086801.jpg" />

**リターゲティングがオフの場合**

 <Image align="center" alt="ASA_R_Disabled.png" src="https://files.readme.io/425a0e1e802482a00230d7ceaebdcaa7f74523fb6feb75d60168f94b56886201-31197514618001.png" />

<div id="20210215" />

<div id="20210307" />

<div id="20210407" />

<div id="20220216" />

<div id="20230207" />

<div id="20260901" />

<div id="target-redownloaders" />

<div id="find-the-best-performing-creative-set" />

<div id="pivot-example" />

<div id="cohort-example" />

<div id="h_01M0YZYCC5S0E3HA296KAA0SDZ" />

<div id="analyze-keyword-cost" />

<div id="compare-the-quality-of-users-based-on-keyword-data" />

<div id="get-keyword-data" />

<div id="missing-conversion-payload-for-gender-and-age-targeted-users" />

<div id="geo-locations" />

<div id="cost-data" />

<div id="conversion-data" />

<div id="time-zone" />

<div id="install-time" />

<div id="winning-click" />

<div id="preregistration-click-and-impression-lookback-window-discrepancy" />

<div id="impression-lookback-window" />

<div id="click-lookback-window" />

<div id="reinstall-a-user-after-installing-the-app-deletes-it-clicks-on-a-search-ad-then-installs-the-app-again" />

<div id="counting-users" />

<div id="limit-ad-tracking-lat-and-att" />

<div id="differences-related-to-appsflyer-sdk-versions" />

<div id="before-september-1-2026-1" />

<div id="after-september-1-2026-1" />

<div id="additional-reasons-for-discrepancies" />

### その他の差異の原因

以下の表に、差異が生じる主な原因を示します。

| 差異 | Apple Ads | AppsFlyer |
| --- | --- | --- |
| AppsFlyer SDKのバージョンによる違い | AppsFlyer SDKのバージョンにかかわらず、コンバージョンをカウントします。 | AdsServicesで正しくアトリビューションするには、SDK V6.1.3以降が必要です。 |
| 追跡型広告の制限（LAT）とATT | 常にコンバージョンをカウントします。<br /><br />キャンペーンに年齢・性別の制限がある場合は、LATユーザーが除外されます。<br /><br />18歳未満のAppleユーザーには、常にLATが適用されます。 | LATのコンバージョンはオーガニックにアトリビューションされます。<br /><br />AdServicesが実装され、iOS 14.3以降を使用している場合は、同意していないユーザーも正しくアトリビューションされます。 |
| ユーザーのカウント方法 | ダウンロードに基づいてユーザーをカウント | アプリの初回起動に基づいてユーザーをカウント |
| 再インストール：ユーザーがアプリをインストールした後に削除し、Apple Adsの広告をクリックして、再度インストールした場合 | コンバージョン（インストール）としてカウント | <ul><li>IDFAがある場合：AppsFlyerは再インストールと識別し、UAとしてはカウントしません。ヒント：リターゲティングを有効にすると、再インストールはリターゲティングインストール（リアトリビューション）として記録されます。</li><li>IDFAがない場合：AppsFlyerはIDFVを利用して、再インストールか新規インストールかを判断できます。<ol><li>同じベンダーの別のアプリがデバイスに1つ以上インストールされている場合は、Apple Adsにリアトリビューションされます。</li><li>それ以外の場合（同じベンダーの別のアプリがない場合）は、Apple Adsにインストールがアトリビューションされます。</li></ol></li></ul> |
| クリックルックバック期間 | 30日固定 | クリック日時を含まないAdServicesのレスポンスでは、クリックルックバック期間は30日固定です。 |
| インプレッションのルックバック期間 | 24時間固定 | インプレッション日時を含まないAdServicesのレスポンスでは、インプレッションのルックバック期間は24時間固定です。 |
| 事前登録のクリック・インプレッションのルックバック期間の違い |  | クリック日時またはインプレッション日時を含まないAdServicesのレスポンスでは、それぞれのルックバック期間は固定です。<ul><li>**クリック**：90日</li><li>**インプレッション**：61日</li></ul> |
| アトリビューション先となるクリック | ユーザーが広告に接触してアプリをダウンロードした場合は、常に自社にアトリビューションします。 | 複数のネットワークへの接触を把握し、ラストクリック方式でアトリビューションします。 |
| インストール日時 | アプリのダウンロード日時 | アプリの初回起動日時 |
| タイムゾーン | App Storeの現地タイムゾーン | UTC、またはAppsFlyerで設定したタイムゾーン |
| コンバージョンデータ | Apple Ads経由のインストールであることがAppsFlyerに反映されるまで、5秒以上かかる場合があります。 | 5秒以内にアトリビューションを行い、その時点でConversion data APIがレスポンスを返します。まだデータを受信していない場合は、オーガニックとしてレスポンスを返します。 |
| コストデータ | すべてのキーワードのコストをレポート | コホートダッシュボードおよびコホートAPIでは、大文字を含むキーワードのコストデータはレポートされません。 |
| 地域情報 | Apple Adsでは、国や地域に基づいてユーザーをターゲティングできます。 Apple Adsが対応している[**国**](https://searchads.apple.com/storefronts/)は限られています。 | AppsFlyerはIPアドレスに基づいてユーザーの正確な地域を特定するため、Apple Adsでは利用できない地域もレポートします。<br /><br />ヒント：ユーザーがApp Storeの対象国に実際に滞在してインストールした場合は、AppsFlyerとApple Adsの地域データは一致します。 |
| 年齢・性別でターゲティングされたユーザーのコンバージョン情報の欠落（2026年9月1日以降） | Appleがこのユーザー群のアトリビューション申告情報を提供していなくても、Apple Adsのレポートではコンバージョンがカウントされる場合があります。 | 年齢・性別でターゲティングした広告グループでは、アトリビューションのレスポンスがfalseになるため、AppsFlyerではこれらのユーザーはApple Adsにアトリビューションされません。このため、対象の広告グループでは、Apple Adsのコンバージョン数がAppsFlyerより多くなる場合があります。 |

</Accordion>

<Accordion title="活用のヒント">

Apple Adsを利用すると、iOSアプリのあらゆる媒体でのユーザー獲得施策に役立つ、貴重なマーケティングデータを収集できます。

Apple Adsを最大限に活用するためのヒントを紹介します。

| ヒント | 詳細 |
| --- | --- |
| キーワードデータの取得 | Apple AdsはキーワードデータをAppsFlyerに共有します。キーワードデータは、ローデータのほか、ピボット、リテンション、コホートなどの分析ツールでも確認できます。<br /><br />**注意：**<ul><li>キーワードデータの取得に8～12時間の遅延が生じたり、キーワードの語句がなくIDのみ提供されたりする場合があります。</li><li>キーワードデータを取得するには、［コスト］トグルをオンにする必要があります。キーワードデータは[コスト連携](/docs/apple-ads-integration-setup#cost-tab)の一部として提供され、ROI360の契約は不要です。</li></ul>AppsFlyerにキーワードデータが表示されない場合は、以下の原因が考えられます。<ul><li>**プランの種類：** Apple Adsは、Apple Adsの[Advanced](https://searchads.apple.com/advanced/)プランを利用する広告主にキーワードデータを共有します。</li><li>**キャンペーンの種類：** Apple Adsでは、キャンペーンのキーワードのマッチタイプを設定できます。マッチタイプごとに、次のキーワードが共有されます。<ul><li>**完全一致**：ユーザーが実際に検索したキーワード。</li><li>**部分一致**：Appleが検索とのマッチングに使用したキーワード。ユーザーが実際に検索した語句に類似するキーワードです。</li><li>**検索マッチ**：Appleはこれらのキーワードを広告主に共有**しません**。</li></ul></li></ul>キーワードデータを漏れなく取得するには、検索キャンペーンで**完全一致または部分一致のみを使用**してください。 |
| キーワードデータに基づくユーザーの質の比較 | 同じコストのキーワードでも、獲得できるユーザーの質は異なる場合があります。リテンションまたは<Anchor target="_blank" href="/marketers/ja/docs/pivot-table-user-metrics">ピボット</Anchor>レポートで、ROIを最大化できるキーワードを特定してください。 |
| キーワードのコスト分析 | Apple Adsのキーワードキャンペーンが[完全一致または部分一致](/docs/apple-ads-integration-setup#get-keyword-data)に設定されている場合、AppsFlyerでキーワードの集計コストデータを確認できます。キーワードのコストデータには、以下の特徴があります。<ul><li>2019年10月13日以降の過去データを利用できます。</li><li>ディメンション：<ul><li>日付</li><li>キャンペーン</li><li>広告セット</li></ul></li><li>分析ツール：<ul><li><Anchor target="_blank" href="/marketers/ja/docs/cohort-and-retention-dashboard">コホート</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/pivot-table-user-metrics">ピボット</Anchor></li><li><Anchor target="_blank" href="/marketers/ja/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor></li></ul></li></ul>**制限事項**<ul><li>コストデータのクエリを絞り込んだりグループ化したりする際は、上記のディメンションのみを使用してください。たとえば、地域での絞り込みやグループ化は行わないでください。</li></ul>**例**<br /><br />**コホートの例**<br /><br />コストとROIを確認するためのコホートの設定例を、以下に示します。<br /><br />**コホートの設定**<br /><br /><Image alt="CohortRequest.png" src="https://files.readme.io/73004ab25cfff029786ec4601e22a0ac4b02a146141787b51bda1a02d5412330-31197524095377.png" width="327px" /><br /><br />**コホートの結果テーブル**<br /><br />以下の表には、総コストとコホートROIが表示されています。<br /><br /><Image alt="CohortTable.png" src="https://files.readme.io/ebceedb82207bdbc7f58daafc0557630ac35a73a11b14d207a7283b93294073d-31197514633233.png" width="429px" /><br /><br />**ピボットの例**<br /><br />**ピボットの設定**<br /><br /><Image alt="Pivot_define.png" src="https://files.readme.io/29ad177a5ef681f8358968092005d8ba871f3dd06661a8dea6d186318c08a476-31197524107153.png" width="413px" /><br /><br />**ピボットの結果テーブル**<br /><br /><Image alt="Pivot.png" src="https://files.readme.io/ef9766de2059d0608e8ae6dc063053f2926ffa296e7eca2e13a1bc4171921d2c-31197524111505.png" width="439px" /> |
| 最も成果の高いクリエイティブセットの特定 | ![creative_sets.png](https://files.readme.io/ef8e38d67121283742dcbd1faef11d94a8ea1c612dc258611e72cbf826d7ef8f-31197524112785.png)<br /><br />複数のクリエイティブセットに対する見込みユーザーの反応をテストすることをおすすめします。成果の高いクリエイティブセットは、コンバージョン率も高くなります。また、エンゲージメントの高いユーザーのコンバージョンにつながります。<br /><br />見込みユーザーはすべてApp Storeのアプリページにアクセスするため、この効果はApple Ads経由だけでなく、すべてのiOSの見込みユーザーに及びます。 Apple Ads経由のインストールでは、AppsFlyerは<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">ローデータ</Anchor>の**Ad ID**パラメータにクリエイティブセットIDを表示するため、セットごとのパフォーマンスを比較できます。 |
| 再ダウンロードユーザーのターゲティング | 過去にアプリを利用していたユーザーは、Apple Adsでターゲティングする有望なオーディエンスです。<br /><br />アプリをアンインストールした後、Apple Adsのリターゲティングキャンペーンによって再度インストールしたユーザーを、Apple Adsでは再ダウンロードユーザーと呼びます。この再インストールが<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション期間</Anchor>内に行われる場合、AppsFlyerではリアトリビューションと呼びます。それ以外の場合は、すべて新規インストールとして扱われます。<br /><br />![ASACGroupID.png](https://files.readme.io/ebdc380f2abc3e9a3b134cd258d90ae32f75b3ee4d9eadde39adbc728daae523-31197514645265.png) |

</Accordion>

<Accordion title="Apple Adsの変更履歴">

| 適用日 | 更新・変更内容 |
| --- | --- |
| 2026-09-01 | 2026年9月1日以降：<ul><li>AppleのAdServices APIは、ATTの状態にかかわらず、iOSのすべてのアトリビューション申告情報に広告接触のタイムスタンプを追加します。 AppsFlyerは、このタイムスタンプを使って、広告主が設定したルックバック期間とラストタッチのアトリビューションルールを適用します。</li><li>年齢・性別でターゲティングする広告グループでは、Appleはアトリビューションのレスポンスとしてfalseを返します。このため、対象のユーザー群にはSRN計測を適用できません。</li></ul>詳細は、AppleのAdServices開発者ドキュメントをご覧ください。 |
| 2023-02-07 | 付加情報として取得するアトリビューションパラメータ`Campaign name`、`Adset name`、`Keywords`は、契約プランにかかわらず、［コスト］タブを有効にした場合にのみ利用できます。  <br />**ダッシュボードやローデータレポートにキャンペーン名、広告セット名、キーワードを表示するには、［コスト］タブを有効にする必要があります。** |
| 2022-02-16 | コストAPI経由でキーワードを取得できます。 Apple Adsの連携ページでAPIを有効にする必要があります。注意：このAPIは、契約プランにかかわらずすべての広告主が利用できます。 |
| 2021-04-07 | Apple Ads連携：Apple AdsはSKAdNetworkとは独立して動作し、ユーザーを確定的にアトリビューションします。このため、Apple Adsにアトリビューションされたユーザーには、AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">LTVアトリビューションモデル</Anchor>が提供するすべての機能と計測を利用できます。 |
| 2021-03-07 | Apple AdsはCampaign Management API V4.0を順次導入しています。このAPIは、コストやその他のキャンペーン関連データを扱います。アトリビューションへの影響はありません。 AppsFlyerでは、この更新版APIへの対応を進めています。お客様側での対応は不要です。 |
| 2021-02-15 | この日以降、Apple Adsの[コストAPI](/docs/apple-ads-integration-setup#cost-tab)を有効にすると、キャンペーン名と広告セット名のフィールドに値を取得できます。このAPIは、契約プランにかかわらずすべての広告主が利用できます。 |

Apple Adsの更新・変更

</Accordion>

<Accordion title="Apple Adsのキャンペーンパラメータの取得可否">

以下の表に、ローデータレポートやダッシュボードで取得できるアトリビューションパラメータを示します。

| ローデータレポートのパラメータ | 取得可否 |
| --- | --- |
| キャンペーン名 | このパラメータを取得するには、Apple Ads連携ページで[コストAPI](/docs/apple-ads-integration-setup#cost-tab)を有効にする必要があります。このAPIは、契約プランにかかわらずすべての広告主が利用できます。 |
| キャンペーンID | 常に取得可能 |
| 広告セット名 | このパラメータを取得するには、Apple Ads連携ページで[コストAPI](/docs/apple-ads-integration-setup#cost-tab)を有効にする必要があります。このAPIは、契約プランにかかわらずすべての広告主が利用できます。 |
| 広告セットID | 常に取得可能 |
| 広告 | 現在は取得不可 |
| 広告ID | このパラメータは、次の両方の条件を満たす場合にのみ取得できます。<ul><li>ユーザーがiOS 15.2以降を使用していること</li><li>広告で以下を使用していること：</li></ul>次のいずれかの広告枠に紐づくキャンペーンの<Anchor target="_blank" href="https://developer.apple.com/app-store/product-page/">カスタムプロダクトページ</Anchor>：<ul><li>`Todayタブ`</li><li>`検索結果`</li></ul> |
| キーワード | このパラメータを取得するには、Apple Ads連携ページで[コストAPI](/docs/apple-ads-integration-setup#cost-tab)を有効にする必要があります。このAPIは、契約プランにかかわらずすべての広告主が利用できます。 |
| キーワードID | このパラメータはローデータレポートで取得できます。ただし、Data Locker、Push API、データエクスポートでは、明示的に選択する必要があります。 Pull APIの場合は、`keyword_id`を<Anchor target="_blank" href="/marketers/ja/docs/pull-api-raw-data#additional-fields">Pull API呼び出し</Anchor>の`&additional_fields`パラメータに追加します。 |
| キーワードのマッチタイプ | 現在は取得不可 |

</Accordion>

<Accordion title="高プライバシー一括設定（AAP）の影響">

iOS 14以降では、[ATTrackingManager](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/)（ATT）がIDFAの取得可否を制御し、Apple AdsがApple Ads経由のインストールのユーザーレベルのアトリビューションデータを制御します。このため、Apple Ads経由のインストールのユーザーレベルデータの取得可否は、<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）</Anchor>の影響を受けません。

#### 2026年9月1日以降

| **ATTへの同意** | **クリック・インプレッション日時の取得** | **クリック・インプレッションのルックバック期間** | **補足** | **データの取得可否** | **IDFAの取得** |
| --- | --- | --- | --- | --- | --- |
| 同意したユーザーと同意していないユーザー | はい | 広告主が設定 | AppsFlyerのラストタッチアトリビューションルールを適用 | ユーザーレベルのアトリビューションデータ | 同意したユーザーは取得可能、同意していないユーザーは取得不可 |

#### 2026年9月1日より前

クリック・インプレッション日時、ルックバック期間、データの取得可否は、ATTへの同意の有無によって異なっていました。

| **ATTへの同意** | **クリック・インプレッション日時の取得** | **クリック・インプレッションのルックバック期間** | **補足** | **データの取得可否** | **IDFAの取得** |
| --- | --- | --- | --- | --- | --- |
| 同意したユーザー | はい | 広告主が設定 | AppsFlyerのラストタッチアトリビューションルールを適用 | ユーザーレベルのアトリビューションデータ | はい |
| 同意していないユーザー | いいえ | クリック：30日（Apple Adsが設定）、インプレッション：24時間 | 確定的に識別されたアトリビューション候補を優先。 | クリック・インプレッション日時を含まない、ユーザーレベルのアトリビューションデータ。 | いいえ |

</Accordion>

<div id="see-also" />

#### 関連情報

* <Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）の仕組み</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows">ルックバック期間について</Anchor>