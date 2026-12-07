---
title: CTV・PC・コンソールのアトリビューションの仕組み
metadata:
  keywords:
    - Attribution
    - Advertisers
    - Developers
    - CTV
    - Marketers
    - CTV Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - CTV Attribution
  created_at: '2021-07-15T11:30:45Z'
  edited_at: '2026-11-18T16:46:25Z'
  id: 4404083608849
  locale: ja
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/ja/articles/4404083608849
---
> **At a glance:** CTV、PC、コンソールのアトリビューションの仕組みを説明します。これらのデバイスを対象としたキャンペーンのアトリビューションデータとイベントデータをAppsFlyerで受信できるようにします。

<Image align="center" alt="CTV・PC・コンソール向けAppsFlyerクロスプラットフォームアトリビューションの構成図" src="https://files.readme.io/7fc57fd80ad86bb173bcf81581b9fe8b4625ed2a044d302a6d72194560019e81-4410336840977.png" width="471px" />

<div id="the-appsflyer-cross-platform-solution" />

## AppsFlyerのクロスプラットフォームソリューション

デジタル環境が多様化する現在、ユーザーの獲得や事業の成長を担う担当者には、複数のデバイスやプラットフォームを利用する消費者にどうリーチするかという課題があります。従来の計測手法では、プラットフォームをまたぐユーザージャーニーの全体像を十分に把握できません。マーケティング施策の効果を把握し、データに基づいて判断するには、クロスプラットフォーム計測が欠かせません。

AppsFlyerは、従来のモバイルアトリビューションツールを補完する包括的なクロスプラットフォームソリューションを提供しています。ユーザーが複数のプラットフォームやデバイスを利用する場合でも、マーケティング施策の効果を正確に計測し、アトリビューションを行えます。このソリューションは、CTV、PC、コンソールを対象としています。

広告主は、広告を表示するプラットフォームと同じプラットフォームのアプリも、異なるプラットフォームのアプリも宣伝できます。たとえば、Steam上でSteamアプリの広告を表示できます。また、Google Adsなどを通じて、PCのWeb上でSteamアプリの広告を表示することも可能です。 <span id="tv-screens"></span>CTVキャンペーンは、テレビ画面やテレビに類するディスプレイに広告を配信するキャンペーンを指します。

広告主は、どのようなマーケティング戦略でも、AppsFlyerと連携することで、CTV、PC、コンソールのアプリインストールやインストール後のイベントにつながった流入元（非オーガニックまたはオーガニック）とキャンペーンについて、アトリビューションデータとパフォーマンスの計測結果を取得できます。マーケターはこれらのデータを活用し、ユーザーの生涯価値（LTV）の算出や、マーケティング施策の効果測定・最適化を行います。 <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">AppsFlyerのアトリビューションについて詳しく見る</Anchor>

<div id="supported-platforms" />

### 対応プラットフォーム

<table><thead><tr><th rowspan="2">プラットフォーム</th><th colspan="2">AppsFlyerとの連携方法</th></tr><tr><th>S2S</th><th>SDK</th></tr></thead><tbody><tr><td>Android TV</td><td><span>-</span></td><td><span>✓</span></td></tr><tr><td>tvOS (Apple TV)</td><td><span>-</span></td><td><span>✓</span></td></tr><tr><td>MacOS</td><td><span>-</span></td><td><span>✓</span></td></tr><tr><td>Amazon Fire TV</td><td><span>-</span></td><td><span>✓</span></td></tr><tr><td>Chromecast</td><td><span>-</span></td><td><span>✓</span></td></tr><tr><td>Roku</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>Vizio</td><td><span>✓</span></td><td><span>-</span></td></tr><tr><td>Samsung</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>LG</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>PlayStation</td><td><span>✓</span></td><td><span>-</span></td></tr><tr><td>Vidaa</td><td><span>✓</span></td><td><span>-</span></td></tr><tr><td>Steam</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>Native PC</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>Meta Quest (Oculus)</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>Epic Games</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>Nintendo Switch</td><td><span>✓</span></td><td><span>-</span></td></tr><tr><td>Xbox</td><td><span>✓</span></td><td><span>-</span></td></tr></tbody></table>

<div id="integrate-with-ad-networks-that-support-specified-ctv-pc-and-console-platforms" />

### CTV・PC・コンソールの各プラットフォームに対応したアドネットワークとの連携

<Anchor target="_blank" href="/marketers/ja/docs/partner-integrations">パートナー連携</Anchor>で、CTV、PC、コンソールに広告を表示するアドネットワークとの連携を設定します。

<div id="cross-platform-attribution-flows" />

## クロスプラットフォームアトリビューションの流れ

CTV、PC、コンソールのアプリを宣伝する場合、広告の表示・クリックからAppsFlyerによるアトリビューションまでの流れには、次の種類があります。いずれもすべてのプラットフォームに共通します。

