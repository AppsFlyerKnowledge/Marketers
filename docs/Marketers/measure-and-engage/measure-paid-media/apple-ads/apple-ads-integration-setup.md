---
title: Apple Ads integration setup
metadata:
  keywords:
    - cost
    - Advertisers
    - apple search ads
    - asa
    - apple ads
    - apple search advanced
    - apple search ads campaign group
    - apple keywords
    - apple searchads
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2016-08-31T09:04:38Z'
  edited_at: '2026-11-08T10:56:39Z'
  id: 213747963
  locale: en-us
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/en-us/articles/213747963-Apple-Ads-integration-setup
---
> **At a glance:** Apple Ads, an AppsFlyer Self-Reporting Network (SRN) partner, helps users find your app in the App Store using keywords.

<Image align="center" alt="medium_originaljpeg_apple_ads_logo_blk_highres_720 (1) (1).jpg" src="https://files.readme.io/f89d1a5ec1a1de2ec2dfdec7465465fc2be73e0cf41ddd6be8b2e3f62de3c9e8-47598828154001.jpg" width="719px" />

App relevance determines if your ad is the one displayed in response to a search query in the App Store. User response to an ad is a signal of ad relevance. Apple Ads uses user responses as a signal to decide which ads to display most often.

<div id="note" />

> 📘 **Note**
>
> * AppsFlyer supports Apple Ads view and click-based mobile attribution, user retargeting, and cost data via API (with an ROI360 subscription).
> * Starting September 1, 2026, Apple Ads adds an exact timestamp to all iOS attribution claims.

<div id="set-up-apple-ads-integration" />

## Set up Apple Ads integration

<Accordion title="Get started">

**Prerequisite**

* The most recent version of the AppsFlyer iOS SDK is adopted

**Set up Apple Ads in AppsFlyer:**

The setup is done from the **Active Integrations** page, but to find new partners you must first go to the <Anchor target="_blank" href="/marketers/docs/partner-integrations">Partner Marketplace</Anchor>. Complete the configuration using the relevant tabs, as described below.

<div id="note-1" />

> 📘 **Note**
>
> Before setting up an integration, make sure you contact the partner and open an account with them.

</Accordion>

<Accordion title="Integration tab">

Apple Ads, an SRN, integrates with AppsFlyer via API. As such, there are no postback settings. Complete the following sections according to your attribution goals.

<table><thead><tr><th>Section </th><th>Details</th></tr></thead><tbody><tr><td>Integration activation</td><td><p><strong>To set up a new integration:</strong></p><ol><li>In AppsFlyer, go to <strong>Collaborate &gt; Partner Integrations &gt; Marketplace</strong> tab.</li><li>Select the relevant app. </li><li>Search for the partner and select <strong>Integrate</strong>.</li><li>In the <strong>Integration</strong> tab, turn on the <strong>Activate partner</strong> toggle. Keep it on as long as you work with the partner.</li><li>Complete the configuration using the relevant tabs, as described below.</li></ol><p><strong>To edit an existing integration:</strong></p><p>In AppsFlyer, go to <strong>Collaborate &gt; Partner Integrations &gt; Active integrations</strong> tab, search for the partner, and make your changes.</p></td></tr><tr><td>Install click-through attribution</td><td><ol><li><p><strong>Set the Install click-through lookback window</strong><br/>Set the maximum time from ad click to install. Doing so enables AppsFlyer to attribute installs (first launches) taking place within the lookback window to Apple Ads.</p><ul><li> <strong>Range:</strong> 1–30 days</li><li> <strong>Default:</strong> 30 days</li></ul><p>For more information, see <a href="./set-up-lookback-windows" target="_blank">Lookback windows explained</a>.</p></li></ol><ol><li> <strong>Pre-registration (Pre-order) campaigns measurement</strong><br/>If you run pre-registration campaigns for iOS apps, set the pre-registration campaign lookback window. <br/>This slider determines the lookback window used to attribute installs to pre-registration campaigns.<br/>The pre-registration lookback window allows attribution of installs that happen when pre-registered (pre-ordered) apps are released, linking them back to the original ad engagement. <ul><li> <strong>Range:</strong> 1–90 days</li><li> <strong>Default:</strong>  90 days</li></ul></li></ol></td></tr><tr><td>Install view-through attribution</td><td><ol><li><p><span><strong>Set the install view-through lookback window</strong></span><br/>Set the maximum time from ad view to install. AppsFlyer attributes installs (first launches) that occur within this window to Apple Ads. <strong>Note:</strong> The install view-through lookback window slider supports only hours (max: 24h, default: 24h). </p><ul><li> <strong>Range:</strong> 1–24 hours</li><li> <strong>Default:</strong>  24 hours</li></ul><p>For more information, see <a href="./set-up-lookback-windows" target="_blank">Lookback windows explained</a>.</p></li><li> <strong>Pre-registration (Pre-order) campaign measurement</strong><br/>If you run pre-registration campaigns for iOS apps, set the pre-registration campaign lookback window.<br/>This slider determines the lookback window used to attribute installs to pre-registration campaigns.<br/>The Pre-registration lookback window allows attribution of installs that happen when pre-registered (pre-ordered) apps are released, linking them back to the original ad engagement.<ul><li> <strong>Range:</strong> 1–61 days</li><li> <strong>Default:</strong> 61 days</li></ul></li></ol></td></tr><tr><td rowspan="2">Reinstalls </td><td><p><strong>Reinstall attribution</strong></p><p>If <strong>Reinstall attribution is</strong> on, AppsFlyer can attribute reinstalls to Apple Ads.</p><p>Reinstall attribution lookback window settings are set according to the install attribution settings.</p><p>If the user is within the <a href="./set-up-re-attribution-window" target="_blank">re-attribution window</a> (set at the time of the original install), the install is attributed to Apple Ads as a reinstall.</p><p>The reinstall can be seen in the retargeting view of the Overview dashboard.</p><p>The <strong>Store reinstall</strong> raw data field is set to true. </p><p>Currently, Apple Ads retargeting does not support re-engagements.</p></td></tr><tr><td><p><strong>Inactivity window</strong></p><p>Set the user <a href="./set-retargeting-inactivity-window" target="_blank">inactivity threshold</a> (in days) to control the impact of retargeting campaigns. </p></td></tr><tr><td>Postbacks</td><td>Currently, Apple Ads integration doesn't support postbacks.  </td></tr></tbody></table>

