---
title: Beta -  Advanced Security Protect360 Module
metadata:
  keywords:
    - Beta feature
    - Marketers
    - Protect360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2025-09-17T15:23:22Z'
  edited_at: '2026-11-11T07:07:41Z'
  id: 39145848948625
  locale: en-us
  section: Protect your traffic
  section_id: 6551015912465
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/39145848948625-Beta-Advanced-Security-Protect360-Module
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** Strengthen fraud protection for your Android app with the Advanced Security Module. This real-time solution detects and blocks attribution spoofing and manipulated traffic before installs are attributed. Designed for high-traffic apps and Protect360 clients, especially those working with affiliates. The module is fully configurable by you, allowing initial setup and ongoing maintenance to adapt to evolving fraud patterns and protect data integrity.

<div id="important" />

> 🚧 **Important!**
>
> The Advanced Security Protect360 Module beta is available to all Protect360 customers. To join, contact your CSM.

<div id="what-is-sdk-spoofing" />

## What is SDK spoofing?

SDK spoofing is an advanced fraud tactic where attackers send fake install and in-app event requests directly to AppsFlyer servers—without installing or running the app on a real device. The app SDK isn’t hacked or modified. Instead, fraudsters mimic the network requests a real app would send, making the activity look legitimate.

For advertisers, SDK spoofing can lead to installs and engagement that never occurred, inflated install volumes, discrepancies between AppsFlyer and app store numbers, and wasted ad spend.

<div id="about-the-advanced-security-module" />

## About the Advanced Security Module

The **Advanced Security Module** is an add-on to AppsFlyer’s Protect360 suite, designed to detect and stop advanced attribution spoofing techniques on Android. By evaluating install activity after the first app launch but before attribution occurs, the module identifies suspicious traffic and prevents fraudulent installs from impacting your performance metrics.

This solution is especially valuable for apps facing discrepancies between app store data and AppsFlyer attribution, or those managing affiliate traffic, two common indicators of install fraud.

**How it works**

The module is triggered after the first app launch (logged by the SDK) but before the install is attributed. To use the Advanced Security Module, you must be using the Android SDK v6.17.4 or later.

<div id="prerequisites" />

## Prerequisites

Before you begin, make sure you have the following:

* **Android SDK v6.17.4 or later** integrated in your app.
* **An API V2 token** — required for Maven repository authentication when your developer integrates the Security Module dependency. See <Anchor target="_blank" href="/marketers/docs/managing-appsflyer-tokens#applications-of-the-api-v2-token">Managing AppsFlyer tokens</Anchor> for how to retrieve or generate one.
* **All certificate hashes (SHA-256)** for every certificate used to sign your app (debug and release). See <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-security-plugin#generating-a-sha256-fingerprint">Generating a SHA256 fingerprint</Anchor>.

<div id="important-1" />

> 🚧 **Important!**
>
> If your account has already reached the two-token limit for API V2 tokens, you do not need to request a new one, an existing API V2 token can be reused for this integration. Contact your CSM if you have questions about token allocation.
>
> For the full technical integration steps, see the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/android-security-plugin">Android security plugin developer guide</Anchor>.

<div id="set-the-advanced-security-module" />

## Set the Advanced Security Module

Set up the Advanced Security Module to validate that in-app traffic is coming from your signed app builds and to detect (and optionally block) spoofed traffic.

<Accordion title="Configure the Advanced Security Module">

<div id="step-1-open-and-select-an-app" />

#### **Step 1: Open and select an app**

1. In AppsFlyer, go to **Settings > Protect360 > Advanced security module**.
2. Click **Get Started** or **Add build**.
3. Select the app you want to implement the Advanced Security Module solution on.
4. Click **Next**

<div id="step-2-add-certificate" />

#### **Step 2: Add certificate**

1. Add the:
   1. <span class="af-ol-a"></span>Certificate name
   2. Certificate Value
2. Click **Next**

