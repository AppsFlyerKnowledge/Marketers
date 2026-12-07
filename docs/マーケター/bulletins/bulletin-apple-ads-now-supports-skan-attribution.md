---
title: お知らせ ｜ Apple AdsがSKANアトリビューションに対応
metadata:
  keywords:
    - Advertisers
    - Marketers
    - SKAdNetwork (SKAN)
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2025-04-15T08:21:59Z'
  edited_at: '2026-11-18T14:56:39Z'
  id: 34395758837137
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/34395758837137
---
| **変更内容** | AppsFlyerでApple Ads（AA）のSKANポストバックをすべて取り込み、処理・レポートできるようになりました。他のアドネットワークと同様に、プライバシーを保護しながら計測できます。 |
| --- | --- |
| **更新日** | 10/04/2025 |
| **留意事項** | **iOS 26.2**以降、Apple Adsのポストバックは、<strong>SKAdNetwork（SKAN）</strong>に代わり<strong>AdAttributionKit（AAK）</strong>を使用して署名・送信されます。<br /><br />**iOS 26.1以前**では、Apple Adsのポストバックは引き続きSKAdNetworkを使用します。<br /><br />AppsFlyerがApple Adsのすべてのポストバックを受信できるよう、Appleの開発者向けドキュメントに従い、**SKAdNetworkとAdAttributionKitの両方のポストバックコピー**をAppsFlyerに送信するようアプリを設定してください。<br /><br />**AAのSKANデータの確認先**<ul><li>**2025年4月10日〜5月26日：** Data Lockerの<Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports#postback::315d5a62">SKANローポストバックコピーレポート</Anchor>で確認できます。</li><li>**2025年5月27日以降：** すべてのSKANダッシュボード、API、Data Locker出力、SSOTで確認できます。</li></ul>**アトリビューションの変更**：SKANでこれまで他のアドネットワークにアトリビューションされていたインストールが、AAにアトリビューションされる場合があります。<br /><br />**データの粒度：**<ul><li>SKANポストバックには、標準のSKANフィールドのみが含まれます。キャンペーン、広告セット、広告、地域、クリエイティブに関する補完フィールドは**NULL**になります。</li><li>**広告掲載位置のマッピング（skad\_campaign\_idを使用）：**</li><li>10 -> 検索結果</li><li>20 -> 検索タブ</li><li>30 -> Todayタブ</li><li>40 -> プロダクトページ</li></ul>**注意**<br />Appleが共有するのは、広告の掲載位置に関する情報のみです。 SKANポストバックのCampaign IDフィールドを使用し、4種類の掲載位置（検索結果、検索タブ、Todayタブ、プロダクトページ）を示します。実際のキャンペーンIDや、キャンペーン単位のレポートは取得できません。<ul><li>media\_sourceは**Apple Search Ads**、skad\_ad\_network\_idは**com.apple.ads**です。</li></ul>**対応するSKANバージョン：**<ul><li>AAは**SKAN 1.0〜3.0**に対応し、**クリックスルーアトリビューション**のみをサポートします。</li><li>iOS 26.2以降は、AdAttributionKit（AAK）が使用されます。</li><li>現時点では、ビュースルーには対応していません。</li></ul>**SSOTへの影響**：重複排除のロジックは変わりません。 AppsFlyerの従来の方式でまだアトリビューションされていないAAのポストバックはSSOTに含まれ、それ以外はSSOTで重複排除されます。 |
| **必要な対応** | AppsFlyerでAAのSKANデータを有効にするには、<Anchor target="_blank" href="/marketers/ja/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">SKANとAdAttributionKitのポストバックをAppleからAppsFlyerへ直接転送</Anchor>するよう、アプリを設定してください。<ul><li>既に設定済みの場合、追加の対応は不要です。</li></ul>注意：この機能を利用するには、アプリをiOS 15以降で実行する必要があります。 Appleによると、95%を超えるユーザーがこの要件を満たしています。 |