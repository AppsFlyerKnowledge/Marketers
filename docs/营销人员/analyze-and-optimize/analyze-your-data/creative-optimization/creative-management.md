---
title: 素材管理
metadata:
  keywords:
    - Premium
    - Marketers
    - Creative Optimization
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-omer-katzburg
    - Marketers
    - Creative Optimization
  created_at: '2025-09-17T12:01:55Z'
  edited_at: '2026-12-01T16:05:34Z'
  id: 39137008313105
  locale: zh-cn
  section: Creative Optimization
  section_id: 4419063475217
  url: https://support.appsflyer.com/hc/zh-cn/articles/39137008313105
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概览：** 素材管理可帮助您更快地集中管理、审核和投放素材。您可以使用素材管理同步素材存储空间中的素材，了解素材在各媒体渠道的活动状态，轻松找到相关素材，并将其直接上传至受支持的媒体渠道广告系列。

<div id="about-creative-management" />

## 关于素材管理

素材管理是集中管理素材的平台，涵盖从存储空间同步素材到将素材上传至媒体渠道的整个流程。

使用素材管理，您可以：

* 从素材存储空间同步素材。
* 在素材库中集中轻松搜索和审核素材。
* 了解素材在各媒体渠道的活动状态。
* 根据 AI 在投放前给出的评分，确定素材的优先级。
* 将素材直接上传至各媒体渠道的广告系列。
* 查看上传结果，了解哪些素材上传成功、哪些上传失败。

素材管理支持批量处理，帮助营销和素材团队减少手动工作、缩短投放准备时间，并提升广告系列表现。

<div id="get-started" />

## 开始使用

**前期准备**

订阅了<Anchor target="_blank" href="/marketers/zh/docs/creative-optimization-guide">素材优化</Anchor>产品的 AppsFlyer 账户。如需开通素材管理，请联系您的 CSM，或发送邮件至 [hello@appsflyer.com](mailto:hello@appsflyer.com)。可能提供免费试用。

**请按以下步骤开始使用素材管理：**

<div id="sync-creatives-from-the-creative-storage" />

<Accordion title="从素材存储空间同步素材">

素材管理支持从已连接的存储空间同步素材。保存连接后，素材管理会从已连接的存储空间获取素材；后续添加新素材时，素材库也会随之更新。

素材管理目前支持 Google Drive 和 Dropbox。每个渠道的对接流程各不相同。

**支持连接的存储空间包括：**

