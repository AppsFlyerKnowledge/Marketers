---
title: Meta Ads—Web integration setup for PC and console apps
metadata:
  keywords:
    - Marketers
    - PC & Console Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roi-tamir
    - Marketers
    - PC & Console Attribution
  created_at: '2023-09-20T09:54:52Z'
  edited_at: '2026-11-16T20:21:55Z'
  id: 18704273772689
  locale: en-us
  section: Meta ads
  section_id: 6551109855761
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/18704273772689-Meta-Ads-Web-integration-setup-for-PC-and-console-apps
---
> **At a glance:** Learn how to integrate Meta Web for PC and console apps with AppsFlyer and set up campaigns in Meta Web.

<div id="important" />

> 🚧 **Important!**
>
> This integration is only available for PC and console apps, such as Steam, Epic, or Native PC. For mobile apps, see the <Anchor target="_blank" href="/marketers/docs/meta-ads-integration-setup">Meta ads integration setup</Anchor> page.

<div id="overview" />

## Overview

This article contains information and steps on how to set up and use Meta Web for PC and console apps with AppsFlyer. This includes:

* [Activating the partner integration in AppsFlyer](#activating-partner-in-appsflyer).
* [Setting up Meta Web in AppsFlyer](#setting-up-meta-web-in-appsflyer).
* [Setting up campaigns in Meta for PC and console apps](/docs/meta-ads-web-integration-setup-for-pc-and-console-apps#setting-up-campaigns-in-meta-web-for-pc-and-console-apps).

<div id="prerequisite" />

### Prerequisite

Before activating the Meta Web integration, make sure you have a [business account in Meta Business Manager](https://www.facebook.com/business/help/1710077379203657?id=180505742745347).

<div id="activating-partner-in-appsflyer" />

## Activating partner in AppsFlyer

**To activate the partner integration:**

1. In AppsFlyer, from the side menu, go to **Collaborate** > **Partner Integrations > Marketplace** tab.
2. Search for **Meta Web**.
3. Click **Integrate**. You’re directed to the setup page.
4. In the **Integration** tab, turn on **Activate partner**.  
   **Note:** The toggle must stay on (<Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation">activated</Anchor>) for as long as you work with the partner.
5. Complete the configuration using the relevant tabs, as described in the next section.

<div id="setting-up-meta-web-in-appsflyer" />

## Setting up Meta Web in AppsFlyer

In this part of the setup, you can also set up postbacks to Meta Web. The Meta Web (metaweb\_int) integration uses a Conversions API tool provided by Meta ads for advertisers to send data from their **PC and console apps** directly to Meta's servers. Such data may include user actions, such as purchases, registrations, and other types of conversions performed on non-mobile platforms (websites or applications). The data is then used by Meta ads to optimize ad targeting, measure ad performance, and build custom audiences for retargeting.

The integration with Meta Web only supports sending postbacks for installs and in-app events.

<div id="integration-tab" />

<Accordion title="Integration tab">

The **Integration** tab includes a number of sections, as described below.

<div id="activate-partner" />

#### Activate partner

To configure the integration, you must first turn on the **Activate partner** toggle.

<div id="general-settings" />

#### General settings

* **Pixel ID:** Enter the Pixel ID. You can retrieve it from your Meta ads Manager:
  1. From the <Anchor target="_blank" href="https://www.facebook.com/ads/manager">Ads manager</Anchor> side menu, go down to **All tools** > **Events Manager**.   
     **Note:** Make sure you have the correct business selected from the drop-down on the top right.
  2. From the **Events Manager** side menu, select **Data sources**. You'll see a list of your pixels. If you don’t have a pixel for the selected business, you can create one through the same view.
  3. Copy the pixel ID showing under the pixel name and paste it into the Pixel ID field of the AppsFlyer integration.  
     <Image align="center" alt="pixel id3.png" src="https://files.readme.io/77969160b04357d056f2eee435a61314b95225f43e03cb31dd21a80dceef0dae-20748699506193.png" width="283px" />
* **Access token:** Enter the access token. To retrieve it, follow [these instructions](https://developers.facebook.com/docs/marketing-api/conversions-api/get-started#access-token).
* **Limit Meta ads use of users’ personal information (CCPA):** Turn on this toggle to enable compliance with <Anchor target="_blank" href="/marketers/docs/send-opendsr-api-requests">data protection laws</Anchor>.  
  **Note:** Complying with CCPA privacy regulations limits the data coming from Meta ads users based in California.

<div id="enable-view-through-attribution" />

#### Enable view-through attribution

AppsFlyer supports view-through attribution for Meta Web campaigns using probabilistic modeling (PMOD) and <Anchor target="_blank" href="/marketers/docs/meta-ads-create-web-based-campaigns#set-up-smart-script-crossplatform-landing-page">Smart Script</Anchor> or <Anchor target="_blank" href="/marketers/docs/meta-ads-create-web-based-campaigns#set-up-smart-banners-landing-page">Smart Banner</Anchor>-enabled landing page. This allows AppsFlyer to attribute app installs that result from users viewing an ad and then later installing the app, even across platforms, without requiring a direct click.

When a user clicks a Meta Web ad and lands on a <Anchor target="_blank" href="/marketers/docs/meta-ads-create-web-based-campaigns#set-up-smart-script-crossplatform-landing-page">Smart Script</Anchor> or <Anchor target="_blank" href="/marketers/docs/meta-ads-create-web-based-campaigns#set-up-smart-banners-landing-page">Smart Banner</Anchor>-enabled landing page, AppsFlyer can attribute the downstream app install. If available, the `fbclid` will be included in the postback to Meta to enhance attribution fidelity.

**To enable view-through attribution:**

1. In AppsFlyer, from the sidebar, open **Active Integrations** > **Meta web ads**.
2. In the **Integration** tab, scroll to the **Install attribution** section.
3. Turn on **Install view-through attribution**.
4. **[optional]** Turn on **Cross-platform equal attribution priority** and set its lookback window. For more information, see <Anchor target="_blank" href="/marketers/docs/set-up-cross-platform-links-for-multi-device-campaigns#step-3-enable-equal-priority-for-crossplatform-impressions">Enable equal priority for cross-platform impressions</Anchor>.
5. Open the **Attribution link** tab.
6. Scroll to the **View-through attribution** section and set the **view-through lookback window** (up to 24 hours).
7. Click **Save integration** to apply your settings.

<div id="default-postbacks" />

#### Default postbacks

Postbacks for installs are automatically sent to Meta Web. In the **For Users From** field, select one of the following:

* **This Partner Only** to ensure that in-app event postbacks are sent exclusively for events performed by users who originated from this partner.
* **All media sources, including organic,** are to ensure that in-app event postbacks are sent for events performed by users who originated from this partner, other partners, or from organic sources.

<div id="in-app-event-postbacks" />

#### In-app event postbacks

Configure mapping of in-app event postbacks sent to Meta Web. These events can be viewed in the <Anchor target="_blank" href="https://www.facebook.com/business/help/1541268312717919?id=818859032317965">Meta Events Manager</Anchor>:

1. Turn on **In-app event postbacks**.
2. Click **Add event** to add an SDK or server-to-server event to the list. The following table describes the fields to complete:

| Parameter name | Description |
| --- | --- |
| **AppsFlyer event** | The name of the event, as received by AppsFlyer either from the SDK integrated into your app or from server-to-server events.<ul><li>Click **Add item**, enter the event name, and click ![check.png](https://files.readme.io/66d595d0ac8a01489ce810bbd3865fca2556342086dc6b20f26fa3d7b7e3afc2-19124971382289.png).</li></ul> |
| **mapped to partner event** | The unique name or ID of each event, as defined on the partner's side.<ul><li>Select from the dropdown box the most suitable pre-defined partner event or select CUSTOM.</li></ul> |
| **for users from** | <ul><li>**This Partner Only** to ensure that in-app event postbacks are sent exclusively for events performed by users who originated from this partner.</li><li>**All media sources, including organic,** are to ensure that in-app event postbacks are sent for events performed by users who originated from this partner, other partners, or from organic sources.</li></ul> |
| **including** | **Values and revenue:** All event parameters, including the revenue value (if exists in the event), are sent in the postback. |

3. [Optional] Click the **Add condition**<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/16d37e5cdb84468be45960c7927ad721fd5ba0ca67f4bdcd0d71c4bb551db85f-18704290233873.png" width="30px" />icon to <Anchor target="_blank" href="/marketers/docs/in-app-event-postback-configuration#conditional-in-app-event-postbacks">set conditions</Anchor> for an event.
4. Set the **In-app event postback window**, if required (read more about <Anchor target="_blank" href="/marketers/docs/in-app-event-postback-configuration#in-app-event-postback-window">in-app event postback window configuration</Anchor>).
5. Click **Save integration**.
6. [Optional] After saving the integration, while remaining on the configuration page, you can integrate more of your apps with the partner:
   1. From the top-left corner, under the partner name, click the app name to open the list of apps.
   2. Select a different app from the drop-down list.
   3. Repeat the integration steps for the selected app.

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Attribution link tab">

Generating an attribution link in the AppsFlyer UI isn't currently available. However, you can either use a cross-platform landing page with SmartScript or create a direct attribution link for your app (see table below).

| Option | Actions | Who's involved |
| --- | --- | --- |
| Cross-platform landing page | **Recommended**: For when your campaign promotes an app that's also available on multiple platforms, like Epic and Steam.<br /><br /><Anchor target="_blank" href="/marketers/docs/ctv-pc-and-console-platform-attribution-concepts#landing-page">Learn about cross-platform landing pages</Anchor><br /><br /><Anchor target="_blank" href="/marketers/docs/cross-platform-landing-pages-with-smart-script">Learn how to set up a cross-platform landing page</Anchor><ul><li>Make sure all relevant URL parameters (that are later captured by the Smart Script) are appended to the ad URL</li><li>Make sure the script takes FBCLID from the incoming URL and adds it to the generated link. Meaning, map the outgoing FBCLID URL param `fbclid` to the incoming URL param `fbclid`. **Note**! To display in AppsFlyer raw data reports, the incoming `fbclid` param must also be mapped to one of the outgoing params  `af_sub[1-5]`.</li><li>Optional: Use Meta’s dynamic URL macros instead of hard-coding the values manually. <Anchor target="_blank" href="https://www.facebook.com/business/help/2360940870872492">Learn more</Anchor></li></ul> | Marketer (may require developer assistance) |
| Direct attribution link | If you don't use a cross-platform landing page, because you only have 1 app on 1 platform, you can create direct attribution links to place behind ads.<br /><br /><Anchor target="_blank" href="/marketers/docs/ctv-pc-and-console-platform-direct-attribution-links">Learn how to create direct attribution links</Anchor><ul><li>Make sure the mandatory parameters are included in your link:<ul><li>af\_media\_source</li><li>af\_campaign\_id</li><li>af\_r</li></ul></li></ul>Template to use for Meta Web ad link:<br /><br />`https://engagements.appsflyer.com/v1.0/c2s/click/app/{platform}/{app_id}?af_media_source=metaweb_int&af_campaign_id={{campaign.id}}&af_campaign={{campaign.name}}&af_adset={{adset.name}}&af_adset_id={{adset.id}}&af_ad={{ad.name}}&af_ad_id={{ad.id}}&af_r={encoded landing page and URL params}`<br /><br />Sample link of a Meta Web ad link leading to Steam: `https://engagements.appsflyer.com/v1.0/c2s/click/app/steam/123456?af_media_source=metaweb_int&af_campaign_id={{campaign.id}}&af_campaign={{campaign.name}}&af_adset={{adset.name}}&af_adset_id={{adset.id}}&af_ad={{ad.name}}&af_ad_id={{ad.id}}&af_r=https%3A%2F%2Fstore.steampowered.com%2Fapp%2F440%2FTest_app2%2F%3Futm_term%3Dhello`<br /><br />**Note**: The template includes some dynamic URL parameters supported by Meta. If you prefer, you can replace them with real values manually. <Anchor target="_blank" href="https://www.facebook.com/business/help/2360940870872492">Learn more about Meta dynamic URL parameters</Anchor> | Marketer |

</Accordion>

<div id="cost-tab" />

<Accordion title="Cost, clicks and impressions">

**Cost:** Cost is supported for PC and console apps for ROI360 customers. To get cost data, configure the cost integration with Meta ads in **Cost settings** or in the **Cost** tab. For more information, see <Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data">Set up ROI360 cost API to measure cost data</Anchor>.

**Clicks and impressions:** Clicks and impressions are supported for non-ROI360 customers. To get them, configure the SRN integration with Meta ads via the **Cost** tab of Meta Web.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Ad revenue tab">

Ad revenue isn't available for Meta Web.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Permissions tab">

Currently, permissions aren't granted to Meta Web.

</Accordion>

<div id="setting-up-campaigns-in-meta-web-for-pc-and-console-apps" />

## Setting up campaigns in Meta Web for PC and console apps

**When you set up your new campaign**:

* Select a campaign objective. We recommend selecting one of the following:
  * **Sales**: This lets Meta optimize towards a specific event (your main KPI).
  * **Traffic**: This lets Meta optimize towards ad clicks. This should only be used if you don’t have other KPIs or if the volume of other KPI events is too low.
  * **Custom**: If you want to set a custom event (as your campaign objective). **Note:** To enable the custom event to appear as a campaign objective on Meta's dashboard, first set up the custom event in AppsFlyer.
* Select **Website** as the conversion location.
* When you name your Facebook conversion pixel, enter the same pixel ID you entered for metaweb\_int in the AppsFlyer Partner Marketplace.
* When you enter the website URL as the destination for your ad, the URL should be for one of the following:
  * Web landing page (recommended when you have an app on multiple platforms)
  * Store URL (recommended when your app is in a single app store, on a single platform)

<div id="view-web-to-app-attribution-data" />

## View web-to-app attribution data

Although web-based conversion events are sent to Meta under the original `metaweb_int` PID, they are reported in the AppsFlyer dashboard and raw data reports under the `Facebook Ads` PID. This applies to both primary conversion events and conversion assist events.

This unified reporting view lets you analyze both web and app campaign performance in one place, including cost reporting for ROI360 customers.

<div id="view-in-the-dashboard" />

### View in the dashboard

All Meta web-to-app attributions appear under `Facebook Ads` in the Overview and Activity dashboards. This provides a single, consolidated view of campaign results across platforms. Use standard filters and breakdowns to compare app and web traffic within your Meta Ads data.

<div id="view-in-raw-data-and-api-reports" />

### View in raw data and API reports

* **Raw data exports and API responses** include the `Facebook Ads` PID in the `media_source` field for Meta web activity. To verify web campaign setup details, refer to the `original_url` field that shows `metaweb_int` as the PID used during the creation of web campaigns.
* **Postback reports** show `metaweb_int` as the original media source to which the postback was sent.

<div id="traits-and-limitations" />

## Traits and limitations

| Trait | Remarks |
| --- | --- |
| Predicted LTV | To send `predicted_ltv` to Meta’s Conversions API, include a field named `af_predicted_ltv`, which carries the predicted LTV value, in the event’s `event_value` or `custom_data` object. |

<div data-zendesk-anchors="h_01HE2XD0FSY0QMJSKVC0FHHK5P=important h_01HK4QHRJG6WTN9P6ZG83XQ6AY=overview h_01HFXV8HPGCRGYPEW0NPJ0NR0S=prerequisite activate-partner=activating-partner-in-appsflyer h_01HFXV8HPH3N4DBKKTQE6DK7FK=activating-partner-in-appsflyer setting-up-metaweb-in-appsflyer=setting-up-meta-web-in-appsflyer 01H88VAJH3VENKYVRQY5RXN63P=setting-up-meta-web-in-appsflyer 01H88VAJH3VZ4GPVE7XXMKTZ2P=integration-tab activate-partner::1ca30957=activate-partner h_01HFXV8HPH6X92YETNAGZ910AV=activate-partner transaction-id=general-settings h_01HARQDVEDA206D0BBXBC6WEHH=general-settings enable-viewthrough-attribution=enable-view-through-attribution h_01ZXVWB1ZYKK4DP38QY1RMEY6M=enable-view-through-attribution 01H88VAJH3WE9Z0971WMBRBJRS=default-postbacks inapp-event-postbacks=in-app-event-postbacks 01H88VAJH3AS37MVF75GANWX4B=in-app-event-postbacks 01H88VAJH31GZ4KAY280ZRB8MA=attribution-link-tab 01H88VAJH3RM95V449B6DF8B4D=cost-tab 01H88VAJH3A2Q0CZXQQZMW6YRC=ad-revenue-tab 01H88VAJH30TCC574W2DH7R2A2=permissions-tab h_01HK4S03KVAN99YKXTHAKCT420=setting-up-campaigns-in-meta-web-for-pc-and-console-apps meta%20view=view-web-to-app-attribution-data view-webtoapp-attribution-data-from-november-2-2025=view-web-to-app-attribution-data h_01K88J8JFNEYBZNR18133NMRP9=view-web-to-app-attribution-data h_01K88J8JFNMHCVZ0C34E3D7AST=view-in-the-dashboard h_01K88J8JFN8W2572N92466YFZQ=view-in-raw-data-and-api-reports h_01KQAE3JKMQ6ZEATDAEXBC4PT6=traits-and-limitations" />
