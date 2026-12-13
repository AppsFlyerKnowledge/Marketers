---
title: Amazon Adsのキャンペーン設定
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2023-01-04T10:14:20Z'
  edited_at: '2026-11-18T18:26:59Z'
  id: 11904659502737
  locale: ja
  section: Amazon Ads
  section_id: 28703975923729
  url: https://support.appsflyer.com/hc/ja/articles/11904659502737
---
> **概要：** Amazon Ads（amazondsp\_int）は、AppsFlyerと連携する<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns">セルフレポーティングネットワーク（SRN）</Anchor>です。アプリ所有者は、AppsFlyerでTV、タブレット、モバイルデバイスのクリック・ビューに基づくアトリビューションを計測できます。

<Image align="center" alt="mceclip0.png" src="https://files.readme.io/0a4c9078bd683c51bad40408c894f6e2b7314d7c369bd46ac90c3e622f62f0a7-11927906589329.png" />

<div id="activate-partner" />

## パートナーを有効化

**前提条件：** パートナーのアカウントが必要です。アカウントがない場合は、連携を設定する前にパートナーへ連絡し、開設してください。

**新しい連携を設定するには、次の手順に従ってください。**

1. AppsFlyerで、**連携 > パートナー連携 > Marketplace**タブに移動します。  
   （**既存の連携を編集する場合：連携 > パートナー連携 > 有効な連携**タブに移動します。）
2. 対象のアプリを選択します。
3. パートナーを検索し、**連携**を選択します。
4. **連携**タブで、<strong>「パートナーを有効化」</strong>のトグルをオンにします。   
   **注意：パートナーとの連携中は、このトグルを常にオン（有効）にしておく必要があります**。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">詳しくはこちら</Anchor>
5. 以下の説明に従い、該当するタブで設定を完了します。<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner">パートナー連携の詳細もご確認ください。</Anchor>

<div id="complete-the-setup-in-amazon-ads" />

## Amazon Ads側の設定

Amazon Adsで、以下の手順を完了します。

1. アプリがAmazon Adsに正しく登録されていることを確認します。 Amazon Adsのドキュメントの<Anchor target="_blank" href="https://advertising.amazon.com/help/GF97FJUFXBDM32P4">アプリの登録</Anchor>を参照してください。
2. Amazon Adsでキャンペーンを作成する際に、対象のコンバージョンをキャンペーンに関連付けてください。 Amazon Adsのドキュメントの<Anchor target="_blank" href="https://advertising.amazon.com/help/GMQBB4PRFK8C33AE">キャンペーンへのコンバージョン定義の割り当て</Anchor>を参照してください。

<div id="setting-up-amazon-ads" />

## Amazon Ads連携の設定

Amazon Ads連携は、クリックとインプレッションのアトリビューションに対応しています。設定画面には、連携、アトリビューションリンク、コスト、広告収益、権限の各タブがあります。 Amazon Adsで利用できるのは、連携タブと権限タブです。

<div id="note" />

> 📘 **注意**
>
> この連携は、Android、iOS、Fireアプリに対応しています。 iOSではSKANにも対応しています。

<div id="integration-tab" />

<Accordion title="連携タブ">

**連携**タブの各セクションについて、以下で説明します。

<div id="activate-partner-1" />

#### パートナーを有効化

