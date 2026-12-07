---
title: Data Clean Room ｜ 概要
metadata:
  keywords:
    - Premium
    - Marketers
    - Data Clean Room
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-inbar-agassi
    - Marketers
    - Data Clean Room
  created_at: '2022-03-08T14:47:36Z'
  edited_at: '2026-11-10T18:57:07Z'
  id: 4626852381713
  locale: ja
  section: Data Clean Room
  section_id: 4591191779217
  url: https://support.appsflyer.com/hc/ja/articles/4626852381713
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

**![privacy_cloud_logo.png](https://files.readme.io/5862beb63a4b22f68fc230f89c3faa260a15ab40e1defa70c59604d5a81e759d-5583061038225.png)**

> **概要：** 自社のユーザーレベルデータを、AppsFlyerのユーザーレベルのアトリビューションデータと照合して拡充します。組み合わせたデータを集計したレポートから、より有用な知見を得られます。

<div id="introduction" />

## はじめに

従来、モバイルマーケティングでは、ユーザーレベルのデータを使って知見を得て、広告キャンペーンを最適化してきました。

1. 媒体は、AppsFlyerなどのアトリビューション計測プロバイダーにユーザーレベルのデータを提供していました。プロバイダーはアトリビューションを行い、そのデータを広告主に渡していました。
2. 広告主は、受け取ったデータを自社のユーザーレベルデータ（BI・CRMシステムのデータなど）と照合し、必要に応じて分析・グループ化して、キャンペーンの最適化に必要な集計ベースの知見を得ていました。

ユーザープライバシーを重視する時代になり、媒体からのユーザーレベルデータへのアクセスは大幅に制限されました。

1. 媒体は、AppsFlyerなどのアトリビューション計測プロバイダーにユーザーレベルデータを提供し、プロバイダーは引き続きアトリビューションを行います。**ただし、そのユーザーレベルデータを広告主に渡すことはできなくなりました。**
2. このため、広告主は以前のようにユーザーレベルのアトリビューションデータと自社データを照合できず、必要な知見を得られなくなっています。

AppsFlyerのData Clean Room（DCR）は、この「データの死角」を解消するためのソリューションです。

<div id="how-does-it-work" />

### 仕組み

アトリビューションデータを広告主に渡して***広告主側***で照合する代わりに、***DCRが照合を担います***。つまり、AppsFlyer側でユーザーレベルのアトリビューションデータと広告主のユーザーレベルデータを照合します。 DCRはデータを分析・グループ化し、集計形式で広告主に渡します。これにより、広告主は**ユーザーのプライバシーを保護しながら、必要な集計ベースの知見を得られます。**

<div id="how-does-the-dcr-obtain-data" />

### DCRが取得するデータ

DCRは現在、次の2種類のデータを使用します。

* **カスタムデータソース：** DCRで使用するためにクラウドストレージにアップロードする、ユーザーレベルのデータです。広告主の社内システム（BI・CRMなど）から取得します。
* **アトリビューションデータ：** アトリビューションのために、媒体からAppsFlyerに提供されるユーザーレベルのデータです。

<div id="what-does-the-dcr-do-with-the-data" />

### DCRでのデータ処理

DCRは、標準的なデータベースの原則に従って処理を行います。異なるテーブル（**ソース**）のデータを照合し、1つのデータセットにまとめます。組み合わせたデータセットを使い、**レポート**を作成します。

* 異なるソースのデータを照合してまとめるには、各ソースが、他のソースと共通するアプリユーザーを一意に特定するフィールド（**識別子**）を少なくとも1つ持つ必要があります。
* DCRは、識別子を使って自社のユーザーレベルデータとアトリビューションデータを照合し、統合したユーザーレベルのデータセットを作成します。
* その後、プライバシーを保護しながら知見を提供するため、指定した属性（**ディメンション**）でグループ化した**集計レポート**を作成します。

<div id="dcr-terminology" />

## DCRの用語

DCRでよく使用する用語を紹介します。

* **コネクター：** DCRデータを保存する、広告主が所有するAWSまたはGCSのバケットです。 DCRに取り込むデータソースのフォルダーや、レポートの出力先を含められます。データの入力と出力には、1つのコネクターを使用することも、複数に分けることもできます。
* **ソース：**
  * **広告主データソース：** DCRに取り込むファーストパーティデータのファイルです。AppsFlyerのアトリビューションデータとの照合・拡充に使用します。最短6時間ごとに、処理対象のソースファイルの新しいバージョンをアップロードできます。 AppsFlyerのDCRでソースを設定する際は、その**構造**と**保存場所**を定義します。
    * **ソースの構造：** ソース内のデータフィールドと、レポートでの用途に応じて割り当てる分類（識別子、ディメンション、指標）の一覧です。
    * **ソースの保存場所：** 更新のたびにAppsFlyerがソースファイルを取得する、クラウドサービス上のフォルダーです。このフォルダーはバケット（コネクター）内にあります。
  * **アトリビューションデータ：** AppsFlyerアカウント内のユーザーレベルのアトリビューションデータです。DCRで広告主データの照合・拡充に使用します。
* **レポート：** DCRが処理後に出力するデータファイルです。関連するソースファイルの新しいバージョンがアップロードされるたびに作成されます。 AppsFlyerのDCRでレポートを設定する際は、その**構造**と**出力先**を定義します。
  * **レポートの構造：** 使用する広告主データソースとアトリビューションデータ、結合に使う識別子、含める指標、グループ化に使うディメンションの定義です。
  * **レポートの出力先：** 処理のたびにAppsFlyerがレポートを送信する、クラウドサービス上のフォルダーです。このフォルダーはバケット（コネクター）内にあります。

<div id="working-with-the-dcr-setup-workflow" />

## DCRの利用に向けた設定の流れ

AppsFlyerのData Clean Room（DCR）は、アップロードするデータの種類、受信するレポート、処理のタイミングや頻度を柔軟に選択できます。そのため、計画や設定には相応の準備が必要で、組織内の複数の担当者との協力が必要になることもあります。

組織のニーズに合うDCR環境を、以下の手順で設定します。

1. DCRからどのようなレポートを受け取りたいかを検討します。レポートは、広告主のデータソースをAppsFlyerのアトリビューションデータで拡充して作成されます。レポートの作成に必要な、DCRにアップロードするファーストパーティデータソースを決めます。
2. ソースやレポートを扱うための<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-setting-up-cloud-services">クラウドストレージの基本構成を作成</Anchor>します。
3. データを取得してソースファイルを生成するクエリを定義し、ソースファイルの試作版を作成します。
4. データ取得、ソースのサブフォルダー作成、データソースと<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources#_success-files">\_SUCCESSファイル</Anchor>の定期的なアップロードを自動化する仕組みを作成します。
5. AppsFlyerのDCRで<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-sources">ソース</Anchor>を設定します。
6. AppsFlyerのDCRで<Anchor target="_blank" href="/marketers/ja/docs/data-clean-room-working-with-reports">レポート</Anchor>を設定します。
7. DCRからクラウドストレージに配信されたレポートを、自社システムに自動で取り込む仕組みを作成します。

<div data-zendesk-anchors="introduction=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01HE7SDH5PWCW6YG00GC12W4BS=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB how-does-it-work=%E4%BB%95%E7%B5%84%E3%81%BF h_01HE7SDH5PW64CHNJVJJ30V5ZY=%E4%BB%95%E7%B5%84%E3%81%BF how-does-the-dcr-obtain-data=dcr%E3%81%8C%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF h_01HE7SDH5P82HCEN52ZBPMQV16=dcr%E3%81%8C%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E3%83%87%E3%83%BC%E3%82%BF what-does-the-dcr-do-with-the-data=dcr%E3%81%A7%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%87%A6%E7%90%86 h_01HE7SDH5PWDQ61389TT7V83F8=dcr%E3%81%A7%E3%81%AE%E3%83%87%E3%83%BC%E3%82%BF%E5%87%A6%E7%90%86 dcr-terminology=dcr%E3%81%AE%E7%94%A8%E8%AA%9E h_01HE7SDH5P3QSG874XASXNH1YS=dcr%E3%81%AE%E7%94%A8%E8%AA%9E working-with-the-dcr-setup-workflow=dcr%E3%81%AE%E5%88%A9%E7%94%A8%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E8%A8%AD%E5%AE%9A%E3%81%AE%E6%B5%81%E3%82%8C h_01HE7SDH5P0S9542P2CB22KKVT=dcr%E3%81%AE%E5%88%A9%E7%94%A8%E3%81%AB%E5%90%91%E3%81%91%E3%81%9F%E8%A8%AD%E5%AE%9A%E3%81%AE%E6%B5%81%E3%82%8C" />
