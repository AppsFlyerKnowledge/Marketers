---
title: TikTok for Business—Advanced SRN integration setup
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2022-06-09T16:49:57Z'
  edited_at: '2026-11-25T13:55:47Z'
  id: 6722785184913
  locale: en-us
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/en-us/articles/6722785184913-TikTok-for-Business-Advanced-SRN-integration-setup
---
> **At a glance:** TikTok for Business (tiktokglobal\_int) is an advanced Self-Reporting Network (SRN) providing app owners the ability to measure click and view-based mobile attribution with AppsFlyer. This includes app installs coming from app and non-mobile TikTok campaigns.

<div id="note" />

> 📘 **Note**
>
> On January 30, 2023, the new TikTok for Business (Advanced SRN) integration `tiktokglobal_int` was added. The [Legacy] TikTok for Business integration `bytedanceglobal_int` was gradually phased out and officially deprecated on March 20, 2024. TikTok handles the transition, and they will notify you when you can delete the old integration. To avoid any data loss, make sure to keep both integrations live during the transition phase. Learn more in the <Anchor target="_blank" href="/marketers/docs/bulletin-tiktok-for-business-advanced-srn">bulletin</Anchor>.
>
> AppsFlyer supports measuring app activity for [non-app campaigns](#web-to-app-measure-app-activity-for-non-app-campaigns).

<Image align="center" alt="TTFB_logo__4C_stacked_black_1.png" src="https://files.readme.io/f876dca1810a33266ad93de7822354d3a9aeb41a1e064a1f85f7120f713e699d-23689976309905.png" width="218px" />

<div id="overview" />

## Overview

An Advanced SRN integration means that all traffic that includes an advertising ID is attributed and reported as regular SRN traffic. When an advertising ID is unavailable, AppsFlyer measures attribution based on TikTok clicks and impressions, in accordance with privacy restrictions.

<div id="set-up-tiktok-for-business" />

## Set up TikTok for Business

**Prerequisite:** Before setting up the integration, <Anchor target="_blank" href="/marketers/docs/partner-integrations#contact-details">contact the partner</Anchor> and open an account with them.

**To activate or edit the integration:**

1. **To activate:** In AppsFlyer, from the side menu, select **Collaborate** > **Partner Marketplace**.  
   **To edit:** In AppsFlyer, from the side menu, select **Collaborate** > **Active Integrations**.
2. Search for **TikTok for Business** and select it.
3. Click **Set up integration**. You are directed to the integration setup page.
4. In the **Integration** tab, select the app for the integration and turn **Activate partner** on.  
   **Note:** The turn on/turn off must be on <Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation">(activated)</Anchor> for as long as you work with the partner.
5. Complete the configuration using the relevant tabs, as described below.

The configuration window includes the following tabs: Integration, Attribution link, Cost, Ad revenue, and Permissions. The **Attribution link** tab is not available for TikTok for Business; the remaining tabs are optional.

<div id="note-1" />

> 📘 **Note**
>
> Some settings differ for iOS and Android devices.
>
> When setting up a campaign, the campaign name must not start with or end with a space, as it may cause discrepancies in dashboards and reports. Learn more about <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=9535">how to set up a campaign on TikTok</Anchor>.
>
> Ads coming from the <Anchor target="_blank" href="https://www.tiktok.com/business/en/blog/introducing-tiktok-search-ads-toggle">TikTok Search Ads Toggle</Anchor> are included within all TikTok attribution. AppsFlyer does not receive data on specific search terms or keywords.

<Accordion title="Integration tab">

The **Integration** tab includes several sections, as described below.

<div id="activate-partner" />

#### Activate partner

To configure the integration, you will first need to turn on the **Activate partner** toggle. For more information about <Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation#activate-a-partner-integration">activating and deactivating a partner</Anchor>, see integrations.

<div id="advanced-data-sharing" />

#### Advanced Data Sharing

For iOS apps only: Use **Advanced Data Sharing** (ADS) to control how AppsFlyer shares install, reinstall, and postback data with TikTok. Your control over data shared with the partner via postbacks and <Anchor target="_blank" href="/marketers/docs/about-raw-data-identifier-restrictions">reports</Anchor> depends on the Advanced Data Sharing (for iOS 14.5 and later) toggle state:

| Advanced Data Sharing: On | Advanced Data Sharing: Off |
| --- | --- |
| AppsFlyer shares all installs and reinstalls with TikTok. | AppsFlyer shares installs and reinstalls only for users who have opted in. |
| Postbacks are sent according to your configuration:<ul><li>**All media sources, including organic**</li><li>**This partner only**</li></ul> | Postbacks are sent according to the following templates:<ul><li>**Opted-in users:** Postbacks follow the regular template.</li><li>**Opted-out users:** Postbacks follow the <Anchor target="_blank" href="/partners/docs/advanced-privacy-guide-postback-macros-for-ad-networks">Advanced Privacy template</Anchor>.</li></ul> |

<div id="note-2" />

> 📘 **Note**
>
> When activating the integration (`tiktokglobal_int`), the **Advanced Data Sharing** toggle is turned off by default.

<div id="advanced-matching-data-sharing" />

#### Advanced Matching data sharing

When **Advanced Matching data sharing** is turned on, Advanced Matching fields, such as hashed email, hashed phone number, hashed first name, and hashed last name, are shared with TikTok if these fields are included in the event information sent to AppsFlyer. For more information, see <Anchor target="_blank" href="/marketers/docs/advanced-matching-data-sharing">Advanced Matching Data Sharing</Anchor>.

<div id="general-settings" />

#### General settings

**TikTok App ID**

A unique code generated in TikTok Ads Manager and used by TikTok to confirm advertiser ownership of their apps. Although not mandatory, it is recommended to enter app IDs for each of your apps. This helps you better control your data at TikTok for Business and unlock additional products.

**To add your app IDs:**

1. [Optional] Enter your <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001060">TikTok App ID</Anchor>, available at your TikTok Ads dashboard.
2. [Optional] To add more app IDs:
   1. After entering the first app ID, press Enter.
   2. Enter your next TikTok App ID.

<div id="note-3" />

> 📘 **Note**
>
> Configuring a TikTok App ID does not impact your data in AppsFlyer.
>
> When migrating to the new integration (`tiktokglobal_int`), any values from the legacy integration (`bytedanceglobal_int`) are auto-populated in this field.
>
> <Anchor target="_blank" href="https://ads.tiktok.com/help/article?aid=10001070">Learn more about TikTok App ID requirements for iOS 14</Anchor>.

<div id="default-postbacks" />

#### Default postbacks

Configure how to send postbacks for app **Installs**. For **Rejected installs** and **Re-engagements**, postbacks are sent to TikTok for Business only.

* **This partner only** [Default]: Send postbacks only when the event is attributed to this partner, meaning the user who performed it came from this partner.
* **All media sources including organic**: Send postbacks for events attributed to any partner and for organic events, meaning the user who performed it came from any media source. TikTok for Business recommends changing the selection to **All media sources including organic** for better optimization.

<div id="note-4" />

> 📘 **Note**
>
> For iOS apps only: Your control over data shared with the partner via postbacks and <Anchor target="_blank" href="/marketers/docs/about-raw-data-identifier-restrictions">reports</Anchor> depends on the **Advanced Data Sharing toggle (iOS 14.5+ and later)**.
>
> When migrating from the legacy integration (`bytedanceglobal_int`) and activating the new integration (`tiktokglobal_int`), the default selected state for postback installs is "**This partner only**," regardless of its state before the migration.

<div id="share-organicnon-organic-indication" />

#### Share organic/non-organic indication

When you turn on the **Share organic/non-organic indication** toggle and install postbacks are sent for all media sources, including organic, TikTok receives an indication of whether each install was organic or non-organic. This toggle is off by default and has no effect when Default postbacks is set to **This partner only**.

<div id="install-attribution" />

#### Install attribution

Set the different attribution windows to attribute new installs (first launches) of users who viewed, clicked, or engaged with your ad. Note that only installs within the lookback window may be attributed to TikTok for Business.

1. Set the **Install click-through lookback window** to either 1-23 hours or 1-30 days. **Note:** TikTok for Business recommends aligning with them by setting the Install click-through lookback window to 7 days.

<div id="note-5" />

> 📘 **Note**
>
> Setting the click-through lookback window also determines the lookback windows for engaged views and engaged clicks.

1. [Optional] Turn on **Install view-through attribution** and set the lookback windows:
   * **Install view-through lookback window** between 1-24 hours. **Note:** TikTok for Business recommends aligning with them by setting the Install view-through lookback window to 1 day.

<div id="note-6" />

> 📘 **Note**
>
> TikTok for Business is implementing advanced data privacy measures to protect users of its services. Starting October 23, 2021, TikTok for Business is providing advertisers with limited view-through attribution data at the device level. For user-level sources, such as raw data reports, Push API messages, Pull API reports, Export data page, and Data Locker, only the following fields are populated:
>
> * Media source (bytedanceglobal\_int)
> * Channel
> * Attributed touch type (impression)
> * Attributed touch time (reported as date only, "dd/mm/yyyy")
> * The campaign is reported as "restricted." This data is not available in GCD. Aggregate data reports continue to display view-through conversions.
>
> When migrating from the legacy integration (`bytedanceglobal_int`) and activating the new integration (`tiktokglobal_int`), the lookback window settings (click-through and view-through) are set to the **default values**, regardless of their state before the migration. You can update these settings.

<div id="reinstall-attribution" />

#### Reinstall attribution

Reinstall attribution lets you measure users who reinstall your app during their re-attribution window and attribute them to eligible TikTok clicks and impressions.

When turned on, reinstalls are counted as new conversions in TikTok campaigns and are reported consistently with your existing install attribution settings. For more information about reinstalls, see <Anchor target="_blank" href="/marketers/docs/measure-reinstalls">Measure reinstalls</Anchor>.

* The **Reinstall attribution** toggle is turned on by default for new integrations.

<div id="note-7" />

> 📘 **Note**
>
> Separate lookback windows for reinstalls are not needed. Reinstall attribution uses the same click-through and view-through status and lookback windows as your install attribution settings.
>
> When enabled, eligible reinstall postbacks are sent to TikTok.

<div id="re-engagement-attribution" />

#### Re-engagement attribution

Set the different attribution windows to attribute re-engagements of your existing users who viewed, clicked, or engaged with your ad. Note that only re-engagements within the lookback window may be attributed to TikTok for Business.

1. Set the **Re-engagement click-through lookback window** to either 1-23 hours or 1-30 days. **Note:** TikTok for Business recommends aligning with them by setting the Re-engagement click-through lookback window to 7 days.

<div id="note-8" />

> 📘 **Note**
>
> Setting the re-engagement click-through lookback window also determines the re-engagement lookback windows for engaged views and engaged clicks.

1. [Optional] Turn on **Re-engagement view-through attribution** and set the lookback windows:
   * **Re-engagement view-through lookback window** between 1-24 hours. **Note:** TikTok for Business recommends aligning with them by setting the Re-engagement view-through lookback window to 1 day.
2. Set the **Re-engagement window** to either 1-23 hours, 1-90 days, or **Lifetime**.

<div id="warning" />

> ❗️ **Warning**
>
> When migrating from the legacy integration (`bytedanceglobal_int`) and activating the new integration (`tiktokglobal_int`), the **Re-engagement** toggle is turned off by default, regardless of its state before the migration. If your legacy integration has <Anchor target="_blank" href="/marketers/docs/retargeting-attribution-guide">retargeting campaigns</Anchor>, make sure to turn them on in the new integration to ensure continuity.

Learn more about re-engagement <Anchor target="_blank" href="/marketers/docs/retargeting-attribution-guide#reengagement-rules-and-windows">rules and windows</Anchor>.

<div id="ignore-active-users-for-retargeting" />

#### Ignore active users for retargeting

Set a window timeframe to <Anchor target="_blank" href="/marketers/docs/set-retargeting-inactivity-window#inactivity-period">ignore re-engagements and re-attributions</Anchor> of users who launched your app. This means their activity during the window timeframe is not recorded in AppsFlyer.

<div id="note-9" />

> 📘 **Note**
>
> Re-engagement and re-attribution conversions of users who were **dormant** in the set timeframe **are recorded**.

1. Turn on **Ignore active users for retargeting**.
2. Set the Inactivity window.

<div id="in-app-event-postbacks" />

#### In-app event postbacks

Configure mapping of in-app events with TikTok for Business events, sent via postbacks:

1. Turn on **In-app event postbacks**.
2. Click **Add event** to add an SDK or server-to-server event to the list. The following table describes the fields to complete:

| Parameter name | Description |
| --- | --- |
| **AppsFlyer event** | The event name, as received by AppsFlyer, is either from the SDK integrated into your app or from server-to-server events.<br />**Tip**: Don't see the event you are looking for?<ul><li>Make sure to activate the event on a device with a non-organic installation, and recheck.</li><li>Type it in **AppsFlyer event**, then click **Create custom**. Read more about <Anchor target="_blank" href="/marketers/docs/in-app-event-postback-configuration#custom-events">custom event mapping</Anchor>.</li></ul> |
| **mapped to partner event** | The unique name or ID of each event, as defined on the partner's side. Possible mapping configurations are:<ul><li>**Drop-down box:** Select the most suitable predefined TikTok event.</li><li>**As is**: If you choose **Custom** from the dropdown, AppsFlyer sends the events as they are, without mapping them to any of TikTok's predefined events. Please note that TikTok does not use custom events for optimization, only for reporting purposes, so this setup is not recommended by TikTok. To learn more about TikTok standard and custom events, see the <Anchor target="_blank" href="https://ads.tiktok.com/help/article/standard-events-parameters">TikTok documentation</Anchor>.</li></ul> |
| **for users from** | Select the sending option for the event:<ul><li>**This partner only** (default): Send postbacks only when this event is attributed to this partner.</li><li>**All media sources including organic**: Send postbacks for events attributed to any partner, as well as organic events. TikTok for Business recommends selecting **All media sources including organic** for better optimization.</li></ul> |
| **including** | <ul><li>**No values & no revenue** (default): Send only the event itself without any event values.</li><li>**Values & no revenue**: Send all the parameters excluding the revenue value.</li><li>**Values & revenue**: Send all the event parameters, including the revenue value (if it exists in the event). TikTok for Business recommends selecting **Values & revenue** for better optimization.</li></ul> |

3. [Optional] Click the **Add condition** <Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" /> icon to <Anchor target="_blank" href="/marketers/docs/in-app-event-postback-configuration#conditional-in-app-event-postbacks">set conditions</Anchor> for an event.
4. Click **Save integration**.
5. [Optional] After saving the integration, while remaining on the configuration page, you can integrate more of your apps with the partner:
   1. In the top-left corner, under the partner name, click the app name to open the app list.
   2. Select a different app from the drop-down list.
   3. Repeat the integration steps for the selected app.

<div id="note-10" />

> 📘 **Note**
>
> For iOS apps only: Your control over data shared with the partner via postbacks and <Anchor target="_blank" href="/marketers/docs/about-raw-data-identifier-restrictions">reports</Anchor> depends on the **Advanced Data Sharing (iOS 14.5+ and later)** [toggle](#advanced-data-sharing).
>
> When migrating to the new integration (`tiktokglobal_int`), all postback events configured at the legacy integration (`bytedanceglobal_int`) are auto-populated with the same configuration.
>
> * If an event is mapped to the [Legacy] TikTok for Business **Pay** event, it is automatically renamed to Purchase when migrating to the new integration.

</Accordion>

<Accordion title="Attribution link tab">

Attribution links are not relevant for <Anchor target="_blank" href="/marketers/docs/self-reporting-networks-srns">SRNs</Anchor> or Advanced SRNs.

SRNs perform attribution on their own platform. Attribution for Advanced SRNs is performed by combining their engagement data with AppsFlyer data, using the attribution settings you defined in the [Integration tab](#integration-tab).

</Accordion>

<Accordion title="Cost tab (for cost, clicks, and impressions)">

This integration provides aggregated data on cost, clicks, and impressions for your campaigns, adsets, ads, and geos/countries. See the <Anchor target="_blank" href="/marketers/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">ad network cost integration table</Anchor> for full details on the supported dimensions, metrics, and features.

**Note:** Data on clicks and impressions is included in the integration. However, **cost data requires an** <Anchor target="_blank" href="/marketers/docs/roi360-cost-aggregation-overview?query=xpend">**ROI360**</Anchor> **subscription**.

**To enable the API connection for cost, clicks, and impressions with TikTok for Business:**

1. Go to the **Cost** tab and turn on **Get cost data**.
2. Click **Log in to TikTok Ads**.
3. From the TikTok window that opens, log in to your TikTok account and confirm the needed permissions.
4. After a success message appears in the TikTok window, close it. Your TikTok account details now appear under **Connected accounts**.
5. From **Advertiser account IDs** > **Advertiser ID**: Enter the TikTok advertiser account ID, and click **Add**.

<div id="note-11" />

> 📘 **Note**
>
> To get your **Advertiser ID** from your TikTok business account: Go to **Users** > **Members**, and under the Advertiser account, you can see the ID.
>
> Make sure the **Advertiser ID** you add is associated with the **TikTok account** you connected in step 2, as this is the account from which data will be collected.
>
> Connect at least one **Advertiser ID**. You can add up to 30.

1. Click **Save Cost**.

<div id="for-roi360-subscribers" />

#### For ROI360 subscribers

* Advertisers and agencies that have the cost API enabled in both the legacy `bytedanceglobal_int` and the current `tiktokglobal_int` integrations may see duplicated cost data. To avoid this, go to the `bytedanceglobal_int` integration > **Cost** tab, and turn off the toggle. However, when enabling the new cost integration, cost data from 5 days preceding the transition day is automatically collected. This means the new integration is expected to show duplicated cost data for those 5 days. For example, if the old cost integration was disabled on January 15 and the new cost integration was enabled on the same day, duplicate cost data appears in the new cost integration between January 10th and 14th, even though the new cost integration was only enabled on January 15.
* See the <Anchor target="_blank" href="/marketers/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">ad network cost integration table</Anchor> for full details on the supported dimensions, metrics, and features.
* <Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#view-cost-api-status">View your cost API status</Anchor> and the last time AppsFlyer managed to pull matching cost data, in either the cost (and ad revenue) integration status dashboard, or in the individual ad network dashboard.
* Learn more about <Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">enabling the Cost API</Anchor>.

</Accordion>

<Accordion title="Ad revenue tab">

To send your ad revenue data to TikTok for user acquisition (UA) optimization, you can configure <Anchor target="_blank" href="/marketers/docs/share-ad-revenue-data-with-partners">ad revenue postbacks or UA signals</Anchor>.

To get ad revenue data from Pangle, use the Pangle (ad revenue) partner integration.

</Accordion>

<Accordion title="Permissions tab">

In this section, you can select permissions to grant TikTok for Business access to your data and perform various actions.

Note that even after the integration is <Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation">deactivated</Anchor>, the **TikTok for Business permissions** toggle still grants permissions.

Learn more about <Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner#permissions-tab">granting permissions</Anchor>.

</Accordion>

## Align AppsFlyer attribution settings with TikTok Attribution Source Optimization

With Attribution Source Optimization in TikTok Ads Manager, you define your preferred attribution source and the conversions TikTok recognizes, based on your measurement strategy. If you use AppsFlyer as your source of truth (SOT), aligning your AppsFlyer attribution settings with TikTok's measurement configuration helps make sure relevant conversion signals are attributed, reported, and used for campaign optimization.

These settings are optional. Which ones you turn on depends on your business objectives and how you measure across media sources.

<Callout icon="far fa-circle-exclamation" theme="error">

### Warning

Changes to attribution settings can affect the attributed volumes in your AppsFlyer reports. Review each setting before you save.

</Callout>

<Callout icon="far fa-circle-info" theme="info">

### Note

Attribution Source Optimization is set at the ad group level in TikTok Ads Manager. It's available for App promotion campaigns (App install or App retargeting) in the upgraded Smart+ experience, and might not be available to all accounts yet. [CONFIRM: This note is not in the draft. It comes from TikTok's documentation. Keep or remove?]

If you use a campaign budget, the attribution source selection must be the same for all ad groups in that campaign.

</Callout>

### Find the settings that fit your measurement objective

Use this table to see which AppsFlyer settings apply to your measurement objective. Turn on only the settings that match your strategy.

| Your objective | If this applies to you | Settings to review |
| --- | --- | --- |
| iOS measurement and optimization | You run iOS app campaigns and want to use TikTok's iOS measurement and optimization capabilities. | [Advanced Data Sharing](#advanced-data-sharing) |
| Conversion coverage | You count view-through, reinstall, or re-engaged users as valid conversions. | [Install view-through attribution (VTA)](#install-attribution), [Reinstall attribution](#reinstall-attribution), and [Re-engagement attribution](#re-engagement-attribution). Turn on the ones you count. |
| Performance evaluation: overall conversions | You evaluate campaigns on total conversions, including view-through, reinstall, or re-engagement. | [Install VTA](#install-attribution), [Reinstall attribution](#reinstall-attribution), and [Re-engagement attribution](#re-engagement-attribution) |
| Performance evaluation: business value | You evaluate campaigns on purchase value, return on ad spend (ROAS), or gross merchandise value. | [In-app event postbacks](#in-app-event-postbacks) with **Values & revenue** [CONFIRM: The draft names this setting "Purchase value and currency postback." It's renamed here because revenue and currency are sent with Values & revenue. Is that correct?] |
| Value-based optimization | Purchase value, ROAS, or gross merchandise value is an input to your campaign optimization. | [In-app event postbacks](#in-app-event-postbacks) with **Values & revenue** |

### Set AppsFlyer as your attribution source in TikTok Ads Manager

If AppsFlyer reporting is your SOT, select **MMP attribution** as the attribution source in TikTok Ads Manager. This sets your mobile measurement partner (MMP) as the attribution source. Then turn on the AppsFlyer settings that match your measurement and optimization strategy. Learn more about <Anchor target="_blank" href="https://ads.tiktok.com/help/article/about-attribution-source-selection">Attribution Source Optimization</Anchor> in the TikTok documentation.

**To set MMP attribution as your attribution source:**

1. Go to TikTok Ads Manager and select **+ Create**.
2. Select **App promotion** as the objective, and then select **App install** or **App retargeting**.
3. At the ad group level, select your app and optimization goal.
4. From the **Attribution data source** dropdown, select **MMP attribution**.

### Review AppsFlyer settings for Attribution Source Optimization

The following table lists each setting, when to use it, TikTok's recommended setup, and what to consider before you turn it on.

| Setting | Use it when | TikTok recommended setup | Considerations |
| --- | --- | --- | --- |
| [Advanced Data Sharing](#advanced-data-sharing) | You run iOS app campaigns and want to use TikTok's iOS optimization models, real-time reporting, goal-based bidding, or attribution source selection. | Turn on the **Advanced Data Sharing** toggle in the TikTok for Business integration. | When on, AppsFlyer shares all installs and reinstalls with TikTok, not only those from users who opted in. Review this setting with your privacy or legal team before you turn it on. |
| [Install view-through attribution (VTA)](#install-attribution) | You count view-through conversions in your measurement strategy. | Turn on **Install view-through attribution**. TikTok suggests considering a 7-day window instead of 1 day. [CONFIRM: The Integration tab sets the view-through lookback window between 1-24 hours and recommends 1 day. Is 7 days supported for view-through, and is it TikTok's current recommendation?] | A longer window attributes more installs to TikTok and might change attribution for other media sources. Keep your lookback windows consistent with your cross-network policy. |
| [Reinstall attribution](#reinstall-attribution) | You count reinstalls and their in-app events as valid conversions. | Turn on the **Reinstall attribution** toggle. It's on by default for new integrations. | Increases the number of eligible conversions. Review the effect on your reported volumes. |
| [Re-engagement attribution](#re-engagement-attribution) | You count re-engaged users and their in-app events as valid conversions, for example when overall conversions or gross merchandise value are key priorities. | Turn on the **Re-engagement attribution** toggle and review the re-engagement window. [CONFIRM: Does "re-engagement window" mean the Re-engagement window (1-23 hours, 1-90 days, or Lifetime), or the click-through lookback window?] | Applies to re-engagement activity only. Review the lookback window. |
| [In-app event postbacks](#in-app-event-postbacks) | Purchase value is an input to measurement or value-based optimization. | Map your purchase event and select **Values & revenue** under **including**. | Make sure the event includes the revenue and currency (`af_revenue` and `af_currency`). Missing or inaccurate values affect value-based optimization and revenue reporting. |

<Callout icon="far fa-circle-info" theme="info">

### Note

If you're an agency, you can't turn on Advanced Data Sharing, and the attribution lookback windows are view-only. The advertiser manages these settings. Learn more about [agency limitations](#agency-limitations). [CONFIRM: This note is not in the draft. Are the Reinstall attribution and Re-engagement attribution toggles also advertiser-only for agencies?]

</Callout>

### Verify your setup

**To verify your setup:**

1. Make sure the attribution source selected in TikTok Ads Manager matches your SOT.
2. Make sure the settings you need are turned on and saved in the TikTok for Business integration.
3. Make sure postbacks include the events, purchase values, and currencies you expect.
4. Revisit these settings if your measurement strategy or campaign objectives change.

Learn more about SKAN interoperation with TikTok for Business. [LINK NEEDED: ReadMe path for "SKAN interoperation with TikTok for Business" (Zendesk article 360018499098). Look it up in the redirects sheet, then use an Anchor link with target="_blank".]

<div id="deep-linking-with-tiktok-for-business" />

## Deep linking with TikTok for Business

<Anchor target="_blank" href="https://ads.tiktok.com/help/article/understanding-deeplinks-and-deferred-deeplinks?lang=en">TikTok supports deep linking and deferred deep linking</Anchor> for multiple campaign objectives on the ad level when creating a campaign, ad group, and ad. Creating deep links for the user to navigate to specific content enables you to serve customized content based on the user's engagement with your TikTok ad.

<div id="access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking" />

### Access TikTok conversion data via AppsFlyer's GCD API for deep linking

AppsFlyer provides a number of solutions for deferred deep linking:

* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#implement-unified-deep-linking-udl">**UDL (Unified deep linking)**</Anchor>: TikTok clicks include a <Anchor target="_blank" href="/marketers/docs/about-link-structure-and-parameters#deep_link_value">deep\_link\_value</Anchor> field (when a deep link is set for the ad), and are supported under the UDL solution.
* <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_work_flow#recommended-implement-extended-deferred-deep-linking">**GCD (Get Conversions Data) API**</Anchor>: This is the recommended option to access TikTok user conversion data in real time, directly at the SDK level. The data returned in the GCD API includes the <Anchor target="_blank" href="/marketers/docs/about-link-structure-and-parameters#af_dp">`af_dp`</Anchor> parameter, which holds the actual deep link destination (user destination within the app).
* **Using conversion data parameters,** you can create custom logic to guide the user to your content using other parameters, such as the Campaign name, Adset name, or any other field returned in the attribution data for TikTok installs.

<div id="web-to-app-measure-app-activity-for-non-app-campaigns" />

## Web to App: Measure app activity for non-app campaigns

AppsFlyer's integration with TikTok enables comprehensive measurement of app activity, such as installs, re-engagements, and in-app events, for non-app campaigns attributed to TikTok for Business.

For instance, app installs can be measured even when the ad destination is a web landing page, enabling measurement of the Web-to-App (W2A) user journey.

By following the steps below in TikTok Ads Manager, you can effectively measure app activity from TikTok non-app campaigns and gain valuable insights into user behavior. You can also see <Anchor target="_blank" href="https://ads.tiktok.com/help/article/how-to-measure-app-activity-for-non-app-promotion-campaigns?lang=en">the TikTok documentation</Anchor>.

1. Go to the TikTok ad campaign page and select **Edit ad**.
2. Under **Tracking** > **App events**, select your app.
3. Click **Save**.
4. Repeat these steps for all relevant ads in your campaign.

<div id="set-up-tiktok-for-business-for-agencies" />

## Set up TikTok for Business for agencies

Agencies working on behalf of advertisers can turn on the TikTok for Business integration and start getting attribution for their campaigns. However, this integration has some limitations when it comes to agencies.

<div id="agency-limitations" />

### Agency limitations

The following limitations apply when an agency works with this integration:

| Trait | Description |
| --- | --- |
| Access depends on the advertiser | An agency can access the TikTok for Business integration only after the advertiser they work with has activated it on their side. |
| View-only attribution parameters | Starting January 1, 2024, attribution parameters showing on the agency's integration page are inherited from the advertiser's integration in **view-only** mode. This means the agency can see how the advertiser configured the attribution lookback windows, but cannot configure them on their own. |
| No control over Advanced Data Sharing | An agency cannot turn on the Advanced Data Sharing setting, even when granted permission. This setting is limited to the advertiser only. |
| In-app event postback configuration | With the advertiser's <Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner#configure-inapp-event-postbacks::8743ba60">permission</Anchor>, an agency can configure in-app event postbacks. |
| Mapping alignment recommended | When mapping in-app event postbacks, we recommend making sure the mapping configuration is identical for both the agency and the marketer. |

**To set up TikTok for Business for agencies:**

1. In AppsFlyer, under **Configuration**, go to **Partner Marketplace**.
2. Find **TikTok for Business** and select it.
3. Enter the **TikTok App ID**.
4. Enter your agency **TikTok Account ID**. This identifies agency traffic and distinguishes it from the advertiser's.
5. Click **Save Integration**.

   <Image align="center" alt="tiktok.png" src="https://files.readme.io/b13ee9cd005b97c37019154a0caa10e03b846e7405777d9fc0e3db11bfb233b4-33379202036369.png" width="664px" />

<div id="important" />

> 🚧 **Important**
>
> TikTok for Business account IDs must not be shared between the advertiser and the agency. If they are shared, all of the advertiser's installs are automatically attributed on the agency's dashboard.

<div id="send-complex-in-app-events-to-tiktok" />

## Send complex in-app events to TikTok

To send complex in-app events, events with multiple items, to TikTok, we recommend using the new `af_order_info` event object. For more information, see <Anchor target="_blank" href="/marketers/docs/item-level-order-data-for-ad-networks-af-order-info">Item-level order data for ad networks (af\_order\_info)</Anchor>.

TikTok supports up to 7 fields within this object, allowing advertisers to share multiple data points about each item included in the event.

<div id="smart-plus-campaigns-reporting" />

## Smart Plus campaigns reporting

Smart Plus is a new TikTok campaign type that allows advertisers to test multiple creatives within the same ad unit, helping optimize performance through automated creative testing.

<Anchor target="_blank" href="https://ads.tiktok.com/help/article/about-smart-plus-campaign?lang=en">Learn more about Smart Plus campaigns</Anchor>.

<div id="how-smart-plus-campaigns-are-structured" />

### How Smart Plus campaigns are structured

Unlike standard TikTok campaigns, which include three levels (campaign, ad group, and ad), Smart Plus campaigns add a fourth layer, creative.

1. Campaign
2. Ad set
3. Ad
4. Creative

<div id="how-smart-plus-data-is-reported-in-appsflyer" />

### How Smart Plus data is reported in AppsFlyer

AppsFlyer maps TikTok Smart Plus campaign data as follows:

| TikTok level | AppsFlyer equivalent | Notes |
| --- | --- | --- |
| Campaign | Campaign | Mapped directly |
| Ad group | Ad set | Mapped directly |
| Ad | Not applicable | Not mapped in AppsFlyer |
| Creative | Ad | Mapped to the AppsFlyer ad level |

<div id="note-12" />

> 📘 **Note**
>
> AppsFlyer's mapping structure for Smart Plus campaigns differs from TikTok Ads Manager. In TikTok Ads Manager, reports are shown only up to the ad level without a dedicated creative breakdown. AppsFlyer, however, maps TikTok's creative data directly to the ad level. As a result, you might see discrepancies when comparing performance data between AppsFlyer and TikTok.

<div id="note-13" />

> 📘 **Note**
>
> **Enriched engagement type:**
>
> * As part of the integration with TikTok, TikTok is reporting engaged views and engaged clicks to AppsFlyer.
> * Engaged views and Engaged clicks has the priority of a click and are using the click lookback window.
> * Learn more <Anchor target="_blank" href="/marketers/docs/about-enriched-engagement-types">HERE</Anchor>

<div data-zendesk-anchors="01H8VVCC8G3ZXZJMHSMJ67GMG4=overview set-up-tiktok-for-business-integration=set-up-tiktok-for-business 01H8VVCC8GPY4SEFGK30Q1BJZ6=set-up-tiktok-for-business 01H8VVCC8G0KR4AA2HD9S8QBKD=activate-partner 01H8VVCC8G0Z6ZHC10KVY9CGGQ=advanced-data-sharing h_01_advanced-matching-data-sharing=advanced-matching-data-sharing 01H8VVCC8GSDPSNN0AJPVZPR8P=general-settings 01H8VVCC8GW677RN6R6CV35KGG=default-postbacks h_NEW_ID=share-organicnon-organic-indication share-organic-non-organic-indication=share-organicnon-organic-indication 01H8VVCC8GK8VFPBEPAMVHCAWM=install-attribution h_01K6D37PG96P2MG99BETK25GYA=reinstall-attribution reengagement-attribution=re-engagement-attribution 01H8VVCC8HHG5290PYF0BT29QA=re-engagement-attribution h_01HNWSTJZPFQVQ5C8M0JA1J0T5=ignore-active-users-for-retargeting inapp-event-postbacks=in-app-event-postbacks 01H8VVCC8HHZRFQ2T1X478YZMP=in-app-event-postbacks 01H8VVCC8HWDC9A03FRY5BC87Y=for-roi360-subscribers h_01JJM8MPX2X37WVR86S7786S06=deep-linking-with-tiktok-for-business h_01HVQR1TC5WVRDS24R9ZKD2HW2=access-tiktok-conversion-data-via-appsflyers-gcd-api-for-deep-linking measure-app-activity-for-nonapp-campaigns=web-to-app-measure-app-activity-for-non-app-campaigns h_01J7MYAMBQ8M0JN005FSXQDZNS=web-to-app-measure-app-activity-for-non-app-campaigns 01H8VVCC8HVNNQ9PJS4ZQCVDNS=set-up-tiktok-for-business-for-agencies h_01HHVGS94CB9XC0T63VFDZ18JS=agency-limitations h_01M22GT5M1VJ691TX74VN18SYX=send-complex-in-app-events-to-tiktok h_01K9AGYS6XCDS3193ZAK7Z208F=smart-plus-campaigns-reporting h_01K9AGYS6XSXJ9DD6XYDHVYMYK=how-smart-plus-campaigns-are-structured h_01K9AGYS6XYT763ST1H1T4SXT8=how-smart-plus-data-is-reported-in-appsflyer" />