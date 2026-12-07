---
title: Data Lockerの広告主向けレポート
metadata:
  keywords:
    - Advertisers
    - Premium Feature
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2021-11-11T09:48:51Z'
  edited_at: '2026-11-10T19:04:59Z'
  id: 4410643856657
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/4410643856657
---
> **概要：** Data Lockerで取得できる集計レポートとローデータレポートについて説明します。

<div id="reports-available-via-data-locker-for-advertisers" />

## 広告主がData Lockerで取得できるレポート

<table><colgroup><col/><col/><col/></colgroup><thead><tr><th>データの種類</th><th>レポートグループ</th><th>Data Lockerの契約が必要か</th></tr></thead><tbody><tr><td>ローデータ</td><td>ユーザージャーニーのローデータ</td><td>必要（2）</td></tr><tr><td>ローデータ</td><td>Protect360</td><td>はい</td></tr><tr><td>ローデータ</td><td>ユーザーベースのアトリビューション（PBA） </td><td>なし </td></tr><tr><td>ローデータ</td><td>Incrementality</td><td>なし </td></tr><tr><td>ローデータ</td><td>SKAN</td><td>不要（1）</td></tr><tr><td>ローデータ</td><td>収益</td><td><p>広告収益の単一バージョンレポートには、Data Lockerの契約が必要です。</p><p>その他のレポートには、ROI360 Advancedパッケージの契約が必要です。</p></td></tr><tr><td>ローデータ</td><td>CTV・PC・コンソールアプリ</td><td>はい</td></tr><tr><td>集計データ</td><td>コホート分析</td><td>不要（1）</td></tr><tr><td>詳細集計</td><td>コホート分析</td><td>不要（3）</td></tr><tr><td>集計データ</td><td>Creative Optimization</td><td><p>不要（1）</p><p>Creative Optimization Premiumプランの契約が必要です。</p></td></tr><tr><td>集計データ</td><td>SSOT</td><td>不要（1）</td></tr><tr><td colspan="3"><p>（1）Data Lockerを契約していない場合は、<a href="./data-locker-for-marketers#storage-options" target="_blank">自社所有のストレージ</a>を用意する必要があります。</p><p>（2）クロスプラットフォームのエンゲージメントを除きます。</p><p>（3）Data Lockerの契約、またはAnalytics API Suiteで利用できます。</p></td></tr></tbody></table>

<div id="data-freshness-explanations" />

<Accordion title="データの更新頻度・反映時間">

Data Lockerのレポートを取得できるタイミングは、レポートの種類によって異なります。レポートに応じて、時間単位、日次、またはバージョン管理方式で配信されます。更新・反映のタイミングとData Lockerのフォルダー階層との関係は、<Anchor target="_blank" href="/marketers/ja/docs/data-locker-for-marketers#folder-structure">フォルダー構造</Anchor>を参照してください。

| データの更新頻度・反映時間 | 説明 | レポートの例 |
| --- | --- | --- |
| 時間単位 | 1日を通して更新され、AppsFlyerがデータを受信した時刻に基づいて、時間別の`h`フォルダーに書き込まれるレポート。 | <Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベントレポート</Anchor> |
| 日次 | 1日を通して継続的に更新されるのではなく、1日1回生成されるレポート。 | <Anchor target="_blank" href="/marketers/ja/docs/measure-uninstalls">アンインストールレポート</Anchor> |
| バージョン管理対応 | より新しい、または完全なデータが利用可能になると、同じ日付のデータが複数回配信されるレポート。最新のバージョンが最も正確です。 | <Anchor target="_blank" href="/marketers/ja/docs/revenue-etl-reports#ad-revenue-versioned">アトリビューションされた広告収益レポート</Anchor> |

</Accordion>

<div id="raw-data-reports" />

## ローデータレポート

<div id="user-journey" />

<Accordion title="ユーザージャーニー">

レポートの種類については、<Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ユーザージャーニーレポート</Anchor>を参照してください。

