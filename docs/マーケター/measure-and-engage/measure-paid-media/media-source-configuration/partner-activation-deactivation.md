---
title: パートナー連携の有効化 / 無効化
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2019-01-29T08:53:31Z'
  edited_at: '2026-11-12T11:57:57Z'
  id: 360000844778
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/360000844778
---
> **概要：** パートナー連携を有効または無効にすることで、パートナーによるデータの取得や操作を許可または停止します。

<div id="activation-overview" />

## 有効化の概要

パートナー連携には、有効と無効の2つの状態があります。初めて連携を有効にするには、連携設定ページで［**パートナーを有効化**］をオンにします。連携には複数の種類があります。［**パートナーを有効化**］がオフでも、ほかの[種類の連携](#id)（下表参照）のいずれかがオンであれば、そのパートナーとの連携は有効とみなされます。

<div id="important" />

> 🚧 **重要**
>
> パートナー連携を有効にすると、広告IDやIPアドレスなどの個人情報を含む一部のデータが、デフォルトでパートナーに共有されます。このデータの共有に必要な法的根拠と権利を有していることを確認してください。パートナーへのデータ共有は、<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">高プライバシー一括設定（AAP）のフレームワーク</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/apply-privacy-preserving-sdk-methods">SDKでプライバシーを保護する方法</Anchor>の記事に記載された手順で制限できます。

**現在選択しているアプリのパートナー連携ページを開くには：**

* AppsFlyerのサイドメニューから［**連携**］>［**有効な連携**］を選択し、対象のパートナーを選択します。

以下では、連携の種類と、パートナーの有効化設定が各連携に与える影響を説明します。

<div id="id" />

<Accordion title="連携の種類">

メインの連携（［**パートナーを有効化**］）は、最初の［連携］タブで有効にします。そのほかの種類の連携（下表参照）は、後続のタブで有効にします。**各連携はそれぞれ独立して動作します**。パートナーとの連携を有効とみなすには、少なくとも1つの種類の連携がオンになっている必要があります。［パートナーを有効化］の状態は問いません。

| 連携の種類 | 説明 |
| --- | --- |
| **メインの連携（**<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#a-activate-partner">**パートナーを有効化**</Anchor>） | コンバージョンのアトリビューションと、パートナーへのポストバック送信を有効にします。 |
| <Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview">**コスト**</Anchor>（対応している場合） | キャンペーン、広告セット、広告、地域 / 国別に、コスト、クリック、インプレッションのデータを取得できます。 |
| <Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution">**広告収益**</Anchor>（対応している場合） | 広告による収益データを取得できます。 |
| <Anchor target="_blank" href="/marketers/ja/docs/skan-integrated-partners-list">**SKAN**</Anchor>（対応している場合） | パートナーからSKANポストバックを取得できます。 |
| <Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">**権限**</Anchor> | アドネットワークや代理店に対し、データへのアクセスや連携設定の操作を許可できます。 |

</Accordion>

<div id="effect-of-the-partner-activation-setting" />

<Accordion title="パートナーの有効化設定による影響">

次の表は、パートナーの有効化設定が、各状況でアトリビューションとポストバックに与える影響を示しています。

<table><thead><tr><th>状況</th><th>パートナーを有効化：<br/>オン</th><th>パートナーを有効化：オフ</th></tr></thead><tbody><tr><td>新規インストール、<span>リアトリビューション、リエンゲージメント</span>のアトリビューションとポストバック </td><td><p><strong>アトリビューション：</strong>あり</p><p><strong>ポストバック：</strong>あり</p></td><td><p><strong>アトリビューション：</strong>なし</p><p><strong>ポストバック：</strong>なし</p></td></tr><tr><td><span>無効化前にエンゲージメント（クリック）が発生し、無効化後にインストール / リアトリビューション / リエンゲージメントが発生した場合</span></td><td><p><span>該当なし</span></p></td><td><span>無効化されたパートナーにはアトリビューションされません。</span></td></tr><tr><td>クリックとインプレッション</td><td>エンゲージメントはアトリビューションの対象となり、ダッシュボードに表示されます。</td><td><ul><li>クリックすると、403 Forbiddenページにリダイレクトされます。</li><li>エンゲージメントはアトリビューションの対象とならず、ダッシュボードにも表示されません。</li></ul></td></tr><tr><td>SKANアトリビューション</td><td colspan="2"><p>該当なし。</p><p>SKANアトリビューションが設定されている場合、［<strong>パートナーを有効化</strong>］のオン・オフにかかわらず、SKANデータが記録されます。 </p></td></tr></tbody></table>

</Accordion>

<div id="activate-a-partner-integration" />

## パートナー連携の有効化

**現在選択しているアプリのメインの連携（［連携］タブ）を有効化または編集するには：**

1. **有効化する場合：** AppsFlyerのサイドメニューから［**連携］>［パートナー連携］>［Marketplace**］タブを選択します。  
   **編集する場合：** AppsFlyerのサイドメニューから［**連携］>［パートナー連携］>［有効な連携**］タブを選択します。
2. 対象のパートナーを検索して選択します。連携設定ページが開きます。
3. ［**連携**］タブで［**パートナーを有効化**］をオンにします。
4. ［**連携を保存**］をクリックします。

[そのほかの種類の連携](#id)もご確認ください。

<div id="caution" />

> ❗️ **注意**
>
> キャンペーンの一時停止や終了のために、［**パートナーを有効化**］の設定を使用しないでください。実施中のキャンペーンの計測に、元に戻せない影響を与える可能性があります。

<div id="who-can-activate-an-integration" />

#### 連携を有効にできるユーザー

広告主と代理店は、次の表に従ってパートナー連携を有効にできます。

| 有効化するユーザー | SRN | 非SRN |
| --- | --- | --- |
| 広告主 | 自社での利用、および代理店に代わって有効化 | 自社での利用のために有効化 |
| 代理店 | 有効化できません | 代理店が指定した非SRNを有効化 |

<div id="deactivate-a-partner-integration" />

## パートナー連携の無効化

［**パートナーを有効化**］をオフにすると、アプリのパートナー連携を無効にできます。これにより、そのパートナーへのコンバージョンのアトリビューションとポストバックの送信が停止します。ただし、ほかの[種類の連携](#id)が有効な場合、［**パートナーを有効化**］をオフにしても、それらの連携は引き続き動作します。この場合、**連携は引き続き有効な状態**で、データの収集も継続する可能性があります。

<span id="deactivating-a-partner"></span>**パートナー連携を無効にするには：**

1. AppsFlyerのサイドメニューから［**連携］>［パートナー連携］>［有効な連携**］タブを選択します。
2. 対象のパートナーを検索して選択します。連携設定ページが開きます。
3. ［**連携**］タブで［**パートナーを有効化**］をオフにします。
4. ［**連携を保存**］をクリックします。
5. [そのほかの種類の連携](#id)も含めてパートナー連携を完全に無効にするには、連携ページの各タブを開き、それぞれの連携を無効にしてください。  
   **注意：** GoogleとMeta adsでSKANデータの記録を停止するには、［SKAN］タブで接続を削除します。
6. ［**連携を保存**］をクリックします。
7. ［任意］連携設定を保存した後、そのまま設定ページから**ほかのアプリのパートナー連携も無効にできます。**
   1. 左上のパートナー名の下にあるアプリ名をクリックし、アプリ一覧を開きます。
   2. ドロップダウンから別のアプリを選択します。
   3. 手順2〜4を繰り返します。

<div id="partner-and-agency-access-to-dashboards" />

## パートナーと代理店のダッシュボードへのアクセス

パートナーと代理店では、付与された権限に応じて、ダッシュボードの表示内容や利用できる設定が異なります。

<div id="partner-visibility" />

### パートナーに表示される設定

* パートナー側では、［**パートナーを有効化**］は読み取り専用で表示されます。これは、パートナーに連携設定の権限が付与されている場合も同様です。
* 次の表のとおり、広告主と代理店のどちらが連携を設定したかによって、パートナー側で設定を確認できるかどうかが異なります。

| 連携を設定したユーザー | パートナーによる設定の確認 |
| --- | --- |
| 広告主 | 可能 |
| 代理店 | 不可 |

<div id="agency-permissions" />

### 代理店の権限

代理店に、アプリへのアクセスと、広告主に代わる広告配信を許可できます。

**アプリに対する代理店の権限を付与するには：**

1. AppsFlyerのサイドメニューから［**連携**］>［**有効な連携**］を選択します。
2. 対象の代理店を検索して選択します。
3. ［**権限**］タブで［**代理店の権限**］をオンにします。
4. ［任意］代理店に追加の<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#代理店の権限">権限</Anchor>を付与します。

<div id="note" />

> 📘 **注意**
>
> * **代理店**は、**非SRNパートナー**の［**パートナーを有効化**］をオンまたはオフにできます。
> * **広告主**は、**SRN**の［**パートナーを有効化**］をオンまたはオフにできます。この場合、そのSRNからのインストールは**代理店にはアトリビューションされません**。

<div id="disabled-agency-permissions" />

#### 代理店の権限を無効にした場合

代理店の権限を無効にすると、次のようになります。

* 代理店はAppsFlyerダッシュボードでそのアプリにアクセスできなくなります。
* 新たなインストールとイベントは、その代理店にアトリビューションされなくなります。
* その代理店が利用するメディアソースにポストバックが送信されなくなります。
* 代理店の権限を無効にする前のコンバージョンに紐づく新たなイベントは、アトリビューションされて広告主のダッシュボードに表示されますが、メディアソースにはポストバックが送信されません。

**注意：** 広告主が代理店の権限を無効にすると、その代理店の過去のデータ（インストールやコストなど）の詳細が開示されなくなります。

広告主が代理店の権限を削除した後も配信が続いた場合の、トラフィックの扱いを次の例で説明します。

<div id="example-1" />

> 📄 **例1**
>
> **非SRN（アトリビューションリンクを使用するパートナー）での代理店キャンペーン**
>
> そのトラフィックはオーガニックに分類されます。ただし、ルックバック期間内の過去のエンゲージメントがある場合は、そのエンゲージメントにアトリビューションされます。 代理店にはアトリビューションされません。
>
> この例は、AppsFlyerがクリックスルーのアトリビューションリンクを受信すると同時に、パートナーのAPIに問い合わせるケースにも適用されます。

<div id="example-2" />

> 📄 **例2**
>
> **SRN（アトリビューションリンクを使用するパートナー）での代理店キャンペーン**
>
> 広告主のダッシュボードでは、そのトラフィックはSRNにアトリビューションされますが、代理店にはアトリビューションされません。

<div data-zendesk-anchors="overview=%E6%9C%89%E5%8A%B9%E5%8C%96%E3%81%AE%E6%A6%82%E8%A6%81 h_01HRA982WC3519NMGXV5WEY1AZ=%E6%9C%89%E5%8A%B9%E5%8C%96%E3%81%AE%E6%A6%82%E8%A6%81 01JDM949M75Q3BAG6M65DYMHZT=%E9%87%8D%E8%A6%81 %20id%3D=id integration-types=id h_01HRAERWRJ2SBRY9XQG983WP5M=effect-of-the-partner-activation-setting activating-a-partner=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HJR1D6THJ9TNGZZV78SEVBZN=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HJR1D6THSEA65CY71VWJYX1P=%E6%B3%A8%E6%84%8F who-can-activate-partners=%E9%80%A3%E6%90%BA%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC h_01HJR1D6THRMF854SCSFVZFWM9=%E9%80%A3%E6%90%BA%E3%82%92%E6%9C%89%E5%8A%B9%E3%81%AB%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC deactivated-partners=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E7%84%A1%E5%8A%B9%E5%8C%96 h_01HJR1D6THE2QWSF971VQFXCBX=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E9%80%A3%E6%90%BA%E3%81%AE%E7%84%A1%E5%8A%B9%E5%8C%96 h_01HJR1D6THS60X7VTDN2X6FT0K=deactivating-a-partner partner-and-agency-dashboards=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%A8%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_01HJR1D6THB0N1C8XCC5YAMQQ3=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%A8%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 partner-visibility=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AB%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%82%8B%E8%A8%AD%E5%AE%9A h_01HJR1D6TJ6D3TV2PCFWP4SEAR=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%81%AB%E8%A1%A8%E7%A4%BA%E3%81%95%E3%82%8C%E3%82%8B%E8%A8%AD%E5%AE%9A agency-permissions=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 h_01HJR1D6TJ9PHVG6GGQ2Z1KJRQ=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90 h_01HJR1D6TJ9T55PSPBRNW1XXS7=%E6%B3%A8%E6%84%8F-1 disabled-agency-permissions=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90%E3%82%92%E7%84%A1%E5%8A%B9%E3%81%AB%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88 h_01HJR1D6TJ1ABQM6HCPK277R0Z=%E4%BB%A3%E7%90%86%E5%BA%97%E3%81%AE%E6%A8%A9%E9%99%90%E3%82%92%E7%84%A1%E5%8A%B9%E3%81%AB%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88 h_01HJR1D6TJBT0D3G2KWKFKEW5S=%E4%BE%8B1 h_01HJR1D6TJTXF49JP3VJE6ZYC9=%E4%BE%8B2" />
