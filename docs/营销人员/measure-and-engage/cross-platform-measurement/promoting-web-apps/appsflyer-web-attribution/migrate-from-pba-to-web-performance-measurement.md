---
title: 从 PBA 迁移至网页端效果衡量
metadata:
  keywords:
    - Developers
    - Marketers
    - Web Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
  created_at: '2026-07-26T11:53:06Z'
  edited_at: '2026-12-03T12:57:02Z'
  id: 49156441281425
  locale: zh-cn
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/zh-cn/articles/49156441281425
---
> **At a glance:** 基于用户的归因（PBA）将由 AppsFlyer 升级后的网页端衡量解决方案网页端效果衡量取代。本文将介绍此次升级涉及的变化、迁移步骤，以及报表和服务器对接所涉及的完整字段映射关系。

<div id="why-were-upgrading-your-web-measurement" />

## 为什么要升级网页端效果衡量

网页端效果衡量的重要性日益凸显。您的网站承载着大量用户转化，也是用户开启移动应用增长之旅的起点。它不只是一个落地页，更是一套完整的用户获取转化链路，涵盖测验流程、个性化引导、付费墙和 Web 商店等环节。这些环节往往能够以更低的获客成本吸引意向更高的用户。

AppsFlyer 正在提升网页端效果衡量能力，使其达到与移动端同等的专业水准。原有的网页端产品 People-Based Attribution (PBA) 将由全新的网页端效果衡量（Web Performance Measurement）取代。新产品基于 AppsFlyer 核心归因引擎和统一数据模型构建。它不仅涵盖 PBA 现有的全部功能，还带来以下优势：

* **统一的数据来源**：在同一平台集中衡量网页端和移动应用效果，并整合成本汇总、优化回传和广告素材优化功能。
* **更科学的预算决策**：灵活配置归因方式，使其符合您的业务逻辑，从而将更多预算投向真正有效的广告活动。
* **提升广告支出回报率（ROAS）**：向广告平台回传更丰富的优化数据，并通过完整的服务器端配置衡量更多转化事件，帮助广告平台利用更全面的信号优化投放。
* **准确衡量跨平台投资回报**：追踪用户在网页、应用及其他平台上的完整旅程，全面衡量跨平台投资回报。
* **简化报表，统一数据视图**：通过一个面板和一套数据报表查看所有平台的效果数据，数据每小时更新一次。

> 📘 **Note**
>
> 您无需更换 Web SDK。网页端效果衡量沿用现有 SDK，无需修改网站代码。其他迁移工作的具体内容则取决于您目前获取数据的方式，包括通过面板、Data Locker 还是服务器到服务器（S2S）API 获取数据。

<div id="comparing-pba-and-web-performance-measurement" />

## PBA 与网页端效果衡量对比

本节将从整体功能和流量来源识别两个方面，对比 PBA 与网页端效果衡量。

<div id="web-performance-measurement-vs-pba" />

### 网页端效果衡量与 PBA 的功能对比

下表从数据、报表和归因等方面对比了 PBA 与网页端效果衡量的功能。

<table><tbody><tr><td>功能</td><td>说明</td><td>PBA</td><td>网页端效果衡量</td></tr><tr><td colspan="4"><strong>数据</strong></td></tr><tr><td>数据更新时效</td><td>数据多久后可用于报表分析</td><td> <span>✗</span> 每日更新</td><td> <span>✓</span> 每小时生成报表，数据延迟约 2 小时</td></tr><tr><td>数据模型</td><td>是否与移动端归因数据采用一致的数据结构</td><td> <span>✗</span> 与移动端不同</td><td> <span>✓</span> 与移动端保持一致，便于关联和分析</td></tr><tr><td colspan="4"><strong>报表</strong></td></tr><tr><td>活动面板</td><td>基于事件发生时间展示数据的面板</td><td> <span>✓</span> 支持</td><td> <span>✓</span> 支持</td></tr><tr><td>Cohort 面板</td><td>按获客批次分析用户群组随时间变化的效果</td><td> <span>✗</span> 不支持</td><td> <span>✓</span> 支持</td></tr><tr><td>Data Locker 原始数据</td><td>通过 Data Locker 导出原始归因数据</td><td> <span>✓</span> 支持</td><td> <span>✓</span> 支持</td></tr><tr><td>广告级数据粒度</td><td>报表是否支持从广告活动细分到广告层级</td><td> <span>✗</span> 仅面板支持，原始数据不支持</td><td> <span>✓</span> 面板和原始数据均支持完整的广告活动层级细分</td></tr><tr><td>跨平台 LTV</td><td>关联网页端和移动端用户旅程，统一计算用户生命周期价值（LTV）</td><td> <span>✗</span> 不支持</td><td> <span>✓</span> 支持</td></tr><tr><td colspan="4"><strong>成本与优化信号</strong></td></tr><tr><td>网页端广告成本</td><td>获取并展示网页端广告活动的投放成本</td><td> <span>✗</span> 不支持</td><td> <span>✓</span> 支持</td></tr><tr><td>优化回传</td><td>向广告平台回传优化信号</td><td> <span>✗</span> 不支持</td><td> <span>✓</span> 支持</td></tr><tr><td colspan="4"><strong>实施配置</strong></td></tr><tr><td>Web SDK</td><td>用于衡量网页访问和事件的客户端 SDK</td><td> <span>✓</span> 支持</td><td> <span>✓</span> 沿用相同 SDK，无需修改代码</td></tr><tr><td>S2S 支持</td><td>通过完整的服务器端方案衡量访问和事件</td><td> <span>✗</span> 仅支持事件</td><td> <span>✓</span> 支持事件和访问。可实现完整的服务器端配置。</td></tr><tr><td colspan="4"><strong>归因引擎</strong></td></tr><tr><td>归因窗口</td><td>可配置回溯窗口、归因窗口、再互动窗口和非活跃窗口</td><td> <span>✗</span> 仅支持点击回溯窗口</td><td> <span>✓</span> 支持 5 种可配置窗口，提供完整控制权</td></tr><tr><td>自定义 UA 事件</td><td>除首次访问外，可自定义用于判定用户获取（UA）的事件</td><td> <span>✗</span> 仅支持首次访问</td><td> <span>✓</span> 支持任意自定义事件，例如注册、购买</td></tr><tr><td>UA 与再营销</td><td>分别归因新用户获取和再互动</td><td> <span>✗</span> 无 UA 概念，事件归因于最后一次触点</td><td> <span>✓</span> 提供独立的 UA 和再营销视图，并支持双重归因</td></tr></tbody></table>