| カテゴリ | レポートの種類（トピック） | データの更新頻度・反映時間 | オーガニック / 非オーガニック | Data Locker限定 |
| --- | --- | --- | --- | --- |
| ユーザー獲得 | クリック | 1～3時間 | 該当なし | ✓ |
| リターゲティング | クリック | 1～3時間 | 該当なし | ✓ |
| ユーザー獲得 | インプレッション | 1～3時間 | 該当なし | ✓ |
| リターゲティング | インプレッション | 1～3時間 | 該当なし | ✓ |
| ユーザー獲得 | インストール | 1～3時間 | 両方 |  |
| ユーザー獲得 | アプリ内イベント | 1～3時間 | 両方 |  |
| ユーザー獲得 | アトリビューションされた広告収益 | 翌日の日次配信 | 非オーガニック |  |
| ユーザー獲得 | オーガニック広告収益 | 翌日の日次配信 | オーガニック |  |
| リターゲティング | リターゲティング広告収益 | 翌日の日次配信 | 非オーガニック |  |
| リターゲティング | コンバージョン | 1～3時間 | 非オーガニック |  |
| リターゲティング | アプリ内イベント | 1～3時間 | 非オーガニック |  |
| リターゲティング | セッション | 1～3時間 | 両方 | ✓ |
| ユーザー獲得 | セッション | 1～3時間 | 両方 | ✓ |
| ユーザー獲得 | アンインストール | 日次のアンインストールデータ | 非オーガニック |  |
| ユーザー獲得 | オーガニックアンインストール | 日次のアンインストールデータ | オーガニック |  |
| 再インストール | 再インストール | 1～3時間 | 非オーガニック |  |
| 再インストール | オーガニック再インストール | 1～3時間 | オーガニック |  |
| ユーザー獲得 | クロスプラットフォームのエンゲージメント | 時間単位 | 両方 | ✓ |

</Accordion>

<div id="protect360" />

<Accordion title="Protect360">

<Anchor target="_blank" href="/marketers/ja/docs/protect360-raw-data-reports">Protect360レポートの説明</Anchor>を参照してください。

| レポートの種類（トピック） | データの更新頻度・反映時間 |
| --- | --- |
| ブロックされたインストール | 1～3時間 |
| ブロックされたアプリ内イベント | 1～3時間 |
| ブロックされたクリック | 1～3時間 |
| ポストアトリビューションのインストール | 日次<br /><br />各日付のレポートには、前日に報告されたポストアトリビューションのインストールが含まれます。例えば、月曜日に生成されたデータは火曜日のレポートに含まれます。 |

</Accordion>

<div id="peoplebased-attribution" />

<Accordion title="ユーザーベースのアトリビューション">

**データの更新頻度・反映時間**

日次で、前日（UTC）の終了から10～12時間後に取得できます。例えば、月曜日に受信したデータは、その日の終了後に処理され、月曜日のh=23フォルダーで取得できます。火曜日の12:00 UTCまでに取得可能になります。

**留意点**

* アカウント内のすべてのPBAブランドバンドルのデータが、アプリのフィルターにかかわらず常に提供されます。
* アプリ別のデータ分割はできません。

| レポートの種類（トピック） |
| --- |
| <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports#website-visits-and-website-events">Webサイト訪問</Anchor> |
| <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports#website-visits-and-website-events">Webサイトイベント</Anchor> |
| <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports#websiteassisted-installs::7e12586d">Webサイト経由のアシストインストール</Anchor> |
| <Anchor target="_blank" href="/marketers/ja/docs/pba-raw-data-reports#conversion-paths">コンバージョン経路</Anchor> |

</Accordion>

<div id="incrementality" />

<Accordion title="Incrementality">

<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#available-reports">Incrementalityレポート</Anchor>を参照してください。

</Accordion>

<div id="skan" />

<Accordion title="SKAN">

<Anchor target="_blank" href="/marketers/ja/docs/skan-raw-data-reports">SKANローデータレポート</Anchor>について

**データの更新頻度・反映時間**

* AppsFlyerがポストバックを受信した日、またはAPIでデータを受信した日の翌日に取得できます。
* データは、AppsFlyerが受信した日付のh=23フォルダーに格納されます。例：月曜日にポストバックを受信した場合、その日の終了後に処理されます。火曜日の12:00 UTCまでに処理が完了し、月曜日のh=23フォルダーでデータを取得できるようになります。

| レポートの種類（トピック） |
| --- |
| ポストバック |
| ポストバックのコピー（iOSからAppsFlyerに直接送信） |
| インストール |
| 再ダウンロード |
| アプリ内イベント |
| SRNの広告ディメンション |

