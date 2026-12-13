---
title: お知らせ ｜ エンゲージメントタイプ
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2023-11-15T10:50:04Z'
  edited_at: '2026-11-18T14:57:14Z'
  id: 20161875390865
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/20161875390865
---

<Table>
  <tbody>
    <tr>
      <td>
        項目
      </td>
      <td>
        説明
      </td>
    </tr>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        ローデータレポートに新しいフィールドが追加されました。

        * engagement\_type
        * contributor1\_engagement\_type
        * contributor2\_engagement\_type
        * contributor3\_engagement\_type

        これらのパラメータは、preload、click\_to\_download、click\_to\_app、engaged\_click、engaged\_view、view、listeningの値を返します。報告されていない場合は空になります。

        | エンゲージメントタイプ | 説明 |
        | --- | --- |
        | preload | OEMが工場でアプリをプリロードするか、デバイスの初回起動時にプロバイダーがプリロードします。または、デバイスの初回起動時に、ウィザードでユーザーにアプリのダウンロードを促します。 |
        | click\_to\_download | ユーザーが広告にエンゲージすると、アプリストアへのリダイレクトを経ずに、アプリがデバイスに自動でダウンロード・インストールされます。 |
        | click\_to\_app | 広告のクリック、QRコードのスキャン、ディープリンクなど、アプリ、またはアプリをダウンロードするための該当アプリストアにユーザーを誘導するクリック。 |
        | engaged\_click | アプリストアやアプリの起動には誘導せず、同じ画面やコンテンツ内でユーザーが広告にエンゲージするクリック。 |
        | engaged\_view | エンゲージビューは、十分なエンゲージメントを伴う広告視聴が行われた場合を指します。たとえば、スキップ可能な動画広告を10秒以上視聴した場合や、動画を最後まで視聴した場合です。 |
        | view | 広告ビューは、広告が描画され、インプレッションが発生した場合を指します。バナー広告、インタースティシャル広告、エンゲージビューに該当しない動画視聴などが該当します。 |
        | listening | ポッドキャスト広告などの音声広告を、ユーザーが聴取した場合を指します。 |
      </td>
    </tr>
    <tr>
      <td>
        **適用日**
      </td>
      <td>
        2024年1月17日
      </td>
    </tr>
    <tr>
      <td>
        **影響を受ける対象**
      </td>
      <td>
        * ローデータレポートへのアクセス権があり、これらのフィールドを報告するアドネットワークと連携している広告主と代理店。
          * preloadと、ディープリンクのclick\_to\_appは、アドネットワークからの報告の有無にかかわらず、AppsFlyerが値を設定します。
        * 対象のローデータレポートは、Data Locker、Pull API、データ出力ページ、Push APIです。
          * これらのフィールドはデフォルトでは選択されません（Push APIで「すべて選択」を使用する場合を除く）。使用するには、各ローデータ製品で手動で選択してください。
      </td>
    </tr>
  </tbody>
</Table>
