---
title: お知らせ ｜ OneLinkからサードパーティのAndroidアプリストアへのリダイレクト
metadata:
  keywords:
    - Marketers
    - OneLink
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - OneLink
  created_at: '2021-04-08T08:39:22Z'
  edited_at: '2026-11-18T14:58:18Z'
  id: 360019130678
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/360019130678
---
| 変更内容 | OneLinkテンプレートに、アプリをインストールしていないユーザーを、サードパーティのAndroidアプリストアにリダイレクトするオプションが追加されます。 |
| --- | --- |
| 適用日 | 2021年5月19日 |
| 対象 | <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template">OneLinkテンプレートの設定</Anchor> |
| 変更点 | 変更前：アプリをインストールしていないユーザーのリダイレクト先として、Apple App Store、Google Play、WebのURLを選択できました。<br /><br />変更後：OneLinkテンプレートで、以下のサードパーティのAndroidアプリストアもリダイレクト先として選択できるようになります。<ul><li>Huawei AppGallery</li><li>Xiaomi Market</li><li>Samsung Galaxy Store</li><li>Oppo App Market</li><li>Vivo App Store</li></ul> |
| 留意事項 | <ul><li>サードパーティのAndroidアプリストアにリダイレクトするには、そのストアのアプリのパッケージ名が、OneLinkテンプレートで選択したAndroidアプリのパッケージ名と同じである必要があります。</li><li>リダイレクトにはAPKのパッケージ名（例：com.shop.app）が使用されます。ストアを選択する前に、そのパッケージ名のアプリが対象ストアに存在することを確認してください。</li><li>ユーザーのリダイレクトには、Androidアプリのパッケージ名のみが抽出されます。たとえば、AppsFlyer上の名前にcom.shop.app-storeのようにチャネルが含まれる場合、抽出されるのはcom.shop.appのみです。この場合、リダイレクトは機能しますが、アトリビューションは機能しません。</li><li>Google Playに公開されていないAndroidアプリを選択する場合は、すべてのAndroidユーザーのリダイレクト先URLを入力する必要があります。</li></ul>![](https://files.readme.io/5e9df9148e5059160401391ef857ad965d1154e1ee7516bc33804de6badc5cd9-4403341605265.png)<ul><li>Androidアプリをサードパーティのストアでのみ配信している場合は、<Anchor target="_blank" href="/marketers/ja/docs/set-up-multi-store-android-attribution#dashboard-per-store-adding-the-app">アプリの追加時に、Google Playのステータスを「ストア外で公開」に設定する必要があります</Anchor>。その他のステータスを選択すると、サードパーティのストアにはリダイレクトされず、エラーメッセージが表示されます。</li></ul> |