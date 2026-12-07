---
title: 从 Firebase Dynamic Links 迁移到 AppsFlyer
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
  created_at: '2023-06-19T09:27:37Z'
  edited_at: '2026-11-12T12:28:34Z'
  id: 16282289097105
  locale: zh-cn
  section: Marketer onboarding
  section_id: 6550866490129
  url: https://support.appsflyer.com/hc/zh-cn/articles/16282289097105
---
> **概览：** 按照我们的分步指南，从 Firebase Dynamic Links 迁移到 AppsFlyer OneLink。


<div id="about-the-migration" />

## 关于迁移

Google 的 <Anchor target="_blank" href="https://firebase.google.com/docs/dynamic-links">Firebase Dynamic Links</Anchor> 将于 2025 年 8月 25 日弃用。自该日起，Firebase Dynamic Links 提供的所有链接（包括托管在自定义域名和 page.link 子域名下的链接）都将失效，且无法创建新链接。如果您使用 Firebase Dynamic Links，请尽快采取措施，将链接迁移到其他服务，以免广告系列的用户路径中断。

借助 AppsFlyer OneLink，您可以轻松为自有媒体或付费媒体创建具备归因、跳转和深度链接功能的链接，不受设备、操作系统、渠道或平台限制。与 AppsFlyer 合作，创建个性化、场景化的用户路径，引导用户进入您的应用，最大限度提高转化率和收入。按照以下说明，即可将 Firebase Dynamic Links 迁移到 AppsFlyer。

<div id="migrate-from-firebase-to-appsflyer" />

## 从 Firebase 迁移到 AppsFlyer

本节介绍如何将 Firebase 动态链接迁移到 AppsFlyer OneLink。

**迁移到 AppsFlyer：**

**前期准备**

开始之前，您需要准备：

* Firebase 中的动态链接
* 应用开发人员

<div id="step-1-create-an-appsflyer-account" />

<Accordion title="第 1 步。创建 AppsFlyer 账户">

* <Anchor target="_blank" href="https://www.appsflyer.com/get-started/">创建 AppsFlyer 账户</Anchor>。
* <Anchor target="_blank" href="/marketers/zh/docs/user-management">添加账户用户，并为其分配相应权限</Anchor>。

</Accordion>

<div id="step-2-add-your-app" />

<Accordion title="第 2 步。添加您的应用">

* 在 AppsFlyer 中<Anchor target="_blank" href="/marketers/zh/docs/adding-an-app-to-appsflyer">添加您的 App</Anchor> 。
* 【可选】 <Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window">再归因窗口期 &lt;0>默认为90天，您可以根据自己对活跃用户的定义来调整该窗口。</Anchor>

</Accordion>

<div id="step-3-create-a-onelink-template" />

<Accordion title="第 3 步。创建 OneLink 模板（需与应用开发人员协作）">

**此步骤需要您和应用开发人员共同参与**.

创建链接和终端用户体验前，必须先创建 OneLink 模板。您为各个广告系列创建的所有 OneLink 链接，其跳转逻辑均以该模板为基础。

* 创建 OneLink 模板
  * 您必须是 AppsFlyer 管理员用户，或拥有 <Anchor target="_blank" href="/marketers/zh/docs/user-management">添加或编辑 OneLink 模板的权限</Anchor>

</Accordion>

<div id="step-4-set-up-the-appsflyer-sdk" />

<Accordion title="第 4 步。配置 AppsFlyer SDK（由应用开发人员完成）">

**此步骤需要应用开发人员参与**。

接入应用的 AppsFlyer SDK 负责连接应用与 AppsFlyer 平台。实现以下功能：

* 深度链接 -  SDK 支持实现统一深度链接（UDL）
* 归因 — SDK 上报应用激活、应用打开、应用内事件等。

按照以下步骤将 AppsFlyer SDK 接入您的应用。

<div id="appsflyer-sdk-integration-steps" />

#### AppsFlyer SDK 对接步骤

1. 将 AppsFlyer SDK 接入应用。  
   请参阅 Android 和 iOS 的 <Anchor target="_blank" href="/marketers/zh/docs/sdk-integration-overview">SDK 对接</Anchor>指南。
2. 使用 AppsFlyer 的事件定义，映射您希望记录的应用内事件。  
   您可以通过 <Anchor target="_blank" href="/marketers/zh/docs/in-app-events-overview">SDK</Anchor> 或 <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor> 完成此操作。
3. 处理 Firebase 的 SDK。  
   您可以删除其他SDK，直接切换到AppsFlyer，或将其他SDK保留数周，在过渡期间同时使用两个SDK。下表对这两种方案进行了分析对比。

