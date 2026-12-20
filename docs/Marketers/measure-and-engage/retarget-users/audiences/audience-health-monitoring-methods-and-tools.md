---
title: 'Audience health monitoring: Methods and tools'
deprecated: false
hidden: false
metadata:
  robots: index
---
---
title: "Audience health monitoring: Methods and tools"
deprecated: false
hidden: false
metadata:
  robots: index
---

> **At a glance:** Monitor audience uploads across connected partners to keep campaign targeting up to date. Identify failed uploads and broken connections, and investigate their causes. Resolve issues to limit their impact on campaign spend. Use the Audiences API, AppsFlyer MCP, or the Monitor Audience Health agent in Agent Hub.

## About monitoring audience health

Audience health monitoring helps you verify that audiences reach your connected partners as intended. It also helps you find issues that can affect campaign targeting.

Audiences upload to connected partners on a recurring basis. If an upload fails or a partner connection breaks, campaigns can keep spending against outdated audience data. A new audience might not reach the partner at all. Finding these issues early helps you limit wasted spend and keep targeting accurate.

Checking every audience and connection manually isn't practical when you manage dozens of audiences across multiple partners. Audience health monitoring lets you:

* Detect failed uploads and broken partner connections soon after they happen.
* Understand the cause, using the error returned for each connection.
* Prioritize and resolve issues based on the affected connections and campaigns.

## Audience health data

All three monitoring methods use the same upload data. The data covers the audience and each of its partner connections.

| Level | Information | What it tells you |
| --- | --- | --- |
| Audience | Last upload status and time | Whether the latest upload of the audience succeeded, and when it ran. |
| Audience | Failed connections out of total connections | How much of the audience's delivery is affected. For example, two of four connections failed. |
| Audience | Audience size and upload size | Whether the number of users uploaded matches the audience size. A large gap can indicate a partial upload. |
| Audience | Number of connected partners and campaigns | How widely the audience is used, to help you prioritize fixes. |
| Audience | User who last updated the audience | Who to contact when investigating. |
| Connection | Partner and connection name | Which partner connection the upload was sent to. |
| Connection | Last upload status and time | Whether the latest upload to this connection succeeded, and when it ran. |
| Connection | Error message | Why the upload failed, when it did. |
| Connection | Last successful upload in the past seven days | How long the connection has been failing. If there was no successful upload in the past seven days, the partner is using stale data. |
| Connection | Upload size | How many users were sent. A size of 0 means no users reached the partner, even if the status is successful. |
| Connection | Split ratio | The share of the audience sent to this connection, when the audience is split. |

<Callout icon="far fa-circle-info" theme="info">

### Note

Audiences are calculated and uploaded daily. Checking more than once a day doesn't return new information.

</Callout>

## Choose a monitoring method

Choose a method based on how your team monitors audience uploads, investigates failures, and receives alerts. You can use each method on its own or combine them.

| Method | Best for | Requirements | Where to view results |
| --- | --- | --- | --- |
| Audiences API | Integrate upload statuses and error details into your existing business intelligence (BI) tools, dashboards, and monitoring systems. | Access to Audiences, an AppsFlyer API token, and development resources. | Your own systems. |
| AppsFlyer MCP [Beta] | Investigate upload failures on demand, prioritize fixes, and set up custom monitoring in natural language. | Access to Audiences and an AI tool, such as Claude or ChatGPT, connected to AppsFlyer MCP. | Your AI tool. Recurring alerts depend on the automation capabilities of the tool. |
| Monitor Audience Health agent in Agent Hub [Beta] | Receive scheduled failure alerts with recommended fixes, without manual status checks, code, or prompts. | Access to Audiences and Agent Hub. | Slack, email, or both. |

For example, you can receive a failure alert from the Agent Hub agent and investigate its cause with AppsFlyer MCP. You can then use the Audiences API to show upload statuses next to campaign performance in a shared dashboard.

You can also review upload statuses on the <Anchor target="_blank" href="https://hq1.appsflyer.com/audiences">Audiences main page</Anchor>.

<Accordion title="Monitor with the Audiences API">

Use the Audiences API to bring upload statuses and error details into the reports and systems your team already uses. For example, show audience upload statuses per partner next to campaign performance. This helps you identify activation issues and prioritize investigation.

Two endpoints return audience health information:

| Endpoint | Use it to | Health information returned |
| --- | --- | --- |
| <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/audience-external-active-audiences">Get active audiences for account</Anchor> | Get an account-wide view of all active audiences and find the ones with upload issues. | Per audience: Last upload status and time, failed and total connections, audience size and upload size, connected partners and campaigns. |
| <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_audience-audience-id-connections">List partner connections for audience</Anchor> | Get details for a specific audience to see which connections failed and why. | Per connection: Partner and connection name, last upload status and time, error message, last successful upload in the past seven days, upload size, split ratio. |

