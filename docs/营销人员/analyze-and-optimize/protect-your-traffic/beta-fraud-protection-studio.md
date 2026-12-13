---
title: '[Beta] 作弊防护操作台'
metadata:
  keywords:
    - Marketers
    - Beta feature
    - Protect360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2024-12-08T06:38:30Z'
  edited_at: '2026-11-22T11:43:47Z'
  id: 30754984040977
  locale: zh-cn
  section: Protect your traffic
  section_id: 6551015912465
  url: https://support.appsflyer.com/hc/zh-cn/articles/30754984040977
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **概览：** 与常规方法相比，作弊防护操作台 (FPS) 可帮助您更好地控制作弊检测的应用方式。使用 FPS，您可以选择是屏蔽作弊检测数据并将其报告为作弊，还是为其添加标记，从而按需管理作弊行为。

<div id="about-fraud-protection-studio" />

## 作弊防护操作台简介

作弊防护操作台新增了「已标记」检测状态。

这一状态让广告主能够检测作弊，而不自动采取相应操作，从而实现以下目的：

* 评估：在检测方式的更新生效前，评估其影响。
* 控制：根据业务模式和需求调整作弊检测方式。
* 透明度：已标记的数据可让您洞察额外的作弊防护层。

<div id="important" />

> 🚧 **重要提示！**
>
> 只有管理员、营销主管、团队经理和安全<Anchor target="_blank" href="/marketers/zh/docs/user-management#管理角色">权限角色</Anchor>可以访问作弊防护操作台。

<div id="how-the-fraud-protection-studio-works" />

## 作弊防护操作台的原理

<div id="key-concepts" />

<Accordion title="关键概念">

<div id="fps-modes" />

#### FPS 模式

FPS 有两种模式：**已实施**和 **已标记**。广告主可以根据自身目标在这些模式之间切换，确保作弊检测符合其具体需求。

**现有检测机制：** 激活会被归类为以下任一情况：

* **有效**归因
* **检测到的假量**
  * 实时**屏蔽**
  * 作为归因后作弊**报告**

<Image align="center" alt="Image description" src="https://files.readme.io/86996ca9cf4fb83b5cfa24473a302d4e978732495348e3e7432ca2117d1f03c9-30885578633745.png" width="75%" />
**使用 FPS 后的检测机制：** 激活会被归类为以下任一情况：

* **有效**归因
* **检测到**，并
  * **标记**，但在归因时仍视为**有效**
  * **已实施**
    * **实时屏蔽**
    * **作为归因后作弊上报**

<Image align="center" alt="Image description" src="https://files.readme.io/465289666e54257f02cfe0a3b34a765e7109426c1f6438f455613cc53351e4f4-31990048826513.png" width="75%" />

<div id="note" />

> 📘 **备注**
>
> 在标记模式下，AppsFlyer 会对检测到的所有假量进行标记，但仍按照客户的配置将这些数据保留在有效转化中，并从套餐额度中扣除这些转化，不予返还。

<div id="where-is-tagged-detection-reflected" />

#### 查看已标记的检测结果

已标记的检测结果不会呈现在假量报告中。已标记的检测结果会反映在常规归因报告和 Protect360 数据面板中，具体如下：

**报告**：

* 实时标记的激活
* 归因后标记的激活
* 实时标记的应用内事件
* 归因后标记的应用内事件

**Protect360 数据面板**：

<Image align="center" alt="example10.png" src="https://files.readme.io/cf4c836ee78519bd0723bcc1fafb202110fa014be1582853646261d89eb37104-48783289649937.png" width="50%" />

* 页面上方显示已标记的数据总量（1）
* 一段时间内的“检测状态”变化趋势（2）
* 已识别的假量，可按“标记类型”、“标记原因”、“详细标记原因”分组（3）

</Accordion>

<div id="how-to-use-fraud-protection-studio" />

## 作弊防护操作台的使用方式

<div id="general" />

<Accordion title="总体介绍">

