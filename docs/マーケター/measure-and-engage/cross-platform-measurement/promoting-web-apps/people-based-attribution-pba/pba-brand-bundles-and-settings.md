---
title: PBAのブランドバンドルと設定
metadata:
  keywords:
    - Advertisers
    - Bundles
    - Web Attribution
    - Developers
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2018-12-09T11:42:52Z'
  edited_at: '2026-11-18T18:25:39Z'
  id: 360000646498
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360000646498
---
> **概要：** ブランドバンドルは、同一ブランドのアプリとWebサイトのアトリビューション、イベント、訪問、収益のデータをまとめるものです。ブランドバンドルの設定ページでは、コンバージョンイベントの指定やGoogle Adsとの連携などを行えます。

<Image align="center" alt="BrandBundles.png" src="https://files.readme.io/eab9447f0bdd225ab7915724f996555057fa7f2840ec6e69a89465a90af6181e-360017356617.png" />

<div id="about-brand-bundles" />

## ブランドバンドルについて

ブランドは、Webサイトやモバイルアプリなど、複数の接点を通じてユーザーとつながっています。広告主は、Webとモバイルというプラットフォームを横断して、ブランド全体のパフォーマンスを把握する必要があります。 PBAのブランドバンドルは、モバイルアプリとWebサイトのデータを1つの単位にまとめ、分析やローデータの利用に役立てるものです。

<div id="what-is-a-web-app" />

> 📘 **Webアプリとは**
>
> Webアプリは、パフォーマンスを計測するWebサイトを指定するために、<Anchor target="_blank" href="/marketers/ja/docs/adding-an-app-to-appsflyer">AppsFlyer上で作成する管理単位</Anchor>です。
>
> * Webアプリという管理単位は、2022年2月9日にAppsFlyerに追加されました。それ以前は、ブランドバンドルを作成する際に、ブランドバンドルのドメインを個別に設定していました。現在は、まずドメインを指定したWebアプリを作成し、そのWebアプリを含めてブランドバンドルを作成します。
> * 2022年2月9日時点でブランドバンドルを利用していた場合、現在は**マイアプリ**ページに、各バンドルに対応するWebアプリが表示されます。**ご安心ください。** Web流入のアトリビューションは従来どおり行われており、PBAダッシュボードやローデータレポートにも、それ以外の変更はありません。

**ブランドバンドルの基本事項：**

