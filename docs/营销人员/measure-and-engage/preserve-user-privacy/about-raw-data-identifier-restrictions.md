---
title: 关于原始数据标识符的限制
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Marketers
    - Raw Reports
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Agencies
    - Raw Reports
  created_at: '2020-03-23T08:29:01Z'
  edited_at: '2026-11-22T11:36:08Z'
  id: 360006868017
  locale: zh-cn
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/zh-cn/articles/360006868017
---
> **概览：** 部分渠道要求 AppsFlyer 限制特定原始数据报告中的某些字段。其他渠道则会要求第三方平台共享回传时掩去媒体渠道信息。本文解释了相关的限制及其影响。

<div id="raw-data-restriction" />

## 原始数据限制

AppsFlyer 会根据广告主的 <Anchor target="_blank" href="/marketers/zh/docs/apply-aggregated-advanced-privacy-framework">AAP</Anchor> 设置，或提供数据的广告网络的数据共享政策，限制对特定原始数据报告字段的访问。具体的限制内容取决于报告的类型以及限制原因。

<div id="media-source-restrictions" />

### 媒体渠道数据限制

下表列出了各媒体渠道对于转化、点击和展示的数据限制。

<div id="note" />

> 📘 **备注**
>
> 汇总层级的归因和分析数据不受限制，仍然可用。但所有回传和设备级别报告均受以下限制约束。
>
> <Anchor target="_blank" href="/marketers/zh/docs/discrepancies-between-appsflyer-and-third-party-platforms#第三方平台的回传限制">第三方平台的回传限制</Anchor>：
>
> * 发送到第三方平台（如数据分析平台和营销平台等）的回传中所包含的事件受到下表所列的限制。
> * 其他事件可能适用其他回传限制。

