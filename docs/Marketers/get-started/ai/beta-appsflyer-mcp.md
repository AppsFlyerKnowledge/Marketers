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
  edited_at: '2026-11-25T08:46:59Z'
  id: 36349070304785
  locale: en-us
  section: AI
  section_id: 36348470056081
  url: https://support.appsflyer.com/hc/en-us/articles/36349070304785--Beta-AppsFlyer-MCP
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** AppsFlyer MCP connects your AppsFlyer data to large language models (LLMs), such as Claude, ChatGPT, Gemini CLI, Copilot CLI, and VS Code. Ask questions, get performance insights, and retrieve AppsFlyer information directly in your AI chat or development environment.

<Embed title="[Beta] AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/jAw7oocIx6o?si=-s107vTaTTwO076n" providerUrl="https://www.youtube.com" />

<div id="disclaimer" />

<Accordion title="Disclaimer">

**The AppsFlyer MCP Server is a service currently in beta phase, provided by AppsFlyer for evaluation purposes.**

By using it to connect third-party AI tools, you agree that AppsFlyer has no responsibility or liability for such tools, their outputs, results, performance, operation, legality, or reliability. AppsFlyer does not control, endorse, or verify these tools or their results and expressly disclaims all warranties, express or implied, relating thereto. AppsFlyer is not responsible for data storage, retention, processing, or use by such tools. You are solely responsible for ensuring compliance with applicable laws and your own internal policies. You represent that you have all necessary rights and consents to connect these tools to the MCP Server and provide them access to your data. The service is provided "as-is" for supported use cases only. Use outside this scope is at your sole risk. Use is subject to the terms of the <Anchor target="_blank" href="https://www.appsflyer.com/legal/msa/">Master Services Agreement</Anchor>, or if a definitive agreement has been signed, then the terms of such agreement.

</Accordion>

<div id="what-is-appsflyer-mcp" />

## What is AppsFlyer MCP?

AppsFlyer MCP lets you securely connect LLMs to the AppsFlyer platform so you can interact with your marketing data through simple conversation. AppsFlyer MCP helps you make smarter, faster decisions based on real-time data.

With MCP, you can:

* Get instant campaign performance, trends, and KPI information.
* Compare metrics like ROAS, installs, and LTV.
* Create OneLink links, and audit and troubleshoot OneLink templates and links.
* Audit and troubleshoot Audiences connections.
* Retrieve setup guidance or product documentation.

<div id="set-up-appsflyer-mcp" />

## Set up AppsFlyer MCP

AppsFlyer MCP can connect to chat assistants, CLIs, IDEs, automation platforms, and self-hosted agents. Setup depends on the client you use and the authentication method it supports.

<div id="note" />

> 📘 **Note**
>
> Some platforms might require admin approval to connect MCP servers. If you don't see the setup options described below, contact your IT or workspace admin.

<div id="authentication-methods" />

## Authentication methods

AppsFlyer MCP supports two authentication methods. Use the method that matches how you plan to connect to AppsFlyer MCP.

| Authentication method | Used by | Best for | Access duration |
| --- | --- | --- | --- |
| Browser-based OAuth login | Gemini CLI, Copilot CLI, ChatGPT, Claude.ai, and Claude Desktop | Ad hoc questions, exploratory analysis, and one-off reports | Valid for 7 days from connection. Re-authentication is required at the end of the session |
| Bearer token authentication | Claude Code, automation platforms, self-hosted agents, and integrations | Automations, scheduled tasks, background agents, and non-interactive workflows | Valid until manually revoked |

<div id="browser-based-oauth-login" />

### Browser-based OAuth login

Browser-based OAuth login lets you connect interactively through your browser. When you connect, the MCP client opens a browser window and asks you to log in to AppsFlyer. After you approve access, the client connects to your AppsFlyer account.

Use this method for interactive sessions, exploratory analysis, and one-off reports.

<div id="bearer-token-authentication" />

### Bearer token authentication

Bearer token authentication lets non-interactive tools connect to AppsFlyer MCP by using an AppsFlyer MCP token. The token is passed in the request header:

```http
Authorization: Bearer <YOUR_MCP_TOKEN>
```

Use this method for automations, scheduled tasks, background agents, and integrations that can't use a browser login.

To create a token, go to **Account menu > Security Center > AppsFlyer Tokens** and create an MCP token.

<Callout icon="far fa-circle-info" theme="info">

### Note

MCP tokens support read-only access. Tools that make changes in your AppsFlyer account, such as `onelink_create_link`, aren't available when you connect with an MCP token. To use write tools, connect with browser-based OAuth login instead.

</Callout>

<div id="set-up-by-client" />

## Set up by client

<div id="h_claude-ai-and-claude-desktop" />

<Accordion title="Claude Chat and Cowork">

Use Claude chat and Claude Cowork with browser-based OAuth login. These instructions apply to Claude on web, desktop, and Cowork.

<div id="note-1" />

> 📘 **Note**
>
> For Team and Enterprise plan users, an organization Owner must first turn on the AppsFlyer connector in **Organization settings**. After that, each person connects their own AppsFlyer account.

<div id="set-up-claude-chat-and-cowork" />

#### Set up Claude chat and Cowork

The AppsFlyer connector is available in the verified Claude connectors directory, so you don't need to enter a server URL.

**To connect AppsFlyer MCP to Claude:**

1. Open <Anchor target="_blank" href="https://claude.ai/">claude.ai</Anchor> or the Claude desktop app.
2. Go to **Settings > Connectors** and click **Browse** to open the directory.
3. Search for "AppsFlyer", and then click **+** on the verified AppsFlyer connector. Alternatively, go directly to the <Anchor target="_blank" href="https://claude.ai/directory/appsflyer-mcp">AppsFlyer connector page</Anchor>.
4. Log in to AppsFlyer and approve access when the AppsFlyer OAuth screen appears.

You can now ask Claude questions about your AppsFlyer data.

For background on how Claude connectors work, see the <Anchor target="_blank" href="https://support.claude.com/en/articles/11724452-use-the-connectors-directory-to-extend-claude-s-capabilities">Claude connectors directory guide</Anchor>.

<div id="test-the-claude-connection" />

#### Test the Claude connection

1. In any chat window, click the settings button.   
   <Image align="center" alt="" src="https://files.readme.io/5f27783a0743f9005c5df4f580455777aa3ef612feb220d1058664ee63431cf3-46334217789073.png" width="25%" />
2. If AppsFlyer MCP was set up correctly, the AppsFlyer tools appear in the menu.

<div id="note-2" />

> 📘 **Note**
>
> By default, AppsFlyer MCP returns analytics data in UTC and USD. To get data in your app's time zone and currency, include both in your prompt. They must match the app's settings.
**Prompt:** "Show me last week's installs and cost for Mypets.android.com in Asia/Dubai and AUD."
**Expected AI response:** The AI returns the data in the requested time zone and currency. Every response includes a metadata block, such as "timezone": "Asia/Dubai" and "currency": "AUD", so you can confirm what was applied.

> 📘 **Note**
>
> **Get started faster with Cowork: save as a Skill.** If your team works in Claude Cowork, use the <Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">Claude Cowork starter kit for marketers</Anchor> to get set up faster. The starter kit includes an activation plan, ready-to-use templates, and copy-paste prompts for working with your AppsFlyer data through AI from day one, so you don't have to build your first workflows, reports, or briefs from scratch.

</Accordion>

<div id="h_claude-code" />

<Accordion title="Claude Code">

Use Claude Code with bearer token authentication for automation, scheduling, and non-interactive workflows.

<div id="add-appsflyer-mcp-to-claude-code" />

#### Add AppsFlyer MCP to Claude Code