* [Google Drive](#连接-google-drive)
* [Dropbox](#连接-dropbox)

<div id="connect-google-drive" />

#### 连接 Google Drive

**如需连接 Google Drive 文件夹：**

1. 在 AppsFlyer 中，前往 **优化>素材管理**。

**<Image alt="点击 Creative Management New.png" src="https://files.readme.io/c4ae98a4409b0766c9bd41e2f153d67c3d6168d31af82dadd1f43f345678878e-40988213459217.png" width="35.83%" />**

2. 点击 **素材连接**。

<Image align="center" alt="点击 Creative connection.png" src="https://files.readme.io/a1ba600e90389351dc119bb00a358d14909eb92a3fc0b8391e3efa7650992ae2-small-48939135740689.png" width="150%" />

3. 点击 **添加连接**。
4. 选择 **Google Drive**。
5. 在 Google Drive 中，与 AppsFlyer 服务账号 `creative-google-account-drive@creative-prod.iam.gserviceaccount.com` 共享包含您素材的文件夹，并为该账号授予查看者权限，以便 AppsFlyer 访问该文件夹。
   * 素材管理会同步所选文件夹及其子文件夹中的素材。
6. 返回素材管理并输入文件夹 URL。
7. 选择相应的 App。此步骤为可选操作，但建议您完成，以便正确整理和匹配素材。
8. 点击 **Add URL**。
9. 重复前两步，即可一次连接多个文件夹。

<Image align="center" alt="image (49).png" src="https://files.readme.io/c29dab5dc76470b5e99e8efd8accaec7bfd1c6878f3bcfe8d58d7b650063065b-48939152741393.png" width="92.07%" />

10. 点击**连接**。

<div id="connect-dropbox" />

#### 连接 Dropbox

连接 Dropbox 前，请确保您已使用有权访问相关素材文件夹的账号登录 Dropbox。

**如需连接 Dropbox 文件夹：**

1. 在 AppsFlyer 中，前往 **优化>素材管理**。
2. 点击**素材连接**。
3. 点击**添加连接**。
4. 选择**Dropbox**。
5. 在 Dropbox 登录弹窗中，连接到相应的 Dropbox 账户。
6. 在连接弹窗中，点击**选择文件夹**，然后选择要连接的文件夹。
   * 素材管理会同步所选文件夹及其子文件夹中的素材。

<Image align="center" alt="点击 Choose folders.png" src="https://files.readme.io/13d62001deedecfb95a202aa54d36a1d7948d36aa76ac2a93b056be54d2ffe01-48939135745937.png" width="84.64%" />

7. 为每个文件夹选择相应的应用。此步骤为可选步骤，但建议您完成，以便正确整理和匹配素材。
8. 点击**连接**。

连接创建后，素材管理会开始拉取并处理素材。处理完成后，素材会显示在素材库中，并附有素材类型、同步日期、投放日期、状态和可用版本等元数据。

</Accordion>

<div id="browse-and-select-creatives" />

<Accordion title="浏览并选择素材">

您可以在素材管理的素材库中查看、搜索、筛选和选择素材。

每张素材卡片代表一个素材。一个素材可能包含多个版本，例如不同的解析或格式。通过素材卡片，您可以快速了解素材在各媒体渠道的状态是新增、活跃还是非活跃，并查看首次投放时间、同步到素材管理的时间等概要元数据。系统会自动分析每个新素材并为其评分，帮助您在投放前选出最合适的素材。评分范围从 C 级（成功可能性较低）到 A 级（具备批量投放条件），帮助您优先选择表现出色的素材。

<Image align="center" alt="image (52).png" src="https://files.readme.io/a295ed00e01564b04bd32a7ce515cf41012a62324a8fcd350d1b4b9113e0cacb-small-48939135746577.png" width="150%" />

<div id="filter-creatives" />

#### 筛选素材

使用搜索栏和筛选条件，通过以下方式查找相关素材：

* **搜索栏**：按 ID 或名称搜索素材。
* **应用**：查看与特定应用相关的素材。
* **媒体渠道**：查找目前或过去在特定广告平台活跃的素材。
* **素材类型**：按图片、视频或 HTML 筛选。
* **素材状态**：按新建、活跃或非活跃状态筛选素材。
* **素材评分**：查看具有指定 AI 评分的新素材。
* **同步日期**：查找在指定时间段内添加到素材管理的素材。
* **投放日期**：查找在指定时间段内首次投放的素材。
* **解析**：查找具有指定可用版本的素材。

素材默认按同步日期排序，最近添加的素材排在最前面。您也可以按投放日期或素材名称排序。

</Accordion>

<div id="upload-creatives-to-media-sources" />

<Accordion title="将素材上传至媒体渠道">

准备投放素材后，从素材库中选择一个或多个素材，然后点击**上传至媒体渠道**。

素材管理目前仅支持为应用推广广告系列上传素材。各广告平台的要求和上传目标结构不同，因此上传配置取决于您选择的媒体渠道。

对于所有受支持的媒体渠道，您都可以一次将素材上传至多个目标位置。

**支持的媒体渠道包括：**

* [Google Ads](#google-ads)
* [Meta Ads](#meta-ads)
* [TikTok Ads](#tiktok-ads)
* [Mintegral](#mintegral)
* [Unity Ads](#unity-广告)
* [AppLovin](#applovin)

#### Google Ads

对于 Google Ads，您可以将素材上传到现有的应用推广广告组中。

1. 从素材库中选择素材。
2. 点击**上传至媒体渠道**。
3. 选择 Google Ads。
4. 选择所需的上传目标信息：Google 账号和广告组。
   * 您可以使用广告系列筛选器，缩小特定广告组的搜索范围。
   * 无需添加 YouTube 频道。
5. 如果上传的素材包含视频，请选择这些视频是否面向儿童。
6. 从**所有素材**部分选择素材，并将其分配给广告组。
7. 如果某个素材有多个版本，请选择要上传的版本。
8. 检查配置以及所有验证消息。
9. 点击**上传至 Google Ads**。

<Image align="center" alt="点击上传至 Google Ads.png" src="https://files.readme.io/5280a1a396584e6874d8a2c24882fb9be4b25747d322fab607944da57a8fcdc9-48939152742545.png" width="100%" />

<div id="note" />

> 📘 **注意**
>
> 首次批量上传大量素材前，建议先用单个素材进行测试，确认素材在所选媒体渠道中正确显示。

#### Meta Ads

对于 Meta，您可以在现有广告集中创建广告。

1. 从素材库中选择素材。
2. 点击**上传至媒体渠道**。
3. 选择 Meta Ads。
4. 选择所需的上传目标信息：Meta 广告账户和广告集。
   * 您可以使用广告系列筛选器，缩小广告组的搜索范围。
5. 根据需要创建任意数量的新广告。
   * 如果您选择了多个广告集，则每个广告都会在每个广告集中创建。
6. 从**所有素材**部分选择素材，并将其分配给广告。
7. 如果素材有多个版本，请选择您要上传的版本。

<Image align="center" alt="Meta Ads.png" src="https://files.readme.io/56c387af74f4904921770abdee23e0d27a92e8f26c40d2d4fa46a4c42a4e2bb0-48939152743441.png" width="1838px" />

8. 检查设置及可能出现的验证信息。
9. 点击**下一步**。
10. 配置广告级字段：Facebook 公共主页、Instagram 个人资料、主要文本、标题、CTA、上线状态，以及是否允许 Meta 增强您的素材。
    * 默认情况下，此设置适用于所有新创建的广告。如需编辑特定广告，请从**自定义特定广告**下拉菜单中选择该广告。
11. 点击**在 Meta 中创建广告**。

<Image align="center" alt="image (55).png" src="https://files.readme.io/95125f551e731428a8d18a7ba1162246a867cdff4e0d34aee3950e08446c5eeb-48939152744209.png" width="1840px" />

#### TikTok Ads

在 TikTok Ads 中，您可以将素材上传到现有的应用推广广告。

1. 从素材库中选择素材。
2. 点击**上传至媒体渠道**。
3. 选择 TikTok。
4. 选择所需的上传目标信息：TikTok 广告账户和广告。
   * 您可以使用广告系列和广告组筛选条件，缩小特定广告的搜索范围。
   * 无需添加 YouTube 渠道。
5. 从**所有素材**部分选择素材，并将其分配给广告。
6. 如果素材有多个版本，请选择您要上传的版本。
7. 检查设置及可能出现的验证信息。
8. 点击**上传至 TikTok**。

<div id="unity-ads" />

#### Unity 广告

<div id="note-1" />

> 📘 **注意**
>
> 目前，在 Unity Ads 中，您只能将素材上传至 Unity 的素材库。即将支持直接上传至广告系列。

1. 从图库中选择素材。
2. 点击**上传至媒体渠道**。
3. 选择 **Unity Ads**。
4. 选择要关联素材的应用，以及素材的语言（可选）。
5. 如果素材有多个版本，请选择要上传的版本。
6. 点击**上传至 Unity Ads**。

#### Mintegral

<div id="note-2" />

> 📘 **备注**
>
> 目前，您只能将素材上传至 Mintegral 的素材库。即将支持直接上传至广告系列。

1. 从图库中选择素材。
2. 点击**上传至媒体渠道**。
3. 选择 **Mintegral**。
4. 选择要关联素材的 Mintegral 账户。
5. 如果素材有多个版本，请选择要上传的版本。
6. 点击**上传至 Mintegral**。

#### AppLovin

<div id="note-3" />

> 📘 **备注**
>
> 仅部分广告主有权访问 AppLovin 的广告活动管理 API。如需申请访问权限或了解资格要求，请联系您的 AppLovin 代表。

在 AppLovin 中，您可以将素材上传至现有素材组，也可以新建素材组。

1. 从素材库中选择素材。
2. 点击 **上传到媒体渠道**。
3. 选择 AppLovin。
4. 选择是新建素材组，还是上传到现有素材组。

**如需创建新素材组：**

1. 选择 AppLovin 账号。
2. 选择要创建素材组的广告系列。
3. 输入素材组名称。
4. 选择上线状态。
5. 点击 **添加**。您可以根据需要创建任意数量的素材组。
6. 从 **所有素材** 部分选择素材，并将其分配到素材组。
7. 如果素材有多个版本，请选择您要上传的版本。
8. 检查配置及可能出现的验证信息。
9. 点击**上传至 AppLovin**。

**要上传到现有素材组，请按以下步骤操作：**

1. 选择 AppLovin 账号。
2. 选择您要将素材上传到的素材组。
   * 您可以使用广告系列筛选器，缩小特定素材组的搜索范围。
3. 从 **所有素材** 部分选择素材，并将其分配到素材组。
4. 如果素材有多个版本，请选择您要上传的版本。
5. 检查配置及可能出现的验证信息。
6. 点击**上传至 AppLovin**。

</Accordion>

<div id="review-upload-results" />

<Accordion title="查看上传结果">

开始上传后，上传窗口会自动关闭。您可以继续工作，素材管理会在后台继续上传。

要查看上传结果，请在素材管理图库中点击**上传历史记录**。

上传历史记录显示此前的上传任务及其结果，包括：

* 媒体渠道和上传目标。
* 上传状态：成功、部分成功或失败。
* 已上传的素材数量及所选素材总数。
* 上传完成时间。
* 上传失败的素材详情。

如果上传结果为部分成功或失败，素材管理会在上传历史记录中显示相应标记，方便您稍后查看问题。在详情视图中，上传失败的素材会显示失败原因。

</Accordion>

<div id="creative-activity-status" />

<Accordion title="素材使用状态">

素材状态可帮助您了解素材在已连接的媒体渠道中的使用情况。

在素材库中，每个素材可能显示以下状态：

* **新**：素材尚未上线。
* **活跃**：素材当前正在投放。
* **非活跃**：素材此前处于活跃状态，但当前未在投放。

素材管理还可帮助您了解活跃素材当前在哪些位置投放。点击素材卡片打开右侧面板，即可查看该素材具体在哪些广告系列和广告组中处于活跃状态。

使用状态信息，您可以回答以下问题：

* 接下来应该上传哪些新素材？
* 哪些素材在某个媒体渠道处于活跃状态，可以在另一个媒体渠道测试？
* 哪些素材之前经过测试，可能值得重新上线？
* 哪些素材在测试广告系列中处于活跃状态，应该上传到更多广告系列？

</Accordion>

<div id="traits-and-limitations" />

## 特性与限制

| 特性 | 描述 |
| --- | --- |
| 广告系列范围 | 素材管理目前仅支持应用推广广告系列。 |
| 支持的存储源 | 目前支持与 Google Drive 和 Dropbox 同步素材库。 |
| 上传目标因广告平台而异 | 不同媒体渠道支持的上传目标和必填字段有所不同。 |
| 上传方式因广告平台而异 | 上传方式因广告平台而异。  <br />Google Ads、Meta Ads 和 TikTok 支持将素材直接上传至广告系列（作为广告或素材组）；Unity Ads 和 Mintegral 目前仅支持将素材上传至广告平台的素材库。 |
| 素材要求 | 素材文件的格式、维度、时长和大小必须符合各广告平台的要求。 |
| 上传历史范围 | 上传历史记录的是上传结果，不反映素材后续的投放或审核状态。 |

<div id="see-also" />

> 📄 **另请参阅**
>
> * <Anchor target="_blank" href="/marketers/zh/docs/creative-optimization-guide">素材优化指南</Anchor>

<div data-zendesk-anchors="about-creative-management=%E5%85%B3%E4%BA%8E%E7%B4%A0%E6%9D%90%E7%AE%A1%E7%90%86 get-started=%E5%BC%80%E5%A7%8B%E4%BD%BF%E7%94%A8 h_01KXDN2V1R9SRPFSRGZZ4ZA62S=sync-creatives-from-the-creative-storage connect-google-drive=%E8%BF%9E%E6%8E%A5-google-drive h_01KXDN2V1RGCDYJ074FV4KJY8T=%E8%BF%9E%E6%8E%A5-google-drive connect-dropbox=%E8%BF%9E%E6%8E%A5-dropbox h_01KXDN2V1R75971RE5ECTDM8TM=%E8%BF%9E%E6%8E%A5-dropbox h_01KXDN2V1RAA882M55HK9152D6=browse-and-select-creatives filter-creatives=%E7%AD%9B%E9%80%89%E7%B4%A0%E6%9D%90 h_01KXDN2V1RHJJZC67ZM84TNT0Y=%E7%AD%9B%E9%80%89%E7%B4%A0%E6%9D%90 h_01KXDN2V1R8CXZ4XGTX656XRWF=upload-creatives-to-media-sources h_01KXDN2V1RE8748NWSCJP824PD=google-ads h_01KXDN2V1R31MABH1A3G0T9B84=%E6%B3%A8%E6%84%8F h_01KXDN2V1RG25RR7BXYAFVEAT7=meta-ads h_01KXDN2V1RBANB482286YP1QSY=tiktok-ads unity-ads=unity-%E5%B9%BF%E5%91%8A h_01KXDN2V1R52Y91AZNVGPPWW44=unity-%E5%B9%BF%E5%91%8A h_01KXDN2V1RF9TZ25DFYQ91RVRC=%E6%B3%A8%E6%84%8F-1 h_01KXDN2V1REED32CRW83W7MMC9=mintegral h_01KXDN2V1SVWASV4KGJJ2VC162=%E5%A4%87%E6%B3%A8 h_01KXDN2V1RSFB2GHDPN95S90EJ=applovin h_01M1H2RMVW2CYMV7KBBSHJ9686=%E5%A4%87%E6%B3%A8-1 h_01KXDN2V1S8NZP8F4QN51NS3XP=review-upload-results h_01KXDN2V1SC0PHRY810NJG6QY3=creative-activity-status traits-and-limitations=%E7%89%B9%E6%80%A7%E4%B8%8E%E9%99%90%E5%88%B6 h_01KXDN2V1SDNR1Z5FTKEJNDZF3=%E5%8F%A6%E8%AF%B7%E5%8F%82%E9%98%85" />
