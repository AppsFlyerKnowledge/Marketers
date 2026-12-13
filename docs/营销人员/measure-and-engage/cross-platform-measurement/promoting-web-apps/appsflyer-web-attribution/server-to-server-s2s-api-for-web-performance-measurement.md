---
title: 网页端效果衡量的 S2S API
metadata:
  keywords:
    - Web Attribution
    - Web Attribution SDK
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
  created_at: '2026-04-12T15:09:07Z'
  edited_at: '2026-11-29T08:45:06Z'
  id: 45670116601617
  locale: zh-cn
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/zh-cn/articles/45670116601617
---
> **At a glance:** 网页端效果衡量 S2S API 支持您直接从服务器向 AppsFlyer 发送网页访问和事件数据，无需依赖浏览器端存储。您可以将其与 Web SDK 配合使用，也可以单独使用，以获取更完整、更高质量的归因数据。

<div id="about-the-s2s-api-for-web-attribution" />

## 关于网页归因 S2S API

AppsFlyer 支持通过两种方式发送网页数据进行归因：Web SDK（客户端）和 S2S API（服务器到服务器，即 S2S）。您可以根据配置和需求，单独使用其中一种方式，也可以将两种方式结合使用。

Web SDK 从浏览器发送数据。 S2S API 直接从您的后端发送访问和事件数据，包括订阅续订和 CRM 事件。您还可以先用相关后端数据丰富事件信息，再将事件发送至 AppsFlyer 进行归因。

<div id="how-it-works" />

### 使用方法

1. 用户访问您的网站或在浏览器中触发事件。
2. 您的服务器接收该事件。
3. 您的服务器将该事件直接发送至 AppsFlyer 服务器进行归因。

<div id="why-use-s2s" />

### 为何使用 S2S

使用 S2S API 有以下优势：

* **衡量服务器端事件：** 部分转化完全不会触达浏览器，例如在后端处理的订阅续费，或源自 CRM 系统的事件。 S2S 是将这些数据发送至 AppsFlyer 并将其关联到正确广告系列的唯一方式。
* **提高衡量覆盖范围：** S2S 调用由您的服务器发起，而非浏览器。您可以捕获仅靠客户端衡量  
  无法捕获的访问和转化。
* **从后端补充数据：** 使用 S2S，您的服务器可以在发送事件前为事件添加额外数据，包括 Customer User ID、已进行哈希处理的 email 地址或电话号码、CRM 属性、订阅状态或任何内部标识符。添加这些数据可提高信号质量。已进行哈希处理的  
  标识符为可选项，由您提供，且仅用于您的账户。
* **安全性：** 开发者密钥、用户标识符及任何附加数据均保存在您的服务器上，并通过安全连接发送，因此您可以完全控制哪些数据会离开您的基础设施。

<div id="api-specification" />

## API 规范

基础 URL：`https://events.appsflyer.com`

<div id="authentication" />

### 身份验证

所有请求都必须在请求头中包含有效的 S2S API token 和正确的内容类型。

| 标头 | 类型 | 描述 |
| --- | --- | --- |
| `授权` | API Token | 您的 S2S API Token 包含在请求标头中，格式如下：<br /><br />`Authorization: Bearer {s2s-token}` |
| `Content-Type` | 字符串 | 必须为 `application/json`。所有请求均须包含此项。 |

<div id="note" />

> 📘 **注意**
>
> 如需创建 S2S API Token，请参阅<Anchor target="_blank" href="/marketers/zh/docs/managing-appsflyer-tokens#管理-token">管理 AppsFlyer Tokens</Anchor>中的说明。

<div id="measure-an-event" />

### 衡量事件

`POST /v2.0/s2s/inapps/app/web/{appId}`

衡量指定应用的网页事件（例如购买、注册或自定义操作）。

<Accordion title="路径参数">

| 参数 | 必填 | 描述 |
| --- | --- | --- |
| `appId` | 必填 | 在 AppsFlyer 中定义的 `unified_app_id`。例如：`website-www.example.com` |

</Accordion>

<Accordion title="请求正文">