If you already use these endpoints, you don't need to build a new integration. The upload status and error information is added to the existing responses.

**To monitor audience health with the API:**

1. Call **Get active audiences for account** once a day.
2. Identify audiences whose last upload wasn't successful, or that have at least one failed connection.
3. For each of these audiences, call **List partner connections for audience** to get the failed connections and their error messages.
4. Show the results in your dashboard, or trigger an alert in your monitoring system.

For authentication, request structure, and the full list of response fields, see the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-2">Audience External API reference</Anchor>.

</Accordion>

<Accordion title="Monitor with AppsFlyer MCP [Beta]">

AppsFlyer MCP connects your AppsFlyer data to AI tools such as Claude and ChatGPT. Use natural language to query audience health across active audiences. You can identify failed connections and investigate error details without opening each audience individually.

You can use AppsFlyer MCP in two ways:

* **Investigate:** Check audience health on demand, identify the cause of failures, and prioritize issues based on affected connections and campaigns.
* **Automate:** Set up recurring checks and customized failure alerts in an AI tool that supports automation.

**Before you begin using AppsFlyer MCP**

Connect your AI tool to AppsFlyer MCP. Setup depends on the tool and the authentication method:

| Authentication method | Best for | Access duration |
| --- | --- | --- |
| Browser-based Open Authorization (OAuth) login | Quick questions and investigation in tools such as Claude and ChatGPT. | Seven days. After that, log in again. |
| Bearer token (MCP token) | Scheduled checks, automations, and background agents. Create the token in **Account menu** > **Security Center** > **AppsFlyer Tokens**. | Until you revoke the token. |

For setup steps for each tool, see <Anchor target="_blank" href="/marketers/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor>.

**Investigate audience health**

After your AI tool is connected, ask about your audiences. Ask follow-up questions to understand an error, prioritize fixes, or draft an update for your team.

| Goal | Example prompts |
| --- | --- |
| Check overall health | "Give me a full health summary of all my active audiences: status, size, and number of connections." |
| Find failures and their causes | "Which audiences failed to upload? For each, which connections failed, what was the error, and when was the last successful upload?"<br /><br />"Are any of my Meta audiences currently failing to upload?" |
| Find stale audiences | "Give me all audiences that had no successful upload in the last 7 days." |
| Verify that uploads are complete | "Which audiences or connections had an upload size of 0, even if the status shows success?"<br /><br />"For each audience, how many users were uploaded compared to the audience size?" |
| Compare partners | "Which partners have the highest failure rate across my audiences?" |
| Decide what to fix first | "Which failed audiences are connected to the most campaigns?" |

For more example prompts, see Audiences management in the <Anchor target="_blank" href="/marketers/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor> article.

**Set up a recurring alert**

Use this prompt to set up a scheduled check in an AI tool that supports recurring tasks and notifications.

**To set up a recurring alert:**

1. Copy the prompt into your AI tool.
2. Replace each placeholder in angle brackets with your own values.
3. Send the prompt and confirm the scheduled task that the AI tool creates.

```text
I want to set up a recurring scheduled job that monitors my AppsFlyer audience connections and sends me an alert whenever a connection fails to upload.

Here's the logic I want:
1. Call list_active_audiences to get all my active audiences.
2. Filter for any audiences where count_failed_connections > 0 OR audience_last_upload_status is not 'success'.
3. For each flagged audience, call get_audience_connections using its audience_id to get the connection-level detail.
4. From the connections, collect all where integration_last_upload_status indicates failure.
5. For each failed connection, include in the alert:
   - Audience name
   - Partner name and integration name
   - Error message (integration_last_upload_error_message)
   - Time of last failed upload
   - Last successful upload in the past 7 days (if the value is 'over 7 days', display "No successful upload in the last 7 days")
6. If failures are found, send an alert to <Slack channel or email address>. If no failures are found, do nothing.

Format the alert like this:
Audience upload failures detected

For each failure:
- Audience: <audience name>
- Partner: <partner> | Integration: <integration name>
- Error: <error message>
- Last failed: <timestamp>
- Last success (7d): <timestamp or "No successful upload in the last 7 days">

Include this link in the alert: https://hq1.appsflyer.com/audiences

Run this <every day at 9am>.
```

**To customize the alert:**

Add any of the following to the prompt:

