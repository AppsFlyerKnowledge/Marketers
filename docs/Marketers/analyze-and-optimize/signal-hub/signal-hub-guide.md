---
title: Signal Hub guide
metadata:
  keywords:
    - Premium
    - Marketers
    - Signal Hub
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gilad-katan
    - Marketers
    - Signal Hub
  created_at: '2025-09-16T10:56:07Z'
  edited_at: '2026-11-23T08:28:26Z'
  id: 39096485642001
  locale: en-us
  section: Signal Hub
  section_id: 41021664993425
  url: https://support.appsflyer.com/hc/en-us/articles/39096485642001-Signal-Hub-guide
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** AppsFlyer Signal Hub gives marketers access to real-world purchase signals. Use them to build audiences of high-value users and activate those audiences in campaigns on major media platforms.

<div id="about-signal-hub" />

## About Signal Hub

AppsFlyer Signal Hub is a privacy-safe solution that gives you access to first-party data from leading data providers, including top-tier financial companies. This adds data beyond your own. With real-world purchase signals, you can find valuable users earlier, personalize campaigns based on proven spending behavior, and activate audiences on Meta, Google, and TikTok.

Signal Hub runs inside the AppsFlyer Data Clean Room (DCR) and integrates with identity resolution providers. Every step is privacy-safe, setup is minimal, and AppsFlyer attribution fully measures the results.

**With Signal Hub, you can:**

* **Reach high-value customers earlier**  
  Engage customers based on their actual spending behavior, before they interact with your product.
* **Enrich and activate**  
  Combine purchase signals with your AppsFlyer first-party data, or with external data connected to Signal Hub. Then activate the audiences on Meta, Google, and TikTok.
* **Set up with no engineering work**  
  Your AppsFlyer team sets up the data provider and agrees on the terms with you.
* **Rely on built-in privacy**  
  Activate securely in a clean room environment, using hashed, pseudonymized identifiers.
* **Measure what matters**  
  Measure the impact of enriched audiences on installs, purchases, retention, and revenue with AppsFlyer measurement.

<div id="get-started-using-signal-hub" />

## Get started using Signal Hub

<span id="h_01J5WC8Z4J352AHSDTRCEP2W9H"></span>**Prerequisites:**

* An AppsFlyer <Anchor target="_blank" href="https://www.appsflyer.com/sign-up/">account</Anchor>.
* Completed Signal Hub onboarding with your AppsFlyer team (see Before you start).

### Before you start

Your AppsFlyer team sets up Signal Hub with you and the data provider. You don't need any engineering work.

1. **Request access.** Contact your CSM or email hello@appsflyer.com.
2. **Join an onboarding call.** Meet your AppsFlyer team to discuss your goals and key performance indicators (KPIs), so they can build audiences that fit your goals.
3. **Agree on markets and signals.** Together, you choose the markets, the purchase signals your audience needs, and the data provider that covers them.
4. **Review audience size and match rates.** You receive an estimated audience size and expected match rates for your campaigns.\*
5. **Approve the terms.** Approve the Signal Hub order and the data provider's data use terms.

When you complete these steps, continue with Step 1.

\*Match rate estimates are available for some data providers.

<Accordion title="Step 1. Connect with your data provider">

**To connect with your data provider:**

1. In the AppsFlyer main menu, go to **Collaborate > Data Clean Room > Signal Hub**.
2. Find the data provider you agreed on with your AppsFlyer team, and click **Connect**.
3. Confirm the connection.

The connection shows a **Pending** status while the data provider prepares the audience you agreed on. You get a notification when it's ready. You then find the audience in Step 3, ready to use in a new audience.

<Callout icon="far fa-lightbulb" theme="okay">

### Tip

To reach more signals or markets, browse the other data providers in Signal Hub to see what each one offers. To add a provider, contact your AppsFlyer team.

</Callout>

</Accordion>

<Accordion title="Step 2. Associate your AppsFlyer user base (Recommended)">

Your existing AppsFlyer users already appear in a dedicated source called **afuserprofiles**. Associate it with your connection to use it when you build audiences in Step 3, for example, to exclude users who already have your app.

<Callout icon="far fa-circle-info" theme="info">

### Note

Your source data is visible only to you, never to the data provider.

</Callout>

**To associate afuserprofiles:**

1. Go to your data provider connection.
2. Open **Data sources**, and click **+ Associate data source**.
3. Select **afuserprofiles**, and click **Save**.

**Use more data in your audiences:**

* **Filter users by more attributes.** On the **Sources** tab, find the **afusersrawdata** source and create a data view on it. Then associate the data view with your connection. Learn how to <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-create-customized-data-views">create customized data views</Anchor>.
* **Bring your own first-party data.** To use external data, such as your customer relationship management (CRM) system, connect your cloud storage or data warehouse, and create a new source from it. Then associate the source with your connection. Learn how to <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">set up your cloud services</Anchor> and <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-create-and-manage-sources">create and manage sources</Anchor>.

</Accordion>

<Accordion title="Step 3. Build high-intent audiences and activate them">

When the data provider delivers your audience, it appears in the connection's **Data sources**.

**To build and activate an audience:**

