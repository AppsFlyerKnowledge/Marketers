---
title: AppsFlyer Token 管理
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
    - Agencies
    - Ad Networks
  created_at: '2020-01-01T09:50:22Z'
  edited_at: '2026-11-12T11:55:05Z'
  id: 360004562377
  locale: zh-cn
  section: Account security
  section_id: 6551173202065
  url: https://support.appsflyer.com/hc/zh-cn/articles/360004562377
---
> **概览：** 使用 Token 有助于提高数据安全性。用户可通过 AppsFlyer API 访问数据，或通过服务器到服务器调用接收事件数据。管理员可以管理多个 Token，同时保持数据连续性。包括根据需要创建、重命名和移除 API Token 及服务器到服务器 Token。

<div id="important" />

> 🚧 **重要提示！**
>
> * 只有管理员才能查看和管理 Token。账户用户无权访问 Token 页面。
> * 请妥善保存好您的token，因为这关系到您的数据读取权限。请勿在公共代码库中发布 Token。
> * 建议每 180 天重置一次 Token。

<div id="about-appsflyer-tokens" />

## AppsFlyer Token 简介

广告主需要使用 Token 才能通过 AppsFlyer API 以及 S2S 调用指令获取数据。管理员可将 Token 用于以下用途：

* 安全措施：
  * 更换 Token，以应对 Token 泄露或疑似未授权访问等特定安全问题
  * 根据常规安全策略，定期更换 Token
* 管理不同的 API 调用
* 用于测试
* 用于特定功能，例如 OneLink API

<div id="reaching-the-tokens-page" />

## 访问 Token 页面

1. 在顶部栏中，打开账户菜单（email 地址下拉菜单）> **安全中心**。
2. 在 **AppsFlyer API Token** 部分，点击 **管理您的 AppsFlyer API Token。** 页面会显示当前的 Token。

<div id="token-types" />

## Token 类型

不同类型的 Token 用途各异。默认情况下，每个新账户都会生成一个 API Token（API token V2）。管理员最多可为每种类型创建两个 Token，详情请见下表。

| Token 类型 | 用途 |
| --- | --- |
| <span id="api-token"></span>API token | 一种 JWT Token（JSON Web Token），用于授权 Pull API、Cohort API、ROI API 等 API 调用。 |
| <span id="onelink-api-premium"></span><Anchor target="_blank" href="/marketers/zh/docs/use-onelink-api-to-create-links-in-large-scale-campaigns">OneLink API</Anchor>（高级） | 一种用于 OneLink API 的专用 Token。OneLink API 可用于生成个性化链接，以在大规模广告活动中实现最优的用户互动效果。 |
| <span id="s2s-token"></span>S2S token | 通过调用 S2S API 发送数据时使用。 |
| <span id="mcp-token"></span>MCP token | 用于通过 AppsFlyer MCP 验证第三方或自托管系统的身份。 |

<div id="note" />

> 📘 **注意**
>
> 如果您要对接的功能需要专用的 API V2 Token（例如<Anchor target="_blank" href="/marketers/zh/docs/beta-advanced-security-protect360-module">高级安全模块</Anchor>），且您已达到两个 Token 的上限，则可以重新利用现有的 API V2 Token，而不必申请新的 Token；同一个 Token 可用于多种用途。

<div id="manage-your-tokens" />

## 管理 Token

