---
title: お知らせ ｜ Meta Adsのチャネル別内訳の更新
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2026-08-04T08:33:09Z'
  edited_at: '2026-11-18T14:57:46Z'
  id: 49465306965393
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/49465306965393
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | 2026年8月6日以降、Metaでは`impression_device`の内訳を取得するために、広告アカウントごとのオプトインが必要になります。 MetaのレポートAPIでは、1回のクエリで地域とチャネルの両方の内訳を含むコストデータを返せないため、オプトインしていないアカウントでは、以下のデータが不足します。<ul><li>マイダッシュボードのデフォルトビューに、チャネル別のコストデータが表示されない場合があります。</li><li>コストETLに、Metaのデータが含まれない場合があります。</li></ul>チャネル別のクリエイティブパフォーマンスデータにも、同じ制限が適用されます。 |
| **適用日** | 2026年8月6日 |
| **留意事項** | Metaは、AppsFlyerのお客様のアカウントに、このオプトインを自動適用します。 8月6日より前の対応は不要です。<ul><li>8月6日以降にチャネル別のコストデータやクリエイティブパフォーマンスデータが不足している場合、アカウントに自動オプトインがまだ適用されていません。</li></ul> |
| **必要な対応** | 以下の対応を行ってください。<ol><li>8月6日以降、マイダッシュボードのチャネル別コストデータと、チャネル別のクリエイティブパフォーマンスデータを確認します。</li><li>データが不足している場合は、Metaに直接お問い合わせのうえ、オプトインを有効にする方法を確認するか、AppsFlyerの担当者にご相談ください。</li><li>アカウントにオプトインが適用されると、まもなく過去データが補完され、データは自動的に揃います。</li><li>広告マネージャで、アカウントの「インプレッションデバイス」が既に有効になっているかを直接確認することもできます。手順は、以下の[広告マネージャでのインプレッションデバイスの確認](#広告マネージャでのインプレッションデバイスの確認)を参照してください。</li></ol> |

<div id="check-impression-device-in-ads-manager" />

## 広告マネージャでのインプレッションデバイスの確認

広告アカウントでインプレッションデバイスが有効になっているか確認するには、次の手順に従ってください。

1. <Anchor target="_blank" href="https://adsmanager.facebook.com/">広告マネージャ</Anchor>に移動し、**設定**を選択します。

<Image align="center" alt="「設定」ボタンが表示されている広告マネージャのツールバー" src="https://files.readme.io/64c9ac8d571e88bfd098b542456886cc64d6320bf3856721335a077c4f19e5b5-49469436208529.png" />

2. ビューの作成パネルで、<strong>配信（Delivery）</strong>を選択します。
3. 配信の下で、<strong>追加の内訳（Additional Breakdowns）</strong>を探します。
4. 追加の内訳の**インプレッションデバイス（Impression Device）**（`impression_device`）の横にあるプラス記号が、既に選択されているかを確認します。選択されていれば、そのアカウントのオプトインは有効です。

<Image align="center" alt="時間帯、インプレッションデバイス、フリークエンシー値のプラスアイコンが表示されている、広告マネージャの「追加の内訳」パネル" src="https://files.readme.io/71eb7c75a3f49a82e98522fcf418acbc6ef378eeda5f093535a168aa8505ade1-49469462456081.png" />

<div data-zendesk-anchors="check-impression-device-in-ads-manager=%E5%BA%83%E5%91%8A%E3%83%9E%E3%83%8D%E3%83%BC%E3%82%B8%E3%83%A3%E3%81%A7%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AE%E7%A2%BA%E8%AA%8D h_01KZ63J08GPADE2AH0KV9NNESC=%E5%BA%83%E5%91%8A%E3%83%9E%E3%83%8D%E3%83%BC%E3%82%B8%E3%83%A3%E3%81%A7%E3%81%AE%E3%82%A4%E3%83%B3%E3%83%97%E3%83%AC%E3%83%83%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%81%AE%E7%A2%BA%E8%AA%8D" />
