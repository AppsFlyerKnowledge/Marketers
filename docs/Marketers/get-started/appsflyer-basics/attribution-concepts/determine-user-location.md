---
title: Determine user location
metadata:
  keywords:
    - IPs
    - Advertisers
    - Agencies
    - Ad Networks
    - ip
    - digital element
    - zip
    - dim
    - zip code
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2019-01-29T12:52:11Z'
  edited_at: '2025-04-08T09:14:14Z'
  id: 360000847378
  locale: en-us
  section: Attribution concepts
  section_id: 6551394235409
  url: >-
    https://support.appsflyer.com/hc/en-us/articles/360000847378-Determine-user-location
---
> **At a glance:** User location is determined using the device IP address which is mapped to the general location of the user (city, state, country, and so on). User location impacts creatives selection, campaign cost, engagement, and user quality.

<Image align="center" alt="5888ResolveIpAddress_us-en.png" src="https://files.readme.io/166e48fb0bb90b627bc51e29b53a556b71939749ab3e5eadff7d6edf0f0dfd25-360011758517.png" />

<div id="determining-user-location" />

## Determining user location

User actions in the device are reported to AppsFlyer. The actions (events) contain various data fields including the device IP address.

In some cases, the true device IP is masked by a VPN, mechanism like iOS 15 Private Relay, or SKAN postback proxy servers. Consequently, the IP address to geo-location conversion described in this article may be wrong or misleading. AppsFlyer has no control over this.

The IP address is converted by AppsFlyer into geo-location information using data provided by <Anchor target="_blank" href="http://www.digitalelement.com/">Digital Element</Anchor>, the global IP location leader.

* The geo-location information can include:
  * Territory (country): ISO 3166 (alpha-2) codes, or  EU (Europe) or AS (Asia) if no territory-specific information is available.
  * City: This can correlate to a neighborhood or district within the city without being directly related to the actual city boundaries.
  * DMA (designated market area, regions, or geographic areas for television viewing measured by the <Anchor target="_blank" href="https://www.nielsen.com/us/en/solutions/nielsen-global-connect/">Nielsen</Anchor> company. <Anchor target="_blank" href="https://drive.google.com/file/d/11-yBgLbHOtgAbvMpK6-dwYW1Ea9GxPsj/view?usp=drivesdk">Metro codes in CSV file.</Anchor>
  * Region: The geographic region or continent.
  * State or province: See table of <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/1F_7yH9NNcFeWaJ2gWquoHJGFI2SiwlgcJLxznlN6cSM/edit?usp=drivesdk">localized state names in CSV file</Anchor>. We use the region field in this table. This consists of up to 3 letters or numbers.
  * Postal code.
* IP address to geo-location tables are updated at regular intervals, usually weekly.

**Example: Conversion of IP address to geolocation**![IPTables_us-en.png](https://files.readme.io/0d7d4d4190face77e18476bdb9e47fdd26ed62ab91cd641f76f728d9a7c8d005-360011787798.png)

<div id="note-regarding-the-united-kingdom-uk" />

> 📘 **Note regarding the United Kingdom (UK)**
>
> <Image align="center" alt="blobid0.png" src="https://files.readme.io/33ed45ea49e3308e17a237400ea6c6e9d33c495a9c83197041fdae282f9c65a4-360006637538.png" width="62px" />
>
> * In the platform, the United Kingdom is denoted using the code UK.
> * The ISO 3166 code for the United Kingdom is GB. UK is reserved, but not allocated, by ISO for the United Kingdom.

<div id="location-discrepancies" />

### Location discrepancies

In some cases, there may be differences in the derived location of users between AppsFlyer and other platforms, even if other platform uses Digital Element to resolve IP addresses. Possible reasons for location discrepancy are:

* **Database updates:** to enable fast attribution, AppsFlyer resolves the IP addresses into location data internally. AppsFlyer fetches the global map from Digital Element periodically and not in real-time. If AppsFlyer and the other platform fetch Digital Element data at different times this can explain differences.
* **ISP changes:** Digital Element databases change rapidly as service providers (ISPs) change their IP mappings.
* **Different plans/methods:** Digital Element offers different package plans based on the required level of granularity. Other platforms using different Digital Element packages or different methods for defining a device's ID, may provide different results.
* **Proxy, or VPN:** If a user implements a VPN or proxy, then we won't know the true user IP address. The Geo resolution will be according to the VPN/proxy address.
* **To learn more:** <Anchor target="_blank" href="https://www.digitalelement.com/blog/the-tricky-science-behind-ip-geolocation/">The tricky science behind IP geolocation</Anchor>

<div data-zendesk-anchors="h_01HDP1SA5YV96YMPPFGN9H6RGE=determining-user-location h_01HDP1SA5YR7JWDHX2BNXXTKT9=note-regarding-the-united-kingdom-uk h_01HDP1SA5YNA9N4P9AD4RHWS0J=location-discrepancies" />