| 字段 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `用户_id` | 对象 | 必填 | 用户标识符。必须至少包含 `customer_user_id` 或 `appsflyer_id` 中的一个。 |
| `event_name` | 字符串 | 必填 | 事件名称。 1–64 个字符。不能包含 `@ = + -`。例如：`af_purchase` |
| `event_revenue` | 数值（双精度浮点数） | 可选 | 购买或变现事件的收入金额。 |
| `event_revenue_currency` | 字符串（ISO-4217） | 可选 | 收入价值对应的货币代码。例如，`USD` 或 `EUR`。 |
| `event_value` | 对象 | 可选的 | 自由格式的事件参数。支持 `custom_parameters` 子对象。 |
| `event_url` | 字符串 | 可选的 | 事件发生时所在页面的 URL。必须是有效的 HTTP URL，最多 4,096 个字符。 |
| `时间戳` | 整数（int64） | 可选的 | 以毫秒为单位的 Unix 时间（UTC）。如果省略，AppsFlyer 将使用接收时间。延迟接收窗口：事件必须不晚于应用所在时区的下一个自然日 00:30 送达。 |
| `ip` | 字符串 | 可选的 | 设备 IP 地址（IPv4 或 IPv6）。最多 46 个字符。 |
| `user_agent` | 字符串 | 可选的 | 浏览器的完整用户代理字符串。最多 1,024 个字符。 |
| `http_referrer` | 字符串 | 可选的 | 当前页面的引荐来源网址。 |
| `af_customer_event_id` | 字符串 | 可选的 | 您自行指定的事件唯一 ID，用于在广告平台上对转化去重。 AppsFlyer 会将其作为事件 ID 转发给广告平台。<br /><br />在以下任一情况下，请发送该 ID：<ul><li>您在网站上运行广告平台的像素代码，同时使用 AppsFlyer 进行衡量。</li><li>您通过 Web SDK 和此 API 发送同一事件。</li></ul>发送该 ID 时，还需在广告平台自己的像素事件中发送相同的值（例如 `fbq()` 中的 `eventID`），以便广告平台只将该转化计入一次，而不是两次。<br /><br />如果不发送该 ID，AppsFlyer 会自行生成 ID，广告平台将无法匹配您的像素事件。<br /><br />**限制：** 最多 256 个字符。必须完全匹配，且区分大小写。 |
| `email_hashed` | 字符串 | 可选的 | 经过标准化处理（转换为小写并去除首尾空格）的 email 地址的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `phone_number_hashed` | 字符串 | 可选的 | 电话号码的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `phone_number_e164_hashed` | 字符串 | 可选的 | E.164 格式电话号码（例如 `+14155552671`）的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `first_name_hashed` | 字符串 | 可选的 | 标准化后名字的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `last_name_hashed` | 字符串 | 可选的 | 标准化后姓氏的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |

</Accordion>

<Accordion title="请求示例">

```json
{"user_id":{"customer_user_id":"15667737-366d-4994-ac8b-653fe6b2be4a"},"event_name":"af_purchase","event_revenue":49.99,"event_revenue_currency":"USD","af_customer_event_id": "550e8400-e29b-41d4-a716-446655440000","event_value":{"af_content_id":"SKU-001","af_quantity":2,"custom_parameters":{"promo_code":"SUMMER10"}},"event_url":"https://example.com/checkout/success","timestamp":1712000000000,"ip":"35.244.183.10","user_agent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) ...","email_hashed":"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"}
```

</Accordion>

<Accordion title="响应">

| 状态 | 描述 |
| --- | --- |
| 202 Accepted | 请求已接受。返回状态、消息和可选的 `messageId`。 |
| 400 Bad Request | 字段无效或缺失。 |
| 401 Unauthorized | 应用不存在，或身份验证失败。 |
| 403 Forbidden | 应用流量已被屏蔽。 |
| 415 Unsupported Media Type | `Content-Type` 必须为 `application/json`。 |

</Accordion>

<div id="measure-a-visit" />

### 衡量访问

`POST /v2.0/s2s/visits/app/web/{appId}`

衡量指定网页应用的页面访问。此端点与事件端点共享所有基础字段，但有两处关键区别：`event_url` 为必填，且事件名称和收入字段不适用。

<Accordion title="路径参数">

| 参数 | 必填 | 描述 |
| --- | --- | --- |
| `appId` | 必填 | 在 AppsFlyer 中定义的 `unified_app_id`。例如：`website-www.example.com` |

</Accordion>

<Accordion title="请求正文">