1. In AppsFlyer, go to **Account menu > Security Center > AppsFlyer Tokens**.
2. Create an MCP token.
3. In Terminal, add the AppsFlyer MCP server:

   ```bash
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
4. Start Claude Code:

   ```bash
   claude .
   ```
5. Verify that the MCP server was added:

   ```bash
   claude mcp list
   ```
6. Confirm that `appsflyer` appears in the list of configured MCP servers.
7. Ask an AppsFlyer question. For example:

   ```text
   What apps are in my AppsFlyer account?
   ```

   ```text
   What were my top media sources in the US last week for "Mypets.android.com"?
   ```

   ```text
   Create a summary of the performance of "Mypets.android.com" in the last day, segmented by campaign.
   ```

</Accordion>

<div id="h_cursor-ide" />

<Accordion title="Cursor IDE">

Use Cursor IDE to connect AppsFlyer MCP from your local development environment.

1. Create or open a configuration file, depending on the scope:
   * **Global configuration:** `~/.cursor/mcp.json`
   * **Project-specific configuration:** `.cursor/mcp.json`
2. Add the following entry under the `mcpServers` field in your JSON file:

   ```json
   {
     "mcpServers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
3. Restart Cursor IDE to apply the new configuration.
4. Authenticate when prompted to access AppsFlyer MCP services.

</Accordion>

<div id="h_vs-code" />

<Accordion title="VS Code">

1. Press `Cmd+Shift+P` or `Ctrl+Shift+P` to open the Command Palette.
2. Select **Configure MCP Servers**.
3. In `.vscode/mcp.json`, add the AppsFlyer MCP server configuration:

   ```json
   {
     "servers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
4. Save the file and restart Copilot Chat.

</Accordion>

<div id="h_chatgpt" />

<Accordion title="ChatGPT">

There are two ways to use ChatGPT with AppsFlyer MCP.

* [Custom GPT](#add-the-appsflyer-custom-gpt): Best for simple access to an AppsFlyer assistant.
* [MCP in ChatGPT](#add-appsflyer-mcp-in-chatgpt): Best for users who want to bring AppsFlyer data into ChatGPT conversations.

<div id="add-the-appsflyer-custom-gpt" />

#### Add the AppsFlyer custom GPT

1. Click <Anchor target="_blank" href="https://chatgpt.com/g/g-68b6a92eb8e0819194cbb81e1e635c0d-appsflyer">AppsFlyer custom GPT</Anchor>.
2. Save the GPT to your sidebar for easy access.
3. Open the custom GPT.
4. Ask a question. For example:

   ```text
   Show me my Meta campaign performance from last week.
   ```

<div id="add-appsflyer-mcp-in-chatgpt" />

#### Add AppsFlyer MCP in ChatGPT

<div id="note-3" />

> 📘 **Note**
>
> Admin setup might be required to add and publish a connector to your organization.

1. Add a connector and publish it to your organization.
2. Enter the following connector details:
   * **Name:** AppsFlyer MCP
   * **URL:** `https://mcp.appsflyer.com/auth/mcp`
   * **Authentication:** OAuth
3. To connect for the first time, go to **Settings > Apps & Sources > AppsFlyer MCP**.
4. Connect to AppsFlyer MCP.
5. Follow the steps to connect and log in with your AppsFlyer credentials.

After setup, open a chat, select **Sources** or **Connectors**, and turn on the AppsFlyer connection.

For security, AppsFlyer MCP disconnects approximately every 10 hours. To reconnect, repeat the connection flow.

</Accordion>

<div id="h_gemini-cli" />

<Accordion title="Google platforms">

Use Gemini CLI with browser-based OAuth login.

<div id="add-appsflyer-mcp-to-gemini-cli" />

#### Add AppsFlyer MCP to Gemini CLI

1. In Terminal, add the AppsFlyer MCP server:

   ```bash
   gemini mcp add appsflyer https://mcp.appsflyer.com/auth/mcp -t http
   ```
2. Start Gemini CLI:

   ```bash
   gemini
   ```
3. In the Gemini CLI prompt, enter:

   ```text
   auth
   ```
4. Complete the authentication flow in your browser, and then return to Terminal.
5. Ask an AppsFlyer question. For example:

   ```text
   What apps are in my AppsFlyer account?
   ```

<div id="troubleshoot-gemini-cli-authentication" />

#### Troubleshoot Gemini CLI authentication

If authentication fails, start Gemini CLI in debug mode:

```bash
GEMINI_LOG_LEVEL=debug gemini
```

Then enter `auth` again in the Gemini CLI prompt.

Other supported Google platforms:

| Google platform | Redirect URI | Reference |
| --- | --- | --- |
| Gemini Enterprise | `https://vertexaisearch.cloud.google.com/oauth-redirect` | <Anchor target="_blank" href="https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server">Gemini Enterprise: Set up a custom MCP server</Anchor> |
| Gemini app (public listing) | `https://oauth-redirect.googleusercontent.com/r/*`<br />`https://oauth-redirect.googleusercontent.com/a/*` | <Anchor target="_blank" href="https://developers.google.com/connected-apps/mcp/oauth">Google Connected apps: OAuth 2.1 implementation guide</Anchor> |
| Google Antigravity (IDE / App / CLI) | `https://antigravity.google/oauth-callback` | <Anchor target="_blank" href="https://antigravity.google/docs/mcp">Antigravity: Model Context Protocol (MCP)</Anchor> |

</Accordion>

<div id="h_copilot-cli" />

<Accordion title="Copilot CLI">

Use Copilot CLI with browser-based OAuth login.

<div id="add-appsflyer-mcp-to-copilot-cli" />

#### Add AppsFlyer MCP to Copilot CLI

1. Open Terminal.
2. Start Copilot CLI:

   ```bash
   copilot
   ```
3. If you're not logged in, enter the following command in the Copilot CLI prompt:

   ```text
   /login
   ```
4. Complete the browser login.
5. In the Copilot CLI prompt, enter:

   ```text
   /mcp add
   ```
6. Enter the following MCP server details:

| Field | Value |
| --- | --- |
| Server Name | `appsflyer` |
| Server Type | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| Tools | `*` |

7. Press **Ctrl+S** to save the configuration.
8. When prompted, complete the AppsFlyer authentication flow in your browser.
9. Return to Terminal.
10. Ask an AppsFlyer question. For example:

    ```text
    What apps are in my AppsFlyer account?
    ```

</Accordion>

<div id="h_third-party-and-self-hosted-platforms" />

<Accordion title="Third-party and self-hosted platforms">

Use an MCP token to authenticate third-party or self-hosted systems with AppsFlyer MCP. This supports automation and AI integrations with platforms like n8n, Make, or your own LLM-powered agents.

The MCP token is an account-level bearer token that inherits the permissions of the admin who created it. You can access and manage it from <Anchor target="_blank" href="/marketers/docs/managing-appsflyer-tokens">Security Center > AppsFlyer Tokens</Anchor>.

<div id="mcp-connection-details" />

#### MCP connection details

To connect your automation or agent platform to AppsFlyer MCP, use the following configuration:

* **Auth Type:** Bearer Token
* **Base URL / Endpoint:** `https://mcp.appsflyer.com/auth/mcp`
* **Bearer Token:** Your MCP token

<div id="note-4" />

> 📘 **Note**
>
> Never share or publish your token publicly. Treat it as a private credential. Your MCP token grants direct access to your MCP environment.

<div id="example-use-cases" />

#### Example use cases

| Category | Example |
| --- | --- |
| Custom agents | Build an AI agent that uses MCP to fetch data, analyze it, and send recommendations. |
| LLM integrations | Let a self-hosted LLM query campaign performance metrics through MCP. |

</Accordion>

<div id="h_other-platforms" />

<Accordion title="Other platforms">

AppsFlyer MCP also supports connections to the following platforms:

| Platform | Redirect URI | Reference |
| --- | --- | --- |
| Microsoft 365 Copilot | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` | <Anchor target="_blank" href="https://github.com/MicrosoftDocs/m365copilot-docs/blob/main/docs/plugin-mcp-apps.md">Microsoft 365 Copilot: Plugins & MCP apps</Anchor> |
| Microsoft Azure AI Foundry | `https://cas.services.azure-ai.net/app/oauth/redirect` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/mcp-authentication">Azure AI Foundry: MCP authentication</Anchor> |
| Microsoft Copilot Studio / Power Platform (custom connector) | `https://global.consent.azure-apim.net/redirect/{connector-slug}` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio">Use an enterprise MCP server in Copilot Studio</Anchor> |
| Amazon Quick (formerly QuickSight) | `https://{region}.quicksight.aws.amazon.com/sn/oauthcallback` | <Anchor target="_blank" href="https://docs.aws.amazon.com/quick/latest/userguide/mcp-integration.html">MCP integration – Amazon Quick</Anchor> |
| Snowflake | `https://identity.snowflake.com/oauth2/callback` | <Anchor target="_blank" href="https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp-connectors">Snowflake: MCP connectors</Anchor> |
| Mintive | `https://app.mintmcp.com/oauth/callback`<br />`https://eu.mintmcp.com/oauth/callback` | <Anchor target="_blank" href="https://www.mintive.com/servers/appsflyer">Mintive: AppsFlyer connection</Anchor> |
| Cloudflare One | `https://dash.cloudflare.com/<account-tag>/one/access-controls/ai-controls/mcp-server/oauth-callback/<server-id>`<br />`https://oauth-callbacks.cloudflareaccess.com/cdn-cgi/access/outbound-oauth-callback` | <Anchor target="_blank" href="https://developers.cloudflare.com/cloudflare-one/access-controls/ai-controls/mcp-portals/">Cloudflare One: MCP server portals</Anchor> |
| Grok | `https://grok.com/connectors-oauth-exchange-code/` | <Anchor target="_blank" href="https://docs.x.ai/grok/connectors">Grok: Custom MCP connectors</Anchor> |
| Perplexity | `https://www.perplexity.ai/rest/connections/oauth_callback`<br />`https://enterprise.perplexity.ai/rest/connections/oauth_callback`<br />`https://www.perplexity.com/rest/connections/oauth_callback` | <Anchor target="_blank" href="https://www.perplexity.ai/help-center/en/articles/13915507-adding-custom-remote-connectors">Perplexity: Adding custom remote connectors</Anchor> |
| Cursor Desktop App | `cursor://anysphere.cursor-mcp/oauth/.../callback`<br />`cursor://anysphere.cursor-retrieval/oauth/.../callback` | <Anchor target="_blank" href="https://cursor.com/docs/mcp">Cursor: Model Context Protocol (MCP)</Anchor> |

We're continuously expanding this list as we validate and document more platforms. If the platform you're using isn't listed here, contact your CSM or send an email to [hello@appsflyer.com](mailto:hello@appsflyer.com) and we'll help you get connected.

</Accordion>

<div id="h_use-multiple-accounts-or-agencies" />

<Accordion title="Use multiple accounts or agencies">

AppsFlyer MCP connects to one AppsFlyer account at a time.

<div id="switch-between-accounts-browser-based-oauth" />

#### Switch between accounts (browser-based OAuth)

If you manage multiple AppsFlyer accounts under the same email, you can switch which account MCP connects to:

1. In AppsFlyer, set the account you want to connect to as your primary account.
2. Log in again in your MCP client.

You can't view or query multiple accounts side-by-side in a single connection.

<div id="connect-multiple-accounts-simultaneously-bearer-token" />

#### Connect multiple accounts simultaneously (bearer token)

To connect to several accounts at the same time, for example for agency use, use a multi-agent flow instead of browser-based OAuth:

1. For each account, create an MCP token in **Account menu > Security Center > AppsFlyer Tokens**.
2. In your agent platform, connect each account separately using its own bearer token.

See an example of this flow in <Anchor target="_blank" href="https://www.youtube.com/watch?v=o5oK-yWuE5E">this video</Anchor>.

</Accordion>

<div id="use-appsflyer-mcp" />

## Use AppsFlyer MCP

<div id="use-cases-and-prompts" />

### Use cases and prompts

AppsFlyer MCP gives you a set of tools and resources designed to help you retrieve marketing analytics, performance insights, and configuration information.

<div id="important" />

> 🚧 **Important!**
>
> Answers generated through AppsFlyer MCP are only reliable when used for the supported use cases listed below. Responses outside of these use cases have not been validated by AppsFlyer and might be inaccurate or misleading. We can't guarantee the precision or correctness of AI-generated answers that fall outside the intended scope of the AppsFlyer MCP integration.

Some example use cases and prompts are:

<div id="analyze-performance" />

<Accordion title="Analyze performance">

Explore aggregated marketing performance data in real time. You can identify top- and low-performing campaigns, run comparisons, spot trends, and uncover insights to help guide decision-making.

**Prompt:** "What were my top media sources in the US last week for Mypets.android.com?"

**Expected AI response:** The AI retrieves top-performing media sources, including installs, revenue, and ROAS.

**Prompt:** "What is the best campaign in terms of ROAS where total installs are at least 5000?"

**Expected AI response:** The AI identifies and ranks campaigns meeting the criteria with performance insights.

**Prompt:** "How many installs did we have yesterday in China for Mypets.android.com app?"

**Expected AI response:** The AI fetches the number of installs in China for that day and app.

**Prompt:** "Create a summary of the performance of Mypets.android.com in the last day, segmented by campaign."

**Expected AI response:** The AI returns a campaign-segmented performance report for that app.

**Prompt:** "Compare D1 retention last week vs. the week before, grouped by media source."

**Expected AI response:** The AI performs a week-over-week comparison of D1 retention rates, grouped by media source.

<div id="note-5" />

> 📘 **Note**
>
> **Get started faster with Cowork: save as a Skill.** If your team works in Claude Cowork, use the <Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">Claude Cowork starter kit for marketers</Anchor> to get set up faster. The starter kit includes an activation plan, ready-to-use templates, and copy-paste prompts for working with your AppsFlyer data through AI from day one, so you don't have to build your first workflows, reports, or briefs from scratch.

</Accordion>

<div id="h_analyze-web-performance" />

<Accordion title="Analyze web performance">

Analyze website performance using the same aggregated web data that powers your AppsFlyer dashboards. Compare campaigns, investigate changes, and create custom dashboards in your connected AI tool. Explore first visits, revisits, acquisitions, cost, revenue, ROAS, and website event counts by media source, campaign, or country. This use case is available to customers who use AppsFlyer Web Performance Measurement and have access to AppsFlyer MCP.

**Prompt:** "Build a web performance dashboard for `<your_website>`, showing key metrics and trends by media source and campaign."

**Expected AI response:** The AI creates a dashboard with performance metrics, trends, and breakdowns by media source and campaign. Dashboard creation depends on your AI tool's capabilities.

**Prompt:** "Which campaigns for `<your_website>` are worth scaling based on ROAS, spend, and acquisitions?"

**Expected AI response:** The AI compares campaigns and highlights candidates for additional investment, with supporting metrics.

**Prompt:** "How did acquisitions and revenue for `<your_website>` change this week compared with last week? Which media sources and campaigns contributed most?"

**Expected AI response:** The AI summarizes the changes in acquisitions and revenue. It also identifies the media sources and campaigns that contributed most.

</Accordion>

<div id="h_analyze-creative-performance" />

<Accordion title="Analyze creative performance">

<Embed title="[Beta] AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

Explore creative-level performance data (spend, installs, CPI, ROAS, retention, and revenue cohorts) across networks, campaigns, and apps. Break it down by creative name, type, size, duration, age, end card, in-app event (for example, level achieved, first deposit, or purchase), and more. Use this information to identify your best- and worst-performing creatives, catch creative fatigue early, and pull up asset previews alongside the numbers.

**Prompt:** "What were my top-performing creatives by ROAS last month for Mypets.android.com?"

**Expected AI response:** The AI retrieves the top creatives ranked by ROAS, including spend, installs, and ROAS for each.

**Prompt:** "Which creative type (video, image, HTML, or text) had the best CPI in the US this quarter?"

**Expected AI response:** The AI breaks down performance by creative type and returns CPI for each, highlighting the top performer.

**Prompt:** "Show me creatives from Meta that have been running for over 2 weeks and are showing declining ROAS (possible fatigue)."

**Expected AI response:** The AI returns a day-by-day ROAS trend per creative and flags creatives with a sustained downward trend.

**Prompt:** "Pull up my top 5 creatives by day-7 revenue cohort for Mypets.android.com, with previews."

**Expected AI response:** The AI returns the top 5 creatives ranked by day-7 revenue, including asset links so you can see each creative alongside its numbers.

**Prompt:** "Which end card is driving the best retention for my video creatives, and how does that vary by creative age?"

**Expected AI response:** The AI breaks down retention by end card type and creative age, highlighting which combinations perform best.

**Prompt:** "Which campaign had the highest install cost last month, and what were the top 3 creatives driving it?"

**Expected AI response:** The AI identifies the highest-cost campaign and ranks its creatives by spend or installs.

**Prompt:** "Which creatives drove the most first deposits last month, and what was the cost per first deposit for each?"

**Expected AI response:** The AI breaks down first-deposit events by creative and returns volume and cost per event, alongside spend and installs.

**Prompt:** "Show me ROAS and level-up events by creative type for the last 30 days on Meta."

**Expected AI response:** The AI returns ROAS and level-up event counts per creative type, highlighting the best-performing type.

</Accordion>

<div id="h_analyze-incrementality-experiments" />

<Accordion title="Analyze Incrementality for UA experiments">

Retrieve your Incrementality for UA experiments and their results, including lift, incremental conversions, incrementality factor, and cost per incremental conversion. Use this information to see which campaigns drove real, incremental growth and where to shift budget.

**Prompt:** "Which incrementality experiments ran for Mypets.android.com in the US last quarter?"

**Expected AI response:** The AI returns the experiments matching that app, country, and date range, including each experiment's status, media source, measured event, and test period.

**Prompt:** "Summarize the results of Incrementality experiment 12345"

**Expected AI response:** The AI returns the experiment's lift, incremental conversions, incrementality factor compared to classic attribution, and cost per incremental conversion, with the credible interval at the experiment's confidence level.

**Prompt:** "Compare cost per incremental action and Incremental ROAS across all my Incrementality experiments in the past 6 months."

**Expected AI response:** The AI compares the efficiency of your completed experiments from the last 6 months side by side, highlighting which campaigns delivered the most incremental value per dollar of ad spend.

</Accordion>

<div id="analyze-skan-performance" />

<Accordion title="Analyze SKAN performance">

Gain insights into iOS campaign performance using Apple's SKAdNetwork framework. Identify top-performing campaigns and analyze KPI trends to support decision-making.

**Prompt:** "What was the ROI by network for the last month?"

**Expected AI response:** The AI retrieves ROI results for the selected period and highlights the top networks.

**Prompt:** "Which campaigns have the lowest CPI?"

**Expected AI response:** The AI identifies campaigns with the lowest CPI, ranking the top performers.

**Prompt:** "What were the weekly conversion rates for the event af\_subscribed in the last month?"

**Expected AI response:** The AI provides a week-by-week breakdown of conversion rates for the event and indicates the overall trend.

**Prompt:** "Which networks have the highest null rates, and which campaigns under them show the highest null rates?"

**Expected AI response:** The AI identifies networks with the highest null rates and outlines the campaigns contributing most to those rates.

</Accordion>

<div id="h_protect360-detection-analytics" />

<Accordion title="Protect360 detection analytics">

Monitor fraud detection data across your Protect360 account in real time. Surface fraud trends, identify which sources drive fraud volume or fraud rate, and investigate tagged detections without opening the dashboard.

**Prompt:** "Did fraud go up or down this week?"

**Expected AI response:** The AI returns total fraudulent attributions for the last seven days vs. the prior seven days, with the absolute and percentage change and a one-line summary of the direction.

**Prompt:** "What's my fraud rate as a percentage of total attributions right now?"

**Expected AI response:** The AI returns fraudulent attributions as a share of total attributions for the current period, split by real-time and post-attribution detection.

**Prompt:** "How many fraudulent attributions did we catch this week, real-time vs. post-attribution?"

**Expected AI response:** The AI returns the real-time blocked count and the post-attribution fraud count separately for the last seven full days.

<div id="fraud-composition" />

#### Fraud composition

Understand which type of fraud is showing up and which detection reason is growing, before you drill into sources.

**Prompt:** "What's the breakdown of fake vs. hijacked attributions this period?"

**Expected AI response:** The AI returns fake and hijacked attribution counts and their share of total fraud, split by real-time and post-attribution detection.

**Prompt:** "Which fraud reason is growing fastest: bots, behavioral anomalies, CTIT anomalies, install hijacking, site ID denylist, or click flooding?"

**Expected AI response:** The AI ranks fraud reasons by week-over-week growth and returns the absolute and percentage change for each reason.

<div id="concentration-by-source" />

#### Concentration by source

Find where fraud is concentrated once you know it's moving.

**Prompt:** "Which media source has the most fraud volume this week?"

**Expected AI response:** The AI returns a ranked list of media sources by fraudulent attribution count. Direct and agency-mediated traffic appear as separate streams.

**Prompt:** "Which media source has the highest fraud rate? Exclude sources with fewer than 500 attributions."

**Expected AI response:** The AI returns a fraud rate ranking with the volume floor applied and states the floor it used. Direct and agency traffic appear separately.

**Prompt:** "Break down fraud concentration by geo for the last 30 days."

**Expected AI response:** The AI returns fraud volume and fraud rate by country for the selected period, ranked by volume.

<div id="biggest-movers" />

#### Biggest movers

See what changed most since the last period, in either direction.

**Prompt:** "What are my top 5 fraud increases vs. last period, by media source?"

**Expected AI response:** The AI returns the five media sources with the largest absolute increase in fraudulent attributions vs. the prior period of equal length, with the change and percentage change.

**Prompt:** "What are my top 5 fraud decreases vs. last period?"

**Expected AI response:** The AI returns the five media sources with the largest absolute decrease, with the change and percentage change.

<div id="validation-rules-outcomes" />

#### Validation Rules outcomes

See what your Validation Rules did, with the Blocked and Blocked attribution outcomes kept separate.

**Prompt:** "How many attributions were Blocked vs. Blocked attribution by my Validation Rules this period?"

**Expected AI response:** The AI returns the Blocked and Blocked attribution counts separately. **Blocked** means the install was fully removed and no attribution was granted to anyone. **Blocked attribution** means the install is valid, the fraudulent claim was rejected, and credit was corrected to a valid source or Organic.

**Prompt:** "Which Validation Rule drove the most blocks this period?"

**Expected AI response:** The AI returns a ranked list of Validation Rules by block volume for the selected period.

<div id="tagged-detections" />

#### Tagged detections

Explore what's in tagged mode and assess whether any detection area is worth evaluating for switching to implementation.

**Prompt:** "Where are my tagged detections concentrated?"

**Expected AI response:** The AI returns tagged detection volume by detection type and media source. Direct and agency-mediated traffic appear separately.

**Prompt:** "Is tagged volume growing or shrinking?"

**Expected AI response:** The AI returns tagged attributions and tagged in-app events vs. the prior period, with the trend direction and percentage change.

**Prompt:** "Which detection area looks strong enough to evaluate for conversion to implemented mode?"

**Expected AI response:** The AI surfaces detection areas with high volume, consistent presence across the period, and concentration on a few sources. It presents signals for and against, and doesn't make an enforcement recommendation.

<div id="attribution-spoofing" />

#### Attribution spoofing

Attribution spoofing is measured separately from the main fraud KPIs, and the AI reports it separately too.

**Prompt:** "How much of my traffic is tagged, blocked, or untagged for spoofing?"

**Expected AI response:** The AI returns the three spoofing counts (tagged, blocked, and untagged) as totals for the selected date range, exactly as the data is available. It doesn't add these figures to the main fraud KPIs.

**Prompt:** "Which sources show the highest spoofing association?"

**Expected AI response:** The AI returns the sources with the highest tagged spoofing association, using association language. It notes that high association doesn't mean the partner is the source of the attack. In some cases, partners are themselves targets.

</Accordion>

<div id="onelink-management" />

<Accordion title="OneLink management">
  Create and edit OneLink links, query and audit templates, and Smart Banners to support consistent routing and accurate user journeys. MCP can help you troubleshoot issues, verify link setup at scale, and create or edit links from a conversation.

  **Prompt:** "Create a OneLink link under the HolidayPush2025 template for our email newsletter, with the campaign name black_friday and deep link value sale_page."

  **Expected AI response:** The AI finds the template and its domain, summarizes the link parameters, and asks you to confirm. After you approve, it creates the link and returns the short URL.

  **Prompt:** "Audit the HolidayPush2025 template and show all links with parameters."

  **Expected AI response:** The AI returns a CSV table with short links and associated parameter values.

  **Prompt:** "Why does this OneLink redirect to the App Store for existing users?"

  **Expected AI response:** The AI returns troubleshooting insights based on link parameters and fallback logic.

  **Prompt:** "List all QR-enabled OneLinks for app TravelBuddy."

  **Expected AI response:** The AI returns a list of generated OneLinks with QR links and associated metadata.

  **Prompt:** "What parameters, capabilities, and redirect behavior does this link have: [https://mypets.onelink.me/abc123](https://mypets.onelink.me/abc123)?"

  **Expected AI response:** The AI returns the link's parameters by category, its enabled capabilities such as deep linking and retargeting, and how it redirects users by device, platform, and install status.

  **Prompt:** "List all active Smart Banners for my account."

  **Expected AI response:** The AI returns banner metadata including banner ID, name, group, website, and banner type.

  **Prompt:** "Compare the performance of my two Smart Banner creatives over the last 30 days."

  **Expected AI response:** The AI returns impressions, clicks, and installs for the selected banners side by side.

  **Prompt**: "Add af_sub1=winter_sale to all links on HolidayPush2025 template." 
  
  **Expected AI response:** The AI finds the template and its links, summarizes the change for each link, and asks you to confirm. After you approve, it applies the change to the links.

**Prompt:** "Change the media source of link spring_promo to newsletter."

**Expected AI response:** The AI finds the link, shows the current and new media source, and asks you to confirm. After you approve, it changes the link.

</Accordion>

<div id="knowledge-base-and-developer-support" />

<Accordion title="Knowledge base and developer support">

Quickly access AppsFlyer documentation and DevHub resources. Get answers about SDK setup, product behavior, and measurement logic directly in your AI chat.

**Prompt:** "How do I set up in-app event deduplication on Android?"

**Expected AI response:** The AI provides setup steps, code snippets, and best practices.

**Prompt:** "What's the attribution lookback window for TikTok installs?"

**Expected AI response:** The AI explains the latest platform-specific attribution rules.

**Prompt:** "What's the best way to optimize my app's ROAS using AppsFlyer?"

**Expected AI response:** The AI outlines strategic levers like segmentation, partner optimization, and LTV measurement best practices.

</Accordion>

<div id="apps-management" />

<Accordion title="Apps management">

Retrieve key app configuration details such as attribution windows, session timeouts, re-engagement settings, and more. Use this information to audit and compare app settings across your portfolio.

**Prompt:** "What is the attribution window set for my gaming apps?"

**Expected AI response:** The AI returns a list of apps with their configured attribution windows, highlighting any deviations from the standard.

**Prompt:** "In which of my apps do I have a different lookback window?"

**Expected AI response:** The AI surfaces apps with non-standard lookback windows and shows their configured values.

**Prompt:** "List all of my iOS pinned apps that are active."

**Expected AI response:** The AI returns a list of pinned iOS apps that are currently active, including app IDs and names.

**Prompt:** "What is the current session timeout setting for the AppsFlyer gaming app and could it affect my re-engagement from being attributed?"

**Expected AI response:** The AI returns the session timeout setting and explains its impact on re-engagement.

</Accordion>

<div id="h_01M6DQ8W2JQ9ECH5VEZPRT7221" />

<Accordion title="Partner integrations management">

Retrieve partner integration status and configuration for your apps, which partners are active, how they're configured, and whether event mappings and attribution settings are set up as expected. Use this to audit integration health and troubleshoot partner-specific issues without opening the AppsFlyer HQ UI.

<div id="note-6" />

> 📘 **Note**
>
> Partner integrations management is currently read-only. You can retrieve and audit configuration through AppsFlyer MCP, but changes must still be made in the AppsFlyer HQ UI.

**Prompt:** "Which partners are active for Mypets.android.com?"

**Expected AI response:** The AI returns a list of active partner integrations for that app, including partner name, partner category, and platform.

**Prompt:** "Which tech partners do we use for Mypets.android.com?"

**Expected AI response:** The AI returns the subset of active integrations classified as tech partners (analytics-type integrations) for that app.

**Prompt:** "What attribution window is configured for AppLovin on this app?"

**Expected AI response:** The AI returns the configured install attribution lookback window for the AppLovin integration.

**Prompt:** "Show me the full configuration for Moloco on Mypets.android.com."

**Expected AI response:** The AI returns the integration's full configuration, including attribution settings, data-sharing toggles, and in-app event mappings.

<div id="h_automate-partner-integration-checks" />

<Accordion title="Automate partner integration checks">

Turn the prompts below into scheduled or trigger-based automations in your AI tool. Each prompt calls `attribution_get_app_partner_integrations`, `attribution_get_app_partner_integration_configuration`, or both, with the exact fields spelled out. This gives the AI precise query parameters instead of a vague request.

**To use a prompt:** Copy it into your AI tool, replace each placeholder in angle brackets with your own values, and set it to run daily, weekly, monthly, or when a condition is met.

**Download the skill:** <Anchor target="_blank" href="https://drive.google.com/uc?export=download&id=1G-iBI_Vj1nDuz8jZG4slI_BMowuUrDsD">Download all six checks as a skill</Anchor> to reuse them in your AI tool.

Keep these constraints in mind when you design an automation:

* `attribution_get_app_partner_integrations` requires `app_id`, the unified app ID that covers all of the app's platforms. The optional `partner_type` and `platform` parameters filter the results. To check several apps, the AI makes one call per app and compares the results itself.
* `attribution_get_app_partner_integration_configuration` requires `app_id` and `partner_id`. It returns `platform` and `partner_type`, so you never supply them. An optional `include` parameter limits the response to one settings group, such as `conversions_settings`.
* Agency-type integrations appear only in the `attribution_get_app_partner_integrations` list. Their configuration isn't available through `attribution_get_app_partner_integration_configuration`.
* Neither tool tells you what changed or when an integration was added. The prompts for watching new integrations and auditing forgotten configurations work by having the AI save its own snapshot and compare against it on the next run.
* An absent settings group in a configuration response means "not configured," not zero. The prompts tell the AI to report a gap, not an error.

<div id="h_check-portfolio-integration-hygiene" />

<Accordion title="Check portfolio integration hygiene">

**What it does:** Scans every active partner integration across a set of apps and flags anything that looks incomplete or inconsistent, such as no in-app events enabled, no conversion postbacks configured, or unusually sparse settings.

**Suggested cadence:** Weekly, or a few days before a quarterly business review (QBR).

**Prompt:**

```text
I want a recurring job that reviews partner integration health across <app name(s)> and flags anything that looks incomplete or misconfigured.

Here's the logic I want:
1. For each app in <app name(s)>, call attribution_get_app_partner_integrations with that app's app_id to get every active integration.
2. For each integration that isn't an agency, call attribution_get_app_partner_integration_configuration with that app_id and partner_id to pull its full configuration. Agency integrations can't be read by that tool, so list them by partner_id and say their configuration couldn't be checked.
3. Flag any integration where inapp_events_settings is missing or enabled is false, where conversions_settings has no install_attribution group at all, or where conversions_postbacks or inapp_events_settings are absent entirely.
4. Remember: an absent group means "not configured," not zero. Don't treat it as an error. Call it out as a gap worth checking.
5. Group the findings by app, and separately by partner, so I can see whether a gap is app-specific or partner-wide.

Format it as:
Partner integration hygiene check — <date range>

<App name>:
- <partner_id>: <what's missing>
- Not readable (agency): <partner_id>

Set this up to run <every Monday at 8am> or <a few days before your QBR date>.
```

**Customize:** Which apps to include, what counts as "incomplete" (add or remove specific checks), and how findings are grouped.

**Add for more detail:** "Also tell me the partner\_type for each flagged integration, so I can tell whether this is mostly an ad network or tech partner issue." Or: "Only flag it if the integration is currently active. Skip anything with is\_active: false."

</Accordion>

<div id="h_check-configuration-consistency-across-apps" />

<Accordion title="Check configuration consistency across apps">

**What it does:** Compares how the same partner is configured across multiple apps and flags any app that stands out. For example, one app has a 7-day attribution window while the rest use 30.

**Suggested cadence:** Monthly, or whenever you onboard a new app.

**Prompt:**

```text
I want a job that checks whether <partner_id, for example facebook_int> is configured consistently across all of my apps, and flags any app that stands out.

Here's the logic:
1. For each app in <app name(s), or "all apps I have access to">, call attribution_get_app_partner_integrations with that app's app_id to confirm the partner is active there.
2. For every app where it is, call attribution_get_app_partner_integration_configuration with that app_id and partner_id=<partner_id>, include=conversions_settings.
3. Compare the install_attribution, reengagement_attribution, reinstall_attribution, preload, retargeting_inactivity, cross_platform_attribution, and data_sharing groups across all the apps, specifically the id/value pairs within each.
4. Flag any app whose value differs from what the majority of the other apps have configured for the same id. Note the specific field and both values side by side.
5. If a group is present for some apps and absent for others, flag that too. It's a bigger inconsistency than a differing value within a present group.

Format it as:
Configuration consistency check — <partner_id> — <date>

Consistent across: <list of apps>
Deviates:
- <app_id>: <field> is <value>, vs. <majority value> everywhere else.

Run this <monthly> or <whenever a new app is added>.
```

**Customize:** Which partners to check, which settings groups matter most, and how "deviates" is defined (any difference or a meaningful threshold).

**Add for more detail:** "Also check inapp\_events\_settings for the same partner across these apps." Or: "If the apps are split roughly evenly, tell me both groups and their values instead of assuming one side is the baseline."

</Accordion>

<div id="h_watch-for-new-integrations" />

<Accordion title="Watch for new integrations">

**What it does:** Catches when a new partner integration goes live on an app, before anyone notices by accident.

**Suggested cadence:** Daily.

**Prompt:**

```text
I want a job that tells me whenever a new partner integration goes live on <app name>, so I don't find out by accident.

Here's the logic:
1. Call attribution_get_app_partner_integrations with <app_id> every time this runs, and save the full list of partner_id and is_active values returned.
2. Compare it against the list saved from the last run. There's no "date added" field on this tool. The only way to detect "new" is by diffing this run's list against the previous one, not by any filter the API provides.
3. For every active partner_id that's in today's list but wasn't in the last one, and that isn't an agency, call attribution_get_app_partner_integration_configuration to get its starting configuration. Agency integrations can't be read by that tool, so list them by partner_id and say their configuration couldn't be checked.
4. Tell me the partner name, partner_type, and a one-line summary of its initial configuration.

Format it as:
New partner integration — <date>
- <partner_id> (<partner_type>): <one-line config summary>
- Not readable (agency): <partner_id>

If nothing new went live since the last run, just say so briefly. Don't send an empty digest.

Run this <daily at 9am>.
```

**Customize:** Which apps to watch, and how much configuration detail to include per new partner.

**Add for more detail:** "Also tell me if any partner that was active yesterday is missing from today's list. Treat that as a removal, not just silence."

</Accordion>

<div id="h_verify-a-partner-before-launch" />

<Accordion title="Verify a partner before launch">

**What it does:** Confirms a specific partner's attribution and event setup is correct before a campaign goes live, instead of assuming it's fine.

**Suggested cadence:** Trigger-based, a day or two before a scheduled launch.

**Prompt:**

```text
I want a pre-launch check for <partner_id> on <app name>, to confirm it's configured the way we expect before <launch date or event>.

Here's the logic:
1. Call attribution_get_app_partner_integration_configuration for <app_id> and <partner_id> with no include filter, so I get the full configuration.
2. Confirm is_active is true. If it isn't, stop and flag this as the headline issue.
3. Check that install_attribution includes the lookback window we expect (<for example, af_click_lookback = 7>), and tell me the actual value whether it matches or not.
4. Check that inapp_events_settings is enabled, and check inapp_events_settings.events[] for <exact event name(s), for example af_purchase>. Tell me whether each one is mapped, to what partner event, and under what condition.
5. Flag anything that looks off, missing, or different from what I specified above. Don't just confirm the happy path silently. Also flag groups that are missing entirely, such as no conversions_postbacks or no data_sharing.

Format it as:
Pre-launch check — <partner_id> on <app name> — <date>
- Status: <active or inactive>
- Attribution window: <value> (expected <expected value>)
- Event mapping for <event name>: <mapped_to_partner_event>, condition: <condition>
- Issues found: <list, or "none">

Run this <once, on request> or <automatically two days before any scheduled launch>.
```

**Customize:** The partner, app, and event combination, and what counts as "expected" for each field.

**Add for more detail:** "Also tell me when this was last updated (updated\_at), so I know if someone touched it recently."

</Accordion>

<div id="h_audit-forgotten-configurations" />

<Accordion title="Audit forgotten configurations">

**What it does:** Flags integrations that haven't been touched in a long time, so nobody's running on forgotten settings.

**Suggested cadence:** Quarterly.

**Prompt:**

```text
I want a check on <app name(s)> that flags partner integrations that look forgotten. There's no per-integration updated_at field, so use the app-level "Last Updated" date and the integration's configuration contents instead.

Here's the logic:
1. For each app, call domain_get_app_settings and note its "Last Updated" date. Call attribution_get_app_partner_integrations (all partner types) and keep only integrations where is_active is true.
2. For each active integration that isn't an agency, call attribution_get_app_partner_integration_configuration with no include filter. Agency integrations can't be read by that tool, so list them by partner_id and say their configuration couldn't be checked.
3. Flag any app whose "Last Updated" date is older than <12 months> from today. Label it as the app's date, not the integration's.
4. For each readable integration, flag any of these signals:
   - inapp_events_settings.enabled is false while events are still mapped
   - inapp_events_settings or conversions_postbacks is missing entirely
   - Placeholder-looking values (for example, "aaa" or "test")
   - Empty ID or link parameters
   An absent group means "not configured," not zero. Call it a gap worth checking, not an error.
5. Sort apps oldest-first by "Last Updated". Within each app, list the integrations with the most signals first.
6. Never state how long an integration has been unchanged. Only report what you can see.

Format it as:
Forgotten configuration audit — <date>
<app_id>: app settings last updated <date>, <X> months ago
- <partner_id> (<partner_type>): <signal>; <signal>
- Not readable (agency): <partner_id>

Run this <quarterly>.
```

**Customize:** The age threshold, which apps to include, and which signals to check.

**Add for more detail:** "After the run, save a snapshot of each configuration to memory. On the next run, compare against the last snapshot and list which integrations changed and which didn't." This is the only way to detect "untouched since last quarter," and it works only from the first snapshot onward.

</Accordion>

<div id="h_break-down-integrations-by-partner-type" />

<Accordion title="Break down integrations by partner type">

**What it does:** A reporting rollup of how many integrations fall into each partner category (agency permissions, ad network, tech partner) for a business review.

**Suggested cadence:** Monthly, or a few days before a QBR.

**Prompt:**

```text
I want a summary of how our partner integrations break down by category, across <app name(s), or "all active apps">. Say which apps were included and how many were left out (for example, Pending apps).

Here's the logic:
1. For each app, call attribution_get_app_partner_integrations once with no partner_type filter and with page_size 100. Every item has a partner_type, so one call is enough. If an app has more than 100 items, fetch the extra pages.
2. Count only items where is_active is true. Report how many inactive items were excluded.
3. Tally agency, ad_network, and tech_partner per app and per platform, then total them. Label the agency column "agencies with permission," since agencies are permissions on the app, not configured integrations.
4. Flag any app with zero integrations while other apps on the same platform have them. Compare within a platform only, because integrations follow the platform and a portfolio-wide comparison flags normal differences. An absent integration means "not configured," so call it a gap worth checking, not an error.
5. If a category is zero across the whole portfolio, say so plainly.

Format it as a table by platform (platform, apps, ad network, agencies with permission, tech partner, apps with none), then one paragraph of takeaways. Put the per-app detail below it.

Run this <on the 1st of the month> or <a few days before your QBR date>.
```

**Customize:** Which apps to include, raw counts versus percentages, and whether inactive integrations are counted.

**Add for more detail:** "List the specific partner\_ids in each category." For a month-over-month comparison, add: "Save this month's counts to memory and compare them with last month's."

</Accordion>

</Accordion>

</Accordion>

<div id="audiences-management" />

<Accordion title="Audiences management">

Gain visibility into audience structure, ownership, partner connections, and active tests. Monitor upload health, detect failed connections, identify stale audiences, and understand how each audience is configured. Use this information to streamline cross-functional campaign management.

**Prompt:** "Give me all active audiences for the FinancePro app."

**Expected AI response:** The AI returns a list of audiences with metadata such as creation date, owner, and partners.

**Prompt:** "Who last updated the audience Churned Users - Tier A?"

**Expected AI response:** The AI returns the user ID or email with the timestamp of the last modification.

**Prompt:** "List all audiences currently in a split test with Meta and TikTok."

**Expected AI response:** The AI returns a list of active audiences with test configuration and split percentages.

**Prompt:** "I want to test Moloco vs. Google, give me all the audiences connected to Google."

**Expected AI response:** The AI returns a list of audiences connected to Google with their current status and configuration.

**Prompt:** "I'm about to close (network), give me a list of the active audiences running."

**Expected AI response:** The AI returns all active audiences with their connected partners and current status.

**Prompt:** "Give me a list of all active audiences, their connected partners, and their current splits."

**Expected AI response:** The AI returns a full list of audiences with each partner connection and its split percentage.

**Prompt:** "Are any of my Meta audiences currently failing to upload?"

**Expected AI response:** The AI returns a list of Meta-connected audiences with a failed upload status, including the error message for each.

**Prompt:** "I want to check my TikTok campaigns, which audiences connected to TikTok are failing and since when?"

**Expected AI response:** The AI returns all TikTok-connected audiences with a failed status and their last successful upload time.

**Prompt:** "Give me all audiences that had no successful upload in the last 7 days."

**Expected AI response:** The AI returns a list of audiences with no successful upload in the last 7 days and their current connection statuses.

</Accordion>

<div id="feedback-tool" />

<Accordion title="Feedback tool">

Submit feedback about your experience using AppsFlyer MCP directly through the assistant interface. Your feedback helps us improve and shape the future of the product.

**Prompt:** "The analytics provided in the analysis tool are amazing and helpful for our decision-making. I'd like to see in-app event measurement added as an option in the analysis."

**Expected AI response:** The AI submits the feedback to the AppsFlyer MCP product team.

</Accordion>

<div id="cost-configuration-integration" />

<Accordion title="Cost configuration integration">

Gain visibility and control over your cost data with the Cost Configuration MCP. Check the status of your cost integrations, detect integration gaps early, add or remove apps on existing integrations, and keep cost data complete and accurate across ad networks.

**Prompt:** "What active cost integrations do I have in my AppsFlyer account?"

**Expected AI response:** The AI lists all enabled cost integrations in your AppsFlyer account, along with their linked app IDs and current status.

**Prompt:** "Show me the issues I have in my active cost integrations."

**Expected AI response:** The AI displays active cost integrations that had issues in the last 7 days, ordered by ad network and connected apps.

**Prompt:** "Which cost integrations should I connect based on my recent attribution data?"

**Expected AI response:** The AI shows ad networks that support cost integration but aren't connected yet, ranked by recent traffic volume by app.

**Prompt:** "Add app com.example.myapp to my Meta cost integration."

**Expected AI response:** The AI identifies the matching cost connection, summarizes the change (connection name, ad network, app to add), and asks for your confirmation. After you confirm, it adds the app to the existing connection and reports the result.

**Prompt:** "Remove app id123456789 from my Google Ads cost integration."

**Expected AI response:** The AI identifies the matching cost connection, summarizes the change, and asks for your confirmation. After you confirm, it removes the app from the connection and reports the result. Cost data for the removed app is no longer collected through this connection.

**Prompt:** "Add these apps to my Liftoff cost integration: [com.example.app1](http://com.example.app/), [com.example.app2](http://com.example.app/)."

**Expected AI response:** For ad networks that need extra app-level settings, the AI applies the configuration you provide, or asks for any missing value, before adding the apps. After you confirm, it adds the apps to the connection.

**Note:** Extra configuration is needed only for these ad networks:

* AppLovin and Aura: the Package Name (Android) or Bundle ID (iOS)
* Chartboost: the Chartboost App ID
* Liftoff: the Site ID mapping (`${APP_ID}`, `${APP_NAME}`, `${APP_ID}_${APP_NAME}` or `${APP_NAME}_${APP_ID}`)

**Prompt:** "Add app com.example.newapp to my AppLovin cost integration and remove com.example.oldapp from it."

**Expected AI response:** The AI handles both changes in a single update. It shows a summary of the apps to be added and removed, asks for your confirmation, and then applies the change.

**Prompt:** "Which apps are connected to my [ad network] cost integration?"  

**Expected AI response:** The AI lists the apps currently linked to each connection for that ad network, along with the connection status, so you can decide what to add or remove.

**Prompt (text):** "Add or remove these app IDs to my ad network cost integration: `<app_id_1>`, `<app_id_2>`, `<app_id_3>`."  

**Expected AI response:** The AI identifies the matching cost connection, summarizes the change (connection name, ad network, apps to add or remove), and asks for your confirmation. After you confirm, it adds the apps to or removes them from the existing connection and reports the result. **Note**: Each request supports up to 100 app IDs.  

**Prompt (file upload):** "Add or remove the app IDs in the attached file to my ad network cost integration."  

**Expected AI response:** The AI reads the app IDs from your file, identifies the matching cost connection, summarizes the change (connection name, ad network, apps to add or remove), and asks for your confirmation. After you confirm, it adds the apps to or removes them from the existing connection and reports the result.

</Accordion>

<div id="ad-revenue-integrations" />

<Accordion title="Ad revenue integrations">

Gain visibility and control over your ad revenue integrations using AppsFlyer MCP. You can use MCP to confirm which ad revenue integrations are enabled, monitor their health, detect gaps early, and keep ad revenue data flowing consistently across your apps and monetization partners.

**Prompt:** "What active ad revenue integrations do I have in my AppsFlyer account?"

**Expected AI response:** The AI lists all enabled ad revenue integrations in your AppsFlyer account, including connected apps and current integration status.

**Prompt:** "Show me the issues I have in my active ad revenue integrations."

**Expected AI response:** The AI displays enabled ad revenue integrations that had issues in the last 7 days, grouped by mediation partner, integration type, and app.

</Accordion>

<div id="user-management-and-role-control" />

<Accordion title="User management and role control">

Retrieve user and role information from your AppsFlyer account. This helps administrators maintain a clear user database and manage access controls efficiently.

**Prompt:** "List any inactive users who haven't logged into AppsFlyer in the last 6 months."

**Expected AI response:** The AI returns users with last login dates older than 6 months, or no login at all, including email addresses, roles, and last login timestamps.

**Prompt:** "Show me all users grouped by their permission levels and highlight any admin users."

**Expected AI response:** The AI organizes users by role type and highlights admin users, including associated apps and geographical access permissions.

**Prompt:** "One of the team members has complained they can't log into AppsFlyer. Can you check if their user exists and what their current status is?"

**Expected AI response:** The AI verifies whether the user exists and returns the user's current role, associated apps, last login date, and potential access restrictions.

**Prompt:** "Which users have access to more than 5 apps, and what are their roles?"

**Expected AI response:** The AI returns users with extensive app access, their roles, and the full list of apps they can access.

</Accordion>

<div id="other-information" />

## Other information

<div id="h_privacy-and-security" />

<Accordion title="Privacy and security">

AppsFlyer MCP lets your selected AI tool query AppsFlyer data based on your existing permissions.

<div id="data-processing" />

#### Data processing

AppsFlyer MCP acts as a secure proxy. It fetches AppsFlyer data in real time and returns the data needed to answer the query. AppsFlyer MCP doesn't archive or store query results long term.

<div id="credentials" />

#### Credentials

Your AppsFlyer login lets AppsFlyer MCP make API calls on your behalf. Your AppsFlyer credentials aren't shared with the AI tool.

<div id="permissions" />

#### Permissions

AppsFlyer MCP uses your existing AppsFlyer permissions. Users can only access the apps and data they already have permission to view in AppsFlyer.

There's no separate permission layer to configure for MCP access.

<div id="read-and-write-access" />

#### Read and write access

Most AppsFlyer MCP tools are read and query only. The exception is onelink\_create\_link, which creates OneLink links in your account. Before a link is created, the AI shows you its details and asks for confirmation. Nothing is created unless you approve.

<div id="ai-provider-data-usage" />

#### AI provider data usage

The data retrieved by AppsFlyer MCP may be shared with your selected AI tool to answer your query. Only the data needed to generate the response is shared.

AppsFlyer doesn't control whether your selected AI tool stores, processes, or learns from the data. Review your AI provider's terms and data usage policies before connecting AppsFlyer MCP.

<div id="certifications" />

#### Certifications

AppsFlyer is ISO 27001, ISO 42001, and SOC 2 certified. ISO 42001 is the international standard for AI management systems.

</Accordion>

<div id="tool-mapping" />

<Accordion title="Tool mapping">
  By default, all tools are enabled. We recommend keeping them enabled to ensure full functionality and prevent issues during use.

  Each tool is mapped to a functional category, such as Analyze performance, apps management, or OneLink management. Some categories might include multiple tools.

Each tool is mapped to a functional category, such as Analyze performance, apps management, or OneLink management. Some categories might include multiple tools.

See the table below for the complete list of tools and their category mappings.

<table><thead><tr><th>Category</th><th>Tool</th><th>Description</th></tr></thead><tbody><tr><td><a href="#analyze-performance">Analyze performance</a></td><td>fetch_aggregated_data</td><td>Retrieves aggregated dashboard data for mobile apps and websites, with custom date ranges, groupings, metrics, and filters.</td></tr><tr><td><a href="#h_analyze-creative-performance">Analyze creative performance</a></td><td>creative_get_performance</td><td>Retrieves aggregated creative-level performance data (spend, installs, CPI, ROAS, retention, and revenue cohorts) across networks, campaigns, and apps, broken down by creative name, type, size, duration, age, end card, in-app event name, and more. Includes asset links for creative previews.</td></tr><tr><td rowspan="2"><a href="#h_analyze-incrementality-experiments">Analyze Incrementality for UA experiments</a></td><td>incrementality_list_experiments</td><td>Lists incrementality experiments, filtered by status, app, country, media source, and date range.</td></tr><tr><td>incrementality_get_experiment_results</td><td>Gets results for a specific experiment, including lift, incremental conversions, incrementality factor, and cost per incremental conversion.</td></tr><tr><td rowspan="2"><a href="#apps-management">Apps management</a></td><td>domain_list_apps</td><td>Lists all permitted apps organized by pinned and unpinned status with transfer requests.</td></tr><tr><td>domain_get_app_settings</td><td>Gets app configuration settings including attribution windows, privacy controls, session management, and platform-specific configurations.</td></tr><tr><td rowspan="2"><a href="#h_01M6DQ8W2JQ9ECH5VEZPRT7221">Partner integrations management</a></td><td>attribution_get_app_partner_integrations</td><td>Lists active partner integrations for an app, including partner name, partner type, and platform.</td></tr><tr><td>attribution_get_app_partner_integration_configuration</td><td>Gets full configuration for a specific partner integration, including attribution settings, data sharing, and in-app event mappings.</td></tr><tr><td rowspan="2"><a href="#cost-configuration-integration">Cost configuration integration</a></td><td>
<p>get_active_cost_integrations</p><p>list_cost_supported_media_source</p></td><td>Gets an overview of active cost integration status and missing cost integrations in your account.</td></tr><tr><td>modify_cost_connection</td><td>Add or remove app IDs from existing cost integration. Requires user confirmation before the action is applied.</td></tr><tr><td><a href="#ad-revenue-integrations">Ad revenue integrations</a></td><td><p>list_adrevenue_supported_media_sources</p><p>get_active_adrevenue_integrations</p></td><td>Checks which integrations are enabled, monitors health, detects configuration gaps, and helps keep ad revenue data consistent.</td></tr><tr><td><a href="#analyze-skan-performance">SKAN performance</a></td><td>skan_get_app_data</td><td>Retrieves aggregated SKAN performance data grouped by network, campaign, or event across custom date ranges.</td></tr><tr><td rowspan="5"><a href="#h_protect360-detection-analytics">Protect360 detection analytics</a></td><td>protect360_get_available_filters</td><td>Retrieves the account's valid date range, filter values, and grouping options for the Protect360 tools. The AI calls this tool first, before any other Protect360 tool, to get valid date bounds and the exact filter values to use in later calls.</td></tr><tr><td>protect360_get_kpis</td><td>Retrieves the Protect360 headline KPIs for a selected period in a single aggregated read. These include total fraudulent attributions split by real-time and post-attribution detection, tagged attributions, tagged in-app events, attribution spoofing totals, blocked in-app events, and device integrity metrics.</td></tr><tr><td>protect360_get_breakdown</td><td>Retrieves Protect360 fraud metrics as a table grouped by a dimension of your choice: media source, agency, campaign, geo, site ID, attribution type, fraud reason, or app. Use it to slice fraud volume and rate across your traffic hierarchy, or to see which fraud type or reason drives the most detections.</td></tr><tr><td>protect360_get_kpis_over_time</td><td>Retrieves Protect360 fraud metrics as a daily time series, so you can see how fraud trends over a selected period. Each day shows blocked and detected installs, tagged attributions, attribution types, organic vs. non-organic installs, in-app event fraud, and attribution spoofing.</td></tr><tr><td>protect360_get_top_fraud</td><td>Retrieves the top five fraud rankings: either the top media sources by install fraud rate or volume, or the top sources by in-app event fraud activity. Use it for a quick read on which sources drive the most fraud in a given period, without running a full breakdown.</td></tr><tr><td rowspan="4"><a href="#onelink-management">OneLink management</a></td><td>onelink_get_templates</td><td>Lists all OneLink templates.</td></tr><tr><td>onelink_get_template_links</td><td>Gets all OneLink links created from a specific template.</td></tr><tr><td>onelink_get_link</td><td>Gets configuration details for a specific OneLink.</td></tr><tr><td>onelink_discover_links</td><td>Discovers a link's parameters, capabilities, and redirection behavior from a short or long URL.</td></tr><tr><td> </td><td>onelink_create_link</td><td>Creates a new short link under an existing OneLink template. Requires user confirmation before the link is created.</td></tr><tr><td> </td><td>list_smart_banners</td><td><p>Lists Smart Banners for the account with metadata, filterable by active status and creation date.</p><p><strong>Note:</strong> list_smart_banners returns at most 30 banners per account, ordered by active banners first and then by last modified.</p></td></tr><tr><td> </td><td>get_smart_banner_performance</td><td>Gets Smart Banner performance for specific banner IDs, at total or daily granularity.</td></tr><tr><td rowspan="3"><a href="#audiences-management">Audiences management</a></td><td>audiences_list_active</td><td>Lists all active audiences that are calculated daily.</td></tr><tr><td>audiences_list_connections</td><td>Lists advertising partner integrations for audience data.</td></tr><tr><td>audiences_get_connections</td><td>Gets partner connections for a specific audience.</td></tr><tr><td><a href="#knowledge-base-and-developer-support">Knowledge base and developer support</a></td><td>kb_get_public_knowledge</td><td>Searches AppsFlyer Knowledge Base and DevHub documentation.</td></tr><tr><td><a href="#feedback-tool">Feedback tool</a></td><td>send_feedback</td><td>Submits feedback about the tools or system.</td></tr><tr><td><a href="#user-management-and-role-control">User management and role control</a></td><td>domain_get_users</td><td>Lists users and roles from AppsFlyer.</td></tr></tbody></table>

  <table><thead><tr><th>Category</th><th>Tool</th><th>Description</th></tr></thead><tbody><tr><td><a href="#analyze-performance">Analyze performance</a></td><td>fetch_aggregated_data</td><td>Retrieves aggregated dashboard data for mobile apps and websites, with custom date ranges, groupings, metrics, and filters.</td></tr><tr><td><a href="#h_analyze-creative-performance">Analyze creative performance</a></td><td>creative_get_performance</td><td>Retrieves aggregated creative-level performance data (spend, installs, CPI, ROAS, retention, and revenue cohorts) across networks, campaigns, and apps, broken down by creative name, type, size, duration, age, end card, in-app event name, and more. Includes asset links for creative previews.</td></tr><tr><td rowspan="2"><a href="#h_analyze-incrementality-experiments">Analyze Incrementality for UA experiments</a></td><td>incrementality_list_experiments</td><td>Lists incrementality experiments, filtered by status, app, country, media source, and date range.</td></tr><tr><td>incrementality_get_experiment_results</td><td>Gets results for a specific experiment, including lift, incremental conversions, incrementality factor, and cost per incremental conversion.</td></tr><tr><td rowspan="2"><a href="#apps-management">Apps management</a></td><td>domain_list_apps</td><td>Lists all permitted apps organized by pinned and unpinned status with transfer requests.</td></tr><tr><td>domain_get_app_settings</td><td>Gets app configuration settings including attribution windows, privacy controls, session management, and platform-specific configurations.</td></tr><tr><td rowspan="2"><a href="#h_01M6DQ8W2JQ9ECH5VEZPRT7221">Partner integrations management</a></td><td>attribution_get_app_partner_integrations</td><td>Lists active partner integrations for an app, including partner name, partner type, and platform.</td></tr><tr><td>attribution_get_app_partner_integration_configuration</td><td>Gets full configuration for a specific partner integration, including attribution settings, data sharing, and in-app event mappings.</td></tr><tr><td><a href="#cost-configuration-integration">Cost configuration integration</a></td><td><p>get_active_cost_integrations</p><p>list_cost_supported_media_source</p></td><td>Gets an overview of active cost integration status and missing cost integrations in your account.</td></tr><tr><td><a href="#ad-revenue-integrations">Ad revenue integrations</a></td><td><p>list_adrevenue_supported_media_sources</p><p>get_active_adrevenue_integrations</p></td><td>Checks which integrations are enabled, monitors health, detects configuration gaps, and helps keep ad revenue data consistent.</td></tr><tr><td><a href="#analyze-skan-performance">SKAN performance</a></td><td>skan_get_app_data</td><td>Retrieves aggregated SKAN performance data grouped by network, campaign, or event across custom date ranges.</td></tr><tr><td rowspan="5"><a href="#h_protect360-detection-analytics">Protect360 detection analytics</a></td><td>protect360_get_available_filters</td><td>Retrieves the account's valid date range, filter values, and grouping options for the Protect360 tools. The AI calls this tool first, before any other Protect360 tool, to get valid date bounds and the exact filter values to use in later calls.</td></tr><tr><td>protect360_get_kpis</td><td>Retrieves the Protect360 headline KPIs for a selected period in a single aggregated read. These include total fraudulent attributions split by real-time and post-attribution detection, tagged attributions, tagged in-app events, attribution spoofing totals, blocked in-app events, and device integrity metrics.</td></tr><tr><td>protect360_get_breakdown</td><td>Retrieves Protect360 fraud metrics as a table grouped by a dimension of your choice: media source, agency, campaign, geo, site ID, attribution type, fraud reason, or app. Use it to slice fraud volume and rate across your traffic hierarchy, or to see which fraud type or reason drives the most detections.</td></tr><tr><td>protect360_get_kpis_over_time</td><td>Retrieves Protect360 fraud metrics as a daily time series, so you can see how fraud trends over a selected period. Each day shows blocked and detected installs, tagged attributions, attribution types, organic vs. non-organic installs, in-app event fraud, and attribution spoofing.</td></tr><tr><td>protect360_get_top_fraud</td><td>Retrieves the top five fraud rankings: either the top media sources by install fraud rate or volume, or the top sources by in-app event fraud activity. Use it for a quick read on which sources drive the most fraud in a given period, without running a full breakdown.</td></tr><tr><td rowspan="4"><a href="#onelink-management">OneLink management</a></td><td>onelink_get_templates</td><td>Lists all OneLink templates.</td></tr><tr><td>onelink_get_template_links</td><td>Gets all OneLink links created from a specific template.</td></tr><tr><td>onelink_get_link</td><td>Gets configuration details for a specific OneLink.</td></tr><tr><td>onelink_discover_links</td><td>Discovers a link's parameters, capabilities, and redirection behavior from a short or long URL.</td></tr><tr><td> </td><td>onelink_create_link</td><td>Creates a new short link under an existing OneLink template. Requires user confirmation before the link is created.</td></tr><tr><td> </td><td>onelink_bulk_update_links</td><td>Edits existing OneLink custom links on one template, either a single link or up to 100 links in one call. A change can apply to every listed link, with per-link values overriding it. Requires user confirmation before the links are changed.</td></tr><tr><td> </td><td>list_smart_banners</td><td><p>Lists Smart Banners for the account with metadata, filterable by active status and creation date.</p><p><strong>Note:</strong> list_smart_banners returns at most 30 banners per account, ordered by active banners first and then by last modified.</p></td></tr><tr><td> </td><td>get_smart_banner_performance</td><td>Gets Smart Banner performance for specific banner IDs, at total or daily granularity.</td></tr><tr><td rowspan="3"><a href="#audiences-management">Audiences management</a></td><td>audiences_list_active</td><td>Lists all active audiences that are calculated daily.</td></tr><tr><td>audiences_list_connections</td><td>Lists advertising partner integrations for audience data.</td></tr><tr><td>audiences_get_connections</td><td>Gets partner connections for a specific audience.</td></tr><tr><td><a href="#knowledge-base-and-developer-support">Knowledge base and developer support</a></td><td>kb_get_public_knowledge</td><td>Searches AppsFlyer Knowledge Base and DevHub documentation.</td></tr><tr><td><a href="#feedback-tool">Feedback tool</a></td><td>send_feedback</td><td>Submits feedback about the tools or system.</td></tr><tr><td><a href="#user-management-and-role-control">User management and role control</a></td><td>domain_get_users</td><td>Lists users and roles from AppsFlyer.</td></tr></tbody></table>
</Accordion>

<div id="traits-and-limitations" />

<Accordion title="Traits and limitations">

| Trait | Description |
| --- | --- |
| Multi-account use | AppsFlyer MCP uses data from the default account only. To switch accounts or connect several accounts at once, see [Use multiple accounts or agencies](#h_use-multiple-accounts-or-agencies). |
| MCP token access | MCP tokens support read-only access. AppsFlyer write tools, such as `onelink_create_link`, aren't available when you connect with an MCP token. To use write tools, connect with browser-based OAuth login. |
| OneLink links | **OneLink link creation:**<ul><li>Up to 10 links can be created per day, per account.</li><li>Links are created under an existing OneLink template.</li><li>The onelink\_get\_template\_links tool includes only links created from the OneLink Management page, not links created via API, SDK, or bulk creation.</li><li>Discover OneLink (onelink\_discover\_links) has no such restriction. It supports all AppsFlyer link types, including single-platform (legacy) links, branded domains, and links created via the UI, API, SDK, or bulk creation.</li></ul>**OneLink link editing:**<ul><li>You can edit 1 to 100 links per request, all on one template.</li><li>Edits are all-or-nothing. If any link or value is invalid, nothing is saved.</li><li>Every edit requires your approval.</li><li>Up to 10 edit requests can be made per day, per account. This limit is separate from the limit for creating links.</li><li>You can edit only links created from the OneLink Management page, not links created via API, SDK, or bulk creation.</li><li>The tool can change existing values but can't remove them.</li></ul> |
| Partner integrations | <ul><li>Configuration details aren't available for agency-type partner integrations through this tool.</li><li>Agency users and ad network users aren't supported.</li><li>Permissions configurations aren't available.</li></ul> |
| Rate limits | <ul><li>Analytics: 20 requests per minute</li><li>Audiences: 350 requests per minute</li><li>SKAN: Up to 10,000 rows per query</li></ul> |
| Row limit | Creative performance queries return a maximum of 300 rows per request. Pagination isn't currently supported. If a query matches more than 300 creatives or campaigns, narrow it by date range, media source, or another filter to stay under the limit. |
| Date range | <ul><li>Analytics: 3 years</li><li>SKAN: Maximum 90 days per request</li></ul> |
| Groupings | <ul><li>Analytics: 4 groupings per request</li><li>SKAN: As available in the <Anchor target="_blank" href="/marketers/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#metrics">SKAN dashboard</Anchor></li></ul> |
| App limits | <ul><li>Analytics: 10 apps per request</li><li>SKAN: One app per request, iOS only</li></ul> |
| Supported dimensions | Analytics supports all dimensions available in My Dashboards. |
| Aggregated data | Aggregated data is supported. This includes weekly and monthly granularity levels and custom metrics. |
| Freshness | SKAN data is available with up to a 3-day delay, in UTC. |
| Currency and time zone (SKAN) | SKAN data is available in USD by default. Alternative currencies are supported by using `revenue_alt = true`. Data is reported in UTC. |
| Currency and time zone (Analytics) | <ul><li>Data is returned in UTC and USD by default. AppsFlyer MCP doesn't read your app settings, so request a time zone and currency in your prompt. They must match the app's configuration.</li><li>Use the exact time zone name, for example America/New_York. If you use an offset, such as UTC-5, your AI tool might pick a different time zone than the app's. Results then return in UTC.</li><li>Each query supports one time zone and one currency. With several apps, the currency applies only if all apps use it, otherwise results return in USD. The time zone applies only if all apps share it, otherwise results return in UTC.</li><li>The time zone applies only from the app's time zone switch date. A date range that starts on or before that date returns in UTC.</li><li>Check the metadata block in each response to confirm what was applied.</li></ul> |
| Disabling MCP | <ul><li>MCP is enabled by default and can be disabled by an admin in **Account & Profile > AI capabilities**.</li><li>When MCP is disabled, users can't access AppsFlyer data through MCP in external AI tools.</li><li>Existing connections might continue until the current session expires.</li><li>Disabling MCP doesn't affect regular API connections or other AI capabilities in AppsFlyer.</li><li>If an MCP token is in use, delete it first in **Security Center > AppsFlyer Tokens**.</li></ul> |
| Cost configuration integration | The request to add or remove app IDs in an existing cost integration supports up to 100 app IDs per request. |

</Accordion>

<div id="troubleshoot-connection-issues" />

## Troubleshoot connection issues

If the AppsFlyer MCP connection isn't working, follow the steps for your authentication method.

<div id="h_troubleshoot-browser-based-oauth-login" />

<Accordion title="Browser-based OAuth login">

Use this section for clients that connect through browser login, such as Gemini CLI, Copilot CLI, ChatGPT, Claude.ai, and Claude Desktop.

1. **Re-authenticate your session.** OAuth sessions expire approximately every 7 days. Re-run the connection flow and complete the browser login again.
2. **Complete the authentication flow.** Make sure the browser login completes successfully. When prompted, click **Allow** or **Approve**, and then return to your MCP client.
3. **Restart the session.** Restart your CLI, chat, or application session. Then reconnect to the MCP server.
4. **Verify the MCP server configuration.** Confirm the following values:

| Field | Value |
| --- | --- |
| Server Type | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |

5. **Check user permissions.** Make sure your AppsFlyer user has access to the relevant apps and requested data.

</Accordion>

<div id="h_troubleshoot-bearer-token-authentication" />

<Accordion title="Bearer token authentication">

Use this section for Claude Code, n8n, Make, self-hosted agents, and other automation tools.

1. **Check whether the token was revoked.** Tokens can be manually revoked. Tokens created before **March 10, 2026, 19:00 UTC** might no longer work.
2. **Create a new MCP token.** To restore access:
   1. Log in to AppsFlyer.
   2. Go to **Account menu > Security Center > Token Management**.
   3. Locate revoked tokens.
   4. Delete the revoked token.
   5. Create a new MCP token.
   6. Update your MCP client or automation with the new token.
3. **Check the Authorization header.** Make sure the header uses this exact format:

   ```http
   Authorization: Bearer <YOUR_MCP_TOKEN>
   ```
4. **Verify the MCP server configuration.** Confirm the following values:

| Field | Value |
| --- | --- |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| Transport | `HTTP` |
| Header | `Authorization: Bearer <YOUR_MCP_TOKEN>` |

5. **Verify that the server is registered.** For Claude Code, run:

   ```bash
   claude mcp list
   ```
6. **Re-add the MCP server, if needed.**

   ```bash
   claude mcp remove appsflyer
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
7. **Check token permissions.** The MCP token inherits permissions from the admin who created it. Make sure the token has access to the relevant apps and requested data.

</Accordion>

<div id="h_access-and-permission-issues" />

<Accordion title="Access and permission issues">

If authentication succeeds but access still fails:

* MCP access might be restricted by your AppsFlyer admin.
* If you don't have access to Account & Profile settings, MCP access might be blocked.
* Contact your AppsFlyer admin to enable access.
* Make sure your user or token has access to the relevant apps and requested data.

</Accordion>

<Accordion title="Time zone and currency issues">

If AppsFlyer MCP returns data in UTC and USD, or in a time zone or currency you didn't expect:

**AppsFlyer MCP returns UTC and USD, but my app uses another time zone and currency**

AppsFlyer MCP doesn't read your app settings, so analytics data is returned in UTC and USD by default. Request the time zone and currency in your prompt, for example "in Asia/Kolkata and INR". Check the app's settings first to make sure your request matches them.

**I requested a time zone and currency, but the response shows UTC and USD**

Check the metadata block in the response. It lists the timezone and currency that were applied. The usual causes are:

* The query included apps with different time zones or currencies.
* The date range starts on or before the app's time zone switch date.

**Can I compare apps that use different currencies in one query?**

No. A query that mixes currencies returns USD. Query each app separately to get its local currency.

**Can I view data in any time zone, for example to match an ad network account set to UTC-7?**

No. The time zone must match the app's configuration.

</Accordion>

<div id="h_general-connection-checks" />

<Accordion title="General checks">

If the issue persists:

* Make sure your client supports MCP.
* Check whether network or firewall restrictions block the MCP endpoint.
* Confirm that the MCP URL is correct:

  ```text
  https://mcp.appsflyer.com/auth/mcp
  ```
* Try reconnecting from a new session or environment.

</Accordion>

<div data-zendesk-anchors="h_01K9CJ9WQ3JJSYWDMNJ5GP7N04=disclaimer h_01JY3G849QAT2GC714FR6CADH2=what-is-appsflyer-mcp h_set-up-appsflyer-mcp=set-up-appsflyer-mcp h_01KT8Y9JEJEZ26BRHK530JDB0D=note h_authentication-methods=authentication-methods h_browser-based-oauth-login=browser-based-oauth-login h_bearer-token-authentication=bearer-token-authentication h_set-up-by-client=set-up-by-client claude-ai-and-claude-desktop=h_claude-ai-and-claude-desktop h_01KT8Y9JEJQNXK3SZ7M0ETH5RN=note-1 h_set-up-claude-ai-and-desktop=set-up-claude-chat-and-cowork set-up-claude-ai-and-desktop=set-up-claude-chat-and-cowork h_test-claude-connection=test-the-claude-connection test-claude-connection=test-the-claude-connection h_01M09YV6XHR3DPYSHZA127XB50=note-5 claude-code=h_claude-code h_add-appsflyer-mcp-to-claude-code=add-appsflyer-mcp-to-claude-code cursor-ide=h_cursor-ide vs-code=h_vs-code chatgpt=h_chatgpt custom-gpt-available-for-all-packages-including-free-enterprise=add-the-appsflyer-custom-gpt mcp-in-chatgpt-supported-for-chatgpt-users-on-all-paid-plans=add-appsflyer-mcp-in-chatgpt h_01KT8Y9JEJ806MVHJACM0VNM0K=note-3 gemini-cli=h_gemini-cli h_add-appsflyer-mcp-to-gemini-cli=add-appsflyer-mcp-to-gemini-cli h_troubleshoot-gemini-cli-authentication=troubleshoot-gemini-cli-authentication copilot-cli=h_copilot-cli h_add-appsflyer-mcp-to-copilot-cli=add-appsflyer-mcp-to-copilot-cli third-party-and-self-hosted-platforms=h_third-party-and-self-hosted-platforms h_mcp-connection-details=mcp-connection-details h_01KT8Y9JEKZRB56RZJXMMN4WV0=note-4 h_example-use-cases=example-use-cases other-platforms=h_other-platforms use-multiple-accounts-or-agencies=h_use-multiple-accounts-or-agencies h_switch-between-accounts=switch-between-accounts-browser-based-oauth switch-between-accounts=switch-between-accounts-browser-based-oauth h_connect-multiple-accounts-simultaneously=connect-multiple-accounts-simultaneously-bearer-token connect-multiple-accounts-simultaneously=connect-multiple-accounts-simultaneously-bearer-token using-appsflyer-mcp=use-appsflyer-mcp h_01JY3G1ZEC5Q30KP49RAA7EHRS=use-appsflyer-mcp h_01JY3WMZ41HHQ4G13DGV8DPJMW=use-cases-and-prompts h_01JZHT6BA2NX8GXNV8675XNVWT=important h_01JY3WZE6G2WB6DCWV68G1T36D=analyze-performance h_01M09YV6XJ7AM6S502BT2A594T=note-5 analyze-web-performance=h_analyze-web-performance analyze-creative-performance=h_analyze-creative-performance analyze-incrementality-experiments=h_analyze-incrementality-experiments h_01K7P0A6V86FZ3YQTQ4N5JZ4ZX=analyze-skan-performance protect360-detection-analytics=h_protect360-detection-analytics h_protect360-fraud-composition=fraud-composition protect360-fraud-composition=fraud-composition h_protect360-concentration-by-source=concentration-by-source protect360-concentration-by-source=concentration-by-source h_protect360-biggest-movers=biggest-movers protect360-biggest-movers=biggest-movers h_protect360-validation-rules-outcomes=validation-rules-outcomes protect360-validation-rules-outcomes=validation-rules-outcomes h_protect360-tagged-detections=tagged-detections protect360-tagged-detections=tagged-detections h_protect360-attribution-spoofing=attribution-spoofing protect360-attribution-spoofing=attribution-spoofing h_01JY3VJEQMRDFAFTKZMPZ90RHP=onelink-management h_01JY3VJEQMXD32NSEE0E0FWG60=knowledge-base-and-developer-support h_01K01CE5NQ56HRT967F78ETKMS=apps-management automate-partner-integration-checks=h_automate-partner-integration-checks check-portfolio-integration-hygiene=h_check-portfolio-integration-hygiene check-configuration-consistency-across-apps=h_check-configuration-consistency-across-apps watch-for-new-integrations=h_watch-for-new-integrations verify-a-partner-before-launch=h_verify-a-partner-before-launch audit-forgotten-configurations=h_audit-forgotten-configurations break-down-integrations-by-partner-type=h_break-down-integrations-by-partner-type h_01K01CE5NQBW6AADMHEPBQQN7S=audiences-management h_01JY3VJEQNYKZ3Z724XM9JRWZF=feedback-tool h_01K9SHEQBWKK6AC0GD0YQVVJJ9=cost-configuration-integration h_01KGM1A7V6NB16A1Q07V5FQG2M=ad-revenue-integrations h_01K338G5KA09TESMNC6Z88RJCP=user-management-and-role-control h_01JZHTJ1FQMXX9GSAN31E8HAYF=other-information privacy-and-security=h_privacy-and-security h_data-processing=data-processing h_credentials=credentials h_permissions=permissions h_read-only-access=read-and-write-access read-only-access=read-and-write-access h_ai-provider-data-usage=ai-provider-data-usage h_certifications=certifications h_01K044H4H18ED75GYQWMPDRA4R=tool-mapping h_01K01DT8656BQM1GW0HDHXGCY2=traits-and-limitations h_troubleshoot-connection-issues=troubleshoot-connection-issues troubleshoot-browser-based-oauth-login=h_troubleshoot-browser-based-oauth-login troubleshoot-bearer-token-authentication=h_troubleshoot-bearer-token-authentication access-and-permission-issues=h_access-and-permission-issues general-connection-checks=h_general-connection-checks" />