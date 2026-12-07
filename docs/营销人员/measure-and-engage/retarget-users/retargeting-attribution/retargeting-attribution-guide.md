---
title: 再营销广告归因指南
metadata:
  keywords:
    - Attribution
    - Re-targeting
    - retargeting
    - Advertisers
    - reatribution
    - re-atribution
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2015-09-30T13:18:26Z'
  edited_at: '2026-11-30T12:16:58Z'
  id: 207033786
  locale: zh-cn
  section: Retargeting attribution
  section_id: 6551326229265
  url: https://support.appsflyer.com/hc/zh-cn/articles/207033786
---
> `{1>概要<1}`：再营销广告系列旨在吸引用户打开应用并再次与之互动，或吸引已卸载应用的用户重新安装应用。

<div id="retargeting-fundamentals" />

## 再营销的基本原理

用户点击[再营销归因链接](/docs/retargeting-attribution-guide#retargeting-attribution-links)或<Anchor target="_blank" href="/marketers/zh/docs/create-a-onelink-template">深度链接</Anchor>，与再营销广告互动时，即会触发再营销归因。由此会产生以下其中一种归因事件：

* **再互动：** 如果用户设备上仍装有应用，促使用户打开应用的媒体渠道会获得一次再互动归因。
* **再归因（又称再营销重新安装）**：如果用户设备上已没有该应用（即用户已卸载应用），用户与再营销广告互动后会重新安装并打开应用。如果这一过程发生在<Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window">再归因窗口</Anchor>内，再营销媒体渠道会获得这次再归因。相关阅读：<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model#reinstalls">重新安装。</Anchor>

投放再营销广告前，请先查看以下章节中的再互动规则和示例案例，再按照再营销操作步骤章节的说明配置再营销。为便于理解本文内容，建议您先熟悉 AppsFlyer 的 <Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model">归因模型</Anchor>及相关归因窗口。

<div id="tip" />

> 👍 **提示**
>
> 想进一步了解再营销？请查看这门简短实用的<Anchor target="_blank" href="https://elevate.appsflyer.com/pages/142/remarketing">AppsFlyer 学习门户课程</Anchor>。

<div id="reengagement-rules-and-windows" />

<Accordion title="再互动的归因规则和窗口期">

* 再营销归因规则用于判定某个事件是否属于再营销事件，以及是否应归因到再营销媒体渠道。
* 与获客归因广告系列类似，SRN 再营销产生的再互动通过 API 上报，非 SRN 再营销产生的再互动则通过归因链接上报。
* 这些规则基于用户路径，包含以下两项：
  * [归因窗口期](/docs/retargeting-attribution-guide#归因窗口)：在该窗口期内可以发生再互动。
  * [排除窗口期](/docs/retargeting-attribution-guide#排除窗口期)：在该窗口期内不能发生再互动。
* 如果一次再互动获得归因，再互动窗口期内发生的应用内事件会被<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因。</Anchor>也就是说，这些应用内事件会被同时归因到再营销渠道和最初的UA渠道（若有）。

下图说明了再互动的归因规则，您可以参照此图，判断用户与再营销广告的互动是否会被归因为再互动。

**再互动归因规则**

**参考信息——归因窗口期和排除窗口期**

下表提供了再营销归因相关窗口的参考信息。

<div id="inclusion-windows" />

#### 归因窗口

| 窗口类型 | 描述 |
| --- | --- |
| 浏览型 | 用户从浏览广告到打开应用之间的最长间隔时间。<br /><br />**配置位置：** 归因链接<br /><br />**时长**：<ul><li>默认：1天</li><li>可调范围：1-23小时/1-7天</li></ul> |
| 点击回溯 | 用户从点击广告到打开应用之间的最长间隔时间。<br /><br />**配置位置**：归因链接<br /><br />**时长**：<ul><li>默认：7天</li><li>可调范围：1-23小时/1-30天</li></ul>**SRN相关说明：&lt;0>请确认您使用的 SRN 是否有特定的回溯窗口期规定。** |
| 再互动 | 请注意再互动窗口的以下事项：<ul><li>用户与再营销媒体渠道互动后首次打开应用时，该窗口期开始计时。</li><li>在该窗口期内，应用内事件会得到<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因</Anchor>，即同时归因给再营销媒体渠道和用户获取媒体渠道</li><li>该窗口期的时长由应用设置或具体的 SRN 决定。</li><li>如果用户在再互动窗口期内与另一则再营销广告互动，且该互动未被排除窗口期屏蔽，则当前再互动窗口期立即结束，新的再互动窗口期随即开始。</li><li>在再归因场景下： **归因窗口期** 的时长不受限制 （与安装类似）。但如果发生新的安装或重新安装，或达到数据留存期限，该窗口期就会结束。</li></ul>**设置位置：** 归因链接<ul><li>默认：30天</li><li>可调范围：1-23小时/1-90天/不限</li></ul>**SRN 相关说明**：支持为 SRN 配置窗口期<br /><br />更改窗口期设置后，新设置仅影响之后发生的再互动。不会影响已发生的再互动。 |

<div id="exclusion-windows" />

#### 排除窗口期

| 窗口期类型 | 描述 |
| --- | --- |
| 再互动转化之间的最短时间间隔 | AF 不会在这个排除窗口期内记录再互动。<br /><br />**再互动转化之间的最短时间间隔**<ul><li>该窗口期从再互动发生时开始计时，在该窗口期内发生的应用内事件会同时归因到再营销（主）和获客（次）广告系列。</li><li>这样，您就能衡量再营销广告的投放效果了。</li><li>如果在该窗口期内有另一个广告平台或广告活动带来了一次再互动：<ul><li>【默认】当前的再互动窗口期结束，记录到一次新的再互动，且之后的应用内事件会归因到最近的那一次再互动。</li><li>为避免这种情况，请设置 再互动转化之间的最短时间间隔。设置后，只有达到最短时间间隔，系统才会记录下一次再互动。</li></ul></li><li>如果再互动窗口期短于此设置指定的时长，此设置不会产生影响。例如，如果再互动窗口期为 1 天，而此设置指定的时长为 4 天，则此设置完全不会产生影响。</li><li>这些设置不会影响安装与再互动之间的时间间隔。</li></ul>**设置位置**：应用设置页面<br /><br />**时长**：<ul><li>默认：无</li><li>可调范围：1-23 小时/1-30 天</li></ul> |
| 最短沉睡时长 | 在排除窗口内，不记录再互动和再归因。<br /><br />**配置位置：** 已对接渠道设置页面中的「对接」选项卡。<br /><br />**时长**：<ul><li>默认：无</li><li>0–30 天</li></ul>**SRN 注意事项**：请注意，SRN 通常有自己的沉睡时长规则。如果您的设置与 SRN 的设置不同，可能会导致数据差异。 |
| 再归因 | 再归因窗口期仅对再归因生效，不会影响再互动。<br /><br />用户与再营销广告互动后，如果在再归因窗口内重新安装应用，该用户将归因至相应的再营销媒体渠道。要记录再归因转化，必须打开渠道的<strong>再营销重装归因（再归因）</strong>开关。相关阅读：<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model#reinstalls">重新安装</Anchor><br /><br />**配置位置：** 应用设置 |

<div id="example-flow-implementing-the-rules" />

#### **再营销归因链路示例**

点击和浏览型再互动归因的规则列表：

| 规则 | 规范 |
| --- | --- |
| A | 用户与再营销广告互动，即浏览或点击了一则被定义为再营销广告的广告。必须打开渠道的**再互动归因**开关，以及**应用设置**中的**再互动归因**开关。 |
| B | 该次广告互动发生在点击回溯窗口期或浏览窗口期**内**。 |
| C | 用户的实际沉睡时长超过广告主设定的最短沉睡时长。 |
| D | 在应用内事件的情况下，该事件发生在再互动窗口内。 |
| E | 前后两次再互动之间的时间间隔大于两次再互动之间的最短间隔。 |

</Accordion>

<div id="example-retargeting-scenarios" />

<Accordion title="再营销场景示例">

| **场景 1：在再互动窗口期之前、期间和之后发生的购买**<br /><br />用户链路：<ul><li>与广告平台 Z 的广告互动，安装应用并完成一次购买（A）。</li><li>与广告平台 Y 的再营销广告互动，打开应用并完成一次购买（B）。</li><li>完成一次购买（C）。</li></ul>P/S 列：P 代表主要归因（Primary），S 代表次要归因（Secondary），详见<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">再营销事件双重归因</Anchor> |
| --- |
| **场景 2：再互动归因窗口期内发生多次转化**<br /><br />用户链路：<ul><li>与广告平台 Z 的广告互动，安装应用并完成一次购买（A）。</li><li>与广告平台 Y 的再营销广告互动，打开应用并完成一次购买（B）。</li><li>完成一次购买（C）。</li></ul>P/S 列：P 代表主要归因（Primary），S 代表次要归因（Secondary），详见<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">再营销事件双重归因</Anchor> |

</Accordion>

<div id="retargeting-operations" />

## 再营销设置

<div id="retargeting-settings" />

<Accordion title="再营销设置">

以下所需设置取决于具体场景。

| 转化类型 | SRN | 非 SRN |
| --- | --- | --- |
| 再互动 | <ol><li>在 AppsFlyer 左侧菜单中，依次进入 **设置** > **应用设置**。</li><li>检查**再互动 归因**开关是否处于打开状态。</li><li>针对各 SRN：</li><li>从侧边菜单中选择 **协作** > **活跃对接**，然后选择相关的 SRN。</li><li>打开 **再互动归因** 开关。</li></ol> | <ol><li>在 AppsFlyer 左侧菜单中，依次进入 **设置** > **应用设置**。</li><li>检查 **再互动归因** 开关是否处于打开状态。</li><li>在侧边菜单中，选择**协作** > **活跃对接**，然后选择已对接的渠道。打开**再互动归因**开关。</li><li>非 SRN：在归因链接中添加下文所述的再营销参数</li></ol> |
| 再归因（Re-attribution） | <ol><li>在侧边菜单中，选择**协作** > **活跃对接**，然后选择相应的 SRN。</li><li>打开<strong>再营销重装归因（再归因）</strong>开关。</li></ol> | <ol><li>在侧边菜单中，选择**协作** > **活跃对接**，然后选择已对接的渠道。</li><li>打开<strong>再营销重装归因（再归因）</strong>开关。</li><li>在归因链接中添加下文所述的再营销参数。</li></ol> |

**注意**：这些开关仅显示给支持再营销渠道。

<div id="non-srn-settings" />

#### **非 SRN 设置**

**请按以下方式将广告平台（非 SRN）设置为再营销渠道**：

1. 从侧边菜单中选择 **协作** > **活跃对接**。
2. 选择相关广告平台。
3. 打开 **启用** **再营销设置** 开关。此操作会在归因链接中添加 `is_retargeting=true`，将其转换为再营销 URL。
4. 根据您需要的归因类型，打开**再互动归因**、<strong>再营销重装归因（再归因）</strong>开关，或同时打开两个开关。
5. 请根据需要选择：
   * **使用标准归因链接**进行单平台（分应用）跳转。
   * **使用 OneLink**。
     * 如有需要，输入**深度链接 URL**（请参阅<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink">深度链接</Anchor>指南）。
6. 复制生成的 URL，并将其提供给广告平台，用于再营销广告系列。  
   **注意**：该 URL 无法保存，会在关闭页面后消失。

</Accordion>

<div id="partner-level-retargeting-toggles" />

<Accordion title="渠道级再营销开关">

对于支持再营销的渠道，您可以分别控制每个已对接渠道的再营销归因。 SRN 仅显示其支持的归因类型所对应的开关。

可用开关如下：

* **再营销重装归因（再归因）：** 允许将再归因记入该渠道。此开关不受应用配置影响。
* **再互动归因：** 允许渠道获得再互动归因。必须在**应用配置**中打开 **再互动归因**。

**再互动归因**开关的状态取决于应用层级设置：

| 应用配置 | 渠道开关 | 显示内容 |
| --- | --- | --- |
| 打开 | 打开 | 再互动部分可见且可编辑。 |
| 打开 | 停用 | 该开关可编辑。再互动部分已关闭。 |
| 停用 | 打开 | 再互动部分显示为灰色且为只读状态，并显示为打开，同时附有警告。渠道设置已保存，但在打开应用配置中的相应设置前不会生效。 |
| 停用 | 停用 | 开关已关闭且显示为灰色。再互动部分已隐藏，并附有警告。 |

**注意**：关闭应用配置中的相应设置后，渠道层级设置仍会保留。重新打开应用配置中的相应设置后，渠道层级设置会再次生效。<strong>再营销再安装归因（再归因）</strong>开关始终不会呈灰色。

</Accordion>

<div id="retargeting-dashboard" />

<Accordion title="再营销数据面板">

数据总览面板包含再营销指标以及用户获取指标。这些指标基于 LTV，反映与再营销广告活动互动的用户。

**请按以下方式查看再营销数据**：

1. 从侧边菜单中选择 **分析** > **数据总览**。
2. 点击 **视图类型**，然后选择 **再营销**。  
   面板会显示再营销数据。  
   **请注意**：您也可以在统一视图中查看再营销数据。请参阅数据面板视图类型。

</Accordion>

<div id="retargeting-attribution-links" />

<Accordion title="再营销归因链接">

* 再营销链接类似于常规的用户获取链接。
* 创建再营销链接后可将其用于：
  * 支持再营销的非 SRN。
  * 自有媒体，使用 <Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">链接管理</Anchor> 页面。

对于已对接的渠道，只有在对接设置中开启对应开关后，AppsFlyer 才会将再营销链接归因为再互动或再归因。

再营销归因链接参数

| 参数 | 说明 | 必填 |
| --- | --- | --- |
| `is_retargeting` | 设为：`is_retargeting=true` | 是 |
| 广告 ID | 请尽可能发送 IDFA、OAID、IDFV 等广告 ID。<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model#probabilistic-modeling">详情请见 iOS 应用的概率模型归因局限性。</Anchor> | 否 |
| 再营销点击回溯窗口 | <ul><li>再营销<Anchor target="_blank" href="/marketers/zh/docs/set-up-lookback-windows">点击回溯窗口</Anchor>与用户获取广告系列的点击回溯窗口原理相同。</li><li>这个窗口期从用户点击广告开始计算，在窗口期内发生的转化才会被归因到该点击。</li><li>回溯窗口是通过 `&af_click_lookback` 参数设置的。</li><li>默认为 7 天。</li></ul>**<span id="01ECF12NKTFH6Q2NH4B1WKSYF9"></span>示例**<br />如需将点击回溯窗口期设置为 14 天，请在再营销广告的归因链接中加入以下参数：`&af_click_lookback=14d` | No |
| 再营销浏览回溯窗口 | <ul><li>再营销的<Anchor target="_blank" href="/marketers/zh/docs/set-up-lookback-windows">浏览回溯窗口</Anchor>与用户获取广告系列的浏览回溯窗口原理相同。</li><li>这个窗口期从用户浏览广告开始计算，在窗口期内发生的转化才会被归因到该次浏览。</li><li>默认为 1 天。</li><li>使用以下参数设置回溯窗口</li></ul>`af_viewthrough_lookback={time}`<br /><br /><br /><br />**<span id="01ECF12NKTE8W4K72VATN9RM2X"></span>示例**<br />如需将浏览型回溯窗口设置为 5 小时，请在再营销广告的归因链接中添加以下参数：`&af_viewthrough_lookback=5h` | No |
| 再互动窗口 | <ul><li>**再互动窗口**可在归因链接界面中设置。这会在归因链接中设置 **af\_reengagement\_window** 参数。您也可以手动添加该参数。</li><li>默认为 30 天。</li><li>可用的再互动窗口期范围如下：</li><li>若以小时为单位：1-23小时</li><li>若以天为单位：1-90天</li><li>不限：窗口期一直延续到用户卸载应用或再次与应用互动为止，对应的参数为 af\_reengagement\_window=lifetime</li></ul>例如，**af\_reengagement\_window=60d** 表示再互动发生后 60 天内上报的事件会被归因到再营销媒体渠道。 | No |

<div id="retargeting-view-through-lookback-period" />

#### 再营销浏览回溯窗口

```http
https://app.appsflyer.com/id123456789?pid=remerge_int&af_dp=mydeeplink%3A%2F%2F&
clickid={clickid}&af_siteid={publisher}&idfa={device_id_raw}&sha1_idfa={device_id}
&af_sub1={creative_name}&is_retargeting=true&af_reengagement_window=60d
```

</Accordion>

<div id="retargeting-reports-and-raw-data" />

<Accordion title="再营销报告及原始数据">

* 与获客<Anchor target="_blank" href="/marketers/zh/docs/aggregated-and-analytics-reporting-overview">汇总</Anchor>报告和<Anchor target="_blank" href="/marketers/zh/docs/raw-data-reporting-overview">原始数据</Anchor>报告类似，再营销报告也可通过报告工具获取。
* 再营销应用内事件和应用打开均会被<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因</Anchor>。

**再营销转化报告**

* 再营销转化报告中包含再互动和再归因的原始数据。
* 部分字段在再营销报告和获客报告中的含义不同。

再营销场景中的原始数据解读

| 表头 | **描述** |
| --- | --- |
| Event name（事件名称） | <ul><li>该字段中的值取决于报告类型。</li><li>应用内事件报告：应用内事件的名称。</li><li>再营销转化报告：再互动或再归因。**注意**！该字段在 Data Locker 中可能出现的值及其含义如下：<ul><li>install 是指再归因</li><li>retargeting 是指再互动</li></ul></li></ul> |
| 归因到的触点类型 | 交互类型：<ul><li>点击</li><li>曝光</li></ul> |
| 归因到的触点时间 | 用户与再营销广告互动的时间 |
| 安装时间 | 再互动或再归因后，用户首次打开应用的时间。 |
| 事件时间 | 事件发生的时间 |
| AppsFlyer ID | <ul><li>再归因：生成新的 AppsFlyer ID</li><li>再互动：保持不变</li></ul> |
| 是否为再营销 | 对于再营销转化和事件，该字段的值为 TRUE |
| 是否为主归因 | 对于再营销转化和事件，该字段的值为 TRUE |
| 再营销转化类型 | <ul><li>用户唤醒</li><li>再归因</li></ul> |
| Conversion type 转化类型 | 指转化类型，可能出现的值为：<ul><li>安装</li><li>重新安装（1）</li><li>用户唤醒</li><li>未知（2）</li></ul>（1）如果 conversion\_type= reinstall 且 campaign\_type=retargeting，则等同于 retargeting\_conversion\_type=re-attribution<br /><br />（2）未归因到任何媒体渠道的应用内事件或应用打开。 |
| 广告系列类型 | 指流量来源，可能出现的值为：<ul><li>获客</li><li>自然流量相关数据</li><li>再营销</li><li>未知</li></ul> |
| 归因回溯 | 再营销点击回溯窗口期 |
| 原始 URL | 包含以下任意一项：<ul><li>再营销链接</li><li>深度链接数据</li><li>若对应渠道为 SRN，则该列为空</li></ul> |
| 助攻字段 | 不适用于再互动 |

</Accordion>

<div id="additional-information" />

## 更多信息

<div id="app-requirements" />

<Accordion title="应用要求">

如需为某个应用投放再营销广告，该应用必须符合以下要求。

* iOS
  * 除了标准的 AppsFlyer SDK 对接以外，您还必须在应用的委托类（delegate） 中额外添加代码，详见<Anchor target="_blank" href="/marketers/zh/docs/basic-sdk-integration-guide#onelink深度链接">SDK 对接指南</Anchor>（归因链接部分）。
  * 对于在 iOS 9 中运行的应用，还必须添加 Universal Link App Open 代码。 <Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#general-settings">iOS 9 中的 Universal links</Anchor>。
* Android：
  * 如需使用深度链接打开应用中的某个具体页面（非主页），请参考<Anchor target="_blank" href="/marketers/zh/docs/basic-sdk-integration-guide#deep-linking">SDK 对接指南</Anchor>（归因链接部分）的说明。

</Accordion>

<div id="retargeting-limitations" />

<Accordion title="再营销局限性">

* 自 2021 年 2 月 17 日起，再营销支持概率建模。
* 您可以在统一视图中的概览和群组数据面板及报告中查看再营销广告系列的成本数据。

</Accordion>

<div id="faq" />

<Accordion title="常见问题">

| **哪些点击属于再营销点击？**<ul><li>看到再营销广告的用户点击 AppsFlyer 归因链接时，就形成了再营销点击。</li><li>来自 SRN 或 <Anchor target="_blank" href="/marketers/zh/docs/measuring-push-notification-re-engagement-campaigns">推送消息</Anchor>的点击不计入此项指标。</li><li>部分点击会带来新增安装，这些安装会被归因为用户获取。非用户，或已超过<Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window">再归因窗口</Anchor>的历史用户与再营销链接互动并安装应用时，就会出现这种情况。</li><li>如果再营销点击通过 Universal Links 或 Android App Links 带来一次应用打开，但由于非活跃窗口等原因未计入再互动，则此次点击不会被衡量。</li></ul> |
| --- |
| **归因触点时间在什么情况下与安装时间相同？**<ul><li>通过 Universal Links 或 Android app links 实现深度链接时，用户会直接进入应用，无需先经过 AppsFlyer。</li><li>当应用启动且 SDK 报告新的再互动时，AppsFlyer 会使用与启动时间相同的时间戳重现点击数据。因此，再互动时间与应用启动时间相同。</li></ul> |
| **为什么再互动开关显示为灰色？**<br /><br />**再互动归因**在**应用设置**中已关闭。<ul><li>广告主：在侧边栏中依次选择**设置** > **应用设置**，开启**再互动归因**。</li><li>代理：此设置由应用所有者管理。</li></ul> |
| **为什么再互动开关显示为已开启，但未生效？**<br /><br />渠道级开关已开启，但**再互动归因**在**应用设置**中已关闭。只有开启相应的应用设置，渠道开关才会生效。 |
| **为什么我看不到某个渠道的开关？**<br /><br />只有支持再营销的渠道才会显示这些开关。 |

</Accordion>

<div id="see-also" />

> 📄 **另请参阅**
>
> * AppsFlyer 归因模型
> * 受众共享 Audiences 功能指南

<div data-zendesk-anchors="retargeting-fundamentals=%E5%86%8D%E8%90%A5%E9%94%80%E7%9A%84%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86 h_01HCFJHC85VK0A05X5F69E2WKT=%E5%86%8D%E8%90%A5%E9%94%80%E7%9A%84%E5%9F%BA%E6%9C%AC%E5%8E%9F%E7%90%86 h_01HCFJHC851PV0VR42H07VQAXF=%E6%8F%90%E7%A4%BA h_01HCFJHC85EW8MBQ8MBXBVPF03=reengagement-rules-and-windows inclusion-windows=%E5%BD%92%E5%9B%A0%E7%AA%97%E5%8F%A3 h_01HCFJHC85FRFJ531Y08DW03Y2=%E5%BD%92%E5%9B%A0%E7%AA%97%E5%8F%A3 exclusion-windows=%E6%8E%92%E9%99%A4%E7%AA%97%E5%8F%A3%E6%9C%9F h_01HCFJHC85ECS3PJV80D943TVY=%E6%8E%92%E9%99%A4%E7%AA%97%E5%8F%A3%E6%9C%9F example-flow-implementing-the-rules=%E5%86%8D%E8%90%A5%E9%94%80%E5%BD%92%E5%9B%A0%E9%93%BE%E8%B7%AF%E7%A4%BA%E4%BE%8B h_01HCFJHC8529NW0ABMQ0RB3E8R=%E5%86%8D%E8%90%A5%E9%94%80%E5%BD%92%E5%9B%A0%E9%93%BE%E8%B7%AF%E7%A4%BA%E4%BE%8B h_01HCFJHC85E1SWGYN0BH603BV9=example-retargeting-scenarios retargeting-operations=%E5%86%8D%E8%90%A5%E9%94%80%E8%AE%BE%E7%BD%AE h_01HCFJHC863XPHNWRHJ60JPSRF=%E5%86%8D%E8%90%A5%E9%94%80%E8%AE%BE%E7%BD%AE h_01HCFJHC86XNCT5AQP48R9ZDC4=retargeting-settings nonsrn-settings=%E9%9D%9E-srn-%E8%AE%BE%E7%BD%AE h_01HCFJHC865V36R3H58D5PWXYY=%E9%9D%9E-srn-%E8%AE%BE%E7%BD%AE h_01M706PH4TMCR8MWC8XTFG79WK=partner-level-retargeting-toggles h_01HCFJHC860BS9YJM99G437G24=retargeting-dashboard h_01HCFJHC860Y5HZN66DRNN2Q89=retargeting-attribution-links retargeting-viewthrough-lookback-period=%E5%86%8D%E8%90%A5%E9%94%80%E6%B5%8F%E8%A7%88%E5%9B%9E%E6%BA%AF%E7%AA%97%E5%8F%A3 h_01HCFJHC863CSP03AYBXFSNC37=%E5%86%8D%E8%90%A5%E9%94%80%E6%B5%8F%E8%A7%88%E5%9B%9E%E6%BA%AF%E7%AA%97%E5%8F%A3 h_01HCFJHC86MNFRGYMN776FYHJV=retargeting-reports-and-raw-data additional-information=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HCFJHC86RKKPPMBYEZV4Q3X9=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HCFJHC862E6C46Q7645VJ6CZ=app-requirements h_01HCFJHC86SMKZ1HT5KHQNQS1N=retargeting-limitations h_01HCFJHC86BVSVRNAGJEKZFCJP=faq h_01HE7TPR7928SF2W8ZJS55Y5BG=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
