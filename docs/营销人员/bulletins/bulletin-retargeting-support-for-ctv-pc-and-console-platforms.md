---
title: 公告： CTV、PC 和主机平台现已支持再营销衡量
metadata:
  keywords:
    - Marketers
    - CTV Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - CTV Attribution
  created_at: '2026-07-07T14:08:17Z'
  edited_at: '2026-11-09T14:57:29Z'
  id: 48515925079313
  locale: zh-cn
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/zh-cn/articles/48515925079313
---
| 部分 | 详情 |
| --- | --- |
| **最新动态** | AppsFlyer 现已支持对 CTV、PC 和游戏主机等扩展（非移动）平台进行再营销衡量，包括再互动和再归因。此前，这些平台仅支持新用户获取归因。<br /><br />扩展平台的再营销包括两种转化类型：<ul><li>**再互动**将成效归因于将已安装用户带回应用的广告活动。</li><li>**再归因**（再营销重装）将成效归因于使已卸载用户重新安装并再次打开应用的广告活动。如需了解更多详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/measure-reinstalls#reattribution">再归因</Anchor>衡量。</li></ul>这项更新弥补了衡量用户全生命周期营销的一项关键缺口：要正确将成效归因于那些重新激活用户、推动重复消费以及降低用户流失的广告活动，需要再互动和再归因。这也提高了群组和生命周期价值 的准确性。此前，由于再营销衡量的缺乏，后续的应用活动都只能以原始安装日期为基准，从而导致群组、回本周期和生命周期价值 LTV 分析出现偏差。如需了解 AppsFlyer 如何整体衡量扩展平台广告表现，请参阅<Anchor target="_blank" href="/marketers/zh/docs/ctv-pc-and-console-platform-attribution-concepts">CTV、PC 和主机平台归因的基本概念</Anchor>。 |
| **生效日期** | 2026 年 8 月 1 日 |
| **操作配置** | 配置分为三部分：应用设置、媒体渠道配置，以及归因链接。<ol><li>在<Anchor target="_blank" href="/marketers/zh/docs/app-settings#归因设置">应用设置</Anchor>中，打开**再互动归因**开关。这是该应用衡量再互动表现的总开关。如果此开关关闭，您将无法为该应用的任何媒体渠道启用再互动。</li><li>对于您希望开展再营销的每个合作伙伴或媒体渠道，请在**活跃对接**页面的**对接**标签页中打开**重装归因**以启用再归因计入，并打开**再互动归因**以启用再互动计入。如果您也希望统计浏览型归因，请同时打开**再互动浏览型归因**；否则请保持关闭，仅启用点击归因。</li><li>对于非 SRN 广告平台，请在归因链接中添加 `af_campaign_type=retargeting`。如需自动添加此参数，请在**活跃对接**页面的**归因链接**标签页中打开**启用再营销设置**。有关链接创建流程，请参阅<Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide">再营销归因指南</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/ctv-pc-and-console-platform-direct-attribution-links">CTV、PC 和游戏主机平台直接归因链接</Anchor>。您需要在您的广告系列中使用此链接。</li></ol>**<span id="h_01KZTHWRSZJW2W0JCDCWCK3P5P"></span>备注**<br />Roku 是目前唯一的自归因CTV，PC和主机广告平台（SRN），且仅支持再互动。它不支持再归因，也没有可配置的归因链接。对于 Roku，只要开关已开启，即为启用再营销。 |
| **需知事项** | 在衡量扩展平台上的再营销时，请注意以下事项：<ul><li>**支持的平台：** 扩展平台的再营销适用于除 Android、iOS、Windows Phone 和网站之外的任何平台。实际来说，这包括 CTV、PC 和游戏主机应用。</li><li>**范围：** 此功能仅涵盖非移动平台（CTV、PC、游戏主机）。不支持跨平台再营销到移动端。例如，由 CTV 广告带来的移动应用激活仍不受支持。但是，可以支持网页广告引导用户进行 PC 应用安装是。</li><li>**SRN 限制：** Roku 是目前这些平台上唯一可用的 SRN，仅支持再互动，不支持重新安装或重新归因。但这一情况未必适用于未来新增的其他 SRN。</li><li>**可选窗口：** 再互动窗口（默认 30 天）决定了应用内事件归因于再互动转化的时间段。非活跃窗口（默认 7 天）决定了用户需要保持非活跃状态多长时间才符合再营销条件。这些窗口的运作方式与移动端相同。请参阅<Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide#归因窗口">再营销归因指南</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/set-retargeting-inactivity-window">设置再营销非活跃窗口</Anchor>。</li><li>**结果显示位置：** 仅在 My Dashboards 和 Data Locker 高级报告中显示。经典 Data Locker 报告中没有新的再营销原始数据报告。有关特定平台的数据面板行为，请参阅数据总览面板、获客和再营销 LTV。</li></ul> |