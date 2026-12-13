---
title: QRコード経由のアプリへの誘導
metadata:
  keywords:
    - OneLink
    - Advertisers
    - owned media
    - Marketers
    - Smart Banners and Scripts
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Smart Banners and Scripts
  created_at: '2020-11-04T09:49:23Z'
  edited_at: '2026-11-26T15:00:38Z'
  id: 360015119718
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/360015119718
---
> **概要：** OneLinkで生成したQRコードを使用して、PC、テレビ、CTV、オフラインのユーザーをモバイルアプリへ誘導します。

<Image align="center" alt="6005_QR_code_4.jpg" src="https://files.readme.io/6db45d7e82bc33ba8af8c6e7d096011d71b06766da9df348dccfa1b3e4aa380d-12368835107601.jpg" />

<div id="converting-mobile-non-mobile-and-offline-traffic-into-mobile-app-users" />

## モバイルやその他のデバイス、オフラインからアプリへ誘導する方法

OneLinkで生成したQRコードを、PC、テレビ、CTV向けの広告や、店頭ディスプレイ、パンフレット、パッケージなどのオフライン広告に掲載すると、次のようなメリットがあります。

* ユーザーはモバイルデバイスでコードをスキャンするだけで、すばやく簡単にアプリをダウンロードしてインストールできます。
* アプリストアを開いてアプリを検索する手間が省けるため、QRコード経由のアプリインストール率が大幅に高まります。
* SMSを使わず、送信先の電話番号などの個人情報をユーザーに提供してもらう必要もないため、プライバシーを保護できます。
* インストールのアトリビューションと広告効果の計測を簡単に行えます。

QRコードは、次のいずれかの方法で作成できます。

