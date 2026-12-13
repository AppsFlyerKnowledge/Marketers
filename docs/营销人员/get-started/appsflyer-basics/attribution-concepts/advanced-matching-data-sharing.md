---
title: 高级匹配数据共享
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
  created_at: '2026-06-18T14:23:54Z'
  edited_at: '2026-11-09T14:55:00Z'
  id: 47876839961489
  locale: zh-cn
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/zh-cn/articles/47876839961489
---
> **At a glance:** 高级匹配数据共享功能，支持将经过哈希处理的用户标识符（例如电子邮件地址和电话号码）从 AppsFlyer 转发到所选广告平台，使渠道无需设备 ID 也能将事件归因到广告互动。

<div id="about-advanced-matching-data-sharing" />

## 关于高级匹配数据共享

随着设备标识符越来越难以获取，广告平台越来越依赖第一方数据来匹配广告互动。高级匹配数据共享以符合隐私要求的格式，向支持的渠道转发经过哈希处理的标识符 ，解决了这一痛点。

此功能为可选功能，按渠道分别配置。在支持的广告平台上启用后，AppsFlyer 会将经过哈希处理的标识符与激活、再互动和应用内事件的事件数据一并转发。

> 🚧 **Important**
>
> 所有标识符在到达 AppsFlyer 之前都必须使用 SHA-256 进行哈希处理，可通过设备端 SDK 或服务器端 S2S API 完成。绝不会接收、存储或转发明文数据，任何未通过验证的值都会在录入时被丢弃。

<div id="supported-partners" />

### 支持的渠道

高级匹配数据共享适用于以下广告平台：

| 渠道 | 渠道 ID（PID） | 支持的高级匹配字段 |
| --- | --- | --- |
| Google | googleads\_int | 哈希电子邮件地址、哈希电话号码 |
| Meta | facebook\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| Meta | metweb\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏、FB 登录 ID |
| Moloco | moloco\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| ChatGPT Ads | openai\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| Pinterest | pinterest\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| Snapchat | snapchat\_int | 哈希电子邮件地址、哈希电话号码 |
| Snapchat | snapweb\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| TikTok | tiktokglobal\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| TikTok | tiktokweb\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| Reddit | reddit\_int | 哈希电子邮件地址、哈希电话号码 |
| Rokt | roktv2\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |
| Roku | rokuads\_int | 哈希电子邮件地址、哈希电话号码 |
| Smadex | smadex\_int | 哈希电子邮件地址、哈希电话号码、哈希名字、哈希姓氏 |

<div id="the-end-to-end-flow" />

## 端到端流程

以下说明从获取标识符，到数据送达渠道的过程：

1. 应用或后端获取标识符（电子邮件地址、电话号码或其他受支持的类型）。
2. AppsFlyer SDK 会自动使用 SHA-256 对标识符进行标准化和哈希处理；或者服务器会在通过 S2S API 发送之前完成这些操作。
3. SDK 或服务器会将经过哈希处理的标识符与事件（安装、重新安装、再互动或应用内事件）一并发送到 AppsFlyer。
4. 如果已为该渠道启用高级匹配数据共享，AppsFlyer 会将该哈希值与事件负载一并转发。
5. 渠道会使用该哈希值，将事件匹配到已知用户，从而提高归因准确性和匹配质量。

> 📘 **Note**
>
> 经过哈希处理的标识符只会转发给已启用高级匹配数据共享的渠道。如果已为某个渠道关闭此设置，即使事件中包含标识符，也不会与该渠道共享任何哈希数据。

<div id="send-hashed-identifiers-with-the-sdk" />

<div id="how-hashed-user-identifiers-reach-appsflyer" />

## 经过哈希处理的用户标识符如何到达 AppsFlyer

经过哈希处理的标识符可通过两种方式到达 AppsFlyer：SDK 或服务器到服务器（S2S）API。在这两种情况下，只有经过正确哈希处理的值才会被接受。下方的标签页介绍了每种方法。

