---
title: My Dashboards
metadata:
  keywords:
    - Agencies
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
    - Agencies
    - Ad Networks
  created_at: '2024-03-19T14:29:53Z'
  edited_at: '2026-12-04T12:03:23Z'
  id: 23461861877009
  locale: zh-cn
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/zh-cn/articles/23461861877009
---
> **概览：** 使用 My Dashboards 设计您自己的数据面板，添加并自定义微件、图表和表，按您希望的方式显示所需的表现指标。

<div id="about-my-dashboards" />

## 关于 My Dashboards

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/euXEfhL0cmE?si=SI8qQAd7EpSeEaJk" providerUrl="https://www.youtube.com" />

My Dashboards 是新一代 AppsFlyer 分析平台的核心模块，兼具灵活性与易用性。它旨在整合并优化其他数据面板的功能，并逐步减少对自定义数据面板等的依赖。

借助 My Dashboards，您可以：

* 设计自己的数据面板，自定义图表、数据表和 KPI 指标。
* 将所有数据汇集到一处，衡量您的营销活动表现。
* 并列查看整个营销漏斗的所有指标，包括点击、曝光、群组、留存、SKAN、SSOT 和应用内事件指标。
* 按选定的维度分析广告系列表现，涵盖多个应用、广告系列、渠道等。
* 以尽可能高的颗粒度和数据新鲜度查看表现数据。
* 获取关键洞察，帮助您优化营销策略并制定未来计划。
* 创建自定义维度，按照符合报告需求的业务类别对数据面板中的数据进行分组和筛选。

<div id="get-started" />

## 开始使用

My Dashboards 的用户界面专为交互式创建数据面板而设计。阅读本文，了解如何创建数据面板、添加微件，以及有哪些可用的指标、筛选条件和分组维度等。

**提示**！深入阅读本文前，建议先实际操作，熟悉平台并了解其使用方式。

<div id="proceduresusing-the-platform" />

## 操作步骤——使用该平台

<div id="create-dashboard" />

<Accordion title="创建自定义数据面板">

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/Hjvm4HyE1_k?si=85RYNaSVMCLTGGoO" providerUrl="https://www.youtube.com" />

**如需创建新的自定义数据面板，请按以下步骤操作**：

1. 在 AppsFlyer 的侧边菜单中，前往 **My Dashboards**，然后点击 + （创建新数据面板）。
   * 或者，在数据面板右上角点击**新建** > **+ 创建新数据面板**。  
     <Image align="center" alt="" src="https://files.readme.io/045bb46fe62da1c47656563eb038be1ec82fffddf30ad26bfb3e2514ad422401-31801845437073.png" width="222px" />
2. 输入数据面板名称，选择要纳入的应用，然后点击**保存**。
3. 点击 **+ 新微件**，然后选择要添加的微件类型（表、KPI、折线图、条形图、柱状图或环形图）。
4. 添加所需指标并选择要按维度分组的维度，配置微件，然后点击**应用**。
5. 在数据面板的右上角，点击**保存**。  
   <Image align="center" alt="" src="https://files.readme.io/2eda73013ce2f0956af0fc54cf06b75656939219b01c1a906c4aa18a37efabab-31801845441937.png" width="354px" />
6. 在数据面板的右上角，点击**分享**按钮，选择将数据面板设为私有，或与其他团队成员共享，然后点击**完成**。  
   <Image align="center" alt="" src="https://files.readme.io/7c7f2f90b38402beafdb7acdc0abb92707b43e9fa565f0eba3e236fc20d667db-31801801156241.png" width="354px" />

</Accordion>

<div id="add-widget" />

<Accordion title="在数据面板中添加微件">

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/xhhqMDW6eTc?si=zwssMujpovpLEkYt" providerUrl="https://www.youtube.com" />

**如需在数据面板中添加微件，请按以下步骤操作**：

