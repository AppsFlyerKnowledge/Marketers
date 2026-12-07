---
title: お知らせ ｜ Meta install referrerを使用したローデータレポートでのMeta Adsアトリビューションの取得
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2024-02-12T10:47:33Z'
  edited_at: '2026-11-18T14:57:27Z'
  id: 22461635687185
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/22461635687185
---
| **変更内容** | Meta install referrerは、アプリインストールを目的とする、Facebook、Instagram、Audience NetworkのAndroid広告キャンペーンのアトリビューション計測を支援します。 Google Play Install Referrerに加えて利用できます。 |
| --- | --- |
| **適用日** | 2024年2月28日 |
| **前提条件** | 以下を確認してください。<ul><li>リファラのデータが正しく渡されるよう、AppsFlyer SDKバージョン**V6.12.6**以降を使用していること。</li><li>連携ページに<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup#encrypted-data-from-the-referrer">Install Referrerの復号キー</Anchor>を入力していること。</li><li>ユーザーのデバイスに、<Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-android-sdk#prerequisites">こちらに記載されたバージョン</Anchor>がインストールされていること。</li></ul> |
| **必要な対応** | <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/install-android-sdk#configure-meta-install-referrer-support">Meta install referrerへの対応を設定</Anchor> |
| **留意事項** | リファラのデータは、Meta Ads連携で提供されるデータよりも優先され、ローデータレポートで取得できます。この仕組みは、クリックスルーとビュースルーの両方のアトリビューションに適用されます。 |
| **影響** | <ul><li>ローデータレポートで、Metaにアトリビューションされるインストールが増える可能性があります。</li><li>ローデータレポートに、マッチタイプを示す新しい2つの値、`fb_referrer`と`ig_referrer`が含まれるようになります。<ul><li>`fb_referrer`：Facebookアプリからのアトリビューション</li><li>`ig_referrer`：Instagramアプリからのアトリビューション</li><li>`fb_referrer`または`ig_referrer`：Audience Networkからのアトリビューション</li></ul></li></ul> |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/meta-ads-integration-setup#userlevel-data">Meta install referrer</Anchor>

<div data-zendesk-anchors="h_01H9FHRVKE88CXGH8G7E26ZXT2=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
