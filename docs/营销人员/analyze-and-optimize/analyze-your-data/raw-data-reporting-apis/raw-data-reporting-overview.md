---
title: 原始数据报告概览
metadata:
  keywords:
    - LTV
    - raw data
    - uninstalls
    - AFI
    - Advertisers
    - Agencies
    - Premium Feature
    - Gray
    - Marketers
    - Raw Reports
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Agencies
    - Raw Reports
  created_at: '2016-03-21T08:32:06Z'
  edited_at: '2026-11-22T11:45:36Z'
  id: 209680773
  locale: zh-cn
  section: Raw data reporting/APIs
  section_id: 6550930711057
  url: https://support.appsflyer.com/hc/zh-cn/articles/209680773
---
> **概览：** 逐行数据（即原始数据）记录与用户相关的事件，例如安装、应用内事件、网站访问、Protect360 屏蔽的安装、产生的广告收入，以及向渠道发送的用户相关回传。可通过下载、API 和 Data Locker 获取原始数据报告。

<div id="raw-data-reportingtools-and-reports" />

## 原始数据的上报 - 工具与报告

原始数据报告可帮助您分析用户行为和路径、核对广告平台账目，并扩充 CRM 和 BI 系统中的数据。通过使用原始数据，您可以提升分析、优化和改善应用表现的能力。

可通过报告工具获取原始数据报告。这些工具各有特点，适用于不同的场景。例如，如需核对某个广告平台的账目，您可以在「导出数据」页面按需下载报告。而如果您需要将用户行为数据入库到您的 BI 系统，则可以使用 Data Locker 或 Pull API，以程序化的方式拉取数据。

<div id="tip" />

> 👍 **提示**
>
> 如需进一步了解您的原始数据？您可以在 AppsFlyer 学习门户（Learning Portal）中学习实用课程。

<div id="reporting-tools-characteristics-and-features" />

<Accordion title="报告工具 - 特点与功能">

可通过本节列出的报告工具获取报告。

注意事项：

* 报告的日期范围依据事件实际发生的日期（即活动日期）确定。汇总报告则不同，其日期范围<Anchor target="_blank" href="/marketers/zh/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">基于 LTV</Anchor> 确定。
* 字段说明 - 请参阅<Anchor target="_blank" href="/marketers/zh/docs/raw-data-field-dictionary">数据字段词典</Anchor>。

<div id="reporting-tools" />

#### 报告工具

<table><thead><tr><th>工具</th><th>描述</th><th>多/单应用（1）</th><th>数据时效性（2）</th><th>是否嵌入脚本</th><th>时区</th><th>币种</th></tr></thead><tbody><tr><td><a href="./raw-data-export-page" target="_blank">原始数据导出页面</a></td><td><ul><li>使用用户界面下载报告</li><li>格式：CSV 文件</li></ul></td><td>单应用</td><td>持续滚动更新</td><td><span><strong>x</strong></span></td><td>取决于应用层级的配置</td><td>取决于应用层级的配置</td></tr><tr><td><a href="./pull-api-raw-data" target="_blank">Pull API\*</a></td><td><ul><li>通过 API 调用下载报告。</li><li>格式：CSV文件</li></ul></td><td>单应用</td><td>持续滚动更新</td><td><span>✓</span></td><td><ul><li>可选</li><li>默认：UTC</li></ul></td><td><ul><li>可选</li><li>默认：USD</li></ul></td></tr><tr><td> <a href="./data-locker-for-marketers" target="_blank">Data Locker</a> <span><strong>P</strong></span> </td><td><ul><li>数据写入<a href="./data-locker-cloud-service-setup" target="_blank">云端存储桶</a> </li><li>无行数限制</li><li>数据可用期限：14天。</li><li>格式：CSV或 parquet</li></ul></td><td>多应用</td><td>持续更新，但有数小时延迟</td><td><span>✓</span></td><td>UTC</td><td>USD </td></tr><tr><td> <a href="./push-api-streaming-raw-data" target="_blank">Push API<span></span></a> <span><strong>P</strong></span> </td><td><ul><li>用户路径数据（激活、应用内事件、再营销、SKAN）实时发送到您的服务器。</li><li>格式：JSON 或查询参数</li></ul></td><td>可使用同一个端点</td><td>在 AppsFlyer 中记录事件后的数分钟内</td><td><span>✓</span></td><td>UTC + 应用专属设置</td><td>USD + 应用专属设置</td></tr><tr><td> <a href="./conversion-data-payloads-and-scenarios" target="_blank">SDK 转化数据</a> (3)</td><td><ul><li>从应用侧获取归因转化数据。</li><li>格式：JSON</li></ul></td><td>不适用</td><td>SDK 转化数据会在用户首次打开应用后最多 8 秒内检索到用户归因数据（AppsFlyer 服务器最多需要 5 秒，加上端到端网络延迟）。</td><td><span>✓</span></td><td>UTC</td><td>不适用</td></tr><tr><td colspan="7"> <strong>注意事项和缩写：</strong><br/>(1) 支持多应用<br/>(2) 实际数据更新时效取决于报告本身，因为部分报告按天更新。<br/>(3) 用户首次打开应用后，SDK 转化数据最多在 8 秒内获取用户归因数据（包括 AppsFlyer 服务器最多 5 秒的处理时间，以及端到端网络延迟），因此这种方法的准确性最低。<br/><span><strong>(P)</strong> </span><span>高级功能</span><br/><a href="./report-generation-quotas-rate-limitations" target="_blank">(\*) 适用报告生成配额限制</a> </td></tr></tbody></table>