</Accordion>

<Accordion title="Cost tab">

The cost integration provides the following aggregated data:

* Cost data for your campaigns, ad sets, geos/countries, and keywords. See the <Anchor target="_blank" href="/marketers/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">ad network cost integration table</Anchor> for full details on the supported dimensions, metrics, and features.  
  **Note:** Cost data requires an ROI360 subscription.
* Data on clicks, impressions, and enriched data—keywords, campaign names, and ad sets.

<div id="note-2" />

> 📘 **Note**
>
> * The use of multiple Apple Ads accounts is supported. In other words, if you run campaigns for the same app using different Apple Ads accounts, AppsFlyer can receive this data from all accounts.
> * Multiple users in the same Apple Ads account can each connect their own Apple Ads cost integration. AppsFlyer keeps each cost integration separate. When another user from your Apple account creates new cost integration with Apple, your connection stays as it is and isn't overwritten. Each cost integration pulls cost data based on the Apple Ads permissions of the signed-in user.
> * Cost data for "campaign groups" is not supported by the Apple Ads reporting API, so "campaign group" data is not available in AppsFlyer.
> * To sign in with Apple, you need Apple Ads **Campaign Group Manage** permissions (either Account Read Only or Account Read and Write).
> * When you sign in with Apple, authorization of Apple Ads campaign groups isn't cumulative. This means that when you integrate a new app, the authorization for campaign groups selected in previous apps is revoked unless they are selected again.
> * When you sign in with Apple, you can't use a federated login.

**To enable cost, clicks, impressions, and enriched data:**

* Follow <Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">these integration instructions</Anchor>

<Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#view-cost-api-status">View your cost API status</Anchor> and the last time AppsFlyer managed to pull matching cost data in either the cost (and ad revenue) integration status dashboard or the individual ad network dashboard.

</Accordion>

<Accordion title="Permissions tab">

<Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner#permissions-tab">Setting ad network and agency permissions.</Anchor>

</Accordion>

<div id="set-up-agencies-and-apple-ads-marketing-partners" />

## Set up agencies and Apple Ads marketing partners

<Accordion title="Principles">

**Apple Ads: Marketing partner vs. Agency**

Advertisers and agencies can elect to work with Apple Ads Marketing Partners to report and optimize campaigns on Apple Ads.

The differences between agencies and marketing partners are outlined in the table below.

<div id="agency-vs-marketing-partner" />

#### Agency vs. marketing partner

|  | Agency | Marketing partner |
| --- | --- | --- |
| AppsFlyer sends postbacks | No | Yes |
| Technology | Run campaigns on your behalf | Have a value-added technology solution to optimize campaigns |

<div id="configuring-agencies-and-marketing-partners" />

#### Configuring agencies and marketing partners

Use the checklist below to make sure you complete all steps in the configuration process. Detailed instructions are provided for each partner type in the sections that follow.

<div id="configuration-steps-checklist" />

#### Configuration steps checklist

| Configured by | Integration with an agency | Integration with a marketing partner |
| --- | --- | --- |
| Advertiser | <ol><li>In AppsFlyer, in the Apple Ads integration tab, turn on **Activate partner.**</li><li>Select the agency; in the Agency permissions tab, turn on **Agency Permission.**</li></ol> | <ol><li>In the Apple Ads integration tab, turn on **Activate partner.**</li><li>In the Apple Ads dashboard, get the marketing partner's **Campaign Group ID.**</li><li>In the marketing partner's integration tab:<ol><li>Turn on **Activate partner.**</li><li>Set Campaign Group.</li><li>Configure in-app events postback.</li></ol></li></ol> |
| Agency | In the Apple Ads integration tab, set **Apple Ads Campaign Group.** | <ol><li>In the Apple Ads integration tab, turn on **Activate partner.**</li><li>In the Apple Ads dashboard, get the marketing partner's **Campaign Group ID.**</li><li>In the marketing partner's integration tab:<ol><li>Turn on **Activate partner.**</li><li>Set Campaign Group.</li><li>Configure in-app events postback.</li></ol></li></ol> |

