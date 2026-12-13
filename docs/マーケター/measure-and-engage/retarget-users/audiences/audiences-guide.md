---
title: Audiencesガイド
metadata:
  keywords:
    - Audiences
    - Advertisers
    - Premium
    - Premium Feature
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2017-05-30T07:21:22Z'
  edited_at: '2026-11-18T18:31:24Z'
  id: 115002689186
  locale: ja
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/ja/articles/115002689186
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要：** AppsFlyer Audiencesでオーディエンスセグメントを作成し、パートナーネットワークに接続することで、ユーザー獲得やリマーケティングのキャンペーンの効率を高められます。

<Image align="center" alt="Intro_image.png" src="https://files.readme.io/645503f41e6a76c854c62236fc279be591849879790d02001eafc75f0d1a974a-30258966500753.png" />

<div id="audiences-basics" />

## Audiencesの基本

AppsFlyer Audiencesでは、オーディエンスセグメントを簡単に作成し、自社メディアと有料広告のチャネルに接続できます。対象に合わせたキャンペーンで、エンゲージメントと成果を高められます。キャンペーンの配信後は、Audiencesでパフォーマンス指標も確認できます。

オーディエンスとは、現在または過去のアプリユーザーのうち、設定した条件を満たすユーザーのグループです。個人の特徴、行動、アプリ内のアクティビティ、アトリビューション先、収益、地域、デバイスの種類などを条件にできます。

**ステップ1 ｜ AppsFlyerでオーディエンスを作成：** カスタムオーディエンスを一から作成する、インポートする、業界のベストプラクティスに基づくカスタマイズ可能な「おすすめオーディエンス」を使って作業時間を短縮する、といった方法があります。

**ステップ2 ｜ オーディエンスを接続：** 作成後、AppsFlyerからメディアパートナーに接続します。構成ユーザーの識別子が送信され、パートナーのシステムでもオーディエンスが作成されます。パートナーは、これらのユーザーだけに特定の広告を配信できます。オーディエンスは1日1回自動で更新され、パートナーに送信されます。 Amazon S3バケットなどの外部サービスにアップロードしたり、管理画面からCSVファイルで直接ダウンロードしたりすることもできます。

メディアパートナーへのオーディエンスデータのアップロードに必要な情報は、パートナー接続で指定します。アカウントやログイン情報を変えて、同じメディアパートナーに複数の接続を作成できます。 iOS 14.5のプライバシー要件やその他のユーザープライバシーへの配慮に対応するため、**アカウント単位とパートナー接続単位で、共有する識別子を完全に制御できます**。

<div id="audience-split-and-incrementality-testing" />

### オーディエンスの分割とIncrementalityテスト

<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementality</Anchor>のテストでは、A/Bテストでキャンペーンの実際の効果を計測します。マーケティングキャンペーンによって発生したコンバージョンと、キャンペーンがなくても発生したコンバージョンとの差である「増分効果」を正確に把握できます。 Audiencesでは、選択したメディアパートナーとコントロールグループにオーディエンスを分割する任意の機能で、テストの準備を行えます。Incrementalityのダッシュボードでキャンペーンの実際の価値を把握できます。

<div id="get-started" />

## 利用開始

以下の手順でAudiencesの利用を開始します。