管理员可以管理多个 Token：创建、重命名和移除 Token。这主要用于以新 Token 替换现有 Token。操作时，请先[创建](#创建-token)新 Token 并将其部署到您的系统中，待新 Token 可用后，再[删除](#删除-token)旧 Token。

<div id="retrieve-tokens" />

### 获取 Token

1. 在顶部栏中，打开账户菜单（email 地址下拉菜单）> **安全中心**。
2. 在 **AppsFlyer API tokens** 部分，点击 **管理您的 AppsFlyer API tokens**。
3. 界面会显示可用 Token。
4. 复制所需的 Token。

<div id="create-a-token" />

### 创建 Token

1. 在 [**Tokens** 页面](#访问-token-页面)中，点击 **+ New token**。
2. 输入 Token 名称。
3. 选择 Token 类型。
4. 点击 **创建 Token**。

<div id="note-1" />

> 📘 **注意**
>
> * API V2 Token 在创建后会立即激活。
> * S2S、OneLink 和其他类型的 Token 最多可能需要 30 分钟才能变为活跃状态。
>   * 激活完成前，Token 状态为**待处理**。
>   * 请在 Token 状态变为**活跃**后使用该 Token。
> * 请确保将新 Token 部署到您的系统中。

<div id="delete-a-token" />

### 删除 Token

<div id="warning" />

> ❗️ **重要提示**
>
> * 删除 Token 后，依赖该 Token 的系统可能会出现故障。
> * 删除 Token 后，该 Token 会从 Tokens 页面移除，并且使用原 Token 发起的所有调用都会被拒绝。
> * 如需更换 Token，请先创建新 Token 并将其部署到系统中。待新 Token 可用（即不再处于“待处理”状态）后，才能删除旧 Token。

1. 在 [**Tokens** 页面](#访问-token-页面)中，点击要删除的 Token 对应的删除图标。
2. 输入「删除 token」以确认删除该 Token。
3. 点击**删除 Token**。

<div id="applications-of-the-api-v2-token" />

## API V2 Token 的应用场景

广告主和广告平台使用 API V2 Token 的应用场景：

<div id="advertiser" />

### 广告主

| API V2 Token |
| --- |
| Pull API 原始数据报告 |
| Pull API 汇总数据 |
| 获取应用列表 |
| 群组分析 |
| SKAN 汇总报告 |
| 复制渠道对接设置 |
| 设置安装 referrer 解密密钥 |
| 净收入 API |
| OpenDSR API |
| Master API |
| <Anchor target="_blank" href="/marketers/zh/docs/audiences-import-audience-segments-from-internal-systems#imported-audience-management-api">导入受众 API</Anchor> |
| 高级安全模块对接（Android） |

<div id="ad-network" />

### 广告平台

| API V2 token |
| --- |
| 广告平台的应用列表 |
| 与广告投放管理平台对接 |
| 对接合作伙伴的 Protect360 报告 |
| InCost |

<div id="applications-of-the-s2s-token" />

## S2S token 的用途

下表列出了广告主使用 S2S token 的场景：

<div id="advertiser-1" />

### 广告主

| S2S token |
| --- |
| <Anchor target="_blank" href="/marketers/zh/docs/server-to-server-events-api-for-mobile-s2s-mobile">移动端应用内事件S2S API</Anchor> |
| 网页事件 S2S API |

<div id="ad-network-1" />

### 广告平台

| S2S token |
| --- |
| AppsFlyer 预装 referrer 归因 |

<div id="note-2" />

> 📘 **注意**
>
> 大多数广告平台已无法自行生成 S2S token。因此，管理员在界面中看不到生成 S2S token 的选项。只有特定的托管渠道支持自行生成 S2S token。

<div id="applications-for-the-onelink-token" />

## OneLink token 的用途

广告主使用 OneLink API token 的场景包括：

<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/create-onelink-attribution-link">创建</Anchor>、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/get-onelink-attribution-link">获取</Anchor>、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/update-onelink-attribution-link">更新</Anchor>和<Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/delete-onelink-attribution-link">删除</Anchor>带有自定义参数的 OneLink 短链。

<div id="applications-for-the-mcp-token" />

## MCP Token 的使用方式

如需了解 MCP Token 的可用使用场景，请参阅<Anchor target="_blank" href="/marketers/zh/docs/beta-appsflyer-mcp">AppsFlyer MCP 文章</Anchor>。

<div data-zendesk-anchors="01HFNX0XS4RAB543NKR12B2W50=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA overview=appsflyer-token-%E7%AE%80%E4%BB%8B h_01HFY5D0E1H66CEB3KMJQEXV4K=appsflyer-token-%E7%AE%80%E4%BB%8B reaching-the-tokens-page=%E8%AE%BF%E9%97%AE-token-%E9%A1%B5%E9%9D%A2 h_01HFTT570KF3XM9MBSFYRDYN9S=%E8%AE%BF%E9%97%AE-token-%E9%A1%B5%E9%9D%A2 token-types=token-%E7%B1%BB%E5%9E%8B h_01HFBR7KP8BZN7KH0BNJ982WK8=token-%E7%B1%BB%E5%9E%8B h_01M36NWJZ03NKZVAC2SCTAWBFX=%E6%B3%A8%E6%84%8F manage-your-tokens=%E7%AE%A1%E7%90%86-token h_01HFY5D0E1AF4NYPX31W3VJYQC=%E7%AE%A1%E7%90%86-token retrieving-api-tokens=%E8%8E%B7%E5%8F%96-token h_01HBQN3T2HKEMNC8MSR0THYW2S=%E8%8E%B7%E5%8F%96-token create-a-token=%E5%88%9B%E5%BB%BA-token h_01HFY5D0E1FECQC1HN0EXWMXAV=%E5%88%9B%E5%BB%BA-token h_01HFY5D0E1HJFKFPRT8WVNPHDG=%E6%B3%A8%E6%84%8F-1 delete-a-token=%E5%88%A0%E9%99%A4-token h_01HFY5D0E2B1KXGSFZR0AYAER5=%E5%88%A0%E9%99%A4-token h_01HFY5D0E2KZYG0J2R7GR1R7W5=%E9%87%8D%E8%A6%81%E6%8F%90%E7%A4%BA-1 applications-of-the-api-v2-token=api-v2-token-%E7%9A%84%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF h_01HG64DMW7PYRXBMZN00EQN991=api-v2-token-%E7%9A%84%E5%BA%94%E7%94%A8%E5%9C%BA%E6%99%AF v20-token%E2%80%94advertiser-apis=%E5%B9%BF%E5%91%8A%E4%B8%BB h_01HBQN7TBASK192P8D7AEWM9P6=%E5%B9%BF%E5%91%8A%E4%B8%BB v20-token%E2%80%94ad-network-apis=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0 h_01HBQN7TBAWAHEQXMYK9V14G0M=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0 applications-of-the-s2s-token=s2s-token-%E7%9A%84%E7%94%A8%E9%80%94 h_01HG64M8K1PPY2Z2406MC78EEN=s2s-token-%E7%9A%84%E7%94%A8%E9%80%94 advertiser=%E5%B9%BF%E5%91%8A%E4%B8%BB-1 h_01JSKCVT6ACKHECVJGZ0QVD8C6=%E5%B9%BF%E5%91%8A%E4%B8%BB-1 h_01JSKD341C1EKE51Z16MMPG3Ckjh=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0-1 ad-network=%E5%B9%BF%E5%91%8A%E5%B9%B3%E5%8F%B0-1 h_01KKBYBR8M9ZJWVB3MP1QG4FR4=%E6%B3%A8%E6%84%8F-2 applications-for-the-onelink-token=onelink-token-%E7%9A%84%E7%94%A8%E9%80%94 h_01JSKCWS5406YQJP3RR9KAXJC9=onelink-token-%E7%9A%84%E7%94%A8%E9%80%94 applications-for-the-mcp-token=mcp-token-%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F h_01K9YD2Y9M1C8QDBS5H048XYYD=mcp-token-%E7%9A%84%E4%BD%BF%E7%94%A8%E6%96%B9%E5%BC%8F" />
