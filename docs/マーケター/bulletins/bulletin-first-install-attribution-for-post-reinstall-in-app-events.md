---
title: お知らせ ｜ 再インストール後のアプリ内イベントを初回インストールにアトリビューション
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2024-06-05T15:04:01Z'
  edited_at: '2026-11-18T14:57:24Z'
  id: 25676426941457
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/25676426941457
---
| **変更内容** | この機能強化により、リエンゲージメントまたは<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#reattribution">リアトリビューション</Anchor>後のすべての<Anchor target="_blank" href="/marketers/ja/docs/measure-reinstalls#再インストール後のアプリ内イベント">アプリ内イベント</Anchor>とセッションが、「未アトリビューションのオーガニック」ではなく、最初の流入元メディアソース（初回インストール）にアトリビューションされます。<br /><br />![Screenshot 2024-06-11 at 8.44.30.png](https://files.readme.io/42a96ec533d217ee4dadad71592023d1fd0c977557308638f3553660a95fc7b5-25827620446353.png) |
| --- | --- |
| **適用日** | 2024年7月31日初回インストールモードは、適用日以降にAppsFlyerに追加されたアプリにのみ、自動的に適用されます。 2024年7月31日より前に追加されたアプリは、AppsFlyerにお問い合わせのうえ、初回インストールモードへ移行することをお勧めします。 |
| **前提条件** | なし |
| **必要な対応** | なし |
| **留意事項** | インストール時と再インストール時の両方で、デバイス識別子（IDFAやGAIDなど）をアプリと共有することに同意したユーザーのみ、アプリ内イベントが初回インストールにアトリビューションされます。それ以外は、「未アトリビューションのオーガニック」として扱われます。 |
| **影響** | <ul><li>**2024年7月31日以降**にAppsFlyerに追加されたアプリ：影響なし。</li><li>**2024年7月31日より前**に追加されたアプリ：AppsFlyerにお問い合わせのうえ、初回インストールモードへ移行することをお勧めします。移行後は、以下の変化が生じる場合があります。<ul><li>再インストール後に初回インストールへアトリビューションされるアプリ内イベントとセッションが増え、その分、これらのイベントでオーガニックに分類されるアトリビューションが減る可能性があります。</li><li>最初にアトリビューションされたメディアソースのMAU（月次アクティブユーザー数）が増え、オーガニックのMAUが減る可能性があります。</li><li>アプリが初回インストールモードに切り替わる日は、セッション数が2倍になります。その結果、コホートの1日目のリテンション率が通常より高くなります。</li></ul></li></ul> |