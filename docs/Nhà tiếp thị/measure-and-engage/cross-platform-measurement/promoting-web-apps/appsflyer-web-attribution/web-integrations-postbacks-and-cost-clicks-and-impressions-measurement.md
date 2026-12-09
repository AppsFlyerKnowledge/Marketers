---
title: 'Web integrations: postbacks and cost, clicks and impressions measurement'
deprecated: false
hidden: false
metadata:
  keywords:
    - Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
  created_at: '2026-11-23T13:31:35Z'
  edited_at: '2026-11-24T12:16:26Z'
  id: 53311983866385
  locale: en-us
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/53311983866385-Web-integrations-postbacks-and-cost-clicks-and-impressions-measurement
---
> **At a glance:** Connect your website app to ad networks to send conversion events for campaign optimization and collect campaign cost, clicks and impression data for performance measurement.

Postbacks and cost are separate integrations. Configure each capability you need for each network.

| Integration | What it does | Where to configure it |
| --- | --- | --- |
| Postbacks | Sends the website events you select from AppsFlyer to the ad network. | **Collaborate > Partner Integrations** |
| Cost | Collects cost from the ad network for reporting in AppsFlyer. Requires ROI360. | **Settings > ROI360 > Cost settings**, or the partner's **Cost** tab |
| Clicks and Impressions | Collects clicks and impressions from the ad network for reporting in AppsFlyer. Doesn’t Require ROI360. | the partner's **Cost** tab for non ROI360 customers |

<div id="before-you-begin" />

## Before you begin

* Create a website app in AppsFlyer and configure web measurement using the <Anchor target="_blank" href="/marketers/vi/docs/onboard-web-performance-measurement#web-performance-measurement-setup-checklist">Web onboarding checklist</Anchor>.
* For postbacks, make sure the website events you want to forward are sent to AppsFlyer through the <Anchor target="_blank" href="/marketers/vi/docs/integrate-appsflyer-web-sdk#5-set-and-record-events">Web SDK</Anchor> or <Anchor target="_blank" href="/marketers/vi/docs/server-to-server-s2s-api-for-web-performance-measurement#measure-an-event">Web S2S API</Anchor>.
* For cost measurement, make sure your account has ROI360 and your user role has the **Cost Connections** permission.

<div id="set-up-postbacks" />

## Set up postbacks

The following networks support website event postbacks. Follow the linked guide for the network's credentials, event mapping, and campaign setup.

| Network | Setup guide |
| --- | --- |
| Google Ads | <Anchor target="_blank" href="/marketers/vi/docs/google-ads-adwords-create-web-campaigns-for-website-apps#set-up-the-google-ads-integration-in-appsflyer">Google Ads: Create web campaigns for website apps</Anchor> |
| Meta Ads | <Anchor target="_blank" href="/marketers/vi/docs/meta-ads-create-web-campaigns-for-website-apps#part-1-set-up-meta-ads-integration-in-appsflyer">Meta Ads: Create web campaigns for website apps</Anchor> |
| TikTok for Business | <Anchor target="_blank" href="/marketers/vi/docs/tiktok-for-business-create-web-campaigns-for-website-apps#part-1-set-up-tiktok-web-ads-integration-in-appsflyer">TikTok: Create web campaigns for website apps</Anchor> |
| Snapchat | <Anchor target="_blank" href="/marketers/vi/docs/snapchat-create-web-campaigns-for-website-apps#part-1-set-up-snapchat-ads-integration-in-appsflyer">Snapchat: Create web campaigns for website apps</Anchor> |
| Pinterest | <Anchor target="_blank" href="/marketers/vi/docs/pinterest-create-a-website-app-integration#set-up-integration">Pinterest: Create a website app integration</Anchor> |
| ChatGPT Ads (OpenAI) | <Anchor target="_blank" href="/marketers/vi/docs/chatgpt-ads-openai-integration-setup#integrate-your-website">ChatGPT Ads integration setup</Anchor> |
| Smadex | Select Smadex for your website app in **Partner Integrations** and complete the integration settings. |

1. In **Collaborate > Partner Integrations**, select your website app and find the partner in **Marketplace** tab.
2. Open the integration and turn on **Activate partner**.
3. Enter the credentials required by the network.
4. In the event postback settings, map each AppsFlyer website event to the corresponding partner event. These settings may be labeled **In-app event postbacks**, including for website apps.
5. Select which events and event data to send using the options available for that network, then save the integration.
6. Complete any additional setup in the network's platform (such as creating and mapping conversion actions for Google Ads).

Activating a partner alone doesn't start forwarding every website event. Events must be mapped and meet the integration's postback settings. Visits and sessions aren't forwarded automatically, to send a page view, <Anchor target="_blank" href="/marketers/vi/docs/integrate-appsflyer-web-sdk#5-set-and-record-events">report it as a website event</Anchor> and map it.

<div id="prevent-duplicate-events" />

### Prevent duplicate events

If you already send website events to an ad network using its browser pixel, make sure the network doesn't count the same event twice when it also receives an AppsFlyer postback. Send the same unique event ID through both the network's pixel and AppsFlyer. AppsFlyer includes this ID in the postback, allowing the network to recognize the two reports as the same event and deduplicate them. With the <Anchor target="_blank" href="/marketers/vi/docs/integrate-appsflyer-web-sdk#5-set-and-record-events">Web SDK</Anchor>, send the ID as af\_customer\_event\_id inside eventValue. With the <Anchor target="_blank" href="/marketers/vi/docs/server-to-server-s2s-api-for-web-performance-measurement#measure-an-event">Web S2S API</Anchor>, send af\_customer\_event\_id at the top level of the event payload. Follow the network's guidance for pixel configuration and deduplication requirements.