| 操作 | 发布更新版应用后  <br />的情况 | 影响 |
| --- | --- | --- |
| 移除 Firebase 的 SDK（推荐） | 只有 AppsFlyer 会记录新安装和更新应用的用户。  <br />在用户也更新其应用之前，Firebase 仍会显示用户执行的事件。 | <ul><li>快速过渡</li><li>无重复归因</li><li>您可以查看是否仍有应用版本保留 Firebase SDK</li></ul> |
| 在过渡期内保留 Firebase 的 SDK | AppsFlyer 和 Firebase 都会对新安装进行归因并报告事件。在稍后的某个时间，移除 Firebase 的 SDK。 | <ul><li>可以进行数据验证。也就是说，您可以比较 AppsFlyer 和 Firebase 提供的数据</li><li>重复归因，可能导致广告平台重复收费</li><li>工作量更大</li></ul> |

4. 完成工作范围内的所有其他任务后，将包含 AppsFlyer SDK 的应用版本更新到市场中。新用户由 AppsFlyer 进行归因。   
   **注意**：
   * 请确保在 iOS、Google Play 以及所有相关的 Android 非官方应用市场中更新应用。
   * 安卓应用可能会有非官方的 APK 下载渠道（请使用您的应用包名进行搜索，检查是否存在这种情况）。 APK 网站更新到最新应用版本需要一些时间，因此自然用户仍可能通过这些网站安装不包含 AppsFlyer SDK 的旧版本。
   * 应用商店可能需要几天时间才能完成应用更新的全面发布。在此期间安装应用的用户仍可能获得旧版本。

</Accordion>

<div id="step-5-understand-parameter-mapping" />

<Accordion title="第 5 步。了解参数映射（应用开发人员的任务）">

**此步骤需要应用开发人员参与**.

了解 Firebase Dynamic Links 参数如何映射到 AppsFlyer 的相应参数。

正确映射并理解相应参数将确保您的链接获得相同的结果。

下表列出了 Firebase 的所有参数及对应的 AppsFlyer 参数。

迁移至 AppsFlyer 时，请参考此表，查找您目前使用的所有参数所对应的 AppsFlyer 参数。

<div id="note" />

> 📘 **注意**
>
> 如果表中没有列出某个 Firebase 参数，是因为 AppsFlyer 已在 OneLink 模板设置中涵盖了该参数，您无需在链接中添加该参数。

<table><thead><tr><th>分组</th><th>Firebase</th><th>AppsFlyer</th><th>描述</th></tr></thead><tbody><tr><td>移动端参数</td><td>链接</td><td><ul><li>af_dp</li><li>deep_link_value</li></ul></td><td><ul><li> <strong>af_dp</strong>：作为调起 iOS 和 Android 应用的备用方式的 URI 方案。</li><li> <strong>deep_link_value</strong> - 是一个值的名称，指的是用户点击链接后跳转到应用中的哪个具体页面。</li></ul></td></tr><tr><td> <br/>安卓参数</td><td>afl</td><td>af_android_url</td><td>可将 Android 用户引导至自定义网页（该网页的域名必须列入<a href="./set-up-your-domain-redirect-allowlist" target="_blank">跳转允许列表</a>）</td></tr><tr><td rowspan="2">iOS 参数<br/><br/> </td><td>ifl</td><td>af_ios_url</td><td>可将 iOS 用户引导至自定义网页（该网页的域名必须列入<a href="./set-up-your-domain-redirect-allowlist" target="_blank">跳转允许列表</a>）</td></tr><tr><td>efr</td><td>af_force_deeplink</td><td>用于通过 af_dp URI scheme 强制打开 iOS 应用。若不添加此参数，系统不会使用 URI scheme 打开应用</td></tr><tr><td>其他平台的 URL</td><td>ofl</td><td>af_web_dp</td><td>将桌面端用户跳转至自定义网页</td></tr><tr><td rowspan="3"> <br/>社交媒体标签<br/><br/> </td><td>st</td><td>af_og_title</td><td>用于自定义社交媒体上分享内容的标题</td></tr><tr><td>sd</td><td>af_og_description</td><td>用于自定义社交媒体上分享内容的描述</td></tr><tr><td>si</td><td>af_og_image</td><td>用于自定义社交媒体上分享内容的图片</td></tr><tr><td rowspan="5"><p>分析参数 <br/><br/><br/><br/> </p></td><td>utm_source</td><td>pid</td><td>媒体渠道</td></tr><tr><td>utm_medium</td><td>af_channel</td><td>用于标识分发广告的媒体渠道</td></tr><tr><td>utm_campaign</td><td>c</td><td>投放活动名称</td></tr><tr><td>utm_term</td><td>af_keywords</td><td>文本定向投放广告系列的关键词列表</td></tr><tr><td>utm_content</td><td>af_adset</td><td>与某个广告系列关联的一组广告</td></tr></tbody></table>

</Accordion>

<div id="step-6-create-onelink-links-with-mapped-parameters" />

