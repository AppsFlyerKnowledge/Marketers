---
title: Apple Ads 对接设置
metadata:
  keywords:
    - cost
    - Advertisers
    - apple search ads
    - asa
    - apple ads
    - apple search advanced
    - apple search ads campaign group
    - apple keywords
    - apple searchads
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2016-08-31T09:04:38Z'
  edited_at: '2026-12-07T12:52:28Z'
  id: 213747963
  locale: zh-cn
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/zh-cn/articles/213747963
---
> **At a glance:** Apple Ads 是 AppsFlyer 的 SRN 对接渠道，可帮助用户通过关键词在 App Store 中找到您的应用。

<Image align="center" alt="medium_originaljpeg_apple_ads_logo_blk_highres_720 (1) (1).jpg" src="https://files.readme.io/f89d1a5ec1a1de2ec2dfdec7465465fc2be73e0cf41ddd6be8b2e3f62de3c9e8-47598828154001.jpg" width="719px" />

应用相关性决定您的广告是否会作为 App Store 搜索查询的结果展示出来。用户对广告的反应是广告相关性的信号。 Apple Ads 将用户的反馈作为信号，决定最常展示哪些广告。

> 📘 **Note**
>
> * AppsFlyer 支持 Apple Ads 基于点击的移动归因、用户再营销，以及通过 API 获取成本数据（需订阅 ROI360）。
> * 自 2025 年 3 月 27 日起，AppsFlyer 还将支持 Apple Ads 基于展示的移动归因。
> * 自 2026 年 9 月 1 日起，Apple Ads 会为所有 iOS 归因认领添加精确的时间戳。

<div id="set-up-apple-ads-integration" />

## 设置 Apple Ads 对接

<Accordion title="开始使用">

**前期准备**

* 已采用最新版本的 AppsFlyer iOS SDK

**在 AppsFlyer 中设置 Apple Ads：**

设置在**活跃对接**页面中完成，但要查找新渠道，必须先前往 <Anchor target="_blank" href="/marketers/zh/docs/partner-integrations">Partner Marketplace</Anchor>。请使用相关选项卡完成配置，具体如下所述。

> 📘 **Note**
>
> 设置对接之前，请务必联系渠道并在其平台开通账号。

</Accordion>

<Accordion title="对接选项卡">

Apple Ads 是 SRN，通过 API 与 AppsFlyer 对接。因此，没有回传设置。请根据您的归因目标完成以下各部分。

<table><thead><tr><th>部分 </th><th>详情</th></tr></thead><tbody><tr><td>对接激活</td><td><p><strong>要设置新对接：</strong></p><ol><li>在 AppsFlyer 中，前往<strong>协作 &gt; 渠道对接 &gt; Marketplace</strong> 选项卡。</li><li>选择相关应用。 </li><li>搜索渠道并选择<strong>对接</strong>。</li><li>在<strong>对接</strong>选项卡中，开启<strong>激活渠道</strong>开关。与该渠道合作期间，请始终保持开启。</li><li>请使用相关选项卡完成配置，具体如下所述。</li></ol><p><strong>要编辑现有对接：</strong></p><p>在 AppsFlyer 中，前往<strong>协作 &gt; 渠道对接 &gt; 活跃对接</strong>选项卡，搜索渠道并进行更改。</p></td></tr><tr><td>激活点击归因</td><td><ol><li><p><strong>设置激活点击回溯窗口</strong><br/>设置从广告点击到激活的最长时间。这样 AppsFlyer 就能将回溯窗口内发生的激活（首次启动）归因给 Apple Ads。</p><ul><li> <strong>范围：</strong>1–30 天</li><li> <strong>默认值：</strong>30 天</li></ul><p>如需了解更多信息，请参阅<a href="./set-up-lookback-windows" target="_blank">回溯窗口详解</a>。</p></li></ol><ol><li> <strong>预注册（预订）广告系列衡量</strong><br/>如果您为 iOS 应用投放预注册广告系列，请设置预注册广告系列回溯窗口。 <br/>此滑块决定用于将激活归因给预注册广告系列的回溯窗口。<br/>预注册回溯窗口允许对预注册（预订）应用发布时发生的激活进行归因，并将其关联回最初的广告互动。 <ul><li> <strong>范围：</strong>1–90 天</li><li> <strong>默认值：</strong> 90 天</li></ul></li></ol></td></tr><tr><td>激活浏览归因</td><td><ol><li><p><span><strong>设置激活浏览回溯窗口</strong></span><br/>设置从广告浏览到激活的最长时间。 AppsFlyer 会将此窗口内发生的激活（首次启动）归因给 Apple Ads。<strong>注意：</strong>激活浏览回溯窗口滑块仅支持小时（最长：24 小时，默认：24 小时）。 </p><ul><li> <strong>范围：</strong>1–24 小时</li><li> <strong>默认值：</strong> 24 小时</li></ul><p>如需了解更多信息，请参阅<a href="./set-up-lookback-windows" target="_blank">回溯窗口详解</a>。</p></li><li> <strong>预注册（预订）广告系列衡量</strong><br/>如果您为 iOS 应用投放预注册广告系列，请设置预注册广告系列回溯窗口。<br/>此滑块决定用于将激活归因给预注册广告系列的回溯窗口。<br/>预注册回溯窗口允许对预注册（预订）应用发布时发生的激活进行归因，并将其关联回最初的广告互动。<ul><li> <strong>范围：</strong> 1–61 天</li><li> <strong>默认值：</strong> 61 天</li></ul></li></ol></td></tr><tr><td rowspan="2">重新安装 </td><td><p><strong>重装激活归因</strong></p><p>如果<strong>重装激活归因</strong>已开启，AppsFlyer 可以将重装激活归因给 Apple Ads。</p><p>重装激活归因回溯窗口设置依据激活归因设置。</p><p>如果用户处于<a href="./set-up-re-attribution-window" target="_blank">再归因窗口</a>（在原始激活时设置）内，该激活将作为重装激活归因给 Apple Ads。</p><p>可在概览数据面板的再营销视图中查看重新安装。</p><p>原始数据中的 Store reinstall（来自商店的重装激活） 字段为 true。 </p><p>目前，Apple Ads 再营销不支持再互动。</p></td></tr><tr><td><p><strong>不活跃窗口</strong></p><p>设置用户<a href="./set-retargeting-inactivity-window" target="_blank">不活跃阈值</a>（天数），以控制再营销广告系列的影响。 </p></td></tr><tr><td>回传</td><td>目前，Apple Ads 对接不支持回传。  </td></tr></tbody></table>

