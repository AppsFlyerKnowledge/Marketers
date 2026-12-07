---
title: ChatGPT Ads（OpenAI）对接设置
metadata:
  keywords:
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-07-05T13:42:23Z'
  edited_at: '2026-11-12T12:26:13Z'
  id: 48439655791249
  locale: zh-cn
  section: Measure paid media
  section_id: 6550990672401
  url: https://support.appsflyer.com/hc/zh-cn/articles/48439655791249
---
> **概览：** ChatGPT Ads 是 OpenAI 的广告平台，也是 AppsFlyer 的对接合作伙伴。完成对接设置后，即可衡量并归因由 ChatGPT Ads 广告系列带来的移动应用安装、应用内事件和网站转化。

<div id="about-the-integration-with-chatgpt-ads" />

## 关于与 ChatGPT Ads 的对接

AppsFlyer 与 ChatGPT Ads（OpenAI）的对接可帮助您衡量并归因由 ChatGPT Ads 广告系列带来的应用安装、应用内事件和网站转化。该对接同时支持移动端和网页端衡量。

* **移动应用** - AppsFlyer 可将应用安装和再互动归因至 ChatGPT Ads 广告系列，并回传应用内事件。
* **网站** - AppsFlyer 可将 AppsFlyer Web SDK 采集的网站事件（如页面浏览、内容浏览和购买）转发至 ChatGPT Ads 的 Conversions API（CAPI），既可以与 ChatGPT Ads JavaScript pixel 搭配使用，也可以替代该 pixel 单独使用。

如果您的网站同时运行 ChatGPT Ads Pixel，ChatGPT Ads 会使用共享的事件 ID，对服务端事件（通过 Conversions API 或 CAPI 发送）与 Pixel 事件进行去重，因此您可以并行运行 CAPI 和 Pixel，此操作不会导致转化次数虚增。