</Accordion>

<Accordion title="Marketing partner setup">

**To set up a marketing partner:**

1. If required, activate **Apple Ads integration:**
   1. In AppsFlyer, go to **Configuration**> **Active integration partners** > **Apple Ads**.
   2. Turn on **Activate Partner**.
   3. Click **Save.**
2. **In your Apple Ads dashboard,** get the Apple Ads Campaign Group ID parameter related to the marketing partner. Use the screenshot that follows as a guide to locating the ID.

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/843f5e6b35470cddd6e502d50554b49b258f0d9f7952dced511aea73f471694e-31197514608145.png" />
3. **In AppsFlyer, configure the Apple Ads marketing partner:**
   1. In AppsFlyer, from the side menu, select **Collaboration** > **Active integrations.**
   2. Search for the **Apple Ads** ***marketing partner.***  
      The list of marketing partners is displayed.
   3. Select a marketing partner.
   4. Turn on **Activate Partner**.
   5. Enter the partner's **Apple Ads Campaign Group ID** that you retrieved in the earlier step. Enter the digits (numbers) only.
   6. Click **Save**.
4. [Optional] Configure in-app events postback:
   1. Turn on **In-app events postback.**
   2. Click **Add event** to add an SDK event to the list.
   3. Complete the following parameters:
      1. **SDK event name**: The name of the event, as received by AppsFlyer either from the SDK integrated in your app, or from server-to-server events. **Tip:** If you don't see the event you want in the list, make sure to activate the event on a device with a non-organic installation and recheck.
      2. **Send revenue:** Select one of the following: No values and no revenue, Values and no revenue, or Values and revenue.
5. **Click Save integration**.

</Accordion>

<Accordion title="Agency setup">

Advertisers permit agencies to run campaigns on their behalf using Apple Ads. Both advertisers and agencies perform setup actions in AppsFlyer as described in this section.

**Prerequisites**

Before configuring an agency in AppsFlyer, both the agency and the advertiser must take the following steps on the Apple Ads platform:

* **Agency:**
  1. Create separate campaign groups within the agency account.
  2. Invite the advertiser as a Campaign Group Manager or through the Link Accounts role to connect their App Store Connect account.
* **Advertiser:** After receiving the invitation to link accounts, the advertiser must link the campaign groups to its App Store Connect account.

See Apple Ads documentation on <Anchor target="_blank" href="https://searchads.apple.com/help/get-started/0012-link-app-store-connect-accounts">How to link a client’s App Store Connect account to an agency account.</Anchor>

**Apple Ads campaign group**

* Agency campaigns and advertiser campaigns must be separate Apple Ads ID campaign groups.
* Don't use special characters and spaces for the group name.
* When you sign in with Apple, authorization of Apple Ads campaign groups isn't cumulative. This means that when you integrate a new app, the authorization for campaign groups chosen for the previous apps is revoked unless chosen again. You will need to select **Limited Access** and each of the relevant campaign groups (related to the apps you want to connect for the advertiser).

<div id="advertiser-actions" />

#### **Advertiser actions**

**Prerequisite**:

<Anchor target="_blank" href="/marketers/docs/set-up-an-integrated-partner#agency-permissions">Grant permission to an agency</Anchor>.

**To enable attribution of Apple Ads, the advertiser:**

1. In AppsFlyer, from the side menu, select **Collaboration** > **Active integrations.**
2. Select **Apple Ads.**
3. Go to the **Integration** tab, switch on **Activate partner**.
4. [Optional] If you want to attribute users who reinstall the app during the re-attribution window, switch on **Reinstall attribution.**
5. Click **Save.**

<div id="agency-actions" />

#### **Agency actions**

1. **In your Apple Ads dashboard,** get your Campaign Group ID. Use the screenshot that follows as a guide to locating the ID. Get only the digits.

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/843f5e6b35470cddd6e502d50554b49b258f0d9f7952dced511aea73f471694e-31197514608145.png" />
2. In AppsFlyer, select an App.
3. From the side menu, select **Collaboration** > **Active integrations**.
4. Select **Apple Ads.**
5. Enter the **Apple Ads Campaign ID** parameter. Note! Enter digits (numbers only)
6. Click **Save**.

<div id="note-3" />

> 📘 **Note**
>
> When an agency works with an Apple Ads Marketing Partner, it must configure the same campaign group ID on both the Apple Ads configuration page and the Marketing Partner configuration page.

<div id="cost-clicks-and-impressions-data" />

### Cost, clicks, and impressions data

