---
title: アプリのタイムゾーン設定の変更
metadata:
  keywords:
    - Time Zone
    - Existing Apps
    - Advertisers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2017-01-12T15:33:00Z'
  edited_at: '2026-11-26T18:59:07Z'
  id: 115000306786
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/115000306786
---
> **概要：** アプリ固有のタイムゾーンを設定・変更し、ご自身や広告パートナーのタイムゾーンに合わせてアプリのデータを表示する方法を説明します。タイムゾーンの変更が、AppsFlyer上のデータレポートに与える影響を説明します。

<div id="why-change-the-time-zone" />

## タイムゾーンを変更する理由

新しいアプリのデフォルトのタイムゾーンはUTC（UTC＋0）です。アプリのタイムゾーンを変更すると、管理画面上のデータの表示に影響します。

* **想定ケース：** ご自身がUTC以外のタイムゾーンで業務を行っている場合。アプリのデータを、ご自身のタイムゾーンや、Meta広告・Googleなどの他のパートナーで選択したタイムゾーンに合わせたいとします。
* **目的：** AppsFlyerと他のアドネットワークとのデータ比較を容易にすること。
* **解決策：** AppsFlyerのタイムゾーンを、ご利用の他のサービスのタイムゾーンに合わせます。夏時間にはデフォルトで正確に対応しています（設定の変更はできません）。

**代理店とアドネットワーク**：

* 代理店：アプリ所有者が設定したタイムゾーンでデータを閲覧します。代理店はタイムゾーンを設定できません。
* アドネットワーク：広告主が設定したタイムゾーンにかかわらず、常にUTCでデータを閲覧します。

<div id="changing-the-time-zone" />

## タイムゾーンの変更

タイムゾーンを変更できるのは管理者です。変更できるのは48時間に1回です。前回の変更から48時間が経過するまでは、タイムゾーンの変更設定を利用できません。

**アプリのタイムゾーンを変更するには：**

1. AppsFlyerのサイドメニューから、**［設定］**＞<strong>［アプリ設定］</strong>を選択します。
2. <strong>［ローカライズ＞タイムゾーン］</strong>で、<strong>［UTC］</strong>を選択します。
3. <strong>［設定を保存］</strong>をクリックし、48時間待ちます。
4. **［設定］**＞<strong>［アプリ設定］</strong>に移動します。
5. **［ローカライズ］**＞<strong>［タイムゾーン］</strong>で、都市／国に対応するタイムゾーンを選択します。
6. <strong>［設定を保存］</strong>をクリックします。  
   変更は翌日の00:00 UTCに有効になります。

<div id="example" />

> 📄 **例**
>
> * 10月24日の22:00にタイムゾーンを変更したとします（上記の手順1～6を完了した状態）。
> * 変更は10月25日の00:00 UTCに有効になります。

タイムゾーン変更後：

* データの表示に使用されるタイムゾーンは、以下の表のとおり、レポートの対象期間と形式によって異なります。
* 変更当日と翌日の集計レポートには、一部のデータに通常と異なる値が表示されます。
  * 変更当日と翌日は、広告費データが重複します。

<div id="aggregate-data" />

#### 集計データ

<table><thead><tr><th rowspan="2">レポート形式 </th><th colspan="3">レポートの対象期間</th></tr><tr><th>開始日と終了日がどちらも変更<span>前</span> </th><th>開始日と終了日がどちらも変更<span>後</span> </th><th>変更前に始まり、変更後に終わる期間</th></tr></thead><tbody><tr><td>マイダッシュボード</td><td><p>非対応。ダッシュボードのタイムゾーンを変更した場合、この期間のデータはUTCでのみ利用できます。</p></td><td>現在のタイムゾーン</td><td>変更後の日付のデータのみ表示されます。</td></tr><tr><td>Overview dashboard</td><td>変更前のタイムゾーン</td><td>現在のタイムゾーン</td><td><p>期間によって異なります：</p><ul><li>変更前：UTC</li><li>変更後：現在のタイムゾーン</li></ul></td></tr><tr><td>イベントダッシュボードとカスタムダッシュボード</td><td>UTC</td><td>現在のタイムゾーン</td><td><p>期間によって異なります：</p><ul><li>変更前：UTC</li><li>変更後：現在のタイムゾーン</li></ul></td></tr><tr><td>アクティビティダッシュボード</td><td>変更前のタイムゾーン</td><td>現在のタイムゾーン</td><td>UTC</td></tr><tr><td>コホート、リテンション、ピボット</td><td>UTC</td><td>現在のタイムゾーン（1）</td><td>UTC</td></tr><tr><td>Master API</td><td colspan="3"><ul><li>デフォルト：UTC</li><li>任意：<a href="./pull-api-aggregate-data" target="_blank">データの取得時にタイムゾーンを選択</a> </li></ul></td></tr><tr><td colspan="4">注意：<br/>（1）指定したレポート期間について、すべてのアプリで同じアプリ固有のタイムゾーンを使用している必要があります。異なるタイムゾーンが使用されている場合は、UTCに戻ります。</td></tr></tbody></table>

<div id="raw-data-reports" />

#### ローデータレポート

<table><thead><tr><th rowspan="2">レポート形式 </th><th colspan="3">レポートの対象期間</th></tr><tr><th>開始日と終了日がどちらも変更<span>前</span> </th><th>開始日と終了日がどちらも変更<span>後</span> </th><th>変更前に始まり、変更後に終わる期間</th></tr></thead><tbody><tr><td>エクスポートページのローデータ</td><td>現在のタイムゾーン</td><td>現在のタイムゾーン</td><td>現在のタイムゾーン</td></tr><tr><td>Push API</td><td colspan="3">UTCとアプリ固有のタイムゾーンのフィールドが別々にあります。アプリ固有のタイムゾーンの値は、イベント発生時に選択されていたタイムゾーンで計算されます。</td></tr><tr><td>Pull API</td><td colspan="3"><ul><li>デフォルト：UTC</li><li>任意：<a href="./pull-api-aggregate-data" target="_blank">データの取得時にタイムゾーンを選択</a> </li></ul></td></tr><tr><td>Data Locker</td><td colspan="3">影響なし（日付フィールドはUTC）</td></tr></tbody></table>

<div data-zendesk-anchors="why-change-the-time-zone=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 h_01HJR69P6Z44SZA5A684H82PNV=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%82%92%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B%E7%90%86%E7%94%B1 changing-the-time-zone=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HJR69P6ZWJQ47FQY2HATAAE3=%E3%82%BF%E3%82%A4%E3%83%A0%E3%82%BE%E3%83%BC%E3%83%B3%E3%81%AE%E5%A4%89%E6%9B%B4 h_01HJR69P6Z6B0Q6E6996WXVZ0N=%E4%BE%8B aggregate-data=%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF h_01HJR69P6ZY8JJBCBSDZKN75N6=%E9%9B%86%E8%A8%88%E3%83%87%E3%83%BC%E3%82%BF raw-data-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01HJR69P6ZDXXK8ZTKK3E774VJ=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88" />
