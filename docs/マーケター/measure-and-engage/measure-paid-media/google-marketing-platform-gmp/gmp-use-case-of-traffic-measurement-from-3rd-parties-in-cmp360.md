---
title: GMP ｜ CM360を使用したサードパーティトラフィックの計測例
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-03-03T12:42:31Z'
  edited_at: '2026-11-18T18:27:27Z'
  id: 360018228758
  locale: ja
  section: Google Marketing Platform (GMP)
  section_id: 6551212604305
  url: https://support.appsflyer.com/hc/ja/articles/360018228758
---
> **概要：** CM360でサードパーティメディアソースの広告枠を購入し、そこから発生するモバイルアプリのコンバージョンを、AppsFlyerとCM360の両方で計測します。AppsFlyerでは、サードパーティメディアソースにアトリビューションされます。

<Image align="center" alt="" src="https://cdn.appsflyer.com/marketplace/static/logo/doubleclick.png" width="121px" />

<div id="measurement-of-cm360-with-non-dv360-third-party-media-sources" />

## CM360で管理するDV360以外のサードパーティメディアソースの計測

Google Marketing Platform（GMP）は広告と分析を統合し、顧客との良好な関係構築、より深いインサイトの発見、マーケティング成果の向上を支援します。

AppsFlyerとGMPの標準のDV360 SRN連携（dv360\_int）を使用すると、**CM360で管理する**DV360キャンペーンを、アトリビューションリンクなしで簡単にアトリビューションできます。 AppsFlyerは、この連携を通じたDV360 SRNの申告に基づき、インストールとリエンゲージメントをDV360にアトリビューションします。

<div id="note" />

> 📘 **注意**
>
> * AppsFlyerは、CM360で管理するDV360キャンペーンを、標準のDV360 SRN連携でアトリビューションします。アトリビューションリンクは不要です。 この連携を通じたDV360 SRNの申告に基づき、インストールとリエンゲージメントをDV360にアトリビューションします。 CM360経由でDV360キャンペーンを運用する場合は、<Anchor target="_blank" href="/marketers/ja/docs/google-marketing-platform-display-video-360-dv360-integration">DV360連携ガイド</Anchor>を参照してください。
> * サードパーティメディアソースがSRNの場合、同じパートナーのコンバージョンが2つの連携から報告され、競合するのを避けるため、この記事の連携方法は使用しないことをお勧めします。たとえば、AppsFlyerで<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup">Meta AdsのSRN連携</Anchor>を有効にし、この記事の方法でCM360からもMeta Adsのトラフィック（facebook\_int）を報告すると、Meta AdsとCM360の両方からコンバージョンが報告される可能性があります。その結果、本来はMeta Adsのメイン連携が申告するはずのコンバージョンの一部が、CM360にアトリビューションされる場合があります。

<div id="measuring-third-party-traffic-running-via-cm360" />

### CM360経由のサードパーティトラフィックの計測

CM360で管理するサードパーティメディアソースを、AppsFlyerとCM360の両方で計測するには、以下の手順をお勧めします。

<div id="step-1-integrate-the-third-party-media-source-and-gmp-with-appsflyer" />

#### 手順1：サードパーティメディアソースとGMPをAppsFlyerに連携

AppsFlyerでアトリビューションを行うには、以下を設定します。

* アトリビューションされるのはCM360ではなくサードパーティメディアソースのため、そのメディアソースを連携し、有効にしてください。 GMP（dv360\_int）を有効にする必要があるのは、CM360にデータを送り返すためです。
* サードパーティメディアソースがAppsFlyerと連携していない場合は、カスタムメディアソースまたはオウンドメディアとして扱います。その場合は、任意のPID（メディアソース）を指定したアトリビューションリンクを使用してください。

<div id="note-1" />

> 📘 **注意**
>
> 代理店へのアトリビューション：AppsFlyerでインストールを代理店にアトリビューションするには、代理店名が必要です。アトリビューションリンクの`af_prt`パラメータ、またはURLのリファラに含めてください。

<div id="step-2-create-the-required-attribution-links" />

#### 手順2：必要なアトリビューションリンクの作成

1. <Anchor target="_blank" href="https://support.google.com/campaignmanager/answer/3040965?hl=en&ref_topic=2826011">CM360の「トラッキング広告」を作成します。</Anchor>
2. AppsFlyerでアトリビューションリンクを作成します。
   * リンクには、実際にレポート対象とするメディアソースを指定します。GMPではなく、サードパーティメディアソースを指定してください。たとえば、Rocketfuelの場合は、`pid=dv360_int`ではなく`pid=rocketfuel_int`を使用します。<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">詳しくはこちら</Anchor>。
   * 広告リンクをクリックした既存ユーザーをApp Storeへリダイレクトせず、**アプリを開いてリエンゲージメントさせる**場合は、ディープリンクに**URIスキーム方式を使用します**。 CM360のリンクに、以下を設定する必要があります。
     * `af_dp`パラメータに、アプリのURIスキームを指定します。
     * `af_force_deeplink=true`パラメータで、ディープリンクを強制的に実行するよう明示します。
