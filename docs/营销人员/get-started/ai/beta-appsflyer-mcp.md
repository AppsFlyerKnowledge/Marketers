---
title: '[Beta] AppsFlyer MCP'
metadata:
  keywords:
    - Marketers
    - Beta feature
    - MCP
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-eden-locker
    - Marketers
    - MCP
  created_at: '2025-06-19T07:19:33Z'
  edited_at: '2026-11-22T11:41:16Z'
  id: 36349070304785
  locale: zh-cn
  section: AI
  section_id: 36348470056081
  url: https://support.appsflyer.com/hc/zh-cn/articles/36349070304785
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **概览：** AppsFlyer MCP 可将您的 AppsFlyer 数据连接到大语言模型（LLM），例如 Claude、ChatGPT、Gemini CLI、Copilot CLI 和 VS Code。您可直接在 AI 聊天或开发环境中提问、获取表现洞察，并检索 AppsFlyer 信息。

<Embed title="[Beta] AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/jAw7oocIx6o?si=-s107vTaTTwO076n" providerUrl="https://www.youtube.com" />

<div id="disclaimer" />

<Accordion title="免责声明">

**AppsFlyer MCP 服务器是 AppsFlyer 当前处于 beta 阶段的一项服务，仅供评估使用。**

如果您使用该服务连接第三方 AI 工具，即表示您同意 AppsFlyer 对此类工具及其输出、结果、表现、运行、合法性或可靠性不承担任何责任或义务。 AppsFlyer 不控制、认可或验证这些工具或其结果，并明确声明不对与之相关的任何明示或默示保证负责。 AppsFlyer 不对该类工具存储、留存、处理或使用数据的行为负责。您应自行负责确保符合适用法律以及您自身内部政策的合规要求。您声明，您已获得将这些工具连接到 MCP 服务器并向其提供您的数据访问权限所需的一切必要权利和同意。该服务按「现状」提供，且仅适用于受支持的使用场景。超出此范围的使用风险由您自行承担。使用该服务须遵守<Anchor target="_blank" href="https://www.appsflyer.com/legal/msa/">主服务协议</Anchor>的条款；如果双方已签署正式协议，则应遵守该协议的条款。

</Accordion>

<div id="what-is-appsflyer-mcp" />

## 什么是 AppsFlyer MCP？

AppsFlyer MCP 可帮助您将 LLM 安全连接到 AppsFlyer 平台，以便您通过简单对话与营销数据进行交互。借助 AppsFlyer MCP，您可以基于实时数据做出更快速、更明智的决策。

MCP 可以帮助您：

* 获取即时的广告活动表现、趋势和 KPI 信息。
* 比较 ROAS、安装量和 LTV 等指标。
* 创建 OneLink 链接，并审核 OneLink 模板和链接、排查相关问题。
* 审核受众连接并进行故障排除。
* 检索配置指南或产品文档。

<div id="set-up-appsflyer-mcp" />

## 设置 AppsFlyer MCP

AppsFlyer MCP 可连接到聊天助手、CLI、IDE、自动化平台和自托管代理。具体配置取决于您使用的客户端以及其支持的身份验证方法。

> 📘 **备注**
>
> 某些平台在连接 MCP 服务器时可能需要管理员批准。如果您没有看到下文所述的设置选项，请联系您的 IT 或工作区管理员。

<div id="authentication-methods" />

## 身份验证方法

AppsFlyer MCP 支持两种身份验证方法。请选择与您计划连接 AppsFlyer MCP 的方式相匹配的方法。

| 身份验证方法 | 使用方 | 最适用场景 | 访问权限时长 |
| --- | --- | --- | --- |
| 基于浏览器的 OAuth 登录 | Gemini CLI、Copilot CLI、ChatGPT、Claude.ai 和 Claude Desktop | 临时问题、探索性分析和一次性报告 | 自连接起 7 天内有效。会话结束时需要重新进行身份验证 |
| Bearer 令牌身份验证 | Claude Code、自动化平台、自托管代理和集成 | 自动化、计划任务、后台代理和非交互式工作流 | 在手动撤销前持续有效 |

<div id="browser-based-oauth-login" />

### 基于浏览器的 OAuth 登录

基于浏览器的 OAuth 登录让您能够通过浏览器以交互方式进行连接。连接时，MCP 客户端会打开一个浏览器窗口，并要求您登录 AppsFlyer。在您批准访问权限后，客户端会连接到您的 AppsFlyer 账户。

此方法适用于交互式会话、探索性分析和一次性报告。

<div id="bearer-token-authentication" />

### Bearer 令牌身份验证

Bearer 令牌身份验证可让非交互式工具使用 AppsFlyer MCP 令牌连接到 AppsFlyer MCP。令牌会在请求头中传递：

```http
Authorization: Bearer <YOUR_MCP_TOKEN>
```

此方法适用于自动化、计划任务、后台代理以及无法使用浏览器登录的对接场景。

要创建令牌，请前往 **账户菜单 > 安全中心 > AppsFlyer 令牌**，并创建一个 MCP 令牌。

<div id="set-up-by-client" />

## 由客户设置

<div id="h_claude-ai-and-claude-desktop" />

<Accordion title="Claude Chat 和 Cowork">

使用基于浏览器的 OAuth 登录来使用 Claude Chat 和 Claude Cowork。这些说明适用于网页版、桌面版和 Cowork 中的 Claude。

<div id="note-1" />

> 📘 **备注**
>
> 对于 Team 和 Enterprise 套餐用户，只有所有者或管理员才能添加组织范围的对接集成。

<div id="set-up-claude-chat-and-cowork" />

#### 设置 Claude Chat 和 Cowork

1. 点击左下角您的姓名，然后选择 **设置**。或者，在新聊天中，点击 **搜索和工具** > **管理连接器**。
2. 打开 <Anchor target="_blank" href="https://claude.ai/settings/integrations">Connectors</Anchor> 选项卡。
3. 切换到 **组织连接器** 标签页。
4. 在连接器部分，点击 **添加连接器**。
5. 输入以下连接器详细信息：
   * **连接器名称：** AppsFlyer
   * **连接器 URL：** `https://mcp.appsflyer.com/auth/mcp`
6. 点击 **添加**。
7. 切换到 **您的连接器** 标签页。
8. 在连接器部分中，点击 AppsFlyer 连接旁边的 **连接**。
9. 按提示登录 AppsFlyer。

<div id="test-the-claude-connection" />

#### 测试 Claude 连接

1. 在任意聊天窗口中，点击设置按钮。   
   <Image align="center" alt="" src="https://files.readme.io/5f27783a0743f9005c5df4f580455777aa3ef612feb220d1058664ee63431cf3-46334217789073.png" width="25%" />
2. 如果 AppsFlyer MCP 设置正确，菜单中会显示 AppsFlyer 工具。

<div id="note-2" />

> 📘 **备注**
>
> <strong>通过 Cowork 更快开始：另存为 Skill。</strong>如果您的团队在 Claude Cowork 中工作，请使用 <Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">面向营销人员的 Claude Cowork 入门套件</Anchor>，以更快完成设置。该入门套件包含激活计划、现成可用的模板，以及可直接复制粘贴的提示词，帮助您从第一天起就通过 AI 处理您的 AppsFlyer 数据，因此无需从零开始构建第一个工作流、报告或简报。

</Accordion>

<div id="h_claude-code" />

<Accordion title="Claude Code">

使用 Claude Code 结合 Bearer 令牌进行身份验证，适用于自动化、调度和非交互式工作流。

<div id="add-appsflyer-mcp-to-claude-code" />

#### 将 AppsFlyer MCP 添加到 Claude Code

