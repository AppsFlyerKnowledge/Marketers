---
title: My Dashboards 中的活跃数据指标
metadata:
  keywords:
    - Ad Networks
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maya-kahane
    - Marketers
    - Marketing Analytics
    - Ad Networks
  created_at: '2025-09-09T10:46:09Z'
  edited_at: '2026-12-03T12:43:34Z'
  id: 38874924986001
  locale: zh-cn
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/zh-cn/articles/38874924986001
---
> **概览：** 借助<Anchor target="_blank" href="/marketers/zh/docs/my-dashboards">My Dashboards</Anchor> 中的活动指标，您可以更准确、更灵活地快速评估任意日期范围内的应用表现，发现用户互动趋势、分析收入，并及早发现问题。

<div id="note" />

> 📘 **注意**
>
> 净收入指标将于 2026 年 7 月至 8 月期间分阶段向客户开放。如果您尚未看到这些内容，无需采取任何操作，这些指标会在此期间对您的账户开放。请参见 <Anchor target="_blank" href="/marketers/zh/docs/bulletin-cohort-and-activity-metrics-update-in-my-dashboards">公告：My Dashboards 中的群组和活动指标更新</Anchor>。

<div id="about-activity-metrics" />

## 关于活动指标

My Dashboards 中的活动指标支持用户在同一处分析活动、LTV 和群组数据。这使您能够通过以下方式监控业务表现并获得更深入的洞察：

* 基于实时数据分析**用户活动和黏性**。
* 衡量**事件表现、收入和应用打开趋势**。  
  在同一数据面板中统一查看 **LTV、实际和群组** 各周期的数据。
* 通过**按日或按月**（活跃用户）拆分，自定义报告。

注意：在 My Dashboards 中，**活跃维度数据** 已更名为 **实际数据**。此次更名旨在明确：这些指标反映的是所选日期范围内的真实用户行为，与 LTV 汇总数据无关。同时，Actual 也是应用打开、毛利润和总收入的默认统计周期。

<div id="dashboard-information" />

## 数据面板信息

**活动视图**

**活动视图** 模板可帮助营销人员快速评估应用表现、发现用户互动趋势、分析收入并及早发现问题，从而更快地在各广告系列和平台中作出数据驱动的决策。

**在数据面板中添加微件**

要向数据面板添加微件，请点击数据面板右上角的<strong>「+ 新建」</strong>按钮，然后选择要创建的微件类型：表、KPI、图表、应用内事件表、应用内事件图表、文本或自定义指标。如需了解详细操作步骤，请参见 <Anchor target="_blank" href="/marketers/zh/docs/my-dashboards#add-widget">此处</Anchor>。

**在图表或表格中添加指标**

在「图表设置」或「表格设置」对话框中， 点击「指标」旁的 + 号。

然后，您可以按维度添加分组并选择筛选条件。

如需了解更详细的操作步骤，请参见<Anchor target="_blank" href="/marketers/zh/docs/my-dashboards#add-metric">此处</Anchor>。

<div id="available-activity-metrics" />

## 可用的活动指标

* 除活跃用户、过去 31 天的活跃用户和 DAU/MAU 外，其余所有指标均支持群组周期和 LTV 分析。

| **指标** | **描述** |
| --- | --- |
| 活跃用户 | <ul><li>根据所选时间拆分设置，基于应用打开数据统计所选时间段内至少打开过一次应用的独立活跃用户数量。</li><li>如果选择按日拆分，则显示为 DAU。</li><li>如果选择按月拆分，则显示为 MAU。</li><li>在折线图、柱状图或按日期分组的表格中查看时，显示为 DAU。</li><li>如需了解如何查询 DAU 和 MAU 的原始数据报告，请参见：<Anchor target="_blank" href="/marketers/zh/docs/calculate-daily-and-monthly-active-users-dau-and-mau">计算日活跃用户和月活跃用户（DAU 和 MAU）</Anchor>。</li></ul> |
| 最近 31 天内的活跃用户 | 过去 31 天内至少打开过一次应用的独立用户数量（每位用户仅统计一次）（不按自然月计算）。 |
| DAU/MAU | 回访用户比例（用户粘性）。<br /><br />例如，DAU/MAU 比率为 50%，表示平均每位用户在过去 31 天中有 15 天打开过应用。<br /><br />DAU/MAU 比率用于衡量用户粘性，也能反映用户留存的大致情况。<br /><br />公式：日活跃用户数 / 最近 31 天内的活跃用户数 |
| 应用打开数 | 所选日期范围内的应用打开次数。 |
| 总收入 | 所选时间段内产生的收入。收入包括应用内购买收入和广告收入。 |
| 净收入 | 所选时间段内的净收入，由 af\_net\_revenue 事件参数汇总得出。对于使用 ROI360 应用商店收入的应用，该值为总收入减去应用商店费用和税费（净收入 = 总收入 - 应用商店费用 - 税费）；自行发送 af\_net\_revenue 的应用则自行定义计算方式。 |
| 首次访问 | 网页端应用的首次访问次数。仅适用于 网页端应用。统计 conversion\_name = first\_visit 的记录行数。仅适用于网页端应用。 |
| 再次访问 | 网页端应用的非自然回访次数。统计 conversion\_name = revisit 的记录行数。仅适用于网页端应用。 |
| 获客 | 仅适用于跨平台归因或网页端应用。对于网页端应用，除非配置了获客事件，否则获客数等于首次访问次数。对于移动应用，获客数等于安装量。同时查看多个应用时，获客数 = 安装量 + 首次访问次数（或客户配置的自定义 Web 事件）。 |