Note: Ask your developer for all the [certificate hashes](https://dev.appsflyer.com/hc/docs/android-security-plugin#generating-a-sha256-fingerprint) used to sign the app. The Security Module uses these certificates to validate that traffic is coming from your app, so all relevant hashes should be included.

<div id="step-3-keep-your-excluded-app-versions-up-to-date" />

#### **Step 3: Keep your excluded app versions up to date**

Excluded versions are skipped by the Advanced Security Module. Their traffic isn’t checked or blocked. Keep this list accurate:

* **Exclude versions that don’t include the module.** Older versions that are still live and deliver legitimate traffic, but have no active build, need to be excluded. Otherwise, their valid traffic may be flagged or blocked.
* **Review the list regularly and remove versions you no longer need.** Excluded traffic isn’t protected. Once your users have moved to the current version, clear the older ones from the list.

<div id="note" />

> 📘 **Note**
>
> If a version shows 100% tagged traffic in Tagged mode, it likely has no active build. Add it to the excluded list, unless you’re sure no valid traffic should come from that version.

<div id="step-4-build-activation" />

#### **Step 4: Build activation**

1. Click **Activate build**.
2. Your build will go into **In progress** until the build is complete. This may take 10-15 minutes.
3. Once complete, copy the code by clicking the **Copy code** button on the build and send it to your developer for integration into the app SDK.

<div id="note-1" />

> 📘 **Note**
>
> After you build, the detection mode is set to **Tagged** by default. In this mode, AppsFlyer flags suspicious traffic but doesn't block it. After the secured version is live, continue checking your data in **Tagged** mode until you confirm that the integration is correct and the expected data is tagged. Once you move to **Implemented** mode, the data that was first under **Tagged** will be blocked. You can return to **Tagged** mode, but data that was blocked under Implemented mode can’t be restored. Implemented mode data contains the aggregate number of blocked installs, reinstalls, and reattributions. For more information about the Tagged and Implemented modes, see <Anchor target="_blank" href="/marketers/docs/beta-fraud-protection-studio#fps-modes">FPS Modes</Anchor>.

<div id="move-from-tagged-to-implemented-mode" />

#### **Move from Tagged to Implemented mode**

After you validate your data in Fraud Protection Studio and the Protect360 dashboard, send a request to your CSM or [Support@appsflyer.com](mailto:Support@appsflyer.com) to move to **Implemented** mode and start blocking spoofed traffic.

Implemented mode applies to live traffic, so AppsFlyer reviews your traffic before you can switch. Switching back to **Tagged** mode is available to all customers.

**To move to Implemented mode:**

1. In the **Advanced Security Module**, go to the **Detection status** section and click **Implement**. A pop-up opens with information about Implemented mode.
2. Read the message, and then click **Ok**.
3. Send your request to your CSM or [Support@appsflyer.com](mailto:Support@appsflyer.com).
4. Wait for AppsFlyer to review your traffic. AppsFlyer shares the approval or decline status with your CSM within 24 to 48 hours.

When the review is complete:

* **Approved:** The **Implemented** button is enabled.
* **Declined:** Your CSM contacts you with next steps.

<div id="what-to-expect-in-implemented-mode" />

#### **What to expect in Implemented mode**

After you move to Implemented mode:

* Install candidates detected as spoofed are blocked before attribution. They don’t proceed and aren’t counted as installs. Your AppsFlyer install count may drop and move closer to your app store numbers.
* Blocked traffic appears as **Implemented attribution spoofing** in the Protect360 dashboard, and as **Blocked** in the **Top app versions by detection status** chart in Fraud Protection Studio.
* Reports show aggregated data only. App-level breakdown is available.

</Accordion>

<Accordion title="Maintaining and updating the configuration">

Fraud techniques change over time, and malicious actors may attempt to reverse-engineer detection logic. Regular maintenance ensures continued effectiveness.

<div id="when-to-update-the-configuration" />

#### **When to update the configuration**

Update your settings if you notice:

* Suspicious installs or events passing through detection
* Changes in traffic patterns
* New app versions or certificate changes
* Reduced effectiveness of existing protections

<div id="what-you-can-update" />

#### **What you can update**

You can:

* Add or update app certificates
* Modify excluded app versions
* Rebuild and redeploy the Security Module
* Adjust detection mode based on rollout status

<div id="best-practices" />

#### **Best practices**

* Review Advanced Security insights regularly
* Coordinate with developers before app releases
* Update certificates immediately after signing changes
* Reassess configuration periodically to stay ahead of emerging fraud methods

</Accordion>

<div id="data-visibility" />

## **Data visibility**

The advanced security module detection is reflected in two places:

* Protect360 dashboard
* Fraud Protection Studio

<Accordion title="Protect360 dashboard">

The advanced security module detection can be found under the **Attribution Spoofing** section.

Data is broken up into two KPIs and a graph.

**KPIs**

* **Tagged attribution spoofing**: Number of install candidates that were detected by the advanced security module in tagged mode.
* **Implemented attribution spoofing**: Number of install candidates that were detected by the advanced security module in implemented mode, and blocked.

**Graph**

* **Attribution spoofing trend**: Reflection of the advanced security module detection over time. This graph reflects the high-level status of the spoofing detection on the app/s level.

<Image align="center" alt="" src="https://files.readme.io/2f9e63d283850d3b1150dfcefff3c3cd47383cb58c4194dbbec3296da807fcb9-39145854862353.png" width="624px" />

</Accordion>

<Accordion title="Fraud Protection Studio (FPS)">

The Advanced Security Module can be found in the Fraud Protection Studio page.

<div id="how-to-access" />

#### How to access

To access the Advanced Security Module:

1. Log in to AppsFlyer.
2. From the left-hand menu, go to Settings > Protect360 > Fraud Protection Studio.
3. Use the app dropdown at the top of the page to select the app you want to configure.
4. Select the Advanced Security Module card from the left menu.

<div id="the-advanced-security-module-page" />

#### The Advanced Security Module page

<Image align="center" alt="" src="https://files.readme.io/a94b0c810f719846ae2882cac2ff1dbe4e32f815ee4e023e65e563199f4e3345-39145848945681.png" width="624px" />

The Advanced Security Module page is broken into three sections.

<div id="detection-status" />

##### Detection status

* Shows the detection mode. The two options are implemented and tagged. By default, it is set to **Tagged**.

Note: To change the detection status, contact your CSM.

<div id="top-app-versions-by-detection-status" />

##### Top app versions by detection status

* The chart shows the top 5 app versions in terms of installs volume
  * Every app version is broken down by:
    * **Untagged** - Install candidates that were not detected by the advanced security module.
    * **Tagged** - Install candidates that are detected by the advanced security module in tagged mode.
    * **Blocked** - Install candidates that are detected by the advanced security module in implemented mode. Every install candidate that is blocked will not proceed.

<div id="insights" />

##### Insights

Insights help you understand the breakdown of the chart. The three types of insights are:

* **All traffic is blocked** - App versions that are 100% blocked may indicate that they were not added to the exclusion list. Please check the app version exclusion list with your CSM and consider adding the relevant app versions.
* **All traffic is tagged** - App versions that are 100% tagged may not have been added to the exclusion list. Please check the app versions exclusion list with your CSM and consider adding the relevant app versions.
* **High rate of tagged detections** - One or more app versions are showing more than 20% advanced security module detections in tagged mode. It is highly recommended to contact your CSM to switch to implemented detection mode for the best results.

</Accordion>

<Accordion title="FAQ">

<div id="what-is-advanced-security" />

#### What is Advanced Security?

Advanced Security is an additional protection layer for the AppsFlyer Android SDK that helps prevent attribution spoofing, a type of fraud where fake installs or events are reported even though no real user installed or used the app.

<div id="what-problem-does-advanced-security-solve" />

#### What problem does Advanced Security solve?

Advanced Security helps prevent fake installs and in-app activity caused by spoofing that appear in AppsFlyer but do not exist in the app store or backend systems. This reduces inflated install numbers, data discrepancies, and wasted ad spend.

<div id="what-is-attribution-spoofing" />

#### What is attribution spoofing?

Attribution spoofing is a fraud technique where attackers generate fake install or in-app event data and send it to AppsFlyer while pretending it came from your app. No real app install or user activity actually occurs.

<div id="how-does-advanced-security-prevent-attribution-spoofing" />

#### How does Advanced Security prevent attribution spoofing?

Advanced Security verifies that install and in-app event data truly came from your app’s SDK by adding a unique verification signature to each request. AppsFlyer checks this signature to confirm the data is genuine and has not been spoofed or manipulated.

<div id="does-advanced-security-affect-the-app-or-user-experience" />

#### Does Advanced Security affect the app or user experience?

No. Advanced Security runs in the background and does not change how users install or use the app. Any additional processing happens behind the scenes and is not noticeable to users.

<div id="who-should-use-advanced-security" />

#### Who should use Advanced Security?

Advanced Security is most relevant for apps that work heavily with non-SRN or affiliate networks, see unexplained gaps between app store installs and AppsFlyer data, or suspect sophisticated fraud that is difficult to detect using standard methods.

<div id="is-advanced-security-available-for-all-platforms" />

#### Is Advanced Security available for all platforms?

No. Advanced Security is currently available for Android apps only and is offered to Protect360 premium customers. It's also compatible with all AppsFlyer plugins.

<div id="how-do-i-know-advanced-security-is-working" />

#### How do I know Advanced Security is working?

Detection results are visible in the Protect360 dashboard and Fraud Protection Studio, where you can track spoofed traffic that is tagged or blocked and review trends over time.

</Accordion>

<div data-zendesk-anchors="h_01K5EBZV8BY54H332WTWEMYVSA=important h_01KH8MPFJBSN67PSQXX25NG6ZZ=what-is-sdk-spoofing h_01K5C4BCNRE8JWQ9DA20DJ3A07=about-the-advanced-security-module h_01K9PRQNEWSECTION0001AB=prerequisites h_01K9PRQNEWSECTION0002AB=important-1 h_01KHK6M3CTY4YSCRTSMS707S5Z=set-the-advanced-security-module h_01KH8XDACWA2C46MEEGFMM6J8M=step-1-open-and-select-an-app h_01KH8XDACYBFZJWHZZCD0JSNGJ=step-2-add-certificate step-3-excluded-app-versions-from-detection=step-3-keep-your-excluded-app-versions-up-to-date h_01KH8XDAD08E1JJVVSV9GY4RAB=step-3-keep-your-excluded-app-versions-up-to-date h_01KQ2M8B3N6P0R2T4V7XZ9AD5F=note h_01KH8XDAD122D7PWP2367YVNP2=step-4-build-activation h_01KH8XJXN717M3GDJNPPMWDBHY=note-1 h_01KQ2M7TZ4W9R8XD3VBN5C6HJE=move-from-tagged-to-implemented-mode h_01KQ2M8C9D1F3H5K7M0P2R4SXW=what-to-expect-in-implemented-mode h_01KH8XDAD3M4RARMK7DS7RA08X=when-to-update-the-configuration h_01KH8XDAD46P524Z2H8BBZRAR1=what-you-can-update h_01KH8XDAD5PVKNPW37PMG3NKHH=best-practices h_01K5C4BCNTBVDQX8DGTGEAN01T=data-visibility h_01K5C4BCNZBS424A4PMS7AR8XG=how-to-access h_01K5C4BCP14ARR3JMDPMRWZPTT=the-advanced-security-module-page h_01K5C4BVN5CQVP8HJG1MBV72AW=detection-status h_01K5C4BVN69SK4TBNWPFPWYXPN=top-app-versions-by-detection-status h_01K5C4BVN6XA4SNP4TK9SSRHS9=insights h_01KH9HERVW7QE2JXCGBBC206VW=what-is-advanced-security h_01KH9HERVX8V537KQBSMAR31T8=what-problem-does-advanced-security-solve h_01KH9HERVY5G1J5KQV9ZKTHGXX=what-is-attribution-spoofing h_01KH9HERVZAT11WNX99R2EQCPB=how-does-advanced-security-prevent-attribution-spoofing h_01KH9HERW0XFEGCKGJZA6C44HY=does-advanced-security-affect-the-app-or-user-experience h_01KH9HERW00N9M05DSF8998JE0=who-should-use-advanced-security h_01KH9HERW13WYZYBAGA9XXKW1B=is-advanced-security-available-for-all-platforms h_01KH9HERW2CQ76W33ERFTP0FS9=how-do-i-know-advanced-security-is-working" />
