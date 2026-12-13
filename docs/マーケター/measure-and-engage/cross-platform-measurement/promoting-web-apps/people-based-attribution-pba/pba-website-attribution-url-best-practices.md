---
title: PBAのWebサイトアトリビューションURLのベストプラクティス
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2022-05-23T05:29:27Z'
  edited_at: '2026-11-18T18:25:52Z'
  id: 6313062676497
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/6313062676497
---
> **概要：** Webサイト向けキャンペーンのアトリビューションで、可能な限り詳細なキャンペーン情報を取得するためのベストプラクティスです。

<div id="pba-website-attribution-urls" />

## PBAのWebサイトアトリビューションURL

Webサイトアトリビューションで、正確なアトリビューションと詳細なキャンペーンデータを取得するには、本記事の手順に従って、ユーザーをWebサイトに誘導するURL（リンク）にパラメータを設定してください。

<div id="url-parametersgroup-and-priority" />

### URLパラメータのグループと優先順位

AppsFlyerのWebサイトアトリビューションは、複数のキャンペーンパラメータグループに対応しています。各グループの優先順位は、以下のとおりです。

* ［最優先］PID
* Google、DoubleClick、Microsoftなどの特定チャネルのクリックID
* ［優先順位が最も低い］UTM

各ユーザーのアトリビューションは、<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules">PBAのメディアソースアトリビューションルール</Anchor>に従って判定されます。パラメータグループには、優先順位が設定されています。リンクに複数のパラメータグループが含まれる場合は、最も優先順位の高いグループを使ってアトリビューションを判定します。

<div id="supported-parameters" />

#### 対応するパラメータ

| 番号 | パラメータ | 用途 | パラメータグループ | ダッシュボードでの利用 | PBAローデータのフィールド |
| --- | --- | --- | --- | --- | --- |
| 1 | pid | メディアソース | PID | 可 | media\_source |
| 2 | c | キャンペーン名 | PID | 可 | campaign |
| 3 | af\_c\_id | キャンペーンID | PID | 可 | campaign\_id |
| 4 | af\_adset | 広告セット名 | PID | 可 | query\_paramsから抽出 |
| 5 | af\_adset\_id | 広告セットID | PID | 可 | query\_paramsから抽出 |
| 6 | af\_ad | 広告名 | PID | 可 | query\_paramsから抽出 |
| 7 | af\_ad\_id | 広告ID | PID | 可 | query\_paramsから抽出 |
| 8 | utm\_source | メディアソース | UTM | 可 | media\_source |
| 9 | utm\_medium | メディアタイプ | UTM | 可 | media\_type |
| 10 | utm\_campagin | キャンペーン | UTM | 可 | campaign |

<div id="url-parameter-best-practices" />

## URLパラメータのベストプラクティス

<div id="selecting-url-parameters" />

### URLパラメータの選択

各パラメータグループは、それぞれ独立して機能します。そのため、URLに複数のグループを含める場合は、グループごとに必要なパラメータを揃える必要があります。これにより、レポートで可能な限り詳細な情報を取得できます。

Meta adsを例に、複数のグループのパラメータを使用する方法を示します。

* **PIDグループ**：`www.website.com?pid=facebook_int&c={{campaign.name}}&af_c_id={{campaign.id}}&af_adset={{adset.name}}&af_adset_id={{adset.id}}&af_ad={{ad.name}}&af_ad_id={{ad.id}}`
* **UTMグループ**：`www.website.com?utm_source=facebook&utm_medium=paidsocial&utm_campaign={{campaign.name}}`
* 複数のグループを組み合わせたURLで、必要なパラメータの一部しか指定していないと、AppsFlyerで十分に詳細な情報を取得できない場合があります。たとえば、`www.website.com?utm_source=facebook&c={{campaign.name}}`を使用すると、以下のようになります。
  * PIDグループがないため、AppsFlyerはUTMグループを使用し、utm\_sourceからメディアソースを判定します。
  * ただし、*c=*はPIDグループのパラメータであり、pidが含まれていないため、キャンペーンを判定できません。
  * 別の目的でutm\_sourceが必要な場合は、解決策として以下の構成を検討してください：`www.website.com?pid=facebook_int&c={{campaign.name}}&utm_source=facebook`。この構成では、AppsFlyerはPIDグループを使ってメディアソースを識別します。 c=など、他のPIDパラメータも含められます。utm\_sourceは優先順位が低いため無視されます。

<div id="implement-dynamic-urls-using-ad-network-macros" />

### アドネットワークのマクロを使用した動的URLの実装

ネットワークのマクロ（ValueTrackパラメータとも呼ばれます）を使用すると、有料キャンペーン用のテンプレート作成やURLパラメータの設定にかかる時間を短縮できます。

URLのパラメータに値を入力するマクロは、ネットワークによって異なります。そのため、マクロを正しく使用するには、各アドネットワークのドキュメントを確認してください。たとえば、af\_c\_idでキャンペーンIDを渡す場合、URLごとに実際のキャンペーンIDを直接記述する代わりに、以下のマクロを使用できます。

