---
title: 複数のAndroidアプリストアでのアトリビューション計測の設定
metadata:
  keywords:
    - Android
    - Google
    - Google Play
    - Add App
    - amazon
    - Advertisers
    - Agencies
    - baidu
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2015-12-24T10:48:17Z'
  edited_at: '2026-11-18T16:45:01Z'
  id: 207447023
  locale: ja
  section: Attribution scenarios
  section_id: 6551328497041
  url: https://support.appsflyer.com/hc/ja/articles/207447023
---
> **概要：** 複数のAndroidアプリストアで配信するアプリのアトリビューションを計測し、データを1つのアプリダッシュボードにまとめて表示するか、ストアごとのアプリダッシュボードに分けて表示できます。

<div id="multi-store-android-attribution" />

## 複数のAndroidアプリストアでのアトリビューション計測

AppsFlyerでは、配信先のアプリストアを問わず、アプリのアトリビューションを計測できます。 Google Playのほか、Amazon、Opera、GetJar、Baidu、HuaweiなどのサードパーティAndroidアプリストアにも対応しています。これらは、Google Play以外のストアや代替Androidアプリストアとも呼ばれます。複数のストアでアプリを配信する場合、すべてのストアのデータをまとめる**1つのダッシュボード**を使用するか、**ストアごとのダッシュボード**を使用するかを選択できます。

<div id="note" />

> 📘 **注意**
>
> * AppsFlyerのAndroidアトリビューション計測は、GAIDや<Anchor target="_blank" href="/marketers/ja/docs/android-oaid-implementation-in-the-sdk">OAID</Anchor>を含む、すべての種類のデバイス識別子に対応しています。
> * 中国で配信するアプリについては、<Anchor target="_blank" href="/marketers/ja/docs/measure-attribution-in-the-chinese-domestic-market">中国国内市場におけるAndroidアプリのアトリビューション</Anchor>を参照してください。

<Image align="center" alt="DashboardType_us-en-new.jpg" src="https://files.readme.io/10fdd08c4e57f799756f46922b5f8dc45c67f7550f9105e65076652f459c98f7-9545756936593.jpg" />

<div id="single-dashboard-vs-dashboard-per-store" />

### 1つのダッシュボードとストアごとのダッシュボードの比較

* **1つのダッシュボード：** Google Playを含む、すべてのストアのデータを1つのダッシュボードにまとめます。
* **ストアごとのダッシュボード：** ストアごとに個別のダッシュボードを用意します。アプリを配信するストアの数だけ、ダッシュボードが必要になります。

