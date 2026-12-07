---
title: Data Lockerのアドバンスレポートについて
metadata:
  keywords:
    - Marketers
    - Data Locker
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Data Locker
  created_at: '2026-04-04T10:49:27Z'
  edited_at: '2026-11-10T19:04:53Z'
  id: 45424430660497
  locale: ja
  section: Data Locker
  section_id: 6550945728657
  url: https://support.appsflyer.com/hc/ja/articles/45424430660497
---
> **At a glance:** アドバンスレポートは、モバイル、Web、コネクテッドTV（CTV）のイベント単位のデータを1つのレポートに統合します。各フィールドにはデータ型が設定され、名称も統一されているため、データの準備にかかる時間を減らし、活用により多くの時間を充てられます。

<Embed title="Data Lockerのアドバンスレポートについて" typeOfEmbed="youtube" url="https://www.youtube.com/embed/0Myz1hxZJH0" providerUrl="https://www.youtube.com" />

<div id="about-advanced-reports" />

## アドバンスレポートについて

以下では、アドバンスレポートがデータプロダクトごとにデータを統合する仕組み、追加の準備なしですぐに使える理由、各レポートの出力内容を細かく設定する方法について説明します。

<div id="consolidated-data-by-data-product" />

### データプロダクトごとのデータ統合

アドバンスレポートは、イベント単位のローデータをデータプロダクトごとに整理します。

* 各レポートが1つのデータプロダクト全体をカバーするため、分かれたファイルをつなぎ合わせる必要がありません。
* モバイル、Web、CTVのデータが、共通のスキーマを持つ1つのファイルに格納されます。

<div id="data-that-is-ready-to-use" />

### すぐに活用できるデータ

従来のレポートでは、すべてのフィールドが文字列で返され、名称も統一されていなかったため、分析前に型変換やフィールド名の変更、スキーマの調整が必要でした。アドバンスレポートでは、こうした基本的な準備が済んだ状態でデータが提供されます。

* **データ型の設定：** 単なる文字列ではなく、整数、真偽値、タイムスタンプ、列挙型としてフィールドを提供します。
* **スキーマの統一：** すべてのデータプロダクトで、一貫した検証済みの構造を使用します。
* **分かりやすいフィールド名：** すべてのレポートで名称が統一され、内容も分かりやすいため、BI（ビジネスインテリジェンス）ツール、アナリストの業務、AIを活用したアプリケーションで、そのまま扱いやすくなっています。

<div id="precise-control-over-what-you-receive" />

### 取得するデータの細かな設定

アドバンスレポートでは、取得後に加工することなく、各レポートを用途に合わせて設定できます。

* **スキーマのカスタマイズ：** 後続処理の要件に合わせて、フィールドを追加・削除できます。
* **レポート単位のフィルター：** 特定のプラットフォーム、コンバージョンの種類、国、イベントにデータを絞り込めます。
* **用意されたテンプレート：** 一般的な用途に適したフィールドとフィルターの設定から、すぐに利用を開始できます。

<div id="advanced-reports-vs-legacy-reports" />

## アドバンスレポートと従来のレポートの比較

以下の表に、アドバンスレポートと従来のレポートの主な違いを示します。

|  | 従来のレポート | アドバンスレポート |
| --- | --- | --- |
| **データ構造** | 複数のレポートに分散 | 統合され、1つのレポートでデータプロダクト全体をカバー |
| **フィールドの型** | すべてのフィールドを文字列で提供 | 整数、真偽値、タイムスタンプ、列挙型を設定 |
| **フィールド名** | レポート間で名称が不統一で、分かりやすさにも課題がある | すべてのレポートで名称が統一され、**内容が分かりやすい** |
| **スキーマ** | レポートによって構造が異なり、不統一 | すべてのデータプロダクトで統一された検証済みのスキーマ |
| **対応プラットフォーム** | プラットフォームごとにレポートが分かれ、スキーマも異なる | モバイル、Web、CTVを共通のスキーマで1つのレポートに統合 |
| **フィルター** | 基本的なフィルター選択 | 複数の項目で複数選択ができるレポート単位のフィルターと、一般的な用途向けのテンプレート |
| **AI・BIでの利用** | 型変換、スキーマの調整、フィールドの正規化・名称変更が必要 | 型が設定・検証され、名称も統一されている。**分かりやすい**フィールド名により、人にもAIアプリケーションにも解釈しやすい |