| 字段 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| `user_id` | 对象 | 必填 | 用户标识符。必须至少包含 `customer_user_id` 或 `appsflyer_id` 中的一个。 |
| `event_url` | 字符串 | 必填 | 所访问页面的 URL。必须是有效的 HTTP URL，最多 4,096 个字符。 |
| `timestamp` | 整数（int64） | 可选的 | 以毫秒为单位的 Unix 时间（UTC）。如果省略，AppsFlyer 将使用接收时间。延迟接收窗口：访问必须不晚于应用所在时区的下一个自然日 00:30 送达。 |
| `ip` | 字符串 | 可选的 | 设备 IP 地址（IPv4 或 IPv6）。最多 46 个字符。 |
| `user_agent` | 字符串 | 可选的 | 浏览器的完整用户代理字符串。最多 1,024 个字符。 |
| `http_referrer` | 字符串 | 可选的 | 当前页面的引荐来源网址。 |
| `event_value` | 对象 | 可选的 | 自由格式的事件参数，包括 `custom_parameters` 子对象。 |
| `af_customer_event_id` | 字符串 | 可选的 | 您自行指定的事件唯一 ID，用于在广告平台上对转化去重。 AppsFlyer 会将其作为事件 ID 转发给广告平台。<br /><br />在以下任一情况下，请发送该 ID：<ul><li>您在网站上运行广告平台的像素代码，同时使用 AppsFlyer 进行衡量。</li><li>您通过 Web SDK 和此 API 发送同一事件。</li></ul>发送该 ID 时，还需在广告平台自己的像素事件中发送相同的值（例如 `fbq()` 中的 `eventID`），以便广告平台只将该转化计入一次，而不是两次。<br /><br />如果不发送该 ID，AppsFlyer 会自行生成 ID，广告平台将无法匹配您的像素事件。<br /><br />**限制：** 最多 256 个字符。必须完全匹配，且区分大小写。 |
| `email_hashed` | 字符串 | 可选的 | 标准化后的 email 地址的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `phone_number_hashed` | 字符串 | 可选的 | 电话号码的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `phone_number_e164_hashed` | 字符串 | 可选的 | E.164 格式电话号码的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `first_name_hashed` | 字符串 | 可选的 | 标准化后名字的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |
| `last_name_hashed` | 字符串 | 可选的 | 标准化后姓氏的 SHA256 哈希值。必须是由 64 个字符组成的十六进制字符串。 |

</Accordion>

<Accordion title="请求示例">

```json
{"user_id":{"appsflyer_id":"1234567890abcdef","customer_user_id":"15667737-366d-4994-ac8b-653fe6b2be4a"},"af_customer_event_id": "550e8400-e29b-41d4-a716-446655440000","event_url":"https://example.com/products/sneakers","timestamp":1712000000000,"ip":"35.244.183.10","user_agent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) ...","http_referrer":"https://www.google.com/","email_hashed":"a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2"}
```

</Accordion>

<Accordion title="响应">

| 状态 | 描述 |
| --- | --- |
| 202 Accepted | 请求已接受。返回状态、消息和可选的 `messageId`。 |
| 400 Bad Request | 字段无效或缺失。 |
| 401 Unauthorized | 应用不存在，或身份验证失败。 |
| 403 Forbidden | 应用流量已被屏蔽。 |
| 415 Unsupported Media Type | `Content-Type` 必须为 `application/json`。 |

</Accordion>

<div id="set-up-a-fully-server-side-integration" />

## 设置完全服务器端的对接