<div id="available-in-app-metrics" />

## 可用应用内指标

| **指标** | **描述** |
| --- | --- |
| 转化率 | 完成该事件的独立用户数（归因到的转化）占比。计算公式：事件独立用户数 / 归因到的转化数 × 100 |
| 独立用户数 | 完成该事件的独立用户数（即归因到的转化数） |
| 平均数量 | 每次归因对应的事件平均触发次数。<br /><br />计算公式：事件数量 / 归因到的转化数 |
| eCPA | 实际单次用户行为（事件）的平均成本。<br /><br />公式：成本 / 触发该事件的去重用户数 |
| 计数 | 该事件的完成次数 |
| 收入 | 该事件带来的收入 |
| ARPU | 每位用户的平均收入。<br /><br />公式：收入 / 去重用户数（用户数 = 归因数） |
| 毛利润 | 收入 - 成本 |
| ROAS | 广告支出回报率。<br /><br />公式：收入 / 成本 * 100 |
| ROI | 投资回报率。<br /><br />公式：（收入 - 成本）/ 成本 * 100 |
| 净收入 | 该事件带来的净收入（扣除应用商店费用和税费后）。 |
| 净 ARPU | 每位用户的平均净收入。<br /><br />公式：净收入 / 去重用户数（用户数 = 归因数） |
| 净利润 | 净收入 - 成本 |
| 净 ROAS | 基于净收入计算的广告支出回报率。<br /><br />公式：净收入 / 成本 * 100 |
| 净ROI | 基于净收入计算的投资回报率。<br /><br />公式：（净收入 - 成本）/ 成本 * 100 |

**净收入指标**

净收入指标（净收入、净 ROI、净 ROAS、净 ARPU、净利润）显示净收入，而不是总收入。净收入取自 af\_net\_revenue 中发送的值，具体计算方式由广告主定义（例如扣除商店费用和/或税费后的收入、毛利，或扣除服务费后的收入）。对于使用 ROI360 商店收入的应用，AppsFlyer 以总收入减去应用商店费用和税费来计算净收入（净收入 = 总收入 - 商店费用 - 税费）。

与常规收入指标使用 af\_revenue 一样，该值来自您发送的应用内事件中的 af\_net\_revenue 参数。该值以 af\_currency 指定的交易货币表示（默认为 USD）。

该值的填充方式：

* 如果应用启用了 **ROI360 商店收入**，AppsFlyer 会在其记录的应用内购买事件和订阅事件中自动填充 af\_net\_revenue。
* 否则，该值来自您在应用内事件中发送的 af\_net\_revenue 参数。
* 如果两种方式均未提供净收入，该指标会显示 N/A。

请参阅<Anchor target="_blank" href="/marketers/zh/docs/about-roi360-store-revenue">关于 ROI360 商店收入</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-event-structure">应用内事件 - 事件结构</Anchor>。

<div id="supported-filter-and-group-by-dimensions" />

## 支持的筛选与分组维度

您可以通过以下维度对活动指标进行分组和筛选：

* 按日拆分
  * 广告
  * 广告 ID
  * 广告组
  * 广告组 ID
  * 应用
  * 归因类型
  * 归因到的触点类型
  * 广告活动
  * 广告系列 ID
  * 渠道
  * 地理位置
  * 日期
  * 关键词
  * 媒体渠道
  * 代理
  * 网站 ID
  * 平台
  * 子参数1
  * 数据来源
  * 互动类型
  * 互动目标位置
  * 安装应用的应用商店
