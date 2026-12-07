---
title: 広告主向けポストバックのトラブルシューティング
metadata:
  keywords:
    - Postback
    - Partner
    - Agencies
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2023-04-04T07:09:26Z'
  edited_at: '2026-11-12T11:58:05Z'
  id: 14272573202833
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/14272573202833
---
> **概要：** パートナーが想定どおりにポストバックを受信できない場合の、主な原因と解決方法を説明します。以下の各項目を確認し、該当する原因がないか調べてください。

<div id="check-the-integration-toggles" />

## 連携設定のスイッチの確認

連携の各機能は、それぞれ別のスイッチで制御されています。スイッチの状態が、ポストバックを受信できない原因になっている可能性があります。

<div id="the-activate-partner-toggle-was-turned-off" />

<Accordion title="［パートナーを有効化］がオフになっている">

［<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">**パートナーを有効化**</Anchor>］がオフの場合、コンバージョンはパートナーにアトリビューションされず、ポストバックも送信されません。

<Image align="center" alt="integration_turned_off.png" src="https://files.readme.io/d43b4f465749e343d9523e90e87e43b77a85cdd920f0c0770a94bcb7a585d920-14979273403793.png" />

**連携を有効にするには：**

1. AppsFlyerのサイドメニューから［**連携**］>［**c**］を選択します。
2. 対象パートナーの［連携を管理］アイコンをクリックします。
3. ［**連携**］タブで［**パートナーを有効化**］をオンにします。

現在は［<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">**パートナーを有効化**</Anchor>］がオンでも、イベント発生時にはオフだった可能性もあります。監査ログを使って、イベント発生時にパートナー連携が有効だったかを確認します。

* <span id="1703758710.321359"></span>上部バーのアカウントメニュー（メールアドレスのドロップダウン）を開き、［**セキュリティセンター**］>［**監査ログ**］を選択します。

</Accordion>

<div id="1703760110.503549" />

<div id="the-inapp-event-postbacks-toggle-was-turned-off" />

<Accordion title="［アプリ内イベントのポストバック］がオフになっている">

［<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration">**アプリ内イベントのポストバック**</Anchor>］がオフになっているか、イベント発生時にオフだった可能性があります。この場合、ポストバックは送信されません。

**［アプリ内イベントのポストバック］をオンにするには：**

1. AppsFlyerのサイドメニューから［**連携**］>［**パートナー連携**］>［**有効な連携**］を選択します。
2. 対象パートナーの［連携を管理］アイコンをクリックします。
3. ［**連携**］タブを下にスクロールし、［**アプリ内イベントのポストバック**］をオンにします。

   <Image align="center" alt="integration-in_app_event_postbacks_toggle.png" src="https://files.readme.io/20dadaa71b8b54c4512e74a925e66cec9da5e8138bb28a545c5452eef2d38304-14627453566737.png" />

</Accordion>

<div id="check-the-event-configuration" />

## イベント設定の確認

イベントの設定によっては、一部のポストバックが送信されないことがあります。

<div id="the-event-wasnt-configured" />

<Accordion title="イベントが設定されていない">

設定済みのアプリ内イベントの一覧に、対象のイベントが含まれているかを確認してください。イベントが定義されていない場合、ポストバックは送信されません。

<Image align="center" alt="list_of_in_app_events.png" src="https://files.readme.io/c2b3a3a87c4a1f39a3fa3acc28c736fd69d8d6d21d4b9ed5d3c84e8df0d3bf39-14979245450641.png" />

1. AppsFlyerのサイドメニューから［**連携**］>［**パートナー連携**］>［**有効な連携**］を選択します。
2. 対象パートナーの［連携を管理］アイコンをクリックします。
3. ［**連携**］タブを下にスクロールし、［**アプリ内イベントのポストバック**］に対象のイベント名が表示されているかを確認します。

</Accordion>

<div id="the-event-was-configured-incorrectly" />

<Accordion title="イベントの設定が正しくない">

<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#イベントのマッピング">イベントのマッピング</Anchor>が正しいかを確認してください。 ［**AppsFlyerイベント**］（モバイルアプリまたはS2SからAppsFlyerが受信したイベント名）が、［**パートナー側のイベント名／ID**］（パートナーが使用する正確なイベント名）に正しく対応付けられていることを確認します。

