---
title: お知らせ ｜ Unity AdsのコストAPI連携の更新
metadata:
  keywords:
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - ROI360
  created_at: '2024-06-20T14:43:15Z'
  edited_at: '2026-11-18T14:59:00Z'
  id: 26078530790289
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/26078530790289
---
| **変更内容** | AppsFlyerは、UnityとのAPI連携でコストデータを取得しています。このAPIが近日中に更新されます。 Unityのコストデータを継続して取得するには、連携の更新が必要です。 |
| --- | --- |
| **更新日** | 2024年8月6日 |
| **留意事項** | <ul><li>Unityが新しいコストAPI連携を導入します。</li><li>従来のコストAPI連携でデータを取得できるのは、廃止日である2024年10月1日までです。</li></ul> |
| **必要な対応** | 2024年10月1日以降もコストデータを取得するには、新しいUnityコストAPI連携の認証情報に更新する必要があります。<br /><br />必要な認証情報は以下のとおりです。<ul><li>Organization Core ID</li><li>Service Account Secret Key</li><li>Service Account Key ID</li></ul>以下の手順に従い、AppsFlyerのUnityコスト連携を更新してください。連携には、2つの手順があります。<ol><li>[新しいUnityの認証情報を取得](/docs/bulletin-unity-ads-cost-api-integration-update#get-unity-credentials)します。</li><li>[AppsFlyerに認証情報を入力し、UnityコストAPI連携を更新します。](/docs/bulletin-unity-ads-cost-api-integration-update#set-up-unity-cost-api-integration-in-appsflyer)</li></ol> |

<div id="unity-cost-api-integration-procedures" />

## UnityコストAPIの連携手順

UnityコストAPIの連携には、2つの手順があります。

1. 新しいUnityの認証情報を取得します。
2. AppsFlyerに認証情報を入力し、UnityコストAPI連携を更新します。

各手順を、以下のセクションで説明します。

<div id="get-unity-credentials" />

<Accordion title="Unityの認証情報の取得">

UnityコストAPI連携に必要な認証情報は以下のとおりです。

* Organization Core ID
* Service Account Secret Key
* Service Account Key ID

**注意**：シークレットキーとキーIDを取得するため、新しいUnityサービスアカウントを作成することをお勧めします。作成方法は、以下を参照してください。

**Unityサービスアカウントを作成し、コストAPI連携に必要な認証情報を取得するには、次の手順に従ってください**。

1. Unity Cloudアカウントにログインします。
2. 左側のメニューで、**Grow (Unity Ads User Acquisition)** > **Settings**に移動します。  
    <Image align="center" alt="" src="https://files.readme.io/2fcc359913c11a4bcce29e1aaf30cb84161a09e39b14cdcd4ad4f141debd1798-26134832885137.png" />
3. **Organization Core ID**を探し、コピーして保存します。  
   Organization Core IDの例：5773102414648
4. 左側のメニューで、**Grow (Unity Ads User Acquisition)** > **`{}` API Management<strong>に移動し、</strong>Stats API v2.0**セクションで**Service Accountをクリックします。**  
    <Image align="center" alt="" src="https://files.readme.io/36dd40e68eeeb6562c1e5a19f92873e8eb99b66f80c45db066e0ff54b66d0080-26369979011985.png" />
5. **+ New**をクリックし、新しいサービスアカウントを作成します。  
    <Image align="center" alt="" src="https://files.readme.io/3a53e932bf8d023e910b66f74ea6f630c8048787885d45ea4206b2f1f3d4f65e-26136910848785.png" />
6. **Keys**セクションで、**+ Add key**をクリックし、サービスアカウントのキーを作成します。  
    <Image align="center" alt="" src="https://files.readme.io/f528d44a9659372bfeeb8d13538f9caf0a7955f53194194543988af983f9c517-26136957380753.png" />
7. **Key ID**と**Secret key**をコピーして保存します。**注意**：シークレットキーを確認できるのは、この時点のみです。必ず保存してください。
   * サービスアカウントのシークレットキーの例：b0de73b1-b3ad-4175-bf9b-4913a0ff83ec
   * サービスアカウントのキーIDの例：a0X\_cqHiXH4ABPS1Qr9TCy6EJdvG8ql5  
      <Image align="center" alt="" src="https://files.readme.io/6de3cd868541ab5487370dbefc758a375c3395434e07361f74553a1b9a9c7d57-26136957383697.png" />
8. **Organization roles**セクションで、**+ Manage organization roles**をクリックします。  
    <Image align="center" alt="" src="https://files.readme.io/d368d6c611db2a8df76e341c7b6a692128b5ae37f51f6642fa7e60cd00f29689-26136910860689.png" />
9. **Edit roles in organization**で、**Growth**を**Advertise Stats API MMP Viewer**に設定します。  
    <Image align="center" alt="" src="https://files.readme.io/f1243cb65978d2f96d148ceb34b528ca005091c38dbed95368923047b3cfbfd1-26136957386513.png" />

</Accordion>

<div id="set-up-unity-cost-api-integration-in-appsflyer" />

<Accordion title="AppsFlyerのUnityコストAPI連携の更新">

**AppsFlyerでUnityコストAPIを更新するには、次の手順に従ってください**。

1. AppsFlyerのサイドメニューで、**連携** > **有効な連携**を選択し、**Unity**を選択します。
2. <strong>「連携を管理」</strong>をクリックします。
3. 連携済みパートナーの**コスト**タブを開きます。
4. **コストデータを取得**のトグルを有効にします。パートナーとの接続に必要な項目が表示されます。
5. Unityの認証情報を入力します。
6. <strong>「コストを保存」</strong>をクリックします。
7. <strong>「接続をテスト」</strong>をクリックします。  
   * APIが有効になります。 AppsFlyerは、1日6回、平均4時間に1回の頻度でパートナーからデータを取得します。

<Anchor target="_blank" href="/marketers/ja/docs/set-up-roi360-cost-api-to-measure-cost-data">コスト連携の接続について詳しく確認</Anchor>

</Accordion>

<div data-zendesk-anchors="unity-cost-api-integration-procedures=unity%E3%82%B3%E3%82%B9%E3%83%88api%E3%81%AE%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 h_01J11ZP5XG6VDSQKRWASAYK4QJ=unity%E3%82%B3%E3%82%B9%E3%83%88api%E3%81%AE%E9%80%A3%E6%90%BA%E6%89%8B%E9%A0%86 h_01J14M3C6WNXPJJQHVWVNFB4GS=get-unity-credentials h_01J11ZHPJDZDZ7S24ZQK58B2FN=set-up-unity-cost-api-integration-in-appsflyer" />