If you enable the cost API, AppsFlyer receives cost, click, and impression data from Apple Ads via the API. See the <Anchor target="_blank" href="/marketers/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">ad network cost integration table</Anchor> for full details on the supported dimensions, metrics, and features. **Note**: Cost data requires an ROI360 subscription. Without ROI360, only click and impression data is received.

**To enable the cost API**:

* Follow <Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">these integration instructions</Anchor>. Make sure that when prompted to log in to your Apple Ads account in **Select permissions**, select one of the following:
  * **Account Read and Write**
  * **Account Read Only**  
    **Note**: If you choose Limited Access and a specific campaign group, you may encounter data errors.

<Anchor target="_blank" href="/marketers/docs/set-up-roi360-cost-api-to-measure-cost-data#view-cost-api-status">View your cost API status</Anchor> and the last time AppsFlyer managed to pull matching cost data in either the cost (and ad revenue) integration status dashboard or the individual ad network dashboard.

<div id="note-4" />

> 📘 **Note**
>
> Apple Ads cost data isn’t available in the SKAdNetwork (SKAN) dashboard or SKAN Pull API because SKAN postbacks don’t include campaign-level data. However, cost data is available in SSOT reports, which combine SKAN install data with cost information retrieved via our classic Apple Ads integration.

</Accordion>

<Accordion title="Disable agencies and marketing partners">

**To stop recording attribution of Apple Ads installs generated by agencies or marketing partners:**

1. In AppsFlyer, from the side menu, select **Collaboration** > **Active integrations.**
2. Select the agency or marketing partner as the case may be.
3. Delete the content of the **Apple Ads Campaign Group ID field.**
4. Click **Save integration.**

</Accordion>

<div id="skadnetwork-and-adattributionkit-integration" />

## SKAdNetwork and AdAttributionKit integration

<Accordion title="Get started with SKAN and AAK measurement">

Apple Ads measurement through SKAdNetwork (SKAN) and AdAttributionKit (AAK) in AppsFlyer relies on postback copies. This measurement is separate from AdServices attribution for App Store ads.

Apple News uses AAK on devices running iOS 26.2 or later. AAK attribution for Apple News is available only when the ad uses the app's App Store URL. Apple News attribution isn't available through AdServices.

</Accordion>

<Accordion title="Set up SKAN and AAK postback copies">

Ask your iOS developer to configure your app to send SKAdNetwork (SKAN) and AdAttributionKit (AAK) postback copies to AppsFlyer. See <Anchor target="_blank" href="/marketers/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">Send SKAN and AdAttributionKit postback copies directly to AppsFlyer</Anchor> and the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/integrate-ios-sdk#send-skan-and-adattributionkit-postback-copies-to-appsflyer">Dev Hub instructions</Anchor> for details.

<div id="skan-and-aak-interoperability" />

#### SKAN and AAK interoperability

When your app calls the SKAdNetwork update conversion value APIs, SKAdNetwork mirrors the call into AdAttributionKit. As a result, AAK postbacks carry the same conversion values as SKAN postbacks. See <Anchor target="_blank" href="https://developer.apple.com/documentation/adattributionkit/adattributionkit-skadnetwork-interoperability">AdAttributionKit and SKAdNetwork interoperability</Anchor> for details.

</Accordion>

<Accordion title="SKAN and AAK data and reporting">

AppsFlyer processes Apple Ads SKAN and AAK postback copies through its standard SKAN reporting pipeline. Data is available in SKAN dashboards, APIs, Data Locker exports, and Single Source of Truth (SSOT).

The media source is **Apple Search Ads**, and the ad network identifier is `com.apple.ads`.

Apple Ads uses placement identifiers instead of advertiser campaign IDs. The placement mapping is available in SKAN raw data reports, where `skad_campaign_id` identifies the placement:

| Placement identifier | Placement |
| --- | --- |
| 10 | Search Results |
| 20 | Search Tab |
| 30 | Today Tab |
| 40 | Product Pages |
| 90 | Apple News and Apple Stocks |

In AAK postbacks, `publisher-item-identifier` is `1066498020` for Apple News and `1069512882` for Apple Stocks. It's available as **Site ID** in the SKAN dashboard and as `skad_source_app_id` in SKAN raw data and postback copy reports.

</Accordion>

<Accordion title="SKAN and AAK limitations">

* Actual campaign IDs and campaign-level reporting aren't available through this integration. Campaign, adset, ad, geo, and creative enrichment fields aren't populated.
* Ads on the App Store are registered in SKAN versions 1.0–3.0 for devices and apps running iOS 11.3 or later, with click-through attribution only.
* Apple News AAK measurement supports downloads and redownloads. It doesn't support re-engagement measurement.
* Apple Ads cost data isn't available in the SKAN dashboard or SKAN Pull API. SSOT can include cost retrieved through the classic Apple Ads integration.
* Apple News isn't included in the <Anchor target="_blank" href="https://developer.apple.com/documentation/apple-ads-platform-api">Apple Ads Platform API v1</Anchor> (formerly Campaign Management API). Apple News cost data isn't available through that integration.

</Accordion>

<div id="additional-information" />

## Additional information