* ブランドバンドルには、Webアプリを必ず1つ*（必須）*含めます。モバイルアプリは1つ以上*（任意）*追加できます。
* Webアプリもモバイルアプリも、所属できるバンドルは1つだけです。
* アプリをバンドルから削除したり、別のバンドルに移したりするには、[元のバンドルを削除する](/docs/pba-brand-bundles-and-settings#what-happens-if-i-delete-a-bundle)必要があります。
  * バンドルを削除すると、AppsFlyerはそのバンドルのPBAデータのアトリビューションを停止し、過去のデータにもアクセスできなくなります。

<div id="accessing-brand-bundles" />

## ブランドバンドルページへのアクセス

ブランドバンドルとその設定を管理するには、以下のいずれかの方法で**ブランドバンドル**ページを開きます。

* AppsFlyerの上部メニューで、**マイアプリ** > <strong>［ブランドバンドルを表示］</strong>を選択します。  
  または
* AppsFlyerのサイドメニューで、**設定** > **ブランドバンドル**を選択します。

<div id="managing-brand-bundles" />

## ブランドバンドルの管理

ブランドバンドルの追加、削除、管理には、**ブランドバンドル**ページで以下のいずれかの項目を選択します。

| 項目 | 詳細 |
| --- | --- |
| ブランドバンドルの追加 | **バンドルの作成**ページが開きます。  <br />新しいバンドルを作成するには、[以下の手順](/docs/pba-brand-bundles-and-settings#add-brand-bundle)に従ってください。 |
| PBAダッシュボード | ブランドのダッシュボードが開きます。 |
| ブランドバンドルID | ブランドバンドルIDをクリップボードにコピーします。 |
| Web Devキー | Web Devキーをクリップボードにコピーします。 |
| 既存のバンドルを選択して、設定やオプションを更新 | 以下を設定できます。<ul><li>イベントをコンバージョンイベントに設定：<ul><li>[Webイベント設定](/docs/pba-brand-bundles-and-settings#web-event-settings)</li><li>[アプリ内イベント設定](/docs/pba-brand-bundles-and-settings#inapp-event-settings)</li></ul></li><li>[ドメインの除外設定](/docs/pba-brand-bundles-and-settings#domain-exclusion)</li><li><Anchor target="_blank" href="/marketers/ja/docs/integrating-google-ads-auto-tagging-gclid-campaign-data-into-pba">Google Ads連携</Anchor></li></ul> |
| 削除アイコン | 確認操作の後、[選択したブランドバンドルを削除します](/docs/pba-brand-bundles-and-settings#what-happens-if-i-delete-a-bundle)。 |

<div id="add-brand-bundle" />

<Accordion title="ブランドバンドルの追加">

作業を始める前に、バンドルに含めるすべてのアプリがアカウントに追加されていることを確認してください。ブランドバンドルの作成後に構成アプリを変更するには、[バンドルを削除](/docs/pba-brand-bundles-and-settings#what-happens-if-i-delete-a-bundle)し、作成し直す必要があります。

**ブランドバンドルを追加するには：**

1. [ブランドバンドル](/docs/pba-brand-bundles-and-settings#ブランドバンドルページへのアクセス)ページで、**ブランドバンドルの追加**をクリックします。
2. **ブランドバンドル名**に、バンドルを識別する任意の名前を入力します。
3. バンドルに含めるアプリを選択します。

   **注意：** 他のバンドルに含まれるアプリは選択できません。

   * Webアプリ*［必須］*：選択可能なWebアプリから1つ選択します。
   * モバイルアプリ*［任意］：*選択可能なモバイルアプリから、バンドルに含めるものを選択します。
     * バンドルの作成にモバイルアプリは必須ではありません。
     * バンドルに含めるモバイルアプリの数に上限はありません。
4. バンドルの作成をクリックします。

<div id="important" />

> 🚧 **重要**
>
> 以下の場合、ブランドバンドルは作成できません。
>
> * バンドルに含めるWebアプリに、有効なURLが指定されていない場合。
> * バンドルに含めるWebアプリとAndroidアプリのアプリIDが同じ場合。

</Accordion>

<div id="web-event-settings" />

<Accordion title="Webイベント設定">

Webイベントには、**標準イベント**と**コンバージョンイベント**の2種類があります。最適化で優先すべきイベントを明確にするため、特定のイベントをコンバージョンイベントに設定してください。

* PBAでは、標準イベントとコンバージョンイベントに同じアトリビューションの仕組みが適用されます。
* <Anchor target="_blank" href="/marketers/ja/docs/raw-data-reporting-overview">ローデータ</Anchor>レポートには、標準イベントとコンバージョンイベントの両方が含まれます。
* PBAダッシュボードには、コンバージョンイベントのみが含まれます。
* イベントの種類はいつでも変更できますが、変更は過去のデータには適用されません。

**コンバージョンイベントを設定するには：**

1. [ブランドバンドル](/docs/pba-brand-bundles-and-settings#ブランドバンドルページへのアクセス)ページで、ブランドバンドルを選択します。  
   **ブランドバンドルの更新**ページが開きます。
2. **Webイベント設定**タブを開きます。
3. 必要なイベントの<strong>［コンバージョンイベントに設定］</strong>をオンにします。
4. **バンドルの更新**をクリックします。

</Accordion>

<div id="inapp-event-settings" />

<Accordion title="アプリ内イベント設定">

デフォルトでは、収益が発生するアプリ内イベントがコンバージョンイベントに設定されています。**注意：** デフォルトのイベントを変更した場合は、収益が発生するアプリ内イベントを、自分で明示的に指定する必要があります。

**アプリ内イベントをコンバージョンイベントに設定するには：**

1. [ブランドバンドル](/docs/pba-brand-bundles-and-settings#ブランドバンドルページへのアクセス)ページで、ブランドバンドルを選択します。  
   **ブランドバンドルの更新**ページが開きます。
2. **アプリ内イベント設定**タブを開きます。
3. 必要なイベントの<strong>［コンバージョンイベントに設定］</strong>をオンにします。
4. **バンドルの更新**をクリックします。

</Accordion>

<div id="domain-exclusion" />

<Accordion title="ドメインの除外設定">

<Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules">PBAのメディアソース判定ルール</Anchor>には、以下を防ぐためのドメイン除外の仕組みが含まれています。

* 自社サイトへのアトリビューション：Webアプリで指定したWebサイト自体や、その関連ドメインとして指定したドメインに、イベントがアトリビューションされることを防ぎます。
* ユーザーの操作の流れに含まれる、ブランドに属さないドメイン（決済ゲートウェイなど）に関連するイベントのアトリビューションや記録を防ぎます。

| ドメインの種類 | 説明 | 除外による影響 |
| --- | --- | --- |
| プライマリドメイン | ブランドバンドルに含まれる**Webアプリ**のドメインです。サブドメインも対象となります。<br /><br />たとえば、ドメインがmydomain.co.zaの場合、a.mydomain.co.zaやb.mydomain.co.zaなどのサブドメインは自動的に除外されます。 <br /><br />Webアプリのドメインを変更するには、Webアプリを[削除](/docs/pba-brand-bundles-and-settings#what-happens-if-i-delete-a-bundle)し、作成し直す必要があります。（この場合、そのWebアプリを含むバンドルも削除する必要があります。） | 自社サイトへのアトリビューションを防止 |
| 内部ドメイン | ブランドに属する他のドメインを指定します。例：mydomain.com、mydomain.in、mydomain.co.ng、abc.com | 自社サイトへのアトリビューションを防止 |
| 外部ドメイン（ユーザーが指定） | Webサイトから直接利用する、ブランドに属さないドメインです。決済ゲートウェイや決済処理サイトなどが該当します。 | <Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules#visit-recognition-rules">訪問を記録しない</Anchor> |
| 外部ドメイン（AppsFlyerが指定） | AppsFlyerが指定し、常に除外されるドメインです。<ul><li>PayPal</li><li>Stripe</li><li>Adyen</li></ul>自動的に除外されるドメインのリストは編集できません。 | <Anchor target="_blank" href="/marketers/ja/docs/pba-media-source-attribution-rules#visit-recognition-rules">訪問を記録しない</Anchor> |

**内部ドメインまたは外部ドメインを除外するには：**

1. [ブランドバンドル](/docs/pba-brand-bundles-and-settings#ブランドバンドルページへのアクセス)ページで、ブランドバンドルを選択します。  
   **ブランドバンドルの更新**ページが開きます。
2. **ドメインの除外設定**タブを開きます。
3. **ドメインの追加**をクリックします。
4. ドメイン名を入力します。
5. ドメインの種類として、**内部ドメイン**または**外部ドメイン**を選択します。
6. **ドメインの追加**をクリックします。  
   除外設定が反映されるまで1時間かかります。

</Accordion>

<div id="faq" />

## よくある質問

<div id="can-i-include-the-same-app-in-more-than-one-bundle" />

<Accordion title="同じアプリを複数のバンドルに含めることはできますか？">

<strong>いいえ。</strong>一度バンドルに追加したアプリは、別のバンドルには追加できません。

</Accordion>

<div id="can-i-add-or-remove-apps-after-creating-a-bundle" />

<Accordion title="バンドルの作成後にアプリを追加または削除できますか？">

<strong>いいえ。</strong>バンドルの作成後に、含まれるアプリを変更することはできません。

**理由：** 各アプリには固有のデータがあり、AppsFlyerはそのデータを使用して、Webとアプリを横断したユーザージャーニーを分析します。アプリを変更するとデータの構成が変わり、それまでのデータとの互換性がなくなるためです。

</Accordion>

<div id="how-do-i-add-or-remove-delete-apps-from-a-bundle" />

<Accordion title="バンドルのアプリを追加または削除するにはどうすればよいですか？">

アプリが所属するバンドルを変更するには、元のバンドルを削除し、そのアプリを含む新しいバンドルを作成してください。

</Accordion>

<div id="what-happens-if-i-delete-a-bundle" />

<Accordion title="バンドルを削除するとどうなりますか？">

<div id="see-also" />

<div id="page-404" />

<div id="faqs-what-happens-if-i-delete-a-bundle" />

#### よくある質問：バンドルを削除するとどうなりますか？

バンドルを削除すると、以下のようになります。

* AppsFlyerは、そのバンドルのアトリビューションを停止します。
* バンドルのデータは保持されます（完全に削除されるわけではありません）が、バンドル自体を復元してデータを閲覧することはできません。

  **理由：** 新しいバンドルには別のWeb Devキーが使用されるため、同じアプリを含めても元のバンドルは復元されません。

</Accordion>

<div id="why-are-certain-apps-not-available-for-me-to-add-to-a-bundle" />

<Accordion title="バンドルに追加できないアプリがあるのはなぜですか？">

* **管理者：** バンドルの作成時にアプリを選択できない場合は、そのアプリがAppsFlyerアカウントに追加されており、他のバンドルに含まれていないことを確認してください。
* **管理者以外のアカウントユーザー：** 追加するアプリへのアクセスに必要なロールと権限があるか、アカウント管理者に確認してください。

</Accordion>

<div id="page-404" />

<Accordion title="ブランドバンドルの表示や作成時に「We couldn't find that Page」というエラーが表示されるのはなぜですか？">

PBAを契約していない可能性があります。パッケージのアップグレードについて、担当CSMまたは[hello@appsflyer.com](mailto:hello@appsflyer.com)にお問い合わせください。

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/onboarding-guide-to-people-based-attribution">PBAの導入ガイド</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/people-based-attribution-pba-overview">PBAの利用開始</Anchor>

<div data-zendesk-anchors="about-brand-bundles=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HE0Y2A3A5W86YY44RWCTKM1Y=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HE0Y2A3AYAFFSPRSH2BQ00Z3=web%E3%82%A2%E3%83%97%E3%83%AA%E3%81%A8%E3%81%AF accessing-brand-bundles=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 h_01HE0Y2A3A7265NYM7GVBZVXEN=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9 managing-brand-bundles=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%81%AE%E7%AE%A1%E7%90%86 h_01HE0Y2A3A272QJ4ZQH7VXJWCC=%E3%83%96%E3%83%A9%E3%83%B3%E3%83%89%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%81%AE%E7%AE%A1%E7%90%86 h_01HE0Y2A3ATX4ZDYZSRQGSJ4G7=add-brand-bundle h_01HE0Y2A3AQC5MMNQA0AV34MZ3=%E9%87%8D%E8%A6%81 h_01HE0Y2A3ATN6DEQ2KHCGT6VPQ=web-event-settings h_01HE0Y2A3A76VBZ17W4P1D0K2A=inapp-event-settings h_01HE0Y2A3A7F2YEW2SK0PSXXE4=domain-exclusion faq=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HE0Y2A3AB24NCNPAYFC0J4YH=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01HE0Y2A3A5E816CYG2TMZ37DA=can-i-include-the-same-app-in-more-than-one-bundle h_01HE0Y2A3BENKY1AM51VM76TVS=can-i-add-or-remove-apps-after-creating-a-bundle h_01HE0Y2A3BK4JKMTND0JFCB179=how-do-i-add-or-remove-delete-apps-from-a-bundle h_01HE0Y2A3BKJTQZJXV49X32N1E=what-happens-if-i-delete-a-bundle faqs-what-happens-if-i-delete-a-bundle=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B%E3%81%A8%E3%81%A9%E3%81%86%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%81%8B h_01HE0Y2A3B276FV92EYBCZRA6C=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F%E3%83%90%E3%83%B3%E3%83%89%E3%83%AB%E3%82%92%E5%89%8A%E9%99%A4%E3%81%99%E3%82%8B%E3%81%A8%E3%81%A9%E3%81%86%E3%81%AA%E3%82%8A%E3%81%BE%E3%81%99%E3%81%8B h_01HE0Y2A3BEB2JG8CPSX3DA1V9=why-are-certain-apps-not-available-for-me-to-add-to-a-bundle h_01JTQF9DZZZ5JFN43Y5KJJV943=page-404 h_01HE0Y2KTXS06WHN57MQ91AD09=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
