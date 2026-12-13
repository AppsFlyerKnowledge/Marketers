---
title: お知らせ ｜ Smart Bannersが複数のメディアソースによるアトリビューションに対応
metadata:
  keywords:
    - OneLink
    - Advertisers
    - smart banners
    - Marketers
    - Smart Banners and Scripts
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Smart Banners and Scripts
  created_at: '2021-08-24T07:01:05Z'
  edited_at: '2026-11-18T14:58:40Z'
  id: 4406100924689
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/4406100924689
---
| **変更内容** | Smart Bannerの設定で、アトリビューションに使用するメディアソースの種類を複数選択できるようになります。 Web-to-appのURLの種類を 1つに限定する必要がなくなります。 |
| --- | --- |
| **適用日** | 2021年8月25日 |
| **対象** | Smart Bannersのバナーグループ設定 |
| **変更点** | **変更前：** バナーグループごとに、1種類のメディアソースに対応していました。 受信リンクのアトリビューションパラメータ、**または**受信リンクのUTMパラメータ、**または**デフォルトのアトリビューションパラメータ（フォールバックにも使用）のいずれかを選択する必要がありました。 AppsFlyerは、受信URLで「pid」または「utm\_source」のいずれかを探していました。<br /><br />**変更後：** バナーグループのメディアソースを1種類に限定する必要がなくなります。上記のメディアソースを、1つ以上組み合わせて設定できます。受信リンクのアトリビューションパラメータ<strong>、および／または</strong>受信リンクのUTMパラメータ<strong>、および／または</strong>デフォルトのアトリビューションパラメータを選択できます。これにより、バナーのリンクをより柔軟にカスタマイズし、ユーザーに適したWeb-to-appの体験を提供できます。 |
| **留意事項** | <ul><li>既存のSmart Bannersとバナーグループの設定は、そのまま維持されます。</li><li>新しいバナーグループでは、複数のメディアソースを選択できるよう、UIが変更されています。</li><li>現行の<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/dl_smart_banner_v2#smart-banners-only">Smart Banners Web SDK</Anchor>を実装する必要があります。旧Web SDK（サポート終了）では、この機能を利用できません。</li></ul>![](https://files.readme.io/35d3888899ee7d95cb81152ab5a72de5bfcf1df40568b7f2fea00c947658fd42-4406108511633.png) |