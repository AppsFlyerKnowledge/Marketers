---
title: 更改应用配置中的币种设置
metadata:
  keywords:
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2025-12-24T08:22:42Z'
  edited_at: '2026-11-12T12:59:55Z'
  id: 42223406543249
  locale: zh-cn
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/zh-cn/articles/42223406543249
---
> **概览：** 轻松管理应用的币种设置，让收入报告符合业务需求。本文说明更改币种将如何影响历史数据和未来数据、谁有权更改币种，以及更改币种所需的审批步骤。

<div id="about-changing-app-currency-settings" />

## **关于更改应用币种设置**

默认情况下，AppsFlyer 数据面板会使用您选择的本地币种显示数据。您可以随时切换到美元视图，无需更改应用的实际币种设置。

如果您查看了来自多个应用的数据，且这些应用使用不同的本地币种，数据面板会自动默认以美元显示。

<div id="who-can-change-the-app-currency" />

## **谁可以更改应用币种？**

币种更改取决于您应用中的现有数据：

* **没有收入或成本数据的应用：** 您可以直接更改币种。
* **有收入或成本数据的应用：** 只有 **AppsFlyer 管理员**可以更改币种。  
  如需申请更改币种：

1. 联系您的 AppsFlyer 代表或提交支持工单。
2. 提供您的应用详情。
3. 附上书面批准文件，确认已知悉更改对报告的影响。

<div id="how-currency-changes-impact-your-data" />

## **更改币种如何影响数据**

更改应用币种会影响收入数据的显示和准确性：

<div id="future-data" />

<Accordion title="未来数据">

币种更改后，今后所有包含 af\_revenue 参数的事件均使用新币种。更改后的报告会反映新币种，但时间范围跨越更改日期的报告可能包含不同币种的数据。

</Accordion>

<div id="historical-data-accuracy" />

<Accordion title="历史数据的准确性">

历史数据仍会保留，但可能存在准确性问题：

* 更改前的收入事件仍使用原币种。
* 更改后的收入事件使用新币种。
* 币种混用会导致 LTV 和 ROAS 等指标不准确。

影响如下：

* **历史收入数据较多：** 差异较大。
* **历史收入数据较少：** 影响较小。

</Accordion>

<div id="example" />

### **示例**

<div id="reporting-impacts" />

<Accordion title="报告影响">

如果您在 **10/1** 更改应用货币，收入报告方法将受到以下影响：

| **报表类型** | **10/1 之前** | **跨 10/1** | **10/1 之后** |
| --- | --- | --- | --- |
| **LTV & 群组（D0–180）** | 混用不同货币（数据不准确） | 混用不同货币（数据不准确） | 准确 |
| **活动** | 显示更改前的货币 | 混用不同货币（数据不准确） | 准确 |
| **SSOT** | 截至更改前 7 天的数据准确 | 混用不同货币（数据不准确） | 准确 |

</Accordion>

<div id="important" />

> 🚧 **重要提示！**
>
> * 货币更改是**永久性的**。
> * 历史数据**无法转换或恢复**。
> * 更改前，请与您的 AppsFlyer 客户经理确认所有影响。

<div data-zendesk-anchors="about-changing-app-currency-settings=%E5%85%B3%E4%BA%8E%E6%9B%B4%E6%94%B9%E5%BA%94%E7%94%A8%E5%B8%81%E7%A7%8D%E8%AE%BE%E7%BD%AE h_01KD7Q6FR8VKG3HGXDJC6YB5J3=%E5%85%B3%E4%BA%8E%E6%9B%B4%E6%94%B9%E5%BA%94%E7%94%A8%E5%B8%81%E7%A7%8D%E8%AE%BE%E7%BD%AE who-can-change-the-app-currency=%E8%B0%81%E5%8F%AF%E4%BB%A5%E6%9B%B4%E6%94%B9%E5%BA%94%E7%94%A8%E5%B8%81%E7%A7%8D h_01KD7Q6FR96NRV4SBRQ8YEW12X=%E8%B0%81%E5%8F%AF%E4%BB%A5%E6%9B%B4%E6%94%B9%E5%BA%94%E7%94%A8%E5%B8%81%E7%A7%8D how-currency-changes-impact-your-data=%E6%9B%B4%E6%94%B9%E5%B8%81%E7%A7%8D%E5%A6%82%E4%BD%95%E5%BD%B1%E5%93%8D%E6%95%B0%E6%8D%AE h_01KD7Q6FRB9TCV2N0KT2N4599A=%E6%9B%B4%E6%94%B9%E5%B8%81%E7%A7%8D%E5%A6%82%E4%BD%95%E5%BD%B1%E5%93%8D%E6%95%B0%E6%8D%AE h_01KD7QJQ4FF197R69RAD5Q6KKT=future-data h_01KD7QM57R8TJY5T10R36EB1P9=historical-data-accuracy example=%E7%A4%BA%E4%BE%8B h_01KD7QW856FFEQ779153KNCYW6=%E7%A4%BA%E4%BE%8B h_01KD7QG6CB2KFGXE6D4M46B65H=reporting-impacts h_01KD7QS7EYS21KX0Q9WB7ETV99=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA" />
