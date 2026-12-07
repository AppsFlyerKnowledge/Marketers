---
title: Set up ROI360 ad revenue partner integrations via API
metadata:
  keywords:
    - ad revenue
    - Premium
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2022-10-16T14:53:47Z'
  edited_at: '2026-11-19T09:47:03Z'
  id: 9901416616465
  locale: en-us
  section: Revenue analysis
  section_id: 6551069075089
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/9901416616465-Set-up-ROI360-ad-revenue-partner-integrations-via-API
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** Create, update, get, and delete ad revenue partner integrations for many apps at once, using the Ad Revenue Integrations API.

<div id="note" />

> 📘 **Note**
>
> Requires ROI360.

<div id="about-the-api" />

## About the API

Use the Ad Revenue Integrations API to manage ad revenue integrations in bulk instead of one by one in the platform. With one API call you can:

* Create or update integrations for one or more apps and partners
* Get the integrations of specific apps, or of all apps in your account
* Delete integrations of specific apps, for all partners or only some of them

For each app and partner, you can set one integration type:

| Integration type (as in the platform) | API value | Partner credentials | Source event |
| --- | --- | --- | --- |
| Aggregate level via S2S API | `aggregate_s2s` | Required | Required |
| Device-level via S2S API | `device_s2s` | Required | - |
| Impression-level via SDK | `impression_sdk` | - | - |
| Impression-level (via SDK) with device-level (via S2S API) | `impression_sdk_and_device_s2s` | Required | - |

To learn more about each integration type, see <Anchor target="_blank" href="/marketers/docs/roi360-guide-ad-revenue-attribution">Integration types for ad revenue attribution</Anchor>.

<div id="before-you-begin" />

## Before you begin

* Get the API V2 token. Only the account admin can retrieve it. <Anchor target="_blank" href="/marketers/docs/managing-appsflyer-tokens">Learn more</Anchor>
* For each app, decide which partners and integration types you need. Not all partners support all integration types. See <Anchor target="_blank" href="/marketers/docs/roi360-guide-ad-revenue-attribution#af-accordion-13">List of ad revenue integrated partners</Anchor>.
* Get the API credentials from each partner. You don't need credentials for Impression-level via SDK.
* For Aggregate level via S2S API, choose the source event (for example, `af_app_opened`). Ad revenue is recorded as `<source_event>_monetized`.

<div id="set-up-integrations-via-api" />

## Set up integrations via API

1. Prepare the list of integrations: app ID, partner, integration type, credentials, and source event (where required).
2. Give your developer the API V2 token and this list.
3. Ask your developer to follow the <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview">Ad Revenue Integrations API</Anchor> instructions in the DevHub. The credentials each partner needs are listed in <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-credentials">Partner credentials</Anchor>.
4. Check the integrations in AppsFlyer: **Settings** > **Revenue Settings** > **Ad revenue**, or with the Get integrations API.

The same rules apply as in the platform. For example, if you use a mediation platform, don't keep separate integrations for the networks it mediates, to avoid duplicate data.

<div id="when-changes-take-effect" />

## When changes take effect

| Action | Takes effect |
| --- | --- |
| Create a new integration | Immediately |
| Update an existing integration (including a change of integration type) | At 00:00 UTC the following day |
| Delete an integration | Immediately |

<div id="specs-and-limitations" />

## Specs and limitations

| Spec | Remarks |
| --- | --- |
| Call limit | Up to 1,000 integrations in one create or update call. |
| All or nothing | If one integration in a call fails, none of the integrations in that call are applied. |
| Update | An update fully replaces the existing integration of that app and partner (integration type, credentials, and source event). |
| Enable / disable | Not supported. To stop an integration, delete it. |
| Credentials | Not returned by the Get integrations API. |
| Status and Test connection | Available only in the platform. |
| OAuth partners | Aggregate level via S2S API integrations for Meta ads, Google AdMob, and Google Ad Manager use OAuth, so you can set them up only in the platform. Google AdMob Impression-level via SDK integrations can be set up via the API. |
| API v1.0 | No longer available. If you used it, see <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview#migrating-from-api-v10">Migrating from API v1.0</Anchor>. |

<div data-zendesk-anchors="h_01M7Q5YRV84ZB53RN272R6DMXS=about-the-api h_01M7Q5YRV8RNTSCXFJN6CVYA1R=before-you-begin h_01M7Q5YRV8SDXX547RNRB3WAQD=set-up-integrations-via-api h_01M7Q5YRV8XETQHWV928BHM9D6=when-changes-take-effect h_01M7Q5YRV8TK6RHDSH5QSKJMTM=specs-and-limitations" />