* [AppsFlyer管理画面で手動作成](/docs/qr-to-app-conversion#qrコードの手動設定)
* <Anchor target="_blank" href="/marketers/ja/docs/set-up-smart-script-to-convert-web-visitors#qr-codes">OneLink Smart Scriptを使用して動的に生成</Anchor>（PCのWebサイトからアプリへ誘導するための方法）

<div id="qr-to-app-conversion" />

<Accordion title="QRコード経由のアプリへの誘導">

<div id="manual-qr-code-setup" />

#### QRコードの手動設定

**前提条件：**

* 1つ以上のアプリが登録されたAppsFlyerアカウント。
* アトリビューションを行う場合は、各モバイルアプリに<Anchor target="_blank" href="/marketers/ja/docs/integrate-the-appsflyer-sdk">AppsFlyer SDKが実装済み</Anchor>であること。
  * SDKが未実装でも、指定した遷移先へ誘導するリンクは作成できます。ただし、ディープリンクやディファードディープリンク、ダッシュボードでのインストール計測は利用できません。

* <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>が設定済みであること。

**QRコード経由でアプリに誘導するための設定手順**：

1. 次の**いずれか1つ**を実行します。
   * <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#onelinkリンクの作成">QRコード画像を1つ作成する</Anchor>
     1. ［推奨］新しいリンクを作成し、独自のメディアソースを設定します。たとえば、**desktop\_web**とします。既存のリンクから生成したQRコードも使用できます。ただし、レポートでデータを区別できるように、他のリンクと同じメディアソースを使用しないことを推奨します。 QRコード専用のメディアソースを設定し、別のリンクを使用してください。
     2. ［**リンクを生成**］をクリックすると、QRコードが表示されます。
     3. QRコードをクリックし、元の解像度の画像をSVGまたはPNG形式でダウンロードします。
   * <Anchor target="_blank" href="/marketers/ja/docs/perform-onelink-bulk-actions-via-csv#downloading-a-collection-of-qr-codes">QRコード画像をまとめて作成する</Anchor>
     1. ［**リンクの一括管理**］ページで、リンクコレクションを作成します。
     2. コレクション内のリンクに対応するQRコード画像をダウンロードします。
2. 他の画像やコンテンツと同じように、QRコードを広告に追加します。
   * [効果的に活用するためのポイント](/docs/qr-to-app-conversion#best-practices)を参照してください。
   * 開発者のサポートが必要になる場合があります。

</Accordion>

<div id="customize-qr-code" />

<Accordion title="QRコードのカスタマイズ">

<Image align="center" alt="OnelinkQRFinal__1_.gif" src="https://files.readme.io/6eb996db8c8bcdb8ac46380151fc54c8ef5b686999aaaef3d1a951d627eadc70-11902870808081.gif" />

OneLinkで生成したQRコードには、次のカスタマイズが可能です。

* QRコードへの自社ロゴの追加
* QRコードの色の変更

**注意**：

* QRコードのカスタマイズは、リンク単位ではなくテンプレート単位で行います。そのため、編集したテンプレートを使用するすべてのQRコードに変更が適用されます。
* Smart Scriptで作成したQRコードはカスタマイズできません。

**QRコードのカスタマイズ手順**：

1. AppsFlyer管理画面で、［**エクスペリエンスとディープリンク**］>［**OneLink管理**］に移動します。
2. 編集するテンプレートを選択し、［**QRコードのカスタマイズ**］をクリックします（テンプレートの編集権限を持つユーザーのみ利用可能）。  
   QRコードエディターが開きます。
3. ロゴ画像を配置しているURLを入力します。例：[https://yourbrand.com/logo.png](https://yourbrand.com/logo.png)。

   ロゴ画像の要件：

   * PNGまたはJPG形式
   * 背景が透明な、正方形または円形の画像
   * 最小サイズは400×400ピクセル
   * 印刷する場合は、可能な限り高解像度の画像を使用
4. QRコードの色を設定します。
5. ［**保存**］をクリックします。

</Accordion>

<div id="measure-qrtoapp-conversions" />

<Accordion title="QRコード経由のアプリへのコンバージョン計測">

インプレッション数（PCページの閲覧数）、クリック数（QRコードのスキャン数）、アプリインストール数を比較して、QRコードの効果や、掲載する広告・メディアソースによる成果の違いを計測できます。

**QRコード経由のアプリへのコンバージョンを計測する手順**：

1. AppsFlyerのOverview dashboardやその他の分析ツールで、QRコード用のメディアソース（**desktop\_web**など）の合計**クリック数**と合計**インストール数**を確認し、記録します。
2. Web解析ツールを使用し、PCページの合計閲覧数（インプレッション数）を記録します。
3. 次の指標で成果を計測します。
   * <Anchor target="_blank" href="/marketers/ja/docs/about-conversion-rates#マーケティングファネルの各段階とコンバージョン率-1">クリック率</Anchor>
   * <Anchor target="_blank" href="/marketers/ja/docs/about-conversion-rates#マーケティングファネルの各段階とコンバージョン率-1">クリックからインストールへのコンバージョン率</Anchor>

</Accordion>

<div id="best-practices" />

<Accordion title="効果的に活用するためのポイント">

QRコード経由のアプリへのコンバージョンを最大化するためのポイントを紹介します。

* PC向けにQRコードを手動設定する場合は、自社Webサイト内にQRコード掲載用の専用ページを作成します。
  * ページのURLスラッグには、**/app**、**/download-app**、**/mobile-app**などを使用します。
  * そのページは、PCや画面の横幅が広いデバイスでのみ表示されるようにします。
* すべての広告に共通するポイント：
  * 簡単にスキャンできるよう、広告内のQRコードは大きく、高解像度で掲載します。
  * ［**App Storeからダウンロード**］と［**Google Playからダウンロード**］のバッジを目立つ位置に配置します。バッジはリンクとしてではなく、視覚的にダウンロードを促すために使用します。
  * QRコードのスキャン方法を説明することも検討します。
* すでにOneLinkを使用している場合メールなどで使用している*他の*OneLinkカスタムリンクに、**af\_web\_dp**パラメータを追加し、QRコードを掲載したページのURLを値として設定します。これにより、PCでリンクをクリックしたユーザーを、アプリストアではなくWebページへ誘導できます。

  <Image align="center" alt="" src="https://files.readme.io/1b92d842ac77121e9a5d0e8e2a03fd07fb3e1f05ad231b3954ff0925f8d4b56f-360012661797.jpg" />

</Accordion>

<div id="faq" />

## よくある質問

QRコードに関するよくある質問をまとめています。

<div id="qr-with-long-links-vs-short-links---is-there-any-difference" />

<Accordion title="長いURLと短縮URLでは、生成するQRコードに違いがありますか？">

長いURLと短縮URLのどちらを使用しても、QRコードは機能します。ただし、短縮URLではURL自体が変わらないため、公開済みのQRコードを差し替えずに、OneLink管理画面の［リンク管理］または［リンクの一括管理］からリンクのパラメータや動作を更新できます。

* **短縮URL：** 短縮URLの設定でパラメータを変更しても、QRコードは変わりません。 QRコードを再公開する必要はありません。
* **長いURL（Smart Scriptなど）：** URL内のパラメータを変更すると、QRコードも変わります。 QRコードを公開した後は、そのURLの内容を遠隔で変更できません。新しいQRコードを生成して配布する必要があります。

**ヒント：** 短縮URLからQRコードを作成すれば、後からリンクのパラメータや動作を変更しても、QRコードを生成し直す必要がありません。

</Accordion>

<div id="can-you-create-a-qr-code-and-change-the-behavior-behind-it-retroactively-after-printing-the-qr-for-example" />

<Accordion title="QRコードの印刷後などに、リンク先の動作を変更できますか？">

はい。OneLink管理画面で作成したものなど、編集可能なOneLink短縮URLを使用したQRコードであれば変更できます。 **QRコードは、URLを視覚的なパターンで表したものです**。  URL自体を変更すると、対応するQRコードも変わります。たとえば、mike.onelink.me/123A/shorturlとmike.onelink.me/123A/exampleでは、QRコードが異なります。

ただし、OneLinkの短縮URLはハッシュ化されたURLであり、パラメータやリダイレクトルールはバックエンドで設定されるため、URL上には表示されません。そのため、URLとQRコードを変えずに、バックエンドの設定を編集できます。

</Accordion>

<div id="what-appsflyer-options-are-available-for-generating-qr-codes" />

<Accordion title="AppsFlyerでは、どのような方法でQRコードを生成できますか？">

次の方法を利用できます。

* **AppsFlyer管理画面のOneLink画面：**
  * リンクの作成時にQRコードを自動生成
  * QRコードのカスタマイズが可能
  * SVGまたはPNG形式でエクスポート可能
  * 短縮URLを使用
* **OneLink API v2によるQRコード生成：**
  * <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/onelinkapi_v2_overview">OneLink API</Anchor>を使用してQRコードを大量に生成
* **QRコードの一括作成（［リンクの一括管理］ページ）：**
  * QRコードのカスタマイズが可能
  * SVGまたはPNG形式でエクスポート可能
  * 内容に応じたファイル名の設定に対応
  * 短縮URLを使用
* **Smart ScriptによるQRコード生成：**
  * 動的に生成した長いURLを使用
  * 生成されたURLに対応するQRコードを作成
  * QRコードのカスタマイズが可能

</Accordion>

<div id="can-you-bulk-create-qr-codes" />

<Accordion title="QRコードを一括で作成できますか？">

はい。次の方法を利用できます。

* ［リンクの一括管理］ページの<Anchor target="_blank" href="/marketers/ja/docs/perform-onelink-bulk-actions-via-csv">QRコード一括作成機能</Anchor>を使用します。
* <Anchor target="_blank" href="/marketers/ja/docs/use-onelink-api-to-create-links-in-large-scale-campaigns">OneLink API</Anchor>を使用して、QRコードを大量に作成します。

</Accordion>

<div data-zendesk-anchors="converting-mobile-nonmobile-and-offline-traffic-into-mobile-app-users=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%84%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%AA%E3%83%95%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%8B%E3%82%89%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E8%AA%98%E5%B0%8E%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95 h_01HKWVMKP3QT59EXPHQEPHW8K9=%E3%83%A2%E3%83%90%E3%82%A4%E3%83%AB%E3%82%84%E3%81%9D%E3%81%AE%E4%BB%96%E3%81%AE%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%AA%E3%83%95%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%8B%E3%82%89%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E8%AA%98%E5%B0%8E%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95 h_01HKWWQXVC11E8M3NV3A03SWYD=qr-to-app-conversion manual-qr-code-setup=qr%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E6%89%8B%E5%8B%95%E8%A8%AD%E5%AE%9A h_01HKWWQXVCB96WDMBSE9WH9ZC5=qr%E3%82%B3%E3%83%BC%E3%83%89%E3%81%AE%E6%89%8B%E5%8B%95%E8%A8%AD%E5%AE%9A h_01HKWVMKP3R5C5FPH010ZJZAHS=customize-qr-code h_01HKWVMKP3XTF6NNPNM8J00NWD=measure-qrtoapp-conversions h_01HKWVMKP3P6FNRPP1X7ZTNH10=best-practices qr-code-%E2%80%93-faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01K42Q4QQVNQ4579CCM7QF7MQS=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F qr-with-long-links-vs-short-links-%E2%80%93-is-there-any-difference=qr-with-long-links-vs-short-links---is-there-any-difference h_01K42Q4QQVKGQZKAS1PZ3B9H20=qr-with-long-links-vs-short-links---is-there-any-difference h_01K42Q4QQVTV0KP280D15JF7NB=can-you-create-a-qr-code-and-change-the-behavior-behind-it-retroactively-after-printing-the-qr-for-example h_01K42Q4QQVV1RZZXZK2Y9W8R58=what-appsflyer-options-are-available-for-generating-qr-codes h_01K42Q4QQVZF4H8FYZCTJPR0RX=can-you-bulk-create-qr-codes" />
