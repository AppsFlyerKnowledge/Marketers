---
title: アプリ内イベントのポストバック設定
metadata:
  keywords:
    - In-App Events
    - Advertisers
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2016-04-11T08:47:14Z'
  edited_at: '2026-11-12T11:57:54Z'
  id: 208439256
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/208439256
---
> **概要：** アプリ内イベントのデータを使って、アプリのエンゲージメントとユーザーの質を計測し、キャンペーンを最適化します。

<div id="note" />

<div id="overview" />

## 概要

アプリ内イベントを利用すると、流入元ごとのアプリのエンゲージメントやユーザーの質を計測し、適切なユーザー獲得戦略を立てられます。アドネットワークは、アプリ内イベントの情報を使ってキャンペーンを最適化し、アクションやイベントの発生に応じて課金するキャンペーンを運用します。アプリ内イベントのデータは、リアルタイムのポストバックでアドネットワークに送信されます。<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">リッチアプリ内イベントの詳細はこちら</Anchor>。

<div id="postback-in-app-event-selection" />

## ポストバックするアプリ内イベントの選択

広告主は、この記事で説明する設定を使って、アドネットワークにポストバックを送信するアプリ内イベントを選択できます。

<div id="note-1" />

> 📘 **注意**
>
> * アプリ内イベントには、**ブロックされたイベント**も含まれます。これは、Protect360でブロックされたイベントや、ターゲット検証ルールに適合しないと判定されたイベントを指します。
> * ［**連携**］タブに［**アプリ内イベントのポストバック**］セクションが表示されない場合、パートナーが初期設定時にAppsFlyerとのアプリ内イベント計測の連携を完了していません。パートナーは、<Anchor target="_blank" href="https://af-static-content.s3.eu-west-1.amazonaws.com/marketplace/static/logo/Help_GIF_Final-min.gif">パートナーアシスタントウィジェット</Anchor>からAppsFlyerに問い合わせて、連携を完了できます。

<div id="in-app-event-postback-window" />

## アプリ内イベントのポストバック期間

アプリ内イベントのポストバック期間は、<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-knowledge-base-glossary#cpa">CPA（アクション単価）</Anchor>でアドネットワークを利用する広告主向けの設定です。コンバージョン後にイベントのポストバックを送信する期間を指定でき、この期間を過ぎるとポストバックは送信されなくなります。

たとえば、インストールから15日以内に発生したイベントが課金対象になる場合は、次のように設定します。

<Image align="center" alt="アプリ内イベントのポストバック期間を15日に設定した例" src="https://files.readme.io/6ffcd335b85334015f518895b317d3a5e273f4e00c31e3694c0f95a22ba6d4fb-33379700644497.png" width="529px" />

期間を過ぎたイベントのポストバックは送信されず、アドネットワークへの通知も行われません。ただし、AppsFlyerでは引き続きイベントが記録され、そのアドネットワークにアトリビューションされます。

ポストバックを送信するかどうかは、常に**現在の**期間設定に基づいて判断されます。次の例をご覧ください。

| 1月1日 | 期間は15日に設定されています。<br /><br />ユーザーがアプリをインストールします。 |
| --- | --- |
| 1月2日 | 期間を10日に変更します。 |
| 1月14日 | ユーザーが購入します。<br /><br />現在設定されている期間（10日）を過ぎているため、アドネットワークにポストバックは送信されません。 |
| 1月15日 | 期間を20日に変更します。 |
| 1月18日 | ユーザーが再び購入します。<br /><br />今回は現在設定されている期間（20日）内のイベントなので、ポストバックが送信されます。 |

<div id="note-2" />

