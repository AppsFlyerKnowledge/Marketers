---
title: 应用内事件概览
metadata:
  keywords:
    - ios
    - Rich
    - In-App
    - android
    - Advertisers
    - In app events
    - Marketers
    - inapp events
    - attribution
    - inapp
    - inapp events attribution
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2017-11-02T08:12:51Z'
  edited_at: '2026-12-11T16:42:26Z'
  id: 115005544169
  locale: zh-cn
  section: In-app events
  section_id: 6551285343761
  url: https://support.appsflyer.com/hc/zh-cn/articles/115005544169
---
> **At a glance:** 记录归因于媒体渠道和广告系列的激活后应用内事件（如登录、注册或应用内购买）。

<div id="why-record-in-app-events" />

## 为什么要记录应用内事件？

应用内事件可帮助您了解应用中发生的情况，是判断应用用户价值和**不同媒体渠道带来的流量质量**的理想工具。记录应用内事件有助于衡量 ROI（投资回报率）和 LTV（用户生命周期价值）等关键表现指标（KPI）。

用户注册、完成教程、将商品加入购物车或购买时，应用内事件数据可以记录这些事件及其详情。如果要分析激活后的用户行为，就必须启用应用内事件。

<div id="about-in-app-events" />

## 关于应用内事件

应用内事件包含事件名称，也可以包含事件参数。为应用内事件添加事件参数后，它仍称为应用内事件。事件参数可提供有关事件的更多背景信息和详情。例如，您不仅可以知道用户完成了预订，还可以通过事件参数了解购买类型、目的地和收入等详情。

<Image align="center" alt="travel.png" src="https://files.readme.io/0ebe64e7aa3ccc40ef014c55ee3a91edf678e21b2d00a7f8be1298d6b494e925-30858351609617.png" />

> 👍 **Tip**
>
> 如需进一步了解应用内事件？请查看 <Anchor target="_blank" href="https://elevate.appsflyer.com/learn/course/7774/play/18613/in-app-events-and-integrated-partners-part-1">AppsFlyer 学习门户上的这门简短实用的课程</Anchor>。

<div id="predefined-and-custom-events" />

### 预定义和自定义事件

您的开发人员需要在应用中的相关位置添加代码后您才能发送对应的应用内事件。事件名称和事件参数分为以下几种：

* **预定义**：这类事件名称和事件参数常用于不同的应用。基于以下原因，我们强烈建议您尽可能使用<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-event-structure#预定义事件名称">预定义事件名称</Anchor>和<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-event-structure#预定义事件参数">预定义事件参数</Anchor>：
  * 预定义命名便于将事件顺利映射到渠道。
  * 如果 AppsFlyer 决定更改任何事件或事件参数的名称，您的对接仍可向后兼容。
