---
title: お知らせ ｜ 従来のレシート検証のサポート終了
metadata:
  keywords:
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2025-12-21T11:33:45Z'
  edited_at: '2026-11-18T14:57:37Z'
  id: 42133487071121
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/42133487071121
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | <strong>AppsFlyerは、2026年9月7日に従来のレシート検証のバックエンドサービスのサポートを終了します。</strong>同日以降、SDKのバージョンにかかわらず、従来の`validateAndLogInAppPurchase`メソッドを呼び出しても検証結果が返されなくなります。また、このメソッドで検証・記録される`af_purchase`イベントは、AppsFlyerに記録されなくなります。<br /><br />加えて、AppsFlyer SDK v7.0.0以降では、従来のメソッドをSDKから削除します。 v7.0.0以降にアップグレードしたアプリは、従来のメソッドを呼び出せなくなります。<br /><br />検証済みの購入を引き続き計測するため、AppsFlyerは以下の2つの代替手段を提供しています。<ul><li>**レシート検証**：新しいSDKメソッド`validateAndLogInAppPurchase`（v2）を使用して、アプリストアで購入を検証する無料のソリューション。</li><li>**ROI360のストア収益**：返金の追跡、サブスクリプションのライフサイクル全体の可視化、純収益の計算を含む、プレミアムの収益計測ソリューション。</li></ul> |
| **適用日** | 以下の日付が適用されます。<ul><li>更新日：2026年6月17日</li><li>完全終了日：2026年9月7日</li></ul> |
| **留意事項** | <ul><li><strong>初期設定が必須になります。</strong>従来の方式とは異なり、新しいレシート検証では、AppsFlyerでプロダクトタイプとストアの認証情報を設定する必要があります。設定しない場合、SDKはエラーを返します。</li><li><strong>独自に指定した収益額に代わり、総収益を使用します。</strong>新しいレシート検証では、SDKの呼び出しで渡す値ではなく、ストアが返す総収益が記録されます。これまでストア手数料を差し引いた純収益など、独自の値を渡していた場合は、移行後のダッシュボードやパートナーへのポストバックで数値が変わります。純収益を使用するには、ROI360のストア収益をご利用ください。</li><li><strong>ダッシュボードとポストバックでは、ストアの検証結果に含まれる価格と通貨のみを使用します。</strong>従来の方式とは異なり、新しい`validateAndLogInAppPurchase`では、SDKの呼び出しで価格や通貨を指定できません。これらの値は、ストアの検証結果から直接取得します。追加パラメータとして`af_revenue`を渡した場合、イベントの`custom_data`オブジェクトに含まれますが、ダッシュボードやポストバックには使用されません。</li><li>**新しい必須パラメータ：**`PurchaseType`。取引が1回限りの購入か、サブスクリプションかをSDKに伝えます。</li></ul> |
| **必要な対応** | 2026年9月7日より前に、以下のいずれかの方法で移行してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-receipt-validation">レシート検証の設定</Anchor>（従来の方式から移行するお客様向けの説明を含む）</li><li><Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-store-revenue">ROI360のストア収益の設定</Anchor></li></ul>詳しくは、以下を参照してください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/purchase-and-subscription-validation-overview#レシート検証とroi360ストア収益の比較">レシート検証とROI360のストア収益の比較</Anchor></li><li>以下の[よくある質問](#よくある質問)</li></ul> |

<div id="faq" />

## よくある質問

<div id="h_faq_01" />

<Accordion title="従来のレシート検証を使用しているアプリを確認するには、どうすればよいですか？">

収益設定ページのプロダクトタイプには従来の方式が表示されないため、管理画面だけでは使用状況を確認できません。以下の方法を併用してください。

* **まずローデータを確認します。** `event_source: SDK`と`is_receipt_validated: true`を含む`af_purchase`イベントを探します。これらは該当する可能性がありますが、`logEvent`の呼び出しでも同様のイベントが生成されるため、これだけでは断定できません。
* <strong>SDKのコードで確認します。</strong>アプリが従来のシグネチャで`validateAndLogInAppPurchase`を呼び出している場合は、従来の方式を使用しています。従来のシグネチャには、以下が含まれます。
  * **Android：** ライセンスキー、JSONペイロード、価格、通貨
  * **iOS：** プロダクトID、価格、通貨、トランザクションID
* **CSMにお問い合わせください。** CSMが、従来の方式を引き続き使用しているアプリを確認できます。

</Accordion>

<div id="h_faq_02" />

<Accordion title="2026年9月7日には、具体的に何が起きますか？">

