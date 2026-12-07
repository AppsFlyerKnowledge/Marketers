---
title: X Ads（旧Twitter Ads） ｜ よくある質問とデータの差異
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
  created_at: '2021-11-09T09:34:59Z'
  edited_at: '2026-11-18T18:29:32Z'
  id: 4410464352017
  locale: ja
  section: X Ads (formerly Twitter Ads)
  section_id: 6551370375569
  url: https://support.appsflyer.com/hc/ja/articles/4410464352017
---
> **概要：** X Adsのよくある質問と、データに差異が生じる原因を説明します。

<div id="x-ads-faq-and-discrepancies" />

## X Adsのよくある質問とデータの差異

<div id="who-can-perform-the-twitter-setup-on-appsflyer" />

<Accordion title="AppsFlyerで設定できるのは誰ですか？">

AppsFlyerとX Adsの連携を承認するユーザーには、X Adsアカウントの管理者権限が必要です。

</Accordion>

<div id="what-happens-if-no-twitter-accounts-are-selected-for-attributing-on-appsflyer" />

<Accordion title="AppsFlyerでアトリビューション対象のX Adsアカウントを選択しないと、どうなりますか？">

アトリビューションの対象は、選択したアカウントのキャンペーンです。アカウントを選択していない場合、X Adsの設定画面にアプリ内イベントのマッピングが表示されていても、アプリ内イベントもアトリビューション情報もX Adsに送信されません。

</Accordion>

<div id="do-the-account-owner-and-the-team-members-see-the-same-twitter-data" />

<Accordion title="アカウント所有者とチームメンバーには、同じX Adsデータが表示されますか？">

いいえ。アカウント所有者には、接続済みのすべてのX Adsアカウントが表示されます。チームメンバーには、自分が接続したX Adsアカウントのみが表示されます。

</Accordion>

<div id="how-do-i-disconnect-twitter-from-appsflyer" />

<Accordion title="AppsFlyerとX Adsの接続を解除するには、どうすればよいですか？">

X AdsアカウントからAppsFlyerとの接続を解除できます。以下の手順は、デスクトップまたはノートPCのブラウザーでX Adsアカウントにログインしていることを前提としています。

1. X Adsにログインします。
2. 左側のメニューで、**もっと見る** > **設定とプライバシー**をクリックします。
3. **セキュリティとアカウントアクセス** > **アプリとセッション** > **連携しているアプリ**に移動します。
4. AppsFlyerをクリックします。
5. <strong>「アクセス権を取り消す」</strong>をクリックします。

必要に応じて、AppsFlyerアカウントに戻り、<Anchor target="_blank" href="/marketers/ja/docs/x-ads-formerly-twitter-ads-integration-setup">別のX Adsアカウントを接続</Anchor>できます。

</Accordion>

<div id="is-it-possible-to-attribute-installs-to-multiple-twitter-accounts" />

<Accordion title="複数のX Adsアカウントにインストールをアトリビューションできますか？">

はい。ただし、X Ads側での操作が必要です。まず、接続の仕組みを説明します。

AppsFlyerアカウントに接続できるXのユーザー名（ハンドル）は、**1つのみ**です。ユーザー名を接続すると、そのX Adsアカウントが、AppsFlyer管理画面のX Ads設定に表示されます。

チームメンバーもX Adsアカウントを持っている場合、そのメンバーのユーザー名は自分のユーザー名とは異なるため、メンバーのユーザー名をAppsFlyerに接続することはできません。 **AppsFlyerアカウントには、既に自分のユーザー名が接続されている**ためです。メンバーのX AdsアカウントもAppsFlyerに表示するには、メンバーから、**自分のユーザー名に、そのX Adsアカウントの管理者権限を付与してもらう**必要があります。

例として、チームメンバーをJenny、ユーザー名を@jennyとします。自分のユーザー名は@niviで、AppsFlyerに接続しているのもこのユーザー名とします。 JennyのX AdsアカウントをAppsFlyerアカウントに表示するには、**Jennyから、自分のユーザー名にJennyのX Adsアカウントの管理者権限を付与してもらう**必要があります。 Jennyが自分のX Adsアカウントへのアクセス権をNiviに付与します。逆ではありません。これにより、AppsFlyerはNiviのユーザー名を参照し、Jennyのアカウントを含め、そのユーザー名に関連付けられたすべての広告アカウントを確認できるようになります。

**JennyのX AdsアカウントをAppsFlyerに接続するには、次の手順に従ってください。**

