---
title: お知らせ ｜ ［要対応］Google Install Referrerを使用したMeta Adsのローデータの取得
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-10-21T07:02:51Z'
  edited_at: '2026-11-18T14:56:12Z'
  id: 4409322107537
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/4409322107537
---

<Table>
  <tbody>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        Install Referrerを使用して、Google Playストアに誘導するMeta Adsキャンペーンのローデータを取得できます。
      </td>
    </tr>
    <tr>
      <td>
        **変更点**

        **![Information_icon.png](https://files.readme.io/cc1ff74668360a2be64ec90db8f771d751b0a95847ecaee582c2e31c60e310cf-20445036062993.png)**
      </td>
      <td>
        Meta Adsから**2021年10月29日以降に**流入したユーザーの、ユーザーレベルのアトリビューションデータ（ローデータ）が、同日から制限されます。 Meta AdsはこのデータをAppsFlyerなどのMMPには提供しますが、広告主には提供しません。

        ただし、Google Playストアにユーザーを誘導する広告では、広告主はGoogle Install Referrerからアトリビューションフィールドを取得できます。この仕組みを<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#attribute-apps-published-on-google-play">アプリに実装する</Anchor>必要があります。リファラで提供されるフィールドは、広告主が取得できるAppsFlyerのローデータレポートに反映されます。また、AppsFlyerで広告IDを持たないユーザー（LATが有効なユーザー）をアトリビューションできるようになります。

        リファラの仕組みを使用するには、AppsFlyer SDK V5.4以降が必要です。

        **注意：** リファラのデータはAPIで提供されるデータよりも優先され、制限の対象になりません。

        リファラ内のデータはMeta Adsによって暗号化されており、Meta Adsの開発者アカウントで取得できるキーを使用して復号します。「必要な対応」の欄に従い、復号キーをAppsFlyerに提供してください。

        **リファラから取得できるキャンペーンのアトリビューションフィールド：**

        * 広告ID
        * 広告名
        * 広告セットID
        * 広告セット名
        * キャンペーンID
        * キャンペーン名
        * アカウントID
        * チャネル
        * 広告タイプ（このフィールドは現時点では利用できません）

        **注意**：

        * これ以外のフィールドは、リファラから取得できません。
        * この仕組みはクリックスルーアトリビューションに適用され、ビュースルーアトリビューションには適用されません。
        * リエンゲージメントキャンペーンではユーザーがストアを経由しないため、リファラのデータは適用されません。

        **AppsFlyerでの変更の適用時期**

        * 2021年10月29日以降：
          * Meta Adsのクリックスルーデータ（アトリビューションのローデータ）に制限が適用されます。
          * 広告主がAppsFlyerでリファラの復号キーを更新できるようになります。
        * 2021年11月3日以降：
          * AppsFlyerは、リファラの仕組みで提供されるデータをローデータに反映し、アトリビューションに使用します。
      </td>
    </tr>
    <tr>
      <td>
        **データの取得可否の一覧**
      </td>
      <td>
        <table><tbody><tr><th rowspan="2">アトリビューションの種類</th><th rowspan="2">アトリビューションデータの提供元</th><th colspan="2">広告主が取得できるデータ </th><th>補足</th></tr><tr><th>ローデータ</th><th>集計データ</th><th> </th></tr><tr><td>クリックスルー</td><td>リファラ（Google PlayストアからダウンロードされたAndroidアプリが対象）</td><td>利用可能</td><td>利用可能</td><td><ul><li>LATユーザーのアトリビューションデータを取得可能。</li><li>リファラとMMPの両方のデータがある場合は、リファラが優先されます。</li><li>リエンゲージメントキャンペーンには適用されません。</li></ul></td></tr><tr><td>クリックスルー</td><td>MMP API</td><td>制限あり\*</td><td>利用可能</td><td> </td></tr><tr><td>ビュースルー</td><td>MMP API</td><td>制限あり\*</td><td>利用可能</td><td>リファラの仕組みには未対応。</td></tr><tr><td colspan="5"><p><strong>注意：</strong>データの取得が制限される場合：</p><ul><li><ul><li>インストールとアプリ内イベントのポストバックは、制限を適用しているアドネットワークにのみ送信されます。分析パートナーなどのサードパーティパートナーには、アトリビューションが制限されたデータのポストバックは送信されません。 </li><li>すべてのイベント（オーガニックおよび未アトリビューションを含む）を受信するよう設定したアドネットワークには、アトリビューションフィールドを含まないポストバックが送信されます。 Metaのキャンペーン管理パートナーもこれに含まれます。</li></ul></li></ul></td></tr></tbody></table>
      </td>
    </tr>
    <tr>
      <td>
        **必要な対応**
      </td>
      <td>
        **Meta Adsから復号キーを取得するには、次の手順に従ってください。**

        ［以下の情報は、Facebookから提供された情報に基づきます］

        1. Metaの開発者ポータルにログインします。
        2. 右上の**マイアプリ**に移動します。
        3. 復号キーを取得するアプリを選択します。
        4. ページ左側の**設定** > **ベーシック**に移動します。

           ![FBUIforKey.png](https://files.readme.io/253be6d4cd2a75cc2c038c5b14ed3df067612c46bea174475adba3d196f25789-30354101891985.png)
        5. **Android**セクションまで下にスクロールすると、**パッケージ名**フィールドの下に、**Install Referrerの復号キー**が表示されます。**注意**：パッケージ名とGoogle Playストアを設定したセクションと同じです。

        **AppsFlyerでリファラの仕組みを有効にするには、次の手順に従ってください。**

        1. ［必須］アプリにAppsFlyer SDK V5.4以降が導入されていることを確認します。それより前のバージョンは使用しないでください。
        2. 次のいずれかを実施します。
           1. ［近日提供予定］APIで復号キーを設定します。
           2. 管理画面で復号キーを設定するには、次の手順に従ってください。
              1. AppsFlyerで**設定** > **有効な連携**に移動します。
              2. Meta Adsを選択します。  

                 ![meta-ads-install-referrer-decryption-key.png](https://files.readme.io/adf6caa8d7cee493695eb8fb7db1b61c60e6a1cef0273e615c43a05ad8a9485d-13963525463825.png)
           3. **連携**タブで、**Install Referrer**の**復号キー**にキーを貼り付けます。
           4. <strong>「連携を保存」</strong>をクリックします。
      </td>
    </tr>
    <tr>
      <td>
        **APIでの復号キーの更新**
      </td>
      <td>
        **［近日提供予定］**

        復号キーを更新するAPIをリリースする予定です。
      </td>
    </tr>
    <tr>
      <td>
        **今後のローデータの取得可否**
      </td>
      <td>
        * リファラの仕組みで取得したアトリビューションデータには制限がなく、ローデータレポートで取得できます。
        * APIでアトリビューションデータを取得した場合、Meta Adsから流入したユーザーのローデータのメディアソースには*restricted*が設定されます。
        * この変更は、変更前に流入したユーザーのローデータには影響しません。具体的には、2021年10月29日08:00 UTCより前のデータです。
      </td>
    </tr>
    <tr>
      <td>
        **変更されない点**
      </td>
      <td>
        AppsFlyerは引き続きMeta Adsからデバイスレベルのデータを受信します。そのため、マルチタッチアトリビューション、LTV、ROI、コホート、リテンションレポート、不正対策、Audiencesなど、アトリビューションとレポートの機能に変更はありません。<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview">集計・分析レポートツール</Anchor>を参照してください。

        **注意**：復号キーを提供すると、広告IDを持たないユーザー（LATが有効なユーザー）をアトリビューションできます。これにより、アトリビューションの精度が向上します。
      </td>
    </tr>
    <tr>
      <td>
        **アトリビューションへの変更**
      </td>
      <td>
        Google Install Referrerの仕組みを使用するAndroidアプリでは、GCD経由の遅延ディープリンクを利用できます。 iOSアプリでは利用できません。
      </td>
    </tr>
    <tr>
      <td>
        **よくある質問**
      </td>
      <td>
        * **Install Referrerの復号キーを更新する必要はありますか？**  
          一度提供した復号キーを更新する必要はありません。
        * **ローデータレポートでユーザーレベルのデータを確認できるのはいつですか？**  
          有効なInstall Referrerの復号キーを提供し、インストールがMeta Adsにアトリビューションされると、ローデータレポートにユーザーレベルのデータが表示されます。
        * **2021年10月29日〜11月3日に発生したインストールの、ユーザーレベルのアトリビューションデータは取得できますか？**  
          この期間のデータは取得できません。
      </td>
    </tr>
  </tbody>
</Table>
