---
title: 公告：Cost ETL 汇总报告现已支持未归因广告系列成本
deprecated: false
hidden: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-11-09T15:44:20Z'
  edited_at: '2026-11-23T11:45:50Z'
  id: 52838594920465
  locale: zh-cn
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/zh-cn/articles/52838594920465
---
| 部分 | 详情 |
| --- | --- |
| **升级亮点** | Cost ETL 将 Google、Meta 和 TikTok 未归因广告系列的成本（未归因给任何渠道的成本，报告时不含应用 ID）与已归因广告系列的成本（含应用 ID）整合到汇总、地理位置和渠道报告中。此次变更将弃用「全量成本」报告。该报告从 Google、Meta 和 TikTok 的 API 获取广告系列的完整成本数据，且不按归因结果过滤。<br /><br />此前，您需要将全量成本报告中未归因给任何渠道的成本与 Cost ETL 报告中已归因的成本合并。现在，AppsFlyer 会以最准确、最细颗粒度的方式为您整合这些成本。衡量所有 Google、Meta 和 TikTok 广告系列的成本时，您不再需要合并两组报告的数据或对其去重。该功能可以帮助您更轻松地使用 Cost ETL 衡量成本，简化了接入流程。 |
| **生效日期** | 迁移至整合报告分为两个阶段：<ul><li>**第一阶段：** 使用全量成本报告衡量 Google 或 Meta 全量成本的 Cost ETL 客户，包括同时衡量 TikTok 全量成本的客户。在 **2026 年 11 月 17 日**，这些客户会收到一封邮件，提前 30 天通知，以便做好准备。在 **2026 年 12 月 17 日**，AppsFlyer 会将第一阶段的所有客户迁移至整合后的报告，并弃用他们的全量成本报告。</li><li>**第二阶段：** 其他所有 Cost ETL 客户将在 **2027 年第一季度**获得整合报告。这包括使用全量成本报告衡量 TikTok 全量成本，但仅衡量 Google 和 Meta 已归因成本的客户。衡量 DV360 成本的客户，其整合后的报告中还会包含未归因给任何渠道的 DV360 广告系列成本。</li></ul> |
| **所需操作** | 如果您目前使用「全量成本」报告，AppsFlyer 将按推出阶段为您迁移至整合报告。您无需采取任何操作即可开始使用。第一阶段的客户有时间在 2026 年 12 月 17 日之前做好准备。如果您收到邮件，并希望在 12 月 17 日之前完成迁移，请联系您的客户成功经理（CSM）。<br /><br />**为数据管道做好准备：**<ul><li>移除从「全量成本」报告读取不含应用 ID 的广告活动成本数据的所有内部逻辑。</li><li>将所有从「全量成本」报告读取不含应用 ID 的成本数据的 BI 数据管道、数据面板或脚本，改为从「汇总」「地理位置」和「渠道」报告读取数据。</li><li>移除用于合并「全量成本」报告与 Cost ETL 报告中的数据或对这些数据去重的所有逻辑。报告整合后，您不再需要这些逻辑。</li><li>请将任何依赖当前 Cost ETL 数据结构或报告值的逻辑，与整合报告的数据结构保持一致。如需了解差异，请参阅「与「全量成本」报告相比，数据结构、值和覆盖范围的变化」。</li></ul> |
| **需知事项** | 请注意以下事项：<ul><li>**适用客户：** 所有 Cost ETL 客户都将获得整合报告。「所需操作」中的步骤仅适用于目前使用「全量成本」报告的客户。</li><li>**互动平台：** 整合报告新增了一个可选维度：**互动平台**。该维度显示向用户展示广告活动的平台。 AppsFlyer 仅针对未归因给任何渠道的成本报告此维度。如需添加，请在 Cost ETL 报告配置页面选择**互动平台**。 AppsFlyer 会将此维度添加为渠道和地理位置报告的最后一列。汇总报告不包含此维度。</li><li>**默认值：** 未归因成本在报告中会以应用 ID `unknown` 显示。时区（UTC）和币种（USD）与全量成本报告相同。</li><li>**历史数据：** 迁移开始后的前两个月内，AppsFlyer 不会自动回填未归因给任何渠道的成本在长尾日期（第 14 天、第 29 天和第 88 天）的数据。</li></ul>Cost ETL 报告配置页面的**维度**部分新增的**互动平台**维度。<br /><br />地理位置报告中的示例数据。最后一列 `engagement_platform` 显示各广告系列的展示位置平台。 |

<div id="schema-value-and-coverage-changes-compared-to-the-all-cost-report" />

## 与全量成本报告相比，架构、值和覆盖范围的变化

下表对比了整合后的 Cost ETL 报告与目前的全量成本报告。

