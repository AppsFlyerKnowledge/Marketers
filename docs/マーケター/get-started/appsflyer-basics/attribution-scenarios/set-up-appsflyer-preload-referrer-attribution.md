---
title: AppsFlyerのプリロードリファラ計測の設定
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
  created_at: '2022-03-02T09:54:10Z'
  edited_at: '2026-11-18T16:44:58Z'
  id: 4543811207313
  locale: ja
  section: Attribution scenarios
  section_id: 6551328497041
  url: https://support.appsflyer.com/hc/ja/articles/4543811207313
---
> **概要：** AppsFlyerは、プリロードリファラを使用して、プリロードキャンペーンによるインストールを計測します。このキャンペーンでは、マーケティング担当者がデバイスメーカー（OEM）、モバイルキャリア、アプリの発見・導入を促すパートナーと契約し、工場出荷時、またはユーザーが初めてデバイスの電源を入れた際にアプリをプリロードします。

<div id="overview" />

## 概要

プリロードキャンペーンでは、デバイスメーカー（OEM）、モバイルキャリア、アプリの発見・導入を促すパートナーが、ユーザーの手に届く前のデバイスにアプリをプリロードします。 OEMが工場で行う場合もあれば、サービス提供者がデバイスの初回アクティベーション時に行う場合もあります。

広告主は、オンラインキャンペーンを実施せずに、多くのユーザーにリーチできる可能性があります。

プリロードリファラによる計測は、3つある<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#preload-campaigns">プリロード計測方法</Anchor>の1つです。プライバシーに配慮しながら、プリロードキャンペーンの成果を正確に計測できます。この方法では、デバイスやユーザーの識別子とは独立して生成されるリファラを使ってマッチングするため、ユーザーのプライバシーを保護しながら、確定的なアトリビューション結果を得られます。

このソリューションには、次の特徴があります。

* アプリの更新や再ダウンロードにもシームレスに対応します。
* デバイスの初回アクティベーションからアプリの初回起動までの状況を把握・計測できます。これにより、特定のパートナーがアプリをプリロードしたデバイスのうち、何台がアクティベートされ、その後いつアプリが初めて起動されたかを確認できます。

<div id="partners-supporting-preload-referrer-campaigns" />

## プリロードリファラキャンペーンに対応するパートナー

この記事の情報は、次の表に記載されたパートナーと連携している広告主を対象としています。

<table><thead><tr><th rowspan="2">パートナー</th><th rowspan="2">PID</th><th colspan="2">プリロードリファラキャンペーンの方式 <a href="./set-up-appsflyer-preload-referrer-attribution#プリロードリファラで利用できる方式"><span>詳細はこちら</span></a> </th></tr><tr><th>プリロード</th><th>クリックによるダウンロード</th></tr></thead><tbody><tr><td><a href="#samsungのプリロードリファラ">Samsung</a></td><td>samsung_int</td><td><span>✓</span></td><td> </td></tr><tr><td>Digital Turbine On Device</td><td>digitalturbine_int</td><td><span>✓</span></td><td>近日対応予定</td></tr><tr><td>Aura from Unity</td><td>aura_int</td><td><span>✓</span></td><td>近日対応予定</td></tr><tr><td>Appnext</td><td>appnext_int</td><td><span>✓</span></td><td>近日対応予定</td></tr><tr><td>Glance<br/> </td><td>glance_int</td><td><span>✓</span></td><td><span>✓</span></td></tr></tbody></table>

<div id="preload-referrer-options" />

## プリロードリファラで利用できる方式

リファラを使用すると、プリロード、またはクリックによるダウンロードで発生したインストールを計測できます。詳しくは、次の表を参照してください。

AppsFlyerでは、プリロード計測が最優先されます。そのため、ユーザーが初めてアプリを起動するまでに他のキャンペーンに接触しても、インストールはプリロードキャンペーンの成果として計測されます。その他の接触は、アシストインストールとして扱われます。**注意**：プリロードによる接触と他の接触の計測優先度を同一にすることもできます。この設定では、確定的なクリックとプリロードによる接触のアトリビューション優先度が、プリロードのルックバック期間全体で同一になります。そのため、プリロードキャンペーンよりも、別の広告接触が優先されて成果として計測される場合があります。

| リファラの方式 | 説明 | ユーザー獲得インストールのローデータに表示されるマッチタイプ |
| --- | --- | --- |
| プリロード | <ul><li>工場出荷時、またはデバイスの初回アクティベーション時にアプリをプリロードします。または、デバイスの初回アクティベーション時に、設定ウィザードでユーザーにアプリのダウンロードを促します。</li><li>デバイスの電源が初めて入れられた際に、クリックに相当するプリロードイベントがAppsFlyerに送信されます。</li><li>ユーザーがアプリを初めて起動した時点で、アトリビューションが行われます。</li><li>プリロードイベントのアトリビューション優先度が最も高くなります（優先度を同一にする設定がオンの場合を除きます）。</li></ul> | `preload_rfr` |
| クリックによるダウンロード | <ul><li>デバイスの利用開始後に、プッシュ通知やパートナーが提供する代替ストアなどを通じて、アプリがインストールされます。</li><li>ユーザーが広告やプッシュ通知に反応すると、アプリストアへのリダイレクトを経ずに、アプリがデバイスに自動的にダウンロード・インストールされます。</li><li>AppsFlyerのラストクリック優先ルールに基づいて、アトリビューションが行われます。</li></ul> | `af_referrer` |