1. 在数据面板的右上角，点击 **+ 新建**，然后选择要创建的微件类型：表、KPI、图表、应用内事件表、应用内事件图表、事件微件、文本或自定义指标。  
   **注意：** 应用内事件表和应用内事件图表均可快速[显示头部事件和用户行为](/docs/my-dashboards#traits-and-limitations)。

   <Image align="center" alt="image (9).png" src="https://files.readme.io/2fded65acb30ea67d698d098868f2a0d16c53ed26b31ed5b667aee0f34c271a9-36358090992529.png" width="206px" />

   * 如果选择「图表」，图表打开后，还需选择图表类型：折线图、条形图、柱状图、环形图、堆叠面积图或组合图（折线图与柱状图的组合）。  
     <Image align="center" alt="charts.png" src="https://files.readme.io/d0e8d409c9d340539e92e79dbbb236a2a00b915d12ceda40af6018776997b54a-41213679546897.png" width="22.87%" />
   * 文本微件的独特之处在于，您可以为数据面板的各个部分添加标题，与其他团队成员分享指南、知识、洞察、目标或使用说明，从而帮助将数据面板转变为一目了然的报告。
   * **事件微件**支持按事件名称分组，在 LTV 和实际（活动）周期内，并排比较不同来源、地理位置及其他维度下的操作、收入和互动情况。使用事件微件，查看哪些应用内事件带来的独立用户数和收入最高，按媒体渠道衡量收入趋势，并通过最多 4 个分组层级深入分析事件表现。
2. [可选] 输入您的微件名称。

</Accordion>

<div id="add-metric" />

<Accordion title="在图表或表中添加指标">

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/TYs9A96Ae6Q?si=r48gWkieZFO0EMxo" providerUrl="https://www.youtube.com" />

**如需在图表或表格中添加指标，请按照以下步骤操作**：

1. 在**图表设置**或**表设置**对话框中，点击「指标」旁边的+号。有关不同指标的更多信息，请参见本文中的[**指标**](#metrics)。
   1. 应用内事件：
      1. 仅 LTV（用户生命周期）时间段支持指标。
      2. 可用的指标包括事件次数、独立用户数和收入。
2. 选择以下设置（如适用）：
   * [时间段](/docs/my-dashboards#periods)
   * [计算方法](/docs/my-dashboards#calculation)
   * [归因方法](/docs/my-dashboards#attribution-method)
   * 归因类型
3. 添加[**分组**](/docs/my-dashboards#group-by-dimensions) 维度。根据微件类型，有时可以按维度添加 1 个以上的分组。
   1. 对于应用内事件，「按事件名称分组」必须是主要维度，且无法移除。
4. 选择**筛选条件**。
5. [可选] 重复步骤 4 和 5，添加[多个指标](/docs/my-dashboards#multiple-metrics)，并分别配置各指标的设置。  
   **注意**：添加多个指标后，无法使用分组维度。
6. [可选] 对于群组指标或月活跃用户，可将图表的时间细分方式从按日改为按周或按月。
7. [折线图] 选择[**对比时间段**](/docs/my-dashboards#compare-to)，将图表数据与前一天、前一周、前一个月、前一个季度、前一年或自定义时间段的数据进行对比。
8. 点击**应用**。  
   微件会显示在您的数据面板中。

</Accordion>

<div id="add-custom-dimensions-to-your-dashboard" />

<Accordion title="向数据面板添加自定义维度">

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/NiySU8z12qU" providerUrl="https://www.youtube.com" />

通过自定义维度，您可以自行定义在 My Dashboards 中对数据进行分组和查看的方式。使用这些维度，将现有维度整理为有业务意义的类别，以便根据业务结构分析表现。

您可以从头创建自定义维度，或使用推荐的自定义维度。创建自定义维度后，您可以在微件设置中将其用作分组维度或筛选条件。

自定义维度可以帮助您：

* 获取更贴合业务的洞察：采集标准维度以外的数据，更深入地了解业务表现。
* 增强报告能力：创建符合您报告需求的自定义数据面板视图。
* 做出更明智的决策：为 KPI 补充业务背景，便于识别趋势、规律和优化机会。

<div id="suggested-custom-dimensions" />

#### 建议的自定义维度

| **建议维度** | **说明** |
| --- | --- |
| 广告活动目标 | 按优化目标对广告系列分类，以便并排比较其表现。 |
| 区域 | 将各个地理位置归入相应的业务地区，以分析不同地理位置的表现。 |
| 付费与自有媒体数据 | 将媒体渠道归入较宽泛的类别，以比较付费媒体、自然媒体和自有媒体的表现。 |

<div id="pre-built-retargeting-campaigns-dimension" />

#### 预建的「再营销广告系列」维度

AppsFlyer 提供了一个预建的自定义维度 **再营销广告系列**。该维度按命名规则对您的广告系列进行分组。使用该维度时，您无需自行创建规则，即可按再营销意图和目标比较广告系列。

该维度为只读，并显示在您的自定义维度列表中。规则不区分大小写。不符合任何规则的广告系列归入**无**。

当前定义如下：

| **设置** | **值** |
| --- | --- |
| 基础维度 | 广告系列 |
| 类别 | 再营销广告系列 |
| 规则 | **广告系列**包含以下任一值：`Retarget`、`re-market`、`re_market`、`Remark`、`_rt`、`rt_`、`Rt-`、`-rt`、`_re_`、`Rtg` |

**在微件中使用该维度：** 在微件设置的**分组依据**或**筛选条件**中，选择**再营销广告系列**。有关完整步骤，请参阅[在微件中使用自定义维度](#use-a-custom-dimension-in-a-widget)。

如果您的广告系列命名规则不同，可以：

* 复制该维度。点击**立即复制**，修改规则，然后点击**保存**。原始维度保持不变。
* 从头创建自己的维度。请参阅[创建自定义维度](#create-a-custom-dimension)。

<div id="example-use-cases" />

#### 使用场景示例

| **使用场景** | **描述** |
| --- | --- |
| 按广告系列目标衡量再营销广告系列 | 按防止用户流失、重新激活或追加销售等目标对再营销广告系列分组，并在 My Dashboards 中比较各组的表现。 |
| 按获客负责人对媒体渠道分组 | 基于媒体渠道创建自定义维度，按团队成员对不同媒体渠道分组。例如，将 Google 和 Meta 的广告系列归入 Kevin 名下，将 TikTok 和 Instagram 的广告系列归入 Natasha 名下。 |
| 比较地理位置层级 | 按业务优先级或收入潜力对国家/地区分组，比较不同层级的表现。 |
| 分析产品或业务线的表现 | 基于广告系列创建自定义维度，按其推广的产品或服务对广告系列分组。如果多个产品的广告系列在不同广告平台上运行，您可以借此了解哪个产品带来的激活或收入最多。 |

<div id="procedures" />

### **操作步骤**

<div id="create-a-custom-dimension" />

<Accordion title="创建自定义维度">

请按以下方式创建自定义维度：

1. 在 AppsFlyer 中，前往 **My Dashboards**。
2. 打开自定义维度入口：
   * 在数据面板菜单中，点击**菜单**图标 > **自定义维度**。  
     <Image align="center" alt="" src="https://files.readme.io/9dc64c842f35fb65978f6687fbd9f6a9ea03c7f1b689eb35b3eecfbf696ff3b0-47097227614481.png" width="25%" />
   * 或者，在微件设置的**分组依据**或**筛选条件**字段中，点击**创建自定义维度**。
3. 点击**新建维度**。
4. 选择基础维度：
   * 广告系列
   * 媒体渠道
   * 渠道
   * 地理位置
5. 输入名称和描述。
6. 定义维度值。
7. 为每个值定义规则，以确定何时应用该值。
8. 点击**保存**。

您可以在 My Dashboards 的微件设置中使用该自定义维度。

</Accordion>

<div id="edit-or-delete-a-custom-dimension" />

<Accordion title="删除或编辑自定义维度">

您可以在自定义维度区域，或在微件设置中的**分组依据**选择器内编辑自定义维度。

要在自定义维度区域编辑或删除自定义维度，请按以下步骤操作：

1. 在 AppsFlyer 中，前往 **My Dashboards**。
2. 点击**菜单**图标 > **自定义维度**。  
   <Image align="center" alt="" src="https://files.readme.io/6368f5ba2dcd0d9db622a5502f6f1ba120c506725f82fb522947fdf9652218b8-47097241547793.png" width="25%" />
3. 选择自定义维度。
4. 执行以下任一操作：
   * 要编辑自定义维度，请更新设置，然后点击**保存**。
   * 要删除自定义维度，请点击**删除**图标。

要在微件设置中编辑自定义维度，请按以下步骤操作：

1. 在 AppsFlyer 中，前往 **My Dashboards**。
2. 打开要更新的数据面板和微件。
3. 打开微件设置。
4. 在**分组依据**中，打开维度选择器。
5. 将鼠标悬停在自定义维度上。
6. 点击**编辑**图标。  
   <Image align="center" alt="" src="https://files.readme.io/89f253d8545855cf12411f66ee81c8abe51d49c65823bcb1b7de52bcee74af75-47097241548433.png" width="25%" />
7. 更新自定义维度。
8. 点击**保存**。

</Accordion>

<div id="use-a-custom-dimension-in-a-widget" />

<Accordion title="在微件中使用自定义维度">

在 My Dashboards 的所有微件中，自定义维度都可用作分组依据维度和微件级筛选条件。

要在微件中使用自定义维度，请按以下步骤操作：

1. 在 AppsFlyer 中，前往 **My Dashboards**。
2. 打开您要更新的数据面板和微件。
3. 打开微件设置。
4. 如需按自定义维度对数据分组，请在**分组依据**中选择该自定义维度。
5. 如需按自定义维度筛选数据，请在**筛选条件**中选择该自定义维度。  
   <Image align="center" alt="" src="https://files.readme.io/1bcd074f316d91eb956e689e45d1199978a9dee57d266019dfb5bb5bfb02a578-47097241548945.png" width="25%" />
6. 点击**应用**。

点击**保存**。

</Accordion>

<div id="traits-and-limitations::b86d548" />

<Accordion title="特性与限制">

| **属性** | 说明 |
| --- | --- |
| 可用性 | 广告主账户和代理账户可以使用自定义维度。广告平台用户无法使用。 |
| 来源维度 | 自定义维度可以基于以下维度创建：广告系列、媒体渠道、渠道和地理位置。 |
| 自定义指标 | 暂不支持自定义指标。 |
| 自定义维度 | 最多可创建 30 个自定义维度。 |
| 名称 | 自定义维度名称必须为 1–50 个字符。支持使用字母、数字、空格及以下字符：\_ . : / = + - @. |
| 描述 | 自定义维度说明为可选项，最多可包含 300 个字符。 |
| 分组 | 每个自定义维度最多可创建 20 个分组。 |
| 条件 | 每个分组可包含 1–20 个条件。 |
| 每个条件的操作数 | 每个条件可包含 1–10 个操作数。 |
| 每个操作数的值 | 支持自由文本的运算符（例如**包含**、**开头为**和**结尾为**），每个操作数支持 1 个值。**是**运算符每个操作数支持 1–50 个值。 |
| 无分组 | 如果未找到与自定义维度匹配的值，数据将归入**无**分组。 |
| 规则优先级 | 如果数据与多个值匹配，AppsFlyer 会根据值的顺序应用第一个匹配的值。 |
| 区分大小写 | 规则不区分大小写。大写和小写字母被视为相同。 |
| 数据时效性 | 不支持实时数据。 |

</Accordion>

</Accordion>

<div id="order-table-data-by-metric" />

<Accordion title="按特定指标排列的热门结果">

在表微件中，您可以使用**热门结果依据**来选择决定优先显示哪些行的指标。这有助于您根据对分析最重要的指标，重点关注表现最佳的广告系列、媒体渠道、应用或其他所选分组依据维度。  

默认情况下，My Dashboards 按激活数对表行进行排名。在**热门结果依据**中选择指标后，AppsFlyer 会按该指标对符合您的筛选条件和日期范围的所有行进行排名，然后获取并显示排名靠前的结果。表可显示前 50、100 或 200 行。

由于排名发生在行显示之前，更改指标可能会改变表中显示哪些行，而不仅仅是它们的顺序。这与列排序不同，列排序仅对已显示的行重新排序。如果您预期的广告系列、媒体渠道或应用未出现在表中，则可能是它不在所选指标的靠前结果之内。请选择其他指标，或按该维度进行筛选。

<div id="limitations" />

#### 局限性

**热门结果依据**中不支持某些指标。目前不支持以下指标：

* 自定义指标
* 计算指标
* 部分群组指标

</Accordion>

<div id="skan-data" />

<Accordion title="SKAN 数据">

<div id="skan-and-appsflyer-data-scope-differences" />

#### SKAN 与 AppsFlyer 数据范围的差异

下表说明了 SKAN 数据与 AppsFlyer 归因数据之间的主要差异。请参考这些信息，了解 SKAN 如何影响 My Dashboards 中可用的指标。

| 数据差异 | AppsFlyer | SKAN |
| --- | --- | --- |
| 平台 | 全部 | iOS |
| 归因类型 | <ul><li>激活</li><li>再互动</li><li>再归因</li></ul> | <ul><li>激活</li><li>重新下载</li></ul> |
| 广告变现收入 | 支持 | <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-solution-guide#recording-ad-revenue">有限支持；取决于聚合平台</Anchor>。 |
| 苹果广告（搜索广告） | 支持 | 支持 SKAN 归因 |
| 自有媒体 | 支持 | 不适用于 SKAN 归因 |
| 网页到应用程序 | 支持 | 适用于 SKAN 4 归因 |
| 币种 | 应用专属币种 | USD |

您可以直接在 My Dashboards 中查看多种 **SKAdNetwork（SKAN）指标**，在一处了解大部分 **iOS 表现（SKAN、经典和 SSOT）**。如需更长的安装后窗口期或空值转化值（null CV）数据，高级用户仍可使用 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">**SKAN 总览**</Anchor>获取更深入的洞察。

<div id="available-skan-metrics" />

#### 可用的 SKAN 指标

| 类别 | 指标名称 | 公式/备注 | 时间段 |
| --- | --- | --- | --- |
| 指标 | 归因数 | 仅包括激活、新安装和重新下载 | 不适用 |
| 指标 | 转化率 | SKAN 归因 / 点击数 | 不适用 |
| 指标 | eCPI | SKAN 归因 / 成本 | 不适用 |
| 指标 | IPM （每千次展示归因数） | （SKAN 归因 × 1000）/ 曝光量 | 不适用 |
| 指标 | 收入 |  | D1-D2 |
| 指标 | ARPU | SKAN 收入 / SKAN 归因 | D1-D2 |
| 指标 | 广告支出回报率 | SKAN 收入 / 成本 | D1-D2 |
| 指标 | 投资回报率 | （SKAN 收入 - 成本）/ 成本 | D1-D2 |
| 应用内事件 | 独立用户数 |  | D1-D2 |
| 应用内事件 | 次数 |  | D1-D2 |
| 应用内事件 | 平均数量 | SKAN 事件次数 / 归因数 | D1-D2 |
| 应用内事件 | 转化率 | SKAN 事件独立用户数 / SKAN 归因 | D1-D2 |
| 应用内事件 | CPA | SKAN 事件独立用户数 / 成本 | D1-D2 |
| 应用内事件 | 收入 | SKAN 事件收入 | D1-D2 |

<div id="supported-dimensions" />

#### 支持的维度

1. 应用 ID
2. 媒体渠道
3. 活动和活动 ID
4. 广告组
5. 广告组 ID
6. 广告
7. 广告 ID
8. 代理
9. 归因到的触点类型
10. 归因类型

<div id="how-to-use" />

#### 使用方法

1. 在 My Dashboards 中创建[微件](/docs/my-dashboards#add-widget)。
2. 添加[指标](/docs/my-dashboards#add-metric)（例如 ROAS）。
3. 选择**归因方法 = SKAN。**
4. 添加应用内事件（例如 `af_purchase`）。
5. 选择您的 SKAN 指标，例如**独立用户数、转化率、CPA 或收入。**

</Accordion>

<div id="crossplatform-dashboard" />

<Accordion title="跨平台数据面板">

<div id="intro" />

#### 引言

传统上，归因以设备为中心，将事件和转化与单个设备关联。借助新的跨平台模型，可以转变为基于用户的归因。用户在多个设备和平台上的互动会通过单一标识符统一起来：Customer User ID（CUID）。这样可以更清晰地洞察完整的用户路径，提高归因准确性，并帮助做出更明智的营销决策。

<div id="prerequisites" />

#### 前期准备

要设置跨平台归因，您需要在 AppsFlyer 中进行一些设置，并在应用代码中实现特定的 SDK 函数。 

* 在 AppsFlyer 中，将您的应用分配到产品线，选择启用跨平台归因和再互动跨平台归因，并指定非活跃恢复窗口。如需了解更多信息，请参阅<Anchor target="_blank" href="/marketers/zh/docs/product-line-group-apps-for-cross-platform-attribution#如何设置产品线">设置产品线</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/beta-user-based-cross-platform-re-engagement-attribution">跨平台再互动归因。</Anchor>
* 在您的应用中，设置 AppsFlyer SDK 以发送带有 CUID 的事件。开发者说明请参阅 [Set Customer User ID](https://dev.appsflyer.com/hc/docs/set-customer-user-id)。  
  您也可以通过服务器到服务器（S2S）对接发送 CUID。

<div id="dashboard-overview" />

#### 数据面板概览

要查看跨平台数据面板，请选择[跨平台模板](/docs/my-dashboards#dashboard-templates)，或创建[自定义数据面板](/docs/my-dashboards#create-dashboard)。

以下是跨平台模板各组成部分的概览。

顶部栏

在顶部菜单栏中，您可以选择产品线、视图类型、日期范围和其他筛选条件。

当前的视图类型有**统一**和**获客**。

<Image align="center" alt="" src="https://files.readme.io/84478f6f3b8a92436a4297bcd71effb890a1c1fb4c38a1b79c8845d7e91c17b2-42050399326737.png" width="624px" />

<div id="widgets" />

#### 微件

默认情况下，模板包含下列微件。不过，您可以在数据面板中添加、修改或移除微件。[了解更多](/docs/my-dashboards#add-widget)。

* **用户获客** - 统计首次获客发生在所选日期范围内的不同 Customer User ID（CUID）数量，并跨平台去重。
* **平台激活数** - 统计跨平台归因发生在所选日期范围内的新增平台组总数，按用户汇总。对于每个 CUID，每个平台组最多计一次。
* **第 30 天 ROAS -** 在用户归因日期后 30 天衡量的广告支出回报率。
* **第 30 天总收入 -** 归因日期后 30 天内产生的总收入。
* **第 30 天 ARPU -** 归因日期后 30 天内的每用户平均收入。
* **成本 -** 所选日期范围内归因于用户获客的广告总支出。
* **按平台组划分的用户获客 -** 在所选归因范围内获取的新用户总数，按平台组划分。
* **按平台组划分的第 30 天总收入 -** 在所选归因范围内上报的第 30 天总收入，按平台组划分。
* **按平台组划分的平台激活数 -** 已激活的新平台组总数，按用户汇总，并按平台组划分。
* **按应用和来源划分的用户获客 -** 在所选归因范围内获取的新用户总数，按应用和来源（自然量/非自然量）划分。
* **再互动** - 统计在所选日期范围内，归因于将现有用户重新带回的媒体渠道、且符合条件的跨平台再互动转化总数（跨平台汇总）。  
  **注意：** 启用跨平台再互动归因后，数据面板结果可能同时反映原始获客来源和获得跨平台再互动归因的媒体渠道，具体取决于所选的指标、微件和归因上下文。

<div id="metrics-and-dimensions" />

#### 指标和维度

[My Dashboards](/docs/my-dashboards#metrics) 中的所有指标均可用于跨平台归因。另有一些指标和维度仅适用于跨平台归因。

<div id="note" />

> 📘 **注意**
>
> 注意：向数据面板添加指标时，请确保选择跨平台归因方法，以体现基于用户的归因，而非基于设备的归因。
>
> 数据自 2025 年 11 月 1 日起提供，或自您创建产品线并选择启用跨平台归因之日起提供。

它们是：

* **平台** - 应用运行所在的平台，例如 Android、iOS、Samsung、LG、Roku 等。
* **平台组** - 将所有平台汇总分组后的集合。例如，移动平台组由 Android 和 iOS 组成。 CTV 平台组由 Roku、Samsung、LG 等组成。<Anchor target="_blank" href="/marketers/zh/docs/ctv-pc-and-console-platform-attribution-concepts#适配平台">查看完整列表</Anchor>。
* 产品线 - 属于同一品牌的各平台专属应用。更多详情请见<Anchor target="_blank" href="/marketers/zh/docs/product-line-group-apps-for-cross-platform-attribution">此处</Anchor>

<div id="web-attribution-in-the-cross-platform-dashboard" />

#### 跨平台数据面板中的网页归因

只要您的网页应用属于已启用跨平台归因的产品线（请参阅上文的前提条件），网页会话和事件就会包含在跨平台数据面板中。网页活动会通过 CUID 与移动、CTV、PC 和游戏主机的活动整合在一起，因此您看到的是完整的用户路径，而不是孤立的网页访问。

分析此数据面板中的网页数据时，请注意以下几点：

* **CUID 决定用户级指标** - 如果网页应用内事件没有 CUID，该活动不会计入用户获客或平台激活数。无论是否有 CUID，收入和事件指标仍会显示。
* **自定义用户获客事件之前的事件会被排除在群组之外** - 如果您设置了自定义用户获客事件，而不是默认的首次访问，则在该事件之前发生的网页事件会被归类为 `PRE_USER_ACQUISITION`，并被排除在群组指标之外，因为群组是基于获客日期的。
* **结果可能与独立的网页归因报告不同** - 网页活动整合到完整的跨平台视图后，归因结果可能与<Anchor target="_blank" href="/marketers/zh/docs/export-web-performance-measurement-report-data-from-data-locker">网页归因报告</Anchor>有所不同。
* **检查每个指标的归因方法** - 标记为「经典」的指标反映的是设备级或平台级归因，而非跨平台（基于 CUID）视图。选择「跨平台」可查看整合到统一用户路径中的网页数据。

<div id="limitations-1" />

#### **局限性**

| 名称 | 描述 |
| --- | --- |
| 群组汇总 | 群组汇总仅限按日。 |
| 再营销和再互动 | 自 2026 年 5 月 1 日起，跨平台群组也可以基于用户的再互动日期，即用户在初次获客之后被归因的新转化的日期。<br /><br />这是对现有的、基于用户获客日期（AppsFlyer 首次在产品线内记录到其 CUID 的时间）的群组的补充。 |
| 平台组 | 成本、点击数和曝光量指标不支持按平台组进行分组和筛选。 |
| 数据可用性 | 数据自 2025 年 11 月 1 日起提供，或自您创建产品线并选择启用跨平台归因之日起提供。 |
| 数据时效性 | 每天更新一次。数据可能需要在 UTC 午夜后最多 8 小时才可用。 |

</Accordion>

<div id="view-dashboard" />

<Accordion title="查看数据面板">

**要查看您的分析数据面板**：

1. 在 AppsFlyer 的侧边菜单中，前往 **My Dashboards**。
2. 从已固定和最近查看的数据面板列表中选择您想查看的数据面板。
3. 如果您想要的数据面板视图不在已固定和最近查看的数据面板列表中，请在当前显示的数据面板顶部，从下拉菜单中选择您想要查看的数据面板。  
   <Image align="center" alt="" src="https://files.readme.io/61ed0305275c4285dddb7f3c08cd9bc615a4cbefe5b797f52f729fbf63b63894-25379509854737.png" />
4. 选择应用、视图类型、日期范围和展示筛选条件。  
   <Image align="center" alt="image (3).png" src="https://files.readme.io/e5f199337ac15b974236a03d689d3bfe1d297c0f93847469712aac607943b22d-33835119730961.png" width="787px" />

</Accordion>

<div id="my-dashboards-preferences" />

<Accordion title="My Dashboards 偏好设置">

My Dashboards 偏好设置是适用于整个数据面板的全局设置。您可以使用它们来控制数据面板的布局行为、视觉外观和数据的显示方式。

要设置 My Dashboards 偏好设置，请按以下步骤操作：

1. 在 AppsFlyer 中，前往 **My Dashboards**。
2. 点击**新建**旁边的三个点 <Image alt="" src="https://files.readme.io/2e083cda3a0ec69461d3cc520e2d7b7c4189561af5585e15d7f6f9bd06f18f2a-46312758928785.png" width="3.57%" />。
3. 选择**偏好设置**。

   <Image align="center" alt="" src="https://files.readme.io/3424f7a57774d9d7425335ba85c725eb30373c883dfcb6abe873938f83e3694e-46312758929297.png" width="420px" />

<div id="theme" />

#### 主题

选择数据面板主题。选择浅色或深色模式。

<div id="auto-save" />

#### 自动保存

自动保存布局更改和微件调整。

注意：[筛选条件的更改](/docs/my-dashboards#view-dashboard)不会自动保存，必须手动保存，才能在下次打开数据面板时生效。

<div id="data-labels" />

#### 数据标签

直接在图表和图形上显示数值。禁用后，图表将不显示内嵌数值。

对偏好设置的更改会立即生效。

</Accordion>

<div id="concepts" />

## 概念

<div id="metrics" />

<Accordion title="指标">

以下表格列出了可用于微件（表格、KPI 和图表）的指标。

<div id="custom-metrics" />

> 🚧 **自定义指标**
>
> 使用自定义指标定义您自己的指标。自定义指标通过基于现有数据定义计算方式，让您根据独特的业务需求定制数据分析。与标准指标相比，它们提供更多控制权和灵活性，可让您组合多个指标、创建预测并自定义 KPI。
>
> 自定义指标适用于 My Dashboards 中的所有微件类型，包括表、图表和 KPI。<Anchor target="_blank" href="/marketers/zh/docs/beta-set-up-custom-metrics-in-my-dashboards#自定义指标">了解更多</Anchor>。
>
> <Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/Rnuxb85PRmk?si=4yFRETz_9ACHQbKE" providerUrl="https://www.youtube.com" />

<table><colgroup><col/><col/></colgroup><thead><tr><th>指标</th><th>描述</th></tr></thead><tbody><tr><td>点击数</td><td>点击互动次数。此指标包括所有点击互动类型，包括 engaged_click、click_unspecified 和 click_to_app。</td></tr><tr><td>曝光量</td><td>曝光互动次数。此指标包括所有曝光互动类型，包括 view、engaged_view、impression_unspecified 和 listening。</td></tr><tr><td>IPM （每千次展示归因数）</td><td><p>每千次展示归因数衡量的是每 1000 次展示带来的归因数量。公式：（归因数 \* 1000）/ 曝光量<br/><br/><strong>注意：</strong></p><ul><li>IPM 基于所有类型的归因计算。这包括激活、再归因和再互动。仅基于激活计算：<ul><li>在<a href="./my-dashboards#add-widget">微件设置</a>中，添加筛选条件<a href="./my-dashboards#group-by-dimensions">归因类型 = 激活</a> </li><li>在数据面板筛选条件面板中，设置<a href="./my-dashboards#view-dashboard">视图类型 = UA</a> </li></ul></li><li>KPI 微件中的 IPM 包含自然激活。要排除自然归因：<ul><li>在<a href="./my-dashboards#add-widget">微件设置</a>中，添加筛选条件<a href="./my-dashboards#group-by-dimensions">来源 = 非自然量</a> </li><li>在数据面板筛选条件面板中，添加筛选条件<a href="./my-dashboards#view-dashboard">来源 = 非自然量</a> </li></ul></li></ul></td></tr><tr><td>成本</td><td>通过点击和/或 API 向 AppsFlyer 上报的广告系列成本。</td></tr><tr><td>点击激活率（%）</td><td>点击到激活的转化率。该比率不包括没有可用点击数据的激活。公式：归因数 / 点击数 \* 100</td></tr><tr><td>CTR</td><td>点击率。公式：点击数 / 曝光量</td></tr><tr><td>归因数</td><td><ul><li>激活、再归因和再互动的数量。</li><li>对于 SKAN，为激活和重新下载的数量。</li><li>对于跨平台归因方法，用户获客指标表示首次获客发生在所选日期范围内的不同 Customer User ID（CUID）数量，并跨平台去重。</li></ul></td></tr><tr><td>助攻激活</td><td>最终被归因于其他媒体渠道或广告系列的、带来激活的互动。示例：用户点击了 2 个广告。激活归因于最后一个触点；之前的触点获得助攻激活。</td></tr><tr><td>eCPI</td><td>平均有效每激活成本（归因）。公式：成本 / 归因数</td></tr><tr><td>CPM</td><td>每千次展示成本。公式：（成本 / 曝光量）\* 1000</td></tr><tr><td>CPC</td><td>每点击成本。公式：成本 / 点击数</td></tr><tr><td>总收入</td><td>上报到 AppsFlyer 的应用内购买、订阅和广告收入。</td></tr><tr><td>活跃用户</td><td><p>所选时间范围内至少一次打开过相关应用的用户数。 </p><p>如果选择按日时间颗粒度，则为 DAU。如果选择按月，则为 MAU。有关如何查询 DAU 和 MAU 的原始数据报告，请参阅：<a href="./calculate-daily-and-monthly-active-users-dau-and-mau" target="_blank">计算日活跃用户和月活跃用户（DAU 和 MAU）</a>。</p></td></tr><tr><td>最近 31 天内的活跃用户</td><td><p>过去 31 天（非自然月）内的月活跃用户（至少打开过一次应用的独立用户数）。仅在以 UTC 时区查看时可用。</p><p><strong>注意</strong>：过去 31 天活跃用户必须与日期分组一起使用</p></td></tr><tr><td>DAU/MAU</td><td><p>DAU/MAU 用于衡量用户粘性。公式：日活跃用户 / 过去 31 天内的活跃用户。仅在以 UTC 时区查看时可用。</p><p><strong>注意</strong>：DAU/MAU 必须与日期分组一起使用</p></td></tr><tr><td>ARPU</td><td>每用户平均收入。公式：收入 / 独立用户数（用户数 = 归因数）。</td></tr><tr><td>投资回报率</td><td>投资回报率。公式：（收入 - 成本）/ 成本 \* 100</td></tr><tr><td>广告支出回报率</td><td>广告支出回报率。公式：收入 / 成本 \* 100</td></tr><tr><td>毛利润</td><td>毛利润公式：收入 - 成本</td></tr><tr><td>净收入</td><td>所选时间段内的净收入，根据 af_net_revenue 事件参数汇总得出。对于使用 ROI360 应用商店收入的应用，这是毛收入减去应用商店费用和税费（净收入 = 毛收入 - 商店费用 - 税费）；自行发送 af_net_revenue 的应用则自行定义计算方式。</td></tr><tr><td>净 ARPU</td><td>每位用户的平均净收入。公式：净收入 / 独立用户数（用户数 = 归因数）。</td></tr><tr><td>净 ROI</td><td>基于净收入的投资回报率。公式：（净收入 - 成本）/ 成本 \* 100</td></tr><tr><td>净 ROAS</td><td>基于净收入的广告支出回报率。公式：净收入 / 成本 \* 100</td></tr><tr><td>净利润</td><td>净利润。公式：净收入 - 成本</td></tr><tr><td>会话</td><td>应用打开次数、将应用调到前台运行的次数或开发者设置的其他触发方式次数。</td></tr><tr><td>平均会话数</td><td>每次归因对应的应用启动次数，包括应用被启动、被带到设备前台，或开发者设定的其他方式。公式：会话数 / 归因数</td></tr><tr><td>留存率（%）</td><td>当天打开过应用的独立用户占比。公式：当天有会话的独立用户数 / 转化数 \* 100</td></tr><tr><td>卸载率（%）</td><td><ul><li>归因到的转化中发生卸载的百分比。  公式：卸载数 / 归因数 \* 100</li><li>仅基于经典归因方法中的激活进行计算。</li></ul></td></tr><tr><td>卸载</td><td><ul><li>激活相关应用后将其卸载（删除）的用户数量。</li></ul></td></tr><tr><td>浏览型归因</td><td>用户浏览广告后产生的归因数量（VTA）。</td></tr><tr><td>点击型归因</td><td>用户点击广告后产生的归因数量（CTA）</td></tr><tr><td>平台激活数（跨平台）</td><td>平台激活数统计跨平台归因发生在所选日期范围内的新增平台组总数，按用户汇总。对于每个 CUID，每个平台组最多计一次。</td></tr><tr><td>跨平台</td><td>统计独立用户数的跨平台指标在有 Customer User ID（CUID）时使用 CUID，在缺少 CUID 时回退使用 AppsFlyer ID。用户获客和平台激活数始终只统计不同的 CUID。<br/> </td></tr><tr><td colspan="2"><strong>事件指标</strong></td></tr><tr><td>事件名称</td><td><p>在微件中显示的应用内事件名称。</p><p><strong>注意</strong>：事件名称区分大小写。因此，请确保您在数据面板中选择的事件名称与发送至 AppsFlyer 的事件的字母大小写完全一致。例如，如果您的应用发送 "AF_purchase"，则不能选择 "af_purchase"，因为字母大小写不匹配。</p></td></tr><tr><td>独立用户数</td><td>完成该事件的独立用户数（即归因到的转化数）</td></tr><tr><td>转化率（%）</td><td>完成该事件的独立用户数（归因到的转化）占比。公式：事件独立用户数 / 归因数 x 100</td></tr><tr><td>收入</td><td><ul><li>该事件产生的收入。</li><li>对于 SKAN，基于 SKAN 转化值操作台中的配置。</li></ul></td></tr><tr><td>eCPA</td><td>每次操作（事件）的实际成本。公式：成本 / 事件独立用户数</td></tr><tr><td>次数</td><td><ul><li>用户完成事件的次数</li><li>对于 SKAN，基于 SKAN 转化值操作台中的配置。</li></ul></td></tr><tr><td>平均次数</td><td>该事件每次归因平均被执行的次数。公式：事件次数 / 归因数</td></tr><tr><td>平均收入</td><td>该事件每次归因的平均收入。公式：事件收入 / 归因数</td></tr><tr><td colspan="2"><strong>网页应用指标</strong></td></tr><tr><td>首次访问</td><td>网页应用的首次访问次数。按 conversion_name = first_visit 的行数统计。仅适用于网页应用。</td></tr><tr><td>再次访问</td><td>网页应用的非自然回访次数。按 conversion_name = revisit 的行数统计。仅适用于网页应用。</td></tr><tr><td>用户获客</td><td>适用于跨平台归因或网页应用。对于网页应用，除非配置了用户获客事件，否则用户获客反映的是首次访问。对于移动应用，用户获客等于激活数。同时查看多个应用时，用户获客 = 激活数 + 首次访问（或客户配置的自定义网页事件）。</td></tr></tbody></table>

**净收入指标与毛收入指标**

标准收入指标（收入、ROAS、ROI、ARPU、毛利润）使用来自 af\_revenue 的毛收入。净指标（净收入、净 ROI、净 ROAS、净 ARPU、净利润）使用来自 af\_net\_revenue 的净收入（扣除应用商店费用和税费后的收入）。添加净指标的方式与添加其他指标相同。有关净收入来源的说明，请参阅<Anchor target="_blank" href="/marketers/zh/docs/about-roi360-store-revenue">关于 ROI360 应用商店收入</Anchor>。

</Accordion>

<div id="periods" />

<Accordion title="时间段">

时间段是指您希望特定指标衡量的时间范围。时间段选项如下表所述。

| 时间段 | 描述 |
| --- | --- |
| 实际 | 在所选日期范围内的用户活动，与应用的安装时间无关。 |
| 用户生命周期价值 | 在所选日期范围内激活应用的用户的生命周期价值（LTV）。 |
| D1 和 D2 | 仅适用于 **SKAN 数据**。包括安装后第一天和第二天（D1 和 D2）内发生的激活和应用内事件。数据使用 AppsFlyer 的空值转化值（CV）建模方法进行建模。 |
| D0-D180 | 用户在激活后特定群组日期内的价值。 D0 指激活当天。 |
| D2 和 D7 | 对于 SSOT 和 SKAN，您可以查看激活后第 2 天和第 7 天用户的价值。 |

</Accordion>

<div id="calculation" />

<Accordion title="计算方法">

对于群组数据，您可以从以下计算方式中选择：

* **累计**：该指标的累计值或滚动总计。即群组 D3 显示群组周期 0-3 的总计。
* **当天**：仅该日当天的指标值。即群组 D3 仅显示激活后第 D3 天发生的指标，不包含此前几天发生的情况。

</Accordion>

<div id="attribution-method" />

<Accordion title="归因方法">

归因方法决定哪些数据对指标有贡献。也就是说，该指标将显示通过您所选归因方法归因的归因数据。可以选择 3 种归因方法：

| 归因方法 | 描述 |
| --- | --- |
| Single Source of Truth（SSOT） | <ul><li>结合经典和 SKAN 归因，为所有平台和广告系列提供统一的数据。</li><li>此选项适用于以下情况：<ul><li>同时拥有 SKAN 以及其他归因方法的数据。</li><li>希望获得准确、去重的数据。</li><li>需要丰富和建模的数据。</li></ul></li></ul>**注意**：如果为 iOS 应用选择 SSOT，则必须已在 SKAN 转化值操作台中配置 SSOT。否则，可能会显示不正确的数据。 |
| 经典归因 | <ul><li>实时和细粒度的归因。</li><li>此选项适用于以下情况：<ul><li>拥有 Android、CTV、PC 和主机平台应用的数据。</li><li>有不依赖 SKAN 的 iOS 数据。</li><li>投放再营销广告系列。</li><li>想要完整的 LTV 数据。</li><li>需要留存和会话指标。</li><li><Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model">详细了解 AppsFlyer 归因方法</Anchor></li></ul></li></ul> |
| SKAN | <ul><li>包含 SKAN 数据的 iOS 广告系列的归因数据。</li><li>如果您确定只有 SKAN 数据，请选择此项。适用于以下情形：<ul><li>您只有一个未实施 ATT 提示来收集 IDFA 的 iOS 应用。</li><li>不投放任何自有媒体广告系列。</li><li>仅通过 SRN 投放广告系列。</li></ul></li></ul> |
| 跨平台 | <ul><li>通过单一的 Customer User ID（CUID）统一跨设备和跨平台的用户互动。</li><li>支持在用户层面而非设备层面进行分析。</li><li>包含用户获客、平台激活数和按平台组划分的第 30 天收入等指标。</li><li>需要选择启用跨平台归因，并将应用配置到同一产品线下。</li></ul> |

</Accordion>

<div id="group-by-dimensions" />

<Accordion title="按维度筛选和分组">

可用于筛选和分组指标的维度如下表所述。

**注意**：数据面板级别和单个微件级别均可使用筛选条件。微件级别的筛选条件也会考虑数据面板级别设置的筛选条件。如果存在冲突，则不会显示数据。

自定义维度也可用于对微件数据进行分组和筛选。自定义维度基于现有维度创建，保存后会显示在微件设置中。

| 维度 | 备注说明 |
| --- | --- |
| 广告 |  |
| 广告 ID |  |
| 广告组 |  |
| 广告组 ID |  |
| 应用 | 微件级别筛选条件中可选的应用，是基于在数据面板级别筛选条件中所选应用确定的。 |
| 应用版本 | 用户安装的应用版本。适用于留存率、留存和归因。仅提供已结束日期的数据（不支持实时）。 |
| OS 版本 | 用户设备上运行的操作系统版本。适用于留存率、留存和归因。仅提供已结束日期的数据（不支持实时）。 |
| 归因到的触点类型 | 点击或曝光 |
| 归因方法 |  |
| 归因类型 | <ul><li>分为激活、再互动和再归因。</li><li>通常情况下，此维度不提供成本相关指标。</li></ul> |
| 广告系列 |  |
| 广告系列 ID |  |
| 渠道 | 不适用于 CTV、PC 和游戏主机平台。 |
| 地理位置 |  |
| 日期 |  |
| 互动类型 | 为触点上报的互动类型。可用值包括：<ul><li>click\_to\_app</li><li>engaged\_click</li><li>click\_unspecified</li><li>view</li><li>engaged\_view</li><li>impression\_unspecified</li><li>listening</li></ul>注意：如果 engagement\_type 参数缺失或不匹配，可能默认为 click\_unspecified 或 impression\_unspecified |
| 周 | 每周颗粒度指一年中的第几周 |
| 月份 | 每月颗粒度指一年中的月份 |
| 媒体渠道 |  |
| 代理 |  |
| 站点 ID |  |
| 来源 | 自然量和非自然量 |
| 商店产品页面 | 仅适用于 iOS 应用 |
| 激活应用商店 | 在多商店 Android 归因场景下填充。 |
| 关键词 | 由对接合作伙伴提供的搜索关键词<br /><br />**注意**：仅适用于 D0-D180 群组周期。 |
| 收入类型 | 应用内购买或广告收入。<br /><br />**注意**：仅适用于 D0-D180 群组周期。 |
| 平台 | 应用运行所在的平台，例如 Android、iOS、Samsung、LG、Roku 等。 |
| 平台组 | 将所有平台（见上文平台）汇总分组后的集合。例如，移动平台组由 Android 和 iOS 组成。 CTV 平台组由 Roku、Samsung、LG 等组成。<Anchor target="_blank" href="/marketers/zh/docs/ctv-pc-and-console-platform-attribution-concepts#适配平台">查看完整列表</Anchor>。 |

<div id="ssot-supported-dimension-metrics" />

#### SSOT 支持的维度指标。

| 维度 | 备注说明 |
| --- | --- |
| 应用 ID |  |
| 归因到的触点类型 | 点击或曝光 |
| 归因类型 | <ul><li>分为激活、再互动和再归因。</li><li>通常情况下，此维度不提供成本相关指标。</li></ul> |
| 广告系列 |  |
| 广告系列 ID |  |
| 地理位置（建模） |  |
| 日期 |  |
| 媒体渠道 |  |
| 来源 | 自然量和非自然量 |

</Accordion>

<div id="metrics-breakdown-support" />

<Accordion title="指标细分支持情况">

并非 My Dashboards 中的所有指标都支持所有分组方式。指标兼容性取决于指标配置，包括时间段、时间细分和归因方法。  
请查看下方各指标集支持的分组方式。

<div id="installs-re-attributions-re-engagements" />

#### 激活、再归因、再互动

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| - | 每日、每周、每月 | 经典 | 支持所有维度 |

<div id="cost-impressions-clicks-ctr-click-to-install-rate-ipm-ecpi" />

#### 成本、曝光量、点击数、CTR、点击激活率、IPM、eCPI

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| - | 每日 | - | 产品线、平台、平台组、转化类型 |

<div id="click-through-view-through" />

#### 点击型归因、浏览型归因

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| - | 每日 | 经典 | 产品线、平台、平台组、转化类型、应用版本、OS 版本 |

<div id="total-revenue-roas-roi-arpu-gross-profit-sessions" />

#### 总收入、ROAS、ROI、ARPU、毛利润、会话数

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| 用户生命周期价值 | 每日 | 经典 | 产品线、平台、平台组、转化类型、应用版本、OS 版本 |
| 实际 | 每日 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| D0–1 | 每日 | SKAN | 产品线、平台、平台组、转化类型 |
| D2, D7 | 每日 | SSOT | 产品线、平台、平台组、转化类型 |

净收入、净 ROAS、净 ROI、净 ARPU 和净利润支持与其对应的毛收入指标相同的细分，**仅限活动和群组时间段**（不含 LTV）。

<div id="total-revenue-roas-roi-arpu-gross-profit-sessions-retention-rate" />

#### 总收入、ROAS、ROI、ARPU、毛利润、会话数、留存率

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| D0–180 | 每日 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| W0–156 | 每周 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面 |
| M0–36 | 每月 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |

注意：留存率仅适用于基于群组的指标。

<div id="in-app-events-unique-users-count-revenue-ecpi-conversion-rate-average-count" />

#### 应用内事件：独立用户数、次数、收入、eCPI、转化率、平均次数

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| 用户生命周期价值 | 每日 | 经典 | 产品线、平台、平台组、转化类型 |
| 实际 | 每日 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| D0–180 | 每日 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| W0–156 | 每周 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| M0–36 | 每月 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面、互动类型 |
| D0–1 | 每日 | SKAN | 产品线、平台、平台组、转化类型 |
| D2, D7 | 每日 | SSOT | 产品线、平台、平台组、转化类型 |

<div id="active-users" />

#### 活跃用户

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| 实际 | 每日 | 经典 | 应用、媒体渠道、广告系列、广告系列 ID、地理位置、代理 |
| 实际 | 每月 | 经典 | 应用、媒体渠道、广告系列、广告系列 ID、地理位置、代理 |

<div id="active-users-last-31-days" />

#### 最近 31 天内的活跃用户

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| 实际 | 每日 | 经典 | 应用、媒体渠道、广告系列、广告系列 ID、地理位置、代理 |

#### DAU/MAU

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| 实际 | 每日 | 经典 | 应用、媒体渠道、广告系列、广告系列 ID、地理位置、代理 |
| 第 2 行单元格内容 | 第 2 行单元格内容 | 第 2 行单元格内容 |  |

<div id="uninstalls" />

#### 卸载

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| 用户生命周期价值 | 每日 | 经典 | 产品线、平台、平台组、转化类型 |
| D0–180 | 每日 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面 |
| W0–156 | 每周 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面 |
| M0–36 | 每月 | 经典 | 来源、产品线、平台、平台组、激活应用商店、商店产品页面 |

<div id="assisted-installs" />

#### 助攻激活

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| - | 每日 | 经典 | 应用、媒体渠道、广告系列 |

<div id="skan-duplicates" />

#### SKAN 重复数据

| **时间段** | **时间细分** | **归因方法** | **支持的维度** |
| --- | --- | --- | --- |
| - | 每日 | SSOT | 产品线、平台、平台组、转化类型、应用版本、OS 版本 |

<div id="first-visits-re-visits" />

#### 首次访问、再次访问

按以下维度分组或筛选时，首次访问和再次访问不支持任何时间段、时间细分或归因方法。

| **时间段** | **时间细分** | **归因方法** | **不支持的维度** |
| --- | --- | --- | --- |
| 全部 | 全部 | 全部 | 商店产品页面、平台组、产品线、转化类型 |

<div id="multiple-metrics-in-a-table" />

#### 表中的多个指标

* 如果所选分组不支持某些指标，则仅这些指标显示 **N/A**。  
  受支持的指标会继续显示数据。
* 如果某个指标不适用于所选配置，则会显示以下消息：  
  **「此指标不适用于所选的分组或筛选条件。」**

<div id="multiple-groupings-in-a-table" />

#### 表中的多个分组

使用**两个分组**时：

* **主分组**决定使用哪个数据源。
* 如果**次要分组**属于不同的数据源，则**不会显示次要分组的数据**。

</Accordion>

<div id="date-range-and-time-granularity" />

<Accordion title="日期范围、视图类型和时间细分">

用户可以在数据面板级别和微件级别配置日期范围。

<div id="dashboard-level" />

#### 数据面板级别

<Image align="center" alt="image (4).png" src="https://files.readme.io/969e398ec1bb08a7668e971dcecce8bedf2172619b590825e9ad075a3d00b884-small-33835119733905.png" width="7680px" />

* 默认情况下，数据面板遵循**按微件**日期范围。在此模式下，每个微件根据其各自的设置显示数据。
* 每个微件选定的时间范围会显示在副标题中。
* 应用**按微件**以外的日期范围时，数据面板中的所有微件都会更新，以反映所选时间范围。

<div id="widget-level" />

#### 微件层级

<Image align="center" alt="image (5).png" src="https://files.readme.io/88853ed907a3a36854a3dc888acedb4063b036da6b026b4f6eccd69de26824c0-small-33835112650769.png" width="6016px" />

* 每个微件都有独立的日期选择器，用户可以为特定的可视化定义**自定义**时间范围。
* 每个微件都有独立的视图类型选择器，用户可以为特定的可视化定义自定义视图类型。
* 保存微件设置后，所选日期范围会被保留，返回数据面板时将显示为**按微件**。
* 保存微件设置后，所选视图类型会被保留，返回数据面板时将显示为「按微件」。
* 每个微件可以按不同的时间细分进行分组：按日、周或月。

</Accordion>

<div id="stacked-area-charts" />

<Accordion title="堆叠面积图">

堆叠面积图可让您查看不同细分如何随时间推移影响指标总量。当您按媒体渠道、广告系列、地理位置或收入类型等维度对基于时间的图表进行分组时，可使用堆叠面积图。

在每个时间点，图表会堆叠所有细分的值，以显示指标总量及其在各细分间的分布情况。这有助于您快速回答以下问题：

* 哪些媒体渠道对成本的贡献随时间推移最大？
* 广告收入与应用内购买收入的占比如何随时间变化？

堆叠面积图支持两种显示模式：

* **绝对值（#）-** 显示所选指标随时间变化的原始值。堆叠面积的高度表示指标总值，每个彩色层显示该细分的贡献。
* **百分比（%）** - 将每个时间点归一化为 100%。图表显示每个细分占指标总量的份额，即使总体数量在增加或减少，也能轻松看出分布如何随时间变化。

要使用堆叠面积图：

1. 在**图表设置**中，选择一个指标（例如成本或收入）。
2. 在**分组依据**中，选择媒体渠道、广告系列或地理位置等维度。
3. 在图表类型下拉列表中，选择 **堆叠面积图**。
4. 使用 # / % 切换键在绝对值视图和百分比视图之间切换，具体取决于您想关注数量还是比例细分。

</Accordion>

<div id="combo-charts" />

<Accordion title="组合图">

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/QN34vDC8gtY?si=0IWgOX2oZ0Gmphid" providerUrl="https://www.youtube.com" />

<Image align="center" alt="" src="https://files.readme.io/e60e61bbfc129eef411b7c76951129e07b601244860d67864694996e19f0e33f-31830577334417.png" width="1083px" />

对于条形图、柱状图、折线图和组合图，您可以添加多个指标。

一般来说，指标分为三种类型：

* 数字（#），例如会话数或应用内事件次数。
* 货币（$），例如成本或收入。
* 百分比（%），例如转化率。

当有多个指标时，默认情况下：

* 如果它们都是同一类型，则所有指标都使用单个 Y 轴显示。
* 如果指标类型不同，则右侧会添加一个额外的 Y 轴。
  * 每个 Y 轴的刻度由其所代表的指标的最小值和最大值定义。
  * 如果图表有 2 种指标类型，则每个 Y 轴代表其中一种指标类型。例如，如果您选择 eCPI（$）和归因数（#），左侧 Y 轴将以美元显示 eCPI 值，其范围由 eCPI 的最低值和最高值定义。右侧 Y 轴将以数字显示归因数及其相应范围。请参见上面的示例图像。
  * 如果图表有 3 种指标类型，**货币**和**数字**指标共用同一个 Y 轴。**百分比**指标显示在单独的 Y 轴上。

您也可以手动将每个指标分配到左侧或右侧 Y 轴。例如，您可以将「曝光量」（#）分配给左侧 Y 轴，将「收入」（$）分配给右侧 Y 轴。**注意**：自定义分配之后添加到图表的指标默认使用左侧 Y 轴，除非重新分配。

</Accordion>

<div id="compare-to" />

<Accordion title="对比时间段">

<Image align="center" alt="对比-动画图像（大）（1）.gif" src="https://files.readme.io/456530b09e6914ea4eb90658aee27408fad5bc3a208f9a4a68a99fbf0f823f13-29064704463761.gif" />

「对比时间段」功能适用于折线图。它通过并排显示所选数据及其历史对应数据，方便对比，帮助您可视化并识别趋势、变化、规律或异常。

您可以选择将所选图表指标与前一天、前一周、前一个月、前一个季度、前一年或自定义时间范围的数据进行比较。

当前数据以实线显示，前一时期的数据以虚线显示。

<Embed title="My Dashboards" typeOfEmbed="youtube" url="https://www.youtube.com/embed/5f0uV8Q4f4w?si=QuzWvUx1S12TLEZC" providerUrl="https://www.youtube.com" />

</Accordion>

<div id="compare-in-tables" />

<Accordion title="表中的对比">

表中的对比功能适用于表微件。使用后，表会在当前值旁边显示上一时间段的值，以及百分比变化。这样可以轻松查看各细分的表现趋势。

该对比会添加：

* **上期**列，显示对比时间段内的指标值
* **% 变化**指标，显示两个时间段之间的差异
* 绿色/红色着色，取决于该变化对所选 KPI 而言是正面还是负面

您还可以按百分比变化对表进行排序，快速找出增幅或降幅最大的细分。

<div id="comparison-period-options" />

### 对比时间段选项

根据所选日期范围，可使用以下对比时间段：

* **滚动窗口：** 将所选时间段与紧邻其之前的、长度相同的时间段进行比较。
* **前一天：** 将昨天与前天进行比较。
* **前一周：** 将最近 7 天与前一个 7 天时间段进行比较。
* **前一个月：** 对于「上个月」范围，将每个日期与恰好 4 周前的日期进行比较（天数相同，不一定是日历月）。
* **自定义：** 选择自定义结束日期时，前一时间段会自动匹配相同的天数。

<div id="how-to-add-a-compare-to-in-tables" />

### 如何在表中添加对比

1. 在表微件中，前往「编辑表」。
2. 在微件设置标题栏中，点击**对比时间段。**
3. 选择一个时间段。所选的对比时间段应与所选时间段相匹配。
4. 保存更改。

<div id="use-case-example" />

### 使用场景示例

对于按 **ROAS D7** KPI 进行优化的客户：  
添加与上一周的对比，并按 **% 变化 降序**排序，即可查看哪些细分的 ROAS D7 相比上一周增幅或降幅最大。

</Accordion>

<div id="conditional-formatting" />

<Accordion title="条件格式">

条件格式有助于一目了然地可视化数据面板中的表现趋势。通过直接在表微件上应用基于颜色的标识，您可以快速识别规律、异常值和需要关注的数值，而无需手动逐个查看数字。

<div id="available-formatting-types" />

#### 可用的格式类型

您可以对表格单元格应用以下格式选项之一：

* **热力图：** 根据每个单元格的值相对于同一列中其他单元格的大小，以**双色渐变**（例如从白色到蓝色）为其着色。这样可以快速识别高值和低值。

<Image align="center" alt="image (20).png" src="https://files.readme.io/09792e4d15d82b59b75edd50638c2f389bec1f8ff96c882bc556655e16a5d4f1-small-42862956716689.png" width="3652px" />

* **红绿灯：** 使用**三色渐变**（例如红色、黄色、绿色）来表示各指标的表现状态，便于识别达到、接近或低于既定目标的方面。

<Image align="center" alt="image (21).png" src="https://files.readme.io/c8907965a966d47bdfb0ffd0718ed8868ad8adddace60141d74e80bfe2da2926-small-42862956722577.png" width="3658px" />

* **基于规则的着色**可让您使用「**介于**」「**大于或等于**」或「**小于**」等运算符，自行定义条件。为每条规则设置数值，并分配特定颜色，以可视化您的业务逻辑。

  例如，在分析 **ROAS** 时，您可以创建以下基于规则的条件

  * ROAS ≥ **40%** → **绿色**（表现强劲）。
  * ROAS 介于或等于 **25–39%** → **黄色**（符合预期）。
  * ROAS &lt; **25%** → **红色**（低于预期）。

  这种方法可以突出显示哪些活动带来了出色的结果，从而更快地做出数据驱动的广告系列优化和预算分配决策。

  <Image align="center" alt="image (22).png" src="https://files.readme.io/bd7babc39324482966d3aa51707a267f37d9df0285e8ee08b43a77805a3cc4f3-42862956725265.png" width="922px" />

<div id="how-to-apply-conditional-formatting" />

#### 如何应用条件格式

1. 前往您的数据面板，打开相关的**表**。
2. 将鼠标悬停在要应用着色的**指标列**上。
3. 点击**三点**菜单，选择**条件格式**。
4. 选择您偏好的**格式类型**（热力图、红绿灯或基于规则），并根据需要编辑条件。  
   <Image align="center" alt="image (23).png" src="https://files.readme.io/eaa4cec02322cef1af40ed8b82691b76c6b33395be9cd0a707c38ccff6043b91-42862956727569.png" width="75%" />

</Accordion>

<div id="view-types" />

<Accordion title="视图类型">

<Embed title="My Dashboards" typeOfEmbed="iframe" url="https://fast.wistia.com/embed/iframe/31zhcq4hv7" providerUrl="https://fast.wistia.com" />

数据面板中的数据通过统一、获客和再营销视图类型呈现，如下图所示。

<Image align="center" alt="OV.png" src="https://files.readme.io/738bf91c1a12671b32b088993c43d4103498907a8bbe15821ddc53a0b071b876-32127949500305.png" />

这些视图类型包含的 LTV 数据如下：

* **统一：** 按照 AppsFlyer <Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因</Anchor>规则，将数据显示在带来该用户的最后一次触点媒体渠道下。也就是说，再互动期间产生的 LTV 会显示在再营销媒体渠道下，而不是获客媒体渠道下。
  * 显示所有事件数据：新增激活（自然量和非自然量）、再互动、再归因。
  * 再互动和再归因事件归因于再营销媒体渠道，其对应的获客事件会被去重。
* **获客：** 归因于获客媒体渠道，包括再互动窗口期内产生的 LTV。
  * 包括新增激活（自然量和非自然量）和再互动（归因于最初带来激活的媒体渠道）。
* **再营销：** 归因于再营销媒体渠道，适用于以下时间发生的事件：
  * 发生在再互动窗口期内。
  * 由再归因导致。

注意：再营销视图不包含任何与成本相关的指标。请使用获客视图和统一视图来获取与成本相关的指标

</Accordion>

<div id="late-event-dates" />

<Accordion title="延迟事件日期">

<div id="understand-event-dates-and-late-events" />

#### 了解事件日期和延迟事件

部分数据面板微件使用每天运行**一次**的每日处理服务汇总数据，运行时间约为 **02:00 UTC**。因此，**在 UTC 午夜过后不久到达的应用内事件**在数据面板中显示的**事件日期**可能与您预期的日期不同。

<div id="what-are-late-events" />

##### 什么是延迟事件？

延迟事件是指**在 UTC 00:00 至 02:00 之间到达 AppsFlyer 的应用内事件**。

<div id="how-dashboards-determine-the-event-date" />

##### 数据面板如何确定事件日期

数据面板的事件日期受以下因素影响：

* **事件到达时间**（AppsFlyer 接收到事件的时间）
* **数据面板时区视图**（例如 **UTC** 或所选的**本地时区**）

在 **UTC 00:00–02:00** 之间到达的事件可能显示为**前一个 UTC 日期**。

<div id="example-event-date-differences-between-utc-and-utc-8" />

##### 示例：UTC 与 UTC-8 之间的事件日期差异

| 事件到达时间（UTC） | UTC 视图中的事件日期 | UTC-8 视图中的事件日期 |
| --- | --- | --- |
| **13.1.26** 的 00:00 至 02:00 之间 | **12.1.26** | **12.1.26** |
| **13.1.26** 的 02:00 之后 | **13.1.26** | **12.1.26** |

**注意：** 如果您所选的时区**落后于 UTC**（例如 **UTC-8**），则与 UTC 视图相比，数据面板显示的事件日期可能为**前一天（Day-1）**，尤其是在午夜前后和延迟事件处理期间。

</Accordion>

<div id="additional-information" />

## 更多信息

<div id="dashboard-templates" />

<Accordion title="数据面板模板">

如果您还没有自己的自定义数据面板（带自定义名称），数据面板模板是一个很好的起点。这些模板具有简洁的布局，可以进一步使用所有 My Dashboards 微件、维度和指标进行自定义，包括群组分析和留存指标。

可用的模板有：

* **Performance Analysis：** 专为日常营销决策设计，Performance Analysis 非常适合 Android 应用，或没有 SKAN/SSOT 数据并使用 AppsFlyer 经典归因方法的其他应用。
* **Single Source of Truth**。专为日常营销决策设计，Single Source of Truth 数据面板非常适合：
  * 启用了 SSOT 的 iOS 应用。
  * 所有 iOS 应用均启用了 SSOT 的多应用分析
* **Marketing Overview**。专为团队负责人、CMO 或其他需要在较粗颗粒度上分析数据的账户级角色设计。该模板展示了多应用分析功能和可用的高层级指标。
* <strong>Events。</strong>该模板旨在帮助您分析应用内事件表现，展示按独立用户数和收入排列的热门事件、按媒体渠道划分的收入趋势，以及按事件分组（最多 4 个分组）的下钻表。
* **Activity View。** **Activity view** 模板专为高层级监测设计，可帮助营销人员快速评估应用表现、发现互动趋势、分析收入并及早发现问题，从而更快地在各广告系列和平台上做出数据驱动的决策。
* **Cross-platform**。 Cross-platform 数据面板旨在提供跨设备和跨平台的、基于用户的统一洞察，帮助您使用 Customer User ID（CUID）分析完整的客户旅程，并对应用和平台间的指标去重，以实现准确的用户级归因。
* <strong>Owned media。</strong>旨在帮助营销人员衡量其自有渠道（如电子邮件、社交媒体和网页）的表现。该模板开箱即用地提供关键 KPI 视图，包括用户活跃度、留存和生命周期收入，便于清晰对比并优化各项自有媒体工作。  
  要查看自有媒体洞察：  
  1. 添加媒体渠道筛选条件。  
  2. 选择您的自有媒体渠道。
* **Remarketing vs. New Installs**。该模板旨在并排比较再营销和获客的表现，帮助您将再互动效率与获客表现分开评估。
* <strong>Remarketing Optimization。</strong>专为每日再营销广告系列监测设计，该模板可帮助您查看表现 KPI、按媒体渠道优化，并提升整体再营销广告系列效率。
* <strong>Retargeting Performance。</strong>旨在衡量和监测您的再营销广告系列，按广告系列命名规则进行细分。该模板非常适合再营销广告系列名称遵循命名规则的客户。它并排显示 LTV、群组和活动数据。当前配置包括成本、产生的收入、留存等更多指标。该模板依赖于[再营销广告系列自定义维度](#预建的再营销广告系列维度)。名称与该维度规则不匹配的广告系列将归入**无**分组。

另请参阅[查看数据面板](/docs/my-dashboards#view-dashboard)。

</Accordion>

<div id="migration-to-my-dashboards-from-events-overview-and-activity-dashboards" />

<Accordion title="从 Events、Overview 和 Activity 数据面板迁移到 My Dashboards">

My Dashboards 取代了旧版 Events、Overview 和 Activity 数据面板。使用 My Dashboards，您可以通过更灵活的模板、筛选条件、分组、自定义指标、增强型表以及共享或私有视图，查看相同的分析数据。

**2026 年 6 月 30 日**之后，旧版 Events、Overview 和 Activity 数据面板将无法再访问。

<div id="match-legacy-dashboards-to-my-dashboards" />

#### 将旧版数据面板对应到 My Dashboards

| 旧版数据面板 | 在 My Dashboards 中使用此模板或视图 | 用途 |
| --- | --- | --- |
| Events | Events 模板 | 分析应用内事件表现、收入事件和基于事件的 KPI。 |
| Overview | Performance Analysis 或 Marketing Overview 模板 | 分析营销表现、广告系列结果和高层级业务 KPI。 |
| Activity | Activity 视图 | 分析活动数据、活跃用户、会话和活动趋势。 |

<div id="open-the-replacement-template-or-view" />

#### 打开对应的替代模板或视图

要打开对应的替代模板或视图，请按以下步骤操作：

1. 从左侧导航菜单前往 **My Dashboards**。
2. 打开对应的模板或视图：
   * 对于 Events 数据，请打开 **Events** 模板。
   * 对于 Overview 数据，请打开 **Performance Analysis** 或 **Marketing Overview** 模板。
   * 对于 Activity 数据，请打开 **Activity** 视图。
3. 选择您要使用的日期范围、指标、筛选条件和分组。
4. 将数据面板保存为共享视图或私有视图。

</Accordion>

<div id="export-data" />

<Accordion title="数据导出">

您可以将数据面板中的大量数据导出为 CSV 文件，以便进一步分析或与团队分享洞察。支持为每周、每月或每季度分析提供完整的大容量报告。

* 最多可下载包含 100,000 行的表。
* 数据将在 15 分钟内准备好供下载。

<div id="how-it-works" />

#### 工作原理

1. 在数据面板中选择「导出」。
2. 导出在后台异步运行。
3. 文件将在 15 分钟内准备就绪。
4. 准备就绪后，从「文件」抽屉中下载 CSV。
5. 导出的文件可保留 24 小时，之后会被自动删除。
6. 文件抽屉可随时最小化或关闭。

</Accordion>

<div id="agency-and-ad-networks" />

<Accordion title="代理和广告平台">

**My Dashboards** 中可用的 KPI 取决于广告主授予代理和广告平台的**权限**。这些权限控制合作伙伴可以访问哪些数据源、指标和归因视图。

<div id="agency-access" />

#### 代理访问权限

当广告主授予**代理权限**时，代理可以查看归因于其管理的广告系列的表现数据。默认情况下可访问应用内事件和收入。根据额外的权限，代理还可能看到自然数据和汇总数据。

根据所授予的权限，代理可以在 My Dashboards 中查看以下 KPI 类别：

* **LTV、群组和留存**指标
* <strong>活动（实际）</strong>指标，包括收入、应用内事件和活跃用户
* <strong>SSOT（Single Source of Truth）</strong>指标（启用时）
* **SKAN** 指标（适用时）

  **注意：** 代理只能查看广告主所授予权限中包含的 KPI。

<div id="ad-network-access" />

#### 广告平台访问权限

当广告主授予**广告平台权限**时，广告平台可以查看与其投放的流量相关的表现数据。与代理不同，应用内事件和收入的可见性取决于广告主启用的具体权限。

根据所授予的权限，广告平台可以查看：

* **LTV、群组和留存**指标
* <strong>活动（实际）</strong>指标，包括收入、应用内事件和活跃用户
* <strong>SSOT（Single Source of Truth）</strong>指标（启用时）
* **SKAN** 指标（适用时）

**注意：** 广告主决定是否开放应用内事件和收入。广告平台可以查看与其媒体渠道相关的流量数据。

<div id="configure-settings" />

#### 配置设置

广告主在<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#permissions-tab">活跃对接</Anchor>页面的**权限选项卡**中管理代理和广告平台的访问权限。

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特性与限制">

<Table>
  <thead>
    <tr>
      <th>
        特性
      </th>
      <th>
        描述
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td colSpan="2">
        **指标和归因方法**
      </td>
    </tr>
    <tr>
      <td>
        SSOT
      </td>
      <td>
        * 如果同时选择了 Android 和 iOS 应用，则默认启用 SSOT。
        * 当归因方法为 SSOT，但未在 SKAN 转化值操作台中为 iOS 应用配置 SSOT 时，数据不正确。
        * 不支持对自然归因数据计算 D7 指标。
        * 不支持 Android 的自然归因数据。
      </td>
    </tr>
    <tr>
      <td>
        群组指标
      </td>
      <td>
        * 独立用户和留存指标的自然数据不包含未归因事件。可能导致群组指标低于 LTV 指标。
        * 对于按周和按月的时间颗粒度，每个表最多可添加 4 个群组指标。如需添加更多，可在另一个表格中单独添加。
          * 当时间颗粒度为按日时，对群组指标没有数量限制
        * 最多可选择 90 天的日期范围。
      </td>
    </tr>
    <tr>
      <td>
        群组周期
      </td>
      <td>
        * 转化所在的时间段称为第 0 天、第 0 周或第 0 月。转化之后的下一个时间段称为第 1 天、第 1 周或第 1 月，依此类推。
        * AppsFlyer 的群组周期基于日历单位，而不是精确的激活时间戳。与按特定激活时间戳定义群组周期的网络（即一天是激活时间戳之后 24 小时的激活后时间段，等等）相比，AppsFlyer 群组数据可能存在差异。
      </td>
    </tr>
    <tr>
      <td>
        活跃用户、过去 31 天活跃用户和 DAU/MAU
      </td>
      <td>
        * 过去 31 天活跃用户和 DAU/MAU 指标不支持在图表中分组。

        按任何维度分组时，总值可能低于各分组值之和。

        总值是去重后的用户数，而在某些情况下，一个用户可能被计入多个分组。

        例如，如果某个用户在该时间范围内既有获客会话，又有再互动会话，则该用户将被计入 2 个不同的媒体渠道（再营销网络和获客网络/自然量）。
      </td>
    </tr>
    <tr>
      <td>
        应用内事件表或应用内事件图表
      </td>
      <td>
        * 「按事件名称分组」必须是主要维度，且无法移除。
        * 仅 LTV（用户生命周期）时间段支持指标。
        * 可用的指标包括事件次数、独立用户数和收入。
        * 归因来源：经典（默认）、SSOT（SSOT 视图中的默认值）、SKAN
      </td>
    </tr>
    <tr>
      <td>
        助攻激活
      </td>
      <td>
        * 自 2024 年 8 月 1 日起，助攻激活数据支持所有时区。
        * 对于 2024 年 7 月 31 日及之前的数据，助攻激活数据仅在 UTC 时区中可用。
      </td>
    </tr>
    <tr>
      <td>
        跨平台
      </td>
      <td>
        * 要查看跨平台数据，您需要创建产品线并选择启用跨平台归因
        * 数据时效性 - 仅限每日更新。
        * 辅助指标 - 不适用于跨平台数据面板
      </td>
    </tr>
    <tr>
      <td>
        事件微件和事件模板
      </td>
      <td>
        不支持群组数据。例外情况是第 2 天和第 7 天的收入和独立用户数，仅适用于 SSOT 归因方法。
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **时间：日期范围和数据时效性**
      </td>
    </tr>
    <tr>
      <td>
        历史数据
      </td>
      <td>
        * LTV 指标最多可回溯 25 个月（2 年加 1 个月）。
        * 活动指标最多可回溯：
          * 按日指标最长 3 年
          * 按月指标最长 1 年
        * 群组指标包含从 2024 年 10 月 1 日开始的数据。
        * D0-D180 时间段的卸载指标包含自 2026 年 11 月起的数据。
        * 日期范围最长为：

          * 曝光量、点击数、成本、归因数和 LTV 指标：最长 3 年
        * 活动和群组指标：
          * 按月：最长 12 个月
        * 周度和月度数据均以 UTC 时区显示。
      </td>
    </tr>
    <tr>
      <td>
        数据时效性
      </td>
      <td>
        实时数据暂不适用于周/月群组，也不支持按应用版本或操作系统版本进行分组和筛选。对于群组指标，网页、CTV、PC 和游戏主机应用也不支持实时数据。这不适用于 CTV、PC 和游戏主机应用的 LTV 指标，这些指标仍可实时获取。

        活动指标（经典归因）的数据时效性如下：

        * **网页应用：** 最长 3.5 小时
        * **CTV、PC 和游戏主机应用：** 最长 50 分钟
        * **移动应用：** 最长 70 分钟

        此更新仅适用于经典归因。跨平台数据时效性仍为每日。

        **注意**：对于网页、CTV、PC 和游戏主机应用，激活、再互动和再归因指标现已通过我们的 AI-ready 数据管道提供（已于 2026 年 7 月 21 日至 8 月 10 日期间完成迁移）。这意味着这些平台的这些指标现在会延迟显示，而不是持续显示。

        数据仅在完成后才会显示（即在当天、当周或当月结束时）。不过，对于部分激活数据已完成的情况（例如部分数据已完成激活后时间段，而其他数据尚未开始），数据仍会显示。
      </td>
    </tr>
    <tr>
      <td>
        归因日期范围
      </td>
      <td>
        如果您的计算机设置的时区已是某一天，而 AppsFlyer 中的应用时区仍是前一天，则日期范围选择器中不提供「今天」选项。例如，根据您的计算机设置当前是星期一，但根据 AppsFlyer 中的应用时区，仍是星期日。
      </td>
    </tr>
    <tr>
      <td>
        周和月时间细分
      </td>
      <td>
        * 周和月时间细分仅适用于群组指标和「活跃用户」活动指标（该指标仅支持按月细分）。网页、CTV 或 PC 和游戏主机应用不支持按周和按月的时间细分——这些平台的群组和活动数据仅按日提供。
        * 如果数据包含 2022 年 11 月之前的激活，则**独立用户数**、**留存**和**转化率**指标不可用。
      </td>
    </tr>
    <tr>
      <td>
        更改应用时区设置
      </td>
      <td>
        如果您更改了应用的时区配置，则更改之前的历史数据仅在以 UTC 查看数据面板时可用。要访问这些数据，请手动将数据面板的时区设置切换为 UTC。
      </td>
    </tr>
    <tr>
      <td>
        SRN 一天多次的曝光和点击
      </td>
      <td>
        自报告渠道（SRN）不会按标准的一天多次节奏更新曝光和点击数据。这些数据每天仅采集几次。因此，SRN 的曝光和点击可能在当天未显示在数据面板中。要查看某个日期的完整数据，请在 SRN 完成其报告周期后，于次日查看数据面板。
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **筛选、维度和规模限制**
      </td>
    </tr>
    <tr>
      <td>
        筛选维度
      </td>
      <td>
        微件级别的筛选条件也会考虑数据面板级别设置的筛选条件。如果存在冲突，则不会显示数据。
      </td>
    </tr>
    <tr>
      <td>
        地理位置
      </td>
      <td>
        按地理位置汇总是基于激活发生地的地理位置。
      </td>
    </tr>
    <tr>
      <td>
        跨应用
      </td>
      <td>
        * 最多可选择 10 个应用。不过，如果选择了超过 5 个应用，则只有以下维度可用于分组和筛选：
          * 归因类型
          * 媒体渠道
          * 广告系列
          * 地理位置
          * 代理
          * 渠道
          * 来源
      </td>
    </tr>
    <tr>
      <td>
        筛选条件和值限制
      </td>
      <td>
        所有基于维度的筛选条件（例如**媒体渠道**、**广告系列**、**广告组**、**广告**、**站点 ID**、**渠道**）最多显示 **2,000 个值**。如果某个维度包含超过 2,000 个值，部分值可能不会出现在列表中。

        要查看缺失的值，请先应用一个缩小范围的筛选条件，例如选择相关的媒体渠道。这样可以减少可能的值的数量，使缺失的值得以显示。
      </td>
    </tr>
    <tr>
      <td>
        媒体渠道名称标准化
      </td>
      <td>
        媒体渠道名称经过标准化，以确保在 My Dashboards 中一致地分组和报告。

        从合作伙伴接收数据时，传入的值在显示于数据面板和指标之前可能会被转换。这种标准化会将不同的命名变体统一为单一的媒体渠道名称。

        示例：

        | 来自媒体渠道的传入值 | 在 My Dashboards 中显示为 |
        | --- | --- |
        | facebook | Facebook Ads |
        | Facebook Ads | Facebook Ads |
        | twitter | Twitter |
        | Twitter | Twitter |
      </td>
    </tr>
    <tr>
      <td>
        大量联盟流量
      </td>
      <td>
        对于联盟流量较大的应用，按广告组、广告组 ID、广告、广告 ID 或站点 ID 对曝光或点击进行分组或筛选时，将显示 NA。当每日曝光加点击超过 1 亿时，这些限制适用，但不适用于 SRN 渠道，例如 Meta、Google、TikTok、Snapchat、LinkedIn 等。此限制仅影响数据面板和汇总 API。归因和原始数据不受影响
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **表格和图表显示限制**
      </td>
    </tr>
    <tr>
      <td>
        表
      </td>
      <td>
        最大列数：100
      </td>
    </tr>
    <tr>
      <td>
        多个指标
      </td>
      <td>
        * 对于折线图、条形图和柱状图：每个图表微件最多 10 个指标。
        * 对于组合图：每个图表微件最多 5 个指标。
        * 环形图不支持多个指标。
        * 当选择多个指标时，无法按维度分组。
      </td>
    </tr>
    <tr>
      <td>
        图表
      </td>
      <td>
        按维度分组时，图表最多可以显示维度值。例如，按媒体渠道对数据分组时，将显示前 10 个媒体渠道。
      </td>
    </tr>
    <tr>
      <td>
        条件格式
      </td>
      <td>
        基于规则的着色：

        * 最多支持**五个**条件。
        * 如果多个条件适用于同一个值，则仅应用**第一个**匹配的规则。
      </td>
    </tr>
    <tr>
      <td>
        [表中的对比](/docs/my-dashboards#compare-in-tables)
      </td>
      <td>
        * 四舍五入后的值可能显示出意外的 % 变化。如果显示的指标经过四舍五入（例如 eCPI 显示为 **0.01 vs. 0.01**），但实际值不同（例如 **0.0123 vs. 0.0189**），表中可能显示明显的百分比变化，例如 **20%**
        * 微小的变化可能显示为 0%。非常小的百分比差异（例如 **0.3%**）在表中可能会四舍五入为 **0%**。
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **导出数据**
      </td>
    </tr>
    <tr>
      <td>
        导出表数据
      </td>
      <td>
        最多限前 100,000 行
      </td>
    </tr>
    <tr>
      <td>
        [表格导出数据](/docs/my-dashboards#export-data)
      </td>
      <td>
        表格导出最多包含 4 个分组依据维度，且所有维度都会出现在导出的 CSV 文件中。其他分组将被忽略。
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **访问与导航**
      </td>
    </tr>
    <tr>
      <td>
        My Dashboards
      </td>
      <td>
        侧边菜单中的 My Dashboards 区域最多显示 7 个您最近查看或已固定的数据面板。
      </td>
    </tr>
    <tr>
      <td>
        代理和广告平台
      </td>
      <td>
        * 如果代理已获得广告主的访问权限，则可以授予广告平台访问 My Dashboards 数据的权限。
      </td>
    </tr>
    <tr>
      <td colSpan="2">
        **旧版与迁移的特殊情况**
      </td>
    </tr>
    <tr>
      <td>
        留存和群组数据
      </td>
      <td>
        迁移的设备没有激活记录。因此，它们不与任何群组关联，也无法显示在留存和群组报告中。
      </td>
    </tr>
    <tr>
      <td>
        旧版未归因自然应用内事件模式
      </td>
      <td>
        如果您的应用使用旧版**未归因自然应用内事件**模式，实时**自然活跃用户**可能比预期偏低。当天结束后，数值会自动更正。为获得最准确的实时视图，建议切换到**首次激活模式**。  
        详细了解<Anchor target="_blank" href="/marketers/zh/docs/measure-reinstalls#unattributed-organic-inapps">未归因自然应用内事件模式</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/measure-reinstalls#attributed-to-the-first-install">首次激活模式</Anchor>。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div data-zendesk-anchors="about-my-dashboards=%E5%85%B3%E4%BA%8E-my-dashboards h_01HSE6E4XTVG6EKSF318D01BEW=%E5%85%B3%E4%BA%8E-my-dashboards get-started=%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8 h_01HSE6E4XTRFV4ABNDV135B2BP=%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8 procedures%E2%80%94set-up-your-dashboard=%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4%E4%BD%BF%E7%94%A8%E8%AF%A5%E5%B9%B3%E5%8F%B0 h_01HT2EG6X5NQCM9MD7R689WFCF=%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4%E4%BD%BF%E7%94%A8%E8%AF%A5%E5%B9%B3%E5%8F%B0 h_01HSZPQ31R0F4JV685WC2Z5WX8=create-dashboard h_01HSZPQ31S6TY5MZ70N9DFRQD0=add-widget h_01K0EZY2BYJQ8D2ABK1NA3VNPB=add-metric h_01KSHNVHZ6HC9AD3SVZ6771DKS=add-custom-dimensions-to-your-dashboard suggested-custom-dimensions=%E5%BB%BA%E8%AE%AE%E7%9A%84%E8%87%AA%E5%AE%9A%E4%B9%89%E7%BB%B4%E5%BA%A6 h_01KSHNZS19EDZ174G6RT2DCXQ0=%E5%BB%BA%E8%AE%AE%E7%9A%84%E8%87%AA%E5%AE%9A%E4%B9%89%E7%BB%B4%E5%BA%A6 pre-built-retargeting-campaigns-dimension=%E9%A2%84%E5%BB%BA%E7%9A%84%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%BB%B4%E5%BA%A6 h_01M5APVNWBBYS15VE7ET9V49YG=%E9%A2%84%E5%BB%BA%E7%9A%84%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%BB%B4%E5%BA%A6 example-use-cases=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B h_01KSHNZS1BYJ2KYG2CFCSYA3AS=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B procedures=%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4 h_01KSHPQ8MASYKDY9DMX8H906QW=%E6%93%8D%E4%BD%9C%E6%AD%A5%E9%AA%A4 h_01KSHNNAGKRN4VH0ZRHXDNWZBR=create-a-custom-dimension h_01KSHNNAGKJDHNRGSR7M74368R=edit-or-delete-a-custom-dimension h_01KSHNNAGKS88D6NDNFY1RPMY3=use-a-custom-dimension-in-a-widget h_01KSHNNAGKDJ32PK32V96ETH9Q=traits-and-limitations::b86d548 h_01KQ477EZD55HEHVXC39T0N22H=order-table-data-by-metric limitations::4059e7a7=%E5%B1%80%E9%99%90%E6%80%A7 h_01KQ47B08EPZPXYB6SA8GXPZNQ=%E5%B1%80%E9%99%90%E6%80%A7 h_01K5ZZFKAP5T1GQKBHATK4XA6X=skan-data skan-and-appsflyer-data-scope-differences=skan-%E4%B8%8E-appsflyer-%E6%95%B0%E6%8D%AE%E8%8C%83%E5%9B%B4%E7%9A%84%E5%B7%AE%E5%BC%82 h_01KCNS97640WH2AEE2BX5YA4D7=skan-%E4%B8%8E-appsflyer-%E6%95%B0%E6%8D%AE%E8%8C%83%E5%9B%B4%E7%9A%84%E5%B7%AE%E5%BC%82 available-skan-metrics=%E5%8F%AF%E7%94%A8%E7%9A%84-skan-%E6%8C%87%E6%A0%87 h_01K5ZZJGTGNC0RDKJN1MZJET8G=%E5%8F%AF%E7%94%A8%E7%9A%84-skan-%E6%8C%87%E6%A0%87 supported-dimensions=%E6%94%AF%E6%8C%81%E7%9A%84%E7%BB%B4%E5%BA%A6 h_01K5ZZJGTMHH8DWNZ8Q0XQ9BE0=%E6%94%AF%E6%8C%81%E7%9A%84%E7%BB%B4%E5%BA%A6 how-to-use=%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 h_01K5ZZJGTMMS4TJNWVC2GGGPM9=%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 h_01K9Y9XFD69DZCDD0QPGPRZ4E6=crossplatform-dashboard intro=%E5%BC%95%E8%A8%80 h_01K9YA32D36H9G12V51N1D6DT7=%E5%BC%95%E8%A8%80 prerequisites=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 h_01K9YA2PSG21P694X2EWW8VZGC=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 dashboard-overview=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E6%A6%82%E8%A7%88 h_01K9YA2PSJJMF34ZDZCS7K86KG=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E6%A6%82%E8%A7%88 widgets=%E5%BE%AE%E4%BB%B6 h_01K9YA2PSKX2Y0X4A52QW5QG7F=%E5%BE%AE%E4%BB%B6 metrics-and-dimensions=%E6%8C%87%E6%A0%87%E5%92%8C%E7%BB%B4%E5%BA%A6 h_01K9YA2PSR8J4YXTKTM1WHDPS8=%E6%8C%87%E6%A0%87%E5%92%8C%E7%BB%B4%E5%BA%A6 h_01KX0XHZZRDSMZJETNX8HAG6KH=%E6%B3%A8%E6%84%8F h_NEW_ID=%E8%B7%A8%E5%B9%B3%E5%8F%B0%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%B8%AD%E7%9A%84%E7%BD%91%E9%A1%B5%E5%BD%92%E5%9B%A0 web-attribution-in-cross-platform=%E8%B7%A8%E5%B9%B3%E5%8F%B0%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%B8%AD%E7%9A%84%E7%BD%91%E9%A1%B5%E5%BD%92%E5%9B%A0 limitations=%E5%B1%80%E9%99%90%E6%80%A7-1 h_01K9YA2PSSJ6P623J3G9H11446=%E5%B1%80%E9%99%90%E6%80%A7-1 h_01HTM4FT86HXQT6845D63GRCPW=view-dashboard h_01KQPT13R22WNGZDN9ZWHTJD35=my-dashboards-preferences theme=%E4%B8%BB%E9%A2%98 h_01KQPT5117YJYDHEV7Q1KK5XZM=%E4%B8%BB%E9%A2%98 autosave=%E8%87%AA%E5%8A%A8%E4%BF%9D%E5%AD%98 h_01KQPT5QED6HT0KJ03A3QR0YBJ=%E8%87%AA%E5%8A%A8%E4%BF%9D%E5%AD%98 data-labels=%E6%95%B0%E6%8D%AE%E6%A0%87%E7%AD%BE h_01KQPT8ZK96SP4KRAQQZ1EZQPG=%E6%95%B0%E6%8D%AE%E6%A0%87%E7%AD%BE concepts=%E6%A6%82%E5%BF%B5 h_01HT2EKBMP6C255FTAZSXGJ9S5=%E6%A6%82%E5%BF%B5 h_01HT2ERXJWAQ9AYCT3TMG22H4A=metrics h_01JNX32FZ03X7EXX2H5BZ8Q5MR=%E8%87%AA%E5%AE%9A%E4%B9%89%E6%8C%87%E6%A0%87 h_01HT2EMPAD9WVRF90QFRQBEBKV=periods h_01HT2EMPADSGATYMMWP5FJ2QX5=calculation h_01HT2ERXJXTCPZ50PQ2AFX5V9B=attribution-method h_01HT2ERXJXWS8SYAF11K2CS6PT=group-by-dimensions ssot-supported-dimension-metrics=ssot-%E6%94%AF%E6%8C%81%E7%9A%84%E7%BB%B4%E5%BA%A6%E6%8C%87%E6%A0%87 h_01JYKHSVE502QSPKFTGKMBHGZA=ssot-%E6%94%AF%E6%8C%81%E7%9A%84%E7%BB%B4%E5%BA%A6%E6%8C%87%E6%A0%87 h_01KH5WT9GG7N8Y0VCPTHJT8KA3=metrics-breakdown-support installs-reattributions-reengagements=%E6%BF%80%E6%B4%BB%E5%86%8D%E5%BD%92%E5%9B%A0%E5%86%8D%E4%BA%92%E5%8A%A8 h_01KH5X19Y38V52A0WDATJJ30KP=%E6%BF%80%E6%B4%BB%E5%86%8D%E5%BD%92%E5%9B%A0%E5%86%8D%E4%BA%92%E5%8A%A8 cost-impressions-clicks-ctr-clicktoinstall-rate-ipm-ecpi=%E6%88%90%E6%9C%AC%E6%9B%9D%E5%85%89%E9%87%8F%E7%82%B9%E5%87%BB%E6%95%B0ctr%E7%82%B9%E5%87%BB%E6%BF%80%E6%B4%BB%E7%8E%87ipmecpi h_01KH5X6EF48PYGB0GA4T89MAP4=%E6%88%90%E6%9C%AC%E6%9B%9D%E5%85%89%E9%87%8F%E7%82%B9%E5%87%BB%E6%95%B0ctr%E7%82%B9%E5%87%BB%E6%BF%80%E6%B4%BB%E7%8E%87ipmecpi click-through-view-through=%E7%82%B9%E5%87%BB%E5%9E%8B%E5%BD%92%E5%9B%A0%E6%B5%8F%E8%A7%88%E5%9E%8B%E5%BD%92%E5%9B%A0 h_01KH5X8X366P618T5CNGH74RY3=%E7%82%B9%E5%87%BB%E5%9E%8B%E5%BD%92%E5%9B%A0%E6%B5%8F%E8%A7%88%E5%9E%8B%E5%BD%92%E5%9B%A0 total-revenue-roas-roi-arpu-grossprofit-sessions=%E6%80%BB%E6%94%B6%E5%85%A5roasroiarpu%E6%AF%9B%E5%88%A9%E6%B6%A6%E4%BC%9A%E8%AF%9D%E6%95%B0 h_01KH5XKVGX7GR56C20HPCHCTJE=%E6%80%BB%E6%94%B6%E5%85%A5roasroiarpu%E6%AF%9B%E5%88%A9%E6%B6%A6%E4%BC%9A%E8%AF%9D%E6%95%B0 total-revenue-roas-roi-arpu-grossprofit-sessions-retention-rate=%E6%80%BB%E6%94%B6%E5%85%A5roasroiarpu%E6%AF%9B%E5%88%A9%E6%B6%A6%E4%BC%9A%E8%AF%9D%E6%95%B0%E7%95%99%E5%AD%98%E7%8E%87 h_01KH5XW5RAR2SEWZCMPVPXCGJ2=%E6%80%BB%E6%94%B6%E5%85%A5roasroiarpu%E6%AF%9B%E5%88%A9%E6%B6%A6%E4%BC%9A%E8%AF%9D%E6%95%B0%E7%95%99%E5%AD%98%E7%8E%87 inapp-events-unique-users-count-revenue-ecpi-conversion-rate-average-count=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E7%8B%AC%E7%AB%8B%E7%94%A8%E6%88%B7%E6%95%B0%E6%AC%A1%E6%95%B0%E6%94%B6%E5%85%A5ecpi%E8%BD%AC%E5%8C%96%E7%8E%87%E5%B9%B3%E5%9D%87%E6%AC%A1%E6%95%B0 h_01KH5Y49E6K2KFS3NX5EX0TN42=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E7%8B%AC%E7%AB%8B%E7%94%A8%E6%88%B7%E6%95%B0%E6%AC%A1%E6%95%B0%E6%94%B6%E5%85%A5ecpi%E8%BD%AC%E5%8C%96%E7%8E%87%E5%B9%B3%E5%9D%87%E6%AC%A1%E6%95%B0 active-users=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 h_01KH60ZDTRW2NV7HG4G3QQXHS4=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 active-users-last-31-days=%E6%9C%80%E8%BF%91-31-%E5%A4%A9%E5%86%85%E7%9A%84%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 h_01KH6126RG34ECQZHXE7XCT4R5=%E6%9C%80%E8%BF%91-31-%E5%A4%A9%E5%86%85%E7%9A%84%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 h_01KH6148DH5APNTDVJJF2X5EM8=daumau uninstalls=%E5%8D%B8%E8%BD%BD h_01KH6169WFG3XS2M865H1714Z6=%E5%8D%B8%E8%BD%BD assisted-installs=%E5%8A%A9%E6%94%BB%E6%BF%80%E6%B4%BB h_01KH61AKF20CGENVFXSNVBFY8C=%E5%8A%A9%E6%94%BB%E6%BF%80%E6%B4%BB skan-duplicates=skan-%E9%87%8D%E5%A4%8D%E6%95%B0%E6%8D%AE h_01KH61CEHXTTRYW19SN37QQRVY=skan-%E9%87%8D%E5%A4%8D%E6%95%B0%E6%8D%AE h_NEW_FVRV_ID=%E9%A6%96%E6%AC%A1%E8%AE%BF%E9%97%AE%E5%86%8D%E6%AC%A1%E8%AE%BF%E9%97%AE first-visits-revisits=%E9%A6%96%E6%AC%A1%E8%AE%BF%E9%97%AE%E5%86%8D%E6%AC%A1%E8%AE%BF%E9%97%AE multiple-metrics-in-a-table=%E8%A1%A8%E4%B8%AD%E7%9A%84%E5%A4%9A%E4%B8%AA%E6%8C%87%E6%A0%87 h_01KH61E4J8MN8TQAZR8JYWY1WS=%E8%A1%A8%E4%B8%AD%E7%9A%84%E5%A4%9A%E4%B8%AA%E6%8C%87%E6%A0%87 multiple-groupings-in-a-table=%E8%A1%A8%E4%B8%AD%E7%9A%84%E5%A4%9A%E4%B8%AA%E5%88%86%E7%BB%84 h_01KH61F4TD5ZYN82C1FQHF765K=%E8%A1%A8%E4%B8%AD%E7%9A%84%E5%A4%9A%E4%B8%AA%E5%88%86%E7%BB%84 h_01JQ425AQ62G2X7NARN0N339A4=date-range-and-time-granularity dashboard-level=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E7%BA%A7%E5%88%AB h_01JQ42ASVZE0EGKET51PZSMHNH=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E7%BA%A7%E5%88%AB widget-level=%E5%BE%AE%E4%BB%B6%E5%B1%82%E7%BA%A7 h_01JQ42D1PZVJV29G5E7T4C3B74=%E5%BE%AE%E4%BB%B6%E5%B1%82%E7%BA%A7 h_01KADZ6ZQCXKK126C5ST86CPJP=stacked-area-charts h_01JYNM9Z09W799ZDFCMZM9GQGR=combo-charts 01J9GKX4G40DPKB2SQR4A0Y9KR=compare-to h_01KATH2DE2C6GNXX056876S8KR=compare-in-tables comparison-period-options=%E5%AF%B9%E6%AF%94%E6%97%B6%E9%97%B4%E6%AE%B5%E9%80%89%E9%A1%B9 h_01KATH56Q6P9Z4V8HRZG981TF4=%E5%AF%B9%E6%AF%94%E6%97%B6%E9%97%B4%E6%AE%B5%E9%80%89%E9%A1%B9 how-to-add-a-compare-to-in-tables=%E5%A6%82%E4%BD%95%E5%9C%A8%E8%A1%A8%E4%B8%AD%E6%B7%BB%E5%8A%A0%E5%AF%B9%E6%AF%94 h_01KATHCWPZHC456C5DWXBC2EHN=%E5%A6%82%E4%BD%95%E5%9C%A8%E8%A1%A8%E4%B8%AD%E6%B7%BB%E5%8A%A0%E5%AF%B9%E6%AF%94 use-case-example=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B-1 h_01KATHF2DV34G0A8V063ZP99F1=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B-1 h_01JYZWQ5KZ3TQ4DKPJBF4EW0EC=conditional-formatting available-formatting-types=%E5%8F%AF%E7%94%A8%E7%9A%84%E6%A0%BC%E5%BC%8F%E7%B1%BB%E5%9E%8B h_01KF0E9Z4SG9TZNQY3ZJMG9T12=%E5%8F%AF%E7%94%A8%E7%9A%84%E6%A0%BC%E5%BC%8F%E7%B1%BB%E5%9E%8B how-to-apply-conditional-formatting=%E5%A6%82%E4%BD%95%E5%BA%94%E7%94%A8%E6%9D%A1%E4%BB%B6%E6%A0%BC%E5%BC%8F h_01KF0EPNEPCA2K6A0WD9Y76R88=%E5%A6%82%E4%BD%95%E5%BA%94%E7%94%A8%E6%9D%A1%E4%BB%B6%E6%A0%BC%E5%BC%8F h_01G8QRAG5J7EXZC8NSSKP95KGX=view-types h_01KJ53F0KG44TJCVGQ3KSPVKNG=late-event-dates understand-event-dates-and-late-events=%E4%BA%86%E8%A7%A3%E4%BA%8B%E4%BB%B6%E6%97%A5%E6%9C%9F%E5%92%8C%E5%BB%B6%E8%BF%9F%E4%BA%8B%E4%BB%B6 h_01KJ53H1ASSKNYMJ3TJHFGRYDB=%E4%BA%86%E8%A7%A3%E4%BA%8B%E4%BB%B6%E6%97%A5%E6%9C%9F%E5%92%8C%E5%BB%B6%E8%BF%9F%E4%BA%8B%E4%BB%B6 h_01KJ53GPR604J068WMMHXG6NJF=%E4%BB%80%E4%B9%88%E6%98%AF%E5%BB%B6%E8%BF%9F%E4%BA%8B%E4%BB%B6 h_01KJ53GPR69K8EGMHKCYRB8M7K=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E5%A6%82%E4%BD%95%E7%A1%AE%E5%AE%9A%E4%BA%8B%E4%BB%B6%E6%97%A5%E6%9C%9F h_01KJ53GPR86J5ZHVK97AN6JJQD=%E7%A4%BA%E4%BE%8Butc-%E4%B8%8E-utc-8-%E4%B9%8B%E9%97%B4%E7%9A%84%E4%BA%8B%E4%BB%B6%E6%97%A5%E6%9C%9F%E5%B7%AE%E5%BC%82 additional-information=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HTM0KJA8979PBYGV4HMGDXWB=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01J0JZXV1885HNZKTAVPTYMRBF=dashboard-templates h_01KRG7CHX5TRV8V57CTBRWS0NM=migration-to-my-dashboards-from-events-overview-and-activity-dashboards match-legacy-dashboards-to-my-dashboards=%E5%B0%86%E6%97%A7%E7%89%88%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E5%AF%B9%E5%BA%94%E5%88%B0-my-dashboards h_01KRG7CW0C8A6WGH10Y32GK4JR=%E5%B0%86%E6%97%A7%E7%89%88%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E5%AF%B9%E5%BA%94%E5%88%B0-my-dashboards open-the-replacement-template-or-view=%E6%89%93%E5%BC%80%E5%AF%B9%E5%BA%94%E7%9A%84%E6%9B%BF%E4%BB%A3%E6%A8%A1%E6%9D%BF%E6%88%96%E8%A7%86%E5%9B%BE h_01KRG7CW0EQF9PH5HSNNCPN765=%E6%89%93%E5%BC%80%E5%AF%B9%E5%BA%94%E7%9A%84%E6%9B%BF%E4%BB%A3%E6%A8%A1%E6%9D%BF%E6%88%96%E8%A7%86%E5%9B%BE h_01K91XBAWX1B3QP56DV21ZB5C9=export-data how-it-works=%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86 h_01K91XPFMVFBFHA7R0PWC5K1FC=%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86 h_01KD7NHPD68HB2YDM3NENTQW30=agency-and-ad-networks agency-access=%E4%BB%A3%E7%90%86%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01KD7P33GZMS80BFDB3A1SCCES=%E4%BB%A3%E7%90%86%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 ad-network-access=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_01KD7P3BTBTH9YD59P5NXVT3XN=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 configure-settings=%E9%85%8D%E7%BD%AE%E8%AE%BE%E7%BD%AE h_01KD7PA5MHPFEWR6WY1SKEEGVS=%E9%85%8D%E7%BD%AE%E8%AE%BE%E7%BD%AE h_01HTM0KJA8TB44TSV5N2151N4N=traits-and-limitations" />