1. Jennyが、@jennyのユーザー名で<Anchor target="_blank" href="https://ads.x.com/">X Ads</Anchor>にログインします。
2. Jennyが、自分のX Adsアカウントのアクセス設定を開き、@niviに**アカウント管理者**の権限を付与します。 Xヘルプセンターの<Anchor target="_blank" href="https://help.x.com/en/business-and-advertising/multi-user-login-faq">マルチユーザーログインに関するよくある質問</Anchor>を参照してください。
3. JennyがAppsFlyerにログインし、**連携** > **パートナー連携** > **有効な連携**に移動します。**X Ads**を検索して選択します。
4. 連携設定にJennyのX Adsアカウントが表示され、連携を設定できるようになります。 Jennyには、自分のX Adsアカウントのみが表示されます。アカウント管理者には、Jennyのアカウントを含め、接続済みのすべてのX Adsアカウントが表示されます。

</Accordion>

<div id="any-special-instructions-for-agencies" />

<Accordion title="代理店向けの特別な設定はありますか？">

はい。  
代理店が新しいX Adsキャンペーンを作成する際は、キャンペーン名の先頭に代理店名とアンダースコアを付ける必要があります（例：「AgencyName\_Campaign1」）。

<div id="note" />

> 📘 **注意**
>
> AppsFlyerとX Adsを接続するには、広告主がX Adsの権限を設定し、代理店によるX Adsの広告運用を許可する必要があります。

詳しくは、<Anchor target="_blank" href="/partners/ja/docs/about-agency-accounts#srnの設定">こちら</Anchor>を参照してください。

</Accordion>

<div id="do-you-make-twitters-raw-data-available-to-agencies" />

<Accordion title="代理店はX Adsのローデータを取得できますか？">

X Adsの利用規約では代理店はサードパーティとみなされるため、AppsFlyerは代理店にX Adsのローデータを提供していません。

</Accordion>

<div id="im-clicking-save-close-but-twitters-configuration-is-not-saved-help" />

<Accordion title="「保存して閉じる」をクリックしても、X Adsの設定が保存されません。どうすればよいですか？">

過去に別のアトリビューションプロバイダーでX Adsのインストールを計測していた場合、AppsFlyerの管理画面でX Adsを設定すると、以下のエラーが表示される場合があります。

**エラー：このアプリは、別のアトリビューションプロバイダーに関連付けられています。 AppsFlyerに関連付けてください。**

また、次のエラーが表示される場合もあります。  

<Image align="center" alt="" src="https://files.readme.io/e7fb5a1a1ea41316b17ac59360090ea8bd6bc5eb9af7c032b1ab105d1264939d-51444645966097.png" />

**エラー：X Adsの設定を保存する際にエラーが発生しました。一部のアカウントを更新できませんでした：XX。同じ（appid, conversionType）に複数のプロバイダーIDがあります。対象イベント：appid2872。**

アカウントの選択を保存できない場合、そのX Adsアカウントが、以前X Ads側で別のプロバイダーに関連付けられていた可能性があります。次の手順で解決します。

* X Adsに連絡し、他のプロバイダーとの関連付けを解除するよう依頼します。
* 有効なアカウント名を選択します。
* <strong>「保存して閉じる」</strong>をクリックします。
* 解決しない場合は、以前の計測プロバイダーに連絡し、アカウントに関連付けられた過去のX Adsタグを削除するよう依頼してください。

</Accordion>

<div id="how-can-i-set-up-retargeting-campaigns-with-twitter" />

<Accordion title="X Adsのリターゲティングキャンペーンは、どのように設定しますか？">

X Adsのリターゲティングキャンペーンの詳しい設定方法は、こちらを参照してください。

</Accordion>

<div id="does-retargeting-affect-inapp-events-sending-to-twitter" />

<Accordion title="リターゲティングは、X Adsに送信するアプリ内イベントに影響しますか？">

はい。リターゲティングが有効な場合、X Adsの要請に従い、AppsFlyerはaf\_app\_openedイベントのポストバックをX Adsに送信しません。  
X Adsの設定画面で選択できる場合でも、リターゲティングではaf\_app\_openedのポストバックは送信されません。

</Accordion>

<div id="how-can-i-stop-measuring-twitter-attributions" />

<Accordion title="X Adsのアトリビューション計測を停止するには、どうすればよいですか？">

X Adsとの連携を無効にするには、すべてのアカウントの選択を解除し、<strong>「保存して閉じる」</strong>をクリックします。

</Accordion>

<div id="can-an-agency-measure-twitter-attributions-for-advertisers" />

