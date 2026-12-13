---
title: 关于链接结构和参数
metadata:
  keywords:
    - pid
    - Marketers
    - af_
    - af
    - c
    - af_mp
    - clickid
    - af_siteid
    - af_sub_siteid
    - af_c_id
    - af_adset_id
    - af_ad_type
    - af_viewthrough
    - af_cost_model
    - af_cost_value
    - af_web_dp
    - af_ref
    - af_ip
    - af_os_version
    - deep_link_sub
    - deep_link_value
    - af_og_title
    - af_og_description
    - af_og_image
    - af_prt
    - af_adset
    - af_ad
    - af_ad_id
    - af_channel
    - af_keywords
    - af_cost_currency
    - af_sub
    - af_r
    - af_dp
    - af_force_deeplink
    - is_incentivized
    - af_param_forwarding
    - af_partner_account_id
    - af_ua
    - af_os
    - af_model
    - af_media_type
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-alina-koifman
    - Marketers
    - Mobile Attribution
  created_at: '2015-12-24T11:50:00Z'
  edited_at: '2026-12-06T09:40:42Z'
  id: 207447163
  locale: zh-cn
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/zh-cn/articles/207447163
---
> **概览：** 了解 AppsFlyer 归因链接的结构和参数。

<div id="overview" />

## 概览

广告主可利用归因链接收集用户与广告互动的数据。归因链接放置在广告背后。用户与广告互动后，链接会通知 AppsFlyer。用户可以通过点击广告或浏览广告展示与广告进行互动。 AppsFlyer 会收到归因 URL 的副本。

归因链接通过 **OneLink** 或**单平台链接**生成。

