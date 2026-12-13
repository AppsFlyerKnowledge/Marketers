---
title: アカウント間でのアプリの移管
metadata:
  keywords:
    - Account
    - Advertisers
    - Agencies
    - moving apps
    - move app
    - app transfer
    - transferring apps
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
    - Agencies
  created_at: '2018-07-24T07:56:37Z'
  edited_at: '2026-11-26T18:59:17Z'
  id: 360001336005
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/360001336005
---
> **At a glance:** この記事の手順に従って、AppsFlyerアカウント間でアプリを移管できます（移管元・移管先の両アカウントの管理者向け）。

<Image align="center" alt="移管ウィザードの手順を示すアプリ移管のアニメーション" src="https://files.readme.io/f4288a79bbd96e8cf828cf0ca9ae9ef994400f702cd66108d2861e3a405c4d79-360010967257.gif" />

<div id="app-transfer-between-accounts" />

## アカウント間でのアプリ移管

AppsFlyerアカウント間でアプリを移管するには、移管元と移管先の両方のアプリ所有者（それぞれのAppsFlyerアカウント管理者が代表）が、移管に必要な前提条件を満たし、移管に同意する必要があります。

<div id="prerequisites" />

### 前提条件

* 移管元と移管先の両アカウントの所有者のメールアドレスを確認していること
* 両方のアカウントが有効であること。停止中のアカウントでは、アプリを移管・受領できません。
* どちらのアカウントにも未払いの請求がないこと
* アカウント間でアプリを移管できるのは、<Anchor target="_blank" href="/marketers/ja/docs/user-management#アカウント所有者">アカウント所有者</Anchor>のみです。管理者ロールでは実行できません。
* 移管先は、GrowthまたはEnterpriseプランのアカウントである必要があります。<Anchor target="_blank" href="/marketers/ja/docs/account-management-plans-payments-and-billing#appsflyer-plans">詳細はこちら</Anchor>

<div id="app-transfer-process" />

### アプリ移管の流れ

アプリ移管の流れは、以下のとおりです。

1. 移管元がAppsFlyerに選択したアプリの移管を依頼し、移管先の管理者のメールアドレスを入力します。
2. 移管先に通知が届き、移管先がアプリの受け入れに同意します。
3. 移管元と移管先の両管理者に、移管待ちの通知が届きます（メールおよび<strong>［マイアプリ］</strong>ページ）。   
   **注意：** 移管待ちの間は、どちらの管理者もアプリの移管リクエストを削除（移管をキャンセル）できます。
4. AppsFlyerがアプリを移管します。満たされていない前提条件がある場合は、AppsFlyerが関係者に連絡し、対応を依頼します。

<Accordion title="アプリ移管の対象範囲">

以下の表に、アプリの機能や設定が移管されるかどうかを示します。移管元は、自身の判断で、移管前に一部の設定や構成情報を削除できます。

