---
title: 子ども向けアプリ｜よくある質問
metadata:
  keywords:
    - Agencies
    - Ad Networks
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
    - Ad Networks
  created_at: '2023-09-05T19:02:32Z'
  edited_at: '2026-11-26T18:59:09Z'
  id: 18324823209745
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/18324823209745
---
**概要：** 子ども向けアプリに関するよくある質問と回答を紹介します。

<div id="overview" />

## 概要

子どものプライバシーを保護するため、子ども向けアプリにはさまざまなポリシー、法律、規制が定められています。主なものとして、[COPPA](https://www.ftc.gov/legal-library/browse/rules/childrens-online-privacy-protection-rule-coppa)と[GDPR](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679&from=EN#d1e2029-1-1)があります。近年、iOSやAndroidなどのプラットフォームでも、子どものプライバシー保護を強化するポリシーが導入されています。アプリを作成する際は、まず、子どものみを対象とするのか、子どもと大人の両方を対象とするのかを決める必要があります。子ども向けアプリに、コンプライアンス要件に対応したアトリビューションソリューションを実装する方法は、<Anchor target="_blank" href="https://www.appsflyer.com/gatedpdfs/KidsAppsComplianceGuide_03_22.pdf">こちらのガイド</Anchor>を参照してください。

<div id="adding-a-child-directed-app" />

## 子ども向けアプリの追加

<div id="what-steps-do-i-need-to-take-when-adding-a-childdirected-app" />

<Accordion title="子ども向けアプリを追加する際に必要な手順は？">

1. <Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">アプリ追加ウィザードに従って操作します</Anchor>。
2. ウィザードのステップ2では、<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer#アプリの対象ユーザーの設定">子ども向けアプリの手順</Anchor>を参照してください。
3. アプリの追加後：
   * SDKに<Anchor target="_blank" href="/marketers/ja/docs/basic-sdk-integration-guide#アプリへのdevキーの組み込み">Dev key</Anchor>を設定します。
   * 適切な<Anchor target="_blank" href="https://www.appsflyer.com/gatedpdfs/KidsAppsComplianceGuide_03_22.pdf">プライバシー保護対策</Anchor>を実装します。

 詳しくは、[アドネットワークとの連携におけるコンプライアンスツールの実装](#appsflyerのコンプライアンスツールの実装)を参照してください。

</Accordion>

<div id="when-adding-a-new-app-what-happens-after-i-ve-indicated-my-app-is-directed-towards-children" />

<Accordion title="新しいアプリの追加時に「子ども向け」と指定すると、その後はどうなりますか？">

アプリを追加してから2週間後に、子ども向けアプリのプライバシー保護対策を実施したことを確認する通知が届きます。確認を行うと、確認完了のメッセージが表示されます。確認完了のメッセージは通知センターからいつでも確認できます。確認の詳細は、<Anchor target="_blank" href="/marketers/ja/docs/audit-log">監査ログ</Anchor>でも確認できます。

</Accordion>

<div id="if-ive-added-an-app-and-didn-t-define-it-as-directed-towards-children-can-i-change-this-later" />

<Accordion title="アプリが子ども向けかどうかの選択を後から変更できますか？">

現時点では、子ども向けかどうかを一度選択すると、その選択は変更できません。この選択を行えるのは、アプリの追加時のみです。

</Accordion>

<div id="how-can-i-see-if-someone-in-my-team-confirmed-childdirected-apps" />

<Accordion title="チームの他のメンバーがアプリを子ども向けに指定したかどうかを確認するには？">

アプリが子ども向けであることの確認が完了すると、次の2つの方法で確認内容を閲覧できます。

* **通知センター：** メニューバーの通知アイコン![notificatin center icon.png](https://files.readme.io/5d0b4f1712ba0c05786025adf183e065a2144e1917542ebec0f302688dccb5eb-18473195561489.png)をクリックし、確認完了の通知を探します。
* **監査ログ：**
  1. メニューバーからユーザーメニュー（メールアドレスのドロップダウン）を開きます。
  2. <strong>［セキュリティセンター］</strong>を選択します。
  3. <strong>［監査ログ］</strong>セクションで、**［監査ログを表示］をクリックします。**  
     <strong>［マイアプリ］</strong>サービスで、確認の詳細を閲覧できます。

</Accordion>

<div id="implementing-appsflyer-compliance-tools" />

## AppsFlyerのコンプライアンスツールの実装

<div id="how-do-i-know-which-tool-to-use" />

<Accordion title="どのツールを使用すればよいですか？">

アプリが子ども向け、または子どもと大人の両方を対象としている場合は、<Anchor target="_blank" href="https://www.appsflyer.com/gatedpdfs/KidsAppsComplianceGuide_03_22.pdf">こちらのガイド</Anchor>で推奨されているツールの中から、法的要件に合うものを使用できます。 SDKに関するその他の資料は、このページの末尾を参照してください。 

<div id="examples-of-compliance-tools-and-their-use" />

#### コンプライアンスツールと使用例

<table><thead><tr><th>ツール</th><th>iOS</th><th>Android</th><th>ローデータの利用可否</th></tr></thead><tbody><tr><td><span id="strict-sdk"></span><p><a href="./additional-sdk-integration-guide#strictmode-sdk" target="_blank">Strict SDK</a>： </p><p>IDFAがAppsFlyerに送信されないようにします。通常、子ども向けアプリに推奨されます。</p></td><td><span><span>✓</span></span></td><td>- </td><td>広告主のみ利用可能</td></tr><tr><td><span id="standard-sdk-using-the-setdisableadvertisingidentifiers-api"></span><p><a href="./android-oaid-implementation-in-the-sdk#opting-out-of-oaid-collection" target="_blank"><kbd>setDisableAdvertisingIdentifiers</kbd> API</a>を使用した標準SDK：</p><p>AAID（GoogleのAndroid広告ID）がAppsFlyerに送信されないようにします。通常、子ども向けアプリに推奨されます。</p></td><td>- </td><td><span><span>✓</span></span></td><td>広告主のみ利用可能</td></tr><tr><td><span id="standard-sdk-using-an-age-gate-using-the-setsharingfilterforpartners-function-for-specific-ad-networks"></span><p><strong>特定の</strong>アドネットワークに対して<a href="./additional-sdk-integration-guide#exclude-partners-from-getting-data" target="_blank"><kbd>setSharingFilterForPartners</kbd>関数</a>を使用し、年齢に応じてデータ共有を制御する標準SDK： </p><p>ユーザーの年齢が設定した基準に満たない場合、指定したアドネットワークがデータにアクセスできないようにします\*。</p></td><td><span><span>✓</span></span></td><td><span><span>✓</span></span></td><td>特定のアドネットワークでは制限あり</td></tr><tr><td><span id="standard-sdk-using-an-age-gate-using-the-setsharingfilterforpartners-function-for-all-ad-networks"></span><p><strong>すべての</strong>アドネットワークに対して<a href="./additional-sdk-integration-guide#exclude-partners-from-getting-data" target="_blank"><kbd>setSharingFilterForPartners</kbd>関数</a>を使用し、年齢に応じてデータ共有を制御する標準SDK：</p><p>ユーザーの年齢が設定した基準に満たない場合、すべてのアドネットワークがデータにアクセスできないようにします\*。</p></td><td><span><span>✓</span></span></td><td><span><span>✓</span></span></td><td>広告主のみ利用可能</td></tr><tr><td><span id="skan-only"></span><p><a href="./skadnetwork-skan-solution-guide" target="_blank">SKANのみ</a>：</p><p>広告IDが他のアドネットワークと共有されないようにします。</p></td><td><span><span>✓</span></span></td><td>- </td><td>広告主のみ利用可能</td></tr><tr><td><span id="sdkless-solutions-less-recommended"></span><p>SDKを使用しないソリューション（推奨度は低い）：</p><p><span>自社サーバーを設定し、</span><span>SDK経由での送信に代えて、サーバーからAppsFlyerへデータを送信します。</span></p></td><td><span><span>✓</span></span></td><td><span><span>✓</span></span></td><td>設定によって異なります。</td></tr><tr><td><span id="aggregated-advanced-privacy-framework-enforces-apple-att-privacy-levels-making-sure-userlevel-data-is-unavailable-to-advertisers-or-partners"></span><p><a href="./apply-aggregated-advanced-privacy-framework" target="_blank">Aggregated Advanced Privacyフレームワーク</a>： </p><p>AppleのATTのプライバシーレベルを適用し、ユーザーレベルのデータを<span>広告主や</span><span>アドネットワークが利用できないようにします。</span></p></td><td><span><span>✓</span></span></td><td>- </td><td>広告主・アドネットワークともに利用不可</td></tr><tr><td colspan="4"><span id="-when-applying-an-age-gate-block-userlevel-data-that-doesnt-fall-under-the-age-gate-is-available-in-raw-data-reports"></span><p>\* 年齢によるブロックを適用する場合、ブロックの対象年齢に該当しないユーザーのデータは、ローデータレポートで利用できます。</p></td></tr></tbody></table>

</Accordion>

<div id="how-does-using-the-tools-in-the-guide-affect-attribution" />

<Accordion title="ガイドに記載されたツールを使用すると、アトリビューションにはどのような影響がありますか？">

<Anchor target="_blank" href="https://www.appsflyer.com/gatedpdfs/KidsAppsComplianceGuide_03_22.pdf">AppsFlyerのコンプライアンスソリューションガイド</Anchor>では、[データ共有の制御レベルが異なる](#how-do-i-know-which-tool-to-use)各種ツールを紹介しています。アトリビューションへの影響は、実装するツールによって異なります。

デバイスIDなどのユーザーデータの送信を制限するツールを使用する場合は、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリング</Anchor>や<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#install-referrer-android-only">インストールリファラ（Android）</Anchor>など、他のアトリビューション方法が使用されます。

ユーザーレベルのデータを送信しないツールは、プライバシーを保護するものとされ、キャンペーンの集計データを取得できます。

</Accordion>

<div id="i-dont-know-if-the-ad-network-im-working-with-is-compliant-what-do-i-do" />

<Accordion title="利用しているアドネットワークが法令に対応しているかわからない場合、どうすればよいですか？">

連携しているアドネットワークが、関連法令に対応しているかどうかは、明確でないことがあります。その場合は、アドネットワークに確認できます。対応していない場合や、対応状況が不明な場合は、そのアドネットワークとのデータ共有を停止できます。 <strong><Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#exclude-partners-from-getting-data">`setSharingFilterForPartners`関数</Anchor></strong>を使用して、アプリデータの送信をブロックするアドネットワークを指定できます。この関数を使用して、すべてのアドネットワークへの送信をブロックすることもできます。その他の[コンプライアンスツールの例](#コンプライアンスツールと使用例)も参照してください。

</Accordion>

<div id="do-i-need-to-implement-appsflyer-compliance-tools-if-the-ad-network-is-compliant" />

<Accordion title="アドネットワークが法令に対応している場合も、AppsFlyerのコンプライアンスツールを実装する必要がありますか？">

AppsFlyerのコンプライアンスツールは、常に実装する必要があります。どのツールが適しているかは、アプリの対象ユーザーによって異なります。連携先のアドネットワークが、共有されたデータをデータ処理者としてのみ扱い、COPPA、GDPR、適用法令・規則、またはそのような取り扱いを求めるその他のプラットフォーム規則で認められた限定的な目的に限り、適切な同意を得たうえで処理すると約束している場合は、**<Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#exclude-partners-from-getting-data">`setSharingFilterForPartners`関数</Anchor>**（“MediaSourceName”）を使用できます。

これは、連携している各アドネットワークに適用されます。

</Accordion>

<div id="what-data-am-i-sending-to-ad-networks-what-control-do-i-have-over-this" />

<Accordion title="アドネットワークにはどのようなデータを共有していますか？ 共有するデータをどこまで制御できますか？">

<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">SRN</Anchor>以外のアドネットワークは、ポストバック経由でデータを受信します。アドネットワークは、ポストバックに含めるイベントを定義できます。インストールポストバックは、アトリビューションのためにデフォルトで送信されます。一方、アプリ内イベントポストバックは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">送信するイベントを設定した</Anchor>場合にのみ送信されます。 SDKでポストバックをブロックまたは制限していない限り、アプリでのユーザー行動（インストール、アプリ内イベント、リエンゲージメント）に関するユーザーレベルのデータが含まれる場合があります。

ポストバック以外では、アドネットワークと代理店の<Anchor target="_blank" href="/marketers/ja/docs/manage-data-access-permissions">管理画面経由でのデータアクセスは制限されています</Anchor>。

**ポストバック経由でアドネットワークに送信されたデータを確認するには：**

* **［レポート］**＞<strong>［ローデータのエクスポート］</strong>メニューから、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview#postbacks">ポストバックレポート</Anchor>をダウンロードします。

**送信するデータを制御するには：**

* <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#exclude-partners-from-getting-data">`setSharingFilterForPartners`</Anchor>などのSDKコンプライアンスツールを使用し、特定のデータの送信をブロックまたは制限します。
* <Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#default-postbacks">デフォルトポストバック</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">アプリ内イベントポストバック</Anchor>について、送信対象を、そのイベントの成果が紐づいたアドネットワークのユーザーに限定するか、オーガニックを含むすべてのメディアソースのユーザーにするかを選択します。

**iOSユーザーのユーザーレベルのアトリビューションデータの利用可否を制御するには：**

* <Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacyフレームワーク</Anchor>を使用し、AppleのATTのプライバシーレベルを適用します。これにより、ユーザーレベルのデータはアトリビューションに使用されますが、AppsFlyer上では広告主やアドネットワークに提供されません。集計データは制限なく利用できます。

</Accordion>

<div id="do-i-need-the-sdk-if-my-app-is-childdirected-and-all-ad-networks-are-blocked" />

<Accordion title="子ども向けアプリで、すべてのアドネットワークへの送信をブロックしている場合も、SDKは必要ですか？">

SDKは、インストール、リエンゲージメント、アプリ内イベントなど、アプリのイベントを記録します。 SDKがなければ、アトリビューションは行われません。 <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#ユーザーのプライバシー">SDKでユーザーのプライバシーを保護</Anchor>し、集計データのみを表示できます。

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/sdk-integration-overview">SDK実装の概要</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/apply-privacy-preserving-sdk-methods">SDK｜プライバシーを保護する方法</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/additional-sdk-integration-guide#ユーザーのプライバシー">SDK｜ユーザープライバシー設定</Anchor>
> * <Anchor target="_blank" href="https://www.appsflyer.com/trust/privacy/">AppsFlyerのプライバシー保護対策</Anchor>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HA20EGWDBSNAFZ7WNXJFFRRV=%E6%A6%82%E8%A6%81 general-questions=%E5%AD%90%E3%81%A9%E3%82%82%E5%90%91%E3%81%91%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 h_01H9ZK2THJVFYQ49HHRYKZZNEK=%E5%AD%90%E3%81%A9%E3%82%82%E5%90%91%E3%81%91%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E8%BF%BD%E5%8A%A0 h_01HHCE11YQX4DKV5BEW6QHKN55=what-steps-do-i-need-to-take-when-adding-a-childdirected-app when-adding-a-new-app-what-happens-after-i%E2%80%99ve-indicated-my-app-is-directed-towards-children=when-adding-a-new-app-what-happens-after-i-ve-indicated-my-app-is-directed-towards-children h_01H9ZK2THJ225P38Q9CHQSTNY4=when-adding-a-new-app-what-happens-after-i-ve-indicated-my-app-is-directed-towards-children if-ive-added-an-app-and-didn%E2%80%99t-define-it-as-directed-towards-children-can-i-change-this-later=if-ive-added-an-app-and-didn-t-define-it-as-directed-towards-children-can-i-change-this-later h_01HGZ5VAJHNW2K62ARTK43SG19=if-ive-added-an-app-and-didn-t-define-it-as-directed-towards-children-can-i-change-this-later h_01H9ZK2THJK5Q5EE3K38GTCCT7=how-can-i-see-if-someone-in-my-team-confirmed-childdirected-apps implementing-compliance-tools=appsflyer%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%97%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%82%B9%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HGZ5VAJHNJVM2ENFZ3DEAK42=appsflyer%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%97%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%82%B9%E3%83%84%E3%83%BC%E3%83%AB%E3%81%AE%E5%AE%9F%E8%A3%85 h_01HGZ4VWDBZJE8RWM05EJNH0S9=how-do-i-know-which-tool-to-use examples-of-compliance-tools-and-their-use=%E3%82%B3%E3%83%B3%E3%83%97%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%82%B9%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E4%BD%BF%E7%94%A8%E4%BE%8B h_01HHEED2AQTW7G0MJJZDZV2B09=%E3%82%B3%E3%83%B3%E3%83%97%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%82%B9%E3%83%84%E3%83%BC%E3%83%AB%E3%81%A8%E4%BD%BF%E7%94%A8%E4%BE%8B standard-sdk-using-an-age-gate-using-the-setsharingfilterforpartners-function%C2%A0for-all-ad-networks=standard-sdk-using-an-age-gate-using-the-setsharingfilterforpartners-function-for-all-ad-networks aggregated-advanced-privacy-framework%C2%A0%0Aenforces-apple-att-privacy-levels-making-sure-userlevel-data-is-unavailable-to-advertisers-or-partners=aggregated-advanced-privacy-framework-enforces-apple-att-privacy-levels-making-sure-userlevel-data-is-unavailable-to-advertisers-or-partners h_01HKHX0GBS9EWMXMY387FQ95X1=how-does-using-the-tools-in-the-guide-affect-attribution h_01HH9EAB8T4Z6RMT8MVS77Q6BP=i-dont-know-if-the-ad-network-im-working-with-is-compliant-what-do-i-do h_01HKHWSQQKEDZBCDH0P8H760K6=do-i-need-to-implement-appsflyer-compliance-tools-if-the-ad-network-is-compliant h_01HHEEQ4AAEZSA0YB6V2DSRYXK=what-data-am-i-sending-to-ad-networks-what-control-do-i-have-over-this h_01HKJ843208PMQF1MCYCWMJC3H=do-i-need-the-sdk-if-my-app-is-childdirected-and-all-ad-networks-are-blocked h_01HE7TQV7VDSEX3E7RTKAHBMNN=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