<div id="tool-limitations" />

#### 报告工具的局限性

<table><thead><tr><th>局限性 </th><th>Pull API (\*)</th><th>Push API</th><th>Data Locker</th><th>SDK<br/>转化数据</th></tr></thead><tbody><tr><td>数据限制</td><td>每次调用 1M 行</td><td>不适用</td><td>不适用</td><td>不适用</td></tr><tr><td>数据选择选项</td><td>选择数据类型。字段选择选项有限</td><td>可选择数据类型、字段和应用内事件</td><td>可选择数据类型、字段和应用内事件</td><td>否</td></tr><tr><td>数据可用期限</td><td>90 天</td><td>不适用</td><td>14 天 </td><td>生命周期内可用（可在 SDK 中获取）</td></tr><tr><td colspan="5"><a href="./report-generation-quotas-rate-limitations" target="_blank">(\*) 适用报告生成配额</a></td></tr></tbody></table>

<div id="integration-considerations" />

#### 对接注意事项

| 注意事项 | Pull API | Push API | Data Locker | SDK  <br />转化数据 |
| --- | --- | --- | --- | --- |
| 服务器侧开发 | 可选的 | 必填 | 可选的 | 可选的 |
| 数据处理需求 | 可选的 | 必填 | 可选的 | 可选的 |
| 数据丢失风险 | No | 服务器宕机时数据会丢失 | No | 如果广告平台响应延迟，可能会有数据丢失，但风险较低 |
| 客户服务器处理成本 | 未执行归因 | 高 | 低 | 无（除非将数据发送到服务器） |
| 客户服务器维护 | 无 | 高 | 低 | 无（除非将数据发送到服务器） |
| 数据格式 | CSV文件 | JSON或查询参数 | CSV或parquet | JSON |

</Accordion>

报告会将特定场景中的原始数据记录归为一组。例如，非自然激活、自然应用内事件等。为便于说明，报告分为以下几类：

* **用户路径：** 用于追踪用户的使用路径及其与应用的互动情况。  
  例如：点击 > 激活 > 应用内事件 > 卸载。
* **功能：** 与特定的 AppsFlyer 功能相关，但不属于主要用户路径。例如，发送给广告平台的回传、作弊报告和验证规则报告，以及用户级广告收入报告。

<div id="report-fields" />

<Accordion title="报告字段">

<Anchor target="_blank" href="/marketers/zh/docs/raw-data-field-dictionary">原始数据</Anchor>字段字典包含用户路径报告的相关字段，以及部分功能报告的字段。字段原则如下：

* **用户路径：**
  * 有一组通用字段。
  * 字段是否填充取决于用户路径的具体场景。例如，非自然量报告包含获得带来用户归因的媒体渠道。 自然量报告中没有媒体渠道，因此归因字段不会填充。
* **功能**：有一组专用字段，或包含用户路径字段以及与该功能相关的其他字段。例如，SKAdNetwork 报告具有一组专用字段；回传报告则包含用户路径字段，以及与向合作伙伴发送回传相关的其他字段。

**提示**！建议您多查看报告，以熟悉相关报告。您可以通过 <Anchor target="_blank" href="/marketers/zh/docs/raw-data-export-page">导出数据页面</Anchor> 下载报告。

为便于理解，我们根据不同场景对用户路径字段进行了分组。

<div id="user-journey-raw-data-field-groups" />

#### 用户路径原始数据字段分组

| 字段分组 | 是否与自然量相关 | 字段示例 |
| --- | --- | --- |
| 应用 | 是 | App ID、app name、app version、SDK version、ATT |
| 归因 | 否，install time 除外 | Install time、attributed touch time、media source、campaign、adset、ad、partner、retargeting conversion type |
| 助攻归因 | 否 | Contributor partner、match type |
| 设备信息 | 是 | Advertising ID、GAID、OAID、device type、customer user ID |
| 设备位置 | 是 | IP 地址、城市、国家/地区 |
| 事件 | 是 | 在应用内事件报告中填充的字段：<br /><br />事件名称、事件价值、事件收入 |

</Accordion>

<div id="user-journey-reports" />

## 用户路径报告

<Image align="center" alt="Raw_data_-_User_acquisition_.png" src="https://files.readme.io/319da2a6a5567d6cfe4a74337279e67e0bdcdb063e62ecacde5eb4293a98a1a2-36317497158033.png" />

<div id="user-journey-basics" />

<Accordion title="用户路径报告简介">

用户路径报告包含用户生命周期内发生的事件所收集的数据。这些数据按以下维度分为不同的报告：

* 用户来源：自然量或非自然量
* 链路场景：
  * 用户在应用安装前与广告的互动（曝光和点击）
  * 获取
  * 再营销

**用户获取（UA）报告涵盖以下内容：**

* 任何与广告互动的*潜在*用户在安装前产生的广告曝光和点击。
* 安装事件。
* 用户在安装后完成的应用内事件。

**再营销报告涵盖以下内容：**