</Accordion>

<Accordion title="成本选项卡">

成本对接提供以下汇总数据：

* 您的广告系列、广告组、地理位置/国家和关键词的成本数据。有关支持的维度、指标和功能的完整详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">广告平台成本对接表</Anchor>。  
  **注意：** 成本数据需要订阅 ROI360。
* 点击、展示数据以及增强数据——关键词、广告系列名称和广告组。

> 📘 **Note**
>
> * 支持使用多个 Apple Ads 账号。也就是说，如果您使用不同的 Apple Ads 账号为同一应用投放广告系列，AppsFlyer 可以从所有账号接收这些数据。
> * 同一 Apple Ads 账号中的多个用户可以各自连接自己的 Apple Ads 成本对接。 AppsFlyer 会将每个成本对接分开保存。当您 Apple 账号中的其他用户创建新的 Apple 成本对接时，您的连接会保持不变，不会被覆盖。每个成本对接根据已登录用户的 Apple Ads 权限拉取成本数据。
> * Apple Ads 报告 API 不支持「广告系列组」的成本数据，因此 AppsFlyer 中没有「广告系列组」数据。
> * 要使用 Apple 登录，您需要 Apple Ads **Campaign Group Manage** 权限（Account Read Only 或 Account Read and Write）。
> * 使用 Apple 登录时，Apple Ads 广告系列组的授权不会累积。这意味着，当您对接新应用时，之前应用中所选广告系列组的授权将被撤销，除非再次选择它们。
> * 使用 Apple 登录时，不能使用联合登录。

**如需获取成本、点击、展示和增强数据：**

* 请遵循<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">这些对接说明</Anchor>

在成本（和广告收入）对接状态数据面板或各广告平台数据面板中<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-状态">查看您的成本 API 状态</Anchor>，以及 AppsFlyer 上次成功拉取匹配成本数据的时间。

</Accordion>

<Accordion title="权限选项卡">

<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#permissions-tab">设置广告平台和代理权限。</Anchor>

</Accordion>

<div id="set-up-agencies-and-apple-ads-marketing-partners" />

## 设置代理和 Apple Ads 营销合作伙伴

<Accordion title="原则">

**Apple Ads：营销合作伙伴与代理的对比**

广告主和代理可以选择与 Apple Ads 营销合作伙伴合作，在 Apple Ads 上上报并优化广告系列。

代理与营销合作伙伴之间的区别见下表。

<div id="agency-vs-marketing-partner" />

#### 代理与营销合作伙伴对比

|  | 代理 | 营销合作伙伴 |
| --- | --- | --- |
| AppsFlyer 是否发送回传 | 否 | 是 |
| 技术 | 代表您投放广告系列 | 拥有优化广告系列的增值技术解决方案 |

<div id="configuring-agencies-and-marketing-partners" />

#### 配置代理和营销合作伙伴

请使用下方清单确保完成配置流程中的所有步骤。后续各部分为每种合作伙伴类型提供了详细说明。

<div id="configuration-steps-checklist" />

#### 配置步骤清单

| 配置方 | 与代理对接 | 与营销合作伙伴对接 |
| --- | --- | --- |
| 广告主 | <ol><li>在 AppsFlyer 的 Apple Ads 对接选项卡中，开启**激活渠道。**</li><li>选择代理；在代理权限选项卡中，开启**代理权限。**</li></ol> | <ol><li>在 Apple Ads 对接选项卡中，开启**激活渠道。**</li><li>在 Apple Ads 数据面板中，获取营销合作伙伴的 **Campaign Group ID。**</li><li>在营销合作伙伴的对接选项卡中：<ol><li>开启**激活渠道。**</li><li>设置 Campaign Group。</li><li>配置应用内事件回传。</li></ol></li></ol> |
| 代理 | 在 Apple Ads 对接选项卡中，设置 **Apple Ads Campaign Group。** | <ol><li>在 Apple Ads 对接选项卡中，开启**激活渠道。**</li><li>在 Apple Ads 数据面板中，获取营销合作伙伴的 **Campaign Group ID。**</li><li>在营销合作伙伴的对接选项卡中：<ol><li>开启**激活渠道。**</li><li>设置 Campaign Group。</li><li>配置应用内事件回传。</li></ol></li></ol> |

</Accordion>

<Accordion title="营销合作伙伴设置">

**要设置营销合作伙伴：**

1. 如有需要，激活 **Apple Ads 对接：**
   1. 在 AppsFlyer 中，前往**配置** > **活跃对接渠道** > **Apple Ads**。
   2. 开启**激活渠道**。
   3. 点击**保存。**
