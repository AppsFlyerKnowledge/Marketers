---
title: X Ads（原 Twitter Ads）设置指南 - 概览
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2021-11-09T09:31:36Z'
  edited_at: '2026-12-07T12:56:21Z'
  id: 4410464316049
  locale: zh-cn
  section: X Ads (formerly Twitter Ads)
  section_id: 6551370375569
  url: https://support.appsflyer.com/hc/zh-cn/articles/4410464316049
---
> **概览：** 本文将为您介绍 X Ads 账户与 AppsFlyer 对接的相关信息。

<Image align="center" alt="X Ads logo.png" src="https://files.readme.io/cecae90650321943ad1cb6d22b7f27d3d28b0484f1706cb1be1a19099dfbb20d-20375448207377.png" width="167px" />

<div id="mobile-app-promotion-on-x-ads" />

## 在 X Ads 上推广移动应用

您可以通过 X Ads Mobile App Promotion 在 X Ads 上推广您的应用。广告主可以借助精心设计的应用卡片推广移动应用，推动安装、应用内互动和深度链接。应用用户可以直接通过 X Ads 时间线轻松安装应用并与之互动。

<div id="x-ads-user-privacy" />

## X Ads 用户隐私保护

X Ads 用户可以决定将哪些信息共享给广告主：

* 如果用户的设置禁止向广告主共享其互动信息，则由 X Ads 带来的安装和应用内事件不会出现在原始数据中，但仍会归因给 X Ads。
* 汇总归因数据不受 X Ads 政策影响，会在 AppsFlyer 中准确显示。
* 因此，X Ads 的汇总数据报告与原始数据报告之间会存在差异。

自 2021 年 7 月 31 日起，未加入 X Ads Advanced Mobile Measurement（AMM）项目的广告主将无法接收所有 X Ads MACT 用户级数据。

广告主可以通过 AMM 计划获得更为全面的用户级数据，但需要先授权让 X Ads 进行审核，确保 X Ads 数据仅用于移动衡量。该计划符合数据保护法以及行业惯例。  
**加入 AMM 项目：** 前往 ads.twitter.com/help > **移动应用、转化跟踪 & 受众管理**，然后选择 **高级移动衡量项目协议表**。

注意：加入 AMM 项目前收到的用户级数据无法导出。

如需了解更多详情，请联系您的 X Ads 客户经理。

<div id="x-ads-and-appsflyer-skan-interoperation" />

## X Ads 与 AppsFlyer 之间的 SKAN 互通性

X Ads 通过专用 API 发送 SKAdNetwork 回传数据。您可以在 <Anchor target="_blank" href="/marketers/zh/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">SKAN面板&lt;0>中查看来自 X Ads 的 SKAN 数据。</Anchor>

X Ads 会在 SKAN 回传中添加以下数据字段：

* 广告系列名称
* 即广告系列的 ID
* 广告组名称
* 广告组 ID

<div data-zendesk-anchors="mobile-app-promotion-on-twitter=%E5%9C%A8-x-ads-%E4%B8%8A%E6%8E%A8%E5%B9%BF%E7%A7%BB%E5%8A%A8%E5%BA%94%E7%94%A8 h_01H9QR6TH7M0H5YMXRWVVAYRK9=%E5%9C%A8-x-ads-%E4%B8%8A%E6%8E%A8%E5%B9%BF%E7%A7%BB%E5%8A%A8%E5%BA%94%E7%94%A8 twitter-user-privacy=x-ads-%E7%94%A8%E6%88%B7%E9%9A%90%E7%A7%81%E4%BF%9D%E6%8A%A4 h_01H9QR6TH74R50K00H7FYN61KC=x-ads-%E7%94%A8%E6%88%B7%E9%9A%90%E7%A7%81%E4%BF%9D%E6%8A%A4 twitter-ads-and-appsflyer-skan-interoperation=x-ads-%E4%B8%8E-appsflyer-%E4%B9%8B%E9%97%B4%E7%9A%84-skan-%E4%BA%92%E9%80%9A%E6%80%A7 h_01H9QR6TH74PKBGM5RC4M118GE=x-ads-%E4%B8%8E-appsflyer-%E4%B9%8B%E9%97%B4%E7%9A%84-skan-%E4%BA%92%E9%80%9A%E6%80%A7" />
