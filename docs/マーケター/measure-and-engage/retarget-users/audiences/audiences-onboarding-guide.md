---
title: Audiences導入ガイド
metadata:
  keywords:
    - Premium
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2024-08-05T11:44:00Z'
  edited_at: '2026-11-18T18:31:27Z'
  id: 27276077637649
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/27276077637649
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要**：AppsFlyer Audiencesで目的に合わせたオーディエンスセグメントを作成し、パートナーネットワークに接続することで、ユーザー獲得やリマーケティングのキャンペーンを効果的に実施できます。

<Image align="center" alt="53010_Audiences.jpg" src="https://files.readme.io/37aa78c4e885438f7912110a424a9ddbb9ddb7842fcb7239c7e2bc893eb36a50-30778512024081.jpg" />

<div id="about-audiences" />

## Audiencesについて

AppsFlyer <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiences</Anchor>では、オーディエンスセグメントを簡単に作成し、自社メディアと有料広告の両方のチャネルに接続できます。対象に合わせたキャンペーンで、エンゲージメントと成果を高められます。

オーディエンスとは、現在または過去のアプリユーザーのうち、設定した条件を満たすユーザーのグループです。個人の特徴、行動、アトリビューション先、収益、地域、デバイスの種類などを条件にでき、マーケティング戦略に合わせて細かく設定できます。

カスタムオーディエンスを一から作成する、自社データベースからインポートする、業界のベストプラクティスに基づくカスタマイズ可能な「おすすめオーディエンス」を活用して作業時間を短縮する、といった方法があります。作成したオーディエンスをメディアパートナーに接続すると、構成ユーザーの識別子が送信され、パートナー側でもオーディエンスを作成できます。これにより、オーディエンスに合った広告を配信できます。オーディエンスは日次で自動更新され、更新内容が円滑かつ継続的にパートナーに共有されます。キャンペーンの配信後は、Audiences内でパフォーマンス指標を直接確認できます。

<div id="audiences-onboarding" />

## Audiencesの導入

**Audiencesを使い始めるには、以下の手順に従ってください。**

| 作業 | 目的 | 必要な対応 | 担当者 |
| --- | --- | --- | --- |
| 1. Audiencesの契約 |  | 担当営業に連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)宛てにご連絡ください。* | マーケター |
| 2. アカウント単位のプライバシーポリシーの設定 | パートナーに共有するユーザー識別子のポリシーを、アカウント単位で設定します。 | プライバシー<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">ポリシー</Anchor>を設定します。 | マーケター |
| 3. オーディエンスの作成 |  | 作成するオーディエンスの種類を選択します。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#create-a-suggested-audience">おすすめオーディエンス</Anchor>：業界のベストプラクティスに基づく、カスタマイズ可能な既定のオーディエンス。</li><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#create-a-custom-audience">カスタムオーディエンス</Anchor>：一からオーディエンスを作成。</li><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems">インポートオーディエンス</Anchor>：BIやCRMなどの社内システムからインポート。</li></ul> | マーケター |
| 4. パートナーへのオーディエンスの接続 | パートナーに接続し、パートナー側にもオーディエンスを作成します。オーディエンスは日次で更新されます。 | <ol><li>パートナー<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#create-a-new-connection">接続</Anchor>を追加します。</li><li>オーディエンスをパートナーに<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#connect-an-audience-to-media-partners">接続</Anchor>します。</li></ol> | マーケター |
| **任意の作業** |  | <ol><li>パートナーとコントロールグループにオーディエンスを分割して、<Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment">Incrementality</Anchor>の実験を有効にします（Incrementalityの契約者向け）。</li><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-create-better-audiences-with-user-attribute-data">ユーザー属性</Anchor>をインポートします。ユーザーの特徴に関する情報を提供し、より個別に最適化したオーディエンスを作成できます。</li></ol> | マーケター |
| 5. パートナー側で、オーディエンスに合わせたキャンペーンを作成・配信します。 |  | <ol><li>オーディエンスに合わせたキャンペーンを作成します。</li><li>パートナー側でオーディエンスを選択します。</li><li>オーディエンスに配信します。</li></ol> | マーケター |
| 6. キャンペーン結果の分析 |  | <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#campaign-metrics">Audiences</Anchor>やAppsFlyerのほかのダッシュボードでキャンペーン結果を確認します。 | マーケター、データアナリスト |

* Audiencesの契約後、AppsFlyerが過去90日間のすべてのアプリ内イベントデータを取得します。この処理には1〜2週間かかる場合があります。完了すると通知が届き、オーディエンスを作成できるようになります。

** Audiencesは有料の追加機能です。導入に関するサポートが必要な場合は、担当営業に連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)宛てにご連絡ください。

<div data-zendesk-anchors="overview=audiences%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01J2G7RMHSPPXCWJ60W9HZASXX=audiences%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HKHGX9JJQQCKF9SDZRSCM1XJ=audiences%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 xyz-onboarding=audiences%E3%81%AE%E5%B0%8E%E5%85%A5 h_01J2RJFH0B4R815CWDQNEB2C1P=audiences%E3%81%AE%E5%B0%8E%E5%85%A5" />