<div id="traffic-source-resolution-pba-vs-web-performance-measurement" />

### 流量来源识别：PBA 与网页端效果衡量的区别

如果您发现媒体资源、渠道或广告活动的报表数据与 PBA 中的结果不同，原因如下。两种产品采用相同的基本识别方式：根据网页访问时的 URL 参数和引荐来源，按照优先级列表依次匹配流量来源，并以第一个匹配成功的结果为准。不过，部分识别规则已发生变化，因此报表中显示的流量来源数据也可能有所不同。具体规则请参阅：<Anchor target="_blank" href="/marketers/zh/docs/pba-media-source-attribution-rules">PBA 媒体资源归因规则</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/about-traffic-source-resolution">关于流量来源识别</Anchor>。

<Accordion title="媒体资源值更名">

| 触发条件 | PBA 值 | 新值 |
| --- | --- | --- |
| Google 展示广告/视频广告（utm\_source=Google + utm\_medium= cpm / display/banner/video/listing） | `doubleclick_int` | `dv360_int` |
| 通过 UTM 识别的 Twitter（twitter + cpc） | X Ads | Twitter |

网页端效果衡量还会将更多 PID 值映射为显示名称，例如将 `iossearchads_int` 映射为 Apple Search Ads、`metweb_int` 映射为 Facebook Ads、`twitterweb_int` 映射为 Twitter、`tiktokweb_int` 映射为 `tiktokglobal_int`、`snapweb_int` 映射为 `snapchat_int`。基于旧原始值创建的报表需要适配新值。

在网页端效果衡量中，普通网站引荐流量的域名后缀会被保留。例如，来自 `m.facebook.com` 的引荐流量会解析为 `facebook.com`，来自 `shop.example.co.uk` 的引荐流量会解析为 `example.co.uk`。针对搜索、AI 问答、电子邮件和广告的特定引荐来源映射优先级更高。

</Accordion>

<Accordion title="点击 ID 覆盖范围扩大，且不再支持 dclid">

PBA 可识别三个点击 ID：`gclid` 对应 `googleadwords_int`，`dclid` 对应 `doubleclick_int`，`msclkid` 对应 `bingsearch_int`。

网页端效果衡量可识别更多点击 ID：将 `gclid`/`wbraid`/`gbraid` 识别为 `googleadwords_int`，将 `msclkid` 识别为 `bingsearch_int`，将 `twclid` 识别为 Twitter，将 `vmcid` 识别为 `yahoogemini_int`，将 `sccid` 识别为 `snapchat_int`，将 `li_fat_id` 识别为 `linkedin_int`，将 `ttclid` 识别为 `tiktokglobal_int`，将 `tbclid` 识别为 `taboola_int`，将 `ob_click_id`/`dicbo` 识别为 `outbrain_int`，将 `yclid` 识别为 `yandex_int`，将 `rdt_cid` 识别为 `reddit_int`。

> 🚧 **Important**
>
> 两项行为变更：不再单独使用 dclid 识别流量来源（PBA 曾将其识别为 doubleclick\_int），并且明确不使用 fbclid。

</Accordion>

<Accordion title="UTM 自定义规则覆盖范围扩大">

网页端效果衡量中的自定义 `utm_source` + `utm_medium` 映射覆盖范围更广：相比 PBA 仅支持单一 medium 值的规则，新版支持更多 medium 同义值（paid、paid\_search、paid-search 等），并新增对 TikTok、Snapchat 和 Pinterest 的支持。如果没有匹配的自定义规则，两者都会回退到原始 `utm_source` 值。

</Accordion>

<Accordion title="渠道">

网页端效果衡量为来自社交平台和 AI 助手的付费流量与自然流量分别设置渠道。其他类别包括电子邮件、消息传递、自然搜索、视频、引荐流量、直接流量和付费广告。

识别出媒体资源后，您还可以在广告活动链接中添加 `af_channel`，使用自定义渠道名称。请参阅<Anchor target="_blank" href="/marketers/zh/docs/about-traffic-source-resolution#步骤-4渠道分类">完整渠道列表和自定义渠道说明</Anchor>。

</Accordion>

<div id="migrate-to-web-performance-measurement" />

## 迁移至网页端效果衡量

迁移包含一个所有用户都必须完成的步骤。然后，根据您的 PBA 配置完成适用的步骤。

> 📘 **Note**
>
> **预计数据会有差异（适用于所有用户）**
>
> PBA 的数据与迁移后获得的数据不会完全一致。网页端效果衡量的归因逻辑更加先进、灵活。 PBA 采用自有的媒体资源归因规则，而网页端效果衡量采用改进后的流量来源识别方式。如需了解预期取值，请参阅下文「流量来源识别：PBA 与网页端效果衡量的区别」。会话记录逻辑本身没有变化；一次会话仍按 30 分钟的活动时间计算，这也是行业标准。

<div id="step-1-create-a-web-app-required-everyone" />

### 第 1 步。创建网页应用（必需步骤，适用于所有用户）

1. <Anchor target="_blank" href="/marketers/zh/docs/adding-an-app-to-appsflyer#web">创建新的网页应用</Anchor>，并在 **Web SDK ID** 字段中选择您现有的网页端 Dev Key。这样无需修改代码，您网站的现有代码也能照常运行。
2. 在新应用中<Anchor target="_blank" href="/marketers/zh/docs/configure-web-performance-measurement-settings">配置归因设置</Anchor>。

<div id="step-2-if-you-send-events-through-the-s2s-api" />

### 第 2 步。如果您通过 S2S API 发送事件

迁移至新的 S2S API：