|  | OneLink（多平台链接） | 单平台链接 |
| --- | --- | --- |
| 说明及使用场景 | 使用场景：<ul><li>需要使用同一条链接覆盖所有平台。</li><li>需要深度链接功能。</li><li>需要使用 Android App Links 或 iOS Universal Links 打开应用。</li></ul><Anchor target="_blank" href="/marketers/zh/docs/onelink-guide">进一步了解 OneLink</Anchor> | 使用场景：<ul><li>仅使用一个平台。例如，仅使用 Android，不使用 iOS。</li><li>仅使用 URI scheme 打开应用。</li></ul><Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#attribution-link-tab">进一步了解已对接合作伙伴的设置方法</Anchor> |
| 前期准备 | <Anchor target="_blank" href="/marketers/zh/docs/create-a-onelink-template">OneLink 模板</Anchor> | 无 |
| 需包含的信息 | <ul><li>[媒体渠道](/docs/about-link-structure-and-parameters#partner-id-pid-parameter)</li><li>[广告系列](#c)</li><li>[子渠道 ID／次级子渠道 ID](/docs/about-link-structure-and-parameters#site-id-parameter)</li></ul> | <ul><li>[媒体渠道](/docs/about-link-structure-and-parameters#partner-id-pid-parameter)</li><li>[广告系列](#c)</li><li>[子渠道 ID／次级子渠道 ID](/docs/about-link-structure-and-parameters#site-id-parameter)</li></ul> |
| 基础链接 | `{subdomain}`.onelink.me | app.appsflyer.com |
| 独立标识符 | 模板 ID | app\_id |
| 链接结构 | `https://{subdomain}.onelink.me/`<br />`{templateid}?pid={media_source}`<br />`&af_siteid={ApplicationID}`<br />`&c={CampaignName}` | `https://app.appsflyer.com/{app_id}?pid={media_source}&af_siteid={ApplicationID}&c={CampaignName}` |
| 示例 | `https://yourbrand.onelink.me/aAB1?pid=greatnetwork_int`<br />`&c=GreatCampaign&af_siteid=A1b1` | `https://app.appsflyer.com/com.greatapp?pid=greatnetwork_int&`<br />`c=GreatCampaign&af_siteid=A1b1` |

<div id="important" />

> 🚧 **重要提示！**
>
> AppsFlyer 仅支持通过 HTTPS 协议传输的互动流量，即点击和展示。

<div id="attribution-link-parameters" />

## 归因链接参数

* 归因链接中的可用参数如下表所列。
* **字段类型**列中的值是参数值的字符数上限。有关参数值长度限制的更多信息，请参阅<Anchor target="_blank" href="/marketers/zh/docs/raw-data-field-dictionary">此处。</Anchor>

<div id="attribution-link-parametersua-and-retargeting" />

### 归因链接参数——获客及再营销

下表可[下载为 `.csv` 文件](https://docs.google.com/spreadsheets/d/e/2PACX-1vTZQnoDdFo2NxBuWXBs5gGgvkGU2pr_hn58H9Dtf5uHBAHv4Io89Wd44rRtL24pRsOXHthnBitaOyfp/pub?gid=0&single=true&output=csv)。

<div id="attribution-parameters" />

| 参数 | 原始数据中的字段名称 | 描述 | 字段类型和长度 |
| --- | --- | --- | --- |
| <span id="pid"></span>pid | 媒体渠道 | AppsFlyer 已对接合作伙伴的唯一标识符。切勿更改。[更多详情](/docs/about-link-structure-and-parameters#partner-id-pid-parameter)。 | <span id="PID"></span>字符串限长 150 |
| <span id="c"></span>c | 广告系列 | 由广告主或发行商提供。请参阅[广告系列名称的限制](/docs/about-link-structure-and-parameters#what-limits-are-there-on-campaign-names)。 | <span id="Campaign"></span>字符串 |
| <span id="af_prt"></span>af\_prt | 合作伙伴 | <ul><li>代理帐户名称-可以把激活归因给相应代理</li><li>**注意**：在确保已启用**代理商权限**之前，请勿使用此参数</li></ul> | 字符串限长 50 |
| <span id="af_mp"></span>af\_mp | 不适用 | <ul><li>可向媒体营销渠道发送分激活的回传。</li><li>**注意**：目前此参数仅适用于 Pinterest 营销合作伙伴。</li></ul> |  |
| <span id="clickid"></span>clickid | 不适用 | 广告平台唯一点击标识符 |  |
| <span id="af_siteid"></span>af\_siteid | 子渠道 ID | <ul><li>用于标记广告发行商（展示广告的媒体）的唯一 ID。[了解更多](/docs/about-link-structure-and-parameters#site-id-parameter)</li></ul> | <span id="Site_id"></span>字符串限长 24 |
| <span id="af_sub_siteid"></span>af\_sub\_siteid | 次级子渠道 ID | <ul><li>次级广告平台/媒体 ID。</li><li>如果除主要发行商（子渠道 ID）之外，还有子发行商，或者您想包含其他信息（例如应用内的广告类型/位置，如横幅、插屏、视频等），请使用 af\_sub\_siteid。示例：af\_sub\_siteid =ABCD\_4567</li></ul> | 字符串 |
| <span id="af_c_id"></span>af\_c\_id | 广告系列 ID | 由广告主/发行商提供 | 字符串限长 24 |
| <span id="af_adset"></span>af\_adset | 广告组 | <ul><li>由广告商/发行商提供</li><li>广告组是层级结构中介于广告系列和广告之间的中间层级。[查看更多](/docs/about-link-structure-and-parameters#数据粒度级别)</li></ul> | 字符串限长 100 |
| <span id="af_adset_id"></span>af\_adset\_id | 广告组 ID | 由广告主/发行商提供 | 字符串限长 24 |
| <span id="af_ad"></span>af\_ad | 广告 | 由广告主/发行商提供的广告名称（[查看更多](/docs/about-link-structure-and-parameters#数据粒度级别)） | 字符串限长 100 |
| <span id="af_ad_id"></span>af\_ad\_id | 广告 ID | 由广告主/发行商提供 | 字符串限长 24 |
| <span id="af_ad_type"></span>af\_ad\_type | 广告类型 | 包括以下各种广告类型：<ul><li>**native**：与媒体渠道内容风格相匹配的付费媒体。完美融合（包括在视觉效果和功能方面），出现在用户的推荐视频中。</li><li>**banner**：展示类广告，通常为小型矩形广告，出现在网页或应用界面的不同位置。</li><li>**interstitial**：覆盖宿主应用整个界面的全屏广告。这类广告设计在内容之间展示，通常出现在应用流程的过渡点，例如活动或游戏关卡之间，或暂停期间。</li><li>**rewarded\_video**：用户可以选择完整观看以换取应用内奖励的广告，例如观看视频以获得游戏中的额外生命、查看文章的权限，或在机场使用 Wi-Fi。这类奖励型广告能在吸引用户互动的同时为其提供更好的应用内体验。</li><li>**audio**：在线播客或音乐流媒体平台中投放的音频格式广告。</li><li>**offerwall**：开发者用来变现应用的应用内广告单元。它的作用类似于应用程序内的小商店，其中列出了多种任务，如用户完成任务可换取应用程序内的奖励。</li></ul> | 字符串限长 24 |
| <span id="af_ad_format"></span>af\_ad\_format | 广告格式 | 包括以下各种广告类型：<ul><li>**text**：基于文字的广告，通常显示为简短的文字片段。可能包含标题、描述以及链接或行动号召，旨在引发兴趣并鼓励用户点击进入网站或落地页。</li><li>**image**：使用图形或照片展示产品、服务或品牌的视觉广告。通常由引人注意的图片以及精简的文案组成，可能还会带有 CTA 按钮。</li><li>**video**：使用视听内容传达营销信息的数字广告。视频长度不一，可作为前、中、后贴片广告穿插在视频内容中，也可在各类平台上单独展示视频广告。</li><li>**playable**：可交互的广告，让用户在下载或购买之前体验游戏或应用的迷你版本。亲身体验游戏玩法或应用功能。</li><li>**interactive**：引人入胜的动态广告，鼓励用户互动或参与。可包含小问答、调查或其他互动元素，以吸引用户的注意力并鼓励用户参与。</li><li>**dynamic\_product**：个性化广告格式，根据用户行为、偏好或浏览历史动态填充产品信息和详情。向用户展示高度相关的定制化产品广告。</li><li>**carousel**：由单个广告中的多张幻灯片或卡片组成的广告格式。每张卡片可以包含不同的图片、标题和描述，可实现在单个广告中展示多种产品或功能。</li></ul> |  |
| <span id="af_click_lookback"></span>af\_click\_lookback | Attribution lookback window（归因回溯窗口） | <ul><li>点击归因的回溯窗口。此窗口的时长是新用户被归因到展示广告/链接的来源所允许的最长 CTIT（点击到安装时间）。</li><li>点击归因窗口期可在以下范围内自行调整：可用参数值：1d - 30d（天）或 1h-23h（小时）。默认值为 7d。</li><li>可以为 <Anchor target="_blank" href="/marketers/zh/docs/set-up-lookback-windows#回溯窗口的设置方式">OneLink 和 SRN</Anchor> 自定义回溯窗口。</li></ul>**注意**：仅影响点击链接，不影响展示链接。 | 最多 3 个字符 |
| <span id="af_viewthrough_lookback"></span>af\_viewthrough\_lookback | 不适用 | <ul><li>浏览归因窗口期可在以下范围内自行调整：可用参数值：1h - 24h（小时）。默认为 24 小时。</li><li>可以为 <Anchor target="_blank" href="/marketers/zh/docs/set-up-lookback-windows#回溯窗口的设置方式">SRN</Anchor> 自定义回溯窗口。</li></ul>**注意**：仅影响展示链接，不影响点击链接 | 最多 3 个字符 |
| <span id="af_channel"></span>af\_channel | 渠道 | 相关媒体渠道的流量入口，用于分发广告，比如 UAC\_Search、UAC\_Display、Instagram、Meta Audience Network 等。 | 动态枚举。字符串限长 20 |
| <span id="af_engagement_destination"></span>af\_engagement\_destination | 互动目标位置 | 表示广告所链接目的地的类别，例如**网页**落地页、**移动**应用（通过深度链接或应用商店），或其他目的地类型，例如 **CTV**、**PC** 或**游戏主机**。 | 字符串限长 50 |
| <span id="af_keywords"></span>af\_keywords | 关键词 | 文本定向型广告的关键词列表 | 字符串限长 100 |
| <span id="af_cost_model"></span>af\_cost\_model | 成本模型 | <ul><li>成本模型，CPI（默认）是目前通过点击上报成本时唯一支持的模型，用于填充 <Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#cost-data-availability-and-reports">AppsFlyer 汇总数据中的成本值</Anchor>报告。</li><li>如有可能，请通过 <Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#cost-aggregation-methods">API。</Anchor> 上报成本同时通过链接和 API 上报成本时，API 优先级更高。</li></ul> | 字符串限长 20 |
| <span id="af_cost_currency"></span>af\_cost\_currency | 成本币种 | <ul><li>符合 <Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#cost-aggregation-methods">ISO-4217。</Anchor> 的 3 位币种代码 如 USD、ZAR、EUR。</li><li>[默认]：USD</li></ul> | 枚举 3 个字符 |
| <span id="af_cost_value"></span>af\_cost\_value | 成本值 | <ul><li>以成本货币为单位显示的成本值。</li><li>最多精确到小数点后 4 位。</li><li>只能设置数字（可带小数点）例如：“ 56”，“ 2.85”</li></ul> | 数值 |
| <span id="af_sub-n-n15-example-af_sub1"></span>af\_sub[n]<br /><br />（n = 1-5）例：af\_sub1 | 子参数 [n] | 由广告主自行配置的可选参数。有关这些参数用法的更多信息，请查看[特性与限制](/docs/about-link-structure-and-parameters#特性与限制)部分。 | 字符串限长 100 |
| <span id="af_r"></span>af\_r | 不适用 | 用于在**所有平台**（Android、iOS 和桌面端）将用户跳转到指定 URL。<br /><br />在多平台链接（OneLink）中，该参数：<ul><li>会覆盖模板层级的跳转设置</li><li>会被以下链接层级的参数覆盖：<ul><li>[`af_android_url`](/docs/about-link-structure-and-parameters#af_android_url)</li><li>[`af_ios_url`](/docs/about-link-structure-and-parameters#af_ios_url)</li><li>[`af_web_dp`](/docs/about-link-structure-and-parameters#af_web_dp)</li></ul></li></ul>**注意：** 请参阅其他跳转参数的[特性与限制](/docs/about-link-structure-and-parameters#special-characters)。 |  |
| <span id="af_web_dp"></span>af\_web\_dp | 不适用 | 用于将桌面端（例如 Windows 或 Mac）用户跳转到与 OneLink 模板中配置不同的网页的 URL。此参数用于将桌面端用户的归因数据保存到其他平台（如 Google Analytics 或 Omniture）。<br /><br />**注意：** 请参阅其他跳转参数的[特性与限制](/docs/about-link-structure-and-parameters#special-characters)。 |  |
| <span id="af_dp"></span>af\_dp | 不适用 | 用于启动应用的 URI scheme 回退值，在 Universal Link 或 Android App Link 方法失败时使用，也适用于 Android 6.0 以下的用户。它应只指向<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#deep-linking-and-deferred-deep-linking">基础路径</Anchor>，即默认 activity。<br /><br />**注意：** 如果您为此参数使用网页 URL 值（不推荐），请务必查看跳转参数的[特性与限制](/docs/about-link-structure-and-parameters#special-characters)。 |  |
| <span id="af_force_deeplink"></span>af\_force\_deeplink | 不适用 | <Anchor target="_blank" href="/marketers/zh/docs/onelink-troubleshooting-and-faq">强制深度链接</Anchor>到 af\_dp 值中指定的 activity |  |
| <span id="af_ref"></span>af\_ref | 不适用 | 使用 S2S 点击的广告平台可以通过以下参数发送唯一的 referrer 值：&af\_ref=**ReferrerValue**<br /><br />af\_ref 值**必须**由唯一值组成，结构如下：<br /><br />**NetworkName\_UniqueClickValueForEachClick**<br /><br />示例: af\_ref=networkname\_123456789ABCDEF<br /><br />广告平台名称可由任意的有效字符串组成，可以是 networkname\_int，也可以只是广告平台名称。<br /><br />AppsFlyer 会使用该参数对安卓设备进行归因， AppsFlyer 不会在 iOS 或 Windows 设备上使用此参数进行归因。 |  |
| <span id="is_incentivized"></span>is\_incentivized | 不适用 | 布尔值：true / false<br /><br />用于标记广告是否带有奖励 |  |
| <span id="af_param_forwarding"></span>af\_param\_forwarding | 不适用 | <ul><li>该参数为“false“时，归因链接里的参数不会传递到跳转后的页面。</li><li>此参数用于精简跳转页面的链接，或预防由归因链接参数造成的跳转问题。</li></ul> |  |
| <span id="af_base_params_forward"></span>af\_base\_params\_forward | 不适用 | <ul><li>该参数为“false“时，归因链接里的 AppsFlyer PID 和 C 参数不会传递到跳转后的页面。</li><li>如果该 URL 将在桌面端被点击，并且您希望保留必要的 CRM 参数、但移除 AppsFlyer 的 PID 和 C 参数，请使用此参数。来避免链接中出现多个 PID。</li></ul> |  |
| <span id="af_partner_account_id"></span>af\_partner\_account\_id | 媒体网络账号 ID | 渠道侧的广告主帐户 ID | 字符串限长 100 |
| <span id="af_redirect"></span>redirect | 不适用 | 当 `&redirect=false` 时，此参数会让 AppsFlyer 知道这是一次 S2S 点击，并且由渠道负责将点击的用户跳转。 |  |
| <span id="af_ua"></span>af\_ua | 用户代理（User-agent） | 适用于以<Anchor target="_blank" href="/partners/zh/docs/redirecting-users-to-the-app-store">服务器到服务器（S2S）</Anchor>方式发送点击和展示的广告平台。<br /><br />**重要提示：** 请勿在客户端到服务器（C2S）链接中使用 `af_ua`。在 C2S 链接中使用 `af_ua` 可能会影响归因。<br /><br />user-agent 字符串按以下方式发送：<ol><li>URL 参数（URL-编码）</li><li>HTTP 请求头（Request Header，未编码）</li></ol>User-Agent 应在 **URL 参数和 HTTP 标头中完全一致**。<br /><br />**在 Android 中**，由于 Client Hints，user-agent 有时会被精简。这种情况下仍应发送该字段。<ul><li>**完整 user-agent 示例：**`Mozilla/5.0 (Linux; Android 12; Pixel 5) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.16 Mobile Safari/537.36`</li><li>**精简 user-agent 示例：**`Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.0.0 Mobile Safari/537.36`</li></ul>**在 iOS 中**，自 iOS 26 起会附加版本信息。<br />如下所示：<ul><li>**附加部分示例：**`Version/26.0.1 Mobile/15E148 Safari/604.1`</li><li>**完整 user-agent 示例：**<br />`Mozilla/5.0 (iPhone; CPU iPhone OS 16_4_1 like Mac OS X) AppleWebKit/8615.1.26.10.24 (KHTML, like Gecko) Mobile/20E252 Version/26.0.1 Mobile/15E148 Safari/604.1`</li></ul> |  |
| <span id="af_ip"></span>af\_ip | IP | 适用于以<Anchor target="_blank" href="/partners/zh/docs/redirecting-users-to-the-app-store">服务器到服务器</Anchor>方式发送点击和展示的广告平台。<br /><br />**重要提示：** 请勿在客户端到服务器（C2S）链接中使用 `af_ip`。在 C2S 链接中使用 `af_ip` 可能会影响归因。<br /><br />**设备 IP 地址**<br /><br />**推荐**：如有，请通过 `af_ip` 参数提供设备 IP。<br /><br />**备选**：如有，AppsFlyer 将使用 X-Forwarded-For 中的 IP。 |  |
| <span id="deprecated--af_os"></span>【已弃用】af\_os | OS 版本 | 【仅适用于 iOS】设备的操作系统版本。<br /><br />此参数已弃用，但 AppsFlyer 仍支持。推荐：请改用 af\_os\_version 参数。 |  |
| <span id="af_os_version"></span>af\_os\_version | OS 版本 | <ul><li>适用于以<Anchor target="_blank" href="/partners/zh/docs/redirecting-users-to-the-app-store">服务器到服务器</Anchor>方式发送点击和展示的广告平台。</li><li>设备的操作系统版本。<ul><li>Android：<ul><li>示例：12</li><li>对于精简的 user-agent（由于桌面端或 Android 上运行的浏览器使用 Chrome 110+ 引擎），广告平台必须使用 <Anchor target="_blank" href="https://web.dev/migrate-to-ua-ch/">Client Hints API</Anchor> 获取此值。</li><li>对于**未**精简的 user-agent，请使用以下正则表达式从 user-agent 字符串中提取 Android 操作系统版本：`(\d+(?:\.\d+)*);(?:\s..-..;)?\s(.+?(?=\)\|\s\w*\/))`。</li></ul></li><li>iOS：<ul><li>请包含完整的操作系统版本，以确保归因准确。例如：18.6.2</li></ul></li></ul></li></ul> |  |
| <span id="af_model"></span>af\_model | 设备型号 | <ul><li>适用于以<Anchor target="_blank" href="/partners/zh/docs/redirecting-users-to-the-app-store">服务器到服务器</Anchor>方式发送点击和展示的广告平台。</li><li>设备型号。<ul><li>Android：<ul><li>示例：Pixel 5</li><li>对于精简的 user-agent（由于桌面端或 Android 上运行的浏览器使用 Chrome 110+ 引擎），广告平台必须使用 <Anchor target="_blank" href="https://web.dev/migrate-to-ua-ch/">Client Hints API</Anchor> 获取此值。</li><li>对于**未**精简的 user-agent，请使用以下正则表达式从 user-agent 字符串中提取 Android 设备型号：`(\d+(?:\.\d+)*);(?:\s..-..;)?\s(.+?(?=\)\|\s\w*\/))`。</li></ul></li><li>iOS：<ul><li>请包含完整的设备型号标识符，以确保归因准确。例如：`iphone15,1`或 `ipad14,2`。</li></ul></li></ul></li></ul> |  |
| <span id="af_media_type"></span>af\_media\_type | 媒体类型 | 用于标记广告链接所在的媒体类型。分为以下两种：<ul><li>app：广告链接投放在应用中</li><li>web：广告链接投放在移动网页中</li></ul> |  |
| <span id="deep_link_sub110"></span>deep\_link\_sub1-10 | 不适用 | 其他的深度链接值。开发者在代码中实现这些值所需的行为。 |  |
| <span id="deep_link_value"></span>deep\_link\_value | 不适用 | 具体应用内内容的名称，用户点击链接后会跳转到相应页面。开发者在代码中实现 deep\_link\_value 的预期行为。 |  |
| <span id="af_og_title"></span>af\_og\_title | 不适用 | 在社交媒体上分享链接时，可使用开放图谱（Open Graph，简称 OG）标题来生成标题预览。 | 字符串限长 40 |
| <span id="af_og_description"></span>af\_og\_description | 不适用 | 在社交媒体上分享链接时，可使用开放图谱（Open Graph，简称 OG）描述来生成描述预览。 | 字符串限长 300 |
| <span id="af_og_image"></span>af\_og\_image | 不适用 | 在社交媒体上分享链接时，可使用开放图谱（Open Graph，简称 OG）图像来生成图像预览。 |  |

<div id="attribution-link-parametersretargeting-only" />

### 归因链接参数——仅限再营销

| 参数 | 原始数据中的字段名称 | 描述 | 字段类型及长度限制 |
| --- | --- | --- | --- |
| <span id="is_retargeting"></span>is\_retargeting | 是否为再营销（广告系列） | 所有再营销广告系列的点击 URL 都必须包含 `&is_retargeting=true`。  <br />如果不包括该参数或其值为 "false"，则 AF 会视其为拉新广告。 | 枚举，5 个字符 |
| <span id="af_reengagement_window"></span>af\_reengagement\_window | 再互动窗口 | 通过在归因链接中添加此参数，更改<Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide#reengagement-rules-and-windows">再互动归因窗口</Anchor>。<br /><br />可在以下范围内调整：<ul><li>1-90 天或 1-36 小时</li><li>Lifetime：表示再互动窗口不受限制。示例：`&af_reengagement_window=lifetime`</li></ul>默认值：30 天<br /><br />示例：`&af_reengagement_window=30d` 将再互动窗口设置为 30 天。 | 不适用 |

<div id="viewability-parameters" />

### 可见性参数

您还可以针对不同的广告类型发送相关的可见性参数，记录用户互动的详细情况。

| 参数 | 数值格式 | 描述 |
| --- | --- | --- |
| <span id="af_video_total_length"></span>af\_video\_total\_length | 秒 | 视频可能持续的总时间 |
| <span id="af_video_played_length"></span>af\_video\_played\_length | 秒 | 视频被观看了多少 |
| <span id="af_playable_played_length"></span>af\_playable\_played\_length | 秒 | 试玩元素完全加载后玩了多长时间 |
| <span id="af_ad_time_viewed"></span>af\_ad\_time\_viewed | 秒 | 广告展示时长 |
| <span id="af_ad_displayed_percent"></span>af\_ad\_displayed\_percent | % | 设备屏幕上可视广告单元的最大百分比 |
| <span id="af_audio_total_length"></span>af\_audio\_total\_length | 秒 | 音频总时长 |
| <span id="af_audio_played_length"></span>af\_audio\_played\_length | 秒 | 音频播放时长 |

<div id="android-specific-parameters" />

### 安卓专用参数

| 参数 | 原始数据中的字段名称 | 描述 | 字段类型 |
| --- | --- | --- | --- |
| <span id="advertising_id"></span>advertising\_id | 广告 ID | Google Advertising ID 需要广告平台支持 | 40 字符上限 |
| <span id="sha1_advertising_id"></span>sha1\_advertising\_id | 不适用 | 通过 SHA1 加密的 Google Advertising ID——需要广告平台支持 |  |
| <span id="md5_advertising_id"></span>md5\_advertising\_id | 不适用 | 通过 MD5 加密的 Google Advertising ID 需要广告平台支持 | 仅支持激活和再归因 |
| <span id="android_id"></span>android\_id | Android ID | 设备 Android\_id 需要广告平台支持 | 20 字符上限 |
| <span id="sha1_android_id"></span>sha1\_android\_id | 不适用 | 通过 SHA1 加密的设备 Android\_id 需要广告平台支持 |  |
| <span id="md5_android_id"></span>md5\_android\_id | 不适用 | 通过 MD5 加密的设备 Android\_id——需要广告平台支持 | 仅支持激活和再归因 |
| <span id="imei"></span>imei | IMEI | 设备 IMEI ID |  |
| <span id="sha1_imei"></span>sha1\_imei | 不适用 | 通过 SHA1 加密的设备 IMEI ID 需要广告平台支持 |  |
| <span id="md5_imei"></span>md5\_imei | 不适用 | 通过 MD5 加密的设备 IMEI ID 需要广告平台支持 |  |
| <span id="oaid"></span>oaid | OAID | Open Anonymous Device Identifier（开放匿名设备标识符） | Android SDK 4.10.3 及以上版本可用 |
| <span id="sha1_oaid"></span>sha1\_oaid | 不适用 | 通过 SHA1 加密的匿名设备标识符需要广告平台支持 | Android SDK 4.10.3 及以上版本可用 |
| <span id="md5_oaid"></span>md5\_oaid | 不适用 | 通过 MD5 加密的匿名设备标识符需要广告平台支持 | Android SDK 4.10.3 及以上版本可用 |
| <span id="af_android_url"></span>af\_android\_url | 不适用 | 将 Android 用户跳转到不同于 Google Play 应用页面的 URL。用于<Anchor target="_blank" href="/marketers/zh/docs/set-up-multi-store-android-attribution#查看多个商店数据单一应用面板-vs-多个应用面板">第三方应用商店</Anchor>。<br /><br />**注意：** 请参阅其他跳转参数的[特性与限制](/docs/about-link-structure-and-parameters#special-characters)。 |  |
| <span id="sha1_el"></span>sha1\_el | 不适用 | 用于桌面端到移动端归因——使用 SHA1 哈希处理的 email。需要广告平台支持 |  |
| <span id="fire_advertising_id"></span>fire\_advertising\_id | 不适用 | Amazon Fire 广告 ID |  |
| <span id="af_android_store_csl"></span>af\_android\_store\_csl | store\_product\_page | Google Console 中的自定义商店详情页（Custom Store Listing） | 字符串 |

<div id="ios-specific-parameters" />

### iOS 专用参数

| 参数 | 显示名称 | 描述 |
| --- | --- | --- |
| <span id="idfa"></span>idfa | IDFA | 全部大写。需要广告平台支持<br /><br />字段类型：限长 40 字符 |
| <span id="idfv"></span>idfv | IDFV | 全部大写。 |
| <span id="af_ios_url"></span>af\_ios\_url |  | 该参数用于落地页跳转，让 iOS 设备（iPhone 或 iPad）的用户跳转到 iTunes 应用页面以外的链接。<br /><br />**注意：** 请参阅其他跳转参数的[特性与限制](/docs/about-link-structure-and-parameters#special-characters)。 |
| <span id="af_ios_store_cpp"></span>af\_ios\_store\_cpp | store\_product\_page | Custom product page ID（自定义产品页面 ID，ppid）<br /><br />**注意：** 在原始数据和汇总报告中，af\_ios\_store\_cpp（自定义产品页面 ID）参数值会记录在点击中，但不会记录在展示中。 |
| <span id="af_ios_fallback--deprecated"></span>af\_ios\_fallback【已弃用】 | 不适用 | **已弃用**：用户将根据 <Anchor target="_blank" href="/marketers/zh/docs/uri-scheme-fallback-for-ios">iOS URI scheme 流程</Anchor>被跳转。 |
| <span id="sha1_idfa"></span>sha1\_idfa | 不适用 | 使用 SHA1 哈希处理的 IDFA。需要广告平台支持 |
| <span id="sha1_idfv"></span>sha1\_idfv | 不适用 | 通过 SHA1 加密的 IDFV。 |
| <span id="mac"></span>mac | 不适用 | 设备 MAC 地址。需要广告平台支持 |
| <span id="md5_idfa"></span>md5\_idfa | 不适用 | 通过 MD5 加密的 IDFA。 |
| <span id="md5_idfv"></span>md5\_idfv | 不适用 | 通过 MD5 加密的 IDFV。 |
| <span id="sha1_mac"></span>sha1\_mac | 不适用 | 使用 SHA1 哈希处理的设备 MAC 地址。需要广告平台支持 |

<div id="example" />

> 📄 **示例**
>
> ```http
> https://app.appsflyer.com/{app_id}/?pid=airpush_int&c=RedBanner&
> 	  af_siteid={publisher_id}&af_sub1=1.5&af_sub2=USD&af_sub3=burst_campaign
> ```

所有参数均可在<Anchor target="_blank" href="/marketers/zh/docs/raw-data-reporting-overview">安装报告</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/analytics-and-aggregate-reporting-apis">分析、报告和 API</Anchor> 中查看。

<div id="custom-parameters" />

### 自定义参数

除了默认的安卓和 iOS 专用参数外，您还可以使用自定义参数。如果您希望根据带来激活的归因链接定制用户体验和内容，这些自定义参数会对您有所帮助。

您可以按 `parameter=value` 格式向归因链接追加自定义参数。例如:

```http
https://app.appsflyer.com/com.greatapp?pid=networkx_int&c=winter&af_adset=coats&af_ad=cashmere&my_custom_param=my_custom_value
```

使用自定义参数时需注意以下两点：

* 自定义参数不会显示在原始数据中。
* 可通过<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/conversion-data">获取转化数据 SDK API</Anchor> 获取自定义参数。

<div id="partner-id-pid-parameter" />

<Accordion title="Partner ID（PID）参数">

在所有可用的归因链接参数中，PID 是必须配置的参数。 PID 是 AppsFlyer 分配的媒体渠道唯一标识符。

每个<Anchor target="_blank" href="http://appsflyer.com/partners">已对接合作伙伴</Anchor>都有一个唯一的 PID 值，以 *\_int* 后缀结尾。 使用 <Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">OneLink 链接</Anchor>时，只要不是已对接合作伙伴保留的值，您可以将 PID 设置为任意值。

<div id="note" />

> 📘 **注意**
>
> AppsFlyer 会拦截在邮件和短信等自定义媒体渠道中使用保留 <Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns#与appsflyer对接的srn">SRN</Anchor> 名称作为 PID 值的归因链接。 此限制**不**适用于 ASRN。

重要的已对接保留发行商 ID 示例：organic、googleadwords\_int（Google AdWords）、facebook\_int（Meta ads）和 twitter\_int（X Ads）。对于邮件、短信或信鸽等非对接来源，您可以使用任意名称。

<div id="avoid-common-pid-issues" />

#### 如何避免常见的 PID 问题：

* **一定要在归因链接中配置 PID，** 如果归因链接上没有 PID，用户会被自动归因到「None」媒体渠道，原始安装来源将丢失。
* **对于每个已对接来源**，请仅使用其指定的 PID，以确保其激活被正确归因。
* **对于自定义来源，请使用非对接合作伙伴的 PID。** 对于任何自定义媒体渠道（例如邮件、短信，甚至 Facebook 上的病毒式免费帖子），请使用其他非对接的 PID 值。例如 owned\_email、sms\_push，或与已对接合作伙伴名称不匹配的其他自定义标识符。
* <strong>请确保 PID 中的字符有效。</strong>如果归因链接中的 PID 参数包含以下任一字符 /&lt;>*&?\
  * 该点击或激活会显示在数据面板的 ***af\_invalid\_param*** 下
  * 归因链接无法得到归因
  * 点击中的深度链接功能无法正常生效

<div id="tip" />

> 👍 **提示**
>
> 请避免在 PID 值中使用空格，或确保在使用归因链接之前对其进行 URL 编码。

</Accordion>

<div id="site-id-parameter" />

<Accordion title="子渠道 ID 参数">

子渠道 ID 是投放广告的发行商的唯一标识符。即展示广告的网站或应用。广告平台会为每个发行商分配唯一的子渠道 ID。

此 ID 包含在归因链接中传递给 AppsFlyer 的 `af_siteid` 参数中，并可通过各种数据面板、报告选项和回传查看。

子渠道 ID 必须在归因链接中传递给 AppsFlyer，因为它：

* 这能让您清晰地了解该媒体的投放情况
* AppsFlyer 用它来识别并排除欺诈发行商和其他流量集群。

子渠道 ID 参数只包含投放广告的发行商的 ID。

如需包含其他信息，例如应用内的广告类型、位置或两者（如横幅、插屏或视频），请使用次级子渠道 ID 参数。

<div id="example-1" />

> 📄 **示例**
>
> 以下归因链接中包含：
>
> * `af_siteid`（子渠道 ID）：发行商 ID
> * `af_sub_siteid`（次级子渠道 ID）：其他 ID 信息（本例中为联盟来源和广告类型位置）
>
> `https://app.appsflyer.com/com.yourapp?pid=mediaName_int&clickid={clickid}&advertising_id={gaid}&af_siteid=1234&af_sub_siteid=ABCD_4567`
>
> 在示例链接中：
>
> * 1234 = 广告发行商 ID
> * ABCD = 发行商合作的联盟来源（子发行商）
> * 4567 = 应用内的广告类型位置，例如横幅、插屏或视频

<div id="faq-why-does-traffic-result-in-many-blocked-installs" />

#### **FAQ：为何流量中有很多被屏蔽的激活？**

激活被屏蔽可能是由以下原因导致的：

* **缺少子渠道 ID：** 点击 URL 中的 `af_siteid` 参数为空。发送空子渠道 ID 的互动，表示存在技术问题，或有人故意试图绕过欺诈检测机制。
* **多个子渠道 ID：** 同一个发行商通过多个点击 URL 发送，且使用了不同的子渠道 ID。这被视为掩盖真实发行商活动的欺诈行为，通常与<Anchor target="_blank" href="https://www.appsflyer.com/blog/click-flooding-detection-false-positive-challenge/">点击泛滥</Anchor>有关。
* **子渠道 ID 格式不正确：** 发送错误的格式，再加上其他欺诈迹象，可能导致不仅该特定发行商被拦截，更高层级的集群也被拦截，并可能影响该合作伙伴更大规模的活动。

为避免激活被拦截，请确保每个发行商只发送一个子渠道 ID 参数，如示例所示。

</Accordion>

<div id="levels-of-data-granularity" />

## 数据粒度级别

您最多可使用 4 个链接参数来剖析广告效果。

如果您在所有的活跃归因链接上使用了全部 4 个参数，就可以实现下列功能：

* 将所有的用户激活和事件都归因到具体的广告
* 您可以在汇总报告中分广告组、广告系列、广告平台来查看和比较所有广告的综合表现，以便在各层级优化投放
* 在原始数据报告和<Anchor target="_blank" href="/marketers/zh/docs/pivot-table-user-metrics">数据透视表</Anchor>中，对比所有媒体渠道的全部广告

参数名称如下：

* `媒体渠道（pid=）`
* `广告系列名称（c=）`
* `广告组（af_adset=）`
* `广告名称（af_ad=）`

<div id="example-2" />

> 📄 **示例**
>
> 以下归因链接运用了 4 种颗粒度，记录在“network”平台上投放的“winter”广告系列中”coats“广告组下的“cashmere”广告。
>
> ```http
> https://app.appsflyer.com/com.greatapp?pid=networkx_int&c=winter&
> af_adset=coats&af_ad=cashmere
> ```

<div id="frequently-asked-questions" />

## 常见问题

<div id="should-i-use-lower-or-upper-case-letters-for-parameters" />

<Accordion title="这些参数要用大写格式还是小写格式？">

大写小写都可以，但必须保持一致。如果您设置了包含大写或小写字符的自定义参数，请务必始终使用该参数。

举例来说，如果您设置了 pid=MyMediaSource，请确保您总是按照这样的大小写来使用该参数。如果您在一个归因链接上使用 pid=MyMediaSource，在另一个上使用 pid=mymediasource，数据可能会出现差异。归因链接中的其他参数设置也是同理。

</Accordion>

<div id="is-the-appsflyer-attribution-link-dynamic-or-static" />

<Accordion title="AppsFlyer 的归因链接是动态的还是静态的？">

归因链接可以是动态的，也可以是静态的。  
如何判断链接是动态的还是静态的？  
如果**归因链接包含参数**，则它是预先定义的长归因链接，因此是**静态的**。  
**只有短链接**（例如 `yourbrand.onelink.me/HaT8/r5c2b371`）用于自定义归因链接时，才是**动态的**。  
也就是说，如果您在对接渠道中使用了配置好的归因链接，或在自有媒体中使用了长链，那么就算您之后在 AppsFlyer 后台更改了该归因链接的值，投出去的链接也不会随之变化。如果要让更改生效，就必须使用更新后的长链。  
相反的，由于自有媒体的短链中不直接包含参数，因此用户与短链互动时，会跳转到 AppsFlyer 的服务器，这样当前的参数设置就会动态生效。

</Accordion>

<div id="what-is-this-play-store-error-message" />

<Accordion title="Google Play Store 的这条报错信息是什么意思？">

如果您在点击一条归因链接后收到以下报错消息：

<Image align="center" alt="TL_error_message.png" src="https://files.readme.io/03e509d3cbe68aa0621bb0f43ab113c25a8427e70826c5af5258f1fc9e3f3d36-360000002485.png" />

这是因为归因链接中包含 # 字符。例如:

```http
https://app.appsflyer.com/com.travelco?pid=globalwide_int&clickid=#reqid#
```

链接中的这类字符通常是宏，会被其他值动态取代。这种情况并不构成问题，您可以直接忽略该消息。

</Accordion>

<div id="what-are-subscriber-parameters-good-for" />

<Accordion title="Subscriber Parameters（自配参数）有什么用处？">

订阅者参数（Subscriber Parameters），即 af\_sub1、af\_sub2、……、af\_sub\_5，可用于记录任何有用的 KPI。您可以在原始数据报告中查看解析后的自配参数，以便对数据进行汇总或筛选。

<div id="example-3" />

> 📄 **示例**
>
> 一款名为 Luber 的打车应用有 3 种颜色的素材模板：蓝色、黄色和红色。 Luber 的移动营销人员 Linda 想要测试哪种颜色的模板能带来更多激活。为此，她在所有非 SRN 媒体渠道的所有蓝色广告的归因链接中添加 `&af_sub3=blue`。黄色和红色广告以此类推。然后 Linda 在原始数据报告里查看解析后的相关信息，就能分析出不同颜色广告的效果并找出转化率最高的那一个。

</Accordion>

<div id="what-limits-are-there-on-campaign-names" />

<Accordion title="广告系列名称有何限制？">

* 归因链接 URL 中广告系列名称的最大长度限制为 100 个字符。如果超出，广告系列名称将变为：`c_name_exceeded_max_length`
* 广告系列名称的不能以空格开头或结尾，否则会导致数据面板和报告的数据之间产生差异。

</Accordion>

<div id="traits-and-limitations" />

## 特性与限制

| 特性 | 备注 |
| --- | --- |
| <span id="special-characters"></span>特殊字符 | 参数键和值中不允许使用以下特殊字符（不适用于 redirect 和 af\_dp 参数）：;, *, !, @, #, ?, $, ^, :, &, ~, \`, =, +, ’, >, &lt;, /, \{, \}, %, ),( |
| <span id="redirection-parameters"></span>跳转参数 | <ul><li>请确保您的跳转域名已添加到<Anchor target="_blank" href="/marketers/zh/docs/set-up-your-domain-redirect-allowlist">跳转允许列表</Anchor>中。</li><li>跳转值必须是符合 <Anchor target="_blank" href="https://datatracker.ietf.org/doc/html/rfc1738">RFC 1738 标准</Anchor>的完整有效（且可公开访问）的网页 URL（https://[domain][optional-path]）；</li><li><Anchor target="_blank" href="https://en.wikipedia.org/wiki/URI_fragment">URI 片段标识符</Anchor>**不受支持**，不能用于跳转 URL（例如 #webpagesection，它会将用户向下滚动到文章中的特定部分）。</li></ul> |
| <span id="url-characteravailable"></span>链接长度限制 | URL 总长度不得超过 2000 个字符 |
| <span id="agencies"></span>安卓社交应用的 Webview 深度链接跳转 | 查看限制详情<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#android-social-apps-webview-deep-linking-redirection">此处</Anchor> |
| <span id="deep-linking-is-not-supported-in-the-android-naver-blog-app"></span>安卓版 Naver Blog 应用不支持深度链接 | Android 版 Naver Blog 应用不支持深度链接。用户会跳转到 Google Play Store 或相关链接指定的网页。 |
| <span id="a-popup-appears-when-clicking-on-a-uri-scheme-link-from-chrome-browser-on-ios"></span>iOS 用户在 Chrome 浏览器中点击带有 URI scheme 的链接后界面显示弹窗 | iOS 版的 Chrome 发生了更新。更新后，用户在 iOS 的 Chrome 中点击 URI scheme 链接时，界面会跳出弹窗，让用户确认是否要打开相关应用/跳转到 App Store。 |
| <span id="uri-scheme-validity-requirements"></span>URI scheme 有效性要求 | 我们建议使用符合 <Anchor target="_blank" href="https://www.rfc-editor.org/rfc/rfc3986#section-3.1">RFC 3986</Anchor> 的有效 URI scheme。不符合该标准的 URI scheme 无法调起应用，且用户在网页视图（web view）或其他网页环境中点击相关链接后会出现报错。 |
| <span id="telegram-webview-attribution"></span>Telegram WebView 归因 | 查看限制详情<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#telegram-webview">此处</Anchor> |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A7%88 01H8GN1XXC5T2ENFHBK0G4WQ1P=%E6%A6%82%E8%A7%88 01JENAANV4KTRF882JMEM5N91A=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA attribution-link-parameters=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0 01H8GN1XXDX1XMQ1GJTHCP425D=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0 attribution-link-parameters%E2%80%94ua-and-retargeting=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E8%8E%B7%E5%AE%A2%E5%8F%8A%E5%86%8D%E8%90%A5%E9%94%80 01H8GN1XXDEWPB2MPP3KJVPRJV=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E8%8E%B7%E5%AE%A2%E5%8F%8A%E5%86%8D%E8%90%A5%E9%94%80 af_sub%5Bn%5D%C2%A0%0An15-example-af_sub1=af_sub-n-n15-example-af_sub1 %5Bdeprecated%5D-af_os=deprecated--af_os attribution-link-parameters%E2%80%94retargeting-only=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E4%BB%85%E9%99%90%E5%86%8D%E8%90%A5%E9%94%80 01H8GN1XXD9X7CWZJN43PSS94R=%E5%BD%92%E5%9B%A0%E9%93%BE%E6%8E%A5%E5%8F%82%E6%95%B0%E4%BB%85%E9%99%90%E5%86%8D%E8%90%A5%E9%94%80 viewability-parameters=%E5%8F%AF%E8%A7%81%E6%80%A7%E5%8F%82%E6%95%B0 01H8GN1XXETQEYT39F05ZYX4E2=%E5%8F%AF%E8%A7%81%E6%80%A7%E5%8F%82%E6%95%B0 androidspecific-parameters=%E5%AE%89%E5%8D%93%E4%B8%93%E7%94%A8%E5%8F%82%E6%95%B0 01H8GN1XXEE9RGSB1H72H025Z4=%E5%AE%89%E5%8D%93%E4%B8%93%E7%94%A8%E5%8F%82%E6%95%B0 iosspecific-parameters=ios-%E4%B8%93%E7%94%A8%E5%8F%82%E6%95%B0 01H8GN1XXESJ9VE3W8CYKRFFYX=ios-%E4%B8%93%E7%94%A8%E5%8F%82%E6%95%B0 af_ios_fallback-%5Bdeprecated%5D=af_ios_fallback--deprecated 01H8GN1XXEFRSQSERTB6ARC773=%E7%A4%BA%E4%BE%8B custom-parameters=%E8%87%AA%E5%AE%9A%E4%B9%89%E5%8F%82%E6%95%B0 01H8GN1XXEB58JN4SV9HX1ZV6S=%E8%87%AA%E5%AE%9A%E4%B9%89%E5%8F%82%E6%95%B0 01H8GN1XXE8EXMMKDZMJ2WNNH5=partner-id-pid-parameter h_01JRX48BX8W9V9XWPB1DSG4H8Y=%E6%B3%A8%E6%84%8F avoid-common-pid-issues=%E5%A6%82%E4%BD%95%E9%81%BF%E5%85%8D%E5%B8%B8%E8%A7%81%E7%9A%84-pid-%E9%97%AE%E9%A2%98 01H8GN1XXEXTGC4M8AMJ256Q9G=%E5%A6%82%E4%BD%95%E9%81%BF%E5%85%8D%E5%B8%B8%E8%A7%81%E7%9A%84-pid-%E9%97%AE%E9%A2%98 01H8GN1XXEGNVX9GM5JYBMBGCF=%E6%8F%90%E7%A4%BA 01H8GN1XXEVG65YP782CM37RES=site-id-parameter 01H8GN1XXED2MVSNRXN11KZ955=%E7%A4%BA%E4%BE%8B-1 faq-why-does-traffic-result-in-many-blocked-installs=faq%E4%B8%BA%E4%BD%95%E6%B5%81%E9%87%8F%E4%B8%AD%E6%9C%89%E5%BE%88%E5%A4%9A%E8%A2%AB%E5%B1%8F%E8%94%BD%E7%9A%84%E6%BF%80%E6%B4%BB 01H8GN1XXEK0G9TDW8WHWM17HK=faq%E4%B8%BA%E4%BD%95%E6%B5%81%E9%87%8F%E4%B8%AD%E6%9C%89%E5%BE%88%E5%A4%9A%E8%A2%AB%E5%B1%8F%E8%94%BD%E7%9A%84%E6%BF%80%E6%B4%BB levels-of-data-granularity=%E6%95%B0%E6%8D%AE%E7%B2%92%E5%BA%A6%E7%BA%A7%E5%88%AB 01H8GN1XXE4RF9J0APAAKD1WEG=%E6%95%B0%E6%8D%AE%E7%B2%92%E5%BA%A6%E7%BA%A7%E5%88%AB 01H8GN1XXEHPFKX7V0RRW2MH2G=%E7%A4%BA%E4%BE%8B-2 frequently-asked-questions=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01HN0JW166VHR33T8VVVY47F9P=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 01H8GN1XXEND9X8YVRQE1YFA5W=should-i-use-lower-or-upper-case-letters-for-parameters 01H8GN1XXER749PH4Z14A7AJ0F=is-the-appsflyer-attribution-link-dynamic-or-static 01H8GN1XXEPQTY0XNW6EZSA9ZN=what-is-this-play-store-error-message 01H8GN1XXFYAFYFX9MNBP6D35B=what-are-subscriber-parameters-good-for 01H8GN1XXFEFA498J22GRF5F8G=%E7%A4%BA%E4%BE%8B-3 01H8GN1XXFS1DFS3HAHVTVG93A=what-limits-are-there-on-campaign-names traits-and-limitations=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01HN0JW166WH76A5SM293PGKX6=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6" />