* ダイレクトアトリビューションリンク
* クロスプラットフォームOneLinkリンク
* セルフレポーティングネットワーク（SRN。セルフアトリビューティングネットワーク［SAN］とも呼ばれます）
* クロスプラットフォーム向けランディングページ

各アプリ・広告主・プラットフォームでは、これらの方式を1つ、または複数組み合わせて導入できます。以降のセクションでは、各方式の流れと用途を説明します。

<Accordion title="ダイレクトアトリビューションリンク">

ダイレクトアトリビューションリンクは、単一のプラットフォーム上の特定のアプリに対して、リダイレクトとアトリビューションを行うAppsFlyerのリンクです。主に次の場合に使用します。

* 広告の表示元と誘導先が同じプラットフォームの場合。広告を表示するプラットフォームと、アプリが動作するプラットフォームが同じケースです。たとえば、Samsung TV上でSamsung TVアプリの広告を表示する場合が該当します。確率モデリングと確定的マッチングの両方に対応しています。リンクに<Anchor target="_blank" href="/marketers/ja/docs/about-device-identifiers#ctvpcコンソールアプリのデバイス識別子">対応するID</Anchor>が含まれている場合は、確定的マッチングを行います。
* 広告の表示元と誘導先のプラットフォームの組み合わせを問わず、誘導先のアプリ・プラットフォームがあらかじめ決まっている場合。たとえば、PCのWebランディングページに、特定のプラットフォームのストア・マーケットプレイスに誘導するボタンを1つ以上含む広告を表示する場合が該当します。アトリビューションには確率モデリングを使用します。

 アトリビューションの流れを次の図に示します。

<Image align="center" alt="CTVのアトリビューションの流れ ｜ ダイレクトアトリビューションリンク" src="https://files.readme.io/2af32b096faa381843040314c9c183056256d03a7e2e6095e72a59bb7211727f-19374976446225.png" />

ダイレクトアトリビューションリンクは、あらかじめ指定したプラットフォームのアプリを対象とし、誘導先も1つに決まっているため、URLには必ずアプリIDとプラットフォームの情報を含めます。

ダイレクトアトリビューションリンクの例：`https://engagements.appsflyer.com/v1.0/c2s/click/app/steam/1234561?&af_media_source=game_media_source&af_campaign=campaign_yellow&af_campaign_id=1234&af_ad=game_ad_name&af_adset=game_adset_name&af_r=https%3A%2F%2Fstore.steampowered.com%2Fapp%2F1176160%2FSpace_Wars%2F`

<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links#アトリビューションリンク">ダイレクトアトリビューションリンクの設定方法をご覧ください</Anchor>。

</Accordion>

<Accordion title="クロスプラットフォームOneLinkリンク">

クロスプラットフォームOneLinkリンクは、広告を表示するプラットフォームと誘導先のプラットフォームが異なる場合に、ユーザーの誘導とアトリビューションを行います。ユーザーは、あるプラットフォームでモバイルアプリの広告を見た後、別のプラットフォームで行動を続けます。

例：

* CTVからモバイルへの誘導。ユーザーがRokuデバイスでモバイルアプリの広告を見ます。その後、AndroidまたはiOSのアプリをインストール、または起動します。
* PCのWebからコンソールへの誘導。ユーザーがPCのWeb上でゲームの広告を見ます。その後、PlayStation、Xbox、SteamなどのPC・コンソールのプラットフォームで行動を続けます。

クロスプラットフォームOneLinkリンクで使用できるアトリビューション方式は、IPアドレスに基づく確率モデリングのみです。そのため、複数のユーザーによる複数のインストールを、同じインプレッションの成果として計測できます。アトリビューションの流れを次の図に示します。

誘導先となり得るアプリ・プラットフォームは、すべてOneLinkテンプレートで設定します。このため、クロスプラットフォームOneLinkリンクのURLには、特定のアプリIDやプラットフォームの情報を含めません。代わりに、誘導先となり得るすべてのアプリ・プラットフォームを設定したテンプレートのIDをURLに含めます。

クロスプラットフォームOneLinkリンクの例：

```
https://impressions.onelink.me/ch/AG7A?pid=game_media_source&c=game_landing_page&af_ad=game_ad_name&af_adset=game_adset_name&af_xplatform=true
```

<Anchor target="_blank" href="/marketers/ja/docs/set-up-cross-platform-links-for-multi-device-campaigns">クロスプラットフォームOneLinkリンクの設定方法</Anchor>

</Accordion>

<Accordion title="SRN">

