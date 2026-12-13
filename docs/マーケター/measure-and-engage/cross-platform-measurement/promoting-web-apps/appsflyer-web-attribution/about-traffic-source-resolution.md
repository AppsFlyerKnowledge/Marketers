---
title: 流入元の判定について
metadata:
  keywords:
    - Agencies
    - Web Attribution
    - Web Attribution SDK
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T13:46:22Z'
  edited_at: '2026-11-18T18:25:08Z'
  id: 43518064765201
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43518064765201
---
> **At a glance:** ランディングページの読み込み時に取得できるURLパラメータとリファラのデータを使用し、各Web訪問の最初のメディアソース、キャンペーン、チャネルを特定します。これにより、ユーザー獲得イベントを含むその後のWebイベントを正確にアトリビューションするために必要な、流入元の情報が得られます。

<div id="what-is-traffic-source-resolution" />

## 流入元の判定とは

Webアトリビューションでは、ランディングページの読み込み（**Web訪問**）が、ユーザーとWebサイトの最初のエンゲージメントとなります。 AppsFlyerは、その時点で取得できるURLパラメータやリファラのデータなどを基に、ユーザーのメディアソース、キャンペーン、チャネルを特定します。

この処理を**流入元の判定**と呼び、URLパラメータからメディアソースとキャンペーンの情報を特定・確定します。 AppsFlyerはこれらのパラメータを取得し、優先順位に従って、訪問時の最初の流入元情報を判定します。

流入元の判定は、**アトリビューション前の処理**です。ここで判定したパラメータは、その後の<Anchor target="_blank" href="/marketers/ja/docs/web-performance-measurement-overview#web-performance-measurementの処理の流れ">アトリビューション処理</Anchor>で上書きされる場合があります。

流入元の判定結果は、訪問時だけに使用されるものではありません。ユーザー獲得イベントを含む、その後のWebイベントのアトリビューションにも、ここで得られた流入元情報が使用されます。

正確なURLを作成するには、流入元の判定の仕組みを理解することが重要です。適切な構成のURLを作成する方法については、<Anchor target="_blank" href="/marketers/ja/docs/choose-attribution-parameters-for-landing-page-urls">ランディングページURLのアトリビューションパラメータの選択</Anchor>をご覧ください。

<div id="the-traffic-source-resolution-flow" />

## 流入元の判定の流れ

流入元の判定は、各Web訪問のアトリビューションに必要な情報を、複数のステップで順に組み立てる処理です。訪問自体の記録からレポート用のトラフィック分類まで、各ステップで異なる情報を追加します。この処理に使用するデータは、Web SDKまたはWeb S2Sで取得します。

処理は、次のステップで構成されています。