* 按月细分
  * 应用
  * 广告活动
  * 广告系列 ID
  * 地理位置
  * 月份
  * 媒体渠道
  * 代理

<div id="specifications-and-limitations" />

## 规格与限制

| **规格** | **说明** |
| --- | --- |
| 时间颗粒度 | 对于 Web、CTV、PC 和游戏主机应用，群组和活动数据仅支持按天颗粒度。这些平台不支持按周或按月细分。 |
| 广告变现收入 | 不支持实时数据。 |
| 净收入指标：统计周期 | 支持活动和群组指标。不支持 LTV。 |
| 净收入指标：广告变现收入 | 净收入指标不包含广告变现收入事件。<br /><br />**提示：** 如需查看包含广告变现收入的净收入，请创建自定义指标，将广告变现收入加到净收入中，例如：净收入 + 收入（事件：af\_ad\_revenue）。请参阅 <Anchor target="_blank" href="/marketers/zh/docs/beta-set-up-custom-metrics-in-my-dashboards">在 My Dashboards 中设置自定义指标</Anchor>。 |
| 净收入指标：归因来源 | 不支持 SKAN 和 SSOT。 |
| 净收入指标：平台 | 仅支持 Android 和 iOS（移动端）。 |
| 时区 | 除以下指标仅支持 UTC 时区外，其余指标均支持本地时区：<ul><li>最近 31 天内的活跃用户</li><li>DAU/MAU</li><li>按月分组的活跃用户（MAU）</li></ul> |
| 图表 | 目前支持以折线图或柱状图形式展示 **DAU** |
| 微件 | KPI 和表格微件支持所有活动指标。 |
| 按日数据范围 | 单个视图最多支持 90 天 |
| 卸载事件 | 不包括在活动数据中 |
| 历史数据 | 最多支持近 3 年（按日） |
| 地理分组 | 基于安装时的地理位置；最多支持前 62 个地理位置 |
| 应用打开指标 | <ul><li>自 2025 年 2 月 1 日起，活动数据已统一用于获客与再营销</li></ul> |
| 来自应用内事件的独立用户和活跃用户 | My Dashboards 中的**来自应用内事件的独立用户**和**活跃用户**基于统计估算算法得出，该算法可减少对用户的重复计数，从而在不同指标和视图中提供一致、可靠的用户活动衡量结果。 |

<div data-zendesk-anchors="h_01KXNJ1RB3ZWVG9SASCRNSS9N1=%E6%B3%A8%E6%84%8F about-activity-metrics=%E5%85%B3%E4%BA%8E%E6%B4%BB%E5%8A%A8%E6%8C%87%E6%A0%87 h_01K4Q11V7F3KCHT69SC90J54Q6=%E5%85%B3%E4%BA%8E%E6%B4%BB%E5%8A%A8%E6%8C%87%E6%A0%87 dashboard-information=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%BF%A1%E6%81%AF h_01K4Q11V7MV95K09VC3D0190V3=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%BF%A1%E6%81%AF available-activity-metrics=%E5%8F%AF%E7%94%A8%E7%9A%84%E6%B4%BB%E5%8A%A8%E6%8C%87%E6%A0%87 h_01K4Q11V7QY8DB1FNRG3AJBDWR=%E5%8F%AF%E7%94%A8%E7%9A%84%E6%B4%BB%E5%8A%A8%E6%8C%87%E6%A0%87 available-inapp-metrics=%E5%8F%AF%E7%94%A8%E5%BA%94%E7%94%A8%E5%86%85%E6%8C%87%E6%A0%87 h_01K4Q11V7Z4Y4TWT5E2J0354JA=%E5%8F%AF%E7%94%A8%E5%BA%94%E7%94%A8%E5%86%85%E6%8C%87%E6%A0%87 supported-filter-and-group-by-dimensions=%E6%94%AF%E6%8C%81%E7%9A%84%E7%AD%9B%E9%80%89%E4%B8%8E%E5%88%86%E7%BB%84%E7%BB%B4%E5%BA%A6 h_01K4Q11V86S336QH6ZG5XS5AWG=%E6%94%AF%E6%8C%81%E7%9A%84%E7%AD%9B%E9%80%89%E4%B8%8E%E5%88%86%E7%BB%84%E7%BB%B4%E5%BA%A6 specifications-and-limitations=%E8%A7%84%E6%A0%BC%E4%B8%8E%E9%99%90%E5%88%B6 h_01K4Q11V8DCBT4CY5MJZ44X7SX=%E8%A7%84%E6%A0%BC%E4%B8%8E%E9%99%90%E5%88%B6" />