<table><thead><tr><th> </th><th>1つのダッシュボード<br/>［推奨］</th><th> ストアごとのダッシュボード</th></tr></thead><tbody><tr><td><span id="android-package-name"></span>Androidパッケージ名</td><td colspan="2">どちらの方法でも、同一のパッケージ名を使用します。 </td></tr><tr><td><span id="channel-name"></span>チャネル名</td><td>設定不要</td><td><ul><li><span>AppsFlyer管理画面で［<strong>Google Play以外で配信するAndroid APK</strong>］を選択してアプリを追加する際に、チャネルを設定します。</span></li><li><span>チャネルはストアを識別するために使用します。</span></li><li>Androidパッケージ名とチャネルの組み合わせで、各AppsFlyerダッシュボードを一意に識別します。</li><li>例：Androidパッケージ名がcom.abc.def、チャネルがxyzdevicestoreの場合。ダッシュボードの固有の識別子は、com.abc.def-xyzdevicestoreです。</li><li>APKにチャネルが設定されていても、その設定に対応するアプリが存在しない場合、トラフィックはデフォルトのアプリで計測されます。これは、チャネル設定が空欄のGoogle Play向けアプリです。 </li></ul></td></tr><tr><td><span id="populating-the-install_app_store-field"></span>install_app_store項目の設定</td><td><ul><li>アプリのダウンロード元のストアを一意に識別します。</li><li>Google Playの場合は空欄になります。</li><li>ストア名は<a href="./set-up-multi-store-android-attribution#single-dashboard-apk-preparation">マニフェスト / APK</a>に設定します。</li></ul></td><td>該当なし</td></tr><tr><td><span id="onelink-template"></span><a href="./create-a-onelink-template#onelinkテンプレートの作成" target="_blank">OneLinkテンプレート</a></td><td>OneLinkを使用する場合は、この方法を推奨します。 </td><td>該当なし </td></tr><tr><td><span id="measurementattribution-links"></span>計測 / アトリビューションリンク </td><td><ul><li>ストアを問わず同じリンクを使用します。</li><li>適切なストアにリダイレクトするため、<a href="./set-up-multi-store-android-attribution#single-dashboard-attribution-links">af_r</a>でリダイレクト先のURLを設定します。</li></ul></td><td><ul><li>ストアごとに個別のリンクが必要です。</li><li>［<strong>連携中のパートナー</strong>］ページで作成します。</li><li>アプリIDは、Androidパッケージ名の末尾にチャネル名を付けたものです。例：com.abc.def-def_store。<br/>そのため、アトリビューションリンクもストアごとに異なります。</li></ul></td></tr><tr><td><span id="reporting-options-available-having-install_app_store-field"></span>install_app_store項目を利用できるレポート</td><td>ローデータレポートには、常にこの項目が含まれます。オーバービューとコホートで利用するには、担当CSMに必要な機能の追加をご依頼ください。 </td><td>該当なし </td></tr><tr><td><span id="considerations"></span>考慮事項</td><td><ul><li>計測精度：別のストアから再インストールされても、インストール数が水増しされることはありません。</li><li><span>すべてのストアのAPKで発生したオーガニックインストールが、1つのダッシュボードに表示されます。</span></li><li><span>現時点で、ストア別にデータを確認できるのは、オーバービュー、コホート、ローデータに限られます。</span></li></ul></td><td><ul><li>計測精度：再インストールがインストールとしてカウントされるため、アトリビューションの精度が低下します。</li><li><span>ストア（チャネル）ごとのオーガニック・非オーガニックインストールとアプリ内イベントのデータを、AppsFlyer上の個別のアプリダッシュボードで確認できます。</span></li><li><span>コホートを使用すると、すべてのストアのデータをまとめたレポートを表示できます。</span></li><li><p>パートナーがキャンペーンを実施しているサードパーティストア向けの各アプリで、そのパートナーを有効にしてください（［<a href="./partner-activation-deactivation" target="_blank">パートナーを有効にする</a>］をオンにします）。特にセルフレポーティングネットワーク（SRN）との連携時に、アトリビューションの差異を防ぐのに役立ちます。<br/> </p></li></ul></td></tr></tbody></table>

<div id="set-up-tasks" />

## 設定作業

選択した方法を設定するために必要な作業を、以下の流れに示します。マーケティング担当者と開発者で、作業を分担します。

ストアごとのダッシュボードを使用する場合は、各ストアで同じ作業を繰り返します。

<div id="before-you-begin" />

### **開始前の確認事項**

* channelとinstall\_app\_storeの各パラメータの命名規則を決めます。
* 次の命名表を使って、チャネルとストアの対応を整理します。
* 開発者は、この表をもとにAPKを準備します。

<table><thead><tr><th>パラメータ</th><th>設定方法</th><th>1つのダッシュボード<br/>［推奨］</th><th>ストアごとのダッシュボード</th></tr></thead><tbody><tr><td>Androidパッケージ名</td><td>どちらのダッシュボード方式でも、同一のパッケージ名を使用します。</td><td colspan="2">アプリをすでにGoogle Playで公開している場合は、既存のパッケージ名を使用します。例：comb.abc.def</td></tr><tr><td>チャネル名</td><td>ストアごとに固有の値。</td><td>設定しません。空欄のままにします。 </td><td><p>ストアごとに固有の値を使用します。各ストア向けに用意するAPKと、AppsFlyerへのアプリ追加時に設定します。 </p><p>Google Play向けのAPKにはチャネルを設定しないでください。 </p></td></tr><tr><td>インストール元のアプリストア（AF_STORE）</td><td>ストアを識別する固有の値</td><td><span>ストアごとに固有の値を使用します。マニフェストを通じてAPKに設定します。ストアごとに個別のAPKを用意します。 </span></td><td> 設定しません</td></tr></tbody></table>

<div id="tasks" />

### 作業一覧

