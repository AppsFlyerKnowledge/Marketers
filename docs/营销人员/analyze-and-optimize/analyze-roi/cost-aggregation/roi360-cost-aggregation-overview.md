---
title: ROI360 成本汇总概览
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Premium
    - Premium Feature
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - Agencies
    - ROI360
  created_at: '2015-12-24T10:45:16Z'
  edited_at: '2026-11-29T08:35:49Z'
  id: 207040526
  locale: zh-cn
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/zh-cn/articles/207040526
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> 概览：本文重点介绍了汇总和查看营销成本数据的各种方法。

<div id="cost-aggregation" />

## 成本汇总

ROI360 提供以下功能：

* 提供汇总的广告成本数据，以及与成本相关的生命周期价值（LTV）表现指标。这些数据可通过数据面板和表现报告查看。可用的成本相关指标包括投资回报率（ROI）、广告支出回报率（ROAS）、点击量、曝光量、广告系列 ROI，以及不同时期的平均有效每激活成本（eCPI）。
* 覆盖所有平台的广告成本，包括移动应用、网页浏览器、联网电视（CTV）、PC 和游戏主机。
* 支持媒体渠道使用的不同成本模型，例如每激活成本 (CPI)、每次操作成本（CPA）、每次点击成本（CPC）和千次展示成本（CPM）。
* 通过 API、成本导入（CSV 文件上传）以及<Anchor target="_blank" href="/marketers/zh/docs/view-aggregated-cost-data-for-attribution-links">通过归因链接上报成本</Anchor>记录广告成本。
* 支持代理访问已订阅 ROI360 的广告主的 ROI360 成本数据。

以下数据可供未订阅 ROI360 的广告主使用：

* <Anchor target="_blank" href="/marketers/zh/docs/view-aggregated-cost-data-for-attribution-links">通过归因链接获取成本数据</Anchor>
* 自归因广告平台（SRN）的点击和曝光数据，可在已对接的 SRN 合作伙伴的 **成本** 标签页中配置

<div id="principles-of-cost-data-aggregation" />

## 成本数据聚合的原则

本节介绍广告系列成本汇总数据的主要原则。

<div id="cost-aggregation-methods" />

<Accordion title="成本汇总方法">

