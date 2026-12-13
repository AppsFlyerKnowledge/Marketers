---
title: Meta adsとのSKAN連携
metadata:
  keywords:
    - Facebook
    - Advertisers
    - Marketers
    - SKAN
    - SKAdNetwork
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2021-01-17T10:08:28Z'
  edited_at: '2026-11-12T11:59:01Z'
  id: 360017095198
  locale: ja
  section: SKAN interoperation
  section_id: 6552115163153
  url: https://support.appsflyer.com/hc/ja/articles/360017095198
---
> **概要：** SKAN連携により、Meta adsからAppsFlyerにデコード済みのSKANデータを共有し、AppsFlyerからMeta adsにコンバージョン値（CV）の計測用ビットの割り当て（マッピング）を共有できます。

<Embed title="Meta adsとのSKAN連携" typeOfEmbed="iframe" url="https://fast.wistia.com/embed/iframe/15jnbml3h7" providerUrl="https://fast.wistia.com" />

## AppsFlyerとMeta adsのSKAN連携

複数のアドネットワークパートナーを利用している場合は、AppsFlyerでSKAN連携を設定することをおすすめします。これにより、コストなどの指標を組み合わせたSKANのパフォーマンス指標を、AppsFlyer上で確認できます。

#### Meta adsとのSKAN連携でできること

Meta adsとの連携により、以下が可能になります。

* AppsFlyerとMeta adsの間でSKANコンバージョン値（CV）のスキーマを共有し、両方のプラットフォームでパフォーマンス指標を確認できます。
* AppsFlyerは、キャンペーンの最適化に使用するMeta adsの以下すべてのキャンペーン目的に対応しています。
  * モバイルアプリのインストール（MAI）
  * モバイルアプリのエンゲージメント（MAE）
  * バリュー最適化（VO）
* SKAN連携を有効にすると、以下のように動作します。
  * Facebook SDKによるSKAN CVの更新が停止します（*キルスイッチ*）。
  * AppsFlyer SDKがCVを更新します。
  * Meta adsからSKANポストバックデータが共有され、SKANダッシュボードと集計レポートに反映されます。

その他の考慮事項：

* パートナーとのSKAN連携を有効にしない場合、SKANダッシュボードではMeta ads経由のインストールがオーガニックインストールとしてカウントされます。
* AppsFlyerのアトリビューション（オーバービューダッシュボード）では、次のように扱われます。
  * 同意したユーザーのMeta ads経由のインストールは、正しくアトリビューションされます。
  * 同意していないユーザーは、オーガニックとして扱われます。
* <Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#ios-145-srn-attribution">iOS 14.5がSRNのレポートに与える影響</Anchor>
* AppsFlyerとMeta adsのMMP連携では、常に*Advertiser Tracking Enabled*フラグを使用します。（この情報は、2021年2月時点のMeta adsのアプリ向けガイダンス「iOS 14チェックリスト」に基づいています。）

#### 考慮事項