| 手順 | 担当者 | 1つのダッシュボード | ストアごとのダッシュボード |
| --- | --- | --- | --- |
| 1 | 開発者 | [APKの準備](/docs/set-up-multi-store-android-attribution#single-dashboard-apk-preparation) | [APKの準備](/docs/set-up-multi-store-android-attribution#dashboard-per-store-apk-preparation) |
| 2 | マーケティング担当者 | 作業は不要です。 AppsFlyerでアプリがすでに有効になっていることを前提としています。 | AppsFlyerに[アプリを追加](/docs/set-up-multi-store-android-attribution#dashboard-per-store-adding-the-app)します。 |
| 3 | マーケティング担当者 | [アトリビューションリンクの準備](/docs/set-up-multi-store-android-attribution#single-dashboard-attribution-links) | アプリIDとチャネル名を組み合わせたアトリビューションリンクを準備します。 |
| 4 | 開発者とマーケティング担当者 | [テスト](/docs/set-up-multi-store-android-attribution#testing-both-dashboard-options) | [テスト](/docs/set-up-multi-store-android-attribution#testing-both-dashboard-options) |

<div id="procedures" />

## 設定手順

<div id="single-dashboard-apk-preparation" />

<Accordion title="1つのダッシュボード ｜ APKの準備">

アトリビューションデータの表示先のダッシュボードは、Androidパッケージ名によって決まります。 1つのダッシュボードを使用する方法では、すべてのストアで同じAndroidパッケージ名を使用します。 この方法では、チャネルパラメータは使用しません。

ダウンロード元のストアは、このセクションで説明する、SDKに設定するAF\_STOREパラメータで識別します。  AF\_STOREパラメータでは、大文字と小文字は区別されません。例：ABC、abc、Abc。

**APKを準備するには、次の手順に従います。**

1. アプリのビルドのコピーを作成します。**注意**：Androidパッケージ名は変更しないでください。
2. 次のいずれかの方法で、各ストアを識別します。
   * **マニフェストを使用する方法：** ストアを識別するため、AndroidManifest.xmlの`<application>`タグ内に次の記述を追加します。 AF\_STOREパラメータにアプリストア名を設定します。

     ```xml
     <application>
        ...
        <meta-data android:name="AF_STORE" android:value="EnterStoreNameHere"/>
        ...
     </application>
     ```

     **または**
   * **APIを使用する方法：** 代替アプリストアごとに、個別のAPKを用意します。 setOutOfStore APIを呼び出し、AF\_STOREの値を設定します。ストアごとに固有の値を設定します。

     ```java
     AppsFlyerLib.getInstance().setOutOfStore("EnterStoreNameHere")
     ```

ここで設定した値は、AppsFlyerのローデータのinstall\_app\_store項目に表示されます。この項目は、次の場所で利用できます。

* オーバービューダッシュボード
* コホートダッシュボード
* <Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview#reporting-tools-characteristics-and-features">ローデータレポート</Anchor>（AppsFlyerの有料オプション機能）

</Accordion>

<div id="single-dashboard-attribution-links" />

<Accordion title="1つのダッシュボード ｜ アトリビューションリンク">

<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#attribution-link-tab">アドネットワーク向け</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/onelink-onboarding-guide#onelinkについて">自社メディア向け</Anchor>のどちらのアトリビューションリンクを作成する場合も、次の手順に従い、すべてのリンク接触データが1つのダッシュボードに表示されるようにします。

1. アトリビューションリンクで、［**Google Play以外のストアのURL**］パラメータを設定します。アトリビューションリンクの`af_r`マクロに値が入り、ユーザーが適切なアプリストアのランディングページにリダイレクトされます。例：`&af_r=https://www.destinationurl.com`   

   <div id="note-1" />

   > 📘 **注意**
   >
   > デフォルトのリダイレクト先となる［**Google Play以外で配信するアプリのURL**］は、［<Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定</Anchor>］ページで設定します。設定済みの場合、そのアプリで作成するアトリビューションリンクにはこのURLが自動的に設定されるため、リンクを更新する必要はありません。<Anchor target="_blank" href="/marketers/ja/docs/app-settings#outofstore-app-url">詳細はこちら</Anchor>

2. `af_r`のリダイレクト先を、<Anchor target="_blank" href="/marketers/ja/docs/set-up-your-domain-redirect-allowlist">リダイレクト許可リスト</Anchor>に追加します。
3. `af_r`マクロに、ストアのランディングページURLを設定します。
4. その他の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#アトリビューションリンクのパラメータ">アトリビューションリンクのパラメータ</Anchor>を設定します。
5. Google Play以外のストアへ誘導するメディアソースでは、**アトリビューションにIDマッチングを使用し**、その方法で計測できない場合は、AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング</Anchor>を使用します。
6. 次のユーザーIDのプレースホルダーを、リンクURLに1つ以上追加します。
   * `android_id`
   * `advertising_id`
   * `oaid`
7. アトリビューションリンクをコピーし、アドネットワークのパートナーに共有します。

</Accordion>

<div id="dashboard-per-store-apk-preparation" />

<Accordion title="ストアごとのダッシュボード ｜ APKの準備">

Androidパッケージ名と、マニフェストに設定されたチャネルパラメータの組み合わせにより、アトリビューションデータを表示するストアのダッシュボードが決まります。

**ストアごとに個別のAPK / マニフェストを準備するには、次の手順に従います。**

* ストアを識別するため、AndroidManifest.xmlの`<application>`タグ内に次の記述を追加します。 CHANNELパラメータにアプリストア名を設定します。

  ```xml
  <application>
       ...
       <meta-data android:name="CHANNEL" android:value="EnterStoreNameHere"/>
       ...
  </application>
  ```

  **注意：** パラメータでは大文字と小文字が区別されます。 チャネル名には、半角英字（a〜z、A〜Z）のみ使用できます。ハイフン（-）やアンダースコア（\_）など、その他の文字は使用できません。

</Accordion>

<div id="dashboard-per-store-adding-the-app" />

<Accordion title="ストアごとのダッシュボード ｜ アプリの追加">

APK / マニフェストに設定したAndroidパッケージ名とチャネルの組み合わせで識別される、ダッシュボード（アプリ）を追加します。例：Androidパッケージ名がcom.myapp、チャネル名がabcstoreの場合、固有のダッシュボード名はcom.myapp—abcstoreです。

**AppsFlyerにストアごとのダッシュボードを追加するには**：

1. AppsFlyerのサイドメニューで、［**設定**］>［**マイアプリ**］を選択し、［**アプリを追加**］をクリックします。
2. ［**Android > サードパーティストアで公開**］を選択します。
3. 次の項目を入力します。
   * **Androidパッケージ名：** アプリパッケージに記載されているパッケージ名を、そのまま入力します。
   * **チャネル名：** 同じパッケージ名を持つ複数のダッシュボードを区別するための固有の識別子（ストア名）です。そのストア向けのAPKに設定した値と同じであることを確認してください。  
     **注意：** チャネル名には、半角英字（a〜z、A〜Z）のみ使用できます。ハイフン（-）やアンダースコア（\_）など、その他の文字は使用できません。
   * **アプリURL：**
     * アトリビューションリンクのaf\_rマクロに設定される、デフォルトのダウンロード先URLです。 APKの配信先URL、またはそのランディングページURLを入力します。
     * このURLは、アトリビューションリンクを作成する際に、リンクごとに変更できます。
4. ［**次へ**］をクリックします。
5. 画面の指示に従い、アプリの追加を完了します。

</Accordion>

<div id="testing-both-dashboard-options" />

<Accordion title="テスト ｜ 両方のダッシュボード方式に共通">

<div id="non-organic-installs" />

#### **非オーガニックインストール**

**非オーガニックインストールをテストするには、次の手順に従います。**

1. 対象のアプリがインストールされていないAndroidデバイスを使用するか、デバイスを<Anchor target="_blank" href="/marketers/ja/docs/registering-test-devices">テストデバイスとして登録</Anchor>します。
2. <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">OneLinkリンク</Anchor>を使用して、テスト用のアトリビューションリンクを作成します。メディアソース名にtestを使用します（「&pid=test」）。
3. クリックURLに、GAID、OAID、Android IDのいずれかの広告IDを追加します。

   ```http
   https://app.appsflyer.com/com.greatapp?pid=test
   &af_r=https://www.destinationurl.com&advertising_id=b5a3-78d9b5-0f12345-xxxx
   ```

   アトリビューションリンクを自分宛てにメールで送り、クリックします。**リダイレクト後、ストアからはインストールしないでください**。代わりに、AppsFlyerのアトリビューションSDKを組み込んだ、更新済みのベータ版アプリをインストールして起動します。

| 1つのダッシュボード | ストアごとのダッシュボード |
| --- | --- |
| <ol><li>［データ出力］ページで、アプリのインストールローデータレポートを確認します。</li><li>メディアソースtestのインストールコンバージョンが1件表示されることを確認します。［**インストール元のアプリストア**］列に、manifest.xmlファイルに記載したストア名が表示されることを確認します。</li><li>インストールログでも、パラメータ「"af\_installstore": "STORE\_NAME"」を確認できます。</li></ol> | <ol><li>対象ストアのアプリダッシュボードに移動します。</li><li>［データ出力］ページでアプリのインストールローデータレポートを確認するか、アプリのオーバービューページを確認します。</li><li>メディアソース「test」のインストールコンバージョンが1件表示されることを確認します。</li></ol> |

<div id="organic-installs" />

#### **オーガニックインストール**

**オーガニックインストールをテストするには、次の手順に従います。**

1. 対象のアプリがインストールされていない、または<Anchor target="_blank" href="/marketers/ja/docs/registering-test-devices">テストデバイスとして登録済み</Anchor>のAndroidデバイスを使用します。
2. AppsFlyerのアトリビューションSDKを組み込んだ、更新済みのベータ版アプリをインストールして起動します。
3. 結果を確認します。

<div id="expected-results" />

#### 期待される結果

| 1つのダッシュボード | ストアごとのダッシュボード |
| --- | --- |
| オーバービューページに、新しいオーガニックインストールが表示されることを確認します（メディアソース「organic」）。現時点では、1つのアプリに集約する方法では、オーガニックインストールの流入元は表示されません。 | <ol><li>テストしたストアに対応するアプリのダッシュボードとオーバービューページに移動します。</li><li>メディアソース「organic」のインストールコンバージョンが1件表示されることを確認します。</li></ol> |

</Accordion>

<div id="additional-features" />

## その他の機能

<div id="driving-users-to-the-amazon-app-store-from-facebook" />

<Accordion title="FacebookからAmazonアプリストアへのユーザーの誘導">

1. Metaのアプリ設定の［**Android**］セクションで、アプリへのURLリンクを設定します。
2. アプリ管理者としてMetaにログインし、<Anchor target="_blank" href="https://developers.facebook.com/apps/">https://developers.facebook.com/apps/</Anchor>にアクセスして、対象のアプリを選択します。
3. 設定を開いてAndroidの設定を確認します。Androidが未設定の場合は、プラットフォームを追加します。
4. 対象アプリのAmazonアプリストアURLなど、必要な情報を入力します。  

   <Image align="center" alt="outofstore_1.png" src="https://files.readme.io/1e8c365176ac9e0e55360a8a5db1dd549518e477f3fba43206491bcf9a3023da-115010742229.png" />
5. AppsFlyer管理画面の［連携中のパートナー］でMeta adsを選択し、Metaのストア内モバイルアプリインストール広告をAppsFlyerで計測する際と同じFacebookアプリIDを入力します。

</Accordion>

<div id="getting-the-data-appsflyer-reports" />

<Accordion title="データの取得 ｜ AppsFlyerのその他のレポート">

オーバービューダッシュボードに加えて、AppsFlyerでは次のレポートも利用できます。

* コホート：
  * 複数のダッシュボード（アプリ）のデータを、1つのレポートにまとめる
  * install\_app\_store別にデータを分け、各ダッシュボードの成果を確認する
* Pull API（1つのアプリに集約する方法）：<Anchor target="_blank" href="/marketers/ja/docs/pull-api-aggregate-data">Pull API</Anchor>のインストールローデータには、デフォルトでは**Install App Store**項目が含まれません。この列を含めるには、Pull APIの呼び出しに次の記述を追加します：`&additional_fields=install_app_store`
* カスタムダッシュボード（複数のアプリに分ける方法）：複数のダッシュボードを使用している場合は、<Anchor target="_blank" href="/marketers/ja/docs/custom-dashboards">カスタムダッシュボード</Anchor>で、複数のアプリの成果データを1か所にまとめられます。

</Accordion>

<div id="referrer-implementation-thirdparty-android-app-stores" />

<Accordion title="サードパーティAndroidアプリストアのリファラの実装">

SDKでは、サードパーティストアのリファラによるアトリビューション計測に、次のように対応しています。

* **Samsungストアのリファラ**：追加の設定なしで対応しています。
* **Huaweiストアのリファラ**：開発者による依存関係の追加が必要です。手順は[Dev Hub](https://dev.appsflyer.com/hc/docs/install-android-sdk#huawei-install-referrer)を参照してください。
* **Xiaomi GetAppsストアのリファラ**：開発者による依存関係の追加が必要です。手順は[Dev Hub](https://dev.appsflyer.com/hc/docs/install-android-sdk#xiaomi-getapps-store-referrer)を参照してください。

AppsFlyerとリファラによるアトリビューション計測で連携しているサードパーティAndroidストア

| サードパーティのアプリストア | 対応開始時期 | SDKバージョン |
| --- | --- | --- |
| <span id="huawei-app-store"></span>Huawei App Store | 2020年7月 | 6.14.0以降 |
| <span id="samsung-galaxy-store"></span>Samsung Galaxy Store | 2020年12月 | 6.1.1以降 |
| <span id="xiaomi-getapps-store"></span>Xiaomi GetApps Store | 2022年9月 | 6.9.0以降 |

</Accordion>

<div id="3rd-party-raw-data" />

<Accordion title="ローデータレポートでのサードパーティストアのリファラの表示">

サードパーティストアのリファラによるアトリビューションは、ローデータレポートに次のように表示されます。

* マッチタイプ：アトリビューション対象のサードパーティストア名。例：`huawei_referrer`。
* アシスト：ユーザーがアプリをインストールするまでに複数のアプリストアに接触した場合、AppsFlyerはこれらの接触をアシストとして扱います。最後のクリックによる接触が、インストールの成果として計測されます。例：
  * ユーザーがGoogleの広告をクリックし、Google Playにリダイレクトされます。 ユーザーはアプリをダウンロードしません。
  * ユーザーが別の広告をクリックし、Samsung Galaxy Storeにリダイレクトされます。ユーザーがアプリをダウンロードしてインストールします。
  * Samsung Galaxy Storeへのリダイレクトを発生させたアドネットワークの成果として計測され、Googleはアシストとして扱われます。

</Accordion>

<div id="troubleshooting" />

## トラブルシューティング

<div id="installs-attributed-to-the-default-app" />

### インストールがデフォルトのアプリで計測される

チャネルを設定したアプリのAPKを作成しても、AppsFlyerアカウントに対応するダッシュボードを作成していない場合、インストールはデフォルトのアプリで計測されます。通常は、アカウント内のGoogle Play向けアプリが該当します。デフォルトのアプリがない場合、アプリのデータは記録されません。

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| OneLinkから複数のアプリストアへのリダイレクト | すべてのアプリストアでアプリのパッケージ名が同じで、1つのダッシュボードを使用する場合は、<Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>に複数のアプリストアを設定できます。 |
| インストール元のアプリストア | このパラメータは、代理店やアドネットワークでは利用できません。 |
| OneLinkからサードパーティストアへのリダイレクト | Androidアプリをサードパーティストアでのみ配信している場合、[アプリの追加時に、Google Playでの公開状況を［Google Play以外で公開］に設定する必要があります](/docs/set-up-multi-store-android-attribution#dashboard-per-store-adding-the-app)。それ以外の公開状況を選択すると、サードパーティストアへのリダイレクトができず、エラーメッセージが表示されます。 |
| 広告収益 | `af_ad_revenue`の値は、`install_app_store`の値でグループ化できません。 |

<div data-zendesk-anchors="multistore-android-attribution=%E8%A4%87%E6%95%B0%E3%81%AEandroid%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B9%E3%83%88%E3%82%A2%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC h_01HJ369QB8PDKG7QQRV840KRAY=%E8%A4%87%E6%95%B0%E3%81%AEandroid%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B9%E3%83%88%E3%82%A2%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC h_01HJ369QB876GZKQCGJZQDXDRF=%E6%B3%A8%E6%84%8F single-dashboard-vs-dashboard-per-store=1%E3%81%A4%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%82%B9%E3%83%88%E3%82%A2%E3%81%94%E3%81%A8%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E6%AF%94%E8%BC%83 h_01HJ369QB8SRN61ABBZ51TKFX2=1%E3%81%A4%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E3%82%B9%E3%83%88%E3%82%A2%E3%81%94%E3%81%A8%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E6%AF%94%E8%BC%83 reporting-options-available-having%C2%A0install_app_store-field=reporting-options-available-having-install_app_store-field setup-tasks=%E8%A8%AD%E5%AE%9A%E4%BD%9C%E6%A5%AD h_01HJ369QB8NPE8FAHR42D2YN0K=%E8%A8%AD%E5%AE%9A%E4%BD%9C%E6%A5%AD before-you-begin=%E9%96%8B%E5%A7%8B%E5%89%8D%E3%81%AE%E7%A2%BA%E8%AA%8D%E4%BA%8B%E9%A0%85 h_01JD2DEXW74MFE44FM3S0JCK5Q=%E9%96%8B%E5%A7%8B%E5%89%8D%E3%81%AE%E7%A2%BA%E8%AA%8D%E4%BA%8B%E9%A0%85 tasks=%E4%BD%9C%E6%A5%AD%E4%B8%80%E8%A6%A7 h_01JD2DFF2K0APZ98JV1X09ZB33=%E4%BD%9C%E6%A5%AD%E4%B8%80%E8%A6%A7 procedures=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01HJ369QB990HH38TRQESQVFWN=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 single-dashboard%E2%80%94apk-preparation=single-dashboard-apk-preparation h_01HJ369QB9V3W9R3EB6SJSNBED=single-dashboard-apk-preparation single-dashboard%E2%80%94attribution-links=single-dashboard-attribution-links h_01HJ369QB9H3J6E892X4V15AYJ=single-dashboard-attribution-links h_01K5EJP59771926PMZBRC0C2AB=%E6%B3%A8%E6%84%8F-1 dashboard-per-store%E2%80%94apk-preparation=dashboard-per-store-apk-preparation h_01HJ369QB9SP4DHZM5JB0RKEWG=dashboard-per-store-apk-preparation dashboard-per-store%E2%80%94adding-the-app=dashboard-per-store-adding-the-app h_01HJ369QB9X58DVBTWVWD0GCAV=dashboard-per-store-adding-the-app testing%E2%80%94both-dashboard-options=testing-both-dashboard-options h_01HJ369QB97FN9BJKD9WRW99YG=testing-both-dashboard-options nonorganic-installs=%E9%9D%9E%E3%82%AA%E3%83%BC%E3%82%AC%E3%83%8B%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB h_01HJ369QB93A3ZZFAF0JAEXFRR=%E9%9D%9E%E3%82%AA%E3%83%BC%E3%82%AC%E3%83%8B%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB organic-installs=%E3%82%AA%E3%83%BC%E3%82%AC%E3%83%8B%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB h_01HJ369QB9SA05Y8VES8DD1FY4=%E3%82%AA%E3%83%BC%E3%82%AC%E3%83%8B%E3%83%83%E3%82%AF%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB expected-results=%E6%9C%9F%E5%BE%85%E3%81%95%E3%82%8C%E3%82%8B%E7%B5%90%E6%9E%9C h_01HJ369QBAJADS4SMSDPKK9RHW=%E6%9C%9F%E5%BE%85%E3%81%95%E3%82%8C%E3%82%8B%E7%B5%90%E6%9E%9C additional-features=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%A9%9F%E8%83%BD h_01HJ369QBAQ49ACSG3VEGSH7D4=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%A9%9F%E8%83%BD h_01HJ369QBA1XVMZD4G019T2S9W=driving-users-to-the-amazon-app-store-from-facebook h_01HJ369QBA2WDAZNNPRRWA3MRT=getting-the-data-appsflyer-reports referrer-implementation%E2%80%94thirdparty-android-app-stores=referrer-implementation-thirdparty-android-app-stores h_01HJ369QBA4D0SG9MQE6MXB0DH=referrer-implementation-thirdparty-android-app-stores 01JBKT1E0YA06EKW27VR1DH861=3rd-party-raw-data troubleshooting=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 01JBKV47A5YJXKYHWA7H8NQAAF=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 installs-attributed-to-the-default-app=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%8C%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A7%E8%A8%88%E6%B8%AC%E3%81%95%E3%82%8C%E3%82%8B h_01HJ369QBANRCTCFKTGK8BTQEC=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%8C%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A7%E8%A8%88%E6%B8%AC%E3%81%95%E3%82%8C%E3%82%8B traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HJ369QBAJA87QJNTYNWYX82N=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
