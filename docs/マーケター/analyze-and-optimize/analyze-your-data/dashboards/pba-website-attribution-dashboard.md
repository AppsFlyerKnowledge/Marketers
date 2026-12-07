---
title: PBA ｜ Webサイトアトリビューションダッシュボード
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2018-12-09T07:49:24Z'
  edited_at: '2026-11-26T18:36:41Z'
  id: 360000654377
  locale: ja
  section: Dashboards
  section_id: 6550925337873
  url: https://support.appsflyer.com/hc/ja/articles/360000654377
---
> **概要：** Webサイトへの有効な流入につながるマーケティング施策の効果を計測できます。訪問やコンバージョンイベントにつながったメディアソース、メディアタイプ、メディアチャネルを確認でき、広告単位の指標も利用できます。

<Image align="center" alt="Website_Attribution.jpg" src="https://files.readme.io/59cda285cb1f2b88c6992f3d303ee87e33176f82f0cf7afedb4711ee363e3a73-360015253418.jpg" />

<div id="pba-website-attribution" />

## PBAのWebサイトアトリビューション

広告主は、Webサイトアトリビューションダッシュボードで、訪問やコンバージョンにつながったメディアソースを把握できます。

* 推移グラフでは、全体の傾向と、メディアソース別・メディアチャネル別の貢献度を確認できます。
* 広告や広告セットの単位まで詳細を確認でき、コンバージョンイベントごとの成果指標も表示できます。

**このダッシュボードは、次のような疑問の解決に役立ちます。**

| ![icon2.png](https://files.readme.io/77fda01229f4b1b50755bc94f35cc021928ba7af1e3b5b45e61606ab18e8fd7a-360013383917.png) | **成果**<br /><br />Webサイトの訪問数、コンバージョン数、収益への貢献が最も大きいメディアソースやキャンペーンはどれか？ |
| --- | --- |
| ![Icon1.png](https://files.readme.io/b20da70a56d881dd2fe31b18df8919db43b47e3e2338b89da7ef5ef6467590d6-360013383937.png) | **有効性**<br /><br />コンバージョン率やARPUなどのKPIが最も優れている獲得チャネルはどれか？ |
| ![s4.png](https://files.readme.io/9a426232668022a9b4d006e685d2384d61efe4814c377aa9295e9b7887f14fef-360013383957.png) | **比較分析**<br /><br />有料キャンペーンの成果は、自社チャネルやアーンドメディアからの流入と比べてどうか？ Webサイトのユーザーは、どのデバイスタイプやプラットフォームでコンバージョンしているか？ |

<div id="dashboard-reference" />

## ダッシュボードの各項目

**以下のいずれかの方法で、PBAダッシュボードを開きます。**

* AppsFlyerのサイドメニューで、**分析** > 「**People-Based Attribution**」を選択します。
* AppsFlyerの上部メニューで、**マイアプリ** > 「**ブランドバンドルを表示**」を選択します。 **PBAダッシュボードをクリックします。** 「**Webサイトアトリビューション**」タブを開きます。

<Table>
  <thead>
    <tr>
      <th>
        項目
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        日付選択とフィルター
      </td>
      <td>
        ![WebsiteAttributionFilterPaner_us-en.jpg](https://files.readme.io/1d4cb6145bd0a297d9d358b904968cdffadc4235499ba661048983de8dbc348c-360013057737.jpg)

        * アトリビューションの日付範囲と、<Anchor target="_blank" href="/marketers/ja/docs/using-pba-dashboards">フィルターおよびグループ化のオプション</Anchor>を選択します。
        * **フィルター**：メディアソース、メディアタイプ、メディアチャネル、地域、コンバージョンイベント
        * **グループ化：** メディアソース / キャンペーン、メディアタイプ、メディアチャネル、デバイスタイプ、プラットフォーム。
      </td>
    </tr>
    <tr>
      <td>
        グラフ
      </td>
      <td>
        **Webサイトのアクティビティ推移**

        ![WebsiteAttribution_us-en__1_.jpg](https://files.readme.io/cfa214a82b39db1fdbed128029dd28fdf4b623f2c0c7d7f51e067d5e182431ca-360013057717.jpg)

        * 指定期間中の訪問とコンバージョンにつながった流入元を表示します。
        * 表示単位：メディアチャネル、メディアソース
      </td>
    </tr>
    <tr>
      <td>
        テーブル
      </td>
      <td>
        **アトリビューションテーブル**

        ![WebsiteAttributionTable_us-en.jpg](https://files.readme.io/46f03ee216dc23f3f184663aeef7d6b64ae6fb9a64e7a161ff0482e4d2eab204-360013057757.jpg)

        * Webサイト全体の指標に加え、コンバージョンイベント別の内訳も確認できます。
        * メディアソースから広告の単位まで掘り下げて、Webサイトへの流入を促しているメディアソースや広告を特定できます。
        * 流入とコンバージョンの獲得に関する広告の成果を比較できます。

        | 全体の指標 | 説明 |
        | --- | --- |
        | <span id="visits"></span>訪問数 | Webサイトを訪問したユーザーのセッション数 |
        | <span id="unique-visitors"></span>ユニーク訪問者数 | Webサイトを訪問したユニークユーザーの数。 PBAでは、PBA独自のユーザーグラフを使用してユニークユーザーを判定します。グラフの整合性を維持するには、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#identifying-users-using-customer-user-id-cuid">CUID</Anchor>の実装が必要です。同じユーザーが異なるブラウザでWebサイトを訪問しても、1人としてカウントされます。 |
        | <span id="conversions"></span>コンバージョン数 | コンバージョンイベントが実行された回数 |
        | <span id="conversion-rate"></span>コンバージョン率 | 計算式：コンバージョン数 / 訪問数 × 100 |
        | <span id="acpu"></span>ACPU | ユニーク訪問者あたりの平均コンバージョン数。計算式：コンバージョン数 / ユニーク訪問者数 |
        | <span id="revenue"></span>収益 | すべてのイベントから発生した収益の合計 |
        | <span id="arpu"></span>ARPU | ユーザーあたりの平均収益。計算式：収益 / ユニークユーザー数 |

        | コンバージョンイベントの指標 | 説明 |
        | --- | --- |
        | <span id="event-count"></span>イベント数 | イベントが実行された回数 |
        | <span id="unique-users"></span>ユニークユーザー数 | コンバージョンイベントを実行したユニークユーザーの数 |
        | <span id="revenue::58195989"></span>収益 | このコンバージョンイベントに関連する収益 |
        | <span id="arpe"></span>ARPE | コンバージョンイベントあたりの平均収益。計算式：収益 / イベント数 |
      </td>
    </tr>
    <tr>
      <td>
        CSV出力
      </td>
      <td>
        「**CSV出力**」をクリックして、テーブルを出力します。
      </td>
    </tr>
  </tbody>
</Table>

<div data-zendesk-anchors="pba-website-attribution=pba%E3%81%AEweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HJR6ZPF5VWPX9020G0W7NX4X=pba%E3%81%AEweb%E3%82%B5%E3%82%A4%E3%83%88%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 dashboard-reference=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E5%90%84%E9%A0%85%E7%9B%AE h_01HJR6ZPF58VWA51QWY4BGZN8E=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%AE%E5%90%84%E9%A0%85%E7%9B%AE" />
