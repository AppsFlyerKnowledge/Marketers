---
title: Beta - Protect360 高级安全 Protect360 模块
metadata:
  keywords:
    - Beta feature
    - Marketers
    - Protect360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2025-09-17T15:23:22Z'
  edited_at: '2026-12-11T16:41:21Z'
  id: 39145848948625
  locale: zh-cn
  section: Protect your traffic
  section_id: 6551015912465
  url: https://support.appsflyer.com/hc/zh-cn/articles/39145848948625
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **概览：** 借助高级安全模块加强 Android 应用的作弊防护。该模块可实时检测并拦截归因欺诈和篡改流量，防止虚假安装被归因。专为高流量应用和 Protect360 客户设计，尤其适合与网盟合作的客户。您可以全面配置该模块，并通过初始设置和持续维护，应对不断变化的作弊手法，保护数据完整性。

<div id="important" />

> 🚧 **重要性**
>
> 高级安全 Protect360 模块 beta 版面向所有 Protect360 客户开放。如需加入，请联系您的 CSM。

<div id="what-is-sdk-spoofing" />

## 什么是 SDK 伪造？

SDK 伪造是一种高级作弊手法：攻击者无需在真实设备上安装或运行应用，就能直接向 AppsFlyer 服务器发送虚假的安装和应用内事件请求。应用的 SDK 并未遭到入侵或修改。作弊者会模仿真实应用发送的网络请求，使这些活动看起来像是正常行为。

对广告主而言，SDK 伪造可能导致记录中出现从未发生的安装和互动、安装量虚高、AppsFlyer 与应用商店的数据不一致，以及广告支出浪费。

<div id="about-the-advanced-security-module" />

## 高级安全模块简介

**高级安全模块**是 AppsFlyer 的 Protect360 套件的附加模块，旨在检测并阻止 Android 平台上的高级归因伪造手法。该模块在应用首次打开后、安装归因前分析安装活动，以识别可疑流量，防止作弊安装影响您的表现指标。

如果应用商店数据与 AppsFlyer 归因数据不一致，或应用需要管理网盟流量，该解决方案尤为有用。这两种情况都是激活作弊的常见迹象。

**使用方法**

该模块会在首次应用打开（由 SDK 记录）之后、安装归因之前触发。要使用高级安全模块，您必须使用 Android SDK v6.17.4 或更高版本。

<div id="prerequisites" />

## 前期准备

开始之前，请确保您已做好以下准备：

* 您的应用已对接 **Android SDK v6.17.4 或更高版本**。
* **API V2 Token**——开发者对接安全模块依赖项时，Maven 仓库身份验证必需使用此 Token。有关如何获取或生成 Token，请参阅<Anchor target="_blank" href="/marketers/zh/docs/managing-appsflyer-tokens#api-v2-token-的应用场景">管理 AppsFlyer Token</Anchor>。
* **用于签署应用的所有证书哈希值（SHA-256）**，包括用于签署应用的每个证书（调试版和发布版）。请参阅<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-security-plugin#generating-a-sha256-fingerprint">生成 SHA256 指纹</Anchor>。

<div id="important-1" />

> 🚧 **重要性**
>
> 如果您的账户已达到 API V2 Token 的两个 Token 上限，无需申请新 Token；现有的 API V2 Token 可重复用于此次对接。如对 Token 分配有疑问，请联系您的客户成功经理。
>
> 如需查看完整的技术对接步骤，请参阅 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-security-plugin">Android 安全插件开发者指南</Anchor>。

<div id="set-the-advanced-security-module" />

## 设置高级安全模块

设置高级安全模块，以验证应用内流量是否来自您已签名的应用构建版本，并检测伪造流量（还可选择屏蔽）。

<Accordion title="配置高级安全模块">

<div id="step-1-open-and-select-an-app" />

#### **步骤 1：打开并选择应用**

1. 在 AppsFlyer 中，前往**设置 > Protect360 > 高级安全模块**。
2. 点击**开始使用**或**添加构建版本**。
3. 选择要使用高级安全模块解决方案的应用。
4. 点击**下一步**

<div id="step-2-add-certificate" />