従来のレシート検証のバックエンドサービスが終了します。同日以降、以下の変更が適用されます。

* SDKのバージョンにかかわらず、従来の`validateAndLogInAppPurchase`メソッドを呼び出しても、検証結果が返されなくなります。
* このメソッドで検証・記録される`af_purchase`イベントは、AppsFlyerに記録されなくなります。
* 従来の方式による購入データは、ダッシュボード、ローデータ、パートナーへのポストバックに反映されなくなります。

検証済みの購入データを継続して取得するには、2026年9月7日より前に、サポートされる代替手段へ移行してください。

</Accordion>

<div id="h_faq_03" />

<Accordion title="新しいレシート検証を有効にすると、従来のメソッドを呼び出す公開済みのアプリバージョンに影響しますか？">

いいえ。 2026年9月7日までは、両方の製品が並行して動作します。 AppsFlyerで新しいレシート検証を有効にしても、従来のメソッドを呼び出すアプリバージョンには影響しません。終了日までは、従来どおり動作します。

</Accordion>

<div id="h_faq_04" />

<Accordion title="更新されずに古いバージョンを使用し続けるユーザーは、どうなりますか？">

古いアプリバージョンを使用するユーザーについては、2026年9月7日まで、検証済みの`af_purchase`イベントが生成されます。検証済みの購入データを継続して取得できるよう、終了日前に大半のユーザーへ更新が行き渡るだけの余裕を持って、新しいアプリバージョンをリリースしてください。

</Accordion>

<div id="h_faq_05" />

<Accordion title="レシート検証からROI360のストア収益へ、後から切り替えられますか？">

はい。両方の製品が同じSDKメソッド`validateAndLogInAppPurchase`（v2）を使用するため、切り替えにSDKの変更やアプリのリリースは必要ありません。切り替えるには、**収益設定**ページの**プロダクトタイプ**を変更し、ROI360の追加設定を完了します。iOSではApp Storeサーバー通知、AndroidではGoogle Play RTDNの設定が必要です。<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-store-revenue#レシート検証からroi360ストア収益への切り替え">レシート検証からROI360のストア収益への切り替え</Anchor>を参照してください。

購入の自動検出、更新・アップグレード・既存の登録者を含むサブスクリプションのライフサイクル全体の取得、サブスクリプションの価格変更への対応も有効にする場合は、SDKコンポーネントの**Purchase Connector**を実装してください。この場合はアプリの更新が必要ですが、任意です。このコンポーネントがなくても、`validateAndLogInAppPurchase`（v2）を手動で呼び出す方式をROI360のストア収益で使用できます。

</Accordion>

<div id="h_faq_06" />

<Accordion title="AppsFlyerで購入を一切検証しない運用も可能ですか？">

はい。標準の`logEvent` APIでアプリ内購入イベントを報告できます。ただし、以下は利用できなくなります。

* 不正な購入を除外するための、アプリストアでのレシート検証
* イベントの`af_validated`フラグ。AppsFlyerがストアで購入を正常に検証できた場合は`true`、失敗した場合は`false`になります。検証を行わない場合、このフラグは含まれません。
* UAパートナーへの正確な収益ポストバック。検証を行わない場合、指定した`af_revenue`は、実際に購入が発生したか確認されずに、そのまま記録され、アドネットワークに送信されます。

そのためAppsFlyerは、検証を一切行わない運用ではなく、レシート検証またはROI360のストア収益を使用することをお勧めします。

</Accordion>

<div id="h_faq_07" />

<Accordion title="AppleやGoogleの検証サービスに障害が発生した場合は、どうなりますか？">

使用する製品によって異なります。

* **レシート検証：** SDKのコールバックでエラーコードが返されます。アプリ側でエラーを処理し、独自の再試行ロジックを実装する必要があります。
* **ROI360のストア収益：** ストアのサービスが復旧すると、AppsFlyerが検証を自動的に再試行し、障害中に生成できなかったイベントを再生成します。

</Accordion>

<div id="h_faq_08" />

<Accordion title="移行後にダッシュボードの収益が変わったのはなぜですか？">

収益額の取得元が変わったためです。従来の方式では、SDKの呼び出しで指定した値を使用していました。新しいレシート検証では、ストアが返す総収益を使用します。これまでストア手数料を差し引いた純収益など、独自の値を指定していた場合、移行後はダッシュボードやパートナーへのポストバックの数値が変わります。

純収益が必要な場合は、**ROI360のストア収益**を使用してください。総収益と純収益（総収益からストア手数料と税金を差し引いた額）の両方を記録できます。

</Accordion>

<div id="h_faq_09" />