<table><thead><tr><th>項目</th><th>移管される／<br/>移管されない</th><th>詳細／必要に応じた対応</th></tr></thead><tbody><tr><td>アプリ設定 </td><td>移管される</td><td> <strong>必要に応じた対応：</strong>移管元は、移管前にFirebase/GCMサーバーキーを削除できます。 </td></tr><tr><td rowspan="2">連携済みパートナー</td><td>移管される</td><td><p>連携、広告費、収益に関する設定（広告費・収益データを含む）</p><p><strong>必要に応じた対応：</strong>移管先で連携済みパートナーを引き継ぐ必要がない場合は、移管元がその連携を無効にし、設定と認証情報（広告費・広告収益の設定を含む）を削除してください。</p></td></tr><tr><td>移管されない</td><td><p>アドネットワークと代理店の権限</p><p>Twitterの設定と認証情報</p></td></tr><tr><td>リンク管理</td><td>移管されない</td><td><p>OneLinkのテンプレートとリンクは自動では移管されませんが、担当のCSMによる移管が可能です。 </p><p><strong>テンプレートとリンクを移管するには：</strong>担当のCSMに連絡するか、<a href="mailto:hello@appsflyer.com">hello@appsflyer.com</a>にメッセージをお送りください。 <br/><strong>注意：</strong>一括作成したリンクは、テンプレートとともに自動的に移管されます。</p><ul><li>移管元は、移管前に不要なリンクを削除できます。</li><li>OneLink APIトークンは、アカウント間で移管できません。新しいアカウントの<a href="./managing-appsflyer-tokens" target="_blank">トークン</a>を使用する必要があります。</li></ul><p>ドメインリダイレクト許可リストも、自動では移管されません。移管先アカウントの許可リストに移管対象アプリのドメインが含まれていない場合、移管後はそのドメインを使用するリンクが機能しなくなります。移管前、または移管直後に、移管先アカウントで<a href="./set-up-your-domain-redirect-allowlist" target="_blank">ドメインリダイレクト許可リストを設定</a>してください。</p></td></tr><tr><td>Push API</td><td>移管される</td><td><p><strong>必要に応じた対応：</strong></p><ul><li>移管先でPush APIの設定（エンドポイント）を引き継ぐ必要がない場合は、移管元が設定を削除してください。削除しない場合、データは移管元が指定したエンドポイントに引き続き送信されます。</li><li>または、移管先が受領時に設定を変更し、移管元にユーザーレベルのデータが送信されないようにすることもできます。 </li></ul></td></tr><tr><td>Smart Banners</td><td>移管されない</td><td>バナー、バナーグループ、クリエイティブ、Webサイトは移管されません。 </td></tr><tr><td>Smart Script</td><td>移管されない</td><td>AppsFlyerの管理画面で作成したSmart Scriptは、新しいアカウントでは利用できなくなります。 </td></tr><tr><td>代理店</td><td>移管されない</td><td>代理店は、そのアプリへのアクセス権を失います。</td></tr><tr><td>Audiences</td><td>移管されない</td><td>オーディエンスは削除されます。</td></tr><tr><td>Cost Import</td><td>該当なし</td><td>移管先は、過去の広告費インポートファイルにアクセスできません。広告費の履歴には影響しません。 </td></tr><tr><td>Data Locker</td><td>移管されない</td><td>アプリはData Lockerの設定から削除され、移管元アカウントへのアプリデータの送信が停止します。 </td></tr><tr><td>過去のデータ</td><td>移管される</td><td> </td></tr><tr><td>PBAブランドバンドル</td><td>移管されない</td><td><p>関連するアプリのいずれかを移管すると、移管元はそのバンドルを利用できなくなります。移管先はPBAデータにアクセスできません。</p><p>新しいアカウントでPBAの利用を継続する場合は、アプリの移管が完了する前にWebバンドルを削除する必要があります。削除しないと、新しいアカウントで同じWebバンドルを作成できなくなります。</p></td></tr><tr><td>Protect360データ</td><td>移管される</td><td><p>Protect360の利用権がないアカウントから、利用権のあるアカウントにアプリを移管する場合： </p><ul><li>不正検出は、移管の完了後に開始されます。</li><li>移管先アカウントで利用権が有効な期間が限定されている場合、不正データを利用できるのは利用権の開始日以降のみです。それ以前のデータにはさかのぼって適用されません。</li><li>移管処理中は、不正検出は行われません。</li></ul></td></tr><tr><td>ローデータと集計データ</td><td>移管される</td><td> </td></tr><tr><td>SDK Dev key</td><td>移管される</td><td> </td></tr><tr><td>検証ルール</td><td>移管される</td><td> </td></tr></tbody></table>

</Accordion>

<div id="transfer-procedures" />

## 移管の手順

1つ以上のアプリを別のAppsFlyerアカウントに移管するには、移管操作を開始し、管理画面のウィザードに従って移管を依頼します。

<Accordion title="移管元">

**移管リクエストを送信するには**：