| 比较项 | 详情 | 全量成本报告（今天） | 整合后的 Cost ETL 报告（变更后） |
| --- | --- | --- | --- |
| 覆盖范围 | 无应用 ID 的成本显示位置 | 仅在全量成本报告中 | 在汇总报告、地理位置报告和渠道报告中 |
| 覆盖范围（Meta） | 无应用 ID 且按渠道颗粒度显示的 Meta 成本 | 不可用 | 在渠道报告中可用 |
| 值 | 无应用 ID 的成本对应的应用 ID | `unknown` | `unknown` |
| 值 | 无应用 ID 的成本对应的操作系统 | 空 | `未知` |
| 数据源架构 | `engagement_platform` 字段 | 该字段仍以旧名称 `platform` 存在。有应用 ID 和无应用 ID 的成本均会出现在报告中。 | 可在 Cost ETL 报告配置页面添加的可选维度。在数据源架构中显示为最后一个字段。仅包含 Google、Meta 和 TikTok 的未归因成本数据。 |
| 成本拆分后的覆盖范围 | Google、Meta 和 TikTok 返回的不含应用 ID 的成本数据，ROI360 会将其匹配到您广告主账户中已启用成本对接的已归因应用 | 不拆分成本。报告中的应用 ID 为 `unknown`。 | 在匹配的已归因应用下报告。 AppsFlyer 按成本拆分逻辑将成本分摊到这些应用。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#closed-beta--cost-split">ROI360 成本聚合概览</Anchor>。 |
| 成本拆分后的覆盖范围 | Google、Meta 和 TikTok 返回的成本数据不含应用 ID，且匹配到您广告主账户之外的已归因应用 | 不拆分成本。报告中的应用 ID 为 `unknown`。 | 不会计入汇总报告，因为无法明确判断这些广告系列的成本是否属于您的广告主账户。 |
| 成本拆分后的覆盖范围 | Google、Meta 和 TikTok 返回的成本数据不含应用 ID，且匹配到未启用成本对接的已归因应用 | 不拆分成本。报告中的应用 ID 为 `unknown`。 | 不会计入汇总报告，因为您在成本对接配置中选择不衡量这些应用的成本。如需使用 ROI360 衡量这些应用的成本，请在成本设置中更新成本对接配置。操作说明请参阅<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data">设置 ROI360 成本 API 以衡量成本数据</Anchor>。 |

<div id="faq" />

## 常见问题

<Accordion title="第一阶段的变更会影响哪些客户？">

第一阶段会影响收取「全量成本」报告、且衡量 Google 或 Meta 全量成本的客户，包括同时衡量 TikTok 全量成本的客户。第一阶段不影响衡量 TikTok 全量成本、但仅衡量 Google 和 Meta 已归因成本的客户，也不影响其他 Cost ETL 客户。这些客户将在第二阶段迁移。

</Accordion>

<Accordion title="全量成本报告停用后会怎样？">

对于此前收到全量成本报告的 Cost ETL 客户，系统将不再在「全量成本」文件夹或表中生成该报告。此后，AppsFlyer 仅在 Cost ETL 的汇总、地理位置和渠道报告中报告未归因广告系列成本以及不含应用 ID 的广告系列成本。

</Accordion>

<Accordion title="整合和弃用是否发生在同一天？">

是的。 AppsFlyer 将您迁移至整合后的报告时，会同时弃用全量成本报告。

</Accordion>

<Accordion title="我需要采取哪些措施，确保数据在变更后保持向后兼容？">

将目前从全量成本报告读取不含应用 ID 的成本数据的所有 BI 数据管道和数据面板，改为读取 Cost ETL 的汇总、地理位置和渠道报告。此外，移除目前用于核对这两组报告的去重逻辑。

</Accordion>

<Accordion title="Cost ETL 报告有哪些变化？">

整合后的报告新增了可选的 **Engagement platform** 字段，并对不含应用 ID 的成本使用默认值。如需查看完整的并排对比，请参阅本文中的「与全量成本报告相比的架构、值和覆盖范围变化」。

</Accordion>

<Accordion title="AppsFlyer 会回填长尾日期未归因给任何渠道的成本吗？">

迁移开始后的前两个月内，AppsFlyer 不会自动回填未归因给任何渠道的成本在长尾日期（第 14 天、第 29 天和第 88 天）的数据。

</Accordion>

<Accordion title="我可以在整合后的报告中按渠道衡量 Meta 的未归因给任何渠道的成本吗？">

是的。整合后的报告支持按渠道和地理位置衡量 Meta 未归因广告系列的成本。目前，全量成本报告中的 Meta 数据没有渠道颗粒度。

</Accordion>

<div data-zendesk-anchors="h_01M70FXD8E2TVET4CDKS373VSX=%E4%B8%8E%E5%85%A8%E9%87%8F%E6%88%90%E6%9C%AC%E6%8A%A5%E5%91%8A%E7%9B%B8%E6%AF%94%E6%9E%B6%E6%9E%84%E5%80%BC%E5%92%8C%E8%A6%86%E7%9B%96%E8%8C%83%E5%9B%B4%E7%9A%84%E5%8F%98%E5%8C%96 h_01M70FXD8EW3H3EV23P0TBXFBN=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98" />