3. CM360のリンクに、AppsFlyerのアトリビューションリンクを追加します。

   <Tabs>
   <Tab title="Android">

   ```http
   https://ad.doubleclick.net/ddm/trackclk/N736113.127733/B202683.204586115;
   dc_trk_aid=404426918;dc_trk_cid=92566356;dc_lat=;dc_rdid=13******-****-****-****-54**********
   ?https://app.appsflyer.com/com.example?pid=rocketfuel_int
   &c=campaign_name&advertising_id=13******-****-****-****-54**********
   ```

   </Tab>

   <Tab title="iOS">

   ```http
   https://ad.doubleclick.net/ddm/trackclk/N736113.127733/B202683.204586115;
   dc_trk_aid=404426918;dc_trk_cid=92566356;dc_lat=;dc_rdid=13******-****-****-****-54**********
   ?https://app.appsflyer.com/com.example?pid=rocketfuel_int
   &c=campaign_name&idfa=13******-****-****-****-54**********
   ```

   </Tab>
   </Tabs>

   * <Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters?">iOSとAndroidのアトリビューションリンクの構造とパラメータ</Anchor>の詳細をご確認ください。
   * <Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-platform-direct-attribution-links">CTV、コンソール、PCのアトリビューションリンクの構造とパラメータ</Anchor>の詳細をご確認ください。

<div id="step-3-set-in-app-event-postbacks" />

#### 手順3：アプリ内イベントのポストバックの設定

これらのキャンペーンで発生するイベントのポストバックをCM360が受信できるよう、dv360\_intのアプリ内イベントのポストバックを「オーガニックを含むすべてのメディアソース」に設定することをお勧めします。

<div id="using-the-attribution-link" />

### アトリビューションリンクの使用

作成したアトリビューションリンクを、対象のサードパーティメディアソースで広告を配信する際に使用してください。インストールが発生すると、AppsFlyerは選択したサードパーティメディアソースにアトリビューションし、ポストバックでパートナーに通知します。 DV360連携が有効であれば、AppsFlyerは、この連携を通じて、インストールやその後のアプリ内イベントをCM360にも通知します。

これにより、メディアソースにアトリビューションされたインストールやアプリ内イベントが、CM360にも記録されます。

<div data-zendesk-anchors="google-marketing-platform-cm360-nondv360-thirdparty-media-source-for-click-and-impression-measurement=cm360%E3%81%A7%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8Bdv360%E4%BB%A5%E5%A4%96%E3%81%AE%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A8%88%E6%B8%AC h_01HN0GE07NDVK8MWQEYMKDFAE6=cm360%E3%81%A7%E7%AE%A1%E7%90%86%E3%81%99%E3%82%8Bdv360%E4%BB%A5%E5%A4%96%E3%81%AE%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E8%A8%88%E6%B8%AC h_01HVXSGQZP305D7EF1SY56F26B=%E6%B3%A8%E6%84%8F measuring-thirdparty-traffic-running-via-cm360=cm360%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%88%E3%83%A9%E3%83%95%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%88%E6%B8%AC h_01HVK04VANY30B8EX94F9WPBGB=cm360%E7%B5%8C%E7%94%B1%E3%81%AE%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%88%E3%83%A9%E3%83%95%E3%82%A3%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%88%E6%B8%AC step-1-integrate-the-thirdparty-media-source-and-gmp-with-appsflyer=%E6%89%8B%E9%A0%861%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%A8gmp%E3%82%92appsflyer%E3%81%AB%E9%80%A3%E6%90%BA h_01HYBRGBH10N9H0WT45NQ65C6R=%E6%89%8B%E9%A0%861%E3%82%B5%E3%83%BC%E3%83%89%E3%83%91%E3%83%BC%E3%83%86%E3%82%A3%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%A8gmp%E3%82%92appsflyer%E3%81%AB%E9%80%A3%E6%90%BA h_01HYBB2SJEYE0WV2PRY5SK51GB=%E6%B3%A8%E6%84%8F-1 step-2-create-the-required-attribution-links=%E6%89%8B%E9%A0%862%E5%BF%85%E8%A6%81%E3%81%AA%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E4%BD%9C%E6%88%90 h_01HYBA8YS1CWHN3APE5SV506TC=%E6%89%8B%E9%A0%862%E5%BF%85%E8%A6%81%E3%81%AA%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E4%BD%9C%E6%88%90 01JXQGQPDB66E3HWWEVPXXB8BZ=%E6%89%8B%E9%A0%863%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A using-the-attribution-link=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E4%BD%BF%E7%94%A8 h_01HN0GE07N10T92EKR5B2482KB=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AE%E4%BD%BF%E7%94%A8" />