<div id="available-reports" />

## 利用可能なレポート

各レポートは、コンバージョン、エンゲージメント、ユーザーイベントなど、マーケティングデータの特定領域を整理・構造化したデータセットである「データプロダクト」に対応します。現在、以下のレポートを利用できます。

<Accordion title="エンゲージメント">

エンゲージメントレポートは、モバイルのユーザー獲得とリターゲティングにおけるクリックとインプレッションのデータを統合します。ユーザーの広告への反応をまとめて確認でき、ファネル上部のパフォーマンスの詳細分析、クリエイティブやチャネルの評価、エンゲージメント単位でのコストやリーチの最適化に活用できます。

* **プラットフォーム：** モバイル
* **データの反映時間：** 1～3時間
* **レポートのフィールド：** [レポートのサンプルをダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vQcBDMTizVe22HrquKhPhPyprLa8k9_GptkfMNOl7-ai2dtiBp_D8gXTcgdUHlZpndAZjUqEzY-eqeR/pub?output=csv)

</Accordion>

<Accordion title="コンバージョン">

コンバージョンレポートでは、モバイル、Web、CTVのオーガニックと非オーガニックを含む、すべてのアプリインストールを包括的に確認できます。コンバージョンデータを集約することで、整理された1つのデータセットで成長状況を包括的に分析し、マーケティングのパフォーマンスを正確に計測・最適化できます。

* **プラットフォーム：** モバイル、Web、CTV
* **データの反映時間：** 1～3時間
* **レポートのフィールド：** [レポートのサンプルをダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vQmF8gMIBuWzS3aw7M8TSzuxS3MYNC0m1RZzPAND-1jP3MjDcRUZmvggoaZRDAKb5uI1R77sufCLQeU/pub?output=csv)

</Accordion>

<Accordion title="エンドユーザーイベント">

エンドユーザーイベントレポートには、モバイル、Web、CTVのセッション、購入、登録、レベル達成など、詳細なアプリ内イベントデータが記録されます。各イベントにアトリビューションの詳細情報が付加されるため、アトリビューションを追跡しながら、ユーザーの行動、リテンション、LTVを分析できます。

* **プラットフォーム：** モバイル、Web、CTV
* **データの反映時間：** 1～3時間
* **レポートのフィールド：** [レポートのサンプルをダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vRm4xYgov7i-xClroQR0eS5vtQvtOavmo-V9zWiGmZMOIyBmIl0swmfj34tYgVinIC7uZp0dyPXD8wI/pub?output=csv)

</Accordion>

<Accordion title="クロスプラットフォーム・エンドユーザーイベント">

クロスプラットフォーム・エンドユーザーイベントレポートは、エンドユーザーイベントレポートを拡張し、プラットフォームをまたぐ用途に対応したものです。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/end-user-events-cross-platform-report-in-data-locker">クロスプラットフォーム・エンドユーザーイベントレポート</Anchor>を参照してください。

* **プラットフォーム：** モバイル、Web、CTV

</Accordion>

<Accordion title="クロスプラットフォーム・コンバージョン">

アシストを含むクロスプラットフォーム・コンバージョンレポートでは、各クロスプラットフォームコンバージョンに至るユーザージャーニー全体を確認できます。最後のタッチポイントに加え、貢献した一連のエンゲージメントが含まれます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/conversions-cross-paltform-report">クロスプラットフォーム・コンバージョンレポート</Anchor>を参照してください。

