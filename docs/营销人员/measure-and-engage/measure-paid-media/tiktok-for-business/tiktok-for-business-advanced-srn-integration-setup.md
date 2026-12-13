---
title: TikTok for Business 高级 SRN 对接设置
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2022-06-09T16:49:57Z'
  edited_at: '2026-11-22T11:40:23Z'
  id: 6722785184913
  locale: zh-cn
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/zh-cn/articles/6722785184913
---
> **At a glance:** TikTok for Business（tiktokglobal\_int）是一款高级自报告广告平台（SRN），可让应用所有者借助 AppsFlyer 衡量基于点击和基于浏览的移动端归因。这些流量包括 TikTok 应用和非移动端带来的应用激活。

> 📘 **Note**
>
> 2023 年 1 月 30 日，新增了 TikTok for Business（高级 SRN）对接 `tiktokglobal_int`。 [Legacy] TikTok for Business 对接 `bytedanceglobal_int` 已逐步淘汰，并于 2024 年 3 月 20 日正式停用。 TikTok 负责处理过渡事宜，并会在您可以删除旧对接时通知您。为了避免出现数据丢失问题，请确保新对接和历史对接在过渡期间都处于启用状态。请参阅<Anchor target="_blank" href="/marketers/zh/docs/bulletin-tiktok-for-business-advanced-srn">公告</Anchor>，了解更多。
>
> AppsFlyer 支持为[非应用广告系列](#web-to-app衡量非应用广告系列的应用内活动)衡量应用内活动。

<Image align="center" alt="TTFB_logo__4C_stacked_black_1.png" src="https://files.readme.io/f876dca1810a33266ad93de7822354d3a9aeb41a1e064a1f85f7120f713e699d-23689976309905.png" width="218px" />

<div id="overview" />

## 概览

高级 SRN 对接意味着所有包含广告 ID 的流量都会按照常规 SRN 流量进行归因和报告。如果无法获取广告 ID，AppsFlyer 会遵循隐私限制，根据 TikTok 点击和曝光衡量归因。

<div id="set-up-tiktok-for-business" />

## 设置 TikTok for Business

**前提条件：** 在设置该对接之前，请先<Anchor target="_blank" href="/marketers/zh/docs/partner-integrations#联系相关渠道">联系渠道</Anchor>并开通账户。

**请按以下方式启用或修改该对接：**

1. **启用方法：** 在 AppsFlyer 中，从侧边菜单选择**Collaborate** > **Partner Marketplace**。  
   **编辑方法：** 在 AppsFlyer 侧边菜单中，选择**协作** > **活跃对接**。
2. 搜索**TikTok for Business**并选中它。
3. 点击**Set up integration**。您将被引导至对接设置页面。
4. 在**Integration**选项卡中，选择要对接的应用，并开启**Activate partner**。  
   **注意：** 只要您仍与该渠道合作，就必须保持此开关处于开启状态（<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">已激活</Anchor>）。
5. 请按照下文说明，在各个选项卡中完成相关的对接配置。

配置窗口包含以下选项卡：Integration、Attribution link、Cost、Ad revenue 和 Permissions。 TikTok for Business 不提供**归因链接**选项卡；其余选项卡为可选项。

> 📘 **Note**
>
> 部分设置区分 iOS 和安卓设备。
>
> 设置广告系列时，广告系列名称不得以空格开头或结尾，否则可能导致面板和报告中出现数据差异。了解更多：<Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=9535">如何在 TikTok 上设置广告系列</Anchor>。
>
> 来自<Anchor target="_blank" href="https://www.tiktok.com/business/en/blog/introducing-tiktok-search-ads-toggle">TikTok Search Ads Toggle</Anchor>的广告均包含在所有 TikTok 归因中。 AppsFlyer 不接收有关具体搜索词或关键词的数据。

<Accordion title="对接选项卡">

**对接**选项卡包含多个板块，下文将逐一说明。

<div id="activate-partner" />

#### 激活渠道

要配置对接，您首先需要打开**激活渠道**开关。如需详细了解<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation#渠道对接的启用方式">启用和停用渠道</Anchor>，请参阅 integrations。

<div id="advanced-data-sharing" />

#### 高级数据共享

仅适用于 iOS 应用：使用**Advanced Data Sharing**（ADS）来控制 AppsFlyer 与 TikTok 共享激活、重装激活和回传数据的方式。通过回传和<Anchor target="_blank" href="/marketers/zh/docs/about-raw-data-identifier-restrictions">报告</Anchor>与渠道共享数据时，您对这些共享数据的控制范围取决于「高级数据共享（适用于 iOS 14.5 及更高版本）」开关的状态：

| 高级数据共享：开启 | 高级数据共享：关闭 |
| --- | --- |
| AppsFlyer 与 TikTok 共享所有安装和重装激活数据。 | AppsFlyer 仅共享已选择加入的用户的安装和重装激活数据。 |
| 根据您指定的配置发送回传：<ul><li>**所有媒体渠道，包括自然流量**</li><li>**仅该渠道**</li></ul> | 回传将按以下模板发送：<ul><li>**已选择加入的用户：** 回传按常规模板发送。</li><li>**已选择退出的用户：** 回传按<Anchor target="_blank" href="/partners/zh/docs/advanced-privacy-guide-postback-macros-for-ad-networks">高级隐私模板</Anchor>发送。</li></ul> |

> 📘 **Note**
>
> 启用该对接（`tiktokglobal_int`）时，**Advanced Data Sharing**开关默认处于关闭状态。

<div id="advanced-matching-data-sharing" />

#### 高级匹配数据共享 (Advanced Matching data sharing)

开启**Advanced Matching data sharing**后，如果发送给 AppsFlyer 的事件信息中包含哈希处理后的电子邮箱、电话号码、名字和姓氏等 Advanced Matching 字段，这些字段会与 TikTok 共享。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">高级匹配数据共享</Anchor>。

<div id="general-settings" />

#### 常规设置

**TikTok App ID**

该代码由 TikTok Ads Manager 生成，用于供 TikTok 确认广告主对其应用的所有权。虽然不是必填项，但建议您为每个应用输入应用 ID。这有助于您更好地掌握您在 TikTok for Business 中的数据并解锁其他产品。

**应用 ID 的添加方式：**

1. 【可选】输入您的 <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001060">TikTok 应用 ID</Anchor>，您可在 TikTok Ads 数据面板中查看该 ID。
2. 【可选】如需添加多个应用 ID：
   1. 输入第一个应用 ID 后，按 Enter 键。
   2. 输入下一个 TikTok App ID。

> 📘 **Note**
>
> 配置 TikTok App ID 不会影响您在 AppsFlyer 中的数据。
>
> 迁移到新对接（`tiktokglobal_int`）时，该字段会自动填充历史对接（`bytedanceglobal_int`）中的相应值。
>
> <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001070">详细了解 iOS 14 的 TikTok App ID 要求</Anchor>。

<div id="default-postbacks" />

#### 默认回传

配置应用**激活**回传的发送方式。对于**Rejected installs**和**Re-engagements**，回传只会发送给 TikTok for Business。

* **This partner only**【默认】：仅当事件归因到该渠道时才发送回传，即执行该事件的用户来自该渠道。
* **All media sources including organic**：发送归因到任意渠道的事件回传，以及自然量事件回传，即执行该事件的用户可能来自任意媒体渠道。为获得更好的优化效果，TikTok for Business 建议将选项改为**所有媒体渠道，包括自然流量**。

<div id="share-organicnon-organic-indication" />

> 📘 **Note**
>
> 仅适用于 iOS 应用：您对通过回传和<Anchor target="_blank" href="/marketers/zh/docs/about-raw-data-identifier-restrictions">报告</Anchor>与渠道共享的数据的控制权，取决于<strong>Advanced Data Sharing 开关（iOS 14.5 及更高版本）</strong>的状态。
>
> 从历史对接（`bytedanceglobal_int`）迁移并启用新对接（`tiktokglobal_int`）时，无论迁移前的状态如何，回传激活的默认选中状态均为"**This partner only**"。

<div id="install-attribution" />

#### 激活归因

设置不同的归因窗口，以归因浏览、点击或与您的广告产生互动的用户带来的新激活（首次启动）。请注意，仅在相关回溯窗口内发生的激活才会被归因到 TikTok for Business。

1. 将**点击型激活回溯窗口**设置为 1-23 小时或 1-30 天。**注意：** TikTok for Business 建议将 Install click-through lookback window 设置为 7 天，以便与其保持一致。

> 📘 **Note**
>
> 设置点击型回溯窗口的同时，也会决定互动浏览和互动点击的回溯窗口。

1. 【可选】开启**Install view-through attribution**并设置回溯窗口：
   * **浏览型激活回溯窗口**可设置为 1-24 小时。**注意：** TikTok for Business 建议将 Install view-through lookback window 设置为 1 天，以便与其保持一致。

> 📘 **Note**
>
> TikTok for Business 正在实施高级数据隐私措施，以保护其服务的用户。从 2021 年 10 月 23 日起，TikTok for Business 开始限制设备层级的浏览型归因数据对广告主的可见性。这会影响原始数据报告、Push API 消息、Pull API 报告、数据导出页面和 Data Locker 等用户级别的数据传输工具，其中填充的数据仅限以下字段：
>
> * Media source（媒体渠道，显示为“bytedanceglobal\_int”）
> * 流量入口（Channel）
> * Attributed touch type（广告互动类型，显示为“impression”）
> * Attributed touch time（仅报告日期，格式为 "dd/mm/yyyy"）
> * 该广告活动在报告中显示为「受限」。该数据无法通过 GCD 获取。汇总数据报告仍会显示浏览型转化。
>
> 从历史对接（`bytedanceglobal_int`）迁移并启用新对接（`tiktokglobal_int`）时，无论迁移前的状态如何，回溯窗口设置（点击型和浏览型）都会设为**默认值**。您后续可以更新这些设置。

<div id="reinstall-attribution" />

#### 重装激活归因

通过重装激活归因，您可以衡量在再归因窗口内重装激活应用的用户，并将其归因于符合条件的 TikTok 点击和曝光。

开启后，重装激活会在 TikTok 广告系列中被计为新转化，并按照您现有的激活归因设置进行报告。如需了解有关重装激活的更多信息，请参阅<Anchor target="_blank" href="/marketers/zh/docs/measure-reinstalls">衡量重装激活</Anchor>。

* 对于新对接，**重装激活归因**开关默认开启。

> 📘 **Note**
>
> 无需为重装激活单独设置回溯窗口。重装激活归因使用的点击型和浏览型状态及回溯窗口，与您的激活归因设置相同。
>
> 开启后，符合条件的重装激活回传会发送给 TikTok。

<div id="re-engagement-attribution" />

#### 再次互动归因

设置不同的归因窗口，以归因浏览、点击或与您的广告产生互动的现有用户带来的再互动。请注意，仅在相关回溯窗口内发生的再互动才会被归因到 TikTok for Business。

1. 将**再互动点击型回溯窗口**设置为 1-23 小时或 1-30 天。**注意：** TikTok for Business 建议将 Re-engagement click-through lookback window 设置为 7 天，以便与其保持一致。

> 📘 **Note**
>
> 设置再互动点击型回溯窗口的同时，也会决定再互动场景下互动浏览和互动点击的回溯窗口。

1. 【可选】开启**Re-engagement view-through attribution**并设置回溯窗口：
   * **再互动浏览型回溯窗口**可设置为 1-24 小时。**注意：** TikTok for Business 建议将 Re-engagement view-through lookback window 设置为 1 天，以便与其保持一致。
2. 将**再互动窗口**设置为 1-23 小时、1-90 天或**整个生命周期**。

> ❗️ **Warning**
>
> 从旧版对接（`bytedanceglobal_int`）迁移并启用新版对接（`tiktokglobal_int`）后，无论迁移前的状态如何，**再互动**开关默认关闭。如果您的历史对接中有<Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide">再营销广告系列</Anchor>，请务必在新对接中将其开启，以确保连续性。

进一步了解再互动的<Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide#reengagement-rules-and-windows">规则和窗口期</Anchor>。

<div id="ignore-active-users-for-retargeting" />

#### 再营销广告中忽略活跃用户

设置一个时间窗口，以<Anchor target="_blank" href="/marketers/zh/docs/set-retargeting-inactivity-window#不活跃时长">忽略启动过您应用的用户</Anchor>的再互动和再归因。这意味着，这些用户在窗口期内的行为不会被记录到 AppsFlyer 中。

> 📘 **Note**
>
> 对于在设定时间段内处于**沉睡**状态的用户，其再互动和再归因转化**会被记录**。

1. 开启**再营销时忽略活跃用户**。
2. 设置不活跃窗口。

<div id="in-app-event-postbacks" />

#### 应用内事件回传

将回传中的应用内事件映射到 TikTok for Business 平台中的对应事件：

1. 打开**应用内事件回传**开关。
2. 点击**Add event**，将 SDK 或服务器对服务器事件添加到列表中。下表列出了需要配置的字段：

| 参数名称 | 描述 |
| --- | --- |
| **AppsFlyer 事件** | AppsFlyer 收到的事件名称，来自您应用中集成的 SDK，或来自服务器对服务器事件。<br />**提示**：找不到您需要的事件？<ul><li>请确保以非自然方式激活应用，并完成该事件，然后再次检查该事件是否在列表中。</li><li>在**AppsFlyer 事件**中输入该事件，然后点击**创建自定义事件**。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#自定义事件">自定义事件映射</Anchor>。</li></ul> |
| **渠道映射事件** | 每个事件在渠道侧定义的唯一名称或 ID。映射配置包括以下几种：<ul><li>**下拉框：** 选择最合适的 TikTok 预定义事件。</li><li>**As is**：如果您在下拉菜单中选择**Custom**，AppsFlyer 会按原样发送事件，而不会将其映射到 TikTok 的任何预定义事件。请注意，TikTok 仅将自定义事件用于报告，不用于优化，因此 TikTok 不建议采用此配置。如需了解有关 TikTok 标准事件和自定义事件的更多信息，请参阅<Anchor target="_blank" href="https://ads.tiktok.com/help/article/standard-events-parameters">TikTok 文档</Anchor>。</li></ul> |
| **事件来源** | 选择事件回传的范围：<ul><li>**This partner only**【默认】：仅当该事件归因到该渠道时才发送回传。</li><li>**All media sources including organic**：发送归因到任意渠道的事件回传，以及自然量事件回传。 TikTok for Business 建议广告主选择**所有媒体渠道，包括自然流量**，以便更有效地进行优化。</li></ul> |
| **包括** | <ul><li>**不发送值与收入**（默认）：仅发送事件本身，不发送任何事件值。</li><li>**Values & no revenue**：发送除收入值以外的所有参数。</li><li>**Values & revenue**：发送事件的所有参数，包括收入值（如果事件中存在该值）。 TikTok for Business 建议选择**Values & revenue**以获得更好的优化效果。</li></ul> |

3. 【可选】点击**Add condition**<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />图标，为事件<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#带条件的应用内事件回传">设置条件</Anchor>。
4. 点击**保存对接**。
5. 【可选】保存对接后，在仍停留于配置页面的情况下，您可以将更多应用与该渠道对接：
   1. 在左上角的渠道名称下方，点击应用名称以打开应用列表。
   2. 在下拉菜单中选择一个其他应用。
   3. 为选定应用完成对接流程。

> 📘 **Note**
>
> 仅适用于 iOS 应用：您对通过回传和<Anchor target="_blank" href="/marketers/zh/docs/about-raw-data-identifier-restrictions">报告</Anchor>与渠道共享的数据的控制权，取决于**Advanced Data Sharing（iOS 14.5 及更高版本）**[开关](#高级数据共享)的状态。
>
> 迁移到新对接（`tiktokglobal_int`）时，在历史对接（`bytedanceglobal_int`）中配置的所有回传事件都会自动按相同配置填充。
>
> * 如果某个事件映射到了【历史】TikTok for Business 的**Pay**事件，迁移到新对接时，该事件会自动重命名为 Purchase。

</Accordion>

<Accordion title="归因链接选项卡">

归因链接对<Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns">SRN</Anchor>或高级 SRN 均不适用。

SRN 在其自身平台上执行归因。高级 SRN 的归因是通过将其互动数据与 AppsFlyer 的数据相结合，并使用您在[Integration 选项卡](#integration-tab)中设置的归因设置来实现的。

</Accordion>

<Accordion title="成本选项卡（用于成本、点击和展示数据）">

该对接可针对成本、点击和展示提供广告系列、广告组、广告和国家/地区维度的汇总数据。如需了解所支持维度、指标和功能的完整详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">广告平台成本对接表</Anchor>。

**注意：** 对接中包含点击和展示数据。但**成本数据需要** <Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview?query=xpend">**ROI360**</Anchor> **订阅**。

**如需启用与 TikTok for Business 之间成本、点击和展示数据的 API 连接：**

1. 前往**成本**选项卡，打开**获取成本数据**开关。
2. 点击**登录 TikTok Ads**。
3. 在打开的 TikTok 窗口中，登录您的 TikTok 账户并确认所需权限。
4. TikTok 界面中显示操作成功的消息后，即可关闭该窗口。您的 TikTok 账户详情现在会显示在**Connected accounts**下方。
5. 在**Advertiser account IDs** > **Advertiser ID**中：输入 TikTok 广告主账户 ID，然后点击**Add**。

> 📘 **Note**
>
> 要从 TikTok 商业账户获取**广告主 ID**，请前往**用户** > **成员**，在广告主账户下查看该 ID。
>
> 请确保您添加的**广告主 ID**与第 2 步中连接的**TikTok 账户**关联，因为系统将从该账户收集数据。
>
> 至少连接一个**Advertiser ID**。最多可以添加 30 个。

1. 点击**保存成本**。

<div id="for-roi360-subscribers" />

#### ROI360 客户的专享配置

* 如果广告主或代理商在历史对接（`bytedanceglobal_int`）和当前对接（`tiktokglobal_int`）中都启用了成本 API，可能会看到重复的成本数据。如需避免此问题，请前往 `bytedanceglobal_int` 对接 > **成本** 选项卡，然后关闭开关。但启用新的成本对接时，新对接会自动收集过渡日前 5 天的成本数据。也就是说，新对接会重复显示这 5 天的成本数据。例如，如果旧的成本对接在 1 月 15 日停用，且新的成本对接在同一天启用，那么即使新的成本对接仅在 January 15 启用，新的成本对接中仍会在 January 10th 到 14th 期间出现重复的成本数据。
* 如需了解所支持维度、指标和功能的完整详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">广告平台成本对接表</Anchor>。
* <Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-状态">查看您的成本 API 状态</Anchor>，以及 AppsFlyer 上次成功拉取匹配成本数据的时间，您可以在成本（和广告收入）对接状态面板或各广告平台面板中查看。
* 进一步了解<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">Cost API 的启用方式</Anchor>。

</Accordion>

<Accordion title="广告收入选项卡">

如需将广告收入数据发送给 TikTok 以用于用户获取（UA）优化，您可以配置<Anchor target="_blank" href="/marketers/zh/docs/share-ad-revenue-data-with-partners">广告收入回传或 UA 信号</Anchor>。

要从 Pangle 获取广告收入数据，请使用 Pangle（广告收入）渠道集成。

</Accordion>

<Accordion title="权限选项卡">

您可以在这个板块中选择需要向 TikTok for Business 开放的数据权限，以便其提供各种功能。

请注意，即使该对接已被<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">停用</Anchor>，只要**TikTok for Business permissions**开关仍处于开启状态，相应权限依然会被授予。

了解更多关于<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#permissions-tab">授予权限</Anchor>的信息。

</Accordion>

<div id="deep-linking-with-tiktok-for-business" />

## 在 TikTok for Business 中使用深度链接

创建广告系列、广告组和广告时，<Anchor target="_blank" href="https://ads.tiktok.com/help/article/understanding-deeplinks-and-deferred-deeplinks?lang=en">TikTok 在广告层级为多种广告系列目标提供深度链接和延迟深度链接支持</Anchor>。您可以创建深度链接将用户引导到应用内的具体页面，这样您就能根据用户与 TikTok 广告的交互方式，有针对性地向其展示定制化内容。

<div id="access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking" />

### 通过 AppsFlyer 的 GCD API 获取 TikTok 转化数据以用于深度链接

AppsFlyer 针对延迟深度链接提供多种解决方案：

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#implement-unified-deep-linking-udl">**UDL（Unified deep linking）**</Anchor>：当广告设置了深度链接时，TikTok 点击数据会包含一个<Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#deep_link_value">deep\_link\_value</Anchor> 字段，并受 UDL 解决方案支持。
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#recommended-implement-extended-deferred-deep-linking">**GCD（Get Conversions Data）API**</Anchor>：这是在 SDK 层级实时获取 TikTok 用户转化数据的推荐方式。 GCD API 返回的数据中包含 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_dp">`af_dp`</Anchor> 参数，该参数即为实际的深度链接目标（即用户在 App 内的跳转位置）。
* <strong>借助转化数据参数，</strong>您可以使用 Campaign name、Adset name 或 TikTok 激活归因数据中返回的任何其他字段，创建自定义逻辑来引导用户访问您的内容。

<div id="web-to-app-measure-app-activity-for-non-app-campaigns" />

## Web to App：衡量非应用广告系列的应用内活动

AppsFlyer 与 TikTok 的对接，能够为归因到 TikTok for Business 的非应用广告系列，全面衡量激活、再互动和应用内事件等应用内活动。

例如，即使广告落地页是网页，也可以衡量应用激活，从而实现对 Web-to-App（W2A）用户路径的衡量。

按照以下步骤在 TikTok Ads Manager 中操作，您可以有效衡量 TikTok 非应用广告系列带来的应用活动，并深入了解用户行为。您还可以参阅<Anchor target="_blank" href="https://ads.tiktok.com/help/article/how-to-measure-app-activity-for-non-app-promotion-campaigns?lang=en">TikTok 文档</Anchor>。

1. 前往 TikTok 广告系列页面，选择**Edit ad**。
2. 在**追踪** > **应用事件**下，选择您的应用。
3. Click **Save**. A success message appears at the top.
4. 对广告系列中所有相关广告重复上述步骤。

<div id="set-up-tiktok-for-business-for-agencies" />

## 为代理商设置 TikTok for Business

代理广告主开展业务的代理商，可以开启 TikTok for Business 对接，并开始为其广告系列获取归因。但是代理商在使用该对接时有一定的局限性。

<div id="agency-limitations" />

### 代理限制

代理使用此对接时，适用以下限制：

| 特性 | 描述 |
| --- | --- |
| 访问权限由广告主决定 | 代理只有在与他们合作的广告主一边激活 TikTok 商业版对接后，才能访问该对接。 |
| 仅可查看归因参数 | 自 2024 年 1 月 1 日起，代理商对接页面上显示的归因参数会以**view-only**模式继承自广告主的对接。也就是说，代理可以查看广告主如何配置归因回溯窗口，但无法自行配置。 |
| 无法控制高级数据共享 | 即使获得授权，代理也无法开启高级数据共享设置。此设置仅限广告主使用。 |
| 应用内事件回传配置 | 获得广告主的<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#configure-inapp-event-postbacks::8743ba60">许可</Anchor>后，代理商可以配置应用内事件回传。 |
| 建议统一映射配置 | 映射应用内事件回传时，建议您确保您的代理和贵司营销人员所做的映射配置完全一致。 |

**代理的 TikTok for Business 对接设置方式如下：**

1. 在 AppsFlyer 中，在**Configuration**下，前往**Partner Marketplace**。
2. 找到**TikTok for Business**并选中它。
3. 输入**TikTok App ID**。
4. 输入您代理商的**TikTok Account ID**。这是为了识别代理流量，并将其与广告主的流量区分开来。
5. 点击**Save Integration**。

   <Image align="center" alt="tiktok.png" src="https://files.readme.io/b13ee9cd005b97c37019154a0caa10e03b846e7405777d9fc0e3db11bfb233b4-33379202036369.png" width="664px" />

> 🚧 **Important**
>
> 广告主和代理商之间不得共用 TikTok for Business 账户 ID。如果共享了账户 ID，广告主一方的所有激活都会被自动归因到代理的数据面板中。

<div id="send-complex-in-app-events-to-tiktok" />

## 向 TikTok 发送复杂应用内事件

如需向 TikTok 发送复杂应用内事件（即包含多个商品项的事件），我们建议使用新的 `af_order_info` 事件对象。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/item-level-order-data-for-ad-networks-af-order-info">面向广告平台的商品级订单数据（af\_order\_info）</Anchor>。

TikTok 支持在该对象中使用最多 7 个字段，广告主可通过这些字段共享事件中每个商品项的多项数据。

<div id="smart-plus-campaigns-reporting" />

## Smart Plus 广告系列报告

Smart Plus 是 TikTok 推出的一种新广告系列类型。广告主可以在同一广告单元中测试多种素材，通过自动化素材测试优化广告系列表现。

<Anchor target="_blank" href="https://ads.tiktok.com/help/article/about-smart-plus-campaign?lang=en">详细了解 Smart Plus 广告系列</Anchor>。

<div id="how-smart-plus-campaigns-are-structured" />

### Smart Plus 广告系列的结构方式

与包含三个层级（广告系列、广告组和广告）的标准 TikTok 广告系列不同，Smart Plus 广告系列新增了第四个层级，即 creative。

1. 广告活动
2. 广告组
3. Ad（广告）
4. Creative（素材）

<div id="how-smart-plus-data-is-reported-in-appsflyer" />

### Smart Plus 数据在 AppsFlyer 中的报告方式

AppsFlyer 按以下方式映射 TikTok Smart Plus 广告系列数据：

| TikTok 层级 | AppsFlyer 对应层级 | 注意 |
| --- | --- | --- |
| 广告活动 | 广告活动 | 直接映射 |
| 广告组 | 广告组 | 直接映射 |
| Ad（广告） | 不适用 | 未在 AppsFlyer 中映射 |
| Creative（素材） | Ad（广告） | 映射到 AppsFlyer 的广告层级 |

<div id="note-13" />

> 📘 **Note**
>
> AppsFlyer 针对 Smart Plus 广告系列的映射结构与 TikTok Ads Manager 不同。 TikTok Ads Manager 中的报告仅展示至广告层级，没有单独的素材细分数据。而 AppsFlyer 将 TikTok 的素材数据直接映射到广告层级。因此，比较 AppsFlyer 与 TikTok 的表现数据时，您可能会发现数据存在差异。

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A7%88 01H8VVCC8G3ZXZJMHSMJ67GMG4=%E6%A6%82%E8%A7%88 set-up-tiktok-for-business-integration=%E8%AE%BE%E7%BD%AE-tiktok-for-business 01H8VVCC8GPY4SEFGK30Q1BJZ6=%E8%AE%BE%E7%BD%AE-tiktok-for-business activate-partner=%E6%BF%80%E6%B4%BB%E6%B8%A0%E9%81%93 01H8VVCC8G0KR4AA2HD9S8QBKD=%E6%BF%80%E6%B4%BB%E6%B8%A0%E9%81%93 advanced-data-sharing=%E9%AB%98%E7%BA%A7%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB 01H8VVCC8G0Z6ZHC10KVY9CGGQ=%E9%AB%98%E7%BA%A7%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB h_01_advanced-matching-data-sharing=%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB-advanced-matching-data-sharing advanced-matching-data-sharing=%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB-advanced-matching-data-sharing general-settings=%E5%B8%B8%E8%A7%84%E8%AE%BE%E7%BD%AE 01H8VVCC8GSDPSNN0AJPVZPR8P=%E5%B8%B8%E8%A7%84%E8%AE%BE%E7%BD%AE default-postbacks=%E9%BB%98%E8%AE%A4%E5%9B%9E%E4%BC%A0 01H8VVCC8GW677RN6R6CV35KGG=%E9%BB%98%E8%AE%A4%E5%9B%9E%E4%BC%A0 install-attribution=%E6%BF%80%E6%B4%BB%E5%BD%92%E5%9B%A0 01H8VVCC8GK8VFPBEPAMVHCAWM=%E6%BF%80%E6%B4%BB%E5%BD%92%E5%9B%A0 reinstall-attribution=%E9%87%8D%E8%A3%85%E6%BF%80%E6%B4%BB%E5%BD%92%E5%9B%A0 h_01K6D37PG96P2MG99BETK25GYA=%E9%87%8D%E8%A3%85%E6%BF%80%E6%B4%BB%E5%BD%92%E5%9B%A0 reengagement-attribution=%E5%86%8D%E6%AC%A1%E4%BA%92%E5%8A%A8%E5%BD%92%E5%9B%A0 01H8VVCC8HHG5290PYF0BT29QA=%E5%86%8D%E6%AC%A1%E4%BA%92%E5%8A%A8%E5%BD%92%E5%9B%A0 ignore-active-users-for-retargeting=%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E4%B8%AD%E5%BF%BD%E7%95%A5%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 h_01HNWSTJZPFQVQ5C8M0JA1J0T5=%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E4%B8%AD%E5%BF%BD%E7%95%A5%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7 inapp-event-postbacks=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0 01H8VVCC8HHZRFQ2T1X478YZMP=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0 for-roi360-subscribers=roi360-%E5%AE%A2%E6%88%B7%E7%9A%84%E4%B8%93%E4%BA%AB%E9%85%8D%E7%BD%AE 01H8VVCC8HWDC9A03FRY5BC87Y=roi360-%E5%AE%A2%E6%88%B7%E7%9A%84%E4%B8%93%E4%BA%AB%E9%85%8D%E7%BD%AE deep-linking-with-tiktok-for-business=%E5%9C%A8-tiktok-for-business-%E4%B8%AD%E4%BD%BF%E7%94%A8%E6%B7%B1%E5%BA%A6%E9%93%BE%E6%8E%A5 h_01JJM8MPX2X37WVR86S7786S06=%E5%9C%A8-tiktok-for-business-%E4%B8%AD%E4%BD%BF%E7%94%A8%E6%B7%B1%E5%BA%A6%E9%93%BE%E6%8E%A5 access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking=%E9%80%9A%E8%BF%87-appsflyer-%E7%9A%84-gcd-api-%E8%8E%B7%E5%8F%96-tiktok-%E8%BD%AC%E5%8C%96%E6%95%B0%E6%8D%AE%E4%BB%A5%E7%94%A8%E4%BA%8E%E6%B7%B1%E5%BA%A6%E9%93%BE%E6%8E%A5 h_01HVQR1TC5WVRDS24R9ZKD2HW2=%E9%80%9A%E8%BF%87-appsflyer-%E7%9A%84-gcd-api-%E8%8E%B7%E5%8F%96-tiktok-%E8%BD%AC%E5%8C%96%E6%95%B0%E6%8D%AE%E4%BB%A5%E7%94%A8%E4%BA%8E%E6%B7%B1%E5%BA%A6%E9%93%BE%E6%8E%A5 measure-app-activity-for-nonapp-campaigns=web-to-app%E8%A1%A1%E9%87%8F%E9%9D%9E%E5%BA%94%E7%94%A8%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%9A%84%E5%BA%94%E7%94%A8%E5%86%85%E6%B4%BB%E5%8A%A8 h_01J7MYAMBQ8M0JN005FSXQDZNS=web-to-app%E8%A1%A1%E9%87%8F%E9%9D%9E%E5%BA%94%E7%94%A8%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%9A%84%E5%BA%94%E7%94%A8%E5%86%85%E6%B4%BB%E5%8A%A8 set-up-tiktok-for-business-for-agencies=%E4%B8%BA%E4%BB%A3%E7%90%86%E5%95%86%E8%AE%BE%E7%BD%AE-tiktok-for-business 01H8VVCC8HVNNQ9PJS4ZQCVDNS=%E4%B8%BA%E4%BB%A3%E7%90%86%E5%95%86%E8%AE%BE%E7%BD%AE-tiktok-for-business agency-limitations=%E4%BB%A3%E7%90%86%E9%99%90%E5%88%B6 h_01HHVGS94CB9XC0T63VFDZ18JS=%E4%BB%A3%E7%90%86%E9%99%90%E5%88%B6 send-complex-in-app-events-to-tiktok=%E5%90%91-tiktok-%E5%8F%91%E9%80%81%E5%A4%8D%E6%9D%82%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01M22GT5M1VJ691TX74VN18SYX=%E5%90%91-tiktok-%E5%8F%91%E9%80%81%E5%A4%8D%E6%9D%82%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 smart-plus-campaigns-reporting=smart-plus-%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E6%8A%A5%E5%91%8A h_01K9AGYS6XCDS3193ZAK7Z208F=smart-plus-%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E6%8A%A5%E5%91%8A how-smart-plus-campaigns-are-structured=smart-plus-%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%9A%84%E7%BB%93%E6%9E%84%E6%96%B9%E5%BC%8F h_01K9AGYS6XSXJ9DD6XYDHVYMYK=smart-plus-%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E7%9A%84%E7%BB%93%E6%9E%84%E6%96%B9%E5%BC%8F how-smart-plus-data-is-reported-in-appsflyer=smart-plus-%E6%95%B0%E6%8D%AE%E5%9C%A8-appsflyer-%E4%B8%AD%E7%9A%84%E6%8A%A5%E5%91%8A%E6%96%B9%E5%BC%8F h_01K9AGYS6XYT763ST1H1T4SXT8=smart-plus-%E6%95%B0%E6%8D%AE%E5%9C%A8-appsflyer-%E4%B8%AD%E7%9A%84%E6%8A%A5%E5%91%8A%E6%96%B9%E5%BC%8F" />
