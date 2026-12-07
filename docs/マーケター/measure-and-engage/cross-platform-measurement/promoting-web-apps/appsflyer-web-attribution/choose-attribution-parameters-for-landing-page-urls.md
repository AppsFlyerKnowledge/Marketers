---
title: ランディングページURLのアトリビューションパラメータの選択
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
  created_at: '2026-02-04T16:46:08Z'
  edited_at: '2026-11-18T18:25:11Z'
  id: 43525434385809
  locale: ja
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ja/articles/43525434385809
---
> **概要：** Webサイトのランディングページへのリンクに、一貫性のある必要なURLパラメータを漏れなく一貫したルールで設定することで、Web Performance Measurementの正確なアトリビューションを維持しながら、キャンペーンをより詳細に計測できます。

<div id="about-url-attribution-parameter-classes" />

## URLのアトリビューションパラメータの種類

AppsFlyerは、ランディングページURL（ユーザーがクリックするリンク）からキャンペーンパラメータを読み取り、セッションとイベントを適切な**メディアソース**、**キャンペーン**に紐付けます。情報がある場合は、**広告セット**や**広告**など、さらに詳細な階層まで計測します。

URLに含めるパラメータによって、キャンペーンの計測結果が決まります。同じランディングページでも、含めるパラメータによって計測結果が大きく異なる場合があります。

URLパラメータは、PID系とUTM系の2種類に分かれます。

* PID系には、AppsFlyerのURLパラメータが含まれます。
* UTM系には、標準的なUTMパラメータが含まれます。

Web Performance MeasurementがURLパラメータを処理する仕組みについては、<Anchor target="_blank" href="/marketers/ja/docs/about-traffic-source-resolution">流入元の判定について</Anchor>をご覧ください。

<div id="supported-pid-and-utm-parameters" />

### 対応するPID系・UTM系パラメータ

Web Performance Measurementは、次のパラメータに対応しています。

| # | パラメータ | 用途 | パラメータの種類 | 管理画面での表示 | ローデータの項目名 |
| --- | --- | --- | --- | --- | --- |
| 1 | `pid` | メディアソース | PID | はい | `media_source` |
| 2 | `c` | キャンペーン名 | PID | はい | `campaign_name` |
| 3 | `af_c_id` | キャンペーンID | PID | はい | `campaign_id` |
| 4 | `af_adset` | 広告セット名 | PID | はい | `adset_name` |
| 5 | `af_adset_id` | 広告セットID | PID | はい | `adset_id` |
| 6 | `af_ad` | 広告名 | PID | はい | `ad_name` |
| 7 | `af_ad_id` | 広告ID | PID | はい | `ad_id` |
| 8 | `utm_source` | メディアソース | UTM | はい | `media_source` |
| 9 | `utm_medium` | メディアタイプ | UTM | いいえ | `media_type` |
| 10 | `utm_campaign` | キャンペーン名 | UTM | はい | `campaign_name` |

<div id="choose-the-right-attribution-parameters" />

## 適切なアトリビューションパラメータの選択

AppsFlyerは、レポートの項目（メディアソースやキャンペーンなど）ごとに、定められた優先順位に従ってURLパラメータを個別に評価します。同じURLに**PID系**（AppsFlyer独自）と**UTM系**（マーケティングの標準）の両方を含めることで、AppsFlyerのアトリビューションとGoogle Analyticsなどのほかのツールを併用できます。

Web Performance Measurementは、各項目の優先順位を個別に確認します。対象の項目に優先度の高いPID系パラメータがない場合は、対応するUTM系パラメータを代わりに使用して、記録する値を決定します。

<div id="scenario-a-url-with-pid-class-only-appsflyer-reporting" />

<Accordion title="ケースA ｜ PID系のみを含むURL（AppsFlyerでのレポート）">

AppsFlyerでのレポート作成を主な目的とする場合は、PID系を使用します。

<div id="example" />

#### 例

```http
www.website.com?pid=facebook_int&c={{campaign.name}}&af_c_id={{campaign.id}}
```

**結果**：AppsFlyerは`pid`からメディアソースを、`c`からキャンペーンを特定します。

</Accordion>

<div id="scenario-b-url-with-utm-class-only-fallback" />

<Accordion title="ケースB ｜ UTM系のみを含むURL（代替として使用）">

`pid`がない場合は、UTM系を代わりに使用します。

<div id="example-1" />

#### 例

```http
 www.website.com?utm_source=facebook&utm_medium=paidsocial&utm_campaign={{campaign.name}}
```

**結果**：AppsFlyerは`utm_source`からメディアソースを、`utm_campaign`からキャンペーンを特定します。

</Accordion>

<div id="scenario-c-url-with-both-pid-and-utm-classes" />

<Accordion title="ケースC ｜ PID系とUTM系の両方を含むURL">

AppsFlyerでは、同じURLにPID系とUTM系など、異なる種類のパラメータを含められます。 Google Analyticsや社内の計測システムなど、ほかの分析ツールとAppsFlyerのアトリビューションを併用する場合に役立ちます。

AppsFlyerは、メディアソースやキャンペーンなどのアトリビューション項目を個別に処理します。項目ごとに優先順位に従って評価し、記録する値を決定します。通常、対象の項目では**PID系**が**UTM系**より優先されます。

<div id="example-1-overlapping-parameters" />

#### 例1 ｜ パラメータが重複する場合

```http
www.website.com?pid=facebook_ads&c=summer_sale&utm_source=facebook&utm_campaign=seasonal_promo
```

