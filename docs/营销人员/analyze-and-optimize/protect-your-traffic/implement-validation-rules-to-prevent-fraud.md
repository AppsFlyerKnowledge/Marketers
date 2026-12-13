---
title: 实施验证规则以防止作弊
metadata:
  keywords:
    - Advertisers
    - validation rule
    - Marketers
    - Protect360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2017-09-14T14:43:46Z'
  edited_at: '2026-11-22T11:38:55Z'
  id: 115004703926
  locale: zh-cn
  section: Protect your traffic
  section_id: 6551015912465
  url: https://support.appsflyer.com/hc/zh-cn/articles/115004703926
---
> **At a glance:** 验证规则可针对广告系列定向错误和作弊提供一层自定义防护。这些规则使应用所有者能够控制哪些激活和应用内事件归因会被屏蔽，或归因至最后一个有效来源。

<Image align="center" alt="5906_animation-750x330__1_.gif" src="https://files.readme.io/2a5fbee83bdbc342c744f8079b743f06cb3205697bd9caa183593c411ae03d08-360014483338.gif" />

<div id="overview" />

## 数据总览

* 验证规则在规则生成器中定义，使用自定义条件和逻辑来筛选并选择要保留或屏蔽的应用激活或应用内事件归因。
* 这些规则以一系列参数为基础，适用于下列各种使用场景：
  * 广告系列中不符合定向条件的激活（例如地理位置或操作系统版本不匹配）
  * 不符合与广告平台签订的广告订单要求的激活
  * 被作弊广告平台劫持的激活
  * 由机器人作弊、模拟器或设备农场发送的虚假激活或应用内事件
