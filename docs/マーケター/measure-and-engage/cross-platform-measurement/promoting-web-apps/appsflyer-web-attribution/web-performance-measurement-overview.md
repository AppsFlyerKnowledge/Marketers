---
title: Web Performance Measurement ｜ 概要
metadata:
  keywords:
    - Agencies
    - Web Attribution
    - Web Attribution SDK
    - Premium
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T15:07:53Z'
  edited_at: '2026-11-18T18:25:32Z'
  id: 43521734577809
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43521734577809
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** Web Performance Measurementを使用すると、Webサイトへの流入につながったメディアソースとキャンペーンを特定し、その訪問が後の行動に与える影響を継続的に計測できます。初回訪問から生涯価値の計測まで、ユーザーの一連の行動を記録してアトリビューションを行い、ユーザー獲得（初めて訪問したユーザー）とリエンゲージメントの両方を計測できます。

<div id="about-web-performance-measurement" />

## Web Performance Measurementについて

Webアトリビューションとは、ユーザーのWebサイト訪問や、その後の行動につながったメディアソースとキャンペーンを特定する仕組みです。

Web訪問は、サイトの閲覧行動であると同時に、その直前に発生した広告へのエンゲージメントを表します。クリックとインストールを照合するモバイルのアトリビューションとは異なり、Web訪問では、遷移先URLやヘッダーに流入元の情報が含まれるため、最初の照合をその場で行えます。

この記事では、初回のWebサイト訪問から生涯価値の計測まで、ユーザーの行動をどのように記録・識別・計測するか、Web Performance Measurementの一連の処理を説明します。この仕組みにより、初めて訪問したユーザーを識別してアトリビューションを行うユーザー獲得と、再訪問ユーザーを対象としたキャンペーンの効果を計測するリターゲティング・リエンゲージメントの両方に対応します。

<div id="if-you-use-people-based-attribution-pba" />

#### People-Based Attribution（PBA）をご利用の場合

現在<Anchor target="_blank" href="/marketers/ja/docs/people-based-attribution-pba">People-Based Attribution（PBA）</Anchor>をご利用の場合は、より詳細なアトリビューションと追加のシグナルを活用できるWeb Performance Measurementへの移行をご検討ください。

<div id="the-web-performance-measurement-flow" />

### Web Performance Measurementの処理の流れ

Web Performance Measurementは、サイトへの訪問データを、マーケティングに活用できる情報へと変換する一連のステップで構成されています。