如果您同时运行 Web SDK 和 S2S，请改用[提取 Web SDK afUserID](#extracting-the-web-sdk-afuserid)。本节仅适用于不使用 SDK 的对接。

如果您根本不在网站上运行 Web SDK，那么 SDK 通常处理的所有事项都需要由您负责：分配用户 Cookie、发送正确的标识符，以及确保每个事件载荷完整。如果操作正确，此设置可以让您获得[为何使用 S2S](#为何使用-s2s) 中所述的全部优势，但前提是这些细节都设置正确。

<Accordion title="发送访问，而不仅仅是事件">

访问携带后续每个事件所依赖的归因参数，而系统要求在任何用户事件之前先有访问。如果您先发送事件、后发送访问，系统会将该事件归类为自然流量。

</Accordion>

<Accordion title="通过 HTTP 分配第一方 Cookie">

由于没有 Web SDK 为您设置 `afUserId` Cookie，您需要自行分配和管理，将其作为在 `Set-Cookie` 响应标头中设置的 HTTP Cookie，而不是用 JavaScript 写入的客户端 Cookie。

第一方 Cookie 可让您的服务器将来自同一浏览器的访问和事件关联起来，用于归因。请通过 HTTP 响应在您自己的域名下设置该 Cookie，并在后续 API 调用中复用其值。 Cookie 的有效期仍受适用的浏览器限制约束。请根据您的用户同意和隐私要求配置 Cookie 设置。

设置和读取方法：

1. 当收到来自没有 Cookie 的访客的首次请求时，在您的服务器上生成一个稳定且唯一的 ID（例如 UUID）。
2. 通过第一方 Cookie 返回该 ID：

   ```
   Set-Cookie: af_web_id=<generated-id>; Max-Age=34128000; Path=/; Secure; HttpOnly; SameSite=Lax
   ```
3. 在之后的每次请求中，从传入的 Cookie 标头中读取该值并复用。不要重新生成。
4. 在每次调用中，将该值作为 `appsflyer_id`，放在请求的 `user_id` 对象中发送给 AppsFlyer。

您可以随意命名该 Cookie；AppsFlyer 读取的是您发送的值，而不是 Cookie 的名称。只需确保从您自己的第一方域名下设置即可。

</Accordion>

<Accordion title="在每次调用中发送正确的标识符">

每次调用都需要包含 `user_id` 对象，且至少包含 `appsflyer_id`（Cookie 值）或 `customer_user_id`（您的内部用户 ID）之一。如果两者都有，同时发送可提高身份识别的准确性。

请注意：访问大多是匿名的，因此请始终发送 Cookie 值。对于站内事件，在用户身份确认后添加 `customer_user_id`，并继续同时发送 Cookie。对于并非源自浏览器的事件，只要 AppsFlyer 已通过之前已识别的会话识别该用户，仅发送 `customer_user_id` 即可。

</Accordion>

<div id="things-to-consider" />

## 需要考虑的事项

<Accordion title="用户标识">

每个请求都必须包含 `user_id` 对象。必须至少提供以下标识符之一。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| `customer_user_id` | 字符串（1–64 个字符） | 您系统中设置的内部用户标识符。 |
| `appsflyer_id` | 字符串（至少 1 个字符） | 网页用户的 AppsFlyer 内部标识符。如果您使用 AppsFlyer Web SDK，`appsflyer_id` 值会从 Web SDK Cookie 中获取。从 `afUserId` 中提取。请参阅[提取 Web SDK afUserId](#extracting-the-web-sdk-afuserid) |

</Accordion>

<Accordion title="延迟接收窗口">

事件和访问必须不晚于应用所在时区的下一个自然日 00:30 接收。延迟的事件将回退为服务器接收时间。

</Accordion>

<Accordion title="哈希处理的 PII 字段">

所有个人数据字段在发送前都必须经过 SHA256 哈希处理。哈希处理前，请先对文本进行标准化处理（转换为小写并去除首尾空格）。每个哈希值必须恰好为 64 个十六进制字符（不区分大小写）。

* 所有哈希字段的格式：`^[a-fA-F0-9]{64}$`
* 使用 `phone_number_e164_hashed` 字段的电话号码，在哈希处理前必须符合 E.164 格式（例如 `+14155552671`）。

</Accordion>

<Accordion title="提取 Web SDK afUserID">

* `afUserId` 参数是 Web SDK 在用户首次访问您的网站时设置的唯一标识符。
* 如果您需要 `afUserId`，请使用以下方法之一。

<span id="h_01HKW2YAW5FK04C3AWCXGP1XAW"></span>**从 HTTP Cookie 标头获取 afUserId**

* `afUserId` 由访客的浏览器在向您的网站发起调用时发送。
* 如有需要，可从 HTTP Cookie 标头中提取。

<span id="h_01HKW2YAW5CT2WZ229KJD2FWYK"></span>**在访客的浏览器中查看 afUserId**

* 在访客的浏览器中查看 `afUserId`，用于故障排查和调试。
* 要使其可用，访客需要先至少访问过一次包含 Web SDK 的页面。
* 包含 `afUserId` 的 Cookie 相对于您的域名是第一方 Cookie。
* 以下步骤基于 Chrome 81 编写。不同的浏览器和操作系统可能存在差异。

**从访客的浏览器中获取 afUserId：**

1. 在浏览器中访问您的网站。
2. 右键点击，选择***检查***。浏览器的检查元素窗口会打开。
3. 转到（A）***应用***标签页。
4. 在侧边菜单中，（B）展开 Cookie。
5. 选择您的网站。如果未显示，请刷新浏览器。
6. 在（C）***筛选***字段中，输入 `afUserId`。此时会显示 afUserID 的值。

</Accordion>

<div id="send-events-via-segment-cdp" />

## 通过 Segment（CDP）发送事件

**您可以使用 Segment 将事件路由到您的 S2S API。** （Segment 是一个客户数据平台，用于收集客户事件并将其发送到已配置的目标。）

Web SDK 和 Segment 是进入 AppsFlyer 的两条独立并行路径，而不是其中一条为另一条提供数据：Web SDK 继续发送携带归因参数的访问，而 Segment 为未部署 SDK 的资源发送事件。两条路径互不知晓对方的存在；AppsFlyer 是它们的汇合点，通过您在两条路径上发送的标识符将访问与其事件关联起来。

```mermaid
flowchart LR
  sdk["Web SDK - 发送访问"] --> join["通过 appsflyer_id 或 customer_user_id 关联"]
  seg["Segment - 发送事件"] --> s2s["S2S API"] --> join
  join --> af["AppsFlyer - 访问 + 事件，已关联"]
  classDef src fill:#e8f1fb,stroke:#7ea6d8,color:#1f3b5c
  classDef mid fill:#ececec,stroke:#c8c8c8,color:#333333
  classDef dst fill:#d6f5dd,stroke:#5cb874,color:#14532d
  class sdk,seg,s2s src
  class join mid
  class af dst
```

Web SDK 和 Segment 是进入 AppsFlyer 的两条并行路径，通过共享标识符关联。

<div id="note-1" />

> 📘 **注意**
>
> 本节介绍通过 S2S 从 Segment 自定义目标发送的**网页**事件。如果您需要的是 Segment 的移动 SDK 封装（用于将应用安装和应用内事件连接到 AppsFlyer 移动 SDK），请改为参阅 <Anchor target="_blank" href="/marketers/zh/docs/segment-integration">Segment 对接</Anchor>；那是针对不同平台的另一种对接。

<Accordion title="在 Segment 中设置目标">

AppsFlyer 目前尚未提供适用于 S2S API 的预置 Segment 目标，因此您需要在 Segment 中将其设置为自定义目标，由其将每个事件发送到 S2S 端点。具体有两种方式，取决于您需要对数据格式有多大程度的控制。

<div id="option-1-webhooks-actions-destination" />

#### 方案 1：Webhooks（Actions）目标

这是推荐的起点。无需编写代码，所有设置都在 Segment 的用户界面中完成。

设置方法：

1. 在 Segment 中，从目标目录添加 Webhooks 目标。
2. 将其连接到收集您想发送的事件的来源。
3. 为每种事件类型创建一个映射：定义 AppsFlyer URL，将方法设置为 POST，添加所需的标头，并根据事件的字段构建 JSON 载荷。

<div id="option-2-destination-function" />

#### 方案 2：Destination Function

仅当 Webhooks 映射无法生成 AppsFlyer 所需的载荷格式时，才使用此方案。 Destination Function 是在 Segment 内部运行的一个小型 JavaScript 函数，它接收每个事件，并使用 fetch 将其发送到 AppsFlyer 端点。

在以下情况下使用此方案：

* 载荷需要嵌套结构（例如将 `user_id` 包装在 `user` 对象中），而 Webhooks 映射用户界面无法构建这种结构。
* 事件数据需要在发送前进行转换，例如将时间戳转换为其他格式。

</Accordion>

<Accordion title="AppsFlyer 端点">

无论采用哪种设置，都请将其指向以下端点：

```
POST https://events.appsflyer.com/v2.0/s2s/inapps/app/web/website-{your_domain}

Authorization: Bearer {s2s-token}
Content-Type: application/json
```

从 AppsFlyer 的 Token 管理页面获取您的 S2S API Token（请参阅[身份验证](#身份验证)）。在路径中，请使用网页应用 ID（例如 `website-www.your_domain`），而不是应用设置页面上的 **Web SDK ID** UUID。

</Accordion>

<Accordion title="每个事件的载荷">

使用以下字段为每个已映射的事件构建 JSON 正文：

```json
{
  "user_id": {
    "customer_user_id": "<your internal user ID>",
    "appsflyer_id": "<afUserId cookie value, when available>"
  },
  "event_name": "signup",
  "event_url": "<page URL where the event happened>",
  "ip": "<end-user IP>",
  "user_agent": "<end-user user agent>",
  "af_customer_event_id": "<Segment messageId>"
}
```

</Accordion>

<Accordion title="确保归因正常运作的两条规则">

1. 让 Web SDK 继续在营销网站上运行：它负责记录访问，而 Segment 负责传送事件。如本节引言所述，用户需要先有访问，再有事件，否则该事件会被归因为自然流量。如果您希望采用完全服务器端的设置、完全不使用 Web SDK，请按照[设置完全服务器端的对接](#设置完全服务器端的对接)操作。
2. 每次调用还需要正确的标识符：请按照[在每次调用中发送正确的标识符](#af-accordion-11)中的说明，发送相同的 `appsflyer_id` 或 `customer_user_id` 组合。

</Accordion>

<Accordion title="验证设置">

目标和载荷设置完成后，分三步推出：

1. 在 Segment 中映射一两个事件（注册事件是不错的首选），并通过映射测试器发送测试事件。
2. 在原始报告中验证它们是否正确到达，并与营销网站的访问相匹配。
3. 确认无误后，将映射扩展到其余事件。

</Accordion>

<Accordion title="建议的推出方式">

目标和载荷设置完成后，分三步推出：

1. 在 Segment 中映射一两个事件（注册事件是不错的首选），并通过映射测试器发送测试事件。
2. 在原始报告中验证它们是否正确到达，并与营销网站的访问相匹配。
3. 确认无误后，将映射扩展到其余事件。

</Accordion>

<div data-zendesk-anchors="about-the-s2s-api-for-web-attribution=%E5%85%B3%E4%BA%8E%E7%BD%91%E9%A1%B5%E5%BD%92%E5%9B%A0-s2s-api h_01KP13TF66KEZ7F1TGAA7RGQ6G=%E5%85%B3%E4%BA%8E%E7%BD%91%E9%A1%B5%E5%BD%92%E5%9B%A0-s2s-api how-it-works=%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 h_01KP13TF66W8V5A40YT2XYWQ5K=%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95 why-use-s2s=%E4%B8%BA%E4%BD%95%E4%BD%BF%E7%94%A8-s2s h_01KP13TF671CF85KMYXFZE6W9D=%E4%B8%BA%E4%BD%95%E4%BD%BF%E7%94%A8-s2s api-specification=api-%E8%A7%84%E8%8C%83 h_01KP13TF67N1FVEAD1C7RV25TY=api-%E8%A7%84%E8%8C%83 authentication=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81 h_01KP13TF67MHPEQ5J3H69RTQH5=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81 h_01KT98N5SBW812PVXP165FCWR3=%E6%B3%A8%E6%84%8F measure-an-event=%E8%A1%A1%E9%87%8F%E4%BA%8B%E4%BB%B6 h_01KP13TF67QQC3F1YP9RZRNMTK=%E8%A1%A1%E9%87%8F%E4%BA%8B%E4%BB%B6 measure-a-visit=%E8%A1%A1%E9%87%8F%E8%AE%BF%E9%97%AE h_01KP13TF68HMD8GSR6GSY95WYF=%E8%A1%A1%E9%87%8F%E8%AE%BF%E9%97%AE h_01KZS2SFULLSVR01=%E8%AE%BE%E7%BD%AE%E5%AE%8C%E5%85%A8%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AB%AF%E7%9A%84%E5%AF%B9%E6%8E%A5 set-up-a-fully-server-side-integration=%E8%AE%BE%E7%BD%AE%E5%AE%8C%E5%85%A8%E6%9C%8D%E5%8A%A1%E5%99%A8%E7%AB%AF%E7%9A%84%E5%AF%B9%E6%8E%A5 things-to-consider=%E9%9C%80%E8%A6%81%E8%80%83%E8%99%91%E7%9A%84%E4%BA%8B%E9%A1%B9 h_01KP13TF68F2T3P7P56A5EG2HW=%E9%9C%80%E8%A6%81%E8%80%83%E8%99%91%E7%9A%84%E4%BA%8B%E9%A1%B9 h_01M2T6JS6CPED929FVJS4P4CEG=%E9%80%9A%E8%BF%87-segmentcdp%E5%8F%91%E9%80%81%E4%BA%8B%E4%BB%B6 h_01M2T6JS6CJ75PG72RSRYTCV9N=%E6%B3%A8%E6%84%8F-1 h_01M2T6JS6C08V4WZCC9EP724ZG=%E6%96%B9%E6%A1%88-1webhooksactions%E7%9B%AE%E6%A0%87 h_01M2T6JS6CZVH4PVH6MK7X5VTZ=%E6%96%B9%E6%A1%88-2destination-function" />