2. <strong>在您的 Apple Ads 数据面板中，</strong>获取与营销合作伙伴相关的 Apple Ads Campaign Group ID 参数。请参照下方截图找到该 ID。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **在 AppsFlyer 中配置 Apple Ads 营销合作伙伴：**
   1. 在 AppsFlyer 侧边栏中，选择**协作** > **活跃对接。**
   2. 搜索 **Apple Ads** ***营销合作伙伴。***  
      此时会显示营销合作伙伴列表。
   3. 选择营销合作伙伴。
   4. 开启**激活渠道**。
   5. 输入您在前面步骤中获取的渠道的 **Apple Ads Campaign Group ID** 。仅输入数字。
   6. 点击**保存**。
4. 【可选】配置应用内事件回传：
   1. 开启**应用内事件回传。**
   2. 点击**添加事件**，将 SDK 事件添加到列表中。
   3. 请完成以下参数：
      1. **SDK 事件名称**：AppsFlyer 从应用中对接的 SDK 或服务器到服务器事件接收到的事件名称。**提示：** 如果您在列表中没有看到所需的事件，请确保在带有非自然激活的设备上触发该事件，然后重新检查。
      2. **发送收入：** 选择以下选项之一：无值且无收入、有值但无收入，或有值且有收入。
5. **点击保存对接**。

</Accordion>

<Accordion title="代理设置">

广告主允许代理使用 Apple Ads 代表其投放广告系列。广告主和代理都需要按本节所述在 AppsFlyer 中执行设置操作。

**前期准备**

在 AppsFlyer 中配置代理之前，代理和广告主都必须在 Apple Ads 平台上执行以下步骤：

* **代理：**
  1. 在代理账号中创建单独的 Campaign Group。
  2. 邀请广告主担任 Campaign Group Manager，或通过 Link Accounts 角色连接其 App Store Connect 账号。
* **广告主：** 收到账号关联邀请后，广告主必须将广告系列组关联到其 App Store Connect 账号。

请参阅 Apple Ads 文档：<Anchor target="_blank" href="https://searchads.apple.com/help/get-started/0012-link-app-store-connect-accounts">如何将客户的 App Store Connect 账号关联到代理账号。</Anchor>

**Apple Ads 广告系列组**

* 代理广告系列和广告主广告系列必须属于不同的 Apple Ads ID 广告系列组。
* 请勿在组名称中使用特殊字符和空格。
* 使用 Apple 登录时，Apple Ads 广告系列组的授权不会累积。这意味着，当您对接新应用时，之前应用所选广告系列组的授权将被撤销，除非再次选择。您需要选择 **Limited Access** 以及每个相关的广告系列组（与您要为广告主连接的应用相关）。

<div id="advertiser-actions" />

#### **广告主需执行的操作**

**前期准备**：

<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#代理权限">向代理授予权限</Anchor>。

**要启用 Apple Ads 归因，广告主需要：**

1. 在 AppsFlyer 侧边栏中，选择**协作** > **活跃对接。**
2. 选择 **Apple Ads。**
3. 前往**对接**选项卡，开启**激活渠道**。
4. 【可选】如果您想归因在再归因窗口内重新安装应用的用户，请开启**重装激活归因。**
5. 点击**保存。**

<div id="agency-actions" />

#### **代理需执行的操作**

1. <strong>在您的 Apple Ads 数据面板中，</strong>获取您的 Campaign Group ID。请参照下方截图找到该 ID。仅复制数字部分。

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
2. 在 AppsFlyer 中，选择一个应用。
3. 在侧边栏中，选择**协作** > **活跃对接**。
4. 选择 **Apple Ads。**
5. 输入 **Apple Ads Campaign ID** 参数。注意！仅输入数字（不要输入其他字符）
6. 点击**保存**。

> 📘 **Note**
>
> 当代理与 Apple Ads 营销合作伙伴合作时，必须在 Apple Ads 配置页面和营销合作伙伴配置页面上配置相同的广告系列组 ID。

<div id="cost-clicks-and-impressions-data" />

### 成本、点击和展示数据

如果您启用成本 API，AppsFlyer 会通过 API 从 Apple Ads 接收成本、点击和展示数据。 有关支持的维度、指标和功能的完整详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">广告平台成本对接表</Anchor>。 **注意**：成本数据需要订阅 ROI360。 没有 ROI360 时，只能接收点击和展示数据。

**要启用成本 API**：

* 请遵循<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">这些对接说明</Anchor>。请确保在系统提示在**选择权限**中登录您的 Apple Ads 账号时，选择以下选项之一：
  * **Account Read and Write**
  * **Account Read Only**  
     **注意**：如果您选择 Limited Access 和特定的广告系列组，可能会遇到数据错误。

在成本（和广告收入）对接状态数据面板或各广告平台数据面板中<Anchor target="_blank" href="/marketers/zh/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-状态">查看您的成本 API 状态</Anchor>，以及 AppsFlyer 上次成功拉取匹配成本数据的时间。

> 📘 **Note**
>
> SKAdNetwork（SKAN）数据面板或 SKAN Pull API 中没有 Apple Ads 成本数据，因为 SKAN 回传不包含广告系列层级的数据。不过，SSOT 报告中提供成本数据，这些报告将 SKAN 激活数据与通过我们的经典 Apple Ads 对接获取的成本信息相结合。

</Accordion>

<Accordion title="停用代理和营销合作伙伴">

**要停止记录由代理或营销合作伙伴产生的 Apple Ads 激活归因：**

1. 在 AppsFlyer 侧边栏中，选择**协作** > **活跃对接。**
2. 根据情况选择代理或营销合作伙伴。
3. 删除 **Apple Ads Campaign Group ID 字段**的内容。
4. 点击**保存对接。**

</Accordion>

<div id="skadnetwork-and-adattributionkit-integration" />

## SKAdNetwork 和 AdAttributionKit 对接

<Accordion title="开始使用 SKAN 和 AAK 衡量">

AppsFlyer 中通过 SKAdNetwork（SKAN）和 AdAttributionKit（AAK）进行的 Apple Ads 衡量依赖回传副本。此衡量与针对 App Store 广告的 AdServices 归因相互独立。