</Accordion>

<div id="ad-revenue" />

<Accordion title="収益">

<Anchor target="_blank" href="/marketers/ja/docs/revenue-etl-reports">収益ETLのData Lockerレポート</Anchor>を参照してください。

<Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution#ad-revenue-raw-data">広告収益のローデータ</Anchor>を参照してください。

</Accordion>

<div id="ctv" />

<Accordion title="CTV・PC・コンソールのデータ">

<Anchor target="_blank" href="/marketers/ja/docs/ctv-pc-and-console-data-via-data-locker">Data LockerでのCTV・PC・コンソールのデータ取得</Anchor>を参照してください。

</Accordion>

<div id="advanced-raw-data-reports-beta" />

## ［Beta機能］アドバンスローデータレポート

アドバンスレポートは、構造化・検証済みで、**AIでの活用にも適したデータセット**を提供する、新世代のローデータレポートです。**最初のエンゲージメントからコンバージョン、インストール後の行動まで、ユーザージャーニー全体をわずか3種類のレポートで取り込み、分析できます**。  
**型を設定したフィールド**、**分かりやすく整理されたフィールド名**、全データセットで統一されたスキーマにより、内容が明確で正確、かつ使いやすいデータを提供します。統一された構造によりデータセット間の結合が簡単になり、**ETLと後続処理の複雑さを軽減**します。高度な分析を支えるとともに、用途に応じてデータを柔軟に活用できます。詳しくは、「<Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports">Data Lockerのアドバンスレポートについて</Anchor>」を参照してください。

<div id="advanced-reports" />

<Accordion title="エンゲージメントのローデータレポート">

エンゲージメントのローデータレポートは、モバイルとコネクテッドTV（CTV）のユーザー獲得・リターゲティングにおけるクリックとインプレッションのデータを統合します。ユーザーの広告への反応をまとめて確認でき、ファネル上部のパフォーマンスを詳しく分析したり、有意義なエンゲージメントにつながるクリエイティブやチャネルを特定したりできます。また、エンゲージメント単位でのコストとリーチの最適化に対応し、広告接触やトラフィックの質を評価するための基盤となります。詳しくは、「Data Lockerのアドバンスレポートについて」の<Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports#engagements">エンゲージメントのローデータレポート</Anchor>を参照してください。

| カテゴリ | レポートの種類（トピック） | データの更新頻度・反映時間 | Data Locker限定 |
| --- | --- | --- | --- |
| ユーザー獲得とリターゲティング | クリックとインプレッション | 1～3時間 | ✅ |

</Accordion>

<div id="conversion-report" />

<Accordion title="コンバージョンレポート">

コンバージョンレポートでは、モバイルとコネクテッドTV（CTV）のオーガニックと非オーガニックを含む、すべてのアプリインストールを包括的に確認できます。コンバージョンデータを集約することで、マーケターは整理された1つのデータセットで成長状況を包括的に分析できます。マーケティングのパフォーマンスを正確に計測・最適化するために活用してください。詳しくは、「Data Lockerのアドバンスレポートについて」の<Anchor target="_blank" href="/marketers/ja/docs/about-data-locker-advanced-reports#conversions">コンバージョンレポート</Anchor>を参照してください。

| カテゴリ | レポートの種類（トピック） | データの更新頻度・反映時間 | Data Locker限定 |
| --- | --- | --- | --- |
| ユーザー獲得とリターゲティング | コンバージョン | 1～3時間 | ✅ |

<div id="note" />

> 📘 **注意**
>
> * このレポートには、再インストールは含まれません。
> * CTV、PC、コンソールなどの拡張プラットフォームのアプリでは、リターゲティングコンバージョンイベントは含まれません。

</Accordion>

<div id="h_01K9CROSSPLATFORMREPORT" />

<Accordion title="エンドユーザーイベントレポート">

