---
title: お知らせ ｜ AppsFlyer S2S APIのアップグレード
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2023-11-28T16:26:35Z'
  edited_at: '2026-11-18T14:59:10Z'
  id: 20509378973457
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/20509378973457
---
| **変更内容** | APIをより安全に利用し、不正を減らすため、AppsFlyerはアプリ内イベント向けのサーバー間（S2S）APIをアップグレードしました。既存のエンドポイントは今後廃止される予定のため、切り替えの準備を始めることをお勧めします。<br /><br />AppsFlyerは、お客様に代わってデータを送信するサードパーティの技術パートナー向けにも、対応方法を準備しています。 |
| --- | --- |
| **適用日** | 2023年12月12日 |
| **前提条件** | 新しいS2S APIへの更新は、管理者のみが行えます。 |
| **必要な対応** | AppsFlyerへのS2Sアプリ内イベント送信に使用する以下の項目を更新します。<ol><li><Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_s2s_inappevent">POST S2Sアプリ内イベントAPI</Anchor>を開きます。</li><li>URLの置き換え：<br />変更前：<Anchor target="_blank" href="https://api2.appsflyer.com/inappevent">https://api2.appsflyer.com/inappevent</Anchor><br />変更後： <Anchor target="_blank" href="https://api3.appsflyer.com/inappevent">https://api3.appsflyer.com/inappevent</Anchor></li><li>認証ヘッダーの更新：Devキーを<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">**新しいS2Sキー**</Anchor>に置き換えます。</li><li>Segment、Tealium、Amplitude、mParticle、RevenueCatなどの連携済みパートナーを通じてAppsFlyerにS2Sイベントを送信している場合は、連携の更新方法を各パートナーにお問い合わせください。</li></ol> |
| **推奨する対応** | **本番環境のすべての呼び出しを新しいAPIに更新する前に、以下をご確認ください。**<br /><br />新しいエンドポイントに複数のテスト用アプリ内イベントを送信し、**エラーが返されないことを確認**することを強くお勧めします。 |
| **留意事項** | 新しいAPIへの更新後、古いエンドポイントに不正イベントが送信される懸念がある場合は、CSMまたはAppsFlyerサポートにお問い合わせください。その際、対象のアプリIDを必ず含めてください。<br /><br />本番環境の移行完了後、AppsFlyerはこれらのアプリの旧APIエンドポイントをブロックし、不正な呼び出しを防ぎます。 |
| **新しいAPIへの更新が必要なユーザー** | 新しいアプリ内イベント向けS2S APIへの更新が必要なのは、広告主のみです。 |
| **S2S APIについて** | <Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">S2SとAPIトークン</Anchor>の詳細をご確認ください。 |