Apple News 在运行 iOS 26.2 或更高版本的设备上使用 AAK。仅当广告使用应用的 App Store URL 时，Apple News 才支持 AAK 归因。 Apple News 归因无法通过 AdServices 获取。

</Accordion>

<Accordion title="设置 SKAN 和 AAK 回传副本">

请让您的 iOS 开发者配置您的应用，向 AppsFlyer 发送 SKAdNetwork（SKAN）和 AdAttributionKit（AAK）回传副本。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">将 SKAN 和 AdAttributionKit 回传副本直接发送到 AppsFlyer</Anchor> 和 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/integrate-ios-sdk#send-skan-and-adattributionkit-postback-copies-to-appsflyer">Dev Hub 说明</Anchor>。

<div id="skan-and-aak-interoperability" />

#### SKAN 和 AAK 互操作性

当您的应用调用 SKAdNetwork 更新转化值 API 时，SKAdNetwork 会将该调用镜像到 AdAttributionKit。因此，AAK 回传携带的转化值与 SKAN 回传相同。详情请参阅 <Anchor target="_blank" href="https://developer.apple.com/documentation/adattributionkit/adattributionkit-skadnetwork-interoperability">AdAttributionKit 和 SKAdNetwork 互操作性</Anchor>。

</Accordion>

<Accordion title="SKAN 和 AAK 数据与报告">

AppsFlyer 通过其标准 SKAN 报告流程处理 Apple Ads SKAN 和 AAK 回传副本。数据可在 SKAN 数据面板、API、Data Locker 导出和 Single Source of Truth（SSOT）中查看。

媒体渠道为 **Apple Search Ads**，广告网络标识符为 `com.apple.ads`。

Apple Ads 使用展示位置标识符，而不是广告主的广告系列 ID。展示位置映射可在 SKAN 原始数据报告中查看，其中 `skad_campaign_id` 用于标识展示位置：

| 展示位置标识符 | 展示位置 |
| --- | --- |
| 10 | 搜索结果 |
| 20 | 搜索标签页 |
| 30 | Today 标签页 |
| 40 | 产品页面 |
| 90 | Apple News 和 Apple Stocks |

在 AAK 回传中，Apple News 的 `publisher-item-identifier` 为 `1066498020`，Apple Stocks 的为 `1069512882`。它在 SKAN 数据面板中显示为**子渠道 ID**，在 SKAN 原始数据和回传副本报告中显示为 `skad_source_app_id`。

</Accordion>

<Accordion title="SKAN 和 AAK 的限制">

* 此对接无法提供实际的广告系列 ID 和广告系列层级的报告。不会填充广告系列、广告组、广告、地理位置和素材的增强字段。
* App Store 上的广告在运行 iOS 11.3 或更高版本的设备和应用中登记在 SKAN 1.0–3.0 版本中，且仅支持点击归因。
* Apple News AAK 衡量支持下载和重新下载。不支持再互动衡量。
* SKAN 数据面板或 SKAN Pull API 中没有 Apple Ads 成本数据。 SSOT 可以包含通过经典 Apple Ads 对接获取的成本。
* Apple News 未包含在 <Anchor target="_blank" href="https://developer.apple.com/documentation/apple-ads-platform-api">Apple Ads Platform API v1</Anchor>（原 Campaign Management API）中。该对接无法提供 Apple News 成本数据。

</Accordion>

<div id="additional-information" />

## 更多信息

<Accordion title="Apple Ads 归因">

Apple Ads 独立于 SKAdNetwork 运作，无论 ATT（App Tracking Transparency）授权状态如何，都能确定性地归因用户。 这意味着，对于归因到 Apple Ads 的用户，您可以使用我们的 <Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model">LTV 归因模型</Anchor>提供的全部功能和衡量能力。

Apple Ads 归因不依赖 IDFA；归因通过设备令牌完成（确定性归因）。

<div id="after-september-1-2026" />

#### 2026 年 9 月 1 日之后

无论 ATT 状态如何，均可获得点击和展示时间。 回溯窗口由广告主设置，AppsFlyer 对该互动应用其最后一次触点归因规则。

<div id="before-september-1-2026" />

#### 2026 年 9 月 1 日之前

点击和展示时间的可用性以及回溯窗口因 ATT 授权状态而异：

| **ATT 授权状态** | **可用的点击/展示时间** | **点击/展示回溯窗口** | **备注** |
| --- | --- | --- | --- |
| 是 | 是 | 由广告主设置 | 使用 AppsFlyer 最后一次触点归因规则 |
| 否 | 否 | 点击：30 天（由 Apple Ads 设置），展示：24 小时 | 不提供点击或展示时间。优先考虑确定性候选 |

</Accordion>

<Accordion title="差异">

AppsFlyer 与 Apple Ads 使用不同的归因逻辑，因此两个平台之间存在差异。 <Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns#归因">Apple Ads</Anchor> 是一个 SRN，通过 API 上报新增激活。

**Apple Ads 通过 API 向 AppsFlyer 上报**

* 广告系列按地理位置汇总。
* 以下数据不会上报：某个广告系列中展示次数不足 100 次的地理位置的展示、点按或成本。
* 在 AppsFlyer 中按地理位置分组时，不会显示数据不可用的地理位置，不可用数据的总计会显示在 N/A 下。

<div id="retargeting-related-discrepancies" />

### 与再营销相关的差异

AppsFlyer 的再营销归因机制使广告主除了获客广告系列之外，还能衡量和分析再营销广告系列。

下图展示了在 Apple Ads 上投放的再营销广告系列（无论再营销控制设置如何）可能出现差异的情形。

