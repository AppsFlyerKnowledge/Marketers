---
title: 设置落地页 URL 的归因参数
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
  edited_at: '2026-11-29T09:01:46Z'
  id: 43525434385809
  locale: zh-cn
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/zh-cn/articles/43525434385809
---
> **概览：** 在网站落地页链接中使用一致且完整的 URL 参数，可在保持网页端效果衡量归因准确的同时，以更精细的颗粒度分析广告系列效果。

<div id="about-url-attribution-parameter-classes" />

## URL 归因参数的分类

AppsFlyer 会从落地页 URL（即用户点击的链接）中读取广告系列参数，并据此将会话和事件归因到正确的媒体渠道、广告系列，以及更细一级的层级（如适用），包括广告组和广告。

您添加的参数会决定广告系列的衡量结果。换言之，同一个落地页可能因所添加的参数不同而产生截然不同的结果。

URL 参数分为两类：PID 和 UTM。

* PID 类包含 AppsFlyer URL 参数。
* UTM 类包含标准 UTM 参数。

如需了解网页端效果衡量如何处理 URL 参数，请参阅<Anchor target="_blank" href="/marketers/zh/docs/about-traffic-source-resolution">关于流量来源解析</Anchor>。

<div id="supported-pid-and-utm-parameters" />

### 支持的 PID 和 UTM 参数

网页端效果衡量支持以下参数。

| # | 参数 | 用于 | 参数类别 | 是否在数据面板中可用 | 原始数据字段 |
| --- | --- | --- | --- | --- | --- |
| 1 | `pid` | 媒体渠道 | PID | 是 | `media_source` |
| 2 | `C` | 投放活动名称 | PID | 是 | `campaign_name` |
|  | `af_c_id` | 即广告系列的 ID | PID | 是 | `campaign_id` |
|  | `af_adset` | 广告组名称 | PID | 是 | `adset_name` |
|  | `af_adset_id` | 广告组 ID | PID | 是 | `adset_id` |
|  | `af_ad` | 广告名称 | PID | 收集 | `ad_name` |
|  | `af_ad_id` | 广告 ID | PID | 收集 | `ad_id` |
|  | `utm_source` | 媒体渠道 | UTM | 收集 | `media_source` |
|  | `utm_medium` | 媒体类型 | UTM | 否 | `media_type` |
|  | `utm_campaign` | 广告系列名称 | UTM | 收集 | `campaign_name` |

<div id="choose-the-right-attribution-parameters" />

## 选择合适的归因参数

AppsFlyer 会使用特定的优先级顺序，分别评估每个报告字段（如媒体渠道或广告系列）的 URL 参数。在同一 URL 中同时使用 **PID 类参数**（AppsFlyer 原生参数）和 **UTM 类参数**（标准营销参数），即可在使用 Google Analytics 等其他工具的同时支持 AppsFlyer 归因。

网页端效果衡量会分别检查每个字段的优先级顺序。如果某项属性中不存在优先级较高的 PID 类参数，系统会自动回退到 UTM 类中对应的参数，以确定该字段的正确值。

<div id="scenario-a-url-with-pid-class-only-appsflyer-reporting" />

<Accordion title="场景 A：仅包含 PID 类参数的 URL（AppsFlyer 报告）">

如果您的主要目标是获取 AppsFlyer 报告，请使用 PID 类参数。

<div id="example" />

#### 示例

```http
www.website.com?pid=facebook_int&c={{campaign.name}}&af_c_id={{campaign.id}}
```

**结果**：AppsFlyer 使用 `pid` 识别媒体渠道，使用 `c` 识别广告系列。

</Accordion>

<div id="scenario-b-url-with-utm-class-only-fallback" />

<Accordion title="场景 B：仅包含 UTM 类参数的 URL（回退）">

如果缺少 `pid`，AppsFlyer 会回退到 UTM 类参数。

<div id="example-1" />

#### 示例

```http
 www.website.com?utm_source=facebook&utm_medium=paidsocial&utm_campaign={{campaign.name}}
```

**结果**：AppsFlyer 使用 `utm_source` 识别媒体渠道，使用 `utm_campaign` 识别广告系列。

</Accordion>

<div id="scenario-c-url-with-both-pid-and-utm-classes" />

<Accordion title="场景 C：同时包含 PID 和 UTM 类参数的 URL">

AppsFlyer 支持在同一 URL 中包含不同类别的参数（例如 PID 和 UTM 类参数）。如果您需要在使用 Google Analytics 或内部衡量系统等其他分析工具的同时支持 AppsFlyer 归因，这种方式很有用。

AppsFlyer 会分别处理媒体渠道和广告系列等归因字段。对于每个字段，系统都会按照优先级顺序确定应记录的值。通常，对于特定字段，**PID 类参数**的优先级高于 **UTM 类参数**。

<div id="example-1-overlapping-parameters" />

#### 示例 1：参数重叠

```http
www.website.com?pid=facebook_ads&c=summer_sale&utm_source=facebook&utm_campaign=seasonal_promo
```

* **媒体渠道：** AppsFlyer 同时检测到 `pid` 和 `utm_source`。根据该字段的优先级顺序，记录 `facebook_ads`。
* **广告系列：** AppsFlyer 同时检测到 `c` 和 `utm_campaign`。根据该字段的优先级顺序，记录 `summer_sale`。
* **结果：** AppsFlyer 使用优先级更高的 PID 类值，外部工具仍可读取 UTM 值。