* 针对应用内事件定义的规则，仅对与此前未被屏蔽的激活相关联的应用内事件生效。
* 如果规则中包含某个广告平台，该平台的人员可以查看这条规则（但无法看到规则中包含的其他广告平台）。这有助于提高透明度，并帮助广告平台更好地了解其所提供流量的表现。
* 规则实时运行，并立即采取行动。请在 [规则结果](/docs/implement-validation-rules-to-prevent-fraud#outcomes) 部分了解更多。
* 标记模式可让您先使用实时流量测试验证规则，再屏蔽归因。将规则设为「已标记」后，AppsFlyer 会标记符合规则条件的激活和应用内事件，以供报告和分析，但不会影响归因。在将规则状态更改为「已实施」之前，请使用标记模式监控规则的运行情况、识别可能的误判，并确认规则的影响。请参阅 [VR 标记模式](/docs/implement-validation-rules-to-prevent-fraud#view-validation-rule-impact)，了解更多。
* 除了使用 Protect360 自动检测和屏蔽作弊，<Anchor target="_blank" href="/marketers/zh/docs/protect360-anti-fraud-guide">Protect360</Anchor> 客户还可以使用其他验证规则选项。这些条件有助于检测激活劫持、虚假激活和虚假应用内事件等多种作弊类型。  
  **注意**：验证规则仅验证未被 Protect360 识别为作弊的激活/应用内事件。

<Accordion title="验证结果">

* 对于激活： 根据所选操作，验证规则要么屏蔽归因并将其修正为上一个有效媒体渠道，要么完全屏蔽归因。
* 对于应用内事件：验证规则会屏蔽应用内事件的归因。
* 详见下表所列的验证规则屏蔽类型及其结果。

<table><thead><tr><th> </th><th>拦截类型</th><th>描述</th><th>激活数据的呈现位置</th><th>后续的应用内事件</th></tr></thead><tbody><tr><td rowspan="2"><strong>新增激活</strong></td><td>屏蔽归因，并纠正到上一个有效媒体渠道</td><td><ul><li><span>适用于您认为激活真实，但根据设定条件决定是否应归因到相应来源的情况。</span></li><li><span>归因会被纠正，激活将归因到上一个有效媒体渠道。</span></li><li><span>如果未识别到有效媒体渠道，激活会被标记为自然激活。</span></li></ul></td><td><ul><li>在 AppsFlyer 数据面板和原始数据报告中显示为常规激活（归因到上一个有效媒体渠道）</li><li>购买了 Protect360 高阶付费套餐的广告主：<ul><li><a href="./protect360-dashboard#激活假量面板" target="_blank">Protect 360 激活面板</a></li><li>Protect360 激活原始数据报告（<span>包含被拦截的媒体渠道）</span> </li></ul></li><li>未购买 Protect360 高阶付费套餐的广告主：<ul><li>Protect360 激活原始数据报告（<span>包含被拦截的媒体渠道）</span> </li></ul></li></ul></td><td><ul><li>归因结果与纠正归因后的激活相同</li><li>Protect360 高阶付费套餐可提供下列数据：<ul><li>AppsFlyer 数据面板和报告中显示为常规应用内事件，并带有纠正后的归因结果</li><li>在 Protect360 应用内事件数据面板和 Protect360 已拦截应用内事件原始数据报告中显示被拦截的媒体渠道</li></ul></li></ul></td></tr><tr><td>将激活标记为无效，不进行归因</td><td><ul><li><span>适用于根据规则条件被判定为无效且视为虚假的激活。</span></li><li><span>相关激活的归因会被彻底阻断（即不会归为非自然量也不会归为自然量）</span></li></ul></td><td><ul><li>购买了 Protect360 高阶付费套餐的广告主：<ul><li><a href="./protect360-dashboard#激活假量面板" target="_blank">Protect360 激活面板</a></li><li>Protect360 激活原始数据报告（<span>包含被屏蔽的媒体渠道</span>） </li></ul></li><li>未购买 Protect360 高阶付费套餐的广告主：<ul><li>Protect360 激活原始数据报告（<span>包含被屏蔽的媒体渠道</span>） </li></ul></li></ul></td><td><ul><li><span>已拦截的激活</span></li><li><span>已购买 Protect360 高阶付费套餐的广告主可在 Protect360 的应用内事件面板和已拦截的应用内事件原始数据报告中查看该数据</span></li></ul></td></tr><tr><td rowspan="2"><strong>In-app events（应用内事件）	</strong></td><td>阻断归因 </td><td><ul><li><span>适用于根据指定规则的条件被判定为假量的无效应用内事件</span></li></ul></td><td><ul><li> <span>购买了 Protect360 高阶付费套餐的广告主：</span><ul><li><a href="./protect360-dashboard#应用内事件控制面板" target="_blank">Protect360 的应用内事件面板</a></li><li>Protect360 应用内事件原始数据报告</li></ul></li><li>未购买 Protect360 高级套餐：不适用</li></ul></td><td><ul><li> <span>购买 Protect360 高级套餐后，可在 Protect360 的 </span><a href="./protect360-dashboard#应用内事件控制面板" target="_blank"><span>IAE 数据面板</span></a><span>和被屏蔽的应用内事件原始数据报告中查看相关数据</span> </li></ul></td></tr><tr><td>从 AppsFlyer 中彻底删除相关事件</td><td><ul><li><span>如果您对于某些应用内事件完全不需要任何数据，建议使用该选项</span></li><li><span>AppsFlyer 完全不会记录这些事件。 </span></li></ul></td><td><span></span></td><td><span></span></td></tr></tbody></table>

* 广告平台和代理只有获得广告主授予的必要<Anchor target="_blank" href="/marketers/zh/docs/raw-data-reporting-overview#protect360-fraud-and-validation-rules">权限</Anchor>后，才能查看数据。
* 当激活归因被实时屏蔽或归因至有效媒体渠道时，系统会立即向被拦截的广告平台发送拒绝回传，以简化您的对账流程。 AppsFlyer 阻断当前渠道的归因并将流量归到上一个有效渠道时，也会向获得归因的广告平台发送回传。
* 当应用内事件归因被屏蔽时，系统会立即向被拦截的广告平台发送拒绝回传。  
  **注意**：
  * 我们仅向已与 AppsFlyer 对接的广告平台发送回传。
  * 您可以通过导出数据页获取这些回传及拦截回传报告。
  * 了解更多<Anchor target="_blank" href="/marketers/zh/docs/set-up-an-integrated-partner#g-in-app-event-postback-configuration">回传</Anchor>和<Anchor target="_blank" href="/partners/zh/docs/rejected-attribution-postbacks-to-integrated-partners">被拒绝的回传</Anchor>相关信息。
* 激活和应用内事件的归因屏蔽，仅影响数据在 AppsFlyer 中的呈现方式和位置。不会影响终端用户对相关应用的使用。
  * 如有需要，您可以使用<Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports">被屏蔽的激活和应用内事件原始数据报告</Anchor>（可通过导出、Pull API 和 Data Locker 获取），获取待停用的应用用户列表。
* 被拦截的激活/应用内事件报告以及拦截回传的拦截原因一栏中会列出拦截相关激活/事件时所使用的规则。如果存在多条规则，请参阅[多规则](/docs/implement-validation-rules-to-prevent-fraud#multiple-rules)部分。
  * 如果相关激活/应用内事件被 Protect360 的防作弊引擎拦截，则即使有适用的验证规则，报告中仍会呈现 Protect360 的拦截原因。
* 由于 <Anchor target="_blank" href="/marketers/zh/docs/meta-ads-discrepancies">Meta ads</Anchor> 和 <Anchor target="_blank" href="/marketers/zh/docs/google-ads-adwords-faq-and-discrepancies">Google Adwords</Anchor> 等 SRN 使用各自的逻辑验证激活，验证规则可能导致 AppsFlyer 与这些平台的报告数据出现差异。

</Accordion>

<Accordion title="多规则并行">

* 多条验证规则可以同时应用于同一个激活/应用内事件。就会出现多条验证规则同时对同一个激活/事件生效的情况。
* 如果某个激活/事件不符合任何一条规则的条件，则会被判定为无效。
* 在原始数据报告和被拒绝的回传中，**block reason value** 字段包含所有将该激活或应用内事件判定为无效的规则名称。
* 多规则并行时，各规则的执行顺序按其拦截类型排列，具体如下：

| 规则/拦截类型 | 执行顺序 |
| --- | --- |
| 拦截激活 | 随机 |
| 阻断归因 | 随机 |
| 拦截应用内事件 | 随机 |
| 从 AppsFlyer 中彻底删除 | 已从 AppsFlyer 中移除。并忽略其他规则。 |
| 拦截激活及阻断归因 | <ol><li>激活拦截规则（顺序随机）</li><li>归因阻断规则（顺序随机）</li></ol> |
| 使用 Protect360 引擎和验证规则拦截激活和阻断归因 | <ol><li>由 Protect360 引擎拦截激活</li><li>根据验证规则拦截激活</li><li>由 Protect360 引擎阻断归因</li><li>根据验证规则阻断归因</li></ol> |
| 使用 Protect360 引擎和验证规则拦截应用内事件 | <ol><li>由 Protect360 引擎拦截事件</li><li>根据验证规则拦截事件</li></ol> |

</Accordion>

<div id="rule-builder" />

## 规则配置界面

规则生成器界面专为交互式规则构建而设计。<strong>提示！</strong>建议您在细读本文前先探索一下规则配置界面中的各种选项，熟悉其中的内容。

<div id="use-categorized-dimensions" />

### 使用分类维度

添加规则条件时，系统会将参数按类别分组，以便于规则设置。系统会根据所选事件类型和您的账户权限显示类别和参数。

您可以同时在所有类别中进行搜索。匹配的类别会自动展开。

与所选事件类型无关或不在您权限范围内的参数会被隐藏。

| 品类 | 参数说明 |
| --- | --- |
| 广告系列 & 来源 | 媒体渠道、广告系列、广告系列 ID、站点 ID、广告组名称、广告组 ID、广告 ID、AF Sub 1-5 |
| 地理位置 & 设备 | 地理位置、平台、操作系统版本、设备型号、运营商、用户代理 |
| 归因 | CTIT、回溯天数、回溯小时数、归因触点类型 |
| 身份 | 客户用户 ID、IDFA、广告主 ID、IP 地址 |
| 应用 & SDK | 应用版本、SDK 版本、安装器/商店、自定义安装器/商店、是否预装、是否为深度链接 |
| 终端用户活动 | 事件名称、事件值、从激活到事件的时间、事件来源、货币、收入 |
| 互动 | 交互 |

<Image align="center" alt="New Validation Rule page.jpg" src="https://files.readme.io/23875c647c24226c09f5aa2f4dbb85264f95b09e867a053ee55bc2d3ebbc9895-21855980276753.png" />

规则配置界面中包含以下几个板块：

| 部分 | 备注说明 |
| --- | --- |
| 通用信息 | <ul><li>**规则名称 -** 输入新规则的名称。</li><li>**规则类型 -** 选择规则类型：**实时**或**归因后**。</li><li>**事件** - 选择规则适用的事件类型：**激活**或**应用内事件**。</li><li>**应用选择 -** 选择 **选定的应用**，或 **所有应用。**<ul><li>如果选择**选定的应用**：<br />**选择应用 -** 选择规则适用的应用：账户中的单个应用、多个应用或所有应用。</li><li>如果选择**所有应用**：<br />可勾选**包含未来新增应用 -** 允许将未来新增的应用纳入此规则中。</li></ul></li></ul>这里的选择会影响后续部分（代理、媒体渠道、广告系列等）中的可用选项<br /><br /><br /><br />**备注**<br />应用版本只能包含数字。如 2.2.1<br /><br />请注意：<br /><br />数值型应用版本（例如 2.2.1）支持所有运算符（等于、大于、小于等）。<br /><br />如果应用版本为自定义文本（例如 version123 或 our\_latest\_version），仅可使用“等于”或“不等于”运算符；“大于”或“小于”将不适用。 |
| 流量来源 | 设定这条规则所适用的流量。[另请参见 Protect360 来源选项](/docs/implement-validation-rules-to-prevent-fraud#protect360-install-and-inapp-event-sources) |
| 条件 | 选择拦截“符合”或“不符合”指定条件的激活/应用内事件。<ul><li>**符合条件 -** 对于符合指定条件的所有激活/应用内事件，AppsFlyer 会阻断其归因，并执行您在下方选择的操作。</li><li>**不符合条件 -** 对于不符合以下条件的激活或应用内事件，AppsFlyer 会屏蔽其归因；其余所有激活或应用内事件将按您在下方选择的操作处理。</li></ul>另请参见适用于 [激活](/docs/implement-validation-rules-to-prevent-fraud#protect360-install-conditions) 和 [应用内事件](/docs/implement-validation-rules-to-prevent-fraud#protect360-inapp-event-conditions)的 Protect360 条件。 |
| 指导实践 | 对于符合指定条件的激活，设置 AppsFlyer 的处理方式：<ul><li>**将这些激活标记为无效，并不对其进行归因**。激活数据不会出现在 Protect360 以外的 AppsFlyer 数据面板和报告中。</li><li>**阻断归因并更正为上一个有效媒体渠道**。如果未发现有效渠道，则相关激活会被判定为自然量。</li></ul>对于符合指定条件的应用内事件，设置 AppsFlyer 的处理方式：<ul><li>**阻断归因，但在 Protect360 数据中显示**。相关事件不会被归因，但会出现在 Protect360 的面板和原始数据报告中。</li><li>**从 AppsFlyer 删除**。相关事件完全不会显示在 AppsFlyer 平台中。</li></ul>详情请参阅[验证结果](/docs/implement-validation-rules-to-prevent-fraud#outcomes)。 |

<div id="validation-rule-examples" />

## 验证规则示例

<Accordion title="激活来源">

在**来源** 部分，您可以定义规则所适用的激活流量来源。

主要有三个选项：

* **所有流量：** 包括自然流量和非自然流量的激活。来源信息不可用于自然激活。此选项涵盖所有媒体渠道，包括未来新增的媒体渠道。  
  *示例*：将规则应用于应用版本低于 X 的所有流量。
* **非自然流量（全部）：** 适用于所有代理商和非代理商的非自然流量来源，包括日后新增的来源。  
  *示例*：屏蔽来自某个地理位置的非自然流量，前提是您未在该地理位置运行获客或再营销广告。
* **非自然流量（指定）：** 仅将规则应用于特定代理商或媒体渠道。编辑规则时，您必须手动选择或添加媒体渠道。  
  *示例*：如果某个媒体渠道的激活 CTIT 超过 X 天，则屏蔽这些激活。

Protect360 客户还可以使用针对[激活](/docs/implement-validation-rules-to-prevent-fraud#protect360-install-and-inapp-event-sources)和[应用内事件](/docs/implement-validation-rules-to-prevent-fraud#protect360-inapp-event-conditions)的其他来源选项。

<table><thead><tr><th>字段</th><th>Operator（运算符）</th><th>值</th><th>备注说明</th></tr></thead><tbody><tr><td>代理</td><td><ul><li>In（在列表中）</li></ul></td><td><ul><li>代理商和非代理商流量</li><li>非代理流量</li><li>透明代理（在下拉菜单中选择）</li></ul></td><td><p><span>透明代理：</span></p><ul><li>这类代理会共享其媒体渠道信息。</li><li>如果相关代理仅针对部分指定应用共享数据，则会显示在不透明代理的列表中。</li><li>所有代理都必须共享其媒体渠道。&lt;/li&gt;&lt;li&gt;仅针对您所选的部分应用共享媒体渠道的代理会显示在「透明代理」菜单中。&lt;/li&gt;&lt;/ul&gt;</li></ul></td></tr><tr><td>Media source（媒体渠道）</td><td><ul><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>包含</span></li><li><span>Doesn't contain（不包含）</span></li><li><span>以…开头</span></li><li><span>结尾是</span></li><li> <span>Matches regular expression（匹配正则表达式）</span><span></span> </li></ul></td><td><ul><li><span>搜索所需的值。</span></li><li><span>从菜单中选择所需值。</span></li><li><span>输入自定义文本（用于未出现在搜索结果中的值）。</span></li></ul></td><td rowspan="6"><ul><li> <span>菜单中的选项取决于：</span><ul><li>选定的应用和代理。</li><li>按过去 30 天内的流量高低排序。</li></ul></li><li><span>输入的自定义文本必须与原始数据中的名称完全一致。</span></li></ul></td></tr><tr><td>广告活动</td><td rowspan="5"><ul><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>包含</span></li><li><span>Doesn't contain（不包含）</span></li><li><span>以…开头</span></li><li><span>结尾是</span></li><li><span>Is empty（是空值）</span></li><li><span>Isn't empty（不是空值）</span></li><li><span>Matches regular expression（匹配正则表达式）</span></li></ul></td><td><ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul></td></tr><tr><td>广告系列 ID</td><td rowspan="4"><ul><li><span>仅支持输入自定义文本。</span></li><li><span>可以添加多个值，以空格分隔。</span></li></ul></td></tr><tr><td>广告 ID</td></tr><tr><td>广告组 ID</td></tr><tr><td>广告组名称</td></tr></tbody></table>

</Accordion>

<Accordion title="激活条件">

您可以在**条件**部分中设置判定条件，以便针对符合条件的激活阻断归因，或将其归因到上一个有效渠道。

每一条规则下都可以添加多个条件和条件组合。

下表列出了设置条件时可用的维度、运算符和值。

<div id="bulk-upload" />

#### 批量上传

如果条件支持**在列表中**或**不在列表中**运算符，选择相应运算符后，您可以在添加新项时上传 CSV 文件，批量添加新项。

操作步骤：

1. 选择支持**在列表中**或**不在列表中** 运算符的条件。
2. 从运算符下拉菜单中选择**在列表中**或**不在列表中** 。
3. 在**添加新项**框中，选择**上传 CSV 文件**选项。

注意：CSV 文件最多可包含 17K 个值。

Protect360 客户还可以使用针对[激活](/docs/implement-validation-rules-to-prevent-fraud#protect360-install-conditions)和[应用内事件](/docs/implement-validation-rules-to-prevent-fraud#protect360-inapp-event-conditions)的其他条件选项。

<table><thead><tr><th><span>条件</span></th><th><span>Operator（运算符）</span></th><th><span>值</span></th><th><span>备注说明</span></th></tr></thead><tbody><tr><td><span>广告活动</span></td><td rowspan="6"><ul><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>Doesn't contain（不包含）</span></li><li><span>包含</span></li><li><span>以…开头</span></li><li><span>结尾是</span></li><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Matches regular expression（匹配正则表达式）</span></li><li><span>Is empty（是空值）</span></li><li><span>Isn't empty（不是空值）</span></li></ul></td><td><ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul></td><td rowspan="11"><ul><li> <span>菜单中的选项取决于：</span><ul><li>选定的应用和代理。</li><li>按过去 30 天内的频次排序。</li></ul></li><li><span>输入的自定义文本必须与原始数据中的名称完全一致。</span></li></ul></td></tr><tr><td><span>广告系列 ID</span></td><td rowspan="5"><ul><li><span>仅支持输入自定义文本。</span></li><li><span>可以添加多个值，以空格分隔。</span></li></ul></td></tr><tr><td><span>广告 ID</span></td></tr><tr><td><span>广告组 ID</span></td></tr><tr><td><span>广告组名称</span></td></tr><tr><td><span>设备类型</span></td></tr><tr><td><span>地理位置</span></td><td rowspan="3"><ul><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li></ul></td><td><ul><li><span>搜索所需值（按国家名称、国家代码、州或城市搜索）。</span></li><li><span>从菜单中选择所需值。</span></li></ul></td></tr><tr><td><span>系统平台（Platform）</span></td><td><span>从菜单中选择所需值。</span></td></tr><tr><td><span>币种</span></td><td><p>仅货币。可能出现的值为：</p><p>USD, NZD, SGD, IMP, ANG, MNT, BIF, BBD, HUF, ERN, AZN, AOA, PYG, MYR, GYD, VUV, SLL', FKP, DJF, GNF, LVL, MMK, MRO, RSD, CLF, XDR, ZAR, TND, PHP, KGS, XPD, RON, RUB, KMF, SCR, GIP, TRY, JEP, UYU, XCD, FJD, GHS, MVR, AWG, UGX, TOP, CVE, MKD, COP, CUC, GTQ, KZT, MXN, MGA, AUD, BDT, ISK, KRW, DZD, GGP, OMR, ZMW, MOP, CUP, JPY, SHP, LSL, ETB, BWP, MAD, AED, NGN, BRL, GEL, IDR, EUR, GBP, WST, XAF, SZL, XOF, SEK, UZS, KES, KYD, ILS, KWD, NPR, BZD, QAR, UAH, BTN, HTG, DKK, VND, SBD, JMD, IQD, LBP, XPT, HRK, HKD, JOD, PAB, CDF, VEF, XAU, BAM, CNY, SOS, XPF, GMD, DOP, XAG, KPW, BOB, BHD, BYN, BYR, LRD, BGN, AMD, CZK, CAD, LAK, EEK, MTL, PLN, LKR, BTC, MWK, LTL, ZMK, PGK, YER, PEN, KHR, RWF, BSD, AFN, ZWL, LYD, TMT, HNL, TWD, IRR, MUR, THB, ALL, TJS, SDG, BMD, CRC, NOK, SRD, MZN, CLP, STD, SYP, TZS, EGP, ARS, MDL, INR, SAR, PKR, TTD, NIO, BND, NAD, SVC, CHF</p></td></tr><tr><td><span>收入 </span></td><td><ul><li><span>Lower than（低于）</span></li><li><span>Lower than or equals（低于或等于）</span></li><li><span>大于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Is between（在指定范围区间内）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li></ul></td><td><ul><li><span>仅支持输入自定义文本。</span></li></ul></td></tr><tr><td><span>OS 版本</span></td><td><ul><li><span>小于</span></li><li><span>Lower than or equals（低于或等于）</span></li><li><span>大于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>Is between（在指定范围区间内）</span></li><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Is empty（是空值）</span></li><li><span>Isn’t empty（不是空值）</span></li></ul></td><td><ul><li><span>搜索所需的值。</span></li><li><span>从菜单中选择。</span></li><li><span>输入自定义文本（用于未出现在搜索结果中的值）。</span></li></ul></td></tr><tr><td><span>App version（应用版本）</span></td><td><ul><li><span>小于</span></li><li><span>Lower than or equals（低于或等于）</span></li><li><span>大于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>Is Between（在指定范围区间内）</span></li><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Not in last（不在最后 n 个版本中）</span></li><li><span>Not in last (major)（不在主版本的最后 n 个次版本中）</span></li><li><span>Is empty（是空值）</span></li><li><span>Isn’t empty（不是空值）</span></li></ul></td><td><ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul></td><td><ul><li> <span>菜单中的选项</span>根据过去 30 天的流量生成，并按流量频次排序。</li><li><span>输入的自定义文本必须与原始数据中的名称完全一致。</span></li><li> <span>使用“Not in last”运算符时，如果您的应用有多个主版本号，请选择“Not in last (major)”。</span><a href="./implement-validation-rules-to-prevent-fraud#how-do-the-not-in-last-conditions-work"><span>了解详情</span></a> </li></ul></td></tr><tr><td><span>Lookback days（回溯天数）</span></td><td><ul><li><span>小于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Is between（在指定范围区间内）</span></li></ul></td><td><ul><li><span>自由输入：单个数值。</span></li></ul></td><td><ul><li><span>指展示/点击的回溯窗口期（以天为单位）。</span></li><li><span>适用于某些平台为了延长归因窗口期而篡改归因链接的情况，可避免为窗口期外的激活付费。</span></li><li><span>不会影响您在归因链接中配置的窗口期。</span></li><li> <span>【建议】与归因触点类型条件结合使用（</span><a href="./implement-validation-rules-to-prevent-fraud#protect360-install-conditions"><span>Protect360 客户可用</span></a><span>）</span> </li></ul></td></tr><tr><td><span>Is preinstalled（是否为预装）</span></td><td rowspan="2"><ul><li><span>是</span></li><li><span>No（否）</span></li></ul></td><td rowspan="2"><ul><li>无值（运算符即为值）</li></ul></td><td><ul><li> <span>验证所有类型的预装：</span><ul><li><span>出厂预装，即相关应用作为操作系统的一部份安装在设备中。</span></li><li><span>Offered preinstalls，指设备初始化后立即向用户推广和提供的预装应用。这类预装推广由专门的预装渠道执行。</span></li></ul></li><li>适用于带有多个点击/渠道的激活，该条件可验证其中是否包含预装渠道。</li></ul></td></tr><tr><td><span>Is deeplink（是否为深度链接）</span></td><td><span>若某激活原始数据中的深度链接字段为空，该激活会被判定为 Is deeplink = No</span></td></tr></tbody></table>

<div id="note" />

> 📘 **备注**
>
> 自然安装没有关联的广告系列或媒体渠道，因此其**广告系列**和**广告组名称**等字段的值始终为 **null**，而不是空字符串。如果规则使用**匹配条件**，并对这些字段使用**为空**运算符，就无法匹配自然安装，因此也不会屏蔽自然安装。
>
> 如果还需要匹配自然流量，请改用**不匹配条件**配置规则，对相同字段使用**不为空**运算符，并以**或**连接各项条件（例如，**广告系列不为空或广告组名称不为空**，以及规则所需的其他条件）。这样反转判断逻辑后，规则就能同时匹配 null 值和空字符串。

</Accordion>

<Accordion title="应用内事件来源">

当在**事件**部分选择**应用内事件**后，除了[常规来源选项](/docs/implement-validation-rules-to-prevent-fraud#install-sources)外，客户还可以使用另一个来源选项，定义规则适用于哪些应用内事件。 

您可以使用下表所列的字段、运算符和值来界定流量来源。

**注意**：应用内事件的所有其他来源字段均以其关联安装的来源字段为基础（例如代理、媒体渠道、广告系列、广告系列 ID、子渠道 ID 等）。

| 字段 | Operator（运算符） | 值 | 备注说明 |
| --- | --- | --- | --- |
| Event name （事件名称） | <ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li><li>包含</li><li>Doesn’t contain（不包含）</li><li>以…开头</li><li>结尾是</li><li>Is empty（是空值）</li><li>Isn’t empty（不是空值）</li><li>Matches regular expression（匹配正则表达式）</li></ul> | <ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul> | <ul><li>输入的自定义文本必须与原始数据中的名称完全一致。</li></ul> |

</Accordion>

<Accordion title="应用内事件条件">

当在**事件**部分选择**应用内事件**后，客户可以使用额外的条件选项，定义规则适用于哪些应用内事件。这些条件可以与[上文所列](/docs/implement-validation-rules-to-prevent-fraud#install-conditions)的任何非 Protect360 专属条件自由组合。

您可以使用下表所列的条件、运算符和值来界定 Protect 专属条件。

| 条件 | Operator（运算符） | 值 | 备注说明 |
| --- | --- | --- | --- |
| Event name （事件名称） | <ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li><li>包含</li><li>Doesn’t contain（不包含）</li><li>以…开头</li><li>结尾是</li><li>Is empty（是空值）</li><li>Isn’t empty（不是空值）</li><li>Matches regular expression（匹配正则表达式）</li></ul> | <ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul> | <ul><li>输入的自定义文本必须与原始数据中的名称完全一致。</li></ul> |
| App version（应用版本） | <ul><li>小于</li><li>Lower than or equals（低于或等于）</li><li>大于</li><li>Greater than or equals（高于或等于）</li><li>Equals（等于）</li><li>Doesn't equal（不等于）</li><li>Is Between（在指定范围区间内）</li><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Not in last（不在最后 n 个版本中）</li><li>Not in last (major)（不在主版本的最后 n 个次版本中）</li><li>Is empty（是空值）</li><li>Isn’t empty（不是空值）</li></ul> | <ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul> | <ul><li>菜单中的选项按过去 30 天的流量频次排序。</li><li>输入的自定义文本必须与原始数据中的名称完全一致。</li><li>使用“Not in last”运算符时，如果您的应用有多个主版本号，请选择“Not in last (major)”。[了解详情](/docs/implement-validation-rules-to-prevent-fraud#how-do-the-not-in-last-conditions-work)</li></ul> |

<div id="note-1" />

> 📘 **备注**
>
> 事件名称条件不区分大小写。所有事件名称在评估前都会自动转换为小写。例如，输入 **Submit Form** 后，系统会将其视为 **submit form**。

</Accordion>

<Accordion title="Protect360 专属的激活和应用内事件来源选项">

除了[常规来源选项](/docs/implement-validation-rules-to-prevent-fraud#install-sources)外，Protect360 客户还可以使用另一个来源选项，定义规则适用于哪些激活。您可以使用下表所列的字段、运算符和值来界定流量来源。

| 字段 | Operator（运算符） | 值 | 备注说明 |
| --- | --- | --- | --- |
| 网站 ID | <ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li><li>包含</li><li>Doesn’t contain（不包含）</li><li>以…开头</li><li>结尾是</li><li>Is empty（是空值）</li><li>Isn’t empty（不是空值）</li><li>Matches regular expression（匹配正则表达式）</li></ul> | <ul><li>仅支持输入自定义文本。</li><li>可以添加多个值，以空格分隔。</li></ul> | <ul><li>输入的自定义文本必须与原始数据中的名称完全一致。</li></ul> |

</Accordion>

<Accordion title="Protect360 专属的激活验证条件">

购买了 Protect360d 的广告主可使用一系列专属条件来验证其激活。这些条件可以与[上文所列](/docs/implement-validation-rules-to-prevent-fraud#install-conditions)的任何非 Protect360 专属条件自由组合。

您可以使用下表所列的条件、运算符和值来界定 Protect 专属条件。

<table><thead><tr><th><span>条件</span></th><th><span>Operator（运算符）</span></th><th><span>值</span></th><th><span>备注说明</span></th></tr></thead><tbody><tr><td><span>CTIT（点击到激活时间）</span></td><td><ul><li><span>小于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Is between（在指定范围区间内）</span></li></ul></td><td><ul><li><span>自由文本：单个数值。</span></li></ul></td><td><ul><li> <span>仅当您确定特定的 CTIT 时（通常在特定地理位置下）才使用此字段。否则可能会误伤正常的激活。</span><br/><span><strong>注意</strong>：Protect360 防作弊引擎内置了精密的识别机制，可检测因归因劫持、点击刷量、机器人伪造的虚假激活等导致的复杂 CTIT 异常。</span> </li><li> <span>建议您将此字段与以下字段搭配使用：</span><ul><li>Is pre-installed（是否为预装）</li><li>Is deeplink（是否为深度链接）</li><li>地理位置</li></ul></li></ul><p>注意：CTIT 激活条件仅支持屏蔽归因至「普通点击」的激活，不支持屏蔽归因至「互动点击」的激活。</p></td></tr><tr><td><span>Customer user ID（客户用户 ID，即 CUID）</span></td><td><ul><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>Doesn't contain（不包含）</span></li><li><span>包含</span></li><li><span>以…开头</span></li><li><span>结尾是</span></li><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li><li><span>Matches regular expression（匹配正则表达式）</span></li><li><span>Is empty（是空值）</span></li><li><span>Isn't empty（不是空值）</span></li></ul></td><td><ul><li><span>仅支持输入自定义文本。</span></li><li><span>可以添加多个值，以空格分隔。</span></li></ul></td><td><ul><li> <span>菜单中的选项</span>按过去 30 天内的流量频次排序。</li><li><span>输入的自定义文本必须与原始数据中的名称完全一致。</span></li></ul></td></tr><tr><td><span>SDK 版本</span></td><td><ul><li><span>小于</span></li><li><span>Lower than or equals（低于或等于）</span></li><li><span>大于</span></li><li><span>Greater than or equals（高于或等于）</span></li><li><span>Equals（等于）</span></li><li><span>Doesn't equal（不等于）</span></li><li><span>Is Between（在指定范围区间内）</span></li><li><span>In list（在列表中）</span></li><li><span>Not in list（不在列表中）</span></li></ul></td><td><ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li><li>输入自定义文本（用于未出现在搜索结果中的值）。</li></ul></td><td><ul><li> <span>菜单中的选项</span>按过去 30 天内的流量频次排序。</li><li><span>输入的自定义文本必须与原始数据中的名称完全一致。</span></li></ul></td></tr><tr><td><span>Installer/Store（安装程序/商店）</span></td><td rowspan="3"><ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li></ul></td><td><p><span>从菜单中选择所需值：</span></p><ul><li>Google Play</li><li>第三方商店</li><li>非商店下载</li></ul></td><td><ul><li>Google Play：AppsFlyer 识别出安装包为 <code>com.android.vending</code>。</li><li>其他商店：AppsFlyer 识别出相关激活来自第三方 Android 商店。</li><li>商店外：AppsFlyer 识别出未在任何 Android 商店上架的 APK。</li></ul><p><span>如果某个用户的设备不向 AppsFlyer 提供安装程序/商店参数，这条规则不会对此用户生效。</span></p></td></tr><tr><td>自定义安装程序/商店</td><td>输入自定义文本（用于未出现在搜索结果中的值）。</td><td><ul><li>如果客户选择了“other”条件，并且选择了自定义条件 installer=X，则仅适用于安装程序 X。</li><li>如果客户选择了“other”条件，或选择了自定义条件 installer=X，则将适用于所有“other”安装程序/商店，而 X 是该组的一部分。</li></ul></td></tr><tr><td><span>广告互动类型</span></td><td><ul><li><span>Click（点击）</span></li><li><span>Impression（展示）</span></li></ul></td><td><ul><li>【推荐方式】搭配使用回溯天数条件</li><li>如果您只想停止对展示进行归因，可以<a href="./measure-view-through-engagements#turn-off-viewthroughattribution" target="_blank">关闭浏览型归因</a>。</li></ul></td></tr><tr><td><span>Carrier（网络运营商）</span></td><td><ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn't equal（不等于）</li></ul></td><td><ul><li><span>仅限自定义文本</span></li></ul></td><td> </td></tr><tr><td><span>User agent（用户代理）</span></td><td><ul><li>包含</li><li>Doesn't contain（不包含）</li></ul></td><td><ul><li><span>仅限自定义文本</span></li></ul></td><td> </td></tr><tr><td><span>IP 地址</span></td><td><ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn't equal（不等于）</li></ul></td><td><ul><li><span>仅限自定义文本</span></li></ul></td><td> </td></tr></tbody></table>

</Accordion>

<Accordion title="Protect360 专属的应用内事件验证条件">

当在**事件**部分选择**应用内事件**后，Protect360 客户可以使用额外的条件选项，定义规则适用于哪些应用内事件。这些条件可以与[上文所列](/docs/implement-validation-rules-to-prevent-fraud#install-conditions)的任何非 Protect360 专属条件自由组合。

您可以使用下表所列的条件、运算符和值来界定 Protect 专属条件。

| 条件 | Operator（运算符） | 值 | 备注说明 |
| --- | --- | --- | --- |
| 事件来源 | <ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li></ul> | <ul><li>搜索所需的值。</li><li>从菜单中选择所需值。</li></ul> | 选择 SDK 或服务器到服务器 |
| 事件值 | <ul><li>In list（在列表中）</li><li>Not in list（不在列表中）</li><li>Equals（等于）</li><li>Doesn’t equal（不等于）</li><li>包含</li><li>Doesn’t contain（不包含）</li><li>以…开头</li><li>结尾是</li><li>Is empty（是空值）</li><li>Isn’t empty（不是空值）</li><li>Matches regular expression（匹配正则表达式）</li></ul> | <ul><li>仅支持输入自定义文本。</li><li>可以添加多个值，以空格分隔。</li></ul> | <ul><li>选择符合您需求的值。</li></ul> |
| Install to event time（激活到事件时间，以秒为单位） | <ul><li>小于</li><li>Greater than or equals（高于或等于）</li><li>Is between（在指定范围区间内）</li></ul> | 仅支持输入自定义文本。单个数值。 | <ul><li>根据相关应用的用户链路，确定从用户激活应用到完成应用内事件之间所需的有效时长。<ul><li>例如：达到第 5 关、完成首次存款（FTD）、完成付费等所需的时间。</li></ul></li><li>时间以秒为单位，但您也可以用等效秒数来验证分钟、小时或天。</li></ul> |

</Accordion>

<Accordion title="条件和条件组之间的逻辑">

如果您在一条规则下添加了多个条件或条件组，需要选择这些条件或条件组之间的逻辑关系，可用选项为： 

* **且**：即相关激活需符合您设定的所有条件。
* **或**：即相关激活至少需符合您设定的条件之一。

例如，如果您想同时基于平台和操作系统来验证激活，必须选择**与**。让 AppsFlyer 只验证使用指定版本的指定系统的用户。如果您希望根据平台或操作系统中的任一条件验证激活，必须选择**或**。

</Accordion>

<div id="additional-features" />

## 其他功能

<Accordion title="查看规则列表">

**如需查看账户中创建的所有规则，请按以下方式操作**：

1. 在 AppsFlyer 中，前往 **设置** > **验证规则**。  
   系统会打开验证规则窗口，并显示验证规则列表。
2. 使用**列表视图/详情视图**切换按钮，选择所需的表格视图。
3. 使用搜索和筛选选项筛选列表中的规则。
   * 您可以按规则名称、流量来源、条件名称和字段值进行搜索。
   * 例如，输入**7**即可查找所有操作系统版本包含 7 的规则。（例如：「2.7.4」、「7.1」等）。或输入 **Canada**，查找在地理位置条件中设置了 Canada 的规则。

验证规则表默认每页显示 25 条规则。您可以将每页显示的规则数更改为 10、25 或 50。

无论您查看哪一页，搜索和筛选条件都会应用于所有规则。

</Accordion>

<Accordion title="添加规则">

**如需设置新规则，请按以下方式操作**：

1. 在 AppsFlyer 中，前往 **设置** > **验证规则**。  
   验证规则窗口随即打开。
2. 点击 **添加规则。**  
   系统会打开添加新规则窗口。
3. 输入**规则名称**。 请使用符合以下要求且带有唯一性的名称：
   * 可准确描述该规则。
   * 对广告平台没有冒犯性。该名称会出现在被拦截的激活报告以及拦截回传中，发送给广告平台。
4. 完成[规则生成器各部分](/docs/implement-validation-rules-to-prevent-fraud#规则配置界面)的设置。
5. 【可选】根据实际需求添加条件和/或条件组。务必选择相关的 [条件/条件组之间的逻辑](/docs/implement-validation-rules-to-prevent-fraud#logic-between-conditions-and-condition-groups)。
6. [可选] 点击 **预估流量变化**，[查看规则将如何影响流量](/docs/implement-validation-rules-to-prevent-fraud#view-validation-rule-impact)。
7. 点击**保存**。

<div id="note-2" />

> 📘 **备注**
>
> 应用版本只能包含数字。如 2.2.1
>
> 请注意：
>
> 数值型应用版本（例如 2.2.1）支持所有运算符（等于、大于、小于等）。
>
> 如果应用版本为自定义文本（例如 version123 或 our\_latest\_version），仅可使用“等于”或“不等于”运算符；“大于”或“小于”将不适用。

</Accordion>

<Accordion title="VR 标记模式">

在屏蔽归因前，使用标记模式在实时流量上测试验证规则。标记规则会标记符合规则条件的激活和应用内事件，但不会影响归因。

标记模式仅支持激活和应用内事件。

使用标记模式：

* 在屏蔽归因之前，使用真实流量测试复杂规则。
* 识别可能出现的误报。
* 在实施规则之前，先查看规则会因何触发。
* 在将规则状态更改为「已实施」之前，了解规则对真实流量的影响。

最佳实践：先以标记模式创建规则，在 Data Locker 中检查被标记的流量，确认规则准确无误后，再将规则状态更改为「已实施」。尽量在 7 天内完成此项检查，以保持保护功能处于启用状态。

<div id="how-tagged-mode-works" />

#### 标记模式的工作原理

创建或编辑验证规则时，在「规则结果」部分选择「检测」状态。

* 已标记：该规则会标记符合条件的数据，以供报告和分析。归因不受影响。
* 已实施：该规则会根据所选规则结果主动屏蔽归因。

注意：标记模式仅适用于规则保存后产生的实时流量。该规则不会标记历史数据。

<div id="rule-outcome-configuration" />

#### 规则结果配置

规则结果部分（原名为 Action）用于定义 AppsFlyer 如何处理符合规则条件的流量。信息面板还会概述规则配置，供您在保存规则前核对预期影响。

| 检测状态 | 对归因的影响 | 数据可用性 |
| --- | --- | --- |
| 已标记 | 无影响。流量正常归因。 | 可在 Data Locker 和原始数据导出报告中查看。 |
| 已实施 | 主动屏蔽。归因会根据所选的规则结果被屏蔽。 | 可在 Protect360 数据面板和导出报告中查看。 |

<div id="what-to-expect-when-configuring-a-rule" />

#### 配置规则时的预期情况

配置规则时，动态信息面板会根据以下设置显示规则的预期行为：

* 匹配或不匹配逻辑
* 应用选择
* 检测状态

检测状态设为「已标记」后，该规则会作为发现工具使用。 AppsFlyer 会显示通知，确认符合条件的数据已在导出报告（包括 Data Locker）中被标记，但不会被屏蔽归因。

当检测状态设为「已实施」时，符合规则条件的激活或应用内事件会根据所选的规则结果被屏蔽归因或重新归因。保存规则前，信息面板会概述当前启用的结果。

<div id="example-match-logic" />

#### 示例：匹配逻辑

对于所选应用中检测到的、符合规则条件的安装，信息面板可能显示以下结果：

* 归因被屏蔽，或被检测为归因后作弊。
* 重新归因给最后一个有效的非自然或自然来源。
* 可在导出报告中查看。

<div id="example-do-not-match-logic" />

#### 示例：不匹配逻辑

对于所选应用（包括未来新增的应用）中检测到的、不符合所选应用规则条件的安装，信息面板可能会指示这些安装：

* 归因被屏蔽，或被检测为归因后作弊。
* 被标记为作弊，但不修正归因。
* 可在导出报告中查看。

这些应用中其他符合规则条件的安装不会被屏蔽。

<div id="set-a-rule-to-tagged-mode" />

#### 将规则设为已标记模式

要使用已标记模式测试验证规则：

1. 在 AppsFlyer 中，前往设置 > 验证规则。
2. 选择现有规则，或点击添加规则。
3. 填写规则详情、流量来源和条件。
4. 在规则结果部分，将检测状态设置为已标记。
5. 点击 Save（保存）。

规则保存后，AppsFlyer 会标记符合条件的实时流量，以供报告和分析。归因会正常进行。

<div id="analyze-tagged-data" />

#### 分析已标记的数据

已标记的验证规则数据在 Protect360 数据面板或作弊防护套件中不可见。

要分析已标记规则的影响，请使用 Data Locker 或原始数据导出报告。已标记的数据同时适用于激活和应用内事件，您可以借此将已标记流量与有效归因进行比较。

**已标记数据映射：**

| 已标记数据 | Data Locker | 原始数据报告 |
| --- | --- | --- |
| 标记的激活 | 激活报告 | 已标记的激活 |
| 已标记的应用内事件 | 应用内事件报告 | 已标记的应用内事件报告 |

**已标记数据字段**

使用 Data Locker 和原始数据导出中的以下列，识别被验证规则标记的流量：

| 表头 | 描述 |
| --- | --- |
| 规则名称<br /><br />(原始数据报告) | 标记该记录的验证规则名称。 |
| 规则 ID<br /><br />(原始数据报告) | 标记该记录的验证规则的唯一 ID。 |
| detected\_rule\_name<br /><br />（Data Locker） | 标记该记录的验证规则名称。 |
| detected\_rule\_id<br /><br />（Data Locker） | 标记该记录的验证规则的唯一 ID。 |

<div id="change-a-tagged-rule-to-implemented" />

#### 将已标记的规则更改为「已实施」

查看标记的数据并确认规则按预期生效后，将规则状态更改为「已实施」。

如需将规则从「已标记」更改为「已实施」，请按以下步骤操作：

1. 在 AppsFlyer 中，前往「设置」>「验证规则」。
2. 选择该规则。
3. 在「规则结果」部分，将「检测状态」设为「已实施」。
4. 点击 Save（保存）。

保存规则后，AppsFlyer 会立即根据所选的规则结果屏蔽匹配该规则的流量。

</Accordion>

<Accordion title="验证规则的编辑或删除">

**如需编辑、删除、启用或禁用某条规则，请按以下方式操作**：

* 在 [规则列表](/docs/implement-validation-rules-to-prevent-fraud)中，选择要对相应规则执行的操作。
  * 在 **活跃**下：启用或禁用该规则。
  * 在 **操作**下：编辑或删除该规则。

</Accordion>

<div id="faq" />

## 常见问题

<Accordion title="什么是“正则表达式”（regular expression）？">

正则表达式由您希望匹配的字符组成。如果您需要查找某个字符串的直接匹配项，可使用该字符串组成简单的正则表达式。如需查找更为复杂的匹配项，可在表达式中加入特殊字符。

**示例**：

| **正则表达式** | **描述** |
| --- | --- |
| ^abc | 以 abc 开头 |
| xyz$ | 以 xyz 结尾 |
| ^abc.*xyz$ | 以 abc 开头且以 xyz 结尾 |
| ^abc.*(?&lt;xyz)$ | 以 abc 开头且不以 xyz 结尾 |
| ^([0-9]`{2}`) | 以 2 位数字开头 |
| "example\_param":"[5\|6] | 指定参数的值以 5 或 6 开头。 |
| ^.\{0\}$\|^\{\}$ | 值为空或\{\} |

</Accordion>

<Accordion title="搜索流量来源或条件时没有出现相关词条，为什么？">

可能导致该情况的原因有以下两种：

* 应用的选择有误。请确保您要搜索的值适用于选定应用，如果未选择应用，则搜索结果中不会显示相应的值。
* 搜索结果仅显示过去 30 天内的流量中出现过的值。此外，从转化发生到来源或条件显示为菜单选项之间，可能会有最多 1 天的延迟。

如果您需要的值未出现在搜索结果中，可以将其作为自定义文本输入相应字段中，然后按下回车键。

</Accordion>

<Accordion title="为什么媒体渠道菜单中只有 Meta ads 和 X Ads 两个选项？">

媒体渠道字段的选项取决于您选定的代理。

</Accordion>

<Accordion title="具体条件和条件组之间是否必须同时使用“and”和“or”的逻辑关系？">

不是一定要同时使用这两个逻辑关系，具体取决于您的实际需求。有时两种方式会得出相同的结果。有时则必须两者一并使用。

举例来说，假设您在美国仅验证 V10 或以上版本的操作系统产生的激活，但在巴西验证 V7 或以上版本，这时需要设置以下规则：

`{[Geo = US] and [OS version = 10]} OR {[Geo = Brazil] and [OS version = 7]}`

</Accordion>

<Accordion title="验证规则会拦截点击吗？">

不属于。验证规则可以屏蔽激活、屏蔽激活来源的归因（防止点击/展示的媒体渠道获得归因），或屏蔽应用内事件。但这些验证方式中都不包含实际点击的拦截，且执行验证规则不会影响点击 KPI。

</Accordion>

<Accordion title="查看原始数据时，我发现本应被验证规则屏蔽的激活，其屏蔽原因与我的规则名称不同。为何会这样？">

这表示该屏蔽是由<Anchor target="_blank" href="/marketers/zh/docs/protect360-raw-data-reports#拦截原因blocked-reason">Protect360 引擎</Anchor>造成的，而不是验证规则造成的。另请参阅[多规则并行](/docs/implement-validation-rules-to-prevent-fraud#multiple-rules)。

</Accordion>

<Accordion title="现有规则是否会自动对新对接的代理流量生效？">

这取决于您在**流量来源**部分的设置，详见下表。

如果相关规则未自动生效，请按以下方式编辑该规则：

* 将「代理」字段设为 **代理和非代理流量**，或选择具体代理。

<table><thead><tr><th>流量来源设置</th><th>代理字段的选项</th><th>如果该规则创建时您的应用尚未与任何代理对接，则对接新代理后该规则是否自动生效？</th><th>如果该规则创建时您的应用已至少与一个代理对接，则对接新代理后该规则是否生效？</th></tr></thead><tbody><tr><td>所有流量</td><td>N/R</td><td>是</td><td>是</td></tr><tr><td rowspan="3">仅非自然量</td><td>N/R</td><td>No（否）</td><td>N/R</td></tr><tr><td>代理商和非代理商流量</td><td>N/R</td><td>是</td></tr><tr><td><p>非代理流量和/或</p><p>特定代理</p></td><td>N/R</td><td>No（否）</td></tr></tbody></table>

</Accordion>

<Accordion title="如何使用“not in last”条件？">

使用 **Not in last**，允许来自**最新应用版本**的安装，并屏蔽来自**旧版本**的安装。

* **Not in last** ***X*** **versions**：允许来自所选应用**最近 X 个版本**的安装，并**屏蔽**来自**所有更早版本**的安装。
* **Not in last (major)** ***X*** **个版本**：当您的版本号包含**多个主版本系列**（例如 1.x 和 2.x）时使用。此条件允许来自**每个主版本系列中最近 X 个版本**的安装，并屏蔽各系列中更早版本的安装。

<div id="example-not-in-last" />

##### 示例：不在最近的版本中

现有应用版本如下：

* 1.0.01
* 1.0.02
* 1.0.03
* 2.0.01
* 2.0.02
* 2.0.03

将规则设为 **Not in last 2 versions** 后：

* **允许**：
  * 2.0.02
  * 2.0.03
* **屏蔽**：
  * 1.0.01
  * 1.0.02
  * 1.0.03
  * 2.0.01

<div id="example-not-in-last-major" />

##### 示例：不在上一版（主要）中

仍以上述版本列表为例，如果将规则设为**不在最近 2 个（主）版本中**：

* **允许**：
  * 1.0.02
  * 1.0.03
  * 2.0.02
  * 2.0.03
* **屏蔽**：
  * 1.0.01
  * 2.0.01

<div id="how-appsflyer-determines-the-latest-version" />

<div id="understand-how-the-condition-works-with-multiple-apps" />

<div id="example-latest-version-calculation" />

##### **了解该条件如何应用于多个应用**

如果您在规则中选择了**多个应用**，AppsFlyer 会**分别针对每个应用**判断是否满足**不在最近的版本中**这一条件。

例如，如果您将规则设为**不在最近 3 个版本中**，并选择应用 A、应用 B 和应用 C：

* 应用 A 根据**应用 A** 的版本历史，允许其**最近 3 个版本**。
* 应用 B 根据**应用 B** 的版本历史，允许其**最近 3 个版本**。

应用 C 根据**应用 C** 的版本历史，允许其**最近 3 个版本**。

</Accordion>

<Accordion title="如何屏蔽由曝光带来的安装或应用内事件的归因？">

如果您希望阻止基于展示的互动获得归因，而仅保留基于有效点击的归因，请使用验证规则。如果未找到有效的基于点击的媒体渠道，安装会被归因为自然流量。此配置有助于处理与激活劫持相关的归因情况。

请按以下步骤配置规则：

* 在**流量来源**下，选择**所有非自然流量。**
* 在**条件**下，选择**归因触点类型**。
  * 将运算符设为**在列表中**。
  * 选择**Impression**。
* 在**操作**下，选择**阻断归因并更正为上一个有效媒体渠道**。

对于此使用场景，请勿选择**将这些安装标记为无效，并且不对其进行归因**。此操作适用于您认为无效或虚假的激活。如果安装真实有效，但您不希望将其归因于基于展示的互动，请改用**屏蔽归因并修正为最近的有效媒体渠道**。

</Accordion>

<Accordion title="「已标记」模式是否支持所有条件类型？">

是的。标记模式支持所有验证规则运算符和字段，包括与/或逻辑、Geo、操作系统版本、SDK 版本和事件值。

</Accordion>

<Accordion title="已标记的数据会出现在屏蔽报告中吗？">

不属于。已标记的数据不会被归类为被屏蔽流量。已标记的流量归类为「已标记」，属于有效流量的一个子集。您可以在 Data Locker 的有效流量报告中查看这些数据。

</Accordion>

<Accordion title="如何查看已标记的数据？">

使用 Data Locker 或原始数据导出报告，查看已标记的验证规则数据。已标记的激活可在已标记激活报告中查看，已标记的应用内事件可在已标记应用内事件报告中查看。

已标记的数据在 Protect360 数据面板或作弊防护套件中不可见。

</Accordion>

<Accordion title="能否随时将规则从「已标记」更改为「已实施」？">

是的。查看导出数据并确认规则按预期生效后，编辑规则，将检测状态设为「已实施」，然后保存规则。从那时起，规则会根据所选的规则结果主动屏蔽匹配该规则的流量。

</Accordion>

<Accordion title="可设为「标记」的规则数量是否有限制？">

标记模式仅适用于高级客户。可设为「标记」的规则数量没有严格限制。最佳实践是：定期检查已标记的规则，在确认规则准确无误后将其更改为「已实施」。

</Accordion>

<Accordion title="特性与限制">

| 特性 | 描述 |
| --- | --- |
| 账户下的用户是否可访问 | 只有具备<Anchor target="_blank" href="/marketers/zh/docs/user-management">相应权限</Anchor>的账户用户才能查看、添加和编辑验证规则。 |
| 用户获取 | 验证规则适用于激活、重装激活和再归因（即应用已从设备中被卸载的情况）。但不适用于再互动（即设备中仍装有相关应用的用户）。 |
| 自动停用规则 | 如果您创建的规则：<ul><li>使用了 Protect360 专属的流量来源或条件，则当您的 Protect360 使用许可或试用期过期时，这些规则会自动停用。</li></ul> |
| 广告平台 | 需要获得广告主授权**查看验证规则**的权限，才能查看规则详情。**注意**：规则名称始终可见（包括在原始数据中）。<br /><br /><Anchor target="_blank" href="/partners/zh/docs/validation-rules-for-ad-networks-and-agencies">详情请见广告平台的验证规则说明</Anchor> |
| 代理商 | 代理仅在广告主为其开放相关权限后才能：<ul><li>选择**查看验证规则**，了解规则详情。**注意**：规则名称始终可见（包括在原始数据中）。</li><li>**添加验证规则**，以添加和编辑规则。**注意**：代理商无法编辑广告主创建的规则。</li><li>**访问 Protect360 数据面板 & 原始数据**，以查看和添加包含 Protect360 条件的规则。</li></ul><Anchor target="_blank" href="/partners/zh/docs/validation-rules-for-ad-networks-and-agencies">详情请见代理的验证规则说明</Anchor> |
| 独立用户 | 如果您配置了超过 100 个应用内事件，那么即使您使用验证规则使部分应用内事件失效，<Anchor target="_blank" href="/marketers/zh/docs/in-app-events-overview#limitations">唯一用户数限制</Anchor>仍然适用。也就是说，对于 100 个以后的事件，即使 AF 根据您的验证规则将这些事件判定为无效，这些事件也不会有独立用户数信息。 |
| SKAN | 不支持 |
| 互动条件 | **互动**条件仅支持屏蔽**click\_to\_app**和**view**这两种互动类型。不支持其他互动类型。 |

</Accordion>

<div data-zendesk-anchors="overview=%E6%95%B0%E6%8D%AE%E6%80%BB%E8%A7%88 01H8VFA2ADGT4AMC0NGDFXRB6Z=%E6%95%B0%E6%8D%AE%E6%80%BB%E8%A7%88 rule-builder=%E8%A7%84%E5%88%99%E9%85%8D%E7%BD%AE%E7%95%8C%E9%9D%A2 01H8VFA2ADQVCR8RYV9SBG52R7=%E8%A7%84%E5%88%99%E9%85%8D%E7%BD%AE%E7%95%8C%E9%9D%A2 use-categorized-dimensions=%E4%BD%BF%E7%94%A8%E5%88%86%E7%B1%BB%E7%BB%B4%E5%BA%A6 h_01KTHT74EKM95D26AJJNCFG0XZ=%E4%BD%BF%E7%94%A8%E5%88%86%E7%B1%BB%E7%BB%B4%E5%BA%A6 h_01JK5G66CM9TCDK6GATNZC4QMW=%E5%A4%87%E6%B3%A8-2 validation-rule-examples=%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99%E7%A4%BA%E4%BE%8B h_01KQER0NTPGGC7RYVBGKTZP02S=%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99%E7%A4%BA%E4%BE%8B bulk-upload=%E6%89%B9%E9%87%8F%E4%B8%8A%E4%BC%A0 h_01J4HRXAH6DEXXQZZ3YAWHY4TP=%E6%89%B9%E9%87%8F%E4%B8%8A%E4%BC%A0 h_01M22JGTYB4YJXBRVWB8RDBK86=%E5%A4%87%E6%B3%A8 h_01JWX0RVRCNAQ0SVRDMAJ5HPW1=%E5%A4%87%E6%B3%A8-1 procedures=%E5%85%B6%E4%BB%96%E5%8A%9F%E8%83%BD 01H8VFA2AF6M84FKKVDTCXJEFR=%E5%85%B6%E4%BB%96%E5%8A%9F%E8%83%BD h_01JK5GDDGAZRKBVXZCCZ0RRB56=%E5%A4%87%E6%B3%A8-2 how-tagged-mode-works=%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E7%9A%84%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86 h_01KQERXDE5SPB182AFA2CM2C78=%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F%E7%9A%84%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86 rule-outcome-configuration=%E8%A7%84%E5%88%99%E7%BB%93%E6%9E%9C%E9%85%8D%E7%BD%AE h_01KQERXDE6668BR0EFDX9F5CYZ=%E8%A7%84%E5%88%99%E7%BB%93%E6%9E%9C%E9%85%8D%E7%BD%AE what-to-expect-when-configuring-a-rule=%E9%85%8D%E7%BD%AE%E8%A7%84%E5%88%99%E6%97%B6%E7%9A%84%E9%A2%84%E6%9C%9F%E6%83%85%E5%86%B5 h_01KQERXDE9AM8TWAAQK6XHETSA=%E9%85%8D%E7%BD%AE%E8%A7%84%E5%88%99%E6%97%B6%E7%9A%84%E9%A2%84%E6%9C%9F%E6%83%85%E5%86%B5 example-match-logic=%E7%A4%BA%E4%BE%8B%E5%8C%B9%E9%85%8D%E9%80%BB%E8%BE%91 h_01KQERXDEAQHC3SVFRT8V5X5S3=%E7%A4%BA%E4%BE%8B%E5%8C%B9%E9%85%8D%E9%80%BB%E8%BE%91 example-do-not-match-logic=%E7%A4%BA%E4%BE%8B%E4%B8%8D%E5%8C%B9%E9%85%8D%E9%80%BB%E8%BE%91 h_01KQERXDEA63J9ST9YSF27JKRD=%E7%A4%BA%E4%BE%8B%E4%B8%8D%E5%8C%B9%E9%85%8D%E9%80%BB%E8%BE%91 set-a-rule-to-tagged-mode=%E5%B0%86%E8%A7%84%E5%88%99%E8%AE%BE%E4%B8%BA%E5%B7%B2%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F h_01KQERXDEBEKF59KBVYTBWS471=%E5%B0%86%E8%A7%84%E5%88%99%E8%AE%BE%E4%B8%BA%E5%B7%B2%E6%A0%87%E8%AE%B0%E6%A8%A1%E5%BC%8F analyze-tagged-data=%E5%88%86%E6%9E%90%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E6%95%B0%E6%8D%AE h_01KQERXDEC1574K0V677N6ZGSY=%E5%88%86%E6%9E%90%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E6%95%B0%E6%8D%AE change-a-tagged-rule-to-implemented=%E5%B0%86%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E8%A7%84%E5%88%99%E6%9B%B4%E6%94%B9%E4%B8%BA%E5%B7%B2%E5%AE%9E%E6%96%BD h_01KQERXDEG3ZQPEYTSXAMMJNYC=%E5%B0%86%E5%B7%B2%E6%A0%87%E8%AE%B0%E7%9A%84%E8%A7%84%E5%88%99%E6%9B%B4%E6%94%B9%E4%B8%BA%E5%B7%B2%E5%AE%9E%E6%96%BD faq=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 01H8VFA2AG5DW5Z9G9FPSWM464=%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98 h_01KHRB9CBYYPK73K7SVC3N4B6A=%E7%A4%BA%E4%BE%8B%E4%B8%8D%E5%9C%A8%E6%9C%80%E8%BF%91%E7%9A%84%E7%89%88%E6%9C%AC%E4%B8%AD h_01KHRB9CC3BBTC41SXC482S7EY=%E7%A4%BA%E4%BE%8B%E4%B8%8D%E5%9C%A8%E4%B8%8A%E4%B8%80%E7%89%88%E4%B8%BB%E8%A6%81%E4%B8%AD h_01KHRB9CC6GJDNH97N0GSHDNKE=%E4%BA%86%E8%A7%A3%E8%AF%A5%E6%9D%A1%E4%BB%B6%E5%A6%82%E4%BD%95%E5%BA%94%E7%94%A8%E4%BA%8E%E5%A4%9A%E4%B8%AA%E5%BA%94%E7%94%A8" />