* 针对用户开展再营销时产生的广告曝光和点击。
* 转化事件：再互动或再归因。
* 用户在再互动过程中后续完成的应用内事件。需注意：
  * 再营销数据仅记录非自然量。
  * 再营销应用内事件会同时记录在 UA 报告和再营销应用内事件原始数据报告中。详见<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">再营销双重归因法</Anchor>。详见<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">再营销双重归因法</Anchor>。

    <Image align="center" alt="Raw_data_-_Retargeting.png" src="https://files.readme.io/717f6e43ca3b224ead9e3e1c5f9b277d2f21dbc1fe3b4c217ebf4bdbc539bab7-36317470735249.png" />

如需追踪用户路径，请将与您关注的路径环节相关的报告进行合并，例如激活报告和应用内事件报告。合并后，按 AppsFlyer ID、事件时间和报告类型对报告进行排序，即可得到指定用户随时间推移发生的一系列事件，也就是用户路径。然后从AppsFlyer ID、事件时间和报告类型这几个维度来梳理报告，这样就能得到用户在过去一段时间内所完成的事件，即用户路径。

</Accordion>

<div id="user-journey-report-availability" />

<Accordion title="用户路径报告的可用性">

* 报告可用性取决于您购买的套餐。
* 报告中可包含自然量和/或非自然量数据，具体的数据可用性请见下表说明。
* 数据保存期限适用于历史原始数据报告，具体期限取决于报告工具以及原始数据的来源。一般情况下，过去 90 天内的数据是可用的。**注意**！数据保存期限不适用于汇总数据。一般情况下，过去90天内的数据是可用的。**注意**！汇总数据不受数据保存期限的限制。

<div id="user-journey-reports-1" />

#### 用户路径报告

<table><thead><tr><th>品类</th><th>仅限Data Locker</th><th>报告主题</th><th>自然流量相关数据</th><th>非自然</th></tr></thead><tbody><tr><td>用户获取</td><td><span>✓</span></td><td>点击数</td><td colspan="2">不适用</td></tr><tr><td>Retargeting（再营销）</td><td><span>✓</span></td><td>再营销广告的点击 </td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>用户获取</td><td><span>✓</span></td><td>曝光量</td><td colspan="2">不适用</td></tr><tr><td>Retargeting（再营销）</td><td><span>✓</span></td><td>再营销广告的展示</td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>用户获取</td><td>-</td><td>新增激活 </td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>用户获取</td><td>-</td><td>In-app events（应用内事件）	 </td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>用户获取</td><td>-</td><td>非自然广告收入</td><td>-</td><td><span>✓</span></td></tr><tr><td>用户获取</td><td>-</td><td>自然广告收入</td><td><span>✓</span></td><td>-</td></tr><tr><td>Retargeting（再营销）</td><td>-</td><td>再营销变现收入</td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>Retargeting（再营销）</td><td>-</td><td>再营销转化（再互动及再归因）</td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>Retargeting（再营销）</td><td>-</td><td>再营销应用内事件（再互动及再归因）</td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>Retargeting（再营销）</td><td><span>✓</span></td><td>再营销session（再互动及再归因）</td><td colspan="2">再营销只记录非自然量</td></tr><tr><td>用户获取</td><td><span>✓</span></td><td>会话</td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>用户获取</td><td>-</td><td>非自然安装卸载 </td><td>-</td><td><span>✓</span></td></tr><tr><td>用户获取</td><td>-</td><td>自然卸载</td><td><span>✓</span></td><td>-</td></tr><tr><td>用户获取</td><td><span>✓</span></td><td>跨平台广告交互</td><td><span>✓</span></td><td><span>✓</span></td></tr></tbody></table>

</Accordion>

<div id="user-journey-report-descriptions" />

<Accordion title="用户路径报告说明">

<div id="clicks-and-impressions" />

#### 点击次数和展示次数

| Report | 特征 |
| --- | --- |
| 内容 | 用户通过点击或浏览与广告互动。 |
| 特征 | 用户点击或<Anchor target="_blank" href="/marketers/zh/docs/measure-view-through-engagements#set-impression-links">浏览</Anchor>广告时，报告会记录该广告的归因链接和 HTTP 标头。 |
| 实际应用案例 | <ul><li>对于未促使用户打开应用（激活、再归因、再互动）的广告进行优化。</li><li>使用其他广告对这些用户进行再营销。</li></ul> |
| 报告示例 | <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRcNRnKgPP5ZRL51o3b9PDhbFv6VFG7xe9xHqCsIC7HwqO2ERLV5dh4bS7pr-WONxpUXvsCc64eTzzN/pub?gid=1036692270&single=true&output=csv">点击数</Anchor> |
| 备注说明 | SRN数据不可用。 |
| 受限用户 | 在某些情况下，由于隐私规则的限制，展示和点击数据要么受限（不包含用户标识符），要么完全不可用。具体的数据可用性取决于媒体渠道和操作系统。具体的数据可用性取决于媒体渠道和操作系统。 |

<div id="installs-and-retargeting-conversions" />

#### 激活和再营销转化

