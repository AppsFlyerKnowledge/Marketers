---
title: SnapchatとのSKAN連携
metadata:
  keywords:
    - Advertisers
    - Marketers
    - SKAdNetwork (SKAN)
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - SKAdNetwork (SKAN)
  created_at: '2021-02-10T20:20:51Z'
  edited_at: '2026-11-12T11:59:07Z'
  id: 360017604077
  locale: ja
  section: SKAN interoperation
  section_id: 6552115163153
  url: https://support.appsflyer.com/hc/ja/articles/360017604077
---
> **概要：** SKAN連携により、SnapchatからAppsFlyerにSKANポストバックを共有し、AppsFlyerからSnapchatにコンバージョン値の計測マッピングを共有できます。

<div id="skan-interoperability-appsflyer---snapchat" />

## AppsFlyerとSnapchatのSKAN連携

複数のアドネットワークパートナーを利用している場合は、AppsFlyerでSKAN連携を設定することをおすすめします。これにより、コストなどの指標を組み合わせたSKANのパフォーマンス指標を、AppsFlyer上で確認できます。 

**SnapchatとのSKAN連携でできること**

この連携により、AppsFlyerとSnapchatの間でSKANコンバージョン値のマップを共有し、両方のプラットフォームでパフォーマンス指標を確認できます。 AppsFlyerでSnapchatとのパートナー連携を有効にすると、最適化に使用するイベントがAppsFlyerからSnapchatに送信されます。

**Snapchatのアプリインストール広告に関するガイダンス**

SnapchatでiOS 14向けアプリインストールキャンペーンを設定する際は、以下のSnapchatのガイダンスを考慮してください。

*2021年2月18日から、すべての広告主がSnapchat Ads ManagerでSKAdNetworkを利用できます。 SnapchatのiOS 14向けアプリユーザー獲得キャンペーンで、計測や配信規模に影響が出ないよう、アプリの設定とテストを開始することをおすすめします。今後、SnapchatのiOSキャンペーンでApp Goal-Based Bidding（アプリの目標に基づく入札）を利用するには、SKAdNetworkが必須になります。*

