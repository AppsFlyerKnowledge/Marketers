---
title: クロスプロモーションのアトリビューション｜マーケター向け
metadata:
  keywords:
    - tracking
    - Advertisers
    - Cross Promotion
    - cross-promotion
    - Marketers
    - OneLink
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - OneLink
  created_at: '2017-08-30T13:26:03Z'
  edited_at: '2026-11-26T15:00:33Z'
  id: 115004481946
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/115004481946
---
> **概要：** 自社の別のアプリに広告を掲載するクロスプロモーションキャンペーンで獲得したインストールのアトリビューションを行います。

<Image align="center" alt="CrossPromo_userJourney" src="https://files.readme.io/4ecc5b536021355247c51f1a19b23d71623da9f9578387622d6c6f0a57d4801b-4404615401489.png" />

<div id="about-cross-promotion" />

## クロスプロモーションについて

クロスプロモーション（自社アプリ間の相互送客）キャンペーンは、既存の自社アプリを宣伝したり、新たにリリースした自社アプリにユーザーを誘導したりするうえで、非常に効果的な方法の1つです。こうしたキャンペーンは、他の多くの流入元と比べて、高いコンバージョン率や継続率につながる可能性があります。クロスプロモーションはオウンドメディアを使った広告であるため、[Device ID Matching](/docs/cross-promotion-attribution-for-marketers#クロスプロモーションのアトリビューション)によって、新規インストールの流入元を確定できます。クロスプロモーションのアトリビューションは、AppsFlyerの契約プランにかかわらず、すべてのアカウントで利用できます。

次の画像は、広告で紹介するアプリのダッシュボードです。オウンドメディア（**af\_cross\_promotion**）とその他のメディアソースのキャンペーンについて、指標を比較できます。クロスプロモーションキャンペーンのインストール数とコンバージョン率が、他のメディアソースよりも大幅に高いことがわかります。

<Image align="center" alt="CrossPromo_mediaSource" src="https://files.readme.io/e9a085a0fb987a559c4d35db956d3258c5ee783807eb5e2a222716f0259c1c16-4404613090321.png" />

<div id="how-does-cross-promotion-work" />

### クロスプロモーションの仕組み

1. 既存の自社アプリを利用しているユーザーに、クロスプロモーション広告が表示されます。この広告で紹介するのは、同じく自社が所有する別のアプリです。広告クリエイティブには、バナーや動画など、クリックできるさまざまな形式を使用できます。
2. ［任意］<Anchor target="_blank" href="/marketers/ja/docs/cross-promotion-attribution-for-developers">SDKがクロスプロモーションのインプレッションを記録し、AppsFlyerに送信します</Anchor>。
3. ユーザーが広告をクリックします。
4. SDKがクリックを記録し、広告で紹介したアプリのストアページにユーザーを誘導します。 SDKが記録するクリックには、デバイスの広告IDがあらかじめ含まれています。
5. 広告で紹介したアプリがインストールされて起動すると、[AppsFlyer管理画面](/docs/cross-promotion-attribution-for-marketers#広告で紹介するアプリのダッシュボード)には、新たに獲得したユーザーがメディアソース**af\_cross\_promotion**に紐づいて表示されます。
   * メディアソースの値を変更するには、開発者が`pid`というカスタムパラメータを追加し、希望する値を設定する必要があります。**注意**：Androidでは、SDK V6.4.2以降でのみ利用できます。
   * インストールにつながった広告の掲載元アプリは、このメディアソースの**サイトID**として表示されます。
6. SDKはアプリ内イベントを自動的に生成します。  
   イベント名は、Androidでは`af_cross_promotion`、iOSでは`af_cross_promotion_clicked`です。

<div id="attributing-cross-promotion" />

## クロスプロモーションのアトリビューション

AppsFlyerでは、Device ID Matchingを使って、クロスプロモーションキャンペーン経由のインストールを記録し、その流入元を特定できます。インプレッションとクリックの両方をアトリビューションの対象にできるため、<Anchor target="_blank" href="/marketers/ja/docs/about-conversion-rates#マーケティングファネルの各段階とコンバージョン率-1">クリック率</Anchor>や、インプレッション数に対するインストール数の割合を算出できます。

マッチングに使用されるデバイス識別子は、次の条件によって異なります。

* ユーザーのデバイスとOSバージョン
* 広告を掲載するアプリのAppsFlyer SDKバージョン

| クロスプロモーションでのDevice ID Matching | デバイス／OSバージョン | SDKバージョン | 注意 |
| --- | --- | --- | --- |
| IDFA | iOS 9～14.4 | V5.0.0+ |  |
| IDFV | iOS 14.5以降 | V6.0.2+ | IDFVは自動的に収集されるため、開発者による追加対応は不要です。 |
| GAID | Google Play開発者サービスを搭載したAndroidデバイス |  |  |
| OAID、Android ID、IMEI、Fire ID | Google Play開発者サービスを搭載していないAndroidデバイス |  |  |

<div id="setting-up-cross-promotion" />

## クロスプロモーションの設定

クロスプロモーションのアトリビューションを設定するには、マーケターと開発者が連携し、AppsFlyer SDKにコードを追加する必要があります。

マーケターと開発者の作業の流れは、次のとおりです。

| 手順 | 担当者 | 作業内容 | 詳細 |
| --- | --- | --- | --- |
| 1 | マーケター | クロスプロモーションキャンペーンの広告を掲載する既存アプリを決めます。 | インストールの流入元となったアプリは、広告で紹介するアプリのダッシュボードに**サイトID**として表示されます。 |
| 2 | マーケター | ルックバック期間、広告セット名、サブパラメータなどの<Anchor target="_blank" href="/marketers/ja/docs/about-link-structure-and-parameters">追加パラメータ</Anchor>を設定するかどうかを決めます。追加するパラメータの名前と値を開発者に伝えます。 |  |
| 3 | 開発者 | SDKにコードを実装します。 | <Anchor target="_blank" href="/marketers/ja/docs/cross-promotion-attribution-for-developers">開発者向けドキュメント</Anchor>を参照してください。 |
| 4 | マーケター | [広告で紹介するアプリのダッシュボード](/docs/cross-promotion-attribution-for-marketers#広告で紹介するアプリのダッシュボード)でクロスプロモーションキャンペーンからの流入を確認し、結果に応じてキャンペーンを最適化します。 |  |
| 5［任意］ | マーケター | [カスタムダッシュボード](/docs/cross-promotion-attribution-for-marketers#カスタムダッシュボード)を作成し、クロスプロモーションによる流入を比較したり、アカウントのユーザーとデータを共有したりします。 |  |

<div id="viewing-cross-promotion-data" />

## クロスプロモーションデータの確認

<div id="promoted-app-dashboard" />

### 広告で紹介するアプリのダッシュボード

広告で紹介するアプリのダッシュボードでは、どの掲載元アプリからの流入が最も高い成果につながっているかを確認できます。

**掲載元アプリからの流入を比較するには、次の手順を実行します。**

1. ［**Overview**］に移動します。
2. メディアソースで［**af\_cross\_promotion**］（または独自に設定したメディアソース）を選択します。
3. ［**サイトID**］でグループ化し、掲載元アプリの一覧を表示します。![CrossPromo_SiteID](https://files.readme.io/e057085e90a4a8e56e6769a0af332785488d7757cb5430418e8db6b3cfa67210-4404613179025.png)

<div id="analysis" />

#### 分析

同じアプリの広告を複数の既存アプリに掲載している場合、各掲載元アプリのインストール数、クリック数、インプレッション数、コンバージョン率を確認することで、アプリ同士の親和性を分析できます。コンバージョン率が最も高い掲載元アプリ（サイトID）は、紹介先のアプリとの親和性も最も高く、そのユーザーは紹介先のアプリをインストールする可能性が最も高いと考えられます。この分析結果に基づいて、クロスプロモーションキャンペーンを最適化できます。

<div id="example" />

> 📄 **例**
>
> PlayIt Gaming Internationalでゲームアプリのマーケティングを担当しているとします。同社には、Bowling（com.playit.bowling）やGolfing（com.playit.golfing）など、好調なアプリが複数あります。今回、新しいアプリBilliardsをリリースしました。既存アプリにBilliardsの広告を掲載し、実際に何人のユーザーがクリックするかを調べるため、クロスプロモーションのテストを行うことにしました。 Bowlingではコンバージョン率7.92%と好調だったため、Golfingにも広告を掲載することにしました。
>
> ダッシュボードを確認すると、Golfingのコンバージョン率は18.22%で、Bowlingを大きく上回っていました。この結果から、GolfingはBowlingよりもBilliardsとの親和性が高いと判断できます。
>
> <Image align="center" alt="CrossPromo_conversionRate" src="https://files.readme.io/347e3abacdff19a3c61b0a5712d3c656d33ddbf14988414ae2e13fc9c22f09b0-4404615475857.png" />
>
> この分析結果を踏まえ、たとえば次のようにキャンペーンを最適化できます。
>
> * Golfingでクロスプロモーションキャンペーンを本格的に展開します。
> * クリックに加えて、<Anchor target="_blank" href="/marketers/ja/docs/measure-view-through-engagements#ビュースルーアトリビューションの流れ">インプレッションのアトリビューション</Anchor>も開始します。当初はクリックのみを計測する設定だったため、広告を見てクリックせずに後からインストールしたユーザーは、ノンオーガニックではなくオーガニックインストールとしてカウントされています。つまり、掲載元アプリごとのキャンペーン成果を、まだ十分に把握できていない状態です。

<div id="custom-dashboard" />

### カスタムダッシュボード

広告で紹介するアプリのダッシュボードは、どの掲載元アプリからの流入が高い成果につながっているかを把握するのに役立ちます。では、1つの既存アプリに複数のアプリの広告を掲載している場合、その掲載元アプリの送客効果を評価するにはどうすればよいでしょうか。この場合に役立つのが、カスタムダッシュボードです。

<Anchor target="_blank" href="/marketers/ja/docs/custom-dashboards">カスタムダッシュボード</Anchor>では、クロスプロモーションによる流入を含め、広告で紹介する複数のアプリの情報を1か所で確認できます。また、アカウントのユーザーにも、すばやく簡単にデータを共有できます。

<div id="example-1" />

> 📄 **例**
>
> eCommerce Apps, Ltd.でマーケティングを担当しており、Shoesという非常に好調なアプリを運営しているとします。今回、Accessories、Jackets and Coats、Sport Shoesという3つの新しいアプリをリリースします。 Shoesアプリでクロスプロモーションキャンペーンを実施し、どの新規アプリへの送客で最も高い成果が得られるかを確認することにしました。
>
> ユーザーを3つのグループに分けます。ユーザーがShoesアプリを起動するたびに、Accessories、Jackets and Coats、Sport Shoesの3種類の広告のうち、いずれか1つを表示します。
>
> 広告で紹介する3つのアプリの指標を1か所で確認するため、カスタムダッシュボードを作成します。次の画像では、Sport Shoesのコンバージョン率が20.23%であることがわかります。Shoesは、広告で紹介している他の2つのアプリよりも、Sport Shoesとの親和性が大幅に高いと判断できます。
>
> <Image align="center" alt="CrossPromo_customWidget" src="https://files.readme.io/9363a68994956bc19115f6f9babb9acb0c7d4fe75478683b2a45720987486956-4404613319953.png" />

<div data-zendesk-anchors="about-crosspromotion=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HE7RXZ2CZCYENE4K40W5YSHF=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 how-does-crosspromotion-work=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01HE7RXZ2CE5EQV42Y4B9SK4FN=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF attributing-crosspromotion=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 h_01HE7RXZ2CWB2GZ8HV6447RVV1=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3 setting-up-crosspromotion=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A h_01HE7RXZ2C9JGFYV8K8FECFFJN=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A viewing-crosspromotion-data=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D h_01HE7RXZ2CE9NWMQ1PT3G98QVN=%E3%82%AF%E3%83%AD%E3%82%B9%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%83%87%E3%83%BC%E3%82%BF%E3%81%AE%E7%A2%BA%E8%AA%8D promoted-app-dashboard=%E5%BA%83%E5%91%8A%E3%81%A7%E7%B4%B9%E4%BB%8B%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HE7RXZ2CQG9M35Y2FJNPZWDA=%E5%BA%83%E5%91%8A%E3%81%A7%E7%B4%B9%E4%BB%8B%E3%81%99%E3%82%8B%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AE%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 analysis=%E5%88%86%E6%9E%90 h_01HE7RXZ2CVQD8H0J6EVRJM5T7=%E5%88%86%E6%9E%90 h_01HE7RXZ2CW1P0QNA8FFXP5KBS=%E4%BE%8B custom-dashboard=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HE7RXZ2C7N3DKNPF898WM4AD=%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89 h_01HE7RXZ2C51KJMP795QYS26YK=%E4%BE%8B-1" />
