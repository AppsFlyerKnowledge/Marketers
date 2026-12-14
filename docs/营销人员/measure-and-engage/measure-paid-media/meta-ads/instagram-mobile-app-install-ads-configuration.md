---
title: Instagram 移动应用激活广告配置
metadata:
  keywords:
    - Facebook
    - Instagram
    - install ads
    - integrated partner
    - Advertisers
    - Developers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2015-09-09T01:10:44Z'
  edited_at: '2026-12-11T12:38:02Z'
  id: 207034066
  locale: zh-cn
  section: Meta ads
  section_id: 6551109855761
  url: https://support.appsflyer.com/hc/zh-cn/articles/207034066
---
> **概览：** 将 Instagram 移动应用安装量添加到您的 Meta 广告账户中。

<Image align="center" alt="instagram_logo.jpg" src="https://files.readme.io/55ab80e2b1ba9d164d978116f3aaaacb9fe7e4571f71e0130a40e1ded16679db-360000492725.jpg" width="101px" />

<div id="setting-up-instagram" />

## 设置 Instagram

在 AppsFlyer 的活跃对接版块中，Instagram 的设置列在 Meta Ads 下。

您可以在<Anchor target="_blank" href="https://developers.facebook.com/docs/marketing-api/guides/instagramads/">此处</Anchor>和<Anchor target="_blank" href="https://www.facebook.com/business/help/1634705703469129">此处</Anchor>查看 Meta 文档。

1. 将您的 Instagram 账户链接至 Meta Business Manager  

   <Image align="center" alt="link-inst-with_fb-account.png" src="https://files.readme.io/c6c7fe17274f0b9af008c4452b4b7ea2233cc5bca8773307fef6afaeb7d06015-11212956311441.png" />
2. 在 Business Manager 中添加 Instagram 账户后，为该账户分配广告账户  

   <Image align="center" alt="assign-inst-ad-to-fb.png" src="https://files.readme.io/658dc57d0056a2217a9f0f5c785b87e24c297158b75c5815eddb64930d00ea17-11213052873745.png" width="550px" />
3. 在活跃对接配置中添加 Facebook 应用 ID，以配置 Meta Ads。
4. 如果您没有 Facebook 应用 ID，请在<Anchor target="_blank" href="https://developers.facebook.com/apps">此处</Anchor>创建。  
   <Image align="center" alt="facebook_app_id.png" src="https://files.readme.io/2e497e1e00c22d0006aebd540b24c47ba4f2907ee9de061dc04ab50bbbe2cc67-14069602144273.png" />

<div id="instagram-landing-page-for-deep-linking" />

## 用于深度链接的 Instagram 落地页

目前，<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#social-app-landing-page">Instagram 支持使用 Universal Links 将用户深度链接至 iOS 应用</Anchor>，但仅适用于静态广告（非商品目录广告）。仅当广告系列选择 **应用** 作为目标位置时，才支持 iOS Universal Links 和 Android App Links。

如果您需要在无法选择 **应用** 作为目标位置的 Instagram 广告系列中使用支持深度链接的自定义链接，例如在 Meta 中创建品牌认知度广告系列，由于该广告系列无法选择 **应用** 作为目标位置，因此不支持 iOS Universal Links 和 Android App Links。您可以<Anchor target="_blank" href="/marketers/zh/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#social-app-landing-page">配置 Instagram 落地页</Anchor>。这样，您就可以在 Instagram 中结合使用 OneLink 和 Universal Links，为用户提供深度链接，改善用户体验。

对于动态广告，可按<Anchor target="_blank" href="/marketers/zh/docs/meta-ads-faq#can-onelink-links-be-used-for-app-opening-and-deep-linking-in-facebook-dynamic-product-ads">此处</Anchor>所述使用 iOS Universal Links、Android App Links 和 URI schemes。

<div data-zendesk-anchors="setting-up-instagram=%E8%AE%BE%E7%BD%AE-instagram instagram-landing-page-for-deep-linking=%E7%94%A8%E4%BA%8E%E6%B7%B1%E5%BA%A6%E9%93%BE%E6%8E%A5%E7%9A%84-instagram-%E8%90%BD%E5%9C%B0%E9%A1%B5" />
