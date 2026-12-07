---
title: Xsolla integration with AppsFlyer
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2024-03-25T06:20:28Z'
  edited_at: '2026-11-22T10:37:30Z'
  id: 23593013687185
  locale: en-us
  section: 3rd-party platforms
  section_id: 6551199962257
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/23593013687185-Xsolla-integration-with-AppsFlyer
---
> **At a glance:** Xsolla, an AppsFlyer integrated partner, is a gaming commerce tech partner specializing in payment processing outside of traditional app platforms. The integration between Xsolla and AppsFlyer enables Xsolla to automate Web Shop purchases and revenue to be sent to AppsFlyer, to present the full ROAS and LTV of the game, including purchases made in the Xsolla Web Shop.

<div id="important" />

> 🚧 **Important!**
>
> <Anchor target="_blank" href="/marketers/docs/about-raw-data-identifier-restrictions#media-source-restrictions">Some media sources</Anchor> restrict sharing data with third parties. Therefore, postbacks for restricted events won't be sent to this partner, regardless of the configured selection for sending postbacks.

<div id="integration-types" />

## Integration types

There are two available integration methods with Xsolla:

* [Tech partner integration](#setting-up-the-tech-partner-integration): This integration enables Xsolla to send Web Shop purchases and revenue as mobile in-app events, thereby enhancing the mobile app campaign ROAS and LTV beyond the standard App store purchases.
* [Web integration](#setting-up-the-web-integration): This integration enables Xsolla to send Web Shop visits, purchases, and revenue to your AppsFlyer website app, so AppsFlyer can measure the performance of web campaigns that send game users directly to the Web Shop.

**Prerequisites:**

* Before setting up the integration, make sure you <Anchor target="_blank" href="/marketers/docs/partner-integrations#contact-details">contact the partner</Anchor> and open an account with them.
* To enable the integration to function properly, make sure to share the Customer User ID (CUID) with AppsFlyer, and that it matches the user ID shared with Xsolla. This alignment allows users to log in to Xsolla's Web Shop and ensures that user data is accurately sent to AppsFlyer.

<div id="setting-up-the-tech-partner-integration" />

## Setting up the tech partner integration

**Prerequisite:** An account with the partner. If you don't have an account, contact the partner to open one before setting up the integration.

**To set up a new integration:**

1. In AppsFlyer, go to **Collaborate > Partner Integrations > Marketplace** tab.  
   (**To edit an existing integration:** Go to **Collaborate > Partner Integrations > Active integrations** tab.)
2. Select the relevant app.
3. Search for the partner and select **Integrate**.
4. In the **Integration** tab, turn on the **Activate partner** toggle.   
   **Note:** The toggle **must stay on (active) as long as you work with the partner**. <Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation">Learn more</Anchor>
5. Complete the configuration using the relevant tabs, as described below. Learn more about <Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner">partner integrations.</Anchor>

The configuration window only uses the **Integration** tab.

<div id="integration-tab" />

<Accordion title="Integration tab">

<div id="activate-partner" />

#### Activate partner

On your first visit, you'll need to turn on the **Activate partner** toggle to set up the integration. The toggle must remain on for as long as you work with Xsolla. Learn more about <Anchor target="_blank" href="/marketers/docs/partner-activation-deactivation">partner activation</Anchor>.

<div id="advanced-privacy" />

#### Advanced Privacy

For iOS apps, the <Anchor target="_blank" href="/marketers/docs/apply-aggregated-advanced-privacy-framework">Advance Privacy</Anchor> toggle appears. When turned on, it limits the sharing of user identifiers with the partner. Note that when the <Anchor target="_blank" href="/marketers/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy</Anchor> toggle is turned on in the App Settings, **Advanced Privacy (for iOS 14.5+ and later)** is turned on and locked by default.

<div id="default-postbacks" />

#### Default postbacks

AppsFlyer sends default postbacks to Xsolla following user installs. Use this section to <Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner#default-postbacks">define these postbacks</Anchor>.

* **Off:** Install postbacks aren't sent to Xsolla.  
  **Note:** Xsolla's integration with AppsFlyer doesn't require sending install postbacks. Therefore, it's recommended to set it to Off.
* **All media sources, including organic:** Install postbacks are sent for events attributed to any partner and for organic events.

<Image align="center" alt="default_postbacks.png" src="https://files.readme.io/e389805491550a494a4d65ae239604fb0210d7c89fce524adaa2ca7d3a3f8ae5-23593013683345.png" />

<div id="in-app-event-postbacks" />

#### In-app event postbacks

In this section, you can map your AppsFlyer events with your partners via postbacks.

<Image align="center" alt="xsolla-af-login-3.jpg" src="https://files.readme.io/6b694389980e67023a506e0fc8c302f0512d12681e44d3d3a414c511d6dd83e4-26908967996177.jpg" />

1. Turn on **In-app event postbacks**.
2. Click **Add event** to add an SDK or server-to-server event to the list.
3. Complete the following parameters:

| Parameter Name | Description |
| --- | --- |
| **AppsFlyer event** | The name of the event, as received by AppsFlyer either from the SDK integrated into your app or from server-to-server events.<br /><br />**Note:**<ul><li>For Xsolla, make sure to add the `af_login` event or any other event that represents user login to the mobile app, as shown in the screenshot above.</li></ul> |
| **mapped to partner event** | Enter the corresponding event name you want to send to Xsolla. Xsolla's naming is flexible and any name can be used in this field. |
| **for users from** | Select **All media sources, including organic** to send postbacks for events attributed to any partner and for organic events. |
| **including** | <ul><li>**No values & no revenue**: Send just the event itself without any parameters (values or revenue).</li><li>**Values & no revenue**: Send all the parameters **excluding** the revenue value.</li><li>**Values & revenue**: Send all the event parameters, **including** the revenue value (if exists in the event).</li></ul>Note: Xsolla's integration with AppsFlyer doesn't require sending values or revenue. Therefore, any option selected is applicable. |

4. Click **Save Integration**.

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Attribution link tab">

Attribution links aren't available for Xsolla.

</Accordion>

<div id="cost-tab" />

<Accordion title="Cost tab">

Cost data isn't supported in the integration with Xsolla.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Ad revenue tab">

Ad revenue data isn't supported in the integration with Xsolla.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Permissions tab">

Permissions aren't available for Xsolla.

</Accordion>

<div id="setting-up-the-web-integration" />

## Setting up the Web integration

This integration measures Web Shop visits and purchases, attributes them to your web campaigns, and shows them in the Web Performance Measurement reports.

<div id="important-1" />

> 🚧 **Important**
>
> People-Based Attribution (PBA) is being deprecated on November 30, 2026, and replaced by <Anchor target="_blank" href="/marketers/docs/web-performance-measurement-overview">Web Performance Measurement</Anchor>. If you already use the PBA Web SDK integration with Xsolla, follow [Migrating an existing PBA integration](#migrating-an-existing-pba-integration) below.

<div id="setting-up-the-web-sdk-integration" />

### Setting up the Web SDK integration

**To set up the integration:**

1. **In AppsFlyer:** <Anchor target="_blank" href="/marketers/docs/adding-an-app-to-appsflyer#web">Add a website app</Anchor>.
   1. Use your Web Shop domain as the website URL. For example, if your Web Shop domain is www.webshop.com, use it as the website URL.
   2. Follow the full <Anchor target="_blank" href="/marketers/docs/onboard-web-performance-measurement">onboarding steps</Anchor>.
2. **In AppsFlyer:** Copy the <Anchor target="_blank" href="/marketers/docs/integrate-appsflyer-web-sdk#1-obtain-your-keys">**Web SDK ID**</Anchor> from the app settings page of the website app.
3. **In Xsolla:** Connect AppsFlyer to your Xsolla Publisher Account:
   1. Open your project in your <Anchor target="_blank" href="https://publisher.xsolla.com/">Publisher Account</Anchor>.
   2. Select your site and click **Configure**.
   3. On the **Site settings** tab, go to the **Apps** section.
   4. In the **AppsFlyer** block, click **Connect**.  
      <Image align="center" alt="xsolla-connect.jpg" src="https://files.readme.io/e29b2444769092cc6ea8e6b0fe0cf7753b65c6d5eef5770b920d5604f922d6c0-28569784464913.jpg" />
   5. In the **AppsFlyer Dev Key** field, paste the **Web SDK ID** you copied in step 2.
   6. Click **Connect**.

<div id="migrating-an-existing-pba-integration" />

### Migrating an existing PBA integration

If Xsolla is already connected with your PBA web Dev Key, you keep the same Dev Key and don't need to change anything in Xsolla.

**In AppsFlyer:** When you <Anchor target="_blank" href="/marketers/docs/adding-an-app-to-appsflyer#web">add a website app</Anchor>, in the **Web SDK ID** field, select your existing web Dev Key (the one entered in Xsolla).

<div id="identifying-xsollas-events-in-appsflyer" />

## Identifying Xsolla's events in AppsFlyer

<div id="tech-partner-s2s-integration" />

### Tech partner (S2S) integration:

Xsolla sends AppsFlyer 2 in-app events:

* **xsolla-billing-payment** - Item purchased
* **xsolla-billing-refund** - Item purchase refund

Both events are part of the mobile app in-app events.

<div id="web-performance-measurement-integration" />

### Web Performance Measurement integration:

Xsolla sends AppsFlyer Web Shop visits and multiple web events, customized to the specific advertiser activity. The most important one is named "PURCHASE" and contains revenue.

Xsolla's visits and events appear in the Web Performance Measurement dashboard of your website app, and in the <Anchor target="_blank" href="/marketers/docs/export-web-performance-measurement-report-data-from-data-locker">End User Events report in Data Locker</Anchor>.

<div id="traits-and-limitations" />

<Accordion title="Traits and limitations">

PC / Console support - the AppsFlyer integration with Xsolla does not support PC / Console Apps at this phase

</Accordion>

<div id="see-also" />

> 📄 **See also**
>
> * <Anchor target="_blank" href="https://developers.xsolla.com/solutions/web-shop/analytics/appsflyer/">Xsolla documentation</Anchor>

<div data-zendesk-anchors="h_01HST42K52VQDWCWGP7TQVFB2X=important h_01J3DB8MCNQKKKCV1M39KN7Q0H=integration-types setting-up-xsolla=setting-up-the-tech-partner-integration h_01HST42K52JKQ70F7Y5PHDZAZ5=setting-up-the-tech-partner-integration h_01HST42K52YZMTE3C2TBTK865M=integration-tab h_01HST42K52RCTSGRNRCJ1C70NP=activate-partner h_01HST42K52BBJ6JS5KM0WCN6CF=advanced-privacy h_01HST47F5BXWV5W8BNHS9M2MTN=default-postbacks inapp-event-postbacks=in-app-event-postbacks h_01H9FKEAV3GG6X17X3NCCSWJAS=in-app-event-postbacks h_01HST42K53GSMD91ACXY9DMP7S=attribution-link-tab h_01HST42K53D0PPXTM7MHBQ8P04=cost-tab h_01HST42K53YS8N6G2V0279F5GA=ad-revenue-tab h_01H9FKEAV3ZNKMZSG76B61H2AS=permissions-tab h_01M81DA102THXHZJ433JDP1WED=setting-up-the-web-integration h_01M81DA102CT8PD9SWWB3NXBGF=important-1 h_01M81DA1021HGD15W36C38G18R=setting-up-the-web-sdk-integration h_01M81DA102SKWV7NNDR3FH38VN=migrating-an-existing-pba-integration h_01JMHXRGB60RVZ399FNHS18ZHZ=identifying-xsollas-events-in-appsflyer h_01JMHXS5MZ7B781WNNVYMDGGFY=tech-partner-s2s-integration h_01M81DA102SJ4P6F9P3Q9HMGQA=web-performance-measurement-integration h_01JN0HXSEJV9JPAXGSBM7B3X7X=traits-and-limitations h_01J1C78W0MP8KXFB4251FKWJBX=see-also" />
