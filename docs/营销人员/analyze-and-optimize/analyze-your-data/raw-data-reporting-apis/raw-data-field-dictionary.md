---
title: 原始数据字段释义
metadata:
  keywords:
    - raw reports
    - facebook rawdata
    - facebook raw data
    - Developers
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2016-03-10T14:37:44Z'
  edited_at: '2026-12-11T16:43:40Z'
  id: 208387843
  locale: zh-cn
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/zh-cn/articles/208387843
---
> **At a glance:** 数据字段词典（原始数据规范）介绍了各个字段的具体内容，可帮助您了解字段含义、数据格式及字段的适用条件。

<div id="overview" />

## 概览

原始数据字段词典表列出了各种 AppsFlyer 报告中可用的原始数据字段。随着 AppsFlyer 中新增原始数据字段，该表会持续更新。

词典表格包含以下列：

* **字段分组：** 根据字段用途进行逻辑分组。**注意**！原始数据中的广告收入类字段会单独成列显示，或以 **事件值**的形式呈现。
* **名称：**
  * 字段在 Data Locker 和 Push API 报告中显示的名称。
  * 符号 [n] 表示同一字段有多个实例，区别在于实例编号不同。例如，Sub Param [n] 表示 Sub Param 1、Sub Param 2、……、Sub Param 5。 n 的取值范围标注为 (n=1-5)。
* **字段名称**：
  * Export（导出数据）页面和Pull API的报告中使用的字段名称。
  * 符号 [n] 表示同一字段有多个实例，区别在于实例编号不同。例如，Sub Param [n] 表示 Sub Param 1、Sub Param 2、……、Sub Param 5。 n 的取值范围标注为 (n=1-5)。
* **来源**：字段内容的原始来源位置，例如：
  * **链接**：归因链接（参见 <Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters">AppsFlyer 归因链接结构和参数</Anchor>），或在适用情况下通过 SRN 的 API 获取。
  * **SDK**：通过应用中的 SDK 收集数据。
  * **AF**：由 AppsFlyer 生成。
  * 以及未来开发的其他功能。
* **描述**
  * 某些字段的含义取决于事件发生的场景，例如事件是由获客广告系列还是再营销广告系列带来的。
* **格式：** 字段类型和长度。
  * **字符串**：字符串的长度上限。不建议长度超过 1024 个字符，也不建议超过<Anchor target="_blank" href="/marketers/zh/docs/about-link-structure-and-parameters#归因链接参数获客及再营销">此处列出的</Anchor>字段长度限制。
  * **日期时间：**
    * 格式为 `yyyy-mm-dd hh:mm:ss` 的字符串。例如，`2019-09-17 00:09:25` 数据显示所用的时区取决于数据传输工具，具体如下：
      * Export Data（导出数据）页面：在应用层级设置的时区。
      * Push API：时间字段提供 *selected\_time\_zone* 选项。启用后使用应用指定的时区，否则使用 UTC。
      * Master API：默认为应用层级指定时区。
      * Data Locker：UTC
    * CSV 文件中的日期字段采用 yyyy-mm-dd 格式。在 Excel 中打开 CSV 文件时，日期字段会根据计算机的日期和时间设置进行格式化。您可以在<Anchor target="_blank" href="https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows">Excel</Anchor>中更改显示格式。如需查看未格式化的值，请使用编辑器打开该文件。
    * Push API：
      * UTC 时区的时间戳字段：格式为 `yyyy-mm-dd hh:mm:ss.sss`。 例如，`2019-09-17 00:09:25.123`
      * 所选时区的时间戳字段：格式为 `yyyy-mm-dd hh:mm:ss.sss±th:tm`。例如 `2019-01-20 04:51:16.000+0000`
  * **Enum n char**：枚举字段只能包含特定的值。例如，成本货币字段为 3 个字符，只能包含指定的货币代码
  * **枚举 5 字符布尔值：** 该字段的值只能是 `TRUE` 或 `FALSE`

<div id="tip" />

> 👍 **建议**
>
> * 您也可以<Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRDdd2FKVQ0eISEwGVYyTeF4JD0rlOLnrepz8Nf1R3Kc6o7AESDwXQLOuSB41xN6wIuhmIFlb5b9Gvp/pub?output=xlsx">下载该表格</Anchor>。
> * 下载的 CSV 文件除上述字段外，还包含以下字段：
>   * **属于 AppsFlyer 主要报告结构的字段**：
>     * 大多数 AppsFlyer 报告基于同一结构，包含相同的字段。
>     * 部分字段可能会填充 null 值或空值，具体填充方式取决于相关报告以及数据是否来自广告平台、广告主、设备平台等。
>     * 建议您在配置 BI 系统时将所有的 AppsFlyer 主要报告结构字段都配置进去，即使某个报告中的部分字段可能会返回 null 值或空值。这有助于您在数据可用时便捷完成入库。
>     * 如果某个字段不属于 AppsFlyer 主要报告结构，该字段就只会出现在特定报告中。比如 SKAN 报告。
>   * **报告传输方式**：下载的 CSV 会指示某个字段是否可通过 Push API、导出数据／Pull API 和 Data Locker 获取。**注意**：即使某个字段属于 AppsFlyer 主要报告结构，也可能不包含在通过特定方式传输的报告中。比如，placement（广告位）是 AppsFlyer 主要架构中的字段，但仅在通过 Data Locker、Pull API 或导出数据页面交付的报告中显示；不会出现在通过 Push API 交付的报告中。

<div id="field-dictionary" />

## 字段词典

下表列出了所有可用的原始数据字段，包括字段组、名称、来源、说明和格式。