<Tabs>
<Tab title="SDK">

SDK V7.0.1 引入了一种方法，可将原始标识符传递给 AppsFlyer Android 和 iOS SDK。 SDK 会在发送给 AppsFlyer 之前，对输入值进行标准化和哈希处理：

SDK 会按顺序执行以下步骤：

1. 根据各渠道的要求对输入值进行标准化处理。
2. 使用 SHA-256 对标准化后的值进行哈希处理。
3. 仅将哈希后的值发送给 AppsFlyer。原始输入值绝不会离开设备。

SDK 会拒绝无效值并返回错误，且不会将其发送给 AppsFlyer。

<div id="send-hashed-identifiers-with-the-s2s-api" />

> 📘 **Note**
>
> 从 SDK V7.0.1 开始提供对 Android 和 iOS 的支持。

有关实施详情，请参阅 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk">Android SDK 对接指南</Anchor>和 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk">iOS SDK 对接指南</Anchor>。

</Tab>

<Tab title="S2S API">

通过 S2S 应用内事件 API 发送事件时，必须先在服务器上对标识符进行标准化并进行哈希处理，然后再提交。该 API 接受以下字段：

| 字段 | 描述 |
| --- | --- |
| `email_hashed` | 经过哈希处理的电子邮件地址 |
| `phone_number_hashed` | 已进行哈希处理的电话号码，仅包含数字 |
| `phone_number_e164_hashed` | 已进行哈希处理的 E.164 格式电话号码 |
| `first_name_hashed` | 已进行哈希处理的名字 |
| `last_name_hashed` | 已进行哈希处理的姓氏 |
| `fb_login_id` | Facebook 登录 ID（不进行哈希处理，按原样传递） |

> 🚧 **Important**
>
> 此表中的每个字段（fb\_login\_id 除外）都会接受 SHA-256 格式验证。不匹配的值会被静默丢弃，且不会转发给任何渠道。事件中的其他字段会正常处理。

<div id="why-are-there-two-phone-number-fields" />

<div id="h_why-two-phone-fields" />

#### 为什么有两个电话号码字段？

广告平台会将 AppsFlyer 转发的哈希与其自行存储的用户电话号码哈希进行比较，以匹配事件。因为同一个号码在标准化为不同格式后会产生不同的哈希，所以双方必须基于相同格式进行哈希处理，才能匹配成功。由于广告平台对电话号码的标准化方式不同，且 AppsFlyer 接收的值已经过哈希处理，因此必须发送两个版本，才能覆盖所有受支持的渠道。

* `phone_number_hashed`：用于 Meta 和 Snapchat。哈希处理前的标准化格式：`16501234567`
* `phone_number_e164_hashed`：用于 Google 和 TikTok。哈希处理前的标准化格式：`+16501234567`

</Tab>
</Tabs>

<div id="facebook-login-id-fbloginid" />

<div id="first-name-firstnamehashed-and-last-name-lastnamehashed" />

<div id="phone-number-e164-phonenumbere164hashed" />

<div id="phone-number-digits-only-phonenumberhashed" />

<div id="email-emailhashed" />

<div id="normalize-and-hash-identifiers" />

## 标准化并进行哈希处理

请严格按照下文说明对原始值进行标准化，然后使用 SHA-256 进行哈希处理，并发送小写十六进制摘要。

<Accordion title="电子邮件（email_hashed）">

请按以下方式对电子邮件地址进行标准化和哈希处理：

1. 删除所有空白字符。
2. 转换为小写。
3. 使用 SHA-256 进行哈希处理。

**示例：**

`User@Example.COM` → `user@example.com` → SHA-256 哈希

</Accordion>

<Accordion title="电话号码，仅数字（phone_number_hashed）">

Meta、Reddit、Pinterest 和 Snapchat 请使用此项。请按以下方式对电话号码进行标准化和哈希处理：