<table><thead><tr><th rowspan="2">报告名称 </th><th rowspan="2"><p>用户获取：激活</p></th><th rowspan="2">再营销：转化</th></tr></thead><tbody><tr><td>内容</td><td><p>用户首次打开应用。</p></td><td><p>当用户与再营销广告产生互动并随后打开应用后触发。再营销转化指再互动或再归因。再营销转化包括再互动和再归因。</p> 详见<a href="./retargeting-attribution-guide#retargeting-reports-and-raw-data" target="_blank">再营销归因指南。</a> </td></tr><tr><td>使用场景</td><td><ul><li>使用AppsFlyer分析工具中不可用的字段，生成汇总报告。</li><li>结合其他报告，形成进阶跨维度分析。</li><li>分析城市、都会区等不同维度的效果数据。 </li><li>按国家、城市和语言对用户进行分组，用于定向投放。</li><li>获取用户的设备ID，用于再营销。</li></ul></td><td>与激活类似。</td></tr><tr><td>自然量与非自然量对比</td><td><ul><li> <strong>非自然量：</strong>填充归因与助攻归因字段组</li><li> <strong>自然量：</strong>media source 字段为空、为 null，或值为 organic。数据入库时需要注意这一点。数据入库时需要注意这一点。 </li></ul></td><td>不适用</td></tr><tr><td>报告示例</td><td><a href="https://docs.google.com/spreadsheets/d/e/2PACX-1vR2yvNGmZp8ataHBj89CFq856PmDixnyjKK75O8fQcS9TjT8J2jBAnJoTn3350NV-7pCSlaT0oh8ebs/pub?output=csv" target="_blank">新增激活</a></td><td>再营销转化报告与激活报告结构相同。部分字段会根据再营销场景进行填充。详见<a href="./retargeting-attribution-guide#retargeting-reports-and-raw-data" target="_blank">再营销原始数据</a>。填充再营销场景中的部分字段。详见<a href="./retargeting-attribution-guide#retargeting-reports-and-raw-data" target="_blank">再营销原始数据</a>。 </td></tr></tbody></table>

<div id="in-app-events" />

#### In-app events（应用内事件）

<Table>
  <thead>
    <tr>
      <th>
        Report
      </th>
      <th>
        特征
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="report-context"></span>
        报告内容
      </td>
      <td>
        按时间顺序列出用户在归因（激活、再归因、再互动）后的一系列行为。
      </td>
    </tr>
    <tr>
      <td><span id="characteristics"></span>
        特征
      </td>
      <td>
        * 该报告的结构和字段与激活报告类似。
        * 具有描述事件的专用字段，具有描述事件的专用字段，包括事件名称、事件价值、事件收入和事件时间。
      </td>
    </tr>
    <tr>
      <td><span id="use-case"></span>
        实际应用案例
      </td>
      <td>
        该报告可用于：

        * 观察用户生命周期内的用户路径，获得深入洞察。
        * 合并激活和应用内事件的原始数据报告，追溯整个用户路径。
      </td>
    </tr>
    <tr>
      <td><span id="event-values"></span>
        事件值
      </td>
      <td>
        **Event value（事件值）字段**

        event value 字段以 JSON 格式包含与该事件相关的所有数据。您可以将该数据导入您的 BI 系统进行深入分析。您可以将该信息导入您的BI系统，进行深入分析。

        **小贴士！您可以使用 <Anchor target="_blank" href="https://docs.microsoft.com/en-us/power-query/parse-json-xml">Microsoft Excel 中的 Power Query</Anchor> 从 JSON 文本字符串中解析事件参数。**

        ```json
        {"af_level":"10","af_user_journey":"3387","arena":"7","char_type":"paladin"}
        ```

        **上报收入**

        AppsFlyer后台的收入和ROI数据是基于事件中发送的af\_revenue得出的。

        当应用内事件中发送了 af\_revenue 参数时，AppsFlyer 会使用该参数填充 event revenue（事件收入）字段。面板和汇总报告中的收入值就来源于这个字段。面板和汇总报告中的收入值就来源于这个字段。

        注意事项！注意：在应用内事件中只能使用 af\_revenue 参数来描述 **实际产生的收入。 对于涉及收入但尚未最终确定的其他事件（例如 add\_to\_cart），请使用其他参数，例如 af\_price。**
      </td>
    </tr>
    <tr>
      <td><span id="example-report"></span>
        报告示例
      </td>
      <td>
        <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vQhOF-g3HeqZt3rXx7WZVQnB54p7ALW_IEpnJ9xtAkrcb9XzZwweiNCZzEmuX7q0i1g6yYMxYtuuX1c/pub?output=csv">In-app events（应用内事件）</Anchor>
      </td>
    </tr>
    <tr>
      <td><span id="remarks"></span>
        备注说明
      </td>
      <td>
        * 再营销应用内事件会<Anchor target="_blank" href="/marketers/zh/docs/resolve-retargeting-double-attribution">同时记录</Anchor>在获客和再营销应用内事件的原始数据报告中。
        * 应用内事件不包括应用打开（af\_app\_opened）事件，应用内事件不包括应用打开（af\_app\_opened）事件，该事件记录在<Anchor target="_blank" href="/marketers/zh/docs/measure-sessions">会话</Anchor>原始数据报告中。
        * 地理位置：根据用户在完成事件时的 IP 地址得出。
      </td>
    </tr>
  </tbody>
</Table>

<div id="sessions" />

#### 会话