<Image align="center" alt="in_app_event_postback_mapping_2.png" src="https://files.readme.io/b0b4935f2b40e1c81961fbbecd159ca054816be2c58248624eed177ec17f9c20-14979366291857.png" />

</Accordion>

<div id="the-event-was-configured-correctly-but-with-a-condition" />

<Accordion title="イベントは正しく設定されているが、条件が付いている">

イベントに条件が定義されている場合、ポストバックはその条件に従って送信されます。ポストバックの送信を制限する条件が設定されていないかを確認してください。

<Image align="center" alt="in_app_event_condition__1_.png" src="https://files.readme.io/0f179d79fdb544f209f901370f7c0103e0fc5dbeda2554268b2a06a272a6b8b9-14979535388433.png" />

</Accordion>

<div id="the-event-was-configured-to-send-postbacks-only-to-the-attributed-partner" />

<Accordion title="アトリビューション先のパートナーにのみポストバックを送信する設定になっている">

アプリ内イベントの設定で、［<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#ポストバックの送信対象">**このパートナーのみ**］と［**オーガニックを含むすべてのメディアソース**</Anchor>］のどちらが選択されているかを確認します。［**このパートナーのみ**］の場合、アトリビューション先のパートナーにしかポストバックは送信されません。

<Image align="center" alt="in_app_event_sending_options.png" src="https://files.readme.io/3fd96860a0a8842dd183a29e9f9dd947b5c9082e2069c0aa74bd8eb781302908-14979359951761.png" />

</Accordion>

<div id="the-event-occurred-outside-of-the-configuration-window" />

<Accordion title="イベントが設定期間外に発生した">

ポストバックは、<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#アプリ内イベントのポストバック期間">ポストバック期間</Anchor>の設定に従って送信されます。この期間を過ぎて発生したイベントは、AppsFlyerには記録されますが、パートナーにポストバックは送信されません。

<Image align="center" alt="in_app_event_postback_window.png" src="https://files.readme.io/21cae7825d557c1ee89c890ec64c922cb36e31be882850a26bfdc4e5595773f0-14661845664401.png" />

<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">SRN</Anchor>には、<Anchor target="_blank" href="/marketers/ja/docs/user-level-data-retention#パートナーごとのデータ保持期間">パートナーのデータ保持期間</Anchor>中、アプリ内イベントのポストバックが送信されます。

</Accordion>

<div id="privacy-restrictions" />

## プライバシーに関する制限

次の場合、プライバシーに関する制限により、AppsFlyerはポストバックを送信しません。

<div id="the-partner-didnt-set-up-advanced-privacy" />

<Accordion title="パートナーが高プライバシーモードに未対応、または未設定（iOS）">

iOSで<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework#partner-advanced-privacy-switch">高プライバシーモード（AP）</Anchor>がオンでも、パートナー側で設定していないか、対応していない場合、パートナーは<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#ポストバックの送信に使用するテンプレートの種類">高プライバシーモードの集計ポストバック</Anchor>を受信できません。

<Image align="center" alt="partner_not_supporting_ap_postbacks.png" src="https://files.readme.io/1d8784e8994eba5c403ac706673490b91b7b34ed4d5dbea8c3fe58f227d382c5-15140294126353.png" />

</Accordion>

<div id="media-source-restrictions-on-thirdparty-platforms" />

<Accordion title="サードパーティプラットフォームへの共有に関するメディアソースの制限">

<Anchor target="_blank" href="/marketers/ja/docs/discrepancies-between-appsflyer-and-third-party-platforms#サードパーティプラットフォームへのポストバックの制限">一部のメディアソース</Anchor>は、サードパーティとのデータ共有を制限しています。 AppsFlyerでは、これらのメディアソース経由で取得したユーザーレベルのデータを、サードパーティのプラットフォームやサービスと共有できません。そのため、これらのメディアソースからのインストールは、すべてオーガニックとして送信されます。なお、Meta adsは、サードパーティプラットフォームへのデータ共有を一切許可していません。

</Accordion>

