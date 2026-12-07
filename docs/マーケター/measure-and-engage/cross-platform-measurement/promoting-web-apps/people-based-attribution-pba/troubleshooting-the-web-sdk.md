---
title: Web SDKのトラブルシューティング
metadata:
  keywords:
    - People Based Attribution
    - People Based Attribution SDK
    - Developers
    - Marketers
    - Web Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Web Attribution
  created_at: '2019-07-22T13:55:15Z'
  edited_at: '2026-11-18T18:26:01Z'
  id: 360002075858
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360002075858
---
> **概要：** AppsFlyer Web SDKをWebサイトに直接実装した場合や、Google Tag Manager経由で実装した場合のトラブルシューティングを説明します。

<div id="sdk-added-directly" />

## SDKを直接実装した場合

SDKはWebサイトに直接実装できます。

<div id="no-data-or-partial-data-in-the-pba-dashboard" />

### PBAダッシュボードにデータが表示されない、または一部しか表示されない

| 原因 | 解決方法 |
| --- | --- |
| SDKの実装後、<Anchor target="_blank" href="/marketers/ja/docs/pba-website-attribution-dashboard">People-Based Analysisダッシュボード</Anchor>にデータが表示されるまで、最大24時間かかります。 | 24時間お待ちください。それでもデータが表示されない場合は、本記事に記載された他の原因を確認してください。 |
| Web Devキーが正しくない | <ul><li>Web SDKは、Web Devキーを使って送信されたWebイベントを識別し、データのアトリビューション先となるバンドルを判定します。</li><li><Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#ensure-that-the-sdk-is-working">正しいWeb Devキーを使用していることを確認してください。</Anchor></li></ul><Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#add-brand-bundle">ブランドバンドルページ</Anchor> |
| Web SDKをページのbody内に配置している | <ul><li>Web SDKはページのbody内にも配置できますが、AppsFlyerに送信されるデータに影響する場合があります。</li><li>ページのhead内に配置することを推奨します。</li></ul> |
| Web SDKがWebサイトのすべてのページに配置されていない | WebサイトのすべてのページにWeb SDKを配置することを推奨します。 |

<div id="events-are-not-sent" />

### イベントが送信されない

| 原因 | 解決方法 |
| --- | --- |
| Web SDKが読み込まれる前に、イベントが送信されています。この場合、ブラウザの開発者コンソールに以下のエラーが表示されます：`Uncaught ReferenceError: AF is not defined` | イベントを送信するコードより先に、Web SDKが読み込まれることを確認してください。 |
| Web Devキーが正しくない | <ul><li>PBAは、データのアトリビューション先となるバンドルを判定するために、Web Devキーを必要とします。正しいWeb Devキーを使用してください。</li><li><Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#ensure-that-the-sdk-is-working">正しいWeb Devキーを使用していることを確認してください。</Anchor></li></ul> |
| イベントの形式が正しくない | イベントが正しい形式になっていることを確認してください。<br /><br />正しいイベント形式については、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#web-sdk-event-parameters">利用可能なイベントパラメータ</Anchor>を参照してください。 |
| SDKが2回呼び出される |  |

<div id="conflicting-sdks-and-libraries" />

### SDKやライブラリの競合

多くのWeb SDKは、広く利用されているJavaScriptライブラリを使用しています。こうしたSDKは、グローバルスコープの名前も使用します。たとえば、AppsFlyerのWeb SDKは、SDKを動作させるメインオブジェクトとして**AF**を使用します。

* 別のSDKがライブラリXのバージョン1.2を使用し、AppsFlyer SDKが同じライブラリのバージョン2.1を使用している場合、競合する可能性があります。
* また、別のSDKやライブラリがグローバルスコープで**AF**をオブジェクト名に使用すると、両者が競合し、一方がもう一方を上書きする可能性があります。

<div id="sdk-added-using-google-tag-manager" />

## Google Tag Manager経由でSDKを実装した場合

* Google Tag Manager（GTM）を使用すると、Web SDKの実装時間を短縮できます。
* Web開発者にWebサイトへの追加を依頼せずに、自分で実装できます。

