---
title: '[Beta] Creative Optimization with AppsFlyer MCP'
deprecated: false
hidden: false
metadata:
  keywords:
    - Beta feature
    - Marketers
    - Creative Optimization
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Creative Optimization
    - pm-amit-strul
  created_at: '2026-11-18T13:26:52Z'
  edited_at: '2026-12-03T12:56:34Z'
  id: 53150478996497
  locale: en-us
  section: Creative Optimization
  section_id: 4419063475217
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/53150478996497--Beta-Creative-Optimization-with-AppsFlyer-MCP
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** Use AppsFlyer MCP to access and analyze Creative Optimization data directly from your connected AI tool using natural language. Compare creative performance, identify trends, retrieve creative assets, and use compatible AI tools to create reports and automate recurring analysis.

<Embed title="[Beta] Creative Optimization with AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

<div id="note" />

> 📘 **Note**
>
> **Success story:** <Anchor target="_blank" href="https://www.appsflyer.com/customers/exmox/">exmox Saves 40 Hours a Week With Creative MCP</Anchor>


<div id="overview" />

## Overview

AppsFlyer MCP lets you analyze Creative Optimization data across media sources, campaigns, and apps without manually opening dashboards or exporting reports. You can retrieve performance metrics, compare creative attributes, analyze in-app events, and identify top-performing creatives or potential creative fatigue.

Creative Optimization is available through your existing AppsFlyer MCP connection. You don't need to set up another connection.

<div id="key-features" />

## Key features

With Creative Optimization in AppsFlyer MCP, you can:

* **Analyze creative performance:** Retrieve metrics such as spend, installs, cost per install (CPI), return on ad spend (ROAS), retention, and revenue.
* **Analyze in-app events:** Compare creative performance by events such as purchases, registrations, and level completions.
* **Compare creative attributes:** Break down results by creative name, type, size, duration, orientation, age, and end card.
* **Access creative assets:** Retrieve creative asset links alongside performance data.
* **Identify performance trends:** Compare results over time to identify top-performing creatives and potential creative fatigue.
* **Create reports:** Use compatible AI tools to create reports with performance metrics, creative previews, and charts.
* **Automate analysis:** Use scheduling and automation features in compatible AI platforms to create recurring reports or alerts.

<div id="prerequisites" />

## Prerequisites

Make sure that:

* Your account has an active Creative Optimization subscription.
* The relevant media sources are connected to Creative Optimization.
* Your AI tool is connected to AppsFlyer MCP. For details, see <Anchor target="_blank" href="/marketers/ja/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor>.
* Your AppsFlyer user has permission to access the apps you want to analyze.

<div id="analyze-creative-performance" />

## Analyze creative performance

You can use AppsFlyer MCP to access and analyze Creative Optimization data directly from your connected AI tool using natural language. After your AI tool is connected to AppsFlyer MCP, enter a prompt that describes the data you want to retrieve. The AI tool uses `get_creative_performance` to retrieve the relevant Creative Optimization data.

<div id="examples-of-use-cases-and-prompts" />

## Examples of use cases and prompts

| Use case | Description | Example prompt | Expected AI response |
| --- | --- | --- | --- |
| Identify top-performing creatives | Rank creatives by performance metrics to identify those generating the best results. | "What were my top-performing creatives by D30 ROAS last month for Mypets.android.com?" | A ranked list of creatives by D30 ROAS, including spend and installs. |
| Identify top-performing creatives | Rank creatives by performance metrics to identify those generating the best results. | "Show my top five creatives by D7 revenue, including creative asset links." | The five highest-performing creatives by D7 revenue, with links to their assets. |
| Compare creative formats and attributes | Compare performance across creative types and attributes to identify differences in results. | "Which creative type had the lowest CPI in the US last quarter?" | A comparison of CPI by creative type. |
| Compare creative formats and attributes | Compare performance across creative types and attributes to identify differences in results. | "Which video end cards generated the highest retention, broken down by creative age?" | A comparison of retention by end card and creative age. |
| Identify creative fatigue | Analyze changes in performance over time to identify creatives showing signs of declining effectiveness. | "Show Meta creatives that have been running for more than two weeks and have declining ROAS." | A list of matching creatives with their ROAS trends. |
| Analyze in-app events | Compare creative performance using in-app events relevant to your business. | "Which creatives generated the most first deposits last month, and what was the cost per first deposit?" | A breakdown of first deposits and cost per event by creative. |
| Evaluate newly launched creatives | Compare recently launched creatives against historical performance. | "Which creatives were first seen in the last 14 days and have at least $200 in spend? Compare their CPI and ROAS with my account average." | A performance comparison of matching creatives against the requested benchmark. |
| Compare similar creatives | Compare creatives within the same similarity group to evaluate variations. | "Show creatives in the same similarity group and compare their ROAS." | A comparison of ROAS across creatives in the same similarity group. |

<div id="note-1" />

> 📘 **Note**
>
> Specify the exact in-app event name configured in AppsFlyer, such as `af_purchase`. Each query supports up to five in-app events.

<div id="create-reports" />

## Create reports

You can use compatible AI tools to create reports from Creative Optimization data retrieved through AppsFlyer MCP.

<div id="creative-performance-report-html" />

### Creative performance report (HTML)

**To create an HTML creative performance report with performance metrics, creative asset links, charts, and comparisons, use the following prompt:**

**Example prompt:** Create an HTML creative performance report for the last 30 days. Include the top 10 and bottom 10 creatives by D7 ROAS, identify declining performance using CPI and IPM trends, and include creative previews and recommended optimization opportunities.

