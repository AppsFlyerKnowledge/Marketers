---
title: Google Ads（AdWords）——为移动应用创建网页广告活动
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
  created_at: '2024-05-16T09:12:15Z'
  edited_at: '2026-11-30T12:11:56Z'
  id: 25096718837137
  locale: zh-cn
  section: Google Ads
  section_id: 6551205645457
  url: https://support.appsflyer.com/hc/zh-cn/articles/25096718837137
---
> **At a glance:** 创建网页广告活动，对 Google Ads 带来的网页到应用转化进行归因

> 📘 **Note**
>
> 本文重点介绍推广移动应用的网页广告系列。如需创建推广 PC 或主机应用的广告活动，请参阅「Google Ads Web——PC 和主机应用对接」。

<div id="overview" />

## 概览

AppsFlyer 支持与 Google Ads（`googleads_int`）对接，用于网页广告活动，并通过 Google Offline Conversion API（OCI）上报广告活动的归因和转化数据。

本文介绍如何在 AppsFlyer 和 Google Ads 中设置移动网页端广告系列，对与 Google 广告互动的网页用户进行定向投放。

这类广告活动的用户路径始于用户点击广告并跳转至落地页。落地页包含 AppsFlyer 智能脚本或智能横幅，用于生成归因链接。

用户点击这些链接后，会跳转至应用商店下载并安装应用。 AppsFlyer 会记录应用安装及后续应用内事件，并通过 OCI 将相关数据上报至 Google Ads。

Google 使用这些数据优化广告定向、衡量表现并构建自定义受众。

<div id="prerequisite" />

### 前期准备

启用网页广告活动的 Google Ads 对接前，请确保您已拥有：

* 一个移动应用
* 一个 AppsFlyer 账户
* AppsFlyer <Anchor target="_blank" href="/marketers/zh/docs/user-management">具备适当角色或权限的用户</Anchor> 以及对相关应用的访问权限

<div id="create-a-google-ads-web-campaign" />

### 创建 Google Ads 网页广告活动

本文介绍如何借助 AppsFlyer，在 Google Ads 中为移动应用、PC 应用和游戏主机应用设置网页广告活动。设置过程包括配置 Google Ads 与 AppsFlyer 的对接，以及设置广告活动的归因链接。