問題が発生した場合は、以下を確認してください。 [SDKを直接実装した場合](/docs/troubleshooting-the-web-sdk#sdkを直接実装した場合)の問題に加えて、GTM固有の問題が考えられます。

<div id="calling-the-sdk" />

### SDKの呼び出し

| 原因 | 解決方法 |
| --- | --- |
| <ul><li>Web SDKガイドでは、タグを使ってWeb SDKを追加する方法を説明しています。</li></ul><ul><li>イベントを呼び出すタグを作成する際に、SDKのタグも再び呼び出すよう設定してしまうことがあります。この設定は、問題の原因になる場合があります。</li></ul>![mceclip0.png](https://files.readme.io/77be12759c5ec5a04a517ee1b99109e8952b97d1d4280b71c51fa36304f5adbf-360003756558.png) | SDKを読み込むタグを1つ作成し、すべてのページで発火するよう設定することを推奨します。イベントを送信するタグから、SDKのタグを再度呼び出さないでください。 |

<div id="tag-priority" />

### タグの優先度

GTMでは、<Anchor target="_blank" href="https://support.google.com/tagmanager/answer/2772421?hl=en">タグの優先度を設定</Anchor>できます。これにより、タグが発火する順序を制御できます。

| 原因 | 解決方法 |
| --- | --- |
| SDKを読み込むタグの優先度が、ページの読み込み時にイベントを送信するタグより低く設定されています。その結果、イベント送信時までにSDKの初期化が完了しません。 | SDKを読み込むタグの優先度は、イベントの送信やユーザーの識別を行うタグより、必ず高く設定してください。 |

<div id="triggering-tags" />

### タグのトリガー

GTMの各タグには、そのタグをいつ発火させるかを決めるトリガーがあります。

| 原因 | 解決方法 |
| --- | --- |
| SDKを読み込むタグのトリガーが、すべてのページを対象にしていません。そのため、一部のページ訪問が記録されず、イベントも一部送信されません。 | SDKを読み込むタグには、<Anchor target="_blank" href="https://support.google.com/tagmanager/answer/7679319?hl=en">すべてのページビュー</Anchor>を対象とするトリガーを設定することを推奨します。 |
| イベントを送信するタグのトリガーが、正しく設定されていません。そのため、一部のイベントが送信されません。 | トリガーの条件を設定してください。条件の例は、以下のとおりです。<ul><li>ボタンのクリックなど、DOM要素への操作</li><li>**/thank-you-page**や **/confirmation-page**など、特定のパスを持つページへのアクセス</li></ul> |

<div id="publishing-gtm-containers" />

### GTMコンテナの公開

タグやトリガーの追加・編集など、GTMで行った変更を反映するには、GTMコンテナを公開する必要があります。 GTM経由でWeb SDKを利用していて、SDKが読み込まれない場合やイベントが送信されない場合は、[GTMコンテナが公開されているか](https://support.google.com/tagmanager/answer/6107163?hl=en)確認してください。

<div data-zendesk-anchors="sdk-added-directly=sdk%E3%82%92%E7%9B%B4%E6%8E%A5%E5%AE%9F%E8%A3%85%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88 no-data-or-partial-data-in-the-pba-dashboard=pba%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AB%E3%83%87%E3%83%BC%E3%82%BF%E3%81%8C%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84%E3%81%BE%E3%81%9F%E3%81%AF%E4%B8%80%E9%83%A8%E3%81%97%E3%81%8B%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84 events-are-not-sent=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%8C%E9%80%81%E4%BF%A1%E3%81%95%E3%82%8C%E3%81%AA%E3%81%84 conflicting-sdks-and-libraries=sdk%E3%82%84%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E7%AB%B6%E5%90%88 sdk-added-using-google-tag-manager=google-tag-manager%E7%B5%8C%E7%94%B1%E3%81%A7sdk%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88 calling-the-sdk=sdk%E3%81%AE%E5%91%BC%E3%81%B3%E5%87%BA%E3%81%97 tag-priority=%E3%82%BF%E3%82%B0%E3%81%AE%E5%84%AA%E5%85%88%E5%BA%A6 triggering-tags=%E3%82%BF%E3%82%B0%E3%81%AE%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC publishing-gtm-containers=gtm%E3%82%B3%E3%83%B3%E3%83%86%E3%83%8A%E3%81%AE%E5%85%AC%E9%96%8B" />
