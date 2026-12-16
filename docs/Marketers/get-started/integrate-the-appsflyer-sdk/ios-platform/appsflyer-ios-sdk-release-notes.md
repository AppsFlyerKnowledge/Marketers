---
title: AppsFlyer iOS SDK release notes
metadata:
  keywords:
    - Advertisers
    - Release Notes
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2017-03-09T19:49:54Z'
  edited_at: '2026-11-01T11:16:36Z'
  id: 115001224823
  locale: en-us
  section: iOS platform
  section_id: 6551263106577
  url: https://support.appsflyer.com/hc/en-us/articles/115001224823-AppsFlyer-iOS-SDK-release-notes
---
> **At a glance:** The SDK release notes provide a quick overview of the latest changes to the iOS SDK. Developers looking for more comprehensive details should review <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-release-notes">the iOS Release Notes on the Dev Hub</Anchor>.

**Legacy SDK versions for iOS and Android will stop being supported on a fixed six-month cycle.** This cycle is designed to provide advanced notice, helping teams plan ahead and maintain full app functionality without disruption. Upgrading to the latest SDK ensures access to the newest features, improved stability, and ongoing support.

<div id="important" />

> 🚧 **Important!**
>
> To ensure a smooth transition, app developers are encouraged to update to the latest SDK version before the End-of-Support date.

<div id="end-of-support-vs-deprecated" />

## End of support vs. Deprecated

AppsFlyer distinguishes between **Deprecated** and **End-of-Support** SDK versions to clarify the level of support and impact on data measurement.

* **Deprecated versions:** SDK versions that are no longer recommended due to known issues, such as critical bugs. These versions can still send data to AppsFlyer, but continued use is discouraged. and upgrading to a supported version is strongly advised.
* **End-of-Support versions:** SDK versions for which measurement is fully stopped across all platforms. For both Android and iOS, installs, sessions, and in-app events will not be measured. Any traffic from these versions (unless specifically excluded by AppsFlyer) will receive a 400 status code, meaning the SDK will attempt to send API calls as usual, but AppsFlyer servers will reject them, and the data will not be processed.

<div id="ios-sdk-release-notes" />

## iOS SDK Release Notes

The table below provides release notes for supported iOS SDK versions, including release dates and key updates for developers. For developer information, see <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk">iOS SDK integration guides for developers</Anchor>.