|  | 手順 |
| --- | --- |
| 1 | AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。<br /><br />**注意：** Audiencesは有料の追加機能です。導入に関するサポートが必要な場合は、担当CSMに連絡するか、[hello@appsflyer.com](mailto:hello@appsflyer.com)宛てにご連絡ください。 |
| 2 | パートナーに共有するユーザー識別子の<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">ポリシー</Anchor>を、アカウント単位で設定します。 |
| 3 | 新しいオーディエンスを作成します。<ul><li>[カスタムオーディエンス](/docs/audiences-guide#create-a-custom-audience)：一から作成</li><li>[おすすめオーディエンス](/docs/audiences-guide#create-a-suggested-audience)：業界のベストプラクティスに基づく、カスタマイズ可能な既定のオーディエンス</li><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems">オーディエンスのインポート</Anchor>：BIやCRMなどの社内システムからインポート</li></ul> |
| 4 | 1つ以上のメディアパートナーにオーディエンスを接続します。 |
| 任意 | [パートナーとコントロールグループにオーディエンスを分割](/docs/audiences-guide#audience-split-and-control-groups) |
| 任意 | <Anchor target="_blank" href="/marketers/ja/docs/audiences-create-better-audiences-with-user-attribute-data">ユーザー属性のインポート</Anchor> |

<div id="create-and-manage-audiences" />

## オーディエンスの作成と管理

オーディエンスの作成・管理と、Incrementalityテストの設定方法を説明します。

<div id="create-a-custom-audience" />

<Accordion title="カスタムオーディエンスの作成">

カスタムオーディエンスでは、任意のルールセットとフィルターを使い、一から条件を定義します。

**カスタムオーディエンスを作成するには：**

1. AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。
2. ［**新しいオーディエンス**］をクリックします。
3. ［**カスタムオーディエンス**］を選択します。  
   ［**作成**］タブが表示されます。
4. 一意の［**オーディエンス名**］を入力します。  
   **注意：** オーディエンス名には、以下の特殊文字を使用できません(" ’ # % & * + / : ; `< = >` ? ( ) [ ] `{ }` \ | ~)
5. プラットフォームとして、**Android**または**iOS**を選択します。
6. [ユーザー識別子](/docs/audiences-guide#user-identifier-device-id-vs-customer-id)を選択します。
7. ［デフォルト］**デバイスID**：デバイスIDのみを使ってルールを評価します。
8. **カスタマーユーザーID（CUID）**：CUIDでデバイスをまとめてルールを評価します。有効なCUIDがデータに含まれることを確認してから使用してください。
9. ［**新しいルールセット**］を選択します。既存オーディエンスのユーザーを追加する場合は、［**既存のオーディエンス**］をクリックし、対象をリストから選択します。
10. UIの案内に従ってオーディエンスを作成します。ルールの選択肢については、[ルールセットについて](/docs/audiences-guide#ルールセットについて)を参照してください。
11. and、or、excludeの演算子でルールセットを組み合わせます。
12. 作成中は、右側のパネルの推定オーディエンスサイズとパートナー別のアップロードサイズが自動更新されます。
13. 定義が完了したら、［**次へ**］をクリックします。  
    ［**オーディエンス接続**］ウィンドウが表示されます。ここで[オーディエンスをメディアパートナーに接続](/docs/audiences-guide#connect-an-audience-to-media-partners)します。

<div id="notes" />

> 📘 **注意**
>
> * 同時に有効にできるカスタムオーディエンス・おすすめオーディエンスは、合計最大100件です。
> * 接続先のメディアパートナーのサイトに、オーディエンス名が表示される場合があります。名前に機密情報を含めないでください。

</Accordion>

<div id="create-a-suggested-audience" />

<Accordion title="おすすめオーディエンスの作成">

おすすめオーディエンスでは、**業界のベストプラクティスに基づく既定のセグメント**から、目的に合うものを探せます。オーディエンスを選択してカスタマイズし、パートナーネットワークに接続することで、対象を適切に絞ったキャンペーンを実施できます。

**獲得、活性化、エンゲージメント、収益化、業種別**のカテゴリに、30種類以上のオーディエンスが用意されています。すべて自由にカスタマイズし、必要なオーディエンスを作成できます。たとえば、以下のようなオーディエンスがあります。

* 広告クリックからインストールを促進
* 類似ユーザーの獲得
* 配信除外リスト
* 登録を促進
* 購入を促進
* 購入ユーザーの収益化
* ほかにも多数あります。

<div id="example-use-case" />

<div id="notes-1" />

> 📄 **使用例**
>
> 代表的な使用例を紹介します。アプリを利用中で、まだ購入していないユーザーに初回購入を促す場合を考えます。「購入を促進」のオーディエンスを選び、アプリ内購入とみなすイベントを指定してカスタマイズできます。その後パートナーに接続し、購入を促してアプリの購入ページに誘導するプロモーションキャンペーンを実施できます。
>
> <Image align="center" alt="Encourage_purchase_image_this_one.jpeg" src="https://files.readme.io/8b49590a0c97707bd4a0b151d30cc48183e15ffb13d2d4e9ee25d522de71846c-30259018203153.jpg" />

**おすすめオーディエンスを作成するには：**

1. AppsFlyerのサイドメニューで［**Engage**］＞［**Audiences**］を選択します。
2. ［**新しいオーディエンス**］をクリックします。
3. ［**おすすめオーディエンス**］を選択します。
4. アプリを選択します。
5. 各カテゴリから、目的に合ったオーディエンスを選択します。   
   **注意：** 一部のオーディエンスでは、条件を定義するために特定の<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-overview">アプリ内イベント</Anchor>を追加する必要があります。 AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/in-app-events-event-structure#定義済みのイベント名">定義済みイベント</Anchor>をすでにアプリで設定している場合は、自動的に選択されます。設定していない場合は、ドロップダウンから適切なカスタムイベントを選択してください。 <Image alt="Select_an_event__1_.jpeg" src="https://files.readme.io/b5055ca61791f15efc3a91f3f2d749e1df9e3f5e8b956b9167e186474de57ac4-30258966520721.jpg" width="419px" />
6. ［**選択してカスタマイズ**］をクリックします。
7. 一意の［**オーディエンス名**］を入力します。  
   **注意：** オーディエンス名には、以下の特殊文字を使用できません(" ’ # % & * + / : ; `< = >` ? ( ) [ ] `{ }` \ | ~)
8. プラットフォームとしてAndroidまたはiOSを選択します。
9. [ユーザー識別子](/docs/audiences-guide#user-identifier-device-id-vs-customer-id)を選択します。
   * ［デフォルト］**デバイスID**：デバイスIDのみを使ってルールを評価します。
   * **カスタマーユーザーID（CUID）**：CUIDでデバイスをまとめてルールを評価します。有効なCUIDがデータに含まれることを確認してから使用してください。
10. ルールセットを追加してさらにカスタマイズする場合は、［**+ フィルター**］をクリックして[ルールセット](/docs/audiences-guide#ルールセットについて)を追加できます。完了したら、［**次へ**］をクリックします。   
    ［**オーディエンス接続**］ウィンドウが表示されます。ここで[オーディエンスをメディアパートナーに接続](/docs/audiences-guide#connect-an-audience-to-media-partners)します。

<div id="notes-1" />

> 📘 **注意**
>
> * 同時に有効にできるカスタム・おすすめオーディエンスは、合計最大100件です。
> * 接続先のメディアパートナーのサイトに、オーディエンス名が表示される場合があります。名前に機密情報を含めないでください。

</Accordion>

<div id="import-an-audience" />

<Accordion title="オーディエンスのインポート">

BIやCRMなどの社内システムで定義した<Anchor target="_blank" href="/marketers/ja/docs/audiences-import-audience-segments-from-internal-systems">オーディエンスセグメントをインポート</Anchor>し、すべてのセグメントと広告パートナーの接続をAppsFlyerで一元的に管理・維持できます。識別子のマッチングやデータ補完、接続先のキャンペーン指標など、Audiencesの機能も活用できます。

</Accordion>

<div id="connect-an-audience-to-media-partners" />

<Accordion title="メディアパートナーへのオーディエンスの接続">

定義したオーディエンスを、次にメディアパートナーに接続します。

**オーディエンスをメディアパートナーに接続するには：**

1. ［**作成**］ページで新しいオーディエンスを定義した後、［**次へ**］をクリックします。 ［**オーディエンス接続**］ウィンドウが表示されます。
2. ［**+ パートナー接続**］をクリックし、以下のいずれかを行います。
   * **新しい接続を追加する場合**は、［**+ パートナー接続を追加**］をクリックします（詳細は、後述の[新しい接続の作成](/docs/audiences-guide#create-a-new-connection)を参照）。
   * **既存の接続から選択する場合：**
     1. パートナー接続を検索します。
     2. 既存の接続を1つ以上選択します。
     3. ［**保存**］をクリックします。  
        オーディエンス接続ウィンドウが開きます。
     4. ［任意］[パートナーとコントロールグループへのオーディエンスの分割](/docs/audiences-guide#audience-split-and-control-groups)
     5. ［任意］[分割したグループをS3にコピー](/docs/audiences-guide#audience-split-and-control-groups)。
3. ［**保存**］をクリックします。  
   接続後、オーディエンスは日次で更新され、パートナーに送信されます。

</Accordion>

<div id="user-identifier-device-id-vs-customer-id" />

<Accordion title="ユーザー識別子 ｜ デバイスIDとカスタマーユーザーIDの違い">

オーディエンスのルールは、アプリユーザーの識別子を基に評価します。以下から選択します。

* ［デフォルト］**デバイスID：** デバイスID（GAIDまたはIDFA/IDFV）でルールセットを満たすか判定します。条件を満たす場合、そのデバイスIDをオーディエンスリストに追加します。**注意：** デバイスIDをパートナーに共有するのは、ユーザー識別子の共有ポリシーで許可されている場合のみです。
* <Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid">**カスタマーユーザーID（CUID）**</Anchor>：
  * 同じCUIDに紐付くすべてのデバイスIDをまとめ、ルールセットを満たすか判定します。グループが条件を満たす場合、グループ内のデバイスIDをオーディエンスに追加します。**注意**：CUID自体はオーディエンスリストに含まれず、メディアパートナーに送信されません。
  * CUIDの実装に関する注意事項：
    * 有効なCUIDがデータに含まれていることを確認してください。
    * CUIDのないアプリユーザー（デバイス）は対象外です。
    * デバイスIDがCUIDに紐付くと、ユーザーの過去のオーディエンスデータも遡って更新され、それ以降のオーディエンス作成に使用されます。**注意**：ローデータは変更されません。
    * 1つのデバイスIDに異なる2つのCUIDが紐付いている場合は、最後に紐付いたCUIDを使用します。
    * CUIDを識別子に使用する場合、関連デバイスとの完全な紐付けとデバイス識別子（GAID、IDFA）によるデータ補完を行うには、インストール時にAppsFlyerがCUIDの関連付け情報を受信している必要があります。インストール後のイベントだけで送信しても不十分です。<Anchor target="_blank" href="/marketers/ja/docs/customer-user-id-field-cuid#cuidの設定">詳細はこちら</Anchor>

<Image align="center" alt="CuidExaplainded_us-en.jpg" src="https://files.readme.io/d40309ab2fd34a4862b9c089ac2fade2f5642973fc4d4977da66f1ee6bf1e390-30258966523921.jpg" width="387px" />

<div id="example-device-id-vs-cuid" />

> 📄 **例 ｜ デバイスIDとCUIDの違い**
>
> 5米ドルを超える金額を使ったユーザーのオーディエンス
>
>
>
> | 広告  <br />ID | CUID | 購入金額（米ドル） |
> | --- | --- | --- |
> | A | 99 | 1 |
> | A | 99 | 2 |
> | B | 77 | 1 |
> | B | 77 | 5 |
> | C | 99 | 3 |
> | D | なし | 50 |
>
>
>
> | ルールの評価に使用する識別子 | オーディエンスに含まれるデバイスID | 説明 |
> | --- | --- | --- |
> | デバイスID | B, D | AとCは対象外。利用額が5米ドル未満のため |
> | CUID | A, B, C | * AとCは同じCUID（99）を持ち、合計利用額は6米ドル。<br />* DはCUIDがないため対象外 |
>
>
>
> **<span id="h_01K0PAQ4SFXBK0TZ3MH07PWN4A"></span>注意**
>
> 上記の例のように、CUIDでまとめたデバイスIDの利用額を合算する方法は、スコアなどのほかの数値属性にも適用されます。



</Accordion>

<div id="audience-split-and-control-groups" />

<Accordion title="オーディエンスの分割とコントロールグループ">

オーディエンスをパートナーとコントロールグループに分割するトグルを使うと、A/Bテストや<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementality計測</Anchor>の準備を簡単に行い、キャンペーンの効果を把握できます。有効にすると、選択したパートナーとコントロールグループにランダムに分割します。コントロールグループは、パートナーに送信しないユーザーのグループで、Incrementality計測に必須です。配分率は自由に調整でき、オーディエンスごとに分割を無効化・再有効化できます。

| 機能 | 説明 |
| --- | --- |
| オーディエンスの分割 | <ul><li>選択したパートナーとコントロールグループに、オーディエンスをランダムに分割します。 **Incrementalityの契約者はデフォルトで有効**になっており、いつでも簡単に無効化・再有効化できます。</li><li>A/BテストやIncrementality計測など、さまざまな目的で分割できます。</li><li>**注意：** 既存のパートナー間の配分を変更すると、オーディエンス全体が再配分されます。 A/Bテストの妥当性に悪影響が生じる可能性があり、実行中のIncrementality実験は終了し、新しい実験として再開されます。</li></ul> |
| コントロールグループ | オーディエンスの一部を、どのパートナーにも送信しないコントロールグループとして確保します。<ul><li>A/Bテストや、マーケティングキャンペーンの増分効果の計測に使用します。</li><li>有効なコントロールグループには、オーディエンスの15%以上を推奨します。</li><li>Incrementality実験に必要な最小配分率は1%です。</li></ul> |
| 分割リストのコピーをS3バケットに送信 | 分割したオーディエンスリストとコントロールグループのCSVファイルを、Amazon S3バケットに送信できます。<ul><li>**注意**：Amazon S3を接続先のパートナーとして設定する方法とは異なります。</li><li>オーディエンスリストはCSVファイルでダウンロードできます。たとえば、AppsFlyerに連携していないパートナーへの送信にCSVファイルを使用できます。</li></ul> |

**オーディエンスの分割や、ほかのパートナー関連の操作を行うには：**

1. AppsFlyerの左側メニューで［**Engage**］＞［**Audiences**］に移動します。
2. ［**Audiences**］タブでオーディエンスを選択します。
3. ［**接続**］タブに移動します。  
   ![audience_split_1200px.png](https://files.readme.io/1a9decaea5f77ec36c111a132c12733cfa44bb1e87c6515e71843e6c7fcabfee-46335667595281.png) 現在の設定が表示されます。
   * 右上のパネルには、すべてのパートナーを合計した推定オーディエンスサイズとアップロードサイズが表示されます。
   * 右下には、以下の情報が可視化されます。
     * パートナー別の推定アップロードサイズ
     * パートナー間の重複（分割していないオーディエンスの場合）
4. 以下の操作を行えます。

<Table>
  <thead>
    <tr>
      <th>
        操作
      </th>
      <th>
        手順
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="split-an-audience-between-partners-and-control-group"></span>
        パートナーとコントロールグループへのオーディエンスの分割
      </td>
      <td>
        1. ［**オーディエンスを分割／増分効果を計測**］トグルが有効になっていることを確認します。
           * コントロールグループと各パートナーの配分率の合計は、100%である必要があります。
           * コントロールグループを含めない場合は、0%を割り当てます。
           * 接続したすべてのパートナーに配分が必要です。パートナーには0%を割り当てないでください。
           * 下にスクロールすると、配分率の合計を確認できます。
        2. 以下の配分率を入力します。
           * **コントロールグループ：** 15%以上を推奨します。
           * 接続ごとに配分率を入力します。
           * 下にスクロールし、配分率の合計が100%であることを確認します。
           * ［**分割を保存**］をクリックします。
           * ［**保存**］をクリックします。
      </td>
    </tr>
    <tr>
      <td><span id="copy-split-groups-to-s3"></span>
        分割したグループをS3にコピー
      </td>
      <td>
        **分割したオーディエンスリストのコピーをS3バケットに送信するには：**

        1. ［**分割したグループをS3にコピー**］をクリックします。
        2. 接続を選択します。
        3. ［**保存**］をクリックします。

        以下のディレクトリ・ファイル名の構造で送信します。

        * **ディレクトリ**：

          ```
           \YYYY-MM-DD\audienceID_audienceName_timestamp\
          ```
        * **ファイル名**：パートナー名またはコントロールグループ名  
          注意：パートナーへの接続に失敗してアップロードされなかった場合、パートナー名に**failed**を付加します（例：*partner\_name\_failed.csv*）。
      </td>
    </tr>
    <tr>
      <td><span id="create-and-add-a-new-connection"></span>
        新しい接続の作成と追加
      </td>
      <td>
        **新しい接続を作成するには：**

        1. ［**パートナー接続**を**追加**］をクリックします。
        2. 接続名を入力します。
        3. パートナーを選択します。
        4. UIの案内に従って操作を完了します。
        5. ［**パートナー接続を追加**］をクリックします。
      </td>
    </tr>
    <tr>
      <td><span id="add-or-remove-an-existing-connection"></span>
        既存の接続の追加と削除
      </td>
      <td>
        **既存の接続を削除・追加するには：**

        1. パートナー接続にカーソルを合わせます。
        2. 削除アイコンをクリックします。
        3. ［**保存**］をクリックします。
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="manage-audiences" />

<Accordion title="オーディエンスの管理">

**Audiencesの管理画面でオーディエンスを管理するには：**

1. AppsFlyerの左側メニューで［**Engage**］＞［**Audiences**］に移動します。
2. 以下の操作を行えます。

| 選択肢 | 説明 |
| --- | --- |
| <span id="create-a-new-audience"></span>新しいオーディエンスの作成 | 新しいオーディエンスの作成 |
| <span id="change-audience-settings"></span>オーディエンス設定の変更 | ［**オーディエンス名**］をクリックし、以下の操作を行います。<ul><li>［**作成**］タブ：ルールセットの確認と変更。</li><li>［**接続**］タブ：オーディエンスの分割とコントロールグループの設定。</li></ul> |
| <span id="actions"></span>操作 | Audiencesのメインページでオーディエンスにカーソルを合わせると、右側に<Image alt="3_dots_icon.png" src="https://files.readme.io/a43c9bec16ef919203a2535aee8aa1f284fb3db7851d5e61245163fe2d8b08cb-22469580700177.png" width="7px" />アイコンが表示されます。このメニューでは、以下を行えます。<ul><li>**履歴を表示**：オーディエンスサイズやパートナーへの配分を含む、アップロード履歴を表示します。</li><li>**今すぐアップロード**：接続したパートナーに送信します。</li><li>**CSVでダウンロード**：<ul><li>選択した識別子を含むオーディエンスリストを、CSVファイルとして生成・ダウンロードします。<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">ユーザー識別子の共有ポリシー</Anchor>に適合するデータのみダウンロードされます。</li><li>パートナーごとに1つのファイルを生成します。</li><li>ファイルはオーディエンスの計算後にダウンロードされます。作成・変更後、計算に時間がかかる場合があります。</li><li>ダウンロードファイルは最大500万レコードです。それを超える場合は、<Anchor target="_blank" href="/marketers/ja/docs/audiences-partner-connections#amazon-s3">S3バケット</Anchor>に送信してください。</li><li>日次で更新され、最新に保たれるのは、パートナーネットワークに接続したオーディエンスのみです。接続していない場合、作成日以降は更新されません。最新情報をダウンロードするには、オーディエンスを複製して再作成し（後述）、複製したものからCSVをダウンロードできます。</li></ul></li><li>**複製**：<ul><li>オーディエンスの定義をコピーします。</li><li>複製時は、一意の名前を付けてください。</li><li>［任意］複製時に、接続済みのパートナーを削除できます。</li></ul></li><li>**今すぐ計算**：［インポートオーディエンス用］構成ユーザー数を再計算します。サイズが正しく見えない場合など、必要に応じて更新に使用してください。</li><li>**<span id="pause"></span>一時停止：**</li></ul><ul><li>一時停止すると無効になり、計算や接続先へのアップロードが停止します。過去3年間の既存のオーディエンスデータは保持されます。</li><li>使わないオーディエンスを一時停止することで、有効なオーディエンス数を上限内に保てます。同時に有効にできるのは、カスタム・おすすめオーディエンスが合計最大100件、インポートオーディエンスが最大500件です。</li></ul>**一時停止するには：**<ol><li>メインページでオーディエンスにカーソルを合わせると、右側に<Image alt="3 dots icon.png" src="https://files.readme.io/a43c9bec16ef919203a2535aee8aa1f284fb3db7851d5e61245163fe2d8b08cb-22469580700177.png" width="7px" />（操作メニュー）アイコンが表示されます。</li></ol>![Actions menu.jpg](https://files.readme.io/d7ad8445c7e886ef4669155391419c9bb5538552f9a0bc1dabaa85a4ad819a1e-46335625065873.jpg)<ol><li>アイコンをクリックし、［**一時停止**］を選択します。</li></ol>オーディエンスが一時停止されます。<br /><br />複数のオーディエンスにチェックを入れ、右上に表示される［**一時停止**］をクリックすると、一括で停止できます。<ul><li>**削除：** オーディエンスを完全に削除します。</li></ul> |
| <span id="bulk-actions"></span>一括操作 | 複数のオーディエンスに同じ操作を実行します。 2つ以上のオーディエンスを選択し、以下の一括操作から選択します。<ul><li>**今すぐアップロード**</li><li>**オーディエンスの重複を表示**：選択したオーディエンス間の重複を表示します。</li><li>**削除**</li></ul> |

</Accordion>

<div id="all-about-rulesets" />

## ルールセットについて

ルールセットでオーディエンスを定義する方法を説明します。

<div id="audience-segmentation-rulesets" />

<Accordion title="オーディエンスのセグメント化ルールセット">

<Image align="center" alt="audience_segmentation_rulesets.jpg" src="https://files.readme.io/4407da232d372a98afcd30df3a832f6ef38bb55a6b02640587f44c7501b014f2-46335625066897.jpg" />

* 1つ以上のルールを組み合わせ、ユーザーを細かく絞り込みます。
* and、or、excludeの演算子でルールセットを組み合わせます。
* ルールを追加・組み合わせると、推定オーディエンスサイズがリアルタイムで表示されます。
* <Image alt="duplicate_icon.png" src="https://files.readme.io/c4e2321280c4141e70c499adc92837d663fd29942b1c88532c6f2f3327efc400-46335667603729.png" width="17px" />アイコンをクリックすると、ルールセットを複製できます。
* 複数のルールセットを使用する場合は、重複を可視化した表示で各セグメントの関係を確認できます。
* ルールの評価に使用する[ユーザー識別子](/docs/audiences-guide#user-identifier-device-id-vs-customer-id)は、デバイスID（デフォルト）またはカスタマーユーザーID（CUID）です。

以下に、さまざまなシナリオでのルールセットの設定例を示します。

</Accordion>

<div id="ruleset-examples" />

<Accordion title="ルールセットの例">

<div id="example-location-based-rule" />

> 📄 **例 ｜ 地域に基づくルール**
>
> 過去1か月間にアプリをアンインストールした、ニューヨークのユーザー
>
> <Image align="center" alt="example_location_based_rule.jpg" src="https://files.readme.io/7ee7e2b9e8f06dc47c93148767fd67d87855a05cd09ba06f2dd2c0ea9dc29607-46335625068817.jpg" />

<div id="example-user-attributes-based-rule" />

> 📄 **例 ｜ ユーザー属性に基づくルール**
>
> 過去7日間に1回以上アプリを起動し、好きな武器が剣のユーザー。
>
> <Image align="center" alt="example_user_attributes_based_rule.jpg" src="https://files.readme.io/8ab97cdccd2a1b33b671b1f686ca642306197ccf5151ca2ba9836db8ca496d03-46335625073809.jpg" />

<div id="example-revenue" />

> 📄 **例 ｜ 収益**
>
> 過去7日間にアプリをインストールし、1米ドルを使ったユーザー
>
> <Image align="center" alt="example_revenue.jpg" src="https://files.readme.io/d7768bec78ff5981639da4e1c8e1a3121961464c0a5932bf8f542f27979358a8-46335625074833.jpg" />

<div id="example-owned-media-filter" />

> 📄 **例 ｜ 自社メディアのフィルター**
>
> ソーシャルメディア（有料広告を除く）、SMS、メール、紹介、Web、QRコードなど、特定の自社メディアの成果として計測されたユーザーを対象に、オーディエンスを作成できます。メディアソース、キャンペーン、広告セット、個別の広告など、対象とする単位も選択できます。
>
> 以下は、過去7日間に1回以上アプリを起動し、特定のメールキャンペーンと広告セット・広告の成果としてインストールが計測されたユーザーの例です。
>
> <Image align="center" alt="Owned_media_example.jpg" src="https://files.readme.io/4b9c076f5299f4f59524a7f816964f4db2c8edd73690aa899e34fcac0d145628-46335667611409.jpg" />
>
> 自社メディアや有料広告で個別のメッセージを届けてリエンゲージメントを促すほか、無関係な広告や不要な広告の表示を防ぐ配信除外リストとしても使用できます。

<div id="example-remarketing" />

> 📄 **例 ｜ リマーケティング**
>
> クリックと広告視聴を活用し、効果的にリマーケティングを行います。これらのユーザーのコンバージョンには、追加の働きかけや簡単なリマインドが必要です。コンバージョンの可能性が高いため、新しいセグメントへの広告より、リマーケティングのほうが大幅に高い成果につながる場合があります。収集したクリックとインプレッションのデータを使い、リマーケティング対象を正確に絞り込みます。
>
> 過去2日間に広告をクリックしたものの、インストールしなかった見込みユーザーのオーディエンスを作成します。
>
> <Image align="center" alt="example_remarketing.jpg" src="https://files.readme.io/715c42d56c0deffdb4d28acd213f4a5da62de75bbcd6834a927b9226d2fea43e-46335667613329.jpg" />
>
> これらのユーザーは、最近アプリに興味を持って広告をクリックしたものの、何らかの理由でインストールしなかったか、インストール後に起動しなかったユーザーです。インストールを促すリマインドだけで十分なユーザーもいます。一方、アプリの画面や機能をさらに見てからコンバージョンに至るユーザーもいます。そのため、新規オーディエンス向けの主なクリエイティブとは別のものを、クリック後にインストールしなかったオーディエンスに使用すると効果的な場合があります。

</Accordion>

<div id="ruleset-filters" />

<Accordion title="ルールセットのフィルター">

* ルールセットは、1つ以上のルールで構成されます。
* イベント、収益、地域、アトリビューション、ユーザー属性、デバイス、自社メディアなどのカテゴリがあります。
* 各ルールのパラメータと設定を、以下の表に示します。

<table><tbody><tr><td colspan="3"><h4><span id="events"></span>イベント</h4><p><img alt="engagement_filter_with_A___B.jpg" src="https://files.readme.io/ea3063532ff666f6d8a0f90d55c86007d8a54b25017d93ed7bc19e0d727d9193-46335625077777.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>広告を視聴した</li><li>広告をクリックした</li><li>アプリをインストールした</li><li>アプリをインストールしなかった</li><li>アプリを起動した</li><li>アプリを起動しなかった</li><li>アプリをアンインストールした </li></ul></td><td colspan="2"><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><p>期間と頻度 </p></td></tr><tr><td colspan="3"><h4><span id="in-app-events"></span><span id="inapp-events"></span>アプリ内イベント</h4><p><img alt="in-app_event_filter.jpg" src="https://files.readme.io/1bb8a78b3c64ab8e0d01c1e2be63e9bdd00b2be2396335b3a01289b0b0837593-46335625078929.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>イベントを実行した［<em>イベント名</em>］</li><li>イベントを実行しなかった［<em>イベント名］</em> </li></ul></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><p>期間と頻度 </p></td><td><p><img alt="C.jpg" src="https://files.readme.io/9008324dc6fae630fd64a13e0cae65107f966d905c951151b1f908617bd4933c-46335625079441.jpg"/></p><p>イベント属性と値：</p><ul><li>等しい</li><li>等しくない</li><li>より大きい</li><li>より小さい</li><li><a href="./audiences-guide#contains-does-not-contain-logic">含む</a></li><li><a href="./audiences-guide#contains-does-not-contain-logic">含まない</a></li></ul></td></tr><tr><td colspan="3"><p><br /><br /><strong><span id="h_01K5EHGKDPWS16HP9Q7KX9JXFY"></span>アプリ内イベントの注意事項</strong><br /></p><ul><li>アプリ内イベントのリストは<a href="./about-data-freshness-and-timezone-support#日次処理" target="_blank">日次で更新</a>されます。 </li><li>［<strong>イベントを実行した</strong>］を選択し、そのイベントに属性が紐付いている場合は、属性値で絞り込めます。 </li><li><p>デフォルトでは、アプリ内イベントの各属性に使用できる値は最大100種類です。たとえば、イベントが「purchase」、属性が「content-type」の場合、コンテンツの種類は100種類以下に限られます。ただし、数値の場合、値の種類数に上限はありません。<br/>リストにないアプリ内イベント属性（パラメータ）と値は、［<strong>イベント属性を追加</strong>］＞［<strong>項目を追加</strong>］をクリックして手動追加できます。<br/> </p><p><strong><img alt="Add_item.jpg" src="https://files.readme.io/00d62c7edfa556c3ecb50842003fb64ecde848413f1b81fd100f3da7257bc38e-46335625079825.jpg"/></strong></p></li><li>手動追加するイベント項目は、必ず文字列（テキスト）で入力してください。数値は手動追加しないでください。正しく動作しません。</li><li>項目を手動追加すると、「推定オーディエンスサイズ」が正確に反映されない場合があります。 <br/>リストに100種類を超える属性・値を表示する必要がある場合は、担当CSMまたはhello@appsflyer.comにご連絡ください。</li></ul><h4><span id="contains--does-not-contain-logic"></span><strong>「<span id="contains-does-not-contain-logic"></span>含む」「含まない」の判定：</strong></h4><p><strong>含む：</strong>イベントの属性値に指定した単語が含まれるユーザーに一致します。部分一致で、大文字と小文字を区別しません。たとえば、キーワード「bag」は「handbag」や「Bag」などの属性値に一致します。</p><p><strong>含まない：</strong>イベントの属性値に指定した単語が含まれないユーザーに一致します。こちらも部分一致で、大文字と小文字を区別しません。</p><p><br /><br /><strong>「<span id="h_01K5EH9WVTEX56980MCR81ZAHH"></span>含む」の判定に関する注意事項</strong><br /></p><ul><li>キーワードの最小文字数は2文字です。</li><li>ルールで指定できるキーワードは、AND条件ごとに1つです。</li><li>数値属性や、特殊文字のみの属性には対応していません。</li><li>アクセント付き文字やラテン文字以外の文字（é、ü、韓国語の文字など）を含む、多言語に対応しています。</li><li>「含む」「含まない」を使用する場合、推定オーディエンスサイズと推定アップロードサイズは利用できません。 </li></ul></td></tr><tr><td colspan="3"><h4><span id="revenue::3358edf4"></span>収益</h4><p><img alt="revenue_filter.jpg" src="https://files.readme.io/e896abde88511e5675074d5e4d995ed810637be8327c7c157ddf65668839fd4a-46335625080209.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>アプリ内購入の合計収益</li><li>広告の合計収益</li><li>合計収益 </li></ul></td><td colspan="2"><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>等しい</li><li>より大きい</li><li>より小さい </li></ul><p><strong>定義：</strong></p><ul><li> <strong>アプリ内購入の合計収益：</strong>特定のデバイス・CUIDについて、<code>af_revenue</code>パラメータで送信したすべてのイベントの金額の合計</li><li> <strong>広告の合計収益：</strong>特定のデバイス・CUIDがもたらした広告収益の合計</li><li> <strong>合計収益：</strong>アプリ内購入の合計収益＋広告の合計収益</li></ul><p><strong>注意：</strong></p><ul><li>［<strong>広告の合計収益</strong>］と［<strong>合計収益</strong>］のフィルターを使用するには、AppsFlyerアカウントで<a href="./roi360-guide-ad-revenue-attribution" target="_blank">広告収益アトリビューション</a>を実装する必要があります。</li><li>収益のフィルターは、すべてUSDで計測します。</li></ul></td></tr><tr><td colspan="3"><h4><span id="geo"></span>地域</h4><p><img alt="location_filter.jpg" src="https://files.readme.io/62f6144d23ef23070e2d6d8891a420691633a466d1b8d76365b4d82f40c725c6-46335625081361.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>所在地 </li></ul></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>等しい</li><li>等しくない</li></ul></td><td><p><img alt="C.jpg" src="https://files.readme.io/9008324dc6fae630fd64a13e0cae65107f966d905c951151b1f908617bd4933c-46335625079441.jpg"/></p><p><strong>所在地の選択肢</strong></p><ul><li>国</li><li>州・都道府県</li><li>市区町村</li></ul></td></tr><tr><td colspan="3"><p><strong>所在地に関する注意事項：</strong></p><ul><li>複数の国を選択すると、州・都道府県は選択できません。</li><li>複数の州・都道府県を選択した場合、市区町村を選択できます。</li></ul></td></tr><tr><td colspan="3"><h4><span id="owned-media"></span>自社メディア</h4><p><img alt="doctored_owned_media_image_with_app_specified__final_version_.jpg" src="https://files.readme.io/0d15fa734e11164e6e525e26c66291c52144586c8c35dad77a71e471cbf3326d-46335667621649.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>自社メディアのメディアソース</li><li>自社メディアのキャンペーン</li><li>自社メディアの広告セット</li><li>自社メディアの広告</li></ul></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>等しい</li><li>等しくない</li></ul></td><td><p><img alt="C.jpg" src="https://files.readme.io/9008324dc6fae630fd64a13e0cae65107f966d905c951151b1f908617bd4933c-46335625079441.jpg"/></p><p>値の例：</p><ul><li>メール</li><li>SMS</li><li>Web</li><li>ソーシャルメディア（有料広告を除く）</li><li>QRコード</li><li>紹介</li><li>特定のメディアのキャンペーン、広告セット、広告</li></ul></td></tr><tr><td colspan="3"><p>特定の自社メディアの成果として計測されたユーザーを対象に、オーディエンスを作成できます。自社メディアのメディアソース、キャンペーン、広告セット、個別の広告など、対象とする単位も選択できます。</p><p>自社メディアや有料広告で個別のメッセージを届けてリエンゲージメントを促すほか、ユーザー獲得やリエンゲージメントのキャンペーンで、無関係・不要な広告の表示を防ぐ配信除外リストとしても使用できます。</p></td></tr><tr><td colspan="3"><h4><span id="device"></span>デバイス</h4><p><img alt="device_filter.jpg" src="https://files.readme.io/184cd84f83b94c38f53ca5a9ef67a4f2c6ad8f8a78d832f6c7979a2c88f61cb5-46335667623441.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>デバイスのブランド</li><li>デバイスのモデル</li><li>アプリのバージョン</li><li>OSのバージョン</li><li>通信事業者</li></ul></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>等しい</li><li>等しくない </li></ul></td><td> <img alt="C.jpg" src="https://files.readme.io/9008324dc6fae630fd64a13e0cae65107f966d905c951151b1f908617bd4933c-46335625079441.jpg"/> 選択した値</td></tr><tr><td colspan="3"><h4><span id="attribution"></span>アトリビューション</h4><p><img alt="Attribution_filter.jpg" src="https://files.readme.io/c7aee01564562bc7d468d6b2bd59ff3d26a028d19382dfdbc35c3fe700f214e7-46335625087249.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><ul><li>オーガニック</li><li>リターゲティング</li></ul></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>False</li><li>True</li></ul></td><td> </td></tr><tr><td colspan="3"><h4><a href="./audiences-create-better-audiences-with-user-attribute-data" target="_blank"><span id="user-attributes"></span>ユーザー属性</a></h4><p><img alt="user_attribute_filter.jpg" src="https://files.readme.io/add34f52509bf733f10364691e32ab88331a1caee4bbc4627fb665ec3826422d-46335625088145.jpg"/></p></td></tr><tr><td><p><img alt="A_.jpg" src="https://files.readme.io/5fbc4d182835a4896c37fc8e1fd06f2844420a2c5a8de00e62d4a145f38c8559-46335625078033.jpg"/></p><p>ユーザー属性名</p></td><td><p><img alt="B.jpg" src="https://files.readme.io/4b530dbfc66cf23e14e4045804ce9f7e97f63993adbd9a745fbea4c969cac041-46335667616017.jpg"/></p><ul><li>文字列型<ul><li>等しい</li><li>等しくない</li></ul></li><li>数値型<ul><li>等しい</li><li>より大きい</li><li>より小さい</li></ul></li></ul></td><td><p><img alt="C.jpg" src="https://files.readme.io/9008324dc6fae630fd64a13e0cae65107f966d905c951151b1f908617bd4933c-46335625079441.jpg"/><br/>文字列：値を選択</p><p>数値：値を入力</p></td></tr></tbody></table>

</Accordion>

<div id="combine-rulesets" />

<Accordion title="ルールセットの組み合わせ">

**ルールセットと既存のオーディエンスを組み合わせるには：**

1. ［**Engage**］＞［**Audiences**］に移動します。
2. ［**オーディエンスを追加**］をクリックします。  
   ［**作成**］タブが表示されます。
3. 一意の［**オーディエンス名**］を入力します。
4. プラットフォームとして、**Android**または**iOS**を選択します。
5. ［任意］［**詳細設定**］で[ユーザー識別子](/docs/audiences-guide#user-identifier-device-id-vs-customer-id)を選択します。
   * ［デフォルト］**デバイスID**：デバイスIDのみを使ってルールを評価します。
   * **カスタマーユーザーID**：CUIDでデバイスをまとめてルールを評価します。有効なCUIDがデータに含まれることを確認してから使用してください。
6. ［**既存のオーディエンス**］をクリックし、対象を選択します。
7. and、or、excludeの演算子から選択します。

**制限事項：**

* 既存のオーディエンスと新しいオーディエンスは、iOSやAndroidなど、同じプラットフォームである必要があります。
* 別の既存オーディエンスを基に作成したオーディエンスは使用できません。
* インポートオーディエンスは使用できません。

</Accordion>

<div id="create-and-manage-partner-connections" />

## パートナー接続の作成と管理

メディアパートナーへの接続の作成・管理方法を説明します。

<div id="create-a-new-connection" />

<Accordion title="新しい接続の作成">

［**接続**］タブには、すべてのパートナー接続と各ステータスが表示されます。メディアパートナーへのオーディエンスデータのアップロードに必要な情報は、パートナー接続で指定します。アカウントやログイン情報を変えて、同じメディアパートナーに複数の接続を作成できます。

**新しい接続を作成するには：**

1. ［**Engage**］＞［**Audiences＞接続**］に移動します。
2. ［**+ 新しい接続**］をクリックします。  

   **注意：** オーディエンスの作成画面から新しい接続を作成する場合は、［**オーディエンス接続の管理**］ウィンドウで［**+ パートナー接続を追加**］をクリックします。
3. ［**パートナー名**］を選択します。
4. ［**接続名**］を入力します。  

   **注意：** ほかの接続を作成した際に使っていない、新しい名前が必要です。
5. パートナーに必要な項目やログイン情報を入力します。一部のパートナーには、<Anchor target="_blank" href="/marketers/ja/docs/audiences-partner-connections">詳しい接続手順が用意されています。</Anchor>   

   **注意：** 認証情報は一意である必要があります。接続の重複を防ぐため、ほかのパートナー接続で使用済みの認証情報では、新しい接続を作成できません。
6. このパートナーへの共有を許可するユーザー識別子を選択します。
   * 対応する識別子はパートナーによって異なります。選択したパートナーが対応する識別子のみ、リストに表示されます。
   * <Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">アカウント単位のユーザー識別子の共有ポリシー</Anchor>に適合する識別子のみアップロードします。アカウントのポリシーで許可していない識別子を選択すると、警告メッセージが表示されます。  
     <Image align="center" alt="doctored_connection_image.jpg" src="https://files.readme.io/5de138c4a2c2a3f26bebc6bd14d9703408a986dc4f8c53235d4be337784603af-46335625091345.jpg" />
7. ［**保存］をクリックします。**

</Accordion>

<div id="manage-connections" />

<Accordion title="接続の管理">

**既存の接続を管理するには：**

1. パートナーを選択します。
2. 接続を選択します。![Edit_connection_screen.jpg](https://files.readme.io/8c13e9dc04e98ca959b9ca250ff4954079d71e4ccd4cb2047f9037f31def0aeb-46335625091729.jpg)
3. 以下の操作を行えます。

| 選択肢 | 手順 |
| --- | --- |
| <span id="change-the-connection-name"></span>接続名の変更 | **接続名を変更するには、**［**接続名**］を直接編集します。 |
| <span id="reconnect"></span>再接続 | **再接続するには：**<ol><li>ステータスが有効でない場合は、［**再接続**］をクリックします。</li><li>UIの案内に従い、接続の認証情報を更新するか、パートナーにログインして再認証します。</li></ol> |
| <span id="modify-user-identifiers"></span>ユーザー識別子の変更 | <strong>ユーザー識別子を変更するには、</strong>このパートナーへの共有を許可する識別子のチェックをオン・オフにします。 <Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">アカウント単位のユーザー識別子の共有ポリシー</Anchor>に適合する識別子のみアップロードします。 |
| <span id="delete-connection"></span>接続の削除 | **接続を削除するには：**<ol><li>接続中のオーディエンスがある場合は、以下の手順で外します。<ol><li>オーディエンスを選択します。</li><li>新しいタブでオーディエンスの接続タブが開きます。</li><li>接続を外します。</li><li>タブを閉じます。</li></ol></li><li>この接続を使用するオーディエンスがなくなるまで繰り返します。</li><li>［**接続を削除**］をクリックします。</li></ol> |

</Accordion>

<div id="dashboard-and-metrics" />

## ダッシュボードと指標

管理画面の機能とキャンペーン指標を説明します。

<div id="audiences-dashboard" />

<Accordion title="Audiencesの管理画面">

<Image align="center" alt="new_dashboard_image_doctored.jpg" src="https://files.readme.io/98da5fffae48c7fafd48d45444085fb9bce804e2f03690994a23699604e0367e-46335625092369.jpg" />

| 列 | 説明 |
| --- | --- |
| <span id="audience-name"></span>オーディエンス名 | オーディエンス名 |
| <span id="size"></span>サイズ | オーディエンスの条件を満たすすべてのユーザー |
| <span id="upload-size"></span>アップロードサイズ | アカウント単位の<Anchor target="_blank" href="/marketers/ja/docs/audiences-user-identifier-policy">ユーザー識別子の共有ポリシー</Anchor>と、接続先のパートナー接続で選択した識別子を適用した後の、アップロード可能なオーディエンスサイズ。<br /><br />**注意：** パートナー側の実際のサイズは、以下などの理由で異なる場合があります。<ul><li>パートナー側のマッチング処理。</li><li>iOSのアップロードサイズは、IDFVを基に補完したセグメント数を表すため、重複するIDFAが含まれる場合があります。パートナーへのアップロード時に重複排除するため、サイズに差が生じる場合があります。</li></ul> |
| <span id="app-name"></span>アプリ名 | オーディエンスの定義で参照するアプリ。そのオーディエンスを使用するキャンペーンの対象アプリとは限りません。 |
| <span id="upload-to"></span>アップロード先 | <ul><li>送信先のパートナーのアイコン</li><li><Image alt="SplitAudiences.png" src="https://files.readme.io/85891dd56649980b8324ee9680e8e0d73898dc3f18a66428c147bc689ba08201-46335667629457.png" width="36px" /> パートナー間でオーディエンスを分割していることを示します。</li></ul> |
| <span id="incrementality"></span>Incrementality | この列は、<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementalityを契約している場合に表示されます。</Anchor> ステータスは、以下のとおりです。<ul><li>**保留中**：キャンペーン開始日からの初期データ収集期間（48時間）</li><li>**キャンペーンを紐付け**：実験に紐付けるキャンペーンを選択します。おすすめのキャンペーンがある場合は自動選択されます。ほかの候補は、ドロップダウンに関連度順で表示されます。</li><li>**有効**：実験を実施中</li><li>**完了**：実験が終了</li></ul>ステータスをクリックすると、Incrementalityのダッシュボードに移動します。 |
| <span id="upload-status"></span>アップロードステータス | <ul><li>現在のオーディエンスのアップロード状況</li><li>ツールチップに、直近のアップロード日時が表示されます。</li><li>失敗した場合は、［**詳細を表示**］をクリックし、エラーメッセージに従って対処してください。</li></ul> |

</Accordion>

<div id="campaign-metrics" />

<Accordion title="キャンペーン指標">

<div id="metrics-hash" />

#### 指標のハッシュ

<div id="campaign-metrics-basics" />

#### キャンペーン指標の基本

管理画面の［**キャンペーン指標**］には、オーディエンスを配信対象・除外対象・類似オーディエンスの基として使用したキャンペーンのデータが表示されます。

* 対象とするオーディエンスとその使用方法は、メディアパートナーでキャンペーンを設定する際に指定します。オーディエンスの使用方法に関する対応範囲は、パートナーによって異なります。

**対応パートナー：** 現在、Meta ads、Google Ads、Snapchatのデータを利用できます。対応パートナーに接続したオーディエンスがある場合のみ、［**キャンペーン指標**］が表示されます。

**キャンペーン指標を表示するには：**

1. 管理画面を右端までスクロールし、［**キャンペーン指標**］をすべて表示します。
2. 日付選択で、データを表示する期間を指定します。デフォルトでは、過去7日間のデータが表示されます。

**選択した期間のキャンペーン指標をダウンロードするには：**

1. 管理画面の上部にある［**出力**］ボタンをクリックします。
2. ファイルが生成されると、自動的にダウンロードされます。


<div id="summary-view" />

#### サマリービュー

［**キャンペーン指標**］の初期表示では、オーディエンスごとの集計データが表示されます。

<Image align="center" alt="campaign_metrics_summary_view.jpg" src="https://files.readme.io/a7fb8a1909ca9536914822008dc140cb66270d3ff9ceec8d09647a9f81b463ae-46335625093649.jpg" width="433px" />

| 列 | 説明 |
| --- | --- |
| <span id="campaigns"></span>キャンペーン | 選択した期間に、このオーディエンスを配信対象などに使用したキャンペーンの総数（対応パートナーのキャンペーンのみ） |
| <span id="campaign-cost"></span>キャンペーンコスト | 選択した期間の該当キャンペーンの合計コスト |
| <span id="campaign-revenue"></span>キャンペーン収益 | 選択した期間に該当キャンペーンの成果として計測された合計収益 |

<div id="detailed-view" />

#### 詳細ビュー

サマリービューの<Image alt="show_detailed_view_icon.png" src="https://files.readme.io/597b5a91c35cab2df040fbf12be1b4bf41fa82471e4f533e8da48a7aa93bb174-46335667631761.png" width="24px" />アイコンをクリックすると、選択したオーディエンスの詳細ビューが開きます。行にカーソルを合わせると、右端に<Image alt="show_detailed_view_icon.png" src="https://files.readme.io/597b5a91c35cab2df040fbf12be1b4bf41fa82471e4f533e8da48a7aa93bb174-46335667631761.png" width="24px" />アイコンが表示されます。

詳細ビューでは、対応パートナー別・キャンペーン別のデータが表示されます。

<Image align="center" alt="campaign_metrics_detailed_view.jpg" src="https://files.readme.io/cee8910e07bdf6707feeda39dd5e480b19b27fad801dd99d501c2c1ceb4bb49d-46335667634193.jpg" />

複数のアプリの配信対象に使用したオーディエンスでは、ドロップダウン![pin_A.png](https://files.readme.io/dcf60cd17a1135e63f6443728c3d713d9cacd6af0e1c010c226d1a092770c40b-46335667636113.png)でアプリ別に絞り込めます。

［**概要ダッシュボード**］リンク![pin_B.png](https://files.readme.io/b8c902aab2ca2f748dfe647dab3f52e66f6c161d173cb3cf53dbf4ecdc1edef1-46335667637009.png)をクリックすると、対象キャンペーンを概要ダッシュボードで確認できます。

* 対象キャンペーンで絞り込まれた状態で、新しいブラウザタブにダッシュボードが開きます。
* ［**概要ダッシュボード**］リンクが無効な場合は、ドロップダウン![pin_A.png](https://files.readme.io/dcf60cd17a1135e63f6443728c3d713d9cacd6af0e1c010c226d1a092770c40b-46335667636113.png)でアプリを1つ選択すると有効になります。有効になったリンクをクリックすると、選択したアプリの概要ダッシュボードに移動します。

| 列 | 説明 |
| --- | --- |
| <span id="cost"></span>コスト | 選択した期間のキャンペーンコスト（合計と、対応パートナー別・キャンペーン別の内訳） |
| <span id="revenue"></span>収益 | 選択した期間にキャンペーンの成果として計測された収益（合計と、対応パートナー別・キャンペーン別の内訳） |
| <span id="daily-reach"></span>日次リーチ | 選択した期間に、キャンペーンの広告を視聴した1日あたりの平均ユニークユーザー数（パートナーからの報告） |

<div id="data-sources-and-availability" />

#### データソースと利用条件

［**キャンペーン指標**］のデータソースを確認すると、データを利用できる条件がわかります。

* **パートナーのデータ：** キャンペーンの対象オーディエンスはメディアパートナーで選択するため、以下の情報を提供できるのはパートナーのみです。
  * オーディエンスとキャンペーンの関係（特定のオーディエンスを、そのキャンペーンの対象に使用したという情報）
  * キャンペーンの広告を視聴した1日あたりのユニークユーザー数（日次リーチ）
* **AppsFlyerのデータ：** コストと収益のデータはAppsFlyerが提供します。

<div id="partner-data-availability" />

<Accordion title="パートナーデータの提供条件">

[対応パートナー](/docs/audiences-guide#キャンペーン指標の基本)で実施したキャンペーンのみデータが報告されます。

* **注意：** Google Adsは、日次リーチの報告に対応していません。

</Accordion>

<div id="appsflyer-data-availability" />

<Accordion title="AppsFlyerデータの提供条件">

概要・イベントダッシュボードなど、AppsFlyerのほかの画面で対象アプリのコスト・収益が報告されていれば、［**キャンペーン指標**］でも利用できます。

* コストデータには、<Anchor target="_blank" href="/marketers/ja/docs/roi360-cost-aggregation-overview">ROI360</Anchor>の契約が必要です。
* 収益データには、<Anchor target="_blank" href="/marketers/ja/docs/roi360-guide-ad-revenue-attribution">広告収益アトリビューション</Anchor>または<Anchor target="_blank" href="/marketers/ja/docs/roi360-revenue-attribution-overview">アプリ内イベントの収益アトリビューション</Anchor>、あるいはその両方の設定が必要です。

</Accordion>

<div id="why-dont-i-see-campaign-metrics-data-for-campaigns-run-with-supported-partners" />

<Accordion title="対応パートナーのキャンペーン指標が表示されない理由">

キャンペーン指標は、以下の条件を満たす場合にのみ利用できます。

* キャンペーンがオーディエンスに接続されている。
* 対応するメディアパートナーのサイトで配信されている。
* メインの日付選択で指定した期間に有効である。
* キャンペーン指標のフィルターで選択した期間に、AppsFlyerがそのキャンペーンのインストールトラフィックを受信している。
* パートナー接続で設定したユーザーに、キャンペーン単位のデータを取得する権限がある。データを確認するには、パートナー側でユーザー権限を変更するか、接続設定で別の認証情報を使用してください。

</Accordion>

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

以下の仕様と制限事項に注意してください。

<div id="traits" />

<Accordion title="仕様">

| 項目 | 対応状況 | 補足 |
| --- | --- | --- |
| アドネットワーク | **x** |  |
| 代理店 | **x** |  |
| 運用媒体の開示設定 | **x** |  |
| アプリ固有のタイムゾーン | N/A |  |
| アプリ固有の通貨 | N/A |  |
| データの保護 | ✓ | AIを活用したAudiencesの機能を提供するために、オーディエンスデータが処理される場合があります。アカウントのデータが共有されることはなく、内部モデルと予測の改善にのみ使用されます。 |
| サイズの制限 | N/A |  |
| オーガニックデータ | ✓ | 含む |
| 非オーガニックデータ | ✓ | 含む |
| データの更新頻度 | 日次（UTC） | <ul><li>更新内容は日次でパートナーに送信されます。</li><li>ルール作成画面のアプリ内イベントリストは、日次で更新されます。</li></ul> |
| 過去のデータ | ✓ | Audiencesは、契約日の90日前までのアプリ内イベントデータを参照できます。クリックとインプレッションは31日前までです。過去データの取り込み処理が完了すると、すべてのデータを利用できます。取り込みには5〜14日かかります。 |
| アカウントユーザーのアクセス権限 | ✓ | <ul><li>CSVのダウンロード、S3の設定、Slackへのパートナー接続など、一部の機能には<Anchor target="_blank" href="/marketers/ja/docs/user-management">ローデータへのアクセス権限</Anchor>が必要です。</li><li>セキュリティ対策として、オーディエンスを作成したユーザーのアカウントを削除すると、そのオーディエンスのパートナーへのアップロードは停止します。アップロード状況は、［**Engage**］＞［**Audiences**］で確認できます。再開するには、オーディエンスを複製し、[オーディエンス分割](/docs/audiences-guide#audience-split-and-control-groups)を設定してください。</li></ul> |

</Accordion>

<div id="limitations" />

<Accordion title="制限事項">

| 制限事項 | 補足 |
| --- | --- |
| アトリビューションデータ | クリック・インプレッションのデータに含まれるのは、元のクリックURLにadvertising\_idまたはidfaが含まれるデバイスのみです。外部のアトリビューションリンクを使用しないSRNのユーザーのデバイスは、オーディエンスのクリックデータに含まれません。 |
| オーディエンスの作成 | <ul><li>接続先のパートナー側では、オーディエンス名を変更できません。</li><li>作成時は、上位100件のイベントのみ表示されます。ただし、イベント名を入力し始めると、すべてのイベントが表示されます。</li><li>クエリ作成画面で［合計収益］フィルターを使用する場合、推定オーディエンスサイズは利用できません。オーディエンスの作成処理には影響しません。</li></ul> |
| 接続 | 同じアカウント、ログイン情報、プロパティIDなどを持つ重複したパートナー接続には対応しておらず、エラーになります。 |
| オーディエンスのCSVファイルのダウンロード | ダウンロードファイルは最大500万レコードです。 |
| インポートオーディエンス | インポートオーディエンスを、ほかのオーディエンスやルールセットと組み合わせることはできません。 |
| 非アクティブなオーディエンス | 非アクティブなオーディエンスは一時停止されます。計算や、接続先パートナーへのアップロードが停止します。［今すぐアップロード］をクリックすると、いつでも一時停止を解除できます。計算とパートナーへの自動アップロードが、以前と同様に再開されます。 |
| 非対応 | AppsFlyer Audiencesは、以下に対応していません。<ul><li><Anchor target="_blank" href="/marketers/ja/docs/audiences-partner-connections#google-ads">Google Ads</Anchor>：UACキャンペーンは非対応です。ほかのキャンペーンタイプには対応しています。</li><li>Windows Phone OS</li><li>ネストされたイベント値</li></ul> |
| オーディエンス数 | <ul><li>1日あたり最大100件作成できます。</li><li>同時に有効にできるカスタム・おすすめオーディエンスは、合計最大100件です。</li><li>同時に有効にできるインポートオーディエンスは、最大500件です。</li></ul> |
| ルールセット | <ul><li>ルールセット内のアプリ内イベントは、属性ごとに最大100種類の値に制限されます。たとえば、イベントが「purchase」、属性が「content-type」の場合、コンテンツの種類は100種類以下に限られます。ただし、数値の場合、値の種類数に上限はありません。より多くの値が必要な場合は、担当CSMまたはhello@appsflyer.comにご連絡ください。</li><li>ルールセットの数値フィルターは、整数のみ対応しています。浮動小数点数（小数）には対応していません。例：アプリ内収益が1米ドルと等しい条件は使用できますが、1.5米ドルと等しい条件は使用できません。</li></ul> |
| S2Sによるデータ送信 | S2Sアプリ内イベントのペイロードにユーザー識別子（IDFVまたはIDFA）を含め、AppsFlyer SDKで収集した値と一致させてください。データの取りこぼしを防ぎ、オーディエンスを正確に計算できます。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementalityガイド</Anchor>
> * <Anchor target="_blank" href="/marketers/ja/docs/run-an-incrementality-for-remarketing-experiment">Incrementality実験の実施</Anchor>

<div data-zendesk-anchors="audiences-basics=audiences%E3%81%AE%E5%9F%BA%E6%9C%AC h_01HBQMA619CKEESZD3ADSP3PSB=audiences%E3%81%AE%E5%9F%BA%E6%9C%AC audience-split-and-incrementality-testing=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E5%88%86%E5%89%B2%E3%81%A8incrementality%E3%83%86%E3%82%B9%E3%83%88 h_01HBQMA619KMJFVX7Y8MXMMQ6N=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E5%88%86%E5%89%B2%E3%81%A8incrementality%E3%83%86%E3%82%B9%E3%83%88 get-started=%E5%88%A9%E7%94%A8%E9%96%8B%E5%A7%8B h_01HBQMA619118PWF4TA98C4X0B=%E5%88%A9%E7%94%A8%E9%96%8B%E5%A7%8B create-and-manage-audiences=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E7%AE%A1%E7%90%86 h_01HBQMA619DBX2C7DRY7MSV3P9=%E3%82%AA%E3%83%BC%E3%83%87%E3%82%A3%E3%82%A8%E3%83%B3%E3%82%B9%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E7%AE%A1%E7%90%86 h_01HBQMA6195AT0YD7783V6BQR6=create-a-custom-audience h_01JXA0GDBMBX541W6P63XXDVKQ=%E6%B3%A8%E6%84%8F h_01HBQMA619F2P2CVPCSMX9RTKB=create-a-suggested-audience h_01HBQMA619RBRYNMVMNQ839196=%E4%BD%BF%E7%94%A8%E4%BE%8B h_01JXA0WJFMSHA710CTNF84BPQ5=%E6%B3%A8%E6%84%8F-1 h_01HBQMA619ATHVJARHYXQNY955=import-an-audience h_01HBQMA6193FFM66XDTB6WYX06=connect-an-audience-to-media-partners user-identifier%E2%80%94device-id-vs-customer-id=user-identifier-device-id-vs-customer-id h_01HBQMA61A192YFES8TK1347FJ=user-identifier-device-id-vs-customer-id 01ECF4ZD0NWN5QQPP88ZKW0578=%E4%BE%8B--%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9id%E3%81%A8cuid%E3%81%AE%E9%81%95%E3%81%84 01ECF4ZD0WNEF6FRPF1NJHZ9WR=audience-split-and-control-groups h_01HBQMA61ANM52HBDAFA5QZPFN=manage-audiences h_01HT04HW2VBB9ZY28V5KQ5K2AJ=pause all-about-rulesets=%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%BB%E3%83%83%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HBQMA61ANB4K0TCJ4WBHMV8D=%E3%83%AB%E3%83%BC%E3%83%AB%E3%82%BB%E3%83%83%E3%83%88%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01HBQMA61A30YGERD8Z6DXV3KA=audience-segmentation-rulesets h_01HBQMA61AF7V3M0Y8ZN1R0HZC=ruleset-examples h_01HBQMA61ATV5MHN35XMTJ8MEH=%E4%BE%8B--%E5%9C%B0%E5%9F%9F%E3%81%AB%E5%9F%BA%E3%81%A5%E3%81%8F%E3%83%AB%E3%83%BC%E3%83%AB h_01HBQMA61ATB7NYKBP7CD6SZZH=%E4%BE%8B--%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E5%B1%9E%E6%80%A7%E3%81%AB%E5%9F%BA%E3%81%A5%E3%81%8F%E3%83%AB%E3%83%BC%E3%83%AB h_01HBQMA61APWHKS4EP2NKABSQD=%E4%BE%8B--%E5%8F%8E%E7%9B%8A 01ECF4ZD0MJ8HVQCC54YHFE6DX=%E4%BE%8B--%E8%87%AA%E7%A4%BE%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%81%AE%E3%83%95%E3%82%A3%E3%83%AB%E3%82%BF%E3%83%BC h_01JRAGFYEQ28R6RQNPEK6WZV2F=%E4%BE%8B--%E3%83%AA%E3%83%9E%E3%83%BC%E3%82%B1%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01HBQMA61AEKT6N97SJBW4B01C=ruleset-filters h_01HBQMA61A17Y4928D2ZDGAEXV=events h_01HBQMA61BK8NZF79KDPK0JBX6=inapp-events h_01K5EHBY8ESJFS3GKJW1RCB99X=contains-does-not-contain-logic h_01HBQMA61B4FGBE11W6BW2Z9AH=revenue::3358edf4 h_01HBQMA61BX9XQKBX3MAGYXC2Y=geo h_01HBQMA61B9DRMSNKJM3B0WBE1=owned-media h_01HBQMA61BC1G2VZSJEJF90T7Q=device h_01HBQMA61BF2N8FN6TJ3JD6YXC=attribution h_01HBQMA61CKVMYYS8GG6CP72WD=user-attributes h_01HBQMA61C7K8R4AR13D4WHTHX=combine-rulesets create-and-manage-partner-connections=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E7%AE%A1%E7%90%86 h_01HBQMA61C6WS72DQ8FXVR0KVW=%E3%83%91%E3%83%BC%E3%83%88%E3%83%8A%E3%83%BC%E6%8E%A5%E7%B6%9A%E3%81%AE%E4%BD%9C%E6%88%90%E3%81%A8%E7%AE%A1%E7%90%86 h_01HBQMA61CRDF41WBYCDQ91M3R=create-a-new-connection h_01HBQMA61CXZYEW2R12KS99X2N=manage-connections dashboard-and-metrics=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E6%8C%87%E6%A8%99 h_01HBQMA61C6WPFFR1F8P0HE4KA=%E3%83%80%E3%83%83%E3%82%B7%E3%83%A5%E3%83%9C%E3%83%BC%E3%83%89%E3%81%A8%E6%8C%87%E6%A8%99 h_01HBQMA61CMPNC9TYAW82ED18Q=audiences-dashboard h_01HBQMA61CWHR9GDANKT7P6Z27=campaign-metrics metrics-hash=%E6%8C%87%E6%A8%99%E3%81%AE%E3%83%8F%E3%83%83%E3%82%B7%E3%83%A5 h_01HBQMA61CMF3WZFPXKY89076K=%E6%8C%87%E6%A8%99%E3%81%AE%E3%83%8F%E3%83%83%E3%82%B7%E3%83%A5 campaign-metrics-basics=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E6%8C%87%E6%A8%99%E3%81%AE%E5%9F%BA%E6%9C%AC h_01HBQMA61C4D5HFCDY83HNF5K7=%E3%82%AD%E3%83%A3%E3%83%B3%E3%83%9A%E3%83%BC%E3%83%B3%E6%8C%87%E6%A8%99%E3%81%AE%E5%9F%BA%E6%9C%AC summary-view=%E3%82%B5%E3%83%9E%E3%83%AA%E3%83%BC%E3%83%93%E3%83%A5%E3%83%BC h_01HBQMA61DW9Z84G8CH1RNY2RF=%E3%82%B5%E3%83%9E%E3%83%AA%E3%83%BC%E3%83%93%E3%83%A5%E3%83%BC h_01K3R8C7GK77FNVZ3N0C3XZGYG=%E3%82%B5%E3%83%9E%E3%83%AA%E3%83%BC%E3%83%93%E3%83%A5%E3%83%BC detailed-view=%E8%A9%B3%E7%B4%B0%E3%83%93%E3%83%A5%E3%83%BC h_01HBQMA61D3VHDKD103EMN61YH=%E8%A9%B3%E7%B4%B0%E3%83%93%E3%83%A5%E3%83%BC data-sources-and-availability=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%A8%E5%88%A9%E7%94%A8%E6%9D%A1%E4%BB%B6 h_01HBQMA61DB595QKRTPE97F94E=%E3%83%87%E3%83%BC%E3%82%BF%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%A8%E5%88%A9%E7%94%A8%E6%9D%A1%E4%BB%B6 h_01HBQMA61DCV0M97GMXRA1A30F=partner-data-availability h_01HBQMA61DXNR275AT9SK0G32S=appsflyer-data-availability h_01HBQMA61DH9P5B1H5GYXQ9CCN=why-dont-i-see-campaign-metrics-data-for-campaigns-run-with-supported-partners traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HBQMA61DT46P43FNSRC1KGAX=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01HBQMA61DYHF0REXYKDQBDXP5=traits h_01HBQMA61D28F5RG2WXT801XXZ=limitations h_01HDNZ24ZDXSAPJ1F5QCB9X1EN=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
