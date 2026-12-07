---
title: 高プライバシー一括設定（AAP）の適用
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Agencies
    - SKAdNetwork (SKAN)
    - Ad Networks
  created_at: '2021-03-15T11:32:31Z'
  edited_at: '2026-11-26T15:05:22Z'
  id: 360018515798
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/360018515798
---
> **概要：** 広告主は、高プライバシー一括設定（AAP）を使用して、AppsFlyerプラットフォーム経由でパートナーやアドネットワークに共有するアトリビューションデータの範囲を管理できます。

<div id="aggregated-advanced-privacy-aap-framework" />

## 高プライバシー一括設定（AAP）の仕組み

AppsFlyerの高プライバシー一括設定（AAP）は、異なる企業が所有するアプリやWebサイトを横断したトラッキングと、ユーザーやデバイスの一意の識別を防ぎます。 AAPは、AppleのApp Tracking Transparencyが定めるプライバシー保護水準を、最低限満たすべき基準としています。

広告主は、この仕組みによって、AppsFlyerプラットフォームを通じたユーザーレベルのアトリビューションデータの提供を管理できます。

AAPが有効な場合、iOS 14.5以降でATTに同意していないユーザーについては、広告主もパートナーもユーザーレベルのアトリビューションデータを利用できません。**注意**：AAPが無効な場合でも、ユーザーレベルのデータを使用してデバイスを一意に識別することはできません。

AAPは、広告主やパートナーが利用できる集計アトリビューションデータや分析レポートには影響しません。

<div id="aap-impacted-features" />

### AAPの影響を受ける機能

AAPを有効にすると、ローデータの一部のフィールドに制限がかかるか、利用できなくなります。以下のツールで提供されるデータが対象です。

* Data Locker
* ローデータPull API
* Push API
* 管理画面のエクスポートページ
* アドネットワークへのポストバック
* クライアント側でユーザーレベルのデータを取得するAPIとしての<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#legacy-use-only-gcd-api-for-deep-linking">Get conversion data（GCD）API</Anchor>

AAPを有効にすると、データの利用に以下の影響があります。

* **アトリビューションデータと不正データ（Protect360）：** <Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions">一部のアトリビューションフィールドが制限されるか、利用できなくなります。</Anchor>
* **クリック、インプレッション、ブロックされたクリック（不正）のデータ：** <Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#identifier-restriction">ユーザーやデバイスに関する識別子</Anchor>は利用できません。
* **遅延ディープリンク**：有料メディアで遅延ディープリンクを実装する場合は、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/unifieddeeplink">統合ディープリンクAPI（UDL）</Anchor>を使用してください。 GCDを使用する従来のAPIは、同意していないユーザーには使用できません。オウンドメディアの遅延ディープリンクは、GCDと最新の遅延ディープリンクAPIの両方でサポートされています。

<div id="data-availability-principles-in-aggregated-advanced-privacy" />

## 高プライバシー一括設定でのデータ提供の原則

ユーザーのデータにAAPが適用される場合、利用できるデータは、そのユーザーのATTステータスと流入元のメディアソースによって決まります。

**用語の定義：**

* **ユーザーレベルのアトリビューションデータ：** ユーザー単位のアトリビューションに紐づくデバイスレベルの識別子を含むデータレコード
* **広告主向けの制限付きアトリビューションデータ：**
  * 利用可能：デバイスレベルの識別子。 （IDFAは、ユーザーが同意している場合に利用できます。）
  * 利用不可：パブリッシャーの計測リンク経由で受信したアトリビューションパラメータ（`pid`、`c`など）。これはメディアソースの制限とも呼ばれます。<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#unavailable-attribution-fields">広告主への提供が制限され、利用できないフィールドの一覧</Anchor>をご覧ください。
* **パートナー向けの制限付きアトリビューションデータ：**
  * 利用可能：集計されたキャンペーンの詳細。
  * 利用不可：AppsFlyer ID、カスタムデータ、顧客ユーザーID（CUID）、クリックID、IDFA、IDFV、ユーザーエージェント、IPアドレスなど、ユーザーの識別につながるユーザーレベルのデータ。

以下の図とセクションでは、これらの用語を使って、広告主とパートナーが利用できるデータを説明します。

<Image align="center" alt="Advanced Privacy Framework - Advertisers (4).png" src="https://files.readme.io/0291fe2eea5f6efc41f2338824a0017be3e265f502e0d3999d52ac87b1ee7719-35847850634897.png" />