| Report | 特征 |
| --- | --- |
| 内容 | 用户打开应用时，SDK会发送session事件到AppsFlyer。用户打开应用时，SDK 会发送 session 事件到 AppsFlyer。如果超过<Anchor target="_blank" href="/marketers/zh/docs/measure-sessions">session 间隔时间下限</Anchor>阈值，则会记录该事件。 |
| 特征 | session报告的结构与应用内事件报告相同。该报告的结构与应用内事件报告相同。由于 session（会话）事件数量庞大，因此单独生成一份报告。 |
| 实际应用案例 | 用于了解用户与应用的互动情况。 |
| 报告示例 | 会话报告与应用内事件报告类似。注意：在原始数据中，应用打开事件的事件名称为 *launch*。注意：在原始数据中，应用打开的事件名称为 *launch*。 |

<div id="uninstalls" />

#### 卸载

| Report | 特征 |
| --- | --- |
| 内容 | 用于查看用户的应用卸载记录。 |
| 特征 | <ul><li>该报告每日更新一次，非持续滚动更新，其他的用户路径报告也是如此。</li><li>报告中的事件时间是 AppsFlyer 判定应用被卸载的时间，而非实际卸载发生的时间。详见卸载衡量。详见卸载衡量。</li></ul> |
| 可用字段 | <ul><li>如果用户是由媒体渠道带来的非自然量，则报告会填充媒体渠道字段。</li><li>请注意，卸载事件是 AppsFlyer 服务器在判定用户卸载应用后生成的，因此许多字段不会被填充。因此会有很多不填充的字段。</li><li>可用的用户标识符为激活时记录的标识符。CUID 始终不可用。 CUID总是不可用。</li><li>地理位置相关字段会填充用户与媒体渠道互动（点击或曝光）时的位置信息。如果没有互动时的地理位置信息，则会使用激活事件关联的位置信息。如果没有互动时的地理位置信息，报告会用激活事件的位置信息来填充该字段。</li></ul> |
| 报告示例 | <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vRcNRnKgPP5ZRL51o3b9PDhbFv6VFG7xe9xHqCsIC7HwqO2ERLV5dh4bS7pr-WONxpUXvsCc64eTzzN/pub?gid=1558773473&single=true&output=csv">卸载</Anchor> 注意！在该示例中，为便于说明，第 2 行显示了相关数据可用时会填充的字段。在该示例中，第2行显示了相关数据可用时会填充的字段。 |
| 使用场景 | <ul><li>分析卸载事件、设备和用户特征。</li><li>通过卸载事件进行人群分组，用于再营销。</li></ul> |

</Accordion>

<div id="user-journey-report-availability-per-tool" />

<Accordion title="各报告工具的用户路径报告可用性">

<div id="ad-engagement-report-by-tool" />

#### 各报告工具的广告互动报告

<table><thead><tr><th>Report</th><th>数据导出</th><th>Pull API</th><th>Data Locker</th><th>Push API</th><th>SDK<br/>转化数据</th></tr></thead><tbody><tr><td>展示 (1)</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>点击 (1)</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td colspan="6">(1) 点击和曝光数据由非 SRN 渠道提供。SRN 不提供此类数据。 SRN不提供此类信息。</td></tr></tbody></table>

<div id="user-acquisition-reports-by-tool" />

#### 各报告工具的用户获取报告

| Report | 数据导出 | Pull API | Data Locker | Push API | SDK转化数据 |
| --- | --- | --- | --- | --- | --- |
| 新增激活 | ✓ | ✓ | ✓ | ✓ | ✓ |
| 会话 | - | - | ✓ | - | - |
| In-app events（应用内事件） | ✓ | ✓ | ✓ | ✓ | - |
| 卸载 | ✓ | ✓ | ✓ | - | - |

<div id="retargeting-raw-data-reports-by-tool" />

#### 各报告工具的再营销原始数据报告

<table><thead><tr><th>Report</th><th>数据导出</th><th>Pull API</th><th>Data Locker</th><th>Push API</th><th>SDK<br/>转化数据</th></tr></thead><tbody><tr><td>点击 (1)</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>转化（再归因 + 再互动）</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td></tr><tr><td>展示 (1)</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>会话</td><td>-</td><td>-</td><td><span>✓</span></td><td>-</td><td>-</td></tr><tr><td>In-app events（应用内事件）	</td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td><span>✓</span></td><td>-</td></tr><tr><td colspan="6">(1) 点击和曝光数据由非 SRN 渠道提供。SRN 不提供此类数据。 SRN不提供此类信息。</td></tr></tbody></table>

</Accordion>

<div id="faq" />

<Accordion title="常见问题">

| 详情 |
| --- |
| **各种时间戳之间有什么区别？**<br /><br />时间戳在所有报告中是通用的，因此不同报告之间才能够互相合并。因此不同报告才能互相合并。<br /><br />下列时间戳是较为重要的：<ul><li>**广告触达时间**：用户与广告互动的时间。</li><li>**激活时间**：应用首次打开的时间。</li><li>**事件时间**：事件发生的时间。</li></ul>需注意：<ul><li>在激活报告中，激活时间与事件时间相同。</li><li>在应用内事件报告中，激活时间与事件时间不同。两者之间的时间差可以反映应用打开到用户与应用互动之间经过的时间。两者之间的时间差为用户从打开应用到与应用互动之间的时间。</li></ul> |
| **contributor（助攻）字段有什么意义？**<br /><br />助攻字段会列出助攻媒体渠道，有时也称为 <Anchor target="_blank" href="/marketers/zh/docs/measure-assisted-installs#assisted-installs-reporting">Assisted Installs</Anchor>。在 Protect360 中，该字段也用于<Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports#被劫持的激活归因更正">校正被劫持的激活归因</Anchor>。 |
| **什么是关键词字段？为什么不是所有的非自然激活都有关键词字段？**<br /><br />归因到 Google Ads 或 Apple Ads 的激活才会包含与带来激活的广告相关联的关键词或关键词 ID。 |