1. Go to your data provider connection, and click **+ New audience**.
2. Start from the data provider's audience.
3. Add **afuserprofiles**, or any other source you associated in Step 2, to exclude your existing users or to combine with them.
4. Send the audience for activation on Meta, Google, or TikTok.

Learn more about <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-build-and-activate-audiences">building and activating audiences</Anchor>.

</Accordion>

<Accordion title="Step 4. Measure campaign results">

After your campaigns run, check the results in your AppsFlyer dashboards, such as the <Anchor target="_blank" href="/marketers/docs/my-dashboards#dashboard-templates">Performance Analysis dashboard</Anchor>. Judge the results against the KPIs you agreed on in your onboarding call.

</Accordion>

<div id="use-cases" />

## Use cases

The use cases for Signal Hub are nearly endless. Here are a few industry-specific examples of how advertisers use Signal Hub to reach high-value audiences:

<Accordion title="Gaming">

Game publishers identify players likely to spend shortly after install, using recent spending history from app stores, and exclude existing users to target new-to-brand campaigns.

</Accordion>

<Accordion title="Hospitality">

Hotel chains and travel brands identify customers likely to book travel (such as couples with recent flight bookings or high travel spend) to run more relevant booking campaigns.

</Accordion>

<Accordion title="Connected TV (CTV) and consumer electronics">

Electronics brands identify households likely to purchase high-ticket items like smart TVs, using spend frequency, volume, and subscription data to target premium-product campaigns.

</Accordion>

<Accordion title="Financial services">

Brands identify active credit users, borrowers, or investment participants to target with relevant financial products.

</Accordion>

<Accordion title="Retail and ecommerce">

Retailers reach verified buyers in specific categories (for example, apparel, home improvement, sporting goods) or buyers of a specific brand or stock keeping unit (SKU), using card-level spend data.

</Accordion>

<div id="additional-information" />

## Additional information

See additional information to understand and guide your usage of Signal Hub.

<Accordion title="Understand identity enrichment">

Some data providers share signals keyed on something other than the identifiers used for activation. For example, purchase data might be aggregated by postal area (such as ZIP+4), by household, or by the provider's own ID. Before you can use that data to build and activate audiences, Signal Hub must connect it to privacy-safe identifiers, such as hashed emails or mobile advertising IDs.

Identity enrichment is that process. Signal Hub works with an identity resolution partner to match the provider's keys to identifiers ready for activation. The enrichment percentage shows how much of the provider's data was resolved this way, which is how much of it you can use.

**Where to find it**

In the **Shared to collaboration** table, the enrichment percentage appears next to the data source **Type**. Hover over it to see the breakdown.

<Image align="center" alt="Shared to collaboration table with the enrichment percentage next to the data source type, and a hover box showing the identity enrichment breakdown" src="https://files.readme.io/fce84b456682695e1896a99749d08ba26ff885cf3e3c16ba661b2c93ff7fa8c9-40890476677521.png" width="1090px" />

**What each value means**

* **Data provider:** The number of unique keys (for example, ZIP+4 groups or household IDs) in the data the provider shared.
* **Identity data:** The number of those keys the identity resolution partner covers.
* **Match (overlap):** The keys that appear in both data sets. Signal Hub can resolve these to identifiers ready for activation.
* **Enrichment %:** Matched keys divided by the provider's total keys. A higher percentage means you can activate more of the provider's signal.
* **Estimated data pool:** The estimated number of users behind the matched keys. This is the maximum audience size available for activation. Your actual audiences are smaller after you apply segment filters.

**Key identifiers** shows which identifier type Signal Hub activates the enriched data on (for example, Mobile Ad ID).

</Accordion>

<Accordion title="Data Clean Room (DCR) and Signal Hub">

The Signal Hub functions as the central point for data collaboration, including audience creation and activation. It relies on the advanced technology of the <Anchor target="_blank" href="/marketers/docs/data-clean-room-overview">Data Clean Room (DCR)</Anchor> to guarantee data privacy and security across all connection and audience management processes.

</Accordion>

<Accordion title="Connect external data sources to Signal Hub (Optional)">

You can add your own custom first-party data to Signal Hub as external data sources to build accurate audiences based on what you know about your customers. To do so, **follow these steps:**

1. <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-set-up-your-cloud-services">Set up your cloud services</Anchor>.
2. <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-create-and-manage-sources">Create your data sources</Anchor>.
3. <Anchor target="_blank" href="/marketers/docs/data-collaboration-platform-dcp-add-connections">Connect your cloud services to AppsFlyer</Anchor>.

</Accordion>

<Callout icon="far fa-circle-info" theme="info">

### Note

Signal Hub runs inside the AppsFlyer Data Clean Room (DCR). That's why you find it under **Collaborate > Data Clean Room**, and why sources, data views, and audiences work the same way as in the DCR. Your data stays in the clean room and is never shared with the data provider.

</Callout>

<div data-zendesk-anchors="introduction=about-signal-hub h_01J174QBCMPNBXTVVPZ9WD1C1R=about-signal-hub get-started-using-dcp=get-started-using-signal-hub h_01JF5ECVHPW0FS8E4KVK4WDDNE=get-started-using-signal-hub h_01K59AKK88MNMA1CBJKEQ9WJ0T=use-cases h_01K59BYQ59VDW3W13G50W401E1=additional-information" />
