---
title: Google Play Installを使用したプリロードキャンペーンの計測
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-alina-koifman
    - Marketers
    - Mobile Attribution
  created_at: '2021-07-25T11:31:06Z'
  edited_at: '2026-11-18T16:44:48Z'
  id: 4404557237649
  locale: ja
  section: Attribution scenarios
  section_id: 6551328497041
  url: https://support.appsflyer.com/hc/ja/articles/4404557237649
---
> **概要：** AppsFlyerは、Google Play Auto Install（PAI）を使用して、プリロードキャンペーンによるインストールを計測します。このキャンペーンでは、マーケティング担当者がモバイルキャリアやアプリの発見・導入を促すパートナーと契約し、ユーザーが初めてデバイスの電源を入れた際にアプリがプリロードされるようにします。**注意**：この計測方法は、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-factory-preinstall-using-manifest-android">APKのプリインストール計測</Anchor>とは異なります。

<div id="pai-preload-attribution" />

## PAIによるプリロード計測

プリロードキャンペーンでは、デバイスメーカー（OEM）、モバイルキャリア、アプリの発見・導入を促すパートナーが、デバイスの初回アクティベーション時にアプリがダウンロードされるよう、プリロードを設定します。

広告主は、オンラインキャンペーンを実施せずに、多くのユーザーにリーチできる可能性があります。

3つあるプリロード計測方法の1つであるGoogle Play Auto Install（PAI）を使用すると、プライバシーに配慮しながら、プリロードキャンペーンの成果を正確に計測できます。この方法では、デバイスやユーザーの識別子とは独立して生成されるGoogle Playリファラを使ってマッチングするため、ユーザーのプライバシーを保護しながら、確定的なアトリビューション結果を得られます。

AppsFlyerでは、プリロード計測が最優先されます。そのため、ユーザーが初めてアプリを起動するまでに他のキャンペーンに接触しても、インストールはプリロードキャンペーンの成果として計測されます。その他の接触は、アシストインストールとして扱われます。

<div id="note" />

> 📘 **注意**
>
> ［プリロードとクリックの計測優先度を同一にする］設定は、Google PAIには適用されません。

<div id="flow" />

### 計測の流れ

1. 新しいデバイスが初めてアクティベートされると、プリロードパートナーが設定したルールに従い、指定のアプリがGoogle Playから自動的にインストールされます。
2. ユーザーがプリロードされたアプリを初めて起動します。
3. AppsFlyer SDKがGoogle PlayリファラAPIに問い合わせます。
4. AppsFlyerが、取得したデータに基づいてアトリビューションを行います。

<Image align="center" alt="PAI-attribution-flow_en-us.png" src="https://files.readme.io/c7f02a0a6637e9c73e9a39f97e71d5d37d8d2712b458735cd87b4b245ad0fccb-small-4404791877649.png" />

<div id="data-availability" />

### 利用可能なデータ

Google Play Auto Install（PAI）のプリロードキャンペーンの成果データは、次の場所で確認できます。

* オーバービューダッシュボードと集計レポート：プリロードパートナー（メディアソース）別、キャンペーン別に集計されます。
* ローデータレポート。

ローデータには、次の項目が含まれます。

* Media\_source = パートナーID
* Match\_type = preload\_pai
* Campaign\_name = preload campaign by `<preloadpartner ID>`

<div id="set-up-google-play-auto-install-pai-preload-attribution" />

### Google Play Auto Install（PAI）によるプリロード計測の設定

**PAIによるプリロード計測を設定するには、次の手順に従います。**

1. AppsFlyerのサイドメニューで、［**連携**］>［**連携中のパートナー**］を選択します。
2. プリロードパートナーを選択します。
3. ［**プリロード計測**］をオンにします。
4. ［**プリロードのルックバック期間**］を設定します。

   <div id="note-1" />

   > 📘 **注意**
   >
   > Googleによるリファラデータの保持期間は、最大90日間です。 PAIのルックバック期間は、90日以内に設定してください。 UI上では最大180日まで設定できますが、90日を超えるデータはGoogleから取得できません。

5. ［**連携設定を保存**］をクリックします。
6. キャンペーンを計測する準備が整ったことを、プリロードパートナーに伝えます。

<div id="partners-supporting-google-play-auto-install-pai-preload-campaigns" />

### Google Play Auto Install（PAI）のプリロードキャンペーンに対応するパートナー

