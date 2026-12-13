---
title: Google AdsとのSKAN連携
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
  created_at: '2021-06-28T19:34:39Z'
  edited_at: '2026-11-12T11:58:58Z'
  id: 4403215779857
  locale: ja
  section: SKAN interoperation
  section_id: 6552115163153
  url: https://support.appsflyer.com/hc/ja/articles/4403215779857
---
> **概要：** GoogleがiOSアプリのSKAdNetwork（SKAN）ポストバックの内容をAppsFlyerに共有できるようにします。

<div id="get-skan-postback-data-from-google-ads" />

## Google AdsからのSKANポストバックデータの取得

複数のアドネットワークパートナーを利用している場合は、AppsFlyerでSKAN連携を設定することをおすすめします。これにより、すべてのアドネットワークパートナーのSKANパフォーマンス指標を、コストなどの指標と組み合わせてAppsFlyer上で確認できます。

**Google AdsとのSKAN連携で利用できるレポート**

* Google Adsは、iOSアプリキャンペーンについて受信したiOSのSKANポストバックを集計し、AppsFlyerに共有します。これらのポストバックには、ディスプレイ、YouTube、検索など、複数のチャネルからのインストールが含まれます。
* AppsFlyerはポストバックをデコードし、SKANダッシュボードと各種レポート（ポストバックのローデータレポートを含む）を更新します。
* <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#ios-145-srn-attribution">iOS 14.5がSRNのレポートに与える影響</Anchor>

**考慮事項**：

GoogleはiOSポストバックを受信すると、広告配信シグナルを使って最終クリック日時を特定します。一方、AppsFlyerではこのクリック日時をインストール日時として扱います。このため、AppsFlyerとGoogleのダッシュボードに差異が生じることがあります。

Googleは独自の方法でクリックをレポートし、過去のデータを日次で更新します。そのため、AppsFlyerは過去45日分のデータを取得し、インストールを実際のインストール日より前の最終クリック日に計上します。  たとえば、7月1日のクリックは、8月15日までAppsFlyerに報告される可能性があります。 AppsFlyerでは、このインストールをGoogleから報告されたクリック日に計上します。これにより、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#reporting-options">レポート</Anchor>には次の影響があります。

* 集計レポートとダッシュボードでは、過去のデータが更新されます。
* <Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports">ローデータレポート</Anchor>では、過去のデータは更新されません。 Data Lockerのデータは、GoogleからAppsFlyerにデータが提供された日（データ到着日）ごとのフォルダに格納されます。

<div id="set-up-interoperation" />

## 連携の設定

Google Adsとの連携を設定するには、以下の各タブに記載された手順を実施してください。

<Accordion title="ポストバックの設定">

**ポストバックの送信を設定する手順：**