> 📘 **注意**
>
> [［**オーガニックを含むすべてのメディアソース**］を選択](#ポストバックの送信対象)すると、その設定を行ったパートナーには、広告主が受信したすべてのコンバージョンイベントのポストバックが送信されます。そのパートナーに対してAppsFlyerが定めるポストバック期間内にイベントが発生していれば、広告主側で別のパートナーにアトリビューションされたイベントも送信対象となります。

<div id="default-postback-window" />

### デフォルトのポストバック期間

アプリ内イベントのポストバックを初めて設定する際は、期間が自動的に6か月に設定されます。

<div id="note-3" />

> 📘 **注意**
>
> 特定のパートナーとのアプリ内イベントのポストバックを2019年7月30日より前に利用し始めた場合、デフォルトの期間は無期限です。この場合、アプリ内イベントのポストバックは期間の制限なく送信されます。

<div id="who-can-configure-postback-windows" />

### ポストバック期間を設定できるユーザー

次のユーザーがポストバック期間を設定できます。

* 広告主
* ［**アプリ内イベントのポストバック設定を許可**］の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#代理店の権限">権限</Anchor>を付与された代理店。  
  **注意：** 同じアドネットワークを利用する広告主と代理店は、それぞれの契約に基づいて、ポストバック期間を個別に設定できます。
* ［**アプリ内イベントのポストバック設定を許可**］の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限</Anchor>を付与されたパートナー。

<div id="event-mapping" />

## イベントのマッピング

同じ種類のイベントでも、広告主によって異なる名前が付けられることがあります。また、広告主が付けたイベント名とパートナー側のイベント名が異なる場合もあります。

たとえば、アプリ内でユーザーが商品を購入した場合、広告主はイベントに`purchase`という名前や、内容の分かりにくい`event5`などのIDを付ける一方、パートナーは`purchase_event`という名前を使っていることがあります。

広告主とパートナーで同じイベントを対応付けるには、イベント名のマッピングが必要です。

<div id="note-4" />

> 📘 **注意**
>
> 特定のパートナーの［連携］タブでマッピングしたイベントは、通常のポストバックと<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide#sending-postbacks-to-integrated-partners">SKAdNetwork（SKAN）ポストバック</Anchor>の両方に適用されます。

<div id="mapping-methods" />

### マッピング方法

アプリ内イベントのマッピングに使用する方法は、パートナーごとに次の中から定められています。

* [パートナーのイベントIDを入力](/docs/in-app-event-postback-configuration#enter-the-partner-event-id)
* [リストからイベントIDを選択](/docs/in-app-event-postback-configuration#select-an-event-id-from-the-list)
* [イベントをそのまま送信（マッピングなし）](/docs/in-app-event-postback-configuration#send-events-as-they-are-unmapped)

<div id="note-5" />

> 📘 **注意**
>
> * すべてのパートナーで、すべてのマッピング方法が表示されるわけではありません。
> * [パートナーに権限を付与](/docs/in-app-event-postback-configuration#アドネットワークによるイベントのマッピング)して、パートナー自身がマッピングを行えるようにすることもできます。

<Accordion title="パートナーのイベントIDを入力">

* **AppsFlyerイベント**：アプリのイベント一覧からイベントを選択します。
* **パートナー側のイベント名／ID**：AppsFlyerイベントに対応する、パートナーから提供されたイベントIDをテキストフィールドに入力します。

<div id="note-6" />

> 📘 **注意**
>
> * イベント名では大文字と小文字が区別されます。不一致を防ぐため、すべてのメディアソースとアプリのバージョンで、正しいイベント名を使用してください。
> * イベント名を入力する際は、名前の前後にアンダースコア（\_）を付けることができます。ただし、AppsFlyerから送信されるイベント名にも、まったく同じアンダースコアが付いている場合に限って使用してください。

<Image align="center" alt="［パートナー側のイベント名／ID］のテキストフィールドにイベントIDを入力する例" src="https://files.readme.io/b9d65d3a6b4c1ab4d3f7e83cc2226af5c5a83e1e83cfbfa3df36d295ae568a45-33379700646545.png" />

</Accordion>

<Accordion title="リストからイベントIDを選択">

* **AppsFlyerイベント**：アプリのイベント一覧からイベントを選択します。
* **パートナー側のイベント名／ID**：パートナーが定義したイベントの一覧から、AppsFlyerイベントに対応するイベントを選択します。

<Image align="center" alt="ドロップダウンから定義済みのパートナーイベントを選択する例" src="https://files.readme.io/71455978bc7511c2d98f7a396fd7c86e646ec358eb6e362f13ee418c7fdcd1da-33379700647825.png" />

</Accordion>

<Accordion title="イベントをそのまま送信（マッピングなし）">

一部のパートナーは、マッピングせずにアプリ内イベントのポストバックを受信する方式を採用しています。この場合、イベント名はアプリで使用している名前のまま送信されます。イベント名が`purchase`、`acquisition`、`event5`のいずれであっても、そのまま送信されます。

マッピングせずにパートナーに送信するイベントは、次の方法で選択できます。

* **手動で追加：** 特定のイベントを選択します。
* **すべてのイベントを送信（アンインストールとセッションを除く）**。アンインストール、セッション（アプリの起動）、`af_app_opened`イベントは含まれません。

<div id="note-7" />

> 📘 **注意**
>
> 広告主が意図せずサードパーティの分析プラットフォームに過剰な情報を共有することを防ぐため、2019年3月以降、これらのプラットフォームでは［**すべてのイベントを送信（アンインストールとセッションを除く）**］の選択肢を廃止しました。それ以前に設定された分析プラットフォームでは、引き続きこの選択肢を利用できます。

**イベントを手動で追加するには：**

1. ［**イベントを追加**］をクリックします。
2. ポストバックのオプションを選択します。
   * **AppsFlyerイベント**：アプリのイベント一覧からイベントを選択します。
   * **対象ユーザーの流入元**：イベントの[送信対象](/docs/in-app-event-postback-configuration#ポストバックの送信対象)を選択します。
   * **送信するデータ**：ポストバックに[含めるデータ](/docs/in-app-event-postback-configuration#ポストバックに含めるデータ)を選択します。
3. ほかのイベントも同じ手順で追加します。

<Image align="center" alt="マッピングしないイベントを手動で追加し、送信対象と送信するデータを指定する例" src="https://files.readme.io/cc6b2bb1a381d88add035b9f369b0ba68dee8744aa3c2ee2f8f6f054b365a0dd-33379684962705.png" />

**すべてのイベントを送信するには：**

1. ［**すべてのイベントを送信（アンインストールとセッションを除く）**］を選択します。
2. ポストバックのオプションを選択します。  
   * **対象ユーザーの流入元**：すべてのイベントに適用する[送信対象](/docs/in-app-event-postback-configuration#ポストバックの送信対象)を選択します。
   * **送信するデータ**：すべてのイベントのポストバックに[含めるデータ](/docs/in-app-event-postback-configuration#ポストバックに含めるデータ)を選択します。

<Image align="center" alt="イベントを個別にマッピングせず、すべてのイベントを送信する例" src="https://files.readme.io/458ca832d4176ccd306236cf10f211499e841dc9f550558987dff3ee683bd2d1-33379700651665.png" />

</Accordion>

イベントのマッピングについて詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">アプリ内イベントのポストバック</Anchor>をご覧ください。

<div id="options-for-sending-postbacks" />

### ポストバックの送信対象

イベントごとに、ポストバック期間内のどのイベントを送信するかを選択できます。

* **このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。つまり、そのパートナー経由で流入したユーザーが実行したイベントが対象です。
* **オーガニックを含むすべてのメディアソース**：どのパートナーにアトリビューションされたイベントでも、オーガニックイベントも含め、このパートナーにポストバックを送信します。つまり、ユーザーの流入元を問わず、イベントが送信対象となります。**注意**：［**オーガニックを含むすべてのメディアソース**］を選択した場合、ほかのパートナーにアトリビューションされたイベントのポストバックには、アトリビューションデータは含まれません。

<div id="data-to-include-in-the-postbacks" />

### ポストバックに含めるデータ

ポストバックでパートナーに共有するイベントデータの種類を選択できます。次のいずれかを選択します。

* **イベント値・収益を送信しない**：イベントの発生のみを送信し、イベント値や収益などのパラメータは送信しません。
* **収益を除くイベント値を送信**：収益の値を**除く**すべてのパラメータを送信します。
* **イベント値・収益を送信**：収益の値がイベントに存在する場合は、その値を**含む**すべてのイベントパラメータを送信します。
* **イベント値・収益・純収益を送信**：収益と純収益の値がイベントに存在する場合は、それらを含むすべてのイベントパラメータを送信します。

<div id="note-8" />

> 📘 **注意**
>
> ［**イベント値・収益・純収益を送信**］を利用するには、**ROI360 Advanced**の契約が必要です。対象は`af_purchase*`および`af_ars_*`イベントのみです。

アドネットワークによるキャンペーンの最適化と成果の向上を目的とする場合は、収益データの共有を推奨します。ただし、収益データの共有は必須ではありません。収益の共有は、イベント値に`af_revenue`または`af_projected_revenue`が定義されているイベントに対してのみ有効にしてください。これらが定義されていないと、アドネットワークは収益の値が空のイベントを受信します。

<div id="share-revenue" />

#### 収益の共有

ポストバックでは、`af_revenue`と`af_currency`が、`event_value`のJSONの外側にそれぞれ**monetary**と**currency**として記述され、個別に送信できます。ポストバックの構造例：

```
https://appsflyer.com/push?event_value=(event-value)&monetary=(monetary)&content_id=(af_content_id)
```

［**イベント値・収益・純収益を送信**］を選択すると、`af_net_revenue`も、`event_value`のJSONの外側に**net-monetary**として記述し、個別に送信できます。ポストバックの構造例：

```
https://appsflyer.com/push?event_value=(event-value)&monetary=(monetary)&net-monetary=(net-monetary)&content_id=(af_content_id)
```

<div id="note-9" />

> 📘 **注意**
>
> ［**イベント値・収益を送信しない**］または［**収益を除くイベント値を送信**］を選択すると、それぞれの送信対象外のパラメータはN/Aでマスクされます。

<div id="tip" />

> 👍 **ヒント**
>
> アプリ内イベントのポストバックでは、標準の収益（monetary）パラメータに総収益の代わりに純収益を設定して送信することもできます。この設定の利用については、担当のカスタマーサクセスマネージャー（CSM）にお問い合わせください。

<span id="h_01HBZCRNKGBEDSBZEY87KYQ60G"></span>**例**

広告主が、次の`event_value`を含む購入イベントを送信します。

```json
{"af_currency":"USD","af_content_id":"1234567","af_revenue":50.87,"af_content_type":"category_a"}
```

各パラメータがどのように送信されるかを、次の表に示します。

| フィールド名 | event\_value | monetary | currency | net-monetary |
| --- | --- | --- | --- | --- |
| **イベント値・収益を送信しない** | N/A | N/A | N/A | N/A |
| **収益を除くイベント値を送信** | `{"af_currency":"N/A","af_content_id":"1234567","af_revenue":"N/A","af_content_type":"category_a"}&monetary=N/A&content_id=1234567` | N/A | N/A | N/A |
| **イベント値・収益を送信** | `{"af_currency":"USD","af_content_id":"1234567","af_revenue":50.87,"af_content_type":"category_a"}&monetary=50.87&content_id=1234567` | 50.87 | USD | N/A |
| **イベント値・収益・純収益を送信** | `{"af_currency":"USD","af_content_id":"1234567","af_revenue":50.87,"af_net_revenue":35.61,"af_content_type":"category_a"}&monetary=50.87&net-monetary=35.61&content_id=1234567` | 50.87 | USD | 35.61 |

<div id="conditional-in-app-event-postbacks" />

### 条件付きアプリ内イベントポストバック

複数の条件を使ってアプリ内イベントのポストバックを絞り込み、条件ごとに異なるイベントにマッピングできます。セルフレポーティングネットワーク（SRN）や分析パートナーを含む各パートナーには、フィルター条件を満たすイベントのみが送信されます。この機能は、次の目的に利用できます。

* ユーザーのセグメント化、パーソナライズ、リテンションの最適化
* 共有するデータの最小化
* ユーザーのプライバシー保護

<span id="h_01HBZCRNKHRTMHP3JPFVCS8D6N"></span>**例**

ゲームアプリの広告主が、レベル10またはレベル50をクリアしたユーザー、もしくはアプリ内購入で3ドルを支払ったユーザーのみを対象に、アドネットワークで実施中のキャンペーンを最適化するとします。

<Image align="center" alt="レベル10、レベル50への到達、または3ドルの購入を条件に設定したアプリ内イベントポストバックの例" src="https://files.readme.io/0f179d79fdb544f209f901370f7c0103e0fc5dbeda2554268b2a06a272a6b8b9-14979535388433.png" />

**このイベントの条件は、次のように設定します。**

* <strong><em>level</em></strong>が<strong><em>10</em></strong>の場合、<em>`fb_mobile_level_acheived`</em>にマッピングします。  
  それ以外の場合（**OR**）：
* <strong><em>level</em></strong>が<strong><em>50</em></strong>の場合、<em>`fb_mobile_level_acheived`</em>にマッピングします。  
  それ以外の場合（**OR**）：
* <strong><em>cost</em></strong>が<strong><em>3</em></strong>の場合、<em>`fb_mobile_purchase`</em>にマッピングします。

**イベントの条件を設定するには：**

1. パートナーの連携ページで、パートナーに送信するアプリ内イベントを<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">定義してマッピング</Anchor>します。
2. 対象イベントの［条件を追加］![Add condition icon](https://files.readme.io/8e650caf6472b316bd49bc25c45cc4c9d63b67770dd1c920fb873118b82ff868-17023682954385.png)アイコンをクリックします。
3. 次の条件フィールドを、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview#event-values">イベント値</Anchor>に記録されているとおりに入力します。
   * プロパティ名
   * 値
   * 条件に対応付けるパートナーイベント（いずれかの[マッピング方法](/docs/in-app-event-postback-configuration#マッピング方法)を使用）
4. 条件をさらに追加する場合は、先に既存の条件のすべてのフィールドを入力してください。
5. ［**連携を保存**］をクリックします。

<div id="considerations" />

#### 設定時の留意事項

条件を設定する際は、パートナーにイベントが送信されるよう、次の点を確認してください。

<Accordion title="条件の構成">

* 条件に指定したプロパティと値の両方が、イベントのデータと一致している必要があります。
* 現在、条件で使用できる比較は「等しい」のみです。
* 配列などの複雑な構造には対応していません。

</Accordion>

<Accordion title="1つのイベントに複数の条件を設定する場合">

* 1イベントあたり最大5件の条件を設定できます。
* ポストバックが送信されるには、少なくとも1つの条件を満たす必要があります。ただし、実行されるのは1つの条件のみです。
* 条件は表示順に確認され、最初に一致した条件が実行されます。
* マッピングは条件ごとに設定します。パートナーイベント名の表示は［**条件に基づく**］に変わります。
* 複数の条件で同じプロパティや同じ値を使用することはできますが、プロパティと値の両方が同じ条件を複数設定することはできません。
* 複数の条件を同じイベントにマッピングすることもできます。

</Accordion>

<div id="note-10" />

> 📘 **注意**
>
> * キャンペーンの最適化への影響を把握するため、テストアプリや重要度の低いイベントで、この機能を試すことを推奨します。
> * <Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ポストバックの内容</Anchor>は、ポストバックのローデータレポートをダウンロードして確認できます。

<div id="editing-multiple-events" />

### 複数イベントの一括編集

イベントのマッピング時には、［**対象ユーザーの流入元**］と［**送信するデータ**］の値を、複数のイベントで一括変更できます。

**複数のイベントを編集するには：**

1. 更新するイベントを選択します。
2. ［**一括操作**］をクリックします。
3. 選択したすべてのイベントに適用する新しい設定を選択します。
   * **対象ユーザーの流入元**（いずれか1つを選択）
     * このパートナーのみ
     * オーガニックを含むすべてのメディアソース
   * **送信するデータ**（いずれか1つを選択）
     * データを送信しない（デフォルト）
     * 収益を除くイベント値を送信
     * イベント値・収益を送信

<Image align="center" alt="複数のイベントの［対象ユーザーの流入元］と［送信するデータ］を編集する一括操作パネル" src="https://files.readme.io/559265d0e12e9e2ef62e0a19c5833465ee758821654877cffa4e75f6ff3f99b9-33379700657169.png" />

<div id="custom-events" />

### カスタムイベント

マッピングできるイベントの一覧には、SDKから、またはサーバー間イベントとしてAppsFlyerに送信され、すでに記録されたイベントのみが表示されます。マッピングしたいイベントがドロップダウンに表示されない場合、次の理由が考えられます。

* そのイベントをまだ誰も実行していない
* 最後にそのイベントが発生してから2週間以上経過している
* 記録されているイベントの数が多い

**いずれの場合も、イベントをパートナーIDにマッピングするには、次の手順を実施します。**

1. ドロップダウンで［**+ 項目を追加**］をクリックします。
2. 追加するイベントの名前をテキストボックスに入力します。
3. チェックマークをクリックして確定します。追加したイベントが一覧に表示され、選択できるようになります。 ![新しいカスタムイベント名を確定する例](https://files.readme.io/cab91e281e863e7bbe0e3a96392552a149f7ccccd41695f2e4579089256e8dd1-33379684971793.jpg)
4. イベントをパートナー側の識別子にマッピングします。
5. ［**連携を保存**］をクリックして、マッピングを保存します。

<div id="note-11" />

> 📘 **注意**
>
> * ポストバックのページでカスタムイベントを追加しても、そのイベントがアプリから自動的に取得されるわけではありません。イベントが正しく機能するよう、SDKまたはS2Sで設定する必要があります。 <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#イベントの送信">AppsFlyerにイベントを送信する方法</Anchor>をご覧ください。
> * 特定のパートナーの設定で追加したカスタムイベントは、すべてのパートナーのイベント一覧に追加されます。そのため、どのパートナーのイベント選択用ドロップダウンにも表示されます。
> * イベント名とパラメータを定義する際の<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#tips">ヒント</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview#limitations">制限事項</Anchor>をご覧ください。

**代理店とアドネットワークには、次の制限があります。**

* カスタムイベントは追加できません。
* 広告主がイベントを追加し、必要な<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限</Anchor>を付与した後にのみ、イベントの表示やマッピングを行えます。

<div id="event-mapping-by-ad-networks" />

## アドネットワークによるイベントのマッピング

広告主は、アドネットワーク自身がイベントをマッピングできるように設定できます。そのためには、次の手順でアドネットワークに必要な権限を付与します。

1. ［**有効な連携**］ページで、権限を付与するパートナーを検索します。
2. ［権限］タブで［**アプリ内イベントのポストバック設定を許可**］を**オン**にします。

<Image align="center" alt="アドネットワーク向けの［アプリ内イベントのポストバック設定を許可］スイッチ" src="https://files.readme.io/f8369f6a0a60d3c48ef66b51f61b3c81f00f6c88511f5f69b2c927788a64f018-33379700661265.png" />

権限を付与されたアドネットワークは、 「[パートナーのイベントIDを入力](#マッピング方法)」の手順に従って、イベントをマッピングできます。

<div id="event-mapping-by-agencies" />

## 代理店によるイベントのマッピング

広告主は、代理店がアプリ内イベントのポストバックを設定できるようにすることもできます。

<div id="note-12" />

> 📘 **注意**
>
> 広告主と代理店の両方が、同じアドネットワークに対して同じアプリ内イベントのポストバックを有効にした場合、AppsFlyerはポストバックを1回だけ送信します。これにより、イベントの重複報告を防ぎます。

**代理店にアプリ内イベントのポストバック設定権限を付与するには：**

1. ［**有効な連携**］ページで代理店を検索します。
2. 代理店がすべてのイベントを共有できるようにするか、特定のアドネットワークにアトリビューションされたイベントのみ共有できるようにするかを選択します。
3. 代理店によるイベント収益の送信を許可するかどうかを選択します。
4. 代理店による共有を許可するイベントを選択します。

<Image align="center" alt="代理店によるイベント共有と収益の送信に関する権限設定" src="https://files.readme.io/194b9a18f7721d4cc159f6385140cbb989108b70110e2e0d0f29f90d6115b10a-33379684973969.png" />

<span id="h_01HDP3XHBPA5GZEVERMBN43JH0"></span>**関連記事**

* <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">リッチアプリ内イベント ｜ 概要</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-event-structure">リッチアプリ内イベント ｜ イベント構造</Anchor>

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HE0FQ1AB6NQCTKFTDW22SRYC=%E6%A6%82%E8%A6%81 postback-inapp-event-selection=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E h_01HBZCRNKGH1PAK8RC846PPRTS=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E9%81%B8%E6%8A%9E h_01HBZCRNKGQTJ4VJ00TVTS14N2=%E6%B3%A8%E6%84%8F inapp-event-postback-window=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HBZCRNKGS71QGK5506N07K84=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01K9MBNYC6PPHXSZ3KNVNSDASJ=%E6%B3%A8%E6%84%8F-1 default-postback-window=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HBZCRNKGV5CREN5K0RBDMBH6=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93 h_01HBZCRNKGVXN233AFFHG42NW9=%E6%B3%A8%E6%84%8F-2 who-can-configure-postback-windows=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC h_01HBZCRNKG7AECFSBXV2WDD9AR=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E6%9C%9F%E9%96%93%E3%82%92%E8%A8%AD%E5%AE%9A%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC event-mapping=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01HBZCRNKG7SZ4T41BY60BAJZN=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01HBZCRNKGT64TE2XYK9VS4ATD=%E6%B3%A8%E6%84%8F-3 mapping-methods=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95 h_01HBZCRNKG4EF9MSY696SD5VQ9=%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E6%96%B9%E6%B3%95 h_01HBZCVAGPSNDJMWRWENEP45N7=%E6%B3%A8%E6%84%8F-4 h_01HBZCRNKG1E63DZRSDWTB8CJN=%E6%B3%A8%E6%84%8F-5 h_01HBZCRNKGXJ683VHFTE277ER9=%E6%B3%A8%E6%84%8F-6 options-for-sending-postbacks=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E9%80%81%E4%BF%A1%E5%AF%BE%E8%B1%A1 h_01HBZCRNKG1VN7E6TVCPDW7M73=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AE%E9%80%81%E4%BF%A1%E5%AF%BE%E8%B1%A1 data-to-include-in-the-postbacks=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AB%E5%90%AB%E3%82%81%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HBZCRNKGESY50NSZGTVPT25M=%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF%E3%81%AB%E5%90%AB%E3%82%81%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01KRKDVVV246YZYGM5G2ZJR63W=%E6%B3%A8%E6%84%8F-7 sharing-revenue=%E5%8F%8E%E7%9B%8A%E3%81%AE%E5%85%B1%E6%9C%89 01J9Y0T400M5Z62Q9CKF8M75WR=%E5%8F%8E%E7%9B%8A%E3%81%AE%E5%85%B1%E6%9C%89 h_01KRKDVVV2YF4XMKNCVEG1FFSG=%E6%B3%A8%E6%84%8F-8 h_01KRKDVVV242YPHP2W8EWTBSMD=%E3%83%92%E3%83%B3%E3%83%88 conditional-inapp-event-postbacks=%E6%9D%A1%E4%BB%B6%E4%BB%98%E3%81%8D%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF h_01HBZCRNKG5X3B2NJZZP6ER2CX=%E6%9D%A1%E4%BB%B6%E4%BB%98%E3%81%8D%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF considerations=%E8%A8%AD%E5%AE%9A%E6%99%82%E3%81%AE%E7%95%99%E6%84%8F%E4%BA%8B%E9%A0%85 h_01HBZCRNKHBR57YVHZQP7NJBAP=%E8%A8%AD%E5%AE%9A%E6%99%82%E3%81%AE%E7%95%99%E6%84%8F%E4%BA%8B%E9%A0%85 h_01HBZCRNKHF6TFP0N302D7DCMD=%E6%B3%A8%E6%84%8F-9 editing-multiple-events=%E8%A4%87%E6%95%B0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E4%B8%80%E6%8B%AC%E7%B7%A8%E9%9B%86 h_01HBZCRNKHHD3WC4GTJT9NSJ4C=%E8%A4%87%E6%95%B0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E4%B8%80%E6%8B%AC%E7%B7%A8%E9%9B%86 custom-events=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HBZCRNKH754PANWSZ4FMXJVQ=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01HBZCRNKH4PVR3FEMTMERW3M1=%E6%B3%A8%E6%84%8F-10 event-mapping-by-ad-networks=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01HBZCRNKH1GCZY17R04WTZ0MQ=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 event-mapping-by-agencies=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01HBZCRNKHHF3E6CZNQQG0Q4VS=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AB%E3%82%88%E3%82%8B%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01K5B6QS6YXKMJSEWE2WFT5AQC=%E6%B3%A8%E6%84%8F-11" />