ダイレクトアトリビューションリンクとクロスプラットフォームOneLinkリンクでは、AppsFlyerがURLに含まれるデータを使用して、インストールのアトリビューションを行います。一方、セルフレポーティングネットワーク（SRN。セルフアトリビューティングネットワーク［SAN］とも呼ばれます）は、AppsFlyerからインストールの通知を受けると、デバイスIDを使用して独自にアトリビューションを行います。

SRNへのアトリビューションには、確定的マッチングを使用します。広告主がSRNと連携している場合、アトリビューションは次の図の流れで行われます。

<Image align="center" alt="CTVのアトリビューションの流れ ｜ SRN" src="https://files.readme.io/ba0d84643aefd6a20e95c8aca9424affea8169c95ccc428ddf3d35bb8787a67c-19374961372945.png" />

現在、SRNアトリビューションは、広告の表示元と誘導先が同じプラットフォームの場合にのみ対応しています。つまり、タッチポイント（クリックまたはインプレッション）とインストールが同じプラットフォームで発生する必要があります。たとえば、Roku CTVで発生したインストールをRoku Endemic Media（RokuのSRN）に照会し、Rokuデバイスでのインプレッションが確認された場合が該当します。インプレッションがモバイルなど別のプラットフォームで発生していた場合は、アトリビューションの対象になりません。

将来的には、SRNアトリビューションがプラットフォームの組み合わせを問わず利用できるようになり、より包括的なクロスプラットフォームアトリビューションが可能になるかもしれません。

</Accordion>

<Accordion title="クロスプラットフォーム向けランディングページ">

クロスプラットフォーム向けランディングページは、プラットフォームをまたぐ一般的なユーザージャーニーやマーケティング施策の導線に対応するためのものです。主にゲームアプリで使用されます。ランディングページでAppsFlyer Smart Scriptを実行し、Webからアプリへのアトリビューションを行います。これにより、CTV、PC、コンソール、モバイルなど、どのプラットフォームで発生したインストールでも、Webに表示された広告の成果として計測できます。

クロスプラットフォーム向けランディングページのSmart Scriptは、受信リンク（Web広告に設定されたリンク）を使用して、次の2つの処理を行います。これにより、インストールを元のメディアソースとWeb広告の成果として計測します。

* AppsFlyerにインプレッションを送信するクロスプラットフォームOneLinkリンクを生成します。これにより、AppsFlyerはインプレッションを記録し、その後に発生するユーザーのインストールのアトリビューションに使用できます。インプレッションは、ランディングページが開かれた時点で送信されます。ユーザーがボタンをクリックせずにランディングページを離れ、その後、自分でアプリをダウンロードしてインストールした場合も、そのインプレッションの成果として計測されます。
* アプリ・プラットフォームごとにダイレクトアトリビューションリンクを生成します。ユーザーがこれらのリンクをクリックすると、対応するプラットフォームのアプリストアに誘導されます。その後、アプリをダウンロードしてインストールすると、そのインストールがクリックの成果として計測されます。

ランディングページは、確率モデリングと確定的マッチング（リンクにIDが含まれる場合）の両方のアトリビューション方式に対応しています。確率モデリングでは、複数のユーザーによる複数のインストールを、同じインプレッションの成果として計測できます。アトリビューションの流れを次の図に示します。

<Image align="center" alt="CTVのアトリビューションの流れ ｜ ランディングページ" src="https://files.readme.io/28e4d14d14532332027e5d429ac3f95c8d4d451d94125e399cfb9ad04727b278-19374961376529.png" />

例：

1. PC、モバイル、Epic、Steamでダウンロードしてプレイできるゲームアプリがあるとします。
2. このアプリをWeb広告で宣伝します。
3. ユーザーが、検索連動型広告やソーシャルメディアのプロモーションなど、Web上で広告を見ます。
4. ユーザーが広告をクリックすると、PC、モバイル、Epic、Steamそれぞれのダウンロードボタンがあるランディングページに誘導されます。
5. ランディングページではAppsFlyer Smart Scriptが動作し、次の処理を行います。
6. 受信リンク（Webからランディングページにユーザーを誘導したリンク）から、クエリパラメータやUTMパラメータ、またはデフォルト値など、メディアソース、キャンペーン、広告などを特定するための重要な情報を取得します。
7. これらの情報を使用してインプレッションを生成し、AppsFlyerに送信します。
8. 各プラットフォームのダウンロードボタン用の送信リンクを生成します。
9. ユーザーがいずれかのダウンロードボタンをクリックすると、対応するプラットフォームのアプリストアに誘導され、アプリをダウンロードして起動します。
10. インストール・初回起動がインプレッションと照合され、元のWeb広告を表示したメディアソースの成果として計測されます。

関連情報：

* <Anchor target="_blank" href="https://appsflyersdk.github.io/appsflyer-sample-app-smartscript-demo-page/">クロスプラットフォーム向けランディングページのサンプル</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/cross-platform-landing-pages-with-smart-script">Smart Scriptを使用したクロスプラットフォーム向けランディングページの設定方法</Anchor>