**再营销开启时**

 <Image align="center" alt="ASA R Enabled2.jpg" src="https://files.readme.io/0d26cc4844aa97adb793a266cb2a51961a1345e71a24eec305fcc16539d86027-31197524086801.jpg" />

**再营销关闭时**

 <Image align="center" alt="ASA_R_Disabled.png" src="https://files.readme.io/425a0e1e802482a00230d7ceaebdcaa7f74523fb6feb75d60168f94b56886201-31197514618001.png" />

<div id="additional-reasons-for-discrepancies" />

### 其他可能导致差异的原因

下表列出了产生差异的主要原因。

| 差异 | Apple Ads | AppsFlyer |
| --- | --- | --- |
| <span id="differences-related-to-appsflyer-sdk-versions"></span>与 AppsFlyer SDK 版本有关的差异 | 无论 AppsFlyer SDK 版本如何，均统计转化。 | 对于 AdServices，需要 SDK V6.1.3 及以上版本才能正确归因。 |
| <span id="limit-ad-tracking-lat-and-att"></span>限制广告跟踪（LAT）和 ATT | 始终统计转化。<br /><br />如果您的广告系列受年龄和性别限制，LAT 用户将被排除。<br /><br />18 岁以下的 Apple 用户始终为 LAT。 | LAT 转化会归因到自然量。<br /><br />如果实施了 AdServices 且已安装 iOS 14.3+，未授权用户也能被正确归因。 |
| <span id="counting-users"></span>统计用户 | 按下载统计用户 | 按首次打开应用统计用户 |
| <span id="reinstall-a-user-after-installing-the-app-deletes-it-clicks-on-a-search-ad-then-installs-the-app-again"></span>重新安装：用户安装应用后将其删除，点击 Apple 广告，然后再次安装应用 | 计为一次转化（激活） | <ul><li>有 IDFA 时：AppsFlyer 会识别出重新安装，并且不将其计入获客。提示！ 启用再营销后，重新安装会被记录为再营销激活（又称再归因）</li><li>没有 IDFA 时：AppsFlyer 可以依靠 IDFV 判断这是重新安装还是新激活：<ol><li>如果设备上安装了一个或多个同一开发商的其他应用，AppsFlyer 会将 Apple Ads 归因为再归因。</li><li>否则（如果不存在其他应用），AppsFlyer 会将该激活归因给 Apple Ads。</li></ol></li></ul> |
| <span id="click-lookback-window"></span>点击回溯窗口 | 固定 30 天窗口 | 对于 AdServices 返回的、没有点击时间的响应，点击回溯窗口固定为 30 天。 |
| <span id="impression-lookback-window"></span>展示回溯窗口 | 固定 24 小时窗口 | 对于 AdServices 返回的、没有展示时间的响应，展示回溯窗口固定为 24 小时。 |
| <span id="preregistration-click-and-impression-lookback-window-discrepancy"></span>预注册点击和展示回溯窗口差异 |  | 对于 AdServices 返回的、没有点击或展示时间的响应，点击或展示回溯窗口是固定的。<ul><li>**点击**：90 天</li><li>**展示**：61 天</li></ul> |
| <span id="winning-click"></span>获胜点击 | 如果用户有互动并下载了应用，则始终归因给自己。 | 可以查看多个广告平台，并按照最后一次点击方法进行归因 |
| <span id="install-time"></span>激活时间 | 应用下载时间 | 应用首次打开 |
| <span id="time-zone"></span>时区 | 应用商店的本地时区 | UTC 时区或 AppsFlyer 设置中指定的时区 |
| <span id="conversion-data"></span>转化数据 | AppsFlyer 可能需要 5 秒以上才能获知激活由 Apple Ads 带来 | 在 5 秒内完成归因，此时转化数据 API 会做出响应。如果没有收到数据，则响应为自然量。 |
| <span id="cost-data"></span>成本数据 | 上报所有关键词的成本数据 | 在群组数据面板或群组 API 中，不报告包含大写字母的关键词的成本数据。 |
| <span id="geo-locations"></span>地理位置 | Apple Ads 允许广告主按国家和地区定向用户。 Apple Ads 仅支持有限数量的[**国家**](https://searchads.apple.com/storefronts/)。 | AppsFlyer 会根据 IP 地址识别用户的确切地理位置，因此会报告 Apple Ads 中没有的地理位置。<br /><br />提示！身处应用商店实际所在国家时安装的用户，在 AppsFlyer 和 Apple Ads 中的地理位置数据相同 |
| <span id="missing-conversion-payload-for-gender-and-age-targeted-users"></span>按性别或年龄定向的用户缺少转化载荷（自 2026 年 9 月 1 日起适用） | Apple Ads 报告中可能会统计这些转化，即使 Apple 没有为该群体提供归因认领。 | 设置了年龄或性别定向的广告组会返回值为 false 的归因载荷，因此这些用户在 AppsFlyer 中不会归因给 Apple Ads。这可能导致受影响广告组的 Apple Ads 报告的转化多于 AppsFlyer。 |

</Accordion>

<Accordion title="提示">

与 Apple Ads 合作可以让您收集有价值的营销数据，这会影响您针对 iOS 应用在所有媒体渠道上的获客工作。

以下提示可帮助您充分利用 Apple Ads：

| 提示 | 详情 |
| --- | --- |
| <span id="get-keyword-data"></span>获取关键词数据 | Apple Ads 与 AppsFlyer 共享关键词数据。 您可以在原始数据以及 Pivot、留存和群组等分析工具中查看关键词数据。<br /><br />**注意：**<ul><li>获取关键词数据可能会延迟 8-12 小时，在某些情况下可能只包含关键词 ID 而不包含关键词词条</li><li>要获取关键词数据，必须开启成本开关。关键词数据作为[成本对接](/docs/apple-ads-integration-setup#cost-tab)的一部分提供，无需订阅 ROI360。</li></ul>如果 AppsFlyer 中缺少关键词数据，可能是由以下原因造成的：<ul><li>**套餐类型：** Apple Ads 仅向拥有 Apple Ads [高级](https://searchads.apple.com/advanced/)套餐的广告主共享关键词数据。</li><li>**广告系列类型：** 您可以在 Apple Ads 中配置不同的广告系列关键词匹配类型。根据匹配类型，Apple Ads 按以下方式共享关键词：<ul><li>**精确匹配**：用户搜索的确切关键词</li><li>**广泛匹配**：Apple 用于执行搜索的关键词。这些关键词与用户的实际搜索词相近。</li><li>**搜索匹配**：Apple **不**与广告主共享这些关键词。</li></ul></li></ul>**仅使用精确匹配或广泛匹配**搜索广告系列，才能获得完整的关键词数据。 |
| <span id="compare-the-quality-of-users-based-on-keyword-data"></span>基于关键词数据比较用户质量 | 并非所有关键词都一样，即使不同关键词的成本相同，吸引到的用户质量也可能不同。使用留存或 <Anchor target="_blank" href="/marketers/zh/docs/pivot-table-user-metrics">Pivot</Anchor> 报告，找出能让您的 ROI 最大化的关键词。 |
| <span id="analyze-keyword-cost"></span>分析关键词成本 | 当 Apple Ads 关键词广告系列配置为[精确匹配或广泛匹配](/docs/apple-ads-integration-setup#get-keyword-data)时，平台包含汇总的关键词成本数据。 关键词成本数据具有以下特征：<ul><li>历史数据自 2019 年 10 月 13 日起可用。</li><li>维度：<ul><li>日期</li><li>广告系列</li><li>广告组</li></ul></li><li>分析工具：<ul><li><Anchor target="_blank" href="/marketers/zh/docs/cohort-and-retention-dashboard">群组</Anchor></li><li><Anchor target="_blank" href="/marketers/zh/docs/pivot-table-user-metrics">Pivot</Anchor></li><li><Anchor target="_blank" href="/marketers/zh/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor></li></ul></li></ul>**局限性**<ul><li>仅使用所注明的维度来筛选和分组成本数据查询。例如，不要使用地理位置进行筛选或分组。</li></ul>**<span id="h_01M0YZYCC5S0E3HA296KAA0SDZ"></span>示例**<br /><br />**<span id="cohort-example"></span>群组示例**<br /><br />以下示例展示如何设置群组以查看成本和 ROI 信息。<br /><br />**群组设置**<br /><br /><Image alt="CohortRequest.png" src="https://files.readme.io/73004ab25cfff029786ec4601e22a0ac4b02a146141787b51bda1a02d5412330-31197524095377.png" width="327px" /><br /><br />**群组结果表**<br /><br />在下表中显示总成本和群组 ROI<br /><br /><Image alt="CohortTable.png" src="https://files.readme.io/ebceedb82207bdbc7f58daafc0557630ac35a73a11b14d207a7283b93294073d-31197514633233.png" width="429px" /><br /><br />**<span id="pivot-example"></span>Pivot 示例**<br /><br />**Pivot 设置**<br /><br /><Image alt="Pivot_define.png" src="https://files.readme.io/29ad177a5ef681f8358968092005d8ba871f3dd06661a8dea6d186318c08a476-31197524107153.png" width="413px" /><br /><br />**Pivot 结果表**<br /><br /><Image alt="Pivot.png" src="https://files.readme.io/ef9766de2059d0608e8ae6dc063053f2926ffa296e7eca2e13a1bc4171921d2c-31197524111505.png" width="439px" /> |
| <span id="find-the-best-performing-creative-set"></span>找出表现最佳的素材集 | ![creative_sets.png](https://files.readme.io/ef8e38d67121283742dcbd1faef11d94a8ea1c612dc258611e72cbf826d7ef8f-31197524112785.png) <br /><br />测试潜在用户对您所用不同素材集的反应是一种良好做法。表现最佳的素材集转化率最高。 此外，最佳素材集转化的用户互动程度更高。<br /><br />这会影响您所有的 iOS 潜在用户，而不仅仅是 Apple Ads 的潜在用户，因为他们都会进入您在应用商店的应用页面。不过，对于 Apple Ads 激活，AppsFlyer 会在<Anchor target="_blank" href="/marketers/zh/docs/raw-data-field-dictionary">原始数据</Anchor>的 **Ad ID** 参数中标明素材集 ID，让您可以比较不同素材集的表现。 |
| <span id="target-redownloaders"></span>定向重新下载用户 | 您过去的用户可能是您使用 Apple Ads 定向的最佳受众。<br /><br />卸载了您的应用、又因您的 Apple Ads 再营销广告系列而再次安装的用户，在 Apple Ads 中称为 Re-Downloader。 如果重新安装发生在<Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window">再归因窗口</Anchor>内，AppsFlyer 称之为再归因。在所有其他情况下，则视为新激活。<br /><br /> ![ASACGroupID.png](https://files.readme.io/ebdc380f2abc3e9a3b134cd258d90ae32f75b3ee4d9eadde39adbc728daae523-31197514645265.png) |

</Accordion>

<Accordion title="Apple Ads 更新日志">

| 生效日期 | 更新/变更 |
| --- | --- |
| <span id="20260901"></span>2026-09-01 | 自 2026 年 9 月 1 日起：<ul><li>无论 ATT 状态如何，Apple 的 AdServices API 都会为所有 iOS 归因认领添加互动时间戳。 AppsFlyer 使用此时间戳，对这些认领应用广告主配置的回溯窗口和最后一次触点归因规则。</li><li>对于设置了年龄或性别定向的广告组，Apple 将返回值为 false 的归因载荷，这意味着无法对该定向群体进行 SRN 衡量。</li></ul>详情请参阅 Apple 的 AdServices 开发者文档。 |
| <span id="20230207"></span>2023-02-07 | 增强归因参数 `Campaign name`、`Adset name` 和 `Keywords` 仅在启用成本选项卡时可用，与您的订阅套餐无关。  <br /> **这意味着，要让您的数据面板和原始数据报告显示广告系列名称、广告组名称或关键词，必须启用成本选项卡。** |
| <span id="20220216"></span>2022-02-16 | 关键词可通过成本 API 获取。您必须在 Apple Ads 对接页面中启用 API。注意！ 无论您的订阅套餐如何，所有广告主都可以使用该 API。 |
| <span id="20210407"></span>2021-04-07 | Apple Ads 对接：Apple Ads 独立于 SKAdNetwork 运作，并确定性地归因用户。这意味着，对于归因到 Apple Ads 的用户，您可以使用我们的 <Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model">LTV 归因模型</Anchor>提供的全部功能和衡量能力。 |
| <span id="20210307"></span>2021-03-07 | Apple Ads 正在推出 Campaign Management API V4.0。该 API 涉及成本及其他与广告系列相关的数据。对归因没有影响。我们正在采用更新后的 API。您无需执行任何操作。 |
| <span id="20210215"></span>2021-02-15 | 自该日期起，如果您启用 Apple Ads [成本 API](/docs/apple-ads-integration-setup#cost-tab)，可以填充广告系列名称和广告组名称字段。 无论订阅套餐如何，所有广告主都可以使用该 API。 |

Apple Ads 更新和变更

</Accordion>

<Accordion title="Apple Ads 广告系列参数的可用性">

下表显示了归因参数在原始数据报告或数据面板中的可用性。

| 原始数据报告参数 | 可用性 |
| --- | --- |
| 广告系列名称 | 要使此参数可用，您必须在 Apple Ads 对接页面启用[成本](/docs/apple-ads-integration-setup#cost-tab) API。无论订阅套餐如何，所有广告主都可以使用该 API |
| 广告系列 ID | 始终可用 |
| 广告组名称 | 要使此参数可用，您必须在 Apple Ads 对接页面启用[成本](/docs/apple-ads-integration-setup#cost-tab) API。无论订阅套餐如何，所有广告主都可以使用该 API |
| 广告组 ID | 始终可用 |
| 广告 | 目前不可用 |
| 广告 ID | 仅当同时满足以下两个条件时，此参数才可用：<ul><li>用户使用 iOS 15.2 及以上版本</li><li>广告使用</li></ul><Anchor target="_blank" href="https://developer.apple.com/app-store/product-page/">自定义产品页面</Anchor>，且广告系列与以下任一广告展示位置相关：<ul><li>`Today 标签页`</li><li>`搜索结果`</li></ul> |
| 关键词 | 要使此参数可用，您必须在 Apple Ads 对接页面启用[成本](/docs/apple-ads-integration-setup#cost-tab) API。无论订阅套餐如何，所有广告主都可以使用该 API |
| 关键词 ID | 该参数可通过原始数据报告获取。 不过，必须在 Data Locker、Push API 和导出数据中明确选择该参数。对于 Pull API，请将 `keyword_id` 添加到 `&additional_fields` 参数中（<Anchor target="_blank" href="/marketers/zh/docs/pull-api-raw-data#additional-fields">Pull API 调用</Anchor>）。 |
| 关键词匹配类型 | 目前不可用 |

</Accordion>

<Accordion title="汇总高级隐私的影响">

自 iOS 14 起，[ATTrackingManager](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/)（ATT）决定 IDFA 的可用性，而 Apple Ads 控制由 Apple Ads 带来的激活的用户层级归因数据。因此，由 Apple Ads 带来的激活的用户层级数据可用性不受<Anchor target="_blank" href="/marketers/zh/docs/apply-aggregated-advanced-privacy-framework">汇总高级隐私</Anchor>影响。

<div id="after-september-1-2026-1" />

#### 2026 年 9 月 1 日之后

| **ATT 授权状态** | **可用的点击/展示时间** | **点击/展示回溯窗口** | **备注** | **数据可用性** | **IDFA 是否可用** |
| --- | --- | --- | --- | --- | --- |
| 已授权和未授权 | 是 | 由广告主设置 | 使用 AppsFlyer 最后一次触点归因规则 | 用户层级归因数据 | 已授权为是，未授权为否 |

<div id="before-september-1-2026-1" />

#### 2026 年 9 月 1 日之前

点击/展示时间的可用性、回溯窗口和数据可用性因 ATT 授权状态而异：

| **ATT 授权状态** | **可用的点击/展示时间** | **点击/展示回溯窗口** | **备注** | **数据可用性** | **IDFA 是否可用** |
| --- | --- | --- | --- | --- | --- |
| 已授权 | 是 | 由广告主设置 | 使用 AppsFlyer 最后一次触点归因规则 | 用户层级归因数据 | 是 |
| 未授权 | 否 | 点击：30 天（由 Apple Ads 设置），展示：24 小时 | 优先考虑确定性候选。 | 没有点击/展示时间的用户层级归因数据。 | 否 |

</Accordion>

<div id="see-also" />

#### 另请参阅

* <Anchor target="_blank" href="/marketers/zh/docs/apply-aggregated-advanced-privacy-framework">汇总高级隐私框架</Anchor>
* <Anchor target="_blank" href="/marketers/zh/docs/set-up-lookback-windows">回溯窗口详解</Anchor>

<div data-zendesk-anchors="set-up-asa-integration=%E8%AE%BE%E7%BD%AE-apple-ads-%E5%AF%B9%E6%8E%A5 h_01HDPCGMP2CY4B37VM3AT2P114=%E8%AE%BE%E7%BD%AE-apple-ads-%E5%AF%B9%E6%8E%A5 set-up-agencies-and-asa-marketing-partners=%E8%AE%BE%E7%BD%AE%E4%BB%A3%E7%90%86%E5%92%8C-apple-ads-%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4 h_01HDPCGMP3D96BG496G7H97YWP=%E8%AE%BE%E7%BD%AE%E4%BB%A3%E7%90%86%E5%92%8C-apple-ads-%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4 agency-vs-marketing-partner=%E4%BB%A3%E7%90%86%E4%B8%8E%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E5%AF%B9%E6%AF%94 h_01HDPCGMP3YGJEA942DF2YC9P1=%E4%BB%A3%E7%90%86%E4%B8%8E%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4%E5%AF%B9%E6%AF%94 configuring-agencies-and-marketing-partners=%E9%85%8D%E7%BD%AE%E4%BB%A3%E7%90%86%E5%92%8C%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4 h_01HDPCGMP3NQQ76SC32SEC8TS4=%E9%85%8D%E7%BD%AE%E4%BB%A3%E7%90%86%E5%92%8C%E8%90%A5%E9%94%80%E5%90%88%E4%BD%9C%E4%BC%99%E4%BC%B4 configuration-steps-checklist=%E9%85%8D%E7%BD%AE%E6%AD%A5%E9%AA%A4%E6%B8%85%E5%8D%95 h_01HDPCGMP39HE117X4MP25M77W=%E9%85%8D%E7%BD%AE%E6%AD%A5%E9%AA%A4%E6%B8%85%E5%8D%95 advertiser-actions=%E5%B9%BF%E5%91%8A%E4%B8%BB%E9%9C%80%E6%89%A7%E8%A1%8C%E7%9A%84%E6%93%8D%E4%BD%9C h_01HDPCGMP3S3PHHH3F6KZE3SEV=%E5%B9%BF%E5%91%8A%E4%B8%BB%E9%9C%80%E6%89%A7%E8%A1%8C%E7%9A%84%E6%93%8D%E4%BD%9C agency-actions=%E4%BB%A3%E7%90%86%E9%9C%80%E6%89%A7%E8%A1%8C%E7%9A%84%E6%93%8D%E4%BD%9C h_01HDPCGMP3MK61YRMCQA2KA5X2=%E4%BB%A3%E7%90%86%E9%9C%80%E6%89%A7%E8%A1%8C%E7%9A%84%E6%93%8D%E4%BD%9C cost-clicks-and-impressions-data=%E6%88%90%E6%9C%AC%E7%82%B9%E5%87%BB%E5%92%8C%E5%B1%95%E7%A4%BA%E6%95%B0%E6%8D%AE h_01HDPCGMP3AVYYK2X03RF057FN=%E6%88%90%E6%9C%AC%E7%82%B9%E5%87%BB%E5%92%8C%E5%B1%95%E7%A4%BA%E6%95%B0%E6%8D%AE h_01M6XCV1TAD9ZR8QVZYV5N7RGV=skadnetwork-%E5%92%8C-adattributionkit-%E5%AF%B9%E6%8E%A5 h_01M6XCV1TAVKNW9FEPM6J063VE=skan-%E5%92%8C-aak-%E4%BA%92%E6%93%8D%E4%BD%9C%E6%80%A7 additional-information=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01HDPCGMP3BXVASH2YJ9G8AS2C=%E6%9B%B4%E5%A4%9A%E4%BF%A1%E6%81%AF h_01M0YZYCC477D5MMBC6D5BD3MG=2026-%E5%B9%B4-9-%E6%9C%88-1-%E6%97%A5%E4%B9%8B%E5%90%8E h_01M0YZYCC4RRSRWBDAKN6ECV7N=2026-%E5%B9%B4-9-%E6%9C%88-1-%E6%97%A5%E4%B9%8B%E5%89%8D retargeting-related-discrepancies=%E4%B8%8E%E5%86%8D%E8%90%A5%E9%94%80%E7%9B%B8%E5%85%B3%E7%9A%84%E5%B7%AE%E5%BC%82 h_01HDPCGMP4Z9M3QR6QGRR7A8BM=%E4%B8%8E%E5%86%8D%E8%90%A5%E9%94%80%E7%9B%B8%E5%85%B3%E7%9A%84%E5%B7%AE%E5%BC%82 additional-reasons-for-discrepancies=%E5%85%B6%E4%BB%96%E5%8F%AF%E8%83%BD%E5%AF%BC%E8%87%B4%E5%B7%AE%E5%BC%82%E7%9A%84%E5%8E%9F%E5%9B%A0 h_01HDPCGMP4QJ3HYEP7EAYMHRQQ=%E5%85%B6%E4%BB%96%E5%8F%AF%E8%83%BD%E5%AF%BC%E8%87%B4%E5%B7%AE%E5%BC%82%E7%9A%84%E5%8E%9F%E5%9B%A0 h_01HDPCGMP4MF9FBP4WDRHVZ4BR=cohort-example h_01HDPCGMP4EFMZ4FHZ8WBWW9R2=pivot-example h_01M0YZYCC5H6FBKYNEHZA91BSZ=2026-%E5%B9%B4-9-%E6%9C%88-1-%E6%97%A5%E4%B9%8B%E5%90%8E-1 h_01M0YZYCC5QK9A6T9KV2XDSK8P=2026-%E5%B9%B4-9-%E6%9C%88-1-%E6%97%A5%E4%B9%8B%E5%89%8D-1 h_01M0YZYCC5V5N4Z3M3327W2XFT=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