1. 在前面加上国家/地区代码。
2. 移除所有符号、字母和前导零。
3. 使用 SHA-256 进行哈希处理。

**示例：**

`+1 (650) 123-4567` → `16501234567` → SHA-256 哈希值

</Accordion>

<Accordion title="电话号码，E.164（phone_number_e164_hashed）">

Google、TikTok 和 Roku 请使用此项。按以下方式标准化电话号码并进行哈希处理：

1. 在前面加上国家/地区代码。
2. 移除所有符号、字母和前导零。
3. 添加 `+` 号。
4. 使用 SHA-256 进行散列处理。

**如：**

`+1 (650) 123-4567` → `+16501234567` → SHA-256 哈希值

</Accordion>

<Accordion title="名字（first_name_hashed）和姓氏（last_name_hashed）">

按以下方式标准化姓名并进行哈希处理：

1. 移除所有空白字符。
2. 转换为小写字母。
3. 使用 SHA-256 进行哈希处理。

</Accordion>

<Accordion title="Facebook 登录 ID（fb_login_id）">

按 Facebook Login SDK 提供的原样发送原始 Facebook 登录 ID。此字段不进行哈希处理。

</Accordion>

<div id="turn-on-advanced-matching-data-sharing" />

## 开启高级匹配数据共享功能

高级匹配数据共享按「渠道+应用」维度分别控制，并且必须为每个广告平台单独明确启用。

如需启用高级匹配数据共享：

1. 在 AppsFlyer 中，从侧边菜单选择 **协作 > Active Integrations**。
2. 搜索并选择相关渠道。
3. 开启 **高级匹配数据共享**。
4. 点击**保存对接**。

启用高级匹配数据共享后，只要事件包含一个或多个受支持标识符字段，该字段就会转发给渠道。

> 📘 **Note**
>
> 关闭高级匹配数据共享后，会立即停止与该渠道共享哈希数据。其他对接设置，包括回传和事件数据，不受影响。

<div id="privacy-and-data-handling" />

## 隐私和数据处理

为渠道启用高级匹配数据共享后，AppsFlyer 会开始将经过哈希处理的用户标识符连同事件数据一起转发到该广告平台。启用前，请确认以下事项：

* 根据适用的隐私法律（例如《通用数据保护条例》(GDPR) 或《加州消费者隐私法案》(CCPA)），您具备与该渠道共享此数据的合法依据。
* 您的隐私政策已更新，并且在需要时已获得用户同意。
* 您的数据共享做法符合该渠道的条款。

> 🚧 **Important**
>
> AppsFlyer 不会处理或存储明文的个人身份信息（PII）。所有标识符字段都会在录入时进行验证：不符合 SHA-256 格式的值会被丢弃，且绝不会转发给任何渠道。

<div id="does-appsflyer-ever-receive-plaintext-user-identifiers" />

<div id="will-advancedmatching-data-sharing-improve-install-attribution" />

<div id="do-i-need-to-send-all-supported-fields" />

<div id="what-happens-if-i-send-an-invalid-hash-value" />

<div id="is-advancedmatching-data-sharing-the-same-as-the-audiences-hashed-email-and-phone-feature" />

## FAQ

<Accordion title="高级匹配数据共享，与 Audiences 中的哈希电子邮件地址、哈希电话号码功能是同一项功能吗？">

并不是。这是两种独立的机制。受众用于构建用户人群包，以便进行广告定向投放。高级匹配数据共享会在单个事件中转发经过哈希处理的标识符，以提升渠道层级的匹配率。 AppsFlyer 计划整合这两种方法，对高级匹配数据共享和受众统一使用新的数据获取方法。

</Accordion>

<Accordion title="如果我发送了无效的哈希值，会发生什么？">

该字段会在录入时被丢弃，不会转发给任何渠道。事件中的其他字段会正常处理。

</Accordion>