**What the report can include**

| Section | Description |
| --- | --- |
| Performance overview | Spend, installs, CPI, click-through rate (CTR), installs per mille (IPM), and D7 ROAS |
| Top and bottom performers | Creatives ranked by selected performance metrics |
| Creative previews | Links to creative assets |
| Performance comparison | Charts comparing performance metrics |
| Media source comparison | Performance of the same creative across media sources |
| Performance trends | Changes in CPI, ROAS, and other metrics over time |

To modify a report, enter a follow-up prompt. For example:

* "Add a separate section for playable creatives."
* "Compare this month's results with last month's results."

<div id="note-2" />

> 📘 **Note**
>
> Report layout, visualizations, export options, and sharing capabilities depend on the connected AI tool. AppsFlyer MCP provides the data used to create the report.

<div id="weekly-creative-performance-report" />

### Weekly creative performance report

**To schedule a recurring report that compares creative performance across periods, use the following prompt:**

**Example prompt:** Every Monday, analyze creative performance for `<app_name>` over the previous seven days. Include creatives with at least $200 in spend. Show the top five and bottom five creatives by D7 ROAS, including spend, CPI, CTR, IPM, and creative asset links. Highlight creatives with increasing CPI and declining IPM compared with the previous period.

<div id="creative-fatigue-alert" />

### Creative fatigue alert

Identify creatives showing signs of declining performance.

**Example prompt:** Check the top 10 creatives by spend for `<app_name>`. Identify creatives with a CPI increase of at least 15% and declining IPM compared with their earlier performance. Include the creative name, format, age, performance trend, and asset link.

<div id="note-3" />

> 📘 **Note**
>
> Your connected AI platform and its integrations manage scheduling, condition-based monitoring, notifications, and delivery through services such as email or Slack. AppsFlyer MCP doesn't manage these features. Availability and configuration depend on the platform.

<div id="tips-for-better-results" />

## Tips for better results

To get more relevant results:

* **Specify an app and date range:** Include the app ID and the period you want to analyze.
* **Apply filters:** Narrow results by media source, campaign, country, or other supported dimensions.
* **Set minimum thresholds:** Specify minimum spend or install thresholds to focus on creatives with sufficient performance data.
* **Request creative asset links:** Include asset links when you want to view creatives alongside their performance metrics.
* **Use exact event names:** Specify the event name configured in AppsFlyer when analyzing in-app events.

<div id="traits-and-limitations" />

## Traits and limitations

| Trait | Description |
| --- | --- |
| Row limit | Each request returns up to 300 rows. AppsFlyer MCP doesn't support pagination. To get more targeted results, narrow the date range or apply filters. |
| In-app events | Each query supports up to five in-app events. You must enter the exact event names. |
| Permissions | You can access only the apps and data that your existing AppsFlyer permissions allow. |
| Report creation | Report formats and visualizations depend on the connected AI tool. |
| Automation | Scheduling, alerts, and delivery depend on the connected AI platform and its integrations. |
| MCP access | An account admin can turn off MCP under **Account & Profile** > **AI capabilities**. |

<div id="troubleshooting" />

## Troubleshooting

<Accordion title="Why do I see a 'Creative Optimization subscription required' message?">

Your account doesn't have access to Creative Optimization. Contact your AppsFlyer CSM or account manager for more information.

</Accordion>

<Accordion title="Why does the AI tool return no creative performance data?">

Verify that:

* The relevant media source is connected to Creative Optimization.
* Your AppsFlyer user has access to the app.
* Performance data is available for the selected date range.

</Accordion>

<Accordion title="Why does the AI tool return fewer results than I expected?">

Each request returns up to 300 rows. Narrow the date range or apply additional filters.

</Accordion>

<Accordion title="Why can't my AI tool connect to AppsFlyer MCP?">

See <Anchor target="_blank" href="/marketers/ja/docs/beta-appsflyer-mcp">AppsFlyer MCP troubleshooting</Anchor>.

</Accordion>

<div id="related-articles" />

## Related articles

* <Anchor target="_blank" href="/marketers/ja/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor>
* <Anchor target="_blank" href="/marketers/ja/docs/creative-optimization-guide">Creative Optimization guide</Anchor>
* Creative Optimization onboarding guide
* Creative Optimization Overview dashboard
* Creative Optimization partner integrations

<div data-zendesk-anchors="h_01M7QDDCGVS7E9TK7VS4ERJSQN=overview h_01M8XSQ93FERS67VJ56259SAN8=overview h_01M7QDDCGV2P8M2S73RYE70MX0=key-features h_01M7QDDCGV1Y4VW3NRX6W34AXS=prerequisites h_01M7QDDCGVWZ233HK6P8Z38FNV=analyze-creative-performance h_01M7QDDCGVZAK0H4AJ945YZS47=examples-of-use-cases-and-prompts h_01M7QDDCGVVP10Q8JCE90P1ZCS=create-reports h_01M7QDDCGVRBRDWDTS991XS5BF=creative-performance-report-html h_01M7QDDCGVEPK2WQZDXSWYBM5M=weekly-creative-performance-report h_01M7QDDCGVQYG9VTZVZNK0RHRR=creative-fatigue-alert h_01M7QDDCGVPXKX4CDD63R752QF=tips-for-better-results h_01M7QDDCGVGZ4XY7CQP24H6GG5=traits-and-limitations h_01M7QDDCGVT0ZYB0EXAZ4RPYX9=troubleshooting h_01M7QDDCGV7FHX90GHRG2JE8WN=related-articles" />
