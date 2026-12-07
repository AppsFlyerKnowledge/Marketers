---
title: アプリ設定
metadata:
  keywords:
    - App Settings
    - Advertisers
    - Agencies
    - Developers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Platform essentials
    - Agencies
    - pm-guy-riesenberg
  created_at: '2016-08-16T07:50:37Z'
  edited_at: '2026-11-26T18:59:02Z'
  id: 211719806
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/211719806
---
> **At a glance:** すべてのメディアソースを対象に、アプリのアトリビューションと分析に影響する設定について説明します。

## アプリ設定

**アクセス権限：**

* 管理者、または適切な権限を持つユーザーは、アプリ設定を**変更**できます。
* 特定のアプリにアクセスできるすべてのアカウントユーザーは、そのアプリの設定を**閲覧**できます。

**アプリ設定を変更・閲覧するには：**

1. AppsFlyerのサイドメニューから、**［設定］**＞**［アプリ設定］を選択します。**
2. アプリ設定ページで設定を確認し、必要に応じて変更します。
3. <strong>［設定を保存］</strong>をクリックします。

> 📘 **注意**
>
> これらの設定の多くは、アプリごとに変更する代わりに、複数のアプリで一括変更することもできます。変更した設定の横にある<strong>［他のアプリにも適用］</strong>ボタンを確認してください。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。

<div id="data-locker" />

<div id="master-api" />

<div id="pull-api" />

<div id="push-api" />

<div id="export-data-page" />

<div id="dashboards" />

<div id="reporting-tools-impacted-by-app-currency" />

<div id="localization-currency" />

<div id="localization-time-zone" />

<div id="ipad-ios-13" />

<div id="mobile-and-web" />

<div id="mobile" />

<div id="app-store-country" />

<div id="minimum-time-between-sessions" />

<div id="analytics-define-loyal-user-trigger" />

<div id="aggregated-advanced-privacy-ios-apps" />

<div id="sdk-authentication-dev-key" />

<div id="attribution-settings" />

<div id="general-app-settings" />

### アプリの一般設定

<Table>
  <thead>
    <tr>
      <th>
        設定
      </th>
      <th>
        説明
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        SDK認証：Dev key
      </td>
      <td>
        * Dev keyは、アプリまたはS2S経由でAppsFlyerに送信されるイベントの認証に使用されます。
        * キーはアカウントごとに一意で、そのアカウント内のすべてのアプリで使用されます。
        * アプリへのアクセス権を持つアカウントユーザーは、アプリ設定ページでキーを確認できます。
        * ［任意］特定のケースでは、アプリごとに個別のキーを割り当てることも可能です。担当のCSMにご相談ください。
      </td>
    </tr>
    <tr>
      <td>
        Aggregated Advanced Privacy（iOSアプリ）
      </td>
      <td>
        オンにすると、広告主はユーザーレベルのアトリビューションデータを利用できなくなります。パートナーと共有されるポストバックとイベントデータは、集計・匿名化されます（<Anchor target="_blank" href="/marketers/ja/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy</Anchor>フレームワークの詳細）。

        オフにすると、ユーザーレベルのアトリビューションデータがすべてのパートナーに集計データとして提供され、パートナーごとに個別に設定できます。

        この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。
      </td>
    </tr>
    <tr>
      <td>
        分析：ロイヤルユーザーの判定条件
      </td>
      <td>
        * ユーザーをロイヤルユーザーと判定するための条件です。アプリ追加時のデフォルト設定は、アプリ起動3回です。
        * アプリ内イベントのアトリビューションが行われた後は、そのアプリ内イベントを判定条件として使用できます。
          * ［デフォルト］アプリ起動3回。
          * ロイヤルユーザーの設定は、ユーザーの質を判断する指標となります。不正対策には、<Anchor target="_blank" href="/marketers/ja/docs/protect360-anti-fraud-guide#faq">Protect360</Anchor>の利用をご検討ください。
          * この設定の変更は過去のデータにも適用され、過去のロイヤルユーザーのデータが再計算されます。
        * この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。
      </td>
    </tr>
    <tr>
      <td>
        セッション間の最小間隔
      </td>
      <td>
        この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。
      </td>
    </tr>
    <tr>
      <td>
        アプリストアの国
      </td>
      <td>
        アプリが公開されているアプリストアの国を設定します。この設定は、以下のようにアプリに影響します。

        * **アプリのステータスを保留中から公開済みに変更する際**：
          * <Anchor target="_blank" href="/marketers/ja/docs/why-is-my-app-still-pending">アプリが公開されると</Anchor>、AppsFlyerは設定された国のストアを確認し、アイコンなどのアプリ情報を取得します。
          * 設定された国のストアでアプリが見つからない場合、AppsFlyerはアプリのステータスを保留中から公開済みに変更できません。
        * リダイレクトの動作への影響は、以下の表のとおり、状況によって異なります。

        | ユーザーの利用環境 | リダイレクトの動作 |
        | --- | --- |
        | モバイル | 通常、ユーザーは他のモバイルアプリ内でアトリビューションリンクをクリックします。クリックすると、OSがリダイレクト先のアプリストアの国を決定します。<br /><br />* **Android**は、ユーザーのIPアドレスや位置情報に基づいてリダイレクトします。<br />* **iOS**は、端末で使用中のiTunesアカウントに紐づくアプリストアにリダイレクトします。 |
        | モバイルとWeb | Webユーザーが**Webサイト**（モバイル・デスクトップ）でアトリビューションリンクをクリックすると、最初に「アプリストアの国」で設定されたストアにリダイレクトされます。<br /><br />インストールを試みると、上の行のモバイルの場合と同様に、OSが該当する国のストアへリダイレクトします。 |
        | iPad（iOS 13） | iOS 13以降、<Anchor target="_blank" href="https://www.apple.com/ipados/features/">iPadではデスクトップ版のWebサイトが表示されます</Anchor>。このため、モバイルとWebのどちらで利用しているかは関係ありません。アトリビューションリンクをクリックするとデスクトップ版サイトが開き、その後はWebユーザーと同じリダイレクトルールが適用されます。 |
      </td>
    </tr>
    <tr>
      <td>
        ローカライズ：タイムゾーン
      </td>
      <td>
        アプリのデフォルト設定はUTCです。<Anchor target="_blank" href="/marketers/ja/docs/changing-app-time-zone-settings">アプリのタイムゾーンについて。</Anchor>

        この設定の複数アプリでの一括変更は、今後対応予定です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。
      </td>
    </tr>
    <tr>
      <td>
        ローカライズ：通貨
      </td>
      <td>
        * 以下の指標に使用する、アプリ固有の通貨を設定します。
          * 広告費
          * アプリ内イベント収益
          * 広告収益
        * アプリのデフォルト設定はUSDです。
          * 収益や広告費が記録されていないアプリでは、通貨を変更できます。
          * 新しいアプリでは、アプリの追加時に通貨を設定します。
        * この設定の複数アプリでの一括変更は、今後対応予定です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。

        #### アプリの通貨設定が影響するレポートツール

        | レポートツール | 利用可能な通貨 |
        | --- | --- |
        | ダッシュボード | アプリ固有の通貨 |
        | データのエクスポートページ | アプリ固有の通貨 |
        | Push API | アプリ固有の通貨とUSDを同時に利用可能 |
        | Pull API | 集計データ：アプリ固有の通貨<br /><br />ローデータ：USDまたはアプリ固有の通貨を選択可能 |
        | Master API | USDまたはアプリ固有の通貨を選択可能 |
        | Data Locker | USDのみ |
      </td>
    </tr>
  </tbody>