* [在 AppsFlyer 中设置 Google Ads 对接](#在-appsflyer-中创建-google-ads-对接) （必须完成）
* [在 Google Ads 中设置 Google Ads 对接](#在-google-ads-中创建网页广告活动) （必须完成）

第一步是通过 Google Ads 与 AppsFlyer 的对接设置归因链接；完成后，第二步是创建落地页。在落地页上，OneLink Smart Script 或智能横幅会利用归因链接生成行动号召按钮，引导用户前往应用商店。

* [使用 OneLink Smart Script 创建落地页](#使用-onelink-smart-script-创建落地页) （可选）
* [使用 OneLink 智能横幅创建落地页](#使用-onelink-智能横幅创建落地页) （可选）

<div id="create-a-google-ads-integration-in-appsflyer" />

## 在 AppsFlyer 中创建 Google Ads 对接

首先启用网页广告活动的 Google Ads 对接，然后设置 AppsFlyer 向 OCI 发送的回传。

<Accordion title="1. 启用 Google Ads 网页广告系列对接">

1. 在 AppsFlyer 的侧边菜单中，前往 **协作** > **Partner Marketplace**。
2. 搜索并选择 **Google Ads Web**。
3. 点击 **设置对接**。随后，您将进入 **Active Integrations** 设置页面。
4. 在 **对接** 选项卡中，开启 **合作渠道** 开关。**注意：** 只要您仍与渠道合作，就必须保持此开关处于开启状态（<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">已激活</Anchor>）。
5. 关闭 **Advanced Privacy** （如果您要设置 iOS 应用对接）。

> 📘 **Note**
>
> 在下方步骤中登录 Google 并允许 AppsFlyer 获取 Token 后，**缺少 Token** 错误信息便不再显示。如果登录后错误仍然存在，请确认您的 Token 具备所需权限。

1. 在 **首次打开转化 ID** 字段中，输入您在 Google Ads 中设置的 `First open` 转化操作的 ID。如需查找该 ID，请前往 Google Ads，打开 **First open** 转化操作页面中的 **Details** 选项卡。然后，从页面 URL 中复制 `ctid=*` 查询参数的值。例如，如果 `ctid=123456789`，请将 `123456789` 输入到 **首次打开转化操作 ID** 框中。

   <Image align="center" alt="" src="https://files.readme.io/0bbe655051204d8902b82f2f8d8b12f183ef40f9e84c542972db767707d75a9d-26324053660177.png" />

> 👍 **Tip**
>
> 如果您尚未在 Google Ads 中设置「First open」操作，可以先输入一个临时占位值，待该操作完全设置完成后再更新。

1. 输入您的 **客户 ID**。您可以从 Google Ads Manager 中获取：
   1. <span class="af-ol-a"></span>登录您的 Google Ads 账号。
   2. 点击右上角的 Google 账号图标，然后向下滚动，找到显示的客户 ID。
2. 如果您使用多个 Google Ads 账号为应用投放广告活动，则必须使用经理账号（MCC）的客户 ID，才能跨账号追踪转化。将 **MCC ID**（而非某个具体账号的客户 ID）分别粘贴到 **客户 ID** 和 **MCC 客户 ID** 文本框中（两个文本框填写相同的 ID）。   
   如果您只使用一个 Google Ads 账号投放广告，只需将该账号的 ID 粘贴到 **客户 ID** 文本框中，并将 **MCC 客户 ID** 文本框留空。详情请见 <Anchor target="_blank" href="https://support.google.com/google-ads/answer/3061730?sjid=4528491462900554442-NC">Google 提供的 MCC 账号配置说明</Anchor>。
3. 点击 **允许**。

</Accordion>

<Accordion title="2. 开启浏览型归因">

对于使用启用了 [智能脚本](#set-up-a-smart-script-crossplatform-landing-page) 或 [智能横幅](#set-up-a-smart-banners-landing-page) 的落地页的 Google Web 广告系列，AppsFlyer 支持浏览型归因。即使用户没有直接点击广告，也可以通过概率建模 (PMOD)，将广告曝光触发的应用激活归因至该次曝光。

用户看到 Google 广告并访问启用了 [智能脚本](#set-up-a-smart-script-crossplatform-landing-page) 或 [智能横幅](#set-up-a-smart-banners-landing-page) 的落地页后，AppsFlyer 可以将后续的应用激活（包括跨平台）归因至最初的网页曝光。

在可用的情况下，AppsFlyer 会在发往 Google 的回传中包含 `gclid`。

**启用浏览型归因：**

1. 在 AppsFlyer 侧边栏中，依次打开**协作** > **渠道对接 > 活跃对接** > **Google Ads Web**
2. 在**对接**选项卡中，向下滚动到**激活归因**部分。
3. 打开**浏览型激活归因**开关。
4. **[可选]** 打开 **跨平台归因具有同等优先级** 开关，并设置回溯窗口。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/set-up-cross-platform-links-for-multi-device-campaigns#step-3-enable-equal-priority-for-crossplatform-impressions">为跨平台曝光启用同等优先级</Anchor>。
5. 打开**归因**选项卡。
6. 向下滚动到**浏览型归因**部分，设置所需的**浏览型归因回溯窗口**（最长 24 小时）。
7. 点击**保存对接**以应用更改。

</Accordion>

<Accordion title="3. 开启高级匹配数据共享">

高级匹配数据共享按渠道和应用分别控制，您必须为 Google Ads Web 单独开启此功能。

开启后，如果您发送的事件数据中包含这些字段，则会与 Google OCI 共享哈希标识符，例如经过哈希处理的 email 地址或电话号码。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">高级匹配数据共享</Anchor>。

要开启高级匹配数据共享，请按以下步骤操作：

1. 在 AppsFlyer 侧边栏中，依次前往**协作** > **渠道对接** > **活跃对接**。
2. 搜索并选择 **Google Ads Web**。
3. 在**对接**选项卡中，开启**高级匹配数据共享**。
4. 点击**保存对接**。

</Accordion>

<Accordion title="4. 应用内事件回传">

目前，只有应用激活事件会触发通过 OCI API 向 Google Ads for Web 自动发送默认回传。对于其他类型的事件，您可以将 AppsFlyer 事件映射到 Google Ads 转化操作 ID，从而创建自定义回传（「转化操作」是 Google Ads 对归因事件的称谓）请咨询 Google Ads 账户经理，了解需要映射到 AppsFlyer 事件的 Google Ads Web 事件。

1. 打开 **应用内事件回传**开关。
2. 如有需要，请设置 应用内事件回传窗口（有关应用内事件回传窗口的一般配置说明，请参阅 <Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#应用内事件回传窗口期">这篇文章</Anchor>）。
3. 点击 **添加事件** ，将 SDK 事件或服务器到服务器事件添加到列表中。
4. 在 **AppsFlyer 事件** 列中，从下拉框中选择事件名称。 AppsFlyer 从已对接到您应用的 SDK 或服务端到服务端事件中获取事件名称。
5. 在 **映射到渠道事件** 列， 您必须将 AppsFlyer 事件映射到对应的 Google 转化操作 ID。在执行此操作之前，您需要先在 Google Ads 中设置所需的 Google 转化操作。如需了解如何在 Google Ads 中设置转化操作，请参阅 [创建自定义转化操作。](#h_01J1MPPMW4KMSXAR903P534X65)

   **要在 Google Ads 中查找转化操作 ID，请按以下步骤操作：**

   1. <span class="af-ol-a"></span>前往 Google Ads。
   2. 打开您要映射的转化操作页面。
   3. 打开 **Details** 选项卡。
   4. 从页面 URL 中，复制 `ctid=*` 查询参数的值。
   5. 返回 AppsFlyer。
   6. 将其粘贴到 **映射到渠道事件** 列中。例如，如果参数为 `ctid=123456789`，请粘贴 `123456789`。
6. 在**用户来源**列中，选择**仅此渠道**或**所有媒体渠道，包括自然流量**。**注意：** 只有开启<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">进阶匹配数据共享</Anchor>，且事件包含已进行哈希处理的 email 地址或电话号码，才会发送不归因给任何渠道的事件。
7. 在 **回传内容** 列中，选择是否在回传中发送所有事件参数，包括事件中的收入值（如有）。
8. 【可选】点击 **添加条件** 图标 以 <Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#带条件的应用内事件回传">设置条件</Anchor> 用于事件。
9. 点击 **保存对接**。
10. 【可选】保存对接后，您可以留在配置页面，将其他应用也与该渠道对接：
    1. <span class="af-ol-a"></span>点击页面左上角渠道名称下方的应用名称，打开应用列表。
    2. 从下拉列表中选择其他应用。
    3. 为所选应用重复执行 对接步骤 。

</Accordion>

<Accordion title="5. 配置 OneLink 模板">

为 Google Ads 广告活动创建 OneLink 归因链接前，您需要先配置模板。然后，您可以根据该模板创建 OneLink 归因链接，并将其用作 Google 追踪模板 URL。

> 📘 **Note**
>
> 以下步骤介绍如何为使用智能脚本的 Google 网页广告活动创建 OneLink 模板。如需了解如何设置 OneLink 模板，请参阅「OneLink 模板」文章中的「如何创建 OneLink 模板」部分。

1. 在 **新建模板** 或 **编辑模板** 页面的 **跳转** 部分，配置以下设置：
   * **未安装应用时** > **跳转到**：选择所需选项。您在此处设置的跳转值会被您放置在 Google 追踪模板中的跳转参数 ( <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_android_url">`af_android_url`</Anchor>, <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_ios_url">`af_ios_url`</Anchor> ) 的 `{lpurl}` 值覆盖；请参阅 [设置追踪模板 URL](#设置追踪模板-url)。
   * **已安装应用时**：请确保 **不要** 设置 Universal Links、URI scheme 或 All Links 来启动应用，因为 Google 除跳转到 Final URL 外，不允许任何其他跳转。
   * **在电脑网页端点击链接时** > **跳转到**：选择所需选项。您在此处设置的跳转值会被您放置在 Google 追踪模板中的跳转参数（<Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_web_dp">`af_web_dp`</Anchor>）的 `{lpurl}` 值覆盖，请参阅 [设置追踪模板 URL](#设置追踪模板-url)。
2. 点击 **创建模板**。

</Accordion>

<div id="create-a-web-campaign-in-google-ads" />

## 在 Google Ads 中创建网页广告活动

在 Google Ads 中执行以下步骤。

<Accordion title="1. 设置广告活动类型、投放目标和业务目标">

Google Ads 会根据您在此处选择的广告活动类型、投放目标和业务目标，设置合适的出价策略并优化广告系列表现。

1. 登录 Google Ads 并创建广告活动。
2. 选择广告活动的投放目标。

   <Image align="center" alt="" src="https://files.readme.io/90063f7fe5a363ed498271148c4165969cc63c708a73ab25363d2263a79b0828-26324053661201.png" />
   * 除「应用推广」外，所有目标均适用（「应用推广」仅适用于移动应用广告活动）。
   * 建议您将「Sales」广告活动目标设为优化特定应用内事件。
3. 选择转化目标。

   <Image align="center" alt="" src="https://files.readme.io/5ca0a0425af24d5926dc0a7a3529632e22bd140423e87c026ff1527e7a0341b3-26324096257169.png" />
   * 默认情况下，您会看到账户层级预定义的投放目标。您可以保留这些目标，也可以移除与您的广告活动无关的目标。
   * 如果您没有看到希望 Google 用于优化的目标，

     请<Anchor target="_blank" href="/marketers/zh/docs/google-ads-web-integration-for-pc-and-console-apps#creating-conversion-actions-and-goals">创建自定义转化操作和目标</Anchor>。
   * 您还可以在「转化」页面中编辑预定义目标。
4. 选择广告活动类型。

   <Image align="center" alt="" src="https://files.readme.io/14daea1c1edf92854e21d0a4c5d34372a4e062d68a4613967bb4f40d0d1e720f-26324053659281.png" />
   * 除「购物」外，所有广告活动类型均适用。「购物」要求提供商品目录，且仅适用于已验证的域名。

</Accordion>

<Accordion title="2. 创建自定义转化操作">

接下来，您必须在 Google Ads 中为[在 AppsFlyer 中设置的每个应用内事件](#h_01J1MPPMW34GG0EPDWYXA7383C)创建对应的转化操作。创建转化操作后，您需要复制新建操作的 ID，并将其映射到 AppsFlyer 应用内事件。

如需创建自定义 Google Ads 转化操作和目标，请按以下步骤操作：

1. 在 Google Ads 账户概览页面中，从侧边菜单选择**目标 > 转化 > 摘要**。
2. 点击 **+ 新建转化操作**。
3. 选择**线下转化**作为转化操作的数据来源。
4. 从转化类型列表中选择**导入**，然后选择以下任一选项：

   * **使用 API 或上传文件手动导入 > 追踪点击带来的转化**。

   或

   * **CRM、文件或其他数据源 > 追踪点击带来的转化，**并在**数据源**下选择**跳过此步骤，稍后设置数据源**。
5. 点击**继续**。
6. 在**转化目标**中，选择一个转化操作类别。
7. 在**输入转化名称**中，输入转化操作的名称。

> ❗️ **Warning**
>
> 如需将 Offline Conversions API 与 GBRAID/WBRAID（以及 GCLID）搭配使用，请确保转化操作中的**计数**字段设置为**每次**（默认值），而非**一次。**

1. 输入**转化名称**，然后点击**添加**。**注意**：如果您只想让广告活动针对单个操作进行优化，请在该类别中仅包含这一个操作。例如，如果您希望广告活动针对 **First open** 转化操作进行优化，请确保它是所在类别中的唯一操作。之后，您在创建广告活动时，即可将该类别选为用于效果优化的转化目标。
2. 点击<strong>保存并继续，</strong>然后点击**完成**，无需设置数据源。您新建的转化操作最初可能显示为「不活跃」，一旦发送了实际数据，就会变为「活跃」。
3. 要将新的转化操作映射到 AppsFlyer 回传事件，请先获取新转化操作的 ID。在转化目标的**摘要页面**中，点击您创建的转化操作，然后从该转化操作页面的 URL 中复制 `ctid=*` 查询参数的值。

   <Image align="center" alt="" src="https://files.readme.io/0bbe655051204d8902b82f2f8d8b12f183ef40f9e84c542972db767707d75a9d-26324053660177.png" />
4. 在 AppsFlyer 中，将 `ctid` 值粘贴到您希望 Google 针对其进行优化的回传事件的**映射到渠道事件**列中；请参阅：[应用内事件回传](#h_01J1MPPMW34GG0EPDWYXA7383C)。

</Accordion>

<Accordion title="3. 设置广告活动 URL">

Google Web Ads 广告活动每次互动都会使用两个 URL：Final URL 和追踪模板 URL。用户点击广告时，这两个 URL 会同时触发，Google 将此功能称为并行追踪（Parallel Tracking）。有关并行追踪的更多信息，请参阅 <Anchor target="_blank" href="https://support.google.com/google-ads/answer/7544674?hl=en">Google 文档</Anchor>。

<div id="set-the-final-url" />

#### 设置 Final URL

Google <Anchor target="_blank" href="https://support.google.com/google-ads/answer/6080568?sjid=9660882197247124000-EU">对 Final URL 的定义</Anchor>为「用户点击广告后到达的、您网站上网页的 URL 地址。也称为『落地页』。」

**设置 Final URL 的步骤**

1. 在 Google Ads 中，打开**广告活动** > **广告**页面。
2. 在广告所在行中，点击编辑图标。

   <Image align="center" alt="" src="https://files.readme.io/e6b834a0e105324c5b9e4105a5ce7e1f47fa7c00fcf2aee29b6b0e96763150f1-26324098055057.png" />
3. 在 **Final URL** 中，输入网页落地页的 URL。

> ❗️ **Warning**
>
> Final URL 不能是 AppsFlyer URL（OneLink 或单平台归因链接），否则可能导致您的广告活动被拒绝。请仅使用不含任何跳转的直接网址，例如网页 URL、Google Play 商店 URL 或 App Store URL。

1. 这必须是您希望将用户跳转到的最终网页位置。它可以是：
   * **落地页 URL**，指向提示用户点击 CTA 按钮、从 Google Play、App Store 或任何其他应用商店下载应用的页面。落地页包含智能脚本或智能横幅，可自动生成 CTA 按钮的 URL。了解[如何使用智能脚本创建落地页](#使用-onelink-smart-script-创建落地页)或[使用智能横幅创建落地页](#使用-onelink-智能横幅创建落地页)。

     您可以将 AF 归因参数添加到 Final URL 中，并将其映射到 Google ValueTrack 参数，例如 `af_c_id={campaignid}`。用户点击 Google 广告并加载落地页后，智能脚本或智能横幅即可将这些参数复制到落地页的传出 URL 中。如需了解可用的 ValueTrack 参数，请参阅 [Google 文档](https://support.google.com/google-ads/answer/6305348?sjid=9660882197247124000-EU#zippy=%2Cfinal-url-tracking-template-or-custom-parameter)。

     例如：

     ```
     https://example.com?product=1234&af_c_id={campaignid}
     ```
   * **应用商店 URL**，例如 App Store 或 Google Play。

> ❗️ **Warning**
>
> 假设您将商店 URL 用作 Final URL。向 AppsFlyer 发送归因和自定义参数信息的唯一方式，是将 AF 参数插入追踪模板 URL 并完成映射。

*
  ```
  https://play.google.com/store/apps/details?id=.com.app.id&hl=en&gl=US&referrer={gclid}&gclid={gclid}&campaignid={campaignid}
  ```
* **应用 APK 文件的直接下载链接**，适用于您希望用户直接下载应用而无需跳转至商店的情况。

<div id="set-the-tracking-template-url" />

#### 设置追踪模板 URL

由于 Google Ads 默认使用并行追踪，追踪模板 URL（此处为 AppsFlyer 归因链接）会在后台加载，点击也会被记录到 AppsFlyer。追踪模板 URL 并非必须使用，尤其是在使用智能横幅或智能脚本时，请参阅本文中的[将追踪模板 URL 与智能脚本或智能横幅配合使用](#将追踪模板-url-与智能脚本或智能横幅配合使用)。

1. 在 Google Ads 中，打开**广告活动** > **广告活动**页面。在广告活动所在行中，点击设置图标。

   <Image align="center" alt="" src="https://files.readme.io/ec6503cfb3ff185448f13897240e0eadd7f10fc3678ffa85b4d52d2393b01ca4-26324098054033.png" />
2. 展开**设置** > **其他设置** > **广告活动 URL 选项**

   <Image align="center" alt="" src="https://files.readme.io/4959b4129749ff282ee3818c3b5724ac2ed3b1d033d06f8557329cafa812720f-26324053658641.png" />
3. 在**追踪模板**中，使用以下内容（基础 URL + 跳转参数）：
   * **基础 URL**：根据广告点击的目标位置设置基础 URL：
     * 如果广告点击的目标位置是 Google Play 或 App Store，请使用**单平台归因链接**（见下方示例）。
     * 如果广告点击的目标位置是网页，请使用 **OneLink 归因链接**（见下方示例）。

> ❗️ **Warning**
>
> 如果您的 Final URL 直接指向 Google Play 商店或 App Store（已知用户平台），请在追踪模板 URL 中使用单平台归因链接。在这种情况下使用 OneLink URL 会导致 Google 返回「Tracking call unsuccessful」错误。

* **PID 参数：** 添加必需的 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#pid">`pid`</Anchor>`=googleads_int` 参数。

> 👍 **Tip**
>
> 为简化广告活动分析，请在广告活动名称中加入活动类型（网页或移动端）作为前缀或后缀，例如 campaign-name\_web

* **站点 ID 参数：** 添加必需的 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_siteid">`af_siteid`</Anchor> 参数。您可以为其手动赋予任意值。
* **广告活动名称参数：** 添加必需的 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#c">c</Anchor> 参数并手动为其赋值（此参数没有对应的 ValueTrack 参数）。
* **强制透明参数**：添加必需的 `af_force_transparent=true` 参数。该参数旨在增强跳转行为的安全性，并确保您的设置符合 Google 的要求。请注意，如果未添加该必需参数，Google 可能会拒绝您的广告。
* **OneLink 归因链接的跳转参数：** 为使并行追踪按预期运行，请按以下任一组合设置 AF 跳转参数：
  * 参数 `af_android_url`、`af_ios_url` 和 `af_web_dp` 必须设置为 Google ValueTrack 参数 `{lpurl}`。**重要提示：** 请确保这三个参数均已填写，以保证归因链接在所有场景下都能正常运行。  
    **或**
  * `af_r` 参数必须设置为 Google ValueTrack 参数 `{lpurl}`。
* **单平台归因链接的跳转参数：** 为使并行追踪按预期运行，请将 `af_r` 参数设置为 Google ValueTrack 参数 `{lpurl}`。

> ❗️ **Warning**
>
> 为符合 Google 的要求，请确保 `{lpurl}` 的值是有效的跳转 URL：
>
> * 使用 HTTPS 协议。
> * 必须经过 URL 编码。
> * URL 域名已包含在您的跳转允许列表中。

* **映射到 Google ValueTrack 参数的 AppsFlyer 归因参数**，例如 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_c_id">`af_c_id`</Anchor>`={campaignid}`。如需了解可用的 ValueTrack 参数，请参阅 [Google 文档](https://support.google.com/google-ads/answer/6305348?sjid=9660882197247124000-EU#zippy=%2Cfinal-url-tracking-template-or-custom-parameter)。
* 请勿包含以下任何参数。包含这些参数的请求在并行追踪流程中不受支持，将被拒绝：
  * `af_dp`
  * `af_android_store_csl`
  * `af_ios_store_cpp`
  * `af_og_title`
  * `af_og_description`
  * `af_og_image`
* 请勿包含任何会更改跳转参数 `{lpurl}` 值的参数。其中包括 `af_base_params_forward` 和 `af_param_forwarding`。

> 📘 **Note**
>
> 有关追踪模板 URL 的其他限制，请参阅本文档中的「特性与限制」部分

<div id="google-tracking-template-url-examples" />

#### Google 追踪模板 URL 示例

Google 追踪模板 URL 中 **OneLink** 的示例：

```
https://subdomain.onelink.me/aAB1?pid=googleads_int&af_force_transparent=true&af_android_url={lpurl}&af_ios_url={lpurl}&af_web_dp={lpurl}&c=summer_sale24&af_siteid=123456&af_c_id={campaignid}&af_adset=sum24A&af_adset_id={adgroupid}&af_sub1={gclid}&af_sub2={gbraid}
```

Google 追踪模板 URL 中**单平台链接**的示例：

```
https://app.appsflyer.com/id1510557250?pid=googleads_int&af_force_transparent=true&c=examplecamp&af_siteid=123456&af_adset=exampleadset&af_adset_id={adgroupid}&af_c_id={campaignid}&af_ad_id={creative}&af_click_lookback=7d&af_r={lpurl}
```

<div id="using-the-tracking-template-url-with-smart-script-or-smart-banners" />

#### 将追踪模板 URL 与智能脚本或智能横幅配合使用

当广告跳转到使用智能脚本或智能横幅的落地页时，您无需在追踪模板 URL 中填入 AppsFlyer 归因链接。这是因为这些工具会自动创建归因链接，用户点击落地页 CTA 按钮时，该链接会在 AppsFlyer 中被记录。不过，对于是否将追踪模板 URL 字段留空，需要权衡以下利弊：

* 如果您**不填入**追踪模板 URL 的归因链接，则可能会遗漏这样的激活：用户点击了广告，但没有点击落地页上的任何 CTA 按钮。如果用户在回溯窗口期内直接前往应用商店下载应用，后续的激活将无法归因。
* 如果您在追踪模板 URL 中**填入**归因链接，而用户点击广告后又点击了落地页上的 CTA 按钮，则会记录两次点击而非一次，这可能会影响转化率数据。

</Accordion>

<div id="create-a-landing-page-with-onelink-smart-script" />

## 使用 OneLink Smart Script 创建落地页

**用户路径：** 用户点击 Google 广告后，会被引导至您的移动网站。用户会进入一个带有 CTA 按钮的页面，引导其下载您的应用。点击按钮后，用户会被跳转至应用商店。

<Accordion title="端到端数据流">

W2A 智能脚本使用场景包含以下阶段：

<Image align="center" alt="" src="https://files.readme.io/95b5a593eba3bc0bafb629bb8a27d83c077d5815a79897c004f8f085fa8e953b-25646834953105.png" />

1. 用户点击 Google 广告后，Google 会自动在 Final URL 后附加以下内容：
   * 适用于 Android 设备以及 iOS 设备上已同意授权用户的 `gclid` 参数。
   * 适用于 iOS 设备上未同意授权用户的 `gbraid` 和 `wbraid`。
   * 广告的 Google 追踪模板 URL 中设置的所有查询参数（跳转参数除外）。
2. Final URL 会将用户跳转至落地页。
3. 与此同时，广告的 Google 追踪模板 URL（同样包含自动附加的 `gclid`、`gbraid`、`wbraid` 以及 `pid=googleads_int` 参数）会在后台触发，点击随即被记录到 AppsFlyer。
4. 落地页加载时，智能脚本会向 AppsFlyer 触发一个曝光事件，其中包含传入的 URL 参数。该曝光可为落地页启用浏览型归因。如需了解曝光和浏览型归因，请参阅<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">创建自定义曝光 URL</Anchor>。
5. 智能脚本会根据传入的 URL 参数（包括 `gclid`、`gbraid` 和 `wbraid` 参数），为页面上的 CTA 按钮生成传出 URL。这些按钮可跳转至：
   * 通过 OneLink 归因链接跳转至 Google Play 和 App Store。
   * 多个平台的商店（例如 CTV、Epic 和 Steam）。在此场景下，智能脚本会为每个平台生成传出的单平台归因链接，指向指定平台的商店。
   * 将 APK 文件下载到用户设备。
6. 用户点击 CTA 按钮后，该点击会被触发并记录在 AppsFlyer 中。
7. 用户被跳转至商店并下载应用。
8. 用户打开应用时，AppsFlyer 会记录激活事件。
9. AppsFlyer 会基于概率建模对该激活进行归因；如果存在 [install referrer](https://www.appsflyer.com/glossary/install-referrer/)，则进行确定性归因。
10. 系统会生成包含 `gclid`（或 `gbraid` 和 `wbraid`）及其他事件参数的回传，并通过 OCI API 发送至 Google Ads。 Google Ads 使用 `gclid` 或 `gbraid` 和 `wbraid` 参数来识别具体的点击，其他参数则有助于优化广告活动。

</Accordion>

<Accordion title="设置智能脚本落地页">

要为 Google 网页广告活动设置智能脚本，请执行以下步骤：

1. 创建智能脚本。

> 📘 **Note**
>
> 以下说明重点介绍使用智能脚本设置 Google 网页广告活动所需的步骤。如需了解如何设置智能脚本广告活动的完整指南，请参阅「OneLink Smart Script V2 设置」文章中的「如何创建 OneLink Smart Script」部分。

1. 请确保所有相关的 URL 参数（之后由智能脚本捕获）均已附加到传入 URL 中。如需查看附加到传入 URL 的参数，请打开 Google Ads，检查在创建 Final URL 或追踪模板 URL 时设置的 URL 参数；请参阅：[设置广告活动 URL](#h_01J1MPPMW44NGXN55SFD16Z4HE)。
2. 将广告活动所需的传入 URL 参数映射到用户点击 CTA 按钮时将发送至 AppsFlyer 的传出 URL 参数：
   * **PID**：请确保智能脚本从传入 URL 中获取 `pid=googleads_int` 参数值，并将其映射到传出 URL 中的对应参数。
   * **GCLID**：`gclid` 参数对于成功向 Google Ads 发送应用内事件回传至关重要。传出 URL 中 GCLID 参数的映射方式取决于您的智能脚本版本：
     * 2.8.1 及以上版本：当传入 URL 中存在 `gclid` 参数时，该参数会自动转发到传出 URL 参数，无需手动映射。
     * 2.8.0 及以下版本：必须在**智能脚本**页面的 **URL 参数映射**部分手动映射 `gclid` 参数：
       1. 在**映射对象**中，选择**自定义参数**。
       2. 在**传出 URL 参数**和**传入 URL 参数**中输入 **gclid**。
   * **GBRAID** 和 **WBRAID**：`gbraid` 和 `wbraid` 参数对于向 Google Ads 成功发送未同意授权的 iOS 设备用户的应用内事件回传至关重要。传出 URL 中 `gbraid` 和 `wbraid` 参数的映射方式取决于您的智能脚本版本：
     * 2.9.0 及以上版本：当传入 URL 中存在 `wbraid` 和 `gbraid` 参数时，这些参数会自动转发到传出 URL 参数，无需手动映射。
     * 2.8.1 及以下版本：必须在**智能脚本**页面的 **URL 参数映射**部分手动映射 `wbraid` 和 `gbraid` 参数：
       1. 在**映射对象**中，选择**自定义参数**。
       2. 在**传出 URL 参数**和**传入 URL 参数**中输入 **wbraid**。
       3. 请对 `wbraid` 参数重复上述步骤。

> 📘 **Note**
>
> 要使传入的 gclid、gbraid 和 wbraid 参数显示在 AppsFlyer 原始数据报告中，必须将它们分别映射到专用的传出 af\_sub[1-5] 参数（此外还需映射传出 URL 的 gclid、gbraid 和 wbraid 参数）。

</Accordion>

<Accordion title="设置智能脚本跨平台落地页">

对于非跨平台落地页，营销人员通常通过 AppsFlyer 智能脚本页面自动生成智能脚本。但对于跨平台落地页，则由开发人员根据营销人员提供的参数创建脚本。

要为 Google 网页广告活动设置智能脚本，请执行以下步骤：

1. 为跨平台归因启用您的 OneLink 模板；请参阅 <Anchor target="_blank" href="/marketers/zh/docs/set-up-cross-platform-links-for-multi-device-campaigns#创建或编辑onelink模板用于跨平台归因">为跨平台归因创建或编辑 OneLink 模板</Anchor>。
2. 请确保所有相关的 URL 参数均已附加到传入 URL 中。如需查看附加到传入 URL 的参数，请打开 Google Ads，检查在创建 Final URL 或追踪模板 URL 时设置的 URL 参数；请参阅：[设置广告活动 URL](#h_01J1MPPMW44NGXN55SFD16Z4HE)。
3. 为每个传入参数确定要映射到的传出参数。例如，传入 URL 中的 `af_site_id` 将映射到传出 URL 中的 `af_site_id`。
4. 为不能为空的必需传出参数确定默认值。
5. 向您的开发人员发送以下信息：
   * 您的传入-传出参数映射。开发人员将创建一个脚本，根据传入-传出参数映射生成传出的直接 URL。
   * 各参数的默认值。只要没有对应的传入 URL 参数值，脚本就会使用默认值填充传出 URL 参数。
   * 如果使用 OneLink 归因链接，请向您的开发人员提供域名和模板 ID。开发人员会据此创建传出的 OneLink URL。例如：`your_brand.onelink.me/A1b2`，或品牌域名示例：`click.yourbrand.com/A1b2`
   * 向您的开发人员发送以下 Dev Hub 链接：
     * [说明和代码示例](https://dev.appsflyer.com/hc/docs/create-direct-click-url)，介绍如何创建指向非移动平台的传出直接 URL。
     * 创建跨平台落地页的[演示和说明](https://appsflyersdk.github.io/appsflyer-sample-app-smartscript-demo-page/)。
   * 当传入 URL 中存在 `gclid` 参数时，该参数会自动转发到传出 URL 参数，无需手动映射（自智能脚本 2.8.1 版本起）。您的开发人员仍可选择将 `gclid` 映射到某个 `af_sub` 参数，使其可在原始数据报告中获取；请参阅 Google Ads GCLID。

</Accordion>

<div id="create-a-landing-page-with-onelink-smart-banners" />

## 使用 OneLink 智能横幅创建落地页

**用户路径：** 用户点击 Google 广告后，会被引导至您的移动网站。用户进入页面后，会显示一个带有 CTA 的智能横幅，引导其前往应用商店下载应用。

<Accordion title="端到端数据流">

1. 用户点击 Google 广告后，Google 会自动在 Final URL 后附加以下内容：
   * 适用于 Android 设备以及 iOS 设备上已同意授权用户的 `gclid` 参数。
   * 适用于 iOS 设备上未同意授权用户的 `gbraid` 和 `wbraid`。
   * 广告的 Google 追踪模板 URL 中设置的所有查询参数（跳转参数除外）。
2. 与此同时，广告背后的 Google 追踪模板 URL（包含自动附加的 `gclid` 参数和 `pid=googleads_int` 参数）会在后台触发，点击随即被记录到 AppsFlyer。
3. 落地页加载时，智能横幅会向 AppsFlyer 触发一个<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">曝光</Anchor>事件，其中包含传入的 URL 参数。该曝光可为落地页启用浏览型归因。如需了解曝光和浏览型归因，请参阅<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#create-a-custom-impression-url">创建自定义曝光 URL</Anchor>。
4. 智能横幅会根据传入参数（包括 `gclid` 参数），为横幅上的 CTA 按钮生成传出 URL。智能横幅只能生成基于 OneLink 的链接。
5. 用户点击智能横幅的 CTA 按钮后，该点击会被触发并记录在 AppsFlyer 中。
6. 用户被跳转至商店并下载应用。
7. 用户打开应用时，AppsFlyer 会记录激活事件。
8. AppsFlyer 会基于概率建模对该激活进行归因；如果存在 [install referrer](https://www.appsflyer.com/glossary/install-referrer/)，则进行确定性归因。
9. 系统会生成包含 `gclid` 和其他事件参数的回传，并通过 OCI API 发送至 Google Ads。 Google 使用 `gclid` 参数来识别具体的点击，其他参数则有助于优化广告活动。

</Accordion>

<Accordion title="设置智能横幅落地页">

> 📘 **Note**
>
> 以下说明重点介绍使用智能横幅设置 Google 网页广告活动所需的步骤。如需了解如何设置智能横幅广告活动的完整指南，请参阅「智能横幅——移动网页到应用（面向营销人员）」文章中的「设置」部分。

要为 Google 网页广告活动设置智能横幅，请执行以下步骤：

1. 创建智能横幅。如需查看说明，请参阅<Anchor target="_blank" href="/marketers/zh/docs/smart-banners-mobile-web-to-app-for-marketers#设置">设置部分</Anchor>（位于<Anchor target="_blank" href="/marketers/zh/docs/smart-banners-mobile-web-to-app-for-marketers">智能横幅——移动网页到应用（面向营销人员）</Anchor>文章中）。
2. 请确保传入 URL 中包含以下内容：
   * 传入 URL 中包含 `pid=googleads_int`。
   * 传入 URL 中包含 `gclid` 参数。智能横幅会自动将 `gclid` 参数转发到传出的横幅 URL。 `gclid` 参数是成功向 Google OCI 发送应用内回传的必要条件。
   * 向未同意授权的 iOS 设备用户发送回传时，传入 URL 中需包含 `gbraid` 和 `wbraid` 参数。智能横幅会自动将这些参数转发到传出的横幅 URL。在这种情况下，`gbraid` 和 `wbraid` 参数可让 Google 在没有 `gclid` 参数的情况下获取汇总的事件数据。
   * 所有相关的 URL 参数均已附加到传入 URL 中。如需查看附加到传入 URL 的参数，请打开 Google Ads，检查在创建 Final URL 或追踪模板 URL 时设置的 URL 参数；请参阅：[设置广告活动 URL。](#h_01J1MPPMW44NGXN55SFD16Z4HE)
3. （可选）在横幅组设置页面的**动态归因参数**部分，选中第一个复选框。此设置可确保传入链接上的所有参数都添加到智能横幅的链接中。

</Accordion>

<div id="view-web-to-app-attribution-data" />

## 查看网页到应用归因数据

虽然基于网页的转化事件是以原始的 `googleads_int` PID 发送给 Google 的，但它们会以 `googleadwords_int` PID 显示在 AppsFlyer 控制面板和原始数据报告中。这同时适用于主要转化事件和转化辅助事件。

这种统一的报告视图让您可以在同一处分析网页和应用广告活动的表现，包括完整的移动端和网页端成本报告。

<div id="view-in-the-dashboard" />

### 在控制面板中查看

所有 Google 网页到应用归因均显示在概览和活动控制面板中的 `googleadwords_int` 下。这样可以在一个统一的视图中查看各平台的广告活动结果。使用标准筛选器和细分维度，在您的 Google Ads 数据中对比应用流量和网页流量。

<div id="view-in-raw-data-and-api-reports" />

### 在原始数据和 API 报告中查看

* **原始数据导出和 API 响应**会在 Google 网页活动的 `media_source` 字段中包含 `googleadwords_int` PID。要核实网页广告活动的设置详情，请参阅 `original_url` 字段，该字段显示的是创建网页广告活动时所使用的 PID：`googleads_int`。
* **回传报告**会将 `googleads_int` 显示为回传所发送到的原始媒体渠道。

<div id="troubleshooting-in-app-events-postbacks" />

## 应用内事件回传问题排查

如果 Google Ads 或 Google Analytics 中未显示应用内事件数据，或出现「缺少 Token」错误，请在联系支持团队前确认以下设置是否正确：

<Accordion title="设置 Token 权限">

在 Google Ads 中，请确保您的访问 Token 具有上传线下转化所需的权限：

1. 前往 Google Developers Console。
2. 请确保 `uploadClickConversions` 具有以下 OAuth 范围：[`https://www.googleapis.com/auth/adwords`](https://www.googleapis.com/auth/adwords)
3. 在 AppsFlyer 的对接选项卡中，点击**使用 Google 登录**。
4. 选择 MCC 账号的管理员账号。
5. 点击**允许**。

</Accordion>

<Accordion title="MCC 客户 ID">

如果您使用多个 Google Ads 账号为应用投放广告活动，则必须使用 MCC 账号的客户 ID。请参阅 [Google 提供的 MCC 账号配置说明](https://support.google.com/google-ads/answer/3061730?sjid=4528491462900554442-NC)。

</Accordion>

<Accordion title="转化操作 ID">

请确保回传中的应用内事件已映射到正确的转化操作 ID。要在 Google Ads 中查找转化操作 ID，请参阅 [在 Google Ads 中查找转化操作 ID](#to-find-the-conversion-action-id-in-google-ads)。

</Accordion>

<Accordion title="GCLID、GBRAID、WBRAID 参数">

智能脚本或智能横幅的传出 URL 必须包含 `gclid`、`wbraid` 或 `gbraid` 中的任意一个，发送到 Google OCI 的回传才能在 Google Ads 中正确登记。

</Accordion>

<div id="traits-and-limitations" />

## 特性与限制

| 特性 | 备注 |
| --- | --- |
| <span id="dashboard"></span>控制面板 | iOS 上基于网页的 Google 广告活动的归因数据，在 AppsFlyer 经典控制面板中查看和分析。在大多数情况下，SKAN 控制面板不适用于网页到应用广告活动。 |
| <span id="reengagement-attribution"></span>再互动归因 | 用户可能会看到激活被归因到 `googleads_int`，而再互动被归因到 `googleadwords_int`，尽管两者由同一个广告活动驱动。这种情况属于预期行为，并不表示存在技术问题。   <br />  <br />通常是因为同时启用了 `googleadwords_int` SRN 对接，使其可以认领来自同一 Google Ads web2app 广告活动的再互动。 |
| <span id="cost-data"></span>成本、点击和展示数据 | Google Ads Web（`googleads_int`）的成本、点击和展示数据通过 Google Ads 对接（`googleadwords_int`）提供支持。<ul><li>要获取这些数据，请确保将广告网络账户连接到主 PID（`googleadwords_int`）：<ul><li>ROI360 订阅用户：在**成本设置**页面中，</li><li>ROI360 非订阅用户：在**活跃对接**页面（**成本**选项卡）中。</li></ul></li><li>如需查看 Google Ads Web 广告活动的成本、点击和展示数据，请确保归因链接中包含广告活动 ID（<Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#af_c_id">af\_c\_id</Anchor>）。</li><li>归因链接必须包含完整的广告活动层级结构，才能在最细粒度的层面查看与归因关联的成本、点击和展示数据。</li></ul> |
| <span id="tracking-template-urls"></span>追踪模板 URL | 追踪模板 URL 必须符合以下限制。否则会导致链接失效：<ul><li>链接中不得包含任何重复的参数。</li><li>链接中不得包含无效参数，例如：<ul><li>没有值、已损坏或无法解析的参数，其中包括没有值的参数，例如 `key=` 或 `key`。例如：`pid=googleads_int&key&c=campaign` 或 `pid=googleads_int&key=&c=campaign`</li><li>ValueTrack 参数之一缺少值，例如 `{placement}`。为避免缺少值，请在 Google Ads 中正确定义追踪模板，确保 Google Ads 能够填入这些值。</li></ul></li><li>如果您在 Google Ads 广告活动设置的**广告活动 URL 选项**下为任何参数输入了值，这些值必须与追踪模板中的参数值一致。如果两者不一致，请将它们从追踪模板中移除，以确保其符合政策更新。</li></ul> |
| <span id="unexpected-srn-attribution"></span>意外的 SRN 归因 | 在某些情况下，即使是基于网页的广告活动，Google Ads 网页广告活动带来的激活也可能通过 SRN（自报告渠道）归因到 `googleadwords_int`。当 Google 认领该激活时就会出现这种情况。当 Google 提出认领时，AppsFlyer 会据此对该激活进行归因。这种情况属于预期行为，并且随着 Google 扩大对网页广告活动激活归因的支持，可能会变得更加常见。 |
| <span id="agency-managed-campaigns"></span>代理商管理的广告活动 | 如果网页广告活动完全由代理商管理，则广告主和代理商的 `googleads_int` 对接都必须处于启用状态，回传才能送达 Google Ads。代理商还必须完成[使用 Google 登录](#h_01J1MPPMW3G9B1G116B18CRYJB)，以获取 OAuth Token。如果跳过此步骤，回传调用将失败，且不会发送到 Google。 |
| <span id="plan-availability"></span>适用套餐 | `googleads_int` 对接仅适用于 Growth 和 Enterprise 套餐。 Zero 和 Welcome 套餐的客户无法使用此对接。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A7%88 h_01J1MPPMW38A7EG2W8TJ8F6YQ3=%E6%A6%82%E8%A7%88 prerequisite=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 h_01J1MPPMW3GWQKZVG2HAQA9H46=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 how-to-create-a-google-ad-web-campaign=%E5%88%9B%E5%BB%BA-google-ads-%E7%BD%91%E9%A1%B5%E5%B9%BF%E5%91%8A%E6%B4%BB%E5%8A%A8 h_01J1MPPMW3ZYSPQHT4D2YAJ038=%E5%88%9B%E5%BB%BA-google-ads-%E7%BD%91%E9%A1%B5%E5%B9%BF%E5%91%8A%E6%B4%BB%E5%8A%A8 create-a-google-ad-for-web-integration-in-appsflyer=%E5%9C%A8-appsflyer-%E4%B8%AD%E5%88%9B%E5%BB%BA-google-ads-%E5%AF%B9%E6%8E%A5 h_01J1MPPMW3WTD63M686BHZNKDX=%E5%9C%A8-appsflyer-%E4%B8%AD%E5%88%9B%E5%BB%BA-google-ads-%E5%AF%B9%E6%8E%A5 create-a-web-campaign-in-google-ads=%E5%9C%A8-google-ads-%E4%B8%AD%E5%88%9B%E5%BB%BA%E7%BD%91%E9%A1%B5%E5%B9%BF%E5%91%8A%E6%B4%BB%E5%8A%A8 h_01J1MPPMW4AQNQEKBN1VSPM4X7=%E5%9C%A8-google-ads-%E4%B8%AD%E5%88%9B%E5%BB%BA%E7%BD%91%E9%A1%B5%E5%B9%BF%E5%91%8A%E6%B4%BB%E5%8A%A8 set-the-final-url=%E8%AE%BE%E7%BD%AE-final-url h_01J1MPPMW48F7X2NYEA735BG51=%E8%AE%BE%E7%BD%AE-final-url set-the-tracking-template-url=%E8%AE%BE%E7%BD%AE%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url h_01J1MPPMW44596CZVKF9MGDTMP=%E8%AE%BE%E7%BD%AE%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url google-tracking-template-url-examples=google-%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url-%E7%A4%BA%E4%BE%8B 01JCZQR9RJAZF4SJVVKYZNJNPY=google-%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url-%E7%A4%BA%E4%BE%8B using-the-tracking-template-url-with-smart-script-or-smart-banners=%E5%B0%86%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url-%E4%B8%8E%E6%99%BA%E8%83%BD%E8%84%9A%E6%9C%AC%E6%88%96%E6%99%BA%E8%83%BD%E6%A8%AA%E5%B9%85%E9%85%8D%E5%90%88%E4%BD%BF%E7%94%A8 01JCZQR9RMAW9YP3T3679JAX45=%E5%B0%86%E8%BF%BD%E8%B8%AA%E6%A8%A1%E6%9D%BF-url-%E4%B8%8E%E6%99%BA%E8%83%BD%E8%84%9A%E6%9C%AC%E6%88%96%E6%99%BA%E8%83%BD%E6%A8%AA%E5%B9%85%E9%85%8D%E5%90%88%E4%BD%BF%E7%94%A8 create-a-landing-page-with-onelink-smart-script=%E4%BD%BF%E7%94%A8-onelink-smart-script-%E5%88%9B%E5%BB%BA%E8%90%BD%E5%9C%B0%E9%A1%B5 h_01J1MPPMW4P7Q18JN7JS9ZXR23=%E4%BD%BF%E7%94%A8-onelink-smart-script-%E5%88%9B%E5%BB%BA%E8%90%BD%E5%9C%B0%E9%A1%B5 create-a-landing-page-with-onelink-smart-banners=%E4%BD%BF%E7%94%A8-onelink-%E6%99%BA%E8%83%BD%E6%A8%AA%E5%B9%85%E5%88%9B%E5%BB%BA%E8%90%BD%E5%9C%B0%E9%A1%B5 h_01J1MPPMW4CW8JMJK26PTEY74W=%E4%BD%BF%E7%94%A8-onelink-%E6%99%BA%E8%83%BD%E6%A8%AA%E5%B9%85%E5%88%9B%E5%BB%BA%E8%90%BD%E5%9C%B0%E9%A1%B5 google-view-web-to-app=%E6%9F%A5%E7%9C%8B%E7%BD%91%E9%A1%B5%E5%88%B0%E5%BA%94%E7%94%A8%E5%BD%92%E5%9B%A0%E6%95%B0%E6%8D%AE view-webtoapp-attribution-data-from-november-2-2025=%E6%9F%A5%E7%9C%8B%E7%BD%91%E9%A1%B5%E5%88%B0%E5%BA%94%E7%94%A8%E5%BD%92%E5%9B%A0%E6%95%B0%E6%8D%AE h_01K88H6ETM23EV0PTR8GS13KRN=%E6%9F%A5%E7%9C%8B%E7%BD%91%E9%A1%B5%E5%88%B0%E5%BA%94%E7%94%A8%E5%BD%92%E5%9B%A0%E6%95%B0%E6%8D%AE view-in-the-dashboard=%E5%9C%A8%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E4%B8%AD%E6%9F%A5%E7%9C%8B h_01K88H6ETMG7007CJ0ADD8VQH4=%E5%9C%A8%E6%8E%A7%E5%88%B6%E9%9D%A2%E6%9D%BF%E4%B8%AD%E6%9F%A5%E7%9C%8B view-in-raw-data-and-api-reports=%E5%9C%A8%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%92%8C-api-%E6%8A%A5%E5%91%8A%E4%B8%AD%E6%9F%A5%E7%9C%8B h_01K88H6ETM502Z2XDC63602FGD=%E5%9C%A8%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%92%8C-api-%E6%8A%A5%E5%91%8A%E4%B8%AD%E6%9F%A5%E7%9C%8B troubleshooting-inapp-events-postbacks=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0%E9%97%AE%E9%A2%98%E6%8E%92%E6%9F%A5 h_01J52V5G2DSF9PW9Z5GJHAD376=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0%E9%97%AE%E9%A2%98%E6%8E%92%E6%9F%A5 traits-and-limitations=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 01JDW5XHD92VFJ93671YP4JMFQ=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6" />