<Accordion title="Apple Ads attribution">

Apple Ads functions independently of SKAdNetwork and deterministically attributes users, regardless of ATT (App Tracking Transparency) consent. This means that for users attributed to Apple Ads, you have the full range of features and measurements provided by our <Anchor target="_blank" href="/marketers/docs/appsflyer-attribution-model">LTV attribution model.</Anchor>

Apple Ads attribution doesn't rely on IDFA; attribution is done using a token from the device (deterministic attribution).

<div id="after-september-1-2026" />

#### After September 1, 2026

Click and impression time is available regardless of ATT status. The lookback window is set by the advertiser, and AppsFlyer applies its last-touch attribution rules to the engagement.

<div id="before-september-1-2026" />

#### Before September 1, 2026

Click and impression time availability and the lookback window differ according to ATT consent:

| **ATT consent** | **Click/impression time available** | **Click/Impression lookback window** | **Remarks** |
| --- | --- | --- | --- |
| Yes | Yes | Set by the advertiser | AppsFlyer last-touch attribution rules used |
| No | No | Clicks: 30 days (set by Apple Ads), Impressions: 24h | No click or impression time is provided. Priority is given to deterministic candidates |

</Accordion>

<Accordion title="Discrepancies">

AppsFlyer and Apple Ads use different attribution logic, resulting in discrepancies between the platforms. <Anchor target="_blank" href="/marketers/docs/self-reporting-networks-srns#attribution">Apple Ads</Anchor>, an SRN, reports new installs by API.

**Apple Ads reports to AppsFlyer by API**

* Campaigns are aggregated by Geo.
* The following are not reported: Impressions, taps, or cost of Geos having less than 100 impressions for a given campaign.
* When grouping by Geo in AppsFlyer, Geos with unavailable data are not shown, and the total of unavailable data appears under N/A.

<div id="retargeting-related-discrepancies" />

### Retargeting-related discrepancies

The AppsFlyer retargeting attribution mechanism allows advertisers to measure and analyze retargeting campaigns, in addition to user acquisition campaigns.

The figures that follow show how discrepancies can occur in relation to retargeting campaigns (irrespective of the retargeting controls setting) running on Apple Ads.

**Retargeting on**

 <Image align="center" alt="ASA R Enabled2.jpg" src="https://files.readme.io/0d26cc4844aa97adb793a266cb2a51961a1345e71a24eec305fcc16539d86027-31197524086801.jpg" />

**Retargeting off**

 <Image align="center" alt="ASA_R_Disabled.png" src="https://files.readme.io/425a0e1e802482a00230d7ceaebdcaa7f74523fb6feb75d60168f94b56886201-31197514618001.png" />

<div id="additional-reasons-for-discrepancies" />

### Additional reasons for discrepancies

The table that follows lists the main reasons for discrepancies.

