---
title: Cross-platform in My Dashboards
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shani-elkabetz
    - Marketers
    - Cross-Platform Measurement
  created_at: '2026-12-08T08:41:03Z'
  edited_at: '2026-12-09T10:18:28Z'
  id: 53843826261393
  locale: en-us
  section: Overview
  section_id: 15323084579345
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/53843826261393-Cross-platform-in-My-Dashboards
---
> **At a glance:** Measure your customers across mobile, web, CTV, PC, and console in My Dashboards, and see how they move between platforms. Use this guide to set up cross-platform measurement, read the cross-platform dashboard, and create the Journeys widget.

<div id="about-cross-platform-in-my-dashboards" />

## About cross-platform in My Dashboards

Cross-platform measurement in My Dashboards links a customer's activity across mobile, web, CTV, PC, and console. AppsFlyer uses the Customer User ID (CUID) to recognize the same customer on each platform. You see the full path, from the first ad engagement to what the customer does next, and you attribute results to the campaign that brought them in.

Traditionally, attribution has been device-centric. It associates events and conversions with individual devices. With the cross-platform model, attribution is user-based. AppsFlyer unifies a customer's interactions across devices and platforms using a single identifier, the CUID. This gives you a clearer view of the user journey, more accurate attribution, and better-informed marketing decisions.

Because AppsFlyer measures at the user level, it also adds up revenue from every platform into one complete user LTV. You can compare your acquisition cost to the full value of a customer, not only the revenue on the platform where you acquired them.

