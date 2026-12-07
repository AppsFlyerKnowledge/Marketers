---
title: ユーザー招待のアトリビューション
metadata:
  keywords:
    - OneLink
    - Advertisers
    - User invite
    - Developers
    - Marketers
    - Text-to-App
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Text-to-App
  created_at: '2017-08-30T12:13:45Z'
  edited_at: '2026-11-26T15:00:49Z'
  id: 115004480866
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/115004480866
---
> **概要：** 既存ユーザーによる紹介で獲得したアプリの新規インストールを記録し、アトリビューションを行います。

<Image align="center" alt="Invite_Attribution_new.png" src="https://files.readme.io/ee6793f57e16e7b051d1651108d7408482dff15501d9d786b5ca250e71d54ed4-360002880777.png" />

<div id="about-user-invite-attribution" />

## ユーザー招待のアトリビューションについて

ユーザー招待とは、既存のアプリユーザーが友だちなどにリンクを共有し、アプリのダウンロードや起動へ誘導することです。

ユーザー招待のアトリビューションでは、新規インストールやエンゲージメントを、紹介したユーザーに紐づけます。

ユーザー招待のアトリビューションでは、次のことができます。

* ユーザー招待にかかるコストとROIを分析する。ユーザー招待のためにアプリ内の広告枠を使用すると、その枠で広告収益を得る機会は失われます。ユーザー招待と他の活用方法で、どちらのROIが高いかを確認したい場合に役立ちます。
* 紹介数が特に多いユーザーの情報を記録する。他のユーザーをアプリに招待するユーザーは、アプリへの関与が深く、価値の高いユーザーです。リターゲティングや特典付与の対象として検討できます。

リンクのデータを使用して、次のこともできます。

