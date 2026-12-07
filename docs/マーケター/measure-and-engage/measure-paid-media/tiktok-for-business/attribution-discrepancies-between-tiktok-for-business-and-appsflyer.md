---
title: TikTok for BusinessとAppsFlyerのアトリビューションの差異
metadata:
  keywords:
    - Agencies
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2023-10-30T07:45:29Z'
  edited_at: '2026-11-12T12:00:05Z'
  id: 19733501619473
  locale: ja
  section: TikTok for Business
  section_id: 12192554266385
  url: https://support.appsflyer.com/hc/ja/articles/19733501619473
---
> **概要：** TikTok for BusinessとAppsFlyerのアトリビューションモデルの違いを説明します。

<div id="overview" />

## 概要

モバイルユーザー獲得の主要なプラットフォームであるTikTok for BusinessとAppsFlyerは、それぞれ異なるアトリビューションモデルを使用しています。このため、両者のダッシュボードの数値に差異が生じる場合があります。 AppsFlyerはTikTok for Businessと協力して差異の低減に取り組んでいますが、広告主は差異の原因になり得る点を把握しておく必要があります。

<div id="differences-in-attribution-models" />

## アトリビューションモデルの違い

以下の表に、TikTok Ads ManagerとAppsFlyerのダッシュボードで差異が生じる主な原因を示します。

<table><thead><tr><th>原因</th><th>TikTok Ads Manager</th><th>AppsFlyer</th></tr></thead><tbody><tr><td><span id="click-attribution-lookback-window"></span><p><strong>クリックスルーアトリビューションのルックバック期間</strong></p></td><td><p>デフォルトは7日です。ただし、AndroidアプリやTikTokの自己アトリビューション（TikTok—SRN）に移行したアプリでは、別の設定も可能です。</p></td><td><p>デフォルトは7日です。 1～30日の範囲で設定できます。 TikTok側のアトリビューション期間と一致させてください。</p></td></tr><tr><td><span id="viewthrough-attribution-lookback-window"></span><p><strong>ビュースルーアトリビューションのルックバック期間</strong></p></td><td><p>デフォルトは1日です。ただし、AndroidアプリやTikTokの自己アトリビューション（TikTok—SRN）に移行したアプリでは、別の設定も可能です。</p></td><td><p>デフォルトは1日です。 1～48時間の範囲で設定できます。 TikTok側のアトリビューション期間と一致させてください。</p></td></tr><tr><td><span id="multichannel-sourceattribution"></span><p><strong>複数チャネル間のアトリビューション</strong></p></td><td><p>TikTokは、他の媒体への接触にかかわらず、インストールを自社にアトリビューションします。</p></td><td><p>AppsFlyerはラストクリックアトリビューションを使用します（<a href="./appsflyer-attribution-model" target="_blank">AppsFlyerのアトリビューションモデル</a>を参照）。</p></td></tr><tr><td><span id="crossdevice-attribution"></span><p><strong>クロスデバイスアトリビューション</strong></p></td><td><p>TikTokは、広告への接触とインストールが、iOS、Android、デスクトップなどの異なるデバイスで行われたユーザーもアトリビューションします。</p></td><td><p>AppsFlyerは、広告への接触とインストールが同じデバイスで行われたユーザーをアトリビューションします。</p></td></tr><tr><td><span id="different-time-zones"></span><p><strong>タイムゾーンの違い</strong></p></td><td><p>日付範囲の横に表示される<a href="https://ads.tiktok.com/help/article/time-zone" target="_blank">TikTokのタイムゾーン</a>は変更できません。広告アカウントの作成時に設定されたものです。</p></td><td><p>AppsFlyerのアプリのデフォルトタイムゾーンはUTC+0です。 TikTok Events Managerのタイムゾーンに合わせるには、<a href="./app-settings#localization-time-zone" target="_blank">アプリ設定ページ</a>でアプリのタイムゾーンを変更してください。</p></td></tr><tr><td><span id="ios-attribution"></span><p><strong>iOSのアトリビューション</strong></p></td><td><p>iOSアプリについて、TikTok Ads ManagerにはSKANアトリビューションの結果のみが表示されます。</p></td><td><p>AppsFlyerには、SKANアトリビューションの結果に加え、SRNおよびアドバンスSRNのAppsFlyerアトリビューションと、重複を排除したSSOTデータが表示されます。両プラットフォームで一致が見込まれるのは、SKANデータのみです。 </p></td></tr><tr><td><span id="in-app-event-attribution-periods"></span><p><strong>アプリ内イベントのアトリビューション期間</strong></p></td><td colspan="2"><p>初回インストールからの経過日数によって、両プラットフォームのアトリビューションは次のように異なる場合があります。</p></td></tr><tr><td><span id="day-1-90"></span><p>1～90日目</p></td><td colspan="2"><p>アトリビューションの差異はありません。両プラットフォームとも、アプリ内イベントをインストール日時に紐づけます。</p></td></tr><tr><td><span id="day-91-180"></span><p>91～180日目</p></td><td rowspan="2"><p>90日を過ぎると、TikTokではアプリ内イベントがレポートされません。</p></td><td><div><div><div>AppsFlyerは、アプリ内イベントをインストール日時に紐づけます。</div></div></div></td></tr><tr><td><span id="day-180"></span><p>180日目以降</p></td><td><div><div><div> <a href="./user-level-data-retention#パートナーごとのデータ保持期間" target="_blank">TikTokのデータ保持ポリシー</a>により、アプリ内イベントはオーガニックにアトリビューションされます。</div></div></div></td></tr></tbody></table>