| 媒体渠道 | 受限的归因类型 |
| --- | --- |
| <span id="amazon-ads"></span>亚马逊广告 | 来自 Amazon Ads 的原始数据在 AppsFlyer 平台中的呈现会受到限制。因此，媒体渠道会显示为「restricted」，且广告系列详情为 null。<br /><br />与任何 SRN（Self-Reporting Network，自报告广告平台）一样，来自 Amazon 的点击和展示不包含在原始数据报告中。 |
| <span id="discord"></span>Discord | 来自 Discord 的原始数据在 AppsFlyer 平台中的呈现会受到限制。<br /><br />浏览型归因和点击型归因受到以下限制：<ul><li>original\_url: restricted</li><li>click\_id: restricted</li></ul>来自 Discord 的点击和展示数据不包含在原始数据报告中。 |
| <span id="meta-ads"></span>Meta Ads | Meta Ads 原始数据受到以下限制：<ul><li>默认情况下，Meta Ads 不允许分发包含不受限归因信息的设备级数据。不过，如果您接受 Meta 高级移动衡量（AMM）条款，就可以不受限制地访问 Meta Ads 的设备层级归因数据。请参阅<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-integration-setup#enable-meta-ads-device-level-data">启用 Meta Ads 设备层级数据</Anchor>。</li><li>来自 AEM 深度链接解决方案（iOS）的数据，以及来自 Google Play Install Referrer 和 Meta Install Referrer（Android）的数据，均可在设备级报告中查看。</li><li>来自 Google Play Install Referrer 和 Meta Install Referrer 的数据只能显示在安装报告中。</li><li>来自 AEM 深度链接解决方案（iOS）的数据只能显示在再互动报告中。</li></ul>来自 Meta Ads 的点击和展示数据不包含在原始数据报告中。 |
| <span id="pinterest"></span>Pinterest | Pinterest 管理每个事件的原始数据限制规则，并通过对接将这些规则传达给 AppsFlyer。这些规则可能同时适用于点击型归因数据和浏览型归因数据。<br /><br />如果某个事件的原始数据受到限制，您将无法访问该事件的点击型和浏览型归因数据，包括所有归因字段，例如媒体渠道、广告系列、广告组、广告、触点类型、互动类型和触点时间。<br /><br />无论原始数据是否受到限制，来自 Pinterest 的点击和展示数据均不包含在原始数据报告中。 |
| <span id="reddit"></span>Reddit | 自 2026 年 9 月 8 日起，此前的限制已取消，所有归因字段均获得全面支持。<br /><br />来自 Reddit 的点击和展示数据不包含在原始数据报告中。<br /><br />**提醒：** 与 Reddit 广告系列相关的数据受 <Anchor target="_blank" href="https://business.reddithelp.com/s/article/Reddit-Business-Tool-Terms">Reddit Business Tool Terms</Anchor> 约束，其中规定的限制之一是禁止使用 Reddit 数据为任何用户建立画像。 |
| <span id="samsung-dsp"></span>Samsung DSP | 自 2023 年 10 月 17 日起：<br /><br />Samsung 的浏览型和点击型归因受到限制。原始数据传输工具包含以下内容：<ul><li>Media source（samsungdsp\_int）</li><li>归因触点类型（曝光/点击）</li><li>提供归因触点时间</li><li>提供广告系列详情</li></ul>Samsung 的点击和曝光不包含在原始数据报告中。<br /><br />自 2025 年 8 月 30 日起：<br /><br />对于 URL 中带有 `af_data_restriction=attribution` 参数的互动，Samsung EMEA 的浏览型和点击型归因会受到限制。原始数据传输工具包含以下内容：<ul><li>Media source：报告为 restricted</li><li>归因触点类型（曝光/点击）</li><li>提供归因触点时间</li><li>提供广告系列详情</li></ul>Samsung 的点击和曝光不包含在原始数据报告中。 |
| <span id="snapchat"></span>Snapchat | 以下限制适用于 Snapchat 原始数据：<ul><li>自 2023 年 3 月 1 日起，Snapchat 的卸载不再包含在原始数据报告中。</li><li>在某些情况下，浏览型归因的设备层级数据会受到限制。 Snapchat 按事件管理原始数据限制规则，并通过对接将规则传达给 AppsFlyer。</li><li>如果事件存在原始数据限制，则以下内容在原始数据传输工具中**不受限制**：</li></ul><ul><li>Media source（snapchat\_int）</li><li>流量入口（Channel）</li><li>Attributed touch type（广告互动类型，显示为“impression”）</li><li>Attributed touch time（仅报告日期，格式为 "dd/mm/yyyy"）</li><li>Campaign name and ID（广告系列名称及 ID，自 2025 年 12 月 15 日起）</li><li>Ad set name and ID（广告组名称及 ID，自 2025 年 12 月 15 日起）</li></ul><ul><li>上述限制不适用于互动浏览。</li></ul>来自 Snapchat 的点击和展示数据不包含在原始数据报告中。 |
| <span id="tiktok-for-business"></span>TikTok for Business | 截至 2026 年 5 月 19 日，浏览型归因适用以下限制：<ul><li>媒体渠道报告为 `tiktokglobal_int`</li><li>渠道报告为 TikTok／Pangle</li><li>归因触点类型报告为曝光</li><li>归因触点时间仅报告日期（"dd/mm/yyyy"）</li><li>广告系列、广告组和广告信息报告为「restricted」</li></ul>自 2026 年 5 月 19 日起，以下原始数据工具已更新：Pull API、Data Locker 和原始数据导出页面。<br /><br />自 2026 年 6 月 25 日起，以下原始数据工具已更新：Push API 和 Get conversion data（GCD）API。<br /><br />变更如下：<ul><li>仅 `original_url` 字段受限（为空）</li><li>所有其他归因字段均完全受支持</li></ul>上述限制不适用于互动浏览。<br /><br />通过 Data Locker 获取的 `tiktokglobal_int` 点击和展示原始数据报告受到限制。 |
| <span id="uber"></span>Uber | 浏览型归因和点击型归因受到以下限制：<ul><li>Media source（uber\_int）：可用</li><li>广告系列详情：可用</li></ul>来自 Uber 的点击和展示数据不包含在原始数据报告中。 |
| <span id="x-ads-formerly-twitter"></span>X Ads（原 Twitter） | 在某些情况下，根据用户在 X Ads 中的选择，AppsFlyer 平台上的原始数据可能会受到限制。<br /><br />**截至 2025 年 7 月 15 日：** 来自 X Ads 的归因事件完全不会出现在原始数据报告中。<br /><br />**自 2025 年 7 月 15 日起：** 归因事件包含在原始数据报告中，但受到以下限制：<ul><li>Media source（twitter）：可用</li><li>Campaign details：报告为 *restricted*</li><li>Channel（Twitter）：可用</li><li>Attributed touch type：可用</li><li>Attributed touch time：仅报告日期（`dd/mm/yyyy`）</li></ul>来自 X Ads 的点击和展示数据不包含在原始数据报告中。<br /><br />能否访问不受限的原始数据，取决于是否参与 X Ads 的**高级移动衡量（AMM）计划**以及终端用户的隐私设置：<ul><li>未启用 AMM：所有点击和展示数据都会带 `af_data_restriction=attribution` 参数发送。由此产生的所有事件均受到限制。</li><li>AMM 开启时：<ul><li>EU 用户：如果未授权与业务合作伙伴共享数据，则相关事件会受到限制。</li><li>未同意共享数据的用户：相关事件会受到限制（`af_data_restriction=attribution`）。</li><li>同意与业务合作伙伴共享数据的用户：相关事件不受限制（`af_data_restriction=none`）。</li></ul></li></ul>如需了解更多信息，请参阅 <Anchor target="_blank" href="/marketers/zh/docs/x-ads-formerly-twitter-ads-setup-guide-overview#x-ads-用户隐私保护">X Ads 设置指南－用户隐私部分</Anchor>。 |
| Walmart | 浏览型归因和点击型归因受到以下限制：<ul><li>`original_url`：restricted</li></ul>Walmart 的点击和曝光数据不包含在原始数据报告中。 |