* Google Adwords：`www.website.com?af_c_id={campaignid}`
* Meta ads：`www.website.com?af_c_id={{campaign.id}}`
* Pinterest ads：`www.website.com?af_c_id={campaignid}`
* Snapchat ads：`www.website.com?af_c_id={{campaign.id}}`
* Microsoft ads（Bing）：`www.website.com?af_c_id={campaignid}`

<div id="consistent-case-within-parameters" />

### パラメータの大文字・小文字の統一

パラメータの値は、大文字と小文字を区別します。たとえば、utm\_source=channel1とutm\_source=CHANNEL1は、異なるメディアソースとして扱われます。そのため、大文字と小文字の使い方を統一してください。

<div id="use-google-ads-integration-to-automate-granularity" />

### Google Ads連携による詳細情報の自動取得

Google Adsキャンペーンでは、PBAを<Anchor target="_blank" href="/marketers/ja/docs/integrating-google-ads-auto-tagging-gclid-campaign-data-into-pba">Google Ads</Anchor>アカウントと連携すると、キャンペーンの詳細情報を取得できます。 URLにPIDパラメータやUTMパラメータを含めなくても、キャンペーン階層のすべてのデータが反映されます。

<div id="common-url-parameter-mistakes-to-avoid" />

## URLパラメータでよくある誤り

<div id="question-marks" />

### 疑問符

* ランディングページのURLとパラメータの間には、疑問符を1つだけ使用してください。
* URL内の他の箇所に疑問符を使用しないでください。

例：`www.website.com?parameters`

**誤った**使用例： 

`www.website.com??parameters`

`www.website.com?parameter1?parameter2`

<div id="anchor-signs" />

### アンカー記号

URLにはアンカー記号（#）を使用しないでください。 URLにアンカー記号が含まれると、その後に続くパラメータが読み込まれず、Web SDKで収集できなくなる場合があります。

<div data-zendesk-anchors="pba-website-attribuiton-urls=pba%E3%81%AEweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3url h_01KQS4QK4Z70GC9VVFQCFHK4SQ=pba%E3%81%AEweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3url url-parameters%E2%80%94group-and-priority=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%A8%E5%84%AA%E5%85%88%E9%A0%86%E4%BD%8D h_01KQS4QK4Z3YTXHGQMYNZ36DZ1=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%97%E3%81%A8%E5%84%AA%E5%85%88%E9%A0%86%E4%BD%8D supported-parameters=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF h_01KQS4QK4Z1RVQKZX94MJJQSQW=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8B%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF url-parameter-best-practices=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9 h_01KQS4QK4Z3V5Y9RSM20VTESDP=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E3%83%99%E3%82%B9%E3%83%88%E3%83%97%E3%83%A9%E3%82%AF%E3%83%86%E3%82%A3%E3%82%B9 selecting-url-parameters=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E h_01KQS4QK4ZP6WCWEG4FH9R1N8Q=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E implement-dynamic-urls-using-ad-network-macros=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E5%8B%95%E7%9A%84url%E3%81%AE%E5%AE%9F%E8%A3%85 h_01KQS4QK50MTKRPPNYNWZKPMSD=%E3%82%A2%E3%83%89%E3%83%8D%E3%83%83%E3%83%88%E3%83%AF%E3%83%BC%E3%82%AF%E3%81%AE%E3%83%9E%E3%82%AF%E3%83%AD%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%97%E3%81%9F%E5%8B%95%E7%9A%84url%E3%81%AE%E5%AE%9F%E8%A3%85 consistent-case-within-parameters=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97%E3%81%AE%E7%B5%B1%E4%B8%80 h_01KQS4QK50K5Q5NV2VQTASHDGD=%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E5%A4%A7%E6%96%87%E5%AD%97%E5%B0%8F%E6%96%87%E5%AD%97%E3%81%AE%E7%B5%B1%E4%B8%80 use-google-ads-integration-to-automate-granularity=google-ads%E9%80%A3%E6%90%BA%E3%81%AB%E3%82%88%E3%82%8B%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%81%AE%E8%87%AA%E5%8B%95%E5%8F%96%E5%BE%97 h_01KQS4QK505R1Y4TED19FWCY6M=google-ads%E9%80%A3%E6%90%BA%E3%81%AB%E3%82%88%E3%82%8B%E8%A9%B3%E7%B4%B0%E6%83%85%E5%A0%B1%E3%81%AE%E8%87%AA%E5%8B%95%E5%8F%96%E5%BE%97 common-url-parameter-mistakes-to-avoid=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%A7%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%AA%A4%E3%82%8A h_01KQS4QK50XDC8216WBJJ6DJJ7=url%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%A7%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%AA%A4%E3%82%8A question-marks=%E7%96%91%E5%95%8F%E7%AC%A6 h_01KQS4QK50KAS1DVXASYB81PGJ=%E7%96%91%E5%95%8F%E7%AC%A6 anchor-signs=%E3%82%A2%E3%83%B3%E3%82%AB%E3%83%BC%E8%A8%98%E5%8F%B7 h_01KQS4QK507423MN3RWN94CWEY=%E3%82%A2%E3%83%B3%E3%82%AB%E3%83%BC%E8%A8%98%E5%8F%B7" />
