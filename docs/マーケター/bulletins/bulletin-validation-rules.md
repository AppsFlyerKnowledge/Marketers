---
title: お知らせ ｜ 検証ルール
metadata:
  keywords:
    - Advertisers
    - Protect360
    - Validation Rules
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2020-11-22T09:00:27Z'
  edited_at: '2026-11-18T14:59:13Z'
  id: 360015724037
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/360015724037
---

<Table>
  <tbody>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        検証ルールのページが新しいレイアウトになり、機能も拡充されます。

        ![](https://files.readme.io/ed1bfe9c2d4a806bd1c00449f6245a965d2be4257a39076f1b33abd24ec8836a-360014789398.jpg)
      </td>
    </tr>
    <tr>
      <td>
        **対象**
      </td>
      <td>
        * 検証ルールのページ
        * ローデータレポート
        * ブロックのポストバック
      </td>
    </tr>
    <tr>
      <td>
        **必要な対応**
      </td>
      <td>
        * **対象者：** 広告主
        * **対応内容：**
          * 新しいレイアウトと機能をご確認ください。
          * **既存のルールは自動で移行されるため、対応は不要です。**
          * Protect360プレミアムプランをご利用の広告主は、ターゲティング検証ルールのレポートに代わり、Protect360のインストール、アプリ内イベント、インストールポストバックの不正レポートをご利用ください。
      </td>
    </tr>
    <tr>
      <td>
        **適用日**
      </td>
      <td>
        2020年12月7日
      </td>
    </tr>
    <tr>
      <td>
        **主な変更点**
      </td>
      <td>
        適用日以降、新しいレイアウトと機能を利用できます。 

        変更内容：

        * **ルール一覧**：ルールページに、アカウント内のすべてのルールが表示されます。
        * **ルール作成**：
          * 複数のルールを組み合わせられます。
          * ルールは、単一または複数のアプリに適用できます。
          * オーガニック、非オーガニック、代理店、SRNなど、すべてのトラフィックソースにルールを適用できます。
          * キャンペーンのターゲティングルールとProtect360ルールを、同じ画面で作成できます。Protect360をご利用のお客様は、追加のオプションも使用できます。
          * Protect360をご利用のお客様は、アプリ内イベントをブロックするルールも作成できます。
          * 新しいルール条件を利用できます。
          * インストールまたはアトリビューションをブロックする、新しいオプションが追加されます。
          * インストールやアプリ内イベントを、複数のルールでブロックできます。
        * **ローデータレポート**：  

        <table><thead><tr><th rowspan="2">ターゲティング検証ルールのレポート </th><th colspan="2">変更後のデータ取得先</th></tr><tr><th>Protect360プレミアムプランあり</th><th>Protect360プレミアムプランなし</th></tr></thead><tbody><tr><td>無効なインストール</td><td><p><span>Protect360のインストールのローデータレポート</span></p></td><td><p><span>Protect360のインストールのローデータレポート</span></p></td></tr><tr><td>無効なアプリ内イベント</td><td><p><span>Protect360のアプリ内イベントのローデータレポート</span></p></td><td>-</td></tr><tr><td>無効なインストールポストバック</td><td><span>Protect360のブロックされたインストールポストバックレポート</span></td><td><span>Protect360のブロックされたインストールポストバックレポート</span></td></tr></tbody></table>

          * ローデータレポートのblocked\_reason\_valueには、ルールIDではなく、ルールを作成・編集したユーザーが入力したルール名が含まれます。
        * **ポストバック**のblocked\_reason\_valueには、ルールIDではなく、ルールを作成・編集したユーザーが入力したルール名が含まれます。
      </td>
    </tr>
    <tr>
      <td>
        **留意事項**
      </td>
      <td>
        * アドネットワークと代理店がローデータレポートにアクセスするには、<Anchor target="_blank" href="/marketers/ja/docs/set-up-an-integrated-partner#permissions-tab">権限</Anchor>が必要です。
        * Protect360をご利用でないお客様のアドネットワークと代理店は、Protect360のダッシュボードにアクセスして検証ルールのデータを確認することはできません。
        * **CTIT**条件を持つルールは、移行時に**CTIT** AND **is\_preinstalled=no** AND **is\_deeplink=no**に変更されます。
      </td>
    </tr>
  </tbody>
</Table>

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/implement-validation-rules-to-prevent-fraud">アプリ所有者向け検証ルール</Anchor>
> * AppsFlyerの最新情報

<div data-zendesk-anchors="h_01HDPFM863RB69KWQ8NV0SQ5NK=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
