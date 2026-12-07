---
title: ROI360 指南——广告收入归因
metadata:
  keywords:
    - ad revenue
    - ad monetization
    - monetization
    - Advertisers
    - adrevenue
    - Premium
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2016-12-12T10:53:27Z'
  edited_at: '2026-12-06T09:44:57Z'
  id: 217490046
  locale: zh-cn
  section: Revenue analysis
  section_id: 6551069075089
  url: https://support.appsflyer.com/hc/zh-cn/articles/217490046
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** 归因广告收入，完善用户生命周期价值（LTV）表现视图。

<Image align="center" alt="Attributes_ad_revenue.png" src="https://files.readme.io/e512531f0363fcda600fbad8ca8e5081d882b5721fb35fc9c449f8774859a5da-small-15734558614033.png" />

<div id="ad-revenue-attribution" />

## 广告收入归因

* 以横幅、积分墙、插屏等形式在应用内展示广告，产生广告收入。
* 将广告收入与应用内购买收入和订阅收入结合，即可全面了解用户的 LTV。将用户 LTV 与媒体投放广告系列匹配，即可确定 ROI，并在平台上进行分析。

**已归因广告收入数据**：

* 通过服务器 API 或应用内嵌入的报告 SDK，从广告聚合平台或广告变现平台获取（包括 iOS 14）。
* 归因给最初带来该用户的媒体渠道，例如：
  * 用户看到广告平台 A 的广告后，下载您的应用。
  * 您的应用内会展示广告。
  * 无论由谁发布广告，广告收入都会归因给广告平台 A（负责用户获取）。
* 报告颗粒度取决于变现广告平台的对接和广告收入归因类型。

<Accordion title="广告收入归因的对接类型">

数据的准确度和时效性取决于广告收入归因的对接方式，如下表所示。

**注意**：SDK 对接类型需要开发者协助实施。 S2S 对接类型要求您具备正确的广告平台凭据。