<Table>
  <thead>
    <tr>
      <th>
        Version
      </th>

      <th>
        Release date
      </th>

      <th>
        Notes
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        7.1.0
      </td>

      <td>
        2026-12-08
      </td>

      <td>
        - Added Manual Deferred Deep Linking, which lets the app decide when to trigger the Deferred Deep Linking request from the SDK, instead of it being sent automatically.
        - Added adapter APIs for plugin integrations, used by the Adobe and Segment SDK adapters released with this version.
      </td>
    </tr>

    <tr>
      <td>
        7.0.4
      </td>

      <td>
        2026-10-27
      </td>

      <td>
        <ul><li>Improved handling of Gmail email addresses in the `setUserEmail` API.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        7.0.3
      </td>

      <td>
        2026-10-12
      </td>

      <td>
        <ul><li>SDK now supports googleAdManager and cloudX as ad revenue mediation partners.</li><li>Added a net revenue field developers can attach to in-app events, for more precise revenue reporting.</li><li>Reduced the SDK’s memory footprint.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        7.0.1
      </td>

      <td>
        2026-07-22
      </td>

      <td>
        <ul><li>Apps can now provide a hashed customer email, phone number, name, and Facebook login ID to the SDK for sharing with ad network partners. The SDK doesn't collect this information itself. The app provides it, and only hashed values are sent, never plain text.</li><li>Removed the `setUserEmails` and `setPhoneNumber` methods. Developers using these must switch to `setUserEmail` and `setUserPhone`</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.18.1
      </td>

      <td>
        2026-05-25
      </td>

      <td>
        <ul><li>Fixed an issue where purchase validation requests from the Purchase Connector that failed due to a network error were permanently lost after the app restarted.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.18.0
      </td>

      <td>
        2026-04-21
      </td>

      <td>
        <ul><li>Added support for fetching AppTransaction - a representation of an app's download, cryptographically signed by the app store.</li><li>Bug fixes and improvements</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.9
      </td>

      <td>
        2026-03-10
      </td>

      <td>
        <ul><li>Fixed an issue where the SDK could get stuck while attempting to fetch ODM data, preventing requests from being sent to the server.</li><li>Fixed an issue where Customer User ID set by the app would not be sent in the install event.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.8
      </td>

      <td>
        2025-12-03
      </td>

      <td>
        <ul><li>New purchase validation API (validate and log purchase) is now generally available.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.7
      </td>

      <td>
        2025-10-15
      </td>

      <td>
        <ul><li>Fixed an issue with fetching data from Google's ICM library</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.6
      </td>

      <td>
        2025-09-21
      </td>

      <td>
        <ul><li>Fixed an issue introduced in v6.17.3 that could cause a crash when the SDK attempts to send ICM data to AppsFlyer.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.5  <br />Deprecated
      </td>

      <td>
        2025-09-03
      </td>

      <td>
        <ul><li>**This version is deprecated and should not be used.**</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.4  <br />Deprecated
      </td>

      <td>
        2025-08-27
      </td>

      <td>
        <ul><li>**This version is deprecated and should not be used.**</li><li>Fixed an issue where in rare cases the app would crash when the SDK is initialized.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.3  <br />Deprecated
      </td>

      <td>
        2025-08-21
      </td>

      <td>
        <ul><li>**This version is deprecated and should not be used.**</li><li>Updated logic for fetching data from Google's ICM library to improve accuracy.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.2
      </td>

      <td>
        2025-07-15
      </td>

      <td>
        <ul><li>Updated the`validateAndLogInAppPurchase` API (beta)</li><li>Improved handling of Apple Search Ads (ASA) tokens for apps that collect ATT (AppTrackingTransparency) consent.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.1
      </td>

      <td>
        2025-06-24
      </td>

      <td>
        <ul><li>Added support for <Anchor target="_blank" href="https://support.google.com/google-ads/answer/16203286">Google Integrated Conversion</Anchor> (ICM) measurement.</li><li>Fixed an issue causing an App Store login popup to appear when running the SDK in a development environment.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.17.0
      </td>

      <td>
        2025-04-23
      </td>

      <td>
        <ul><li>Stability and performance improvements</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.16.2
      </td>

      <td>
        2025-03-10
      </td>

      <td>
        <ul><li>Technical update required to release this version into plugins</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.16.1
      </td>

      <td>
        2025-02-18
      </td>

      <td>
        <ul><li>Updated the API for manually sending DMA Consent data to AppsFlyer.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.16.0
      </td>

      <td>
        2025-01-19
      </td>

      <td>
        <ul><li>Added support for Apple’s StoreKit 2 APIs for Subscription and In-App Purchase reporting through the Purchase Connector. This feature is currently in closed beta.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.15.3
      </td>

      <td>
        2024-09-23
      </td>

      <td>
        SDK Maintenance
      </td>
    </tr>

    <tr>
      <td>
        6.15.2
      </td>

      <td>
        2024-08-28
      </td>

      <td>
        <ul><li>Fixed an issue with event transmission in the Purchase Connector. This fix does not affect any production versions of the Purchase Connector and is related to its update to version 6.15.x.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.15.1
      </td>

      <td>
        2024-08-19
      </td>

      <td>
        <ul><li>Fixed an issue with Reinstall Detection that occurred when two or more apps from the same vendor were installed on the device.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.15.0
      </td>

      <td>
        2024-08-06
      </td>

      <td>
        <ul><li>Added the `logAdRevenue` API to send ad revenue data to AppsFlyer. **Note:** Starting with this version, the AdRevenue Connector should no longer be used; it must be replaced by the `logAdRevenue`method. For more details, see [here](https://dev.appsflyer.com/hc/docs/ad-revenue-2).</li><li>Made internal updates related to the Purchase Connector. Apps that use the Purchase Connector and update to this SDK release must also update their Purchase Connector to v6.15.0.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.6  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-07-24
      </td>

      <td>
        <ul><li>Fixed an issue where the SDK was making redundant calls to the `getConversionData` API (GCD) when starting a new session; this does not impact measurement.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.5  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-07-03
      </td>

      <td>
        <ul><li>Fixed an issue where the SDK would send the manual consent data that had been set by the app, even if the code for sending the manual consent had been removed.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.4  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-06-10
      </td>

      <td>
        <ul><li>Updated Privacy Manifest for the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-ios-sdk#strict-mode-sdk">Strict-Mode  SDK</Anchor>.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.3  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-04-26
      </td>

      <td>
        <ul><li>Fixed automated merging of the Privacy Manifest for apps utilizing Cocoapods.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.2  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-04-19
      </td>

      <td>
        SDK Maintenance
      </td>
    </tr>

    <tr>
      <td>
        6.14.1  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-04-18
      </td>

      <td>
        <ul><li>Added support for the updated Purchase Validation flow. This feature is currently in closed beta. Learn more.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.14.0  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-04-07
      </td>

      <td>
        <ul><li>Added Privacy Manifest support. <Anchor target="_blank" href="/marketers/docs/implement-privacy-manifest-in-your-app">Learn more about the Privacy Manifest in AppsFlyer</Anchor>.</li><li>Added an XCFramework signature to the SDK, allowing developers using Xcode 15 to validate the SDK’s origin and authenticity.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.13.2  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-03-26
      </td>

      <td>
        <ul><li>Fixed an issue that was causing the release of apps using SPM in Xcode 15.3 to fail. See the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-release-notes#version-6132">developer release notes</Anchor> for more information.</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.13.1  <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-03-05
      </td>

      <td>
        <ul><li>Fixed an issue with sending consent data for non-GDPR users in a CMP consent flow (DMA).</li></ul>
      </td>
    </tr>

    <tr>
      <td>
        6.13.0   <br />End of support:  <br />2027-03-08
      </td>

      <td>
        2024-02-08
      </td>

      <td>
        <ul><li>Added support for Google's new EU consent policy</li></ul>
      </td>
    </tr>
  </tbody>
</Table>

<div id="unsupported-sdk-versions" />

## Unsupported SDK Versions

The following SDK versions have reached **End-of-Support** status. These versions can no longer send data to AppsFlyer, and any traffic from them will be rejected.

| Version | Release date | Notes |
| --- | --- | --- |
| 6.12.3 | 2024-01-04 | <ul><li>A new `original_link` parameter has been added to the Deep Linking callback within the Email Service Provider (ESP) resolving flow.</li><li>All references to the iAd Framework have been removed.</li></ul> |
| 6.12.2 | 2023-08-24 | SDK Maintenance |
| 6.12.1 | 2023-07-20 | <ul><li>Fixed an issue in SKAdNetwork 4.0 causing the Coarse conversion value to be reported as "None"</li><li>Fixed a crash in the tvOS implementation</li></ul> |
| 6.12.0 | 2023-06-28 | Removed bitcode support from the SDK |
| 6.11.2 | 2023-06-13 | Fixed an issue introduced in v6.11.0, wherby calling  `validateAndLogInAppPurchase`  (the legacy API for Purchase Validation and logging) does not log the purchase event.   <br />  <br />**Important:** If you are using `v6.11.0`or `v6.11.1`, and the `validateAndLogInAppPurchase` API please upgrade to this version. |
| 6.11.1 | 2023-05-24 | SDK Maintenance |
| 6.11.0 | 2023-04-25 | <ul><li>A new AppsFlyer domain name in the URL used by the SDK to send requests to AppsFlyer servers.</li><li>Changed behaviour of the setHost API when empty or null values are sent. [Learn more](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#sethost)</li></ul> |
| 6.10.1 | 2023-04-02 | Added the `link` parameter to the UDL payload of Direct Deep Linkinig scenarios |
| 6.10.0 | 2023-02-15 | SKAdNetwork 4.0 support. <Anchor target="_blank" href="/marketers/docs/skadnetwork-skan-solution-guide">Learn more about the AppsFlyer SKAdNetwork solution</Anchor> |
| 6.9.2  <br />End of support:  <br />2025-09-08 | 2023-01-31 | Updated the internal request structure for Get Conversion Data (GCD). **Note**: Response data remains the same. |
| 6.9.1  <br />End of support:  <br />2025-09-08 | 2022-11-28 | Updated the internal request structure for Get Conversion Data (GCD). **Note**: Response data remains the same. |
| 6.9.0  <br />End of support:  <br />2025-09-08 | 2022-11-06 | Updated the internal API for AdRevenue reporting. Starting this version, only the [Generic Connector for AdRevenue](https://dev.appsflyer.com/hc/docs/ad-revenue-2) is supported.<br /><br />This version of the SDK is compatible with AdRevenue Connector `V6.9.0`. |
| 6.8.1  <br />End of support:  <br />2025-09-08 | 2022-08-09 | **Reinstall Detection**: Improved the ability to detect and report re-installations of the app using on-device storage. This capability can be controlled in the AppsFlyer dashboard from the <Anchor target="_blank" href="/marketers/docs/app-settings">Apps Setting page</Anchor>. |
| 6.8.0  <br />End of support:  <br />2025-03-03 | 2022-07-19 | For Reinstall Detection, please use SDK V6.8.1+ |
| 6.7.0  <br />End of support:  <br />2025-03-03 | 2022-06-19 | Update the implementation for SKAdNetwork to use the updated Apple API `updatePostbackConversionValue`, introduced in iOS 15.4.<br /><br />This has no effect on the data sent from SKAdNetwork, and does not require any change to the app code. |
| 6.6.1  <br />End of support:  <br />2025-03-03 | 2022-05-16 | SDK Maintenance |
| 6.6.0  <br />End of support:  <br />2025-03-03 | 2022-05-01 | Added more parameters to UDL's `didResolveDeepLink` callback for Direct Deep Linking flow (existing users). <Anchor target="_blank" href="/marketers/docs/bulletin-additional-parameters-available-for-deep-linking-existing-users">For more information</Anchor>. |
| 6.5.4  <br />End of support:  <br />2025-03-03 | 2022-03-23 | SDK Maintenance |
| 6.5.3  <br />End of support:  <br />2025-03-03 | 2022-03-02 | **Bugfix:** Fixed an issue with a double invocation of `didResolveDeepLink` on links based on URI scheme. |
| 6.5.2  <br />End of support:  <br />2025-03-03 | 2022-01-26 | SDK Maintenance |
| 6.5.1  <br />End of support:  <br />2025-03-03 | 2022-01-03 | SDK Maintenance |
| 6.5.0  <br />End of support:  <br />2025-03-03 | 2021-12-22 | Refactoring and internal changes. |
| 6.4.4  <br />End of support:  <br />2025-03-03 | 2021-12-12 | SDK Maintenance |
| 6.4.3  <br />End of support:  <br />2025-03-03 | 2021-11-30 | Stability fix for MacOS 10.14.6 with xcframework. |
| 6.4.2  <br />End of support:  <br />2025-03-03 | 2021-10-28 | SDK Maintenance |
| 6.4.1  <br />End of support:  <br />2025-03-03 | 2021-10-24 | Resolved stability in Unity apps. |
| 6.4.0  <br />End of support:  <br />2025-03-03 | 2021-09-12 | **Added API:** <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setsharingfilterforpartners">`setSharingFilterForPartners`</Anchor> lets you configure which partners the SDK should exclude from data-sharing.<br /><br />As of this version, `setSharingFilter` and <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setsharingfilterforallpartners">`setSharingFilterForAllPartners`</Anchor> are deprecated. |
| 6.3.5  <br />End of support: 2024-08-31 | 2021-08-19 | **Added API**: [`setCurrentDeviceLanguage`](https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setcurrentdevicelanguage)<br /><br />Starting this version the language is no longer collected automatically by the SDK. |
| 6.3.4  <br />End of support: 2024-08-31 | 2021-07-21 | <ul><li>**Bugfix:** Fixed issue with running the SDK on XCode 12.5 Simulators</li><li>Minor fixes and updates.</li></ul> |
| 6.3.2  <br />End of support: 2024-08-31 | 2021-06-17 | Improved debug logs. |
| 6.3.1  <br />End of support: 2024-08-31 | 2021-06-02 | SDK Maintenance |
| 6.3.0  <br />End of support: 2024-08-31 | 2021-05-13 | <ul><li>Apple Silicon support: Added support to run the SDK on a simulator using Mac machines with the M1 chipset</li><li>Starting this version, the SDK supports iOS `9`+. iOS `8` is no longer supported.</li><li>iOS Strict Mode SDK: Added support for Carthage dependency manager</li><li>Technical update for the OneLink API</li></ul> |
| 6.2.6  <br />End of support: 2024-08-31 | 2021-04-25 | <ul><li>Bugfix: SKAdNetwork rules didn't load when SDK initialization occurred after `didFinishLaunchingWithOptions`</li><li>Bugfix: `waitForATTUserAuthorization` edge-case causing the launch event to be sent without IDFA, even if user consent is given</li><li>Allow the SDK to run on iOS 8 devices</li><li>Cleanup and removal of unused code and data</li></ul> |
| 6.2.5  <br />End of support: 2024-08-31 | 2021-04-06 | Refactoring, cleanup, removal of unused data from the SDK.<br /><br />Starting this version:<ul><li>The `setShouldCollectDeviceName` method is deprecated and will not return the device name</li><li>The `wifi` parameter sent from the SDK is set to `False`</li></ul> |
| 6.2.4  <br />End of support: 2024-08-31 | 2021-03-15 | Bugfix related to SKAdNetwork revenue measurement mode and in-app events that contain `AF_REVENUE`  parameter.<br /><br />Starting this version, in the case of revenue measurement: any event containing `AF_REVENUE` affects the conversion value. Prior to this change, the conversion value was set only if it was in the framework of the`AF_PURCHASE` event.<br /><br />**Note:** If you implement SKAdNetwork Revenue measurement, you must upgrade to this version. |
| 6.2.3  <br />End of support: 2024-08-31 | 2021-03-07 | Bugfix related to calling SKAdNetwork's `updateConversionValue`. |
| 6.2.2  <br />End of support: 2024-08-31 | 2021-02-18 | SDK Maintenance |
| 6.2.1  <br />End of support: 2024-08-31 | 2021-02-15 | Support <Anchor target="_blank" href="/marketers/docs/server-to-server-events-api-for-mobile-s2s-mobile">Event reporting by S2S</Anchor> |
| 6.2.0  <br />End of support: 2024-08-31 | 2021-02-07 | Additional API: <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/ios-sdk-reference-appsflyerlib#setpartnerdata">setPartnerData</Anchor> |
| 6.1.4  <br />End of support: 2024-08-31 | 2021-01-12 | SDK Maintenance |
| 6.1.3  <br />End of support: 2024-08-31 | 2020-12-24 | <ul><li>Additional API: <Anchor target="_blank" href="/marketers/docs/additional-sdk-integration-guide#record-push-notifications">`addPushNotificationDeepLinkPath`</Anchor> (supports Movable Ink)</li><li>Support <Anchor target="_blank" href="https://developer.apple.com/documentation/adservices">Apple AdServices Framework</Anchor></li></ul> |
| 6.1.2  <br />End of support: 2024-08-31 | 2020-12-03 | SDK Maintenance |
| 6.1.1  <br />End of support: 2024-08-31 | 2020-11-17 | Introduce <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-ios-sdk#strict-mode-sdk">Strict mode SDK</Anchor> |
| 6.1.0  <br />End of support: 2024-08-31 | 2020-11-09 | Support <Anchor target="_blank" href="https://dev.appsflyer.com/docs/ios-unified-deep-linking">Unified deep linking API</Anchor> |
| 6.0.8  <br />End of support: 2024-08-31 | 2020-10-28 | Support <Anchor target="_blank" href="/marketers/docs/apple-app-clips-integration-guide">Apple App Clips</Anchor> attribution |
| 6.0.7  <br />End of support: 2024-08-31 | 2020-10-21 | SDK Maintenance |
| 6.0.6  <br />End of support: 2024-08-31 | 2020-10-20 | SDK Maintenance |
| 6.0.5  <br />End of support: 2024-08-31 | 2020-10-08 | SDK Maintenance |
| 6.0.4  <br />End of support: 2024-08-31 | 2020-09-30 | Supports multiple redirects from ESPs |
| 6.0.3  <br />End of support: 2024-08-31 | 2020-09-06 | <ul><li>API name change:<br />waitForAdvertisingIdentifier --> waitForATTUserAuthorization</li><li>SDK collects IDFA by default for iOS 14 (as for earlier iOS versions)</li></ul> |
| 6.0.2   <br />End of support: 2024-08-31 | 2020-08-27 | <ul><li>API name change:<br />deviceLoggingDisabled --> anonymizeUser</li><li>AppTrackingTransparency (ATT) dialog is required to collect IDFA for iOS 14</li><li>Added support for IDFV cross-promotion attribution</li></ul> |
| 6.0.1 beta  <br />End of support: 2024-08-31 | 2020-08-06 | <ul><li>Support added for <Anchor target="_blank" href="/marketers/docs/skadnetwork-skan-solution-guide">SKAdNetwork attribution</Anchor>, to help advertisers measure campaign success while maintaining user privacy</li></ul> |
| 6.0.0 beta  <br />End of support: 2024-08-31 | 2020-08-04 | <ul><li>Extended debugging capabilities</li><li>Major changes to SDK functionality and API. [Learn more](/docs/appsflyer-ios-sdk-release-notes#ios-v600-release-notes)</li></ul> |

<div id="see-also" />

> 📄 **See also**
>
> * <Anchor target="_blank" href="/marketers/docs/about-att-and-skan">Quickstart guide to iOS 14, ATT, and SKAdNetwork</Anchor>

<div data-zendesk-anchors="h_01JVHFG6PN34YFWNZKX2CYHJV8=important h_01JVHEKR4MTFV0FDHMTQW00BCS=end-of-support-vs-deprecated ios-sdk-v6=ios-sdk-release-notes 01H8W3DDM1BYRSPMFTA3TCY8EQ=ios-sdk-release-notes h_01JVHGN5NVRMGN9SJ5DWEAJYN3=unsupported-sdk-versions h_01HE7RE2EPQX872DKNDBJ2G2QE=see-also" />