1. 在 AppsFlyer 中，前往 **账户菜单 > 安全中心 > AppsFlyer 令牌**。
2. 创建 MCP 令牌。
3. 在终端中，添加 AppsFlyer MCP 服务器：

   ```bash
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
4. 启动 Claude Code：

   ```bash
   claude .
   ```
5. 验证是否已添加 MCP 服务器：

   ```bash
   claude mcp list
   ```
6. 确认 `appsflyer` 出现在已配置的 MCP 服务器列表中。
7. 提出一个 AppsFlyer 相关问题。例如：

   ```text
   我的 AppsFlyer 账户中有哪些应用？
   ```

   ```text
   上周在美国，“Mypets.android.com”的热门媒体渠道有哪些？
   ```

   ```text
   请生成“Mypets.android.com”过去一天的表现概览，并按广告活动细分。
   ```

</Accordion>

<div id="h_cursor-ide" />

<Accordion title="Cursor IDE">

使用 Cursor IDE 从您的本地开发环境连接到 AppsFlyer MCP。

1. 根据范围创建或打开配置文件：
   * **全局配置：** `~/.cursor/mcp.json`
   * **项目专用配置：** `.cursor/mcp.json`
2. 在您的 JSON 文件中，于 `mcpServers` 字段下添加以下条目：

   ```json
   {
     "mcpServers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
3. 重启 Cursor IDE 以应用新配置。
4. 出现提示时进行身份验证，以获取 AppsFlyer MCP 服务的访问权限。

</Accordion>

<div id="h_vs-code" />

<Accordion title="VS Code">

1. 按 `Cmd+Shift+P` 或 `Ctrl+Shift+P` 打开命令面板。
2. 选择 **配置 MCP 服务器**。
3. 在 `.vscode/mcp.json` 中，添加 AppsFlyer MCP 服务器配置：

   ```json
   {
     "servers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
4. 保存文件并重启 Copilot Chat。

</Accordion>

<div id="h_chatgpt" />

<Accordion title="ChatGPT">

您可以通过两种方式将 ChatGPT 与 AppsFlyer MCP 搭配使用。

* [自定义 GPT](#添加-appsflyer-自定义-gpt)：最适合用于简单访问 AppsFlyer 助手。
* [ChatGPT 中的 MCP](#在-chatgpt-中添加-appsflyer-mcp)：最适合希望将 AppsFlyer 数据引入 ChatGPT 对话的用户。

<div id="add-the-appsflyer-custom-gpt" />

#### 添加 AppsFlyer 自定义 GPT

1. 点击 <Anchor target="_blank" href="https://chatgpt.com/g/g-68b6a92eb8e0819194cbb81e1e635c0d-appsflyer">AppsFlyer 自定义 GPT</Anchor>。
2. 将该 GPT 保存到侧边栏，方便访问。
3. 打开自定义 GPT。
4. 提问。例如：

   ```text
   显示我上周 Meta 广告系列的绩效。
   ```

<div id="add-appsflyer-mcp-in-chatgpt" />

#### 在 ChatGPT 中添加 AppsFlyer MCP

<div id="note-3" />

> 📘 **备注**
>
> 要将连接器添加到您的组织并发布，可能需要管理员进行设置。

1. 添加连接器并将其发布到您的组织。
2. 填写以下连接器详细信息：
   * **名称：** AppsFlyer MCP
   * **URL：** `https://mcp.appsflyer.com/auth/mcp`
   * **身份验证：** OAuth
3. 如需首次连接，请前往 **设置 > Apps & Sources > AppsFlyer MCP**。
4. 连接到 AppsFlyer MCP。
5. 按照步骤完成连接，并使用您的 AppsFlyer 凭证登录。

完成设置后，打开一个聊天，选择 **来源** 或 **连接器**，然后开启 AppsFlyer 连接。

出于安全考虑，AppsFlyer MCP 大约每 10 小时会断开一次连接。如需重新连接，请重复连接流程。

</Accordion>

<div id="h_gemini-cli" />

<Accordion title="Gemini CLI">

使用基于浏览器的 OAuth 登录来使用 Gemini CLI。

<div id="add-appsflyer-mcp-to-gemini-cli" />

#### 将 AppsFlyer MCP 添加到 Gemini CLI

1. 在终端中，添加 AppsFlyer MCP 服务器：

   ```bash
   gemini mcp add appsflyer https://mcp.appsflyer.com/auth/mcp -t http
   ```
2. 启动 Gemini CLI：

   ```bash
   gemini
   ```
3. 在 Gemini CLI 提示符中，输入：

   ```text
   auth
   ```
4. 在浏览器中完成身份验证流程，然后返回终端。
5. 提出一个 AppsFlyer 问题。例如：

   ```text
   我的 AppsFlyer 账户中有哪些应用？
   ```

<div id="troubleshoot-gemini-cli-authentication" />

#### 排查 Gemini CLI 身份验证问题

如果身份验证失败，请以调试模式启动 Gemini CLI：

```bash
GEMINI_LOG_LEVEL=debug gemini
```

然后在 Gemini CLI 提示符中再次输入 `auth`。

</Accordion>

<div id="h_copilot-cli" />

<Accordion title="Copilot CLI">

使用基于浏览器的 OAuth 登录来使用 Copilot CLI。

<div id="add-appsflyer-mcp-to-copilot-cli" />

#### 将 AppsFlyer MCP 添加到 Copilot CLI

1. 打开终端。
2. 启动 Copilot CLI：

   ```bash
   copilot
   ```
3. 如果您尚未登录，请在 Copilot CLI 提示符中输入以下命令：

   ```text
   /login
   ```
4. 在浏览器中完成登录。
5. 在 Copilot CLI 提示符中输入：

   ```text
   /mcp add
   ```
6. 输入以下 MCP 服务器详细信息：

| 字段 | 价值 |
| --- | --- |
| 服务器名称 | `appsflyer` |
| 服务器类型 | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| 工具 | `*` |

7. 按 **Ctrl+S** 保存配置。
8. 出现提示后，在浏览器中完成 AppsFlyer 身份验证流程。
9. 返回 Terminal。
10. 提出一个 AppsFlyer 问题。例如：

    ```text
    我的 AppsFlyer 账户中有哪些应用？
    ```

</Accordion>

<div id="h_third-party-and-self-hosted-platforms" />

<Accordion title="第三方和自托管平台">

使用 MCP 令牌通过 AppsFlyer MCP 对第三方或自托管系统进行身份验证。这支持与 n8n、Make 或您自己的 LLM 驱动型代理等平台进行自动化和 AI 集成。

MCP 令牌是账户层级的持有者令牌，并继承创建该令牌的管理员权限。您可以在 <Anchor target="_blank" href="/marketers/zh/docs/managing-appsflyer-tokens">安全中心 > AppsFlyer 令牌</Anchor> 中访问权限和管理它。

<div id="mcp-connection-details" />

#### MCP 连接详情

如需将您的自动化或代理平台连接到 AppsFlyer MCP，请使用以下配置：

* **身份验证类型：** Bearer Token
* **基础 URL / 端点：**`https://mcp.appsflyer.com/auth/mcp`
* **Bearer Token：** 您的 MCP 令牌

<div id="note-4" />

> 📘 **备注**
>
> 切勿公开分享或发布您的令牌。请将其视为私密凭证。您的 MCP 令牌会授予对您的 MCP 环境的直接访问权限。

<div id="example-use-cases" />

#### 使用场景示例

| 品类 | 示例 |
| --- | --- |
| 自定义代理 | 构建一个使用 MCP 获取数据、分析数据并发送建议的 AI 代理。 |
| LLM 对接 | 让自托管 LLM 通过 MCP 查询广告系列表现指标。 |

</Accordion>

<div id="h_other-platforms" />

<Accordion title="其他平台">

AI 智能体 还支持连接以下平台：

| 平台 | 重定向 URI | 详细说明 |
| --- | --- | --- |
| Microsoft 365 Copilot | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` | <Anchor target="_blank" href="https://github.com/MicrosoftDocs/m365copilot-docs/blob/main/docs/plugin-mcp-apps.md">Microsoft 365 Copilot：插件与 MCP 应用</Anchor> |
| Microsoft Azure AI Foundry | `https://cas.services.azure-ai.net/app/oauth/redirect` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/mcp-authentication">Azure AI Foundry：MCP 身份验证</Anchor> |
| Microsoft Copilot Studio / Power Platform（自定义连接器） | `https://global.consent.azure-apim.net/redirect/{connector-slug}` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio">在 Copilot Studio 中使用企业级 MCP 服务器</Anchor> |
| Google Gemini Enterprise | `https://vertexaisearch.cloud.google.com/oauth-redirect` | <Anchor target="_blank" href="https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server">配置自定义 MCP 服务器</Anchor> |
| Amazon Quick（原名 QuickSight） | `https://{region}.quicksight.aws.amazon.com/sn/oauthcallback` | <Anchor target="_blank" href="https://docs.aws.amazon.com/quick/latest/userguide/mcp-integration.html">MCP 对接 – Amazon Quick</Anchor> |

我们会持续验证更多平台并编写相关文档，不断扩充此列表。如需连接其他平台，请联系您的 CSM，或发送 email 至 [hello@appsflyer.com](mailto:hello@appsflyer.com)，我们将协助您完成连接。

</Accordion>

<div id="h_use-multiple-accounts-or-agencies" />

<Accordion title="使用多个账户或代理">

AppsFlyer MCP 一次只能连接到一个 AppsFlyer 账户。

<div id="switch-between-accounts-browser-based-oauth" />

#### 切换账户（基于浏览器的 OAuth）

如果您使用同一个 email 管理多个 AppsFlyer 账户，您可以切换 MCP 连接到哪个账户：

1. 在 AppsFlyer 中，将您要连接的账户设置为主账户。
2. 请在您的 MCP 客户端中再次登录。

您无法在单个连接中并排查看或查询多个账户。

<div id="connect-multiple-accounts-simultaneously-bearer-token" />

#### 同时连接多个账户（持有者令牌）

要同时连接多个账户（例如用于代理场景），请使用多代理流程，而不要使用基于浏览器的 OAuth：

1. 请为每个账户在 **账户菜单 > 安全中心 > AppsFlyer Tokens** 中创建一个 MCP 令牌。
2. 在您的代理平台中，使用各自的 bearer token 分别连接每个账户。

您可以在<Anchor target="_blank" href="https://www.youtube.com/watch?v=o5oK-yWuE5E">此视频</Anchor>中查看此流程的示例。

</Accordion>

<div id="use-appsflyer-mcp" />

## 使用 AppsFlyer MCP

<div id="use-cases-and-prompts" />

### 使用场景与示例提示

AppsFlyer MCP 为您提供了一套工具和资源，旨在帮助您获取营销分析、表现洞察和配置信息。

<div id="important" />

> 🚧 **重要提示！**
>
> 通过 AppsFlyer MCP 生成的答案，仅在以下支持的使用场景中是可靠的。超出这些使用场景的回答未经 AppsFlyer 验证，可能不准确或具有误导性。对于超出 AppsFlyer MCP 对接预期范围的 AI 生成答案，我们无法保证其精确性或正确性。

一些使用场景与示例提示包括：

<div id="analyze-performance" />

<Accordion title="表现分析">

实时探索汇总的营销表现数据。您可以识别表现最佳和表现不佳的广告系列，进行对比、发现趋势并挖掘洞察，以帮助指导决策。

**提示：** 「上周 Mypets.android.com 在美国表现最佳的媒体渠道有哪些？」？

**预期 AI 回答：** AI 会返回表现最佳的媒体渠道，包括安装量、收入和 ROAS。

**提示：** 「哪个广告活动的 ROAS 最高，且总安装量至少为 5000？」？

**预期的 AI 回答：** AI 会识别并对符合条件的广告活动进行排序，并提供表现洞察。

**提示：** 「昨天 Mypets.android.com 应用在中国的安装量是多少？」？

**预期 AI 回答：** AI 会返回该应用当天在中国的安装量。

**提示：** 「请生成 Mypets.android.com 在过去一天的表现概览，并按广告活动细分。」。

**预期的 AI 响应：** AI 会返回该应用按广告活动细分的效果报告。

**提示：** 「对比上周与前一周的 D1 留存，按媒体渠道分组。」。

**预期的 AI 响应：** AI 会按媒体渠道分组，对 D1 留存率进行周同比较。

<div id="h_analyze-web-performance" />

<div id="note-5" />

> 📘 **备注**
>
> <strong>通过 Cowork 更快开始：另存为 Skill。</strong>如果您的团队在 Claude Cowork 中工作，请使用 <Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">面向营销人员的 Claude Cowork 入门套件</Anchor>，以更快完成设置。该入门套件包含激活计划、现成可用的模板，以及可直接复制粘贴的提示词，帮助您从第一天起就通过 AI 处理您的 AppsFlyer 数据，因此无需从零开始构建第一个工作流、报告或简报。

</Accordion>

<div id="h_analyze-creative-performance" />

<Accordion title="分析素材表现">

<Embed title="[Beta] AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

查看不同广告平台、广告系列和应用中的素材层级表现数据（包括花费、安装量、CPI、ROAS、留存和收入群组）。按素材名称、类型、尺寸、时长、素材时长、结尾卡片、应用内事件（例如达到的关卡、首次存款或购买）等维度细分。使用这些数据找出表现最好和最差的素材，及早发现素材疲劳，并在查看数据时调出素材预览。

**提示词：** 「上个月，Mypets.android.com 中按 ROAS 排名最高的素材有哪些？」

**预期 AI 回复：** AI 检索按 ROAS 排名最高的素材，并列出每个素材的花费、安装量和 ROAS。

**提示词：** 「本季度在美国，哪种素材类型（视频、图片、HTML 或文本）的 CPI 最低？」

**预期 AI 回复：** AI 按素材类型细分表现，返回每种类型的 CPI，并突出显示表现最佳的类型。

**提示词：** 「显示 Meta 上投放超过 2 周且 ROAS 呈下降趋势（可能出现素材疲劳）的素材。」

**预期 AI 回复：** AI 按天展示每条素材的 ROAS 趋势，并标记持续下降的素材。

**提示词：** 「找出 Mypets.android.com 按第 7 天收入群组排名前 5 的素材，并显示预览。」

**预期 AI 回复：** AI 返回按第 7 天收入排名前 5 的素材，并附上素材资源链接，方便您同时查看每条素材及其数据。

**提示词：** 「我的视频素材中，哪种结尾画面推动的留存效果最好？这一效果随素材投放时长如何变化？」

**预期 AI 回复：** AI 按结尾画面类型和素材投放时长细分留存数据，并指出表现最好的组合。

**提示词：** 「上个月哪个广告系列的安装成本最高？推动该成本的前 3 条素材是什么？」

**预期 AI 回复：** AI 找出成本最高的广告系列，并按花费或安装量对其素材排序。

**提示词：** 「上个月哪些素材推动的首次存款最多？每条素材的单次首次存款成本是多少？」

**预期 AI 回复：** AI 按素材细分首次存款事件，返回各素材的事件数量、单次事件成本、花费和安装量。

**提示词：** 「按素材类型展示过去 30 天 Meta 上的 ROAS 和升级事件数据。」

**预期 AI 回复：** AI 返回各素材类型的 ROAS 和升级事件数量，并指出表现最好的类型。

</Accordion>

<div id="h_analyze-incrementality-experiments" />

<Accordion title="分析获客实验的增量效果">

检索您的获客增量分析实验及其结果，包括提升率、增量转化、增量分析系数以及单次增量转化成本。使用这些信息了解哪些广告系列带来了真实的增量增长，以及应将预算转向何处。

**提示：** 「上个季度在美国针对 Mypets.android.com 运行了哪些增量分析实验？」？

**预期的 AI 响应：** AI 会返回与该应用、国家和日期范围匹配的实验，包括每个实验的状态、媒体渠道、衡量事件和测试周期。

**提示：** 「总结增量分析实验 12345 的结果」

**预期的 AI 响应：** AI 会返回该实验的提升率、增量转化、相较于经典归因的增量分析系数，以及单次增量转化成本，并给出该实验置信水平下的可信区间。

**提示：** 「对比我过去 6 个月内所有增量分析实验的单次增量操作成本和增量 ROAS。」。

**预期的 AI 响应：** AI 会并排比较您过去 6 个月内已完成实验的效率，并重点标出哪些广告系列每一美元广告支出带来的增量价值最高。

</Accordion>

<div id="analyze-skan-performance" />

<Accordion title="分析 SKAN 表现">

使用 Apple 的 SKAdNetwork 框架，获取 iOS 广告系列表现洞察。识别表现最佳的广告系列，并分析 KPI 趋势以支持决策。

**提示：** 「上个月各广告平台的 ROI 是多少？」？

**预期的 AI 响应：** AI 会检索所选时间段的 ROI 结果，并突出显示表现最佳的广告平台。

**提示：** 「哪些广告系列的 CPI 最低？」？

**预期的 AI 响应：** AI 会识别 CPI 最低的广告系列，并对表现最佳的广告系列进行排名。

**提示：** 「上个月事件 af\_subscribed 的每周转化率是多少？」？

**预期的 AI 响应：** AI 会按周细分该事件的转化率，并指示整体趋势。

**提示：** 「哪些广告平台的 null rate 最高？ 这些广告平台下哪些广告系列的 null rate 最高？」

**预期的 AI 响应：** AI 会识别 null rate 最高的广告平台，并列出对这些比率贡献最大的广告系列。

</Accordion>

<div id="h_protect360-detection-analytics" />

<Accordion title="Protect360 检测分析">

实时监控 Protect360 账户中的作弊检测数据。无需打开数据面板，即可查看作弊趋势、识别推动作弊数量或作弊率上升的来源，并调查已标记的检测结果。

**提示词：** 「本周作弊数量是上升了还是下降了？」

**预期 AI 回复：** AI 返回过去七天与此前七天的作弊归因总数，并给出绝对变化量和变化百分比，以及一句话概括变化趋势。

**提示词：** 「目前作弊归因占总归因的百分比是多少？」

**预期 AI 回复：** AI 返回当前周期作弊归因占总归因的比例，并按实时检测和归因后检测分别展示。

**提示词：** 「本周检测到多少次作弊归因？实时检测和归因后检测各有多少？」

**预期 AI 回复：** AI 分别返回过去七个完整自然日实时屏蔽数量和归因后作弊数量。

<div id="fraud-composition" />

#### 作弊类型构成

深入查看各来源之前，先了解出现了哪些作弊类型，以及哪些检测原因对应的作弊数量正在增长。

**提示词：** 「本周期虚假归因和劫持归因分别有多少？」

**预期 AI 回复：** AI 返回虚假归因和劫持归因的数量及各自占作弊总量的比例，并按实时检测和归因后检测分别展示。

**提示词：** 「以下哪种作弊原因增长最快：机器人作弊、行为异常、CTIT 异常、激活劫持、站点 ID 拒绝名单，还是点击刷量？」

**预期 AI 回复：** AI 按周环比增幅对作弊原因排序，并返回每种原因的绝对变化量和百分比变化。

<div id="concentration-by-source" />

#### 按来源划分的集中情况

确认作弊情况发生变化后，找出作弊集中在哪里。

**提示词：** 「本周哪个媒体渠道的作弊量最高？」

**预期 AI 回复：** AI 按作弊归因数量对媒体渠道排序并返回列表。直投流量和代理流量会显示为不同的流量来源。

**提示词：** 「哪个媒体渠道的作弊率最高？排除归因次数少于 500 次的来源。」

**预期 AI 回复：** AI 应用归因量下限后返回作弊率排名，并说明所用的下限。直投流量和代理流量会分开显示。

**提示词：** 「按地理位置细分过去 30 天的作弊集中情况。」

**预期 AI 回复：** AI 按国家/地区返回所选时段的作弊量和作弊率，并按作弊量排序。

<div id="biggest-movers" />

#### 变化幅度最大的项目

与上一周期相比，查看增幅或降幅最大的项目。

**提示词：** 「按媒体渠道查看，与上一周期相比，作弊量增幅最大的 5 个渠道是哪些？」

**预期 AI 回复：** AI 返回与等长的上一周期相比，作弊归因数量绝对增量最大的五个媒体渠道，并列出变化量和百分比变化。

**提示词：** 「与上一周期相比，作弊量降幅最大的 5 项是哪些？」

**预期 AI 回复：** AI 返回绝对降幅最大的五个媒体渠道，并列出变化量和百分比变化。

<div id="validation-rules-outcomes" />

#### 验证规则结果

追踪验证规则的执行结果，并分别查看「已屏蔽」和「已屏蔽归因」两种结果。

**提问：** 「本期我的验证规则分别屏蔽了多少次归因，以及多少次屏蔽归因？」

**预期 AI 回答：** AI 分别返回「屏蔽」和「屏蔽归因」的数量。**屏蔽**表示该安装已被完全移除，且未归因于任何一方。**屏蔽归因**表示该安装有效，但作弊归因请求被拒绝，归因已更正为有效来源或自然流量。

**提问：** 「本期哪条验证规则屏蔽的数量最多？」

**预期 AI 回答：** AI 按所选期间的屏蔽数量对验证规则进行排名，并返回列表。

<div id="tagged-detections" />

#### 标记检测

查看标记模式下的内容，并评估是否有值得转为实施模式的检测领域。

**提问：** 「我的标记检测主要集中在哪些方面？」

**预期 AI 回答：** AI 按检测类型和媒体渠道返回标记检测数量。直接流量和经代理商投放的流量分别展示。

**提问：** 「标记数量是在增长还是减少？」

**预期 AI 回答：** AI 返回已标记归因和已标记应用内事件与上一周期的对比结果，包括变化趋势和变化百分比。

**提问：** 「哪些检测领域表现足够突出，值得评估是否转为实施模式？」

**预期 AI 回答：** AI 找出检测数量较多、在整个期间持续出现且集中于少数几个来源的检测领域。它会呈现支持和反对的信号，但不会建议是否实施。

<div id="attribution-spoofing" />

#### 归因伪造

归因伪造与主要作弊 KPI 分开追踪，AI 也会单独报告相关数据。

**提问：** 「我的流量中，有多少因归因伪造被标记、被屏蔽或未被标记？」

**预期 AI 回答：** AI 根据现有数据，分别返回所选日期范围内归因伪造检测中的三项伪造计数（已标记、已屏蔽和未标记）总数。 AI 不会将这些数字计入主要作弊 KPI。

**提问：** 「哪些来源与归因伪造的关联程度最高？」

**预期 AI 回答：** AI 返回与已标记归因伪造关联程度最高的来源，并明确以关联关系表述。它会指出，关联程度高并不意味着渠道是攻击来源。有些情况下，渠道本身也是攻击目标。

</Accordion>

<div id="onelink-management" />

<Accordion title="OneLink 管理">

创建 OneLink 链接，查询并审核模板和智能横幅，以支持一致的路由和准确的用户旅程。 MCP 可帮助您排查问题、批量验证链接配置，并通过对话创建新链接。

**提示词：** 「在 HolidayPush2025 模板下，为我们的 email 新闻简报创建一个 OneLink 链接，广告系列名称设为 black\_friday，深度链接值设为 sale\_page。」

**预期 AI 回复：** AI 找到模板及其域名，汇总链接参数，并请您确认。您批准后，AI 会创建链接并返回短 URL。

**提示词：** 「审核 “HolidayPush2025” 模板，并展示所有带参数的链接。」。

**预期的 AI 响应：** AI 会返回一个 CSV 表，其中包含短链接及其关联的参数值。

**提示词：** 「为什么这个 OneLink 会将现有用户重定向到 App Store？」？

**预期的 AI 响应：** AI 会根据链接参数和回退逻辑返回排障洞察。

**提示词：** 「列出 TravelBuddy 应用所有支持二维码的 OneLink。」。

**预期的 AI 响应：** AI 会返回包含二维码链接和相关元数据的 OneLink 列表。

**提示词：** 「此链接包含哪些参数、功能和重定向行为：[https://mypets.onelink.me/abc123](https://mypets.onelink.me/abc123)?」？

**预期的 AI 响应：** AI 会按类别返回该链接的参数、其已启用的功能（如深度链接和再营销），以及它如何根据设备、平台和安装状态将用户重定向。

**提示：** 「列出我的账户中所有活跃的智能横幅。」

**预期的 AI 回复：** AI 返回横幅的元数据，包括横幅 ID、名称、分组、网站和横幅类型。

**提示：** 「比较过去 30 天我的两个智能横幅素材的表现。」

**预期的 AI 回复：** AI 并列返回所选横幅的曝光、点击和安装数据。

</Accordion>

<div id="knowledge-base-and-developer-support" />

<Accordion title="知识库和开发人员支持">

快速访问 AppsFlyer 文档和 DevHub 资源。在 AI 聊天中直接获取有关 SDK 配置、产品行为和衡量逻辑的答案。

**提示词：** 「如何在 Android 上配置应用内事件去重？」？

**预期的 AI 响应：** AI 会提供配置步骤、代码示例和最佳实践。

**提示词：** 「TikTok 安装的归因回溯窗口是多少？」？

**预期的 AI 响应：** AI 会根据最新的平台归因规则进行说明。

**提示词：** 「使用 AppsFlyer 优化我的应用 ROAS 的最佳方法是什么？」？

**预期的 AI 响应：** AI 会概述用户细分、渠道优化以及 LTV 衡量最佳实践等策略抓手。

</Accordion>

<div id="apps-management" />

<Accordion title="应用管理">

获取关键应用配置详情，例如归因窗口期、会话超时、再互动设置等。使用这些信息审核并比较您产品组合中的应用设置。

**提示词：** 「我的游戏应用设置的归因窗口期是多少？」？

**预期的 AI 响应：** AI 会返回应用列表及其配置的归因窗口期，并标出任何偏离标准的情况。

**提示词：** 「我的哪些应用设置了不同的回溯窗口？」？

**预期的 AI 响应：** AI 会列出采用非标准回溯窗口的应用，并显示其配置值。

**提示词：** 「列出我所有处于活跃状态的已置顶 iOS 应用。」。

**预期的 AI 回复：** AI 会返回当前处于活跃状态的已置顶 iOS 应用列表，包括应用 ID 和名称。

**提示词：** 「AppsFlyer 游戏应用当前的会话超时设置是什么？ 它会影响我的再互动归因吗？」

**预期的 AI 回复：** AI 会返回会话超时设置，并说明其对再互动的影响。

</Accordion>

<div id="h_01M6DQ8W2JQ9ECH5VEZPRT7221" />

<Accordion title="渠道对接管理">

获取应用的渠道对接状态和配置，查看哪些渠道处于活跃状态、各渠道的配置方式，以及事件映射和归因设置是否符合预期。无需打开 AppsFlyer HQ 界面，即可据此检查对接状态并排查特定渠道的问题。

<div id="note-6" />

> 📘 **Note**
>
> 渠道对接管理目前仅支持读取。您可以通过 AppsFlyer MCP 获取并审核配置，但仍须在 AppsFlyer HQ 界面中进行更改。

**提示：** 「Mypets.android.com 有哪些活跃渠道？」

**预期的 AI 回复：** AI 返回该应用的活跃渠道对接列表，包括渠道名称、渠道类别和平台。

**提示：** 「Mypets.android.com 使用了哪些技术渠道？」

**预期的 AI 回复：** AI 返回该应用中归类为技术渠道（分析类对接）的活跃对接子集。

**提示：** 「这个应用为 AppLovin 配置了多长的归因窗口期？」

**预期的 AI 回复：** AI 返回 AppLovin 对接中配置的安装归因回溯窗口。

**提示：** 「显示 Mypets.android.com 上 Moloco 的完整配置。」

**预期的 AI 回复：** AI 返回该对接的完整配置，包括归因设置、数据共享开关和应用内事件映射。

<div id="h_automate-partner-integration-checks" />

<Accordion title="自动检查渠道对接">

在您的 AI 工具中，将以下提示词设置为定时或满足条件时触发的自动化任务。每条提示词都会调用 `attribution_get_app_partner_integrations`、`attribution_get_app_partner_integration_configuration` 或两者，并明确列出所需的具体字段。这样，AI 就能获得明确的查询参数，而不是模糊的请求。

**使用提示词：** 将提示词复制到您的 AI 工具中，把每个尖括号中的占位符替换为您自己的值，并设置为每天、每周、每月或满足条件时运行。

**下载技能：** <Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=1G-iBI_Vj1nDuz8jZG4slI_BMowuUrDsD">将全部六项检查下载为技能</Anchor>，以便在您的 AI 工具中重复使用。

设计自动化流程时，请注意以下限制：

* `attribution_get_app_partner_integrations` 需要 `app_id`，即涵盖该应用所有平台的统一应用 ID。可选参数 `partner_type` 和 `platform` 用于筛选结果。如需检查多个应用，AI 会针对每个应用分别调用一次，并自行比较结果。
* `attribution_get_app_partner_integration_configuration` 需要 `app_id` 和 `partner_id`。该工具会返回 `platform` 和 `partner_type`，因此您无需提供这两个参数。可选参数 `include` 可将响应限定为一个设置组，例如 `conversions_settings`。
* 代理类型的对接仅出现在 `attribution_get_app_partner_integrations` 返回的列表中。无法通过 `attribution_get_app_partner_integration_configuration` 获取这些对接的配置。
* 这两个工具都不会显示发生了哪些变更，也不会显示对接是何时添加的。用于监控新增对接和核查被遗忘配置的提示词，是通过让 AI 自行保存 Snapshot，并在下次运行时与其进行比较来实现的。
* 配置响应中缺少某个设置组，表示「未配置」，而不是值为零。这些提示词要求 AI 报告配置缺项，而不是将其报告为错误。

<div id="h_check-portfolio-integration-hygiene" />

<Accordion title="检查应用组合中的对接配置规范">

**功能：** 扫描多个应用中所有活跃的渠道对接，标记配置不完整或不一致的情况，例如未启用应用内事件、未配置转化回传，或配置项异常稀少。

**建议频率：** 每周一次，或在季度业务回顾（QBR）前几天执行。

**提示词：**

```text
我想创建一项定期运行的任务，检查 <app name(s)> 的渠道对接状态，并标记配置不完整或有误的对接。

请按以下逻辑执行。
1. 针对 <app name(s)> 中的每个应用，使用该应用的 app_id 调用 attribution_get_app_partner_integrations，获取其所有活跃的对接。
2. 针对每个非代理对接，使用相应的 app_id 和 partner_id 调用 attribution_get_app_partner_integration_configuration，获取其完整配置。该工具无法读取代理对接，因此请按 partner_id 列出这些对接，并注明无法检查其配置。
3. 如有以下任一情况，请标记相应对接：缺少 inapp_events_settings，或其中的 enabled 为 false；conversions_settings 中完全没有 install_attribution 组；或完全缺少 conversions_postbacks 或 inapp_events_settings。
4. 请注意：缺少某个配置组表示「未配置」，而不是 Zero。不要将其视为错误。请将其标记为值得检查的配置缺口。
5. 分别按应用和渠道汇总检查结果，以便判断缺口是仅涉及某个应用，还是涉及该合作伙伴整体。

格式如下：
渠道对接规范检查 — <date range>

<App name>:
- <partner_id>: <what's missing>
- 无法读取（代理）: <partner_id>

设置为运行 <every Monday at 8am> 或 <a few days before your QBR date>.
```

**自定义：** 选择要纳入的应用、定义「不完整」的判定条件（添加或移除具体检查项），以及设置检查结果的分组方式。

**补充更多详情：** 「同时列出每项被标记的对接的 partner\_type，以便判断问题主要出在广告平台还是技术渠道。」或者：「仅在对接当前处于活跃状态时才标记。跳过所有 is\_active: false 的对接。」

</Accordion>

<div id="h_check-configuration-consistency-across-apps" />

<Accordion title="检查各应用的配置是否一致">

**作用：** 比较同一渠道在多个应用中的配置，并标记配置不同的应用。例如，某个应用的归因窗口期为 7 天，而其他应用均为 30 天。

**建议频率：** 每月一次，或每次接入新应用时运行。

**提示词：**

```text
我希望创建一项检查任务，核查所有应用中的<partner_id, for example facebook_int> 配置是否一致，并标记出配置异常的应用。

按以下逻辑执行。
1. 对于 <app name(s), or "all apps I have access to"> 中的每个应用，使用该应用的 app_id 调用 attribution_get_app_partner_integrations，确认该渠道在该应用上处于活跃状态。
2. 对于该渠道处于活跃状态的每个应用，使用该应用的 app_id 和 partner_id=<partner_id> 调用 attribution_get_app_partner_integration_configuration，并设置 include=conversions_settings。
3. 比较所有应用中的 install_attribution、reengagement_attribution、reinstall_attribution、preload、retargeting_inactivity、cross_platform_attribution 和 data_sharing 配置组，重点比较每个组内的 id/value 对。
4. 如果某个应用为同一 id 配置的 value 与其他大多数应用不同，就标记该应用。注明具体字段，并并列列出两个值。
5. 如果某个配置组存在于部分应用中，却不存在于其他应用中，也要标记这种情况。这种不一致比已有配置组内的值不同更严重。

格式如下：
配置一致性检查 — <partner_id> — <date>

一致的配置： <list of apps>
存在差异的配置：

 <app_id>: <field> 未 <value>, 而其他应用均为 <majority value> 。

运行 <monthly> 或 <whenever a new app is added>.
```

**自定义：** 选择要检查的渠道、最重要的配置组，以及定义「配置不同」的判定标准（任何差异，或达到具有实际意义的阈值）。

**补充更多详情：** 「同时检查该渠道在这些应用中的 inapp\_events\_settings。」或者：「如果两种配置的应用数量大致相同，请分别列出两组应用及其配置的值，不要假定其中一组是基准。」

</Accordion>

<div id="h_watch-for-new-integrations" />

<Accordion title="监测新对接">

**作用：** 在有人偶然发现之前，识别应用中新上线的渠道对接。

**建议频率：** 每天一次。

**提示词：**

```text
我想创建一个任务：每次 <app name> 上有新的渠道对接上线时就通知我，免得我偶然才发现。

具体逻辑如下：
1. 每次运行此任务时，使用 <app_id> 调用 attribution_get_app_partner_integrations，并保存返回的完整列表，包括各项的 partner_id 和 is_active 值。
2. 将本次列表与上次运行时保存的列表进行比较。此工具没有「添加日期」字段。只能通过比较本次与上次运行获取的列表来识别新增项，不能使用 API 提供的筛选条件。
3. 对于今天列表中有、上次列表中没有，且不属于代理的每个活跃 partner_id，调用 attribution_get_app_partner_integration_configuration 获取其初始配置。此工具无法读取代理对接，因此请按 partner_id 列出这些对接，并说明无法检查其配置。
4. 请告诉我渠道名称、partner_type，并用一行文字概述其初始配置。

按以下格式输出：
新增渠道对接 — <date>
- <partner_id>（<partner_type>）：<one-line config summary>
- 无法读取（代理）：<partner_id>

如果自上次运行以来没有新的渠道对接上线，简要说明即可。不要发送空摘要。

按 <daily at 9am> 运行此任务。
```

**可自定义：** 要监控的应用，以及每个新渠道需要包含多少配置详情。

**如需更多详情，可添加：** 「如果昨天处于活跃状态的渠道未出现在今天的列表中，也请告诉我。」请将其视为已移除，而不是忽略。」

</Accordion>

<div id="h_verify-a-partner-before-launch" />

<Accordion title="上线前核查渠道">

**作用：** 在广告系列上线前核实特定渠道的归因和事件配置是否正确，而不是直接假定配置无误。

**建议频率：** 触发式，在计划上线前一两天执行。

**提示词：**

```text
我想在 <launch date or event> 之前，对 <app name> 上的 <partner_id> 进行上线前检查，以确认其配置符合我们的预期。

具体逻辑如下：
1. 针对 <app_id> 和 <partner_id> 调用 attribution_get_app_partner_integration_configuration，不设置 include 过滤条件，以获取完整配置。
2. 确认 is_active 为 true。如果不是，请停止检查，并将其标记为首要问题。
3. 检查 install_attribution 是否包含预期的回溯窗口（<例如 af_click_lookback = 7>）。无论是否符合预期，都请告诉我实际值。
4. 检查 inapp_events_settings 是否已启用，并在 inapp_events_settings.events[] 中查找<确切的事件名称（例如 af_purchase）>。告诉我每个事件是否已映射、映射到哪个渠道事件，以及映射条件是什么。
5. 标记任何看起来不对、缺失或与我上述要求不符的内容。不要只是默默确认正常情况。如果整个配置组缺失，例如没有 conversions_postbacks 或 data_sharing，也请标记出来。

请按以下格式输出：
Pre-launch check — <partner_id> on <app name> — <date>
- Status: <active or inactive>
- Attribution window: <value> (expected <expected value>)
- Event mapping for <event name>: <mapped_to_partner_event>, condition: <condition>
- Issues found: <list, or "none">

运行此操作：<once, on request> 或 <automatically two days before any scheduled launch>。
```

**自定义：** 渠道、应用和事件组合，以及每个字段中哪些值算作「预期值」。

**如需更多详情，请添加：** 「也请告诉我上次更新时间（updated\_at），以便我了解最近是否有人修改过配置。」

</Accordion>

<div id="h_audit-forgotten-configurations" />

<Accordion title="检查被遗忘的配置">

**作用：** 标记长期未调整的对接，避免继续使用被遗忘的设置。

**建议频率：** 每季度一次。

**提示词：**

```text
我想检查 <app name(s)>，标记看起来像被遗忘的渠道对接。没有针对每项对接的 updated_at 字段，因此请改用应用级的「上次更新」日期和对接配置内容。

以下是逻辑：
1。对每个应用调用 get_app_settings，并记录其「上次更新」日期。调用 attribution_get_app_partner_integrations（涵盖所有渠道类型），仅保留 is_active 为 true 的对接。
2. 针对每个非代理类型的活跃对接，调用 attribution_get_app_partner_integration_configuration，不设置 include 过滤条件。该工具无法读取代理对接。请按 partner_id 列出这些对接，并说明无法检查其配置。
3. 标记「上次更新」日期距今超过<12 个月>的应用。明确标注这是应用的日期，而不是对接的日期。
4. 对每项可读取的对接，标记以下任何迹象：
   - inapp_events_settings.enabled 为 false，但事件仍有映射
   - inapp_events_settings 或 conversions_postbacks 整个配置组缺失
   - 值看起来像占位内容（例如「aaa」或「test」）
   - ID 或链接参数为空
   配置组缺失表示「未配置」，不表示值为零。请称其为值得检查的缺口，而不是错误。
5. 按「上次更新」日期从早到晚对应用排序。在每个应用内，先列出信号最多的对接。
6. 不要说明对接已保持不变多长时间。仅报告您能看到的内容。

格式如下：
长期未更新的配置审查 — <date>
<app_id>：应用设置上次更新于 <date>，距今已有 <X> 个月
- <partner_id>（<partner_type>）：<signal>；<signal>
- 无法读取（代理）：<partner_id>

每 <quarterly> 运行一次。
```

**自定义：** 未更新时长阈值、纳入的应用以及检查的信号。

**如需更多详情，可添加：** 「运行后，将每项配置的 Snapshot 保存到内存中。下次运行时，与上次的 Snapshot 比较，列出发生变化和未发生变化的对接。」只有通过这种方式才能判断「自上季度以来未发生变化」，而且必须先保存首个 Snapshot，之后才能进行判断。

</Accordion>

<div id="h_break-down-integrations-by-partner-type" />

<Accordion title="按渠道类型细分对接">

**作用：** 按渠道类别（代理权限、广告平台、技术渠道）汇总对接数量，供业务回顾使用。

**建议频率：** 每月一次，或在 QBR 前几天。

**提示词：**

```text
请汇总 <app name(s), or "all active apps"> 中渠道对接按类别划分的情况。说明纳入了哪些应用，以及排除了多少个应用（例如待处理应用）。

具体逻辑如下：
1。针对每个应用调用一次 attribution_get_app_partner_integrations，不设置 partner_type 过滤条件，并将 page_size 设为 100。每个条目都有 partner_type，因此调用一次即可。如果某个应用有超过 100 个条目，请获取后续页面。
2. 仅统计 is_active 为 true 的条目。报告排除了多少个非活跃条目。
3. 分别按应用和平台统计代理、ad_network 和 tech_partner 的数量，然后汇总。将代理列标记为「有权限的代理」，因为代理在应用中属于权限，而不是已配置的对接。
4. 如果同一平台的其他应用已配置对接，请标记未配置任何对接的应用。对接情况因平台而异，因此仅比较同一平台的应用；跨整个应用组合比较会将正常差异也标记出来。缺少某项对接意味着「未配置」，因此应将其标记为值得检查的缺项，而非错误。
5. 如果整个应用组合中某个类别的数量为零，请明确说明。

按平台整理成表（平台、应用、广告平台、有权限的代理、技术渠道、无权限的应用），然后用一段话总结要点。在表格下方列出各应用的详细信息。

在<每月 1 日>或<季度业务回顾会议 QBR 前几天>运行此操作。
```

**可自定义：** 纳入哪些应用、显示实际数量还是百分比，以及是否将非活跃对接计入统计。

**如需更多详情，请添加：** 「列出每个类别中的具体 partner\_ids。」如需逐月比较，请添加：「保存本月的数量，并与上月比较。」

</Accordion>

</Accordion>

</Accordion>

<div id="audiences-management" />

<Accordion title="受众管理">

清晰了解受众结构、归属、渠道连接情况和活跃测试。监控上传健康状况，检测连接失败，识别失效的受众，并了解每个受众的配置方式。使用这些信息简化跨职能广告系列管理。

**提示词：** 「给我 FinancePro 应用的所有活跃受众。」。

**预期的 AI 回复：** AI 会返回受众列表，以及创建日期、所有者和渠道等元数据。

**提示词：** 「谁最后更新了受众 Churned Users - Tier A？」？

**预期的 AI 回复：** AI 会返回最后一次修改的用户 ID 或 email，以及对应的时间戳。

**提示词：** 「列出当前正在与 Meta 和 TikTok 进行分组测试的所有受众。」。

**预期的 AI 回复：** AI 会返回活跃受众列表，包括测试配置和拆分比例。

**提示词：** 「我想测试 Moloco 与 Google，给我所有连接到 Google 的受众。」。

**预期的 AI 回复：** AI 会返回连接到 Google 的受众列表，以及它们当前的状态和配置。

**提示词：** 「我即将关闭（广告平台），给我一份当前正在运行的活跃受众列表。」。

**预期的 AI 回复：** AI 会返回所有活跃受众，以及它们连接的渠道和当前状态。

**提示词：** 「给我一份所有活跃受众、其连接的渠道及其当前拆分情况的列表。」。

**预期的 AI 回复：** AI 会返回完整的受众列表，包括每个渠道连接及其拆分比例。

**提示词：** 「我连接到 Meta 的受众当前是否有上传失败的？」？

**预期的 AI 回复：** AI 会返回连接到 Meta 且上传状态为失败的受众列表，包括每个受众对应的错误信息。

**提示词：** 「我想查看我的 TikTok 广告系列，哪些连接到 TikTok 的受众出现失败了？ 从什么时候开始的？」

**预期的 AI 回复：** AI 会返回所有连接到 TikTok 且状态为失败的受众，以及它们上次成功上传的时间。

**提示：** 「给我列出在过去 7 天内没有成功上传的所有受众。」。

**预期的 AI 响应：** AI 会返回一份在过去 7 天内没有成功上传的受众列表，以及它们当前的连接状态。

</Accordion>

<div id="feedback-tool" />

<Accordion title="反馈工具">

您可以通过助手界面直接提交您使用 AppsFlyer MCP 的体验反馈。您的反馈有助于我们改进产品并塑造产品的未来。

**提示：** 「分析工具提供的分析数据非常棒，对我们的决策帮助很大。我希望在分析中增加应用内事件衡量选项。」

**预期的 AI 响应：** AI 会将反馈提交给 AppsFlyer MCP 产品团队。

</Accordion>

<div id="cost-configuration-integration" />

<Accordion title="成本配置对接">

借助 Cost Configuration MCP，您可以更清晰地了解并控制成本数据。此对接可帮助您最大化成本覆盖率、及早发现对接缺口，并确保各广告平台中的成本数据完整且准确。

**提示：** 「我的 AppsFlyer 账户中有哪些活跃的成本对接？」？

**预期的 AI 响应：** AI 会列出您 AppsFlyer 账户中所有已启用的成本对接，以及其关联的应用 ID 和当前状态。

**提示：** 「显示我的活跃成本对接中存在的问题。」。

**预期的 AI 响应：** AI 会显示在过去 7 天内出现过问题的活跃成本对接，并按广告平台和已连接应用排序。

**提示：** 「根据我最近的归因数据，我应该连接哪些成本对接？」？

**预期的 AI 响应：** AI 会显示支持成本对接但尚未连接的广告平台，并按各应用最近的流量规模进行排序。

</Accordion>

<div id="ad-revenue-integrations" />

<Accordion title="广告收入对接">

使用 AppsFlyer MCP，您可以更清晰地了解并控制广告收入对接。您可以使用 MCP 确认哪些广告收入对接已启用，监控其健康状态，及早发现缺口，并让广告收入数据在您的应用和变现渠道之间持续稳定流动。

**提示：** 「我的 AppsFlyer 账户中有哪些活跃的广告收入对接？」？

**预期的 AI 响应：** AI 会列出您 AppsFlyer 账户中所有已启用的广告收入对接，包括已连接的应用和当前对接状态。

**提示：** 「显示我的活跃广告收入对接中存在的问题。」。

**预期的 AI 响应：** AI 会显示在过去 7 天内出现过问题的已启用广告收入对接，并按聚合渠道、对接类型和应用分组。

</Accordion>

<div id="user-management-and-role-control" />

<Accordion title="用户管理和角色控制">

从您的 AppsFlyer 账号中检索用户和角色信息。这有助于管理员维护清晰的用户数据库，并高效管理访问控制。

**提示：** 「列出最近 6 个月未登录 AppsFlyer 的非活跃用户。」。

**预期的 AI 响应：** AI 会返回最后登录时间早于 6 个月前或从未登录过的用户，包括 email 地址、角色以及最后登录时间戳。

**提示：** 「按权限层级列出所有用户，并标注所有管理员用户。」。

**预期的 AI 响应：** AI 会按角色类型整理用户，并突出显示管理员用户，包括其关联 App 和地理访问权限。

**提示：** 「有团队成员反映无法登录 AppsFlyer。您能检查该用户是否存在，以及其当前状态是什么吗？」

**预期的 AI 响应：** AI 会验证该用户是否存在，并返回该用户的当前角色、关联 App、最后登录日期以及可能的访问限制。

**提示：** 「哪些用户可以访问超过 5 个应用，他们的角色是什么？」？

**预期的 AI 响应：** AI 会返回拥有广泛 App 访问权限的用户、其角色以及他们可访问的完整 App 列表。

</Accordion>

<div id="other-information" />

## 其他信息

<div id="h_privacy-and-security" />

<Accordion title="安全与隐私">

AppsFlyer MCP 允许您选择的 AI 工具根据您现有的权限查询 AppsFlyer 数据。

<div id="data-processing" />

#### 数据处理

AppsFlyer MCP 充当安全代理。它会实时获取 AppsFlyer 数据，并返回回答查询所需的数据。 AppsFlyer MCP 不会长期归档或存储查询结果。

<div id="credentials" />

#### 登录信息

您的 AppsFlyer 登录信息允许 AppsFlyer MCP 代表您发起 API 调用。您的 AppsFlyer 登录信息不会与 AI 工具共享。

<div id="permissions" />

#### 授权

AppsFlyer MCP 使用您现有的 AppsFlyer 权限。用户只能访问其在 AppsFlyer 中已获准查看的应用和数据。

MCP 访问无需单独配置额外的权限层。

<div id="read-and-write-access" />

#### 读写访问权限

大多数 AppsFlyer MCP 工具仅支持读取和查询。例外的是 create\_onelink\_link，它会在您的账户中创建 OneLink 链接。创建链接前，AI 会向您显示链接详情并请求您确认。未经您确认，不会创建任何链接。

<div id="ai-provider-data-usage" />

#### AI 供应商的数据使用

AppsFlyer MCP 检索到的数据可能会与您选择的 AI 工具共享，以回答您的查询。仅会共享生成回复所需的数据。

AppsFlyer 不控制您所选 AI 工具是否会存储、处理或从这些数据中学习。在连接 AppsFlyer MCP 之前，请查看您的 AI 供应商的条款和数据使用政策。

<div id="certifications" />

#### 认证

AppsFlyer 已获得 ISO 27001、ISO 42001 和 SOC 2 认证。 ISO 42001 是人工智能管理体系的国际标准。

</Accordion>

<div id="tool-mapping" />

<Accordion title="工具映射">

默认情况下，所有工具均已启用。建议您保持启用状态，以确保功能完整，避免使用过程中出现问题。

每个工具都会映射到一个功能类别，例如表现分析、应用管理或 OneLink 管理。部分类别可能包含多个工具。

以下为有关工具及其类别映射的完整列表。

<table><thead><tr><th>类别</th><th>工具</th><th>描述</th></tr></thead><tbody><tr><td><a href="#%E8%A1%A8%E7%8E%B0%E5%88%86%E6%9E%90">表现分析</a></td><td>fetch_aggregated_data</td><td>检索带有自定义日期范围、分组、指标和筛选条件的汇总数据面板数据。</td></tr><tr><td><a href="#%E5%88%86%E6%9E%90%E7%B4%A0%E6%9D%90%E8%A1%A8%E7%8E%B0">分析素材表现</a></td><td>获取素材效果</td><td>获取跨广告平台、广告系列和应用汇总的素材级表现数据（花费、安装、CPI、ROAS、留存和收入群组），并按素材名称、类型、尺寸、时长、上线时长、片尾卡、应用内事件名称等维度细分。包含用于预览素材的资源链接。</td></tr><tr><td rowspan="2"><a href="#%E5%A2%9E%E9%87%8F%E5%AE%9E%E9%AA%8C">分析 UA 实验的增量效果</a></td><td>incrementality_list_experiments</td><td>列出增量分析实验，并按状态、应用、国家/地区、媒体渠道和日期范围筛选。</td></tr><tr><td>incrementality_get_experiment_results</td><td>获取特定实验的结果，包括提升值、增量转化、增量系数以及每次增量转化成本。</td></tr><tr><td rowspan="2"><a href="#apps-management">应用管理</a></td><td>get_apps</td><td>列出所有有权限的应用，并按已置顶和未置顶状态及转移请求分类。</td></tr><tr><td>get_app_settings</td><td>获取应用配置设置，包括归因窗口、隐私控制、互动管理和平台特定配置。</td></tr><tr><td rowspan="2"><a href="#h_01M6DQ8W2JQ9ECH5VEZPRT7221">渠道对接管理</a></td><td>归因_获取_应用_渠道_对接</td><td>列出应用的活跃渠道对接，包括渠道名称、渠道类型和平台。</td></tr><tr><td>归因_获取_应用_渠道_对接_配置</td><td>获取指定渠道对接的完整配置，包括归因设置、数据共享和应用内事件映射。</td></tr><tr><td><a href="#%E6%88%90%E6%9C%AC%E9%85%8D%E7%BD%AE%E5%AF%B9%E6%8E%A5">成本配置对接</a></td><td><p>get_active_cost_integrations</p><p>list_cost_supported_media_source</p></td><td>获取您账户中活跃成本对接状态和缺失成本对接的概览。</td></tr><tr><td><a href="#%E5%B9%BF%E5%91%8A%E6%94%B6%E5%85%A5%E5%AF%B9%E6%8E%A5">广告收入对接</a></td><td><p>list_adrevenue_supported_media_sources</p><p>get_active_adrevenue_integrations</p></td><td>检查哪些对接已启用，监控健康状态，检测配置缺口，并帮助保持广告收入数据一致。</td></tr><tr><td><a href="#analyze-skan-performance">SKAN 表现</a></td><td>skan_get_app_data</td><td>检索按广告平台、广告系列或事件分组、涵盖自定义日期范围的汇总 SKAN 表现数据。</td></tr><tr><td rowspan="5"><a href="#h_protect360-detection-analytics">Protect360 检测分析</a></td><td>get_p360_available_filters</td><td>获取该账户在 Protect360 工具中的有效日期范围、筛选值和分组选项。 AI 会先调用此工具，再调用其他 Protect360 工具，以获取有效日期范围和后续调用所需的准确筛选值。</td></tr><tr><td>get_p360_kpis</td><td>通过一次汇总查询，获取所选时段内的 Protect360 主要 KPI。这些指标包括按实时检测和归因后检测划分的作弊归因总数、已标记的归因、已标记的应用内事件、归因伪造总数、已屏蔽的应用内事件，以及设备完整性指标。</td></tr><tr><td>get_p360_breakdown</td><td>以表格形式获取 Protect360 作弊指标，并按您选择的维度分组：媒体渠道、代理、广告系列、地理位置、站点 ID、归因类型、作弊原因或应用。使用此工具按流量层级查看作弊数量和作弊率，或了解哪种作弊类型或原因对应的检测次数最多。</td></tr><tr><td>get_p360_over_time</td><td>获取按日排列的 Protect360 作弊指标时间序列，以查看所选时段内的作弊趋势。每日数据包括已屏蔽和已检测到的激活、已标记的归因、归因类型、自然激活与非自然激活、应用内事件作弊及归因伪造。</td></tr><tr><td>获取_p360_热门_作弊</td><td>获取排名前五的作弊来源：按激活作弊率或数量排名前五的媒体渠道，或按应用内事件作弊活动排名前五的来源。无需运行完整的细分查询，即可快速了解指定时段内哪些来源的作弊数量最多。</td></tr><tr><td rowspan="4"><a href="#onelink-management">OneLink 管理</a></td><td>get_onelink_templates</td><td>列出所有 OneLink 模板。</td></tr><tr><td>get_onelink_template_links</td><td>获取从特定模板生成的所有 OneLink 链接。</td></tr><tr><td>get_onelink_details</td><td>获取特定 OneLink 的配置详情。</td></tr><tr><td>discover_onelink</td><td>从短 URL 或长 URL 中发现链接的参数、功能和重定向行为。</td></tr><tr><td> </td><td>创建 OneLink 链接</td><td>在现有 OneLink 模板下创建新的短链接。创建链接前需要用户确认。</td></tr><tr><td> </td><td>list_smart_banners</td><td><p>列出账户中的智能横幅及其元数据，并支持按活跃状态和创建日期筛选。</p><p><strong>注意：</strong>list_smart_banners 每个账户最多返回 30 个横幅，先列出活跃横幅，再按最后修改时间排序。</p></td></tr><tr><td> </td><td>get_smart_banner_performance</td><td>获取指定横幅 ID 的智能横幅表现数据，颗粒度为汇总或每日。</td></tr><tr><td rowspan="3"><a href="#audiences-management">受众管理</a></td><td>list_active_audiences</td><td>列出所有每天计算的活跃受众。</td></tr><tr><td>list_audiences_connections</td><td>列出受众数据的广告渠道对接。</td></tr><tr><td>get_audience_connections</td><td>获取特定受众的渠道对接信息。</td></tr><tr><td><a href="#knowledge-base-and-developer-support">知识库和开发者支持</a></td><td>get_public_knowledge</td><td>搜索 AppsFlyer 知识库和 DevHub 文档。</td></tr><tr><td><a href="#%E5%8F%8D%E9%A6%88%E5%B7%A5%E5%85%B7">反馈工具</a></td><td>send_feedback</td><td>提交有关工具或系统的反馈。</td></tr><tr><td><a href="#user-management-and-role-control">用户管理和角色控制</a></td><td>get_users</td><td>列出 AppsFlyer 中的用户和角色。</td></tr></tbody></table>

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="特性与限制">

| 特性 | 描述 |
| --- | --- |
| 多账户使用 | AppsFlyer MCP 仅使用默认账户中的数据。如需切换账户或同时连接多个账户，请参见[使用多个账户或代理](#h_use-multiple-accounts-or-agencies)。 |
| OneLink 链接 | <ul><li>**OneLink 链接创建：**</li></ul><ul><li>每个账户每天最多可创建 10 条链接。</li><li>链接在现有 OneLink 模板下创建。</li></ul><ul><li>The get\_onelink\_template\_links 工具仅包含从 OneLink Management 页面创建的链接，不包含通过 API、SDK 或批量创建方式生成的链接。</li><li>Discover OneLink（discover\_onelink）不受此限制。它支持所有 AppsFlyer 链接类型，包括单平台（旧版）链接、品牌域名，以及通过 UI、API、SDK 或批量创建方式生成的链接。</li></ul> |
| 渠道对接 | <ul><li>此工具无法获取代理类型的渠道对接配置详情。</li><li>不支持代理用户和广告平台用户。</li><li>无法获取权限配置。</li></ul> |
| 频次限制 | <ul><li>分析：每分钟 20 个请求</li><li>受众：每分钟 350 个请求</li><li>SKAN：每次查询最多 10,000 行</li></ul> |
| 行数上限 | 素材表现查询每次请求最多返回 300 行。目前尚不支持分页。如果查询匹配的素材或广告系列超过 300 个，请按日期范围、媒体渠道或其他条件筛选，将结果控制在上限以内。 |
| 日期范围 | <ul><li>分析：3 年</li><li>SKAN：每次请求最长 90 天</li></ul> |
| 分组 | <ul><li>分析：每次请求最多 4 个分组</li><li>SKAN：与 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#metrics">SKAN 数据面板</Anchor>中提供的一致</li></ul> |
| 应用限制 | <ul><li>Analytics：每次请求最多 10 个应用</li><li>SKAN：每次请求仅限一个应用，仅支持 iOS</li></ul> |
| 支持的维度 | Analytics 支持 My Dashboards 中提供的所有维度。 |
| 汇总数据 | 支持汇总数据。其中包括按周和按月的粒度层级，以及自定义指标。 |
| 数据时效性 | SKAN 数据以 UTC 提供，最多延迟 3 天。 |
| 货币和时区 | SKAN 数据默认以 USD 提供。使用 `revenue_alt = true` 可支持其他货币。数据按 UTC 报告。 |
| 停用 MCP | <ul><li>MCP 默认启用，管理员可在 **账户与个人资料 > AI 功能** 中将其停用。</li><li>停用 MCP 后，用户将无法通过外部 AI 工具中的 MCP 访问 AppsFlyer 数据。</li><li>现有连接可能会持续到当前会话过期为止。</li><li>停用 MCP 不会影响常规 API 连接或 AppsFlyer 中的其他 AI 功能。</li><li>如果某个 MCP 令牌正在使用中，请先在 **安全中心 > AppsFlyer 令牌** 中将其删除。</li></ul> |

</Accordion>

<div id="troubleshoot-connection-issues" />

## 排查连接问题

如果 AppsFlyer MCP 连接无法正常工作，请按照您的身份验证方式执行相应步骤。

<div id="h_troubleshoot-browser-based-oauth-login" />

<Accordion title="基于浏览器的 OAuth 登录">

本节适用于通过浏览器登录进行连接的客户，例如 Gemini CLI、Copilot CLI、ChatGPT、Claude.ai 和 Claude Desktop。

1. **重新验证您的会话。** OAuth 会话大约每 7 天过期一次。重新运行连接流程，并再次完成浏览器登录。
2. <strong>完成身份验证流程。</strong>请确保浏览器登录已成功完成。出现提示后，点击 **允许** 或 **同意**，然后返回您的 MCP 客户端。
3. <strong>重启会话。</strong>重启您的 CLI、聊天或应用程序会话。然后重新连接到 MCP 服务器。
4. <strong>验证 MCP 服务器配置。</strong>请确认以下值：

| 字段 | 值 |
| --- | --- |
| 服务器类型 | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |

5. <strong>检查用户权限。</strong>请确保您的 AppsFlyer 用户对相关应用和所请求的数据具有访问权限。

</Accordion>

<div id="h_troubleshoot-bearer-token-authentication" />

<Accordion title="Bearer 令牌身份验证">

本节适用于 Claude Code、n8n、Make、自托管代理和其他自动化工具。

1. <strong>检查令牌是否已被撤销。</strong>令牌可以被手动撤销。在 **2026 年 3 月 10 日 19:00（UTC）** 之前创建的令牌可能不再有效。
2. <strong>创建新的 MCP 令牌。</strong>如需恢复访问权限：
   1. 登录 AppsFlyer。
   2. 前往 **账户菜单 > 安全中心 > 令牌管理**。
   3. 找到已撤销的令牌。
   4. 删除已撤销的令牌。
   5. 创建新的 MCP 令牌。
   6. 使用新令牌更新您的 MCP 客户端或自动化流程。
3. <strong>检查 Authorization 标头。</strong>请确保标头严格使用以下格式：

   ```http
   Authorization: Bearer <YOUR_MCP_TOKEN>
   ```
4. <strong>验证 MCP 服务器配置。</strong>请确认以下值：

| 字段 | 值 |
| --- | --- |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| 传输方式 | `HTTP` |
| 标头 | `Authorization: Bearer <YOUR_MCP_TOKEN>` |

5. <strong>验证服务器是否已注册。</strong>对于 Claude Code，请运行：

   ```bash
   claude mcp list
   ```
6. **如有需要，请重新添加 MCP 服务器。**

   ```bash
   claude mcp remove appsflyer
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
7. **检查令牌权限。** MCP 令牌会继承创建它的管理员的权限。请确保该令牌拥有对相关应用和所请求数据的访问权限。

</Accordion>

<div id="h_access-and-permission-issues" />

<Accordion title="访问权限和许可问题">

如果身份验证成功，但访问权限仍然失败：

* MCP 访问权限可能受您的 AppsFlyer 管理员限制。
* 如果您无权访问 Account & Profile 设置，MCP 访问权限可能已被屏蔽。
* 请联系您的 AppsFlyer 管理员启用访问权限。
* 请确保您的用户或令牌对相关应用和所请求的数据具有访问权限。

</Accordion>

<div id="h_general-connection-checks" />

<Accordion title="常规检查">

如果问题仍然存在：

* 请确保您的客户端支持 MCP。
* 请检查网络或防火墙限制是否屏蔽了 MCP 端点。
* 请确认 MCP URL 正确无误：

  ```text
  https://mcp.appsflyer.com/auth/mcp
  ```
* 请尝试在新的会话或环境中重新连接。

</Accordion>

<div data-zendesk-anchors="h_01K9CJ9WQ3JJSYWDMNJ5GP7N04=disclaimer what-is-appsflyer-mcp=%E4%BB%80%E4%B9%88%E6%98%AF-appsflyer-mcp h_01JY3G849QAT2GC714FR6CADH2=%E4%BB%80%E4%B9%88%E6%98%AF-appsflyer-mcp h_set-up-appsflyer-mcp=%E8%AE%BE%E7%BD%AE-appsflyer-mcp set-up-appsflyer-mcp=%E8%AE%BE%E7%BD%AE-appsflyer-mcp h_01KT8Y9JEJEZ26BRHK530JDB0D=%E5%A4%87%E6%B3%A8 h_authentication-methods=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81%E6%96%B9%E6%B3%95 authentication-methods=%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81%E6%96%B9%E6%B3%95 h_browser-based-oauth-login=%E5%9F%BA%E4%BA%8E%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84-oauth-%E7%99%BB%E5%BD%95 browser-based-oauth-login=%E5%9F%BA%E4%BA%8E%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84-oauth-%E7%99%BB%E5%BD%95 h_bearer-token-authentication=bearer-%E4%BB%A4%E7%89%8C%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81 bearer-token-authentication=bearer-%E4%BB%A4%E7%89%8C%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81 h_set-up-by-client=%E7%94%B1%E5%AE%A2%E6%88%B7%E8%AE%BE%E7%BD%AE set-up-by-client=%E7%94%B1%E5%AE%A2%E6%88%B7%E8%AE%BE%E7%BD%AE claude-ai-and-claude-desktop=h_claude-ai-and-claude-desktop h_01KT8Y9JEJQNXK3SZ7M0ETH5RN=%E5%A4%87%E6%B3%A8-1 h_set-up-claude-ai-and-desktop=%E8%AE%BE%E7%BD%AE-claude-chat-%E5%92%8C-cowork set-up-claude-ai-and-desktop=%E8%AE%BE%E7%BD%AE-claude-chat-%E5%92%8C-cowork h_test-claude-connection=%E6%B5%8B%E8%AF%95-claude-%E8%BF%9E%E6%8E%A5 test-claude-connection=%E6%B5%8B%E8%AF%95-claude-%E8%BF%9E%E6%8E%A5 h_01M09YV6XHR3DPYSHZA127XB50=%E5%A4%87%E6%B3%A8-5 claude-code=h_claude-code h_add-appsflyer-mcp-to-claude-code=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-claude-code add-appsflyer-mcp-to-claude-code=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-claude-code cursor-ide=h_cursor-ide vs-code=h_vs-code chatgpt=h_chatgpt custom-gpt-available-for-all-packages-including-free-enterprise=%E6%B7%BB%E5%8A%A0-appsflyer-%E8%87%AA%E5%AE%9A%E4%B9%89-gpt mcp-in-chatgpt-supported-for-chatgpt-users-on-all-paid-plans=%E5%9C%A8-chatgpt-%E4%B8%AD%E6%B7%BB%E5%8A%A0-appsflyer-mcp h_01KT8Y9JEJ806MVHJACM0VNM0K=%E5%A4%87%E6%B3%A8-3 gemini-cli=h_gemini-cli h_add-appsflyer-mcp-to-gemini-cli=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-gemini-cli add-appsflyer-mcp-to-gemini-cli=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-gemini-cli h_troubleshoot-gemini-cli-authentication=%E6%8E%92%E6%9F%A5-gemini-cli-%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81%E9%97%AE%E9%A2%98 troubleshoot-gemini-cli-authentication=%E6%8E%92%E6%9F%A5-gemini-cli-%E8%BA%AB%E4%BB%BD%E9%AA%8C%E8%AF%81%E9%97%AE%E9%A2%98 copilot-cli=h_copilot-cli h_add-appsflyer-mcp-to-copilot-cli=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-copilot-cli add-appsflyer-mcp-to-copilot-cli=%E5%B0%86-appsflyer-mcp-%E6%B7%BB%E5%8A%A0%E5%88%B0-copilot-cli third-party-and-self-hosted-platforms=h_third-party-and-self-hosted-platforms h_mcp-connection-details=mcp-%E8%BF%9E%E6%8E%A5%E8%AF%A6%E6%83%85 mcp-connection-details=mcp-%E8%BF%9E%E6%8E%A5%E8%AF%A6%E6%83%85 h_01KT8Y9JEKZRB56RZJXMMN4WV0=%E5%A4%87%E6%B3%A8-4 h_example-use-cases=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B example-use-cases=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E7%A4%BA%E4%BE%8B other-platforms=h_other-platforms use-multiple-accounts-or-agencies=h_use-multiple-accounts-or-agencies h_switch-between-accounts=%E5%88%87%E6%8D%A2%E8%B4%A6%E6%88%B7%E5%9F%BA%E4%BA%8E%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84-oauth switch-between-accounts=%E5%88%87%E6%8D%A2%E8%B4%A6%E6%88%B7%E5%9F%BA%E4%BA%8E%E6%B5%8F%E8%A7%88%E5%99%A8%E7%9A%84-oauth h_connect-multiple-accounts-simultaneously=%E5%90%8C%E6%97%B6%E8%BF%9E%E6%8E%A5%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7%E6%8C%81%E6%9C%89%E8%80%85%E4%BB%A4%E7%89%8C connect-multiple-accounts-simultaneously=%E5%90%8C%E6%97%B6%E8%BF%9E%E6%8E%A5%E5%A4%9A%E4%B8%AA%E8%B4%A6%E6%88%B7%E6%8C%81%E6%9C%89%E8%80%85%E4%BB%A4%E7%89%8C using-appsflyer-mcp=%E4%BD%BF%E7%94%A8-appsflyer-mcp h_01JY3G1ZEC5Q30KP49RAA7EHRS=%E4%BD%BF%E7%94%A8-appsflyer-mcp use-cases-and-prompts=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E4%B8%8E%E7%A4%BA%E4%BE%8B%E6%8F%90%E7%A4%BA h_01JY3WMZ41HHQ4G13DGV8DPJMW=%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%E4%B8%8E%E7%A4%BA%E4%BE%8B%E6%8F%90%E7%A4%BA h_01JZHT6BA2NX8GXNV8675XNVWT=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA h_01JY3WZE6G2WB6DCWV68G1T36D=analyze-performance h_01M09YV6XJ7AM6S502BT2A594T=%E5%A4%87%E6%B3%A8-5 analyze-creative-performance=h_analyze-creative-performance analyze-incrementality-experiments=h_analyze-incrementality-experiments h_01K7P0A6V86FZ3YQTQ4N5JZ4ZX=analyze-skan-performance protect360-detection-analytics=h_protect360-detection-analytics h_protect360-fraud-composition=%E4%BD%9C%E5%BC%8A%E7%B1%BB%E5%9E%8B%E6%9E%84%E6%88%90 protect360-fraud-composition=%E4%BD%9C%E5%BC%8A%E7%B1%BB%E5%9E%8B%E6%9E%84%E6%88%90 h_protect360-concentration-by-source=%E6%8C%89%E6%9D%A5%E6%BA%90%E5%88%92%E5%88%86%E7%9A%84%E9%9B%86%E4%B8%AD%E6%83%85%E5%86%B5 protect360-concentration-by-source=%E6%8C%89%E6%9D%A5%E6%BA%90%E5%88%92%E5%88%86%E7%9A%84%E9%9B%86%E4%B8%AD%E6%83%85%E5%86%B5 h_protect360-biggest-movers=%E5%8F%98%E5%8C%96%E5%B9%85%E5%BA%A6%E6%9C%80%E5%A4%A7%E7%9A%84%E9%A1%B9%E7%9B%AE protect360-biggest-movers=%E5%8F%98%E5%8C%96%E5%B9%85%E5%BA%A6%E6%9C%80%E5%A4%A7%E7%9A%84%E9%A1%B9%E7%9B%AE h_protect360-validation-rules-outcomes=%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99%E7%BB%93%E6%9E%9C protect360-validation-rules-outcomes=%E9%AA%8C%E8%AF%81%E8%A7%84%E5%88%99%E7%BB%93%E6%9E%9C h_protect360-tagged-detections=%E6%A0%87%E8%AE%B0%E6%A3%80%E6%B5%8B protect360-tagged-detections=%E6%A0%87%E8%AE%B0%E6%A3%80%E6%B5%8B h_protect360-attribution-spoofing=%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 protect360-attribution-spoofing=%E5%BD%92%E5%9B%A0%E4%BC%AA%E9%80%A0 h_01JY3VJEQMRDFAFTKZMPZ90RHP=onelink-management h_01JY3VJEQMXD32NSEE0E0FWG60=knowledge-base-and-developer-support h_01K01CE5NQ56HRT967F78ETKMS=apps-management automate-partner-integration-checks=h_automate-partner-integration-checks check-portfolio-integration-hygiene=h_check-portfolio-integration-hygiene check-configuration-consistency-across-apps=h_check-configuration-consistency-across-apps watch-for-new-integrations=h_watch-for-new-integrations verify-a-partner-before-launch=h_verify-a-partner-before-launch audit-forgotten-configurations=h_audit-forgotten-configurations break-down-integrations-by-partner-type=h_break-down-integrations-by-partner-type h_01K01CE5NQBW6AADMHEPBQQN7S=audiences-management h_01JY3VJEQNYKZ3Z724XM9JRWZF=feedback-tool h_01K9SHEQBWKK6AC0GD0YQVVJJ9=cost-configuration-integration h_01KGM1A7V6NB16A1Q07V5FQG2M=ad-revenue-integrations h_01K338G5KA09TESMNC6Z88RJCP=user-management-and-role-control other-information=%E5%85%B6%E4%BB%96%E4%BF%A1%E6%81%AF h_01JZHTJ1FQMXX9GSAN31E8HAYF=%E5%85%B6%E4%BB%96%E4%BF%A1%E6%81%AF privacy-and-security=h_privacy-and-security h_data-processing=%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86 data-processing=%E6%95%B0%E6%8D%AE%E5%A4%84%E7%90%86 h_credentials=%E7%99%BB%E5%BD%95%E4%BF%A1%E6%81%AF credentials=%E7%99%BB%E5%BD%95%E4%BF%A1%E6%81%AF h_permissions=%E6%8E%88%E6%9D%83 permissions=%E6%8E%88%E6%9D%83 h_read-only-access=%E8%AF%BB%E5%86%99%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 read-only-access=%E8%AF%BB%E5%86%99%E8%AE%BF%E9%97%AE%E6%9D%83%E9%99%90 h_ai-provider-data-usage=ai-%E4%BE%9B%E5%BA%94%E5%95%86%E7%9A%84%E6%95%B0%E6%8D%AE%E4%BD%BF%E7%94%A8 ai-provider-data-usage=ai-%E4%BE%9B%E5%BA%94%E5%95%86%E7%9A%84%E6%95%B0%E6%8D%AE%E4%BD%BF%E7%94%A8 h_certifications=%E8%AE%A4%E8%AF%81 certifications=%E8%AE%A4%E8%AF%81 h_01K044H4H18ED75GYQWMPDRA4R=tool-mapping h_01K01DT8656BQM1GW0HDHXGCY2=traits-and-limitations h_troubleshoot-connection-issues=%E6%8E%92%E6%9F%A5%E8%BF%9E%E6%8E%A5%E9%97%AE%E9%A2%98 troubleshoot-connection-issues=%E6%8E%92%E6%9F%A5%E8%BF%9E%E6%8E%A5%E9%97%AE%E9%A2%98 troubleshoot-browser-based-oauth-login=h_troubleshoot-browser-based-oauth-login troubleshoot-bearer-token-authentication=h_troubleshoot-bearer-token-authentication access-and-permission-issues=h_access-and-permission-issues general-connection-checks=h_general-connection-checks" />