<Accordion title="第 6 步。使用已映射的参数创建 OneLink 链接">

您可以使用已映射的参数，在您的 OneLink 模板中创建 OneLink 链接。

您可以通过 CSV 文件<Anchor target="_blank" href="/marketers/zh/docs/perform-onelink-bulk-actions-via-csv">批量</Anchor>创建链接，使用 <Anchor target="_blank" href="/marketers/zh/docs/use-onelink-api-to-create-links-in-large-scale-campaigns">OneLink API</Anchor> 以编程方式创建链接，使用 <Anchor target="_blank" href="/marketers/zh/docs/onelink-guide">AppsFlyer 数据面板</Anchor> 逐个创建链接，在 <Anchor target="_blank" href="/marketers/zh/docs/user-invite-attribution">SDK</Anchor> 中创建链接，或手动构建 <Anchor target="_blank" href="/marketers/zh/docs/understand-onelink-short-vs-long-urls">长链接</Anchor>。

请参考下表，选择最适合您需求的方式。

| Firebase | AppsFlyer | 适用场景 | 注意事项 |
| --- | --- | --- | --- |
| Firebase 控制台 | OneLink 管理页面 | 您希望逐个创建 OneLink 链接。通过这种方式，您可以充分利用 OneLink 的全部功能和可能性 |  |
| Dynamic Link Builder API | SDK | 您希望在应用内以编程方式生成链接，用于用户邀请和推荐等场景 | <ul><li>需要 iOS 或 Android 开发者</li></ul> |
| Firebase REST API | OneLink API | 您希望在移动应用之外以编程方式创建链接 | <ul><li>需要开发人员支持</li><li>免费套餐不支持该功能</li></ul> |
| 手动创建链接 | 长链接 | 您希望使用查询参数手动创建链接。适用于不需要短链的场景，例如链接位于按钮或横幅后方 |  |
|  | <Anchor target="_blank" href="/marketers/zh/docs/perform-onelink-bulk-actions-via-csv">批量链接</Anchor> | 您希望将所有 Firebase 动态链接批量迁移到 AppsFlyer。<br /><br />建议您使用这种方式，以快速无误地迁移所有链接 | <ul><li>需要先[根据相应的 Firebase 参数映射链接参数的键和值](/docs/migrate-from-firebase-dynamic-links-to-appsflyer#map-parameters)</li><li>免费套餐不支持该功能。</li></ul> |
|  | 智能横幅 | 您希望在移动网页端创建横幅，通过深度链接将用户引导至应用 |  |
|  | 智能脚本 | 如果您希望在网页中动态创建长链，用于网页到应用的体验 |  |

</Accordion>

<div id="see-also" />

> 📄 **另请参阅**
>
> * 品牌域名
> * 结合使用 Firebase 和 Google Tag Manager 与 AppsFlyer 的对接 - 概述Google

<div data-zendesk-anchors="overview=%E5%85%B3%E4%BA%8E%E8%BF%81%E7%A7%BB h_01J7ZPPQ340PNQ70FZAQY4GBZ1=%E5%85%B3%E4%BA%8E%E8%BF%81%E7%A7%BB 01H8K961JHRXNQHBVN930XW70Q=%E5%85%B3%E4%BA%8E%E8%BF%81%E7%A7%BB how-to-migrate-from-firebase-to-appsflyer=%E4%BB%8E-firebase-%E8%BF%81%E7%A7%BB%E5%88%B0-appsflyer 01H8K961JHCK0Z4GTTHCAKF98E=%E4%BB%8E-firebase-%E8%BF%81%E7%A7%BB%E5%88%B0-appsflyer h_01J5QWWGWGDBEF8RY3DZ5XAN3G=step-1-create-an-appsflyer-account h_01J5QWWGWGN17673GYFZWPNKQR=step-2-add-your-app h_01J5QWWGWGKJPRCG9N93B8KBYW=step-3-create-a-onelink-template h_01J5QWWGWGCQFHBQ9EC0QTPF4S=step-4-set-up-the-appsflyer-sdk appsflyer-sdk-integration-steps=appsflyer-sdk-%E5%AF%B9%E6%8E%A5%E6%AD%A5%E9%AA%A4 h_01J5QXST2K890DV7QS6S9K3A01=appsflyer-sdk-%E5%AF%B9%E6%8E%A5%E6%AD%A5%E9%AA%A4 h_01J5QWWGWGPRF5DRMMQ14BJCFA=step-5-understand-parameter-mapping 01H8K961JHBXVKXM0XQYY605EQ=%E6%B3%A8%E6%84%8F h_01J5QWWGWG3ST19WDRZXN8FK8Q=step-6-create-onelink-links-with-mapped-parameters h_01HE7SZPKKQETH260G45V0D0HN=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
