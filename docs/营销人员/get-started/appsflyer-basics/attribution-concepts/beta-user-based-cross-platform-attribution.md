---
title: '[Beta] 基于用户的跨平台归因'
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Cross-Platform Measurement
    - pm-gil-bouchnik
  created_at: '2025-09-16T13:58:09Z'
  edited_at: '2026-12-02T10:07:18Z'
  id: 39104189339793
  locale: zh-cn
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/zh-cn/articles/39104189339793
---
> **At a glance:** 了解什么是基于用户的跨平台归因、其运作方式，以及如何在 AppsFlyer 中进行配置。

<div id="what-is-user-based-attribution" />

## 什么是基于用户的归因？

基于用户的归因是一种跨平台归因模型，依靠持续有效的<Anchor target="_blank" href="/marketers/zh/docs/customer-user-id-field-cuid">客户用户 ID（CUID）</Anchor>关联不同平台上的转化事件。您提供 CUID，系统据此关联您账户内用户的跨平台活动。借助 CUID，系统可将所有活动归因于促成用户首次转化或再互动事件的媒体渠道。

> 📘 **Note**
>
> 如果您希望启用跨平台再互动，请继续阅读本文，了解其基础归因模型。然后，您可以阅读「基于用户归因中的跨平台再互动」，了解具体操作方法。

<div id="a-cross-platform-user-journey-example" />

### 跨平台用户路径示例

例如，用户点击一则 Google 网页广告，然后在桌面浏览器中注册并完成购买。之后，同一用户点击了一则 Instagram 移动端广告，安装移动应用，并再次在应用内购买。一周后，该用户安装了该品牌的 CTV 应用，使用相同的 CUID 登录，并在该应用中开通付费订阅。

由于 CUID 能够在不同平台上持续识别该用户，而 Google 网页广告系列是与该 CUID 关联的首次非自然启动事件，因此后续所有活动 - 包括移动应用内购买和 CTV 订阅 - 都归因于 Google 广告系列。

<div id="user-based-vs-device-based-attribution" />

### 基于用户的归因与基于设备的归因

该模型解决了**基于设备的归因的局限性，即**将每台设备视为不同用户，导致跨平台的用户路径被割裂。**以用户为中心的归因**可使用持续有效的 CUID 关联不同设备上的事件，从而在整个产品线中统一衡量用户活动、准确归因广告系列贡献，并了解用户的真实生命周期价值。

以下用户路径示例说明了基于用户和基于设备的归因差异：

<Image align="center" alt="user-journey.png" src="https://files.readme.io/892efd3cdcaa15848baefdd50e65dcdc9448d423e4b6787c067dcbdd5c801dd0-39104359761169.png" width="2048px" />

用户点击一则 Meta 网页广告，被引导至广告主的网站，然后注册并创建账户。之后，这位用户安装了广告主的 iOS 应用，登录并完成一笔 $50 的购买。几天后，该用户看到一则 YouTube 广告，安装了广告主的 PC 应用，再次登录并完成一笔 $100 的购买。

基于设备的归因将 $0 归因于 Meta Ads，而基于用户的归因则将 $150 归因于 Meta Ads。下表展示了两种模型分别如何对这一路径进行归因：

| 应用内购买事件 | **以设备为中心的归因** | **基于用户的归因（CUID）** |
| --- | --- | --- |
| **iOS 应用购买**（$50） | 归因于**自然流量**（该设备此前未点击过广告） | 归因于 **Meta**（来自最初的网页广告） |
| **PC 应用购买**（$100） | 归因至 **YouTube**（基于近期的设备层级互动） | 归因至 **Meta**（通过 CUID 识别为同一用户） |
| **购买总计**（$150） | **$50 归因于自然**，**$100 归因于 YouTube**（拆分到不同广告系列） | **总计 $150** 归因于 Meta（统一归于单一来源） |

<div id="what-makes-an-event-a-candidate-for-cross-platform-attribution" />

### 什么样的事件可以成为跨平台归因的候选事件？

事件必须满足以下**所有**条件，才会被视为**跨平台归因的候选事件**：

