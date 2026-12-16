---
title: Understand OneLink short vs. long URLs
metadata:
  keywords:
    - Marketers
    - parameters
    - QR-to-App
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - QR-to-App
  created_at: '2021-01-26T09:39:19Z'
  edited_at: '2026-08-17T13:50:28Z'
  id: 360017132597
  locale: en-us
  section: Deep linking using OneLink
  section_id: 6551203111057
  url: https://support.appsflyer.com/hc/en-us/articles/360017132597-Understand-OneLink-short-vs-long-URLs
---
> **At a glance:** Understand the difference between OneLink short and long URLs, follow the short link policy, and learn how to create long URLs outside of AppsFlyer.

<div id="about-onelink-links" />

## **About OneLink links**

* Work across all media marketing channels to redirect users to either: 
  * The correct URL/app store.
  * Open the app, and then deep link users to a specific in-app activity.
* Can support brand customization. Meaning the URL has your <Anchor target="_blank" href="/marketers/docs/brand-onelink-with-your-domain">brand domain</Anchor>, instead of the OneLink subdomain.
* Can be either short or long URLs:
  * Short URLs are created in AppsFlyer (either <Anchor target="_blank" href="/marketers/docs/onelink-guide">in the UI</Anchor>, or via <Anchor target="_blank" href="/marketers/docs/use-onelink-api-to-create-links-in-large-scale-campaigns">API</Anchor> or <Anchor target="_blank" href="/marketers/docs/user-invite-attribution">SDK</Anchor>).
  * Long URLs:
    * Can be created in the AppsFlyer UI or outside of AppsFlyer.
    * Contain any parameters you want.
    * Can be used to generate a large number of OneLink custom links by applying your own simple formulas in a spreadsheet.   
      **Notes**:
      * Links created in a spreadsheet are not visible (and cannot be edited) in any AppsFlyer UI.
      * This spreadsheet method is different from <Anchor target="_blank" href="/marketers/docs/perform-onelink-bulk-actions-via-csv">Perform OneLink bulk actions via CSV</Anchor>, which creates bulk short URLs.
    * Don't expire, meaning there is no Time to Live (TTL) limitation.  
      **Long URL considerations:**
    * Long URLs are transparent, meaning all link parameters are visible to the public, and can potentially be manipulated.
    * Long URLs may not fit into browsers, SMS, or other places with URL character limitations.

<div id="advantages-of-a-short-onelink-url-compared-to-a-long-url" />

### Advantages of a short OneLink URL compared to a long URL

* Updating parameters in the OneLink short URL within the AppsFlyer dashboard does not change the shortlink ID, so there’s no need to replace or redistribute the URL or any associated QR codes, even if already in use.
* AppsFlyer seamlessly applies the updated parameters for attribution and reporting, ensuring the QR code remains functional and automatically reflects the changes.

## Short link policy

Use OneLink short links (short URLs) only for the permitted use cases below, and make sure they meet the technical specifications.

### Permitted use cases

Use short links for the following:

* QR codes
* Print and out-of-home (OOH) media
* Influencer, creator, and social media posts, including paid social
* Re-engagement through marketing automation platforms, such as email, push notifications, SMS, and in-app messages
* User referral and invite programs
* Calls to action (CTAs) on non-clickable audio and video units (Connected TV and podcasts)

### Technical specifications

Make sure your short links meet the following requirements:

* Clicks must come from the end user's device only.
* Server-side short link clicks are strictly prohibited.
* Short links must not contain appended device identifier parameters or server-to-server (S2S) parameters.
* A high number of short link clicks from the same end user device is treated as server-side activity.

Device identifier parameters are the <Anchor target="_blank" href="/marketers/docs/about-link-structure-and-parameters#android-specific-parameters">Android-specific parameters</Anchor> and <Anchor target="_blank" href="/marketers/docs/about-link-structure-and-parameters#ios-specific-parameters">iOS-specific parameters</Anchor>. S2S parameters are the parameters marked as server-to-server in the same article.

<Accordion title="How a short link resolves on click">

A short link carries no parameters in the URL. When someone clicks it, the click goes to AppsFlyer. AppsFlyer looks up the parameters stored for the link, such as media source, campaign, and deep link. It records the click, and then sends the user to the store, the app, or a web page.

The click triggers both the lookup and the attribution.

</Accordion>

<Accordion title="Affiliate marketing">

We recommend that you use a dedicated <Anchor target="_blank" href="/marketers/docs/create-a-onelink-template#create-a-onelink-template">OneLink template</Anchor> when you distribute OneLinks (short and long URLs) to affiliates.

</Accordion>

<div id="procedures" />

## Procedures

**To create a OneLink long URL outside the AppsFlyer UI:**

1. Create a <Anchor target="_blank" href="/marketers/docs/create-a-onelink-template#create-a-onelink-template">OneLink template</Anchor>.
2. Record the OneLink base URL, meaning the OneLink template domain + template ID.  
   Example:
   * OneLink template domain: `yourbrand.onelink.me`
   * Template ID: `1a6f`
   * OneLink base URL: `yourbrand.onelink.me/1a6f`
   * Branded domain example: `yourbrand.com/1a6f`
3. Append a `?` to the URL, followed by any parameters you want to add.
   * See <Anchor target="_blank" href="/marketers/docs/about-link-structure-and-parameters">list of AppsFlyer parameters</Anchor>.
   * To add more than one parameter, use `&`.  
     Example: `yourbrand.onelink.me/1a6f?pid=email&c=freestuff`

**To get the long URLs for OneLink custom links you create in the AppsFlyer UI:**

1. In AppsFlyer, go to **OneLink custom links**.  
   The list of OneLinks displays.  
   <Image align="center" alt="" src="https://files.readme.io/53bd68c390389e48eb55802418c601e7523ab7d816d21c1ae672ed55d7ade365-360016243798.jpg" />
2. Go to the link for which you want the long URL, and in the **Actions** column, click **Get URL**.  
   The long URL displays.

<div data-zendesk-anchors="onelink-long-urls=about-onelink-links 01JBXQENR6QHQ1HXQQQ5NBBMKN=about-onelink-links h_01JGXTFWS509NW0ESM1CZZ1KZM=advantages-of-a-short-onelink-url-compared-to-a-long-url h_01JBXQTQ3DXPTP9BY06QKXN3NP=procedures" />