* 新規ユーザーの体験をカスタマイズする。たとえば、アプリを開いたときに特定のコンテンツを表示したり、全員共通の歓迎メッセージをユーザーに合わせて変更したりできます。メッセージの例：「Johnさん、こんにちは！友だちのMariaさんが、あなたにゲームの対戦を申し込んでいます。今すぐプレイしましょう！」
* 紹介者に特典を付与する。[詳細はこちら](/docs/user-invite-attribution#reward-referrers-for-user-invite-installs)

ユーザーが他の人に共有する招待リンクは、アプリに実装されたAppsFlyer SDKが生成するOneLinkカスタムリンク（短縮URL）です。 OneLinkの設定に応じて、招待を受けたユーザーを適切なアプリストアやアプリへ誘導できます。また、ディープリンクやディファードディープリンクで、アプリ内の特定のページに誘導することもできます。 <Anchor target="_blank" href="/marketers/ja/docs/onelink-guide">OneLinkの詳細はこちら</Anchor>

<div id="flow" />

### 処理の流れ

処理は、次のように進みます。

1. ユーザーAが、友だちにアプリを共有するため、アプリ内でタップ操作を行います。（ユーザーAは、アプリをインストールしてログインしている状態です。）
2. タップすると、ユーザーAを識別するパラメータを含むリンクが生成されます。
3. ユーザーAが、メール、WhatsApp、SMSなどでユーザーBにリンクを送信します。
4. ユーザーBの状況や操作に応じて、次のように動作します。
   * アプリがインストールされている場合は、アプリが開きます。ディープリンクでユーザーBをアプリ内の特定のページに誘導したり、ユーザーBに特典を付与したりできます。
   * アプリがインストールされていない場合は、適切なアプリストアへ誘導されます。アプリの初回起動後、ディファードディープリンクでユーザーBを特定のページに誘導したり、ユーザーAに特典を付与したりできます。
   * ユーザーBがアプリ内イベントを実行した場合は、ユーザーAに特典を付与できます。

<div id="viewing-data" />

## データの確認

ユーザー招待のデータは、AppsFlyerのダッシュボードとレポートで確認できます。 AppsFlyerのダッシュボードでは、次の項目で絞り込むと、ユーザー招待のアトリビューションを確認できます。

* **メディアソース**：App invites。
* **チャネル**：マーケターが指定した値。
* **キャンペーン**：マーケターが指定した値。

レポートに使用されるメディアソース（`pid`パラメータ）は、SDKからデフォルト値の`af_app_invites`で送信されます。

<div id="procedures" />

## 設定手順

**ユーザー招待リンクの作成手順**：

1. <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>を作成します。
2. チャネルとキャンペーンのパラメータの値を決めます。[パラメータ](/docs/user-invite-attribution#parameters)を参照してください。
3. リンクをどのような用途に使用するかを決めます。代表的な用途は、次のとおりです。
   * 新規ユーザーを、ディープリンクでアプリ内の特定のページへ誘導する。
   * 紹介したユーザーを記録する。
   * 新規ユーザーに特典を付与する。
4. AndroidとiOSの開発者と相談し、リンクの用途に合わせて、各パラメータにどの役割を持たせるかを決めます。利用可能な[パラメータ](/docs/user-invite-attribution#parameters)を確認してください。
5. 開発者に<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/getting-started-1">ディープリンクの実装</Anchor>を依頼します。各パラメータに応じて意図した動作になるよう、コードを実装してもらいます。
6. 開発者に、以下のプラットフォームでユーザー招待を実装するよう依頼します。

   <Tabs>
   <Tab title="Android">

   Dev Hubの[Android向けユーザー招待の実装手順](https://dev.appsflyer.com/hc/docs/dl_android_user_invite)を参照してください。

   </Tab>

   <Tab title="iOS">

   Dev Hubの[iOS向けユーザー招待の実装手順](https://dev.appsflyer.com/hc/docs/dl_ios_user_invite)を参照してください。

   </Tab>

   <Tab title="Unity">

   Dev Hubの[ユーザー招待の実装手順](https://dev.appsflyer.com/hc/docs/userinvite)を参照してください。

   </Tab>
   </Tabs>

<div id="parameters" />

<Accordion title="パラメータ">

<div id="parametersvalues-provided-to-the-developer-to-implement-in-the-sdk" />

#### SDKへの実装のために開発者へ伝えるパラメータと値

<table><thead><tr><th>パラメータ／値</th><th>補足</th><th>開発者が実装する値や用途を記入してください</th></tr></thead><tbody><tr><td>OneLinkテンプレートID</td><td>すべてのユーザー招待リンクで共通の基本設定を使用するための、OneLinkテンプレートのIDです。例：H5hv</td><td> </td></tr><tr><td>チャネル</td><td>チャネル名です。 AppsFlyer管理画面で、アトリビューションデータをチャネル別に並べ替えて確認できます。</td><td> </td></tr><tr><td>キャンペーン</td><td>キャンペーン名です。 AppsFlyer管理画面で、アトリビューションデータをキャンペーン別に並べ替えて確認できます。</td><td> </td></tr><tr><td> <span>is_retargeting=true</span><br/> </td><td>既存ユーザー向けのリターゲティングキャンペーンの場合に追加します。</td><td> </td></tr><tr><td>deep_link_value</td><td>招待を受けたユーザーのデバイスで、特定のユーザー体験を提供するために使用するパラメータです。通常は、ユーザーを誘導するページの名前を指定します。たとえば、果物を販売するアプリで、りんごのページへユーザーをディープリンクで誘導できます。</td><td> </td></tr><tr><td>deep_link_sub1</td><td rowspan="10">招待を受けたユーザーのデバイスで、特定のユーザー体験を提供するために使用するパラメータです。 deep_link_valueは通常、特定のページへの誘導に使用します。このパラメータは、それ以外の必要な機能に使用できます。たとえば、特典や割引を追加したり、紹介者を記録したりできます。 </td><td> </td></tr><tr><td>deep_link_sub2</td><td> </td></tr><tr><td>deep_link_sub3</td><td> </td></tr><tr><td>deep_link_sub4</td><td> </td></tr><tr><td>deep_link_sub5</td><td> </td></tr><tr><td>deep_link_sub6</td><td> </td></tr><tr><td>deep_link_sub7</td><td> </td></tr><tr><td>deep_link_sub8</td><td> </td></tr><tr><td>deep_link_sub9</td><td> </td></tr><tr><td>deep_link_sub10</td><td> </td></tr><tr><td>［任意］pid</td><td><p>生成したリンクには、デフォルトでメディアソース（<code>pid</code>パラメータ）が含まれ、その値は<code>af_app_invites</code>です。 </p><p>この値を変更するには、開発者が<code>pid</code>というカスタムパラメータを追加し、希望する値を設定する必要があります。<strong>注意</strong>：Androidでは、SDK V6.4.2以降でのみ利用できます。</p></td><td> </td></tr><tr><td>ブランドドメイン名</td><td>ブランドドメインの名前です。 AppsFlyer管理画面で、アトリビューションデータをブランドドメイン別に並べ替えて確認できます。</td><td> </td></tr></tbody></table>

</Accordion>

<div id="example" />

<Accordion title="例">

マーケターのMarkは、果物を販売するアプリを担当しています。特定の果物のページにユーザーをディープリンクで誘導し、購入数量も指定できるリンクを作成したいと考えています。

このリンクをユーザー招待で送信できるようにし、紹介によって新規インストールと果物の購入が発生するたびに、紹介者へ特典を付与したいと考えています。

これらを実現するため、Markはユーザー招待リンクの実装に使用するパラメータと値の一覧を、次のように開発者に伝えます。

| パラメータ | 値 | 補足 |
| --- | --- | --- |
| deep\_link\_value | fruit\_name | AppsFlyerのUDL方式によるディープリンクに使用します。 |
| deep\_link\_sub1 | promo\_code | AppsFlyerのUDL方式によるディープリンクに使用します。 |
| deep\_link\_sub2 | referrer\_id | SDKによるリンクの作成に使用します。 |
| param\_1 | referrer\_id | 購入ごとに記録するアプリ内イベントに使用します。 |
| チャネル | mobile\_share | アトリビューションと、AppsFlyerでのデータ確認に使用します。 |
| キャンペーン | summer\_sale | アトリビューションと、AppsFlyerでのデータ確認に使用します。 |

</Accordion>

<div id="additional-information" />

## 補足情報

<div id="record-user-invites-as-inapp-events" />

<Accordion title="ユーザー招待をアプリ内イベントとして記録する方法">

ユーザーが招待を送信した後にアプリ内イベントを記録すると、紹介者となったユーザーと、その紹介者の獲得元となったメディアソースを把握できます。

**ユーザー招待をアプリ内イベントとして記録する手順**：

* <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-event-structure#invite-af_invite">af\_inviteイベント</Anchor>を送信します。開発者がDev Hubの手順に従って実装する必要があります。

**注意**：イベントに紐づけたいパラメータを追加できます。イベントの背景や状況をより詳しく把握できるパラメータを選び、データを充実させてください。<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">詳細はこちら</Anchor>

</Accordion>

<div id="reward-referrers-for-user-invite-installs" />

<Accordion title="招待によるインストールに応じた紹介者への特典付与">

**ユーザー招待がインストールにつながった場合に、紹介者へ特典を付与する手順**：

1. [deep\_link\_sub1～10パラメータ](/docs/user-invite-attribution#parameters)のいずれかの値に、紹介者IDを設定します。
2. アプリ開発者に<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/getting-started-1">ディープリンクの実装</Anchor>を依頼します。選択したパラメータに応じて意図した動作になるよう、コードを実装してもらいます。
3. バックエンド開発者に、アプリ開発者と連携してAppsFlyerのレポートから紹介者IDを取得し、紹介者に特典を付与するよう依頼します。

例：

1. ユーザーAが、ユーザーBにアプリのインストールを勧めます。
2. ユーザーBがアプリを起動すると、アプリがユーザーAの紹介者IDを取得します。
3. バックエンドがAppsFlyerのレポートから紹介者IDを取得します。
4. バックエンドで、特典付与の対象ユーザーのリストにユーザーAの紹介者IDを追加します。
5. ユーザーAがアプリを起動したときに、その紹介者IDが特典付与の対象リストに含まれているかを確認し、含まれていれば特典を付与します。

</Accordion>

<div id="reward-referrers-for-referred-user-actions" />

<Accordion title="招待されたユーザーの行動に応じた紹介者への特典付与">

**ユーザー招待が特定のアプリ内イベントにつながった場合に、紹介者へ特典を付与する手順**：

1. 特典付与の対象にする<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#アプリ内イベントの設定">アプリ内イベントを作成します</Anchor>。
2. 開発者に、イベントにパラメータ（param\_1など）を追加し、その値に紹介者IDを設定するよう依頼します。**注意**：紹介者IDは、選択した[パラメータ](/docs/user-invite-attribution#parameters)（deep\_link\_sub1～10）を使用して、アプリのインストール時に記録されています。
3. バックエンド開発者に、アプリ開発者と連携してAppsFlyerのレポートから紹介者IDを取得し、紹介者に特典を付与するよう依頼します。

例：

1. ユーザーAが、ユーザーBにアプリ内の操作を勧めます。
2. ユーザーBがその操作を行うと、ユーザーAの紹介者IDを含むアプリ内イベントが記録されます。
3. バックエンドがAppsFlyerのレポートから紹介者IDを取得します。
4. バックエンドで、特典付与の対象ユーザーのリストにユーザーAの紹介者IDを追加します。
5. ユーザーAがアプリを起動したときに、その紹介者IDが特典付与の対象リストに含まれているかを確認し、含まれていれば特典を付与します。

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特長と制限事項">

| 項目 | 説明 |
| --- | --- |
| SDKバージョン | AppsFlyer SDKバージョン4.8.0以降、またはUnity SDKバージョン4.17.0以降が必要です。 |
| <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#social-app-landing-page">ソーシャルメディアアプリ向けランディングページ</Anchor> | ユーザー招待で生成したリンクでは、ソーシャルメディアアプリ向けランディングページを利用できません。 |
| 有効期間（TTL） | SDKのユーザー招待機能で作成したOneLink短縮URLのデフォルトの有効期間（TTL）は60日です。リンクがクリックされるたびに、60日間延長されます。 |
| ペイロードの上限 | リンクのパラメータのペイロードは、3,000文字以内である必要があります。 |
| 料金 | OneLink Standaloneおよびアトリビューションのサブスクリプションプランに含まれます。<br /><br />**注意：** 契約パッケージが終了または解約されると、ユーザー招待SDKで新しい招待リンクを生成できなくなり、関連する招待フローにも影響が生じます。既存の招待リンクは引き続き機能します。 |
| iOS 14以降 | ユーザー招待のアトリビューションではIDFAを使用しないため、iOS 14による影響はありません。 |
| URL ID | URL ID（短縮リンクID）は、キャンペーンの特典などをわかりやすく示す文字列に編集できます。例：[https://myapp.onelink.me/abc123/apples](https://myapp.onelink.me/abc123/apples)。URL IDは英数字を組み合わせて指定でき、50文字以内にする必要があります。デフォルトでは8文字です。<br /><br />**注意**：URL IDを編集できるのは、現在のIDがまだ使用されていない場合のみです。 |

</Accordion>

<div data-zendesk-anchors="about-user-invite-attribution=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%8B%9B%E5%BE%85%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01H98E1CZ2AG8AW2H77SPPHFGR=%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E6%8B%9B%E5%BE%85%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 flow=%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C h_01H98E1CZ234MRBWDEYGZFCDRE=%E5%87%A6%E7%90%86%E3%81%AE%E6%B5%81%E3%82%8C viewing-data=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01H98E1CZ23FEAS8JJC7FFTFXD=%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D procedures=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01H98E1CZ2VBCG0RREERW8FNJE=%E8%A8%AD%E5%AE%9A%E6%89%8B%E9%A0%86 h_01H98E1CZ2WE6DJW717C6AJWXD=parameters parametersvalues-provided-to-the-developer-to-implement-in-the-sdk=sdk%E3%81%B8%E3%81%AE%E5%AE%9F%E8%A3%85%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AB%E9%96%8B%E7%99%BA%E8%80%85%E3%81%B8%E4%BC%9D%E3%81%88%E3%82%8B%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%A8%E5%80%A4 h_01H98E1CZ2CANBK1T55DD103JB=sdk%E3%81%B8%E3%81%AE%E5%AE%9F%E8%A3%85%E3%81%AE%E3%81%9F%E3%82%81%E3%81%AB%E9%96%8B%E7%99%BA%E8%80%85%E3%81%B8%E4%BC%9D%E3%81%88%E3%82%8B%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%A8%E5%80%A4 h_01H98E1CZ2NXCCYEV12JC6EMFG=example additional-information=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01H98E1CZ28T2SJ3YNY8TNCAZY=%E8%A3%9C%E8%B6%B3%E6%83%85%E5%A0%B1 h_01H98E1CZ2172W6845K099F814=record-user-invites-as-inapp-events h_01H98E1CZ316WWYK55XTN4C8JE=reward-referrers-for-user-invite-installs h_01H98E1CZ330FXG06A4MVQ56PW=reward-referrers-for-referred-user-actions h_01H98E1CZ3SPASZDF5CCY3T3B3=traits-and-limitations" />