<div id="the-sdk-was-set-not-to-share-information-with-the-partner" />

<Accordion title="SDKでパートナーへの情報共有が制限されている">

SDKに共有フィルターが実装され、パートナーが情報を受信できないようになっている場合があります。このフィルターは、ユーザーによる明示的なオプトアウト要求に応じて、またはアプリのライフサイクルの任意の時点で、有効になることがあります。

詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-privacy-preserving-sdk-methods#アドネットワークへのデータ共有の停止">サードパーティへのデータ共有の停止</Anchor>および<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setsharingfilterforpartners">setSharingFilterForPartners</Anchor>をご覧ください。

</Accordion>

<div id="miscellaneous" />

## その他

<div id="the-postback-was-sent-but-doesnt-show-on-the-partners-platform" />

<Accordion title="ポストバックは送信されたが、パートナー側に表示されない">

AppsFlyerからパートナーにポストバックを送信していても、パートナー側に表示されない場合があります。この場合は、パートナーにお問い合わせください。

**AppsFlyerからポストバックが送信されたかを確認するには：**

1. AppsFlyerのサイドメニューから［**レポート**］>［**ローデータ出力**］を選択します。
2. ［**ポストバック**］の該当レポート（インストール、アプリ内イベント、リターゲティングコンバージョン、リターゲティングのアプリ内イベント）を確認します。

<Image align="center" alt="postback_reports.JPG" src="https://files.readme.io/21f7ead0f04cf8b67735476348245c5849b638701946236cf649adfa69699df6-14981466637457.png" />

</Accordion>

<div id="the-event-didnt-occur" />

<Accordion title="イベントが発生していない、またはAppsFlyerに送信されていない">

発生したイベントは、<Anchor target="_blank" href="/marketers/ja/docs/activity-dashboard">［**アクティビティ**］ダッシュボード</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview?query=raw%20data%20reports">ローデータレポート</Anchor>で確認できます。どちらにも表示されないイベントは、発生していないか、AppsFlyerに送信されていません。

SDKでイベントが定義されていない可能性もあります。この場合、管理画面にイベントは表示されません。 SDKの設定を確認してください。  <Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#アプリ内イベントの記録">SDKでのイベント定義についてはこちら</Anchor>。

イベントが発生したと考えられる場合は、以下の手順でアクティビティダッシュボードを確認するか、ローデータレポートを作成してイベントを検索してください。

**アクティビティダッシュボードを確認するには：**

* AppsFlyerのサイドメニューから［**分析**］>［**アクティビティ**］を選択し、パートナーと日付範囲を指定します。

**ローデータレポートを作成するには：**

1. AppsFlyerのサイドメニューから［**レポート**］>［**ローデータ出力**］を選択します。
2. ［**レポートを作成**］をクリックします。
3. 対象のレポートを選択します。
4. 日付範囲と必要なフィールドを選択し、［**作成**］をクリックします。
5. レポートをダウンロードし、対象のイベントを検索します。

</Accordion>

<div id="differences-in-time-zones" />

<Accordion title="タイムゾーンの違い">

AppsFlyerとパートナー側のプラットフォームでタイムゾーンが異なると、ポストバックの受信状況に差があるように見えることがあります。 AppsFlyerのダッシュボードとレポートは、選択されたタイムゾーンで表示されます。

**AppsFlyerでアプリのタイムゾーンを確認するには：**

1. AppsFlyerのサイドメニューから［**設定**］>［**アプリ設定**］を選択します。
2. ［**ローカライズ**］でアプリのタイムゾーンを確認します。

</Accordion>

<div id="srns-missing-advertising-ids-idfagaid" />

<Accordion title="SRNで広告ID（IDFA / GAID）が取得できない">

<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#does-appsflyer-send-postbacks-for-missing-advertising-ids-idfagaid">SRNの特定のケース</Anchor>では、AppsFlyerからインストール、アプリ起動、アプリ内イベントのポストバックが送信されません。

</Accordion>

<div id="media-source-restrictions-on-thirdparty-platforms::40092c14" />

<Accordion title="サードパーティプラットフォームへの共有に関するメディアソースの制限">