</Table>

### アトリビューション設定

<div id="uninstall-measurement" />

<div id="organic-search-seo-mobile-app-attribution" />

<div id="minimum-time-between-reengagement-conversions" />

<div id="reengagement-attribution" />

<div id="viewthrough-attribution-via-probabilistic-modeling" />

<div id="reattribution-window" />

<div id="note-1" />

> 📘 **注意**
>
> この表の設定は、モバイルアプリ（iOSとAndroid）に適用されます。 Webアプリでは、一部の設定を利用できない場合や、動作が異なる場合があります。

| 設定 | 説明 |
| --- | --- |
| リアトリビューション期間 | <Anchor target="_blank" href="/marketers/ja/docs/set-up-re-attribution-window">リアトリビューション期間</Anchor>は、初回インストール日から始まり、再インストールを新規インストールとしてアトリビューションしない期間です。<ul><li>［デフォルト］3か月</li><li>設定範囲：1～24か月</li></ul>この設定の複数アプリでの一括変更は、今後対応予定です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |
| 確率論的モデリングによるビュースルーアトリビューションの有効化 | <ul><li>無効になっている場合は、ビュースルーの確率論的モデリングを有効にします。</li><li>ビュースルーの確率論的モデリングを有効にした後、アドネットワークの連携タブでもビュースルーアトリビューションを有効にする必要があります。</li><li>この設定の複数アプリでの一括変更は、今後対応予定です。あらかじめフィンガープリンティングが有効になっている必要があります。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。</li></ul> |
| リエンゲージメント計測 | 関連情報：<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティングガイド</Anchor><br /><br />**リエンゲージメント計測をオンにするには：**<ul><li>AppsFlyerのサイドメニューから<strong>［設定］</strong>＞<strong>［アプリ設定］</strong>を選択し、<strong>［リエンゲージメント計測］</strong>をオンにします。</li></ul>アプリの設定に加え、<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#retargeting-settings">パートナーごとの設定</Anchor>も必要です。<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#exclusion-windows">**リエンゲージメントコンバージョン間の最小間隔**</Anchor>は、既存のリエンゲージメント期間が設定した長さよりも早く終了することを防ぐための設定です。<br /><br />この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。一括適用する場合は、変更が反映される前に確認のステップが表示されます。アプリを個別に変更する場合、このステップは表示されません。 |
| リエンゲージメントコンバージョン間の最小間隔 | 既存のリエンゲージメント期間が、設定した長さよりも早く終了することを防ぎます。関連情報：<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide#exclusion-windows">リターゲティングアトリビューションガイド</Anchor>。<br /><br />この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |
| SEO（自然検索）とAEOによるモバイルアプリのリエンゲージメント計測 | 関連情報：<Anchor target="_blank" href="/marketers/ja/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">自然検索のアトリビューション</Anchor><br /><br />**SEO／AEOアトリビューションをオンにするには：**<ul><li>AppsFlyerのサイドメニューから<strong>［設定］</strong>＞<strong>［アプリ設定］</strong>を選択し、<strong>［SEO（自然検索）とAEOによるモバイルアプリのリエンゲージメント計測］</strong>をオンにします。</li></ul>この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |
| アンインストール計測 | <Anchor target="_blank" href="/marketers/ja/docs/measure-uninstalls">アンインストール計測</Anchor>は、アンインストール計測がオンの間に発生したインストールが対象です。<br /><br />この設定を利用できるのは、iOSアプリとAndroidアプリのみです。<br /><br />**アンインストール計測を有効にするには：**<ol><li>OSごとに次の設定を行います。<ul><li>**iOS**：iOSのアンインストール計測機能を実装するアプリでは、ここでP12証明書をアップロードする必要があります。</li><li>**Android**：Androidのアンインストール計測を行うには、ここでFirebase/GCMサーバーキーを設定する必要があります。</li></ul></li><li><strong>［アンインストール計測］</strong>をオンにします。</li><li><strong>［設定を保存］</strong>をクリックします。</li></ol>**アンインストール計測を停止するには：**<ol><li><strong>［アンインストール計測］</strong>をオフにします。</li><li><strong>［設定を保存］</strong>をクリックします。</li></ol>この設定の複数アプリでの一括変更は、今後対応予定です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |

<div id="outofstore-app-url" />

<div id="change-app-name" />

<div id="ios-103-redirect-fallback" />

<div id="reinstall-detection-using-ondevice-storage-ios-only" />

<div id="mask-ip-address-in-raw-data-reports" />

<div id="advanced-settings" />

### 詳細設定

| 設定 | 説明 |
| --- | --- |
| IPアドレスのマスキング | オンにすると、現在選択しているアプリのローデータレポートとパートナーへのポストバックで、エンドユーザーの端末の<Anchor target="_blank" href="/marketers/ja/docs/apply-ip-masking-to-user-data">IPアドレスがマスキングされます</Anchor>。<br /><br />この設定は、複数のアプリで一括変更することもできます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |
| 端末内ストレージを使用した再インストール検出（iOSのみ） | 広告IDに依存せずに再インストールを検出します。端末内の安全なローカルストレージ（iOSではKeychain）に、アプリの最終インストール日を保存して検出します。再インストールか新規インストールかを判別することで、ノンオーガニックインストール（NOI）から再インストールの重複分を除き、アトリビューション分析の精度を高められます。注意：この目的で端末内のローカルストレージに保存されるのは、アプリの最終インストール日のみです。他の端末識別子（IDFA、IDFVなど）は保存されません。<br /><br />この設定の複数アプリでの一括変更は、今後対応予定です。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>を参照してください。 |
| iOS 10.3のリダイレクトフォールバック | ［非推奨］iOS 10.3以降が対象。 iOSユーザーの遷移フローを簡素化したため、このパラメータは使用されなくなりました。 <Anchor target="_blank" href="/marketers/ja/docs/uri-scheme-fallback-for-ios">iOSでのリダイレクト</Anchor>。<br /><br />このオプションを利用できるのはiOSアプリのみです。 |
| アプリ名の変更 | <ul><li>ダッシュボードやデータレポート全体で表示されるアプリの名前です。地域別に配信している場合など、同じアプリに異なるバージョンがあるときに便利です。</li><li>この変更は、アプリの表示名に反映されます。各種AppsFlyer APIでアプリの識別に使用されるアプリIDは、**変更されません**。</li><li>名前は50文字以内です。</li></ul> |
| ストア外アプリのURL | <ul><li>このアプリに紐づくアトリビューションリンクのデフォルトのリダイレクト先として使用する、アプリのダウンロードURLを設定します。</li><li>ストア外アプリとして指定したAndroidアプリでは、このフィールドは必須です。</li><li>設定すると、約1時間以内にデフォルトのリダイレクト先として適用されます。</li></ul> |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティングアトリビューションガイド</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">自然検索のアトリビューション</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/apply-settings-to-multiple-apps-at-once">複数のアプリへの設定の一括適用</Anchor>