<div id="differences-in-installs" />

## インストール数の違い

TikTok for Businessでは、AppsFlyerがブロックしたインストールや、新規インストールとして扱わないインストールも含める場合があります。

<div id="re-engagement-campaigns" />

### リエンゲージメントキャンペーン

リエンゲージメントキャンペーンは、インストール済みのアプリの起動（**リエンゲージメント**）を促します。 AppsFlyerが同じデバイスに過去のインストールを認識した場合、そのコンバージョンを**リアトリビューション**と呼びます。

TikTok for Businessのリエンゲージメントキャンペーンから初めてアプリをインストールしたユーザーは、AppsFlyerでは**新規ユーザー獲得のインストール**として記録されます。また、初回インストールから、設定された **<Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション期間</Anchor>** が経過した後にアプリをインストールしたユーザーも、新規獲得として扱われます。

一方、初回インストール後の**リアトリビューション期間内**に発生したインストールは、リアトリビューションに分類されます。これらのインストールは、AppsFlyerのリターゲティングページで確認できます。ただし、TikTok for Businessでは新規インストールとして扱われる場合があります。

<div id="rejected-installs-when-using-validation-rules-and-protect360" />

### 検証ルールとProtect360によってブロックされたインストール

<Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud">検証ルール</Anchor>と<Anchor target="_blank" href="/marketers/ja/docs/protect360-anti-fraud-guide">Protect360</Anchor>は、特定のインストールをブロックして保護を強化するAppsFlyerの機能です。これらを使用すると、TikTok for Business経由の不適切なインストールはAppsFlyerでブロックされますが、TikTok for Businessは自社のインストールとしてレポートします。

<div id="example" />

> 📄 **例**
>
> GreatAppのUAマネージャーJeffは、北米のスペイン語話者のみを対象とするSPNAキャンペーンを作成します。対象地域を確認するため、カナダと米国のユーザーのみを許可する検証ルールを設定します。
> スペインのTikTok for Businessユーザーが広告をクリックしてアプリをインストールすると、TikTok for Businessはインストールを自社の成果としてレポートします。一方、AppsFlyerは検証ルールを満たさないため、インストールをブロックします。

<div id="reducing-discrepancies" />

## 差異の低減

アトリビューションモデルは異なりますが、差異を低減できる場合があります。

<div id="click-through-and-view-through-attribution" />

### クリックスルーとビュースルーのアトリビューション

AppsFlyerは、クリックスルーとビュースルーの両方に対応しています。差異を低減するには、AppsFlyerのクリックスルーとビュースルーのルックバック期間を、TikTok for Business側の設定と一致させてください。

<div id="example-1" />

> 📄 **例**
>
> アプリ`com.greatapp`のTikTok for Businessのクリックスルールックバック期間を、AppsFlyerでは1日、TikTok for Businessではデフォルトの7日に設定したとします。 TikTokでGreatappの広告をクリックし、2～7日後に初めてアプリを起動したユーザーは、AppsFlyerではオーガニックにアトリビューションされますが、TikTok for Businessは自社の成果としてレポートします。

<div id="in-app-event-attribution" />

### アプリ内イベントのアトリビューション

