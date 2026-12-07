---
title: Meta ads 常见问题解答
metadata:
  keywords:
    - Facebook
    - Advertisers
    - Agencies
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2021-11-09T10:04:49Z'
  edited_at: '2026-12-06T09:43:13Z'
  id: 4410472805649
  locale: zh-cn
  section: Meta ads
  section_id: 6551109855761
  url: https://support.appsflyer.com/hc/zh-cn/articles/4410472805649
---
> **概览：** 查找有关在 AppsFlyer 中使用 Meta ads 的常见问题解答。

<div id="meta-ads-faq" />

## Meta ads 常见问题解答

<div id="i-dont-see-facebook-campaign-clicks-in-appsflyers-dashboard" />

<Accordion title="为什么在 AppsFlyer 数据面板上看不到 Meta ads 广告系列的点击？">

默认情况下，Meta ads 仅发送转化和互动数据。不过，您也可以轻松开始获取 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-integration-setup#cost-clicks-and-impressions">Meta ads 广告系列的点击、展示和成本数据</Anchor>。

</Accordion>

<div id="can-appsflyer-show-the-campaign-level-and-ad-groups" />

<Accordion title="AppsFlyer 可以显示广告系列级别和广告组吗？">

是的。实际上，AppsFlyer 还会显示单个广告层级，因此 Meta ads 有 3 层下钻：广告系列 >> 广告组 >> 广告。

</Accordion>

<div id="is-facebook-data-shown-in-realtime" />

<Accordion title="AppsFlyer 中的 Meta ads 数据是实时的吗？">

是的，所有激活及后续应用内事件都会实时显示。不过，AppsFlyer 从 Meta ads 获取的点击、展示和成本数据是汇总形式的，每隔几小时定期到达。

</Accordion>

<div id="when-can-i-see-a-new-campaigns-data-on-appsflyer" />

<Accordion title="我什么时候可以在 AppsFlyer 上看到新广告系列的数据？">

要在 AppsFlyer 中查看 Meta ads 上新广告、广告组和广告系列的数据，它们必须至少产生一次激活。

例如，某个新广告产生了 100 次点击但没有激活，则不会显示在 AppsFlyer 数据面板和数据中。另一个广告只有 1 次点击和 1 次激活，但会显示在 AppsFlyer 上。

</Accordion>

<div id="how-can-i-get-more-installs-from-facebook" />

<Accordion title="如何从 Meta ads 获得更多激活？">

如果您已为 Meta ads 启用再互动归因，您的获客广告系列最多可免费多获得 100% 的激活！  
如何获得？请阅读<Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns#what-is-srn-mistargeting">此处</Anchor>。

</Accordion>

<div id="how-can-i-get-device-level" />

<Accordion title="如何使用 Google Play 和 Meta Install Referrer 获取设备层级的 Android 激活数据？">

#### Google Play Install Referrer API

Google Play Install Referrer API 允许广告主获取源自 Google Play 商店的激活的归因数据，例如广告系列信息。此 API 必须<Anchor target="_blank" href="/marketers/zh/docs/basic-sdk-integration-guide#attribute-apps-published-on-google-play">集成到您的应用中</Anchor>，其工作原理是在安装后首次打开应用时传递 referrer 数据。提交所需的解密密钥后，归因字段将出现在匹配类型为 `gp_referrer` 的 AppsFlyer 原始数据报告中。

#### Meta Install Referrer