</Accordion>

<div id="install-report-tips" />

<Accordion title="激活报告使用贴士">

**了解用户路径**

用户路径是指用户在达成目标行为（如购买产品或订购机票）前所经历的一系列环节。用户路径是指用户在达成目标行为（如购买产品或订购机票）前所经历的一系列步骤。分析用户路径的目的在于了解用户在应用中的行为、活跃程度，以及在特定时间段内带来的价值。

您可以借助 AppsFlyer ID 识别并追踪用户路径。该 ID 是每个设备每次安装应用时生成的，并在用户的整个生命周期内（从激活到卸载）保持不变。即使用户重置设备 ID，该 ID 也不会改变。该ID是每个设备每次安装应用时生成的，并在用户的生命周期中（从激活到卸载）保持不变，即使用户重置设备ID也不会改变AppsFlyer ID。

由于激活报告和应用内事件报告的结构相同，因此可以合并成一个报告。由于激活报告和应用内事件报告的结构相同，因此可以将二者合并为一份报告。在合并后的报告中，您可以按 AppsFlyer ID 和 Customer User ID（如果可用）进行汇总和筛选，以分析用户路径。

> 📄 **实例**
>
> #### <span id="engaged-userstrong"></span>活跃用户——强互动
>
> * 某用户在8月20日09:31激活应用。
> * 合并报告显示该用户在8月20日10:31、8月22日15:22以及8月25日16:47分别完成了购买事件。
> * 基于此信息，我们可以判断该用户是活跃用户，由此可以判断该用户是活跃用户：该用户在打开应用一小时后便完成了购买，并在激活后的几天内持续产生购买行为。
>
> #### <span id="engaged-userweak"></span>活跃用户——若互动
>
> * 某用户在7月30日激活应用。合并报告显示，该用户在 8 月 15 日将一件商品加入购物车，但此后没有发生购买事件。
> * 基于此信息，可推测该用户正在犹豫是否要下单，因此您可以通过其加购的商品对其进行再营销。
>
> #### <span id="analyzing-the-user-journey-for-campaign-optimization"></span>分析用户路径可推动投放优化
>
> * 某旅游应用的拉新（UA）经理下载了激活报告和应用内事件报告，并将两个报告合并。
> * 然后他通过AppsFlyer ID筛选或汇总报告中的数据，以查看用户在应用中的链路。
> * 这位经理发现某个用户（通过AppsFlyer识别）在12个月前下载了应用，并在激活后的数天内订购了一张机票。
> * 随后，该用户浏览了几个特价机票，但并未完成任何预订。 UA经理继续往下看报告，发现有很多用户都有相似的行为，于是决定深入调查该现象。
> * 他们发现，这些用户大多来自**媒体渠道 C**上投放的**营销活动 B**中的**广告 A**。这则广告和该营销活动的目标受众是计划前往某一特定目的地的用户。
> * 通过分析用户路径，这位经理找出了用户与应用互动不足的原因，可能是因为该广告系列的内容太具体、受众面太窄了。

</Accordion>

<div id="feature-reports" />

## 功能报告

与平台其他功能相关的可用报告如下：

* <Anchor target="_blank" href="/marketers/zh/docs/roi360-guide-ad-revenue-attribution#ad-revenue-raw-data">广告变现收入</Anchor>
* <Anchor target="_blank" href="/marketers/zh/docs/incrementality-for-remarketing-overview#原始数据报告">增量</Anchor>
* <Anchor target="_blank" href="/marketers/zh/docs/skan-raw-data-reports">SKAdNetwork 归因模型</Anchor>

<div id="postbacks" />

<Accordion title="数据回传">

使用回传报告查看发送给广告平台的数据副本，例如用于调查数据差异等问题。这些报告仅作参考，并非与广告平台对接时必须配置的内容。从而考察数据差异等事项。这些报告仅作参考，并非与广告平台对接时必须配置的内容。

* 该报告包含以下内容：
  * 向获得归因的媒体渠道发送的回传数据副本
  * <Anchor target="_blank" href="/marketers/zh/docs/raw-data-field-dictionary">原始数据字段</Anchor>及其他字段的具体说明请见本节。
* 该报告不包含以下内容：
  * SRN激活。
  * 与 Meta Ads、X Ads 和 Apple Ads 相关的应用内事件。
  * 未归因的渠道回传。未归因的渠道回传。详见<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">归因给任意渠道或自然量的事件</Anchor>。
  * 自然用户。自然用户。详见<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#default-postbacks">自然激活相关说明</Anchor>。
