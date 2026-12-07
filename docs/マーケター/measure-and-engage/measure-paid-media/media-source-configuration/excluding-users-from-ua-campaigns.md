---
title: ユーザー獲得キャンペーンからの既存ユーザーの除外
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Agencies
    - Ad Networks
  created_at: '2020-05-03T10:11:31Z'
  edited_at: '2026-11-12T11:57:51Z'
  id: 360007949158
  locale: ja
  section: Media source configuration
  section_id: 6551067072785
  url: https://support.appsflyer.com/hc/ja/articles/360007949158
---
> **概要：** ユーザー獲得（UA）キャンペーンの対象から既存ユーザーを除外することで、同じ予算でより多くのインストールを獲得し、ROASを改善できます。

<div id="issues-and-consequences" />

## 課題とその影響

複数のメディアソースからアプリにユーザーが流入している場合、各メディアソースのUAキャンペーンで、既存ユーザーにも広告が配信されることがあります。

その結果、次のような理由でキャンペーンの成果が低下する可能性があります。

* **費用の重複**：過去に獲得費用を支払ったユーザーのインプレッションやクリックに、再び費用が発生します。
* **コンバージョン率への影響**：UAキャンペーンの成果が実際よりも低く見えてしまいます。既存ユーザーへの広告表示にインプレッションが使われるため、インストール数が少なくなります。
* **新規ユーザーの獲得機会の損失**：アプリを利用していないユーザーに広告を表示できていれば、新たなアプリユーザーを獲得できた可能性があります。

これと同様によく見られる成果低下の要因が、<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#what-is-srn-mistargeting">SRNでの意図しないターゲティング</Anchor>です。同じSRNでUAキャンペーンとリターゲティングキャンペーンの両方を実施していると、この重大な問題が発生することがあります。<Anchor target="_blank" href="/marketers/ja/docs/self-reporting-networks-srns#意図しないターゲティングはどの程度問題になりますか">詳細はこちら</Anchor> 

<div id="solutions" />

## 解決方法

既存ユーザーをUAキャンペーンの対象から除外するために、アドネットワークに提供する情報を更新する方法を説明します。

<div id="manual-update" />

### 手動での更新

AppsFlyerからユーザーレベルのインストールローデータを収集し、デバイスIDのリストを作成します。そのリストをアドネットワークに送信し、既存ユーザーを配信対象から除外します。

このローデータを自社のBIシステムに取り込むには、次の方法があります。

* ローデータレポートのダウンロード
* Pull APIでのローデータの定期取得
* Push APIによるリアルタイム収集
* SDKからのコンバージョンデータの取得

<div id="note" />

> 📘 **注意**
>
> 手動で次のリストをアドネットワークに送信するまでの間は、新たにアプリユーザーとなった人にもUAキャンペーンの広告が配信される可能性があります。

### Audiences

**<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiences</Anchor>** は、AppsFlyerのプレミアム機能です。ユーザーの中から選んだセグメントを、指定した複数のアドネットワークに毎日自動で送信します。

**Audiences**を利用すると、次のような利点があり、除外リストを効率よく管理できます。

* **運用の手間を軽減**：自社にもアドネットワークにも、開発や保守の作業は不要です。
* **簡単に利用開始**：簡単な初期設定を済ませると、オーディエンスのアップロードを開始できます。
* **効率的な更新**：24時間ごとにセグメントがアドネットワークに自動送信されます。

<div data-zendesk-anchors="issues-and-consequences=%E8%AA%B2%E9%A1%8C%E3%81%A8%E3%81%9D%E3%81%AE%E5%BD%B1%E9%9F%BF solutions=%E8%A7%A3%E6%B1%BA%E6%96%B9%E6%B3%95 manual-update=%E6%89%8B%E5%8B%95%E3%81%A7%E3%81%AE%E6%9B%B4%E6%96%B0" />
