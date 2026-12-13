---
title: お知らせ ｜ Pinterestの新しいポストバックエンドポイントへの移行
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2025-07-23T07:26:53Z'
  edited_at: '2026-11-18T14:57:51Z'
  id: 37418019002641
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/37418019002641
---

<Table>
  <thead>
    <tr>
      <th>
        項目
      </th>
      <th>
        詳細
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        Pinterestは、コンバージョンAPI（CAPI）の基盤を使用する新しいエンドポイントに移行しました。 Pinterestへのアプリイベントの送信を継続するには、アップグレードが必要です。従来のエンドポイントは、2025年9月30日に廃止する予定です。
      </td>
    </tr>
    <tr>
      <td>
        **適用日**
      </td>
      <td>
        2025年7月23日
      </td>
    </tr>
    <tr>
      <td>
        **留意事項**
      </td>
      <td>
        この記事では、CAPIへの移行期間中の対応について説明します。 Pinterest連携の全般的な情報は、<Anchor target="_blank" href="/marketers/ja/docs/pinterest-create-a-mobile-app-integration#アプリ内イベントの設定">KB記事</Anchor>を参照してください。

        新しいAPIのアプリ内イベント設定に更新することで、Pinterestの計測を中断せずに継続できます。また、以下の改善も含まれます。

        * **イベントタイプの追加**：リード、検索、カテゴリ閲覧、ページ訪問など、目標に合った追加のイベントを計測できます。
          * **注意：** 新しいPinterest V5エンドポイントでは、イベント名が異なります。管理画面の設定を更新しない場合、イベントレポートに「unknown」と表示されます。以下の新しいイベント名をご確認ください。
        * **データ品質の向上：** マッチングとアトリビューションの精度が向上します。

        新しい連携には、**広告アカウントID**と**アクセストークン**の両方が必要です。ポストバック機能を継続するには、パートナーは2025年9月30日までに新しいエンドポイントへ移行する必要があります。   

        **AppsFlyer連携用のPinterest広告アカウントIDの確認方法**  
        現在AppsFlyerからPinterestへのコンバージョン報告に使用している広告アカウントIDは、Pinterestの<strong>ビジネスマネージャー（Business Manager）</strong>または<strong>コンバージョン（Conversions）</strong>レポートで確認できます。

        1. Pinterestのビジネスアカウントにログインします。ハブの項目を表示するには、ビジネスプロフィールを使用する必要があります。
        2. ブラウザーに https://www.pinterest.com/business/hub/ を入力または貼り付け、Enterキーを押します。
        3. ハブ左側の濃いグレーのナビゲーション列を確認します。折りたたまれている場合は、左上の小さな「≡」（ハンバーガー）アイコンをクリックして展開します。
        4. 「ビジネスを管理（Manage business）」セクションが表示されるまで、少し下にスクロールします。
        5. そのすぐ下にある「コンバージョン（Conversions）」をクリックします。コンバージョンダッシュボードが開き、AppsFlyerからPinterestに送信されたコンバージョンを確認できます。
        6. URLに広告アカウントIDが含まれます。
        7. AppsFlyerから複製されたコンバージョンを複数のPinterest広告アカウントIDで受信している場合は、Pinterestのビジネスマネージャーのコンバージョンで、既存のすべての広告アカウントIDを確認してください。 AppsFlyerのコンバージョンに使用する、元の親広告アカウントIDを必ず選択してください。

        **AppsFlyer連携用のPinterestアクセストークンの確認方法**  
        Pinterestヘルプセンターの<Anchor target="_blank" href="https://help.pinterest.com/en/business/article/getting-started-with-the-conversions-api">こちら</Anchor>の手順に従ってください。 Pinterestのコンバージョンで、**Conversions API** > **Set-up API**をクリックし、アカウントの新しいアクセストークンを生成します。  

        **重要な注意：** AppsFlyer以外でPinterestのコンバージョンAPIを既に設定している場合は、AppsFlyerのコンバージョンにも同じアクセストークンを使用してください。
      </td>
    </tr>
    <tr>
      <td>
        **必要な対応**
      </td>
      <td>
        AppsFlyerの管理画面でアプリ内イベントのポストバックを設定・移行するには、以下の手順に従ってください。

        1. **アプリ内イベント設定と管理画面のパラメータ**  
           AppsFlyerのイベントとPinterestのイベントのマッピングでは、現在、以下の管理画面のパラメータを使用できます。

           * **広告アカウントID**（管理画面に表示）
           * **アクセストークン**（管理画面に表示）
           * **タグID**（管理画面には表示されませんが、新しいV5への移行を支援するため、バックエンドでは対応しています。 V5エンドポイントへの移行に完全に対応した後、タグIDはバックエンドからも削除されます。）

           **注意：**  
           新しいポストバック設定では、**広告アカウントID**と**アクセストークン**の両方が必要です。未取得の場合は、Pinterestから取得してください。**いずれかの値がない場合、ポストバックは失敗します**。 Pinterestの**有効な連携**ページで、両方のパラメータが正しく入力されていることを確認してください。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/pinterest-create-a-mobile-app-integration#アプリ内イベントの設定">KB記事</Anchor>を参照してください。  
           スムーズな移行のため、ご協力をお願いいたします。ご対応ありがとうございます。
        2. **アプリ内イベントのマッピングとポストバックの設定**
           1. <span class="af-ol-a"></span>**パートナー側のイベント名**で、現在のPinterestのイベント名を、新しいPinterestコンバージョンAPIのイベント名に置き換えてマッピングしてください。たとえば、現在パートナー側のイベントに`pin_add_to_cart`を使用している場合は、`add_to_cart`に置き換えます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/pinterest-create-a-mobile-app-integration#inapp-event-postbacks">KB記事</Anchor>を参照してください。

        | イベント名（従来） | イベント名（新しいコンバージョンAPI） |
        | --- | --- |
        | pin\_add\_to\_cart | add\_to\_cart |
        | pin\_purchase | checkout |
        | pin\_search | search |
        | pin\_registration | signup |
        | pin\_sign\_up | signup |
        | pin\_category\_view | view\_category |
        | add\_cart | add\_to\_cart |
        | start\_checkout | checkout |
        | content\_view | view\_category |

              **注意：** 従来のイベント名をコンバージョンAPIの正しいイベント名に更新しない場合、Pinterestで正しいイベント名の代わりに「Other」と表示されます。
           2. Pinterestが広告最適化用に最大限のコンバージョンを受信できるよう、**アプリ内イベントのポストバック期間**を**ライフタイム**に設定します。
           3. Pinterestが広告最適化用に最大限のコンバージョンを受信できるよう、**対象ユーザーの流入元**で**オーガニックを含むすべてのメディアソース**を選択します。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/pinterest-create-a-mobile-app-integration#inapp-event-postbacks">KB記事</Anchor>を参照してください。
        3. **問題が発生した場合のロールバック手順**  
           移行に伴う問題を検出できるよう、PinterestでAppsFlyerのアプリコンバージョンを監視することをお勧めします。 PinterestにAppsFlyerのコンバージョンデータが表示されるまで最大30分ほど待ち、移行が正常に完了したことを確認するため、数日間は定期的に監視してください。  

           連携設定で`account_id`と`access_token`の一方または両方を指定しないことで、従来のエンドポイントに戻せます。 

           **動作ルール：**

           * `account_id`と`access_token`の両方がない場合 → ポストバックは従来のエンドポイントに送信されます。
           * `account_id`のみ指定されている場合（`access_token`が空） → ポストバックは従来のエンドポイントに送信されます。
           * `access_token`のみ指定されている場合（`account_id`が空） → ポストバックは従来のエンドポイントに送信されます。
           * `account_id`と`access_token`の両方が指定されている場合 → ポストバックは新しいエンドポイントに送信されます。

           問題が発生した場合は、support@appsflyer.com宛てにメールでAppsFlyerサポートへお問い合わせください。 Pinterestに関する問題は、api-support@pinterest.comまたはPinterestの担当者にお問い合わせください。
      </td>
    </tr>
  </tbody>
</Table>