連携を設定するには、まず<strong>「パートナーを有効化」</strong>のトグルを[オン](/docs/amazon-ads-campaign-configuration#パートナーを有効化)にする必要があります。<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation#パートナー連携の有効化">パートナー連携の有効化と無効化</Anchor>の詳細もご確認ください。

<div id="general-settings" />

#### 一般設定

**Amazon広告主ID**

Amazonが広告主ごとに発行する、一意のキーです。連携を完了し、Amazon Adsへのアトリビューションを行うには、Amazon広告主IDが必要です。 Amazon広告主IDは、以下の方法で確認できます。

* **セルフサービスをご利用の広告主：** Amazon Adsのレポートコンソールで、Amazon DSP Campaign Managerの「Advertisers」タブを開きます。広告主名の下に広告主IDが表示されます。
* **マネージドサービスをご利用の広告主：** Amazonのアカウントマネージャーに広告主IDをお問い合わせください。
* 同じアプリに複数のAmazon広告アカウントを使用し、Amazon広告主IDも複数ある場合は、以下のように設定します。
  1. Amazon Adsで広告アカウントを1つ選び、<strong>設定元アカウント（source account）</strong>に指定します。その他すべての広告アカウントを、<strong>設定適用先アカウント（destination accounts）</strong>に指定します。
  2. Amazonのアカウント担当チームに連絡し、バックエンドでの設定を依頼します。
  3. AppsFlyerに、設定元アカウントのAmazon広告主IDを入力します。これにより、関連するすべての設定適用先アカウントに、連携設定が適用されます。

**AmazonアプリID**

* **Androidアプリ：** パッケージ名。例：`com.example.app`
* **Fire TVまたはFireタブレットのアプリ：** 商品のASIN（Amazon Standard Item Number）。
* **iOSアプリ：** App StoreのアプリIDから「`id`」を除いた値（例：`12345678`）。
* <Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#1つのダッシュボードとストアごとのダッシュボードの比較">**単一ダッシュボードのアプリ**</Anchor>（同じAppsFlyerアプリのGoogle PlayとAmazonストアのデータを統合するダッシュボード）：アプリIDにはAndroidのパッケージ名を入力します。  
  **注意：** Amazon Adsのアカウントに、Androidアプリとして<Anchor target="_blank" href="https://advertising.amazon.com/help/GF97FJUFXBDM32P4">登録</Anchor>されていることを確認してください。

<div id="install-attribution" />

#### インストールアトリビューション

インストール（初回起動）のクリックスルーとビュースルーのアトリビューション期間を設定します。ルックバック期間内に発生したインストールのみが、Amazon Adsにアトリビューションされます。

**注意：** 再インストール（デバイスへの初回インストール以外）のアトリビューションには対応していません。

1. **インストールのクリックスルールックバック期間**を、1〜24時間または1〜14日に設定します。  
   **注意：** Amazon Adsは、自社のアトリビューション期間と揃えて差異を防ぐため、クリックスルーのルックバック期間を14日に設定することを推奨しています。
2. ［任意］**インストールのビュースルーアトリビューション**を有効にし、**インストールのビュースルーアトリビューション期間**を1〜24時間に設定します。   
   **注意：** Amazon Adsは、自社のアトリビューション期間と揃えて差異を防ぐため、ビュースルーのルックバック期間を14日に設定することを推奨しています。

<div id="re-engagement-attribution" />

#### リエンゲージメントアトリビューション

広告を視聴・クリック<strong><em>、または広告にエンゲージした</em></strong>既存ユーザーのリエンゲージメントをアトリビューションするには、<strong>リエンゲージメントアトリビューション</strong>を有効にし、各アトリビューション期間を設定します。ルックバック期間内に発生したリエンゲージメントのみが、Amazon Adsにアトリビューションされる可能性があります。

1. ［任意］**リエンゲージメントアトリビューション**を有効にし、ルックバック期間を設定します。
   * **リエンゲージメントのクリックスルールックバック期間**を、1〜23時間または1〜14日に設定します。
2. ［任意］**リエンゲージメントのビュースルーアトリビューション**を有効にし、ルックバック期間を設定します。
   * **リエンゲージメントのビュースルールックバック期間**を、1〜23時間または1〜14日に設定します。
3. **リエンゲージメント期間**を、1〜23時間、1〜90日、または**ライフタイム**に設定します。

<div id="ignore-active-users-for-retargeting" />

#### リターゲティングCVの計測対象からアクティブユーザーを除外

一定期間内にアプリを起動したユーザーの<Anchor target="_blank" href="/marketers/ja/docs/set-retargeting-inactivity-window#休眠期間">リエンゲージメントとリアトリビューションを計測対象から除外する</Anchor>ための期間を設定します。この期間内にアクティブだったユーザーの対象アクティビティは、AppsFlyerに記録されません。

<div id="note-1" />

> 📘 **注意**
>
> 設定した期間に**休眠していた**ユーザーのリエンゲージメントとリアトリビューションのコンバージョンは、**記録されます**。

1. <strong>「リターゲティングCVの計測対象からアクティブユーザーを除外」</strong>を有効にします。
2. **休眠期間**を1〜30日に設定します。  
   **注意：** Amazon Adsは、自社の設定と揃えて差異を防ぐため、休眠期間を7日に設定することを推奨しています。

<div id="in-app-event-postbacks" />

#### アプリ内イベントのポストバック

ポストバックで送信するアプリ内イベントを、Amazon Adsのイベントにマッピングします。

**アプリ内イベントのポストバックを設定するには、次の手順に従ってください。**

1. **アプリ内イベントのポストバック**を有効にします。
2. <strong>「イベントを追加」</strong>をクリックし、SDKまたはサーバー間（S2S）のイベントをリストに追加します。設定するフィールドは、以下のとおりです。

| パラメータ名 | 説明 |
| --- | --- |
| **AppsFlyerイベント** | アプリに実装したSDK、またはサーバー間（S2S）のイベント送信でAppsFlyerが受信するイベント名。<br />**ヒント**：目的のイベントが表示されない場合は、次の方法をお試しください。<ul><li>非オーガニックインストールのデバイスでイベントを発生させ、再度確認します。</li><li><strong>「AppsFlyerイベント」</strong>にイベント名を入力し、<strong>「カスタムイベントを作成」</strong>をクリックします。<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#カスタムイベント">カスタムイベントのマッピングの詳細を参照してください。</Anchor></li></ul> |
| **パートナー側のイベント名／ID** | パートナー側で定義されている、各イベントの一意の名前またはID。定義済みのパートナーイベントのリストから、アプリのイベント（AppsFlyerイベント）に対応するものを選択します。<br /><br />**注意：**<ul><li>アプリのイベントに直接対応するものがない場合は、OTHERを選択できます。</li><li>リエンゲージメント計測を有効にしている場合は、`af_app_opened`イベントをマッピングしないか、`OTHER`のみにマッピングすることをお勧めします。このイベントの送信時に、重複が発生するのを防げます。</li></ul> |
| **対象ユーザーの流入元** | イベントを送信する条件を選択します。<ul><li>**このパートナーのみ**：このパートナーにアトリビューションされたイベントのみ、ポストバックを送信します。</li><li>**オーガニックを含むすべてのメディアソース**：アトリビューション先のパートナーにかかわらず、すべてのイベント（オーガニックを含む）のポストバックを送信します。</li></ul> |
| **送信するデータ** | <ul><li>**データなし（デフォルト）**：イベントの値を含めず、イベントの発生のみを送信します。</li><li>**値と収益**：収益額がイベントにある場合は、その値を**含む**、すべてのイベントパラメータを送信します。</li><li>**収益を除く値**：収益額を**除く**、すべてのパラメータを送信します。</li></ul> |

   <div id="note-2" />

   > 📘 **注意**
   >
   > アプリ内イベントをS2SでAppsFlyerに送信する場合、AmazonはIPアドレスを含めることを推奨しています。 IPアドレスがあれば、AppsFlyerはイベントの発生場所の国コードをAmazonに送信でき、DMAの適用対象かどうかの判定に役立ちます。これにより、アプリ内イベントの最適化を最大限に行えます。

3. ［任意］**「条件を追加」**<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />アイコンをクリックし、イベントの<Anchor target="_blank" href="/marketers/ja/docs/in-app-event-postback-configuration#条件付きアプリ内イベントポストバック">条件を設定</Anchor>します。
4. <strong>「連携を保存」</strong>をクリックします。
5. ［任意］連携を保存した後、設定ページを開いたまま、他のアプリも同じパートナーと連携できます。
   1. 左上のパートナー名の下にあるアプリ名をクリックし、アプリの一覧を開きます。
   2. ドロップダウンリストから、別のアプリを選択します。
   3. 選択したアプリで、[連携の設定手順](#integration-tab)を繰り返します。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="アトリビューションリンクタブ">

Amazon Adsでは、アトリビューションリンクは使用しません。 Amazon AdsのエンゲージメントデータとAppsFlyerのデータを組み合わせ、[連携タブ](#integration-tab)で設定したクリックスルーとビュースルーのルックバック期間を使用して、アトリビューションを行います。

</Accordion>

<div id="cost-tab" />

<Accordion title="コスト・クリック・インプレッションタブ">

Amazon Adsのコスト、クリック、インプレッションのデータは取得できません。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="広告収益タブ">

Amazon Adsの広告収益は取得できません。

</Accordion>

<div id="permissions-tab" />

<Accordion title="権限タブ">

Amazon Adsに付与する、データへのアクセスや各種操作の権限を選択します。

<div id="note-3" />

> 📘 **注意**
>
> * 権限のトグルがオンのまま連携を<Anchor target="_blank" href="/marketers/ja/docs/partner-activation-deactivation">無効にした</Anchor>場合、付与した権限は維持されます。
> * <Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限の付与</Anchor>の詳細をご確認ください。

</Accordion>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/setting-up-amazon-fire-tv-ad-attribution">Amazon Fire TVの広告アトリビューションの設定</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/attribution-discrepancies-between-amazon-ads-and-appsflyer">AppsFlyerとAmazon Adsのアトリビューションの差異</Anchor>

<div id="deferred-deep-linking" />

## 遅延ディープリンク

* Amazon Adsはディープリンクに対応していません。
* 遅延ディープリンク：AppsFlyerの以下の2つの方式は、どちらもAmazon Adsでは利用できません。
  * [UDL](https://dev.appsflyer.com/hc/docs/dl_work_flow#implement-unified-deep-linking-udl)（Unified Deep Link）：SRNには対応していません。
  * [GCD](https://dev.appsflyer.com/hc/docs/dl_work_flow#recommended-implement-extended-deferred-deep-linking)（Get Conversion Data）：Amazon Adsのアトリビューションデータは[制限される](/docs/amazon-ads-campaign-configuration#ローデータの制限)ため、利用できません。

<div id="raw-data-restrictions" />

## ローデータの制限

Amazon Adsのローデータは、<Anchor target="_blank" href="/marketers/ja/docs/about-raw-data-identifier-restrictions#メディアソースの制限">AppsFlyer上で取得が制限されます</Anchor>。そのため、メディアソースは「restricted」、キャンペーンの詳細はnullとして報告されます。 Amazon Adsのクリックとインプレッションは、ローデータレポートに含まれません。

<div id="ctv-to-mobile-attribution" />

## CTVからモバイルへのアトリビューション

Amazon Prime VideoなどのCTV（コネクテッドTV）キャンペーンに、Amazonがモバイルアプリのインストールをアトリビューションする場合があります。 CTV広告を視聴したユーザーが、モバイルデバイス上のAmazonアプリにログインしている場合に発生します。

**注意：** キャンペーンがCTVであることを明示する**レポート上の識別項目はありません**。可視性と計測精度を高めるため、該当する場合は、キャンペーン名に`CTV`を含めることをお勧めします。

<div id="support-amazon-eu-consent-policy" />

## AmazonのEUユーザー同意ポリシーへの対応

Amazon Adsは、<Anchor target="_blank" href="https://commission.europa.eu/strategy-and-policy/priorities-2019-2024/europe-fit-digital-age/digital-markets-act-ensuring-fair-and-open-digital-markets_en">デジタル市場法（DMA）</Anchor>の施行への対応として、EUユーザー同意ポリシーを更新しています。 AppsFlyerも、Amazonのアプリアトリビューションパートナーとしてポリシーの変更に対応し、広告主がAmazon広告を最大限に活用できるよう支援します。更新後のポリシーは、2026年6月30日に適用されます。

<div id="note-4" />

> 📘 **注意**
>
> 更新後のEUユーザー同意ポリシーの対象は、EU、英国、スイス（CH）のユーザーのデータ（インストール、リエンゲージメント、アプリ内イベント）のみです。

要件に対応するには、<Anchor target="_blank" href="/marketers/ja/docs/support-google-eu-consent-policy">GoogleのDMA同意</Anchor>と同じ方法で、AppsFlyerにDMAの同意情報を送信してください。

<div id="dma-consent-methods" />

### DMA同意情報の送信方法

現時点では、AppsFlyerは以下の2つのDMA同意情報の共有方法に対応しています。

| 方法 | 詳細 |
| --- | --- |
| **手動** | Amazonで必須のフィールドは、`ad_user_data_enabled`のみです。 |
| <Anchor target="_blank" href="https://iabeurope.eu/transparency-consent-framework/">**TCF**</Anchor>**（Transparency and Consent Framework）** | 同意管理プラットフォーム（CMP）を使用している場合は、許可済みベンダーのリストに、Amazon AdsのベンダーID（**793**）が含まれていることを確認してください。 |

<div id="note-5" />

> 📘 **注意**
>
> Amazonは、<Anchor target="_blank" href="https://iabtechlab.com/gpp/">Global Privacy Platform（GPP）</Anchor>での同意シグナルの送信にも対応していますが、AppsFlyerでは現時点で対応していません。

<div id="see-also-1" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/send-consent-for-dma-compliance">AppsFlyer SDKでDMAの同意を送信する方法</Anchor>
> * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/s2s-events-api3-overview">AppsFlyer S2SでDMAの同意を送信する方法</Anchor>（`consent_data`を検索）

<div id="note-6" />

<div id="traits-and-limitations" />

## 特性と制限事項

| 特性 | 補足 |
| --- | --- |
| 代理店 | 現時点で、代理店はAmazon Ads連携に対応していません。連携を管理できるのは広告主アカウントのみです。 |
| インプレッション・クリック・コスト | この連携では、インプレッション、クリック、コストのデータはまだ取得できません。 |
| ディープリンク | [この連携はディープリンクに対応していません](#遅延ディープリンク)。 |
| 再インストールとリアトリビューション | この連携は、再インストールとリアトリビューションに対応していません。 |
| プリロードアトリビューション | この連携はプリロード計測には対応していませんが、従来のamazon\_int連携で計測できます。 |
| ポストバックの制限 | Androidでは、`advertiserIdEnabled`フィールドが「false」の場合、広告IDがあっても、インストールまたはリエンゲージメントはAmazonに送信されません。 |

<div data-zendesk-anchors="activate-partner=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 01H88VAJH3B5ESK12D3ATMMVZ8=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96 complete-the-setup-in-amazon-ads=amazon-ads%E5%81%B4%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KMG57HR62CC9TX495SG3WSRD=amazon-ads%E5%81%B4%E3%81%AE%E8%A8%AD%E5%AE%9A setting-up-amazon-dsp-integration=amazon-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A 01H88VAJH3VENKYVRQY5RXN63P=amazon-ads%E9%80%A3%E6%90%BA%E3%81%AE%E8%A8%AD%E5%AE%9A 01H88VAJH3BYZSXQGGZZJQ9N0C=%E6%B3%A8%E6%84%8F 01H88VAJH3VZ4GPVE7XXMKTZ2P=integration-tab activate-partner::b746d215=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96-1 01H88VAJH34GP7FK1KTJGRDPM7=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E3%82%92%E6%9C%89%E5%8A%B9%E5%8C%96-1 general-settings=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A 01H88VAJH3F2FJK5YP3M2V7RWD=%E4%B8%80%E8%88%AC%E8%A8%AD%E5%AE%9A install-attribution=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 01H88VAJH3SSG6ZNV7XQ46W5CX=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 reengagement-attribution=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01J4RC3GR8B04RNFSD61QK45C0=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 ignore-active-users-for-retargeting=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0cv%E3%81%AE%E8%A8%88%E6%B8%AC%E5%AF%BE%E8%B1%A1%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E9%99%A4%E5%A4%96 h_01HNWSTJZPFQVQ5C8M0JA1J0T5=%E3%83%AA%E3%82%BF%E3%83%BC%E3%82%B2%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0cv%E3%81%AE%E8%A8%88%E6%B8%AC%E5%AF%BE%E8%B1%A1%E3%81%8B%E3%82%89%E3%82%A2%E3%82%AF%E3%83%86%E3%82%A3%E3%83%96%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%82%92%E9%99%A4%E5%A4%96 h_01HMXNJVHK9C3FT8E04RE0TH99=%E6%B3%A8%E6%84%8F-1 inapp-event-postbacks=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF 01H88VAJH3AS37MVF75GANWX4B=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9D%E3%82%B9%E3%83%88%E3%83%90%E3%83%83%E3%82%AF 01JEXXHXMEC5M7N1BDSGS3ZZ51=%E6%B3%A8%E6%84%8F-2 01H88VAJH31GZ4KAY280ZRB8MA=attribution-link-tab 01H88VAJH3RM95V449B6DF8B4D=cost-tab 01H88VAJH3A2Q0CZXQQZMW6YRC=ad-revenue-tab 01H88VAJH30TCC574W2DH7R2A2=permissions-tab 01H88VAJH3XYP81GTFBWDBXECP=%E6%B3%A8%E6%84%8F-3 h_01HDNZ59NQEDFC3D8JYGENR1NR=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B deferred-deep-linking=%E9%81%85%E5%BB%B6%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF 01J9G5FQGB0219RGWVW06BQPG7=%E9%81%85%E5%BB%B6%E3%83%87%E3%82%A3%E3%83%BC%E3%83%97%E3%83%AA%E3%83%B3%E3%82%AF raw-data-restrictions=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%88%B6%E9%99%90 01JBY7HD39BA9ZNR2N2TYYPBW3=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%88%B6%E9%99%90 ctvtomobile-attribution=ctv%E3%81%8B%E3%82%89%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%81%B8%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01JZG6S5TB1888XG9560MKEBF3=ctv%E3%81%8B%E3%82%89%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%81%B8%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 support-amazon-eu-consent-policy=amazon%E3%81%AEeu%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%8C%E6%84%8F%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C h_01KP0DJ73P9FRX51SR3RS4YWVP=amazon%E3%81%AEeu%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%90%8C%E6%84%8F%E3%83%9D%E3%83%AA%E3%82%B7%E3%83%BC%E3%81%B8%E3%81%AE%E5%AF%BE%E5%BF%9C h_01KP0DJ73PDB7FM1RG0VV99707=%E6%B3%A8%E6%84%8F-4 dma-consent-methods=dma%E5%90%8C%E6%84%8F%E6%83%85%E5%A0%B1%E3%81%AE%E9%80%81%E4%BF%A1%E6%96%B9%E6%B3%95 h_01KP0DJ73PG0JMWG3WAWCKXE1S=dma%E5%90%8C%E6%84%8F%E6%83%85%E5%A0%B1%E3%81%AE%E9%80%81%E4%BF%A1%E6%96%B9%E6%B3%95 h_01KP0DJ73PNPYT0TRWF089VE9R=%E6%B3%A8%E6%84%8F-5 h_01KP0DJ73PC4ABGRPRDAR7BW5B=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B-1 traits-and-limitations=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01J6S6HS0H0M6GQ81WGZ3XT0P9=%E7%89%B9%E6%80%A7%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