| 字段分组 | 姓名 | 字段名称 | 数据来源 | 描述 | 格式 |
| --- | --- | --- | --- | --- | --- |
| <span id="attribution::xde448d77"></span>归因 | ad\_id | 广告 ID | 链接 | 分配给特定广告的唯一标识符<ul><li>与 [af\_ad\_id](#attribution::de448d77) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::b19119e4"></span>归因 | {"ad_id__assist_[n]"} (n=1-3) |  | AF | 分配给来自第 n 次助攻归因的特定广告的唯一标识符<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="xattribution"></span>归因 | ad\_name | 广告名称 | 链接 | 分配给广告的描述性标签<ul><li>与 [af\_ad](#attribution) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::ce2d519c"></span>归因 | {"ad_name__assist_[n]"} (n=1-3) |  | AF | 分配给来自第 n 次助攻归因的广告的描述性标签<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="skan"></span>SKAN | ad\_network\_ad\_id | 广告 ID | 广告平台 | 广告 ID | 字符串 |
| <span id="skan::2fb2335a"></span>SKAN | ad\_network\_ad\_name | 广告名称 | 广告平台 | 广告名称 | 字符串 |
| <span id="skan::5dca70a1"></span>SKAN | ad\_network\_adset\_id | Adset ID（广告组ID） | 广告平台 | Adset ID（广告组ID） | 字符串 |
| <span id="skan::d952fce5"></span>SKAN | ad\_network\_adset\_name | 广告组名称 | 广告平台 | 广告组名称 | 字符串 |
| <span id="skan::6f93cee6"></span>SKAN | ad\_network\_campaign\_id | 广告系列 ID | 广告平台 | 广告平台向 AppsFlyer 上报的广告系列 ID | 字符串 |
| <span id="skan::ccaf995e"></span>SKAN | ad\_network\_campaign\_name | 广告活动 | 广告平台 | 广告平台向 AppsFlyer 上报的广告系列名称 | 字符串 |
| <span id="skan::5fe116d5"></span>SKAN | ad\_network\_channel | 流量入口（Channel） | 广告平台 | 字段会被添加到报告中，但不一定会被填充 | 字符串 |
| <span id="skan::5125d426"></span>SKAN | ad\_network\_creative | 素材分析 | 广告平台 | <ul><li>该值基于从广告平台收到的数据补充。</li><li>对于 SKAN 3，该值为 null。</li></ul> | 字符串 |
| <span id="skan::5a2fa279"></span>SKAN | ad\_network\_name | 广告平台名称 | 广告平台 | 广告平台向 AppsFlyer 上报的广告平台名称。<ul><li>如果该字段为空，则表示广告平台没有（无法）填充该字段。</li><li>您可以使用 [skad\_ad\_network\_id](#skan::70c7a914) 解析广告平台名称。为此，请使用<Anchor target="_blank" href="/marketers/zh/docs/skan-integrated-partners-list#apple-skadnetwork-ids-of-ad-networks">此表</Anchor>。</li></ul> | 字符串 |
| <span id="skan::39724216"></span>SKAN | ad\_network\_source\_app\_id | 广告平台来源应用 ID | 广告平台 | 广告平台上报的发布商应用 ID。由广告平台上报，用于帮助核对成本。该数据以发布商应用为基础。 | 字符串 |
| <span id="skan::11414be7"></span>SKAN | ad\_network\_timestamp | 广告平台时间戳 | 广告平台 | 广告平台接收到回传的时间。对于 Google Ads，此字段会填充，但该值是预估的安装时间，而非实际收到回传的时间。如需了解详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/get-skan-postback-data-from-google-ads">从 Google Ads 获取 SKAN 回传数据</Anchor>。 | Timestamp |
| <span id="device-info::e7dfb109"></span>设备信息 | ad\_personalization\_enabled | 是否启用广告个性化 | SDK | 指示用户是否已同意允许 Google 将其用户级数据用于个性化广告（true），或未同意（false） | 布尔值 |
| <span id="attribution::7ea87d9e"></span>归因 | ad\_placement | 广告位 | 链接 | 填充为 CTV 广告位 | 字符串 |
| <span id="ad-revenue::a77b252f"></span>广告变现收入 | ad\_revenue\_ad\_type | 广告收入广告类型 | 广告收入 SDK | 向用户展示的广告类型 | 字符串 |
| <span id="ad-revenue::e2b62d09"></span>广告变现收入 | ad\_revenue\_custom\_parameters | 广告收入自定义参数 | 广告收入 SDK | 广告主通过广告收入 SDK 提供的应用内展示广告的自定义参数。 | 字符串 |
| <span id="attribution::x5954755967"></span>归因 | ad\_type | 广告样式 | 链接 | 定义产生互动的广告类型<ul><li>与 [af\_ad\_type](#attribution::59547559) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="ad-revenue"></span>广告变现收入 | ad\_unit | 广告单元 | 广告收入 API | 进行 A/B 测试时的广告变现广告段位名称 | 字符串 |
| <span id="device-info::ce4bb08e"></span>设备信息 | ad\_user\_data\_enabled | 广告用户数据已启用 | SDK | 表示用户是否已同意允许 Google 将其用户级数据用于衡量和个性化广告（true），或未同意（false）。 | 布尔值 |
| <span id="attribution::x9b2f9ab6"></span>归因 | adset\_id | 广告组 ID | 链接 | 广告系列中广告组的唯一标识符<ul><li>与 [af\_adset\_id](#attribution::9b2f9ab6) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::9964905a"></span>归因 | {"adset_id__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的广告系列中广告组的唯一标识符<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::x5209dd66"></span>归因 | adset\_name | 广告组名称 | 链接 | 广告系列中的广告分组<ul><li>与 [af\_adset](#attribution::5209dd66) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::f348c026"></span>归因 | {"adset_name__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的广告系列中的广告分组<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info-advertising-id"></span>设备信息 | advertising\_id | Android 设备的广告 ID | SDK | <ul><li>用户可重置的设备 ID，又称 GAID。</li><li>对于 CTV，该字段为 CTV ID，例如 RIDA 或 VIDA。</li></ul> | 字符串 |
| <span id="attribution::929faa8"></span>归因 | advertising\_id\_type | 广告标识类型 | 链接 | <ul><li>用户可重置的设备唯一标识符类型。</li><li>指定 [advertising\_id\_value](#attribution::be9cb893) 字段中提供的广告 ID 类型。常见类型包括 IDFA（iOS）和 GAID（Android）。</li></ul> | 字符串 |
| <span id="attribution::be9cb893"></span>归因 | advertising\_id\_value | 广告标识值 | 链接 | 用户可重置的设备唯一标识符值。<ul><li>与 [advertising\_id](#device-info-advertising-id)、[idfa](#device-info::e0372922) 和 [oaid](#device-info::4afa15f) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution"></span>归因 | af\_ad | Ad（广告） | 链接 | 广告名称 | 字符串 |
| <span id="attribution::de448d77"></span>归因 | af\_ad\_id | 广告 ID | 链接 | 广告 ID | 字符串/整数 |
| <span id="attribution::59547559"></span>归因 | af\_ad\_type | 广告样式 | 链接 | <ul><li>如横幅、页脚</li></ul> | 字符串 |
| <span id="attribution::5209dd66"></span>归因 | af\_adset | Adset（广告组） | 链接 | 广告组名称，用于标识包含一个或多个广告的群组 | 字符串 |
| <span id="attribution::9b2f9ab6"></span>归因 | af\_adset\_id | Adset ID（广告组ID） | 链接 | 广告组 ID，用于标识包含一个或多个广告的群组 | 字符串 |
| <span id="skan::1e316e1d"></span>SKAN | af\_attribution\_flag | AF 归因标记 | AF | <ul><li>启用<Anchor target="_blank" href="/marketers/zh/docs/skan-modeled-data#null-conversion-values">单一可信数据源（SSOT）机制</Anchor>后：如果该字段的值为 true，则 AppsFlyer 和 SKAN 均将该次安装归因。如果该字段的值为 false，则 AppsFlyer 未将该次安装归因。如果 [skad\_conversion\_value](#skan::41d3b405) 为 null，则该标记的值为 true 或 false（取决于<Anchor target="_blank" href="/marketers/zh/docs/skan-modeled-data#null-conversion-values">建模</Anchor>结果）。</li></ul> | 布尔值 |
| <span id="attribution::acbd5bea"></span>归因 | af\_attribution\_lookback | 归因回溯窗口期 | 链接 | <ul><li>可将安装归因至特定广告的最长时间段。</li><li>UA: 对于点击归因，请在归因链接参数 af\_click\_lookback 中设置。</li><li>再营销：在应用设置中的<Anchor target="_blank" href="/marketers/zh/docs/set-up-re-attribution-window#再归因窗口期的设置">再营销点击回溯</Anchor>中设置。</li></ul> | 字符 |
| <span id="attribution::reqloopback"></span>归因 | requested\_lookback\_window |  | AF | 在互动 URL 中指定的未经解析的原始值。用于确定点击或曝光可归因于一次转化的时间窗口。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::75430560"></span>归因 | af\_c\_id | 广告系列 ID | 链接 | 广告系列 ID | 字符串 |
| <span id="iap::a1f84da0"></span>IAP | af\_cancelation\_date\_ms |  | AppsFlyer 购买验证 | 取消日期 |  |
| <span id="attribution::1d1e08b5"></span>归因 | af\_channel | 流量入口（Channel） | 链接 | 媒体渠道的流量入口。例如：Google 的流量入口 YouTube、Meta Ads 的流量入口 Instagram | 动态枚举型字符串 |
| <span id="attribution::8c179e3b"></span>归因 | af\_cost\_currency | 成本货币 | 链接 | <Anchor target="_blank" href="http://www.xe.com/symbols.php#section1">符合 ISO-4217 标准的三位字母货币代码（如 USD、EUR）</Anchor>。默认为 USD。 | 字符串 |
| <span id="attribution::8733a05b"></span>归因 | af\_cost\_model | Cost model（成本模式） | 链接 | 归因链接上报的成本模型。 CPC/CPI/CPM/其他。目前所有成本都按 CPI 计算，不考虑该值 | 字符串 |
| <span id="attribution::5647f309"></span>归因 | af\_cost\_value | 成本值 | 链接 | 成本币种金额。小数点后最多允许 4 位。例如：320.5095 | 字符串 |
| <span id="subscription"></span>订阅 | af\_cuids | CUIDs | AppsFlyer 购买验证 | <ul><li>在ARS场景中，该参数会包含一个带有所有CUID的数组。</li><li>无论设备ID是否一致，都会显示CUID的数组，因此，同一个 CUID 可能会对应多个设备 ID。</li></ul> |  |
| <span id="iapsubscription"></span>IAP 订阅 | af\_discount\_id | 折扣 ID | AppsFlyer 购买验证 | 首次购买时向用户展示的优惠 ID。仅在相关应用提供优惠码时，该ID字段才会得到填充。 |  |
| <span id="subscription::83d8905f"></span>订阅 | af\_discount\_type | 折扣类型 | AppsFlyer 购买验证 | 用户已兑换的折扣类型。可能出现的值为：<ul><li>iOS：<ul><li>introductory（试销）</li><li>subscription（订阅）</li></ul></li><li>Android：<ul><li>intro price（试销价）</li><li>one\_time\_code（一次性优惠码）</li><li>vanity\_code（定制优惠码）</li></ul></li></ul> |  |
| <span id="attribution::4c444ee7"></span>归因 | af\_engagement\_destination | 互动目标位置 | AF | 表示广告所链接目的地的类别，例如**网页**落地页、通过深度链接或应用商店访问的**移动**应用（via a deep link or an app store），或其他目的地类型，例如 **CTV**、**PC** 或**游戏主机**。 | 字符串 |
| <span id="iapsubscription::6b5c7f1f"></span>IAP 订阅 | af\_environment | Environment | AppsFlyer 购买验证 | 数据接收环境，可能出现的值为production（生产环境）和sandbox（沙盒环境）两种。 |  |
| <span id="subscription::9d10090e"></span>订阅 | af\_expires\_date\_ms | 订阅到期日 |  | 当前订阅周期的截止日期。 |  |
| <span id="attribution::9dd48973"></span>归因 | af\_keywords | 关键词 | 链接 | 用户在线搜索中使用的关键词。由广告平台上报。 | 字符串 |
| <span id="iapsubscription::ebbabfd3"></span>IAP 订阅 | af\_net\_revenue | Net revenue | True Revenue API | 综合考虑所有相关因素后计算得出的净收入。请参阅 [af\_net\_revenue\_factors](#iapsubscription::398dcab)。 |  |
| <span id="iapsubscription::d4d47a47"></span>IAP 订阅 | af\_net\_revenue\_country | 净收入国家/地区 | True Revenue API | 由两个字母组成的 ISO 国家/地区代码，用于表示适用税费的国家/地区。<ul><li>示例：GB</li></ul> |  |
| <span id="iapsubscription::398dcab"></span>IAP 订阅 | af\_net\_revenue\_factors | 净收入因素 | True Revenue API | 一个数组，表示构成已报告 [af\_net\_revenue](#iapsubscription::ebbabfd3) 金额的所有因素。<ul><li>示例值：[store\_commission](#iapsubscription::bd419a23)</li></ul> |  |
| <span id="iapsubscription::45acb981"></span>IAP 订阅 | af\_net\_revenue\_postal\_code | 净收入邮政编码 | True Revenue API | 由字母和/或数字组成的字符串，表示邮政编码<ul><li>示例：L4J8E3</li></ul> |  |
| <span id="iapsubscription::e1bc387a"></span>IAP 订阅 | af\_net\_revenue\_subdivision | 净收入细分区划代码 | True Revenue API | 部分国家/地区可能还有州或其他细分区划。按 ISO 3166-2 细分区划代码处理。<ul><li>同时包含国家代码和细分区划代码。</li><li>示例：US-CA</li></ul> |  |
| <span id="iapsubscription::9767b912"></span>IAP 订阅 | af\_net\_revenue\_tax\_exclusive | 净收入是否为未税金额 | True Revenue API | <ul><li>布尔型参数，仅有true或false两种值。</li><li>参数值为false时，表示总收入中包含税费。</li><li>参数值为 true 时，表示税费需在总收入基础上额外计算。例如，在美国或加拿大等地区，标价不含销售税。</li></ul> |  |
| <span id="iapsubscription::60f8530"></span>IAP 订阅 | af\_net\_revenue\_tax\_name | 净收入税费名称 | True Revenue API | 客户账单中使用的具体税费名称，用于说明税费类型。<ul><li>示例：Sales、VAT、GST</li></ul> |  |
| <span id="iapsubscription::e9ec3c4c"></span>IAP 订阅 | af\_net\_revenue\_tax\_rate | 净收入税率 | True Revenue API | 精确到小数点后4位的数字，代表应缴税率的百分点。<ul><li>示例：7.25</li></ul> |  |
| <span id="iapsubscription::ddec7a40"></span>IAP 订阅 | af\_offer\_id | 优惠 ID | AppsFlyer 购买验证 | 交易适用的优惠 ID（如适用），例如折扣优惠或促销优惠的 ID。 | 字符串 |
| <span id="iapsubscription::6a1d1d2a"></span>IAP 订阅 | af\_original\_transaction\_id | 原始交易 ID | AppsFlyer 购买验证 | <ul><li>初始交易ID。</li><li>仅适用于iOS</li></ul> |  |
| <span id="subscription::b4ee3dae"></span>订阅 | af\_period\_type | 订阅周期类型 | AppsFlyer 购买验证 | <ul><li>订阅或试用期类型。</li></ul>可能出现的值为：<ul><li>trial、intro、normal</li></ul> |  |
| Customer User ID 是否有效 | is\_customer\_user\_id\_valid |  | 选择应用 | 说明客户用户 ID（CUID）是否有效。 CUID 存在且不是占位值时，才视为有效。如果某个 CUID 在单个处理批次中出现在超过 100,000 个事件中，AppsFlyer 会将其视为占位值（例如「0」或「unknown」）。 | 布尔值 |
| <span id="iapsubscription::bb6f0cb2"></span>IAP 订阅 | af\_product\_id | 产品 ID | AppsFlyer 购买验证 | 相关订阅产品的ID |  |
| <span id="attribution::9067a60e"></span>归因 | af\_prt | 合作伙伴 | 链接 | 代理标识符。 SKAN 场景中可能不会填充该字段 | 字符串 |
| <span id="iapsubscription::a48bb9e9"></span>IAP 订阅 | af\_purchase\_date\_ms | 购买日期 | AppsFlyer 购买验证 | 报告中与产品ID应用内事件相关联的购买日期。 |  |
| <span id="iapsubscription::a56bb9e9"></span>IAP | af\_purchase\_option\_id | 购买选项 ID | AppsFlyer 购买验证 | 与该交易关联的购买选项 ID。 | 字符串 |
| <span id="iapsubscription::a49872e9"></span>IAP | af\_purchase\_option\_type | 购买选项类型 | AppsFlyer 购买验证 | 该交易的购买选项类型。可能的取值（Android）：buy、rent。 | 字符串 |
| <span id="iap"></span>IAP | af\_purchase\_state | 购买状态 | AppsFlyer 购买验证 | 可能出现的值为：<ul><li>Purchased（已购买）</li><li>已取消</li><li>Pending（未完成）</li></ul> |  |
| <span id="iapsubscription::4d962f68"></span>IAP 订阅 | af\_purchase\_token | 购买令牌 | AppsFlyer 购买验证 | <ul><li>相关交易的purchase token</li><li>仅适用于安卓</li></ul> |  |
| <span id="iapsubscription::b0119997"></span>IAP 订阅 | af\_reason | 使用原因 | AppsFlyer 购买验证 | 在取消订阅或用户流失相关的事件中，表示用户取消订阅或流失的原因。可能出现的值为：<ul><li>iOS：<ul><li>cancel\_intent</li><li>billing\_issue</li><li>declined\_price\_increase</li><li>product\_unavailable</li></ul></li><li>Android：<ul><li>我使用此服务的频率不够高</li><li>技术问题</li><li>成本相关原因</li><li>我找到了更好的应用</li><li>Other（其他）</li></ul></li><li>在恢复订阅事件中，表示用户恢复订阅的原因。可能的取值：Android：paused and resumed<br />disabled and enabled auto-renew</li><li>在退款相关的事件中，表示用户获得退款的原因。可能的取值：iOS：1：您的应用存在问题<br />0：其他原因</li></ul> |  |
| <span id="attribution::15cc3657"></span>归因 | af\_reengagement\_window | 再互动窗口期 | 链接 | 再营销：在此时间段内，事件会归因于再营销广告系列<ul><li>注意：该字段在再营销广告系列中不填充。</li></ul> | 字符串 |
| <span id="iapsubscription::d5fc1fe4"></span>IAP 订阅 | af\_refunded\_transaction\_ids | 退款交易 ID | AppsFlyer 购买验证 | <ul><li>由一个数组构成，其中包含所有退款的交易ID</li><li>仅适用于iOS</li></ul> |  |
| <span id="attribution::e9b53459"></span>归因 | af\_siteid | 网站 ID | 链接 | Publisher ID（子渠道ID） | 字符串 |
| <span id="iapsubscription::22a14b24"></span>IAP 订阅 | af\_store | 商店 | AppsFlyer 购买验证 | 指用户购买订阅产品时使用的应用商店 |  |
| <span id="attribution::eaeca85c"></span>归因 | af\_sub[n] (n=1-5) | Sub 参数 [n] | 链接 | 广告主在归因链接中配置的参数 | 字符串 |
| <span id="attribution::9fdff16d"></span>归因 | af\_sub\_siteid | Sub 站点 ID | 链接 | 次级子渠道 ID | 字符串 |
| <span id="subscription::6f140cd3"></span>订阅 | af\_subscription\_ownership\_type | 订阅所有权类型 | AppsFlyer 购买验证 | 若字段值为 FAMILY\_SHARED，表示该用户通过家庭共享获得访问权限。若字段值为PURCHASED，表示该次购买由套餐中的实际付费用户完成。 |  |
| <span id="iapsubscription::4571d5da"></span>IAP 订阅 | af\_transaction\_id | 交易 ID | AppsFlyer 购买验证 | <ul><li>相关交易的ID</li><li>仅适用于iOS</li></ul> |  |
| <span id="attribution::x9067a60e"></span>归因 | agency | 代理的区别 | 链接 | 代理标识符<ul><li>与 [af\_prt](#attribution::9067a60e) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::ba8e1da9"></span>归因 | {"agency__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的代理标识符<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::a9ae30bc"></span>设备信息 | amazon\_aid | Amazon Fire ID | SDK | Amazon 设备上可由用户重置的广告 ID。 | 字符串 |
| <span id="device-info::3a055021"></span>设备信息 | android\_id | Android ID | SDK | 不可重置的永久性设备 ID | 字符串 |
| <span id="attribution::fbb2666c"></span>归因 | app\_group\_id | 应用组 ID | AF | 与用于跨平台归因的 OneLink 模板关联的应用 | 字符串 |
| <span id="app"></span>选择应用 | app\_id | 应用ID | SDK | AppsFlyer 后台的应用唯一标识符。如：<ul><li>iOS 应用：id123456789</li><li>Android 应用：com.appsflyer.referrersender</li></ul> | 字符串 |
| <span id="app::38720e5d"></span>选择应用 | app\_name | 应用名称 | SDK | 应用在公开应用商店和 HQ1 中显示的官方名称。该值面向用户展示，可能不同于内部标识符或包标识符。用于显示和报告<ul><li>由广告主设置</li></ul> | 字符串 |
| <span id="attribution::b4bcbe76"></span>归因 | app\_store\_id | App Store ID | AF | 应用商店中显示的应用 ID | 字符串 |
| <span id="app::5a1697f1"></span>选择应用 | app\_type | App 类型 | App Clip | 可能出现的值为：<ul><li>app\_clip、full\_app</li></ul> | 字符串 |
| <span id="app::f992fbe9"></span>选择应用 | app\_version | App version（应用版本） | SDK | 客户应用的版本，由客户的 SDK 上报，或通过 AF S2S API 上报<ul><li>由广告主设置</li></ul> | 字符 |
| <span id="app::avc00001"></span>选择应用 | app\_version\_\_conversion | 转化时的应用版本 | SDK | 转化时客户应用的版本，由客户的 SDK 上报，或通过 AF S2S API 上报。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::98b3ecc7"></span>设备信息 | appsflyer\_id | AppsFlyer ID | SDK | <ul><li>应用安装到设备上时，SDK 生成的唯一 ID。该 ID 用于在 LTV 维度对应用内事件进行归因、获取转化数据，以及关联应用内事件。</li><li>卸载并重新安装应用后，SDK 会生成新的 ID。从 iCloud 备份恢复应用不计为安装。</li><li>在 CTV 场景中，该字段填入 custom\_device\_id（由广告主管理的设备 ID）。</li></ul> | 字符串 |
| <span id="device-info"></span>设备信息 | appsflyer\_id\_type | AppsFlyer ID 类型 | SDK | 用于标识 [appsflyer\_id\_value](#device-info::b482a05) 的来源，例如移动端 SDK 或网页端 SDK。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::b482a05"></span>设备信息 | appsflyer\_id\_value | AppsFlyer ID 值 | SDK | 用于表示单一上下文的平台级标识符，可以是移动应用激活，也可以是网页端应用打开。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::5aed5231"></span>设备信息 | referring\_appsflyer\_id\_type | 来源 AppsFlyer ID 类型 | SDK | <ul><li>关联的 referring\_appsflyer\_id\_value 字段的类型。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::63466612"></span>设备信息 | referring\_appsflyer\_id\_value | 来源 AppsFlyer ID 值 | SDK | <ul><li>从此前上下文传递的 AppsFlyer ID 值，用于支持跨平台衡量。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::dd85d811"></span>设备信息 | att | ATT | SDK | <ul><li>ATT, AKA att\_status 适用于 iOS 14+，其值由以下任一来源填充：由 <Anchor target="_blank" href="https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/">ATTrackingManager</Anchor> 返回、通过 S2S 发送，或由 AppsFlyer 确定。</li><li>ATT 的<Anchor target="_blank" href="/marketers/zh/docs/att-implications-ios-14-and-deprecation-of-lat">取值</Anchor>包括：not\_determined、restricted、denied、authorized、af\_unknown、af\_authorized、af\_unavailable。</li></ul> | 字符串 |
| <span id="attribution::46498f6f"></span>归因 | attributed\_touch\_time | 归因触点时间 | AF | <ul><li>获客：AF 记录到的广告互动时间。</li><li>再营销：我们归因的互动时间。</li></ul> | 日期时间 |
| <span id="attribution::65deebe6"></span>归因 | attributed\_touch\_type | 归因到的触点类型 | AF | 用于对广告交互行为进行分类。将广告互动匹配到某个激活后，AppsFlyer 会设置该字段的值。<ul><li>获客：可能出现的值包括 click、download、impression、pre-install</li><li>再营销：可能出现的值包括 click 和 impression</li></ul> | 枚举型 |
| <span id="protect360"></span>Protect360 | blocked\_reason | 屏蔽原因 | AF | Protect360：应用激活被屏蔽的原因。例如：install\_hijacking, bots | 字符串 |
| <span id="protect360::e47c57b1"></span>Protect360 | blocked\_reason\_rule | 屏蔽原因规则（已弃用） | AF | 已弃用 | 字符串 |
| <span id="protect360::ecb2f1e5"></span>Protect360 | blocked\_reason\_value | 屏蔽原因值 | AF | Protect360：有关屏蔽的其他信息。例如：Site ID、验证规则名称等 | 字符串 |
| <span id="protect360::e5842829"></span>Protect360 | blocked\_sub\_reason | 详细拦截原因 | AF | Protect360：安装被屏蔽的具体子原因。例如：原因：install\_hijacking。子原因可以是 referer hijack、CTIT\_anomalies、validation\_rules | 字符串 |
| <span id="app::d66d86c7"></span>选择应用 | bundle\_id | Bundle ID | SDK | <Anchor target="_blank" href="https://developer.apple.com/documentation/appstoreconnectapi/bundle_ids">iOS：用于标识 iOS 中单个应用或一组应用的 ID（请参阅 Apple 开发者文档中的 Bundle ID）</Anchor><ul><li>Android：应用 ID</li><li>注意：此字段与 AppsFlyer PBA 无关。</li></ul> | 字符串 |
| <span id="attribution::274e74d5"></span>归因 | 各广告系列带来的激活 | 广告活动 | 链接 | 广告系列名称 | 字符串 |
| <span id="attribution::x75430560"></span>归因 | campaign\_id | 广告系列 id | 链接 | 特定广告系列的唯一标识符<ul><li>与 [af\_c\_id](#attribution::75430560) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::f8b1a2e"></span>归因 | {"campaign_id__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的特定广告系列的唯一标识符<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::x274e74d5"></span>归因 | campaign\_name | 广告系列名称 | 链接 | 分配给广告系列的描述性标签<ul><li>与 [campaign](#attribution::274e74d5) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::64d77c36"></span>归因 | {"campaign_name__assist_[n]"} (n=1-3) |  | AF | 分配给来自第 n 次助攻归因的广告系列的描述性标签<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::1ce994b8"></span>归因 | campaign\_type | 广告系列类型 | AF | 指流量来源，可能出现的值为：<ul><li>AppsFlyer 对广告系列意图的分类</li><li>UA（拉新）</li><li>自然流量相关数据</li><li>Retargeting（再营销）</li><li>Unknown (1)</li></ul>（1）未归因到任何媒体渠道的应用内事件/应用打开。或为了遵守隐私政策或 GDPR 的要求，该数据已被删除。 | 字符串 |
| <span id="attribution::d8d5132b"></span>归因 | campaign\_type | 广告系列类型 |  | 说明该广告系列属于用户获取、再营销还是其他类型。 | 字符串 |
| <span id="attribution::76ae00fe"></span>归因 | campaign\_type\_\_assist\_3 |  | AF | AppsFlyer 对第三个助攻归因对应的广告系列意图分类<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::5ba059c9"></span>设备信息 | carrier | Carrier（网络运营商） | SDK | Android 使用 <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getSimCarrierIdName()">getSimCarrierIdName()</Anchor> 提供的运营商名称。另请参见 <Anchor target="_blank" href="https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/assets/carrier_list.textpb">运营商映射</Anchor>。 | 字符串 |
| <span id="attribution::x1d1e08b5"></span>归因 | channel | 流量入口（Channel） | 链接 | 媒体渠道的流量入口<ul><li>与[af\_channel](#attribution::1d1e08b5)相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::760ee8ed"></span>归因 | {"channel__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的媒体渠道<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-location"></span>设备位置 | 城市 | City | AF | 设备所在城市。该值通常为城市名称，但也可能是行政区等更精确的位置信息。 | 字符串 |
| <span id="device-location::ctc00001"></span>设备位置 | city\_\_conversion | 转化时所在城市 | AF | 转化时设备所在的城市。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::cit00001"></span>归因 | click\_id\_type | 点击ID类型 | 链接 | 广告平台点击ID类型。点击 ID 是附加到广告点击 URL 中的唯一字母数字标识符，可通过追踪具体由哪个广告、广告系列或关键词产生点击，来实现准确归因。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::civ00001"></span>归因 | click\_id\_value | 点击ID值 | 链接 | 落地页 URL 中的实际点击 ID 值，用于发送信号，并通过合作伙伴 API 解析完整的广告系列层级。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-location::11aea02f"></span>设备位置 | 大陆 | 洲 | AF | 洲名的双字母缩写<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::f1c497c7"></span>归因 | contributor[n]\_af\_prt(n=1-3) | 贡献者 [n] 的合作伙伴 | AF | 代理或 PMD - 通常转换为小写英文 | 字符串 |
| <span id="attribution::860c6c0d"></span>归因 | contributor[n]\_广告活动(n=1-3) | 助攻方 [n] 的广告系列 | AF | 形成助攻的广告系列 | 字符串 |
| <span id="attribution::860c6c0d-2"></span>归因 | contributor[n]\_互动/交互\_type (n=1-3) | 助攻方 [n] 的互动类型 | AF | 可能出现的值为：<ul><li>preload, 点击\_to\_下载, 点击\_to\_应用, 互动\_click, 互动\_view, view, listening, 点击\_unspecified, 曝光\_unspecified</li></ul> | 枚举型 |
| <span id="attribution::daff87fa"></span>归因 | contributor[n]\_match\_type(n=1-3) | 助攻方 [n] 的匹配类型 | AF | 与 match type 字段中可能出现的值一致。 | 字符串 |
| <span id="attribution::78fcf7ca"></span>归因 | contributor[n]\_media\_source(n=1-3) | 助攻方 [n] 的媒体渠道 | AF | 形成助攻的媒体渠道 | 字符串 |
| <span id="attribution::d7d270cf"></span>归因 | contributor[n]\_触点\_time(n=1-3) | 助攻方 [n] 的触点时间 | AF | 助攻广告触达用户的时间 | 日期时间 |
| <span id="attribution::43d06f64"></span>归因 | contributor[n]\_触点\_type(n=1-3) | 助攻方 [n] 的触点类型 | AF | 可能出现的值为：<ul><li>点击, 曝光</li></ul> | 枚举型 |
| <span id="attribution::afacec40"></span>归因 | contributor\_[n]\_互动/交互\_type | 助攻方 [n] 的互动类型 | AF | 助攻方的互动类型 | 枚举型 |
| <span id="attribution::942d31ab"></span>归因 | conversion\_name | 转化名称 | AF | 由于用户活动而在 AppsFlyer 系统中创建的转化名称。该字段与 [conversion\_type](#attribution::40c20c30) 相关。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::40c20c30"></span>归因 | conversion\_type | Conversion type （转化类型） | AF | 转化类型：<ul><li>因用户行为而记录在 AppsFlyer 系统中的转化类型，与 [conversion\_name](#attribution::942d31ab) 相关。</li><li>Install（激活）</li><li>重新安装（1）</li><li>用户唤醒</li><li>未知（2）</li></ul>（1）如果 [conversion\_type](#attribution::40c20c30)=reinstall 且 [campaign\_type](#attribution::d8d5132b)=retargeting，则等同于 [retargeting\_conversion\_type](#attribution::eecda2a2)=re-attribution<br /><br />（2）未归因于任何媒体渠道的应用内事件/应用打开。 | 字符串 |
| <span id="attribution::x8c179e3b"></span>归因 | cost\_currency | 成本货币 | 链接 | 成本币种，参见 [cost\_value](#attribution::x5647f309)<ul><li>与 [af\_cost\_currency](#attribution::8c179e3b) 相同</li></ul> | 字符串 |
| <span id="attribution::x8733a05b"></span>归因 | cost\_model | Cost model（成本模式） | 链接 | 广告的定价模式（例如 CPC、CPM）<ul><li>与 [af\_cost\_model](#attribution::8733a05b) 相同</li></ul> | 字符串 |
| <span id="attribution::x5647f309"></span>归因 | cost\_value | 成本值 | 链接 | 与广告系列相关的成本，参见 [cost\_model](#attribution::x8733a05b) 和 [cost\_currency](#attribution::x8c179e3b)<ul><li>与 [af\_cost\_value](#attribution::5647f309) 相同</li></ul> | MONEY |
| <span id="device-location::4a3ca194"></span>设备位置 | country\_code | 国家/地区代码 | AF | <ul><li>使用 <Anchor target="_blank" href="https://www.iso.org/iso-3166-country-codes.html">ISO 3166 (alpha-2)</Anchor> 标准的国家/地区代码。例如：US、CN。</li><li>实际使用的英国代码是 UK，而不是 GB。</li></ul> | 枚举型 |
| <span id="device-location::ccc00001"></span>设备位置 | country\_code\_\_conversion | 转化时的国家/地区代码 | AF | 转化时使用 ISO 3166 (alpha-2) 标准的国家/地区代码。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="monetary"></span>货币相关 | currency\_customer | 客户币种 | 不适用 | 客户偏好的币种，参见 [revenue\_value\_customer](#monetary::1248941c)。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="monetary::rco00001"></span>货币相关 | revenue\_currency\_original | 收入币种（原始） | SDK | 事件中报告的原始收入所使用的币种。请参阅 [revenue\_value\_original](#monetary::rvo00001)。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::36c62977"></span>归因 | custom\_data | 自定义数据 | SDK | 由广告主在 SDK 中设置的数据或通过 S2S 设置的数据，通常用于与第三方对接、受众共享等。请参阅 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">Android</Anchor> 和 <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-sdk-reference-appsflyerlib#setadditionaldata">iOS</Anchor><br /><br />**注意：** 无论事件通过 SDK 还是 S2S 发送，非 ASCII 的 `custom_data` 值（例如韩文、中文、希伯来文、带重音符号的字符和表情符号）都会以 Unicode 转义序列（`\uXXXX`）存储和传输，而不是以原始字符存储和传输。这是符合标准的有效 JSON 转义方式，因此不会丢失数据。将该字段作为 JSON 解析，即可还原原始值。 | 字符串 \| 对象 |
| <span id="attribution::dc3d05d"></span>归因 | custom\_dimension | 自定义维度 | SDK | AppsFlyer 留作日后使用 | 字符串 |
| <span id="device-info::40b02bb7"></span>设备信息 | customer\_user\_id | 客户用户 ID | SDK | 客户用户 ID（CUID）是唯一的用户标识符。该标识符通常由应用所有者在用户注册时生成并设置。 CUID 使应用所有者能够跨不同设备追踪用户路径。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 \| 整数 |
| <span id="device-info::8be2aaee"></span>设备信息 | customer\_user\_id | 客户用户 ID | SDK | 由应用所有者设置的唯一应用用户 ID。 | 字符串 \| 整数 |
| <span id="device-info::ed856308"></span>设备信息 | deeplink\_url | 深度链接 URL | SDK | 用户通过深度链接进入的应用内活动的路径。此字段用于深度链接和延迟深度链接。  <br />此字段包含归因链接中的 af\_dp 值 | 字符串 |
| <span id="protect360::8cb25250"></span>Protect360 | detection\_date | 检测日期 | AF | 检测到归因后作弊的日期。 | 字符串 |
| <span id="protect360::detstate"></span>Protect360 | protect\_detection\_state | Protect 检测状态 | AF | <ul><li>表示 Protect360 为事件（例如：互动、转化或终端用户事件）分配的作弊检测结果。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::1fd8f0c4"></span>设备信息 | device\_category | 设备类别 | 上报的 user\_agent | <ul><li>设备类别（例如 MOBILE\_PHONE、TV）</li><li>使用的设备类型：tablet、mobile\_phone、desktop、tv、set\_top\_box、games\_console、media\_player、unknown\_device\_category。每当 AppsFlyer 无法检测设备的 user agent 时，就会生成值 unknown\_device\_category。出现这个值时，说明 AppsFlyer 已尝试识别该设备的特征，但无法将其归入任何已知的设备类别。</li></ul> | 字符串 |
| <span id="device-info::dfd9504e"></span>设备信息 | device\_download\_time | 设备下载时间 | SDK | 应用下载完成时间使用设备的 <Anchor target="_blank" href="https://developer.android.com/reference/android/content/pm/PackageInfo#firstInstallTime">Android</Anchor>/<Anchor target="_blank" href="https://developer.apple.com/documentation/foundation/nsfilecreationdate?language=occ">iOS</Anchor> 时钟，并转换为 UTC。该值始终以 UTC 时间显示。  <br />格式：yyyy-mm-dd hh:mm:ss.sss | 日期时间 |
| <span id="device-info::4a5568db"></span>设备信息 | device\_id\_type | 设备 ID 类型 | SDK | 对于 CTV，此字段填充为 CTV 平台 ID 类型。例如，Roku 的 RIDA。 | 枚举型 |
| <span id="device-info::716c46bf"></span>设备信息 | device\_model | 设备型号 | SDK | 设备的商业型号名称。例如：xiaomi::Redmi 或 iPhone7 | 字符串 |
| <span id="device-info::2be6278"></span>设备信息 | device\_type | 设备类型 | SDK | 设备的商业型号名称。<ul><li>【自 2022 年 2 月起，此字段不再填充】</li><li>请改用同样会填充类似内容的 Device model。</li><li>如：<ul><li>设备型号：xiaomi::Redmi Note 8</li><li>设备类型：xiaomi-Redmi Note 8</li><li>设备型号：iPhone7</li><li>设备类型：iPhone 7</li></ul></li></ul> | 字符串 |
| <span id="skan::d5ea0b47"></span>SKAN | did\_win |  | iOS | 用于区分对该安装有贡献或获得该安装归因的广告系列 <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">contributing or attributed</Anchor>。<ul><li>如果字段值为 true，则此次安装归因于该广告活动。</li><li>如果字段值为 false，则表示该广告系列对此次安装有贡献，但不会出现在任何 SKAN 数据面板或报告中。</li><li>如果该字段值为 null，则 iOS 未填充该字段，原因是由于 <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">旧版 iOS 或 SKAdNetwork 版本</Anchor>。</li></ul> | 布尔值 |
| <span id="device-location::e6a26925"></span>设备位置 | dma | DMA | AF | Designated Market Area 或 geographic areas。由<Anchor target="_blank" href="https://www.nielsen.com/us/en/solutions/nielsen-global-connect/">Nielsen 企业</Anchor>界定。<Anchor target="_blank" href="/marketers/zh/docs/determine-user-location">判断用户位置</Anchor>。 | 字符串 |
| <span id="device-location::dmac0001"></span>设备位置 | dma\_\_conversion | 转化时的 DMA | AF | 转化时所在的指定市场区域。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="lifetime-value-events"></span>用户生命周期价值事件 | end\_user\_event\_type | 终端用户事件类型 | 不适用 | 标识终端用户事件的类型。当前的值包括：代表用户操作触发的应用内事件的「IN\_APP」、代表应用启动的应用打开事件的「SESSION」，以及代表应用卸载事件的「UNINSTALL」。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 枚举型 |
| <span id="attribution::8aab1f4d"></span>归因 | engagement\_destination | 互动目标位置 | AF | 广告所链接目标位置的 platform\_group，例如网页落地页（WEBSITE）或通过深度链接或应用商店访问的移动应用（MOBILE）。如果目标位置未知或未指定，该字段可能为空。 |  |
| <span id="attribution::engcat"></span>归因 | engagement\_category | 互动类别 | AF | 描述用户与广告互动方式的高层级分组。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::isintegrated"></span>归因 | is\_integrated | 是否已对接 | AF | 媒体渠道是否已对接？<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 布尔值 |
| <span id="attribution::8cea583a"></span>归因 | engagement\_subtype | 互动子类型 | AF | 用户与广告互动的具体方式，颗粒度比 [engagement\_type](#event) 更细<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::f7713604"></span>归因 | {"engagement_subtype__assist_[n]"} (n=1-3) |  | AF | 用户与广告互动的具体方式，颗粒度比 [engagement\_type](#event) 更细<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="event"></span>归因 | engagement\_type | 互动类型 | AF | <ul><li>用户与广告互动的具体方式，比 engagement\_category 的颗粒度更细。</li></ul>可能出现的值为：<ul><li>preload, 点击\_to\_下载, 点击\_to\_应用, 互动\_click, 互动\_view, view, listening, 点击\_unspecified, 曝光\_unspecified</li></ul> | 字符串 |
| <span id="attribution::18bbe871"></span>归因 | {"engagement_type__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因中用户与广告互动的具体方式，颗粒度比 engagement\_category 更细。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="event::13df6252"></span>事件 | event\_name | Event name （事件名称） | AF/SDK | <ul><li>由应用发送的归因事件类型或应用内事件名称。归因事件类型示例：install、re-engagement 等。</li><li>在 Data Locker 的再营销报告中，事件名称按如下方式设置：retargeting 表示 re-engagement，install 表示 re-attribution。在 SKAN 报告中，应用内事件名称与 AppsFlyer 中配置的名称一致。</li><li>在 SKAN SRN 报告中，这是在 Meta Ads 中配置的应用内事件名称。</li></ul> | 字符串 |
| <span id="event::2f7f426"></span>事件 | event\_revenue | 事件收入 | SDK | <ul><li>以事件收入货币为单位的收入金额。</li><li>超出 $-1,000,000 至 $+1,000,000（或等值金额）范围的金额会显示在原始数据报告中，但不会显示在汇总报告中。</li></ul> | 字符串 |
| <span id="skan::eb2c0d57"></span>SKAN | event\_revenue | 事件收入 | AF | 公式：[指定事件的金额总和（USD）]/[指定日期发生的事件数量] | 浮点数 |
| <span id="event::78cfad98"></span>事件 | event\_revenue\_currency | 事件收入货币 | SDK | 上报给 SDK 的事件收入货币代码。 | 字符串 |
| <span id="event::f6999087"></span>事件 | event\_revenue\_usd* | 以美元为单位的事件收入 | AF | <ul><li>收入金额。货币单位取决于所使用的报告工具。</li><li>Preferred 或 selected 指在应用设置中为该应用设置的货币。</li><li>Data Locker：始终为 USD</li><li>导出页面：所选货币</li><li>Pull API：可选择 USD，或使用 &currency=preferred 选择已选货币。</li><li>Push API：始终同时包含 USD 和所选币种这两个字段</li></ul> | 字符串 \| 小数 |
| <span id="event::6b26cc93"></span>事件 | event\_revenue\_xxx | 事件收入（所选币种） |  | <ul><li>收入金额。货币单位取决于所使用的报告工具。</li><li>Preferred 或 selected 指在应用设置中为该应用设置的货币。</li><li>Data Locker：始终为 USD</li><li>导出页面：所选货币</li><li>Pull API：可选择 USD，或使用 &currency=preferred 选择已选货币。</li><li>Push API：始终同时包含 USD 和所选币种这两个字段</li></ul> | 字符串 |
| <span id="attribution::eb80c5ea"></span>归因 | event\_source | 事件来源 | AF | 可能的值取决于互动类型：<ul><li>**点击**：<ul><li>`s2s`（链接中包含 redirect=false 时）</li><li>其他情况下为 `sdk`</li></ul></li><li>**曝光**：<ul><li>存在 `af_ua` 或 `af_ip` 时为 `s2s`，</li><li>其他情况下为 `unknown`</li></ul></li><li>**跨平台曝光**：<ul><li>无值</li></ul></li></ul> | 枚举型 |
| <span id="event-2"></span>事件 | event\_time | 事件时间 | 回传 | 事件时间向下取整到最近整点 | 日期时间 |
| <span id="event::b3d24688"></span>事件 | event\_time | 事件时间 | SDK | <ul><li>事件发生时间</li><li>事件发生时间</li></ul> | 日期时间 |
| <span id="event::isfirstevent"></span>事件 | is\_first\_event |  | AF | <ul><li>表示用户在转化后首次执行了相关应用内事件。将该字段作为指标随时间汇总，可用于衡量执行特定应用内事件的独立用户数量。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 布尔值 |
| <span id="event::isattributed"></span>事件 | is\_attributed |  | AF | <ul><li>表示终端用户事件是否关联到归因记录。当事件关联到归因记录（自然或非自然）时为 True。没有可用归因记录时为 False（例如因 GDPR 被删除、已过期或因其他原因不可用）；这些事件被视为自然事件。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 布尔值 |
| <span id="event::devevttime"></span>事件 | device\_event\_time | 设备事件时间 | AF | 设备端事件时间戳（`af_timestamp`），记录事件生成并添加到 SDK 缓存的时间。 AppsFlyer SDK 以自 Unix 纪元以来的毫秒数形式发送该时间。在 Android 上，使用 `System.currentTimeMillis()` 生成该时间；在 iOS 上，使用等效的系统 API 生成。该值会在服务端进行标准化，并存储为 GMT 时间戳。注意：这是客户端时间，并不完全可信，因为设备时钟可能不准确或被人为更改。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | Timestamp |
| <span id="event::origevttime"></span>事件 | original\_event\_time | 原始事件时间 | AF | 应用截断逻辑前的原始事件发生时间。适用于超晚事件<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | Timestamp |
| <span id="event::556034db"></span>事件 | {"event_time__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的事件发生时间<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 时间戳 |
| <span id="event::55b76d8f"></span>事件 | event\_time\_\_attribution |  | AF | 归因（互动）事件发生的时间<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 时间戳 |
| <span id="time"></span>时间 | event\_time\_\_conversion |  | 不适用 | 事件时间戳（转化、归因、应用打开或应用内事件）。*注意*：[event\_time\_\_conversion](#time) 是上下文别名。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 日期时间 |
| <span id="event::94d6064c"></span>事件 | event\_type | 事件类型 | AF/SDK | 归因事件类型。归因事件类型示例：install、re-engagement 等。 | 字符串 |
| <span id="pba-event"></span>PBA事件 | event\_url | 事件 URL | Web SDK | 事件发生所在网页的 URL（等同于网站访问中的原始 URL） | 字符串 |
| <span id="skan::ed9e6b7a"></span>SKAN | event\_uuid |  | AF | 具有唯一性的随机标识符，便于渠道识别重复的回传 | 字符串 |
| <span id="event::819be544"></span>事件 | event\_value | 事件值 | SDK | 通常由 AppsFlyer SDK 发送的事件内容。以 JSON 形式存储；如果值无法解析为 JSON，则使用 {"__unparseable__"} 键进行包装。如果值超过 3000 个字符，则会被截断为 3000 个字符，并在 JSON 中添加 {"is_truncated"} = true | 字符串 |
| <span id="event::evtorder"></span>事件 | event\_order | 事件顺序 | AF | 事件生成时设备上记录的事件顺序计数器，采用 AppsFlyer SDK 使用的格式。 SDK 名称：iaecounter。这是一个持续递增的计数器，会随每个应用内事件递增，并在应用重新安装时重置。该值由 sdk 以字符串形式发送。重要提示：该字段在设备端生成，可能会被作弊者篡改。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 长 |
| <span id="skan::b328108"></span>SKAN | event\_value | 事件值 | S2S | <ul><li>默认值：null</li><li>包含一个字符串。该字符串由使用自定义解码方式或通过 <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">S2S</Anchor> 发送事件的应用设置。</li><li>该数据供广告主在其内部系统中使用。 AppsFlyer 不使用该数据。</li></ul> | 字符串（JSON） |
| <span id="skan::15ab0ab2"></span>SKAN | fidelity\_type | 保真度类型 |  | <ul><li><Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">区分影响归因的广告展示</Anchor>方式。使用 0 和 1 表示，具体如下：<ul><li>浏览型广告（View-though Ads）：0</li><li>渲染型广告（StoreKit-rendered Ads）：1</li><li>如果 SKAN 版本低于 2.2，请忽略该字段值</li></ul></li></ul> | 整数 |
| <span id="protect360::e2ef1cd4"></span>Protect360 | fraud\_reason | 作弊原因 | AF | Protect360：参见 blocked reason。 | 字符串 |
| <span id="protect360::f3bc9fc2"></span>Protect360 | fraud\_sub\_reason | 作弊子原因 | AF | Protect360：参见屏蔽子原因。 | 字符串 |
| <span id="device-info::e7bb2cb9"></span>设备信息 | gdpr\_applies | 是否适用 GDPR | SDK | 用于标识用户是否属于 DMA 监管范围（true）或不属于（false） | 布尔值 |
| <span id="attribution::169162d3"></span>归因 | gp\_broadcast\_referrer | Google Play 广播 referrer | Google Play 商店 | Google Play 广播 referrer | 字符串 |
| <span id="attribution::2ad3d84b"></span>归因 | gp\_click\_time | Google Play 点击时间 | Google Play 字段 | 点击广告后，Google Play 中应用页面加载的时间。<ul><li>时间来源：Google API</li><li>4.8.5 及以上版本的 Android SDK 支持该字段</li><li>示例：比较 [install\_time](#attribution::15b5bb86) 和 [gp\_click\_time](#attribution::2ad3d84b)。从而考察用户从下载应用到首次打开应用之间的时间跨度。</li></ul> | Timestamp |
| <span id="attribution::d8bdd9fe"></span>归因 | gp\_install\_begin | Google Play 安装开始时间 | Google Play 商店 | 应用安装开始的时间<ul><li>时间来源：Google API</li><li>Android SDK V4.8.5 及以上版本可用</li></ul> | Timestamp |
| <span id="attribution::67a30c47"></span>归因 | gp\_referrer | Google Play referrer | Google Play 商店 | 安装包的 referrer 链接。<ul><li>Android SDK V4.8.5 及以上版本可用</li></ul> | 字符串 |
| <span id="attribution::fe9e4cb0"></span>归因 | hardware\_id\_type | 硬件ID类型 |  | 用户不可重置的设备唯一标识符类型。 | 字符串 |
| <span id="attribution::6bcef26e"></span>归因 | hardware\_id\_value | 硬件ID值 |  | 用户无法重置的设备层级唯一标识符（例如 Android ID、IMEI）。该值与 [hardware\_id\_type](#attribution::fe9e4cb0) 字段指定的类型相对应。<ul><li>与 android\_id 和 imei 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::2191a08e"></span>归因 | http\_referrer | HTTP Referrer | AF | 客户网站的前序网页 URL，即在访问客户网站前立即链接到客户网站的网页。当访问 URL 中没有特定归因参数（PID、UTM 或点击 ID）时，该字段用作归因兜底依据。 | 字符串 |
| <span id="device-info::e0372922"></span>设备信息 | idfa | IDFA | SDK | iOS 设备上可由用户重置的广告 ID。若 IDFA 不可用，该字段通常会填充为 Zeros。 | 字符 |
| <span id="device-info::8471310d"></span>设备信息 | idfv | IDFV | SDK | iOS 提供的应用开发者标识符 | 字符 |
| <span id="device-info::d4bf0a30"></span>设备信息 | imei | IMEI | SDK | 不可重置的永久性设备 ID | 字符 |
| <span id="ad-revenue::5406d519"></span>广告变现收入 | 展示 | 曝光量 | 广告收入 API | 用户看到广告的次数 | 字符串 |
| <span id="attribution::instappdl"></span>归因 | install\_app\_store | 安装应用商店 | AF | 应用的安装来源应用商店（例如 Google Play、Samsung Galaxy Store、Xiaomi Marketplace、Huawei AppGallery）。该字段仅适用于 Android，由应用开发者填充。有关详情，请参阅我们的知识库——<Anchor target="_blank" href="/marketers/zh/docs/set-up-multi-store-android-attribution#single-dashboard-apk-preparation">设置多商店 Android 归因</Anchor><ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="skan::913c6896"></span>SKAN | install\_date | 安装日期 | iOS | 由 AppsFlyer 根据回传接收时间估算得出。 | 时间字符串 |
| <span id="attribution::15b5bb86"></span>归因 | install\_time | 激活时间 | 回传 | <ul><li>获客：安装后首次打开应用的时间。</li><li>再营销：再互动/再归因后首次打开应用的时间</li></ul> | 日期时间 |
| <span id="skan::84c4214f"></span>SKAN | install\_type | 安装类型 | iOS | 新增激活 | 字符串 |
| <span id="skan::576274f5"></span>SKAN | interval | 间隔 | AF | 活动窗口间隔时长。 | 整数 |
| <span id="device-location::f8003308"></span>设备位置 | ip | IP | AF | <Anchor target="_blank" href="/marketers/zh/docs/determine-user-location">IP 地址</Anchor>为 IPV4 或 IPV6 地址。 AppsFlyer会根据 IP 地址判断用户位置。如有需要，广告主可以在报告和回传中<Anchor target="_blank" href="/marketers/zh/docs/apply-ip-masking-to-user-data">掩盖 IP 地址</Anchor>。 | 字符串 |
| <span id="attribution::869dd814"></span>归因 | ip\_address\_type | IP 地址类型 |  | 指定 [ip\_address\_value](#device-location::xf8003308) 字段中 IP 地址的格式（例如 IPv4、IPv6）。<ul><li>启用 IP 掩盖后，类型将为「MD5\_HASH」。对于中国 PIPL 解决方案，类型将为「SHA256\_PIPL\_HASH」。</li></ul> | 字符串 |
| <span id="device-location::xf8003308"></span>归因 | ip\_address\_value | IP 地址价值 | AF | 设备的 IPv4 或 IPv6 地址值。可以是 MD5 或 SHA256 哈希值。<ul><li>与 ip 字段相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::e79f7a7b"></span>设备信息 | is\_lat | 限制广告追踪 | SDK | 限制广告追踪（LAT）：<ul><li>iOS：从 iOS 14 开始，Apple 已弃用 LAT。请使用 ATT 判断用户隐私状态。在这种情况下，请忽略 [is\_lat](#device-info::e79f7a7b)。<br />在 iOS 14 之前的版本中，如果该字段值为 true，则 IDFA 不可用，且其值设为 0。</li><li><Anchor target="_blank" href="https://developers.google.com/android/reference/com/google/android/gms/ads/identifier/AdvertisingIdClient.Info#public-constructor-summary">Android</Anchor>：如果该字段值为 true，则表示用户已选择退出基于兴趣的广告。这种情况下，SDK 不会收集 GAID 信息，而是显示为零。</li></ul> | 布尔式枚举 |
| <span id="protect360::d8a27dfc"></span>Protect360 | is\_organic | 是否自然 | AF | 表示应用内事件是否与自然安装有关。 | 字符串 |
| <span id="attribution::8aef34c8"></span>归因 | is\_primary\_attribution | 是否主归因 | AF | 获客：True  <br />  <br />再营销：在再互动窗口期内，我们会同时归因给原始媒体渠道（再互动前）和再互动媒体渠道。如果事件发生在再互动窗口期内，初始媒体渠道字段会显示为FALSE（即不是主要渠道），而再互动渠道则为TRUE。<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">了解更多</Anchor> | 枚举值 \| 布尔值 |
| <span id="event::isa00001"></span>事件 | is\_attributed | 是否已归因 | AF | <ul><li>表示终端用户事件是否关联到归因记录。关联到归因记录（自然或非自然）时为 True。没有可用的归因记录（例如记录因 GDPR 被删除、已过期或因其他原因不可用）时，值为 False；这些事件被视为自然事件。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 布尔值 |
| <span id="event::ife00001"></span>事件 | is\_first\_event | 是否首次事件 | AF | <ul><li>表示用户在转化后首次执行了相关应用内事件。将此字段的值汇总为指标，可以衡量执行了特定应用内事件的去重用户数。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 布尔值 |
| <span id="event::3177f2dd"></span>IAP 订阅 | is\_receipt\_validated | 收据是否已验证 | AppsFlyer 购买验证 | `TRUE`，当 <Anchor target="_blank" href="/marketers/zh/docs/purchase-and-subscription-validation-overview">AppsFlyer 验证应用内购买或订阅</Anchor> 时。未经 AppsFlyer 验证时，此字段为空。此字段仅由 AppsFlyer 设置；应用通过 `af_validated` 事件参数发送的值不会填充此字段。 | 枚举值 \| 布尔值 |
| <span id="attribution::e433456e"></span>归因 | is\_retargeting | 是否再营销 | 链接 | <ul><li><Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports#拦截原因blocked-reason">获客：False</Anchor></li><li><Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports#拦截原因blocked-reason">再营销</Anchor>：对于再营销转化和事件，该值为 True</li></ul> | 枚举值 \| 布尔值 |
| <span id="protect360::1e7f166b"></span>Protect360 | is\_tagged |  | 亚太区客户成功部副总裁 | 表示检测结果是否已标记。 | 字符串 |
| <span id="attribution::1fb276b0"></span>归因 | keyword\_id | Keyword ID （关键词ID） | 链接 | 广告平台返回的关键词 ID。这是 af\_keyword 的 ID。 | 字符串 |
| <span id="attribution::dc04765b"></span>归因 | keyword\_match\_type | 关键词匹配类型 | AF | <ul><li>仅 Google AdWords 提供此字段。</li><li>从 2021 年 2 月 15 日开始，该字段不再显示与 Apple Search Ads 相关的值。</li></ul> | 字符串 |
| <span id="attribution::x9dd48973"></span>归因 | keywords | 关键词 | 链接 | 用户在线搜索时使用的字词<ul><li>与 [af\_keywords](#attribution::9dd48973) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::80f36786"></span>归因 | keywords\_id |  | 链接 | 广告平台返回的 ID，用作关键词的标识符。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::5d72ff40"></span>设备信息 | language | Language | SDK | 由设备上报并由设备操作系统设置的语言（语言环境）（IETF BCP 47 语言标签）。通常采用 ll-DD 格式。其中，ll 表示语言，DD 表示方言。例如，en-ZA 表示南非使用的英语。 | 字符串 |
| <span id="attribution::cecc12c5"></span>归因 | match\_type | 匹配类型 | AF | <Anchor target="_blank" href="/marketers/zh/docs/appsflyer-attribution-model#归因方法">归因方法类型</Anchor>。可能的值包括：<ul><li>SRN</li><li>id\_matching</li><li>probabilistic</li><li>deeplink</li><li>preinstall</li><li>[gp\_referrer](#attribution::67a30c47)（Google Play referrer 字符串）</li><li>fb\_referrer, ig\_referrer（Meta install referrer）</li><li><Anchor target="_blank" href="/marketers/zh/docs/set-up-multi-store-android-attribution#referrer-implementation%E2%80%94thirdparty-android-app-stores">第三方 Android 应用商店安装来源引荐参数</Anchor></li></ul> | 字符串 |
| <span id="skan::ae39e2c4"></span>SKAN | max\_event\_counter | 最大事件计数 | AF | 使用以下公式计算用户执行指定应用内事件的次数：[向上取整（[min\_event\_counter](#skan::f2af60ce) + [max\_event\_counter](#skan::ae39e2c4)）/ 2]。注意事项！必须向上取整到最接近的整数。  <br />示例：  <br />A。如果 min = 0，max = 1，则平均值为 0.5；向上取整后的结果为 1。  <br />B：如果 min = 5，max = 10，则平均值为 7.5；向上取整后的结果为 8。 | 整数 |
| <span id="skan::11f44c7e"></span>SKAN | max\_revenue | 最大收入 | AF | 收入数据始终记录在 [skad\_revenue](#skan::d831aefd) 字段中。如果使用 SKAN 4 或自定义模式，与该事件关联、用于计算 [skad\_revenue](#skan::d831aefd) 的存储桶范围由 [min\_revenue](#skan::224372e8) 和 [max\_revenue](#skan::11f44c7e) 指定。 | 实数 |
| <span id="skan::61d427e9"></span>SKAN | max\_time\_post\_install | 激活后最长时间 | AF | <ul><li>在自定义转化模式下，AppsFlyer 按以下公式计算安装时间：回传到达时间 - 36 小时 - （[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）的平均值。但如果 CV = 0，则 （[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）的平均值视为 0。</li><li>在 Decode 转化中：[min\_time\_post\_install](#skan::2c7e94a3) 比在 [max\_time\_post\_install](#skan::61d427e9) 中设置的值少一小时，而 [max\_time\_post\_install](#skan::61d427e9) 等于您在 Decode 转化映射中设置的 hours\_from\_install。</li></ul> | 整数 |
| <span id="skan::8c407dd5"></span>SKAN | measurement\_window | SKAN 衡量窗口 | AF | 用户行为窗口期的时长。默认为 24 小时。 | 整数 |
| <span id="pba-attribution"></span>PBA 归因 | media\_channel | 媒体渠道 | Web SDK | 获得网站访问归因的媒体渠道 | 字符串 |
| <span id="attribution::83b91456"></span>归因 | media\_source | Media source （媒体渠道） | 链接 | <Anchor target="_blank" href="/marketers/zh/docs/about-raw-data-identifier-restrictions#媒体渠道数据限制">获得归因的媒体渠道或 restricted。</Anchor>空字符串用于自然数据。 | 字符串 |
| <span id="attribution::41d00e54"></span>归因 | {"media_source__assist_[n]"} (n=1-3) |  | AF | 来自第 n 次助攻归因的事件所归因到的媒体渠道。空字符串用于自然数据。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::929e716c"></span>归因 | media\_type | Media type（媒体类型） | AF | 广告链接的投放位置如下：<ul><li>app：广告链接投放在应用中</li><li>web：广告链接投放在移动网页中</li></ul> | 字符串 |
| <span id="ad-revenue::63a5ea9a"></span>广告变现收入 | mediation\_network | 广告聚合广告平台 | 广告收入 API | 向 AppsFlyer 上报事件的广告收入聚合广告平台 | 字符串 |
| <span id="skan::f2af60ce"></span>SKAN | min\_event\_counter | 最小事件次数 | AF | 用于计算用户执行某一事件的次数。如需确定用户执行指定应用内事件的次数，请使用以下公式：[向上取整（[min\_event\_counter](#skan::f2af60ce) + [max\_event\_counter](#skan::ae39e2c4)）/ 2]。注意事项！必须向上取整到最接近的整数。  <br />示例：  <br />A。如果 min = 0，max = 1，则平均值为 0.5；向上取整后的结果为 1。  <br />B：如果 min = 5，max = 10，则平均值为 7.5；向上取整后的结果为 8。 | 整数 |
| <span id="skan::224372e8"></span>SKAN | min\_revenue | 最小收入 | AF | 收入数据始终记录在 [skad\_revenue](#skan::d831aefd) 字段中。如果使用 SKAN 4 或自定义模式，与该事件关联、用于计算 [skad\_revenue](#skan::d831aefd) 的存储桶范围由 [min\_revenue](#skan::224372e8) 和 [max\_revenue](#skan::11f44c7e) 指定。 | 实数 |
| <span id="skan::2c7e94a3"></span>SKAN | min\_time\_post\_install | 安装后最短时间 | AF | <ul><li>在自定义转化模式下，AppsFlyer 按以下公式计算安装时间：回传到达时间 - 36 小时 - （[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）的平均值。但如果 CV = 0，则 （[min\_time\_post\_install](#skan::2c7e94a3) + [max\_time\_post\_install](#skan::61d427e9)）的平均值视为 0。</li><li>在 Decode 转化中：[min\_time\_post\_install](#skan::2c7e94a3) 比在 [max\_time\_post\_install](#skan::61d427e9) 中设置的值少一小时，而 [max\_time\_post\_install](#skan::61d427e9) 等于您在 Decode 转化映射中设置的 hours\_from\_install。</li></ul> | 整数 |
| <span id="ad-revenue::90d3bcb3"></span>广告变现收入 | monetization\_network | 变现广告平台 | 广告收入 API | 发送广告的广告收入广告平台 | 字符串 |
| <span id="attribution::7160d53a"></span>归因 | network\_account\_id | 广告平台账户 ID | 链接 | 广告主在广告平台上的账户 ID | 字符串 \| 整数 |
| <span id="device-info::4afa15f"></span>设备信息 | oaid | <Anchor target="_blank" href="/marketers/zh/docs/appsflyer-knowledge-base-glossary#o">OAID</Anchor> | SDK | 部分 Android 设备上可由用户重置的 ID，通常作为 GAID 的替代项 | 字符 |
| <span id="device-info::44749108"></span>设备信息 | operator | Operator（移动服务商） | SDK | <Anchor target="_blank" href="https://developer.android.com/reference/android/telephony/TelephonyManager#getNetworkOperatorName()">根据 SIM MCCMNC 获取的移动运营商名称。如果用户已通过 Android getNetworkOperatorName() 注册到网络，则可获取该名称</Anchor> | 字符串 |
| <span id="attribution::2e20e418"></span>归因 | original\_url | 原始URL | 链接 | <ul><li>获客：使用的点击/曝光 URL。若使用品牌链接，则该字段的值为品牌链接。</li><li>再营销：包含以下其中一项：再营销链接、深度链接数据；对于 SRN，该字段为空。</li></ul> | 字符串（URL） |
| <span id="attribution::owu00001"></span>归因 | original\_website\_url | 原始网站 URL | 链接 | 事件所归因到的网站访问的 URL，包括完整路径和查询字符串<ul><li>对于首次访问事件，此值等于 [event\_url](#pba-event)。</li><li>后续事件沿用已归因的首次访问。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::rlw00001"></span>归因 | requested\_lookback\_window | 请求的回溯窗口 | 链接 | 在互动 URL 中指定的未经解析的原始值。用于确定点击或曝光可归因于一次转化的时间窗口。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::c9430692"></span>设备信息 | os\_version | OS 版本 | SDK | 设备上的操作系统版本 | 字符串 |
| <span id="device-info::ovc00001"></span>设备信息 | os\_version\_\_conversion | 转化时的操作系统版本 | AF | 转化时设备上的操作系统版本。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="ad-revenue::88ea46f4"></span>广告变现收入 | placement | Placement | 广告收入 API | 广告在应用中的展示位置 | 字符串 |
| <span id="device-info::858b3f6a"></span>设备信息 | platform | 系统平台（Platform） | SDK | 应用运行所在的操作系统或生态系统 | 枚举型 |
| <span id="app::1f608704"></span>选择应用 | platform\_group | 平台组 | AF | 业务层级分组，用于将多个平台值归入更广泛的类别，以支持有意义的报告。团队可按「移动应用」「网页」「CTV 应用」等分组分析表现，这些分组反映了事件发生的平台类别。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::3d0f4698"></span>设备信息 | platform\_user\_id\_type |  | SDK | 平台为用户生成的唯一标识符类型。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::bbda346b"></span>设备信息 | platform\_user\_id\_value |  | SDK | 平台为用户生成的唯一标识符值。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-location::9d71ef7e"></span>设备位置 | postal\_code | 邮政编码 | AF | 设备所在地的邮政编码或 ZIP 代码 | 字符串 |
| <span id="product-line"></span>产品线 | product\_line\_id | 产品线 ID | 不适用 | AppsFlyer 中产品线实体的唯一标识符。将不同平台上的同类应用归为一组，以便统一进行跨平台衡量。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="product-line::d5e0225b"></span>产品线 | product\_line\_name | 产品线名称 | 不适用 | 将不同平台上的同类应用归为一组的产品线实体名称。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="pba"></span>PBA | query\_params | 查询参数 | 链接 | 跳转 URL 中 ? 后面的查询参数（在 ? 之后）  <br />示例：<Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">https://www.brandpitt.com/signin?utm_source=Google</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&utm\_term=shoes</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&utm\_campaign=cool</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&c=summer</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_siteid=publisher</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_sub1=helloworld</Anchor>  <br /><Anchor target="_blank" href="https://www.brandpitt.com/signin?utm_source=Google&utm_term=shoes&utm_campaign=cool&c=summer&af_siteid=publisher&af_sub1=helloworld&af_keyword=shoes">&af\_keyword=shoes</Anchor><br /><br />如果 URL 中没有查询参数，则该字段的值为 null | 字符串 |
| <span id="device-info::195c85df"></span>设备信息 | raw\_consent\_data | 原始同意数据 | SDK | 返回一个 JSON 对象，其中包含广告主发送给 AppsFlyer 的完整原始 DMA 同意数据 | 字符串 \| 对象 |
| <span id="device-location::1720981c"></span>设备位置 | region | Region | AF | 根据 SDK 上报的设备 IP 地址判断。对于 SKAN，根据 [country\_code](#device-location::4a3ca194) 判断 | 字符串 |
| <span id="protect360::d685b64e"></span>Protect360 | rejected\_reason | 拒绝原因 | AF | Protect360：计划弃用。目前该字段包含屏蔽原因。 | 字符串 |
| <span id="protect360::440536f1"></span>Protect360 | rejected\_reason\_value | 拒绝原因值 | AF | <ul><li>Protect360：显示归因后被劫持的安装或应用内事件对应的有效贡献方（媒体渠道）。该字段填充为 contributor[1-3] 或 organic。</li><li>在 Data Locker 中，该字段显示为 validation\_reason\_value。</li></ul> | 字符串 |
| <span id="attribution::eecda2a2"></span>归因 | retargeting\_conversion\_type | 再营销转化类型 | AF | <ul><li>获客：卸载重装</li><li>再营销：再互动、再归因</li></ul> | 枚举型 |
| <span id="monetary::cf660373"></span>货币相关 | revenue\_usd | 美元收入 | 不适用 | 换算为美元的事件收入。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 数值 |
| <span id="monetary::1248941c"></span>货币相关 | revenue\_value\_customer | 客户收入价值 | 不适用 | 换算为客户首选币种的事件收入。请参阅 [currency\_customer](#monetary)。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 数值 |
| <span id="monetary::nrvcust"></span>货币相关 | net\_revenue\_value\_customer | 客户币种净收入值 | AF | 事件净收入（例如购买或订阅），已转换为客户首选货币；请参阅 [currency\_customer](#monetary)。该值等于总金额（event\_revenue\_value\_customer）减去应用商店或平台佣金，以及任何适用税费（VAT/GST、销售税）。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | Decimal |
| <span id="monetary::nrusd"></span>货币相关 | net\_revenue\_usd | 净收入USD | AF | 事件净收入（例如购买或订阅），已转换为美元。该值等于总金额（[event\_revenue\_usd](#event::f6999087)）减去应用商店或平台佣金，以及任何适用税费（VAT/GST、销售税）。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | Decimal |
| <span id="monetary::rvo00001"></span>货币相关 | revenue\_value\_original | 收入金额（原始币种） | SDK | 事件中上报的原始收入金额，以原始币种计价。请参阅 [revenue\_currency\_original](#monetary::rco00001)。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 数值 |
| <span id="app::89931c41"></span>选择应用 | sdk\_version | SDK版本 | SDK | AppsFlyer SDK 版本 | 字符串 |
| <span id="ad-revenue::ae2875be"></span>广告变现收入 | segment | 细分 | 广告收入 API | 广告收入中的广告段位名称 | 字符串 |
| <span id="attribution::xe9b53459"></span>归因 | site\_id | 子渠道 ID | 链接 | <ul><li>表示发布商 ID。一个媒体渠道可在多个发布商投放广告，每个发布商均通过不同的站点 ID 进行标识</li><li>与 [af\_siteid](#attribution::e9b53459) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::b09cbd8f"></span>归因 | {"site_id__assist_[n]"} (n=1-3) |  | AF | <ul><li>表示来自第 n 次助攻归因的发行商 ID</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="skan::70c7a914"></span>SKAN | skad\_ad\_network\_id | 广告平台 ID | iOS | 接收回传的广告平台 ID | 字符串 |
| <span id="skan::85b51b68"></span>SKAN | skad\_ambiguous\_event | 无法准确映射的事件 | AF | 如果值为 true，则表示 iOS 回传是在广告主于数据面板中更改 SKAN 设置后的前 72 小时内收到的。  <br />由于 SKAN 使用了多个计时器，AppsFlyer 无法准确映射该事件。 | 布尔值 |
| <span id="skan::89c88e44"></span>SKAN | skad\_app\_id | 应用ID | iOS | 应用ID | 字符串 |
| <span id="skan::95b0801d"></span>SKAN | skad\_attribution\_signature | 归因签名 | iOS | 广告平台在 SKAN 回传中添加的签名 | 字符串 |
| <span id="skan::9c8a097a"></span>SKAN | skad\_campaign\_id | 广告系列 ID | iOS | 用于发布该广告的广告系列 ID。范围为 0-100 | 整数 \| 字符串 |
| <span id="skan::275a8850"></span>SKAN | skad\_coarse\_conversion\_value | 粗粒度转化价值 | iOS | <ul><li>粗粒度转化价值可能为 low、medium 或 high。</li><li>对于 SKAN 3，该值为 null。</li></ul> | 字符串 |
| <span id="skan::41d3b405"></span>SKAN | skad\_conversion\_value | 转化价值 | iOS | iOS 上报的转化价值。范围为 0-63。<ul><li>如果该字段的值为 null，则表示 iOS 未填充该字段</li></ul> | 整数 |
| <span id="skan::accd42a5"></span>SKAN | skad\_did\_win | 是否获胜 | iOS | 用于区分对该安装有贡献或获得该安装归因的广告系列 <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">contributing or attributed</Anchor>。<ul><li>如果字段值为 true，则此次安装归因于该广告活动。</li><li>如果字段值为 false，则表示该广告系列对此次安装有贡献，但不会出现在任何 SKAN 数据面板或报告中。</li><li>如果该字段值为 null，则 iOS 未填充该字段，原因是由于 <Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/skadnetwork_release_notes/skadnetwork_version_3_0_release_notes">旧版 iOS 或 SKAdNetwork 版本</Anchor>。</li></ul> | 布尔值 |
| <span id="skan::3b4ad54f"></span>SKAN | skad\_fidelity\_type | 保真度类型 | iOS | <ul><li>区分影响归因的<Anchor target="_blank" href="https://developer.apple.com/documentation/storekit/skadnetwork/receiving_ad_attributions">广告展示</Anchor>方式。使用 0 和 1 表示，具体如下：<ul><li>浏览型广告（View-though Ads）：0</li><li>渲染型广告（StoreKit-rendered Ads）：1</li><li>如果 SKAN 版本低于 2.2，请忽略该字段的值。报告中已添加该字段，但不一定会填充值</li></ul></li></ul> | 整数 |
| <span id="skan::a36c9f3c"></span>SKAN | skad\_mode | SKAN 模式 | AF | 用于解析 iOS 回传的转化衡量模式。选项：<ul><li>custom\_decode</li><li>revenue</li><li>events</li><li>skan4</li><li>custom\_encode</li><li>互动/交互</li></ul> | 字符串 |
| <span id="skan::546f8b91"></span>SKAN | skad\_postback\_sequence\_index | 回传序列索引 | iOS | <ul><li>该字段表示 SKAN 窗口，可取值为 0、1 或 2。</li><li>在 SKAN 3 中，该值为 0</li></ul> | 整数 |
| <span id="skan::8e4acd4"></span>SKAN | skad\_redownload | 重新下载 | iOS | 如果该字段的值为 true，则表示用户重新下载了相关应用 | 布尔值 |
| <span id="skan::d831aefd"></span>SKAN | skad\_revenue | 收入 | iOS | 以 USD 为单位的事件收入金额。 | 浮点数 |
| <span id="skan::6d2ea88c"></span>SKAN | skad\_source\_app\_id | 来源应用 ID | iOS | <ul><li>子渠道 ID，即发布相关广告的应用。</li><li>字段填充方式取决于隐私阈值</li></ul> | 字符串 |
| <span id="skan::3dbc953"></span>SKAN | skad\_source\_domain | 来源域名 | iOS | <ul><li>该字段的值代表可归因的网页广告来源。</li><li>对于 SKAN 3，该值为 null。</li></ul> | 字符串 |
| <span id="skan::19de61ba"></span>SKAN | skad\_source\_identifier | 来源标识符 | iOS | <ul><li>该字段的值最多可有四位数。</li><li>在 SKAN 3 中该值为 null。</li></ul> | 字符串 |
| <span id="skan::b186321d"></span>SKAN | skad\_transaction\_id | SKAN 交易 ID | iOS | 由 Apple 提供的回传 ID | 字符串 |
| <span id="skan::3f316453"></span>SKAN | skad\_version | SKAN 版本 | iOS | SKAN 版本 | 字符串 |
| <span id="skan::3cd1002"></span>SKAN | source\_app\_id |  | AF | 子渠道 ID。即发布该广告的应用。该字段与 [skad\_source\_app\_id](#skan::6d2ea88c) 相同 | 字符串 |
| <span id="device-location::6ae9b695"></span>设备位置 | 州 | State | AF | 设备所在的州或省 | 字符串 |
| <span id="device-location::stc00001"></span>设备位置 | state\_\_conversion | 转化时所在州 | AF | 转化时设备所在的州或省。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="iapsubscription::bd419a23"></span>IAP 订阅 | store\_commission | 商店抽成 | True Revenue API | 应用商店在已售产品中的抽成比例。<ul><li>以百分点的形式表达。</li><li>示例：30</li></ul> |  |
| <span id="attribution::4c11e393"></span>归因 | store\_product\_page | 自定义产品页面 | AF | 用户被重定向到的 Android 应用商店或 Apple App Store（iOS 15+）中的自定义产品页。 | 字符串 |
| <span id="attribution::b75cae23"></span>归因 | store\_product\_page\_id |  | 链接 | 用户被重定向到的 Android 应用商店或 Apple App Store（iOS 15+）中的自定义产品页的 ID。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::2dc09e38"></span>设备信息 | store\_reinstall | 商店重新安装 | SDK | Apple App Store 根据 Apple 用户 ID 判断 Apple Search Ads 带来的用户是否属于重装激活：<ul><li>新用户：false</li><li>现有用户重装激活：true</li></ul> | 布尔值 \| 字符串 |
| <span id="attribution::ef045054"></span>归因 | {"sub_param_[n]"} (n=1-5) |  | 链接 | 用于归因的其他追踪参数<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::subp4"></span>归因 | sub\_param\_4 |  | AF | 用于归因的其他追踪参数<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::subp5"></span>归因 | sub\_param\_5 |  | AF | 用于归因的其他追踪参数<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::x9fdff16d"></span>归因 | sub\_site\_id | 子站点 id | 链接 | 分配给子发行商的标识符<ul><li>与 [af\_sub\_siteid](#attribution::9fdff16d) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="protect360::3b89b7c1"></span>Protect360 | tagged\_additional\_data |  | AF | 根据标记类型填充相关数据的动态字段。例如：如果标记原因是「新发布」，该字段会显示对应发布包的包编号 | 字符串 |
| <span id="protect360::d46f7957"></span>Protect360 | tagged\_type |  | AF | 表示标记该检测结果所用的标记类型。标记类型的示例包括：新发布、应用评估等。 | 字符串 |
| <span id="protect360::c64c1afb"></span>Protect360 | tagged\_validation\_reason\_value |  | AF | 如果检测是在实施模式下实时进行的，该字段会说明应获得归因的实际贡献方。 | 字符串 |
| <span id="skan::c7910cfb"></span>SKAN | 时间戳 | Timestamp | 广告平台 | 广告平台接收到回传的时间。对于 Google Ads 和 Meta ads API，此字段会填充，但该值是预估的安装时间，而非实际收到回传的时间。如需了解详情，请参阅<Anchor target="_blank" href="/marketers/zh/docs/get-skan-postback-data-from-google-ads">从 Google Ads 获取 SKAN 回传数据</Anchor> 和 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-interoperation-with-meta-ads">SKAdNetwork (SKAN) 与 Meta ads 的互操作</Anchor>。 | Timestamp |
| 应用打开计数器 | session\_counter |  | SDK | 事件发送时应用打开计数器的值。每次应用打开时递增。有助于了解使用频率并检测异常的应用打开模式。该价值由 AppsFlyer SDK 在设备上生成。 | 长 |
| <span id="time::tzc00001"></span>时间 | timezone\_customer | 时区（客户时区） | AF | 应用所有者首选的时区，采用 IANA 格式（例如 Europe/Paris、America/Sao\_Paulo）。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="time::tzcc0001"></span>时间 | timezone\_customer\_\_conversion | 转化时的时区（客户时区） | AF | 转化发生时应用所有者首选的时区，采用 IANA 格式（例如 Europe/Paris、America/Sao\_Paulo）。<ul><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="attribution::a543f19e"></span>归因 | total\_candidates | 候选项总数 | AF | 表示转化时针对指定设备评估的互动总数（包括点击、曝光及其他类型的互动）。 | 字符串 |
| <span id="xapp"></span>归因 | unified\_app\_id | 统一应用 id | SDK | AppsFlyer 中的唯一应用标识符。原始 [app\_id](#app) 是应用在某个平台内的标识符；[unified\_app\_id](#xapp) 将其规范化为跨平台标识符，以避免不同平台之间出现标识符冲突。构成规则：- 对于移动平台（Android、iOS），[unified\_app\_id](#xapp) 等于原始 [app\_id](#app)。 - 对于所有其他平台（web、CTV 等），[unified\_app\_id](#xapp) 是在原始 [app\_id](#app) 前加上平台和连字符后得到的值，例如 "&lt;platform>-&lt;[app\_id](#app)>"。<ul><li>与 [app\_id](#app) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="device-info::a74b0cd"></span>设备信息 | user\_agent | 用户代理 | 链接 | 用于标识发起请求的浏览器、操作系统、设备类型和应用版本的字符串。 | 字符串 |
| <span id="attribution::32f28e6f"></span>归因 | vendor\_id\_type | 供应商 ID 类型 |  | 设备与 app\_vendor 组合的唯一标识符类型。 | 字符串 |
| <span id="device-info::x8471310d"></span>归因 | vendor\_id\_value | 供应商 ID 价值 | SDK | 设备 + 应用供应商的唯一标识符值。<ul><li>与 [idfv](#device-info::8471310d) 相同。</li><li>仅在 <Anchor target="_blank" href="/marketers/zh/docs/about-data-locker-advanced-reports">高级报告</Anchor> 中提供。</li></ul> | 字符串 |
| <span id="pba-event::c1d28dd1"></span>PBA - 事件 | web\_event\_type | Web 事件类型 | Web SDK | 网页事件的类型（访问、事件等） | 字符串 |
| <span id="device-info::fdb1b524"></span>设备信息 | wifi | WIFI | SDK | 仅可能为 TRUE 或 FALSE | 布尔式枚举 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A7%88 h_01JYP22DSGHFMRW5JXDWH6YZZQ=%E6%A6%82%E8%A7%88 01H8BNKT33XGHES55AZXCY1H03=%E5%BB%BA%E8%AE%AE field-dictionary=%E5%AD%97%E6%AE%B5%E8%AF%8D%E5%85%B8 h_01M4X3TRTFJKSR4A24THFW6PXX=%E5%AD%97%E6%AE%B5%E8%AF%8D%E5%85%B8" />