* **Scope:** "Only check audiences for app ID `<app ID>`" or "Only alert me about failures on `<partner>`."
* **Threshold:** "Only alert if the same connection has had no successful upload in the past 7 days."
* **Impact:** "For each failing audience, include how many connections failed out of the total, and the number of connected campaigns."
* **Partial uploads:** "Flag any audience where the upload size is more than 20% smaller than the audience size."
* **Empty uploads:** "Flag any connection where the upload size is 0, even if the status shows success."
* **Ownership:** "Include the user who last updated each failing audience."

</Accordion>

<Accordion title="Monitor with the Agent Hub agent [Beta]">

The Monitor Audience Health agent in Agent Hub checks audience uploads on a schedule and sends failure notifications to Slack or email. You can monitor selected apps and media sources without manually reviewing upload statuses or writing code or prompts. Alerts include error details and recommended fixes to help you resolve issues.

**How the agent works**

On each run, the Monitor Audience Health agent reviews the upload statuses of all active audiences over the past seven days, for the apps and media sources you selected. It then sends an alert that includes:

* The new failures, with the affected audiences and connections by name.
* The reason for each failure, in plain language.
* A recommended fix.
* A link to the audience or connection in AppsFlyer that needs attention.

The agent also sends a message when it finds no new failures, or when you have no active audiences, so you know the check ran.

**Before you set up the agent**

Before you set up the Monitor Audience Health agent, make sure that:

* Your account has access to Audiences and Agent Hub.
* For Slack alerts, you create a dedicated Slack channel and add the **AppsFlyer Agent Hub** Slack app to it.
* For email alerts, recipients are AppsFlyer users in your account. You can add up to five email addresses.

**To set up the Monitor Audience Health agent:**

1. In AppsFlyer, from the side menu, select **Agent Hub**.
2. In the **My Agents** tab, select the **Monitor Audience Health** agent.
3. Select the apps to monitor.
4. Select the media sources to monitor. By default, all media sources are monitored.
5. Select where to receive alerts: Slack, email, or both.
6. Set the run schedule.
7. Deploy the agent.

The agent appears under **My Agents**. The first check runs according to the schedule you set.

**Manage the agent and review runs**

From the agent card in **My Agents**, you can:

* See the status of the latest run.
* Run the agent now.
* Edit the agent configuration.
* Delete the agent.

In the **Activity** tab, review completed runs and their results.

For more information about setting up and managing agents, see <Anchor target="_blank" href="/marketers/docs/beta-agent-hub-overview">Agent Hub overview</Anchor>.

</Accordion>

## Fix upload issues

The error message for a failed connection describes the cause. These are the most common causes and their fixes:

| Cause | What it means | Fix |
| --- | --- | --- |
| Credentials error | AppsFlyer can't access the partner account. For example, the login expired or permissions changed. All audiences that use the connection are affected. | In Audiences, go to **Connections**, check the credentials, and reconnect. One reconnection restores all audiences that use the connection. |
| Audience not found at partner | The audience no longer exists on the partner side. For example, it was deleted in the partner's ad platform. Reconnecting doesn't restore it. | Connect the audience to the partner again to recreate it. |
| Upload size of 0 | The audience has no users to send. | Review the audience rules. |

When several audiences fail, start with the ones connected to the most active campaigns.

## Traits and limitations

| Trait | Description |
| --- | --- |
| Upload frequency | Audiences are calculated and uploaded daily. Checking more than once a day doesn't return new information. |
| Beta | AppsFlyer MCP and the Monitor Audience Health agent in Agent Hub are in beta. |
| Read-only queries | Audience health queries in AppsFlyer MCP are currently read-only. To fix an issue, make the change in AppsFlyer. |
| Permissions | AppsFlyer MCP uses your existing AppsFlyer permissions. You see only audiences for apps you have access to. |
| Recurring checks and authentication | Recurring checks and notifications depend on the automation capabilities of your AI tool. For scheduled and non-interactive workflows, use bearer token authentication. Browser-based OAuth login lasts seven days. |
| Accounts | AppsFlyer MCP connects to one AppsFlyer account at a time. |
| Rate limit | The rate limit for Audiences tools is 350 requests per minute. |
| Last successful upload | The last successful upload is reported for the past seven days only. |
| Agent Hub agent requirements | The account must have access to Audiences and Agent Hub. Slack alerts need a dedicated channel with the AppsFlyer Agent Hub Slack app added. Email recipients must be AppsFlyer users in your account, up to five addresses. |

## See also

* <Anchor target="_blank" href="/marketers/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor>: Setup, authentication, supported tools, and limitations.
* <Anchor target="_blank" href="/marketers/docs/beta-agent-hub-overview">Agent Hub overview</Anchor>: Agent setup, delivery channels, and run history.
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/audience-external-active-audiences">Get active audiences for account</Anchor> and <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get_audience-audience-id-connections">List partner connections for audience</Anchor>: API reference.