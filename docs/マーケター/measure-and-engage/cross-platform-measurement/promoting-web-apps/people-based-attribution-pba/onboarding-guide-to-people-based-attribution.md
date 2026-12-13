---
title: People-Based Attribution（PBA）の導入ガイド
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2020-10-01T08:00:26Z'
  edited_at: '2026-11-18T18:25:37Z'
  id: 360013821097
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360013821097
---
> **概要：** PBAの設定チェックリストです。

<div id="setting-up-pba" />

## PBAの設定

PBAの設定に必要な作業を以下に説明し、その後の表にまとめています。

* AppsFlyerの担当CSMまたは営業担当者に連絡し、PBAを有効にします。
* ブランドのWebサイトやアプリをブランドバンドルにまとめます。
* WebサイトにWeb SDKを、アプリにモバイルSDKを実装します。
* AppsFlyerがデータを収集し、アトリビューションを行います。
  * データは複数のソースから収集されます。
  * 記録されたデータは、タッチポイントとイベントに分類されます。
  * イベントのアトリビューション先は、過去30日間のうち、直接流入を除く最後のWeb訪問です。
  * 広告主は、特定のイベントをコンバージョンイベントに指定できます。たとえば、購入などです。コンバージョンイベントはダッシュボードで分析できます。
  * ローデータを使用すると、独自の分析を行えます。
* カスタマージャーニーを分析して、キャンペーンを最適化します。

<div id="pba-set-up-steps" />

### PBAの設定手順

まず、AppsFlyerの担当CSMまたは営業担当者に連絡し、PBAを有効にしてください。その後、設定を開始します。設定作業の詳細は、以下の表を参照してください。こちらの<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQkYW2k1VUFugYLZ7Xv5esBL4kxfoNXMw0wyfRvoNGHdgiyZS5K5BE4seR2bjocK5HAArj97nlqF4By/pub?output=xlsx">スプレッドシート</Anchor>をダウンロードして、進捗の記録にご利用ください。

**推奨事項：** アプリとWebサイトに<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">CUID</Anchor>を実装してください。ユーザーが会員登録またはログインすると、AppsFlyerがCUIDを受信します。