| 手順 | 項目 | 詳細 |
| --- | --- | --- |
| 1 | SKAN設定の確認 | AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKANソリューション</Anchor>が設定済みで、有効になっていることを確認します。これにより、AppsFlyer SDKがSKAN APIを呼び出して、コンバージョン値を設定できるようになります。<br /><br />**SKAN設定を確認する手順**：<ol><li>AppsFlyerで、**［設定］** > <strong>［SKAN Conversion Studio］</strong>に移動します。</li><li>オプション（⋮）をクリックし、<strong>［SKAN計測］</strong>がオンになっていることを確認します。<br />![skan-settings.png](https://files.readme.io/5a5b9b8b8a809336055340a14e49dacc16c5c0e95cda62c6dfb2ca9a11618d71-27548444964497.png)</li><li>使用する計測モードを選択します。<br />詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>をご覧ください。</li><li>設定したイベント名を、表記を変えずに正確に控えておきます。次の手順で使用します。**注意：** イベント名では大文字と小文字が区別されます。</li></ol> |
| 2 | AppsFlyerでのアプリ内イベントのマッピング | **アプリ内イベントのマッピングを確認・設定する手順**：<ol><li>AppsFlyerで、**［連携］** > <strong>［有効な連携］</strong>に移動します。</li><li><strong>［Google Ads］</strong>を選択します。</li><li><strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>がオンになっていることを確認します。オフの場合は、先に<Anchor target="_blank" href="/marketers/ja/docs/google-ads-adwords-integration-setup-for-advertisers">Google Adsとの連携</Anchor>を完了する必要があります。</li><li><strong>［アプリ内イベントのポストバック］</strong>セクションで、次の設定を行います。<ol><li><strong>［アプリ内イベントのポストバック］</strong>がオフの場合は、オンにします。</li><li>現在選択している計測タイプに関連するイベントをマッピングすることをおすすめします。注意：収益を計測する場合は、af\_skad\_revenueをGoogleの適切な収益イベントにマッピングします。</li></ol></li><li>ページの一番下までスクロールします。</li><li><strong>［連携を保存］</strong>をクリックします。</li></ol> |

</Accordion>

<Accordion title="Google AdsからAppsFlyerへのSKANデータ共有の許可">

AppsFlyerのSKANダッシュボードで、Google AdsにアトリビューションされたSKANインストールを確認するには、Google AdsからAppsFlyerへのSKANデータ共有を許可する必要があります。

**Google AdsからAppsFlyerへのSKANデータ共有を許可する手順：**

1. 以下の手順は、広告主が実施する必要があります。代理店が利用する場合は、代理店と広告主の両方でSKAN計測を有効にする必要があります。
2. AppsFlyerで、**［連携］** > <strong>［有効な連携］</strong>に移動します。
3. <strong>［Google Ads］</strong>を検索して選択します。
4. <strong>［SKAN］</strong>タブに移動します。 <Image alt="mceclip0.png" src="https://files.readme.io/ba8d881ca8430bfdcf67a37e862ad3e31a9af522f2f877d3fba30bc2e13006a6-4404428381457.png" width="309px" />
5. **「一時的に利用できません」というメッセージが表示される**場合、多くは広告ブロッカーが原因です。その場合は、広告ブロッカーを無効にしてページを再読み込みしてください。広告ブロッカーが原因でない場合は、AppsFlyerサポートにお問い合わせください。  ![mceclip1.png](https://files.readme.io/e86b868f71e11ad347ff7557a793090d9d6adb8fe4df4f9010c8d770b373ac6a-4404428420497.png)
6. <strong>［接続］</strong>ボタン（ **［Google Ads］**）をクリックします。
   * Google Adsには、対象アカウントの管理者権限を持つユーザーとしてログインする必要があります。
   * Googleアカウントに複数のアプリが紐づいている場合は、1回ログインすると、すべてのアプリが承認されます。アプリごとに承認する必要はありません。
   * AppsFlyerは、各アプリの「パートナーを有効化」の設定にかかわらず、Googleアカウントに紐づくすべてのAppsFlyerのiOSアプリのデータを取得します。
7. 画面の案内に沿って操作します。
8. AppsFlyerに**Manage your AdWords campaigns（AdWordsキャンペーンの管理）権限を付与するよう求められる場合があります。** その場合は、この権限を許可してください。 AppsFlyerがお客様のキャンペーン設定を変更することはありません。 <Image alt="GoogleManageAdWords.png" src="https://files.readme.io/bf327f152f937cdbea0b71cca72cc989aa83de6cef83677fca1f687b71aa8606-4405185007121.png" width="182px" />
9. アカウントのステータスに<strong>［同期待ち］</strong>と表示されていることを確認します。  
   このメッセージは、Google Adsからデータを取得するまで表示されます（最長24時間）。
10. 翌日の02:00 UTCを過ぎてから、ステータスが<strong>［有効］</strong>に変わっていることを確認します。  
    SKANダッシュボードのデータは、毎日08:00 UTCまでに更新されます。**注意：** 「考慮事項」で説明したとおり、Googleは過去45日分のデータを更新することがあります。
11. 詳しくは、[計測の差異](/docs/get-skan-postback-data-from-google-ads#measurement-and-timing-differences-between-appsflyer-and-google-ads)をご覧ください。

</Accordion>

<div id="additional-information" />

## 追加情報

<Accordion title="SKAN連携の無効化">

Google Adsとの連携を無効にする際は、<strong>［パートナーを有効化］</strong>トグルをオフにするだけでは、SKANデータの記録は停止しません。SKANの接続も別途削除する必要があります。

**SKAN連携を無効にする手順：**

1. AppsFlyerで、**［連携］** > <strong>［有効な連携］</strong>に移動します。
2. Google Adsを検索して選択します。
3. <strong>［SKAN］</strong>タブに移動します。
4. 削除するアカウントの削除アイコンをクリックします。

</Accordion>

<Accordion title="AppsFlyerとGoogle Adsの計測方法・タイミングの違い">

| 項目 | 詳細 |
| --- | --- |
| データを取得できる最初の日 | 連携を有効にした日（UTC基準）以降のデータを取得できます。 Googleはクリック日時を使用するため、連携開始日より前のインストールが後から表示される場合があります。 |
| インストール日 | Googleは、インストール前の推定最終クリック日時を、インストール日時として設定します。このクリック日時は、Googleが広告配信シグナルを使って特定します。<br /><br />AppsFlyerで媒体間のデータやダッシュボードの数値を比較する際は、以下の点を考慮してください。<ul><li>AppsFlyerでは、アプリのタイムゾーンもGoogle Ads広告アカウントのタイムゾーンも考慮しません。</li><li>Googleは、インストール日から45日間、過去のインストールを報告することがあります。</li><li>他の媒体については、AppsFlyerはポストバックの到着日時からインストール日時を算出します。</li></ul> |
| インストール | Google Ads API V10以降では、AppsFlyerに表示されるインストールは、did\_win=TRUEのポストバックによるもののみです。このため、AppsFlyerのインストール数がGoogle Adsのダッシュボードより少なくなることがあります。 |

</Accordion>

<Accordion title="トラブルシューティングとよくある質問">

| 項目 | 詳細 |
| --- | --- |
| Google Adsへのイベント送信 | **質問**：コンバージョン値の計測設定で選択していないイベントも、Google Adsにポストバックを送信した方がよいですか？<br /><br />**回答**：同意したユーザーについては、Google Adsでの最適化を最大限に活用できるよう、すべての種類のイベントを送信してください。 |
| 複数のイベントを同じGoogle Adsイベントにマッピングする場合 | **質問**：複数のアプリ内イベントを1つのGoogle Adsイベントにマッピングできますか？<br /><br />**回答**：複数のイベントを1つのGoogle Ads標準イベントにマッピングすると、Google Adsではそれらを区別できません。そのため、Google Adsが認識する1つのイベントを対象に最適化されます。 |
| 対応するキャンペーンの種類 | **質問：** どの種類のGoogle Adsキャンペーンに対応していますか？<br /><br />**回答**：検索や動画などを含む、Web-to-appおよびApp-to-appのiOSキャンペーンに対応しています。 |
| 取得できるデータがない場合 | **質問：** 接続ステータスに「No data to pull: Check your Google data-sharing permissions（取得できるデータがありません。Googleのデータ共有権限を確認してください）」と表示されるのはなぜですか？<br /><br />**回答**：SKANデータがまだないか、Google Adsに対象アカウントの管理者権限を持つユーザーとしてログインする必要があります。 |

</Accordion>

<Accordion title="仕様と制限事項">

| 仕様 | 説明 |
| --- | --- |
| エンゲージビュー | エンゲージビューはクリックとしてカウントされ、通常のクリックスルーアトリビューションと同様にポストバックが送信されます。 |
| データの更新頻度 | <ul><li>AppsFlyerは毎日01:00 UTCからGoogle AdsのSKANデータを収集します。</li><li>ダッシュボードと集計データは、その7時間後に更新されます。</li><li>Google側のSKANデータ処理に遅延が発生すると、通常よりデータの到着が遅れ、SSOT（Single Source of Truth）のデータにも影響する場合があります。<ul><li>遅延していたデータがGoogleから届くと、過去のデータが更新されます。</li></ul></li></ul> |
| 利用可能なレポート | Google Adsのデータは、SKANダッシュボード、集計レポート、ローデータレポートで確認できます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#reporting-options">SKANのレポートオプションをご覧ください。</Anchor> |
| 代理店 | 代理店が広告主のGoogle Adsアカウントの管理者権限を持っている場合は、本記事の手順を実施し、広告主に代わってGoogleとのSKAN連携を有効にできます。その場合、広告主が別途Google Adsにログインする必要はありません。広告主のアカウントには、代理店によるログインであることが表示されます。 |

</Accordion>

<Accordion title="Google AdsのSKANインストールが表示されない場合">

以下のチェックリストで、設定に問題がなく、AppsFlyerのSKANダッシュボードにデータを取り込める状態になっているか確認してください。

**設定確認チェックリスト**

1. 連携ステータスを確認します。
   * AppsFlyerでGoogle Adsとの連携が有効になっていることを確認します。
   * <strong>［SKAN］</strong>タブで、ステータスが<strong>［有効］</strong>になっていることを確認します。<strong>［一時的に利用できません］</strong>と表示される場合は、広告ブロッカーを無効にしてページを再読み込みします。
2. まだ接続していない場合は、Google Adsとの接続を承認します。
   * <strong>［Google Adsに接続］</strong>をクリックします。
   * Google Adsの管理者アカウントでログインし、AdWordsキャンペーンの管理権限を求められた場合はAppsFlyerに許可します。
3. 同期を待ちます。
   * ログイン後は、ステータスに<strong>［同期待ち］</strong>と表示されます。
   * AppsFlyerがGoogleからSKANデータを受信し始めると、ステータスが<strong>［有効］</strong>に変わります。これには最長24時間かかります。
   * その後、SKANダッシュボードのデータは毎日08:00 UTCまでに更新されます。

**解決しない場合**

上記の手順を完了してもインストールが表示されない場合は、以下を確認してください。

* ステータスに「No data to pull: Check your Google data-sharing permissions（取得できるデータがありません。Googleのデータ共有権限を確認してください）」と表示される場合は、GoogleがまだSKANデータを共有していないか、Google Adsに管理者権限を持つユーザーとしてログインする必要があります。
* Google AdsでSKAN専用キャンペーンを実施しており、管理者アカウントでログインしていることを確認します。
* Google Adsでインストール数を直接確認します。

  1. Google Adsで、<strong>［Campaigns（キャンペーン）］</strong>に移動します。
  2. <strong>［Reports（レポート）］</strong>アイコン > **［Goals and conversions（目標とコンバージョン）］** > <strong>［SKAdNetwork conversions（SKAdNetworkコンバージョン）］</strong>をクリックします。
  3. 「Error loading report — This report is incompatible with the current view filters（レポートの読み込みエラー。このレポートは現在の表示フィルタと互換性がありません）」と表示される場合は、<strong>［Clear view filters（表示フィルタをクリア）］</strong>をクリックします。
  4. 列の検索機能（虫眼鏡アイコン）で、SKAN専用の列を検索して追加します。例：**SKAdNetwork conv. value segment（SKAdNetworkコンバージョン値のセグメント）**。

  Google側にインストールがなければ、AppsFlyerにも表示されません。インストールがない理由については、Googleの担当者にお問い合わせください。

**補足情報**

* Google AdsのSKANデータは、毎日01:00 UTCから収集されます。 Googleのデータは、通常より最大2日遅れて到着する場合があります。
* SKAN計測に対応しているのは、Web-to-appおよびApp-to-appのiOSキャンペーンのみです。

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyer SKANソリューションガイド</Anchor>