* **データの反映時間：** 4時間
* **レポートのフィールド：** [レポートのサンプルをダウンロード](https://docs.google.com/spreadsheets/d/e/2PACX-1vRTFg6HXtHNYwegAjMysjybPbRk4IO8uflwvbGvR_xb11BcCrCWQ7i3xZD_Y2iiYSsx_MjTPN0E_Bmk/pub?gid=670907846&single=true&output=csv)

</Accordion>

<div id="report-templates" />

## レポートのテンプレート

テンプレートは、一般的な用途向けに設定が用意されたレポートのプリセットです。各テンプレートは特定のデータプロダクトに対応し、一般的な用途に最も関連するフィールドとフィルターがあらかじめ設定されています。テンプレートを選択すると、適切なフィールドとフィルターが自動で読み込まれます。保存前に、入力済みのレポート名を変更できます。

保存したテンプレートベースのレポートは、元のテンプレートから完全に独立します。テンプレートが変更されても、そこから作成・保存済みのレポートには影響しません。

以下のテンプレートが用意されています。

| テンプレート名 | レポート | 説明 |
| --- | --- | --- |
| **Web Conversions** | コンバージョン | 初回訪問、再訪問、ユーザー獲得イベントなど、Webのアトリビューションの基点となるデータ。その後のすべてのユーザーイベントは、これらのコンバージョンのキャンペーン情報を引き継ぎます。 |
| **Web Events** | エンドユーザーイベント | Web上のすべてのイベントとセッション。訪問単位・イベント単位の分析に使用する主なレポートです。 |

<div id="report-level-filters" />

## レポート単位のフィルター

レポート単位のフィルターで、特定のプラットフォーム、コンバージョンの種類、国などにデータを絞り込めます。

利用できるフィルターは、データプロダクトによって異なります。以下の表に、各レポートで対応しているフィルターを示します。今後、フィルターは順次追加される予定です。

| レポート | 利用可能なフィルター |
| --- | --- |
| **コンバージョン** | Conversion type、Country、Platform group、Platform、Media source、App |
| **エンゲージメント** | Campaign type、Engagement type、Country、Media source、App |
| **エンドユーザーイベント** | Event name、Platform group、Conversion type、Country、Is primary attribution、Media source、App |
| **クロスプラットフォーム・エンドユーザーイベント** | Event name、Platform group、Conversion type、Country、Is primary attribution、Media source、App |

<div data-zendesk-anchors="about-advanced-reports=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KNC1RP0RM102X8A8XQK7GKAZ=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 consolidated-data-by-data-product=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%81%94%E3%81%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E7%B5%B1%E5%90%88 h_01KNC1RP0RK5CGNQ9ZT7PB3EA5=%E3%83%87%E3%83%BC%E3%82%BF%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%81%94%E3%81%A8%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E7%B5%B1%E5%90%88 data-thats-ready-to-use=%E3%81%99%E3%81%90%E3%81%AB%E6%B4%BB%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01KNC1RP0RZC1Z2EAZGW701789=%E3%81%99%E3%81%90%E3%81%AB%E6%B4%BB%E7%94%A8%E3%81%A7%E3%81%8D%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF precise-control-over-what-you-receive=%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%B4%B0%E3%81%8B%E3%81%AA%E8%A8%AD%E5%AE%9A h_01KNC1RP0RQYQJXYQTQ2GBR26F=%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%B4%B0%E3%81%8B%E3%81%AA%E8%A8%AD%E5%AE%9A advanced-reports-vs-legacy-reports=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A8%E5%BE%93%E6%9D%A5%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%AF%94%E8%BC%83 h_01KNC1RP0RNJV2FY8EH6T609FP=%E3%82%A2%E3%83%89%E3%83%90%E3%83%B3%E3%82%B9%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A8%E5%BE%93%E6%9D%A5%E3%81%AE%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E6%AF%94%E8%BC%83 report-types=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 h_01KNC1RP0RVMSSTVM8ZADT72RB=%E5%88%A9%E7%94%A8%E5%8F%AF%E8%83%BD%E3%81%AA%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88 report-templates=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88 h_01KNC1RP0R4Y6YFCNWGWZK4ETF=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%AE%E3%83%86%E3%83%B3%E3%83%97%E3%83%AC%E3%83%BC%E3%83%88 report-level-filters=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%8D%98%E4%BD%8D%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC h_01KNC1RP0RRC4498475BQXWT03=%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E5%8D%98%E4%BD%8D%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC" />