<table><thead><tr><th> </th><th>担当</th><th>作業内容</th><th>補足</th></tr></thead><tbody><tr><td><span id="1"></span><p> 1</p></td><td><p>広告主 </p></td><td><ul><li> <span>AppsFlyerアカウントに<a href="./adding-an-app-to-appsflyer" target="_blank">Webアプリを追加します</a>。 Webアプリでは、流入を計測するWebサイトのURLを指定します。</span>このURLは、<a href="./pba-media-source-attribution-rules" target="_blank">自社サイトへのアトリビューション</a>を防ぐために使用されます。</li><li> <span><a href="./pba-brand-bundles-and-settings" target="_blank">ブランドバンドルを設定します</a>。ブランドバンドルには、ブランドのモバイルアプリとWebアプリをまとめます。</span> </li><li>必要に応じて、<a href="./pba-brand-bundles-and-settings#domain-exclusion" target="_blank">除外対象のドメイン</a>を追加します。</li></ul></td><td><ul><li><span>分析とレポートのデータは、ブランド単位に集約されます。</span></li></ul></td></tr><tr><td><span id="2"></span><p> 2</p></td><td> Webサイト管理者 </td><td><ul><li>Webアプリで指定したWebサイトに、<a href="./pba-web-sdk-integration-guide" target="_blank">Web SDK</a>を実装します。 </li><li>Web SDKで以下を設定します。  <ul><li>訪問の記録</li><li>イベントの記録</li><li><mark> <a href="./pba-web-sdk-integration-guide#identifying-users-using-customer-user-id-cuid" target="_blank">CUID</a>の設定 </mark></li><li> <a href="./test-pba-web-sdk-integration" target="_blank">SDKテストツール</a>による実装テスト </li></ul></li></ul></td><td><ul><li><span>SDKが訪問とイベントを記録します。</span></li><li><span>Google Tag Manager（GTM）、Adobe、Tealiumを使用した実装にも対応しています。</span></li><li> <strong>必須：</strong>ユーザーの会員登録またはログインの直後に、SetCustomerUserID()を呼び出してください。 CUIDがない場合は、代替方法について担当CSMにご相談ください。 </li></ul></td></tr><tr><td><span id="3"></span><p>3</p></td><td><p>広告主</p></td><td><p>Webサイト管理者が<a href="./test-pba-web-sdk-integration" target="_blank">SDKテストツール</a>を使用し、WebサイトのSDKで以下が正しく設定されていることを確認したか、チェックしてください。</p><ul><li>訪問の記録</li><li>イベントの記録</li><li>CUIDの設定</li></ul></td><td><p><mark> 広告主の方へこの手順が完了するまで、次に進まないでください。  </mark></p></td></tr><tr><td><span id="4"></span><p>4 </p></td><td><p>開発者と広告主</p></td><td><p>［任意］<a href="./web-server-to-server-events-api-for-pba-web-s2s" target="_blank">Webサーバー間通信API</a></p></td><td>サブスクリプションの自動更新など、Web関連のイベントを送信します。</td></tr><tr><td><span id="5"></span><p>5</p></td><td><p>広告主</p></td><td><ul><li> 以下を<span>コンバージョンイベントに設定します</span>。 <ul><li><span><a href="./pba-brand-bundles-and-settings#web-event-settings" target="_blank">Webイベント</a></span></li><li><span>［任意］<a href="./pba-brand-bundles-and-settings#inapp-event-settings" target="_blank">モバイルアプリ内イベント</a></span></li></ul></li></ul></td><td><ul><li><span>日次処理\*が完了してから設定してください。</span></li></ul></td></tr><tr><td><span id="6"></span><p> 6</p></td><td><p>広告主</p></td><td><p>ダッシュボードの利用開始</p></td><td><ul><li><a href="./pba-website-attribution-dashboard" target="_blank">Webサイトアトリビューション</a></li><li><a href="./pba-web-assisted-installs" target="_blank">Web経由のインストール</a></li></ul></td></tr><tr><td><span id="7"></span><p> 7</p></td><td>広告主</td><td><a href="./pba-raw-data-reports#setting-up-pba-reports-in-data-locker" target="_blank">Data Lockerの設定</a></td><td><p>タッチポイント、標準イベント、コンバージョンイベント、Web経由のインストール専用レポートなど、PBAのローデータレポートを利用できます。</p></td></tr><tr><td><span id="8"></span><p>8</p></td><td><p>広告主</p></td><td><p>［任意］<br/><a href="./pba-raw-data-reports" target="_blank">ローデータ</a>の利用開始</p></td><td><p>日次処理\*が完了すると、データを利用できるようになります。</p></td></tr><tr><td colspan="4"><span id="-due-to-processing-data-is-available-10-hours-after-midnight-utc-on-the-day-of-the-event-meaning-mondays-events-are-available-tuesday-1000-utc"></span>\* 処理の都合上、データはイベント発生日のUTC午前0時から10時間後に利用可能になります。つまり、月曜日のイベントは、火曜日の10:00 UTCから利用可能です。 </td></tr></tbody></table>

<div id="pba-data-acquisition-via-sdkapi" />

## SDK / APIによるPBAデータの収集

|  | Webプラットフォーム | モバイル（アプリ）プラットフォーム |
| --- | --- | --- |
| SDK | <Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide">Web</Anchor><ul><li>Webサイトに実装するJavaScriptタグ形式のSDK</li><li>Webサイトへの訪問とWebイベントを送信します。</li></ul> | <Anchor target="_blank" href="/marketers/ja/docs/integrate-the-appsflyer-sdk">モバイル</Anchor><ul><li>iOS、Android、Unityなどのアプリに実装するSDK</li><li>アプリのインストールとアプリ内のユーザー操作を送信します。</li></ul> |
| サーバー間通信API | <Anchor target="_blank" href="/marketers/ja/docs/web-server-to-server-events-api-for-pba-web-s2s">Webサーバー間通信</Anchor><ul><li>Webサイト上ではなく、バックエンドサーバーで発生するイベントを送信します。</li><li>例：サブスクリプションの更新</li></ul> | <Anchor target="_blank" href="/marketers/ja/docs/server-to-server-events-api-for-mobile-s2s-mobile">モバイルサーバー間通信</Anchor><ul><li>アプリ内ではなく、バックエンドサーバーで発生するイベントを送信します。</li><li>例：サブスクリプションの更新</li></ul> |

<div data-zendesk-anchors="setting-up-pba=pba%E3%81%AE%E8%A8%AD%E5%AE%9A 01H8V1XPAHGFVJRKM56S2ZQTBD=pba%E3%81%AE%E8%A8%AD%E5%AE%9A pba-setup-steps=pba%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 01ECF26CMN668ZZV6XNZA3W692=pba%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 pba-dataacquisition-via-sdkapi=sdk--api%E3%81%AB%E3%82%88%E3%82%8Bpba%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%8E%E9%9B%86 01H8V1XPAH23BV25ZCMFR7MM9Q=sdk--api%E3%81%AB%E3%82%88%E3%82%8Bpba%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%8E%E9%9B%86" />