<div id="example-2-mixed-parameter-classes" />

#### 示例 2：混用不同类别的参数

```http
www.website.com?utm_source=facebook&c=summer_sale
```

* **媒体渠道：** AppsFlyer 检测到 `utm_source`。由于不存在对应的 PID 类参数（`pid`），AppsFlyer 记录 UTM 类参数中的 `facebook`。
* **广告系列：** AppsFlyer 检测到 `c`。由于不存在对应的 UTM 类参数（`utm_campaign`），AppsFlyer 记录 PID 类参数中的 `summer_sale`。
* **结果：** AppsFlyer 使用这两类参数中的值成功为该事件归因，因为每个字段都会独立解析。

</Accordion>

<div id="other-best-practices" />

## 其他最佳实践

<div id="keep-parameter-values-in-a-consistent-case" />

<Accordion title="统一参数值的大小写格式">

参数值**区分大小写**。例如，`utm_source=channel1` 和 `utm_source=CHANNEL1` 会被视为**不同的媒体渠道**。

最佳实践：确定一种大小写格式（通常使用小写），并在所有 URL 中统一使用。

</Accordion>

<div id="use-question-marks-only-once" />

<Accordion title="只使用一个问号">

规则：

* 只使用**一个**问号（`?`）置于 URL 中查询参数之前。
* 不要在 URL 中使用其他问号。

正确：

* `www.website.com?参数`

不正确：

* `www.website.com??参数`
* `www.website.com?parameter1?parameter2`

</Accordion>

<div id="don-t-use-anchor-signs" />

<Accordion title="不要使用锚点符号（#）">

不要在 URL 中使用锚点符号（`#`）。

原因：`#` 后的参数可能无法加载，也可能不会被 Web SDK 记录。

</Accordion>

<div data-zendesk-anchors="about-website-attribution-urls=url-%E5%BD%92%E5%9B%A0%E5%8F%82%E6%95%B0%E7%9A%84%E5%88%86%E7%B1%BB h_01KGMRXNWGXQ3CH5XGSREV6Z3R=url-%E5%BD%92%E5%9B%A0%E5%8F%82%E6%95%B0%E7%9A%84%E5%88%86%E7%B1%BB supported-pid-and-utm-parameters=%E6%94%AF%E6%8C%81%E7%9A%84-pid-%E5%92%8C-utm-%E5%8F%82%E6%95%B0 h_01KGMRXNWG88REW1CVJ4XMYFHQ=%E6%94%AF%E6%8C%81%E7%9A%84-pid-%E5%92%8C-utm-%E5%8F%82%E6%95%B0 choose-the-right-attribution-parameters=%E9%80%89%E6%8B%A9%E5%90%88%E9%80%82%E7%9A%84%E5%BD%92%E5%9B%A0%E5%8F%82%E6%95%B0 h_01KGMRXNWGP1SFBWE3KG6VRZ9V=%E9%80%89%E6%8B%A9%E5%90%88%E9%80%82%E7%9A%84%E5%BD%92%E5%9B%A0%E5%8F%82%E6%95%B0 h_01KGMRXNWGT9MS799QH9EP29XR=scenario-a-url-with-pid-class-only-appsflyer-reporting example=%E7%A4%BA%E4%BE%8B h_01KGMS1RMN3F1D0Q7HDZMGG19E=%E7%A4%BA%E4%BE%8B h_01KGMRXNWG0T3YCK0RPKX4B3BT=scenario-b-url-with-utm-class-only-fallback example::4f5c28b5=%E7%A4%BA%E4%BE%8B-1 h_01KGMS215ARDSY6NFQ8VEF6C2Y=%E7%A4%BA%E4%BE%8B-1 h_01KGMRXNWGZH2ZBP9XR8C8TNFN=scenario-c-url-with-both-pid-and-utm-classes example-1-overlapping-parameters=%E7%A4%BA%E4%BE%8B-1%E5%8F%82%E6%95%B0%E9%87%8D%E5%8F%A0 h_01KGMS10B1QCRJ5N28FBNEEKR2=%E7%A4%BA%E4%BE%8B-1%E5%8F%82%E6%95%B0%E9%87%8D%E5%8F%A0 example-2-mixed-parameter-classes=%E7%A4%BA%E4%BE%8B-2%E6%B7%B7%E7%94%A8%E4%B8%8D%E5%90%8C%E7%B1%BB%E5%88%AB%E7%9A%84%E5%8F%82%E6%95%B0 h_01KGMS17B500RPGHSKJ1AJSYH8=%E7%A4%BA%E4%BE%8B-2%E6%B7%B7%E7%94%A8%E4%B8%8D%E5%90%8C%E7%B1%BB%E5%88%AB%E7%9A%84%E5%8F%82%E6%95%B0 other-best-practices=%E5%85%B6%E4%BB%96%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5 h_01KGMRXNWGVJY55M83FVMKBP1X=%E5%85%B6%E4%BB%96%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5 h_01KGMRXNWG9S03GGBDXPN34DDM=keep-parameter-values-in-a-consistent-case h_01KGMRXNWGEF9D0ZH5M81RP0PH=use-question-marks-only-once don%E2%80%99t-use-anchor-signs-=don-t-use-anchor-signs h_01KGMRXNWGX6HA0R9X3VC2WFXV=don-t-use-anchor-signs" />