Webで広告を配信する場合は高プライバシーモードの動作が異なり、af\_media\_type=webまたはaf\_media\_type=appパラメータを使用する必要があります。詳細は<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#webキャンペーン">こちら</Anchor>をご覧ください。

<div id="paid-and-owned-media-data-availability" />

### 有料メディアとオウンドメディアで利用できるデータ

<div id="paid-media" />

<Accordion title="有料メディア">

有料メディアには、AppsFlyerと連携しており、広告主がキャンペーンを実施するモバイルアドネットワークが含まれます。

<div id="paid-media-data-availability-by-att-status" />

#### ATTステータス別に見た、有料メディアで利用できるデータ

<table><thead><tr><th rowspan="2">メディアの種類</th><th colspan="2">ATTステータス</th><th colspan="2">データの提供先：</th></tr><tr><th>パブリッシャーのアプリ</th><th>広告主のアプリ</th><th>広告主</th><th>アドネットワーク</th></tr></thead><tbody><tr><td rowspan="4">アプリ</td><td>許可</td><td>許可</td><td>ユーザーレベルのアトリビューションデータ</td><td>ユーザーレベルのアトリビューションデータ</td></tr><tr><td>未許可</td><td>許可</td><td>広告主向けの制限付きアトリビューションデータ </td><td>パートナー向けの制限付きアトリビューションデータ</td></tr><tr><td>許可</td><td>未許可</td><td>広告主向けの制限付きアトリビューションデータ </td><td>パートナー向けの制限付きアトリビューションデータ</td></tr><tr><td>未許可</td><td>未許可</td><td>広告主向けの制限付きアトリビューションデータ </td><td>パートナー向けの制限付きアトリビューションデータ</td></tr><tr><td> </td><td colspan="4"> </td></tr><tr><td rowspan="2"><p>Web</p></td><td>該当なし</td><td>許可</td><td>ユーザーレベルのアトリビューションデータ</td><td>ユーザーレベルのアトリビューションデータ</td></tr><tr><td>該当なし</td><td>未許可</td><td>広告主向けの制限付きアトリビューションデータ </td><td>パートナー向けの制限付きアトリビューションデータ</td></tr></tbody></table>

</Accordion>

<div id="owned-media" />

<Accordion title="オウンドメディア">

AppleのAppTrackingTransparencyフレームワークは、異なる企業から収集したデータにのみ適用されます。そのため、オウンドメディアのユーザーレベルのアトリビューションデータは、ユーザーのATTへの同意状況にかかわらず、広告主が利用できます。

オウンドメディアには、広告主が顧客にアプローチするために実施するデジタルマーケティングキャンペーンが含まれます。たとえば、メールキャンペーン、クロスプロモーション、プッシュ通知などが該当します。 AppsFlyerでは、アドネットワークを利用したキャンペーンはオウンドメディアとして扱いません。

</Accordion>

<div id="controlling-advanced-aggregated-privacy" />

## 高プライバシー一括設定の管理

<div id="aap-central-switch" />

<Accordion title="高プライバシー一括設定（AAP）｜アプリ単位の切り替え">

AAPは、選択したアプリのすべてのパートナーに対する高プライバシーモードを一括で管理する、アプリ単位の設定です。 AAPの切り替えスイッチは、［**アプリ設定**］ページにあります。 AAPを有効にすると、選択したアプリのすべてのパートナーで［**高プライバシーモード**］が自動的に有効になり、個別には変更できなくなります。 AAPが無効な場合、広告主はパートナーごとの連携設定で［**高プライバシーモード**］を個別に有効にできます。

<Image align="center" alt="AAPcontrol.png" src="https://files.readme.io/ddc8140ada9278eab447ecdfa4d88c56e07a0ed54b10b71de1cc2352f9590d40-35847850639121.png" />

<div id="aap-enabled" />

#### AAPが有効な場合

