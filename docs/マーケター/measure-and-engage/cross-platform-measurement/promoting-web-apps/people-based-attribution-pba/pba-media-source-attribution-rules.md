---
title: PBAのメディアソースアトリビューションルール
metadata:
  keywords:
    - media source
    - People Based Attribution
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2019-09-03T07:30:08Z'
  edited_at: '2026-11-18T18:25:42Z'
  id: 360002386997
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360002386997
---
> **概要：** Webサイトへの有効な流入につながるマーケティング施策の効果を計測します。訪問やコンバージョンイベントにつながったメディアソース、メディアタイプ、メディアチャネルを把握できます。広告単位の指標も利用できます。

<Image align="center" alt="Touchpoints_us-en.png" src="https://files.readme.io/45c45c9a1b108ea31e450df4c2aaab20482c9829726d9860e55e2c9ca32c401a-360008629017.png" />

<div id="website-visits-and-web-events" />

## Webサイトへの訪問とWebイベント

* **訪問の判定：** PBAは、[訪問判定ルール](/docs/pba-media-source-attribution-rules#visit-recognition-rules)に従って訪問を記録します。
* **訪問のアトリビューション**
  * Webサイトにユーザーを誘導したメディアソースを判定するため、PBAはURLのクエリパラメータと、Web SDKが収集したHTTPドキュメントリファラを分析します。
  * 収集したデータに本記事で説明するルールを適用し、メディアソースを判定します。メディアタイプとメディアチャネルも同様に判定します。
  * 訪問は<Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports">PBAローデータ</Anchor>に記録されます。
* **キャンペーン**情報は、以下から抽出します。
  * メディアソースに応じたクエリパラメータ
  * <Anchor target="_blank" href="/marketers/ja/docs/integrating-google-ads-auto-tagging-gclid-campaign-data-into-pba">Google Ads連携</Anchor>によるGclid（利用可能な場合）
* **Webイベント**
  * Webイベントは、訪問者がWebサイト上で商品を検索したり、選択したり、購入したりすると発生します。
  * イベントのアトリビューション先は、30日間のルックバック期間内に発生した、直接流入を除く直近のWeb訪問です。
  * イベントは以下の種類に分類されます。  
    * **コンバージョンイベント**：マーケターが指定する重要なイベントです。たとえば、購入や会員登録などです。
    * **標準イベント**：それ以外のイベントです。
  * 詳細は、<Anchor target="_blank" href="/marketers/ja/docs/pba-website-attribution-url-best-practices">PBAのWebサイトアトリビューションURLのベストプラクティス</Anchor>を参照してください。

PBAダッシュボードとローデータレポートでは、アトリビューションで判定されたメディアソース、メディアタイプ、メディアチャネル、キャンペーンを利用します。

<Image align="center" alt="MediaSource_us-en.png" src="https://files.readme.io/bcb3e471753809b0fdf1a0e1dc9783002004b1988f4701ab30524c1eb7b9fbfc-360008629057.png" />

以下の表は、メディアソースの判定結果と、対応するメディアタイプ、メディアチャネルの例です。

| メディアソース | メディアタイプ | メディアチャネル |
| --- | --- | --- |
| 直接流入（Direct） | アーンドメディア（Earned） | 直接流入（Direct） |
| <ul><li>Social Facebook</li><li>Social X（旧Twitter）</li></ul> | オウンドメディア（Owned） | ソーシャルメディア |
| <ul><li>Meta ads</li><li>X Ads</li></ul> | ペイドメディア（Paid） | ソーシャルメディア |
| Google検索 | アーンドメディア（Earned） | 自然検索 |
| メール | オウンドメディア（Owned） | メール |
| googleadwords\_int | ペイドメディア（Paid） | 広告 |
| usatoday.com | アーンドメディア（Earned） | 参照サイト |

<div id="determining-the-media-source" />

## メディアソースの判定

PBAは、メディアソース、メディアタイプ、メディアチャネルを順に判定します。まず、適用するメディアソースルールとメディアソースを決定します。その後、メディアタイプとメディアチャネルを判定します。

<div id="media-source-rules" />

<Accordion title="メディアソースルール">

以下の表は、メディアソースルールを優先順位の高い順に示しています。

<Table>
  <thead>
    <tr>
      <th>
        メディアソースルール
      </th>
      <th>
        メディアソースの判定方法
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        自社サイトへのアトリビューションの防止
      </td>
      <td>
        Webサイト自体や関連ドメインにイベントがアトリビューションされるのを防ぐため、<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#domain-exclusion">ドメインの除外設定</Anchor>リストを使用します。リストは以下で構成されます。

        * プライマリドメイン：ブランドバンドルに含まれるWebアプリのURLから決定します。
        * 内部ドメイン：ブランドに属するドメインです。
        * 外部ドメイン：ユーザーが指定した決済ゲートウェイや決済処理サイトに加え、AppsFlyerが指定したPayPalやStripeなどのドメインが自動的に除外されます。
      </td>
    </tr>
    <tr>
      <td>
        pid
      </td>
      <td>
        URL内のpidの値をメディアソースとします。一部のSRNでは、表記の統一とわかりやすさのため、pidをSRNのサービス名に置き換えます。たとえば、pid=facebook\_intはFacebook Ads、twitter\_intはTwitterと判定されます。
      </td>
    </tr>
    <tr>
      <td>
        クリックID
      </td>
      <td>
        Googleなどの主要アドネットワークは、クリックIDを使ってキャンペーンの自動タグ設定を行います。クリックIDによる判定は以下のとおりです。

        * **gclid：** <Anchor target="_blank" href="https://support.google.com/searchads/answer/7342044?hl=en">GoogleクリックID</Anchor>の場合、*googleadwords\_int*と判定します。注意： *GCLIDを使用するこの仕組みはGoogleの公式サポート対象ではなく、将来廃止される可能性があります。*
        * **dclid**：DoubleClickクリックIDの場合、*doubleclick\_int*と判定します。
        * **msclkid：** <Anchor target="_blank" href="http://help.ads.microsoft.com/apex/index/3/en/60000">BingクリックID</Anchor>の場合、*bingsearch\_int*と判定します。
      </td>
    </tr>
    <tr>
      <td>
        UTMパラメータ
      </td>
      <td>
        **UTMカスタムルール**

        | utm\_source | utm\_medium | メディアソース |
        | --- | --- | --- |
        | * | * email, mail, e-mail<br />* 注意： utm\_mediumにこれらの値のいずれかが含まれている場合、utm\_sourceは無視されます。 | メール |
        | google | cpc/ppc/paidsearch/search | googleadwords\_int |
        | google | cpm/display/banner/video/listing | doubleclick\_int |
        | dfa / dbm | cpm | doubleclick\_int |
        | facebook | cpc/ppc/cpm/cpa/paidsocial/paid-social | Facebook Ads |
        | bing | cpc | bingsearch\_int |
        | yahoo / gemini | cpc/display/listing | yahoogemini\_int |
        | twitter | cpc | X Ads |
        | snapchat | swipe | snapchat\_int |
        | pinterest | cpc | pinterest\_int |

        カスタムルールに一致しない場合、utm\_sourceパラメータの値をメディアソースとします。

        <Anchor target="_blank" href="https://en.wikipedia.org/wiki/UTM_parameters">UTMパラメータの詳細</Anchor>
      </td>
    </tr>
    <tr>
      <td>
        リファラ
      </td>
      <td>
        リファラとは、ユーザーをWebサイトへ誘導したHTTPの参照元です。リファラのドメイン名をメディアソースとします。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="media-source-type" />

<Accordion title="メディアソースのタイプ">

Webのメディアソースは、一般に以下の3種類に分類されます。

* **ペイドメディア（Paid）：** ディスプレイバナー、動画、検索広告などの広告キャンペーンです。
* **オウンドメディア（Owned）：** メールキャンペーン、ソーシャルメディアへの投稿、ブログなど、自社メディアで行うマーケティング施策です。
* **アーンドメディア（Earned）：** 検索エンジンからの自然流入、参照サイト経由の流入、直接流入などです。

メディアタイプは、適用したメディアソースルールと、メディアソースやその他のパラメータを組み合わせて判定します。

<table><thead><tr><th>適用するメディアソースルール</th><th>メディアソース</th><th>メディアタイプ</th></tr></thead><tbody><tr><td colspan="1" rowspan="2"><div>pid</div></td><td><p>pidルールで判定されたメディアソースが以下のいずれかの場合： </p><ul><li>Social Facebook</li><li>Social X（旧Twitter）</li><li>SMS</li><li>ブログ</li><li>メール</li></ul></td><td>オウンドメディア（Owned）</td></tr><tr><td>それ以外のメディアソース</td><td>ペイドメディア（Paid）</td></tr><tr><td>クリックID</td><td><p><span>以下のクリックIDから判定する場合：</span></p><ul><li>gclid</li><li>dclid</li><li>msclkid</li></ul></td><td>ペイドメディア（Paid）</td></tr><tr><td colspan="1" rowspan="2"><div>UTM</div></td><td>UTMカスタムルールでメディアソースを判定した場合</td><td>ペイドメディア（Paid）</td></tr><tr><td>それ以外のメディアソース</td><td>オウンドメディア（Owned）</td></tr><tr><td rowspan="2">リファラ</td><td><p><span>リファラのドメインの値が以下のいずれかの場合：</span></p><ul><li>googleads.g.doubleclick.net </li><li>tpc.googlesyndication.com</li></ul></td><td><p>ペイドメディア（Paid）</p></td></tr><tr><td><span>それ以外のメディアソース </span></td><td><p>アーンドメディア（Earned）</p></td></tr></tbody></table>

</Accordion>

<div id="media-source-channel" />

<Accordion title="メディアソースのチャネル">

メディアチャネルは、以下のルールに従って判定します。

<table><thead><tr><th>優先順位</th><th>メディアチャネルルール</th><th>値</th><th>メディアチャネル</th></tr></thead><tbody><tr><td rowspan="4">最優先</td><td rowspan="4">メディアソースが右記の値のいずれかに該当</td><td>直接流入（Direct）</td><td>直接流入（Direct）</td></tr><tr><td><ul><li>Google Search</li><li>Yahoo Search</li><li>Bing Search</li></ul></td><td>自然検索</td></tr><tr><td><ul><li>facebook</li><li>twitter</li><li>snapchat</li><li>pinterest</li><li>linkedin</li><li>whatsapp</li></ul></td><td>ソーシャルメディア</td></tr><tr><td>メール</td><td>メール</td></tr><tr><td> </td><td>メディアタイプがPaid</td><td> </td><td><div>広告</div></td></tr><tr><td> </td><td>リファラからメディアソースを判定</td><td> </td><td>参照サイト</td></tr><tr><td>優先順位が最も低い</td><td>上記の条件にいずれも一致しない</td><td> </td><td>その他</td></tr></tbody></table>

</Accordion>

<div id="determine-the-campaign" />

<Accordion title="キャンペーンの判定">

* キャンペーンは以下を使用して判定します。 
  * メディアソースのURLパラメータに応じた、キャンペーンのURLパラメータ。
  * GclidクリックIDと<Anchor target="_blank" href="/marketers/ja/docs/integrating-google-ads-auto-tagging-gclid-campaign-data-into-pba">Google Ads</Anchor>連携。
* URLに該当するキャンペーンパラメータがない場合、キャンペーンは判定されません。

| 使用するメディアソースパラメータ | 使用するキャンペーンパラメータ |
| --- | --- |
| pid | URLに含まれるAppsFlyerのメディアソースパラメータを使用して、ローデータとWebサイトアトリビューションダッシュボードに情報を反映します。利用できるパラメータ：af\_c\_id、af\_adset、af\_adset\_id、af\_ad\_id |
| クリックID：gclid | APIを通じてGoogle Adsから取得 |
| utm\_source | utm\_campaign |

</Accordion>

<div id="additional-attribution-rules" />

## その他のアトリビューションルール

<div id="visit-recognition-rules" />

<Accordion title="訪問判定ルール">

Webサイトへの訪問は、現在のセッションの状態を考慮し、以下のルールに従って記録します。最後の操作から30分が経過していないセッションを、アクティブなセッションとします。

* ユーザーが<Anchor target="_blank" href="/marketers/ja/docs/pba-brand-bundles-and-settings#domain-exclusion">除外対象の外部ドメイン</Anchor>から訪問した場合、訪問は記録しません。
* アクティブなセッションがある場合：ページ読み込み時にメディアソースが含まれていれば、訪問を記録します。
* アクティブなセッションがない場合：訪問を記録します。
* 訪問として記録するために必要な最低滞在時間はありません。

**PBAの訪問記録ルール**

<Image align="center" alt="PBA_-_PBA-vist.png" src="https://files.readme.io/651c3ee4d39832297b7d6dc871aa281f1fa3219264ba264851ad0cc643b8baee-360015532817.png" />

</Accordion>

<div id="data-finalization" />

<Accordion title="データの確定">

* データの確定について：
  * Web経由のインストールとWebサイトアトリビューションでは、PBAがコンバージョン後の最初の7日間に、関連するイベントを追加で特定します。その結果、コンバージョンにつながった最終的なメディアソースの判定が変わる場合があります。
  * 関連するローデータレポートの*final\_data*フィールドは、最初の7日間はfalseになります。

</Accordion>

<div data-zendesk-anchors="website-visits-and-web-events=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AE%E8%A8%AA%E5%95%8F%E3%81%A8web%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 h_01H936NV7VP8CTE9BZP6D5E7NK=web%E3%82%B5%E3%82%A4%E3%83%88%E3%81%B8%E3%81%AE%E8%A8%AA%E5%95%8F%E3%81%A8web%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88 determining-the-media-source=%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E5%88%A4%E5%AE%9A h_01H936NV7VZHWBDPHFJRFFCPSW=%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%AE%E5%88%A4%E5%AE%9A h_01H936NV7V6GMWSCHNDMJ205JS=media-source-rules h_01H936NV7W9ZFMET29GY6JTBGN=media-source-type h_01H936NV7W61DB43D3E1MNEJHN=media-source-channel h_01H936NV7WZYE3EKYZ9PX9ZJXW=determine-the-campaign additional-attribution-rules=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AB%E3%83%BC%E3%83%AB h_01H936NV7WA9WZM4RTQZHD22VV=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%AB%E3%83%BC%E3%83%AB h_01H936NV7W323HQMG5E6SQFQEN=visit-recognition-rules h_01H936NV7WSB2FMRBPDN936TWM=data-finalization" />
