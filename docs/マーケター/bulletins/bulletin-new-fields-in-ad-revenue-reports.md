---
title: お知らせ ｜ 広告収益レポートに新しいフィールドを追加
metadata:
  keywords:
    - Marketers
    - ROI360
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-07-22T13:25:32Z'
  edited_at: '2026-11-18T14:58:11Z'
  id: 26907692192273
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/26907692192273
---

<Table>
  <tbody>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        広告収益レポートに新しいフィールドが追加されます。
      </td>
    </tr>
    <tr>
      <td>
        **適用日**
      </td>
      <td>
        2024年9月19日
      </td>
    </tr>
    <tr>
      <td>
        **留意事項**
      </td>
      <td>
        以下の表に、各レポートに追加されるフィールドを示します。各フィールドの定義と詳細は、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-field-dictionary">ローデータのフィールド辞書</Anchor>を参照してください。

        | レポート | APIフィールド名 |
        | --- | --- |
        | <Anchor target="_blank" href="/marketers/ja/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">従来の広告収益［単一バージョン］</Anchor> | * {"engagement_type"}<br />* {"custom_data"}<br />* {"customer_user_id"}<br />* {"ad_revenue_ad_type"} |
        | <Anchor target="_blank" href="/marketers/ja/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">広告収益［バージョン管理］</Anchor> | * {"engagement_type"}<br />* {"custom_data"}<br />* {"customer_user_id"}<br />* {"ad_revenue_ad_type"} |
        | <Anchor target="_blank" href="/marketers/ja/docs/revenue-etl-reports#impression-level-report">広告収益［SDKインプレッションレベル］</Anchor> | * {"engagement_type"}<br />* {"custom_data"}<br />* {"customer_user_id"}<br />* {"ad_revenue_ad_type"}<br />* {"ad_revenue_custom_parameters"}<br />* {"app_version"}<br />* {"sdk_version"} |
      </td>
    </tr>
    <tr>
      <td>
        **必要な対応**
      </td>
      <td>
        * <Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#set-up-data-locker">AppsFlyerのData Locker設定</Anchor>で、レポートに追加する新しいフィールドを選択します。  
          **ヒント** Data Lockerのデフォルト設定でcustomer\_user\_idなどのフィールドを既に受信している場合、広告収益レポートにこれらの値を反映するには、別の新しいフィールドを追加し、設定を保存する必要があります。保存後に、追加した設定を元に戻すこともできます。
        * 新しいフィールドを取り込み、使用できるよう、BIシステムを設定してください。
      </td>
    </tr>
  </tbody>
</Table>