* 从2021年3月起，该报告会根据相关广告平台的Advanced Privacy（高级隐私保护）设置来填充字段。也就是说，Advanced Privacy处于启用状态时，用户标识符等字段不填充。从 2021 年 3 月起，该报告会根据相关广告平台的 Advanced Privacy（高级隐私保护）设置来填充字段，也就是说，当 Advanced Privacy 处于启用状态时，用户标识符等字段不会被填充。详见<Anchor target="_blank" href="/partners/zh/docs/advanced-privacy-guide-postback-macros-for-ad-networks#advanced-privacy-postback-specification">广告平台的 Advanced Privacy 回传规范</Anchor>。
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_app-id-postbacks-v5">通过Pull API获取回传报告</Anchor>

<div id="postback-reports-available-via-the-export-data-page-and-pull-api" />

#### 回传报告（通过导出数据或Pull API拉取）

| 报告主题 | 回传给渠道的事件 |
| --- | --- |
| 新增激活 | 非自然（UA）激活 |
| In-app events（应用内事件） | 非自然安装应用内事件 |
| 再营销转化回传 | 再营销（再互动与再归因） |
| 再营销应用内事件 | 再营销应用内事件 |

<div id="additional-fields-in-postback-reports" />

#### 回传报告中的其他字段

| 字段 | 备注说明 |
| --- | --- |
| Postback URL（回传链接） | 收入等一部分值可能不会出现在对应的字段中，但您仍可以在 **回传** URL 中看到这些数据。 |
| Postback method（回传方式） |  |
| Postback HTTP response code（回传HTTP响应代码） | 200：确认广告平台已接收到回传 |
| Postback error message（回传报错消息） |  |

</Accordion>

<div id="protect360-fraud-and-validation-rules" />

<Accordion title="Protect360防作弊及验证规则">

* 参阅 <Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports">Protect360</Anchor> 和 <Anchor target="_blank" href="/marketers/zh/docs/implement-validation-rules-to-prevent-fraud#outcomes">验证规则</Anchor>原始数据报告
* 广告平台和代理需要获得广告主的<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#access-protect360-dashboard-raw-data">授权</Anchor>，才能访问 Protect360 和验证规则报告

**请按以下步骤向对接渠道开放Protect360的权限：**

1. 前往 **协作**> **活跃对接**。
2. 选择相关的对接渠道。
3. 在**授权**选项卡中，打开**通过 API 访问您的 Protect360 数据面板 & 原始数据**。
4. 如需授予应用内事件（CPA）数据面板的访问权限，请开启**访问汇总应用内事件数据**。

</Accordion>

<div id="see-also" />

> 📄 **另请参阅**
>
> * <Anchor target="_blank" href="/marketers/zh/docs/aggregated-and-analytics-reporting-overview">汇总报告和分析工具</Anchor>