* 集計アトリビューションデータを利用できます。たとえば、Overview dashboardや、コホート、Master APIなどのレポートツールが該当します。
* [パートナーごとの高プライバシーモード](#partner-advanced-privacy-switch)が有効になり、変更できなくなります。注意：切り替えスイッチは有効の状態で固定されます。
* お客様が広告主やパートナーに提供できるデータは、[前のセクション](/docs/apply-aggregated-advanced-privacy-framework#高プライバシー一括設定でのデータ提供の原則)で定義した集計データのみに制限されます。

<div id="aap-disabled" />

#### AAPが無効な場合

* 広告主は、ユーザーレベルのアトリビューションデータを利用できます。
* 高プライバシーモードは、パートナーごとに個別に設定できます。

*AAPを無効にする前に、それによってユーザーレベルのアトリビューションデータがサードパーティに提供されるかどうか、また提供先でデータがどのように使用されるかを検討してください。 Appleが定義するトラッキングについて、法務担当者やその他の専門家と十分に確認してください。 ここに記載する内容は、法的助言ではありません。情報提供と利便性のために掲載しています。*

**高プライバシー一括設定を変更する手順**：

1. AppsFlyerのサイドメニューから、［**設定**］>［**アプリ設定**］を選択します。
2. 必要に応じて、［**高プライバシー一括設定**］を有効または無効にします。
3. ［**保存**］をクリックします。

</Accordion>

<div id="partner-advanced-privacy-switch" />

<Accordion title="高プライバシーモード（AP）｜パートナー単位の切り替え">

AAPが無効な場合、広告主はアドネットワークごとに高プライバシーモードを設定できます。

<Image align="center" alt="APControl.png" src="https://files.readme.io/8e5a005cbadb5665cf255d39d6fa425298510f719b166c2013a2dfe57d4e982b-35847865312657.png" />

**パートナーの高プライバシーモードを無効にする手順：**

1. ［**アプリ設定**］ページで、アプリ全体のAAPが無効になっていることを確認します。
2. サイドメニューから、［**連携**］>［**連携中のパートナー**］を選択します。
3. アドネットワークを選択します。
4. ［**連携**］タブで、［**高プライバシーモード**］を無効にします。

**AAPの変更がパートナーごとの高プライバシーモードに与える影響**

前述のとおり、AAPの設定は、パートナー単位の高プライバシーモード（AP）の設定より優先されます。ただし、その後AAP（アプリ全体の切り替えスイッチ）を無効にすると、パートナーごとの高プライバシーモードは以前の設定に戻ります。具体的には、以下のようになります。

* 以前、AAPを無効にした状態で、一部のパートナーのAPを無効にしていたとします。
* その後、AAPを有効にします。 AAPが有効な間はパートナーごとの設定より優先され、すべてのパートナーでAPが有効として扱われます。
* ここで、再びAAPを無効にします。すると、パートナーごとの個別の設定が適用されます。そのため、以前APを無効にしていたパートナーでは、すでに無効の状態になっています。

</Accordion>

<div id="advanced-aggregated-privacy-implications-for-your-partners" />

## 高プライバシー一括設定がパートナーに与える影響

<div id="ad-networks" />

<Accordion title="アドネットワーク">

<div id="postbacks-to-ad-network-partners" />

#### **アドネットワークパートナーへのポストバック**

<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks">AAPは、アドネットワークに共有するデータにも影響します</Anchor>。そのアドネットワークに関するデータは、広告主に提供される場合と同じAAPの原則に従って扱われます。アドネットワークへのデータ共有はポストバックで行われ、アトリビューション先かどうかによって内容が異なります。

以下のいずれかが有効な場合、そのアドネットワークに本記事のデータ共有ルールが適用されます。

* AAP：アプリ単位の切り替えスイッチ
* AP：パートナー単位の切り替えスイッチ

<div id="postbacks-for-attributed-ad-networks" />

#### **アトリビューション先のアドネットワークへのポストバック**

アトリビューション先のアドネットワークへのデータ共有には、ユーザーの同意状況に応じて、以下のポストバックが使用されます。

* **同意しているユーザー：** 識別子を含むユーザーレベルのアトリビューションデータを送信する、通常のポストバック。
* **同意していないユーザー：** 制限付きのアトリビューションデータを送信する、高プライバシーモード（AP）のポストバック。 APのポストバックには、キャンペーンの詳細が含まれ、識別子は含まれません。
  * **前提条件：** アドネットワークがAPポストバックを受信するには、AppsFlyerとのAP連携が必要です。 AP連携がない場合、同意していないユーザーのポストバックは送信されません。
  * **例外：** 高プライバシーモードに対応していないアドネットワークが、インストールポストバックの対象を［**オーガニックを含むすべてのメディアソース**］に設定している場合、Apple Adsに紐づくインストールについては、広告主側の高プライバシーモードの状態にかかわらず、Apple Adsからそのアドネットワークにインストールポストバックが送信されます。

ユーザーの同意状況と、使用されるポストバックの種類の関係を、以下の図に示します。

<Image align="center" alt="AAP - Attributed ad networks.png" src="https://files.readme.io/d776c77115beb4c6b6ada1850077f186aa2feb809a8b69af8cf0ec760cd02b39-35847865314961.png" />

Webで広告を配信する場合は高プライバシーモードの動作が異なり、af\_media\_type=webまたはaf\_media\_type=appパラメータを使用する必要があります。詳細は<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#webキャンペーン">こちら</Anchor>をご覧ください。

<div id="postbacks-for-unattributed-partners" />

#### **アトリビューション先ではないパートナーへのポストバック**

連携済みパートナーの［連携］タブで、送信対象を［*オーガニックを含むすべてのメディアソース*］に設定すると、そのパートナーに紐づいていないイベントについてもポストバックが送信されます。以下の図をご覧ください。

<Image align="center" alt="InAppEventAll.png" src="https://files.readme.io/e24037f75b2b82797031eb13d5e063b8c2006812491e69674ff066ac830919f7-35847850644881.png" />

ユーザーの同意状況と、使用されるポストバックの種類の関係を、以下のフローチャートに示します。

<Image align="center" alt="AAP - Unattributed ad networks.png" src="https://files.readme.io/bb8a5d192e2120f8df90b9be044c0b4abf48c2250f5128fbbce76c60c89718cc-35847850645649.png" />

Webで広告を配信する場合は高プライバシーモードの動作が異なり、af\_media\_type=webまたはaf\_media\_type=appパラメータを使用する必要があります。詳細は<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#webキャンペーン">こちら</Anchor>をご覧ください。

</Accordion>

<div id="analytics-partners" />

<Accordion title="分析パートナー">

AAPは、分析パートナーに共有するデータにも影響します。その分析パートナーに関するデータは、広告主に提供される場合と同じAAPの原則に従って扱われます。  パートナーへのデータ共有は、ポストバックで行われます。

以下のいずれかが有効な場合、そのパートナーに本記事のデータ共有ルールが適用されます。

* AAP：アプリ単位の切り替えスイッチ
* AP：パートナー単位の切り替えスイッチ

同意しているユーザーについては、ユーザー識別子を含むユーザーレベルのアトリビューションデータが入ったポストバックが送信されます。同意していないユーザーについては、ポストバックは送信されません。

ユーザーの同意状況と、使用されるポストバックの種類の関係を、以下の図に示します。

<Image align="center" alt="AAP - Analytics partner.png" src="https://files.readme.io/4bb77720f9e0be093e325f989987f5b5ba2dba5aa26e2f32df5f1bd5b99161eb-35847865320593.png" />

Webで広告を配信する場合は高プライバシーモードの動作が異なり、af\_media\_type=webまたはaf\_media\_type=appパラメータを使用する必要があります。詳細は<Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks#webキャンペーン">こちら</Anchor>をご覧ください。

</Accordion>

<div id="agencies" />

<Accordion title="代理店">

**利用できるデータ**：AAPが代理店に与える影響は、広告主に与える影響と同様です。代理店がそのアプリのローデータを利用でき、対象ユーザーのデータにAAPが適用される場合は、[広告主向けの制限付きアトリビューションデータ](/docs/apply-aggregated-advanced-privacy-framework#高プライバシー一括設定でのデータ提供の原則)のルールに従ってデータが提供されます。

**代理店によるアドネットワークの高プライバシーモードの変更：**

* AAPが無効な場合、連携済みパートナーごとに高プライバシーモードを設定できます。
* デフォルトでは、高プライバシーモードを変更できるのは広告主のみです。ただし、広告主が明示的に権限を付与すれば、代理店も、自ら有効にしたアドネットワークの高プライバシーモードを設定できます。

**高プライバシーモードを設定する権限の代理店への付与**

<Image align="center" alt="agency_advanced_privacy.png" src="https://files.readme.io/ac4a1aae41e9e39b9759006db84ea14df7495d0a14c02df7dbfb8dd93a2d2c23-35847865322129.png" />

**代理店が高プライバシーモードを設定できるようにする手順**：

1. サイドメニューから、［**連携**］>［**連携中のパートナー**］を選択します。
2. 代理店を選択します。
3. ［**権限**］タブで、［**高プライバシーモードの設定を変更**］を有効にします。
4. ［**保存**］をクリックします。

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/partners/ja/docs/advanced-privacy-guide-postback-macros-for-ad-networks">アドネットワーク向け高プライバシーモードガイドとポストバックマクロ</Anchor>

<div data-zendesk-anchors="aggregated-advanced-privacy-framework=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9Aaap%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01HDPDE0H3SYFWBHK59HBV2P6N=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9Aaap%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF aapimpacted-features=aap%E3%81%AE%E5%BD%B1%E9%9F%BF%E3%82%92%E5%8F%97%E3%81%91%E3%82%8B%E6%A9%9F%E8%83%BD h_01HDPDE0H339BPACN235V70MWW=aap%E3%81%AE%E5%BD%B1%E9%9F%BF%E3%82%92%E5%8F%97%E3%81%91%E3%82%8B%E6%A9%9F%E8%83%BD data-availability-principles-in-aggregated-advanced-privacy=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9A%E3%81%A7%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8F%90%E4%BE%9B%E3%81%AE%E5%8E%9F%E5%89%87 h_01HDPDE0H3QBE60DVBZ1MWNB9N=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9A%E3%81%A7%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E6%8F%90%E4%BE%9B%E3%81%AE%E5%8E%9F%E5%89%87 paid-and-owned-media-data-availability=%E6%9C%89%E6%96%99%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A8%E3%82%AA%E3%82%A6%E3%83%B3%E3%83%89%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HDPDE0H326EXNCQHPVJWXK3H=%E6%9C%89%E6%96%99%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A8%E3%82%AA%E3%82%A6%E3%83%B3%E3%83%89%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HDPDE0H3TBDSXCNW5Q3E1Q7P=paid-media paid-media-data-availability-by-att-status=att%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E5%88%A5%E3%81%AB%E8%A6%8B%E3%81%9F%E6%9C%89%E6%96%99%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HDPDE0H3SACYAV19WQD9TCQ3=att%E3%82%B9%E3%83%86%E3%83%BC%E3%82%BF%E3%82%B9%E5%88%A5%E3%81%AB%E8%A6%8B%E3%81%9F%E6%9C%89%E6%96%99%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%A7%E5%88%A9%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HDPDE0H4M4XPE1C54K284BGW=owned-media controlling-aap=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9A%E3%81%AE%E7%AE%A1%E7%90%86 h_01HDPDE0H4VQC2DWAV68Q9VDVQ=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9A%E3%81%AE%E7%AE%A1%E7%90%86 h_01HDPDE0H4BHG114REGTWCDBP9=aap-central-switch aap-enabled=aap%E3%81%8C%E6%9C%89%E5%8A%B9%E3%81%AA%E5%A0%B4%E5%90%88 h_01HDPDE0H4SC810EBK7ZGQ02K0=aap%E3%81%8C%E6%9C%89%E5%8A%B9%E3%81%AA%E5%A0%B4%E5%90%88 aap-disabled=aap%E3%81%8C%E7%84%A1%E5%8A%B9%E3%81%AA%E5%A0%B4%E5%90%88 h_01HKHPGQ1R6HZEXSRTX7ATVWE9=aap%E3%81%8C%E7%84%A1%E5%8A%B9%E3%81%AA%E5%A0%B4%E5%90%88 h_01HDPDE0H4FRDXWRCYAWTPZZWE=partner-advanced-privacy-switch 01HKHPEBBFGQ5ZX4J6G50GEN64=%E9%AB%98%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E4%B8%80%E6%8B%AC%E8%A8%AD%E5%AE%9A%E3%81%8C%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AB%E4%B8%8E%E3%81%88%E3%82%8B%E5%BD%B1%E9%9F%BF h_01HDPDE0H4PDJ4TC02TED0DB8P=ad-networks postbacks-to-ad-network-partners=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HDPDE0H47ENYTWRVFPX0VTZC=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF postbacks-for-attributed-ad-networks=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%85%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HDPDE0H4B01YG577QZCG7TA7=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%85%88%E3%81%AE%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF postbacks-for-unattributed-partners=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%85%88%E3%81%A7%E3%81%AF%E3%81%AA%E3%81%84%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HDPDE0H63ZMV255SN7EKDRMV=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E5%85%88%E3%81%A7%E3%81%AF%E3%81%AA%E3%81%84%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%B8%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HDPDE0H67T1XFTEB2N0NN6YN=analytics-partners h_01HDPDE0H6AM91W49W2G2Z94DM=agencies h_01HDPDMX05ZZCAMW4TTWF4M4YN=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