#### **步骤 2：添加证书**

1. 添加：
   1. <span class="af-ol-a"></span>证书名称
   2. 证书值
2. 点击**下一步**

注意：请向开发者索取用于对应用进行签名的所有[证书哈希值](https://dev.appsflyer.com/hc/docs/android-security-plugin#generating-a-sha256-fingerprint)。安全模块使用这些证书验证流量是否来自您的应用，因此请提供所有相关的哈希值。

<div id="step-3-keep-your-excluded-app-versions-up-to-date" />

#### **步骤 3：及时更新排除的应用版本**

高级安全模块会跳过已排除的版本。来自这些版本的流量不会被检查或屏蔽。请确保此列表准确无误：

* <strong>排除未包含该模块的版本。</strong>您需要排除仍在使用并带来合法流量，但已无活跃构建版本的旧版本。否则，来自这些版本的有效流量可能被标记或屏蔽。
* <strong>定期检查列表，移除不再需要排除的版本。</strong>已排除的流量不受保护。用户升级到当前版本后，请从列表中移除旧版本。

<div id="note" />

> 📘 **备注**
>
> 如果某个版本在「已标记」模式下显示 100% 的已标记流量，则该版本很可能没有活跃构建版本。除非您确定该版本不会产生有效流量，否则请将其加入排除列表。

<div id="step-4-build-activation" />

#### **步骤 4：构建激活**

1. 点击 **构建激活**。
2. 在构建完成之前，您的构建将处于 **进行中** 状态。这可能需要 10–15 分钟。
3. 构建完成后，点击构建版本上的**复制代码**按钮，并将复制的代码发送给开发者，以便将其对接到应用 SDK。

<div id="note-1" />

> 📘 **注意**
>
> 构建完成后，检测模式默认设为 **已标记**。在此模式下，AppsFlyer 会标记可疑流量，但不会屏蔽。受保护的版本上线后，请继续在<strong>「已标记」</strong>模式下检查数据，直到确认对接正确，且预期的数据已被标记。切换到<strong>「已实施」</strong>模式后，先前在<strong>「已标记」</strong>模式下的数据将被屏蔽。您可以切换回<strong>「已标记」</strong>模式，但无法恢复在「已实施」模式下被屏蔽的数据。「已实施」模式下的数据包含被屏蔽的安装、重新安装和再归因的汇总数量。如需详细了解「标记」和「已实施」模式，请参阅<Anchor target="_blank" href="/marketers/zh/docs/beta-fraud-protection-studio#fps-模式">FPS 模式</Anchor>。

<div id="move-from-tagged-to-implemented-mode" />

#### **从「已标记」模式切换到「已实施」模式**

在作弊防护工作台和 Protect360 数据面板中验证数据后，请联系您的 CSM，或发送邮件至 [Support@appsflyer.com](mailto:Support@appsflyer.com)，申请切换到<strong>「已实施」</strong>模式，并开始屏蔽归因伪造流量。

「已实施」模式适用于实时流量，因此 AppsFlyer 会在您切换前审查您的流量。所有客户都可以切换回<strong>「已标记」</strong>模式。

**如需切换到「已实施」模式：**

1. 在**高级安全保护模块**中，前往<strong>「检测状态」</strong>部分，然后点击<strong>「实施」</strong>。系统会弹出窗口，显示有关「已实施」模式的信息。
2. 阅读信息，然后点击 **确定**。
3. 将请求发送给您的 CSM，或发送至 [Support@appsflyer.com](mailto:Support@appsflyer.com)。
4. 等待 AppsFlyer 审核您的流量。 AppsFlyer 会在 24 至 48 小时内将批准或拒绝状态告知您的 CSM。

审核完成后：

* **已批准：已实施**按钮已启用。
* **已拒绝：** 您的 CSM 会与您联系，告知后续步骤。

<div id="what-to-expect-in-implemented-mode" />

#### **「已实施」模式下的预期变化**

切换至「已实施」模式后：

* 检测到存在归因伪造的候选安装会在归因前被屏蔽。这些候选安装不会进入后续流程，也不会计入安装量。 AppsFlyer 中显示的安装量可能会下降，与应用商店中的数据更加接近。
* 被屏蔽的流量在 Protect360 数据面板中显示为**已对伪造归因实施拦截**，在作弊保护工作台的**按检测状态统计的热门应用版本**图表中显示为**已拦截**。
* 报告仅显示汇总数据。可查看应用层级的细分数据。

</Accordion>

<Accordion title="维护和更新配置">

作弊手法会随时间变化，恶意行为者也可能尝试逆向分析检测逻辑。定期维护可确保防护持续有效。

<div id="when-to-update-the-configuration" />

#### **何时更新配置**

如果发现以下情况，请更新设置：

* 通过检测的可疑安装或应用内事件
* 流量模式发生变化
* 发布了新版应用或证书发生变化
* 现有保护措施的有效性下降

<div id="what-you-can-update" />

#### **可更新的内容**

您可以：

* 添加或更新应用证书
* 修改已排除的应用版本
* 重新构建并部署安全模块
* 根据上线状态调整检测模式

<div id="best-practices" />

#### **最佳实践**

* 定期查看高级安全模块洞察
* 应用发布前与开发者协调
* 签名变更后立即更新证书
* 定期重新审视配置，以应对新出现的作弊手法

</Accordion>

<div id="data-visibility" />

## **数据可见性**

高级安全模块的检测结果显示在以下两个位置：

* Protect360 控制面板
* 作弊防护操作台

<Accordion title="Protect360 控制面板">

您可以在**归因伪造**部分查看高级安全模块的检测结果。

数据分为两个 KPI 和一张图表。

**KPI**

* **已标记的归因伪造**：高级安全模块在标记模式下检测到的候选安装数量。
* **已屏蔽的归因伪造**：高级安全模块在实施模式下检测到并屏蔽的候选安装数量。

**图表**

* **归因伪造趋势**：显示高级安全模块的检测结果随时间变化的情况。这张图表显示应用层级的归因伪造检测概况。

<Image align="center" alt="" src="https://files.readme.io/2f9e63d283850d3b1150dfcefff3c3cd47383cb58c4194dbbec3296da807fcb9-39145854862353.png" width="624px" />

</Accordion>

<Accordion title="作弊防护操作台（FPS）">

您可以在作弊防护操作台页面找到高级安全模块。

<div id="how-to-access" />

#### 如何访问

如需访问高级安全模块：

1. 登入 AppsFlyer。
2. 在左侧菜单中，前往配置 > Protect360 > 作弊防护操作台。
3. 使用页面顶部的应用下拉菜单，选择您想要配置的应用。
4. 在左侧菜单中选择高级安全模块卡片。

<div id="the-advanced-security-module-page" />

#### 高级安全模块页面

<Image align="center" alt="" src="https://files.readme.io/a94b0c810f719846ae2882cac2ff1dbe4e32f815ee4e023e65e563199f4e3345-39145848945681.png" width="624px" />

高级安全模块页面分为三个部分。

<div id="detection-status" />

##### 检测状态

* 显示检测模式。这两个选项分别是已实施和已标记。默认设置为**已标记**。

注意：如需更改检测状态，请联系您的 CSM。

<div id="top-app-versions-by-detection-status" />

##### 按检测状态划分的热门应用版本

* 图表显示安装量排名前 5 的应用版本
  * 每个应用版本按以下类别细分：
    * **未标记** - 高级安全模块未检测到的安装候选。
    * **已标记** - 高级安全模块在标记模式下检测到的安装候选。
    * **已屏蔽** - 高级安全模块在已实施模式下检测到的安装候选。所有被屏蔽的安装候选都不会继续执行。

<div id="insights" />

##### 深入分析

深入分析可帮助您了解图表的细分情况。深入分析分为以下三类：

* **所有流量均被屏蔽** - 100% 被屏蔽的应用版本可能表示这些版本尚未加入排除列表。请与您的 CSM 一同检查应用版本排除列表，并考虑将相关应用版本加入列表。
* **所有流量均被标记** - 100% 被标记的应用版本可能尚未加入排除列表。请与您的 CSM 一同检查应用版本排除列表，并考虑将相关应用版本加入列表。
* **标记检测占比高** - 一个或多个应用版本在标记模式下显示高级安全模块检测占比超过 20%。强烈建议您联系您的 CSM，切换到已实施检测模式，以获得最佳效果。

</Accordion>

<Accordion title="常见问题">

<div id="what-is-advanced-security" />

#### 什么是高级安全防护？

高级安全防护是 AppsFlyer Android SDK 的额外保护层，有助于防止归因伪造。这是一种作弊行为，即使没有真实用户安装或使用应用，系统仍会报告虚假激活或事件。

<div id="what-problem-does-advanced-security-solve" />

#### 高级安全防护可解决什么问题？

高级安全防护有助于防止因归因伪造而产生的虚假激活和应用内活动。这些记录会显示在 AppsFlyer 中，但在应用商店或后端系统中并不存在。这有助于减少安装量虚高、数据不一致和广告支出浪费。

<div id="what-is-attribution-spoofing" />

#### 什么是归因伪造？

归因伪造是一种作弊手段：攻击者生成虚假的安装或应用内事件数据，冒充您的应用向 AppsFlyer 发送这些数据。实际上，并没有发生真实的应用安装或用户活动。

<div id="how-does-advanced-security-prevent-attribution-spoofing" />

#### 高级安全防护如何防止归因伪造？

高级安全防护为每个请求添加唯一的验证签名，以核实安装和应用内事件数据是否确实来自您应用中的 SDK。 AppsFlyer 检查该签名，以确认数据真实，且未被伪造或篡改。

<div id="does-advanced-security-affect-the-app-or-user-experience" />

#### 高级安全防护会影响应用或用户体验吗？

不属于。高级安全防护在后台运行，不会改变用户安装或使用应用的方式。所有额外处理均在后台进行，用户不会察觉。

<div id="who-should-use-advanced-security" />

#### 哪些应用适合使用高级安全防护？

高级安全防护尤其适合以下应用：大量与非 SRN 广告平台或网盟合作；应用商店的安装量与 AppsFlyer 数据之间存在无法解释的差异；或怀疑存在难以通过标准方法检测的复杂作弊行为。

<div id="is-advanced-security-available-for-all-platforms" />

#### 高级安全防护适用于所有平台吗？

并非如此。高级安全防护目前仅适用于 Android 应用，面向 Protect360 高级版客户提供。它还兼容所有 AppsFlyer 插件。

<div id="how-do-i-know-advanced-security-is-working" />

#### 如何确认高级安全防护正常运行？

您可以在 Protect360 数据面板和作弊防护操作台中查看检测结果，追踪已标记或已屏蔽的归因伪造流量，并查看一段时间内的趋势。

</Accordion>

<div data-zendesk-anchors="h_01K5EBZV8BY54H332WTWEMYVSA=%E9%87%8D%E8%A6%81%E6%80%A7 what-is-sdk-spoofing=%E4%BB%80%E4%B9%88%E6%98%AF-sdk-%E4%BC%AA%E9%80%A0 h_01KH8MPFJBSN67PSQXX25NG6ZZ=%E4%BB%80%E4%B9%88%E6%98%AF-sdk-%E4%BC%AA%E9%80%A0 about-the-advanced-security-module=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E7%AE%80%E4%BB%8B h_01K5C4BCNRE8JWQ9DA20DJ3A07=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E7%AE%80%E4%BB%8B h_01K9PRQNEWSECTION0001AB=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 prerequisites=%E5%89%8D%E6%9C%9F%E5%87%86%E5%A4%87 h_01K9PRQNEWSECTION0002AB=%E9%87%8D%E8%A6%81%E6%80%A7-1 set-the-advanced-security-module=%E8%AE%BE%E7%BD%AE%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97 h_01KHK6M3CTY4YSCRTSMS707S5Z=%E8%AE%BE%E7%BD%AE%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97 step-1-open-and-select-an-app=%E6%AD%A5%E9%AA%A4-1%E6%89%93%E5%BC%80%E5%B9%B6%E9%80%89%E6%8B%A9%E5%BA%94%E7%94%A8 h_01KH8XDACWA2C46MEEGFMM6J8M=%E6%AD%A5%E9%AA%A4-1%E6%89%93%E5%BC%80%E5%B9%B6%E9%80%89%E6%8B%A9%E5%BA%94%E7%94%A8 step-2-add-certificate=%E6%AD%A5%E9%AA%A4-2%E6%B7%BB%E5%8A%A0%E8%AF%81%E4%B9%A6 h_01KH8XDACYBFZJWHZZCD0JSNGJ=%E6%AD%A5%E9%AA%A4-2%E6%B7%BB%E5%8A%A0%E8%AF%81%E4%B9%A6 step-3-excluded-app-versions-from-detection=%E6%AD%A5%E9%AA%A4-3%E5%8F%8A%E6%97%B6%E6%9B%B4%E6%96%B0%E6%8E%92%E9%99%A4%E7%9A%84%E5%BA%94%E7%94%A8%E7%89%88%E6%9C%AC h_01KH8XDAD08E1JJVVSV9GY4RAB=%E6%AD%A5%E9%AA%A4-3%E5%8F%8A%E6%97%B6%E6%9B%B4%E6%96%B0%E6%8E%92%E9%99%A4%E7%9A%84%E5%BA%94%E7%94%A8%E7%89%88%E6%9C%AC h_01KQ2M8B3N6P0R2T4V7XZ9AD5F=%E5%A4%87%E6%B3%A8 step-4-build-activation=%E6%AD%A5%E9%AA%A4-4%E6%9E%84%E5%BB%BA%E6%BF%80%E6%B4%BB h_01KH8XDAD122D7PWP2367YVNP2=%E6%AD%A5%E9%AA%A4-4%E6%9E%84%E5%BB%BA%E6%BF%80%E6%B4%BB h_01KH8XJXN717M3GDJNPPMWDBHY=%E6%B3%A8%E6%84%8F move-from-tagged-to-implemented-mode=%E4%BB%8E%E5%B7%B2%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E5%88%87%E6%8D%A2%E5%88%B0%E5%B7%B2%E5%AE%9E%E6%96%BD%E6%A8%A1%E5%BC%8F h_01KQ2M7TZ4W9R8XD3VBN5C6HJE=%E4%BB%8E%E5%B7%B2%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E5%88%87%E6%8D%A2%E5%88%B0%E5%B7%B2%E5%AE%9E%E6%96%BD%E6%A8%A1%E5%BC%8F what-to-expect-in-implemented-mode=%E5%B7%B2%E5%AE%9E%E6%96%BD%E6%A8%A1%E5%BC%8F%E4%B8%8B%E7%9A%84%E9%A2%84%E6%9C%9F%E5%8F%98%E5%8C%96 h_01KQ2M8C9D1F3H5K7M0P2R4SXW=%E5%B7%B2%E5%AE%9E%E6%96%BD%E6%A8%A1%E5%BC%8F%E4%B8%8B%E7%9A%84%E9%A2%84%E6%9C%9F%E5%8F%98%E5%8C%96 when-to-update-the-configuration=%E4%BD%95%E6%97%B6%E6%9B%B4%E6%96%B0%E9%85%8D%E7%BD%AE h_01KH8XDAD3M4RARMK7DS7RA08X=%E4%BD%95%E6%97%B6%E6%9B%B4%E6%96%B0%E9%85%8D%E7%BD%AE what-you-can-update=%E5%8F%AF%E6%9B%B4%E6%96%B0%E7%9A%84%E5%86%85%E5%AE%B9 h_01KH8XDAD46P524Z2H8BBZRAR1=%E5%8F%AF%E6%9B%B4%E6%96%B0%E7%9A%84%E5%86%85%E5%AE%B9 best-practices=%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5 h_01KH8XDAD5PVKNPW37PMG3NKHH=%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5 data-visibility=%E6%95%B0%E6%8D%AE%E5%8F%AF%E8%A7%81%E6%80%A7 h_01K5C4BCNTBVDQX8DGTGEAN01T=%E6%95%B0%E6%8D%AE%E5%8F%AF%E8%A7%81%E6%80%A7 how-to-access=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE h_01K5C4BCNZBS424A4PMS7AR8XG=%E5%A6%82%E4%BD%95%E8%AE%BF%E9%97%AE the-advanced-security-module-page=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E9%A1%B5%E9%9D%A2 h_01K5C4BCP14ARR3JMDPMRWZPTT=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E6%A8%A1%E5%9D%97%E9%A1%B5%E9%9D%A2 h_01K5C4BVN5CQVP8HJG1MBV72AW=%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81 h_01K5C4BVN69SK4TBNWPFPWYXPN=%E6%8C%89%E6%A3%80%E6%B5%8B%E7%8A%B6%E6%80%81%E5%88%92%E5%88%86%E7%9A%84%E7%83%AD%E9%97%A8%E5%BA%94%E7%94%A8%E7%89%88%E6%9C%AC h_01K5C4BVN6XA4SNP4TK9SSRHS9=%E6%B7%B1%E5%85%A5%E5%88%86%E6%9E%90 what-is-advanced-security=%E4%BB%80%E4%B9%88%E6%98%AF%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4 h_01KH9HERVW7QE2JXCGBBC206VW=%E4%BB%80%E4%B9%88%E6%98%AF%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4 what-problem-does-advanced-security-solve=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E5%8F%AF%E8%A7%A3%E5%86%B3%E4%BB%80%E4%B9%88%E9%97%AE%E9%A2%98 h_01KH9HERVX8V537KQBSMAR31T8=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E5%8F%AF%E8%A7%A3%E5%86%B3%E4%BB%80%E4%B9%88%E9%97%AE%E9%A2%98 what-is-attribution-spoofing=%E4%BB%80%E4%B9%88%E6%98%AF%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 h_01KH9HERVY5G1J5KQV9ZKTHGXX=%E4%BB%80%E4%B9%88%E6%98%AF%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 how-does-advanced-security-prevent-attribution-spoofing=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E5%A6%82%E4%BD%95%E9%98%B2%E6%AD%A2%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 h_01KH9HERVZAT11WNX99R2EQCPB=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E5%A6%82%E4%BD%95%E9%98%B2%E6%AD%A2%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 does-advanced-security-affect-the-app-or-user-experience=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E4%BC%9A%E5%BD%B1%E5%93%8D%E5%BA%94%E7%94%A8%E6%88%96%E7%94%A8%E6%88%B7%E4%BD%93%E9%AA%8C%E5%90%97 h_01KH9HERW0XFEGCKGJZA6C44HY=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E4%BC%9A%E5%BD%B1%E5%93%8D%E5%BA%94%E7%94%A8%E6%88%96%E7%94%A8%E6%88%B7%E4%BD%93%E9%AA%8C%E5%90%97 who-should-use-advanced-security=%E5%93%AA%E4%BA%9B%E5%BA%94%E7%94%A8%E9%80%82%E5%90%88%E4%BD%BF%E7%94%A8%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4 h_01KH9HERW00N9M05DSF8998JE0=%E5%93%AA%E4%BA%9B%E5%BA%94%E7%94%A8%E9%80%82%E5%90%88%E4%BD%BF%E7%94%A8%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4 is-advanced-security-available-for-all-platforms=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E9%80%82%E7%94%A8%E4%BA%8E%E6%89%80%E6%9C%89%E5%B9%B3%E5%8F%B0%E5%90%97 h_01KH9HERW13WYZYBAGA9XXKW1B=%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E9%80%82%E7%94%A8%E4%BA%8E%E6%89%80%E6%9C%89%E5%B9%B3%E5%8F%B0%E5%90%97 how-do-i-know-advanced-security-is-working=%E5%A6%82%E4%BD%95%E7%A1%AE%E8%AE%A4%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E6%AD%A3%E5%B8%B8%E8%BF%90%E8%A1%8C h_01KH9HERW2CQ76W33ERFTP0FS9=%E5%A6%82%E4%BD%95%E7%A1%AE%E8%AE%A4%E9%AB%98%E7%BA%A7%E5%AE%89%E5%85%A8%E9%98%B2%E6%8A%A4%E6%AD%A3%E5%B8%B8%E8%BF%90%E8%A1%8C" />
