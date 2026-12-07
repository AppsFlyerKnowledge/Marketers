---
title: お知らせ ｜ マイダッシュボードのコホート・アクティビティ指標の更新
metadata:
  keywords:
    - Partners
    - Marketers
    - Marketing Analytics
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maya-kahane
    - Marketers
    - Marketing Analytics
  created_at: '2026-04-19T14:38:57Z'
  edited_at: '2026-11-18T14:56:57Z'
  id: 45887523041425
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/45887523041425
---
| 項目 | 詳細 |
| --- | --- |
| **変更内容** | **2026年7月**より、**マイダッシュボード**のコホート・アクティビティ指標を、**AIで活用できるデータ**に対応した新しいデータ基盤へ移行します。この変更は、**2026年7月〜8月**にかけて、お客様ごとに段階的に適用されます。<br /><br />段階的な適用に伴い、一部の指標値、過去データの取得可能期間、セグメント化のオプションが変わる場合があります。<br /><br />今回の更新では、アクティビティデータのビュータイプと指標を追加し、コホートデータのユニークユーザー数の精度を向上します。コホートとアクティビティの両方で、過去データの取得可能期間とセグメント化のオプションも拡充します。 |
| **適用日** | 2026年7月〜8月に段階的に適用。 |
| **対象者** | **マイダッシュボード**でコホートまたはアクティビティ指標を使用する、すべての広告主、代理店、パートナー。 |
| **必要な対応** | 対応は不要です。変更は自動的に適用されます。 |
| **留意事項** | **<span id="h_activity-retargeting-and-ua-view-types"></span>アクティビティでリターゲティング・UAのビュータイプが利用可能に**<br /><br />アクティビティデータを、リターゲティングやUAなどのビュータイプで絞り込み、分析できるようになりました。<ul><li>リターゲティングデータは2025年2月以降のデータを取得できます。</li><li>UAデータは2026年2月以降のデータを取得できます。</li><li>リターゲティングとUAのビューには、当日のデータは含まれません。データの反映は1日遅れとなります。</li></ul>**<span id="h_net-revenue-metrics"></span>コホートとアクティビティで純収益指標が利用可能に**<br /><br />**ROI360のストア収益**、またはアプリ内イベントの`af_net_revenue`イベントパラメータで純収益を計測しているお客様は、以下の指標を確認できるようになります。<ul><li>純収益</li><li>純ROAS</li><li>純ROI</li><li>純ARPU</li><li>純利益</li></ul>これらの指標は、純収益データを送信しているお客様にのみ表示されます。<br /><br />**<span id="h_ctv-app-support"></span>コホートとアクティビティがCTVアプリに対応**<br /><br />CTVアプリでも、コホートとアクティビティ指標を利用できるようになりました。<br /><br />**<span id="h_new-dimensions"></span>コホートとアクティビティに新しいディメンションを追加**<br /><br />コホートとアクティビティの両方で、以下のディメンションによるセグメント化が可能になりました。<ul><li>プラットフォーム</li><li>サブ1</li><li>エンゲージメントの遷移先</li></ul>**<span id="h_extended-historical-data"></span>コホートの過去データの取得可能期間を拡大**<br /><br />コホートの大半の指標では、**2024年5月6日**以降のデータを取得できるようになります。従来より約6か月分長くなります。<br /><br />ユニークユーザー数の日次データは対象外で、**2025年6月3日**以降のデータを取得できます。<br /><br />**<span id="h_unique-users-updated-calculation-method"></span>コホートの日次内訳におけるユニークユーザー数の計算方法を更新**<br /><br />1日目、7日目など、コホートの日次内訳で、以下の指標の計算方法が更新されます。<ul><li>アプリ内イベントのユニークユーザー数</li><li>リテンション</li><li>リテンション率</li><li>ARPU</li></ul>**<span id="h_what-changed-and-why"></span>変更内容とその理由**<br /><br />ユーザーをデバイスレベルで識別するようになります。複数回リエンゲージメントしたユーザーは、リエンゲージメントごとではなく、1人としてカウントされます。<br /><br />これにより、リエンゲージメントキャンペーンを実施するアプリでの過大計上が修正されます。<br /><br />アプリでリエンゲージメントキャンペーンを実施している場合、日次のユニークユーザー数が減少する可能性があります。これは計上方法の修正によるもので、実際のユーザー数やパフォーマンスの低下ではありません。<br /><br />新しい方法では確率的なカウント手法を使用するため、ごく小さな近似誤差が生じます。通常は1〜2%以内です。これは想定どおりの動作であり、データのエラーではありません。<br /><br />**<span id="h_unique-users-data-availability"></span>データの取得可能期間**<ul><li>日次の粒度のデータは、**2025年6月3日**以降を取得できます。</li><li>それより前の、日次のユニークユーザー数はマイダッシュボードでは取得できません。</li><li>週次・月次の粒度は影響を受けません。過去のすべてのデータを引き続き取得できます。</li></ul>**<span id="h_activity-unique-users-and-active-users-historical-availability"></span>アクティビティのユニークユーザー数・アクティブユーザー数の過去データ**<br /><br />**2025年6月3日**より前のアクティビティのユニークユーザー数とアクティブユーザー数は、日付別の内訳のみ取得できます。<br /><br />日付範囲全体の合計は、**2025年6月3日**以降のデータで取得できます。<br /><br />ユニークユーザー数やアクティブユーザー数から算出するすべての指標が対象です。これは恒久的な制限です。<br /><br />**<span id="h_uninstalls-temporarily-unavailable"></span>コホートのアンインストール数が一時的に利用不可に**<br /><br />アンインストール数の指標は、一時的に利用できません。<br /><br />**LTVは影響を受けません。**<br /><br />**<span id="h_ad-revenue-unified-in-utc"></span>すべてのダッシュボードで広告収益をUTCに統一**<br /><br />連携の種類やアプリレベルのタイムゾーン設定にかかわらず、すべてのダッシュボードで広告収益指標がUTCで表示されるようになります。過去のデータは影響を受けません。<ul><li>この変更は、連携タイプが`impression-level (SDK)`の広告収益に適用されます。その他の連携タイプのデータは、既にUTCで報告されていました。</li><li>広告収益の大半のソースやパートナーがUTCで報告しているため、複数の提供元から取得したデータの基準を揃える目的でこの変更を行いました。</li><li>アプリ設定でUTC以外のタイムゾーンを使用している場合、変更日（7月20日）には広告収益の数値が増加することがあります。これはデータの重複や追加ではなく、削除されるデータもありません。 UTCに揃えるため、同じデータが別の日に移動したものです。</li></ul>**<span id="h_about-the-transition"></span>移行について**<br /><br />この移行では、コホートとアクティビティのデータを、より新しく拡張性の高い基盤へ移します。データの信頼性とパフォーマンスを向上し、AIによる分析を可能にするとともに、AppsFlyerのアトリビューション集計データに関する今後の製品改善に対応することを目指しています。<br /><br />以前のデータを参照する場合は、引き続きコホート＆リテンションダッシュボードを利用できます。 **2025年6月3日**より前のコホートのユニークユーザー数や、指標の再構築中にアンインストール数を確認する場合に使用してください。 |

<div data-zendesk-anchors="activity-retargeting-and-ua-view-types=h_activity-retargeting-and-ua-view-types net-revenue-metrics=h_net-revenue-metrics ctv-app-support=h_ctv-app-support new-dimensions=h_new-dimensions extended-historical-data=h_extended-historical-data unique-users-updated-calculation-method=h_unique-users-updated-calculation-method what-changed-and-why=h_what-changed-and-why unique-users-data-availability=h_unique-users-data-availability activity-unique-users-and-active-users-historical-availability=h_activity-unique-users-and-active-users-historical-availability uninstalls-temporarily-unavailable=h_uninstalls-temporarily-unavailable ad-revenue-unified-in-utc=h_ad-revenue-unified-in-utc about-the-transition=h_about-the-transition" />