Cross-platform data requires a product line and an opt-in to cross-platform attribution. See [Set up cross-platform measurement](#set-up-cross-platform-measurement).

<div id="how-cross-platform-measurement-works" />

## How cross-platform measurement works

These concepts apply to every cross-platform widget in My Dashboards.

| Concept | Description |
| --- | --- |
| Product line | A group of platform-specific apps that belong to a single brand. AppsFlyer calculates all cross-platform data within a product line. |
| CUID | The Customer User ID that AppsFlyer uses to connect events from the same customer across platforms. User acquisitions and Platform activations count distinct CUIDs only. Other cross-platform metrics that report unique users use the CUID when it's available. When the CUID is missing, they use the AppsFlyer ID. |
| Acquisition date | The date of the customer's first acquisition in the product line, on any platform. In cross-platform views, cohorts are based on this date. |
| Attribution source | The media source of the customer's first acquisition in the product line, on any platform. It can be paid or organic. AppsFlyer attributes all later events of the same CUID in the product line to this source. |
| Complete user LTV | The sum of all revenue events from all platforms in the product line, including mobile apps, web, PC, and console, for each user. See [Complete user LTV across platforms](#complete-user-ltv-across-platforms). |
| Inactivity restoration window | The period of inactivity after which AppsFlyer treats a returning customer as newly acquired. If you turned on re-engagement, AppsFlyer treats the customer as re-engaged instead. You can set the window from 14 to 390 days. The default is 90 days. |

<div id="complete-user-ltv-across-platforms" />

## Complete user LTV across platforms

Cross-platform measurement calculates LTV at the user level. AppsFlyer adds up all revenue events from all platforms in the product line, including mobile apps, web, PC, and console. The result is the complete user LTV across all platforms.

Use the complete LTV to understand your unit economics. Compare your customer acquisition cost (CAC) to the full value of the customer, not only to the revenue on the platform where you acquired them.

For example, a customer installs your mobile app after a Meta ad, makes a purchase in the app, and later subscribes on your website. Cross-platform measurement adds both revenue events to the same user's LTV. In the User acquisition view, AppsFlyer attributes the total to the media source that acquired the user.

<div id="why-numbers-differ-from-platform-level-dashboards" />

## Why numbers differ from platform-level dashboards

Cross-platform widgets measure at the user level, using the CUID. Platform-level dashboards count installs and platforms as separate users. As a result, the numbers in the two types of dashboards can differ.

For example, a customer engages with your brand on both your mobile app and your website:

| Dashboard | How AppsFlyer counts the customer |
| --- | --- |
| Platform-level | One user on mobile and one user on web. |
| Cross-platform | One user, with two activated platforms. |

The two types of dashboards also differ in the following ways:

| Difference | Platform-level dashboards | Cross-platform widgets |
| --- | --- | --- |
| Unit counted | Installs or platforms | Users, identified by CUID |
| Users on multiple platforms | Counted once per platform | Counted once |
| LTV | Revenue on one platform | Revenue from all platforms |
| Events without a CUID | Included | Depends on the metric. See the CUID description in [How cross-platform measurement works](#how-cross-platform-measurement-works). |

For the differences in attribution logic and attribution date, see <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">User-based cross-platform attribution</Anchor>.

<div id="set-up-cross-platform-measurement" />

## Set up cross-platform measurement

Before you can see cross-platform data in My Dashboards, complete the following in AppsFlyer and in your app code.

**To set up cross-platform measurement:**

1. In AppsFlyer, assign your apps to a product line. See <Anchor target="_blank" href="/marketers/es/docs/product-line-group-apps-for-cross-platform-attribution#how-to-set-up-a-product-line">Product Line: Group apps for cross-platform attribution</Anchor>.
2. Opt in to cross-platform attribution.
3. To measure re-engagement across platforms, opt in to cross-platform re-engagement attribution. See <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-re-engagement-attribution">Cross-platform re-engagement attribution</Anchor>.
4. Set the inactivity restoration window, from 14 to 390 days. The default is 90 days.
5. Configure the AppsFlyer SDK in your apps to send events with the CUID. You can also send CUIDs through a server-to-server (S2S) integration. For developer instructions, see <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/set-customer-user-id">Set Customer User ID</Anchor>. For SDK requirements, see <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">User-based cross-platform attribution</Anchor>.

<div id="view-cross-platform-data-in-my-dashboards" />

## View cross-platform data in My Dashboards

**To view cross-platform data:**

1. In AppsFlyer, go to **My Dashboards**.
2. Select the **Cross-platform** template, or create a custom dashboard.
3. In the top bar, select the **Product line**, **View type**, **Date range**, and any other filters.

<div id="note" />

> 📘 **Note**
>
> When you add a metric to a dashboard, select a cross-platform attribution method. The metric then reflects user-based attribution instead of device-based attribution.

<div id="note-1" />

> 📘 **Note**
>
> Data is available from November 1, 2025, or from the date you create your product line and opt in to cross-platform attribution.

<div id="view-types" />

### View types

Cross-platform dashboards support the following view types:

| View type | What it shows |
| --- | --- |
| Unified | Data under the last-touch media source that brought the customer, according to AppsFlyer double attribution rules. Includes user acquisition and re-engagement. |
| User acquisition | Data attributed to the user acquisition media source, including LTV that occurs during re-engagement windows. In cross-platform views, the attribution date is the customer's first acquisition date across platforms. |

<div id="cross-platform-dimensions" />

### Cross-platform dimensions

All metrics in My Dashboards can be used with cross-platform attribution. The following dimensions apply to cross-platform attribution only:

| Dimension | Description |
| --- | --- |
| Platform | The platform the app runs on, such as Android, iOS, Samsung, LG, or Roku. |
| Platform group | A group of platforms. For example, the mobile platform group includes Android and iOS. The CTV platform group includes Roku, Samsung, LG, and others. See the <Anchor target="_blank" href="/marketers/es/docs/ctv-pc-and-console-platform-attribution-concepts#supported-platforms">full list of supported CTV and gaming devices</Anchor>. |
| Product line | A group of platform-specific apps that belong to a single brand. See <Anchor target="_blank" href="/marketers/es/docs/product-line-group-apps-for-cross-platform-attribution">Product Line: Group apps for cross-platform attribution</Anchor>. |

<div id="widgets-in-the-cross-platform-template" />

### Widgets in the Cross-platform template

By default, the Cross-platform template includes the following widgets. You can add, change, or remove widgets. For full metric definitions, see the Metrics table in <Anchor target="_blank" href="/marketers/es/docs/my-dashboards">My Dashboards</Anchor>.

| Widget | What it shows |
| --- | --- |
| User acquisitions | The number of distinct CUIDs whose first acquisition falls within the selected date range, deduplicated across platforms. |
| Platform activations | The total number of new platform groups whose cross-platform attribution occurred in the selected date range, summed across users. For each CUID, AppsFlyer counts each platform group at most once. |
| ROAS Day 30 | Return on ad spend, measured 30 days after the user's attribution date. |
| Total revenue Day 30 | Total revenue generated within 30 days after the attribution date. |
| ARPU Day 30 | Average revenue per user over 30 days after the attribution date. |
| Cost | Total advertising spend attributed to user acquisitions during the selected date range. |
| User acquisitions by Platform group | The total number of new users acquired in the selected attribution range, by platform group. |
| Total revenue Day 30 by Platform group | Total revenue Day 30 reported in the selected attribution range, by platform group. |
| Platform activations by Platform group | The total number of new platform groups activated, summed across users, by platform group. |
| User acquisition by App and Source | The total number of new users acquired in the selected attribution range, by app and source (organic and non-organic). |
| Re-engagements | The total number of eligible cross-platform re-engagement conversions, attributed to the media source that brought an existing user back, across platforms, within the selected date range. |

<div id="note-2" />

> 📘 **Note**
>
> When cross-platform re-engagement attribution is on, dashboard results can reflect both the original acquisition source and the media source credited with cross-platform re-engagement. This depends on the selected metric, widget, and attribution context.

<div id="web-attribution-in-the-cross-platform-dashboard" />

### Web attribution in the cross-platform dashboard

Web sessions and events are included in the cross-platform dashboard when your web app is part of a product line with cross-platform attribution turned on. AppsFlyer stitches web activity together with mobile, CTV, PC, and console activity using the CUID. You see the full user journey instead of the web visit in isolation.

Keep the following in mind when you analyze web data in this dashboard:

* **CUID drives user-level metrics.** Without a CUID on web in-app events, AppsFlyer doesn't count that activity in User acquisitions or Platform activations. Revenue and event metrics still appear regardless of CUID.
* **Events before a custom user acquisition event are excluded from cohorts.** If you set a custom user acquisition event instead of the default first visit, web events that happen before that event are classified as `PRE_USER_ACQUISITION`. AppsFlyer excludes them from cohort metrics, because cohorts are based on the acquisition date.
* **Results can differ from the standalone Web Attribution report.** After AppsFlyer stitches web activity into the full cross-platform picture, attribution can shift compared to the <Anchor target="_blank" href="/marketers/es/docs/export-web-performance-measurement-report-data-from-data-locker">Web Attribution report</Anchor>.
* **Check each metric's attribution method.** Metrics labeled **Classic** reflect device-level or platform-level attribution, not the cross-platform (CUID-based) view. Select **Cross-platform** to see web data stitched into the unified user journey.

<div id="cross-platform-capabilities-in-my-dashboards" />

## Cross-platform capabilities in My Dashboards

My Dashboards offers the following cross-platform capabilities:

| Capability | What it answers | Where to find it |
| --- | --- | --- |
| Cross-platform template | How do campaigns perform across all platforms in the product line? | Create a dashboard from the **Cross-platform** template. |
| Platform comparison | How does performance compare between mobile, web, CTV, PC, and console? | Group widgets by **Platform** and compare platforms side by side. |
| Re-engagement measurement | Which campaigns bring customers back and drive conversions on other platforms? | Available when cross-platform re-engagement attribution is on. |
| Journeys widget | Where do customers come from, and where do they go next across platforms? | See [Journeys widget](#journeys-widget). |

<div id="journeys-widget" />

## Journeys widget

<div id="about-the-journeys-widget" />

### About the Journeys widget

The Journeys widget shows the paths customers take after you acquire them in your product line. The path starts at the media source that led to the acquisition. It continues to the platform where you acquired the customer. It then follows up to three platform switches after acquisition.

For example, a path can read: Google Ads, then Mobile (acquisition), then CTV, then PC, then Console.

Use the widget to see:

* Which media sources bring customers who stay on one platform, and which bring customers who move to other platforms.
* Which platforms customers move to after acquisition.
* Where the biggest drop-offs happen between steps.
* How much revenue flows through each platform and path.

<div id="before-you-start" />

### Before you start

The Journeys widget has the following requirements:

| Requirement | Details |
| --- | --- |
| Product line | The widget is available to accounts that have a product line. |
| Cross-platform attribution | The widget is available in dashboards that use cross-platform attribution. See [Set up cross-platform measurement](#set-up-cross-platform-measurement). |
| Unified view type | The widget supports the Unified view type only. |
| CUID | Only customers with a CUID are included. |

<div id="add-a-journeys-widget-to-your-dashboard" />

### Add a Journeys widget to your dashboard

**To add the Journeys widget:**

1. In AppsFlyer, go to **My Dashboards**.
2. Open a dashboard, or create a new one.
3. Select the **Product line**, and set **View type** to **Unified**.
4. In the toolbar, click + and select **Journeys**. Widget settings opens with the **Journeys** tab selected.
5. Under **Metrics**, click **New metric** and select **User Acquisition** or **Total revenue**.
6. Optional: Under **Filters**, click + and filter by media source.
7. Optional: Enter a name in **Name your widget**. If you leave it empty, the widget is named after the metric and the grouping, for example "User Acquisition by Media source."
8. Click **Save**.

<div id="metrics-and-the-revenue-split" />

### Metrics and the revenue split

Each Journeys widget shows one metric. You select the metric when you add the widget.

| Metric | What it shows | Unit in the chart and in Top 5 journeys |
| --- | --- | --- |
| User Acquisition | How acquired customers move between platforms, by media source. | Number of users per path |
| Total revenue | How much revenue each path brings. | Sum of revenue per path, in USD |

In **Total revenue**, AppsFlyer counts the revenue recorded across platforms in the first 90 days after each customer's acquisition. It includes revenue events from all platforms, including mobile apps, web, PC, and console. A customer acquired five days ago has only five days of revenue so far.

With **User Acquisition**, you can also turn on **Split revenue and non-revenue users**. This toggle separates customers who generated revenue from customers who didn't. Each platform node then splits in two. A node has a green diamond (◆) when customers at that step paid on that platform, and the legend adds **Revenue users**. For example, a customer who is acquired on Web and pays only on Mobile has a diamond on the Mobile step, not on the Web step.

<div id="widget-settings" />

### Widget settings

The Journeys widget has the following settings:

| Setting | Details |
| --- | --- |
| Metrics | One metric per widget: **User Acquisition** or **Total revenue**. |
| Attribution method | Shows **Cross Platform** under the metric. |
| Group by | Locked to media source. You can't change it. |
| Filters | Media source. |
| Product line | The product line you select. |
| View type | Unified. |
| Date range | Based on the customer's acquisition date. You can select up to 90 days. |
| Apps | The widget always includes all apps in the product line. You can't select specific apps. |
| Name your widget | Optional. |
| Top 5 journeys | After you save the widget, click **Top 5 journeys** below the chart to open or close the list of the five leading journeys. See [Top 5 journeys](#top-5-journeys). |

<div id="read-the-chart" />

### Read the chart

The chart reads from left to right. Each column is a step in the journey.

| Column | What it shows |
| --- | --- |
| **Media Source** | The media source that led to the acquisition. Customers with no media source appear as **organic**. |
| **User acquisition platform group** | The platform group where you acquired the customer. |
| **1st platform switch**, **2nd platform switch**, **3rd platform switch** | The next platform groups the customer used after acquisition, in order. |

Nodes are the media sources and platform groups. The connections between nodes show how many customers (or how much revenue) moved from one node to the next. The wider the connection, the larger the volume.

**Media sources.** The chart shows organic and the five leading media sources. AppsFlyer groups all other media sources as **Others**.

**Platforms.** The chart groups platforms into the following categories. Each category has its own color in the legend.

| Platform group | Description |
| --- | --- |
| Mobile | Mobile apps. |
| CTV | Connected TV apps. |
| Console | Console apps. |
| PC | PC apps. |
| Web | Web. |
| Other | Any platform that doesn't match the groups above. |

**Platform switches.** A platform switch happens when the customer moves to a different platform. Consecutive activity on the same platform doesn't count as a switch.

To read a path, follow the labels from left to right. For example, Google Ads → Web → CTV means Google Ads brought these customers to your website. Their next recorded platform was CTV.

<div id="hover-to-see-details" />

### Hover to see details

Hover over a connection to highlight it and see its details. AppsFlyer highlights the connection and the two nodes it joins, and dims the rest of the chart.

The details box names the two steps that the connection joins, such as Media Source → User acquisition platform group. It then lists the two nodes. Each node shows its value and its percentage of the total in its column. For example, if you hover over the connection between organic and CTV, the box lists organic and CTV with their values and percentages.

<div id="top-5-journeys" />

### Top 5 journeys

The **Top 5 journeys** panel lists the five journeys with the highest volume in the chart. Use it to see your strongest paths at a glance, without tracing them through the diagram.

To open or close the panel, click **Top 5 journeys** below the chart.

Each row is one journey, listed from highest to lowest:

| Column | What it shows |
| --- | --- |
| Path | The journey: the media source, followed by each platform group the customer used, in order. |
| Users | With **User Acquisition**: the number of users who took the journey. |
| Revenue | With **Total revenue**: the revenue of the journey, in USD. |
| Share | The journey's percentage of all users or all revenue across all journeys in the chart. |

For example, the top row shows **network\_b\_int → CTV**, **$130**, and **15.6%**. Customers acquired on CTV through network\_b\_int generated $130 across this journey. That's 15.6% of the revenue across all journeys in the chart.

<div id="note-3" />

> 📘 **Note**
>
> AppsFlyer calculates Share out of all journeys in the chart, not out of the five journeys in the panel. The five percentages don't add up to 100%.

<div id="use-cases" />

### Use cases

Use the Journeys widget to answer questions like these:

**Which journeys matter most?** Open **Top 5 journeys** to see the leading paths and how much of your users or revenue each one holds. Compare the panel in **User Acquisition** and **Total revenue**. You see whether the paths with the most users are also the paths with the most revenue.

**Which media sources bring customers who use more than one platform?** Select **User Acquisition** and compare how much of each media source's flow continues past the acquisition platform.

**Where do customers go after they install?** Follow the flows out of the acquisition platform. A thick flow to CTV or web shows where customers expand. A thinner line means fewer customers made that switch.

**Which paths bring revenue?** With **User Acquisition**, turn on **Split revenue and non-revenue users** to see which paths monetize. Then switch to **Total revenue** to see how much each path is worth. A green diamond (◆) marks a step where customers paid on that platform.

**Which sources bring single-platform customers only?** Look for media sources whose flow ends at the acquisition platform.

**How do paid sources compare with organic?** Compare the **organic** flow with paid media sources. You see whether paid campaigns bring different cross-platform behavior.

<div id="how-journeys-are-built" />

### How journeys are built

AppsFlyer builds journeys with the following rules:

* A journey starts from a customer's most recent user acquisition conversion in the product line.
* Only events with primary attribution are included. This keeps retargeting conversions from cutting a journey short.
* Only events after the acquisition are included.
* A journey resets when the customer is inactive for longer than the inactivity restoration window in the product line settings, and a new user acquisition conversion arrives. The earlier path doesn't carry over to the new journey.
* Test and QA users are excluded.
* The media source and acquisition platform are based on the acquisition date. All later steps are based on the date of each event.

<div id="traits-and-limitations" />

## Traits and limitations

<table><thead><tr><th>Trait</th><th>Description</th></tr></thead><tbody><tr><td colspan="2"><strong>Cross-platform data</strong></td></tr><tr><td>Product line</td><td>Cross-platform data requires a product line and an opt-in to cross-platform attribution.</td></tr><tr><td>Data availability</td><td>Data is available from November 1, 2025, or from the date you create your product line and opt in to cross-platform attribution.</td></tr><tr><td>Data freshness</td><td>Data updates daily. New data can take up to eight hours after midnight UTC to appear.</td></tr><tr><td>Cohort aggregation</td><td>Cohort aggregation is limited to daily.</td></tr><tr><td>Retargeting and re-engagement</td><td>Starting May 1, 2026, cross-platform cohorts can also be based on the customer's re-engagement date. This is the date of a new conversion attributed to the customer after their initial acquisition. It's in addition to the existing cohort based on the acquisition date, which is the first time AppsFlyer records the customer's CUID in the product line.</td></tr><tr><td>Platform group</td><td>Grouping and filtering by <strong>Platform group</strong> isn't supported for the <strong>Cost</strong>, <strong>Clicks</strong>, and <strong>Impressions</strong> metrics.</td></tr><tr><td>Assist metrics</td><td>Assist metrics aren't available in the Cross-platform dashboard.</td></tr><tr><td>Activity metrics</td><td>Supported in the Unified view type only.</td></tr><tr><td>CUID</td><td>User acquisitions and Platform activations count CUIDs only. Other cross-platform metrics that count unique users can use the AppsFlyer ID when the CUID is missing.</td></tr><tr><td colspan="2"><strong>Journeys widget</strong></td></tr><tr><td>View type</td><td>Unified only.</td></tr><tr><td>Metrics</td><td>One metric per widget: <strong>User Acquisition</strong> or <strong>Total revenue</strong>.</td></tr><tr><td>Revenue split</td><td>The <strong>Split revenue and non-revenue users</strong> toggle is available with <strong>User Acquisition</strong> only.</td></tr><tr><td>Group by</td><td>Media source only.</td></tr><tr><td>Filters</td><td>Media source only.</td></tr><tr><td>Apps</td><td>All apps in the product line. You can't filter by app.</td></tr><tr><td>Date range</td><td>Based on the customer's acquisition date. You can select up to 90 days.</td></tr><tr><td>Media sources</td><td>The chart shows organic and the five leading media sources. AppsFlyer groups all others as Others.</td></tr><tr><td>Platform switches</td><td>The chart shows up to three platform switches after acquisition.</td></tr><tr><td>Revenue</td><td>Total revenue shows the revenue recorded across platforms in the first 90 days after each customer's acquisition.</td></tr><tr><td>Data freshness</td><td>Updated daily.</td></tr><tr><td>Customers without a CUID</td><td>Not included in the Journeys widget.</td></tr></tbody></table>

<div id="faq" />

## FAQ

<div id="h_01M9D4Z9ZZD7RPC6BNRJF0X6EN" />

<Accordion title="Why is the Journeys widget greyed out?">

The Journeys widget supports the Unified view type only. Set **View type** to **Unified**.

</Accordion>

<div id="h_01M9D4Z9ZZN3ZB2FDDVJBFK8HE" />

<Accordion title="Why don't I see Journeys in the + menu?">

The widget requires a product line and cross-platform attribution. See [Set up cross-platform measurement](#set-up-cross-platform-measurement).

</Accordion>

<div id="h_01M9D4Z9ZZ6VYXJGGY5BK4X3VS" />

<Accordion title="Why don't the Journeys numbers match my other widgets?">

The Journeys widget counts customers with a CUID, from their most recent user acquisition, and excludes test users. Other widgets can use different cohorts or date logic. The Journeys widget also counts users, not installs or platforms, so a customer who uses two platforms counts once. See [Why numbers differ from platform-level dashboards](#why-numbers-differ-from-platform-level-dashboards).

</Accordion>

<div id="h_01M9D4Z9ZZHEKF3SAC1BE4EVSS" />

<Accordion title="Why does a customer appear as organic?">

The customer has no attributed media source at acquisition.

</Accordion>

<div id="h_01M9D4ZA00T6YXBK107JP2TJZ7" />

<Accordion title="Why doesn't a customer's earlier activity appear after they return?">

If a customer is inactive for longer than the inactivity restoration window and is acquired again, AppsFlyer starts a new journey. The earlier path doesn't carry over.

</Accordion>

<div id="h_01M9D4ZA00D2DB530EVX02P3GY" />

<Accordion title="Can I filter the Journeys widget by app?">

No. The widget always includes all apps in the product line.

</Accordion>

<div id="h_01M9D4ZA00ASVGKFRX2S5X2HCG" />

<Accordion title="Why don't the percentages in Top 5 journeys add up to 100%?">

AppsFlyer calculates each percentage out of all journeys in the chart, not out of the five journeys in the panel.

</Accordion>

<div data-zendesk-anchors="h_01M9D4Z9ZZR8P9SX3KPMZSRJ9N=note h_01M9D4Z9ZZNMYACM4SBF578NPG=note-1 h_01M9D4Z9ZZMA7WY1MQ4QFG1T6Y=note-2 h_01M9D4Z9ZZJCW8QWSJ59K86YN9=note-3" />