<div id="view-preload-attribution-data" />

## プリロード計測データの確認

プリロード、またはクリックによるダウンロードを利用したキャンペーンの成果データは、次の場所で確認できます。

* **オーバービューダッシュボード：** 接触は、集計レポートとダッシュボードでクリックとしてカウントされます。データは、プリロードパートナー（メディアソース）別、キャンペーン別に集計されます。
* **ローデータ：** 接触データは、Data Lockerでのみ取得できるクリックレポートで確認できます。 original URL項目に記録され、af\_engagement\_typeパラメータの値がpreloadまたはclick\_to\_downloadであることから識別できます。インストールのローデータに表示されるマッチタイプについては、前のセクションの表を参照してください。

<div id="set-up-preload-referrer-attribution" />

## プリロードリファラ計測の設定

**前提条件：**

* AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-android-sdk-release-notes">Android SDK 6.10.1以降</Anchor>を実装します。
* AppsFlyerのプリロードパートナーと契約します。

**プリロードリファラ計測を設定するには**：

1. AppsFlyerのサイドメニューで、［**連携**］>［**パートナー連携**］>［**連携中のパートナー**］を選択します。
2. プリロードパートナーを選択します。
3. ［**連携**］タブで、［**プリロード計測**］をオンにします。  
   <Image align="center" alt="" src="https://files.readme.io/d2c08125ca318b4bde60b51668692f21b88e292ca1b3f4fef54b77df779815cb-15585078780433.png" width="538px" />
4. ［**プリロードのルックバック期間**］を設定します。設定可能な範囲：1〜180日。
5. ［任意］［**プリロードとクリックの計測優先度を同一にする**］をオンにします。  
   この設定により、確定的なクリックとプリロードのアトリビューション優先度が同一になります。プリロードリファラによる接触からインストールまでの間に確定的なクリックが記録された場合は、プリロードリファラが優先される代わりに、通常のラストタッチのルールに従って、そのクリックの成果として計測されます。
6. ［**連携設定を保存**］をクリックします。
7. キャンペーンを計測する準備が整ったことを、プリロードパートナーに伝えます。

<div id="samsung-preload-referrer" />

## Samsungのプリロードリファラ

SamsungのプリロードリファラとAppsFlyerの連携により、アプリの初回ダウンロードから初回起動までの状況を詳しく把握し、ユーザー行動への理解を深められます。

<div id="set-up-samsung-preload-referrer-attribution" />

### Samsungのプリロードリファラ計測の設定

Samsungのプリロードリファラ計測を設定するには、[プリロードリファラの共通設定手順](#プリロードリファラ計測の設定)を参照してください。

<div id="traits-and-limitations" />

### 仕様と制限事項

Samsungのプリロードリファラに固有の仕様は、次のとおりです。

| 項目 | 説明 |
| --- | --- |
| 連携名 | samsung\_int |
| SDKバージョン | v6.16.0 |
| マッチタイプ | `preload_rfr` |
| オーバービューダッシュボード | 接触は、集計レポートとダッシュボードでクリックとしてカウントされます。データは、プリロードパートナー（メディアソース）別、キャンペーン別に集計されます。 |
| ローデータレポート | <ul><li>接触データは、Data Lockerでのみ取得できるクリックレポートで確認できます。</li><li>Samsungのプライバシー上の制限により、インストールレポートのoriginal URL項目にはプリロードイベントが含まれません。</li><li>`af_engagement_type`パラメータの値が`preload`であることから識別できます。</li></ul> |

<div data-zendesk-anchors="appsflyer-preload-referrer-attribution=%E6%A6%82%E8%A6%81 h_01HEKAF7K41PH189PSCKBRF070=%E6%A6%82%E8%A6%81 partners-supporting-preload-referrer-campaigns=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC h_01HEKAF7K5CWX2P9TY8M0MTQAM=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC preload-referrer-options=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E6%96%B9%E5%BC%8F h_01HEKAF7K4H3HNAMEYM6C58Y29=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E6%96%B9%E5%BC%8F view-preload-attribution-data=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01HEKAF7K4GJDDPHCFTTC75YBS=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E8%A8%88%E6%B8%AC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D set-up-preload-referrer-attribution=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HEKAF7K41RBRVXC6GF6PCN3Y=%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A samsung-preload-referrer=samsung%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9 h_01JCB6K81QRK2NM983SJBYD9M3=samsung%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9 set-up-samsung-preload-referrer-attribution=samsung%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A h_01M2JCPMNY1ZACWQTDDGZCF2X9=samsung%E3%81%AE%E3%83%97%E3%83%AA%E3%83%AD%E3%83%BC%E3%83%89%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E8%A8%88%E6%B8%AC%E3%81%AE%E8%A8%AD%E5%AE%9A traits-and-limitation=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01JDPYAV86PT14C91ZQ2D9XTZ2=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