1. [訪問の記録](#ステップ1--訪問の記録)：ユーザーのWebサイトへのアクセスを検出し、流入元がまだ不明でも訪問イベントを記録します。これにより、アトリビューションのロジックを適用する前に、対象となるすべてのユーザーの訪問を計測します。
2. [メディアソースの判定](#ステップ2--メディアソースの判定)：URLパラメータとリファラのデータを分析し、訪問につながったプラットフォームやパートナーを特定するか、オーガニックの訪問と判定します。
3. [キャンペーンの判定](#ステップ3--キャンペーンの判定)：特定したメディアソースに関連する詳細なキャンペーン情報を判定し、パフォーマンスを詳しく分析できるようにします。
4. [チャネルの分類](#ステップ4--チャネルの分類)：判定したメディアソースを基に、各訪問を大分類のトラフィックチャネルに振り分け、レポートや分析で統一された分類を使用できるようにします。

<div id="step-1-visit-recording" />

## ステップ1 ｜ 訪問の記録

訪問の記録は、Web Performance Measurementの最初のステップです。メディアソースの判定やアトリビューションより前に行い、ユーザーの行動データを記録する前処理として機能します。

この処理は、2つの段階で行います。まず、**リファラ**（ユーザーがサイトにアクセスする前にいたドメイン）を分類します。次に、リファラの種類に応じて、セッションの状態とメディアソース情報の有無を確認し、訪問を記録するかどうかを判定します。

<div id="stage-1-referrer-classification" />

#### 第1段階 ｜ リファラの分類

AppsFlyerは、リファラを次の3種類に分類します。

* **外部の除外対象**（決済サービスや、除外対象に指定したドメインなど）
* **内部の除外対象**（自社のサブドメインやログインフローなど）
* **その他**（上記以外のすべてのリファラ）

<div id="stage-2-session-evaluation-and-visit-recording" />

#### 第2段階 ｜ セッションの評価と訪問の記録

AppsFlyerは、リファラの種類に応じてセッションの状態を確認し、訪問を記録するかどうかを判定します。

* **外部の除外対象：** 訪問は記録しません。
* **内部の除外対象：** 実際のユーザー獲得元ではないため、リファラに基づくアトリビューションは行いません。
  * アクティブなセッションがある場合は、訪問を記録しません。30分間アクティビティがないセッションは非アクティブとみなし、それ以外はアクティブとみなします。
  * アクティブなセッションがない場合は訪問を記録しますが、リファラは自サイトからの流入として扱い、無視します。 URLにアトリビューションパラメータ（UTM、PID、クリックIDなど）が含まれない限り、その訪問はオーガニックとして記録されます。
* **その他の場合：**
  * アクティブなセッションがない場合は、訪問を記録します。新しいセッションは、ほかの条件にかかわらず新しい訪問として扱います。
  * アクティブなセッションがあり、ダイレクト以外のメディアソース情報（UTM、PID、クリックIDなど）が含まれる場合は、訪問を記録します。この再訪問により、リターゲティングのコンバージョン（リエンゲージメント）が発生し、その後のイベントのアトリビューションに使用される場合があります。
  * アクティブなセッションがあり、メディアソース情報がない場合は、そのセッション内の新しい訪問を記録しません。

<Image align="center" alt="流入元の判定の流れ" src="https://files.readme.io/d5f807d5ced5ed9a90a41cda0f38fe7ffef0b81c321bae90ad410076b484c810-47195479783953.png" width="1494px" />

<div id="step-2-media-source-resolution" />

## ステップ2 ｜ メディアソースの判定

メディアソースの判定では、訪問を次のいずれかに分類します。

* **非オーガニック：** 特定のアトリビューション先が見つかった場合。
* **オーガニック：** アトリビューション先が見つからない場合（ユーザーがURLを直接入力した場合や、ブックマークを使用した場合など）。

AppsFlyerは、ランディングページURLのパスとクエリ文字列から抽出したパラメータを評価して、Web訪問の流入元を判定します。

最も詳細で柔軟な計測を行うには、`pid`や`af_campaign`などのAppsFlyer独自のパラメータを使用してください。 UTMタグやクリックIDなど、業界標準のパラメータにも対応しているため、既存の広告計測設定を変更せずに利用を開始できます。

AppsFlyerは、優先順位に従ってメディアソースを判定します。流入元を特定できた時点で、判定処理を終了します。メディアソースの判定は、次のステップで行います。

<Accordion title="1. ドメインの除外">

まず、訪問元のドメインが**除外リスト**に含まれているか確認します。対象のドメイン（自社の内部ドメインやPayPalなどの決済サービス）が除外されている場合、その訪問は自動的に無視されるか、**オーガニック**に分類されます。

AppsFlyerにWebアプリを追加する際の除外ドメインの指定方法については、<Anchor target="_blank" href="/marketers/ja/docs/configure-web-performance-measurement-settings#除外ドメイン">除外ドメイン</Anchor>をご覧ください。

</Accordion>

<Accordion title="2. AppsFlyer PID（パートナーID）">

ドメインが除外されていない場合は、URL内の`pid=`パラメータを確認します。

* パラメータがある場合は、その値をメディアソースとして使用します。
* <span id="social-media-partners"></span>次のソーシャルメディアパートナーでは、URLパラメータの値をそのまま表示する代わりに、専用の表示名を使用します。

| URLパラメータ（PID） | メディアソースの表示名 |
| --- | --- |
| `pid=iossearchads_int` | Apple Search Ads |
| `pid=facebook_int` | Facebook Ads |
| `pid=metaweb_int` | Facebook Ads |
| `pid=twitter_int` | Twitter |
| `pid=twitterweb_int` | Twitter |
| `pid=googleads_int` | googleadwords\_int |
| `pid=tiktokweb_int` | tiktokglobal\_int |
| `pid=snapweb_int` | snapchat\_int |

</Accordion>

<Accordion title="3. UTMパラメータ">

URL内にPIDがない場合は、`utm_source`と`utm_medium`パラメータを評価してメディアソースを特定します。この2つのフィールドの組み合わせにより、判定結果が決まります。

<div id="how-utm-logic-works" />

#### **UTMによる判定の仕組み**

* 通常は、`utm_source`の値を抽出し、そのままメディアソースとして使用します。
* `utm_medium`が`email`、`mail`、`e-mail`のいずれかの場合、メディアソースは自動的に`e-mail`と判定されます。
* `utm_medium`が指定され、その値がメールに該当しない場合は、次のマッピング表にある個別のマッピングルールと照合します。
* `utm_medium`が未指定の場合や、いずれの個別ルールにも一致しない場合は、`utm_source`をメディアソースとして使用します。

<div id="utm-mapping-rules" />

#### **UTMのマッピングルール**

| utm\_source | utm\_medium | メディアソース |
| --- | --- | --- |
| Google, googleads\_int | cpc / ppc / paidsearch / paid\_search / paid-search / search / paid | googleadwords\_int |
| Google | cpm / display / banner / video / listing | dv360\_int |
| dfa / dbm / dcm / doubleclick | cpm | dv360\_int |
| Facebook / FB / Meta, metaweb\_int, facebook\_int | cpc / ppc / cpm / cpa / paidsocial / paid-social / paid\_social / paid | Facebook Ads |
| Bing / microsoft / ms | cpc / ppc / paidsearch / paid\_search / paid-search / search / paid | bingsearch\_int |
| Yahoo / gemini | cpm / display / listing | yahoogemini\_int |
| twitter, twitter\_int, twitterweb\_int | cpc / ppc / paid / paidsocial / paid-social / paid\_social | Twitter |
| Snapchat / snap, snapweb\_int | swipe / cpc / ppc / paid / paidsocial / paid-social / paid\_social | snapchat\_int |
| pinterest | cpc / ppc / paid / paidsocial / paid-social / paid\_social | pinterest\_int |
| tiktok, tiktokweb\_int | cpc / ppc / paid / paidsocial / paid-social / paid\_social | tiktokglobal\_int |
| iossearchads\_int | 任意の値 / 未指定 | Apple Search Ads |
| chatgpt.com | 有料：cpc / ppc / cpm / paid / paid\_search / paidsearch / display / banner / video | openai\_int |
| chatgpt.com | 上記以外* | chatgpt\_organic\_aeo（チャネル：aeo） |
| perplexity | 任意の値 / 未指定 | perplexity\_organic\_aeo（チャネル：aeo） |

*\*クリックID*`oppref`*がある場合は、この行をスキップし、代わりに*`oppref`*を使用して訪問の流入元を判定します（「クリックID」を参照）。*

</Accordion>

<Accordion title="4. クリックID">

URL内にPIDもUTMパラメータもない場合は、**クリックID**を使用してメディアソースの特定を試みます。クリックIDは、特定のアドネットワークがURLに自動的に追加する固有の識別子です。

AppsFlyerは、次のクリックIDのマッピングを使用して訪問のアトリビューションを行います。

| クリックIDのパラメータ | 判定されたメディアソース |
| --- | --- |
| `gclid`、`wbraid`、または`gbraid` | googleadwords\_int |
| `msclkid` | bingsearch\_int |
| `twclid` | Twitter |
| `vmcid` | yahoogemini\_int |
| `sccid` | snapchat\_int |
| `li_fat_id` | linkedin\_int |
| `ttclid` | tiktokglobal\_int |
| `tbclid` | taboola\_int |
| `ob_click_id` | outbrain\_int |
| `dicbo` | outbrain\_int |
| `yclid` | yandex\_int |
| `rdt_cid` | reddit\_int |
| `epik` | pinterest\_int |
| `oppref` | openai\_int |

> 📘 **Note**
>
> * MetaはFacebookの有料・オーガニックの両方のクリックにfbclidを追加するため、AppsFlyerは流入元の判定にfbclidを使用しません。 Metaの成果として計測するには、pid=facebook\_intを含めるか、utm\_sourceに該当するMetaの流入元の値を設定してください。
> * dclidパラメータは、メディアソースの判定には使用しません。 dclidはCampaign Manager 360（CM360）の識別子です。CM360を使用している場合、fbclid（Facebook）やttclid（TikTok）など、ほかのクリックIDとともに含まれることがあります。 dclidのみを使用すると、流入元が誤って判定される可能性があります。

</Accordion>

<Accordion title="5. HTTPリファラ">

URL内にクエリパラメータ（PID、UTM、クリックID）がない場合は、`http_referrer`を使用して流入元を特定します。内部の解析処理でドメインのホスト部分を抽出し、メディアソースにマッピングします。

<div id="the-parsing-mechanism" />

#### **解析の仕組み**

流入元を特定するため、次の処理でリファラ文字列を整理します。

1. URLから**ホスト部分**のみを抽出
2. **ドメインの末尾**を削除（`.com`、`.org`などのトップレベルドメインや、`.co.uk`など）
3. **ドメインの先頭部分**を削除（`www.`、`m.`、`l.`、`lm.`など)

*例：リファラが*`www.mywebsite.com?param=example`*の場合、メディアソースは*`mywebsite`*と判定されます。*

<div id="referrer-mapping-rules" />

#### **リファラのマッピングルール**

| ドメインのホスト部分に含まれる文字列 | 判定されたメディアソース |
| --- | --- |
| `mail.` または`outlook.` | Email |
| `t.co` | twitter |
| `googleads.g.doubleclick.net` | googleadwords\_int |
| `tpc.googlesyndication.com` | dv360\_int |

<div id="search-engine-mapping" />

#### **検索エンジンのマッピング**

| ドメインのホスト部分に含まれる文字列 | 判定されたメディアソース |
| --- | --- |
| `google.` | google\_organic\_seo |
| `search.yahoo` | yahoo\_organic\_seo |
| `bing.com` | bing\_organic\_seo |
| `ask.com`, `de.ask.com`, `uk.ask.com` | ask\_organic\_seo |
| `duckduckgo.com` | duckduckgo\_organic\_seo |
| `yandex.com`, `yandex.ru` | yandex\_organic\_seo |
| `search.naver.com` | naver\_organic\_seo |
| `daum.net` | daum\_organic\_seo |
| `baidu.com` | baidu\_organic\_seo |
| `ecosia.org/search` | ecosia\_organic\_seo |
| `coccoc.com/search` | coccoc\_organic\_seo |
| `sogou.com` | sogou\_organic\_seo |
| `yahoo.co.jp` | yahoojapan\_organic\_seo |

この表のすべての行は、チャネル`seo`に分類されます。

<div id="ai-answer-engine-referrer-mapping" />

#### **AI回答エンジンのリファラのマッピング**

| ドメインのホスト部分に含まれる文字列 | メディアソース | チャネル |
| --- | --- | --- |
| `chatgpt.com`, `chat.openai.com` | chatgpt\_organic\_aeo | aeo |
| `perplexity.ai` | perplexity\_organic\_aeo | aeo |
| `gemini.google.com` | gemini\_organic\_aeo | aeo |
| `claude.ai` | claude\_organic\_aeo | aeo |
| `deepseek.com` | deepseek\_organic\_aeo | aeo |
| `manus.im` | manus\_organic\_aeo | aeo |
| `grok.com` | grok\_organic\_aeo | aeo |
| `copilot.microsoft.com` | copilot\_organic\_aeo | aeo |

<div id="android-app-referrers" />

#### **Androidアプリのリファラ**

Androidアプリからの訪問では、リファラのホスト部分を次のようにマッピングします。

| アプリのリファラ文字列 | 判定されたメディアソース |
| --- | --- |
| `com.google.android.googlequicksearchbox` | Google Search |
| `com.google.android.gm` | Email |
| `com.linkedin.android` | linkedin |
| `com.twitter.android` | twitter |
| `org.telegram.messenger` | telegram |

</Accordion>

<div id="step-3-campaign-resolution" />

## ステップ3 ｜ キャンペーンの判定

ステップ2でメディアソースを確定した後、具体的なキャンペーン情報の特定を試みます。

次のURLパラメータから、優先順位に従ってキャンペーン情報を取得します。

| URLパラメータ | マッピング先 | 優先順位 |
| --- | --- | --- |
| `c`、`af_campaign`、`utm_campaign` | キャンペーン名 | <ol><li>`c`</li><li>`af_campaign`</li><li>`utm_campaign`</li></ol> |
| `af_c_id`、`af_campaign_id` | キャンペーンID | <ol><li>`af_c_id`</li><li>`af_campaign_id`</li></ol> |
| `af_adset` | 広告セット名 | — |
| `af_adset_id` | 広告セットID | — |
| `af_ad` | 広告名 | — |
| `af_ad_id` | 広告ID | — |
| `af_keywords` | キーワード | — |

<div id="step-4-channel-classification" />

## ステップ4 ｜ チャネルの分類

メディアソースの特定に加え、AppsFlyerは各訪問をチャネルに分類します。この分類により、ローデータレポートと管理画面で、トラフィックの種類を大分類で確認できます。

<div id="overriding-the-channel-with-af_channel" />

### af\_channelによるチャネルの上書き

独自のチャネル値を設定するには、ランディングページURLに`af_channel`パラメータを追加します。たとえば、`af_channel=ig`を指定するとチャネルが`ig`となり、広告の掲載位置など、標準の分類では把握できない単位でトラフィックを分析できます。

`af_channel`が判定されるのは、その訪問のメディアソースも特定された場合のみです。オーガニックの訪問（メディアソースが特定されない訪問）は、`af_channel`の有無にかかわらず、常に`Direct`に分類されます。

<div id="default-channel-classification" />

### デフォルトのチャネル分類

`af_channel`がない場合、または訪問が上記の条件を満たさない場合は、特定したメディアソースを基に、次のように自動分類します。

* **Direct（ダイレクト）：** ユーザーがURLを直接入力した場合や、ブックマークを使用した場合。アトリビューション先は特定されません。
* **Social Media（ソーシャルメディア）：** ソーシャルプラットフォームからの流入。
* **Email（メール）：** メールキャンペーンやメールサービスからの流入。
* **Ad（広告）：** 有料広告による流入。
* **Referral（参照元）：** リファラから特定した、ほかのWebサイトからの流入。
* **Other（その他）：** 上記のいずれにも該当しない流入。
* **seo：** 検索エンジンからの自然流入。
* **aeo：** AI回答エンジンからの流入。

**注意：** すべての訪問にチャネルが割り当てられます。 `af_channel`で上書きしない限り、特定したメディアソースとアトリビューション方式に基づいて、自動的に一意の分類が決まります。

<div data-zendesk-anchors="what-is-traffic-source-resolution=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A%E3%81%A8%E3%81%AF h_01KGMEER6DX8W3ECBEBYP4DQV1=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A%E3%81%A8%E3%81%AF the-traffic-source-resolution-flow=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A%E3%81%AE%E6%B5%81%E3%82%8C h_01KGMEER6DA4HMSZ3TVEAG84WZ=%E6%B5%81%E5%85%A5%E5%85%83%E3%81%AE%E5%88%A4%E5%AE%9A%E3%81%AE%E6%B5%81%E3%82%8C step-1-visit-recording=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971--%E8%A8%AA%E5%95%8F%E3%81%AE%E8%A8%98%E9%8C%B2 h_01KGMEER6DV02F44C5ZPSBEQEX=%E3%82%B9%E3%83%86%E3%83%83%E3%83%971--%E8%A8%AA%E5%95%8F%E3%81%AE%E8%A8%98%E9%8C%B2 stage-1-referrer-classification=%E7%AC%AC1%E6%AE%B5%E9%9A%8E--%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E5%88%86%E9%A1%9E h_01KSSEM5P8RX29CD6C6ZD2DVAT=%E7%AC%AC1%E6%AE%B5%E9%9A%8E--%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E5%88%86%E9%A1%9E stage-2-session-evaluation-and-visit-recording=%E7%AC%AC2%E6%AE%B5%E9%9A%8E--%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A9%95%E4%BE%A1%E3%81%A8%E8%A8%AA%E5%95%8F%E3%81%AE%E8%A8%98%E9%8C%B2 h_01KSSEM5P8KBYDBCB7PAPGPX5M=%E7%AC%AC2%E6%AE%B5%E9%9A%8E--%E3%82%BB%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A9%95%E4%BE%A1%E3%81%A8%E8%A8%AA%E5%95%8F%E3%81%AE%E8%A8%98%E9%8C%B2 step-2-media-source-resolution=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972--%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E5%88%A4%E5%AE%9A h_01KGMEER6D082QTZGZYEXT6726=%E3%82%B9%E3%83%86%E3%83%83%E3%83%972--%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E5%88%A4%E5%AE%9A how-utm-logic-works=utm%E3%81%AB%E3%82%88%E3%82%8B%E5%88%A4%E5%AE%9A%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KGMF0E1XBSJCVDWGC4R8XMPX=utm%E3%81%AB%E3%82%88%E3%82%8B%E5%88%A4%E5%AE%9A%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF utm-mapping-rules=utm%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB h_01KGMF0JSBZ3WYM65R55BCDAMN=utm%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB the-parsing-mechanism=%E8%A7%A3%E6%9E%90%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KGMEZA9ETGK6Z89GM111E64Z=%E8%A7%A3%E6%9E%90%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF referrer-mapping-rules=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB h_01KGMEZESC451HVJT139BSXEA5=%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB search-engine-mapping=%E6%A4%9C%E7%B4%A2%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01KGMEZKCTASMNXZG13VTVECVH=%E6%A4%9C%E7%B4%A2%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 ai-answer-engine-referrer-mapping=ai%E5%9B%9E%E7%AD%94%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 h_01M2G7SJBDHFPEZ0WREHHD2YQF=ai%E5%9B%9E%E7%AD%94%E3%82%A8%E3%83%B3%E3%82%B8%E3%83%B3%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0 android-app-referrers=android%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9 h_01KGMEZQYCDS23MVW3MQH9Q5JQ=android%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%AA%E3%83%95%E3%82%A1%E3%83%A9 step-3-campaign-resolution=%E3%82%B9%E3%83%86%E3%83%83%E3%83%973--%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E5%AE%9A h_01KGMEER6ES1AYT24MC4HZCX9X=%E3%82%B9%E3%83%86%E3%83%83%E3%83%973--%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E3%81%AE%E5%88%A4%E5%AE%9A step-4-channel-classification=%E3%82%B9%E3%83%86%E3%83%83%E3%83%974--%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E3%81%AE%E5%88%86%E9%A1%9E h_01KGMEER6ETWGFFM3E17KHMDAF=%E3%82%B9%E3%83%86%E3%83%83%E3%83%974--%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E3%81%AE%E5%88%86%E9%A1%9E h_01_overriding-the-channel-with-af-channel=af_channel%E3%81%AB%E3%82%88%E3%82%8B%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E3%81%AE%E4%B8%8A%E6%9B%B8%E3%81%8D overriding-the-channel-with-af_channel=af_channel%E3%81%AB%E3%82%88%E3%82%8B%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E3%81%AE%E4%B8%8A%E6%9B%B8%E3%81%8D h_01_default-channel-classification=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E5%88%86%E9%A1%9E default-channel-classification=%E3%83%87%E3%83%95%E3%82%A9%E3%83%AB%E3%83%88%E3%81%AE%E3%83%81%E3%83%A3%E3%83%8D%E3%83%AB%E5%88%86%E9%A1%9E" />