エンドユーザーイベントレポートには、モバイルとCTVのセッション、購入、登録、レベル達成など、詳細なアプリ内イベントデータが記録されます。各イベントにアトリビューションの詳細情報が付加されるため、アトリビューションを漏れなく追跡しながら、ユーザーの行動、リテンション、LTVを詳しく分析できます。詳しくは、「Data Lockerのアドバンスレポートについて」の[エンドユーザーイベントレポート](#enduser-events)を参照してください。

| カテゴリ | レポートの種類（トピック） | データの更新頻度・反映時間 | Data Locker限定 |
| --- | --- | --- | --- |
| ユーザー獲得とリターゲティング | エンドユーザーイベント | 1～3時間 | ✅ |

<div id="note-1" />

> 📘 **注意**
>
> CTV、PC、コンソールなどの拡張プラットフォームのアプリでは、リターゲティングのエンドユーザーイベントは含まれません。

</Accordion>

<div id="aggregated-reports" />

## 集計レポート

<div id="cohort-analytics" />

<Accordion title="コホート分析">

**データの更新頻度・反映時間**

通常、前日分のフォルダーで12:00 UTCまでに取得できます。例えば、火曜日の12:00 UTCまでに処理が完了した場合、月曜日のフォルダーでデータを取得できます。

| レポートの種類（トピック） |
| --- |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-analytics-via-data-locker">コホート：統合</Anchor> |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-analytics-via-data-locker">コホート：ユーザー獲得</Anchor> |
| <Anchor target="_blank" href="/marketers/ja/docs/cohort-analytics-via-data-locker">コホート：リターゲティング</Anchor> |

</Accordion>

<div id="advanced-aggregated-reports" />

<Accordion title="詳細集計レポート">

Data Lockerの詳細集計レポートは、データの鮮度、精度、粒度を最適化した集計データを、データ量の制限なく提供します。<Anchor target="_blank" href="/marketers/ja/docs/advanced-aggregated-reports-in-data-locker">詳細</Anchor>

</Accordion>

<div id="creative-optimization-etl" />

<Accordion title="Creative Optimization ETL">

Creative Optimization ETLレポートは、データアナリストがクリエイティブのパフォーマンスを分析するために必要な情報を提供します。主要業績評価指標（KPI）、ファネル上部・下部のKPI、アトリビューションデータ、クリエイティブアセットのデータなど、アセット単位の包括的なパフォーマンスレポートを提供します。<Anchor target="_blank" href="/marketers/ja/docs/creative-optimization-etl-reporting">詳細</Anchor>

</Accordion>

<div data-zendesk-anchors="reports-available-via-data-locker-for-advertisers=%E5%BA%83%E5%91%8A%E4%B8%BB%E3%81%8Cdata-locker%E3%81%A7%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6P1S49NYX8Q0W55P0B=%E5%BA%83%E5%91%8A%E4%B8%BB%E3%81%8Cdata-locker%E3%81%A7%E5%8F%96%E5%BE%97%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6PQWASTMXM9V72QZER=data-freshness-explanations raw-data-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6P94YW1V79NT3HV5G4=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6PD75S557PDB5PSFFR=user-journey 01H7WFZN6QY2GV69N464EE196M=protect360 01H7WFZN6QW72FDBTMW2ZD7NZQ=peoplebased-attribution 01H7WFZN6QZ1B7BS6E59RVAF30=incrementality 01H7WFZN6Q0P99DCFA7MZQTVSX=skan 01H7WFZN6Q717F9Z1HG38JVBG3=ad-revenue 01H7WFZN6QMJGSAJR00MHYJB6Z=ctv Unified%20raw-data-reports=beta%E6%A9%9F%E8%83%BD%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01JX9T0PGE93JNJ3S4NDP0C2YW=beta%E6%A9%9F%E8%83%BD%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01K85EE8DA4E8D4SVHYV2PE42E=conversion-report h_01K85EE8DAWY52B7RJQ33MJ59B=%E6%B3%A8%E6%84%8F cross-platform-end-user-events-report=h_01K9CROSSPLATFORMREPORT h_01KMD3WY9MQABBWFCTJYVWG66S=%E6%B3%A8%E6%84%8F-1 aggregated-reports=%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6Q90AT8N0VY5PKQ407=%E9%9B%86%E8%A8%88%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 01H7WFZN6QNKXTRM7G6VFANSZ7=cohort-analytics h_01J0K1MEKEEAQBXF1YRZTG8V0X=advanced-aggregated-reports h_01J0TQ88VNSFZJ27T3E2P3MVE6=creative-optimization-etl" />