<div data-zendesk-anchors="raw-data-reporting%E2%80%94tools-and-reports=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E7%9A%84%E4%B8%8A%E6%8A%A5---%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%8A%A5%E5%91%8A h_01HE7SRDXQ9TR0CRB2JC9XCQE2=%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E7%9A%84%E4%B8%8A%E6%8A%A5---%E5%B7%A5%E5%85%B7%E4%B8%8E%E6%8A%A5%E5%91%8A h_01HE7SRDXQQJFMV9EJKPY34D00=%E6%8F%90%E7%A4%BA reporting-tools%E2%80%94characteristics-and-features=reporting-tools-characteristics-and-features h_01HE7SRDXQFJGMY05K1SV4TF63=reporting-tools-characteristics-and-features reporting-tools=%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7 h_01HE7SRDXQ647XRQ8QVMPGH43B=%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7 tool-limitations=%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%B1%80%E9%99%90%E6%80%A7 h_01HE7SRDXQWQAKR0G6CNKC5AMT=%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%B1%80%E9%99%90%E6%80%A7 integration-considerations=%E5%AF%B9%E6%8E%A5%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9 h_01HE7SRDXQN3HSMGAPBAX9S3MB=%E5%AF%B9%E6%8E%A5%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9 h_01HE7SRDXQRPD8MHC8M5916HTQ=report-fields user-journey-raw-data-field-groups=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%AD%97%E6%AE%B5%E5%88%86%E7%BB%84 h_01HE7SRDXQMGQEG1QWGWEESQER=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E5%AD%97%E6%AE%B5%E5%88%86%E7%BB%84 user-journey-reports=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E6%8A%A5%E5%91%8A h_01HE7SRDXQZ50WMKCMYHZM7D92=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E6%8A%A5%E5%91%8A h_01HE7SRDXQFN0P9QK8SKAZKVKP=user-journey-basics h_01HE7SRDXRS2B12Z67MYMH0QN9=user-journey-report-availability user-journey-reports::d286e1f5=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E6%8A%A5%E5%91%8A-1 h_01HE7SRDXR7YQGWN4FNDXMNMX8=%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E6%8A%A5%E5%91%8A-1 h_01HE7SRDXRK6G27SDFK3CGDCRC=user-journey-report-descriptions clicks-and-impressions=%E7%82%B9%E5%87%BB%E6%AC%A1%E6%95%B0%E5%92%8C%E5%B1%95%E7%A4%BA%E6%AC%A1%E6%95%B0 h_01HE7SRDXRC9YKZ0P9ED0218SJ=%E7%82%B9%E5%87%BB%E6%AC%A1%E6%95%B0%E5%92%8C%E5%B1%95%E7%A4%BA%E6%AC%A1%E6%95%B0 installs-and-retargeting-conversions=%E6%BF%80%E6%B4%BB%E5%92%8C%E5%86%8D%E8%90%A5%E9%94%80%E8%BD%AC%E5%8C%96 h_01HE7SRDXRN60XE5BSDQY28N71=%E6%BF%80%E6%B4%BB%E5%92%8C%E5%86%8D%E8%90%A5%E9%94%80%E8%BD%AC%E5%8C%96 inapp-events=in-app-events%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 h_01HE7SRDXR3ZT39EDNW4MVZZTX=in-app-events%E5%BA%94%E7%94%A8%E5%86%85%E4%BA%8B%E4%BB%B6 sessions=%E4%BC%9A%E8%AF%9D h_01HE7SRDXRY05XQCMZE6YPXGWQ=%E4%BC%9A%E8%AF%9D uninstalls=%E5%8D%B8%E8%BD%BD h_01HE7SRDXRA7ESDD4ME51WWBPR=%E5%8D%B8%E8%BD%BD h_01HE7SRDXRZYNFGK4CNP4VPAE0=user-journey-report-availability-per-tool ad-engagement-report-by-tool=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%B9%BF%E5%91%8A%E4%BA%92%E5%8A%A8%E6%8A%A5%E5%91%8A h_01HE7SRDXR171M74HMQBZJ2E8R=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%B9%BF%E5%91%8A%E4%BA%92%E5%8A%A8%E6%8A%A5%E5%91%8A user-acquisition-reports-by-tool=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E7%94%A8%E6%88%B7%E8%8E%B7%E5%8F%96%E6%8A%A5%E5%91%8A h_01HE7SRDXRMGEP5QB452ZKQ8X7=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E7%94%A8%E6%88%B7%E8%8E%B7%E5%8F%96%E6%8A%A5%E5%91%8A retargeting-raw-data-reports-by-tool=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%86%8D%E8%90%A5%E9%94%80%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A h_01HE7SRDXRXR4J3HTMYW2P233Y=%E5%90%84%E6%8A%A5%E5%91%8A%E5%B7%A5%E5%85%B7%E7%9A%84%E5%86%8D%E8%90%A5%E9%94%80%E5%8E%9F%E5%A7%8B%E6%95%B0%E6%8D%AE%E6%8A%A5%E5%91%8A h_01HE7SRDXRWW3JKNESSN2QA4DV=faq h_01HE7SRDXR61K28JGA8944D6HV=install-report-tips h_01HE7SRDXRKFR2WYGNF317CTRX=%E5%AE%9E%E4%BE%8B engaged-user%E2%80%94strong=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7%E5%BC%BA%E4%BA%92%E5%8A%A8 h_01HE7SRDXRW0CWHGQV75VF66DC=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7%E5%BC%BA%E4%BA%92%E5%8A%A8 engaged-user%E2%80%94weak=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7%E8%8B%A5%E4%BA%92%E5%8A%A8 h_01HE7SRDXRNMDZEJQ32665T14F=%E6%B4%BB%E8%B7%83%E7%94%A8%E6%88%B7%E8%8B%A5%E4%BA%92%E5%8A%A8 analyzing-the-user-journey-for-campaign-optimization=%E5%88%86%E6%9E%90%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E5%8F%AF%E6%8E%A8%E5%8A%A8%E6%8A%95%E6%94%BE%E4%BC%98%E5%8C%96 h_01HE7SRDXRRET0YN4Q8WYMENSR=%E5%88%86%E6%9E%90%E7%94%A8%E6%88%B7%E8%B7%AF%E5%BE%84%E5%8F%AF%E6%8E%A8%E5%8A%A8%E6%8A%95%E6%94%BE%E4%BC%98%E5%8C%96 feature-reports=%E5%8A%9F%E8%83%BD%E6%8A%A5%E5%91%8A h_01HE7SRDXSVAHKBYQK0C71K6AR=%E5%8A%9F%E8%83%BD%E6%8A%A5%E5%91%8A h_01HE7SRDXSFWMVY61NBYFQ4XSM=postbacks postback-reports-available-via-the-export-data-page-and-pull-api=%E5%9B%9E%E4%BC%A0%E6%8A%A5%E5%91%8A%E9%80%9A%E8%BF%87%E5%AF%BC%E5%87%BA%E6%95%B0%E6%8D%AE%E6%88%96pull-api%E6%8B%89%E5%8F%96 h_01HE7SRDXS6T4M4CRQN0ZTJETR=%E5%9B%9E%E4%BC%A0%E6%8A%A5%E5%91%8A%E9%80%9A%E8%BF%87%E5%AF%BC%E5%87%BA%E6%95%B0%E6%8D%AE%E6%88%96pull-api%E6%8B%89%E5%8F%96 additional-fields-in-postback-reports=%E5%9B%9E%E4%BC%A0%E6%8A%A5%E5%91%8A%E4%B8%AD%E7%9A%84%E5%85%B6%E4%BB%96%E5%AD%97%E6%AE%B5 h_01HE7SRDXSYBDG0H2QEYBFWSRH=%E5%9B%9E%E4%BC%A0%E6%8A%A5%E5%91%8A%E4%B8%AD%E7%9A%84%E5%85%B6%E4%BB%96%E5%AD%97%E6%AE%B5 h_01HE7SRDXS8K4MB76WVBCBHASQ=protect360-fraud-and-validation-rules h_01HE7ST20N8ZBFNY2QXW5G44A1=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
