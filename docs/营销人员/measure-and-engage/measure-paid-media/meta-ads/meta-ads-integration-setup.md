---
title: Meta Ads 对接设置
metadata:
  keywords:
    - iOS
    - Android
    - SDK
    - Facebook
    - App Install
    - View-Through
    - integrated partner
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2013-01-24T20:13:58Z'
  edited_at: '2026-11-29T09:00:33Z'
  id: 207033826
  locale: zh-cn
  section: Meta ads
  section_id: 6551109855761
  url: https://support.appsflyer.com/hc/zh-cn/articles/207033826
---
> **概览：** 了解如何将 Meta Ads 与 AppsFlyer 对接。

<div id="meta-ads-setup-guide" />

## Meta Ads 设置指南

使用 AppsFlyer 对 Meta Ads 上的移动应用广告进行归因，多久后会开始生效？

如果您的应用已接入 AppsFlyer SDK，并且已在 Meta 广告平台完成应用设置，只需不到一分钟即可完成！

完成对接后，您无需登陆 Facebook 或在应用中接入 Facebook SDK，即可进行移动归因。只需按照下文的[基础设置步骤](#meta-ads-基础归因设置)操作。完成后，查看 Meta Ads 的[高阶设置选项](#meta-ads-高级归因设置)。

<div id="basic-meta-ads-attribution-setup" />

## Meta Ads 基础归因设置

<div id="create-and-retreive-facebook-app-id" />

<Accordion title="创建并检索 Facebook 应用 ID">

要将 Meta Ads 与 AppsFlyer 对接，请先创建<Anchor target="_blank" href="https://developers.facebook.com/docs/apps/register">Facebook 应用 ID</Anchor>，然后获取该 ID。

**创建 Facebook 应用 ID**：

1. 在 **Meta Ads** 中，前往您的<Anchor target="_blank" href="https://developers.facebook.com/apps">应用面板</Anchor>。
2. 在**应用**下，点击**创建新应用**。
3. 填写应用名称，并输入唯一的命名空间。请确保为应用添加正确的平台，否则安装可能无法正确归因。

**获取 Facebook 应用 ID**：

1. 在 **Meta Ads** 中，前往您的<Anchor target="_blank" href="https://developers.facebook.com/apps">应用面板</Anchor>。
2. 点击所需的应用。
3. 点击并复制屏幕左上方的 App ID。

AppsFlyer 按应用 ID 对数据进行归因。同一个 Facebook 应用 ID 可用于[您的 Android 应用和 iOS 应用](https://developers.facebook.com/docs/app-ads/app-setup/)。但需要注意，Meta ads 限制 iOS 14+ 应用的广告账户数量，一个应用不能超过9个账户。

</Accordion>

<div id="enable-meta-ads-device-level-data" />

<Accordion title="启用 Meta Ads 设备层级数据">

自 2025 年 6 月 17 日起，Meta 已重新启用**高级移动衡量 (AMM)** 报告功能。启用后，您将收到：

* 设备层级移动分析数据
* Meta 广告系列的事件级归因指标
* 与现有的 AppsFlyer 数据面板和导出功能全面对接

**如需启用 AMM，请按照以下步骤操作：**

1. 前往 <Anchor target="_blank" href="https://business.facebook.com/business/loginpage/?next=https%3A%2F%2Fdevelopers.facebook.com%2Fadvanced_mobile_measurement%2Fterms">Meta Ads</Anchor>。
2. 选择相关的应用 ID。
3. 接受 Meta 的高级移动衡量条款。

<div id="important" />

> 🚧 **重要说明！**
>
> * Meta 开发者应用的管理员必须接受 Meta 的 AMM 条款。
> * 接受 AMM 条款后，只有新归因设备才可获取具有完整归因可见性的设备层级数据。
> * 应用内事件沿用其归因转化的限制状态。具体如下：
>   * 如果应用内事件归因于签署高级移动衡量（AMM）协议前发生的转化，该事件仍会受到限制。
>   * 如果应用内事件归因于签署 AMM 协议后发生的转化，您可以在原始数据报告中查看该事件。

</Accordion>

<div id="set-the-meta-ads-active-integration" />

<Accordion title="设置 Meta Ads 活跃对接">

1. 在 AppsFlyer 中，前往 **协作 > 渠道对接 > 市场** 标签页。
2. 搜索 Meta Ads，然后选择它。
3. 点击 **对接**。页面将跳转至对接设置页。
4. 在 **对接** 标签页中，开启 **合作渠道**。  
   **注意：** 在与该渠道合作期间，必须始终保持此开关开启（<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">已启用</Anchor>）。
5. 在**通用设置**部分：

   * 将 [Facebook 应用 ID](#create-and-retreive-facebook-app-id) 粘贴到 **Facebook 应用 ID** 字段中。
   * 粘贴[来自 Meta ads 的激活 referrer 解密密钥](/docs/meta-ads-integration-setup#来自-google-play-referrer-api-或-meta-install-referrer-的加密数据)。
6. 请<strong>开启或关闭高级数据共享；</strong>详情请参阅下文的[高级数据共享](#advanced_data_sharing)。（截止至 2024 年 10 月 14 日，将逐步向所有账户开放。）
7. 请<strong>开启或关闭高级匹配数据共享；</strong>详情请参阅下文的[高级匹配数据共享](#advanced_matching_data_sharing)。
8. 点击**保存对接**。

</Accordion>

<div id="optional--configure-recommended-settings" />

<Accordion title="【可选】配置推荐设置">

* 为与 Meta Ads 的点击归因回溯窗口保持一致，请将其设置为 7 天。  
  （请注意，[某些特定情况下默认设置有所不同](https://www.facebook.com/business/help/395050428485124?id=428636648170202)。）
* 为匹配 Meta ads 的浏览型回溯窗口，请将其设置为一天。
* 新对接的**重装激活归因**开关默认开启。通过重装激活归因，您可以衡量在再归因窗口内重新安装应用的用户。重装激活归因使用激活归因设置中的值，因此无需单独配置回溯窗口。如需了解更多信息，请参阅<Anchor target="_blank" href="/marketers/zh/docs/measure-reinstalls">衡量重新安装</Anchor>。

</Accordion>

<div id="advanced-meta-ads-attribution-setup" />

## Meta ads 高级归因设置

完成 Meta Ads 的基础归因设置后，您可以继续配置高级归因设置。

<div id="getting-userlevel-data-for-android-installs" />

<Accordion title="获取 Android 激活的设备层级数据">

#### Google Play Install Referrer API

对于将用户引导至 Google Play 商店的 Android 应用广告，Meta Ads 会与广告主共享广告系列元数据。在这种情况下，广告主可通过 Google Play Install Referrer API 获取归因字段，该 API 必须 <Anchor target="_blank" href="/marketers/zh/docs/basic-sdk-integration-guide#attribute-apps-published-on-google-play">对接到您的应用中。</Anchor> 通过 Google Play Install Referrer API 获取的字段会填充到 AppsFlyer 原始数据报告中，匹配类型为 `gp_referrer`。只有在提交解密密钥且有安装归因到 Meta ads 后，此功能才可用。这样，AppsFlyer 就能对没有广告 ID（即启用 LAT）的用户进行归因。

<div id="meta-install-referrer" />

#### **Meta 安装 referrer**

> 📘 **注意**
>
> Meta install referrer 允许 AppsFlyer 从设备的本地存储中接收广告系列元数据。请参阅 [开发者中心](https://dev.appsflyer.com/hc/docs/install-android-sdk#meta-install-referrer) ，了解如何启用 SDK 以访问 Meta 激活 referrer。

除了 Google Play Install Referrer API，Meta 激活 referrer 还允许 AppsFlyer 从设备的本地存储中接收广告系列元数据。用于归因衡量。 Google Play Install Referrer API 与 Meta 激活 referrer 的主要区别如下：

* Meta 激活 referrer 可包含曝光和点击数据，而 Google Play Install Referrer API 仅限于点击数据
* Meta 激活 referrer 可能包含来自多个应用打开的数据，而 Google Play Install Referrer API 仅限于最后一次应用打开的数据（设备必须在发生点击的同一次应用打开中安装应用）

因此，您可能会在原始数据报告中看到归因于 Meta 的安装量增加。通过 Google Play Install Referrer API 或 Meta 激活 referrer 对安装进行归因后，相关数据会出现在原始数据报告中。通过 Meta 激活 referrer 获取的归因字段可能会填充到 AppsFlyer 原始数据报告中。来自 Facebook 应用的归因对应匹配类型 `fb_referrer` ，来自 Instagram 应用的归因对应匹配类型 `ig_referrer` 。只有在提交解密密钥且安装归因于 Meta Ads 后，此数据才可用。 Meta 激活 referrer 的解密密钥与 用于 Google Play Install Referrer 的密钥 相同，无需再次提供给 AppsFlyer。

<div id="campaign-attribution-fields-available-via-the-referrer" />

#### **通过 referrer 可获取的广告系列归因字段：**

* 广告 ID
* 广告名称
* 广告组 ID
* 广告组名称
* 广告系列 ID
* 广告系列名称
* 账户 ID
* 渠道

<div id="note-1" />

> 📘 **注意**
>
> * **Google Play Install Referrer API：**
>   * 为确保 referrer 数据正确传递，AppsFlyer SDK 版本必须为 **V5.4.0+** 。 Referrer 数据的优先级高于 API 提供的数据，且不受限制。该解决方案适用于点击型归因，不适用于浏览型归因。
>   * Channel 字段的值取决于从 Google Play Referrer API 接收的 channel 值（由 Meta 发送至 Google Play）。如果接收到空字符串，Channel 字段会显示「None」。
>
> * **Meta 激活 referrer：** 请参阅公告中说明的 <Anchor target="_blank" href="/marketers/zh/docs/bulletin-get-meta-ads-attribution-in-raw-data-reports-with-the-meta-install-refe">前提条件和必要操作</Anchor> 。

<div id="meta-install-referrerfaq" />

#### Meta 激活 referrer—常见问题

**Meta 激活 referrer 可用于哪些归因场景？**

* 激活归因：
  * 点击型归因适用于所有广告系列
  * 所有采用宽泛定向（例如将年龄和性别设为 Default）的 Advantage+ App Campaigns 和 Manual App Promotion Campaigns 均支持浏览型归因。

* 兼容性：Google Play Store 和非 Google Play Android 应用商店
* 不适用范围：跳转至落地页的广告系列

**Meta Ads 中的「普投」适用于哪些场景？**

如需接收浏览型激活数据，就必须使用普投。适用于普投的投放配置包括：

* 年龄：使用默认设置（18-65+）
* 性别：使用默认设置（所有性别）
* 地理位置：支持国家/地区群组及单个国家/地区。 **注意：** 如需使用更具体的地理位置（如城市或邮政编码），采用这些包含定向条件的广告系列必须设为「relaxed」。
* 详细定向：将兴趣细分、行为和高级人口统计特征设为「relaxed」。
* 自定义受众：设为「relaxed」。
* 将定向要求设置为「relaxed」时，必须为广告系列勾选「Advantage detailed targeting」复选框：

<div id="encrypted-data-from-google-play-referrer-api-or-meta-install-referrer" />

#### 来自 Google Play Referrer API 或 Meta install referrer 的加密数据

来自 Google Play Referrer API 或 Meta install referrer 的数据由 Meta 加密。您可以使用 Meta 开发者账户中的密钥解密这些数据。您必须向 AppsFlyer 提供「所需操作」行中所述的解密密钥。每个应用只需提交一次解密密钥。

请注意：如果未提供密钥或密钥已被删除，在某些情况下，即使没有上述广告系列归因字段（如上文列表所述），仍可根据 referrer 将安装归因给 Meta Ads。在以下情况下会出现这种情况：

* Meta Ads 未认领该安装
* 已收到来自 Google Play Install Referrer API 的数据，但尚未解码
* 且该 referrer 对应的是最后一次点击

**请按以下步骤从 Meta 获取解密密钥：**

1. 登录 Meta 开发者平台。
2. 前往页面右上角的 **我的应用** 。
3. 选择要获取解密密钥的应用。
4. 在页面左侧，前往 **设置** > **基本设置**。
5. 向下滚动至 Android 部分。在「Package Names」字段下方，您会看到标为「激活 referrer 解密密钥」的密钥。注意：您之前也是在此部分配置包名和 Google Play Store。

**请按以下步骤在 AppsFlyer 中设置解密密钥：**

1. [必须] 确认您的应用已接入 AppsFlyer SDK V5.4+。请勿使用更早的版本。
2. 在 AppsFlyer 的侧边菜单中，选择 **协作** > **活跃对接**。
3. 选择 **Meta Ads**。
4. 在 **对接** 选项卡中，将密钥粘贴到 the |**Install Referrer Decryption Key** 字段中。每个应用只需执行一次此操作。
5. 点击 **保存对接**。

</Accordion>

<div id="cost-clicks-and-impressions" />

<Accordion title="成本、点击和曝光">

该对接可提供广告系列、广告组、广告和国家/地区维度的成本、点击和曝光汇总数据。如需了解所支持维度、指标和功能的完整详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">广告平台成本对接表</Anchor>。

**注意：** 对接中包含点击和曝光数据。但是，**成本数据需要订阅** <Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview?query=xpend">**ROI360**</Anchor> **服务**。

**启用成本 API**：

1. 请确保您已登录 Meta Ads 用户账户，且该账户已获准管理 Meta Ads 上的账户广告系列。登录的用户必须具有运行 Meta Business Manager 中所有广告系列的权限。
2. 前往 **成本** 选项卡。
3. 打开 **获取成本、点击和曝光数据** 开关。
4. 点击 **f login** 按钮。您可以使用 Meta Ads 商务账户或管理员账户登录。
5. 出现提示时，请允许 AppsFlyer 访问您的 Meta Ads 广告系列数据。  
   **注意**：对接后的首次数据同步及后续同步中，AppsFlyer 均会追溯接收 Meta Ads 最近最多 7 天的成本数据。

**如需删除已连接的 Meta Ads 账户：** 在操作列中，将鼠标悬停在某个账户上，然后点击 **删除对接**。

<div id="notes" />

> 📘 **注意事项**
>
> * 如果您已登录 Meta Ads，点击 **f login** 按钮后，窗口会立即打开并关闭。这是正常现象。
> * 如果有多名用户拥有 Meta Ads 权限，最佳实践是让所有这些用户都登录，以<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-faq#why-doesnt-cost-data-include-data-from-all-campaigns">避免获得不完整的数据</Anchor>。

<div id="cost-data-sync-status" />

#### 成本数据同步状态

在成本（及广告收入）对接状态数据面板或各广告平台的数据面板中，<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-状态">查看成本 API 状态</Anchor>，以及 AppsFlyer 最近一次成功拉取匹配成本数据的时间。 

您可以同步多个账户，以拉取成本数据。对于每个已同步的账户，AppsFlyer 都会显示成本对接状态，以及最近一次成功拉取匹配成本数据的时间。

了解如何使用 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-faq#meta-ads-成本常见问题解答">成本、点击和曝光数据</Anchor>扩充数据。

</Accordion>

<div id="inapp-event-mapping" />

<Accordion title="应用内事件映射">

**请按以下步骤映射应用内事件：**

1. 打开**应用内事件回传**开关。  
   **首次**为应用启用 Meta Ads 应用内事件映射时，系统会自动将 **af\_app\_open** 映射到 **fb\_mobile\_activate\_app**。
2. 填写以下参数：

| 参数名称 | 描述 |
| --- | --- |
| **AppsFlyer 事件** | 事件名称，即 AppsFlyer 从对接到您应用中的 SDK 或服务器到服务器事件接收的名称。<br />**提示**：找不到您需要的事件？<ul><li>请确保在完成非自然激活的设备上触发该事件，然后再次检查该事件是否显示。</li><li>在 **AppsFlyer 事件**中输入事件名称，然后点击**创建自定义**。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#自定义事件">自定义事件映射</Anchor>。</li></ul> |
| **渠道映射事件** | Meta Ads 为每个事件定义的专属名称或 ID。映射配置包括以下几种：<ul><li>**文本字段：** 从 Meta Ads 获取对应的事件 ID</li><li>**下拉菜单：** 选择最合适的 AppsFlyer 预定义事件。</li><li>**按原样**：不做名称映射，直接发送事件。</li></ul> |
| **事件来源** | 选择事件回传的范围：<ul><li>**仅该合作渠道**：仅在事件归因于 Meta Ads 时发送回传。</li><li>**所有媒体渠道，包括自然量**：发送归因于任何渠道的事件以及自然量事件的回传。</li></ul> |
| **包括** | <ul><li>**无数据（默认）**：只发送事件本身，不带事件值。</li><li>**事件值和收入**：发送事件的所有参数，**包括**收入值（如果事件中存在）。</li><li>**事件值不含收入**：发送所有参数，**不包括**收入价值。</li></ul> |

3. 如需将 SDK 或 server-to-server 事件添加到列表，请点击 **添加事件**。

**关于事件名称的限制：**

* 事件名称的长度限制：2-40 个字符
* 不允许使用以下字符：
  * 冒号（:）
  * 句点（.）
  * 非拉丁（英文）字符集：截至 2020 年 1 月 12 日，Meta Ads 会拒绝中文字符。 AppsFlyer 尚未测试其他字符集。使用这些字符集前，请先向 Meta Ads 确认其是否支持在回传中使用这些字符集。
* 事件名称区分大小写。为了避免数据差异，请确保在所有媒体渠道和应用版本中，事件名称使用正确的大小写。

<div id="note-2" />

> 📘 **注意**
>
> Meta Ads 可以根据您的广告收入数据，通过<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-in-app-event-mapping#mapping-ad-revenue-data-for-campaign-optimization">将 af\_ad\_revenue 事件映射到正确的 Meta Ads 事件</Anchor>来优化您的广告系列。

</Accordion>

<div id="retargeting-attribution" />

<Accordion title="再营销归因">

AppsFlyer 针对 Meta Ads 的再营销归因功能可让广告主对现有用户与 Facebook 广告的互动进行归因，并使用 AppsFlyer 报告衡量互动后用户的质量。仅当您正在投放面向自有 Facebook 用户的广告系列时，才应使用此功能。

1. 在<Anchor target="_blank" href="/marketers/zh/docs/app-settings#reengagement-attribution">应用设置页面打开再营销开关</Anchor>。
2. 在 Meta Ads 渠道页面，打开**再互动归因**开关。
3. 设置**点击型再互动回溯窗口**。  
   再互动回溯窗口是指从广告点击开始计算的一段时间。在此期间，必须打开应用，该点击才会被记录为一次再互动。  
   选择回溯窗口单位（小时或天），并将滑块调整到所需值。
4. 启用 **浏览型再互动归因**。
5. 将 **浏览型再互动回溯窗口** 滑块调整到所需数值（最长 24 小时）。这是从广告曝光开始计算的一段时间。在此期间，必须打开应用，该曝光才会被记录为一次再互动。
6. 设置**再互动窗口**。  
   在此期间，用户的应用内事件会优先归因于再营销媒体渠道。  
   您可以将该值设为天（1–90 天）、小时（最长 23 小时），甚至终生。默认值为 30 天。

深入了解 <Anchor target="_blank" href="/marketers/zh/docs/retargeting-attribution-guide">AppsFlyer 再营销归因</Anchor>。

深入了解<Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns#在srn中使用深度链接">通过深度链接实现 Meta Ads 等 SRN 上的用户跳转</Anchor>。

<div id="whatsapp-retargeting-campaign-attribution" />

#### WhatsApp 再营销广告系列归因

AppsFlyer 支持在 iOS 和 Android 上通过深度链接归因，衡量用于再互动的 WhatsApp Marketing 信息广告系列。

在**对接层级**和**应用层级**均开启**再互动**开关后，系统会自动衡量这些广告活动，无需额外配置。

在您的归因数据中，对于这些类型的广告活动，**渠道**字段会显示 **"WhatsApp"**。

</Accordion>

<div id="advanced_data_sharing" />

<Accordion title="高级数据共享">

开启**高级数据共享**后，Meta 会收到来自所有设备的带有设备层级标识符的回传和事件，包括未提供其广告 ID（IDFA）的设备。

此外，开启**高级数据共享**后，AppsFlyer 会对这些事件进行归因。关闭后，仅会发送并归因来自带有 IDFA 的设备的回传和事件。

这种方法可对单重和双重选择退出的设备上的 iOS 点击型和浏览型安装，以及 iOS 深度链接再互动进行归因。基于最后触点归因，最长归因窗口期为 24 小时。

<div id="note-3" />

> 📘 **注意**
>
> 如果已开启**高级数据共享**开关，但未收到 Meta 的归因结果，请检查共享的事件是否符合 Meta 的资格标准。请参阅<Anchor target="_blank" href="https://www.facebook.com/business/help/716239976391518?id=1877298665783613">Meta 文档</Anchor>

</Accordion>

<div id="advanced_matching_data_sharing" />

<Accordion title="高级匹配数据共享">

开启**高级匹配数据共享**后，如果发送给 AppsFlyer 的事件信息中包含高级匹配字段，则这些字段会共享给 Meta，例如已进行哈希处理的 email、电话号码、名字、姓氏以及 Facebook 登录 ID。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">高级匹配数据共享</Anchor>。

</Accordion>

<div id="use-deep-links-in-meta-ads-campaigns" />

<Accordion title="在 Meta Ads 广告系列中使用深度链接">

投放 Meta Ads 广告系列时，您可以使用深度链接将用户直接引导至应用内的特定页面或体验。以下各节介绍如何在 Meta Ads 中设置 AppsFlyer 深度链接

选择广告系列目标前，请确保您的应用使用以下一种受支持的深度链接（DL）格式：

* AppsFlyer OneLink，如果应用已对接 Universal Links 或 Android App Links
* Apple 全球 Links
* 安卓 App Link
* 自定义 URI Scheme
* Facebook 应用链接

下表列出了哪些 Meta Ads 广告活动目标支持直接深度链接和延迟深度链接（DDL），以及各目标的配置说明和限制。

| 广告活动目标 | 直接深度链接 | 延迟深度链接（DDL） | 设置方式 | 限制和前提条件 |
| --- | --- | --- | --- | --- |
| 应用推广 / 安装 | 支持 | 支持 | 在广告层级的 **目标位置** 部分，在 **延迟深度链接** 字段中输入 DDL URL。 | <ul><li>在 iOS 上，DDL 仅支持<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-aggregate-event-measurement-aem-for-ios">已启用 AEM 的应用</Anchor>或已获得双重同意（Meta + 应用）的应用</li><li>在 iOS 和 Android 上使用 DDL 需要 Facebook SDK。</li></ul> |
| 销售 | 支持 | 不支持 | 在广告组层级的 **转化** 下进行配置，或使用目录设置。如有需要，可以使用网站 URL 覆盖商品目录中的深度链接。 | <ul><li>必须启用 **启用安装归因跟踪**。</li><li>目标位置必须是移动应用。</li></ul> |
| 流量 | 支持 | 不支持 | 在广告组层级的 **转化** 下进行配置。支持回退至应用商店或网站。 | <ul><li>必须启用 **启用安装归因跟踪**。</li></ul> |
| 品牌认知 | 是否支持 | 不支持 | 在广告层级的 **Destination** 部分进行配置。 | <ul><li>必须启用**启用安装归因跟踪**。</li></ul> |
| 潜在客户 | 是否支持 | 不支持 | 在广告组层级的 **Conversion** 下进行配置。 | <ul><li>必须启用**启用安装归因跟踪**。</li></ul> |

<div id="see-also" />

> 📄 **另请参阅**
>
> * OneLink指南
> * 使用 OneLink 为您的广告系列创建深度链接和跳转链接

</Accordion>

<div id="comply-with-california-consumer-privacy-act-ccpa" />

<Accordion title="加州消费者隐私法案（CCPA）合规性">

遵守 CCPA 隐私法规会限制来自美国加利福尼亚州 Meta ads 用户的数据。

**如需符合 CCPA 要求：** 在**对接**选项卡中打开<strong>限制 Meta ads 使用用户个人信息（CCPA）</strong>开关。

了解更多有关<Anchor target="_blank" href="/marketers/zh/docs/send-opendsr-api-requests">数据保护法律法规</Anchor>的信息。

</Accordion>

<div id="ad-revenue-recording" />

<Accordion title="广告收入记录">

如果您的应用使用 Meta Audience Network Ad Revenue 进行广告变现，您可以在 AppsFlyer 中记录来自 Meta ads 的收入。无论是否有应用内购收入数据，记录这些广告收入都能帮助您**全面了解用户带来的收入**。

<div id="record-meta-audience-network-ad-revenue" />

#### 记录 Meta Audience Network 的广告收入

1. 在**广告收入** 选项卡中，打开**获取广告收入数据**开关。
2. 选择您要接收的汇总广告收入数据类型：**已归因收入** 和/或 **汇总变现收入**：
   * **已归因收入**：基于获客来源的收入。  
     设置**事件来源**，选择最能代表您广告收入模式的事件。例如，如果您的广告收入基于广告曝光，建议向 AppsFlyer 发送 ad\_viewed 事件。您可以为每个变现平台分别配置最佳事件。或者您也可以使用 `af_app_opened` 事件。在这种情况下，用户每次打开应用，广告收入都会归因于该次应用打开。
   * **汇总变现收入**：基于广告来源的收入。
3. 界面会显示**广告收入事件**。该只读字段显示名为 [source event]\_monetized 的新广告收入事件（例如上图所示的 Ad\_Watched\_Monetized）。该广告收入事件会作为额外事件显示在数据面板中。
4. 点击**连接到 Meta ads** ，启用在 Meta ads 上收集 Meta Audience Network 广告收入。使用 Meta ads 凭据登录，以授权 Meta Audience Network 广告收入。
5. 输入 **Audience Network 应用 ID（**[**Facebook 应用 ID**](/docs/meta-ads-integration-setup#facebook-app-id)）。您可以从 Meta Audience Network 中获取此 ID。
   * 获取 [Facebook 应用 ID](/docs/meta-ads-integration-setup#facebook-app-id)。
   * 将该 ID 复制到 AppsFlyer 中的 **Audience Network 应用 ID** 字段。
6. 点击**保存广告收入**。

</Accordion>

<div id="permissions" />

<Accordion title="授权">

根据可用权限，允许 Meta ads 执行各种操作并访问您的数据。

详细了解<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#permissions-tab">如何为对接渠道授权</Anchor>。

</Accordion>

<div id="aggregate-event-measurement-aem-for-ios" />

## iOS 版聚合事件衡量（AEM）

AppsFlyer 支持<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-aggregate-event-measurement-aem-for-ios">Meta ads 聚合事件衡量（AEM）</Anchor>。该解决方案有助于优化 iOS 转化和应用内事件，同时对 Meta ads 上的 iOS 再互动进行归因。

<div id="meta-ads-integration-troubleshooting" />

## Meta ads 对接问题排查

如果您已完成基础对接，但仍未在 AppsFlyer 数据面板中看到来自 Meta Ads 的结果，请先确认对接后是否有来自 Meta Ads 的新增安装。

出现该问题时，请检查是否出现以下情况：

<div id="no-idfa-collection" />

<Accordion title="未收集 IDFA">

如《SDK 对接指南 - iOS》所述，您必须将 AdSupport.framework 添加到项目中，才能收集 IDFA。查看安装原始数据报告，确认 IDFA 列是否为空。建议让 iOS 应用收集 IDFA，让 Android 应用收集 GAID。  
从 iOS 14.5 开始，您必须显示 Apple ATT 授权提示，并在获得用户同意后才能收集 IDFA。

**注意：** SKAdNetwork 归因不受 IDFA 是否可用的影响。不过，设置 iOS 14 广告系列时，请确保在 Meta Ads 中开启 iOS 14 Campaign 开关。

</Accordion>

<div id="wrong-facebook-app-id" />

<Accordion title="Facebook 应用 ID 错误">

AppsFlyer 中配置的 Facebook 应用 ID 有误。  
请确认应用 ID 正确，并且与 Meta Ads 数据面板中的值一致。  

注意：您也可以使用 <Anchor target="_blank" href="https://developers.facebook.com/tools/explorer/?method=GET&path=&version=v6.0">Facebook 的 Graph API</Anchor> 验证 Facebook 应用 ID。

</Accordion>

<div id="app-status-on-meta-ads" />

<Accordion title="Meta Ads 中的应用状态">

要使归因正常生效，必须将 Meta Ads 中的应用状态设为 **Live**，而不是 **In development**。

</Accordion>

<div id="wrong-type-of-meta-ads-campaign" />

<Accordion title="Meta Ads 广告系列类型错误">

请确保 Meta Ads 广告系列属于 **Mobile app install ads** 0或 **Mobile App Engagement**。如果使用其他广告系列目标，广告主必须在设置 Meta Ads 广告系列时<Anchor target="_blank" href="/marketers/zh/docs/attributing-app-installs-to-non-mobile-ads-from-meta-ads">勾选**应用事件记录** 选项</Anchor>，才能衡量移动应用安装量。

<div id="aem-attribution-is-not-working" />

<Accordion title="AEM 归因未生效">

如果已开启**高级数据共享**开关，但未收到 Meta 的归因结果，请检查共享的事件是否符合 Meta 的资格标准。请参阅[Meta 文档](https://www.facebook.com/business/help/716239976391518?id=1877298665783613)。

</Accordion>

</Accordion>

<div id="meta-ads-app-install" />

<Accordion title="Meta Ads 应用激活">

设置 Meta Ads 应用激活广告系列时，您可以从下拉菜单中选择应用，也可以粘贴应用在商店中的完整 URL。这两种方式在 Meta Ads 中都可用，但使用第二种方式会导致 AppsFlyer 无法归因。

设置正确，归因正常生效。

下图为错误的设置方式，按此方式设置后 AppsFlyer 无法正常归因。

</Accordion>

<div id="ios-14-updates-relating-to-meta-ads" />

### 与 Meta Ads 相关的 iOS 14 更新

AppsFlyer 确认，在与 Meta Ads 的 MMP 对接中，始终会启用 *Advertiser Tracking Enabled* 标志。因此，您无需在 AppsFlyer 中进行任何操作。此信息依据 2021 年 2 月发布的 Meta Ads 应用指南 iOS 14 核对清单提供。

<div id="note-4" />

> 📘 **Note**
>
> **拓展广告交互类型：**
>
> * 作为与 Meta 对接的一部分，Meta 会向 AppsFlyer 报告互动观看和互动点击。
> * 互动观看和互动点击与点击具有相同的优先级，且使用点击回溯窗口。
> * 了解更多关于 <Anchor target="_blank" href="/marketers/zh/docs/about-enriched-engagement-types">拓展广告交互类型</Anchor> 的信息。

<div id="see-also-1" />

> 📄 **另请参阅**
>
> * 如需了解 iOS 14 的相关注意事项，请参阅 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-interoperation-with-meta-ads">Meta Ads 与 SKAN 的互通</Anchor>
> * <Anchor target="_blank" href="/marketers/zh/docs/configuring-meta-campaign-management-partners">Meta 广告系列管理合作伙伴配置</Anchor>（<Anchor target="_blank" href="/marketers/zh/docs/bidalgo-meta-campaign-management-partner-configuration">Bidalgo</Anchor> / <Anchor target="_blank" href="/marketers/zh/docs/kenshoo-meta-campaign-management-partner-configuration">Kenshoo</Anchor> / <Anchor target="_blank" href="/marketers/zh/docs/adquant-meta-campaign-management-partner-configuration">Adquant</Anchor> / <Anchor target="_blank" href="/marketers/zh/docs/webpals-mobile-meta-campaign-management-partner-configuration">Webpals</Anchor>）

<div data-zendesk-anchors="facebook-ads-setup-guide=meta-ads-%E8%AE%BE%E7%BD%AE%E6%8C%87%E5%8D%97 01H7YJVNMSZ4WG4HWBZF648HZN=meta-ads-%E8%AE%BE%E7%BD%AE%E6%8C%87%E5%8D%97 basic-facebook-attribution-setup=meta-ads-%E5%9F%BA%E7%A1%80%E5%BD%92%E5%9B%A0%E8%AE%BE%E7%BD%AE 01H7YJVNMTFW076FAJZGJWT4R9=meta-ads-%E5%9F%BA%E7%A1%80%E5%BD%92%E5%9B%A0%E8%AE%BE%E7%BD%AE h_01JXYJW7AFB53PY7WHGM05HDMH=create-and-retreive-facebook-app-id h_01JKX03GC8ZSMGCSX84381QW0A=enable-meta-ads-device-level-data h_01JYPKG2RH3R08604V7B3NC5WQ=%E9%87%8D%E8%A6%81%E8%AF%B4%E6%98%8E h_01JXYHEFW19DJXXXRNN186E07B=set-the-meta-ads-active-integration %5Boptional%5D-configure-recommended-settings=optional--configure-recommended-settings h_01JXYHEFW15E6K39JY2VBCN79E=optional--configure-recommended-settings advanced-facebook-attribution-setup=meta-ads-%E9%AB%98%E7%BA%A7%E5%BD%92%E5%9B%A0%E8%AE%BE%E7%BD%AE 01H7YJVNMTHF800PD5CEWPFS49=meta-ads-%E9%AB%98%E7%BA%A7%E5%BD%92%E5%9B%A0%E8%AE%BE%E7%BD%AE h_01JKX03GC8B4VKC6KJT4CZ9VT8=getting-userlevel-data-for-android-installs h_01JKX2BE00WYHMJ3RX1FK8DQV5=google-play-install-referrer-api meta-install-referrer=meta-%E5%AE%89%E8%A3%85-referrer h_01JKX2BNRDHHNJCN257H3QBZ65=meta-%E5%AE%89%E8%A3%85-referrer h_01JKX03GC8JRZSD13TVDDM1MWE=%E6%B3%A8%E6%84%8F campaign-attribution-fields-available-via-the-referrer=%E9%80%9A%E8%BF%87-referrer-%E5%8F%AF%E8%8E%B7%E5%8F%96%E7%9A%84%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0%E5%AD%97%E6%AE%B5 h_01JKX2CF8RE4T5R3V83FS1PBQR=%E9%80%9A%E8%BF%87-referrer-%E5%8F%AF%E8%8E%B7%E5%8F%96%E7%9A%84%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0%E5%AD%97%E6%AE%B5 h_01JKX03GC9BG4GFDKR7JHG31BQ=%E6%B3%A8%E6%84%8F-1 meta-install-referrer%E2%80%94faq=meta-%E6%BF%80%E6%B4%BB-referrer%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01JKX2DSY85X6570AHYKHM34KS=meta-%E6%BF%80%E6%B4%BB-referrer%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 encrypted-data-from-google-play-referrer-api-or-meta-install-referrer=%E6%9D%A5%E8%87%AA-google-play-referrer-api-%E6%88%96-meta-install-referrer-%E7%9A%84%E5%8A%A0%E5%AF%86%E6%95%B0%E6%8D%AE h_01JKX2E4A44QHKADG4S8ZM9KC5=%E6%9D%A5%E8%87%AA-google-play-referrer-api-%E6%88%96-meta-install-referrer-%E7%9A%84%E5%8A%A0%E5%AF%86%E6%95%B0%E6%8D%AE 01H7YJVNMTBN9RJ6Q7TJ1AJ0XX=cost-clicks-and-impressions 01H7YJVNMTGRBQG54DVMJDHDKS=%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9 cost-data-sync-status=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5%E7%8A%B6%E6%80%81 01H7YJVNMTRQAYG7TY29AX4MZS=%E6%88%90%E6%9C%AC%E6%95%B0%E6%8D%AE%E5%90%8C%E6%AD%A5%E7%8A%B6%E6%80%81 01H7YJVNMTNRREKWY96CK9JJKV=inapp-event-mapping 01H7YJVNMT2DRVR26F8CDDTWHP=%E6%B3%A8%E6%84%8F-2 01H7YJVNMV5AZ9G2KCKEFF1CSV=retargeting-attribution whatsapp-retargeting-campaign-attribution=whatsapp-%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0 h_01KBZ2CAGX18ZZPXQGMPTEPSCP=whatsapp-%E5%86%8D%E8%90%A5%E9%94%80%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0 01H7YJVNMVSA4Y33MW6Q8Y777Y=advanced_data_sharing 01JDH9Y65409Y5E162NWJA25E3=%E6%B3%A8%E6%84%8F-3 h_01KPK96J1G0BY3PPEBN9RB005V=use-deep-links-in-meta-ads-campaigns h_01KPK96J1GZE9ZHQB5NHFCVAG6=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85 h_01JKTYRMD70ZGN31FSQ7BXF1HB=comply-with-california-consumer-privacy-act-ccpa 01H7YJVNMVWRG10SZY1B33H5EA=ad-revenue-recording record-meta-audience-network-ad-revenue=%E8%AE%B0%E5%BD%95-meta-audience-network-%E7%9A%84%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5 01H7YJVNMV1TTHKMMX4TFB2BF3=%E8%AE%B0%E5%BD%95-meta-audience-network-%E7%9A%84%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5 01H7YJVNMVMW5BXWEP8BPX4D7E=permissions aggregate-event-measurement-aem-for-ios=ios-%E7%89%88%E8%81%9A%E5%90%88%E4%BA%8B%E4%BB%B6%E8%A1%A1%E9%87%8Faem 01H7YJVNMVGFYMHE5FACTD9NS0=ios-%E7%89%88%E8%81%9A%E5%90%88%E4%BA%8B%E4%BB%B6%E8%A1%A1%E9%87%8Faem meta-ads-integration-troubleshooting=meta-ads-%E5%AF%B9%E6%8E%A5%E9%97%AE%E9%A2%98%E6%8E%92%E6%9F%A5 01H7YJVNMVCAQ6ETKBGCAM31B9=meta-ads-%E5%AF%B9%E6%8E%A5%E9%97%AE%E9%A2%98%E6%8E%92%E6%9F%A5 01H7YJVNMV3YRF59RX87TJCT8D=no-idfa-collection 01H7YJVNMVHCYVWKDW5WWPX1A5=wrong-facebook-app-id 01H7YJVNMVE9QJAXQBD4P14C88=app-status-on-meta-ads 01H7YJVNMVBRVTT9HH7KM8P33B=wrong-type-of-meta-ads-campaign h_01JKTYRMD7YPGJRZXR4Y66BAHG=aem-attribution-is-not-working 01H7YJVNMV4G3VP40E6VFD7SJD=meta-ads-app-install ios-14-updates-relating-to-facebook=%E4%B8%8E-meta-ads-%E7%9B%B8%E5%85%B3%E7%9A%84-ios-14-%E6%9B%B4%E6%96%B0 01H7YJVNMVQP5PR6XDHTCPXVDC=%E4%B8%8E-meta-ads-%E7%9B%B8%E5%85%B3%E7%9A%84-ios-14-%E6%9B%B4%E6%96%B0 h_01HDP0Y4CZBZEK5VZ6FG3T31JB=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85-1" />