1. 参阅[从 PBA Web-S2S 迁移至新版 S2S API](#从-pba-web-s2s-迁移至新版-s2s-api)，了解新 API 与当前 PBA S2S 对接方式在端点、身份验证和载荷字段方面的区别。
2. 为网页端效果衡量配置<Anchor target="_blank" href="/marketers/zh/docs/server-to-server-s2s-api-for-web-performance-measurement">新版 S2S API</Anchor>。
3. 更新您的服务器端对接，将数据发送到新的端点。

<div id="step-3-if-you-consume-pbas-raw-data-reports" />

### 第 3 步。如果您使用 PBA 的原始数据报表

改用新的 Data Locker 报表。 End User Events（最终用户事件）报表将取代<Anchor target="_blank" href="/marketers/zh/docs/pba-raw-data-reports">PBA 的网站访问和网站事件报表</Anchor>。

1. 确认您已开通 Data Locker。如果尚未开通，您需要将其添加到您的账户中或购买。
2. 参阅[原始数据字段映射](#原始数据字段映射)，了解完整的字段级映射，以及已重命名、重新定义或弃用的字段。
3. 按照<Anchor target="_blank" href="/marketers/zh/docs/export-web-performance-measurement-report-data-from-data-locker">从 Data Locker 导出 AppsFlyer 网页归因报表数据</Anchor>中的说明，启用新报表。
4. 更新 BI/ETL 配置，使其指向新报表的位置和字段。无论事件是通过 SDK 还是 S2S 传入，均适用此操作；两种方式传入的事件都会进入同一份原始数据报表。

<div id="step-4-if-you-use-the-pba-brand-bundle-for-cross-platform-reporting" />

### 第 4 步。如果您使用 PBA 品牌套件生成跨平台报表

1. <Anchor target="_blank" href="/marketers/zh/docs/product-line-group-apps-for-cross-platform-attribution">创建产品线</Anchor>。
2. 将网页应用与其他应用归入该产品线，以启用<Anchor target="_blank" href="/marketers/zh/docs/beta-user-based-cross-platform-attribution">跨平台用户 LTV 报表</Anchor>。

<div id="capabilities-being-discontinued" />

## 即将停止支持的功能

| 功能 | 具体变化 | 说明 |
| --- | --- | --- |
| 转化路径 | 已弃用。 | 不适用 |
| 网页端助攻安装（将归因贡献分配给协助促成后续移动应用安装的网页端广告活动） | 不再提供专门的「网页端助攻安装」视图。 | 通过智能脚本和智能横幅衡量网页到应用的用户旅程。跨平台报表可提供类似的分析，但并不完全相同。与 PBA 一样，它基于客户用户标识符（CUID）：<ul><li>此前归为自然安装、但获得网页端广告活动助攻的安装，现在会显示为非自然的用户获取。这些并不属于助攻，网页端广告活动才是获客来源。</li><li>助攻非自然安装的网页端广告活动：网页端广告活动计为用户获取，移动端安装计为跨平台再营销。</li></ul> |
| 追溯重算 | 除默认的 30 分钟延迟外，不进行追溯重算。 | 归因会延迟 30 分钟后才最终确定，以便用户在此窗口期内表明自己的身份。 |
| 原始数据字段 | 网页端不再使用与移动应用相关的字段。部分字段更名，部分字段值发生变化。 | 如需查看完整的字段映射，请参阅[原始数据字段映射](#原始数据字段映射)。 |
| 延迟到达的 S2S 事件 | 如果事件在其发生当日的 UTC 日期结束后超过 30 分钟才到达，系统仍会接收，但会将事件时间替换为 AppsFlyer 接收该事件的时间。 | 实时发送事件，最好在事件发生后 30 分钟内发送，不要将事件汇总后每天上传一次。准确归因取决于系统能否在事件发生后尽快接收到事件。这使网页端的行为与现有移动端行为保持一致。 |

<div id="raw-data-field-mapping" />

## 原始数据字段映射

如果您已在使用 PBA 的网站访问和网站事件原始数据报表，相关变化如下。报表将迁移至 Data Locker。以下参照<Anchor target="_blank" href="/marketers/zh/docs/pba-raw-data-reports">PBA 原始数据报表</Anchor>，列出与新版 End User Events 报表之间完整的逐字段映射关系。

> 📘 **Note**
>
> 所有平台的原始数据和跨平台报表只能通过 Data Locker 获取。如果您尚未开通 Data Locker，请参阅上文的第 3 步或第 4 步。

* **无变化**，字段名称和数据均保持不变。
* **已重命名**，数据不变，列名已更新。
* **已重新定义**，名称相同或相近，但数据或值格式已变化（再次使用前需仔细核对）。
* **已弃用**，新报表中没有对应字段。

| 字段名称 | 说明 | 状态 | 新字段／备注 |
| --- | --- | --- | --- |
| `advertising_id` | 广告 ID（GAID） | 已弃用 | 移动端或设备的广告 ID，在 PBA 中跨平台关联。跨平台 LTV 报表和用户旅程报表均基于 CUID，不使用此字段。 |
| `af_web_id` | Web SDK 发送的 Cookie ID | 已重命名 | `appsflyer_id_value`，仍是同一个网页 Cookie。 |
| `amazon_aid` | Amazon Fire TV 广告 ID | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `android_id` | Android 设备 ID | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `app_id` | 最近安装的应用 ID | 已弃用 | 移动端跨平台字段。新报表中的网页应用标识符是 `unified_app_id`（「website-`{domain}`」），二者概念不同。 |
| `app_name` | 最近安装的应用名称 | 无变化 | `app_name`。 |
| `app_version` | 最近安装的应用版本 | 已弃用 | 移动端跨平台字段，与网页端无关。 |
| `appsflyer_id` | AppsFlyer（安装）ID | 已弃用 | 移动端安装 ID。新的 `appsflyer_id_value` 是网页 Cookie（`af_web_id`），是一个独立的标识符。 |
| `attributed_touch_time` | （归因）网页访问的时间戳 | 已重命名 | `event_time__attribution`，即归因触点（互动）的时间。 |
| `attributed_touch_type` | 触点类型，始终为「网页访问」 | 已弃用 | PBA 中的固定值。访问与事件的区分现位于 `end_user_event_type` 中（SESSION / IN\_APP）。 |
| `bundle_id` | PBA 品牌套件 ID | 已弃用 | 在跨平台报表中，已由产品线（Product Line）分组（网页端和移动应用）取代。 |
| `campaign` | 归因于网页访问 | 已重命名 | `campaign_name`。 |
| `campaign_id` | 归因于网页访问 | 无变化 | `campaign_id`。 |
| `city` | 通过 IP 地址解析 | 无变化 | `city`。 |
| `country_code` | 通过 IP 地址解析 | 无变化 | `country_code`。 |
| `customer_user_id` | 客户用户标识符（CUID） | 无变化 | `customer_user_id`。 |
| `device_type` | 设备类型 | 已重命名 | `device_category`，取值不同（「Desktop」与「MOBILE\_PHONE」/「TV」）。 |
| `dma` | 通过 IP 地址解析 | 无变化 | `dma`。 |
| `event_name` | 访问：始终为「website visit」。事件：发送的事件名称 | 重新定义 | 访问时为空（PBA 写入的是「website visit」）。事件保持不变。 |
| `event_revenue` | 以购买货币计价的事件收入金额 | 已重命名 | `revenue_value_original`。 |
| `event_revenue_currency` | `event_revenue` 对应的 3 位货币代码 | 已重命名 | `revenue_currency_original`。 |
| `event_revenue_usd` | 换算为美元的 `event_revenue` | 已重命名 | `revenue_usd`。 |
| `event_source` | Web SDK 或 Server-to-server | 无变化 | `event_source`。 |
| `event_time` | 访问：访问时间。事件：事件发生时间 | 无变化 | `event_time`。 |
| `event_type` | 标准事件/转化事件/网页访问 | 重新定义 | 转化事件标记已不存在。访问与事件的区分位于 `end_user_event_type` 中（SESSION / IN\_APP）。 |
| `event_url` | 事件发生所在网页的 URL（访问记录中等同于 Original URL） | 无变化 | `event_url`，现在也是读取 URL 查询参数（UTM 等）的主要字段。 |
| `event_value` | 事件：以 JSON 格式表示的事件详情。访问：null | 无变化 | `event_value`。 |
| `idfa` | 广告标识符 | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `idfv` | 广告标识符 | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `imei` | 设备标识符 | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `install_time` | 最近一次应用安装时间 | 已弃用 | 移动端跨平台字段。网页用户获取（转化）时间为 `event_time__conversion`，二者概念不同。 |
| `ip` | 访客 IP 地址 | 已重命名 | `ip_address_value`，值相同，另有 `ip_address_type` 表示哈希方法。 |
| `language` | 由用户代理报表（例如「English」） | 已重新定义 | `language`，值格式改为 ISO 639-1 语言代码加国家/地区代码。 |
| `media_channel` | 归因于网页访问（「广告」） | 已重命名 | `channel`，取值不同。 |
| `media_source` | 归因于网站访问 | 无变化 | `media_source`。 |
| `media_type` | 归因于网页访问（「付费」） | 已弃用 | 网页端数据中为空。自然流量与付费流量的区分现由 `is_organic` 布尔值决定。 |
| `oaid` | 广告标识符 | 已弃用 | 移动端或设备 ID，与网页端无关。 |
| `original_url` | 归因访问期间用于将用户重定向的 URL | 已重命名 | 已合并至 `event_url`（在访问记录中，`event_url` 等于原始 URL）。独立列已移除。 |
| `platform` | 平台（「macOS」「Windows」） | 已重新定义 | 平台始终为「WEBSITE」。操作系统信息已移至 `os_version` / `user_agent`。 |
| `postal_code` | 根据 IP 地址解析 | 无变化 | `postal_code`。 |
| `query_params` | 跳转 URL 上的查询参数，采用 JSON 格式 | 已弃用 | 原始查询字符串位于 `event_url` 中。已移除解析后的 JSON 列。 |
| `referrer` | 归因网页访问的 HTTP 引荐来源 | 已重命名 | `http_referrer`。 |
| `region` | 根据 IP 地址解析（「NA」） | 已重命名 | `continent`，洲代码，例如「NA」。 |
| `state` | 根据 IP 地址解析 | 无变化 | `state`。 |

<Accordion title="Data Locker ETL 迁移的即用型编程智能体提示词">

为便于此次迁移，我们为您的 AI 编程智能体（如 Claude Code、Cursor 或类似工具）准备了一份即用型提示词。授予智能体访问您现有 ETL 代码的权限，然后粘贴以下提示词；其中包含完整的字段映射和所有行为差异。该提示词会引导智能体了解您当前的数据管道，并针对新报表重建管道。

```
您正在将 ETL 管道从 AppsFlyer 旧版 PBA Data Locker 原始数据报表（Website visits + Website events）迁移到 AppsFlyer 网页端效果衡量 Data Locker 报表（End User Events）。本提示词包含您需要的全部信息：结构变更、完整的逐字段映射以及验证步骤。请勿猜测本文未说明的内容；如有不明确之处，请向我询问。

## 步骤 1：了解当前管道

编写任何代码之前，请先检查现有代码库并列出清单：
1. 我们使用了哪些 PBA 报表（Website visits、Website events，或两者），以及它们是在哪里导入的。
2. 我们使用的每个 PBA 字段，以及每个字段在下游的使用位置（转换、关联、面板、提醒、导出）。
3. 数据加载频率及调度所依据的假设（PBA 每日交付数据）。
4. 用于区分或关联访问行与事件行的所有逻辑。
5. 任何基于 PBA 字段值设置的筛选条件、分组或硬编码值（例如 media_source 名称、渠道标签、event_type 和 platform 值）。

向我展示这份清单，待我确认后再继续。

## 步骤 2：向我提出以下问题

1. 新的 End User Events 报表是否已在 Data Locker 中启用（需在 AppsFlyer 界面中启用）？如果尚未启用，我需要先启用该报表。
2. 我们新网页应用的统一应用 ID（Unified App ID）是什么？格式："website-{domain}"（例如 website-www.example.com）。如果我不知道，我会先从 AppsFlyer 面板中获取，然后再继续。
3. 我们需要设置一段并行运行期（新旧管道同时运行并对比输出），还是直接切换？建议并行运行。
4. 新管道是否还应使用 Conversions 报表（唯一的归因实例，没有重复行），或跨平台 End User Events 报表（按 CUID 去重，包含网页端和移动端的用户层级数据）？默认范围为平台层级的 End User Events 报表，它是 PBA 报表的直接替代。

## 需要纳入设计考量的结构变更

1. **用一份报表取代两份。** PBA 将访问和事件分别放在两份报表中。新的 End User Events 报表同时包含两者：访问对应 end_user_event_type = 'SESSION' 的行，事件对应 end_user_event_type = 'IN_APP' 的行。只有 IN_APP 行包含有效的 event_name；SESSION 行的 event_name 为空（PBA 在此处写入的是 "website visit"）。
2. **跨平台使用同一数据结构。** 网站、移动端、CTV 和 PC 共用这份报表。始终使用 platform = 'WEBSITE' 进行筛选，以单独获取网页端数据。
3. **双重归因，需要去重。** 同一操作可能出现两次：一行记录主要归因，另一行记录次要归因（归于原始获客来源，用于获客视角的 LTV）。默认使用 is_primary_attribution = true 进行筛选，避免重复计数。只有在使用 conversion_type 专门分析获客视角与再营销视角时，才移除此筛选条件。
4. **由每日更新改为每小时更新。** 新报表每小时交付一次，数据延迟约 2 小时。围绕每小时批次而非每日交付来重新设计增量加载。
5. **自然流量与付费流量。** PBA 的 media_type（"Paid"）已不再提供。使用 is_organic 布尔值；切勿根据 media_source 推断自然流量或付费流量。
6. **用户计数。** 使用 COALESCE(customer_user_id, appsflyer_id_value) 统计并关联用户：优先使用稳定的客户用户 ID，以基于 Cookie 的 ID 作为备选。
7. **空值。** STRING 字段为 ''，NUMERIC 字段为 NULL。

## 逐字段映射（PBA → End User Events）

状态说明：无变化 = 字段名称和数据均相同。已重命名 = 数据相同，列名为新名称。已重新定义 = 数据或值格式发生变化（需谨慎处理）。已弃用 = 无对应字段。

| PBA 字段 | 状态 | 新字段/处理方式 |
|---|---|---|
| advertising_id | 已弃用 | 移动端/设备 ID。跨平台报表基于 CUID，请移除此字段。 |
| af_web_id | 已重命名 | appsflyer_id_value，同一个网页 Cookie。 |
| amazon_aid | 已弃用 | 移动端/设备 ID，与网页端无关。 |
| android_id | 已弃用 | 移动端/设备 ID，与网页端无关。 |
| app_id | 已弃用 | 移动端跨平台字段。新的网页应用标识符为 unified_app_id（"website-{domain}"），这是另一个概念，并非重命名。 |
| app_name | 无变化 | app_name。 |
| app_version | 已弃用 | 移动端跨平台字段。 |
| appsflyer_id | 已弃用 | 移动端安装 ID。注意：新的 appsflyer_id_value 对应网站 Cookie（PBA 的 af_web_id），而不是此字段。 |
| attributed_touch_time | 已重命名 | event_time__attribution。 |
| attributed_touch_type | 已弃用 | 原为常量。现在通过 end_user_event_type 区分网站访问和事件。 |
| bundle_id | 已弃用 | 已由跨平台报表中的产品线（Product Line）分组取代。 |
| campaign | 已重命名 | campaign_name。 |
| campaign_id | 无变化 | campaign_id。 |
| city | 无变化 | city。 |
| country_code | 无变化 | country_code。 |
| customer_user_id | 无变化 | customer_user_id。 |
| device_type | 已重命名，且取值变化 | device_category，取值不同（例如，"Desktop" → "MOBILE_PHONE" / "TV" 等取值）。请更新所有依赖这些取值的逻辑。 |
| dma | 无变化 | dma。 |
| event_name | 已重新定义 | 事件：无变化。访问：现在为空（PBA 曾写入 "website visit"）。使用 end_user_event_type = 'SESSION' 识别访问。 |
| event_revenue | 已重命名 | revenue_value_original。 |
| event_revenue_currency | 已重命名 | revenue_currency_original。 |
| event_revenue_usd | 已重命名 | revenue_usd。 |
| event_source | 无变化 | event_source。 |
| event_time | 无变化 | event_time。 |
| event_type | 已重新定义 | 「转化事件」标记已不存在。访问与事件的区分位于 end_user_event_type（SESSION / IN_APP）中。 |
| event_url | 无变化 | event_url，现在也是读取 URL 查询参数（UTM 等）的主要字段。 |
| event_value | 无变化 | event_value。 |
| idfa / idfv / imei / oaid | 已弃用 | 移动端/设备 ID，与网页端无关。 |
| install_time | 已弃用 | 移动端字段。网页用户获取时间由 event_time__conversion 表示，这是另一个概念。 |
| ip | 已重命名 | 改为 ip_address_value（另有 ip_address_type 表示哈希方法）。 |
| language | 已重新定义 | language，格式改为 ISO 639-1 语言代码加国家/地区代码（此前的值如 "English"）。 |
| media_channel | 已重命名，且取值变化 | channel，取值不同（参见下文「归因取值变更」）。 |
| media_source | 无变化 | media_source（但请参见下文的取值重命名）。 |
| media_type | 已弃用 | 改用布尔值 is_organic。 |
| original_url | 已重命名 | 已合并至 event_url（访问记录中，event_url 等于原始 URL）。不再有独立列。 |
| platform | 已重新定义 | platform 始终为 "WEBSITE"。操作系统信息改由 os_version / user_agent 表示。 |
| postal_code | 无变化 | postal_code。 |
| query_params | 已弃用 | 原始查询字符串位于 event_url 中；解析后的 JSON 列已移除。如有需要，请重新实现从 event_url 解析查询字符串的逻辑。 |
| referrer | 已重命名 | 改为 http_referrer。 |
| region | 已重命名 | continent，大洲代码（例如 "NA"）。 |
| state | 无变化 | state。 |

## 归因取值变更（更新筛选条件和分组）

归因引擎识别流量来源的方式有所不同，因此即使字段名称不变，部分取值也会变化：
- media_source 取值重命名：doubleclick_int → dv360_int（通过 UTM 识别的 Google 展示广告/视频广告）；"X Ads" → "Twitter"（通过 UTM 识别的 Twitter）。现在，更多 PID 值会映射为显示名称（例如 iossearchads_int → Apple Search Ads、metweb_int → Facebook Ads、tiktokweb_int → tiktokglobal_int、snapweb_int → snapchat_int）。
- 渠道取值变化：PBA 的标签（Direct、Organic search、Social media、Email、Ad、Referral、Other）将由网页端效果衡量的渠道（paid_ai、paid_social、paid、email、messaging、aeo、seo、organic_video、organic_social、referral、direct、other）取代。识别出媒体资源时，会使用 af_channel 值。
- 点击 ID 覆盖范围扩大（更多广告平台可通过点击 ID 识别）；仅凭 dclid 不再能完成识别；不使用 fbclid。

扫描代码库，找出依据这些旧取值设置的筛选条件、CASE 表达式、关联键或面板分组，并进行更新。

## 步骤 3：构建

1. 提出新的 ETL 设计（数据摄取、架构、按小时增量处理的逻辑，以及「结构变更」中的强制筛选条件）。
2. 经我批准后，沿用我们现有的规范和基础设施实施该方案。
3. 对于清单中发现的每个仍被下游使用的已弃用字段，列出其使用方，并提出处理方案（移除、替换为建议的替代字段，或提交业务负责人处理）。

## 步骤 4：验证

1. 针对相同的日期范围运行两条管道，并比较：访问量（SESSION 行）与 PBA 网站访问量、事件量（IN_APP 行）与 PBA 网站事件量，以及收入总额。
2. 预期会存在差异，而不会完全一致：新的归因逻辑更先进，因此归因维度（media_source、campaign）不会与 PBA 完全一致。会话计数逻辑未变（30 分钟活动），因此预计访问量将保持在大致相同的水平。
3. 确认所有位置都已应用 is_primary_attribution 筛选条件；如果遗漏，事件数量会虚高。
4. 编写一份简短的迁移报告，说明映射了哪些内容、舍弃了哪些内容、哪些取值发生了变化，以及有哪些待业务负责人处理的事项。
```

</Accordion>

<div id="pba-web-s2s-to-new-s2s-api-migration" />

## 从 PBA Web-S2S 迁移至新版 S2S API

如果您通过<Anchor target="_blank" href="/marketers/zh/docs/web-server-to-server-events-api-for-pba-web-s2s">Web 服务器到服务器事件 API（Web-S2S）</Anchor>向 PBA 上报事件，请迁移至<Anchor target="_blank" href="/marketers/zh/docs/server-to-server-s2s-api-for-web-performance-measurement">新版 S2S API</Anchor>。新版 API 同时支持访问和事件，因此您的网站可以完全通过服务器端运行；PBA 的 S2S 则仅接收事件。

<Accordion title="端点和身份验证">

|  | PBA Web-S2S | 新版 S2S API |
| --- | --- | --- |
| 基础 URL | `https://webs2s.appsflyer.com` | `https://events.appsflyer.com` |
| 事件调用 | `POST /v1/{bundleId}/event` | `POST /v2.0/s2s/inapps/app/web/{appId}` |
| 访问调用 | 不支持（访问数据仅来自 Web SDK） | `POST /v2.0/s2s/visits/app/web/{appId}` |
| 身份信息调用 | `POST /v1/{bundleId}/setcuid`（单独发起请求，将 CUID 与网页用户关联） | 无需单独请求；每次发送事件或访问请求时，身份信息都包含在 `user_id` 对象中 |
| 应用标识符 | 路径中的 `bundleId`（品牌套件 ID） | 路径中的 `appId`，即网页的 `unified_app_id`（「website-`{domain}`」） |
| 身份验证 | 每次请求的 JSON 请求体中都包含 `webDevKey` | 在 Authorization 请求头中传递 S2S API 密钥 |
| 内容类型 | `application/json` | `application/json` |
| 成功响应 | 200 OK | 202 Accepted |

</Accordion>

<Accordion title="载荷字段映射">

| PBA Web-S2S 字段 | 新版 S2S 字段 | 备注 |
| --- | --- | --- |
| `customerUserId` | `user_id.customer_user_id` | 现嵌套在 `user_id` 对象中。 |
| `afUserId` | `user_id.appsflyer_id` | 现嵌套在 `user_id` 对象中。至少发送 `customer_user_id` 或 `appsflyer_id` 中的一个；如果已识别用户，请同时发送两者。 |
| `webDevKey` | 不适用 | 已从请求正文中移除。身份验证已移至 Authorization 请求头；路径中的 `appId` 用于标识应用。 |
| `eventType`（始终为 EVENT） | 不适用 | 已移除。类型由端点（/inapps 或 /visits）决定。 |
| `eventName` | `event_name` | 长度为 1–64 个字符；不能包含 `@ = + -`。 |
| `timestamp`（Unix 毫秒时间戳，13 位数字） | `timestamp`（Unix 毫秒时间戳） | 格式相同。建议每次调用时都提供时间戳；如果省略，AppsFlyer 将使用接收时间。 |
| `eventValue` | `event_value` | 格式不限；支持 `custom_parameters` 子对象。 |
| `eventRevenue` | `event_revenue` | 现为可选字段（PBA 要求提供该字段，用于面板展示）。 |
| `eventRevenueCurrency` | `event_revenue_currency` | 现为可选字段（PBA 要求提供该字段，用于面板展示）。 |
| `referrer` | `http_referrer` | 已重命名。 |
| `userAgent` | `user_agent` | 已重命名。 |
| `ip` | `ip` | 无变化。 |
| 不适用 | `event_url` | 新增。访问数据必须提供；事件数据可选。 |
| 不适用 | `customer_dedup_id` | 新增。对来自其他来源（例如 Web SDK）的同一事件进行去重。 |
| 不适用 | `email_hashed`、`phone_number_hashed`、`phone_number_e164_hashed`、`first_name_hashed`、`last_name_hashed` | 新增。对规范化后的值进行 SHA256 哈希（64 位小写十六进制字符），用于补充身份信息。 |

</Accordion>

<Accordion title="S2S API 注意事项">

* **访问数据现已支持通过服务器端发送。** PBA 的 S2S API 过去只接收事件；访问数据必须通过 Web SDK 发送。借助新的 /visits 端点，网站可完全采用服务器端方案。
* **无需再调用 setcuid。** PBA 需要使用 Web SDK，因此必须另行调用接口，将 CUID 与网页用户关联。新 API 的每个请求都包含身份信息，因此无需再执行该步骤。
* <strong>延迟接收窗口。</strong>请实时发送事件和访问数据，最好在事件发生后 30 分钟内发送，不要每天集中上传一次。如果数据在事件发生当日 UTC 时间结束 30 分钟后才送达，系统仍会接收，但事件时间会改为 AppsFlyer 接收数据的时间。

</Accordion>

<Accordion title="S2S 服务迁移：可直接使用的编程智能体提示词">

如果您通过 PBA Server-to-server API 上报事件，我们已为您的 AI 编程智能体（Claude Code、Cursor 或类似工具）准备了一份可直接使用的提示词。授予智能体访问向 AppsFlyer 发送事件的服务的权限，然后粘贴以下提示词；其中包含完整的端点和载荷映射。该提示词会引导智能体了解您当前的实现方式，并构建更新后的版本。

```
您正在将服务器端对接从 AppsFlyer 旧版 PBA Web S2S 事件 API（webs2s.appsflyer.com）迁移到 AppsFlyer 新版网页端效果衡量 S2S API（events.appsflyer.com）。此提示词包含您需要的所有信息：端点、身份验证、完整的载荷映射以及行为变更。不要猜测这里未写明的内容；如有歧义，请询问我。

## 步骤 0：修改代码之前，请先向我提出以下问题

1. 我们应该直接修改现有服务，还是在现有服务旁新建服务或模块（以便并行运行并顺利切换）？建议在现有服务旁新建模块。
2. 我是否知道我们新网页应用的统一应用 ID？格式："website-{domain}"（例如 website-www.example.com）。它会替换 URL 路径中的 PBA bundle ID。如果我不知道，我会在继续之前先从 AppsFlyer 面板获取。
3. 我是否已有新的 S2S API 密钥？身份验证不再使用请求正文中的 webDevKey，而是使用携带此密钥的 Authorization 请求头。如果我还没有这个密钥，会从 AppsFlyer 面板获取。
4. 我们是只发送事件（与 PBA 一样），还是也使用新的访问端点？新 API 支持服务器端访问，因此网站可以完全在服务器端运行；PBA 仅接受事件。
5. 我们的网站是否仍在运行 AppsFlyer Web SDK？（用于确定访问数据是否来自 SDK，以及是否需要对 SDK 和 S2S 发送的事件进行去重。）

## 步骤 1：了解当前服务

检查代码库并整理清单：
1. 所有调用 webs2s.appsflyer.com 的位置，包括 /event 调用和所有 /setcuid 调用。
2. 每次调用填充的字段（customerUserId、afUserId、eventName、eventValue、eventRevenue、timestamp、referrer、userAgent、ip 等）及其值的来源。
3. 以 200 OK 响应为依据的错误处理和监控机制。
4. 重试、批量处理和排队行为。

向我提交这份清单，等我确认后再继续。

## 变更内容：端点和身份验证

|  | PBA Web-S2S（旧版） | 新 S2S API |
|---|---|---|
| 基础 URL | https://webs2s.appsflyer.com | https://events.appsflyer.com |
| 事件调用 | POST /v1/{bundleId}/event | POST /v2.0/s2s/inapps/app/web/{appId} |
| 访问调用 | 不支持 | POST /v2.0/s2s/visits/app/web/{appId} |
| 身份信息调用 | POST /v1/{bundleId}/setcuid | 无，每次调用都在 user_id 对象中内联传递身份信息 |
| 路径中的应用标识符 | bundleId（品牌套件 ID） | appId = 网页统一应用 ID（"website-{domain}"） |
| 身份验证 | JSON 正文中的 webDevKey | 携带 S2S API 密钥的 Authorization 请求头 |
| 内容类型 | application/json | application/json（缺失时返回 415） |
| 成功响应 | 200 OK | 202 Accepted |

## 载荷字段映射

| PBA 字段 | 新字段 | 说明 |
|---|---|---|
| customerUserId | user_id.customer_user_id | 嵌套在 user_id 对象中。 |
| afUserId | user_id.appsflyer_id | 嵌套在 user_id 对象中。至少发送 customer_user_id 或 appsflyer_id 中的一个；识别出用户后，始终同时发送两者。 |
| webDevKey |（已移除）| 身份验证改用 Authorization 请求头；路径中的 appId 用于标识应用。 |
| eventType（始终为 "EVENT"）|（已移除）| 由端点（/inapps 或 /visits）决定类型。 |
| eventName | event_name | 1 至 64 个字符；不能包含 @、=、+、- 字符。 |
| timestamp（Unix ms） | timestamp（Unix ms） | 格式相同。建议每次调用都发送；如果省略，AppsFlyer 将使用接收时间。 |
| eventValue | event_value | 格式不限；支持 custom_parameters 子对象。 |
| eventRevenue | event_revenue | 现在为可选字段（PBA 要求提供此字段以用于面板）。 |
| eventRevenueCurrency | event_revenue_currency | 现为可选字段（PBA 的面板此前要求提供此字段）。 |
| referrer | http_referrer | 已重命名。 |
| userAgent | user_agent | 已重命名。 |
| ip | ip | 未更改。 |
| （新增） | event_url | 访问时必填；事件中可选。 |
| （新增） | customer_dedup_id | 对来自其他来源（例如 Web SDK）的同一事件进行去重。 |
| （新增） | email_hashed, phone_number_hashed, phone_number_e164_hashed, first_name_hashed, last_name_hashed | 规范化后值的 SHA256 哈希（64 个小写十六进制字符），用于身份信息补充。 |

## 行为变化及注意事项

1. **appId 是统一应用 ID，而不是「Web SDK ID」。** AppsFlyer 的应用设置页面会显示一个标为「Web SDK ID」的 UUID（即原 Web Dev Key，为保持 SDK 的连续性而保留）。 S2S 请求路径必须使用统一应用 ID（「website-{domain}」），绝不能使用该 UUID。收到 401「找不到应用」响应，通常表示路径中的 appId 错误，或缺少 Authorization 请求头，或该请求头无效。
2. **成功状态码是 202，不是 200。** 请相应更新健康检查、重试和告警。
3. **不要通过旧端点验证。** 旧端点可能仍会返回 200，但这不能证明数据已到达网页端效果衡量。务必核实事件确实出现在新网页应用的数据中。
4. **完全弃用 setcuid 流程。** 每次发送事件和访问请求时，都在 user_id 对象中直接传递身份信息。
5. **先发送访问，再发送事件。** 系统要求先收到用户的访问数据，再收到该用户的任何事件；如果用户此前没有访问记录，其事件会被归类为自然流量。访问数据可由 Web SDK 发送，现在也可通过 /visits 端点发送。
6. **实时发送，不要批量发送。** 每次发生事件或访问后都应发送相应数据，最好在事件发生后 30 分钟内发送。如果数据在事件发生当天的 UTC 日期结束 30 分钟后才到达，系统仍会接收，但会将事件时间替换为接收时间，导致归因失真。发送数据时务必附上时间戳。注意，您可能读到的约 30 分钟归因延迟是另一项由 AppsFlyer 服务器端执行的暂缓处理，我们无需实现。
7. **完全服务器端方案（如果采用 visits）。** 不使用 Web SDK 时，网页用户标识符由我们的服务器管理：为首次访客生成稳定的 ID，并将其持久保存为服务器设置的第一方 HTTP Cookie（通过 Set-Cookie 响应头设置，而非 JavaScript；Safari 中，JS Cookie 的有效期上限约为 7 天），在每次请求中重复使用，并作为 user_id.appsflyer_id 发送。访问载荷必须包含 event_url；为提高归因质量，建议同时包含 ip、user_agent 和 http_referrer。
8. **同时使用 SDK 和 S2S。** 如果两者发送同一事件，请填充 customer_dedup_id，以便 AppsFlyer 只保留一份事件数据。

## 步骤 2：构建

1. 提出设计方案，包括新客户端或模块、配置（基础 URL、appId，以及将 API 密钥存储在我们的密钥管理器中，绝不硬编码）、事件的载荷构建器（如果访问数据在范围内，也包括访问数据的载荷构建器），以及针对 202 响应的处理和重试逻辑。
2. 经我批准后，按照我们现有的规范实施。
3. 按照上方的载荷映射，逐一映射清单中的所有字段；标记当前发送但在新方案中没有对应字段的字段。

## 步骤 3：验证

1. 发送一个测试事件（如果适用，还需发送一次访问），并确认收到 202 响应。
2. 确认测试数据出现在 AppsFlyer 的新网页应用中（面板或 Data Locker）。这才是验证成功的真实依据，而不是 HTTP 响应。
3. 确认事件名称符合新限制（1–64 个字符，不含 @ = + -）。
4. 如果新旧服务并行运行，请在切换前连续几天比较两者的事件量，然后停用旧服务的调用，包括 setcuid 调用。
```

</Accordion>

<div data-zendesk-anchors="why-were-upgrading-your-web-measurement=%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E5%8D%87%E7%BA%A7%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F h_01KYM7JM37WVTV7XHEHVTPKWM9=%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E5%8D%87%E7%BA%A7%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F comparing-pba-and-web-performance-measurement=pba-%E4%B8%8E%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E5%AF%B9%E6%AF%94 h_01KYM7JM3711FXC132MSC3B4A9=pba-%E4%B8%8E%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E5%AF%B9%E6%AF%94 web-performance-measurement-vs-pba=%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E4%B8%8E-pba-%E7%9A%84%E5%8A%9F%E8%83%BD%E5%AF%B9%E6%AF%94 h_01KYM7JM3711FXC132MSC3B4A8=%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E4%B8%8E-pba-%E7%9A%84%E5%8A%9F%E8%83%BD%E5%AF%B9%E6%AF%94 traffic-source-resolution-pba-vs-web-performance-measurement=%E6%B5%81%E9%87%8F%E6%9D%A5%E6%BA%90%E8%AF%86%E5%88%ABpba-%E4%B8%8E%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E7%9A%84%E5%8C%BA%E5%88%AB h_01KYM7JM387R5YEYJK9CD0AQJ0=%E6%B5%81%E9%87%8F%E6%9D%A5%E6%BA%90%E8%AF%86%E5%88%ABpba-%E4%B8%8E%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F%E7%9A%84%E5%8C%BA%E5%88%AB migrate-to-web-performance-measurement=%E8%BF%81%E7%A7%BB%E8%87%B3%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F h_01KYM7JM37HG8YAX02XMSKBTPP=%E8%BF%81%E7%A7%BB%E8%87%B3%E7%BD%91%E9%A1%B5%E7%AB%AF%E6%95%88%E6%9E%9C%E8%A1%A1%E9%87%8F h_01KYM7JM37HG8YAX02XMSKBTPP01=%E7%AC%AC-1-%E6%AD%A5%E5%88%9B%E5%BB%BA%E7%BD%91%E9%A1%B5%E5%BA%94%E7%94%A8%E5%BF%85%E9%9C%80%E6%AD%A5%E9%AA%A4%E9%80%82%E7%94%A8%E4%BA%8E%E6%89%80%E6%9C%89%E7%94%A8%E6%88%B7 create-a-web-app=%E7%AC%AC-1-%E6%AD%A5%E5%88%9B%E5%BB%BA%E7%BD%91%E9%A1%B5%E5%BA%94%E7%94%A8%E5%BF%85%E9%9C%80%E6%AD%A5%E9%AA%A4%E9%80%82%E7%94%A8%E4%BA%8E%E6%89%80%E6%9C%89%E7%94%A8%E6%88%B7 h_01KYM7JM37HG8YAX02XMSKBTPP02=%E7%AC%AC-2-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E9%80%9A%E8%BF%87-s2s-api-%E5%8F%91%E9%80%81%E4%BA%8B%E4%BB%B6 if-you-send-events-through-the-s2s-api=%E7%AC%AC-2-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E9%80%9A%E8%BF%87-s2s-api-%E5%8F%91%E9%80%81%E4%BA%8B%E4%BB%B6 h_01KYM7JM37HG8YAX02XMSKBTPP03=%E7%AC%AC-3-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E4%BD%BF%E7%94%A8-pba-%E7%9A%84%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E8%A1%A8 if-you-consume-pbas-raw-data-reports=%E7%AC%AC-3-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E4%BD%BF%E7%94%A8-pba-%E7%9A%84%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E8%A1%A8 h_01KYM7JM37HG8YAX02XMSKBTPP04=%E7%AC%AC-4-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E4%BD%BF%E7%94%A8-pba-%E5%93%81%E7%89%8C%E5%A5%97%E4%BB%B6%E7%94%9F%E6%88%90%E8%B7%A8%E5%B9%B3%E5%8F%B0%E6%8A%A5%E8%A1%A8 if-you-use-pba-brand-bundle-for-cross-platform-reporting=%E7%AC%AC-4-%E6%AD%A5%E5%A6%82%E6%9E%9C%E6%82%A8%E4%BD%BF%E7%94%A8-pba-%E5%93%81%E7%89%8C%E5%A5%97%E4%BB%B6%E7%94%9F%E6%88%90%E8%B7%A8%E5%B9%B3%E5%8F%B0%E6%8A%A5%E8%A1%A8 capabilities-being-discontinued=%E5%8D%B3%E5%B0%86%E5%81%9C%E6%AD%A2%E6%94%AF%E6%8C%81%E7%9A%84%E5%8A%9F%E8%83%BD h_01KYM7JM37JJ25D3RFE2V7BM4D=%E5%8D%B3%E5%B0%86%E5%81%9C%E6%AD%A2%E6%94%AF%E6%8C%81%E7%9A%84%E5%8A%9F%E8%83%BD raw-data-field-mapping=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%AD%97%E6%AE%B5%E6%98%A0%E5%B0%84 h_01KYM7JM37Z7Z21FJ2G83T2WPG=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%AD%97%E6%AE%B5%E6%98%A0%E5%B0%84 pba-web-s2s-to-new-s2s-api-migration=%E4%BB%8E-pba-web-s2s-%E8%BF%81%E7%A7%BB%E8%87%B3%E6%96%B0%E7%89%88-s2s-api h_01KYM7JM38K9C01XDZY99KZVTX=%E4%BB%8E-pba-web-s2s-%E8%BF%81%E7%A7%BB%E8%87%B3%E6%96%B0%E7%89%88-s2s-api" />