| 广告收入归因的对接类型 | 描述 |
| --- | --- |
| [汇总层级](#h_01JYRKB8Q3D3W0FM75VH78XQTS)通过 S2S API 上报 | <ul><li>AppsFlyer 每日接收按地理位置细分的收入数据。</li><li>每次操作的有效收入（eRPA）等于收入除以触发事件发生的次数。</li><li>触发事件可以是应用打开或应用中设置的特定应用内事件。</li><li>如果您使用广告聚合平台，请先停用通过该平台聚合的变现渠道的广告收入对接，再启用与该平台的广告收入对接。否则会产生 重复 数据。</li><li>原始数据报告中不提供这些数据，也无法通过回传或获客信号与广告平台共享。</li></ul> |
| [设备层级](#01ECF1PZ36R9W7A0X4WBR95JDS)通过 S2S API 上报 | <ul><li>聚合平台或变现广告平台会在设备层级按用户上报收入。并非所有广告平台都支持设备层级的数据颗粒度。</li><li>这部分收入会归因给带来该用户的媒体渠道。也就是说，AppsFlyer 的广告收入归因遵循平台的归因规则，包括再营销归因规则。</li><li>如果您使用广告聚合平台，请先停用通过该平台聚合的变现渠道的广告收入对接，再启用与该平台的广告收入对接。否则会产生 重复 数据。</li><li>通过 S2S API 对接的设备层级数据涵盖 100% 的广告收入，在各类广告收入对接方式中数据准确度最高。</li><li>原始数据报告中可查看这些数据，且只能通过<Anchor target="_blank" href="/marketers/zh/docs/share-ad-revenue-data-with-partners">获客信号</Anchor>与广告平台共享。</li><li>对于 Android：请确保开发者已启用 AppSet\_id 的收集，因为某些聚合平台可能只提供这一标识符。请参阅开发者指南：[采集 AppSet ID](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id)。</li></ul> |
| 通过 SDK 的展示层级 | <ul><li>「展示层级」指 AppsFlyer 接收数据的方式。数据最终可能按其他颗粒度层级报告（例如设备层级）。</li><li>聚合平台或变现广告平台会在展示层级按用户上报收入。并非所有广告平台都支持展示层级颗粒度。</li><li>这部分收入会归因给带来该用户的媒体渠道。也就是说，AppsFlyer 的广告收入归因遵循平台中的归因规则，包括再营销归因规则。</li><li>如果您使用广告聚合平台，请先停用通过该平台聚合的变现渠道的广告收入对接，再启用与该平台的广告收入对接。否则会产生重复数据。</li><li>在所有广告收入对接类型中，通过 SDK 的展示层级数据时效性最佳。</li><li>支持 SKAN（SKAdNetwork）。</li><li>如果您使用的广告聚合平台不在 AppsFlyer 对接渠道列表中，则必须选择「通过 SDK 上报展示层级数据」作为对接类型。在广告收入 SDK 中，开发者需将 mediation\_network 设为 customMediation。</li><li>您只能通过<Anchor target="_blank" href="/marketers/zh/docs/share-ad-revenue-data-with-partners">回传</Anchor>向广告平台共享数据。</li></ul> |
| 展示层级（通过 SDK）+ 设备层级（通过 S2S API） | <ul><li>系统支持在第 X 天对通过 SDK 接收的展示层级数据进行归因并生成报告，并从第 1 天起使用通过 API 接收的设备层级数据替换这些数据。**注意**：对于 Android，来自未知设备（无可用设备 ID）的 SDK 上报数据不会被通过 API 到达的数据替换。</li><li>兼具数据时效性和准确性。也就是说，您可以在第 X 天获得当天数据，并在第 X+1 天及之后获得准确数据。</li><li>支持 SKAN。</li><li>可以通过<Anchor target="_blank" href="/marketers/zh/docs/share-ad-revenue-data-with-partners">回传和获客信号</Anchor>向广告平台共享数据。</li><li>对于 Android：请确保开发者已启用 AppSet\_id 采集，因为部分广告聚合平台可能只提供这一标识符。请参阅开发者指南：[采集 AppSet ID](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id)。</li></ul> |

</Accordion>

<div id="implementation" />

## 实施

以下章节介绍可用的广告收入归因类型，以及部署和维护所需的工作流程与步骤。

<Accordion title="广告收入平台的对接方式">

**开始之前**：

* 请要求已对接广告收入的渠道向您提供 API 凭证。

<div id="tip" />

> 👍 **提示**
>
> 如需一次性为多个应用配置对接，请使用 API。请参阅<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-ad-revenue-partner-integrations-via-api">通过 API 配置 ROI360 广告收入渠道对接</Anchor>。

**如需启用与广告收入广告平台的对接**：

1. 在 AppsFlyer 侧边栏中，选择 **设置** > **收入设置** > **广告收入**。
2. 在广告收入对接中，点击 **新建广告收入对接**。
3. 选择广告收入渠道，然后点击**下一步**。

   <Image align="center" alt="ad revenue 3.6(2).png" src="https://files.readme.io/8ccba7d0909c15e92507bc55c7bf2bf003e1a9431fb6bd1d32a0f41959f7a904-47792643579153.png" />

   <div id="note" />

   > 📘 **注意**
   >
   > 如果您的广告聚合解决方案未显示在支持的渠道列表中，请选择**自定义聚合**，并通过 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/gs-ad-revenue">AppsFlyer 广告收入 SDK API</Anchor> 进行对接。

4. 选择您想要接收的广告收入数据类型。**注意**：并非所有广告平台都提供下列全部选项。
   * 归因收入（Attributed Revenue） 是指可归因到获客渠道的收入数据。归因记录报告分为以下两种：
     * [汇总层级](#h_01JYRKB8Q3D3W0FM75VH78XQTS)通过 S2S API 上报。
       * 选择作为广告收入计算依据的事件。例如，如果选择 af\_app\_opened 事件，广告收入总额将分摊到所有应用打开事件，从而得出每次应用打开对应的广告收入。
     * 通过 S2S API 上报设备层级数据。
       * **对于 Android：** 请确保开发者启用 `app_set_id` 收集功能，因为某些聚合变现平台可能只提供这一标识符。请参阅开发者关于[收集 AppSet ID](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id) 的说明。
       * **注意**：如果您要为聚合变现平台启用设备层级广告收入 API，必须停用该平台所对接的变现广告平台的广告收入对接。否则会产生重复数据。
     * 通过 SDK 上报展示层级数据。
       * 请让您的应用开发者对接 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/gs-ad-revenue">AppsFlyer 广告收入 SDK API</Anchor>。
     * **推荐：** 展示层级（通过 SDK）与设备层级（通过 S2S API）。
       * 请让您的应用开发者对接 [AppsFlyer 广告收入 SDK API](https://dev.appsflyer.com/hc/docs/gs-ad-revenue)。
     * **对于 Android：** 请确保开发者启用 `app_set_id` 收集功能，因为某些聚合变现平台可能只提供这一标识符。请参阅开发者关于[收集 AppSet ID](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id) 的说明。
     * **注意**：如果您使用聚合变现平台，请先停用通过该平台对接的变现渠道的广告收入对接，再启用与该平台的广告收入对接。否则会产生重复数据。
5. 根据已对接渠道的要求，填写 API 凭证或登录。此处填写的信息与 SDK 对接无关。
6. 点击 **保存**。
7. 点击**测试连接**。
   * 如果界面显示成功信息，则表示您已完成该流程。
   * 如果显示其他信息，请查看[广告收入对接状态和测试表](#01ECF1PZ32Z4C20NADJ2SF3EPC)，按建议采取纠正措施，然后重复上述步骤。
8. AppsFlyer 每天多次从渠道侧收集数据。如需了解更多信息，请参阅[数据时效性](#01H8V10BKK6N5XJ6GHKC201E3Y)。
9. 【可选】核查您在 AppsFlyer 中看到的广告收入数据，并将其与聚合平台和获客渠道数据面板中的广告收入数据进行对比。<Anchor target="_blank" href="/marketers/zh/docs/compare-roi360-ad-revenue-data-with-partner-data">了解更多</Anchor>
10. 【可选】通过<Anchor target="_blank" href="/marketers/zh/docs/share-ad-revenue-data-with-partners">获客信号和广告收入时间回传</Anchor>，向获客渠道分享广告收入数据。

**注意**：如果您从一种对接类型更改为另一种，对接变更将在次日 UTC 时间凌晨 12 点生效。

</Accordion>

<Accordion title="查看、修改或删除广告收入对接渠道">

<Image align="center" alt="delete_edit_adi.png" src="https://files.readme.io/2d2153ec3248061dab4072e1d981e237f553e32824a68e392ae239778b307610-47792653636113.png" />

**如需查看、修改或删除您与广告收入平台的对接，请按以下方式操作**：

1. 在 AppsFlyer 侧边栏中，选择 **设置** > **收入设置** > **广告收入** ，然后选择您的应用。  
   界面会列出您所有的渠道对接，包括对应的产品和对接类型、对接状态以及广告收入事件名称。
2. 将鼠标悬停在相关对接上，然后根据实际需要点击**编辑**或**删除**。

如需一次性查看、更新或删除多个应用的对接，请使用 API。请参阅<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-ad-revenue-partner-integrations-via-api">通过 API 配置 ROI360 广告收入渠道对接</Anchor>。

</Accordion>

<Accordion title="对相互对应的广告收入去重">

如果应用使用两个采用 API 对接方式（汇总层级或设备层级）的<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-knowledge-base-glossary#mediation-platform">聚合平台</Anchor>，且这两个平台都关联同一个<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-knowledge-base-glossary#monetization-network">变现广告平台</Anchor>，广告收入数据可能部分重复。这种情况下，每个聚合平台都会上报其关联的变现广告平台产生的全部广告收入，无论这些收入是否仅在其中一个平台进行聚合时产生。

**如需在两个聚合平台同时上报相互对应的广告收入时尽量避免出现数据重复，请按以下方式操作**：

* 若可用，请通过 SDK 使用展示级别的对接。通过这种方式上报的曝光层级数据不会去重。 SDK 对每次曝光只上报一次，因此没有需要去除的重复数据。
* 对于**通过 API** 进行的对接，请对广告收入去重：
  1. 在 AppsFlyer 侧边栏中，选择 **设置** > **收入设置** > **广告收入**。
  2. 在**常规设置**中，勾选 **两个聚合渠道相互引用对方的数据时，对广告收入去重**。**注意**：如果这两个聚合平台聚合的是不同的广告格式，请勿勾选此复选框。例如，平台 1 展示横幅广告和插屏广告，而平台 2 展示开屏广告和原生广告。

     <div id="note-1" />

     > 📘 **注意**
     >
     > 以下情况始终不受此设置影响：
     >
     > * **曝光层级（SDK）对接** — 所有渠道。
     > * **设备层级（API）对接** - 适用于 AppLovin MAX 或 ironSource (Unity LevelPlay)
     >
     > 这些对接的数据本来就没有重复，因此无需去重。


<Image align="center" alt="dedup.png" src="https://files.readme.io/a739bc7e3557913bf6a67afa74a71dd72673d5b4e4d6bbe1d3ef872e46609422-47792653637265.png" />

</Accordion>

<Accordion title="按应用打开或应用内事件汇总数据">

汇总级别广告收入数据的作用原理如下：

* 已对接的广告平台按地理位置细分上报每日总收入。
* AppsFlyer 的 eRPA（实际用户行为平均收入）计算方式为：广告收入/某个事件的触发次数。
* AppsFlyer 为每台已归因设备创建一个 \_monetized 事件，其中包含该设备的 eRPA 总额。如 ad\_matched\_monetized。
* 通过 eRPA 将收入归因到媒体渠道。
* 您可以使用以下任一事件类型：
  * **特有变现应用内事件** 要求对应用进行修改。
  * **af\_app\_opened** 事件，默认可用。
* 请勿在上报广告收入对接的同时，在应用内事件中上报广告收入金额。这样做会导致广告收入在数据面板中重复，因为 AppsFlyer 通过对接从变现广告平台获取收入数据。

<div id="aggregate-ad-revenue-using-events" />

#### 按事件汇总广告收入

| 事件方法 | 实现方式 | 注意事项 |
| --- | --- | --- |
| 特有变现应用内事件 | <ul><li>在展示广告时设置应用内事件</li><li>这样可提供用户行为的不重复计数，使 eRPA 计算更准确</li><li>还可以通过为每个变现广告平台设置不同的应用内事件，进一步优化。这样做可让您按变现广告平台细分收入<br />完整说明请参阅下表。</li></ul> | <ul><li>需要开发者修改应用</li><li>可以在数据面板中按变现广告平台细分收入</li></ul> |
| af\_app\_opened 事件 | <ul><li>默认情况下，af\_app\_opened 事件由 AppsFlyer SDK 发送</li><li>每次用户会话都会触发</li></ul> | <ul><li>无需修改应用</li><li>实施快捷</li><li>除非每次会话只展示一个广告，否则 eRPA 值会严重失真</li><li>无法按变现广告平台细分收入</li><li>该事件涉及所有打开应用的用户，您无法得知用户是否愿意观看广告</li></ul> |

<div id="comparison-of-in-app-event-methods" />

#### 应用内事件方法对比

| 方法 | 优点 | 缺点 | 注意事项 |
| --- | --- | --- | --- |
| 为所有广告平台使用同一个事件。例如 ad\_watched。这会自动生成包含变现详情的 ad\_watched\_monetized 事件 | 实施最简单 | 没有质量信息，例如各广告平台的点击次数和广告收入 | <ul><li>最适合主要目标是找出带来最倾向于点击广告的用户的来源/广告系列的情况。</li><li>不适合用于比较变现广告平台的表现。</li></ul> |
| <strong>（最佳实践）</strong>为每个广告平台分配一个专属的广告观看事件。例如：ad\_watch\_admob，<br /><br /> ad\_watch\_vungle. | 除原始数据外，还可以在数据面板中全面查看并对比各变现广告平台。 | 广告收入不会累积在单个事件下。事件数量等于广告平台数量 | 可在数据面板中对比各变现广告平台。通过为每个广告平台使用一个应用内事件，按广告平台区分广告收入。 |

</Accordion>

<Accordion title="广告收入对接状态和测试">

广告收入对接的运行状态如下：

* <Anchor target="_blank" href="/marketers/zh/docs/dashboard-cost-and-ad-revenue-status">成本和广告收入对接状态数据面板</Anchor>：集中列出您账户中一个或多个应用已启用广告收入对接的渠道。
* **测试连接按钮：** 添加或编辑广告收入对接时可用。用它来检查对接是否正常运行。

要验证对接是否正常运行：

1. 点击**测试连接**。
2. 系统会显示成功信息 — **API key verified**（适用于基于 API 的对接）或 **Authentication was successful**（适用于 SDK 对接）。如果显示任何其他信息，请按照下表中的纠正措施指引操作。

| 状态 | 含义 | 备注/所需操作 |
| --- | --- | --- |
| API key verified（API Key 已验证） | 连接正常，可以拉取数据。 AppsFlyer 每天多次收集数据。如需了解更多信息，请参阅[数据时效性](#01H8V10BKK6N5XJ6GHKC201E3Y)。 | 无 |
| Authentication was successful | 已从 SDK 收到有效的广告收入事件。 | 无 |
| Invalid credentials | 提供的一项或多项凭证不正确。 | 请从广告收入渠道获取正确的凭证 |
| Missing configuration details | 一个或多个凭证字段不完整 | 在广告收入渠道的数据面板中获取凭证，或联系该渠道索取凭证 |
| 未找到事件 | 最近未从 SDK 收到有效的广告收入事件。 | 请确认 SDK 对接已完成，并且正在发送测试事件。您可以使用<Anchor target="_blank" href="/marketers/zh/docs/testing-the-sdk-integration-for-marketers#view-live-events">实时事件查看器</Anchor>实时验证事件传送情况。 |

<div id="note-2" />

> 📘 **注意**
>
> 对于 SDK 对接，您还可以使用<Anchor target="_blank" href="/marketers/zh/docs/testing-the-sdk-integration-for-marketers#view-live-events">实时事件查看器</Anchor>验证广告收入事件是否已实时记录。请注意，该查看器仅显示从已注册测试设备发送的事件。

</Accordion>

<div id="ad-revenue-data" />

## 广告收入数据

您可以通过 AppsFlyer 数据面板和原始数据报告查看广告收入数据。

<Accordion title="汇总层级的广告收入数据">

广告收入反映不同来源用户随时间推移的质量。随着用户持续打开应用并与广告互动，其 LTV 会不断增加。

**注意**：不同数据面板和报告中的广告收入数据可能存在差异。

广告收入归因可通过以下方式查看：

* 基于 LTV：
  * 数据面板：Overview、Events
  * LTV 报告
  * 群组数据面板和报告
  * Master API
* 基于活动：
  * 数据面板：Activity
  * 广告收入原始数据

<div id="overview-dashboard---aggregated-performance-report" />

#### **Overview 数据面板 - 汇总表现报告**

<Image align="center" alt="" src="https://files.readme.io/f3ea2c79ed42c59d26f6f82d7f68e20b319a005e6a3131239b99f13db59b3cff-47792643589393.png" />

在 Overview 数据面板中：

* 包括收入在内的数值均为 LTV。请参阅 <Anchor target="_blank" href="/marketers/zh/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV 与活动数据对比</Anchor>。
* **收入**列包含所有收入，包括广告收入和应用内购买。
* 向下钻取广告层级（媒体渠道、广告系列、广告组、地理位置），即可在报告中查看 **monetized** 事件。

**Events 数据面板**

<Image align="center" alt="" src="https://files.readme.io/c7c8fddb68f705a7be694afdde6faf387cf34b79abfbc68c39e53823549a385d-47792643591057.png" />

在 Activity 数据面板中：

* 包括收入在内的数值均基于活动日期。请参阅 <Anchor target="_blank" href="/marketers/zh/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV 与活动数据对比</Anchor>。
* **每用户平均操作数**表示用户与应用中展示的广告互动的倾向。

<div id="examples" />

#### 示例

三位用户于 2017 年 12 月 31 日安装了一款应用。它们的归因情况如下：

* 用户 A：广告平台 A
* 用户 B：广告平台 B
* 用户 C：自然量

该应用对接了五个不同的变现广告平台。每个平台都使用 AppsFlyer SDK 的一个专属应用内事件，如下所示：

* Meta Audience Network：fb\_ad\_view
* Chartboost：chartboost\_ad\_view
* Admob：admob\_ad\_view
* Applovin：applovin\_ad\_view
* IronSource：is\_ad\_view

用户安装后四天内，会看到如下广告：

| 用户 | 获客广告平台 | fb\_  <br />ad\_view | chartboost\_  <br />ad\_view | admob\_  <br />ad\_view | applovin\_  <br />ad\_view | is\_ad\_view | 总计 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 广告平台 A<br /><br />2017-12-31 | 2018-01-01<br /><br />$1 | 2018-01-02<br /><br />$1 | 2018-01-03<br /><br />$1 | 2018-01-04<br /><br />$1 |  | $4 |
| B | 广告平台 B<br /><br />2017-12-31 | 2018-01-02<br /><br />$1 |  | 2018-01-04<br /><br />$1 |  |  | $2 |
| C | 自然量<br /><br />2017-12-31 | 2018-01-01<br /><br />$1 |  |  |  | 2018-01-02<br /><br />$1 | $2 |

查看这些数据，我们现在可以汇总每位用户每天（及每个应用内事件）产生的收入：

| 用户 | 2018-01-01 | 2018-01-02 | 2018-01-03 | 2018-01-04 | LTV 总计 |
| --- | --- | --- | --- | --- | --- |
| A | $1 | $1 | $1 | $1 | $4 |
| B |  | $1 |  | $1 | $2 |
| C | $1 | $1 |  |  | $2 |
| 总计 | $2 | $3 | $1 | $2 | $8 |

**理解报告：**

如前所述，广告收入与用户 LTV 相关联。因此，您在数据面板中选择的时间段代表安装群组，其收入汇总至当前时间和日期。让我们来看两种不同日期选择下的报告：

汇总报告：所选日期：2017-12-31-2018-01-05

| 广告平台 | LTV 收入 |
| --- | --- |
| 自然量 | $2 |
| 广告平台 A | $4 |
| 广告平台 B | $2 |
| 广告平台 C | $2 |

在这种情况下，群组由在 2017-12-31 至当前日期 2018-01-05 之间安装应用的用户组成。这些用户产生的所有收入都会追溯到获客来源，并反映在用户的 LTV 中。

</Accordion>

<Accordion title="广告收入原始数据">

<Image align="center" alt="PremiumFeature.jpg" src="https://files.readme.io/674e5d0c9efde9d12008bd705b3ba95f04e133fec3f39d4278612675123d4de4-360007173877.jpg" width="78px" />

广告收入原始数据报告包含与 AppsFlyer 进行设备层级或展示层级对接的变现广告平台的数据。

**广告收入原始数据的原则**

* 数据按每位用户的唯一展示数汇总。唯一展示量由广告变现平台、广告单元和广告位的组合得出。
* 展示层级原始数据为：
  * 汇总到设备层级，并可在设备层级报告中查看。
  * 可在 Data Locker 中作为展示层级报告查看。

<table><thead><tr><th>报告</th><th>导出<br/>数据页面</th><th>Pull API </th><th>Data Locker</th></tr></thead><tbody><tr><td>归因广告收入（非自然）</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓\*</span></td></tr><tr><td>自然广告收入</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓\*</span></td></tr><tr><td>再营销广告收入 </td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓\*</span></td></tr><tr><td>展示层级原始数据\*\*</td><td><span>-</span></td><td><span>-</span></td><td><span>✓ </span></td></tr><tr><td colspan="4"><p>\* 另提供版本化报告，每天更新多次。非版本化的 Data Locker 报告按日生成。如需了解更多信息，请参阅<a href="#01H8V10BKK6N5XJ6GHKC201E3Y">数据时效性</a>。</p><p>\*\* 这是指名称中带有 impression-level 的报告，而不是展示层级广告收入对接。</p></td></tr></tbody></table>

**数据特征和字段**

广告收入报告中的字段按以下方式填充：

* 由广告收入事件本身提供，并列在下表中。这些字段分为：
  * **特有：** 广告收入特有的字段。例如展示次数和广告位。**注意**！填充的字段因变现渠道而异，详见本节的「按广告平台划分的字段」表。
  * **上下文：** 在其他原始数据报告中含义类似的字段。例如事件名称、事件值和币种。
* 由于该事件被归因到带来该用户的媒体渠道。即这些字段复制自带来该用户的转化事件。例如媒体渠道和广告系列。下表中未列出这些字段。

<div id="fields-populated-by-ad-revenue" />

#### 广告收入填充的字段

| api\_name | 字段名称 | 字段类型 | 描述 |
| --- | --- | --- | --- |
| <span id="event_time"></span>event\_time | 事件时间 | 上下文 | 收入归因的日期 |
| <span id="event_name"></span>event\_name | 事件名称 | 上下文 | 设置为 af\_ad\_revenue |
| <span id="event_revenue"></span>event\_revenue | 事件收入币种 | 上下文 | <ul><li>使用事件收入币种表示的收入金额</li><li>值为零表示有展示但没有收入</li></ul> |
| <span id="event_revenue_currency"></span>event\_revenue\_currency | 事件币种 | 上下文 | 事件收入币种 |
| <span id="event_revenue_xxx"></span>event\_revenue\_XXX | 事件收入 XXX | 上下文 | <ul><li>在导出页面中：收入已转换为应用专属币种</li><li>在 Data Locker 中，始终为 USD</li><li>在 Pull API 中，根据拉取所用的币种。</li></ul> |
| <span id="country"></span>country | 国家/地区 | 上下文 | 激活转化所在的国家/地区 |
| <span id="ad_unit"></span>ad\_unit | 广告单元 | 特有 | 此字段的值取决于广告平台。对于服务器到服务器（S2S）对接：<ul><li>**MAX：** 使用广告单元 ID（例如 f53328a3c）。</li><li>**IronSource：** 使用广告单元类型，例如 banner、rewarded\_video 或 interstitial。</li></ul>对于其他广告平台，请参阅相应的渠道对接指南，或联系您的广告平台代表确认所需格式。 |
| <span id="segment"></span>segment | 细分 | 特有 | 广告位名称 |
| <span id="monetization_network"></span>monetization\_network | 变现广告平台 | 特有 | 发送该广告的广告平台 |
| <span id="impressions"></span>impressions | 曝光量 | 特有 | 用户看到广告的次数 |
| <span id="mediation_network"></span>mediation\_network | 聚合平台 | 特有 | 向 AppsFlyer 上报事件的聚合平台 |
| <span id="customer_user_id"></span>customer\_user\_id | Customer User ID | 上下文 | 如广告主提供，则会填充：<ul><li>对于展示层级（SDK）对接：通过 AppsFlyer SDK 中的 `setCustomerUserId()` 收集。</li><li>对于设备层级（API）对接：从聚合平台 API 收集（通过聚合平台 SDK 设置的用户 ID 或发布商用户 ID）。</li><li>Odeeo 和 Appodeal 不支持。</li></ul> |

<div id="fields-by-network" />

#### 按广告平台划分的字段

<table><thead><tr><th>显示名称</th><th>Admob</th><th>ironSource (LevelPlay)</th><th>AppLovin MAX</th><th>Appodeal</th><th>Fyber</th></tr></thead><tbody><tr><td>广告单元</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>细分</td><td>-</td><td>(1)</td><td>-</td><td>-</td><td>-</td></tr><tr><td>广告位</td><td>-</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>变现广告平台</td><td><span>✓</span></td><td><span>✓</span></td><td>-</td><td><span>✓</span></td><td>-</td></tr><tr><td>曝光量</td><td><span>-</span></td><td>-</td><td><span>✓</span></td><td><span>✓</span></td><td>-</td></tr><tr><td>聚合平台</td><td><span>-</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td>-</td></tr><tr><td colspan="6">（1）广告主需要在 ironSource 中配置此项</td></tr></tbody></table>

[广告收入原始数据示例报告](https://docs.google.com/spreadsheets/d/e/2PACX-1vRm_1tevWFdzdj6JgdxYawLBtYAJj-ubDeY4g1QfbdSkd2-Adi18oemPMdd7m7cM2e3fzm7VH0w6lhD/pub?output=xlsx)

</Accordion>

<Accordion title="数据时效性">

数据时效性取决于对接类型和上报方式。

对于 **S2S API 对接**，数据最早可用时间为：

* 数据面板和原始数据报告（通过 Data Locker）：自第 X+1 天 UTC 12:00 起，每天约 4 次，每 6 小时一次。第 2、3、7 和 14 天，每天一次。

对于**展示层级 SDK 对接**，数据最早可用时间为：

* 数据面板（活动和群组指标）：持续更新（事件发生后 15–60 分钟）
* 数据面板（LTV 指标）和原始数据报告（通过 Data Locker），最佳情况下，自第 X 天 UTC 5:00 起，每天更新约 6 次，每 4 小时一次。
* 展示层级原始数据报告（通过 Data Locker）：自第 X 天 UTC 1:00 起，每小时更新。

对于**展示层级（通过 SDK）与设备层级（通过 S2S API）**，您可以在第 X 天获得数据时效性，并在第 X+1 天及之后获得数据准确性，具体如下：

* 对于通过 SDK 到达的展示层级数据：

  * 数据面板（活动和群组指标）：持续更新（事件发生后 15–60 分钟）
  * 数据面板（LTV 指标）和原始数据报告（通过 Data Locker），最佳情况下，自第 X 天 UTC 5:00 起，每天更新约 6 次，每 4 小时一次。
  * 展示层级原始数据报告（通过 Data Locker）：自第 X 天 UTC 1:00 起，每小时更新。
* 对于通过 S2S API 到达的设备层级数据：

  * 数据面板和原始数据报告（通过 Data Locker）：自第 X+1 天 UTC 12:00 起，每天约 4 次，每 6 小时一次。第 2、3、7 和 14 天，每天一次。

对于**原始数据导出和 Pull API**，无论对接类型或 ROI360 套餐（高级版或标准版）如何，某一天的数据都会在次日（第 X+1 天 UTC 18:00）可用。这些工具的数据在此时间之后不再更新。

**注意：** 数据面板中的日内数据可用性需要订阅 ROI360 高级版。

</Accordion>

<Accordion title="广告收入 Data Locker 报告">

| 名称 | 数据时效性 | 报告部分 |
| --- | --- | --- |
| ***每日广告收入（按设备层级汇总）*** | 某一天（第 X 天）的广告收入会在次日（X+1）UTC 17:00 上报。<br /><br />例如，5 月 1 日的广告收入将在 5 月 2 日上报。 | 该报告包括归因、自然和再营销广告收入部分。 |
| ***版本化每日广告收入报告（按设备层级汇总）*** | 每日报告包括：<ul><li>日内版本在收入当天（第 X 天）每 4 小时创建一次。日内数据通过 SDK API 收集。</li><li>全天版本在第 1、2、3、7 和 14 天创建，基于来自 S2S API 报告的数据。</li></ul>也就是说，每日报告的版本集包括以下版本：<ul><li>第 X 天 00:00 — 04:00。</li><li>第 X 天 00:00 — 08:00 [SDK API]</li><li>第 X 天 00:00 — 12:00 [SDK API]</li><li>第 X 天 00:00 — 24:00 [SDK API]</li><li>第 X+1 天 00:00 — 24:00 [S2S]</li><li>第 X+2 天 00:00 — 24:00 [S2S]</li><li>第 X+3 天 00:00 — 24:00 [S2S]</li><li>第 X+7 天 00:00 — 24:00 [S2S]</li><li>第 X+14 天 00:00 至 24:00 [S2S]</li></ul> | 每个报告版本都包括归因、自然和再营销广告收入部分。 |
| ***展示层级广告收入报告（展示层级）*** | 展示层级广告收入记录每小时写入一个单独的文件。 |  |

<span id="h_01KRKHJN2G5SER73D3EZB14GDS"></span>**另请参阅：**

* <Anchor target="_blank" href="/marketers/zh/docs/revenue-etl-reports">Revenue ETL 报告</Anchor>

</Accordion>

<div id="additional-information" />

## 更多信息

<Accordion title="从汇总层级迁移到设备层级颗粒度">

从汇总层级迁移到设备层级颗粒度时，请注意以下事项：

* 迁移不会影响历史广告收入数据。这些数据保持不变。
* 广告收入数据每天拉取多次，自 UTC 03:00 起，使用当时所选的颗粒度选项。
* 设备层级颗粒度无需您定义应用内事件（汇总层级上报则需要）。您可以继续发送这些事件，但它们不会影响 AppsFlyer 中的设备层级颗粒度报告。

</Accordion>

<Accordion title="特性与限制">

| 特性 | 备注 |
| --- | --- |
| 局限性 | 广告收入事件不适用于：<ul><li>Push API</li><li>再营销数据面板</li></ul>设备层级颗粒度的局限性：<ul><li>af\_ad\_revenue 事件不适用于 Pivot 和 Master API 中的群组。</li><li>该事件可在群组分析中使用。</li><li><Anchor target="_blank" href="/marketers/zh/docs/applovin-max-ad-revenue-configuration#best-practice">实施 Meta ads **应用内**竞价收入时可能出现差异。</Anchor></li></ul>AppsFlyer 数据面板不支持统计触发 af\_ad\_revenue 事件的独立用户数。 |
| 支持的设备 ID | 广告收入归因支持以下设备 ID：<ul><li>AppsFlyer ID</li><li>IDFA</li><li>IDFV</li><li>GAID</li><li>AppSet ID*</li><li>Android ID</li><li>IMEI</li></ul><ul><li>AppSet ID 仅支持 Applovin MAX 和 IronSource LevelPlay 聚合。请参阅开发者指南：[采集 AppSet ID](https://dev.appsflyer.com/hc/docs/install-android-sdk#collecting-appset-id)。</li></ul> |
| 广告平台访问权限 | 无法访问群组报告 |
| 代理商访问权限 | 代理商：<ul><li>无法访问广告收入配置</li><li>可以看到与其相关的所有数据面板和数据</li></ul> |
| 代理商透明度 | 不支持 |
| 时区 | 广告收入仅以 UTC 时区显示在 AppsFlyer 数据面板和报告中。也就是说，如果数据在 UTC+2 下午 2 点上报，则在 AppsFlyer 中显示为 UTC 下午 2 点。每日处理。<br /><br />这是因为 AppsFlyer 需要对来自多个渠道和平台的数据进行归一，而大部分渠道和平台都是按 UTC 时间来上报数据的。 |
| 币种 | 在 AppsFlyer 中：<ul><li>数据面板显示广告主的应用专属币种。</li><li>原始数据报告显示原始币种，同时也会将其换算为广告主的应用专属币种。</li></ul> |
| 数据类型 | 同时支持自然量和非自然量数据 |
| 数据时效性 | [广告收入](#01H8V10BKK6N5XJ6GHKC201E3Y) |
| 历史/追溯数据 | <ul><li>自对接当天起拉取数据并可用。这意味着在对接日期（第 0 天）之前没有历史数据。</li><li>通过 S2S API 接收的特定日期的广告收入数据会在第 1、2、3、7 和 14 天更新。</li><li>概览、群组和活动数据面板中的广告收入数据，以及通过 Master API 和 Cohort API 获取的数据，会进行追溯更新；通过原始数据导出和 Pull API 获取的数据则不会。如果您拥有高级收入套餐，Data Locker 中的数据也会更新。</li></ul> |
| 账户用户访问权限 | 支持情况 |
| SKAN | 展示级别的广告收入 SDK API 支持 SKAN。 |
| 地理位置/国家/地区 | 在群组数据面板中，当地理位置未知（N/A）时，按地理位置汇总时不会显示 N/A 数据。 |
| 应用内事件回传 | <ul><li>向渠道发送的回传可以选择「仅限此渠道」或「所有媒体渠道（包括自然量）」。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#回传中的事件来源选项">了解更多</Anchor></li><li>向广告平台发送广告收入事件回传，仅适用于「通过 SDK 的展示层级」以及「展示层级（通过 SDK）+ 设备层级（通过 S2S API）」对接。</li></ul> |
| CTV、PC 和游戏主机应用 | <ul><li>支持 Android 和 iOS 应用。</li><li>Vungle 支持 Windows 平台（UWP）。</li><li>不支持其他任何平台。</li></ul> |
| Customer User ID (CUID) | SDK 对接和设备层级对接均支持。 |
| 数据面板中的事件数量 | 与历史时间段相比，日内（当天）数据的事件数量预计会更高。历史数据会聚合为唯一的广告收入展示（相同设备 × 广告平台 × 广告单元 × 广告位），因此事件数量较低。 |

</Accordion>

<Accordion title="广告收入对接渠道列表">

<div id="note-3" />

> 📘 **注意**
>
> 您可以在平台中设置这些对接，也可以<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-ad-revenue-partner-integrations-via-api">通过 API</Anchor> 设置。 Meta ads、Google AdMob 和 Google Ad Manager 的汇总层级 S2S API 对接使用 OAuth，因此只能在平台中设置。

<table><thead><tr><th rowspan="2">渠道</th><th colspan="4">可用的对接类型</th></tr><tr><th>通过 S2S API 的汇总层级</th><th>通过 S2S API 的设备层级</th><th>通过 SDK 的展示层级</th><th>展示层级（通过 SDK）+ 设备层级（通过 S2S API）</th></tr></thead><tbody><tr><td>Admost</td><td>-</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td><a href="./applovin-campaign-configuration#ad-revenue-tab" target="_blank">AppLovin（广告网络）</a></td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td><a href="./applovin-max-ad-revenue-configuration" target="_blank">AppLovin Max</a></td><td>-</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td><a href="./appodeal-campaign-configuration" target="_blank">Appodeal</a></td><td>-</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td><a href="./bytedance-ads-china-campaign-configuration" target="_blank">Bytedance Ads（中国流量）</a></td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td>Pangle (TikTok for Business)</td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td><a href="./chartboost-campaign-configuration#ad-revenue-tab" target="_blank">Chartboost</a></td><td>✓</td><td>-</td><td>✓</td><td>-</td></tr><tr><td><p>CloudX</p></td><td>-</td><td>-</td><td>✓</td><td>-</td></tr><tr><td>自定义聚合</td><td>-</td><td>-</td><td>✓</td><td>-</td></tr><tr><td>Google Ad Manager</td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td><a href="./meta-ads-integration-setup" target="_blank">Meta ads</a></td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td><a href="./fyber-campaign-configuration#ad-revenue-tab" target="_blank">Fyber</a></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td><a href="./google-admob-ad-revenue-attribution-configuration" target="_blank">Google Admob</a></td><td>✓</td><td>-</td><td>✓</td><td>-</td></tr><tr><td><a href="./ironsource-campaign-configuration#ad-revenue-tab" target="_blank">IronSource (Unity LevelPlay)</a></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Mintegral</td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td>Odeeo</td><td>-</td><td>✓</td><td>-</td><td>-</td></tr><tr><td>Tapjoy</td><td>-</td><td>✓</td><td>-</td><td>-</td></tr><tr><td>Topon (Taku)</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Topon Pte</td><td>-</td><td>-</td><td>✓</td><td>-</td></tr><tr><td>Tradplus</td><td>-</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td><a href="./unity-ads-campaign-configuration" target="_blank">Unity Ads（广告网络）</a></td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td>Unity Ads Mediation（旧版）</td><td>-</td><td>-</td><td>✓</td><td>-</td></tr><tr><td>Voodoo</td><td>-</td><td>-</td><td>✓</td><td>-</td></tr><tr><td><a href="./vungle-campaign-configuration" target="_blank">Vungle</a></td><td>✓</td><td>-</td><td>-</td><td>-</td></tr><tr><td>Yandex</td><td>-</td><td>-</td><td>✓</td><td>-</td></tr></tbody></table>

</Accordion>

<div data-zendesk-anchors="ad-revenue-attribution=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E5%BD%92%E5%9B%A0 01ECF1PZ2XNCHR4QPATTBV0VMV=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E5%BD%92%E5%9B%A0 implementation=%E5%AE%9E%E6%96%BD 01ECF1PZ2Y9ERT5C50ZD4CDJET=%E5%AE%9E%E6%96%BD h_01M6XXZ9V6Z83XXHBVW7HC5SBS=%E6%8F%90%E7%A4%BA h_01_custom_mediation_note=%E6%B3%A8%E6%84%8F h_01M1TXMH5P53PNVW56GHZEXKKK=%E6%B3%A8%E6%84%8F-1 aggregate-ad-revenue-using-events=%E6%8C%89%E4%BA%8B%E4%BB%B6%E6%B1%87%E6%80%BB%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5 01H8V10BKK06Z3E823G6GNTPKH=%E6%8C%89%E4%BA%8B%E4%BB%B6%E6%B1%87%E6%80%BB%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5 comparison-of-inapp-event-methods=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E6%96%B9%E6%B3%95%E5%AF%B9%E6%AF%94 01H8V10BKKMG2A704NZC2VFSJM=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E6%96%B9%E6%B3%95%E5%AF%B9%E6%AF%94 h_01_sdk_live_events_note=%E6%B3%A8%E6%84%8F-2 ad-revenue-data=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE 01ECF1PZ3315R242DC78HV60YC=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE overview-dashboard-aggregated-performance-report=overview-%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF---%E6%B1%87%E6%80%BB%E8%A1%A8%E7%8E%B0%E6%8A%A5%E5%91%8A 01ECF1PZ348365STFGE3136WEJ=overview-%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF---%E6%B1%87%E6%80%BB%E8%A1%A8%E7%8E%B0%E6%8A%A5%E5%91%8A 01ECF1PZ348P0JCBASS4QBD56W=%E7%A4%BA%E4%BE%8B fields-populated-by-ad-revenue=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E5%A1%AB%E5%85%85%E7%9A%84%E5%AD%97%E6%AE%B5 01H8V10BKK7BHC31W27G22D23K=%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E5%A1%AB%E5%85%85%E7%9A%84%E5%AD%97%E6%AE%B5 fields-by-network=%E6%8C%89%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0%E5%88%92%E5%88%86%E7%9A%84%E5%AD%97%E6%AE%B5 01H8V10BKKW6NERRYCRD6BVZ54=%E6%8C%89%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0%E5%88%92%E5%88%86%E7%9A%84%E5%AD%97%E6%AE%B5 additional-information=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF 01H8V10BKMX7H9H04ZBF3HRJVY=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01M6XXZ9V8MPNZBF9RTFZHWVZ7=%E6%B3%A8%E6%84%8F-3" />
