---
title: ユーザーデータへのIPマスキングの適用
metadata:
  keywords:
    - IP masking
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
  created_at: '2016-05-23T12:59:55Z'
  edited_at: '2026-11-26T15:05:24Z'
  id: 208879066
  locale: ja
  section: Preserve user privacy
  section_id: 6551440878097
  url: https://support.appsflyer.com/hc/ja/articles/208879066
---
> **概要：** AppsFlyerのローデータレポートとパートナーへのポストバックで、アプリユーザーのIPアドレスをマスキングする方法を説明します。

<div id="ip-masking" />

## IPマスキング

IPマスキングを有効にすると、以下のようになります。

* ユーザーのIPアドレスはローデータレポートに表示されず、パートナーへのポストバックにも含まれません。
* IPアドレスフィールドには、1.1.1.1が入力されます。

<div id="note" />

> 📘 **注意**
>
> * IPマスキングを有効にする前に発生したインストールは、マスキングの対象になりません。
> * IPマスキングが有効な場合、Meta Adsの<Anchor target="_blank" href="/marketers/ja/docs/meta-ads-aggregate-event-measurement-aem-for-ios#aemのデータ共有">AEMデータ共有</Anchor>は、S2SイベントとSDKイベントのどちらにも対応していません。そのため、Meta Adsにデータは共有されません。

<div id="example" />

> 📄 **例**
>
> * IPマスキングの設定を、無効→有効→無効の順に変更した場合を考えます。
> * 以下の表のように、3人のユーザーがそれぞれ異なる日にアプリをインストールします。
> * 「IPマスキングとローデータ」の表は、各日付でのIPマスキングの設定と、ローデータの表示内容を示しています。
>
> アプリのインストール：
>
>
>
> | インストール日 | ユーザーID | IPアドレス |
> | --- | --- | --- |
> | 1月2日 | User\_A | 192.0.2.1 |
> | 1月7日 | User\_B | 192.0.2.33 |
> | 1月14日 | User\_C | 203.0.113.1 |
>
>
>
> IPマスキングとローデータ：
>
>
>
> | 日付 | IPマスキングの設定 | ローデータレポート |
> | --- | --- | --- |
> | 1月1日 | 無効 | User A 192.0.2.1 |
> | 1月2日 | 有効 | User\_A 192.0.2.1 |
> | 1月8日 | 有効 | User\_A 192.0.2.1  <br />User\_B 1.1.1.1 |
> | 1月9日 | 無効 | User\_A 192.0.2.1  <br />User\_B 1.1.1.1 |
> | 1月15日 | 無効 | User\_A 192.0.2.1  <br />User\_B 1.1.1.1  <br />User\_C 203.0.113.1 |

<div id="turn-on-ip-masking" />

## IPマスキングの有効化

IPマスキングはアプリごとに設定し、すべての流入元からのインストールに適用されます。

**IPマスキングを有効にする手順：**

1. AppsFlyerのサイドメニューから、［**設定**］>［**アプリ設定**］を選択します。
2. ［**詳細設定**］まで下にスクロールします。
3. ［**IPアドレスのマスキング**］を有効にします。

<div id="ip-masking-in-raw-data-reports" />

## ローデータレポートでのIPマスキング

IPマスキングが有効な場合：

* 新規インストールとアプリ内イベントのIPアドレスは、1.1.1.1と表示されます。
* 国や都市などの<Anchor target="_blank" href="/marketers/ja/docs/determine-user-location">位置情報に関するパラメータ</Anchor>は、引き続きローデータレポートに表示されます。

**ローデータレポートの例**

<Image align="center" alt="ip_masking.png" src="https://files.readme.io/e52f8bd698191f0b1ac08e595e539f15bda59567ed51ddda32a0d80db3bdf23c-360001962938.png" />

<div data-zendesk-anchors="ip-masking=ip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0 h_01HA91HHADCTT7QS2K79TJEY2C=ip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0 h_01HA92HF3ZYR2NBTXQ1S2AHCAA=%E6%B3%A8%E6%84%8F h_01HA91HHAD7BCXRZW6AD9NRDBN=%E4%BE%8B enabling-ip-masking=ip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HA91HHAEM220CE8805GFQYKR=ip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 ip-masking-in-raw-data-reports=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AEip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0 h_01HA91HHAE14D6ES1ERNK93VY9=%E3%83%AD%E3%83%BC%E3%83%87%E3%83%BC%E3%82%BF%E3%83%AC%E3%83%9D%E3%83%BC%E3%83%88%E3%81%A7%E3%81%AEip%E3%83%9E%E3%82%B9%E3%82%AD%E3%83%B3%E3%82%B0" />