在您发送到 AppsFlyer 的事件载荷中，将该共享 ID 作为 `af_customer_event_id` 包含在内。请参阅下方的 [对接您的网站](#对接网站) 。

<div id="set-up-the-integration" />

## 设置对接

请为需要衡量的移动应用和网站分别完成对接设置。针对每个应用或网站，您都需要提供 ChatGPT Ads（OpenAI）Ads Manager 账户中的 Pixel ID 和 API 密钥。

**前期准备：**

* 设置对接前，请先注册 ChatGPT Ads 账户。
* 请确保您已在 AppsFlyer 中完成对移动应用和网站应用的设置。<Anchor target="_blank" href="/marketers/zh/docs/adding-an-app-to-appsflyer">了解更多</Anchor>

**设置对接：**

1. **激活对接：** 在 AppsFlyer 中，从侧边菜单选择 **协作** > **渠道对接** > **Marketplace** 选项卡。  
   **编辑对接：** 在 AppsFlyer 中，从侧边菜单选择 **协作** > **渠道对接** > **激活对接** 选项卡。
2. 根据您的需求设置以下对接：

* [**移动应用**](#对接移动应用) - 将安装、再互动和应用内事件归因至 ChatGPT Ads 广告系列。
* [**网站**](#对接网站) - 将网站转化事件转发至 ChatGPT Ads 的 Conversions API，并针对 ChatGPT Ads pixel 进行去重。

<div id="integrate-your-mobile-app" />

## 对接移动应用

按照以下步骤，为您的移动应用配置 ChatGPT Ads 归因和应用内事件回传。

**对接移动应用：**

1. 激活对接：在 AppsFlyer 中，从侧边菜单选择 **协作** > **渠道对接** > **Marketplace** 选项卡。
2. 从下拉菜单中选择您的移动 App。  
   **注意：** 如果您的应用同时运行于多个平台（例如 Android 和 iOS），则需要针对每个平台分别重复上述步骤。
3. 搜索 **ChatGPT Ads (OpenAI)** ，然后点击 **对接**。
4. 按照下文所述完成各选项卡配置。

<div id="integration-tab" />

<Accordion title="对接选项卡">

<div id="activate-partner" />

#### 渠道激活

**激活对接：**

开启**激活合作伙伴**开关。

**重要提示：** 在使用 ChatGPT Ads 期间，**须保持此开关处于开启状态**。关闭对接后，系统将停止广告系列的归因和事件回传。  
了解更多<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">渠道激活</Anchor>信息。

<div id="general-settings" />

#### 常规设置

填写以下凭证：

* **Pixel ID** - ChatGPT Ads Manager 会创建一个 Pixel。您可以在 Ads Manager 账户的 conversions 标签页中获取 Pixel ID。
* **API 密钥** - 调用 Events API 时，需要使用 API 密钥进行身份验证。您可以在 ChatGPT Ads Manager 账户的转化选项卡中获取。   
  **注意：** 请务必使用转化 API 密钥，而不是广告管理 API 密钥，因为所需权限要求使用 CAPI 密钥。

<div id="advanced-privacy" />

##### **高级隐私保护 (Advanced Privacy)**

高级隐私保护 (AP) 开关用于控制向 OpenAI 发送事件的方式，适用于未向广告主或发行商提供 IDFA 的 iOS 用户（iOS 14.5 及更高版本）。

* 高级隐私保护 **已关闭**：即使无法获取 IDFA，发送事件时也会附带所有可用的用户标识符（IP 地址、user agent 等）。
* 高级隐私保护**已开启**：仅发送归因于 `openai_int` 的事件，且这些回传仅包含归因数据。发送回传前，会移除其中所有用户级标识符。

> 📘 **Note**
>
> OpenAI 不会收集或共享 iOS 设备的 IDFA。因此，要确保发送不归因给任何渠道的回传，唯一的方法是关闭高级隐私保护。

<div id="advanced-matching-data-sharing" />

##### **高级匹配数据共享**

**高级匹配数据共享：** 开启此选项后，如果发送至 AppsFlyer 的事件信息中包含高级匹配字段，AppsFlyer 会将这些字段（例如经过哈希处理的电子邮件地址、电话号码、名字和姓氏）共享至 ChatGPT Ads。更多信息，请参见：<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">高级匹配数据共享</Anchor>。

<div id="default-postbacks" />

#### 默认回传

回传是指 AppsFlyer 向 ChatGPT Ads 发送的服务器到服务器通知，用于报告已归因事件（例如安装或应用内操作）。本部分显示当前配置的回传。了解如何<Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window">设置安装和再归因回传</Anchor>。

详细了解<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#default-postbacks">默认回传设置</Anchor>。

<div id="in-app-event-settings" />

#### 应用内事件设置

如需将应用内事件回传至 ChatGPT Ads，请填写以下凭证：

* Pixel ID
* API 密钥

具体说明请参阅上文的[常规设置](#常规设置)。

<div id="in-app-event-postbacks" />

#### 应用内事件回传

配置发送至 ChatGPT Ads 的应用内事件回传。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration">了解更多</Anchor>

**启用应用内事件回传：**

开启 **应用内事件回传** 开关。

**应用内事件回传窗口期**

设置在安装、再归因或再互动后，AppsFlyer 向 ChatGPT Ads 发送应用内事件回传的时间范围。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration">了解更多</Anchor>

**事件映射**

为确保您的事件与 ChatGPT Ads 中的对应事件匹配，请映射您的事件名称。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#事件映射">了解更多</Anchor>

ChatGPT Ads 支持以下标准事件；对于下方未涵盖的任何事件，可使用 **自定义** 作为备用选项：

| ChatGPT Ads 事件名称 | 使用场景 |
| --- | --- |
| page\_viewed | 用户访问或浏览重要页面。 |
| contents\_viewed | 用户浏览特定商品、详情页、文章或内容单元。 |
| items\_added | 用户将一个或多个商品加入购物车、商品组合或待选列表。 |
| checkout\_started | 用户开始结账。 |
| order\_created | 用户完成购买。 |
| registration\_completed | 用户完成账户注册或活动报名。 |
| lead\_created | 用户提交表单或请求联系。 |
| appointment\_scheduled | 用户预约会议、Demo 或咨询。 |
| trial\_started | 用户开始免费试用。 |
| subscription\_created | 用户开通付费订阅。 |
| app\_opened | 用户打开移动应用。 |
| custom | 适用于所有未包含在标准事件中的自定义事件。 |

**事件去重**

如果您的网站同时运行 ChatGPT Ads Pixel，请将相同的事件 ID 同时发送到 AppsFlyer 和 ChatGPT Ads，以便 AppsFlyer 对事件进行去重：

* 发送到 AppsFlyer 的事件载荷中需包含 `af_customer_event_id`：对于 Web SDK，可将其包含在 eventValue 中；对于 S2S（服务器到服务器）API，可将其包含在 event\_value 中。
* 在对应的 Pixel 事件中发送相同的值。

AppsFlyer 会将此值作为事件 ID 转发给 ChatGPT Ads。随后，ChatGPT Ads 会使用该 ID，将从 AppsFlyer 接收的服务端事件与 Pixel 事件去重，因此 AppsFlyer 只会统计一次转化。

如果您未发送 `af_customer_event_id`，AppsFlyer 会自动生成一个事件 ID。此 ID 不会与您的 Pixel 事件匹配。

如需了解更多信息，请参阅《对接 AppsFlyer Web SDK》。

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="归因链接选项卡">

ChatGPT Ads（OpenAI）支持归因链接。

<div id="choose-your-attribution-type" />

#### 选择归因类型

请确定要采用哪种方式：

1. 将用户直接引导至应用商店。如果选择这种方式，请根据广告系列需求和定向设置，创建单平台归因链接或 <Anchor target="_blank" href="/marketers/zh/docs/onelink-guide">OneLink</Anchor> 作为最终 URL。   

   OR
2. 将落地页设为广告目标页面，然后使用 <Anchor target="_blank" href="/marketers/zh/docs/onelink-smart-script-overview">智能脚本</Anchor> 或 <Anchor target="_blank" href="/marketers/zh/docs/smart-banners-mobile-web-to-app-for-marketers">智能横幅</Anchor> 将用户引导至 App Store 或 Google Play（同时创建可用于归因的链接）。

<div id="select-parameters" />

#### 选择参数

选择要包含在归因链接中的参数。

* 选择您要包含的归因链接参数（例如 **Campaign Name** 和 **Site ID**），并设置**点击回溯窗口**（AppsFlyer 推荐的默认值为 7 天）。 AppsFlyer 会自动生成可用于 ChatGPT Ads 广告系列的归因链接。
* ChatGPT 可使用以下动态 URL 宏自动填充下列 URL 参数：
  * `af_partner_account_id={ad_account_id}`
  * `af_c_id={campaign_id}`
  * `af_adset_id={ad_group_id}`
  * `af_ad_id={ad_id}`
  * `clickid={oppref}`
* 名称字段不支持宏。

<div id="important" />

> 🚧 **注意事项**
>
> * 为确保 AppsFlyer 能正确捕获 ChatGPT Ads 的点击 ID 并将其回传至 ChatGPT Ads，如果您的广告直接跳转到 App Store 或 Google Play，请务必使用 `clickid={oppref}`。如果广告目标页是带有智能脚本的落地页，请确保捕获传入的 `oppref` 参数，并将其映射到传出 URL 中的 `clickid`。
> * ChatGPT Ads 只会解析 **Tracking parameters** 字段中的动态宏（例如 `{campaign_id}`），不会解析 **Ad destination URL** 字段）中的动态红。请将包含动态宏的查询参数（例如 `af_c_id={campaign_id}`0>）粘贴到**Tracking parameters**字段中，**Ad destination URL**字段中仅填写实际的广告目标 URL。

**注意：** 生成的链接中包含 `openai_int`（ChatGPT Ads 在 AppsFlyer 中的对接 ID）。

了解<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#attribution-link-tab">归因链接</Anchor>的更多信息。

</Accordion>

<div id="cost-tab" />

<Accordion title="成本选项卡">

ChatGPT Ads 目前暂不支持成本 API 对接。

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="广告收入选项卡">

广告收入选项卡无法从 ChatGPT Ads 拉取广告收入数据。您可以使用回传或获客信号共享广告收入数据，以优化广告系列。

</Accordion>

<div id="permissions-tab" />

<Accordion title="权限选项卡">

开启**广告平台权限**，即允许 ChatGPT Ads 团队成员访问您的数据。启用后，您可以选择授予具体权限，例如配置对接、访问留存和群组报告，或查看汇总转化和收入数据。请注意，即使已停用 ChatGPT Ads 的归因功能，您仍可授予权限。

了解更多关于<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#permissions-tab">权限</Anchor>的信息。

</Accordion>

<div id="integrate-your-website" />

## 对接网站

按照以下步骤，完成网站向 ChatGPT Ads 转发服务端事件的设置。

**对接网站：**

1. 在 AppsFlyer 中，从侧边菜单选择 **协作** > **渠道对接** > **Marketplace** 选项卡。
2. 在下拉菜单中选择您的网站应用。
3. 搜索 **ChatGPT Ads (OpenAI)** ，然后点击**对接**。
4. 按照以下说明，在对接选项卡中完成配置。

<div id="integration-tab::2739744d" />

<Accordion title="对接选项卡">

<div id="activate-partner-1" />

#### 激活渠道

**激活对接：**

开启**激活渠道**开关。

**重要提示：** 使用 ChatGPT Ads 期间，请**保持此开关处于开启状态**。停用对接后，网站事件将停止转发。  
了解更多<Anchor target="_blank" href="/marketers/zh/docs/partner-activation-deactivation">合作渠道</Anchor>相关信息。

<div id="in-app-event-settings-1" />

#### 应用内事件设置

如需将事件回传至 ChatGPT Ads，请填写以下凭证：

* **Pixel ID** - ChatGPT Ads Manager 中会创建一个 Pixel。您可以在您的 Ads Manager 账户的转化选项卡中获取 Pixel ID 。
* **API 密钥** - 调用 Events API 时，需要使用 API 密钥进行身份验证。您可以在 ChatGPT Ads Manager 账户的转化选项卡中获取 API 密钥。

**高级匹配数据共享：** 开启此选项后，如果发送至 AppsFlyer 的事件信息中包含高级匹配字段，AppsFlyer 会将这些字段（例如经过哈希处理的电子邮件地址、电话号码、名字和姓氏）共享至 ChatGPT Ads。如需了解更多信息，请参阅：<Anchor target="_blank" href="/marketers/zh/docs/advanced-matching-data-sharing">高级匹配数据共享</Anchor>。

<div id="in-app-event-postbacks-1" />

#### 应用内事件回传

配置发送至 ChatGPT Ads 的事件回传。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration">了解更多</Anchor>

**启用事件回传：**

开启**应用内事件回传**开关。

**事件映射**

将您的事件名称映射到 ChatGPT Ads 中的对应事件名称，以确保事件能够正确匹配。 ChatGPT Ads 支持的事件请参阅上方标准事件表。<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#事件映射">了解更多</Anchor>

</Accordion>

<div id="h_01KWVSPJ9WATTRLNK" />

<Accordion title="归因链接选项卡">

ChatGPT Ads（OpenAI）的网站对接不使用外部归因链接。 AppsFlyer Web SDK 会衡量网站事件，并直接转发到 ChatGPT Ads 的转化 API，因此无需设置基于链接的归因。

</Accordion>

<div id="h_01KWVSPJ9WCOST" />

<Accordion title="成本选项卡">

ChatGPT Ads 的网站对接不支持成本数据。

</Accordion>

<div id="h_01KWVSPJ9WADREV" />

<Accordion title="广告收入选项卡">

ChatGPT Ads 的网站对接不支持广告收入数据。

</Accordion>

<div id="h_01KWVSPJ9WPERM" />

<Accordion title="权限选项卡">

ChatGPT Ads 的网站对接不支持权限设置。

</Accordion>

<div id="traits-and-limitations" />

## 特性与限制

| 特性 | 描述 |
| --- | --- |
| 支持的国家/地区 | ChatGPT Ads Manager 可用的<Anchor target="_blank" href="https://help.openai.com/en/articles/20001245-ads-manager-availability">国家/地区列表</Anchor>。 |

<div id="see-also" />

> 📄 **另请参阅**
>
> * 渠道对接

<div data-zendesk-anchors="about-the-integration=%E5%85%B3%E4%BA%8E%E4%B8%8E-chatgpt-ads-%E7%9A%84%E5%AF%B9%E6%8E%A5 h_01KWS8SS8RE2VQ275MFB7CT39J=%E5%85%B3%E4%BA%8E%E4%B8%8E-chatgpt-ads-%E7%9A%84%E5%AF%B9%E6%8E%A5 set-up-the%20integration=%E8%AE%BE%E7%BD%AE%E5%AF%B9%E6%8E%A5 h_01H95QTA3Z5HXW39AHAF8FMFWH=%E8%AE%BE%E7%BD%AE%E5%AF%B9%E6%8E%A5 integrate-your-mobile-app=%E5%AF%B9%E6%8E%A5%E7%A7%BB%E5%8A%A8%E5%BA%94%E7%94%A8 h_01KWVBQG0G85W6QJ8AT2520GTX=%E5%AF%B9%E6%8E%A5%E7%A7%BB%E5%8A%A8%E5%BA%94%E7%94%A8 h_01KWVK5J7FBA81238JD4AD0219=integration-tab activate-partner=%E6%B8%A0%E9%81%93%E6%BF%80%E6%B4%BB h_01H95QTA3ZGEM34HY1A7NC8NX7=%E6%B8%A0%E9%81%93%E6%BF%80%E6%B4%BB general-settings=%E5%B8%B8%E8%A7%84%E8%AE%BE%E7%BD%AE h_01KWVKHV36H34XCHYBFRHNF8TB=%E5%B8%B8%E8%A7%84%E8%AE%BE%E7%BD%AE h_01M39MMERMEBK470T0NDCVRN2E=%E9%AB%98%E7%BA%A7%E9%9A%90%E7%A7%81%E4%BF%9D%E6%8A%A4-advanced-privacy h_01M39MP266X5KME19RBVQZRDE6=%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB default-postbacks=%E9%BB%98%E8%AE%A4%E5%9B%9E%E4%BC%A0 h_01KWVKZJ7AZ8Z4CFM8J0PV071A=%E9%BB%98%E8%AE%A4%E5%9B%9E%E4%BC%A0 inapp-event-settings=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E8%AE%BE%E7%BD%AE h_01JTDP2T0BFP5WP03X5EMXVAWA=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E8%AE%BE%E7%BD%AE inapp-event-postbacks=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0 h_01KWVMZC74AQSN7BDQP2QQWBT4=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0 h_01KWVK5J7FE0ZF74NGXKSASMBV=attribution-link-tab h_01_choose-your-attribution-type=%E9%80%89%E6%8B%A9%E5%BD%92%E5%9B%A0%E7%B1%BB%E5%9E%8B choose-your-attribution-type=%E9%80%89%E6%8B%A9%E5%BD%92%E5%9B%A0%E7%B1%BB%E5%9E%8B h_01_select-parameters=%E9%80%89%E6%8B%A9%E5%8F%82%E6%95%B0 select-parameters=%E9%80%89%E6%8B%A9%E5%8F%82%E6%95%B0 h_01M254BFC0V68RJ6B903D8XKD3=%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9 h_01KWVK5J7FK8BAQKEMNA35ABPY=cost-tab h_01KWVK5J7FQRYXQ9FGCWHWY16T=ad-revenue-tab h_01KWVK5J7G3E8NSNDG4CR9FA7N=permissions-tab integrate-your-website=%E5%AF%B9%E6%8E%A5%E7%BD%91%E7%AB%99 h_01KWVSJRYSQEH12C5RH7BN4CC2=%E5%AF%B9%E6%8E%A5%E7%BD%91%E7%AB%99 h_01KWVSPJ9WJERF84ZNGTS7P0HZ=integration-tab::2739744d activate-partner::3c5a91e7=%E6%BF%80%E6%B4%BB%E6%B8%A0%E9%81%93 h_01KWVSPJ9WBQ2AS5JZPTJZPTRG=%E6%BF%80%E6%B4%BB%E6%B8%A0%E9%81%93 inapp-event-settings::a3adef08=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E8%AE%BE%E7%BD%AE-1 h_01KWVSPJ9WV7ZQZD00ZB7T639X=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E8%AE%BE%E7%BD%AE-1 inapp-event-postbacks::c3d06354=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0-1 h_01KWVSPJ9WA7Q1M281Q5NBYHV7=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E5%9B%9E%E4%BC%A0-1 attribution-link-tab::3e2b1646=h_01KWVSPJ9WATTRLNK cost-tab::c486dc3c=h_01KWVSPJ9WCOST ad-revenue-tab::84884d8a=h_01KWVSPJ9WADREV permissions-tab::6f805250=h_01KWVSPJ9WPERM traits-and-limitations=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01KX3DAS0FBTKGKE7CZJTDTY2X=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01KWVT1XJ2FKP1CACRV24C1R8E=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
