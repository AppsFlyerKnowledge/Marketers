---
title: TikTok for Business ｜ Webサイトアプリ向けWebキャンペーンの作成
metadata:
  keywords:
    - Web Attribution
    - Web Attribution SDK
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2026-04-29T07:09:07Z'
  edited_at: '2026-11-12T12:00:11Z'
  id: 46191822292113
  locale: ja
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ja/articles/46191822292113
---
> **概要：** WebサイトアプリにTikTok Web Ads連携を設定し、Events API経由でWebコンバージョンのシグナルをTikTokに送信します。

<div id="overview" />

## 概要

AppsFlyerは、Webサイトアプリのキャンペーン向けにTikTok Web Ads（`tiktokweb_int`）連携を提供しています。TikTokのEvents APIを通じて、アトリビューションとコンバージョンのデータを直接レポートできます。 TikTokは、このデータを広告ターゲティングの最適化、成果の計測、カスタムオーディエンスの作成に利用できます。

ユーザーがTikTok広告をクリックしてWebサイトにアクセスし、購入や登録などのWebサイトのイベントを完了すると、AppsFlyerはEvents API経由でTikTokにコンバージョンシグナルを送信します。 TikTokは、このデータを広告ターゲティングの最適化とキャンペーン成果の計測に利用します。

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/web-performance-measurement-overview">Webパフォーマンス計測 ｜ 概要</Anchor>

<div id="important" />

> 🚧 **重要**
>
> 現在、この連携はEvents API経由のリエンゲージメントポストバックの送信には対応していません。

<div id="prerequisites" />

### 前提条件

WebサイトアプリのTikTok Web Ads連携を有効にする前に、以下を用意してください。

* AppsFlyerに登録・設定済みのWebサイトアプリ
* <Anchor target="_blank" href="https://getstarted.tiktok.com/grow-your-business-gb">TikTok Ads Manager</Anchor>のビジネスアカウント

<div id="how-to-set-up-tiktok-web-ads-for-your-website-app" />

### Webサイトアプリ向けTikTok Web Adsの設定方法

TikTok Web AdsとAppsFlyerの連携、およびTikTok Ads Managerでのキャンペーン設定を行います。設定は、次の手順で構成されます。

