---
title: Onboard Web Performance Measurement
metadata:
  keywords:
    - Attribution
    - Agencies
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T19:35:31Z'
  edited_at: '2026-11-24T13:04:59Z'
  id: 43529798016401
  locale: en-us
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/43529798016401-Onboard-Web-Performance-Measurement
---
> **At a glance:** Follow the onboarding instructions in this guide to set up Web Performance Measurement. Once set up, you can measure and attribute website visits and web events to marketing sources, understand what drives meaningful website outcomes, and support cross-platform measurement.

<div id="about-web-performance-measurement" />

## About Web Performance Measurement

Web Performance Measurement helps you connect what happens on your website, such as visits and web events, to the marketing sources that drove them. In other words, it shows you which media sources and campaigns bring users to your site and influence what they do next, so you can measure performance and optimize ROI.

<div id="create-a-web-app-in-appsflyer" />

### Create a web app in AppsFlyer

<Embed title="Onboard Web Performance Measurement" typeOfEmbed="youtube" url="https://www.youtube.com/embed/MOn_UsirYCU" providerUrl="https://www.youtube.com" />

<div id="set-up-network-integrations-postbacks-and-cost-measurement" />

### Set up network integrations, postbacks, and cost measurement

<Embed title="Onboard Web Performance Measurement" typeOfEmbed="youtube" url="https://www.youtube.com/embed/-sYIv3YQEwo" providerUrl="https://www.youtube.com" />

To start measuring website visits and web events in AppsFlyer, follow the onboarding steps in the Web Performance Measurement setup checklist below.

<div id="web-performance-measurement-setup-checklist" />

## Web Performance Measurement setup checklist

Use the table below to complete the key setup tasks, who needs to do what, and in what order, to start collecting web visits and web events in AppsFlyer.

Start by creating and configuring your web app. Then implement and validate data collection, connect your marketing sources, and run a health check before using the data for campaign decisions.