TikTok for BusinessとAppsFlyerに表示されるインストール後のイベント（アプリ内購入など）にも、差異が生じる場合があります。以下の表に、主な原因と差異を低減する方法を示します。

| 原因 | 説明 | AppsFlyerからのヒント |
| --- | --- | --- |
| <span id="selfattribution"></span>**自己アトリビューション** | TikTokは常にインストールとイベントを自社のキャンペーンにアトリビューションしますが、AppsFlyerはユーザーの獲得元にアトリビューションします。そのようなイベントは、AppsFlyerではTikTokのアシストとして表示されます。 | TikTokにアトリビューションされたコンバージョンのローデータと、TikTokが貢献媒体になっているローデータを組み合わせてください。 |
| <span id="unmapped-events"></span>**マッピングされていないイベント** | AppsFlyerはSDKからイベントを受信していますが、TikTok for Businessにマッピングされていないため、送信されていません。 | ユーザーの質を示すアプリ内イベントを、必ず<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#アプリ内イベントのポストバック">TikTok for Businessにマッピング</Anchor>してください。 |
| <span id="unsent-revenue"></span>**送信されていない収益** | AppsFlyerはSDKのイベントから収益を受信していますが、TikTok for Businessには送信されていません。 | <Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#アプリ内イベントのポストバック">TikTok for Businessのアプリ内イベントをマッピング</Anchor>する際に、収益を含めてください。 |
| <span id="missing-event-values-on-tiktok"></span>**TikTok for Businessにイベント値が表示されない場合** | AppsFlyerは、正しい構造のパラメータと値を、イベントマッピングの一環としてTikTok for Businessに送信します。 | TikTok for Businessにイベント値を漏れなくマッピングするには、SDKのアプリ内イベントを<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-event-structure">AppsFlyerの推奨構造</Anchor>に従って作成してください。 |

<div data-zendesk-anchors="overview=%E6%A6%82%E8%A6%81 h_01HFXTVVZNJQJFAAR1F3HW1D5M=%E6%A6%82%E8%A6%81 differences-in-attribution-models=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84 h_01HFXTVVZN79JX9E5PTXMPB8BS=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%A2%E3%83%87%E3%83%AB%E3%81%AE%E9%81%95%E3%81%84 differences-in-installs=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%95%B0%E3%81%AE%E9%81%95%E3%81%84 h_01HFXTVVZNDQKNW85BBWR0PE2Z=%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%95%B0%E3%81%AE%E9%81%95%E3%81%84 reengagement-campaigns=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3 h_01HFXTVVZNA1R59KCA41H2YSBJ=%E3%83%AA%E3%82%A8%E3%83%B3%E3%82%B2%E3%83%BC%E3%82%B8%E3%83%A1%E3%83%B3%E3%83%88%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3 rejected-installs-when-using-validation-rules-and-protect360=%E6%A4%9C%E8%A8%BC%E3%83%AB%E3%83%BC%E3%83%AB%E3%81%A8protect360%E3%81%AB%E3%82%88%E3%81%A3%E3%81%A6%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%95%E3%82%8C%E3%81%9F%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB h_01HFXTVVZNJVFHE0W5DTP5PDCG=%E6%A4%9C%E8%A8%BC%E3%83%AB%E3%83%BC%E3%83%AB%E3%81%A8protect360%E3%81%AB%E3%82%88%E3%81%A3%E3%81%A6%E3%83%96%E3%83%AD%E3%83%83%E3%82%AF%E3%81%95%E3%82%8C%E3%81%9F%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB 01H890CZSYCTQZCAYAZP9TCBBF=%E4%BE%8B minimizing-discrepancies=%E5%B7%AE%E7%95%B0%E3%81%AE%E4%BD%8E%E6%B8%9B h_01HFXTVVZNW9GZB8QYMR1KTNMN=%E5%B7%AE%E7%95%B0%E3%81%AE%E4%BD%8E%E6%B8%9B clickthrough-and-viewthrough-attribution=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%81%A8%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HFXTVVZNN45WY997DK9K8WA4=%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%B9%E3%83%AB%E3%83%BC%E3%81%A8%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B9%E3%83%AB%E3%83%BC%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HFRQMF6HTT84J4EDFXZMK7CP=%E4%BE%8B-1 inapp-event-attribution=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HFXTVVZNG7TKQVY1229X594G=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3" />