<div id="set-up-cost-measurement" />

## Set up cost measurement

The following networks support web cost integrations. For some networks, you select different integrations for cost collection and web postbacks. For example, Google Ads uses googleadwords\_int for cost and googleads\_int for web postbacks. Use the cost integration listed in the table below.

| Network | Cost integration | Setup guide |
| --- | --- | --- |
| Google Ads | googleadwords\_int | <Anchor target="_blank" href="/marketers/vi/docs/google-ads-adwords-create-web-campaigns-for-website-apps#measure-web-performance-data-with-web-cost">Google Ads website app guide</Anchor> |
| Meta Ads | facebook\_int | <Anchor target="_blank" href="/marketers/vi/docs/meta-ads-create-web-campaigns-for-website-apps#measure-web-attribution-data-with-web-cost">Meta Ads website app guide</Anchor> |
| TikTok for Business | tiktokglobal\_int | <Anchor target="_blank" href="/marketers/vi/docs/tiktok-for-business-create-web-campaigns-for-website-apps#measure-cost-clicks-and-impressions">TikTok website app guide</Anchor> |
| Snapchat | snapchat\_int | <Anchor target="_blank" href="/marketers/vi/docs/snapchat-create-web-campaigns-for-website-apps#measure-web-attribution-data-with-web-cost">Snapchat website app guide</Anchor> |
| Display & Video 360 (DV360) | Select DV360 in **Cost settings**. | <Anchor target="_blank" href="/marketers/vi/docs/set-up-roi360-cost-api-to-measure-cost-data#create-a-new-api-cost-integration">Set up ROI360 cost API</Anchor>; DV360 cost setup |
| X Ads (formerly Twitter Ads) | Select X Ads in **Cost settings**. | <Anchor target="_blank" href="/marketers/vi/docs/set-up-roi360-cost-api-to-measure-cost-data#create-a-new-api-cost-integration">Set up ROI360 cost API</Anchor>; <Anchor target="_blank" href="/marketers/vi/docs/x-ads-formerly-twitter-ads-integration-setup#cost-tab">X Ads cost setup</Anchor> |

The DV360 and X Ads references cover their general integrations. For website apps, these networks support cost integration; they aren't included in the supported web postback list above.

1. Go to **Settings > ROI360 > Cost settings** and click **+ New integration**, or open an existing connection for the ad account.
2. Select the media source and authenticate with the ad network. Use the cost integration listed above, rather than the separate web postback entry.
3. Select your website app among the apps covered by the connection and save.
4. Include the campaign ID (af\_c\_id) in your campaign's landing page URL so cost can be matched to web attribution. Include the full campaign hierarchy for more detailed matching. Follow the network-specific guide and <Anchor target="_blank" href="/marketers/vi/docs/choose-attribution-parameters-for-landing-page-urls#supported-pid-and-utm-parameters">landing page URL parameter guidance</Anchor>.
5. If you use Cost ETL with the ROI360 advanced package, add your website app to the included apps in the Cost ETL configuration. Follow <Anchor target="_blank" href="/marketers/vi/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl">Set up and use ROI360 cost ETL reports</Anchor>.

<div id="reporting-and-limitations" />

## Reporting and limitations

* **Campaign cost reporting requires attributed conversions.** For web cost reporting tied to attribution, AppsFlyer includes cost from campaigns with at least one attributed conversion. To identify the campaign and match its cost to website activity, include the required attribution parameters, including the campaign ID (af\_c\_id), in your landing page URLs. Enabling cost integration without configuring these URLs can leave campaign cost missing or unmatched in your reports. Follow the <Anchor target="_blank" href="/marketers/vi/docs/choose-attribution-parameters-for-landing-page-urls#supported-pid-and-utm-parameters">landing page URL parameter guidance</Anchor>.
* **Cost ETL offers a separate report for campaigns without attributed conversions.** The **All Cost Report** reports the cost directly from Google Ads, Meta Ads, and TikTok without requiring AppsFlyer attribution. Use it when you need spend that may be missing from reports tied to conversions. Contact your AppsFlyer representative to enable Google Ads and Meta Ads in this report. See the <Anchor target="_blank" href="/marketers/vi/docs/set-up-and-use-roi360-cost-etl-reports#cost-etl-report-types-overview-table">Cost ETL report comparison</Anchor>.
* **Sending events to a network doesn't enable cost collection from it.** Postbacks send conversion events to the network, while cost integrations retrieve spend from it. Set up each capability separately using the supported-network tables above. For example, ChatGPT Ads can receive website event postbacks, but its integration doesn't provide cost data.

<div data-zendesk-anchors="h_01M848YMJRZT29NXG1XKG33625=before-you-begin h_01M848YMJRFWGAVNPMWQCGZ8P7=set-up-postbacks h_01M848YMJRYG92N5WEBTJY95D9=prevent-duplicate-events h_01M848YMJRBKKS7VF2YGBTXN3P=set-up-cost-measurement h_01M848YMJRMDAZ5VHW9AHJNH2T=reporting-and-limitations" />