FPS 是一个配置页面，用于设置希望检测结果[被实施还是被标记](/docs/beta-fraud-protection-studio#fps-模式)。您可以通过以下各项界定标记要求：

* 检测状态数据
* 实施和标记之间的切换

如何启用：

1. 登入 AppsFlyer。
2. 在左侧菜单中，前往 **配置 > Protect360 > 作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 从左侧菜单中选择卡片。当前选项包括：
   * [点击撞库](/docs/beta-fraud-protection-studio#click-flood-detection)
   * [最新发布](/docs/beta-fraud-protection-studio#new-releases)

</Accordion>

<div id="click-flood-detection" />

<Accordion title="点击撞库检测">

FPS 简化了点击撞库检测的管理流程，并支持灵活自定义。您可以在应用层级（对所有渠道生效）标记点击撞库检测结果，并在专用报告中查看已标记的点击撞库检测数据。

在点击撞库卡片页面，您可以[查看并在「已实施」和「已标记」之间调整检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)，还可以查看[当前检测状态](/docs/beta-fraud-protection-studio#analyze-click-flood-by-media-source)数据。

下载点击撞库报告数据样例

<div id="important-2" />

<div id="important-1" />

> 🚧 **重要提示！**
>
> * 选择「已标记」检测状态后，检测结果会显示在原始数据报告中，而不会显示在作弊报告中。
> * 点击撞库标记在应用层级生效，并会阻止拦截或归因后处理。因此，启用标记后，您的非自然激活和自然激活都可能遭受作弊。

<div id="how-to-access-click-flood" />

#### 如何访问 点击撞库

1. 登入 AppsFlyer。
2. 在左侧菜单中，前往 **配置 > Protect360 > 作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 从左侧菜单中选择 **点击撞库** 选项卡

<div id="click-flood-page" />

### 点击撞库页面

点击撞库页面分为两个部分：

[检测状态](/docs/beta-fraud-protection-studio#检测状态)

[当前检测状态](/docs/beta-fraud-protection-studio#当前检测状态)

<div id="detection-status" />

#### 检测状态

* [检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)：用于选择[检测](/docs/beta-fraud-protection-studio#fps-模式)模式。您可以选择**已拦截**或**已标记**
* [当前检测状态](/docs/beta-fraud-protection-studio#当前检测状态)：根据上周前 7 天的数据，显示启用 点击撞库后会如何影响您的激活和相关事件。该板块中包含以下几个部分：
  * 当前检测微件
  * 点击撞库检测细分微件
  * 分媒体渠道的点击撞库微件

<div id="how-to-adjust-the-detection-status" />

#### **检测状态的调整方式**

您可以通过检测状态选择[检测](/docs/beta-fraud-protection-studio#fps-模式)模式。您可以选择**已拦截**或**已标记**

1. 在「点击撞库」窗口中，选择[检测模式](/docs/beta-fraud-protection-studio#fps-模式)。
2. 点击页面底部的**保存**按钮。

   <Image align="center" alt="可放大的图像" src="https://files.readme.io/c472a15b2775d97c097196d2ce97d59f997219beb44c662a7c7a0e1c17682fb6-31776609579025.png" width="1906px" />

<div id="current-detection-status" />

#### **当前检测状态**

当前检测状态部分显示的预估数据以上周之前 7 天的数据为基准。

当前检测状态部分呈现以下内容：

* 当前检测微件
* 点击撞库检测细分微件
* 分媒体渠道的点击撞库微件

**当前检测微件**

* **总体激活**：应用激活总量
* **点击撞库检测量**：检测到的点击撞库总数
* **总体检测量**（不含点击撞库）：不包括点击撞库的作弊检测总量
* **总体检测量**（含点击撞库）：包括点击撞库在内的作弊总量。计算方式：（点击撞库检测量 + 总体检测量（不含点击撞库））

**点击撞库检测细分微件**

这部分显示按自然和非自然激活细分的点击撞库检测数据。

**分媒体渠道的点击撞库微件**

这部分显示按媒体渠道细分的点击撞库检测数据。

注意：如需更详细的报告，请点击**导出**按钮，将检测指标下载为 CSV 文件，用于线下分析。

</Accordion>

<div id="new-releases" />

<Accordion title="最新发布">

您可以通过最新发布页面在正式启用假量检测更新前评估其对业务的影响。默认情况下，每个新的作弊检测更新包都会以已标记模式启动，让您有时间和控制权评估其影响。

下载“最新发布”的报告数据样例

<div id="note-1" />

> 📘 **备注**
>
> 我们会将一个或多个检测更新组合起来一起发布，即检测更新包。

<div id="how-this-works" />

#### 作用原理

* AppsFlyer 将假量检测更新组合为更新包。
* 作弊检测更新包最初以[标记模式](/docs/beta-fraud-protection-studio#fps-模式)启动。
* 对于最新发布的更新包，其标记模式最长可以设置为 14 天。
* 对于当前已生效的更新包，您可以进行评估并启用。
* 发布更新包时，通知铃铛图标会显示新消息，提醒您查看更新。

<div id="how-to-access-new-releases" />

#### 最新发布板块的访问方式

1. 登入 AppsFlyer。
2. 在左侧菜单中，前往**配置 > Protect360 > 作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 从左侧菜单中选择**最新发布**卡片。

<div id="new-releases-page" />

### 最新发布页面

最新发布页面分为以下两个部分：

* [未发布](/docs/beta-fraud-protection-studio#最新发布板块的访问方式)——新作弊检测更新包生效前，您可以将检测结果标记为「已标记」（最长 14 天），以评估更新包的影响。
* [已发布](/docs/beta-fraud-protection-studio#当前已生效更新包的评估和启用)——您可以监控当前生效更新包的检测表现，并立即实施。

<div id="how-to-set-the-tagged-mode-time-period-for-future-packages" />

#### 针对未发布的更新包设置标记模式的时长

Future Releases（未发布）允许您设置未来的检测更新包在正式生效前保持[已标记](/docs/beta-fraud-protection-studio#fps-模式)状态的天数。设置方式如下：

1. 在「最新发布」窗口的下拉菜单中，选择新更新包实施前保持标记模式的天数（默认 14 天，最多可设置为 14 天）
2. 点击**保存**。

<Image align="center" alt="futrele.png" src="https://files.readme.io/eb832fdacd720f273a5ac26bc8e08fe1d215a99e477ff3bcfe3b91d46c41234a-31500353666321.png" width="2142px" />

<div id="note-2" />

> 📘 **备注**
>
> * 该设置仅对未来的更新包生效。当前已生效的检测更新包不会被延迟或更改。
> * 在下拉菜单中选择 0 天，相当于选择[立即实施](/docs/beta-fraud-protection-studio#启用处于标记模式的已发布更新包)，并会覆盖此更新包的[未发布](/docs/beta-fraud-protection-studio#最新发布板块的访问方式)设置。

<div id="how-to-evaluate-and-implement-current-active-packages" />

#### 当前已生效更新包的评估和启用

您可以在“最新当前发布”部分中看到以下内容：

* 最新发布的更新包
* 发布日期
* 状态——该更新包正式生效的时间（若处于标记模式）
* 相关指标，用于说明该更新包可能对您的数据产生的影响
* 导出详细报告
* 跳过“未发布”设置，直接立即使用此更新包。

<div id="to-implement-the-current-package-if-in-tagged-status" />

#### 启用处于标记模式的已发布更新包

1. 在 FPS 选项卡中打开**最新发布**卡片。
2. 使用该数据表以及可导出的报告监测假量检测效果。
3. 准备就绪后，点击**立即实施**以应用更改。  
   <Image align="center" alt="" src="https://files.readme.io/4c11614b4f74ffa435e75cb7e79ef4f61ac750f5bc49331387b45a0ceb83e0da-31776606696081.png" />

<div id="note-3" />

> 📘 **备注**
>
> 这会覆盖此更新包的[未发布](/docs/beta-fraud-protection-studio#最新发布板块的访问方式)设置。

</Accordion>

<div id="app-detection-evaluation" />

<Accordion title="应用检测评估">

「应用检测评估」卡片允许您根据业务目标更改检测状态。在此作出的决定会在应用层级生效，并影响广告主的所有合作伙伴。

在「应用检测评估」卡片中标记检测会影响所有 Protect360 逻辑。但您定义的验证规则触发的检测结果不受影响。除非您手动停用相应的验证规则，否则这些检测结果会保持「已实施」状态。

在应用检测评估页面，您可以[查看并调整检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)（在「已实施」和「已标记」之间切换），并查看[当前检测状态](/docs/beta-fraud-protection-studio#analyze-click-flood-by-media-source)数据。

> 🚧 **重要提示！**
>
> * 选择标记检测结果后，这些检测结果会显示在原始数据报告中，而不会显示在作弊报告中。
> * 应用检测评估的标记在应用层级生效，会阻止 Protect360 逻辑的拦截或归因后实施。也就是说，配置标记模式后，您的自然和非自然激活数据可能会遭受假量侵蚀。
> * 任何已定义并启用的验证规则，将始终保持已实施模式。如需暂停实施任何验证规则，请前往验证规则页面并停用相应规则。

<div id="how-to-access-app-detection-evaluation" />

#### **如何访问应用检测评估**

1. 登入 AppsFlyer。
2. 从左侧菜单栏前往 **配置 > Protect360 >** **作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 从左侧菜单栏中选择**应用检测评估**卡片。

<div id="app-detection-evaluation-page" />

#### **应用检测评估页面**

应用检测评估页面分为以下两个部分。

* [检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)——用于选择[检测](/docs/beta-fraud-protection-studio#fps-模式)模式。您可以选择已实施或已标记。
* [当前检测状态](/docs/beta-fraud-protection-studio#当前检测状态)——根据上周前 7 天的数据，显示当前的检测对您的激活及相关事件的影响。该板块中包含以下几个部分：
  * **Protect360 逻辑**   
    已实施检测模式：
    * **实施率** - 该比率表示（*Protect360 逻辑实施的数量*）除以（*应用的归因总数*）。
  * **应用级**  
    已标记检测模式：
    * **标记率** - 该比率表示（*应用检测评估标记的逻辑数量*）除以（*应用的归因总数*）
  * **总计激活量**
  * **总检测次数**
  * **已实施检测** - 用于帮助您在决定将[检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)从已实施更改为已标记之前进行评估
    * Protect360 逻辑——显示检测结果中有多少比例来自 Protect360 逻辑。更改为已标记时：这是预计将转换为已标记检测的检测数量
    * 验证规则：显示有多少次检测是依据您定义并启用的验证规则进行的。如果您将检测模式更改为「已标记」，基于验证规则的检测仍会保持「已实施」模式。
  * **已标记的检测** ——用于在您决定将[检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)从已标记更改为已实施之前提供参考。将检测状态从已标记更改为已实施之前，您可以查看所有标记原因，了解预期结果 
    * 应用层级——该 KPI 可帮助您了解有多少标记是由「应用检测评估」卡片中的标记操作产生的。如果将检测状态设为已实施，此 KPI 显示的数字为预计增加的检测次数。
    * 其他标记：您可以在作弊防护操作台的多个功能（卡片）中标记检测。

<div id="how-to-adjust-the-detection-status-1" />

#### **检测状态的调整方式**

检测状态可让您选择[检测](/docs/beta-fraud-protection-studio#fps-模式)模式。您可以选择已实施或已标记模式（默认为已实施）

1. 在应用检测评估页面，选择[检测模式](/docs/beta-fraud-protection-studio#fps-模式)。
2. 点击页面底部的保存按钮。

</Accordion>

<div id="reengagement-hijacking-detection" />

<Accordion title="再互动劫持检测">

Protect360 中的再互动劫持检测专门针对再互动活动扩展了标准作弊检测的覆盖范围。此项检测可让您更好地管控作弊行为。

此项检测默认以[已标记模式](/docs/beta-fraud-protection-studio#fps-模式)发布，供您在实施前评估其效果和潜在影响。

<div id="how-this-works-1" />

#### 作用原理

* 再互动劫持检测默认设为已标记模式。您可以在不影响实时归因数据的情况下评估其检测效果。
* 实施后，系统会在归因完成后进行检测，识别作弊再互动并将其从归因记录中移除。
* 实施后，移除检测后发生的所有应用内事件，都将重新归因至原始用户获取 (UA) 供应商；如果没有有效的获客渠道，则标记为自然量。

<div id="how-to-access" />

#### 如何访问

1. 登入 **AppsFlyer**。
2. 在左侧菜单中，前往**配置 > Protect360 > 作弊防护操作台**。
3. 使用顶部的应用下拉菜单，选择要配置的应用。
4. 在左侧菜单中，选择**再互动劫持**卡片。

<div id="re-engagement-hijacking-page" />

#### 再互动劫持页面

再互动劫持页面分为两个部分。

* [检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库)——用于选择[检测](/docs/beta-fraud-protection-studio#fps-模式)模式。您可以选择已实施和已标记两种模式
* [当前检测状态](/docs/beta-fraud-protection-studio#当前检测状态) - 根据过去 14 天（不含当天）的数据，显示启用再互动劫持后会如何影响您的安装和相关事件。  
  **注意：** 再互动劫持检测在归因后进行，因此过去 7 天的数据可能不完整，之后仍可能追溯更新。  

  该板块中包含以下几个部分：
  * 再互动劫持检测微件
    * 检测次数：仅由再互动劫持检测逻辑检测到的次数
    * 检测率：再互动劫持检测次数占再互动检测总次数的百分比
  * 再互动检测总数微件：所有检测逻辑检测到的再互动总数
  * 再互动归因量微件
    * 归因量：指定时间范围内的再互动归因量
    * 占总归因量的比例：再互动归因量占该应用总归因量的比例
  * 按媒体渠道划分的再互动检测次数：检测次数最多的媒体渠道对应的再互动劫持检测次数

<Image align="center" alt="" src="https://files.readme.io/bab73f39f3792401dd8795a78c64d88c26d075cdb7d693a5871bba668495f8d1-35682380370321.png" width="624px" />

</Accordion>

<div id="inapp-based-detection" />

<Accordion title="基于应用的检测">

基于应用内的检测通过分析应用内行为异常，在归因后确定性地将激活标记为作弊。该检测可识别复杂的作弊手段，例如模仿真实互动、但在激活后呈现异常事件流程和时间模式的机器人。

<div id="how-to-access-1" />

#### 如何访问

1. 登入 AppsFlyer。
2. 在左侧菜单中，前往**配置 > Protect360 > 作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 在左侧菜单中，选择**基于应用的检测**卡片。

<div id="the-in-app-based-detection-page" />

#### 基于应用的检测页面

基于应用的检测页面分为两个部分。

* [检测状态](/docs/beta-fraud-protection-studio#如何访问-点击撞库) ——用于选择 [检测](/docs/beta-fraud-protection-studio#fps-模式) 模式。您可以选择「已实施」或「已标记」模式。
* [当前检测状态](/docs/beta-fraud-protection-studio#当前检测状态) ——根据过去 14 天（不含当天）的数据，显示启用基于应用内行为的检测后会如何影响您的激活。   

  注意：基于应用内行为的检测在归因后进行，因此最近 7 天的数据可能不完整，且后续可能会追溯更新。

该板块中包含以下几个部分：

* **基于应用内逻辑的新检测结果**
  * 检测数——应用内逻辑检测出的安装总数
  * 附加值率——基于应用内逻辑的检测数除以应用总安装量
* **识别出的虚假激活**
  * 检测数——虚假检测总数
  * 检测率——虚假检测数除以应用总安装量
* **总计激活量**

* **按媒体渠道划分的应用内检测**——排名靠前的媒体渠道带来的安装量。

<Image align="center" alt="" src="https://files.readme.io/63eedf0c4aa28471d4044a8896e349612fb9d8e9f06aed6b1efbaa825330d150-36947287654033.png" width="624px" />

</Accordion>

<div id="h_01K0ASM01ADVSECMOD01" />

<Accordion title="高级安全模块数据">

针对 Android 应用，实时查看「高级安全模块」检测到的候选安装网络攻击。这有助于确保只有经过验证的流量进入您的应用。

<div id="how-to-access-2" />

#### 如何访问

1. 登入 AppsFlyer。
2. 在面板左侧的菜单栏中点击 **配置 > Protect360 > 作弊防护操作台**。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 在左侧菜单中，选择**高级安全模块**卡片。

<div id="the-advanced-security-module-page" />

#### 高级安全模块页面

高级安全模块页面显示以下内容：

* **热门应用版本**——安装量最高的 5 个应用版本，帮助您识别伪造流量集中在哪些版本。

检测结果显示为以下状态之一：

* **已屏蔽**——在归因前实时拦截的流量。
* **已标记**——被标记为可疑但仍会被归因的流量，以便您在强制执行前进行审核。这是默认检测模式。
* **未标记**——模块未标记的候选安装。

<div id="note-4" />

> 📘 **备注**
>
> 如需了解完整配置步骤、要求和详细报告，请参阅 <Anchor target="_blank" href="/marketers/zh/docs/beta-advanced-security-protect360-module">[Beta] Protect360 高级安全模块</Anchor>。

</Accordion>

<div id="faqs" />

## FAQ

<div id="can-i-tag-detection-for-specific-partnersmedia-sources" />

<Accordion title="能否为渠道配置检测标记？">

取决于具体的检测类型。例如，为避免检测结果出现偏差，劫持检测不支持按渠道进行标记。

<div id="what-happens-when-the-tagging-period-ends" />

<Accordion title="标记周期结束后会发生什么变化？">

评估周期结束时，标记模式会自动切换为实施模式。

</Accordion>

<div id="where-can-i-see-tagged-installs" />

<Accordion title="如何查看已标记的激活？">

您可以在**原始数据报告**中的以下报告查看带标记的数据：

* 标记的激活
  * 实时数据
* 标记的激活
  * 激活后
* 已标记的应用内事件
  * 实时数据
* 已标记的应用内事件
* 激活后

您也可以在 **Data Locker** 中查看以下带标记的报告：

* 标记的激活
  * 实时数据
* 已标记的应用内事件
  * 实时数据

</Accordion>

<div id="can-tagged-detection-be-adjusted-for-appspecific-settings" />

<Accordion title="是否可针对具体应用调整检测标记配置？">

可以，点击撞库标记是应用层级的配置。

</Accordion>

<div id="can-i-see-tagged-inapp-events" />

<Accordion title="是否可查看已标记的应用内事件？">

是的。通过相同 AppsFlyer ID 与已标记激活相关联的应用内事件，也会被标记。

</Accordion>

<div id="who-can-change-set-up-or-view-fps" />

<Accordion title="更改、设置和查看 FPS 需要哪些权限？">

仅有管理员可以更改 FPS 的配置。 FPS 的可见范围依据<Anchor target="_blank" href="/marketers/zh/docs/manage-data-access-permissions">权限页面</Anchor>而定。

</Accordion>

<div id="are-tagged-installs-credited-back-to-the-consumption-plan" />

<Accordion title="已标记的激活是否会返还到套餐额度？">

不会。已标记的检测结果不会返还到套餐额度。

</Accordion>

<div id="are-tagged-installs-considered-as-fraud" />

<Accordion title="已标记的激活是否视为假量？">

已标记的激活是由 Protect360 检测到的流量，但 AppsFlyer 会依照客户配置的要求对其进行标记。因此，无论是在概览还是 Protect360 数据面板中，这些数据都会体现在归因指标下。

</Accordion>

<div id="can-i-see-how-many-installs-are-tagged-only-by-the-click-flood-tagging" />

<Accordion title="是否能查看仅通过点击撞库标记机制的标记到的激活数量？">

是的。您可以在导出页面的新专用报告以及 Protect360 数据面板中查看此数据。

</Accordion>

</Accordion>

<div data-zendesk-anchors="why-flexible-protection=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%AE%80%E4%BB%8B 01JEQR86DC1CK03DKCZH760N4M=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%AE%80%E4%BB%8B h_01JK3BGVNMYFQYQGRPJBVN2A7Z=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA how-flexible-protection-works=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%9A%84%E5%8E%9F%E7%90%86 01JEQR86DEG7RTRNYFP02WHJGQ=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%9A%84%E5%8E%9F%E7%90%86 01JETRN5S347ZXV8CGZJDHQH56=key-concepts fps-modes=fps-%E6%A8%A1%E5%BC%8F h_01JEWZEBBA9VAPCKR87NJ5AK3C=fps-%E6%A8%A1%E5%BC%8F 01JEWZQ7PBD6W4J15W0HE2Q4MJ=%E5%A4%87%E6%B3%A8 where-is-tagged-detection-reflected=%E6%9F%A5%E7%9C%8B%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E6%A3%80%E6%B5%8B%E7%BB%93%E6%9E%9C 01JEWZT9N34FZ9SE8H7EGCMPBZ=%E6%9F%A5%E7%9C%8B%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E6%A3%80%E6%B5%8B%E7%BB%93%E6%9E%9C how-to-use-flexible-protection=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F 01JEQR86ECSYTM7RN3YPYRSAGE=%E4%BD%9C%E5%BC%8A%E9%98%B2%E6%8A%A4%E6%93%8D%E4%BD%9C%E5%8F%B0%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F 01JETF4NJX02APNK1TDV91JQAB=general 01JETF4NJZ7P5M5RTCEFFD0WEP=click-flood-detection 01JFSPDB630RE494JG1W618TKR=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA-1 adjust-detection-status=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE-%E7%82%B9%E5%87%BB%E6%92%9E%E5%BA%93 01JEQVJS6YTQD299X39Q8E3506=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE-%E7%82%B9%E5%87%BB%E6%92%9E%E5%BA%93 click-flood-page=%E7%82%B9%E5%87%BB%E6%92%9E%E5%BA%93%E9%A1%B5%E9%9D%A2 h_01JJKE1ZKE5WDRSPKS8JE9MRRG=%E7%82%B9%E5%87%BB%E6%92%9E%E5%BA%93%E9%A1%B5%E9%9D%A2 detection-status=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81 h_01JZQ81MW4HMY9B782Y7PWVE8Y=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81 h_01JJKE1ZKEJ4QM2HTT37FERA92=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81%E7%9A%84%E8%B0%83%E6%95%B4%E6%96%B9%E5%BC%8F current-detection-status=%E5%BD%93%E5%89%8D%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81 01JEQVZCNSTXY4V8H2Y1QP224C=%E5%BD%93%E5%89%8D%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81 01JETF4NK2KT4MY2G6WMWGMVKB=new-releases 01JFQPRZ5NGEAFBWB1FS0D6DCT=%E5%A4%87%E6%B3%A8-1 how-this-works=%E4%BD%9C%E7%94%A8%E5%8E%9F%E7%90%86 h_01JEXC0ABSTCEA939DGQ5SDJBJ=%E4%BD%9C%E7%94%A8%E5%8E%9F%E7%90%86 how-to-set-the-tagged-mode-time-period-for-future-packages=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83%E6%9D%BF%E5%9D%97%E7%9A%84%E8%AE%BF%E9%97%AE%E6%96%B9%E5%BC%8F h_01JEXC2HAR2S6BWK28N8W3HHSZ=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83%E6%9D%BF%E5%9D%97%E7%9A%84%E8%AE%BF%E9%97%AE%E6%96%B9%E5%BC%8F new-releases-page=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83%E9%A1%B5%E9%9D%A2 h_01JJKE1ZKE0K1W2VE3KHQ639B1=%E6%9C%80%E6%96%B0%E5%8F%91%E5%B8%83%E9%A1%B5%E9%9D%A2 h_01JJKE1ZKE13D7EC6BMN3JJNGW=%E9%92%88%E5%AF%B9%E6%9C%AA%E5%8F%91%E5%B8%83%E7%9A%84%E6%9B%B4%E6%96%B0%E5%8C%85%E8%AE%BE%E7%BD%AE%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E7%9A%84%E6%97%B6%E9%95%BF 01JF50BVZ75ZSXTJEKAV4HVSTZ=%E5%A4%87%E6%B3%A8-2 how-to-evaluate-and-implement-current-active-packages=%E5%BD%93%E5%89%8D%E5%B7%B2%E7%94%9F%E6%95%88%E6%9B%B4%E6%96%B0%E5%8C%85%E7%9A%84%E8%AF%84%E4%BC%B0%E5%92%8C%E5%90%AF%E7%94%A8 h_01JEXC3DESR10WVV34ED30B7BH=%E5%BD%93%E5%89%8D%E5%B7%B2%E7%94%9F%E6%95%88%E6%9B%B4%E6%96%B0%E5%8C%85%E7%9A%84%E8%AF%84%E4%BC%B0%E5%92%8C%E5%90%AF%E7%94%A8 to-implement-the-current-package-if-in-tagged-status=%E5%90%AF%E7%94%A8%E5%A4%84%E4%BA%8E%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E7%9A%84%E5%B7%B2%E5%8F%91%E5%B8%83%E6%9B%B4%E6%96%B0%E5%8C%85 h_01JF505FK4NP88WYXP8PVQRYDS=%E5%90%AF%E7%94%A8%E5%A4%84%E4%BA%8E%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E7%9A%84%E5%B7%B2%E5%8F%91%E5%B8%83%E6%9B%B4%E6%96%B0%E5%8C%85 01JF50BVZ9QPT5W41P8KQAREKV=%E5%A4%87%E6%B3%A8-3 h_01JQXFMBGXWKXMFFAPHN5V66Q7=app-detection-evaluation h_01JQXPVD4MXPYQQZXNTM2H9BNA=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA-2 how-to-access-app-detection-evaluation=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE%E5%BA%94%E7%94%A8%E6%A3%80%E6%B5%8B%E8%AF%84%E4%BC%B0 h_01JQXG4GJ2DB8HM26K3E1WA3A1=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE%E5%BA%94%E7%94%A8%E6%A3%80%E6%B5%8B%E8%AF%84%E4%BC%B0 app-detection-evaluation-page=%E5%BA%94%E7%94%A8%E6%A3%80%E6%B5%8B%E8%AF%84%E4%BC%B0%E9%A1%B5%E9%9D%A2 h_01JQXG6QDSTAPCJDMQVQMXS86W=%E5%BA%94%E7%94%A8%E6%A3%80%E6%B5%8B%E8%AF%84%E4%BC%B0%E9%A1%B5%E9%9D%A2 how-to-adjust-the-detection-status=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81%E7%9A%84%E8%B0%83%E6%95%B4%E6%96%B9%E5%BC%8F-1 h_01JQXG6QEAM0Y67G504JV2SA5R=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81%E7%9A%84%E8%B0%83%E6%95%B4%E6%96%B9%E5%BC%8F-1 h_01JWAVMSW1K6R4FJ8J9AYYNHQW=reengagement-hijacking-detection how-this-works::a0e9054=%E4%BD%9C%E7%94%A8%E5%8E%9F%E7%90%86-1 h_01JWAVPAVKM9RSXFMZN9CM36ER=%E4%BD%9C%E7%94%A8%E5%8E%9F%E7%90%86-1 how-to-access=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE h_01JWAVPAVK7ZT471AQAFKAS64K=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE reengagement-hijacking-page=%E5%86%8D%E4%BA%92%E5%8A%A8%E5%8A%AB%E6%8C%81%E9%A1%B5%E9%9D%A2 h_01JWAVPAVKKB4JSP41P967EESS=%E5%86%8D%E4%BA%92%E5%8A%A8%E5%8A%AB%E6%8C%81%E9%A1%B5%E9%9D%A2 h_01JZMAX35E1KT04VTKAFB8FAF3=inapp-based-detection how-to-access::db81debe=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE-1 h_01JZMAZET0JXYEDGKE0B797TQ7=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE-1 the-inapp-based-detection-page=%E5%9F%BA%E4%BA%8E%E5%BA%94%E7%94%A8%E7%9A%84%E6%A3%80%E6%B5%8B%E9%A1%B5%E9%9D%A2 h_01JZMB0NET3Y8CFVZ1WP0WDPMJ=%E5%9F%BA%E4%BA%8E%E5%BA%94%E7%94%A8%E7%9A%84%E6%A3%80%E6%B5%8B%E9%A1%B5%E9%9D%A2 advanced-security-module=h_01K0ASM01ADVSECMOD01 h_01K0ASM02ADVSECMOD02=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE-2 h_01K0ASM07ADVSECMOD07=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E9%A1%B5%E9%9D%A2 the-advanced-security-module-page=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E9%A1%B5%E9%9D%A2 h_01K0ASM13ADVSECMOD13=%E5%A4%87%E6%B3%A8-4 faqs=faq 01JEQR86EMZQFNSZ5NWZ08F5YQ=faq 01JETRQMEJHZMHAKHHX5SZ028N=can-i-tag-detection-for-specific-partnersmedia-sources 01JETRQMEKJ27S5GGVR73H6WZB=what-happens-when-the-tagging-period-ends 01JETRQMEMKV8K7EQMS1BJB989=where-can-i-see-tagged-installs 01JETRQMEM6BMEXGYJM6WVE313=can-tagged-detection-be-adjusted-for-appspecific-settings 01JF79M50ZZ7HP0XCW1F4YJH7R=can-i-see-tagged-inapp-events 01JF79M50ZTMM1Y2YW8ARTYVTN=who-can-change-set-up-or-view-fps 01JF79M510HGEVC1WTWXAHSAQH=are-tagged-installs-credited-back-to-the-consumption-plan 01JF79M510B5WW067Q4T4FDVSC=are-tagged-installs-considered-as-fraud 01JF79M5105Z9AH95K6VVANANM=can-i-see-how-many-installs-are-tagged-only-by-the-click-flood-tagging" />