</Accordion>

<div id="data-availability" />

## データの取得方法

CTV、PC、コンソールのデータには、インストールデータに加え、サブスクリプション、アプリ内購入、広告収益化に基づいて、非オーガニックユーザーとオーガニックユーザーの生涯価値（LTV）を把握するためのアプリ内イベントデータが含まれます。 LTV指標は、アトリビューション日から現在までを対象に算出されます。

データは次の方法で取得できます。

* 概要ダッシュボードで集計データを確認できます。
* ローデータは次の方法で取得できます。
  * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-data-via-data-locker">Data Locker</Anchor>
  * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-export-page">データ出力</Anchor>
  * <Anchor target="_blank" href="/marketers/ja/docs/pull-api-raw-data">Pull API</Anchor>
* CTVからモバイルへの誘導など、**クロスプラットフォームキャンペーンのインプレッション**は、アプリ単位のダッシュボードには表示されません。 CTVの1つのインプレッションから複数のモバイルコンバージョンが発生することがあり、インプレッション数をアプリごとに正確に配分できないためです。インプレッションの合計数を確認するには、<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-data-via-data-locker">Data Lockerのクロスプラットフォームエンゲージメントレポート</Anchor>を使用してください。

<div id="note" />

> 📘 **注意**
>
> AndroidおよびiOSを搭載したプラットフォームでは、<Anchor target="_blank" href="/marketers/ja/docs/aggregated-and-analytics-reporting-overview">集計データレポート</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータレポート</Anchor>の提供範囲はモバイルアプリと同じです。

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| リアトリビューション期間 | CTV、PC、コンソールでは、リアトリビューション期間は、設定した休眠期間（デフォルトは90日）に基づきます。 |
| 再インストール後のイベント | 初回インストールの成果として計測されます。<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#attributed-to-the-first-install">詳しく見る</Anchor> |
| リターゲティング | <ul><li>リアトリビューション：すべてのプラットフォームで対応しています。</li><li>リエンゲージメント：Android、iOS、Windows Phone、Webサイト以外のプラットフォームで対応しています。具体的には、CTV、PC、コンソールのアプリが該当します。</li></ul> |
| アトリビューション方式 | <Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#アトリビューション方法">CTV・PC・コンソールのアトリビューション方式を見る</Anchor> |
| 通貨 | 米ドル、またはAppsFlyerのアプリ設定で指定した通貨 |
| タイムゾーン | UTC |
| コストデータ | これらのプラットフォームのアプリでは、<Anchor target="_blank" href="/marketers/ja/docs/import-cost-data">コストインポート</Anchor>のメールアップロード方式でコストデータをインポートします。<br /><br />また、次のプラットフォームでは、Google、Meta、TikTokのデータをAPI経由で取得することも可能です。<ul><li>Steam</li><li>Native PC</li><li>Smart Cast</li><li>Windows Phone</li><li>Tizen</li><li>Quest</li></ul> |
| データの更新頻度 | マイダッシュボードでは、CTV、PC、コンソールのインストール、リエンゲージメント、リアトリビューションの各指標は、AI向けに最適化したデータパイプラインから提供されます（2026年7月21日～8月10日に移行）。このため、これらのプラットフォームの対象指標は、継続的に更新されるのではなく、一定の遅延を伴って表示されるようになりました。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/my-dashboards#traits-and-limitations">マイダッシュボードの仕様と制限事項</Anchor>をご覧ください。 |

</Accordion>

<div data-zendesk-anchors="about-ctv-attribution=appsflyer%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 01H7ZRK7PCNZG54ZQ0804HMR38=appsflyer%E3%81%AE%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%BD%E3%83%AA%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 list-of-supported-ctv-and-gaming-device-types=%E5%AF%BE%E5%BF%9C%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0 01H7ZRK7PCP1KWRX1A5K81F4KR=%E5%AF%BE%E5%BF%9C%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0 list-of-specified-platforms=ctvpc%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%AE%E5%90%84%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA h_01JMA8F9F6M2MZFNRXFQWJF8B8=ctvpc%E3%82%B3%E3%83%B3%E3%82%BD%E3%83%BC%E3%83%AB%E3%81%AE%E5%90%84%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%A8%E3%81%AE%E9%80%A3%E6%90%BA crossplatform-attribution=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C 01H8EHHJNBA8NKMX2C8RSV7P31=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E6%B5%81%E3%82%8C data-availability=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95 h_01H9G52NKMQG9QD9S3N537BM7N=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%96%E5%BE%97%E6%96%B9%E6%B3%95 h_01M2MN6SN9SW7RGGK5R1MFW91B=%E6%B3%A8%E6%84%8F" />