*Snapchat Ads ManagerでSKAdNetwork広告セットを配信する前に、AppsFlyerのMMP管理画面でSKAdNetwork連携とコンバージョン値のマッピングの設定を完了してください。 SnapchatのSKAdNetwork設定ガイドは、[こちら](https://businesshelp.snapchat.com/s/article/skadnetwork)をご覧ください。*

**実装要件**

Snapchat側で、以下の設定を行ってください。

* Snapchatで広告を配信するアプリごとに、[Snap App ID](https://businesshelp.snapchat.com/en-US/a/snap-app-id)を設定します。
* Snapchatの広告セットで、SKAN計測を有効にします。
* 1つのアプリで、同時にSKANアトリビューションを有効にできる広告セットは、最大10件です。

<div id="enabling-appsflyer-skan-interoperation-with-snapchat" />

### AppsFlyerとSnapchatのSKAN連携の有効化

AppsFlyerとSnapchatの管理画面で設定すると、連携が有効になります。アプリ自体で連携のための作業を行う必要はありません。ただし、最新のAppsFlyer SDKを導入する必要があります。

<Table>
  <thead>
    <tr>
      <th>
        手順
      </th>
      <th>
        項目
      </th>
      <th>
        詳細
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        1
      </td>
      <td>
        アプリの前提条件
      </td>
      <td>
        * アプリに最新のAppsFlyer <Anchor target="_blank" href="/marketers/ja/docs/sdk-integration-overview">SDK</Anchor>を実装します。
      </td>
    </tr>
    <tr>
      <td>
        2
      </td>
      <td>
        SKAN設定の確認
      </td>
      <td>
        AppsFlyerの<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">SKANソリューション</Anchor>を設定し、有効にします。

        **SKAN設定を確認する手順**：

        1. AppsFlyerで、**［設定］** > <strong>［SKAN Conversion Studio］</strong>に移動します。
        2. オプション（⋮）をクリックし、<strong>［SKAN計測］</strong>がオンになっていることを確認します。  

           ![skan-settings.png](https://files.readme.io/5a5b9b8b8a809336055340a14e49dacc16c5c0e95cda62c6dfb2ca9a11618d71-27548444964497.png)
        3. 使用する計測モードを選択します。  
           詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/skan-conversion-studio">SKAN Conversion Studio</Anchor>をご覧ください。
        4. 設定したイベント名を、表記を変えずに正確に控えておきます。次の手順で使用します。
      </td>
    </tr>
    <tr>
      <td>
        3
      </td>
      <td>
        アプリ内イベントのマッピング
      </td>
      <td>
        Snapchat向けのアプリ内イベントのマッピングを確認し、必要に応じて変更します。

        **アプリ内イベントのマッピングを確認・設定する手順**：

        1. AppsFlyerで、**［設定］** > <strong>［有効な連携］</strong>に移動します。
        2. <strong>［Snapchat］</strong>を検索して選択します。
        3. <strong>［連携］</strong>タブで、<strong>［パートナーを有効化］</strong>がオフの場合は、オンにします。
        4. AppsFlyerに表示されているSnap App IDが、<Anchor target="_blank" href="https://businesshelp.snapchat.com/s/article/snap-app-id?language=en_US">Snapchatの管理画面</Anchor>に表示されているアプリIDと一致していることを確認し、必要に応じて更新します。
        5. <strong>［アプリ内イベントのポストバック］</strong>がオフの場合は、オンにします。  

           <Image alt="mceclip0.png" src="https://files.readme.io/9df3455b102ff280e8b0fae4bfc006fa87f8830d74064eb955fc829d06708165-23458868914577.png" width="432px" />

           SKAN計測で設定したアプリ内イベントの<strong>［SDKイベント名］</strong>が、**［パートナー側のイベント名／ID］**、すなわちSnapchatのイベント名にマッピングされていることを確認します。現在選択しているSKAN計測タイプのイベント、または<Anchor target="_blank" href="/marketers/ja/docs/skan-cv-decode-map-your-cv-to-events">カスタムコンバージョンマップ</Anchor>内のイベントをマッピングする必要があります。**注意：** デフォルトの計測タイプは収益です。

           <div id="inapp-event-mapping-guide" />

           <div id="in-app-event-mapping-guide" />

           #### アプリ内イベントのマッピングガイド

        | 計測タイプ | 必要なマッピング |
        | --- | --- |
        | カスタム | 「カスタム」で設定したアプリ内イベントを、対応するSnapのイベントにマッピングします。<br /><br />ポストバックで収益をレポートするには、<strong>［収益の送信］</strong>を<strong>［イベント値と収益］</strong>に設定する必要があります。<br /><br />![SendValueandRevenue.png](https://files.readme.io/412c60db2b09d80a989b7546a6819aa1b030732e0ce004b323dc09db1015c238-11331054047377.png)<br /><br />*af\_skad\_revenue*は収益全体の計測に使用し、Snapの収益イベントにマッピングします。<br /><br />**注意：** 複数のイベントをSnapの収益イベントにマッピングしても問題ありません。 |
        | 収益 | af\_skad\_revenueをPURCHASEにマッピングします。 |
        | コンバージョン | 1～6個のコンバージョンイベントを、対応するSnapchatのイベントにマッピングします。 |
        | エンゲージメント | 設定したエンゲージメントイベントを、対応するSnapchatのイベントにマッピングします。 |

        6. <strong>［連携を保存］</strong>をクリックします。
      </td>
    </tr>
    <tr>
      <td>
        4
      </td>
      <td>
        SnapchatからAppsFlyerへのポストバック共有の許可
      </td>
      <td>
        1. Snapchatの管理画面に移動します。
        2. <strong>［Please share postbacks with this MMP（ポストバックを共有するMMP）］</strong>で、AppsFlyerを選択します。

           <Image alt="SnapchatSelectAppsFlyer.png" src="https://files.readme.io/e142c4bf54019e8587722af4c5cf5aa95ca49a76948f66e3fb584b003aaacdd6-360017154717.png" width="268px" />
        3. <strong>［Update（更新）］</strong>をクリックします。
      </td>
    </tr>
  </tbody>
</Table>

<div id="additional-information" />

## 追加情報

<div id="discrepancies-guide" />

<Accordion title="データの差異に関するガイド">

| 差異 | 詳細 |
| --- | --- |
| ダッシュボードのフィルタ | **差異の原因**<ul><li>AppsFlyer：SKANダッシュボードには、受信したiOSポストバックに対応するインストールが表示されます。</li><li>Snapchat：デフォルトでは、Snapchatのダッシュボードとレポートに、SKANによるインストールと従来の方法（IDFA）でアトリビューションされたインストールの両方が含まれます。 Snapchatのレポートにフィルタを適用して、SKANインストールのみを表示します。</li></ul>**解決方法**<br /><br />以下のスクリーンショットのように、Snapchatのダッシュボードのフィルタを調整し、SKANインストールのみを表示します。<br /><br />![SnapchatFilter.png](https://files.readme.io/6e067557aabe899df48454aaf4b7be7f466da55e41b7cd3c68db802e48df7d07-360019782137.png) |
| インストール日の違い | **差異の原因**<br /><br />AppsFlyerとSnapchatでは、次のようにインストール日が異なる場合があります。<ul><li>AppsFlyer：次の式でインストール日を算出します。ポストバック到着日時 - 24時間 - 計測期間（デフォルトは24時間）。そのため、デフォルトでは到着日時から48時間前に調整されます。時刻はすべてUTCです。 <Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#skan">SKANデータの更新頻度</Anchor></li><li>Snapchat：通常は調整を行わず、iOSポストバックの到着日時をインストール日として使用します。</li></ul>**解決方法**<br /><br />結果を比較する際は、上記の違いを考慮してください。 |

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-solution-guide">AppsFlyer SKANソリューションガイド</Anchor>

<div data-zendesk-anchors="skan-interoperability-appsflyer-snapchat=appsflyer%E3%81%A8snapchat%E3%81%AEskan%E9%80%A3%E6%90%BA h_01HDNZ3SP97C331D45AP1F8CM7=appsflyer%E3%81%A8snapchat%E3%81%AEskan%E9%80%A3%E6%90%BA enabling-appsflyer-skan-interoperation-with-snapchat=appsflyer%E3%81%A8snapchat%E3%81%AEskan%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 h_01HDNZ3SP9FZ3AXCNG185DJQY1=appsflyer%E3%81%A8snapchat%E3%81%AEskan%E9%80%A3%E6%90%BA%E3%81%AE%E6%9C%89%E5%8A%B9%E5%8C%96 inapp-event-mapping-guide=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89 h_01HDNZ3SPA742313RAJPYSEHWV=%E3%82%A2%E3%83%97%E3%83%AA%E5%86%85%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%9E%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%82%AC%E3%82%A4%E3%83%89 additional-information=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HDNZ3SPASN8P9G5YYQGRFC8F=%E8%BF%BD%E5%8A%A0%E6%83%85%E5%A0%B1 h_01HDNZ3SPA99XHVBPXVWB5MN86=discrepancies-guide h_01HDNZ1BW5EBP0JCX84MTYPQ6K=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