1. 移管先の管理者に連絡します。
   1. [アプリ移管の対象範囲](/docs/transferring-apps-between-accounts#app-transfer-scope)を確認し、合意します。何が移管され、何が移管されないのかを双方で理解し、必要な準備が整っていることを確認してください。
   2. 移管先の管理者に、AppsFlyerで使用している管理者のメールアドレスを確認します。
2. 次のいずれかの操作を行います。
   * 1つのアプリを移管する場合：上部メニューバー＞**［マイアプリ］**＞アプリの操作メニュー（…）を開く＞<strong>［アプリを移管］</strong>を選択します。
   * 2つ以上のアプリを移管する場合：上部メニューバー＞**［マイアプリ］**＞アプリの操作メニュー（…）を開く＞<strong>［アプリを移管］</strong>を選択します。
3. 移管するアプリを選択します。
4. <strong>［次へ］</strong>をクリックします。
5. 移管先の管理者のメールアドレスを入力します。
6. <strong>［次へ］</strong>をクリックします。
7. 利用規約を読み、署名します。
   * 移管元と移管先に、リクエストが正常に送信されたことを知らせるメールが届きます。
   * AppsFlyerによる対応が必要なリクエストの場合は、ポップアップで通知されます。
   * <strong>［マイアプリ］</strong>ページで、アプリは「`<receiver email>`への移管待ち」として表示されます。この段階では、まだリクエストを削除できます。

     <Image align="center" alt="移管待ちのアプリと「リクエストを削除」オプションが表示された、移管元のマイアプリページ" src="https://files.readme.io/5e4762461afd7953657b91074054bd79a63ad5bf8a06d084ee4c655ac60088aa-360010128998.jpg" />

</Accordion>

<Accordion title="移管先">

1. 移管元の管理者に連絡し、[アプリ移管の対象範囲](/docs/transferring-apps-between-accounts#app-transfer-scope)を確認して合意します。何が移管され、何が移管されないのかを双方で理解し、必要な準備が整っていることを確認してください。
2. 移管元が移管リクエストを開始すると、通知メールが届きます。
3. <strong>［マイアプリ］</strong>ページで<strong>［リクエストを確認］</strong>をクリックします。 1つのリクエストには、1つ以上のアプリを含めることができます。

   <Image align="center" alt="移管待ちのリクエストと「リクエストを確認」オプションが表示された、移管先のマイアプリページ" src="https://files.readme.io/696264fdbc5d2a05c314deabc3ce6410fc211c421b96b7518e4a8c4958b30553-360010129018.jpg" />
4. 各リクエストを確認し、承認または拒否します。
5. 利用規約を読み、同意できる場合は署名します。
6. 移管先と移管元に、リクエストが承認されたことを知らせるメールが届きます。
7. 移管されたアプリが、<strong>［マイアプリ］</strong>ページに表示されます。

</Accordion>

<Accordion title="移管リクエストの削除">

移管が完了するまでは、移管元または移管先の管理者が、アプリの移管処理を削除（キャンセル）できます。

**アプリの移管リクエストを削除するには：**

* **移管元の管理者**：上部メニューバー＞**［マイアプリ］**＞<strong>［[email]への移管待ち］</strong>セクション＞<strong>［リクエストを削除］</strong>をクリックします。   
  移管元と移管先の両管理者にメールで通知されます。
* **移管先の管理者**：
* 上部メニューバー＞**［マイアプリ］**＞<strong>［移管待ちのアプリ］</strong>セクション＞<strong>［拒否］</strong>をクリックします。   
  移管元と移管先の両管理者にメールで通知されます。

</Accordion>

<div data-zendesk-anchors="app-transfer-between-accounts=%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E9%96%93%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E7%A7%BB%E7%AE%A1 h_01HJR1G7Q71H5DAH1G9QFSYK35=%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E9%96%93%E3%81%A7%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E7%A7%BB%E7%AE%A1 prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01HJR1G7Q7T1Q768MTTR3Y542X=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 app-transfer-process=%E3%82%A2%E3%83%97%E3%83%AA%E7%A7%BB%E7%AE%A1%E3%81%AE%E6%B5%81%E3%82%8C h_01HJR1G7Q7EDJZ4E1T17GWYGTP=%E3%82%A2%E3%83%97%E3%83%AA%E7%A7%BB%E7%AE%A1%E3%81%AE%E6%B5%81%E3%82%8C transfer-procedures=%E7%A7%BB%E7%AE%A1%E3%81%AE%E6%89%8B%E9%A0%86 h_01HJR1G7Q7JB0XD3NGT0MWYJZ5=%E7%A7%BB%E7%AE%A1%E3%81%AE%E6%89%8B%E9%A0%86" />