* 連携を有効にした後は、計測設定を変更するたびに、本記事のMMP連携手順を繰り返す必要はありません。 MMP接続URLを再度コピーする必要もありません。
* AppsFlyerでSKAN計測をオフにすると、Meta adsはCVマッピングを取得できなくなります。
* AppsFlyer SDKとFacebook SDKの使い分け：Meta adsのみでキャンペーンを実施する場合は、Facebook SDKが適しています。複数のパートナーでキャンペーンを実施する場合は、AppsFlyer SDKを使用すると、すべてのパートナーのデータを確認できます。
* 本記事の[差異に関するセクション](/docs/skadnetwork-skan-interoperation-with-meta-ads#troubleshooting-discrepancies-and-faq)もご確認ください。

#### Meta adsのアプリインストール広告に関するガイダンス

Meta adsでiOS 14向けアプリインストールキャンペーンを設定する際は、以下の<Anchor target="_blank" href="https://developers.facebook.com/blog/post/2020/10/29/preparing-our-partners-ios-14-latest-guidance-on-skadnetwork/">Meta adsのガイダンス</Anchor>を考慮してください。

* アプリごとに最大18件のキャンペーンを作成でき、各キャンペーンに5件の広告セットを設定できます。
* iOS 14向けキャンペーン用に別のアカウントを用意する必要はありません。既存のアカウントからiOS 14向けキャンペーンを実施できます。
* Meta adsの最適化方法と、AppsFlyerで選択する計測タイプの対応関係は次のとおりです。
  * **収益計測**：VOおよびAEO
  * **コンバージョン計測**：AEO。Meta adsの標準イベントと購入イベントが含まれます。 AppsFlyerのアプリ内イベントを、対応するMeta adsのイベントにマッピングする必要があります。

<div id="5" />

<div id="4" />

<div id="conversion" />

<div id="revenue" />

<div id="custom" />

<div id="inapp-event-mapping-guide" />

<div id="h_01H8XRMVR5GY77K7GJ4TXGWEHS" />

<div id="in-app-event-mapping" />

<div id="2" />

<div id="1" />

<div id="share-cv-schema-with-facebook" />

<div id="enabling-appsflyer-skan-interoperation-with-meta-ads" />

<div id="interoperation-procedures" />

## 連携の手順

以下の手順を実施して、連携を有効にしてください。

アプリインストールのアトリビューションに必要な手順：

<div id="allow-facebook-to-share-skadnetwork-data-with-appsflyer" />

<Accordion title="Meta adsからAppsFlyerへのSKANデータ共有の許可">

Meta adsからAppsFlyerへのSKANデータ共有を許可します。許可しない場合、AppsFlyerのSKANダッシュボードに、Meta adsにアトリビューションされたSKANインストールが表示されません。

この手順は、アプリごとに1回実施する必要があります。

**Meta adsからAppsFlyerへのSKANデータ共有を許可する手順：**

1. AppsFlyerで、<strong>［連携 > パートナー連携 > 有効な連携］</strong>に移動します。
2. Meta adsを検索して選択します。
3. <strong>［SKAN］</strong>タブに移動します。

   <Image align="center" alt="skan_repprtiing_-_connected_accounts.png" src="https://files.readme.io/41514c220de398871292c990e448e2bc8ce450a17512649842cdb2bc4fd78846-40032591356817.png" />
4. <strong>［f login（Facebookログイン）］</strong>をクリックします。ログインには、<Anchor target="_blank" href="https://www.facebook.com/business/help/155909647811305?id=829106167281625">以下の権限を持つ</Anchor>管理者または広告主のアカウントを使用する必要があります。
   * Ads\_read権限。 [ads\_read権限の確認方法](/docs/skadnetwork-skan-interoperation-with-meta-ads#verifying-the-ads_read-permission)をご覧ください。
   * Metaのビジネスパートナー設定で、広告対象のアプリIDにアクセスできる権限。
5. 画面の案内に沿って操作します。  
   Metaが、AppsFlyerとのデータ共有を許可する<Anchor target="_blank" href="https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived/">アクセストークン</Anchor>を生成します。手続きが完了すると、AppsFlyerの画面に戻ります。
6. 初めてこの連携を設定する場合は、アカウントのステータスに<strong>［同期待ち］</strong>と表示されていることを確認します。  
   このメッセージは、Meta adsからデータを取得するまで表示されます。
7. 翌日の02:00 UTCを過ぎてから、ステータスが<strong>［データ取得完了］</strong>に変わっていることを確認します。  
   SKANダッシュボードのデータは、毎日08:00 UTCまでに更新されます。
8. 詳しくは、[計測の差異に関するセクション](/docs/skadnetwork-skan-interoperation-with-meta-ads#measurement-and-timing-differences-between-appsflyer-and-facebook)をご覧ください。

</Accordion>

アプリ内イベントのアトリビューションに必要な手順：

<Accordion title="Meta adsとのCVスキーマの共有">

<Image align="center" alt="SKAdNetwork-Facebook-AppsFlyer_integration__5_.png" src="https://files.readme.io/f5965dc535a47b3d665a3cf1ae1df564a176ff9be76d5fb4a9f01d80b0e58994-40032652599953.png" />

#### AppsFlyerとMeta adsのSKAN連携の有効化

<Table>
  <thead>
    <tr>
      <th>
        手順
      </th>
      <th>
        項目
      </th>
      <th>
        詳細
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        1
      </td>
      <td>
        アプリの前提条件
      </td>
      <td>
        * アプリに最新のAppsFlyer <Anchor target="_blank" href="/marketers/ja/docs/sdk-integration-overview">SDK</Anchor>を実装します。
      </td>
    </tr>
    <tr>
      <td>
        2
      </td>
      <td>
        SKAN設定の確認
      </td>
      <td>
        AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKANソリューション</Anchor>が設定済みで、有効になっていることを確認します。これにより、AppsFlyer SDKがSKAN APIを呼び出して、CVを設定できるようになります。

        **SKAN設定を確認する手順**：

        1. AppsFlyerで、<strong>［設定］</strong> > <strong>［SKAN Conversion Studio］</strong>に移動します。
        2. オプションの⋮アイコンをクリックし、<strong>［SKAN計測］</strong>がオンになっていることを確認します。  
           ![Measurement_mode_on_facebook_ads.png](https://files.readme.io/310ec3b7cb313dfbf00e073ab808231f48a995e7e6a5c482ccd6c997a3714483-40032652602257.png)
        3. 使用する計測モードを選択します。  
           詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>をご覧ください。
        4. 設定したイベント名を、表記を変えずに正確に控えておきます。次の手順で使用します。**注意：** イベント名では大文字と小文字が区別されます。
      </td>
    </tr>
    <tr>
      <td>
        3
      </td>
      <td>
        アプリ内イベントのマッピング
      </td>
      <td>
        アプリ内イベントのマッピングを確認し、必要に応じて変更します。

        **アプリ内イベントのマッピングを確認・設定する手順**：

        1. AppsFlyerで、<strong>［連携 > パートナー連携 > 有効な連携］</strong>に移動します。
        2. <strong>［Meta ads］</strong>を選択します。
        3. ［必須］<strong>［連携］</strong>タブで、<strong>［アプリ内イベントのポストバック］</strong>をオンにします。
           * 現在選択しているSKAN計測タイプに対応したマッピングを行う必要があります。デフォルトの計測タイプは収益です。  
             ![in-app_events_fb_en-us.png](https://files.readme.io/98e2c8048444331c5d24343e683605e8388ee93bbfcb70aa5e8dad183c995859-40032591364241.png)
           * SKAN計測で設定したアプリ内イベント（**［AppsFlyerイベント］**）が、Meta adsのイベント識別子（**［パートナー側のイベント名／ID］**）にマッピングされていることを確認します。イベントをマッピングしない場合、Meta adsでは最適化を行えず、インストールのみがカウントされます。

             > 📘 **注意**
             >
             > SKAN Conversion Studioでコンバージョン値（CV）を追加・変更・削除する際は、<strong>［アプリ内イベントのポストバック］</strong>で対象イベントがマッピングされていることを確認してください。マッピングされていないと、Meta ads側でCVが更新されません。
             >
             > #### アプリ内イベントのマッピングガイド


        | 計測タイプ | 必要なマッピング |
        | --- | --- |
        | <Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#custom">カスタム</Anchor> | 「カスタム」で設定したアプリ内イベントを、対応するMeta adsのイベントにマッピングします。<br /><br />ポストバックで収益をレポートするには、<strong>［収益の送信］</strong>を<strong>［イベント値と収益］</strong>に設定する必要があります。<br /><br />![SendValueandRevenue.png](https://files.readme.io/412c60db2b09d80a989b7546a6819aa1b030732e0ce004b323dc09db1015c238-11331054047377.png)<br /><br />*af\_skad\_revenue*は収益全体の計測に使用し、Meta adsの収益イベント（通常は*fb\_mobile\_purchase*）にマッピングします。<br /><br />注意：複数のイベントを*fb\_mobile\_purchase*にマッピングしても問題ありません。 |
        | 収益 | アドネットワークにポストバックで収益をレポートする場合は、設定したアプリ内収益イベントが、アプリ内イベントのポストバックのマッピングに含まれていることを確認します。<br /><br />*af\_skad\_revenue*は収益全体の計測に使用し、Meta adsの収益イベント（通常は*fb\_mobile\_purchase*）にマッピングします。<br /><br />注意：複数のイベントを*fb\_mobile\_purchase*にマッピングしても問題ありません。 |
        | コンバージョン | 1～6個のコンバージョンイベントを、対応するMeta adsのイベントにマッピングします。 |

        4. <strong>［連携を保存］</strong>をクリックします。
        5. <strong>［SKAN設定］</strong>までスクロールし、<strong>［MMP接続URL］</strong>をクリックしてコピーします。このURLをMetaのどこに貼り付けるかは、次のセクションで説明します。

           ![meta_ads_skan_configuration_mmp_url.png](https://files.readme.io/341918a757014d51a240898d157a6576b50cb269ad3bd0a574e4e6aef9d504ef-40032652607377.png)
      </td>
    </tr>
    <tr>
      <td>
        4
      </td>
      <td>
        AppsFlyerとMeta adsの接続
      </td>
      <td>
        1. Meta adsでイベントマネージャーを開き、<strong>［Settings（設定）］</strong>タブに移動します。

           <Image alt="FacebookSkadNetworkSetup.jpg" src="https://files.readme.io/8720d8f951915091df74bbe1b1154a1c5af80a547f81bb70bf66ac74f5ff6e54-40032652609297.jpg" width="503px" />
        2. 設定画面で、<strong>［Configure events（イベントを設定）］</strong>をクリックします。

           <Image alt="mceclip0.jpg" src="https://files.readme.io/208040fdd63fcd80ddc2cac6d0f49ff6b78f5f788f85a5022f5e3c747f268ef9-40032591379217.jpg" width="503px" />
        3. イベントマネージャーで、**Import from Partner App（パートナーアプリからインポート）を選択します。**

           <Image alt="mceclip1.png" src="https://files.readme.io/61d55b6fe05055fbc9b8db5a412c6da7d80807abec4b6b31a7b357fb76fcdf34-40032652611729.png" width="503px" />
        4. <strong>［MMP接続URL］</strong>を貼り付けるフィールドが表示されます。   
           これにより、MetaにCVマッピングが反映され、**アプリ内のFacebook SDKにCVの設定を停止するよう指示が送られます**。 「Import from Partner App（パートナーアプリからインポート）」が無効になっている場合は、[トラブルシューティング](/docs/skadnetwork-skan-interoperation-with-meta-ads#import-from-partner-app-is-disabled)をご覧ください。
        5. Meta adsの画面の案内に沿って操作します。結果は、次のいずれかになります。
           1. Meta adsの画面に<strong>［MMP接続URL］</strong>を正常に貼り付けられた場合。設定は成功です。これで連携は完了です。以下の注意事項をご確認ください。
           2. <strong>［MMP接続URL］</strong>を貼り付けられず、Meta adsの画面にエラーメッセージが表示された場合。その場合は、次の対応を行います。  
              - 24時間待ってから、この手順を再度実施します。  
              - 24時間を過ぎてもエラーが解消しない場合は、AppsFlyerサポートにお問い合わせください。

        注意

        * この手順は、1回だけ実施する必要があります。 AppsFlyerで計測設定を変更しても、接続URLを再度コピーして貼り付ける必要はありません。たとえば、収益計測からコンバージョン計測に切り替えても、Meta adsは既存のURLを使って現在のスキーマを取得します。
        * この手順を完了すると、Meta adsは独自のランダム化された構造を使って、AppsFlyerからCVスキーマを取得できるようになります。この構造をお客様側で設定することはできません。
        * 更新した計測設定がMeta adsに反映されるまでには、最長24時間かかります。
      </td>
    </tr>
    <tr>
      <td>
        5
      </td>
      <td>
        iOS 14向けキャンペーンの設定
      </td>
      <td>
        Meta adsで、iOS 14向けキャンペーンの設定がオンになっていることを確認します。

        この設定は、<strong>［New App installs Campaign（新規アプリインストールキャンペーン）］</strong>の設定ページにあります。

        ![FBiOS14.png](https://files.readme.io/3f45a8480affad430adaac46a603bf43b47e8254314226077e5d9f8255ca2e97-40032652616209.png)
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="modeled-data-differences-in-appsflyer-and-facebook-ads-manager" />

<div id="an-updated-cv-doesnt-appear-on-facebook" />

<div id="agency-integration" />

<div id="appsflyer-is-showing-significantly-more-installseventsrevenue-than-facebook" />

<div id="retroactive-data-backfill" />

<div id="revenue-reported-by-facebook" />

<div id="there-is-an-error-in-facebook-when-you-try-to-run-ios-14-campaigns" />

<div id="facebook-data-is-not-in-the-dashboard" />

<div id="no-data-to-pull" />

<div id="map-multiple-events-to-the-same-facebook-event" />

<div id="sending-events-to-facebook" />

<div id="ranges-cant-overlap-and-must-be-in-consecutive-order" />

<div id="import-from-partner-app-is-disabled" />

<div id="event-occurrences" />

<div id="event-priority" />

<div id="facebook-cant-connect" />

<div id="still-not-working" />

<div id="quick-fix-checklist" />

<div id="not-seeing-skan-inapp-events-from-meta" />

<div id="verifying-the-ads_read-permission" />

<div id="measurement-and-timing-differences-between-appsflyer-and-facebook" />

<div id="turning-off-the-skan-integration" />

<div id="see-also" />

<div id="additional-information" />

## 追加情報

<Accordion title="SKAN連携の無効化">

Meta adsとの連携を無効にする際は、<strong>［パートナーを有効化］</strong>トグルをオフにするだけでは、SKANデータの記録は停止しません。SKANの接続も別途削除する必要があります。

**SKAN連携を無効にする手順：**

1. AppsFlyerで、<strong>［連携 > パートナー連携 > 有効な連携］</strong>に移動します。
2. Meta adsを検索して選択します。
3. <strong>［SKAN］</strong>タブに移動します。
4. 削除するアカウントの削除アイコンをクリックします。

</Accordion>

<Accordion title="AppsFlyerとMeta adsの計測方法・タイミングの違い">

| 項目 | 詳細 |
| --- | --- |
| アプリ内イベント名 | 2021年8月15日までは、ダッシュボードにMeta adsのイベント名が表示されていました。それ以降は、この表示方法は使用されていません。 |
| 収益モードのコンバージョンユーザー数指標 | ［2021年8月16日に廃止］<br /><br />~~収益モードでは、収益イベントの命名規則により、コンバージョンユーザー数（課金ユーザー数）の指標に、Meta adsキャンペーン経由で収益が報告されたユーザー数が含まれません。（この命名規則については、前の「アプリ内イベント名」で説明しています。）~~ |
| データを取得できる最初の日 | 連携後の初回同期でも、それ以降の同期でも、AppsFlyerはMeta adsから最大で過去7日分のデータを取得します。 |
| インストール日 | AppsFlyerとMeta adsでは、インストール日の決定方法が異なります。以下の点を考慮してください。<ul><li>iOSのSKANポストバックには、実際のインストールのタイムスタンプは含まれません。</li><li>Meta adsは、ポストバックの到着日時をインストール日時として扱い、Meta ads側のアプリのタイムゾーンを考慮して日付を決定します。</li><li>AppsFlyerは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio#activity-window">アクティビティ期間の設定</Anchor>に基づいてインストール日時を算出します。この計算では、アプリのタイムゾーンもMeta ads広告アカウントのタイムゾーンも考慮しません。</li></ul> |
| データの更新頻度 | <ul><li>AppsFlyerは01:00 UTCにMeta adsのSKANデータを収集します。</li><li>ダッシュボードと集計データは、その7時間後に更新されます。</li></ul> |

</Accordion>

<Accordion title="ads_read権限の確認">

ads\_read権限を持つMeta adsのユーザーは、API経由で広告パフォーマンスデータにアクセスし、カスタムダッシュボードやデータ分析に利用できます。

**Meta adsアカウントにads\_read権限があることを確認する手順：**

1. <Anchor target="_blank" href="https://developers.facebook.com/apps">Meta adsの開発者アカウント</Anchor>に移動します。
2. Facebook App IDを選択します。
3. <strong>［Use Cases（ユースケース）> Permissions and Features（アクセス許可と機能）］</strong>に移動します。
4. `ads_read`を検索します。
5. `ads_read`のステータスが「ready for use（使用可能）」になっていることを確認します。使用可能になっていれば、それ以上の操作は不要です。
6. `ads_read`が「ready for use（使用可能）」になっていない場合は、この権限の利用申請を行い、申請を送信します。
7. Metaが申請を承認したら、AppsFlyerのMeta ads連携ページに戻り、<strong>［接続］</strong>をクリックします。  
   <strong>注意：</strong> Metaは最近、このセクションの名称と構成を変更しました。 <strong>［App Review（アプリレビュー）］</strong>が表示されなくても、問題ありません。権限の申請は、<strong>［Use Cases（ユースケース）> Permissions and Features（アクセス許可と機能）］</strong>で行ってください。

</Accordion>

<div id="troubleshooting-discrepancies-and-faq" />

<Accordion title="トラブルシューティング、データの差異、よくある質問">

| 項目 | 詳細 |
| --- | --- |
| MetaのSKANアプリ内イベントが表示されない場合 | MetaのSKANキャンペーンで、インストールは表示されるのにアプリ内イベントが表示されない場合は、以下のチェックリストで不足している設定を確認してください。<br /><br />注意：インストール自体が表示されない場合は、先にインストールのチェックリストを確認してください。<br /><br />**設定確認チェックリスト**<br /><br />**手順1**<ol><li>AppsFlyerのSKANイベントマッピングを確認します。</li><li><strong>［設定］</strong> > <strong>［SKAN Conversion Studio］</strong>に移動します。</li><li>計測したいアプリ内イベントが正しくマッピングされていることを確認します。</li></ol>**手順2**<ol><li>Meta ads連携のイベントマッピングを確認します。</li><li>AppsFlyerで、<strong>［連携 > パートナー連携 > 有効な連携］</strong>に移動し、<strong>［Meta ads］</strong>を選択します。</li></ol><ul><li>「アプリ内イベントのポストバック」で、SKAN Conversion Studioと同じイベント名がMetaにマッピングされていることを確認します。大文字と小文字も一致させてください。</li><li>収益を計測している場合は、af\_skad\_revenueが含まれ、fb\_mobile\_purchaseにマッピングされていることを確認します。</li></ul>**解決しない場合**<br /><br />**>最小インストール数の確認**<ul><li>SKANのインストール後データを表示するには、Meta経由のインストール数が、キャンペーンごと・日ごとに一定数以上必要です。</li><li>この基準を下回る場合は、コンバージョン値（CV）がNullとして表示され、イベントデータをデコードできません。</li></ul>Metaはこの基準を公開していませんが、SKANダッシュボードで対象キャンペーンのコンバージョン値のNull率を確認できます。 Null率がほぼ100%の場合は、インストール数を増やす必要があります。対象ユーザーの絞り込み条件を調整するか、キャンペーンのインストール数を増やしてください。 |
| Meta adsで接続できない場合 | **症状**<br /><br />Meta adsで、次のメッセージが表示される場合：*we can't connect.（接続できません。） Check that you're using the correct URL.（正しいURLを使用していることを確認してください。） If the problem continues, contact your partner app for help.（問題が解消しない場合は、パートナーアプリにお問い合わせください。）*<br /><br />**対処方法**<br /><br />AppsFlyerで、アプリ内イベントのマッピングを有効にし、AppsFlyerのイベントをMeta adsのイベントにマッピングしていることを確認します。（前のセクションの「アプリ内イベントのマッピング」で説明しています。）<br /><br />［ガイダンス更新日：2021年4月20日］ |
| イベントの優先順位 | 質問：Meta adsでイベントの優先順位を設定するにはどうすればよいですか？<br /><br />回答：Meta adsで優先順位を設定する必要はありません。この優先順位の機能は、Facebook SDKでCVを設定するアプリ向けのものです。この連携では、AppsFlyer SDKがCVを設定します。 Meta adsの優先順位の設定は無視してください。 AppsFlyerでは、コンバージョン計測において、優先順位を付けずに6個のイベントを計測します。<br /><br />［ガイダンス更新日：2021年4月20日］ |
| イベントの発生回数 | 質問：AppsFlyerのイベント発生回数がMeta adsより多いのはなぜですか？<br /><br />回答：Meta adsでカウントされるイベントの発生回数は、0～1回のみです。そのため、範囲として2回以上の発生回数を設定していても、追加の発生回数はAppsFlyerでのみカウントされます。 |
| 「Import from Partner App」が無効になっている場合 | ![ImportFromPartnerApp.png](https://files.readme.io/c124696c4a8bca7c0d95d812f5390e9672adbfd6fc510a6fa573972f5441cd02-40032591386129.png)<br /><br />**症状**<br /><br />Meta adsで<strong>［Import from Partner App（パートナーアプリからインポート）］</strong>が無効になっている場合、そのアプリからMMP SDKを使ってMeta adsにイベントが送信されたことがありません。<br /><br />**対処方法**<br /><br />次のいずれかを実施します。<ul><li>MMP SDKを使って、できるだけ早くMeta adsへのイベント送信を開始します。</li><li>Facebook SDKまたはApp Events APIでMeta adsへのイベント送信を開始し、別の設定方法でコンバージョンスキーマを設定します。</li></ul>その後、Meta adsに最初のイベントが記録されたら、AppsFlyerとの連携を設定します。<br /><br />［ガイダンス更新日：2021年4月25日］ |
| 「範囲を重複させず、連続する順序で設定する必要があります」と表示される場合 | **症状**<br /><br />AppsFlyerのSKANカスタム計測モードを使用しています。 Meta adsに計測スキーマをインポートすると、次のメッセージが表示されます。*Ranges can't overlap and must be in consecutive order.（範囲を重複させず、連続する順序で設定する必要があります。）*<br /><br />**対処方法**<br /><br />カスタムコンバージョンスキーマ内の収益値を、途切れのない昇順で設定する必要があります。<br /><br />［ガイダンス更新日：2021年4月26日］ |
| Meta adsへのイベント送信 | **質問**：CVの計測設定で選択していないイベントも、Meta adsにポストバックを送信した方がよいですか？<br /><br />**回答**：同意したユーザーについては、Meta adsでの最適化を最大限に活用できるよう、すべての種類のイベントを送信してください。 |
| 複数のイベントを同じMeta adsイベントにマッピングする場合 | **質問**：複数のアプリ内イベントを1つのMeta adsイベントにマッピングできますか？<br /><br />**回答**：複数のイベントを1つのMeta ads標準イベントにマッピングすると、Meta adsではそれらを区別できません。そのため、Meta adsが認識する1つのイベントを対象に最適化されます。 |
| 取得できるデータがない場合 | **質問：** 接続ステータスに「No data to pull: Check your Meta data-sharing permissions（取得できるデータがありません。Metaのデータ共有権限を確認してください）」と表示されるのはなぜですか？<br /><br />**回答**：SKANデータがまだないか、Meta adsに対象アカウントの管理者権限を持つユーザーとしてログインする必要があります。<br /><br />**質問：** 「No data to pull: Check your Meta data-sharing permissions（取得できるデータがありません。Metaのデータ共有権限を確認してください）」と表示されました。 Meta adsの詳細は表示されていますが、問題ありませんか？<br /><br />**回答**：はい、問題ありません。このエラーメッセージが表示されても、問題はなく、データは取得されます。 |
| Meta adsのデータがダッシュボードに表示されない場合 | <strong>症状</strong><br /><br />SKAN連携タブに、<em>failed to pull data（データを取得できませんでした）</em>というメッセージが表示されます。<br /><br />![FacebookSKAdIntegration.png](https://files.readme.io/42538a59d27815b95b71ec136ebc45b8d918eebf6a2235c90fef59c467128fb2-40032591388177.png)<br /><br /><strong>対処方法</strong><br /><br />接続したアカウントが、Facebookの管理者、またはads\_read権限を持つMeta adsの広告主アカウントであることを確認します。 |
| iOS 14向けキャンペーンの実施時にMeta adsでエラーが発生する場合 | **症状**<br /><br />以下の条件をすべて満たしています。<ul><li>Meta adsでiOS 14向けキャンペーンを実施しようとすると、エラーメッセージが表示されます。</li><li>最近、新しいアプリまたは子ども向けアプリをApp Storeに追加しました。</li></ul>これは、SKANに対応したSDKを使用していることを、Meta adsが認識していないために発生します。ここでいうSDKは、AppsFlyer SDKです。<br /><br />**対処方法**<ol><li>AppsFlyerで、<strong>［連携 > パートナー連携 > 有効な連携］</strong>に移動します。</li><li><strong>［Meta ads］</strong>を検索して選択します。</li><li><strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオフにします。</li><li><strong>［連携を保存］</strong>をクリックします。</li><li>15秒待ちます。</li><li><strong>［パートナーを有効化］</strong>をオンにします。</li><li><strong>［連携を保存］</strong>をクリックします。</li><li>Meta adsがシグナルを取得するまで、最長24時間待ちます。</li></ol> |
| Meta adsがレポートする収益 | ［更新日：2021年7月12日］<br /><br />Meta adsは、SKAN設定に基づいてCVから収益を算出します。ただし、単純に計算するのではなく、アルゴリズムを使用して収益を算出します。<br /><br />そのため、収益を1ドル単位で計測していても、端数のある収益額が表示されることがあります。 |
| 過去データの補完 | ［更新日：2021年12月23日］<br /><br />ログインの失敗などにより、Meta adsに接続してデータを取得できないことがあります。その場合も、ご心配は不要です。次回ログインできたときに、過去7日間のレポートの欠損分を補完します。 |
| AppsFlyerのインストール数・イベント数・収益がMeta adsより大幅に多い場合 | 多くの場合、この差異は、Meta adsのダッシュボードがデフォルトではクリックスルーのインストールとイベントのみを表示するのに対し、AppsFlyerのダッシュボードはクリックスルーとビュースルーの両方を表示するために生じます。 |
| 代理店による連携 | 代理店が広告主のMeta adsアカウントの管理者権限を持っている場合は、本記事の手順を実施し、広告主に代わってSKAN連携を有効にできます。その場合、広告主が別途Meta adsアカウントにログインする必要はありません。広告主のアカウントには、代理店によるログインであることが表示されます。 |
| 更新したCVがMeta adsに反映されない場合 | SKAN Conversion Studioでコンバージョン値（CV）を追加・変更・削除する際は、<strong>［アプリ内イベントのポストバック］</strong>で対象イベントがマッピングされていることを確認してください。マッピングされていないと、Meta ads側でCVが更新されません。 |
| AppsFlyerとMeta adsマネージャーの推定データの違い | AppsFlyerは、SKANの基本レポートでは得られない集計データを推定します。<Anchor target="_blank" href="/marketers/ja/docs/skan-modeled-data">詳しくはこちら</Anchor><br /><br />AppsFlyerは、確認済みで偏りのないデータのみに基づいて推定を行い、Meta adsが推定したデータは考慮しません。このため、Meta adsマネージャーとAppsFlyerのレポートでは、データや集計の粒度に差異が生じる場合があります。 |

</Accordion>

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyer SKANソリューションガイド</Anchor>