Meta install referrer 提供存储在设备本地的额外广告系列元数据。可通过 [AppsFlyer SDK](https://dev.appsflyer.com/hc/docs/install-android-sdk#meta-install-referrer) 访问。它是对 Google Play Install Referrer 的补充，可提供更丰富的数据，包括点击和展示数据，并可能跨越多个会话。通过 Meta install referrer 进行的归因使用 `fb_referrer`（Facebook）和 `ig_referrer`（Instagram）等匹配类型。

<div id="campaign-attribution-fields" />

#### 广告系列归因字段

* 广告 ID
* 广告名称
* 广告组 ID
* 广告组名称
* 广告系列 ID
* 广告系列名称
* 账号 ID
* 渠道

<div id="sdk-and-setup-notes" />

#### SDK 和设置说明

* Google Play referrer 数据需要 AppsFlyer SDK 5.4.0 及以上版本。
* Meta referrer 支持取决于正确的 SDK 配置。实施详情请参阅<Anchor target="_blank" href="/marketers/zh/docs/bulletin-get-meta-ads-attribution-in-raw-data-reports-with-the-meta-install-refe">此公告</Anchor>。

<div id="submitting-the-decryption-key" />

#### 提交解密密钥

两种 referrer 类型都需要来自您 Meta 开发者账号的解密密钥。每个应用只需提供一次此密钥。步骤包括：

1. 登录您的 Meta 开发者门户。
2. 前往**我的应用**并选择相关应用。
3. 前往**设置 > 基本**，找到「Install Referrer decryption key」。
4. 在 AppsFlyer 中，前往**协作 > 渠道对接 > Meta ads**。
5. 将密钥粘贴到 **Install Referrer 解密密钥**字段并保存。

</Accordion>

<div id="do-you-make-facebook-raw-data-available-to-agencies" />

<Accordion title="代理可以获取 Meta ads 的原始数据吗？">

否。我们不得向代理提供 Meta ads 原始数据，因为根据 Meta 的服务条款，代理被视为第三方。

</Accordion>

<div id="i-dont-see-facebook-raw-data-in-the-installation-and-inapp-events-reports" />

<Accordion title="激活和应用内事件报告中没有 Meta ads 原始数据">

默认情况下，Meta ads 不允许分发带有不受限制归因信息的设备层级数据。不过，如果您接受 Meta 高级移动衡量（AMM）条款，您将能够不受限制地访问 Meta ads 的设备层级归因数据。请参阅<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-integration-setup#enable-meta-ads-device-level-data">启用 Meta ads 设备层级数据。</Anchor>

</Accordion>

<div id="any-specific-columns-for-facebook-in-appsflyers-performance-reports" />

<Accordion title="AppsFlyer 的表现报告中是否有 Meta ads 的专用列？">

是的。在所选媒体渠道的任意组合下，表现报告都具有固定的列结构，信息最细可呈现到广告系列层级。  
不过，仅下载 Meta ads 的表现报告时，AppsFlyer 会为其添加 4 列，呈现细化到单个广告层级的信息！新增的列为 Adset Name、Adset ID、Adgroup（即单个广告）Name 和 Adgroup ID。

<Image align="center" alt="" src="https://files.readme.io/fe0c08fc17a6060bfdfa0e9c8b21eee755a7a868ee1b4b60a16808e126281dc4-4411036714001.png" />

</Accordion>

<div id="can-i-work-with-facebook-fmps-and-measure-performance-with-appsflyer" />

<Accordion title="我可以与 Meta 广告管理合作伙伴合作，并使用 AppsFlyer 衡量表现吗？">

是的。 AppsFlyer 已与数十家 Meta 广告管理合作伙伴对接。这些合作伙伴可在数据面板的渠道对接页面中设置归因。

有关为 Meta 广告管理合作伙伴设置归因的详情，请点击<Anchor target="_blank" href="/marketers/zh/docs/configuring-meta-campaign-management-partners">此处</Anchor>。

</Accordion>

<div id="what-should-i-do-when-i-receive-the-following-warning" />

<Accordion title="收到以下警告时该怎么办？">

<Image align="center" alt="" src="https://files.readme.io/ad1d07250ae23a0f4d5e145b615ac09a81990e6d46b50a2795c26b4e2be21297-4411045335185.png" />

* 请核实 Facebook App ID，并检查该 Facebook App ID 是否有任何地理或年龄限制。
* 如果归因已正常运行，说明该应用已在 Meta 开发者门户中公开发布，您可以放心忽略此错误消息。

</Accordion>

<div id="what-happens-with-different-lookback-windows-than-on-facebook" />

<Accordion title="如果 AppsFlyer 中的回溯窗口与 Meta ads 不同，会发生什么？">

7 天点击和 1 天浏览是 Meta ads 的最长和默认回溯窗口。

在 AppsFlyer 中配置较短的窗口会减少 AppsFlyer 上的 Meta 广告归因。相反，在 AppsFlyer 中配置较长的窗口会使 AppsFlyer 侧的归因多于 Meta 侧。

因此，为尽量减少差异，建议将 AppsFlyer 中的 Meta ads 回溯窗口配置为 7 天点击和 1 天浏览。

</Accordion>

<div id="what-are-the-facebook-api-parameters" />

<Accordion title="Meta API 参数有哪些？">

出于向后兼容的原因，在部分 AppsFlyer API 中，Meta 参数的名称与数据面板中显示的不同。具体请见下表：

| 转化数据 | AppsFlyer 原始数据 | Meta |
| --- | --- | --- |
| campaign | campaign | campaign\_group\_name |
| campaign\_id | 广告系列 ID | campaign\_group\_id |
| adgroup | 广告 | adgroup\_name |
| adgroup\_id | 广告 ID | adgroup\_id |
| adset | 广告组 | campaign\_name |
| adset\_id | 广告组 ID | campaign\_id |
| agency | 合作伙伴 | 不适用 |
| is\_fb | 媒体渠道 | is\_fb |
| af\_channel | 渠道 | publisher\_platform |
| af\_siteid | 子渠道 ID | 当 `publisher_platform` 值不等于 `facebook` 时为 publisher\_platform，否则为 `null`。 |

</Accordion>

<div id="how-long-do-you-keep-facebook-s-userlevel-data" />

<Accordion title="Meta ads 的用户层级数据会保留多长时间？">

Meta ads 要求归因服务商在激活 6 个月后删除其用户层级数据。这意味着这些用户在安装应用 6 个月后执行的事件会被计为自然事件。  
过去的汇总数据保持不变。  
这适用于所有 Meta ads 渠道（Facebook 应用、Instagram、Messenger 和 AudienceNetwork）。

</Accordion>

<div id="are-ios-universal-links-and-android-app-links-supported-in-meta-ads" />

<Accordion title="Meta Ads 是否支持 iOS Universal Links 和 Android App Links？">

Meta ads 支持并可使用 iOS Universal Links 和 Android App Links。如需了解更多信息，请参阅 <Anchor target="_blank" href="https://www.facebook.com/business/help/1627795160837067?id=1858550721111595">Meta 帮助中心</Anchor>。

* 对于静态广告（非目录），仅在**应用**被选为目的地的广告系列中支持 iOS Universal Links 和 Android App Links。
* 对于动态广告，可按[此处](/docs/meta-ads-faq#can-onelink-links-be-used-for-app-opening-and-deep-linking-in-facebook-dynamic-product-ads)所述使用 iOS Universal Links、Android App Links 和 URI scheme。

**注意：** iOS Universal Links 和 Android App Links 仅支持付费广告。

</Accordion>

<div id="are-ios-universal-links-and-android-app-links-supported-in-metas-non-paid-content" />

<Accordion title="Meta 的非付费内容是否支持 iOS Universal Links 和 Android App Links？">

iOS Universal Links 和 Android App Links 仅支持付费广告。在非付费社交应用内容中，可能需要设置社交应用落地页或 URI scheme，以跳转或深度链接用户。

</Accordion>

<div id="aem-attribution-is-not-working" />

<Accordion title="AEM 归因不生效">

如果**高级数据共享**开关已开启，但您没有收到 Meta 的归因，请检查共享的事件是否符合 Meta 的资格标准。请参阅 [Meta 文档](https://www.facebook.com/business/help/716239976391518?id=1877298665783613)。

</Accordion>

<div id="can-onelink-links-be-used-for-app-opening-and-deep-linking-in-facebook-dynamic-product-ads" />

<Accordion title="动态产品广告中可以使用 OneLink 链接打开应用和进行深度链接吗？">

是的。动态产品广告支持配置了 App Links、Universal Links 或 URI scheme 的 OneLink 链接。您可以在动态广告所用目录的数据源中，通过 **applink.ios\_url** 和 **applink.android\_url** 字段使用 OneLink 链接。

</Accordion>

<div id="conversion-events-are-not-sent-to-meta-ads" />

<Accordion title="转化事件未发送到 Meta Ads">

您可能使用的是 Zero 套餐，该套餐不包含归因功能。

</Accordion>

<div id="can-i-use-get" />

<Accordion title="我可以使用 Get Conversion Data（GCD）从 Meta 获取转化数据吗？">

<strong>可以。</strong>您可以继续使用 **GCD** 从 Meta 获取转化数据，具体取决于您的应用设置和 AMM 协议状态：

* **如果您的应用中已集成 Facebook SDK：**

  如<Anchor target="_blank" href="/marketers/zh/docs/self-reporting-networks-srns#deferred-deep-linking">延迟深度链接（DDL）文档</Anchor>所述，您可以获取 DDL 数据并通过 GCD 使用。
* **如果您的应用中未集成 Facebook SDK：**

  您仍可通过 GCD 获取**广告系列、广告组和广告名称**，前提是<Anchor target="_blank" href="/marketers/zh/docs/about-raw-data-identifier-restrictions#meta-ads">已签署高级移动衡量（AMM）协议</Anchor>。在这种情况下，您可以使用这些值来应用自己的**自定义深度链接逻辑**。

<div id="note" />

> 📘 **注意**
>
> Meta 的数据共享政策可能会影响通过 GCD 可获取的详细程度。请确保已签署 AMM，以最大限度地获取广告系列层级的数据。

</Accordion>

<div id="meta-ads-cost-faq" />

## Meta ads 成本常见问题解答

<div id="getting-facebook-cost-data-in-the-appsflyer-dashboard" />

<Accordion title="在 AppsFlyer 数据面板中获取 Meta ads 成本数据">

如果前 7 天内发生了一次或多次激活，AppsFlyer 会从 Meta ads 广告系列获取花费数据（包括点击和展示）。

如果一个 Meta ads 广告系列覆盖多个平台（Android、iOS、桌面端等），数据面板中的成本按平台区分，并由 Meta ads 计算。

<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-integration-setup#cost-clicks-and-impressions">获取包括点击和展示的 Meta ads 成本</Anchor>。

</Accordion>

<div id="facebook-cost-example" />

<Accordion title="Meta ads 成本示例">

广告主使用 Meta ads 投放广告系列。在 AppsFlyer 中，广告主会看到以下内容：

<Image align="center" alt="mceclip2.png" src="https://files.readme.io/a1aa5847db5c0b873b34b1d4de43ade7d4109608371e05a84342122e56d0ce08-4411031032081.png" />

成本信息由 Meta ads 提供给 AppsFlyer。**激活**数量由 AppsFlyer 按照 AppsFlyer 归因规则计算。因此，Meta ads 和 AppsFlyer 计算的 eCPI 通常不同。

</Accordion>

<div id="i-cant-see-old-facebook-cost-data-in-the-appsflyer-dashboard" />

<Accordion title="为什么在 AppsFlyer 数据面板中看不到旧的 Meta ads 成本数据？">

完成上述首次 Meta ads 管理员登录后，AppsFlyer 会追溯接收现有广告系列最多 7 天的 Meta ads 成本数据。此前的成本数据不可用。

在后续同步中，AppsFlyer 也会接收过去 7 天的数据。这意味着会收集过去 7 天内至少有 1 次转化的所有广告系列的成本、点击和展示数据。

</Accordion>

<div id="can-i-stop-cost-data-sync" />

<Accordion title="我可以停止成本数据同步吗？">

要停止与 Meta ads 的成本数据同步，请<Anchor target="_blank" href="https://www.facebook.com/help/405094243235242">在您的 Meta ads 账号中从 Business Integration 中移除 AppsFlyer</Anchor>。

</Accordion>

<div id="cost-data-was-fine-for-a-few-months-but-it-stopped-displaying" />

<Accordion title="成本数据正常显示了几个月，但现在不再显示">

Meta ads 可能每隔几个月就会重置获取成本数据的此项权限。如果您发现成本数据不再显示在数据面板上，请再次重复 Meta ads 管理员登录步骤。

如果 Meta ads 管理员用户更改了其 Meta ads 密码，也必须重复登录步骤。

</Accordion>

<div id="i-clicked-on-my-facebook-ad-5-minutes-ago-why-dont-i-see-the-click-in-appsflyer" />

<Accordion title="我 5 分钟前点击了我的 Facebook 广告。为什么我在 AppsFlyer 中看不到点击？">

AppsFlyer 每隔几小时定期从 Meta ads 获取汇总的点击、展示和成本数据。因此，这些操作可能需要几个小时才会显示在 AppsFlyer 数据面板上。

</Accordion>

<div id="can-i-get-raw-data-on-clicks-and-impressions-from-facebook" />

<Accordion title="我可以从 Meta ads 获取点击和展示的原始数据吗？">

由于 AppsFlyer 只从 Meta ads 获取汇总的点击和展示数据，因此无法获得完整的原始点击和展示数据。原始报告中仅提供带来激活的原始点击和展示。

</Accordion>

<div id="are-there-limitations-of-facebook-cost-data-by-geo" />

<Accordion title="Meta ads 成本数据在地理位置方面有限制吗？">

在 AppsFlyer 数据面板上按地理位置筛选数据时，可以查看 Meta ads 成本数据的总结和明细。

此数据仅适用于 Meta ads 上的「Mobile App Install Campaigns」。

此外，按地理位置划分的成本数据仅适用于单平台广告系列。这意味着同时包含面向 Android 的广告组和面向 iOS 的广告组的广告系列，无法获得按地理位置划分的成本数据。**要获得完整的成本数据，请为每个平台单独设置一个广告系列**。

</Accordion>

<div id="what-are-the-limitations-of-facebook-cost-data-in-master-api" />

<Accordion title="Master API 中的 Meta ads 成本数据有哪些限制？">

Meta ads 不支持在 <Anchor target="_blank" href="/marketers/zh/docs/master-api-user-acquisition-metrics-via-api">Master API 报告</Anchor>中同时按地理位置和渠道对成本数据分组。

要创建包含完整成本数据的报告，请仅按其中一个维度分组。

</Accordion>

<div id="the-total-cost-doesnt-match" />

<Accordion title="为什么 Meta 和 AppsFlyer 中显示的总成本不一致？">

Meta ads 与 AppsFlyer 的归因模型存在差异。这些差异可能导致 Meta ads 成本数据出现偏差：

* **Meta ads 跨设备归因：** 这有时可能导致一个平台（iOS/Android）的广告系列显示了另一个平台的激活及其成本。
* **Meta ads 非移动广告系列：** 在这些广告系列（如 Meta ads 链接点击广告系列）中，桌面端用户最终可能会安装移动应用。对于这些跨设备广告系列，AppsFlyer 不显示成本。不过，如果链接点击是由安装该应用的同一设备完成的，则会收到成本数据。  
  例如，Facebook 用户在桌面电脑上点击了指向广告主落地页的广告。一周后，同一 Facebook 用户在 iPhone 设备上安装了广告主的 iOS 应用。虽然该激活已被归因并显示在 AppsFlyer 数据面板上，但这次跨平台激活的成本不会显示。
* **过去 7 天结果为 0 的广告系列** - AppsFlyer 仅同步过去 7 天内有激活/转化的广告系列的成本。如果刚刚设置 Meta ads 成本，此前 7 天以上处于不活跃状态的广告系列将不会显示成本。
* **已删除和已归档的广告**：Meta 不会向 AppsFlyer 上报已删除和已归档广告的成本，但该成本会反映在 Meta 数据面板中。这可能导致在广告系列层级比较数据时，Meta 与 AppsFlyer 的报告之间出现差异。

</Accordion>

<div id="why-is-the-appsflyer-calculation-for-ecpi-different-from-the-cost-calculated-by-facebook-while-the-total-cost-is-identical" />

<Accordion title="为什么在总成本相同的情况下，AppsFlyer 计算的 eCPI 与 Meta ads 计算的不同？">

每激活成本的计算方式是用总成本除以激活数。由于 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-discrepancies">AppsFlyer 与 Meta ads 对激活的统计方式不同</Anchor>，两者的 eCPI 通常会有差异。

</Accordion>

<div id="why-doesnt-cost-data-include-data-from-all-campaigns" />

<Accordion title="为什么成本数据不包含所有广告系列的数据？">

如果执行 Meta ads 登录（如上所述）的用户无权访问某些正在运行的广告系列，这些广告系列会显示在 AppsFlyer 数据面板上，但缺少部分成本、点击和展示数据。

**注意：** 虽然多个 Meta ads 用户可能有权在 Meta Business Manager 中投放广告系列，但只需其中一人执行 Meta ads 登录。

</Accordion>

<div id="is-facebook-cost-data-displayed-for-retargeting-campaigns" />

<Accordion title="再营销广告系列是否会显示 Meta ads 成本数据？">

再营销广告系列的成本和 ROI 数据可在<Anchor target="_blank" href="/marketers/zh/docs/cohort-and-retention-dashboard">群组报告</Anchor>的**统一**视图中找到。

</Accordion>

<div id="why-does-the-facebook-cost-configuration-window-close-before-login" />

<Accordion title="为什么 Meta ads 成本配置窗口在登录前就关闭了？">

如果您在执行配置的同一浏览器中已登录 Meta ads，窗口会自动使用这些凭据连接到 Meta ads。如果已向 AppsFlyer 授予访问权限，则无需任何操作，窗口会自行关闭。

</Accordion>

<div id="why-is-there-a-discrepancy-in-cost-data-for-apps-in-the-amazon-app-store" />

<Accordion title="为什么 Amazon Appstore 中应用的成本数据存在差异？">

与 AppsFlyer 的数据不同，Meta ads 不区分 Android 应用与 Amazon 应用（二者均基于 Android）的成本数据。因此，Amazon 用户的成本数据可能被归因到面向其他 Android 用户的广告系列。

</Accordion>

<div id="how-to-connect-cost-data-of-a-new-facebook-ad-account-while-my-old-account-is-linked" />

<Accordion title="旧账号仍处于关联状态时，如何连接新 Meta 广告账号的成本数据？">

如果您想切换到新的广告账号，但 Meta ads 成本已通过 AppsFlyer 与旧广告账号关联，则需要先通过 Meta ads 断开该广告账号，然后在 AppsFlyer 中连接新的广告账号。

1. 在 Meta ads 中，前往**设置** > **Business Integration**。
2. 在 **Active** 选项卡中，移除 AppsFlyer 对接。  

   <Image align="center" alt="" src="https://files.readme.io/8dc7c577d4497aac2206dc46db683c2de9a48f4b23674f81560b04b82a3cf44f-4411031030033.png" />
3. 前往 AppsFlyer 数据面板，将成本与新的广告账号关联。

</Accordion>

<div id="facebook-sdk-faq" />

## Facebook SDK 常见问题解答

<div id="who-needs-facebooks-sdk" />

<Accordion title="谁需要 Facebook SDK？">

您的应用可能在集成 AppsFlyer SDK 之前就已经集成了 Facebook SDK。即使没有，您也可能想知道除了 AppsFlyer SDK 之外是否真的需要 Facebook SDK。如果需要，两者能否共存而不产生重复上报？

在以下情况下，您的应用不需要 Facebook SDK：

* **用户获取**：通常，AppsFlyer SDK 负责处理 Meta ads 用户的所有移动端获客归因，包括互动、激活、会话和激活后事件。
* **深度链接**：要在点击链接时打开应用并将用户深度链接到应用中的特定页面或 activity，您无需 Facebook SDK，使用 OneLink 即可。您可以使用 iOS Universal Links、Android App Links 和 URI scheme 来实现。更多信息请参阅 <Anchor target="_blank" href="https://www.facebook.com/business/help/1627795160837067?id=1858550721111595">Meta 帮助中心</Anchor>。  

  **注意：**   
  对于静态广告（非目录），仅在**应用**被选为目的地的广告系列中支持 iOS Universal Links 和 Android App Links。  
  例如，如果您在 Meta 中设置了品牌认知广告系列，由于该广告系列不允许将**应用**选为目的地，因此不支持 iOS Universal Links 和 Android App Links。  

  对于动态广告，可按[此处](/docs/meta-ads-faq#can-onelink-links-be-used-for-app-opening-and-deep-linking-in-facebook-dynamic-product-ads)所述使用 iOS Universal Links、Android App Links 和 URI scheme。  

  Meta ads 会抓取 OneLink URL，并用它创建用于打开应用和深度链接用户的 Meta ads App Link。

在以下情况下，除 AppsFlyer SDK 外，您的应用还需要 Facebook SDK：

* **延迟深度链接**：  
  Meta Ads 的 DDL 值在转化数据中不可用。客户必须与 Meta 协调，通常需要 Facebook SDK 才能获取这些数据。
* **动态产品广告系列数据**：您只能通过 Facebook SDK 获取动态产品广告的数据。
* **其他 Meta ads 功能**：您可能出于与归因无关的原因需要 Facebook SDK，例如身份验证、广告变现、社交分享、用户邀请等。

<div id="note-1" />

> 📘 **注意**
>
> 上述有关深度链接和延迟深度链接的信息和建议，基于我们使用 Meta ads 提供的演示/预览工具进行的全面测试，这些工具使用的机制与正式投放的广告不同。

</Accordion>

<div id="avoiding-duplicates-with-facebook-sdk" />

<Accordion title="避免与 Facebook SDK 重复">

如果您的应用中<Anchor target="_blank" href="https://developers.facebook.com/docs/app-events/faq#faq_593792547454717">同时集成了 AppsFlyer SDK 和 Facebook SDK</Anchor>，激活和应用内事件会通过 Facebook SDK 上报，然后通过 AppsFlyer 以回传方式发送到 Meta ads 服务器。如何避免这种重复上报？

* **对于激活**，Meta 会对激活去重。这意味着**不会重复**，每次激活只计一次。
* **对于应用内事件**，Meta ads 不会对应用内事件去重，可能导致重复计数，使应用内事件的报告不准确。为避免 Meta ads 中出现此类重复，请考虑以下任一方式：
  * 不要在 Facebook SDK 中配置事件
  * 对于 Android，请在 AppsFlyer 中停用 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-in-app-event-mapping">Meta ads 应用内事件映射</Anchor>。  
    请注意，要为 iOS 14.5+ 启用 SKAN 归因，您需要<Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-interoperation-with-meta-ads#in-app-event-mapping">将应用内事件映射到 Meta ads</Anchor>。

</Accordion>

<div id="meta-ads-attribution-faq" />

## Meta ads 归因常见问题解答

<div id="attributing-agencies-with-facebook" />

<Accordion title="对代理的 Meta ads 进行归因">

代理和 Meta 广告管理合作伙伴可以在 AppsFlyer 上代表广告主投放并归因 Meta ads 广告系列，甚至可以与广告主自己的 Meta ads 广告系列同时进行。为使代理的广告系列归因到该代理，广告系列名称必须以代理的名称开头。

请注意，对于 iOS 14 用户，一个广告账号只能由**一个**代理投放广告系列。进一步了解 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-interoperation-with-meta-ads#skan互通appsflyer---meta-ads">Meta ads 与 AppsFlyer SKAdNetwork 的互操作性</Anchor>。

有关代理和 Meta ads 激活归因的更多详情，请<Anchor target="_blank" href="/partners/zh/docs/about-agency-accounts#srn配置">前往此处</Anchor>。

此外，**代理无法更改 Meta ads 回溯窗口、再互动控制和数据共享**。他们需要在有需要时请广告主进行这些更改。

此外，代理无法修改发送到 Meta ads 的任何应用内事件回传。原因是 Meta ads 要求接收所有激活的信息，包括未归因给它的激活（因此可能不是由代理带来的）。

广告主需完成下图所示的所有配置后，代理才能管理其 Meta ads 上的广告投放：

<Image align="center" alt="广告主为代理配置的 Meta ads 对接设置" src="https://files.readme.io/b1a9dae9aee62602bf30327026814e03a643a237c155910fa0e5e63491fafa6f-52933224501521.png" />

</Accordion>

<div id="attribution-for-facebook-for-outofstore-android-apps" />

<Accordion title="商店外 Android 应用的 Meta ads 归因">

Meta ads 不允许为处于商店外市场（例如百度）的 Android 应用创建移动应用安装广告系列。

不过，您可以按照以下说明在 Meta ads 上为商店外应用投放广告并记录激活：

1. 开发者必须为您用于推广应用的每个商店外市场准备单独的 APK。更多<Anchor target="_blank" href="/marketers/zh/docs/set-up-multi-store-android-attribution">详情请见此处</Anchor>。
2. 在 Meta ads 上创建启用移动归因的**流量**或**转化**广告系列，将潜在用户引导至落地页。
3. 落地页应包含**下载应用**按钮，直接链接到存放 APK 的商店外市场。
4. 潜在用户点击按钮后，会被跳转到商店外市场。安装完成后，AppsFlyer 通过其 MMP API 将用户归因到 Meta ads。

<div id="note-2" />

> 📘 **注意**
>
> 同样的解决方案也适用于 Google Play 和 App Store 中的应用，它们在跳转到应用商店之前<Anchor target="_blank" href="/marketers/zh/docs/set-up-smart-script-to-convert-web-visitors#facebook-click-id">需要落地页</Anchor>。

有关 Amazon 中应用归因的具体说明，请点击<Anchor target="_blank" href="/marketers/zh/docs/set-up-multi-store-android-attribution#driving-users-to-the-amazon-app-store-from-facebook">此处</Anchor>。

</Accordion>

<div id="what-is-facebook-android-and-ios-crossattribution" />

<Accordion title="什么是 Meta ads 的 Android 与 iOS 跨平台归因？">

Meta ads 根据 Meta ads 账号识别用户。部分用户的 iOS 和 Android 设备都与同一个 Meta ads 账号关联。

如果此类用户在 Android 设备上点击或浏览了您应用的广告，但在 iOS 设备上安装了应用，Meta ads 会认为是自己带来了该激活。因此，iOS 数据面板中会出现 Android 广告系列名称。

<div id="example" />

> 📄 **示例**
>
> Andrew Josef 正在使用他的 Android 设备。使用时，他点击了一款名为 **Bubbles** 的应用的 Android Meta 广告系列广告。他没有下载该应用。
>
> 一天后，Andrew Josef 决定在其 iOS 设备上自然下载 **Bubbles** 应用并启动它。
>
> 在这种情况下，AppsFlyer 归因会从 Meta ads 获取该 Android Meta ads 广告系列，并将其显示在 Andrew Josef 下载并启动应用的 iOS 数据面板中。

</Accordion>

<div id="what-are-facebook-ads-channels" />

<Accordion title="什么是 Meta ads 渠道？">

使用 Meta ads，您不仅可以查看按广告系列、广告组和广告细分的数据，还可以查看按 Meta ads 渠道（称为 Placements）细分的数据：

* **Facebook** - 来自 Facebook 应用的用户
* **Instagram** - 来自 Instagram 应用的用户
* **Messenger** - 来自 Facebook Messenger 应用的用户
* **AudienceNetwork** - 来自属于 Meta ads 或与其有关联的其他应用的用户
* **Threads** - 来自 Threads 应用的用户
* **WhatsApp** - 来自 WhatsApp 应用的用户

使用这些数据比较您从不同渠道获得的用户质量。

<Image align="center" alt="Facebook_channels.png" src="https://files.readme.io/f6b51baf3056f42ee32ac9709b1e4b3661580ce6148acfa36fc2bad102e7bfd8-4411036713745.png" />

</Accordion>

<div data-zendesk-anchors="facebook-ads-faq=meta-ads-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2EP1MY3DD9136E9CHC=meta-ads-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2EN36V9SHH11283Y3A=i-dont-see-facebook-campaign-clicks-in-appsflyers-dashboard h_01HD1JTW2EJE0K034KSV8B3WZQ=can-appsflyer-show-the-campaign-level-and-ad-groups h_01HD1JTW2EFKCJMNBXBK2C55DN=is-facebook-data-shown-in-realtime h_01HD1JTW2E4SVC1Z9C3K6XJB2G=when-can-i-see-a-new-campaigns-data-on-appsflyer h_01HD1JTW2ECWSXFKQC1YBP1592=how-can-i-get-more-installs-from-facebook h_01K8B4YFDKKYP25V6NR12CE9RF=how-can-i-get-device-level h_google_play_referrer=google-play-install-referrer-api h_meta_install_referrer=meta-install-referrer h_attribution_fields=%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0%E5%AD%97%E6%AE%B5 campaign-attribution-fields=%E5%B9%BF%E5%91%8A%E7%B3%BB%E5%88%97%E5%BD%92%E5%9B%A0%E5%AD%97%E6%AE%B5 h_sdk_requirements=sdk-%E5%92%8C%E8%AE%BE%E7%BD%AE%E8%AF%B4%E6%98%8E sdk-requirements=sdk-%E5%92%8C%E8%AE%BE%E7%BD%AE%E8%AF%B4%E6%98%8E h_decryption=%E6%8F%90%E4%BA%A4%E8%A7%A3%E5%AF%86%E5%AF%86%E9%92%A5 decryption-key=%E6%8F%90%E4%BA%A4%E8%A7%A3%E5%AF%86%E5%AF%86%E9%92%A5 h_01HD1JTW2ED762B3K1QS6QC38M=do-you-make-facebook-raw-data-available-to-agencies h_01HD1JTW2EWQGK4QA9W8DFZTMH=i-dont-see-facebook-raw-data-in-the-installation-and-inapp-events-reports h_01HD1JTW2EYSBJ38WNS1HP5MCE=any-specific-columns-for-facebook-in-appsflyers-performance-reports h_01HD1JTW2ETTXQAP7ZSTMVGA8K=can-i-work-with-facebook-fmps-and-measure-performance-with-appsflyer h_01HD1JTW2EPY8W5Z84PBWSM86G=what-should-i-do-when-i-receive-the-following-warning h_01HD1JTW2ED2DNPTXAFYJTTGV3=what-happens-with-different-lookback-windows-than-on-facebook h_01HD1JTW2EXF1R0MA91ZSW7QG4=what-are-the-facebook-api-parameters how-long-do-you-keep-facebook%E2%80%99s-userlevel-data=how-long-do-you-keep-facebook-s-userlevel-data h_01HD1JTW2EPDNSY30J45JB443A=how-long-do-you-keep-facebook-s-userlevel-data h_01HD1JTW2EN8THFCRNZ0EBQ2M3=are-ios-universal-links-and-android-app-links-supported-in-meta-ads h_01JJVVX9NCSTVQKG2ENTGDRDK9=are-ios-universal-links-and-android-app-links-supported-in-metas-non-paid-content 01H7YJVNMVBRVTT9HH7KM8P33B=aem-attribution-is-not-working h_01HD1JTW2ETG739TWQVTKPCM2R=can-onelink-links-be-used-for-app-opening-and-deep-linking-in-facebook-dynamic-product-ads h_01JTG2474VHWAD8EK8ASPWZY0W=conversion-events-are-not-sent-to-meta-ads h_01K8B4AKSHSMP18MM0GAAZEQMF=can-i-use-get h_01K8B4AKSH7E8TBEG024NAV1A5=%E6%B3%A8%E6%84%8F facebook-ads-cost-faq=meta-ads-%E6%88%90%E6%9C%AC%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2EEVD1PDPFW15K45CE=meta-ads-%E6%88%90%E6%9C%AC%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2EE0WQ90J431Z8NQ8Q=getting-facebook-cost-data-in-the-appsflyer-dashboard h_01HD1JTW2ESVMMPK32W34PA54T=facebook-cost-example h_01HD1JTW2EVFXAET26WK2KSHTV=i-cant-see-old-facebook-cost-data-in-the-appsflyer-dashboard h_01HD1JTW2EJQHKVJF4XHWGVASJ=can-i-stop-cost-data-sync h_01HD1JTW2EYJTA2TRY7EE75KXA=cost-data-was-fine-for-a-few-months-but-it-stopped-displaying h_01HD1JTW2EYXZW2QCMQH5CRFSK=i-clicked-on-my-facebook-ad-5-minutes-ago-why-dont-i-see-the-click-in-appsflyer h_01HD1JTW2EYE2ZDNVRT5BCRXZJ=can-i-get-raw-data-on-clicks-and-impressions-from-facebook h_01HD1JTW2EG11RRBYHJ5BMJM5M=are-there-limitations-of-facebook-cost-data-by-geo h_01HD1JTW2E3RMV2TMPNZZ86HG5=what-are-the-limitations-of-facebook-cost-data-in-master-api h_01HD1JTW2EKVSAQ3706NC8JV9M=the-total-cost-doesnt-match h_01HD1JTW2EMJQJHBBB9SRJ6MZN=why-is-the-appsflyer-calculation-for-ecpi-different-from-the-cost-calculated-by-facebook-while-the-total-cost-is-identical h_01HD1JTW2E2S79FC9VAHA12X93=why-doesnt-cost-data-include-data-from-all-campaigns h_01HD1JTW2ET6Y2EHG29AQS09NA=is-facebook-cost-data-displayed-for-retargeting-campaigns h_01HD1JTW2EXTS1GDZHN8PAMV8C=why-does-the-facebook-cost-configuration-window-close-before-login h_01HD1JTW2FC0NJK00HZ76SFH30=why-is-there-a-discrepancy-in-cost-data-for-apps-in-the-amazon-app-store how-to-connect-cost-data-of%C2%A0a-new-facebook-ad-account-while-my-old-account-is-linked=how-to-connect-cost-data-of-a-new-facebook-ad-account-while-my-old-account-is-linked h_01HD1JTW2F401DA2NHBSPTKATB=how-to-connect-cost-data-of-a-new-facebook-ad-account-while-my-old-account-is-linked facebook-ads-sdk-faq=facebook-sdk-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2FPRCVGBF7CG7ZMKXF=facebook-sdk-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2F03XQSEVTFBW8JCX3=who-needs-facebooks-sdk h_01HD1JTW2FB09HM2CC83GMT901=%E6%B3%A8%E6%84%8F-1 h_01HD1JTW2FNNHPZQARZNCCP7ER=avoiding-duplicates-with-facebook-sdk facebook-ads-attribution-faq=meta-ads-%E5%BD%92%E5%9B%A0%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2F2JV2BMDS40HFG6K0=meta-ads-%E5%BD%92%E5%9B%A0%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98%E8%A7%A3%E7%AD%94 h_01HD1JTW2FK1ZTPTA8B8A4N64Z=attributing-agencies-with-facebook h_01HD1JTW2F63AT1NGBY96Y6CCE=attribution-for-facebook-for-outofstore-android-apps h_01HD1JTW2FMKYDHNSM7G182EY0=%E6%B3%A8%E6%84%8F-2 h_01HD1JTW2F8JT69CSN04GCZ91V=what-is-facebook-android-and-ios-crossattribution h_01HD1JTW2F5PY7A8T5NMHBZ87B=%E7%A4%BA%E4%BE%8B h_01HD1JTW2FX3QWC9BKWQ65E5B8=what-are-facebook-ads-channels" />