| Task | Actions required | Where to learn | Who’s involved |
| --- | --- | --- | --- |
| 1. Create a web app | **To create the app:**<ol><li>In **My Apps**, click **Add app**, and select **Website**.</li><li>Enter your website details.</li><li>Set the reporting **Timezone** and **Currency**.</li></ol>**To get your Web SDK ID:**<ol><li>Open the **App settings** page.</li><li>Copy the **Web SDK ID** and share it with your developer.</li></ol> | <ul><li><Anchor target="_blank" href="/marketers/docs/adding-an-app-to-appsflyer#web">Configure the web app settings</Anchor></li><li><Anchor target="_blank" href="https://www.youtube.com/watch?v=MOn_UsirYCU">Watch: Create a web app in AppsFlyer</Anchor></li></ul> | Marketer |
| 2. Configure the web app attribution settings | In the **App settings** page, configure the web app attribution settings, such as lookback windows and the user acquisition events.  <br />  <br />Also review the re-engagement settings and excluded domains.  <br />  <br />To use a custom user acquisition event, return to this setting after AppsFlyer receives the event from your website. | <ul><li><Anchor target="_blank" href="/marketers/docs/configure-web-performance-measurement-settings">Configure the web app attribution settings</Anchor></li></ul> | Marketer |
| 3. (Optional) Create a product line for cross-platform measurement | Group your website and related apps in a product line, or add your web app to an existing product line. To connect identified customer journeys, send the same customer user ID (CUID) across the website and apps. Skip this step if you need only standalone website reporting. | <ul><li><Anchor target="_blank" href="/marketers/docs/product-line-group-apps-for-cross-platform-attribution">Create a product line</Anchor></li></ul> | Marketer / Developer |
| 4. Choose how to send web data and implement data collection | Use the Web SDK, the server-to-server (S2S) API, or both. Use the S2S API alongside the Web SDK to increase measurement coverage and enrich event data, or on its own for a fully server-side integration. Agree on the customer actions to measure, including the user acquisition event, revenue events, and relevant properties. | <ul><li><Anchor target="_blank" href="/marketers/docs/integrate-appsflyer-web-sdk">Integrate the Web SDK into your website</Anchor></li><li><Anchor target="_blank" href="/marketers/docs/server-to-server-s2s-api-for-web-performance-measurement">Set up the S2S API for Web Performance Measurement</Anchor></li></ul> | Marketer / Developer / Business intelligence (BI) engineer |
| 5. Validate your Web SDK implementation | **If you use the Web SDK:**<ol><li>Go to **Settings** > **SDK Integration Tests** > **Web SDK Test**.</li><li>Run a test to verify page loads, events, identity calls, and event properties.</li></ol>Repeat the test after you change your implementation. | <ul><li><Anchor target="_blank" href="/marketers/docs/use-the-web-sdk-test-page">Test your Web SDK integration</Anchor></li></ul> | Developer / Marketer |
| 6. Create URLs for Web Performance Measurement | Create URLs using the correct attribution parameters to get the most accurate and granular attribution results. Then apply them to the landing page URLs in your campaigns. | <ul><li><Anchor target="_blank" href="/marketers/docs/choose-attribution-parameters-for-landing-page-urls">Choose attribution parameters for landing page URLs</Anchor></li></ul> | Marketer |
| 7. Set up integration with supported partners | Activate the partners and map the website events you want each partner to receive as postbacks. | <ul><li><Anchor target="_blank" href="/marketers/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Set up web postbacks</Anchor></li></ul> | Marketer |
| 8. Measure the cost of website campaigns<br /><br />**(For ROI360 only)** | Connect your website app to the supported networks in Cost settings to collect cost, clicks, and impressions. | <ul><li><Anchor target="_blank" href="/marketers/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Set up web cost measurement</Anchor></li></ul> | Marketer / BI engineer |
| 9. Run the Web health check agent | **To run the Web health check agent:**<ol><li>In **Agent Hub**, configure and run the **Web health check** agent for your web app.</li><li>Review its findings and recommended fixes.</li><li>Resolve the relevant issues and rerun the agent to verify your changes.</li></ol>Use recurring checks to monitor your setup over time. | <ul><li><Anchor target="_blank" href="/marketers/docs/beta-agent-hub-overview#h_01M3PDTFQEP2RQW39AD8127J19">Web health check in Agent Hub</Anchor></li></ul> | Marketer / Developer |
| 10. View website performance in My Dashboards | In **My Dashboards**, select the **Web Performance Measurement** template to analyze website performance. For cross-platform reporting, use the **Cross-Platform** dashboard with your product line. | <ul><li><Anchor target="_blank" href="/marketers/docs/my-dashboards#web-attribution-in-the-cross-platform-dashboard">Use My Dashboards</Anchor></li></ul> | Marketer |
| 11. (Optional) Explore website performance with AI | Analyze your website data using the **AI Assistant** in AppsFlyer, or your preferred AI tool connected through AppsFlyer MCP. This requires access to the AI Assistant or MCP. | <ul><li><Anchor target="_blank" href="/marketers/docs/ai-assistant">Use the AI Assistant</Anchor></li><li><Anchor target="_blank" href="/marketers/docs/beta-appsflyer-mcp">Set up AppsFlyer MCP</Anchor></li></ul> | Marketer / Analyst |
| 12. (Optional) Export Web Performance Measurement data from Data Locker | Configure **Data Locker** for Web Performance Measurement raw-data reports so business intelligence and analytics teams can analyze web journeys. | <ul><li><Anchor target="_blank" href="/marketers/docs/export-web-performance-measurement-report-data-from-data-locker">Export Web Performance Measurement data from Data Locker</Anchor></li></ul> | Marketer / BI engineer |

<div data-zendesk-anchors="about-appsflyer-web-attribution=about-web-performance-measurement h_01KGN43TYPKCQ7H3SRRHHPT387=about-web-performance-measurement how-to-create-a-web-app-in-appsflyer=create-a-web-app-in-appsflyer h_01KVSNN9H462X8DVYBS6TJ8JXQ=create-a-web-app-in-appsflyer how-to-set-up-network-integrations-postbacks-and-cost-measurement=set-up-network-integrations-postbacks-and-cost-measurement h_01KVSNSSZ7QY090JVWVTRF88ND=set-up-network-integrations-postbacks-and-cost-measurement appsflyer-web-attribution-setup-checklist=web-performance-measurement-setup-checklist h_01KGN43TYP1EV5KFQ37FC4SM0C=web-performance-measurement-setup-checklist" />