AppsFlyer 通过一种或多种方法从媒体渠道获取成本数据。如果媒体渠道通过多种方法上报成本，[成本优先级机制](#cost-prioritization-mechanism)会决定 AppsFlyer 使用哪份数据。这样可以防止成本数据虚高。

AppsFlyer 处理数据后，会按 UTC 时区（默认）或根据您设置的<Anchor target="_blank" href="/marketers/zh/docs/changing-app-time-zone-settings">应用专属时区</Anchor>显示数据。

<table><thead><tr><th>成本汇总方法</th><th>支持的成本模型</th><th>数据颗粒度</th><th>数据时效性</th><th>备注说明</th></tr></thead><tbody><tr><td> <a href="./set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api" target="_blank">API</a>\*</td><td>全部</td><td>数据颗粒度取决于对接配置</td><td><a href="./about-data-freshness-and-timezone-support#intraday-during-the-day" target="_blank">一天多次</a></td><td>成本事件发生后，数据仍可能变化，因为 AppsFlyer 会尝试获取最多可追溯 7 天的数据（具体取决于媒体渠道）。这样，AppsFlyer 就能将媒体渠道做出的回溯性调整纳入计算。</td></tr><tr><td><a href="./import-cost-data" target="_blank">成本导入（文件上传）</a></td><td>全部</td><td>数据颗粒度取决于上传的文件</td><td>导入后最多 4 小时</td><td>您可以撤回过去最多 90 天内已上报的成本数据，并提交更正后的数据。</td></tr><tr><td><a href="./view-aggregated-cost-data-for-attribution-links" target="_blank">通过归因链接上报成本</a></td><td>CPI</td><td>用户级别</td><td><p>最短：实时</p><p>最多：点击链接后最多 4 小时</p></td><td>不可更改</td></tr><tr><td colspan="5">\* 媒体渠道与 AppsFlyer 的 API 对接使用 Cost API 或 InCost API（不能同时使用两者）。使用哪种 API 以及提供的数据颗粒度，取决于媒体渠道。</td></tr></tbody></table>

</Accordion>

<div id="cost-data-availability-and-reports" />

<Accordion title="成本数据可用性和报告">

本节末尾的表列出了可查看成本数据的位置。

为了便于理解，请在查阅下表时参考以下说明（表格中另有备注之处则以表中备注为准）：

<div id="cost-in-the-ua-view" />

#### 获客视图中的成本

AppsFlyer 根据不同媒体渠道的匹配规则，将广告系列成本数据归类为获客（UA）成本，具体规则如下。

| 媒体渠道 | 匹配规则 |
| --- | --- |
| Google Ads、DV360、Facebook、TikTok、Apple Search Ads 和 Aura | 如果 AppsFlyer 在安装日期（即媒体渠道上报成本的日期）前后 ±10 天内记录到至少一次安装、点击或展示，就会将该成本归类为获客（UA）成本。 |
| 所有其他媒体渠道 | 如果 AppsFlyer 在媒体渠道自身的处理日期记录到至少一次安装、点击或展示，就会将该成本归类为获客（UA）成本。不适用 ±10 天的窗口。 |

<div id="note" />

> 📘 **注意**
>
> 此说明适用于表中的两行。 AppsFlyer 根据媒体渠道、广告系列 ID 和代理机构进行匹配。

<div id="cost-in-the-unified-view" />

#### 统一视图中的成本

统一视图会包含所选应用下所有广告系列的成本数据，无论在成本上报日期（安装日期）前后 ±10 天内是否存在安装、点击或展示。

<div id="example" />

#### 示例

以下示例说明 ±10 天窗口如何影响成本的显示位置：

* 如果采用 ±10 天时间窗口的媒体渠道在 3 月 15 日上报了广告系列 X 的成本数据，且广告系列 X 在 3 月 5 日至 3 月 25 日期间至少产生过一次点击、安装或展示，那么 3 月 15 日的成本数据就会同时显示在获客和统一视图中。
  * 如果该时间窗口内没有任何活动，则 3 月 15 日的成本**仅显示在 统一视图中**。对于仅按处理日期进行匹配的媒体渠道，同样的规则仅适用于 3 月 15 日当天，不涉及 ±10 天的时间窗口。

<div id="cost-data-availability-and-reports-table" />

#### 成本数据可用性和报告

| 报告方式 | 视图/数据类型 | 是否支持更改广告系列名称 | 备注 |
| --- | --- | --- | --- |
| 概览数据面板 | <ul><li>获客</li><li>统一</li></ul> | 是 | 再营销视图中不显示成本数据。再营销成本在统一视图中显示。 |
| 活动数据面板 | 获客 | 是 |  |
| 群组数据面板 | <ul><li>获客</li><li>统一</li></ul> | 是 | <ul><li>再营销视图中不显示成本数据</li><li>对于 Google Ads、DV360、Facebook、TikTok、Apple Search Ads 和 Aura，此 Unified 数据仅适用于在成本上报日期（安装日期）前后 10 天内至少记录到一次安装、点击或展示的广告系列。对于所有其他媒体渠道，此数据仅适用于活动记录日期与成本处理日期相同的广告系列。</li></ul> |
| 群组 API | <ul><li>获客</li><li>统一</li></ul> | 是 | 对于 Google Ads、DV360、Facebook、TikTok、Apple Search Ads 和 Aura，此 Unified 数据仅适用于在成本上报日期（安装日期）前后 10 天内至少记录到一次安装、点击或展示的广告系列。对于所有其他媒体渠道，此数据仅适用于活动记录日期与成本处理日期相同的广告系列。 |
| SKAN 数据面板 | SKAN | 否 | 此数据面板显示 SKAdNetwork（SKAN）安装，以及**所有**安装（包括非 SKAN 安装）的成本数据。 |
| SKAN Aggregated Performance API | SKAN | 否 | 此 API 显示 SKAN 安装，以及**所有**安装（包括非 SKAN 安装）的成本数据。 |
| Pivot 数据面板 | 获客 | 否 |  |
| Master API | 获客 | 否 |  |
| 自定义数据面板 | 获客 | 否 |  |
| Cost ETL | 统一 | 是 | 显示所有可用的成本数据。 |
| Pull API（汇总数据） | 获客 | 否 |  |
| Push API | 原始点击数据（非汇总） | 不适用 |  |
| Pull API（原始数据） | 原始点击数据（非汇总） | 不适用 |  |
| Data Locker | 原始点击数据（非汇总） | 不适用 | Data Locker 群组不支持成本数据。 |

<div id="note-1" />

> 📘 **注意**
>
> 该表适用以下说明：
>
> * 数据颗粒度可能因数据面板或报告类型而异。 <Anchor target="_blank" href="/marketers/zh/docs/set-up-and-use-roi360-cost-etl-reports">Cost ETL</Anchor> 报告工具包含完整的数据集。其中包括广告系列层级详情（媒体渠道、广告系列名称、广告、广告组，以及媒体渠道提供的维度，包括地理位置、渠道、站点 ID 和关键词）。
> * 通过归因链接上报的成本数据可在原始数据报告中查看。
> * 如果媒体渠道不支持更改广告系列名称，则两个广告系列名称都会显示：一个对应归因数据，另一个对应成本数据。任何一个广告系列名称都无法呈现完整的数据。

</Accordion>

<div id="cost-prioritization-mechanism" />

<Accordion title="成本优先级机制">

同一个媒体渠道的成本数据可以通过多种方法上报。为避免成本虚高，广告系列成本优先级机制会决定平台中显示哪些成本数据。 AppsFlyer 会根据汇总方法确定优先级。优先级从低到高依次为：归因链接上的成本 > 成本 API > 成本导入。

<Image align="center" alt="成本优先级顺序示意图：归因链接上的成本、成本 API、成本导入" src="https://files.readme.io/8dbea1b8561d67f77d27cad85ab109e5203930273f32d2a9b04900b810c46ec2-25433450962577.png" />

成本优先级机制会影响汇总数据报告和数据面板。如上所述，它不会影响原始数据报告中的归因链接成本数据。

**注意事项**：

* 优先级机制按广告系列层级运作。这意味着，如果同一个广告系列通过不同机制获得了两份成本数据，它们会相互竞争，优先级更高的一份将适用于整个广告系列。
  * 在任何一天，当某个应用和媒体渠道（或代理）通过成本 API 提供了成本数据时，AppsFlyer 会忽略归因链接上的成本数据。
* 如果您更改成本汇总方法，该更改会产生追溯影响。以往的汇总成本数据可能会发生变化。
* 更改成本汇总方法对代理生成的流量产生同样的影响。这包括透明代理和非透明代理。

<div id="example-1" />

> 📄 **示例**
>
> 某个媒体渠道通过归因链接上报成本，但您决定启用该媒体渠道的成本 API。
>
> **结果：** AppsFlyer 会汇总来自归因链接和成本 API 的成本。由于成本 API 的优先级更高，AppsFlyer 会忽略归因链接上的成本。

</Accordion>

<div id="closed-beta--cost-split" />

<Accordion title="成本拆分">

部分媒体渠道上报的广告系列成本数据不带关联的应用 ID。遇到这种情况时，AppsFlyer 会根据互动和归因数据补全应用 ID。

AppsFlyer 会根据广告系列在上报成本日期前后 **±10 天窗口**内的点击、曝光和转化所关联的应用进行应用匹配。

如果应用补全流程匹配到多个应用，AppsFlyer 会按以下方式在这些应用之间分摊广告系列成本：

<div id="proportional-split-by-conversions" />

#### 按比例拆分（按转化量）

如果上报成本的当天存在转化（安装、再归因和再互动），AppsFlyer 会根据各应用的转化数量按比例拆分成本。

**示例：** 如果第 1 天的总成本为 **$100**，且该广告系列带来了 **iOS 上 60 次安装**和 **Android 上 40 次安装**，则：

* iOS：**$60**
* Android：**$40**

<div id="note-2" />

> 📘 **注意**
>
> 只有当归因中可用的转化颗粒度与媒体渠道上报成本数据的颗粒度完全一致时，才适用按比例（基于转化）拆分。如果两者仅部分匹配，AppsFlyer 无法将成本映射到各应用的转化，因此会改为在匹配的应用之间平均拆分。

<div id="equal-split-no-conversions" />

#### 平均拆分（无转化）

如果上报成本的当天不存在转化，AppsFlyer 会在匹配的应用之间平均拆分成本。

**示例：** 如果第 1 天的总成本为 **$100**，且该广告系列在当天有曝光但没有转化，则：

* iOS：**$50**
* Android：**$50**

<div id="limitations" />

#### 局限性

此功能存在以下局限性：

* AppsFlyer 支持对 Google、TikTok 和 DV360 的跨平台及网页到应用（W2A）广告系列使用此功能（即广告系列目标不同于移动应用的广告系列）。
* **Google Performance Max（PMAX）广告系列**：不适用按比例（基于转化）拆分。 Google 的 API 不会为 PMAX 广告系列上报广告 ID 或地理位置颗粒度，因此 AppsFlyer 会在匹配的应用之间平均拆分成本，不考虑每个应用的转化数量。在广告系列层级，当数据面板中选择了所有平台（iOS、Android 等）时，总成本仍与 Google 上报的成本一致。

</Accordion>

<div id="additional-information" />

## 更多信息

<div id="ad-networks-supporting-cost-api" />

<Accordion title="支持成本 API 的媒体渠道列表">

以下可下载表格列出了所有支持成本 API 的媒体渠道，以及各媒体渠道可提供的数据颗粒度：

* 维度
* 支持的功能及其特征
* 指标（由媒体渠道上报）

下载文件：<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQT0acJlUFIwS5NUuD8tJ5MA7OmL0N9a55qLp4ib5FYL_eat1H4IWNW9ZCtAEeDa1kTZK5bRD2ez-ee/pub?output=csv">CSV</Anchor>、<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQT0acJlUFIwS5NUuD8tJ5MA7OmL0N9a55qLp4ib5FYL_eat1H4IWNW9ZCtAEeDa1kTZK5bRD2ez-ee/pub?output=xlsx">XLSX</Anchor>

</Accordion>

<div id="changing-campaign-names" />

<Accordion title="更改广告系列名称">

AppsFlyer 以广告系列 ID 作为键来显示广告系列。

为避免显示异常，请确保：

* 每个广告系列都有唯一的广告系列 ID。
* 不要对同一个广告系列名称使用不同的广告系列 ID。

<Anchor target="_blank" href="/marketers/zh/docs/campaign-name-changes">详细了解广告系列名称变更</Anchor>

</Accordion>

<div id="costs-without-installs" />

<Accordion title="没有安装的成本">

<strong>为什么我会看到没有安装的成本数据？</strong>当媒体渠道在层级结构中较高的层级（例如广告系列层级）提供成本，但在广告层级结构中较低的层级（例如广告组层级）提供表现信息（点击和安装）时，就会出现这种情况。

AppsFlyer 会根据上级层级补全缺失维度的成本数据。这样可以确保在任何层级都能完整查看成本数据，并将内部差异降到最低。

<div id="example-2" />

> 📄 **示例**
>
> 某广告主投放了一个广告系列。广告层级结构如下：
>
> * **媒体渠道**：media\_eg
> * **广告系列**：campaign\_eg
> * **广告组**：**adset\_1**、**adset\_2**
>
> 下表显示与该媒体渠道相关的信息。
>
> 层级：所有媒体渠道 > media\_eg
>
>
>
> | 广告系列 | 成本 | 安装 |
> | --- | --- | --- |
> | campaign\_eg | $100 | 100 |
> | campaign\_yy | $200 | 1000 |
> | campaign\_zz | $300 | 2000 |
>
>
>
> 向下钻取 campaign\_eg 会显示广告组层级。
>
> 层级：所有媒体渠道 > media\_eg > campaign\_eg
>
>
>
> | 广告组 | 成本 | 安装 |
> | --- | --- | --- |
> | 无 | $100 |  |
> | adset\_1 | 不适用 | 30 |
> | adset\_2 | 不适用 | 70 |
>
>
>
> 在这种情况下，AppsFlyer 会在广告系列层级提供 campaign\_eg 的 $100 成本。向下钻取到广告组层级（在本例中是层级结构的最低层级）时，AppsFlyer 无法按广告组拆分成本。
>
> 为解决这一问题，AppsFlyer 会将广告系列层级的成本拆分出来，并显示在单独的一行中。在这种情况下，广告组显示为「无」，安装数字段保持空白。

</Accordion>

<div id="cost-currency-conversion" />

<Accordion title="成本货币换算">

如果媒体渠道提供的广告系列成本货币与平台上应用所定义的货币不同，AppsFlyer 会按以下方式将成本换算为应用定义的货币：

* AppsFlyer 从 <Anchor target="_blank" href="https://openexchangerates.org/">openexchangerates.org</Anchor> 获取汇率。
* AppsFlyer 每小时更新一次汇率，涵盖最多往前七天的数据。
* AppsFlyer 使用最近一次已知的汇率进行货币换算。

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特性与限制">

| 特性 | 描述 |
| --- | --- |
| 代理 | <ul><li>数据透明的代理投放广告时，广告主可以在支持统一视图的面板和报告中查看相关的成本数据。[详细了解成本数据可用性和报告](#cost-data-availability-and-reports)</li><li>如果广告主终止与代理的合作关系，而该代理已为应用配置了成本，即使广告主在应用层级停用了代理的权限，AppsFlyer 仍会继续拉取成本数据。为避免这种情况，广告主必须在停用代理权限之前，要求代理在 AppsFlyer 中停用其成本对接。</li><li>对于部分媒体渠道，代理必须联系广告主来启用对接，AppsFlyer 界面会提示他们这样做。对于这些媒体渠道，代理和广告主必须确保媒体渠道发送数据时包含 `af_prt` 参数，这是代理成本归因所必需的。</li><li>对于 X Ads，仅有 SKAN 的广告系列（即只有 SKAN 安装、没有「常规」安装的广告系列）的成本数据不对代理开放。广告主必须设置成本对接。只有广告主可以查看这些数据。</li></ul> |
| API 数据时效性 | <ul><li><Anchor target="_blank" href="/marketers/zh/docs/about-data-freshness-and-timezone-support#intraday-during-the-day">一天多次</Anchor>（Moloco 除外）</li><li>Mintegral 的数据在次日通过 API 提供，大约在前一天结束后 4 小时。例如，如果事件发生在第 1 天，成本数据会在第 2 天大约 4:00 提供。</li></ul> |
| 广告系列名称变更 | 广告支出数据显示最近一次上报的广告系列名称。这仅适用于汇总数据，不适用于原始数据本身。 |
| 时区 | 如果媒体渠道仅支持一个时区，且该时区与您在应用设置中所设置的时区不同，AppsFlyer 会使用该媒体渠道的时区。 |
| CTV、PC 和游戏主机平台 | 对于这些平台上的应用，请通过<Anchor target="_blank" href="/marketers/zh/docs/import-cost-data">广告支出数据导入</Anchor>，使用邮件上传的方式导入数据。<br /><br />您还可以在以下平台上通过 API 拉取 Google、Meta 或 TikTok 的数据：<ul><li>Steam</li><li>原生 PC</li><li>Smart Cast</li><li>Tizen</li><li>Quest</li></ul> |
| 跨平台 | 跨平台点击和曝光没有可用的成本数据，即曝光/点击可能发生在一个平台，而应用安装发生在另一个平台。 |
| 商店外应用 | 对于商店外应用（即来自 Google Play 和 App Store 以外平台的应用），无法获取 Mintegral 的成本数据。 |
| 地理位置 | Mistplay 捆绑广告系列（面向多个国家/地区投放的广告系列）无法按地理位置/国家/地区细分。对于此类广告系列，地理位置显示为 N/A。 |
| Smadex | 数据面板和 Cost ETL 报告可能会分别显示成本数据和归因数据。当 Smadex 在站点 ID 值中包含额外元素（例如库存 ID）时，就会出现这种情况。 |
| Apple Search Ads（ASA） | 对于仅限 SKAN 的报告，ASA 成本数据在 SKAN 数据面板或 Pull API 中不可用，因为 Apple 不会在 SKAN 回传中包含广告系列层级的数据。不过，成本数据可通过 AppsFlyer 的经典对接在单一数据源（SSOT）报告中查看。 |
| 成本数据维度字符限制 | 对于下列媒体渠道，以下维度不得超过指定的字符长度。如果超出这些限制，AppsFlyer 会将这些维度值从报告中排除。<ul><li>`app_id`：最多 100 个字符</li><li>`publisher`：最多 250 个字符</li><li>`partner`：最多 250 个字符</li><li>`campaign`：最多 250 个字符</li><li>`campaign_id`：最多 250 个字符</li><li>`adset`：最多 250 个字符</li><li>`adset_id`：最多 250 个字符</li><li>`ad`：最多 250 个字符</li><li>`ad_id`：最多 250 个字符</li><li>`site_id`：最多 250 个字符</li><li>`site_name`：最多 250 个字符</li><li>`channel`：最多 250 个字符</li><li>`ad_account`：最多 250 个字符</li><li>`ad_account_name`：最多 250 个字符</li></ul>这些限制仅适用于以下媒体渠道：<ul><li>`mintegral_int`</li><li>`moloco_int`</li><li>`applovin_int`</li><li>`liftoff_int`</li><li>`aura_int`</li><li>`tiktokglobal_int`</li><li>`pinterest_int`</li><li>`vungle_int`</li><li>`iossearchads_int`</li></ul> |
| API 成本数据可用性 | AppsFlyer 仅向拥有有效 ROI360 资产的客户显示 API 成本数据。如果 ROI360 被停用，来自 API 来源的成本数据将不可用，数据面板仅显示基于 CPI 的成本数据。 |
| Mintegral：广告层级颗粒度 | 要从 Mintegral 获取广告层级颗粒度的成本报告，每个广告账户都需要具备以下广告网络权限：**Sub/Package × Creative 维度**。 |

</Accordion>

<div data-zendesk-anchors="cost-aggregation=%E6%88%90%E6%9C%AC%E6%B1%87%E6%80%BB h_01HC7K2Y627P56F5JH9QT47GB2=%E6%88%90%E6%9C%AC%E6%B1%87%E6%80%BB principles-of-cost-data-aggregation=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E8%81%9A%E5%90%88%E7%9A%84%E5%8E%9F%E5%88%99 h_01HC7K2Y62ZC932EDX00YP7DAW=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E8%81%9A%E5%90%88%E7%9A%84%E5%8E%9F%E5%88%99 h_01HC7K2Y62K78M02ZN034N99T0=cost-aggregation-methods h_01HC7K2Y62YPM3A6Z0HBY58J00=cost-data-availability-and-reports cost-in-the-ua-view=%E8%8E%B7%E5%AE%A2%E8%A7%86%E5%9B%BE%E4%B8%AD%E7%9A%84%E6%88%90%E6%9C%AC h_01KGS7NM964HW175AW2CF59P5K=%E8%8E%B7%E5%AE%A2%E8%A7%86%E5%9B%BE%E4%B8%AD%E7%9A%84%E6%88%90%E6%9C%AC h_01M3VZAVTP7F3TF607B49TGZQ4=%E6%B3%A8%E6%84%8F cost-in-unified-view=%E7%BB%9F%E4%B8%80%E8%A7%86%E5%9B%BE%E4%B8%AD%E7%9A%84%E6%88%90%E6%9C%AC h_01KGS7QG5GNKG1YVACWQKCQFZ4=%E7%BB%9F%E4%B8%80%E8%A7%86%E5%9B%BE%E4%B8%AD%E7%9A%84%E6%88%90%E6%9C%AC example=%E7%A4%BA%E4%BE%8B h_01KGS7R5SJ3NSVJAHG3BM922VS=%E7%A4%BA%E4%BE%8B cost-data-availability-and-reports::865c5bcd=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E5%8F%AF%E7%94%A8%E6%80%A7%E5%92%8C%E6%8A%A5%E5%91%8A h_01HC7K2Y62ZY6HWG5TJDEPHZKH=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E5%8F%AF%E7%94%A8%E6%80%A7%E5%92%8C%E6%8A%A5%E5%91%8A h_01M3VZAVTPK4Q2X817ER2CW62D=%E6%B3%A8%E6%84%8F-1 h_01HC7K2Y62112X308A0Y7DDDRM=cost-prioritization-mechanism h_01HC7K2Y62SZKXD4W0EJGYF6RS=%E7%A4%BA%E4%BE%8B-1 %5Bclosed-beta%5D-cost-split=closed-beta--cost-split h_01KHR3PQTNF5XP7J4HZEYVRK95=closed-beta--cost-split proportional-split-by-conversions=%E6%8C%89%E6%AF%94%E4%BE%8B%E6%8B%86%E5%88%86%E6%8C%89%E8%BD%AC%E5%8C%96%E9%87%8F h_01KHR3PQTNMDX8AGM1C73N7SMK=%E6%8C%89%E6%AF%94%E4%BE%8B%E6%8B%86%E5%88%86%E6%8C%89%E8%BD%AC%E5%8C%96%E9%87%8F h_01KZ8TMT06KNYFZ7VBX1GY07JB=%E6%B3%A8%E6%84%8F-2 equal-split-no-conversions=%E5%B9%B3%E5%9D%87%E6%8B%86%E5%88%86%E6%97%A0%E8%BD%AC%E5%8C%96 h_01KHR3PQTPG8GTHV64MFCM628H=%E5%B9%B3%E5%9D%87%E6%8B%86%E5%88%86%E6%97%A0%E8%BD%AC%E5%8C%96 limitations=%E5%B1%80%E9%99%90%E6%80%A7 h_01KHR3PQTPPJYKXRYKNHM4W95A=%E5%B1%80%E9%99%90%E6%80%A7 list-of-ad-networks=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HC7K2Y63T9GK0WW95YM39B5C=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HC7K2Y63MG10M4Z66VHY5WYW=ad-networks-supporting-cost-api h_01HE0T3TGPZFB2ZBHFGGWXY6AP=changing-campaign-names h_01HE0T3TGQGK6135KM7AYJ7S1G=costs-without-installs h_01HE0T3TGQMK285N8RV48KG8N9=%E7%A4%BA%E4%BE%8B-2 h_01HE0T3TGQ7MSSB09GFNPYFKR1=cost-currency-conversion h_01HJ10FMTJKH48CEXM0G40Y9J1=traits-and-limitations" />
