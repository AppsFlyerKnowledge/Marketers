---
title: お知らせ ｜ 集計データの反映時間の変更
metadata:
  keywords:
    - Advertisers
    - Ad Networks
    - Marketers
    - Marketing Analytics
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
    - Ad Networks
  created_at: '2021-07-20T11:47:58Z'
  edited_at: '2026-11-18T14:56:32Z'
  id: 4404329828497
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/4404329828497
---

<Table>
  <tbody>
    <tr>
      <td>
        概要
      </td>
      <td>
        分析レポートとダッシュボードにおける、インストールとアプリ内イベントのデータの反映時間
      </td>
    </tr>
    <tr>
      <td>
        告知日
      </td>
      <td>
        2021年8月24日
      </td>
    </tr>
    <tr>
      <td>
        変更点
      </td>
      <td>
        インストールとアプリ内イベントのデータの反映時間が変わります。変更前後の反映時間を、以下の表に示します。

        <div id="data-freshness-rate-per-event-type" />

        #### イベントタイプ別のデータの反映時間

        | イベントタイプ | 変更前（分） | 変更後<br /><br />（分） |
        | --- | --- | --- |
        | インストール、リアトリビューション、リエンゲージメント | 3〜5 | 15〜30 |
        | アプリ内イベント | 90 | 30〜60 |
      </td>
    </tr>
    <tr>
      <td>
        変更の対象
      </td>
      <td>
        以下のダッシュボードとレポートツールで、データの反映時間が変わります。変更は次の段階に分けて適用されます。

        **第1段階：2021年9月12日以降（変更の可能性あり）**

        * ダッシュボード：
          * オーバービュー
          * オーバービューV2
          * リターゲティング
          * イベント
          * カスタム
        * Pull APIの集計レポート

        **第2段階：2021年10月6日以降（予定）**

        * ダッシュボード：
          * アクティビティ
          * コホート
        * API：Cohort API
      </td>
    </tr>
    <tr>
      <td>
        変更されないもの
      </td>
      <td>
        Master APIとローデータ
      </td>
    </tr>
    <tr>
      <td>
        必要な対応
      </td>
      <td>
        * データの表示・ダウンロード時には、反映時間の変更にご留意ください。
        * オーバービューダッシュボードでSDK実装やアドネットワークパートナーとの連携をテストする場合、インストールイベントの表示までの時間が長くなります。連携テストの検証には、ローデータレポートの使用をご検討ください。
      </td>
    </tr>
  </tbody>
</Table>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support">AppsFlyerのデータの反映時間</Anchor>
> * AppsFlyerの最新情報

<div data-zendesk-anchors="data-freshness-rate-per-event-type=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%BF%E3%82%A4%E3%83%97%E5%88%A5%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%8D%E6%98%A0%E6%99%82%E9%96%93 h_01HDP21Y0H5S3R4GR5411R6D4Y=%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%82%BF%E3%82%A4%E3%83%97%E5%88%A5%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E5%8F%8D%E6%98%A0%E6%99%82%E9%96%93 h_01HDPE9QAQ41ADC9DQGSK80288=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
