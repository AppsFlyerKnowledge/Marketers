---
title: Use Predictive Audiences to reach high-intent users
metadata:
  keywords:
    - Premium
    - Beta
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2026-04-15T09:20:36Z'
  edited_at: '2026-11-08T12:38:16Z'
  id: 45762246838801
  locale: en-us
  section: Audiences
  section_id: 6551336428945
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/45762246838801-Use-Predictive-Audiences-to-reach-high-intent-users
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** Predictive Audiences uses AI to create audiences of users most likely to perform a selected behavior, such as a purchase or a conversion so you can focus spend on high-intent users and maximize your campaign impact.

<div id="about-predictive-audiences" />

## About Predictive Audiences

Predictive Audiences, part of AppsFlyer <Anchor target="_blank" href="/marketers/docs/audiences-guide">Audiences</Anchor>, helps you create AI-powered audiences of users most likely to perform a key behavior on one or more target events, such as making a first purchase or a repeating conversion, within the next 7 days. Use it to focus your campaigns on high-intent users and improve campaign efficiency and impact.

You can adjust the probability range to create a narrower audience of higher-intent users or a broader audience with greater reach, then connect the audience to your partners for activation. Once created, the audience refreshes daily and is automatically and continuously sent to your connected partners.

The prediction behavior you select defines the audience that Predictive Audiences creates, and determines which target events you can choose. options include an audience of users who are:

* Likely to make a purchase
* Likely to make a first purchase
* Likely to make a repeating purchase
* Likely to make a conversion
* Likely to make a first conversion
* Likely to make a repeating conversion
* Likely to make a one-time conversion (users likely to make a conversion that happens only once in their journey)

<div id="create-a-predictive-audience" />

## Create a predictive audience

**To get started using Predictive Audiences, follow the steps below:**

**Prerequisite:** An AppsFlyer <Anchor target="_blank" href="/marketers/docs/audiences-guide">Audiences</Anchor> subscription. Predictive Audiences is enabled per account. To get access, contact your CSM.

<div id="step-1-define-the-goal" />

<Accordion title="Step 1: Define the goal">

In this step, you define what you want Predictive Audiences to predict by selecting a prediction behavior, an app, and one or more target events.

**To define the goal:**

1. Go to **Engage > Audiences**.
2. In **Audiences**, click **New predictive audience**.
3. Enter an audience name.
4. Select a prediction behavior. The list of behaviors includes:

| Group | Behavior | Description | Available target events |
| --- | --- | --- | --- |
| Likely to purchase | Likely to make a purchase | Users likely to make a purchase | Revenue events |
| Likely to purchase | Likely to make a first purchase | Users likely to make their first purchase | Revenue events |
| Likely to purchase | Likely to make a repeating purchase | Users who made a previous purchase and are likely to purchase again | Revenue events |
| Likely to convert | Likely to make a conversion | Users likely to make a conversion | Non-revenue events |
| Likely to convert | Likely to make a first conversion | Users likely to make their first conversion | Non-revenue events |
| Likely to convert | Likely to make a repeating conversion | Users who made a previous conversion and are likely to convert again | Non-revenue events |
| Likely to convert | Likely to make a one-time conversion | Users likely to make a conversion that happens only once in their journey | Non-revenue events |

   **Note: App** and **Target event** become available only after you select a behavior.
5. Select an app. The list shows the top 10 eligible apps by number of users. To find another app, use the search.
6. Select one or more target events. The list shows the top 10 eligible events by number of events, filtered by the behavior you selected. To find another event, use the search. When you select several events, Predictive Audiences predicts the likelihood that a user performs at least one of them.

   <div id="warning" />

   > ❗️ **Warning**
   >
   > Select more than one target event only when the events represent the same action.

7. Click **Continue**.

</Accordion>

<div id="step-2-set-the-probability-range" />

<Accordion title="Step 2: Set the probability range">

In this step, you set the probability range to balance precision and reach. Higher minimum thresholds create smaller, higher-intent audiences, while lower minimum thresholds expand reach while maintaining high performance.

You can select a suggested preset or drag the chart markers to customize the range. As you adjust it, the estimated audience size updates in real time, helping you understand the trade-off between scale and conversion likelihood.

**To set the probability range:**

1. Choose a preset (**High intent**, **Balanced**, or **Maximum reach**) to set a default range. We recommend selecting **Balanced**.

**Or**

2. To customize the range, drag the minimum and maximum markers on the graph.

   <Image align="center" alt="Set probability range Correct version.png" src="https://files.readme.io/8dd9b6368d86e5641e99e7fe66e137b1137adf8fdf7760d597826f7c2d5be745-45796825322385.png" width="1898px" />

   The **Estimated audience size** updates in real time based on your selections.

<div id="compare-audiences-optional" />

#### Compare audiences (optional):

Compare Audiences is an optional feature that lets you compare your predictive audience with one or more existing audiences. It allows you to compare performance across key indicators (KPIs), such as return on ad spend (ROAS) and conversion rate. You can select any audience to compare; however, performance data is currently available only for campaigns connected to Facebook, TikTok, Google, or Snap.

</Accordion>

<div id="step-3-connect-to-partners" />

<Accordion title="Step 3: Connect to partners">

In this step, you connect the predictive audience to your partners so it can be activated and uploaded upon creation.

**To connect to partners and activate the audience:**

1. Select existing partner connections or add a new connection.

   <Image align="center" alt="Connect to partners.png" src="https://files.readme.io/3fd67bfe6d3fd760ad1569c8e0b360432f7874d152804cbef9a4925189837e0c-45796884976401.png" width="1633px" />
2. Review your selections in the **Summary** on the right.
3. Click **Connect and finish**.

Each new combination of app, target events, and behavior requires a new prediction model, which can take up to 24 hours to build. When the model is ready, Predictive Audiences automatically activates the audience with your partners. If an existing model already uses the same combination, Predictive Audiences creates the audience immediately.

After creation, your new predictive audience will appear in the **Audiences** table.

</Accordion>

<div id="traits-and-limitations" />

## Traits and limitations

| Trait | Description |
| --- | --- |
| Availability | Enabled per account. Available for all verticals. |
| Prediction window | Predicts the likelihood of the selected behavior within 7 days. |
| One app per audience | Multi-app predictive audiences aren’t supported. |
| Eligibility-based selection & data limitations | Eligible apps and target events depend on the selected behavior. Only eligible apps and events with a minimum amount of data appear in the dropdowns (for example, 1,000 active users in the last 30 days). |
| Locked fields | After you create an audience, you can't edit its app, target events, or behavior. A duplicated audience keeps the same app, target events, and behavior. To use a different combination, create a new audience. |
| Data protection | Your audience data may be processed to support AI-powered Audiences capabilities. Your account data is never shared and is used only to improve internal models and predictions. |
| Daily refresh | The audience is refreshed and uploaded to partners daily. |

<div data-zendesk-anchors="h_01KP871KNVB69BFATSZYVK9SMM=about-predictive-audiences h_01KP871KNVC3W8WNA9XVCFYCMA=create-a-predictive-audience h_01KP8835A2Z5QRHGJKR7BH6H1W=step-1-define-the-goal h_01M5F5SC79ESQWR8FJ7FFPCJW0=warning h_01KP8835A2746F64JRHCF9CVF2=step-2-set-the-probability-range h_01KPJJH00TMZ2NQKPDN07RW1B1=compare-audiences-optional h_01KP8835A203NTEVCS3VPQDB0D=step-3-connect-to-partners h_01KP871KNVWVAQMXYXNT6Q0D0P=traits-and-limitations" />