| Discrepancy | Apple Ads | AppsFlyer |
| --- | --- | --- |
| <span id="differences-related-to-appsflyer-sdk-versions"></span>Differences related to AppsFlyer SDK versions | Counts conversions irrespective of the AppsFlyer SDK version. | For AdsServices, SDK V6.1.3+ is required to attribute correctly. |
| <span id="limit-ad-tracking-lat-and-att"></span>Limit ad tracking (LAT) and ATT. | Always counts the conversion.<br /><br />If your campaign is limited by age and gender, LAT users are excluded.<br /><br />Apple users younger than 18 are always LAT. | LAT conversions are attributed to organic.<br /><br />If AdServices is implemented and iOS 14.3+ is installed, non-consented users are attributed correctly. |
| <span id="counting-users"></span>Counting users | Counts users based on downloads | Counts users based on first app open |
| <span id="reinstall-a-user-after-installing-the-app-deletes-it-clicks-on-a-search-ad-then-installs-the-app-again"></span>Reinstall: A user, after installing the app, deletes it, clicks on an Apple Ad, then installs the app again | Counts as a conversion (install) | <ul><li>With IDFA: AppsFlyer identifies the reinstall and does not count it for UA purposes. Tip! Enable retargeting and the reinstall is recorded as a retargeting install (AKA re-attribution)</li><li>Without IDFA: AppsFlyer can rely on IDFV to determine whether this is a re-install or a new install:<ol><li>If one or more other vendor apps are installed on the device, AppsFlyer attributes Apple Ads as a re-attribution.</li><li>Otherwise (if no other app exists), AppsFlyer attributes the install to Apple Ads.</li></ol></li></ul> |
| <span id="click-lookback-window"></span>Click lookback window | Fixed 30-day window | For responses from AdServices that don't have a click time, the click lookback window is fixed to a 30-day window. |
| <span id="impression-lookback-window"></span>Impression lookback window | Fixed 24-hour window | For responses from AdServices that don't have an impression time, the impression lookback window is fixed to a 24-hour window. |
| <span id="preregistration-click-and-impression-lookback-window-discrepancy"></span>Pre-registration click and impression lookback window discrepancy |  | For responses from AdServices that don't have a click or impression time, the click or impression lookback window is fixed.<ul><li>**Click**: 90 days</li><li>**Impression**: 61 days</li></ul> |
| <span id="winning-click"></span>Winning click | Always attributes to itself if the user engaged and downloaded the app. | Has visibility across multiple networks, and attribute according to last-click methodology |
| <span id="install-time"></span>Install time | App download time | First app open |
| <span id="time-zone"></span>Timezone | App store local timezone | UTC timezone or as set in AppsFlyer settings |
| <span id="conversion-data"></span>Conversion data | It can take more than 5 seconds for AppsFlyer to be updated that Apple Ads brought the install | Attributes within 5 seconds at which time the Conversion data API responds. If no data has been received then the response is organic. |
| <span id="cost-data"></span>Cost data | Reports cost for all keywords | Doesn't report cost data for keywords containing uppercase letters in the cohort dashboard or cohort API. |
| <span id="geo-locations"></span>Geo locations | Apple Ads allows advertisers to target users according to their country and region. Apple Ads supports a limited number of [**countries**](https://searchads.apple.com/storefronts/). | AppsFlyer recognizes the exact geographic location of the user based on the IP address, and so reports on Geos not available on Apple Ads.<br /><br />Tip! Users that install while being in the actual country of the app store have the same Geo data in AppsFlyer and Apple Ads |
| <span id="missing-conversion-payload-for-gender-and-age-targeted-users"></span>Missing conversion payload for gender or age targeted users (applies as of September 1, 2026) | May count these conversions in Apple Ads reporting, even though Apple does not provide an attribution claim for this cohort. | Ad groups with age or gender targeting return an attribution payload of false, so these users are not attributed to Apple Ads in AppsFlyer. This can cause Apple Ads to report more conversions than AppsFlyer for the affected ad groups. |

</Accordion>

<Accordion title="Tips">
  Working with Apple Ads enables you to collect valuable marketing data, which can impact your user acquisition efforts with all media sources for your iOS apps.

  Tips to help you maximize the benefits of using Apple Ads:

  | Tip                                                                                                                     | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
  | ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
  | <span id="get-keyword-data"></span>Get keyword data                                                                     | Apple Ads shares keyword data with AppsFlyer. You can view the keyword data in raw data and analytics tools like Pivot, Retention, and Cohort.<br /><br />**Note:**<ul><li>Obtaining keyword data may be delayed for 8-12 hours, and in some cases, may only include the keyword ID without the keyword term</li><li>To obtain keyword data, the Cost toggle must be turned on. Keyword data is provided as part of the [Cost integration](/docs/apple-ads-integration-setup#cost-tab), without the need for an ROI360 subscription.</li></ul>If keyword data is missing in AppsFlyer, this can be caused by:<ul><li>**Package type:** Keyword data is shared by Apple Ads with advertisers, that have the Apple Ads [advanced](https://searchads.apple.com/advanced/) package.</li><li>**Campaign type:** You can configure different campaign keyword matching types in Apple Ads. Based on match type, Apple Ads shares the keywords as follows:<ul><li>**Exact match**: The exact keywords searched for by the user</li><li>**Broad match**: The keywords Apple used to perform the search. These are similar to the user's actual search terms.</li><li>**Search match**: Apple does **not** share these keywords with advertisers.</li></ul></li></ul>**Use only exact or broad match** search campaigns to receive complete keyword data.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
  | <span id="compare-the-quality-of-users-based-on-keyword-data"></span>Compare the quality of users based on keyword data | Not all keywords are equal meaning that while different keywords may cost the same the quality of users attracted could be different. Use the Retention or <Anchor target="_blank" href="/marketers/docs/pivot-table-user-metrics">Pivot</Anchor> reports to identify the keywords that maximize your ROI.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
  | <span id="analyze-keyword-cost"></span>Analyze keyword cost                                                             | The platform contains aggregate keyword cost data when Apple Ads keyword campaigns are configured as an [exact match or broad match](/docs/apple-ads-integration-setup#get-keyword-data). Keyword cost data has the following characteristics:<ul><li>Historical data is available starting October 13, 2019.</li><li>Dimensions:<ul><li>Date</li><li>Campaign</li><li>Adset</li></ul></li><li>Analysis tools:<ul><li><Anchor target="_blank" href="/marketers/docs/cohort-and-retention-dashboard">Cohort</Anchor></li><li><Anchor target="_blank" href="/marketers/docs/pivot-table-user-metrics">Pivot</Anchor></li><li><Anchor target="_blank" href="/marketers/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor></li></ul></li></ul>**Limitations**<ul><li>Only use the noted dimensions to filter and group cost data queries. For example, don't filter or group using Geo.</li></ul><span id="h_01M0YZYCC5S0E3HA296KAA0SDZ"></span>**Examples**<br /><br /><span id="cohort-example"></span>**Cohort Example**<br /><br />The following example displays how to set up Cohort to view cost and ROI information.<br /><br />**Cohort setup**<br /><br /><Image alt="CohortRequest.png" src="https://files.readme.io/73004ab25cfff029786ec4601e22a0ac4b02a146141787b51bda1a02d5412330-31197524095377.png" width="327px" /><br /><br />**Cohort result table**<br /><br />In the table that follows, the total cost and Cohort ROI is displayed<br /><br /><Image alt="CohortTable.png" src="https://files.readme.io/ebceedb82207bdbc7f58daafc0557630ac35a73a11b14d207a7283b93294073d-31197514633233.png" width="429px" /><br /><br /><span id="pivot-example"></span>**Pivot example**<br /><br />**Pivot setup**<br /><br /><Image alt="Pivot_define.png" src="https://files.readme.io/29ad177a5ef681f8358968092005d8ba871f3dd06661a8dea6d186318c08a476-31197524107153.png" width="413px" /><br /><br />**Pivot result table**<br /><br /><Image alt="Pivot.png" src="https://files.readme.io/ef9766de2059d0608e8ae6dc063053f2926ffa296e7eca2e13a1bc4171921d2c-31197524111505.png" width="439px" /> |
  | <span id="find-the-best-performing-creative-set"></span>Find the best performing creative set                           | ![creative\_sets.png](https://files.readme.io/ef8e38d67121283742dcbd1faef11d94a8ea1c612dc258611e72cbf826d7ef8f-31197524112785.png) <br /><br />It's good practice to test how leads respond to different creative sets you use. The best-performing creative sets have the highest conversion rates. In addition, the best creative sets convert users with a higher level of engagement.<br /><br />This impacts all your iOS leads, not only Apple Ads leads, for they all reach your app page in the app store. However, with Apple Ads installs, AppsFlyer indicates the creative set ID in the <Anchor target="_blank" href="/marketers/docs/raw-data-field-dictionary">raw data</Anchor> **Ad ID** parameter, enabling you to compare the performance of different creative sets.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
  | <span id="target-redownloaders"></span>Target re-downloaders                                                            | Your past users are possibly the best audience for you to target using Apple Ads.<br /><br />A user, who uninstalled your app, and as a result of your Apple Ads retargeting campaign installs again, is called a Re-Downloader by Apple Ads. If the re-install is performed during the <Anchor target="_blank" href="/marketers/docs/set-up-re-attribution-window">re-attribution window</Anchor>, AppsFlyer calls this a Re-Attribution. In all other cases, it is treated as a new install.<br /><br /> ![ASACGroupID.png](https://files.readme.io/ebdc380f2abc3e9a3b134cd258d90ae32f75b3ee4d9eadde39adbc728daae523-31197514645265.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
</Accordion>

<Accordion title="Apple Ads change log">

| Effective date | Update/change |
| --- | --- |
| <span id="20260901"></span>2026-09-01 | As of September 1, 2026:<ul><li>Apple's AdServices API adds an engagement timestamp to all iOS attribution claims, regardless of ATT status. AppsFlyer uses this timestamp to apply the advertiser's configured lookback window and last-touch attribution rules to these claims.</li><li>For ad groups with age or gender targeting, Apple will return an attribution payload of false, meaning no SRN measurement can be applied for that targeted cohort.</li></ul>See Apple's AdServices developer documentation for details. |
| <span id="20230207"></span>2023-02-07 | The enriched attribution parameters `Campaign name`, `Adset name`, and `Keywords` are available only when the Cost tab is enabled, irrespective of your subscription plan.  <br /> **This means that for your dashboards and raw data reports to show campaign names, adset names, or keywords, you must have the Cost tab enabled.** |
| <span id="20220216"></span>2022-02-16 | Keywords are available via Cost API. You must enable the API in the Apple Ads integration page. Note! The API is available to all advertisers irrespective of your subscription plan. |
| <span id="20210407"></span>2021-04-07 | Apple Ads integration: Apple Ads functions independently of SKAdNetwork and deterministically attributes users. This means that for users attributed to Apple Ads you have the full range of features and measurements provided by our <Anchor target="_blank" href="/marketers/docs/appsflyer-attribution-model">LTV attribution model.</Anchor> |
| <span id="20210307"></span>2021-03-07 | Apple Ads is rolling out Campaign Management API V4.0. The API relates to cost and other campaign-related data. It has no impact on attribution. We are in the process of adopting the updated API. No action is required from you. |
| <span id="20210215"></span>2021-02-15 | Starting this date, the campaign name and adset name fields can be populated if you enable the Apple Ads [Cost API](/docs/apple-ads-integration-setup#cost-tab). The API is available to all advertisers irrespective of the subscription plan. |

Apple Ads updates and changes

</Accordion>

<Accordion title="Availability of Apple Ads campaign parameters">

The table below shows the availability of attribution parameters in raw data reports or on the dashboard.

| Raw data report parameter | Availability |
| --- | --- |
| Campaign name | For this parameter to be available, you must enable the [Cost](/docs/apple-ads-integration-setup#cost-tab) API on the Apple Ads integration page. The API is available to all advertisers, irrespective of their subscription plan |
| Campaign ID | Always available |
| Adset name | For this parameter to be available, you must enable the [Cost](/docs/apple-ads-integration-setup#cost-tab) API on the Apple Ads integration page. The API is available to all advertisers, irrespective of their subscription plan |
| Adset ID | Always available |
| Ad | Currently unavailable |
| Ad ID | This parameter is only available when both of the following conditions are met:<ul><li>Users are on iOS 15.2 and later</li><li>The ad uses</li></ul><Anchor target="_blank" href="https://developer.apple.com/app-store/product-page/">Custom Product Pages</Anchor> for campaigns that are associated with either of the following ad placements:<ul><li>`Today tab`</li><li>`Search results`</li></ul> |
| Keywords | For this parameter to be available, you must enable the [Cost](/docs/apple-ads-integration-setup#cost-tab) API on the Apple Ads integration page. The API is available to all advertisers, irrespective of their subscription plan |
| Keyword ID | This parameter is available via raw data reports. However, it must be explicitly selected in Data Locker, Push API, and Export data. In the case of Pull API, add `keyword_id` to the  `&additional_fields` parameter <Anchor target="_blank" href="/marketers/docs/pull-api-raw-data#additional-fields">of the Pull API call</Anchor>. |
| Keyword Match Type | Currently unavailable |

</Accordion>

<Accordion title="Impact of Aggregated Advanced Privacy">

Starting in iOS 14, [ATTrackingManager](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/) (ATT) governs the availability of IDFA, and Apple Ads controls the user-level attribution data of installs brought by Apple Ads. As such, the user-level data availability of installs brought by Apple Ads is not affected by <Anchor target="_blank" href="/marketers/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy</Anchor>.

<div id="after-september-1-2026-1" />

#### After September 1, 2026

| **ATT consent** | **Click/impression time available** | **Click/Impression lookback window** | **Remarks** | **Data availability** | **IDFA available** |
| --- | --- | --- | --- | --- | --- |
| Consenting and non-consenting | Yes | Set by the advertiser | AppsFlyer last-touch attribution rules used | User-level attribution data | Yes for consenting, no for non-consenting |

<div id="before-september-1-2026-1" />

#### Before September 1, 2026

Click/impression time availability, the lookback window, and data availability differed according to ATT consent:

| **ATT consent** | **Click/impression time available** | **Click/Impression lookback window** | **Remarks** | **Data availability** | **IDFA available** |
| --- | --- | --- | --- | --- | --- |
| Consenting | Yes | Set by the advertiser | AppsFlyer last-touch attribution rules used | User-level attribution data | Yes |
| Non-consenting | No | Clicks: 30 days (set by Apple Ads), Impressions: 24 hours | Priority is given to deterministic candidates. | User-level attribution data without the click/impression time. | No |

</Accordion>

<div id="see-also" />

#### See also

* <Anchor target="_blank" href="/marketers/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy framework</Anchor>
* <Anchor target="_blank" href="/marketers/docs/set-up-lookback-windows">Lookback windows explained</Anchor>

<div data-zendesk-anchors="set-up-asa-integration=set-up-apple-ads-integration h_01HDPCGMP2CY4B37VM3AT2P114=set-up-apple-ads-integration set-up-agencies-and-asa-marketing-partners=set-up-agencies-and-apple-ads-marketing-partners h_01HDPCGMP3D96BG496G7H97YWP=set-up-agencies-and-apple-ads-marketing-partners h_01HDPCGMP3YGJEA942DF2YC9P1=agency-vs-marketing-partner h_01HDPCGMP3NQQ76SC32SEC8TS4=configuring-agencies-and-marketing-partners h_01HDPCGMP39HE117X4MP25M77W=configuration-steps-checklist h_01HDPCGMP3S3PHHH3F6KZE3SEV=advertiser-actions h_01HDPCGMP3MK61YRMCQA2KA5X2=agency-actions h_01HDPCGMP3AVYYK2X03RF057FN=cost-clicks-and-impressions-data h_01M6XCV1TAD9ZR8QVZYV5N7RGV=skadnetwork-and-adattributionkit-integration h_01M6XCV1TAVKNW9FEPM6J063VE=skan-and-aak-interoperability h_01HDPCGMP3BXVASH2YJ9G8AS2C=additional-information h_01M0YZYCC477D5MMBC6D5BD3MG=after-september-1-2026 h_01M0YZYCC4RRSRWBDAKN6ECV7N=before-september-1-2026 h_01HDPCGMP4Z9M3QR6QGRR7A8BM=retargeting-related-discrepancies h_01HDPCGMP4QJ3HYEP7EAYMHRQQ=additional-reasons-for-discrepancies h_01HDPCGMP4MF9FBP4WDRHVZ4BR=cohort-example h_01HDPCGMP4EFMZ4FHZ8WBWW9R2=pivot-example h_01M0YZYCC5H6FBKYNEHZA91BSZ=after-september-1-2026-1 h_01M0YZYCC5QK9A6T9KV2XDSK8P=before-september-1-2026-1 h_01M0YZYCC5V5N4Z3M3327W2XFT=see-also" />