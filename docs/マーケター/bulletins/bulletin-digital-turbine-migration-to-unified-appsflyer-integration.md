---
title: お知らせ ｜ Digital Turbineの統合AppsFlyer連携への移行
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-09-01T10:27:56Z'
  edited_at: '2026-11-18T14:59:20Z'
  id: 50419778565521
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/50419778565521
---
| **項目** | **詳細** |
| --- | --- |
| **変更内容** | Digital Turbine（DT）は、広告プラットフォームの移行に伴い、広告主を従来のPID `digitalturbine_int`から、新しい統合PID `onedigitalturbine_int`へ移行しています。<br /><br />統合連携では、DTの機械学習機能と、ファーストパーティのデバイスシグナルを利用できます。 |
| **適用日** | 2026年10月1日 |
| **留意事項** | **新しいメディアソース**<ul><li>新しいメディアソースは`onedigitalturbine_int`です。</li></ul>**キャンペーンレポートのディメンション**<ul><li>レポートのディメンションが、キャンペーン / キャンペーンIDから、広告セット / 広告セットIDに変わります。</li><li>コホートとLTVのレポートが影響を受けます。</li></ul>**移行期間中のレポート**<ul><li>移行期間中にレポートを確認する際は、両方のメディアソース（`digitalturbine_int`と`onedigitalturbine_int`）を選択してください。</li><li>従来のPIDを参照するカスタムダッシュボード、BI連携、保存済みレポートを見直してください。新しいPIDは、自動では反映されません。</li></ul> |
| **必要な対応** | <ol><li><Anchor target="_blank" href="https://docs.digitalturbine.com/measurement/mmp-guides/appsflyer">DTとAppsFlyerの連携ガイド</Anchor>に従って新しいアトリビューションリンクを生成し、DTのアカウントマネージャーに送信してください。</li><li>DTが、キャンペーンを新しいリンクに移行します。手動で再作成する必要はありません。</li><li>処理中のコンバージョンも正しくアトリビューションされるよう、ルックバック期間が終了するまで、従来の連携を有効にしておいてください。移行当日に、コストレポートをDTのUnified Reporting APIのみに切り替えてください。 `onedigitalturbine_int`の稼働開始後すぐに切り替え、広告費の二重計上を防ぐため、両方を同時に使用しないでください。</li></ol>**Reporting APIとコストデータ**<ul><li>データの重複を防ぐため、従来のReporting APIからDTのUnified Reporting APIへ移行してください。</li><li>InCostは、アカウントレベルで設定します。</li><li>移行済みのアドネットワークでは、アプリレベルのコストタブが段階的に廃止されます。</li><li>`onedigitalturbine_int`のパートナー設定で、アカウントレベルのAPI認証が必要です。</li><li>コストデータの取得にClient IDやSecretは不要です。 AppsFlyerがDTから直接受信します。変更されるのは設定手順です。これまではアプリごとにコスト連携を有効にしていましたが、今後は複数のアプリに対して、アカウントレベルで1回設定します。</li></ul>**移行期限**<ul><li>**期限は2026年10月1日**です。できるだけ早く、新しいリンクを生成してください。</li><li>移行後、DTが配信状況とコストデータを監視します。</li><li>問題が生じた場合は、AppsFlyerサポート、CSM、またはDTのアカウントマネージャーにお問い合わせください。</li></ul> |