---
title: お知らせ ｜ エンゲージメントタイプの表示対象を拡大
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
  created_at: '2024-10-29T15:52:59Z'
  edited_at: '2026-11-18T14:57:16Z'
  id: 29614354758545
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/29614354758545
---
| **変更内容** | Enriched Engagement Types（EET）が、すべてのアカウントに表示されるようになります。 |
| --- | --- |
| **影響** | <ul><li>対応するすべてのアドネットワーク（クリックベースのアドネットワークとSRN）について、エンゲージメントタイプが報告されます。</li><li>`engagement_type`パラメータが未設定、または値が一致しない場合は、<Anchor target="_blank" href="/marketers/ja/docs/bulletin-unspecified-engagement-type">デフォルトで`click_unspecified`または`impression_unspecified`が設定されます</Anchor>。</li><li>エンゲージビューとエンゲージクリックの<Anchor target="_blank" href="/marketers/ja/docs/about-enriched-engagement-types#attribution-model-with-enriched-engagement-types-beta">アトリビューションの優先度は、クリックと同じ</Anchor>になり、アドネットワーク間で統一されます。</li><li>アトリビューションやインストール数への影響はありません。</li><li><Anchor target="_blank" href="/marketers/ja/docs/about-enriched-engagement-types#networks-that-report-engagement-types">対応する非SRNアドネットワーク</Anchor>のみ：連携タブに、エンゲージクリックとエンゲージビューのルックバック期間を設定する新しいスライダーが追加されます。デフォルトは、既存の連携では7日、新しい連携では2日です。</li><li>対応するSRNアドネットワークでは、パートナーの**連携**タブで設定したクリックスルーのルックバック期間が使用されます。</li><li>ダッシュボードで**エンゲージメントタイプ**のディメンションを確認できます。</li><li>広告主が選択した場合、ローデータレポートに`engagement_type`が含まれます。</li><li>エンゲージビューは`attributed_touch_type=impression`で報告されます（Google AdsとTikTokも同様）。</li><li>11月19日以降、クリックからエンゲージビューへの移行が生じる場合があります。<ul><li>`attributed_touch_type=click`の減少</li><li>`attributed_touch_type=impression`の増加</li></ul></li><li>**ビュースルー**のトグルが無効でも、エンゲージビューは計測・報告されます。これらのインプレッションがエンゲージビューであることを識別するには、`attributed_touch_type`だけに頼らず、ダッシュボードとローデータレポートの`engagement_type=engaged_view`指標を使用してください。</li><li>総インプレッション数には、エンゲージビューと通常のビューの両方が含まれます。 IPMを算出するには、**総インプレッション数からエンゲージビュー数を差し引く**必要があります。エンゲージビューはインプレッションの一部であり、重複計上するとインプレッション数が過大になるためです。</li><li>インストールは、常に最も優先度の高い接触タイプにアトリビューションされます。ビューとエンゲージビューの両方が報告された場合、インストールはエンゲージビューにアトリビューションされます。同じキャンペーンの接触であるため、ビューは貢献としては記録されません。</li></ul> |
| **適用日** | 2024年11月 |
| **対応するアドネットワーク** | 現時点では、許可されたアドネットワークのみがAppsFlyerにエンゲージメントタイプを報告できます。 |
| **留意事項** | EETに関する情報は、以下のKB記事をご確認ください。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/about-enriched-engagement-types">Enriched Engagement Types</Anchor></li><li><Anchor target="_blank" href="/partners/ja/docs/enriched-engagement-types-guide-for-ad-networks">パートナー向けEnriched Engagement Typesガイド</Anchor></li></ul> |