* **包含 CUID：** 事件必须包含有效的<Anchor target="_blank" href="/marketers/zh/docs/customer-user-id-field-cuid">客户用户 ID（CUID）</Anchor>——这是由广告主提供的持久标识符（例如登录 ID 或已进行哈希处理的 email），用于跨设备和平台唯一标识用户。
  * 如果事件缺少 CUID，但具有相同的 `appsflyer_id`，AppsFlyer 可以在较短的处理窗口内为其回填 CUID，回填范围最早可追溯至首个携带 CUID 的事件传入前 4 小时。如需了解更多信息，请参阅下文的 [CUID 补充流程窗口](#cuid-补充处理窗口)。
  * 未携带 CUID、且无法通过 CUID 补充流程补充 CUID 的事件，仍会纳入跨平台归因。在这些情况下，归因将通过其设备层级（传统）归因方法确定。
* **属于某个产品线：** 生成事件的应用必须属于某个**产品线**。产品线是同一品牌下相关应用（例如 iOS、Android 和 CTV 应用）的组合，其归因范围和配置统一管理。如需了解更多信息，请参阅<Anchor target="_blank" href="/marketers/zh/docs/product-line-group-apps-for-cross-platform-attribution#产品线简介">将应用分组以进行跨平台归因</Anchor>。
* **处于非活跃恢复窗口内：** 事件必须发生在**非活跃窗口**内。该窗口是可配置的时段（例如 7 至 390 天），在此期间，CUID 在指定产品线内仍被视为活跃，并符合归因条件。如果在此窗口内未看到该 CUID，则会丢弃其先前的归因映射。
* **包含设备层级归因字段：** 事件必须已包含有效的**设备层级归因参数**（例如媒体渠道、广告系列 ID），这些参数来自 AppsFlyer 的传统设备型归因模型。

<div id="how-is-the-attribution-source-determined" />

### 如何确定归因来源？

此模型将指定用户（CUID）的所有事件归因于推动该用户首次转化的**初始媒体渠道**。

初始媒体渠道按以下逻辑确定归因：

* 对于产品线中每个带有 CUID 的应用内事件，AppsFlyer 会查找该 CUID 对应的**最早**启动事件（即具有有效媒体渠道的启动事件）。
* 通过传统的设备中心型归因归因给该启动事件的媒体渠道，会被视为该应用内事件的归因来源。
* 对于此后与该 CUID 和产品线关联的所有事件，此媒体渠道均作为**跨平台获客归因来源**。
* 如果应用内事件缺少 CUID，AppsFlyer 会尝试在 1–4 小时的[补充处理窗口](#cuid-补充处理窗口)内回填。
* 如果未携带 CUID 的事件在规定的 CUID [补充窗口](#cuid-补充处理窗口)之外传入，仍会纳入跨平台归因。这些事件采用其设备层级（传统）归因方式进行归因。

> 📘 **Note**
>
> AppsFlyer 仅在**同一产品线内**匹配相同的 CUID。我们不会跨不同产品线或客户匹配、推断或共享 CUID。这可以确保严格遵循隐私优先原则，使每位客户的数据相互隔离并保持独立。

<div id="the-cuid-enrichment-processing-window" />

#### CUID 补充处理窗口

CUID 补充处理窗口是指 AppsFlyer 在（1–4 小时）期间处理新传入的应用内事件，以回填缺失的客户用户 ID（CUID）的时段。因此，即使部分应用内事件传入时未携带 CUID，仍可进行跨平台归因。

**CUID 补充机制的工作原理**

* AppsFlyer 每 1–4 小时运行一次处理任务。
* 如果未具有 CUID 的事件与另一条具有 CUID 的事件具有相同的 `appsflyer_id`，AppsFlyer 会回填缺失的 CUID。
* 此串联操作仅适用于处理窗口内收到的事件。

**CUID 补充示例**

* **8:01**：记录了一次*首次打开应用*事件，其 `appsflyer_id = XYZ`。
* **9:00**：记录了一次*注册*事件，其 `cuid = 123`，`appsflyer_id = XYZ`。
* **12:00**：4 小时的处理窗口结束。 AppsFlyer 将 `cuid = 123` 追溯串联到*首次打开应用*事件。
* **12:30**：记录了一次*购买*事件，其 `appsflyer_id = XYZ`  ，但该事件
* 没有 CUID。由于事件在窗口关闭后才传入，AppsFlyer 不会将 `cuid = 123` 与该事件关联。

**CUID 补全限制**

* 未携带 CUID 且**在 1–4 小时处理窗口之外传入**的事件，会使用传统 AppsFlyer 归因方法进行归因，并计入跨平台归因方法的结果。
* 超过处理窗口后，**不会追溯应用** CUID 拼接。

> 👍 **Tip**
>
> 为尽可能提高跨平台匹配率，请确保发送的每个应用内事件都包含 CUID。 CUID 由您提供，仅在您的账户内使用。您有责任取得使用它所需的任何用户同意。

<div id="set-up-cross-platform-attribution" />

## 设置跨平台归因

要设置跨平台归因，您需要在 AppsFlyer 中完成几项设置，并在应用代码中实现特定的 SDK 功能。

* **在 AppsFlyer 中**，将应用分配到产品线，启用跨平台归因，并指定非活跃状态恢复窗口。如需了解详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/product-line-group-apps-for-cross-platform-attribution#如何设置产品线">设置产品线</Anchor>。
* **在应用中**，配置 AppsFlyer SDK 发送包含 CUID 的事件。如需查看开发者说明，请参阅[设置客户用户 ID](https://dev.appsflyer.com/hc/docs/set-customer-user-id)。

<div id="view-cross-platform-attribution-results" />

## 查看跨平台归因结果

* **报告：** 如需查看跨平台归因结果，请参阅<Anchor target="_blank" href="/marketers/zh/docs/end-user-events-cross-platform-report-in-data-locker">Data Locker 终端用户事件跨平台报告</Anchor>。
* **My Dashboards：** 可通过「跨平台」模板查看。如需了解如何选择数据面板模板，请参阅<Anchor target="_blank" href="/marketers/zh/docs/my-dashboards#create-dashboard">创建自定义数据面板</Anchor>。

<div id="frequently-asked-questions-faqs" />

## 常见问题 (FAQs)

<Accordion title="为什么跨平台归因结果与传统 AppsFlyer 归因结果不同？">

造成这种差异的原因有以下几种。

<div id="different-attribution-logic" />

#### 归因逻辑不同

* <strong>跨平台归因以用户为中心。</strong>它使用 CUID 关联用户活动，并将该用户后续的所有活动归因到产品线内该用户所属的广告系列群组中。
* **传统 AppsFlyer 归因以设备为基础**（每台设备对应一个 AppsFlyer ID）。因此，同一真实用户使用多台设备或多个平台时，可能被计为不同用户，并归因于不同触点。

**影响：** 即使总收入相近，按媒体渠道或广告系列划分的收入也可能出现显著变化。

<div id="different-attribution-date" />

#### 归因日期不同

* 在经典群组和 LTV 结果中，归因日期为用户首次打开应用的日期；对于网页，则为用户首次获客的日期。
* 在跨平台获客视图中，归因日期为用户跨平台首次获客的日期。启用跨平台再互动后，归因日期为最近一次非自然渠道带来的应用打开日期。

因此，与经典归因相比，跨平台归因中的部分指标可能会被归因至更早的日期。

</Accordion>

<div data-zendesk-anchors="what-is-userbased-attribution=%E4%BB%80%E4%B9%88%E6%98%AF%E5%9F%BA%E4%BA%8E%E7%94%A8%E6%88%B7%E7%9A%84%E5%BD%92%E5%9B%A0 h_01K59D3JXN9P5ZN40WX957CHKC=%E4%BB%80%E4%B9%88%E6%98%AF%E5%9F%BA%E4%BA%8E%E7%94%A8%E6%88%B7%E7%9A%84%E5%BD%92%E5%9B%A0 a-crossplatform-user-journey-example=%E8%B7%A8%E5%B9%B3%E5%8F%B0%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E7%A4%BA%E4%BE%8B h_01K59D3JXN4WJ3HN0AXN58N877=%E8%B7%A8%E5%B9%B3%E5%8F%B0%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E7%A4%BA%E4%BE%8B userbased-vs-devicebased-attribution=%E5%9F%BA%E4%BA%8E%E7%94%A8%E6%88%B7%E7%9A%84%E5%BD%92%E5%9B%A0%E4%B8%8E%E5%9F%BA%E4%BA%8E%E8%AE%BE%E5%A4%87%E7%9A%84%E5%BD%92%E5%9B%A0 h_01K59D3JXN3EXS90N2AX7DXV3B=%E5%9F%BA%E4%BA%8E%E7%94%A8%E6%88%B7%E7%9A%84%E5%BD%92%E5%9B%A0%E4%B8%8E%E5%9F%BA%E4%BA%8E%E8%AE%BE%E5%A4%87%E7%9A%84%E5%BD%92%E5%9B%A0 what-makes-an-event-a-candidate-for-crossplatform-attribution=%E4%BB%80%E4%B9%88%E6%A0%B7%E7%9A%84%E4%BA%8B%E4%BB%B6%E5%8F%AF%E4%BB%A5%E6%88%90%E4%B8%BA%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0%E7%9A%84%E5%80%99%E9%80%89%E4%BA%8B%E4%BB%B6 h_01K59D3JXNNYZHYFAPRH50E4Z4=%E4%BB%80%E4%B9%88%E6%A0%B7%E7%9A%84%E4%BA%8B%E4%BB%B6%E5%8F%AF%E4%BB%A5%E6%88%90%E4%B8%BA%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0%E7%9A%84%E5%80%99%E9%80%89%E4%BA%8B%E4%BB%B6 how-is-the-attribution-source-determined=%E5%A6%82%E4%BD%95%E7%A1%AE%E5%AE%9A%E5%BD%92%E5%9B%A0%E6%9D%A5%E6%BA%90 h_01K59D3JXNGNZYAYPG13SZ98V1=%E5%A6%82%E4%BD%95%E7%A1%AE%E5%AE%9A%E5%BD%92%E5%9B%A0%E6%9D%A5%E6%BA%90 the-cuid-enrichment-processing-window=cuid-%E8%A1%A5%E5%85%85%E5%A4%84%E7%90%86%E7%AA%97%E5%8F%A3 h_01K59D3JXN5CYVB6F84DTRBZS9=cuid-%E8%A1%A5%E5%85%85%E5%A4%84%E7%90%86%E7%AA%97%E5%8F%A3 set-up-crossplatform-attribution=%E8%AE%BE%E7%BD%AE%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0 h_01K59D3JXNH84WMZ6PQ4BVF44B=%E8%AE%BE%E7%BD%AE%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0 view-crossplatform-attribution-results=%E6%9F%A5%E7%9C%8B%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0%E7%BB%93%E6%9E%9C h_01K59D3JXNGGG4AKEXM9Q9KA6A=%E6%9F%A5%E7%9C%8B%E8%B7%A8%E5%B9%B3%E5%8F%B0%E5%BD%92%E5%9B%A0%E7%BB%93%E6%9E%9C frequently-asked-questions-faqs=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98-faqs h_01KNSGZXB1EFD78QSA8B28XCN9=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98-faqs different-attribution-logic=%E5%BD%92%E5%9B%A0%E9%80%BB%E8%BE%91%E4%B8%8D%E5%90%8C h_01KNSG79PE8RFRSHYWGTGWN4VV=%E5%BD%92%E5%9B%A0%E9%80%BB%E8%BE%91%E4%B8%8D%E5%90%8C different-attribution-date=%E5%BD%92%E5%9B%A0%E6%97%A5%E6%9C%9F%E4%B8%8D%E5%90%8C h_01KNSG79PEBXX0H14B9SQZ0W83=%E5%BD%92%E5%9B%A0%E6%97%A5%E6%9C%9F%E4%B8%8D%E5%90%8C" />