<Accordion title="独自に指定した af_revenue の値はどうなりますか？">

引き続き`af_revenue`の値を指定した場合、イベント内の`custom_data`オブジェクトに保持されます。ダッシュボードとパートナーへのポストバックには、独自に指定した値ではなく、ストアの応答に含まれる総収益の値が使用されます。

</Accordion>

<div id="h_faq_10" />

<Accordion title="パートナーへのポストバックには、新しい総収益が含まれますか？">

はい。移行後、`af_purchase`のポストバックにはストアが返す総収益が含まれます。従来の方式で独自の値を指定していた場合、パートナーが受信する数値は変わります。移行を適用する前に、UAパートナーへ必ず伝えてください。特に、収益データをキャンペーンの最適化に使用しているパートナーには周知が必要です。

</Accordion>

<div id="h_faq_11" />

<Accordion title="移行後、イベント名はどう変わりますか？">

従来の方式では、すべての取引タイプで1種類の`af_purchase`イベントが生成されていました。新しいレシート検証では、以下のようにイベント名が分かれます。

* 1回限りの購入：`af_purchase`
* トライアル開始：`af_ars_trial_started`
* サブスクリプション開始：`af_ars_subscription_started`
* サンドボックスでの購入：`af_purchase_sandbox_sdk`
* サンドボックスでのサブスクリプションまたはトライアル：`af_ars_sandbox_sdk`

更新、解約、返金、アップグレードなど、サブスクリプションのライフサイクル全体のイベントを取得できるのは、ROI360のストア収益のみです。イベントの一覧は、<Anchor target="_blank" href="/marketers/ja/docs/about-receipt-validation">レシート検証について</Anchor>を参照してください。

</Accordion>

<div id="h_faq_12" />

<Accordion title="SDKの検証結果を使用して、購入済みコンテンツへのアクセスを制御できますか？">

新しいレシート検証でも、SDKのコールバックで検証結果が返されます。この結果を使用して、購入済みコンテンツへのアクセスを制御できます。 Apple App StoreとGoogle Playが提供する最新の検証の仕組みを使用するため、結果の精度が向上し、コールバックで受け取る情報の信頼性が高まります。

</Accordion>

<div id="h_faq_13" />

<Accordion title="新しいメソッドでは、サブスクリプションと1回限りの購入をどう区別しますか？">

新しい`validateAndLogInAppPurchase`では、`PurchaseType`パラメータが必須です。取引タイプに応じて、`one-time`または`subscription`を設定します。

</Accordion>

<div id="h_faq_14" />

<Accordion title="SDKから「Purchase validation is not enabled for this app in AppsFlyer」というエラーが返されるのはなぜですか？">

アプリに新しい`validateAndLogInAppPurchase`（v2）メソッドが実装されていますが、AppsFlyerの管理画面で製品が設定されていないためです。**設定 > ROI360 > 収益設定 > 購入とサブスクリプション**を開き、**レシート検証**または**ROI360**を選択して、設定手順を完了してください。

</Accordion>

<div id="h_faq_15" />

<Accordion title="新しいSDKビルドで、 af_purchase ではなくサンドボックスイベントだけが記録されるのはなぜですか？">

`af_purchase`は、本番環境での取引でのみ記録されます。サンドボックスの取引は、`af_purchase_sandbox_sdk`として記録されます。実際の`af_purchase`イベントを生成するには、本番環境の経路でテストしてください。iOSではTestFlight以外、Androidではライセンステスター以外を使用します。

</Accordion>

<div data-zendesk-anchors="faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F how-do-i-know-which-apps-still-use-legacy=h_faq_01 what-happens-on-september-7-2026=h_faq_02 will-enabling-new-receipt-validation-affect-live-apps=h_faq_03 what-happens-to-users-on-old-app-versions=h_faq_04 can-i-switch-from-receipt-validation-to-roi360-later=h_faq_05 can-i-skip-appsflyer-purchase-validation-entirely=h_faq_06 what-happens-if-store-validation-service-has-outage=h_faq_07 why-did-my-dashboard-revenue-change-after-migration=h_faq_08 where-does-custom-af-revenue-go=h_faq_09 will-partners-see-new-gross-revenue-in-postbacks=h_faq_10 are-event-names-different-in-new-receipt-validation=h_faq_11 sdk-validation-response-for-content-gating=h_faq_12 do-i-need-to-change-anything-for-subscriptions-vs-one-time=h_faq_13 sdk-returning-purchase-validation-not-enabled=h_faq_14 new-sdk-build-only-logging-sandbox-events=h_faq_15" />