* **自定义：** 这类事件名称和参数由您针对应用中的特定用户场景定义。您可以使用任意字符串作为自定义事件名称或参数名称，但请注意，自定义事件需要由您的开发者维护。请参阅[提示](/docs/in-app-events-overview#tips)和[限制](/docs/in-app-events-overview#limitations)。

<div id="revenue-in-in-app-events" />

## 应用内事件中的收入

以下几个部分将说明如何向 AppsFlyer 发送收入事件，以及如何映射事件中包含的参数。不过，请注意，订阅 ROI360 后，您可以获得最准确、最新的可用成本和收入数据（包括应用内购买、订阅和广告产生的收入数据）。<Anchor target="_blank" href="/marketers/zh/docs/roi360-guide-cost-and-revenue-data">进一步了解 ROI360</Anchor>

<Accordion title="事件收入">

报告收入时，默认使用 `af_revenue` 参数。通过 `af_revenue` 发送的收入会用于 AppsFlyer 各产品中的所有收入指标（数据面板、LTV、群组、ROAS、ROI），也会包含在向渠道发送的回传中。请务必根据您的业务逻辑，选择能实际产生收入的应用内事件来使用该参数。

如果您还想按自己的逻辑报告收入，例如扣除应用商店费用和税费后的收入，也可以额外发送 `af_net_revenue`。该参数用于补充 `af_revenue`，而不是取代它。详见下文[净收入](#net-revenue)。

* <Anchor target="_blank" href="/marketers/zh/docs/basic-sdk-integration-guide#record-revenue">在 SDK 中记录收入</Anchor>
* 在 Unity 中记录收入

用户取消购买或您发放退款时，也可以记录负收入。要记录负收入，只需在传递给 `af_revenue` 的收入值前加上负号（-）

收入值中仅可包含数字（必要时可以使用小数点）：

* **请勿** 添加任何其他字符，也不要以其他方式设置收入值的格式。也就是说，不能使用逗号、货币符号（例如 $）、特殊字符或文本。
* AppsFlyer 提供的收入值具有**最多 5 位小数精度**。
* 该值的范围应为 -1,000,000 至 1,000,000 美元，或等值的原始货币金额。超出此范围的值会出现在原始数据报告中，但不会出现在汇总报告中。
* 示例：1234.56
* 如果以字符串形式发送收入，双引号内的值必须有效。例如："1234.56"。

<div id="note" />

> 📘 **注意**
>
> AppsFlyer 在 `af_revenue` 中显示从 SDK 发送的准确收入。除非开发者在 SDK 向 AppsFlyer 发送数据前已计算增值税、应用商店抽成等项目，否则该金额不包含这些计算结果。如果您想报告扣除这些费用后的收入，请通过 `af_net_revenue` 额外发送（参阅[净收入](#net-revenue)）。

`af_currency` 表示 `af_revenue`（或 `af_price`）中所用的币种。如果事件参数中缺少 `af_currency`，AppsFlyer 会以默认值「USD」发送该参数。

您可以使用 `af_price` 作为不计入收入的金额参数（例如在「加入购物车」事件中）。该参数代表商品单价，所有购买的总金额记录在 `af_revenue` 参数中。

</Accordion>

<Accordion title="Net revenue">

如果您希望按自己的逻辑计算收入金额，例如报告扣除应用商店费用或税费后的收入、毛利，或扣除服务费后的收入，可以额外使用 `af_net_revenue` 参数报告收入。

`af_net_revenue` **不能取代** `af_revenue`。如需报告净收入，请继续照常发送 `af_revenue`，并同时发送 `af_net_revenue`。

* 与 `af_revenue` 一样，其货币单位由 `af_currency` 决定（默认为 USD）。
* 由于 SDK 没有为 `af_net_revenue` 预定义常量，您必须将其作为自定义参数发送，并将参数键设为 `af_net_revenue`。
* 净收入用于 <Anchor target="_blank" href="/marketers/zh/docs/my-dashboards#metrics">My Dashboards</Anchor> 中的净值指标（净收入、净 ROI、净 ROAS、净 ARPU 和净利润）。

<div id="note-1" />

> 📘 **备注**
>
> 如果您使用 <Anchor target="_blank" href="/marketers/zh/docs/about-roi360-store-revenue">ROI360 商店收入</Anchor>，应用内购买事件和订阅事件的 `af_net_revenue` 会自动填充，因此您无需为这些事件发送 `af_net_revenue`。净收入等于总收入减去应用商店费用和税费。

</Accordion>

<Accordion title="收入数据的货币单位">

了解 AppsFlyer 如何处理货币设置和货币换算非常重要。

应用设置中的货币与应用内事件使用的货币不同时，AppsFlyer 会通过货币换算处理两者之间的差异。

<Image align="center" alt="revenue_normalization_flow.png" src="https://files.readme.io/f890d34168f92202c94da4bfa548bd0f471c98dec9c8d4282b2549f5878e9321-46334674326033.png" />

上图展示了以下流程：

1. 发送应用内事件——每个事件使用的货币不同
2. AppsFlyer 将所有货币统一换算为美元
3. AppsFlyer 处理收入数据
4. 数据面板按应用设置中的货币显示收入数据
5. AppsFlyer 会在原始数据报告中同时用事件货币和应用配置中的指定货币填充收入数据

AppsFlyer 使用 <Anchor target="_blank" href="https://openexchangerates.org/">Open Exchange Rates</Anchor> 进行货币换算。汇率每小时更新一次。 AppsFlyer 每次进行货币换算时，都会使用最近一次每小时更新的汇率。

<div id="currency-conversion" />

#### 货币换算

<span id="h_01HDBZW9XERK3VN1GS8GHM911W"></span>**示例**

您在应用配置中将货币设置为 GBP。一位法国用户使用您的应用购买了一件产品。该商品的价格以 EUR（€）计算。您发送给 AppsFlyer 的应用内事件如下：

```java
Map<String, Object> eventValue = new HashMap<String, Object>();
eventValue.put(AFInAppEventParameterName.REVENUE,200);
eventValue.put(AFInAppEventParameterName.CONTENT_TYPE,"category_a");
eventValue.put(AFInAppEventParameterName.CONTENT_ID,"1234567");
eventValue.put(AFInAppEventParameterName.CURRENCY,"EUR");
AppsFlyerLib.getInstance().trackEvent(getApplicationContext() , AFInAppEventType.PURCHASE , eventValue);
```

在这种情况下，AppsFlyer 先将收入从 EUR 换算为 USD，再换算为 GBP。假设汇率为 €1 = $1.13。那么 €200 换算后为 $226.85。接下来，AppsFlyer 将 USD 换算为 GBP。假设汇率为 $1 = £0.78。那么 $226.85 换算后为 £176.92。

<div id="currency-display" />

#### 货币显示

<Anchor target="_blank" href="/marketers/zh/docs/app-settings#localization-currency">货币在应用配置中设置</Anchor>。数据面板会以您在应用配置中设置的货币显示数据。无论您发送的应用内事件使用哪种货币，数据面板始终以您在应用配置中设置的货币显示收入。

<span id="h_01HDBZW9XEQNG1RDH7A8H002ZD"></span>**示例**

假设您发送的应用内事件使用的货币与应用配置中的货币不同，或完全未指定货币。在此示例中，应用配置中的货币设为 **GBP**。

您向 AppsFlyer 发送了以下三个应用内事件。

1. 事件 A 的收入为 **234**，货币为 **GBP**
2. 事件 B 的收入为 **171**，货币为 **EUR**
3. 事件 C 的收入为 **171**，但**未指定货币信息**

<div id="revenue-data-in-the-dashboard" />

#### 数据面板中的收入数据

数据面板中显示的收入，是将应用内事件货币先换算为 USD，再换算为应用设置货币后的最终**换算值**。

如果事件中未指定货币，**AppsFlyer 默认使用 USD**。数据面板中显示的事件和收入如下：

| 应用内事件 | 独立用户数 | 事件发生次数 | 收入 |
| --- | --- | --- | --- |
| A | 1 | 1 | £234 |
| B | 1 | 1 | £149.4 - 先从 EUR 换算为 USD，再换算为 GBP。 |
| C | 1 | 1 | £132.9 - 未指定货币，因此默认使用 USD。直接从 USD 换算为 GBP。 |

<div id="revenue-data-in-raw-data-reports" />

#### 原始数据报告中的收入数据

如果您在应用设置中将货币设为 **GBP**，但发送的应用内事件使用其他货币，原始数据报告会同时显示以应用设置货币和应用内事件货币为单位的收入。

如果您在应用设置中将货币设为 **GBP**，但发送的应用内事件未指定货币，原始数据报告会同时显示以应用设置货币和 USD 为单位的收入。

应用内事件原始数据报告中显示的事件和收入如下：

| 活动 | Event Revenue（事件收入） | Event Revenue Currency（事件收入币种） | 以 GBP 为单位的事件收入 |
| --- | --- | --- | --- |
| A | 234 | GBP | 234 |
| B | 171 | EUR | 149.4 - 先从 EUR 换算为 USD，再换算为 GBP。 |
| C | 171 | USD | 132.9 - 未指定货币，因此默认使用 USD。并直接从 USD 换算到 GBP。 |

</Accordion>

<div id="sending-events" />

## 发送事件

您可以通过以下几种方式向 AppsFlyer 发送应用内事件：

* <Anchor target="_blank" href="/marketers/zh/docs/sdk-integration-overview">**AppsFlyer SDK：**</Anchor>这是发送事件最常见的方式。您可以在 SDK 层级使用 AppsFlyer 应用内事件 API 发送应用内事件，记录用户在应用中的行为。
* <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">**Server-to-server (S2S) API：**</Anchor>使用服务器到服务器（S2S）API，直接将发生在移动应用之外的事件发送到 AppsFlyer。例如，如果某位用户同时活跃于 Web 端和移动端，您可以记录来自这两个来源的事件，并在 AppsFlyer 中将这些事件归因到同一用户。它可以是应用内事件，也可以是其他事件，例如：网站事件、呼叫中心事件或实体店购买事件。
* <Anchor target="_blank" href="/marketers/zh/docs/purchase-and-subscription-validation-overview">**购买凭证验证**</Anchor>：这是一种安全机制，由 Apple、Google 等支付平台验证应用内购买是否确实如报告所述发生。验证购买是防止内购刷单的主要手段。您还可以通过该机制查看真实的收入数据，并筛除未完成的应用内购买。
* <Anchor target="_blank" href="/marketers/zh/docs/in-app-events-for-hybrid-apps">**混合应用：**</Anchor>这类应用结合了原生视图和 HTML 内容，也可以记录应用内事件。但由于 SDK 只能从原生端发送事件，开发者必须将所有事件数据转发给原生代码。

<div id="setting-up-in-app-events" />

## 设置应用内事件

应用内事件的设置流程需要市场人员和开发者共同参与，具体如下：

| 步骤 | 角色 | 事项 | 详情 |
| --- | --- | --- | --- |
| 1 | 广告主 | 确定您想要衡量的应用内事件。[定义](/docs/in-app-events-overview#defining-an-inapp-event)<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-event-structure#预定义事件名称">事件名称</Anchor> 和<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-event-structure#预定义事件参数">事件参数</Anchor>，并告知您的开发者。 | 建议先从 3-5 个事件开始，将其用作衡量用户质量的 KPI（例如购买、注册和分享）。事件参数为可选项，您可以为任意事件名称设置任意事件参数。<br /><br />如需了解常见的应用内事件，请参阅 [按业务领域推荐的事件](/docs/in-app-events-overview#recommended-events-by-business-vertical)。 |
| 2 | 开发者 | 在应用中的相关位置添加代码。 | 开发者文档请参见<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/in-app-events-sdk">此处</Anchor>。 |
| 3 [可选] | 广告主 | 与开发者协作设置<Anchor target="_blank" href="/marketers/zh/docs/customer-user-id-field-cuid">客户用户 ID 字段（CUID）</Anchor>。 | 该字段有助于以 CUID 为键，将 AppsFlyer 归因数据与您的其他数据进行交叉对照，从而丰富应用内事件数据。 |
| 4 [可选] | 广告主 | 在数据面板中，将<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration#事件映射">事件映射</Anchor>到相关合作伙伴。 | 这是一项持续性任务，具体取决于您对接的渠道。 |

<Accordion title="定义应用内事件">

确定要衡量的应用内事件后，请使用<Anchor target="_blank" href="https://evgen.appsflyer.com/">应用内事件生成器</Anchor>，按以下步骤定义事件和参数：

1. 选择最适合您要记录的场景的事件名称。
2. 选择要与该事件关联的事件参数。选择能为事件提供更多背景信息、丰富事件数据的参数。
3. 应用内事件生成器会根据您的设置生成相应代码并打包成压缩文件，请在生成器页面下载该文件并发送给您的开发人员。

<span id="h_01HDBZW9XFN2B8AC18VW99G8Z6"></span>**示例**

某电商应用的营销人员希望记录用户浏览的内容类型，以便了解哪些类别最受欢迎，并将产品浏览数据与销售数据关联起来。

下表为该市场人员发送给开发人员的事件结构范例：

<table><thead><tr><th>Event name （事件名称）</th><th>事件参数</th><th>参数值</th><th>事件何时触发？</th></tr></thead><tbody><tr><td rowspan="3">af_content_view</td><td>af_price</td><td>产品价格</td><td rowspan="3"><span>当用户浏览特定的商品详情页时</span></td></tr><tr><td><span>af_content_type</span></td><td><span>商品品类名称，如鞋类</span></td></tr><tr><td><span>af_content_id</span></td><td><span>商品ID，如SKU</span></td></tr></tbody></table>

</Accordion>

<Accordion title="针对各业务垂类的推荐事件">

下表所列的文章是我们针对各垂类推荐的常见应用内事件，其中包含实例和流程。

| 业务垂类 | 文章标题 |
| --- | --- |
| <Image alt="InApp_Events_games.png" src="https://files.readme.io/ee2d46ddf11a6a6cacc95399ffd778d6613ecdd905d237cd971073e095cada5b-20659444711953.png" width="38px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-gaming-app-events">游戏类应用事件推荐</Anchor> |
| <Image alt="InApp_Events_ecommerce.png" src="https://files.readme.io/c6497d250c22c7de5c13f01278ac72d8b3117bc60712ba3fe40ad24efcdc4947-360019350097.png" width="37px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-ecommerce-app-events">电商类应用内事件推荐</Anchor> |
| <Image alt="InApp_Events_streaming.png" src="https://files.readme.io/27f2f38b0ce7d242580c60edeff730079a3801f98ff0d7cb8a605380ed11071f-20659453813905.png" width="39px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-entertainment-app-events">娱乐类应用事件推荐</Anchor> |
| <Image alt="banking.png" src="https://files.readme.io/260638f807a43f42c6ff99bb72b8d4113b2df09436b9322a820888ad3f8a01ae-20659476893969.png" width="36px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-finance-and-banking-app-events">金融银行类应用内事件推荐</Anchor> |
| <Image alt="InApp_Events_lending.png" src="https://files.readme.io/e3465ee913a65a215f1c224db20d4f1fd61fd0bf488b798073c94b4e8387d252-20659507679889.png" width="36px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-p2p-lending-app-events">P2P贷款类应用事件推荐</Anchor> |
| <Image alt="education.png" src="https://files.readme.io/fb036c8f3b0cb4cc06a5284c26089bbb361273ab628bc5b740692bc49e7a2c40-20659493109393.png" width="37px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-online-education-app-events">在线教育类应用内事件推荐</Anchor> |
| <Image alt="InApp_Events_ride.png" src="https://files.readme.io/3901cfcc0cc821cc9c93edbe806bc2d570698be366b76b3710cb60e9aa190d91-20659532208401.png" width="37px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-ride-hailing-app-events">打车类应用事件推荐</Anchor> |
| <Image alt="InApp_Events_flight.png" src="https://files.readme.io/7a09c4a641dd5e797bffc41a6e66b20efe5660721f37abac3dd12ac83688b37b-20659533911697.png" width="38px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-flight-booking-app-events">机票预订类应用内事件推荐</Anchor> |
| <Image alt="InApp_Events_hotel.png" src="https://files.readme.io/ffc23cc65b6b6cfe99c12e988cca3df6667058b7e3a672db3639472a17602546-20659548553745.png" width="37px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-hotel-booking-app-events">酒店预订类应用事件推荐</Anchor> |
| <Image alt="5669_Healthcare_icon_3.png" src="https://files.readme.io/bb4bb46d842d1f2d08da548724e7d69910b0a050302fcdbd1500a8ebef325516-20659200427281.png" width="37px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-healthcare-app-events">医疗保健类应用事件推荐</Anchor> |
| <Image alt="telecommunications_icon.png" src="https://files.readme.io/42f1aac3b825957d9d0584d83480c441b9d53665cc6cf1a6b8cd1803bb9b6121-20659194885393.png" width="39px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-telecommunication-app-events">电信类应用事件推荐</Anchor> |
| <Image alt="InApp_Events_eWallet.png" src="https://files.readme.io/4d2ed4994bbe8e8eca7009b8ec8f5dbf22a626421a7a1efb213ddb4a12c7b487-4402543191825.png" width="39px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-ewallet-app-events">电子钱包类应用事件推荐</Anchor> |
| <Image alt="soccer_ball.png" src="https://files.readme.io/2c5150b2c50ec166878cd976154dc81c0dc8a1e710fa8869aa582b535313b464-4413968925585.png" width="39px" /> | <Anchor target="_blank" href="/marketers/zh/docs/recommended-sports-betting-events">体育博彩类应用内事件推荐</Anchor> |

</Accordion>

<Accordion title="查看应用内事件数据">

用户从某个媒体渠道安装应用后，该用户整个生命周期内发生的应用内事件都会归因到这个渠道。事件数据以<Anchor target="_blank" href="/marketers/zh/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">用户生命周期价值或活动数据</Anchor>的形式呈现。

您可在下列板块中查看应用内事件数据：

* 数据面板概览页面：展示实时 LTV 获客（UA）表现。**注意**：这包括通过应用内事件上报的自然用户和非自然用户的收入，以及经过<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因</Anchor>的再营销收入。
* 事件页面：显示各媒体渠道的 LTV 应用内事件表现
* <Anchor target="_blank" href="/marketers/zh/docs/activity-dashboard">活跃面板</Anchor>：显示选定时间段内的应用内用户行为数据。
* <Anchor target="_blank" href="/marketers/zh/docs/raw-data-reporting-overview">应用内事件原始数据报告</Anchor>： 显示活动数据，即按时间顺序列出所有用户执行的操作。该报告包含事件参数值，如：

  ```json
  {
    "af_level":"10",
    "af_score":"3387",
    "arena":"7",
    "char_type":"paladin"
  }
  ```

  请注意，原始数据报告是高级功能。

<div id="note-2" />

> 📘 **说明**
>
> 应用内事件参数值仅在<Anchor target="_blank" href="/marketers/zh/docs/raw-data-reporting-overview#in-app-events应用内事件">应用内事件原始数据报告</Anchor>中提供。这些参数值不会显示在概览、事件或活动数据面板中，也不会出现在汇总数据报告中。

</Accordion>

<Accordion title="提示">

设置应用内事件名称和参数时请注意以下几点：

* 为确保原始数据报告中的数据一致性，我们建议在各平台上使用相同的应用内事件名称和结构，并对其做出相同的定义。
* 尽量减少使用的事件数量，以便比较不同来源的用户质量。
* **请务必保护用户隐私。请勿在应用内事件值中填入可直接识别用户身份的受限数据**。**例如，电子邮件地址、姓名、身份证件号码，以及某些地区的邮政编码。如需了解有关受限数据的更多信息，请参阅**<Anchor target="_blank" href="https://www.appsflyer.com/legal/services-privacy-policy/">**服务隐私政策**</Anchor>。
* 请注意，AppsFlyer 在<Anchor target="_blank" href="https://www.appsflyer.com/services-privacy-policy/#engagementinformation">互动</Anchor>期间会收集设备的 IP 地址。在某些司法管辖区或使用场景中， IP 地址可能被视为个人身份识别信息（PII）。我们仅使用 IP 地址来获取粗粒度的地理位置信息（城市、行政区划层级），而非详细地址。如有需要，您可选择 <Anchor target="_blank" href="/marketers/zh/docs/apply-ip-masking-to-user-data">掩盖 IP 地址</Anchor> ，不让这些信息出现在原始数据报告中。
* 应用内事件是 AppsFlyer 中收入数据的唯一来源。您可以为每个事件附加特定的收入值，并在应用的数据面板中查看。详情请参考[变现参数](/docs/in-app-events-overview#revenue-events)。 ![revenue_data.png](https://files.readme.io/9ada01568583ef5eb7d39ca09b2ae9dd68afb9415859574f35c477cf46d6272c-46334666577425.png)

</Accordion>

<Accordion title="局限性">

设置应用内事件名称和参数时请注意以下几点：

* 建议仅使用小写字母和数字（a-z 和 0-9）来命名您的应用内事件。事件名称区分大小写，因此 af\_purchase 和 af\_PURCHASE 在原始数据中是两个不同的事件。但在汇总报告和数据面板中（例如「概览」或「事件」），事件名称仅支持小写字母，因此这些事件会被视为同一个事件并合并显示。
* 每天最多支持 300 个不同的事件。<Anchor target="_blank" href="/marketers/zh/docs/measure-exceeded-dimensions-and-cardinality-limits#exceeded_events_limit">了解更多</Anchor>
* 用户安装应用后完成的前 100 个事件才会统计独立用户数，之后的事件不再统计该指标。
* 事件名称不能以下列字符开头： " = + -
* 事件值中不能包含 + 字符，但编码后的 URL 或按 <Anchor target="_blank" href="https://www.w3schools.com/tags/ref_urlencode.ASP">ASCII</Anchor> 编码的情况除外。
* 事件名称不能包含空格。可以在事件名称前后使用下划线代替空格（low dashes）。
* 事件值不能超过 2,000 个字符，否则原始数据报告可能会截断过长的事件值。但如果事件来自 SDK，建议将事件值控制在 1,000 个字符以下，确保通过 HTTP 请求发送时载荷不会被截断。
* 如果事件值中包含引荐 URL，则必须对其进行<Anchor target="_blank" href="https://www.w3schools.com/tags/ref_urlencode.ASP">URL 编码</Anchor>。
* Meta Ads 对事件名称和参数有一些限制。点击<Anchor target="_blank" href="https://developers.facebook.com/docs/app-events/faq#limits">此处</Anchor>了解相关限制。

</Accordion>

<div id="faq" />

## 常见问题

以下部分包含有关应用内事件的各种常见问题。

<Accordion title="如何使用收入参数？">

您可以使用任何参数名称和事件发送收入值。但是，要在 AppsFlyer 原始数据和汇总数据中记录收入（包括[负收入](/docs/in-app-events-overview#revenue-events)），您必须使用 `af_revenue` 参数。请务必仅在应用内事件根据您的业务逻辑实际产生收入时使用该参数。

`af_currency` 表示 `af_revenue`（或 `af_price`）中金额的币种。如果事件中没有配置af\_currency参数，AppsFlyer会以默认值“USD”（美元）为单位发送数据。如需详细了解 `af_revenue` 参数，请参阅[收入归因指南](/docs/in-app-events-overview#revenue-events)。

如果您还想按自己的逻辑报告收入，例如扣除费用和税款后的收入，请在发送 `af_revenue` 的同时，将 `af_net_revenue` 作为自定义参数发送。 `af_net_revenue` 不会替代 `af_revenue`。如需了解更多信息，请参阅[净收入](#net-revenue)。

</Accordion>

<Accordion title="AppsFlyer 如何对事件进行归因？">

AppsFlyer 会将应用内事件归因到最初带来应用激活的媒体渠道。

应用安装（首次打开应用）后，AppsFlyer 会使用多种<Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model#归因方法">归因方法</Anchor>确定该安装的归因。同时，AppsFlyer SDK 会创建一个新的唯一 <Anchor target="_blank" href="/marketers/zh/docs/about-device-identifiers#appsflyer-id">AppsFlyer ID</Anchor>，并将其与归因详情关联。

此后，同一设备在该应用中发生的每个应用内事件都会带有此 ID。这样，AppsFlyer 就能将该事件归因于最初的媒体渠道。广告主可以使用此 ID 追踪用户在其应用中的完整用户路径。

近期被再营销的用户所触发的事件可能会发生<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">双重归因</Anchor>。

以下情况下，AppsFlyer 会将已归因应用激活的事件归因为**自然**：

* 媒体渠道的条款[要求删除用户层级数据](/docs/in-app-events-overview#how-long-does-appsflyer-retain-userlevel-data-and-what-are-the-deletion-obligations)
* 用户删除了应用在设备上存储的数据，从而强制生成新的 AppsFlyer ID。

</Accordion>

<Accordion title="设备离线时发生的事件能否被记录？">

即使用户在网络连接不可用时触发事件，AppsFlyer 仍能记录该事件。具体流程如下：

1. SDK 将事件发送至 AppsFlyer 服务器，并等待成功响应。
2. 如果 SDK 未收到成功响应，事件会被存入缓存。
3. 收到下一次成功响应后，缓存中的事件会再次发送至服务器。
4. 如果缓存中有多个事件，这些事件会依次发送至服务器。

<div id="note-3" />

> 📘 **说明**
>
> SDK 缓存最多可存储 40 个事件，因此设备离线期间仅会保存最先发生的 40 个事件。此后发生的事件均会被丢弃，直至收到下一次成功响应。
>
> 原始数据中显示的事件时间，是设备重新联网后将事件发送至 AppsFlyer 的时间。这并非事件实际发生的时间。

</Accordion>

<Accordion title="复杂应用内事件的含义和设置方法？">

复杂应用内事件允许您通过一次 API 调用发送多个项目。如果您需要将多个紧密相关的用户行为归为一组，例如在一次应用打开期间将多件商品加入购物车，就可以使用复杂应用内事件。

建议使用 `af_order_info` 对象向支持的广告平台发送复杂的应用内事件。详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/item-level-order-data-for-ad-networks-af-order-info">面向广告平台的商品级订单数据（af\_order\_info）</Anchor>。

**示例**（推荐格式，每件商品的每个字段对应一个数组）：

```json
{
  "af_order_info": {
    "sku": ["ID1", "ID2", "ID3"],
    "revenue": [4.99, 9.99, 2.50],
    "qty": [1, 1, 2]
  }
}
```

如需查看完整字段列表（每件商品最多 7 个字段）及另一种每件商品对应一个对象的格式，请参阅<Anchor target="_blank" href="/marketers/zh/docs/item-level-order-data-for-ad-networks-af-order-info">面向广告平台的商品级订单数据（af\_order\_info）</Anchor>。

您也可以使用 `af_content`，以 JSON 数组的形式组织事件数据。数组中的每个对象都必须包含 `id` 和 `quantity`。 `af_content_list` 是可选项，可以省略。

<span id="h_01KSMX2ECGTDXQP3G9PZW1PFQD"></span>**示例**

```json
{
  "af_revenue": 4.99,
  "af_currency": "USD",
  "af_order_id": "12345",
  "af_content": "[{"id":"ID1","quantity":"1"},{"id":"ID2","quantity":"1"},{"id":"ID3","quantity":"2"}]"
}
```

<div id="important" />

> 🚧 **重要性**
>
> 如果 `af_content` 字符串超过 1,000 个字符，AppsFlyer 向 Meta 发送事件时可能不会包含 `fb_content` 参数。如果在这种情况下也未提供 `af_content_list`，Meta 将收不到产品标识数据。对于包含大量商品的事件，请将 `af_content` 控制在 1,000 个字符以内。

有关向 Meta 发送复杂应用内事件的完整说明，请参阅 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-in-app-event-mapping#send-complex-in-app-events-to-meta-ads">向 Meta Ads 发送复杂应用内事件</Anchor>。

**注意：** 在 AppsFlyer <Anchor target="_blank" href="/marketers/zh/docs/audiences-guide#limitations">受众</Anchor>中，事件属性不支持数组，仅支持数字或字符串。

</Accordion>

<Accordion title="能否在单笔交易中添加多件商品？">

您可以在单笔交易中添加多件商品。您可以使用由逗号分隔的商品数组来描述交易，而不是为每个事件参数仅使用单个值。格式应为 JSON 字符串。

<span id="h_01HDBZW9XFB9TAT8W4CGNP1892"></span>**示例**

在同一笔交易中，Smith 先生从一家美国线上商店购买了两件相同的衬衫、一双鞋和一顶帽子。每件商品的列出顺序在各参数中必须完全一致

```json
"{\"af_content_id\": [\"123\",\"988\",\"399\"], \"af_quantity\": [\"2\",\"1\",\"1\"], \"af_price\": [\"25\",\"50\",\"10\"], \"af_revenue\": \"110\", \"af_currency\": \"USD\"}"
```

多件商品会在<Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration">回传</Anchor>中以数组形式发送。目前，Meta Ads 和 X Ads 无法正确解析数组参数。为解决这一问题，AppsFlyer 会将商品数量（`af_quantity`）加总，而不是以数组形式将其发送给这些自归因广告平台（SRN）。在上述示例中，Meta Ads 将收到 `af_quantity=4`。

> 📘 **Notes**
>
> * 在 AppsFlyer <Anchor target="_blank" href="/marketers/zh/docs/audiences-guide#limitations">受众</Anchor>中，事件属性不支持数组，仅支持数字或字符串。
> * 以下应用内事件可以包含多个商品：
>   `af_add_to_cart`、`af_add_to_wishlist`、`af_tutorial_completion`、`af_initiated_checkout`、`af_purchase`、`af_rate`、`af_spent_credits`、`af_content_view`、`af_travel_booking`、`af_update`

</Accordion>

<Accordion title="AppsFlyer 如何处理事件去重？">

我们设有应用内事件去重机制。该机制会检查所有应用内事件，确认同一 appsflyer\_id 在此前不到 10 秒内是否产生过相同的应用内事件。如果找到此类事件，该机制会删除重复事件。

如果两个事件的以下字段均相同，系统会将其视为相同的事件：

* Event name （事件名称）
* 事件值
* 应用ID
* AppsFlyer ID

<div id="note-4" />

> 📘 **说明**
>
> 去重机制仅适用于通过 SDK 发送的应用内事件。
>
> S2S 应用内事件不会去重。

</Accordion>

<Accordion title="AppsFlyer 会将用户层级数据保留多久，以及需要承担哪些删除义务？">

AppsFlyer 会根据对接类型和渠道要求保留原始用户层级数据。汇总数据最长可保留五年。

数据保留期限可能因媒体渠道和交付方式（例如 Data Locker 或 Pull API）而异，也可能因法律、合同或渠道义务而变更。

删除后，与已删除用户相关的事件会显示为自然流量事件。此前的汇总数据保持不变。如需了解详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/user-level-data-retention#数据保留与删除义务">数据保留与删除义务</Anchor>。

</Accordion>

<Accordion title="是否需要在事件中添加 OS（操作系统）参数？">

* Android SDK 和 iOS SDK 会自动添加 OS（操作系统）参数。
* For the <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S API</Anchor>，自 2021 年 7 月 1 日起，您必须为 iOS 应用发送 OS（操作系统）参数。如果您未发送此参数，系统会将数据视为来自 iOS 14.5 用户，这会影响<Anchor target="_blank" href="/marketers/zh/docs/apply-aggregated-advanced-privacy-framework">原始数据的提供方式</Anchor>。

</Accordion>

<Accordion title="如何确保渠道端对事件去重？">

如果同一事件也直接上传到广告平台（例如，自行开发与渠道转化 API 的对接功能），您可以通过直接对接 CAPI 和通过 AppsFlyer 发送相同的 `event_id`，确保渠道能够对该事件去重。为此，请确保在 `event_value` 字段中包含名为「af\_customer\_event\_id」的字段，并确保广告主端直接发送给渠道的 `event_id` 字段使用相同的值。

此解决方案支持 `metaweb_int`、`tiktokweb_int`、`snapweb_int`、`pinterest_int`  和 `pinterest_int`。

</Accordion>

<div id="see-also" />

## 另请参阅

* <Anchor target="_blank" href="/marketers/zh/docs/in-app-event-postback-configuration">应用内事件回传配置</Anchor>

<div data-zendesk-anchors="why-record-inapp-events=%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E8%AE%B0%E5%BD%95%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01HDBZW9XEBTY13MG4AN93RNCD=%E4%B8%BA%E4%BB%80%E4%B9%88%E8%A6%81%E8%AE%B0%E5%BD%95%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 about-inapp-events=%E5%85%B3%E4%BA%8E%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01HDBZW9XEBDSDA9T5X5B6KGTG=%E5%85%B3%E4%BA%8E%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01HDBZW9XE3Z40JE9576C4XSF4=tip predefind-and-custom-events=%E9%A2%84%E5%AE%9A%E4%B9%89%E5%92%8C%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BA%8B%E4%BB%B6 01J9XGXGC7R9B19MMX4CQV7DAY=%E9%A2%84%E5%AE%9A%E4%B9%89%E5%92%8C%E8%87%AA%E5%AE%9A%E4%B9%89%E4%BA%8B%E4%BB%B6 revenue-in-inapp-events=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5 01J9XGXGC990R3AG0R0XT9E5Y7=%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5 h_01M43GXKW5NCRE5MJG45EG9AYX=%E6%B3%A8%E6%84%8F h_NETREVENUE0002=%E5%A4%87%E6%B3%A8 currency-conversion=%E8%B4%A7%E5%B8%81%E6%8D%A2%E7%AE%97 h_01HDBZW9XEMGA5RAW0DBBPV3FQ=%E8%B4%A7%E5%B8%81%E6%8D%A2%E7%AE%97 currency-display=%E8%B4%A7%E5%B8%81%E6%98%BE%E7%A4%BA h_01HDBZW9XE85YC3JHG58YYAB8F=%E8%B4%A7%E5%B8%81%E6%98%BE%E7%A4%BA revenue-data-in-the-dashboard=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE h_01HDBZW9XEVWB9045N0YEVWE6Z=%E6%95%B0%E6%8D%AE%E9%9D%A2%E6%9D%BF%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE revenue-data-in-raw-data-reports=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE h_01HDBZW9XEGYFD3W9FT1N3ZGQW=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A%E4%B8%AD%E7%9A%84%E6%94%B6%E5%85%A5%E6%95%B0%E6%8D%AE sending-events=%E5%8F%91%E9%80%81%E4%BA%8B%E4%BB%B6 h_01HDBZW9XFESG6MP9QF1XCJKE6=%E5%8F%91%E9%80%81%E4%BA%8B%E4%BB%B6 setting-up-inapp-events=%E8%AE%BE%E7%BD%AE%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01HDBZW9XF13AGRCN2HJ18RHS2=%E8%AE%BE%E7%BD%AE%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 01JEWW8YB6A91VT8Z4PM9NCV00=%E8%AF%B4%E6%98%8E faq=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01HDBZW9XF5H24H2HCJKKHCRTE=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01HDBZW9XFCDMKNWJ75AWHC2Y0=%E8%AF%B4%E6%98%8E-1 h_01KSMX2ECGNMX39RD2F6ZHQEK4=%E9%87%8D%E8%A6%81%E6%80%A7 h_01HDBZW9XFJ68WSM3066NVRATS=notes h_01HDBZW9XFWKN7W90PSVMX73FS=%E8%AF%B4%E6%98%8E-2 h_01HDNZ708FN0N286R5HDQGMNGZ=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