1. [データの収集](#1-data-collection)：Web SDK（Pixel）またはS2S（サーバー間）APIを通じて、ユーザーの行動データを収集します。
2. [訪問の記録](#2-visit-recording)[：](/docs/web-performance-measurement-overview#2-visit-recording)ユーザーのWebサイトへのアクセスを検出し、流入元がまだ不明でも訪問イベントを記録します。
3. [メディアソースの判定](#3-media-source-resolution)：定められた優先順位でURLパラメータを解析し、メディアソースを特定します。
4. [ユーザー識別のための30分間の待機](#4-the-30minute-identity-delay)：ログインを通じてユーザーを識別できるよう、アトリビューションの確定を30分間待機します。
5. [ユーザー情報の紐付けと識別](#5-stitching-and-identity-resolution)：現在のセッションを、継続して使用するカスタマーユーザーID（CUID）またはブラウザのCookieに紐付けます。
6. [ユーザー獲得イベント](#6-user-acquisition-ua-event)：ユーザー獲得のルックバック期間内に、獲得とみなすイベント（`first_visit`やカスタム獲得イベントなど）を記録します。
7. [ユーザー獲得前の期間](#7-preacquisition-period)：初回訪問からユーザー獲得イベントまでの間に発生したイベントのアトリビューションを行います。
8. [リエンゲージメントと再獲得](#8-reengagement-and-reacquisition)：休眠期間に基づいて再訪問ユーザーのアトリビューションを行い、リエンゲージメントか再獲得かを判定します。
9. [LTV計測](#9-ltv-measurement)：アトリビューション期間に従って、その後のイベントと収益のアトリビューションを行い、ユーザーの生涯価値を計測します。

<div id="the-web-performance-measurement-process---step-by-step" />

## Web Performance Measurementのステップ別の処理

以降のセクションでは、各ステップを詳しく説明します。

<div id="1-data-collection" />

<Accordion title="1. データの収集">

ユーザーがランディングページにアクセスすると、AppsFlyerは実装済みのリスナーを通じてその行動を取得します。

* **Web SDK（Pixel）**：<Anchor target="_blank" href="/marketers/ja/docs/integrate-appsflyer-web-sdk">Webサイトに直接、またはGoogle Tag Manager（GTM）経由で実装する</Anchor>クライアント側のコードスニペットです。
* **S2S（サーバー間）API**：ブラウザの計測防止機能や広告ブロッカーの影響を受けにくい、堅牢なサーバー側の連携です。AppsFlyerに送信する前にデータに情報を追加することもできます。 S2S連携は、お客様のサーバーから直接、またはGoogle Tag Managerのサーバーサイド機能を通じて行えます。

</Accordion>

<div id="2-visit-recording" />

<Accordion title="2. 訪問の記録">

セッションデータを収集した後、最初の訪問記録を作成するかどうかを判定します。これは、実際のメディアソース判定やアトリビューションの前に、ユーザーの行動データを記録する前処理です。すべてのセッションが訪問として記録されるわけではありません。

新しいセッションでサイトにアクセスした場合や、識別可能な流入元パラメータが含まれる場合に訪問を記録します。除外ドメインからの訪問は無視します。この訪問記録のルールにより、セッションの重複計上を防ぎます。

詳細は、<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution#ステップ1--訪問の記録">訪問の記録</Anchor>をご覧ください。

</Accordion>

<div id="3-media-source-resolution" />

<Accordion title="3. メディアソースの判定">

データを収集して訪問を記録した後、定められた優先順位に従ってデータを評価します。この優先順位による判定は、AppsFlyer独自のパラメータと業界標準のパラメータの両方に対応しています。そのため、**移行時に既存のアトリビューションリンクを変更する必要はありません**。優先順位に従って最初に条件を満たしたシグナルを使用し、訪問の流入元を判定します。

* **PID**：最初に、AppsFlyer独自のパラメータを確認します。
* **UTMパラメータ**：PIDがない場合は、`utm_source`などの標準的なタグを確認します。
* **クリックID**：次に、Google Click ID（`gclid`）やTikTok Click ID（`ttclid`）など、ネットワーク固有のIDを確認します。
* **リファラ**：最後の判定手段として、ユーザーが訪問直前に閲覧していたページのURLを特定します。

詳細は、<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution#ステップ2--メディアソースの判定">メディアソースの判定</Anchor>をご覧ください。

</Accordion>

<div id="4-the-30minute-identity-delay" />

<Accordion title="4. ユーザー識別のための30分間の待機">

多くのユーザーが訪問から30分以内にログインするため、AppsFlyerはアトリビューションの確定を意図的に30分間待機します。この間にCUIDを取得することで、Cookieの有効期限が切れた再訪問ユーザーを元の流入元に正しく紐付け、「オーガニック」と誤判定することを防ぎます。

</Accordion>

<div id="5-stitching-and-identity-resolution" />

<Accordion title="5. ユーザー情報の紐付けと識別">

流入元の特定と30分間の待機が完了すると、分散しているユーザーのセッションを1つのジャーニーに紐付けます。

* **CUIDによる紐付け**：カスタマーユーザーID（ハッシュ化されたメールアドレスなど）を取得できた場合は、セッションをユーザーのデバイスをまたぐ履歴に紐付けます。
* **Cookieによる代替**：CUIDを取得できない場合はブラウザのCookieを使用します。ただし、Cookieはデバイス固有で、識別子としての安定性は低くなります。

</Accordion>

<div id="6-user-acquisition-ua-event" />

<Accordion title="6. ユーザー獲得イベント">

ユーザーの識別が完了すると、そのユーザーを獲得したとみなす特定のアクションを確認します。業界標準では`first_visit`を使用しますが、広告の誤クリックや即時離脱の可能性があるため、獲得を判断するシグナルとしては弱いことがあります。登録や購入などのカスタム獲得イベントを設定すると、単に興味を持ってクリックしただけではなく、意味のある行動につながった流入元に長期的な価値（LTV）を計上できます。

ユーザー獲得イベントが発生すると、<strong>ルックバック期間（ユーザー獲得）</strong>に指定した期間をさかのぼり、アトリビューション先となる非オーガニックの訪問を探します。この設定は、ユーザーの訪問からユーザー獲得イベントの完了までに許容される最大期間を定義します（デフォルトは30日）。このルックバック期間内に非オーガニックのタッチポイントが見つからない場合、ユーザー獲得イベントはオーガニックとみなされ、アトリビューションは行われません。カスタムイベントのルックバック期間は、AppsFlyerにWebアプリを追加する際に設定できます。<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#lookback-window-user-acquisition">ルックバック期間（ユーザー獲得）</Anchor>をご覧ください。

ビジネスモデルに応じて、次のようなイベントをユーザー獲得のトリガーとして定義できます。

* **登録完了イベント（銀行アプリなど）**。登録手続きが正常に完了した時点でのみ、獲得イベントが発生します。
* **初回注文イベント（フードデリバリーアプリなど）**。閲覧やカートへの追加は対象にならず、取引が正常に完了した時点でのみイベントが発生します。
* **サブスクリプション有効化イベント（ストリーミングやSaaSのアプリなど）**。トライアルの開始やアプリのインストールではなく、サブスクリプションが確定した時点で獲得イベントを記録します。

ユーザー獲得イベントの設定については、<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#ユーザー獲得の設定">ユーザー獲得の設定</Anchor>をご覧ください。

</Accordion>

<div id="7-preacquisition-period" />

<Accordion title="7. ユーザー獲得前の期間">

ユーザーを識別してから獲得するまでの間には、「ユーザー獲得前の期間」と呼ばれる空白期間が生じることがあります。この期間は、デフォルトの`first_visit`に代えてカスタムユーザー獲得（UA）イベントを定義した場合にのみ関係します。この期間中も、ユーザーは登録や初回購入などの正式な獲得イベントを完了する前に、カートへの商品追加、商品の閲覧、コンテンツへのエンゲージメントなど、意味のある行動を取ることがあります。

AppsFlyerは、これらの獲得前のイベントを収集して流入元の成果として計測し、レポートでは獲得前であることを示すフラグを付けます。獲得前と獲得後のアトリビューションの主な違いは、アトリビューション期間です。獲得前のイベントは、ユーザーを獲得したとみなすUAイベントより前に発生するため、アトリビューション期間が短く、UAイベントのルックバック期間と同じ長さになります。カスタムUAイベントが発生してユーザーを獲得すると、アトリビューション期間が延長され、LTVを計測します。これにより、そのユーザーを獲得した流入元に長期的な成果を計上します。

</Accordion>

<div id="8-reengagement-and-reacquisition" />

<Accordion title="8. リエンゲージメントと再獲得">

獲得したユーザーは、その後サイトに戻ってくることがあります。既存ユーザーが広告をクリックしてサイトを再訪問すると、リエンゲージメント（再訪問）のアトリビューションが行われます。

*リエンゲージメント*が既存ユーザーを対象とする一方、長期間利用していなかったユーザーの再訪問は*再獲得*に分類される場合があります。再獲得の対象となるには、まず、離脱したユーザーとみなすための**休眠期間**（デフォルトは90日）を超える必要があります。この期間を過ぎたユーザーが戻ってくると、通常の再訪問ではなく、新しいユーザー獲得イベントを記録します。

詳細は、<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#リエンゲージメントの設定">リエンゲージメントの設定</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#再獲得の設定">再獲得の設定</Anchor>をご覧ください。

</Accordion>

<div id="9-ltv-measurement" />

<Accordion title="9. LTV計測">

最初の獲得キャンペーンでも、その後のリターゲティング施策でも、最終的な目的はユーザーがもたらす価値の合計を継続的に計測することです。ユーザーのアトリビューション先が確定すると、その後のアクティビティを計測して生涯価値（LTV）を算出します。

この計測には**アトリビューション期間**が適用され、デフォルトでは「無期限」に設定されています。これにより、リピート購入やサブスクリプションの更新など、その後のすべての行動が、最初にサイトへの流入をもたらした流入元の成果として計測されます。このような長期的なデータを収集することで、単なるコンバージョン数にとどまらず、キャンペーンの実際の広告費用対効果（ROAS）を把握できます。

**アトリビューション期間**の設定については、<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#アトリビューション期間">アトリビューション期間</Anchor>をご覧ください。

</Accordion>

<div data-zendesk-anchors="about-web-attribution=web-performance-measurement%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KGMK4P46QE2HQHADD25TPCQF=web-performance-measurement%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 if-you-use-peoplebased-attribution-pba=people-based-attributionpba%E3%82%92%E3%81%94%E5%88%A9%E7%94%A8%E3%81%AE%E5%A0%B4%E5%90%88 h_01KH0P7BB9KF19S8XRH49DKMZA=people-based-attributionpba%E3%82%92%E3%81%94%E5%88%A9%E7%94%A8%E3%81%AE%E5%A0%B4%E5%90%88 the-appsflyer-web-attribution-flow=web-performance-measurement%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C h_01KGMK4P4614EEQ28V5FV32CY5=web-performance-measurement%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C the-appsflyer-web-attribution-process-step-by-step=web-performance-measurement%E3%81%AE%E3%82%B9%E3%83%86%E3%83%83%E3%83%97%E5%88%A5%E3%81%AE%E5%87%A6%E7%90%86 h_01KGMK4P46HTB82K2PH9V0E33B=web-performance-measurement%E3%81%AE%E3%82%B9%E3%83%86%E3%83%83%E3%83%97%E5%88%A5%E3%81%AE%E5%87%A6%E7%90%86 h_01KGMK4P46VJ0NF1FKFRS8V6J2=1-data-collection h_01KGMK4P46GWBP56NJM2ENARTR=2-visit-recording h_01KGMK4P46ZKS856R5C5KEQDBK=3-media-source-resolution h_01KGMK4P465777YN9MQ1JYZ7HT=4-the-30minute-identity-delay h_01KGMK4P46GFBZTMHDVW2MD3K1=5-stitching-and-identity-resolution h_01KGMK4P46MBT49ECD7RFHDY3X=6-user-acquisition-ua-event h_01KGMK4P46XYPVFV67F000EM6C=7-preacquisition-period h_01KGMK4P472B4TFGVR4VBH4REH=8-reengagement-and-reacquisition h_01KGMK4P47E9TPX0S26TTPW4CB=9-ltv-measurement" />