<table><thead><tr><th rowspan="2">パートナー</th><th rowspan="2">PID</th></tr></thead><tbody><tr><td><p>Xiaomi</p></td><td><span>xiaomipai_int</span></td></tr><tr><td><p>Transsion</p></td><td><span>shalltrypai_int</span></td></tr><tr><td><p>Oppo</p></td><td><span>oppopaipreinstall_int</span></td></tr><tr><td><p>Vivo</p></td><td><span>vivootapreload_int</span></td></tr><tr><td><p>TCL</p></td><td><span>tclpai_int</span></td></tr><tr><td><p>Motorola</p></td><td><span>motorola_int</span></td></tr><tr><td><p>MITV</p></td><td><span>mitvpai_int</span></td></tr><tr><td><p>ZTE</p></td><td><span>ztepai_int</span></td></tr><tr><td><p>Lenovotab</p></td><td><span>lenovotabpai4p_int</span></td></tr><tr><td><p>KDDI Pre-Install</p></td><td><span>kddipai_int</span></td></tr></tbody></table>

<div id="note-2" />

> 📘 **注意**
>
> 注意：代理店は、クライアントのプリロードキャンペーンを有効にできません。

<div id="postbacks-for-preload-partners" />

## プリロードパートナーへのポストバック

プリロードパートナーは、AppsFlyerとの連携の一環として、AppsFlyerから受信するポストバックの内容と送信先のエンドポイントを定義します。

ポストバックに含まれるマクロには、ユーザーに関連するデータが格納されます。利用可能なマクロは、次の表を参照してください。

* **データソース**：データの取得元を示します。
  * **SDK**：アプリに実装されたAppsFlyer SDK、またはサーバー間API。
  * **AppsFlyer**：AppsFlyerによる処理後のデータ。

| プリロードパートナー向けポストバックマクロ（パラメータ名） | データソース | 説明 |
| --- | --- | --- |
| app\_name | SDK | 広告主が設定したアプリ名 |
| country\_code | AppsFlyer | ISO 3166（alpha-2）に準拠した国コード。例：US、CN。 |
| install\_time | SDK | インストールのタイムスタンプ |
| language | SDK | デバイスのOSで設定され、デバイスから送信される言語（ロケール）。 |
| app\_id | SDK | AppsFlyer上のアプリを一意に識別するID |
| app\_version | SDK | アプリ開発者がアプリのコード内で設定したアプリのバージョン |
| device\_type | SDK | デバイスの製品モデル名。例：SM-GM284、iPhone7 |
| os\_version | SDK | デバイスのOSバージョン |

<div id="postback-example" />

#### ポストバックの例

```http
http://YourCompanyDomain.com?pid=(preinstall_partner)&app_name=(app-name)&app_id=(app-id)&install_time=(install-unix-ts)
```

<div data-zendesk-anchors="pai-preload-attribution=pai%E3%81%AB%E3%82%88%E3%82%8B%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC h_01HEJG4FHSGJDZ77Y281F7SG4R=pai%E3%81%AB%E3%82%88%E3%82%8B%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC h_01K8XBQ3YKJ8KBMPMAAMBZP25E=%E6%B3%A8%E6%84%8F pai-preload-attribution-flow=%E8%A8%88%E6%B8%AC%E3%81%AE%E6%B5%81%E3%82%8C h_01HEJG4FHSF8X1TEMMNJBYP71Z=%E8%A8%88%E6%B8%AC%E3%81%AE%E6%B5%81%E3%82%8C campaign-performance-data-availability=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E3%83%87%E3%83%BC%E3%82%BF h_01HEJG4FHSCMPJM5TRNSPNDHVN=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E3%83%87%E3%83%BC%E3%82%BF run-preload-referrer-campaigns=google-play-auto-installpai%E3%81%AB%E3%82%88%E3%82%8B%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HEJG4FHS7E5JZT2BBYG2BNEK=google-play-auto-installpai%E3%81%AB%E3%82%88%E3%82%8B%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01K8XBJ9EJ38ST3KAFF879ZQ1H=%E6%B3%A8%E6%84%8F-1 partners-supporting-preload-referrer-campaigns=google-play-auto-installpai%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC h_01HEJG4FHSNEGR7R9VCSDT9TSZ=google-play-auto-installpai%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC h_01K8XBVZJGG59K3XJ8R346X9FH=%E6%B3%A8%E6%84%8F-2 postbacks-for-preload-partners=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HEJG4FHSKD7DY6W7W65YBMGN=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF preload-postback-example=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E4%BE%8B h_01HEJG4FHSBFB456Z752HFC8KN=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E4%BE%8B" />