<Anchor target="_blank" href="/marketers/ja/docs/discrepancies-between-appsflyer-and-third-party-platforms#サードパーティプラットフォームへのポストバックの制限">一部のメディアソース</Anchor>は、サードパーティとのデータ共有を制限しています。 AppsFlyerは、これらのメディアソース経由で取得したユーザーレベルのデータを、サードパーティのプラットフォームやサービスと共有できません。そのため、これらのメディアソースからのインストールは、すべてオーガニックとして送信されます。なお、Meta adsは、サードパーティプラットフォームとデータを一切共有しません。

</Accordion>

<div id="advanced-privacy-postbacks" />

<Accordion title="高プライバシーモードのポストバック">

高プライバシーモード（AP）がオンの場合、iOS 14.5以降で同意していないユーザーのユーザーレベルのデータは、ポストバックでは取得できません。ポストバックは、<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#ポストバックの送信に使用するテンプレートの種類">高プライバシーモードのテンプレート</Anchor>に従って送信されます。

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> <Anchor target="_blank" href="/partners/ja/docs/postback-troubleshooting-for-ad-networks">アドネットワーク向けポストバックのトラブルシューティング</Anchor>

<div data-zendesk-anchors="activation-toggles=%E9%80%A3%E6%90%BA%E8%A8%AD%E5%AE%9A%E3%81%AE%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81%E3%81%AE%E7%A2%BA%E8%AA%8D h_01H9FT385FY1QJC6M2YVMZF2NC=%E9%80%A3%E6%90%BA%E8%A8%AD%E5%AE%9A%E3%81%AE%E3%82%B9%E3%82%A4%E3%83%83%E3%83%81%E3%81%AE%E7%A2%BA%E8%AA%8D h_01H9FT385FJ0W62NB6FBB6ASKP=the-activate-partner-toggle-was-turned-off h_01H9FT385FKK7VQ293HH9RANBP=the-inapp-event-postbacks-toggle-was-turned-off event-configuration-issues=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A%E3%81%AE%E7%A2%BA%E8%AA%8D h_01H9FT385FW71JV2KKZ22TP6TN=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%A8%AD%E5%AE%9A%E3%81%AE%E7%A2%BA%E8%AA%8D h_01H9FT385FHFX4PNRQVRXX8A5X=the-event-wasnt-configured h_01H9FT385FE4GCP9D5XCNZ1FAR=the-event-was-configured-incorrectly h_01H9FT385FTT97PJ9NN09K0X9F=the-event-was-configured-correctly-but-with-a-condition h_01H9FT385FDEC21CAZ7V9BBT7M=the-event-was-configured-to-send-postbacks-only-to-the-attributed-partner h_01H9FT385G8HSVJWWGKSRKT381=the-event-occurred-outside-of-the-configuration-window privacy-restrictions=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E5%88%B6%E9%99%90 h_01H9FT385G84E2A1J64VWG8H4Z=%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E5%88%B6%E9%99%90 h_01H9FT385G3ECF0PXCE6S2GD5A=the-partner-didnt-set-up-advanced-privacy h_01H9FT385G9YMX9BAEYY0XQR4C=media-source-restrictions-on-thirdparty-platforms h_01HG0YAHWJ565C7BAXAXT75ACB=the-sdk-was-set-not-to-share-information-with-the-partner miscellaneous=%E3%81%9D%E3%81%AE%E4%BB%96 h_01H9FT385GSWRPKEHKJ4HXCX01=%E3%81%9D%E3%81%AE%E4%BB%96 h_01H9FT385GTSH1K93WNCARY2BA=the-postback-was-sent-but-doesnt-show-on-the-partners-platform h_01H9FT385G5HK6N2JEE8C6S245=the-event-didnt-occur h_01H9FT385GPVT9WAC6ZTPK6D10=differences-in-time-zones h_01H9FT385G8RXJD25KAQJ28TF6=srns-missing-advertising-ids-idfagaid h_01H9FT385GAYCY615W7M88XJT3=media-source-restrictions-on-thirdparty-platforms::40092c14 h_01JK86ZFXJGPVYJCAAVAY6F4YD=advanced-privacy-postbacks h_01HE7R6G699RG30ZSSQF02AK5Y=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