<div id="raw-data-context" />

### 原始数据报告类型

字段层级的原始数据限制取决于数据所在的报告类型，详情请见下表。

| 限制类型 | 受限报告 |
| --- | --- |
| [受限媒体渠道](/docs/about-raw-data-identifier-restrictions#媒体渠道数据限制)：用户来源信息 | <ul><li>归因：激活、再营销转化和卸载</li><li>应用内事件、应用打开（session）</li><li>Protect360 报告</li></ul> |
| 完全受限 | <ul><li>点击数</li><li>曝光量</li><li>被拦截的点击（Protect360）</li></ul> |

<div id="delivery-of-raw-data" />

### 原始数据传输

AppsFlyer 的用户级别归因数据是通过以下原始数据传输工具传输的：

* Data Locker
* Pull API 原始数据
* Push API
* 面板的导出数据页
* 发送给广告平台的回传
* 客户侧用户层级数据 API 上下文中的 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/conversion-data">获取转化数据（GCD）API</Anchor>

<div id="unavailable-attribution-fields" />

<Accordion title="不可用的归因字段">

媒体渠道信息受限时不可用的字段如下：

| 字段名称 | API 名称 |
| --- | --- |
| Ad（广告） | af\_ad |
| 广告 ID | af\_ad\_id |
| 广告样式 | af\_ad\_type |
| Adset（广告组） | af\_adset |
| Adset ID（广告组 ID） | af\_adset\_id |
| 归因回溯窗口期 | af\_attribution\_lookback |
| 广告系列 ID | af\_c\_id |
| 流量入口（Channel） | af\_channel |
| Cost currency | af\_cost\_currency |
| Cost model（成本模式） | af\_cost\_model |
| Cost value（成本值） | af\_cost\_value |
| 关键词 | af\_keywords |
| 合作伙伴 | af\_prt |
| 网站 ID | af\_siteid |
| Sub site ID | af\_sub\_siteid |
| Sub param [n] (n=1-5) | af\_sub[n] (n=1-5) |
| Attributed touch time | attributed\_touch\_time |
| 归因到的触点类型 | attributed\_touch\_type |
| 广告活动 | campaign |
| Deeplink URL | deeplink\_url |
| HTTP referrer | http\_referrer |
| Install app store（带来激活的应用商店） | install\_app\_store |
| Keyword ID（关键词 ID） | keyword\_id |
| Keyword match type | keyword\_match\_type |
| 匹配类型 | match\_type |
| Network account ID | network\_account\_id |
| 原始 URL | original\_url |
| Re-engagement window | af\_reengagement\_window |
| 自定义产品页面 | store\_product\_page |

</Accordion>

<div id="identifier-restriction" />

<Accordion title="标识符数据限制">

标识符数据受限时，原始数据报告中仅包含下表所列的字段。

| API 名称 |
| --- |
| <span id="event_time"></span>event\_time |
| <span id="event_name"></span>event\_name |
| <span id="event_revenue"></span>event\_revenue |
| <span id="event_revenue_currency"></span>event\_revenue\_currency |
| <span id="event_revenue_usd"></span>event\_revenue\_usd |
| <span id="af_cost_model"></span>af\_cost\_model |
| <span id="af_cost_value"></span>af\_cost\_value |
| <span id="af_cost_currency"></span>af\_cost\_currency |
| <span id="event_source"></span>event\_source |
| <span id="media_source"></span>media\_source（媒体渠道） |
| <span id="af_channel"></span>af\_channel |
| <span id="campaign"></span>campaign |
| <span id="af_c_id"></span>af\_c\_id |
| <span id="af_adset"></span>af\_adset |
| <span id="af_adset_id"></span>af\_adset\_id |
| <span id="af_ad"></span>af\_ad |
| <span id="af_ad_id"></span>af\_ad\_id |
| <span id="af_ad_type"></span>af\_ad\_type |
| <span id="af_siteid"></span>af\_siteid |
| <span id="af_sub_siteid"></span>af\_sub\_siteid |
| <span id="app_id"></span>app\_id |
| <span id="app_name"></span>app\_name |
| <span id="bundle_id"></span>bundle\_id |
| <span id="is_retargeting"></span>is\_retargeting |
| <span id="retargeting_conversion_type"></span>再营销转化类型 |
| <span id="is_primary_attribution"></span>is\_primary\_attribution |
| <span id="af_attribution_lookback"></span>af\_attribution\_lookback |
| <span id="af_reengagement_window"></span>af\_reengagement\_window |
| <span id="country_code"></span>country\_code |
| <span id="blocked_reason"></span>blocked\_reason |
| <span id="blocked_reason_value"></span>blocked\_reason\_value |
| <span id="blocked_reason_rule"></span>blocked\_reason\_rule |
| <span id="blocked_sub_reason"></span>blocked\_sub\_reason |
| <span id="platform"></span>platform |
| <span id="is_paid_media"></span>is\_paid\_media |

</Accordion>

<div id="faq" />

## 常见问题

<div id="what-events-are-restricted" />

<Accordion title="哪些是受限事件？">

如 [上表](/docs/about-raw-data-identifier-restrictions#媒体渠道数据限制)所述，受限事件可能包括归因于实施限制的广告平台的转化（安装、再互动和再归因）及相关应用内事件。

</Accordion>

<div id="how-does-the-restricted-media-source-impact-raw-data-reports" />

<Accordion title="媒体渠道信息受限对原始数据报告有什么影响？">

* The *媒体渠道* 字段显示为 *restricted*。
* 本文所列的归因字段为空或其值为 *null*。

**报告示例：** 激活报告中<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vScXJznEex0WwdCy78Bm8LtrhbCk1jNy14O_t7etrq5ab5v4CIEiInfFD4B1EsZCE-_w-dVRAxl_cu4/pub?output=csv">受限原始数据</Anchor>的 CSV 文件示例。其他原始数据报告的填充方式相同。

</Accordion>

<div id="how-does-the-restricted-media-source-impact-postbacks-sent-to-partners" />

<Accordion title="媒体渠道受限对发送给渠道的回传有何影响？">

发送到渠道的回传数据中不含归因字段。

</Accordion>

<div id="how-do-restricted-events-impact-postbacks-to-thirdparty-platforms" />

<Accordion title="受限事件对发送给第三方平台的回传有何影响？">

[上表](#媒体渠道数据限制)所列归因广告平台的回传 不会发送给第三方平台。

</Accordion>

<div id="do-nonrestricted-events-impact-postbacks-to-thirdparty-platforms" />

<Accordion title="非受限事件对发送给第三方平台的回传有何影响？">

对于发送至分析平台、营销平台等第三方平台的事件，请参阅<Anchor target="_blank" href="/marketers/zh/docs/discrepancies-between-appsflyer-and-third-party-platforms#第三方平台的回传限制">第三方平台的回传限制</Anchor>。在某些情况下，非受限事件的回传中不包含媒体渠道信息。这表示该次转化归因到自然量。

</Accordion>

<div id="what-about-the-data-of-assists-that-form-part-of-the-attribution" />

<Accordion title="对构成归因的助攻数据又有什么影响？">

与助攻相关的数据是归因数据，因此不可用。

</Accordion>

<div id="see-also" />

> 📄 **另请参阅**
>
> <Anchor target="_blank" href="/marketers/zh/docs/user-level-data-retention">用户级别数据的保留政策</Anchor>

<div data-zendesk-anchors="raw-data-restriction=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E9%99%90%E5%88%B6 01H7WQHTV9RM2JF2BV45XF626H=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E9%99%90%E5%88%B6 media-source-restrictions=%E5%AA%92%E4%BD%93%E6%B8%A0%E9%81%93%E6%95%B0%E6%8D%AE%E9%99%90%E5%88%B6 01H7WQHTV9HJEHHH1N8VN6APX6=%E5%AA%92%E4%BD%93%E6%B8%A0%E9%81%93%E6%95%B0%E6%8D%AE%E9%99%90%E5%88%B6 01H7WQHTV90YFRP3Z9AEP7ACRD=%E5%A4%87%E6%B3%A8 raw-data-context=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A%E7%B1%BB%E5%9E%8B 01H7WQHTVA8H9FTBJ1FB6BJQ2A=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A%E7%B1%BB%E5%9E%8B delivery-of-raw-data=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E4%BC%A0%E8%BE%93 01H7WQHTVA0XP6B2H95EEM7EYD=unavailable-attribution-fields 01H7WQHTVA7ERWW1PC3DF5H0NP=identifier-restriction faq=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 01H7WQHTVA5439QPE6GNXNKJ63=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01HDBND48E05P1WV51ZJGD072N=what-events-are-restricted 01H7WQHTVAHCK7QDZ5P25YRQ2D=how-does-the-restricted-media-source-impact-raw-data-reports 01H7WQHTVABKATP6B6XN4NRC54=how-does-the-restricted-media-source-impact-postbacks-sent-to-partners h_01HDBND48EDTAFBFXTADGWJADM=how-do-restricted-events-impact-postbacks-to-thirdparty-platforms h_01HE5TK3WSNBPM6W5D1Y9S6PDX=do-nonrestricted-events-impact-postbacks-to-thirdparty-platforms 01H7WQHTVA60PWZ017WJMRTKVP=what-about-the-data-of-assists-that-form-part-of-the-attribution h_01HE7SCVN3VJ4Y6KF2QZSNBEMZ=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