<Accordion title="代理店は、広告主のX Adsアトリビューションを計測できますか？">

はい。  
AppsFlyerとX Adsを接続するには、広告主がAppsFlyer管理画面のX Adsパートナーページで、有効なアカウントを少なくとも1つ選択する必要があります。  
その後、代理店が自社の代理店ダッシュボードからX Adsアカウントを直接接続します。

</Accordion>

<div id="can-an-agency-configure-inapp-events-for-twitter" />

<Accordion title="代理店はX Adsのアプリ内イベントを設定できますか？">

代理店は、X Adsのアプリ内イベントを設定できません。 Meta Adsと同様に、広告主が設定する必要があります。

</Accordion>

<div id="for-how-long-do-you-keep-twitter-s-userlevel-data" />

<Accordion title="X Adsのユーザーレベルデータは、どのくらいの期間保持されますか？">

X Adsは、インストールから3か月後に、アトリビューションプロバイダーがユーザーレベルデータを削除することを求めています。そのため、アプリのインストールから3か月が経過した後にユーザーが実行したイベントは、オーガニックとしてカウントされます。

過去の集計データは変わりません。

</Accordion>

<div id="why-do-i-see-duplicated-cost-data" />

<Accordion title="コストデータが重複して表示されるのはなぜですか？">

X Adsでは、キャンペーンの設定時に、1つのキャンペーンに複数のアプリを追加できます。 X Adsがコストを報告すると、AppsFlyerでは、キャンペーンの総コストがアプリごとに分割されず、各アプリに表示されます。

たとえば、AndroidアプリとiOSアプリで、コスト$1,000のキャンペーンを1つ運用した場合、AppsFlyer管理画面では、AndroidとiOSの両方のアプリに$1,000と表示されます。それぞれ$500のように、コストが分割されることはありません。

コストの重複を防ぐため、ラインアイテム / キャンペーンごとに、アプリを1つのみ設定することをお勧めします。

</Accordion>

<div id="im-trying-to-link-my-twitter-account-with-appsflyer-but-i-get-an-error-message" />

<Accordion title="X AdsアカウントをAppsFlyerに接続しようとすると、エラーメッセージが表示されます。">

AppsFlyerからアトリビューションデータを受信するには、X Adsアカウントが有効な広告アカウントである必要があります。

**次の手順で解決します。**

1. X Adsからログアウトします。
2. AppsFlyerのサイドメニューで、**連携 > パートナー連携 >** **有効な連携**を選択します。
3. X Adsを検索して選択します。パートナーの設定画面が開きます。
4. **連携**タブで、<strong>「パートナーを有効化」</strong>をクリックします。
5. <strong>「X Adsでログイン」</strong>をクリックします。  
   X Adsのログイン画面が開きます。
6. X Adsアカウントでログインします。

</Accordion>

<div id="discrepancies-between-x-ads-and-appsflyer" />

## X AdsとAppsFlyerのデータの差異

AppsFlyerはX Adsと緊密に連携していますが、X Adsのダッシュボードと、AppsFlyerのダッシュボード・レポートとの間に差異が生じる場合があります。

広告主の皆様にご理解いただきたい、主な原因は以下のとおりです。