* **メディアソース：** AppsFlyerは`pid`と`utm_source`の両方を検出します。この項目の優先順位に従い、`facebook_ads`を記録します。
* **キャンペーン：** AppsFlyerは`c`と`utm_campaign`の両方を検出します。この項目の優先順位に従い、`summer_sale`を記録します。
* **結果：** AppsFlyerは優先度の高いPID系の値を使用し、外部ツールは引き続きUTMの値を読み取れます。

<div id="example-2-mixed-parameter-classes" />

#### 例2 ｜ 異なる種類のパラメータを組み合わせる場合

```http
www.website.com?utm_source=facebook&c=summer_sale
```

* **メディアソース：** AppsFlyerは`utm_source`を検出します。対応するPID系パラメータ（`pid`）がないため、UTM系の`facebook`を記録します。
* **キャンペーン：** AppsFlyerは`c`を検出します。対応するUTM系パラメータ（`utm_campaign`）がないため、PID系の`summer_sale`を記録します。
* **結果：** 各項目を個別に判定するため、両方の種類の値を使用してイベントのアトリビューションを行えます。

</Accordion>

<div id="other-best-practices" />

## その他の推奨事項

<div id="keep-parameter-values-in-a-consistent-case" />

<Accordion title="パラメータ値の大文字・小文字の統一">

パラメータ値では、**大文字と小文字が区別されます**。たとえば、`utm_source=channel1`と`utm_source=CHANNEL1`は、**別のメディアソース**として扱われます。

大文字・小文字の使用ルール（通常は小文字）を決め、すべてのURLに適用することを推奨します。

</Accordion>

<div id="use-question-marks-only-once" />

<Accordion title="疑問符は1つだけ使用">

ルール：

* 疑問符（`?`）は**1つだけ**使用し、URLのクエリパラメータの前に配置します。
* URL内に追加の疑問符を使用しないでください。

正しい例：

* `www.website.com?parameters`

誤った例：

* `www.website.com??parameters`
* `www.website.com?parameter1?parameter2`

</Accordion>

<div id="don-t-use-anchor-signs" />

<Accordion title="アンカー記号（#）を使用しない">

URL内にアンカー記号（`#`）を使用しないでください。

`#`より後のパラメータが読み込まれず、Web SDKに記録されない場合があるためです。

</Accordion>

<div data-zendesk-anchors="about-website-attribution-urls=url%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A8%AE%E9%A1%9E h_01KGMRXNWGXQ3CH5XGSREV6Z3R=url%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E7%A8%AE%E9%A1%9E supported-pid-and-utm-parameters=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8Bpid%E7%B3%BButm%E7%B3%BB%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF h_01KGMRXNWG88REW1CVJ4XMYFHQ=%E5%AF%BE%E5%BF%9C%E3%81%99%E3%82%8Bpid%E7%B3%BButm%E7%B3%BB%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF choose-the-right-attribution-parameters=%E9%81%A9%E5%88%87%E3%81%AA%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E h_01KGMRXNWGP1SFBWE3KG6VRZ9V=%E9%81%A9%E5%88%87%E3%81%AA%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%AE%E9%81%B8%E6%8A%9E h_01KGMRXNWGT9MS799QH9EP29XR=scenario-a-url-with-pid-class-only-appsflyer-reporting example=%E4%BE%8B h_01KGMS1RMN3F1D0Q7HDZMGG19E=%E4%BE%8B h_01KGMRXNWG0T3YCK0RPKX4B3BT=scenario-b-url-with-utm-class-only-fallback example::4f5c28b5=%E4%BE%8B-1 h_01KGMS215ARDSY6NFQ8VEF6C2Y=%E4%BE%8B-1 h_01KGMRXNWGZH2ZBP9XR8C8TNFN=scenario-c-url-with-both-pid-and-utm-classes example-1-overlapping-parameters=%E4%BE%8B1--%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%8C%E9%87%8D%E8%A4%87%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88 h_01KGMS10B1QCRJ5N28FBNEEKR2=%E4%BE%8B1--%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%81%8C%E9%87%8D%E8%A4%87%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88 example-2-mixed-parameter-classes=%E4%BE%8B2--%E7%95%B0%E3%81%AA%E3%82%8B%E7%A8%AE%E9%A1%9E%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%82%92%E7%B5%84%E3%81%BF%E5%90%88%E3%82%8F%E3%81%9B%E3%82%8B%E5%A0%B4%E5%90%88 h_01KGMS17B500RPGHSKJ1AJSYH8=%E4%BE%8B2--%E7%95%B0%E3%81%AA%E3%82%8B%E7%A8%AE%E9%A1%9E%E3%81%AE%E3%83%91%E3%83%A9%E3%83%A1%E3%83%BC%E3%82%BF%E3%82%92%E7%B5%84%E3%81%BF%E5%90%88%E3%82%8F%E3%81%9B%E3%82%8B%E5%A0%B4%E5%90%88 other-best-practices=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%8E%A8%E5%A5%A8%E4%BA%8B%E9%A0%85 h_01KGMRXNWGVJY55M83FVMKBP1X=%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E6%8E%A8%E5%A5%A8%E4%BA%8B%E9%A0%85 h_01KGMRXNWG9S03GGBDXPN34DDM=keep-parameter-values-in-a-consistent-case h_01KGMRXNWGEF9D0ZH5M81RP0PH=use-question-marks-only-once don%E2%80%99t-use-anchor-signs-=don-t-use-anchor-signs h_01KGMRXNWGX6HA0R9X3VC2WFXV=don-t-use-anchor-signs" />