<Accordion title="我需要发送所有受支持的字段吗？">

并不是。您只需包含已配置渠道所需且可用的标识符。缺失的字段不会被转发。

</Accordion>

<Accordion title="高级匹配数据共享会提升安装归因吗？">

大多数渠道不会使用经过哈希处理的电子邮件地址或电话号码来进行安装、再互动或重新安装匹配。发送这些字段主要是为了帮助渠道在其端更好地匹配应用内事件。这不会影响 AppsFlyer 的归因。

</Accordion>

<Accordion title="AppsFlyer 会接收到明文的用户标识符吗？">

不会。如本文顶部附近的“Important!”提示框中所述，无论是在设备端通过 SDK 还是在服务器端通过 S2S API，标识符在到达 AppsFlyer 之前都会先经过哈希处理。 AppsFlyer 仅接受经过哈希处理的值。

</Accordion>

<div data-zendesk-anchors="about-advancedmatching-data-sharing=%E5%85%B3%E4%BA%8E%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB h_01KVFJHWK1TYAPPMZDYFAP0RX0=%E5%85%B3%E4%BA%8E%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB supported-partners=%E6%94%AF%E6%8C%81%E7%9A%84%E6%B8%A0%E9%81%93 h_01KVFJHWK1VTJZH53FKNE8NZ59=%E6%94%AF%E6%8C%81%E7%9A%84%E6%B8%A0%E9%81%93 the-endtoend-flow=%E7%AB%AF%E5%88%B0%E7%AB%AF%E6%B5%81%E7%A8%8B h_01KVFJHWK1JQ7J838YNDTYDD4A=%E7%AB%AF%E5%88%B0%E7%AB%AF%E6%B5%81%E7%A8%8B how-hashed-user-identifiers-reach-appsflyer=%E7%BB%8F%E8%BF%87%E5%93%88%E5%B8%8C%E5%A4%84%E7%90%86%E7%9A%84%E7%94%A8%E6%88%B7%E6%A0%87%E8%AF%86%E7%AC%A6%E5%A6%82%E4%BD%95%E5%88%B0%E8%BE%BE-appsflyer h_01KVFJHWK197KW8YBQ1NBD9XT1=%E7%BB%8F%E8%BF%87%E5%93%88%E5%B8%8C%E5%A4%84%E7%90%86%E7%9A%84%E7%94%A8%E6%88%B7%E6%A0%87%E8%AF%86%E7%AC%A6%E5%A6%82%E4%BD%95%E5%88%B0%E8%BE%BE-appsflyer why-are-there-two-phone-number-fields=h_why-two-phone-fields normalize-and-hash-identifiers=%E6%A0%87%E5%87%86%E5%8C%96%E5%B9%B6%E8%BF%9B%E8%A1%8C%E5%93%88%E5%B8%8C%E5%A4%84%E7%90%86 h_01KVFJHWK16KQ1X1WFTTTFFND3=%E6%A0%87%E5%87%86%E5%8C%96%E5%B9%B6%E8%BF%9B%E8%A1%8C%E5%93%88%E5%B8%8C%E5%A4%84%E7%90%86 turn-on-advancedmatching-data-sharing=%E5%BC%80%E5%90%AF%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB%E5%8A%9F%E8%83%BD h_01KVFJHWK27C5FA358M526EJED=%E5%BC%80%E5%90%AF%E9%AB%98%E7%BA%A7%E5%8C%B9%E9%85%8D%E6%95%B0%E6%8D%AE%E5%85%B1%E4%BA%AB%E5%8A%9F%E8%83%BD privacy-and-data-handling=%E9%9A%90%E7%A7%81%E5%92%8C%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86 h_01KVFJHWK2BN2T7BTXANAWAX4B=%E9%9A%90%E7%A7%81%E5%92%8C%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86 h_01KVFJHWK2XB5VF8V2KPG62QYV=faq" />