| 原因 | X Ads | AppsFlyer |
| --- | --- | --- |
| **アトリビューション期間** | X Adsではアトリビューション期間を設定でき、クリックスルーとビュースルーの両方に対応しています。デフォルトは、クリックスルーが14日、ビュースルーが1日です。 | AppsFlyerでX Adsのアトリビューションルックバック期間を、X Adsと同じ値に設定していない場合、差異が生じる可能性があります。 |
| **複数チャネル間のアトリビューション** | X Adsは、他のメディアソースにかかわらず、上記の方法でアトリビューションを行います。 | AppsFlyerは、ラストクリックアトリビューションを使用します（詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model">こちら</Anchor>を参照してください）。 |
| **タイムゾーンの違い** | X Adsのタイムゾーンは、広告主がアプリに設定したタイムゾーンに基づきます。 | AppsFlyerのデフォルトタイムゾーンはUTC±00:00ですが、広告主が任意のタイムゾーンに変更できます。 |
| **インストール時刻の違い** | X Adsは、クリック時刻（「エンゲージメント時刻」）を基準にインストールを表示します。 | AppsFlyerは、アプリの初回起動時刻を表示します。 |
| **アトリビューションの接触タイプ** | X Adsは、自社のクリックとインプレッションに基づいてアトリビューションを行います。 | AppsFlyerは、ビュースルーよりもクリックスルーのアトリビューションを優先します。 X Adsがインプレッションをカウントしていても、クリックスルーアトリビューション期間内に他のメディアソースのクリックをAppsFlyerが検出した場合、AppsFlyerの管理画面では、そのクリックにアトリビューションします。 X Adsは、自社のインプレッションにアトリビューションし、そのダッシュボードに表示します。 |
| **X Adsのデータ共有設定** | X Adsでは、ユーザーが<Anchor target="_blank" href="https://twitter.com/settings/account/personalization">サードパーティとの個人データの共有</Anchor>を拒否できます。これには、ユーザーがエンゲージした広告の情報も含まれます。<br /><br />X Adsのダッシュボードの統計には、データ共有を拒否したユーザーも含め、すべてのエンゲージメントが反映されます。 | AppsFlyerは、これらのX Adsユーザーの集計データを表示しますが、ユーザーレベルのローデータは報告しません（<Anchor target="_blank" href="/marketers/ja/docs/x-ads-formerly-twitter-ads-setup-guide-overview#x-adsのユーザープライバシー">詳細</Anchor>）。 |
| **X Adsのリエンゲージメントの集計方法** | X Adsは、ユニークユーザー数をカウントします。同じキャンペーンによってユーザーが複数回リエンゲージメントした場合、X Adsは1件のコンバージョンとして表示します。 | AppsFlyerは、リエンゲージメントの発生ごとにカウントするため、同じケースでも複数のコンバージョンとして表示します。 |

<div id="note-1" />

> 📘 **注意**
>
> <Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud">AppsFlyerの検証ルール</Anchor>によって、X Adsには表示されるインストールの一部がAppsFlyerのダッシュボードには表示されず、結果に差異が生じる場合があります。

<div data-zendesk-anchors="twitter-ads-faq-and-discrepancies=x-ads%E3%81%AE%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 h_01HE7S15F9YR28FBA1TYCE3N0X=x-ads%E3%81%AE%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F%E3%81%A8%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 h_01HE7S15F9NSQJSP268B0WF0JP=who-can-perform-the-twitter-setup-on-appsflyer h_01HE7S15F9PFZ8CATJC5YWC6QP=what-happens-if-no-twitter-accounts-are-selected-for-attributing-on-appsflyer h_01HE7S15F989Y94YFJ7TGK7QN5=do-the-account-owner-and-the-team-members-see-the-same-twitter-data h_01HE7S15F9GNWTK2N50GAHN52Q=how-do-i-disconnect-twitter-from-appsflyer h_01HE7S15F9CE4F29R97EVCG791=is-it-possible-to-attribute-installs-to-multiple-twitter-accounts h_01HE7S15F9G4M44CB2Q1KQMJPJ=any-special-instructions-for-agencies h_01HE7S15F9VG8XMJE7YSNN245P=%E6%B3%A8%E6%84%8F h_01HE7S15F9A7BBAW8BNN6H4AKQ=do-you-make-twitters-raw-data-available-to-agencies h_01HE7S15F9MM26SGKMAPGDH9F8=im-clicking-save-close-but-twitters-configuration-is-not-saved-help h_01HE7S15F923NKTTCS3Z1C40B5=how-can-i-set-up-retargeting-campaigns-with-twitter h_01HE7S15F931EWS48QVCQYPBCH=does-retargeting-affect-inapp-events-sending-to-twitter h_01HE7S15F98VN1TS99751S34C5=how-can-i-stop-measuring-twitter-attributions h_01HE7S15F9MEKBKAQ3NA76TFKY=can-an-agency-measure-twitter-attributions-for-advertisers h_01HE7S15F921V3T885F39VSPCQ=can-an-agency-configure-inapp-events-for-twitter for-how-long-do-you-keep-twitter%E2%80%99s-userlevel-data=for-how-long-do-you-keep-twitter-s-userlevel-data h_01HE7S15F90RXSWJ7HV3GSJB65=for-how-long-do-you-keep-twitter-s-userlevel-data h_01HE7S15F9B39KV628NSD29P6P=why-do-i-see-duplicated-cost-data h_01HE7S15F9N3CCJEMAD2QB38F9=im-trying-to-link-my-twitter-account-with-appsflyer-but-i-get-an-error-message discrepancies-between-twitter-and-appsflyer=x-ads%E3%81%A8appsflyer%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 h_01HE7S15F9YWCY883DP9TEGQXK=x-ads%E3%81%A8appsflyer%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%B7%AE%E7%95%B0 h_01HE7S15FAPS2696J3KQG3P3ME=%E6%B3%A8%E6%84%8F-1" />