* [手順1：AppsFlyerでTikTok Web Ads連携を設定](#手順1--appsflyerでのtiktok-web-ads連携の設定)（必須）
* [手順2：TikTok Web AdsでAppsFlyer連携を設定](#手順2--tiktok-web-adsでのappsflyer連携の設定)（必須）

<div id="part-1-set-up-tiktok-web-ads-integration-in-appsflyer" />

## 手順1 ｜ AppsFlyerでのTikTok Web Ads連携の設定

最初にTikTok Web Ads連携を有効にし、AppsFlyerからEvents APIに送信するポストバックを設定します。

<div id="1-activate-the-tiktok-ads-integration" />

<Accordion title="1. TikTok Web Ads連携の有効化">

TikTok Web Ads連携を有効にする手順：

1. AppsFlyerのサイドメニューから、**［連携］** > <strong>［Partner Marketplace］</strong>に移動します。
2. **TikTok Web**（または`tiktokweb_int`）を検索して選択します。
3. <strong>［連携を設定］</strong>をクリックします。<strong>［有効な連携］</strong>の設定ページに移動します。
4. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>をオンにします。パートナーを利用している間は、トグルをオンのままにしてください。
5. **Pixel ID（ピクセルID）：** ピクセルIDを入力します。作成・取得方法は、<Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">TikTokのドキュメント</Anchor>に従って、TikTok Ads Managerで確認してください。
6. **アクセストークン：** アクセストークンを入力します。作成・取得方法は、同じ<Anchor target="_blank" href="https://business-api.tiktok.com/portal/docs?id=1771100865818625">TikTokのドキュメント</Anchor>に従ってください。
7. **TikTok Web Adsによるユーザーの個人情報の利用を制限（CCPA）：** このトグルをオンにして、<Anchor target="_blank" href="/marketers/ja/docs/send-opendsr-api-requests">データ保護法</Anchor>への対応を有効にします。

> 📘 **注意**
>
> CCPA対応を有効にすると、カリフォルニア州や、同様に配慮が必要な米国の他の州に所在するTikTok Web Adsユーザーのデータが制限されます。

</Accordion>

<div id="2-set-inapp-event-postbacks" />

<Accordion title="2. アプリ内イベントのポストバックの設定">

AppsFlyerのイベントをTikTok Web Adsのイベントにマッピングし、TikTok Adsに送信するWebコンバージョンイベントを指定できます。これらのポストバックはTikTok Ads Managerで確認でき、TikTokはマッピングされたイベントをキャンペーンの最適化とレポートに利用します。

アプリ内イベントのポストバックを設定する手順：

1. <strong>［アプリ内イベントのポストバック］</strong>をオンにします。
2. 必要に応じて、アプリ内イベントのポストバック期間を設定します。設定の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#アプリ内イベントのポストバック期間">アプリ内イベントのポストバック設定</Anchor>をご覧ください。
3. <strong>［イベントを追加］</strong>をクリックし、イベントを一覧に追加します。
4. <strong>［AppsFlyerイベント］</strong>列のドロップダウンから、イベント名を選択します。 AppsFlyerは、Webサイトに実装されたWeb SDK、またはAppsFlyerに送信されたサーバー間（S2S）イベントからイベント名を受信します。
5. <strong>［パートナー側のイベント名／ID］</strong>列で、定義済みのパートナーイベントから最も適切なものを選択します。
6. <strong>［対象ユーザーの流入元］</strong>列で、適切な選択肢を選択します。
   * **このパートナーのみ**：TikTok Web Adsにアトリビューションされたイベントのみを送信します。
   * **オーガニックを含むすべての媒体**：アトリビューション先にかかわらず、すべてのイベントを送信します。
7. <strong>［送信するデータ］</strong>列で、収益値を含めてイベントを送信するかどうかを選択します。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックに含めるデータ">ポストバックに含めるデータ</Anchor>をご覧ください。

   <div id="note-3" />

   <div id="note-2" />

   > 📘 **注意**
   >
   > * 購入イベントを設定する場合は、<strong>［送信するデータ］</strong>列を<strong>［イベント値と収益］</strong>に設定してください。他の選択肢では、ポストバックの送信に失敗します。
   > * 現在、収益を含められるのは購入イベントのみです。

8. ［任意］<strong>［条件を追加］</strong>アイコンをクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">送信条件を設定</Anchor>します。
9. <strong>［連携を保存］</strong>をクリックします。

<div id="note-1" />

> 📘 **Note**
>
> WebサイトでTikTok Pixelも使用している場合は、イベントの重複を排除できるよう、AppsFlyerとTikTokの両方に同じイベントIDを送信してください。
>
> * AppsFlyerに送信するイベントのペイロードに`af_customer_event_id`を含めます。Web SDKでは`eventValue`、S2S APIでは`event_value`内に設定します。
> * 対応するPixelイベントにも同じ値を送信します。
>
> AppsFlyerは、この値をイベントIDとしてTikTokに転送します。 TikTokはこのIDを使用し、AppsFlyerから受信したサーバー側のイベントとPixelイベントの重複を排除します。これにより、AppsFlyerではコンバージョンが1回だけカウントされます。
>
> `af_customer_event_id`を送信しない場合は、AppsFlyerがイベントIDを自動生成します。このIDはPixelイベントのIDとは一致しません。
>
> 詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/integrate-appsflyer-web-sdk">［Beta機能］AppsFlyer Web SDKの実装</Anchor>をご覧ください。

</Accordion>

<div id="part-2-set-up-appsflyer-integration-in-tiktok-web-ads" />

## 手順2 ｜ TikTok Web AdsでのAppsFlyer連携の設定

TikTok Ads Managerで以下の設定を行います。

<div id="1-set-the-campaign-type-objective-and-goals" />

<Accordion title="1. キャンペーンの種類、目的、目標の設定">

AppsFlyerから送信された定義済みのアプリ内イベントを、キャンペーンの目標として選択できます。 Webサイトへのトラフィックの誘導やサイト内コンバージョンの最適化など、Webサイトでのコンバージョン目標に合うキャンペーン目的を選択します。

</Accordion>

<div id="2-set-destination-url" />

<Accordion title="2. 遷移先URLの設定">

1. <strong>Destination（遷移先）</strong>の<strong>Website URL（WebサイトURL）</strong>欄に、広告をクリックしたユーザーがアクセスするWebサイトのURLを入力します。

   主な遷移先の選択肢は、<strong>Website URL（WebサイトURL）</strong>です。ユーザーは広告をクリックしてWebサイトに直接アクセスし、コンバージョンイベントを完了します。
2. **［代替手段］AppsFlyer計測リンク（OneLink）：** モバイルアプリへリダイレクトし、アプリへ移動できない場合はWebサイトに誘導したいときは、AppsFlyer計測リンク（OneLink）を遷移先URLとして使用できます。
3. <strong>Build a URL parameter（URLパラメータを作成）</strong>をクリックし、遷移先URLにURLパラメータを追加します。
4. <strong>Custom parameters（カスタムパラメータ）</strong>で、<strong>Add parameter（パラメータを追加）</strong>をクリックします。
5. AppsFlyerのパラメータを、対応するTikTokの値にマッピングします。

| AppsFlyerのパラメータ | 対応するTikTokの値 |
| --- | --- |
| `pid` | `tiktokweb_int` |
| `c` | `__campaign_name__` |
| `af_c_id` | `__campaign_id__` |
| `af_adset` | `__aid_name__` |
| `af_adset_id` | `__aid__` |
| `af_ad` | `__cid_name__` |
| `af_ad_id` | `__cid__` |

   <div id="note-4" />

   > 📘 **注意**
   >
   > キャンペーンを分析しやすくするため、キャンペーン名の先頭または末尾に種類（Webまたはモバイル）を含めてください。例：`campaign-name_web`。


   URLパラメータの設定と流入元の特定の推奨方法は、<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution">「トラフィックソースの特定について」</Anchor>をご覧ください。

   生成されるURLの例：

   ```http
   https://www.example.com?pid=tiktokweb_int&c=__campaign_name__&af_c_id=__campaign_id__&af_adset=__aid_name__&af_adset_id=__aid__&af_ad=__cid_name__&af_ad_id=__cid__
   ```

   <div id="note-5" />

   > 📘 **注意**
   >
   > 広告がクリックされると、TikTokは遷移先URLに`ttclid={{ttclid}}`を自動追加します。


</Accordion>

<div id="view-web-attribution-data" />

## Webアトリビューションデータの確認

Webコンバージョンイベントは、`media_source`フィールドにPID「`tiktokweb_int`」としてレポートされます。ローデータレポートで`media_source = tiktokweb_int`に絞り込むと、TikTokのWebサイトアプリのコンバージョンを確認できます。

Webサイトアプリのキャンペーンは、まだダッシュボードのレポートに対応していません。他のチャネルと並べてWebキャンペーンのパフォーマンスを分析できる統合表示は、今後のリリースで提供予定です。

<div id="measure-cost-clicks-and-impressions" />

## コスト、クリック数、インプレッション数の計測

TikTokのコスト、クリック数、インプレッション数を、ダッシュボードやコストETLレポートで、Webアトリビューションデータと合わせて計測できます（ROI360をご契約のお客様のみ）。

1. <strong>WebアプリでTikTokのコスト連携を接続：［コスト］</strong>タブまたは<strong>［コスト設定］</strong>ページに移動し、`tiktokglobal_int`で接続します。詳しい手順は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data">ROI360コストAPIによるコストデータ計測の設定</Anchor>をご覧ください。
2. **ランディングページURLにキャンペーンIDを追加：** キャンペーン階層全体のパラメータとともに、`af_c_id`をランディングページURLに含めます。これにより、最も細かい粒度でコスト、クリック数、インプレッション数をWebアトリビューションデータに紐づけられます。

<div id="traits-and-limitations" />

## 機能と制限

| 項目 | 補足 |
| --- | --- |
| リエンゲージメント | 現在、Events API経由のリエンゲージメントポストバックには対応していません。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01KQC152Q49R7P96BPMMZGVZWS=%E6%A6%82%E8%A6%81 h_01KQC25PY3PPRTQBJ7K8NV3JWQ=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1 h_01KQC152Q42VT7XKTGCEJV7V7S=%E9%87%8D%E8%A6%81 prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01KQC152Q4A31VJ1JTXWJG6CN0=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 how-to-set-up-tiktok-ads-for-your-website-app=web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91tiktok-web-ads%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95 h_01KQC152Q4S1VTK7BGWPHHD27W=web%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%97%E3%83%AA%E5%90%91%E3%81%91tiktok-web-ads%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95 part-1-set-up-tiktok-ads-integration-in-appsflyer=%E6%89%8B%E9%A0%861--appsflyer%E3%81%A7%E3%81%AEtiktok-web-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQC152Q4J5ZCSFVM8EZ8ZBTZ=%E6%89%8B%E9%A0%861--appsflyer%E3%81%A7%E3%81%AEtiktok-web-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQC152Q4WDH8W6AVV679JPGS=1-activate-the-tiktok-ads-integration h_01KQC152Q492SBJMJ3J10B1R84=%E6%B3%A8%E6%84%8F h_01KQC152Q4QWF2996MBS0BYCK7=2-set-inapp-event-postbacks h_01KQC152Q4561EWHVKB7A1AWDX=%E6%B3%A8%E6%84%8F-1 part-2-set-up-appsflyer-integration-in-tiktok-ads=%E6%89%8B%E9%A0%862--tiktok-web-ads%E3%81%A7%E3%81%AEappsflyer%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQC152Q4NKQHF75Y14XCCFNH=%E6%89%8B%E9%A0%862--tiktok-web-ads%E3%81%A7%E3%81%AEappsflyer%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQC152Q4TMJ0F09Q1PZYV71A=1-set-the-campaign-type-objective-and-goals h_01KQC152Q414XNHHR0Q2B8ZCST=2-set-destination-url h_01KQC152Q4F3WQKETR34WRHACT=%E6%B3%A8%E6%84%8F-2 h_01KQC152Q4BYHRW52BYBJHBGJ4=%E6%B3%A8%E6%84%8F-3 view-web-attribution-data=web%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01KQC152Q45QE5M5BGD4RJNFR9=web%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01KQD9Z1XY7AB3CDE4FGHTKLM=%E3%82%B3%E3%82%B9%E3%83%88%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E6%95%B0%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E6%95%B0%E3%81%AE%E8%A8%88%E6%B8%AC measure-cost-clicks-and-impressions=%E3%82%B3%E3%82%B9%E3%83%88%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E6%95%B0%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E6%95%B0%E3%81%AE%E8%A8%88%E6%B8%AC traits-and-limitations=%E6%A9%9F%E8%83%BD%E3%81%A8%E5%88%B6%E9%99%90 h_01KQC152Q45WC7HNZ64T98JJ6Y=%E6%A9%9F%E8%83%BD%E3%81%A8%E5%88%B6%E9%99%90" />
