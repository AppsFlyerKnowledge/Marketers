---
title: PBA Web SDKの実装テスト
metadata:
  keywords:
    - Developers
    - PBA
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Cross-Platform Measurement
  created_at: '2020-09-01T19:09:41Z'
  edited_at: '2026-11-18T18:25:59Z'
  id: 360012729178
  locale: ja
  section: People Based Attribution (PBA)
  section_id: 43560588808721
  url: https://support.appsflyer.com/hc/ja/articles/360012729178
---
> **概要：** Web SDKのPBAプラグインが正しく実装されているかをテストします。

<div id="test-pba-web-events" />

## PBA Webイベントのテスト

**テストページの仕組み**

Web SDKがPBAに送信したWebイベントは、日次処理後にPBAダッシュボードとローデータレポートで利用できるようになります。テストでは、日次処理を待たずにテストイベントを送信して確認できるため、効率的に検証できます。テストイベントは、以下のように処理されます。

* 受信時に解析と検証が行われます。
* ユーザーインターフェースで確認できます。処理エラーがある場合は、その内容も表示されます。エラーがある場合は、イベントを修正して再送信し、正しく処理されることを確認してください。
* 日次処理では、他のイベントと同様に処理されます。そのため、ダッシュボードとローデータにも追加されます。

<div id="web-sdk-integration-test-page" />

#### Web SDK実装テストページ

<Table>
  <tbody>
    <tr>
      <td>
        <span id="page-main-view"></span>**ページのメイン画面**

        <Image alt="TestScreen_us-en.jpg" src="https://files.readme.io/345bb7bfffcb7756c0a61d05daadd8a355df5a7b7a07adaeeef203a64adc79bf-360011199758.jpg" width="338px" />

        * 新しいイベントから順に表示されます。
        * **イベントキャッシュ**：
          * 最大100件のイベントを保持します。
          * 新しいイベントを保持するため、古いイベントから削除されます。
          * キャッシュされたイベントは、24時間後に削除されます。
        * **ページの操作**：
          * **更新間隔の表示**：ページは5秒ごとに自動更新されます。
          * **すべてクリア**：キャッシュからイベントを完全に削除します。**注意：** 同じWeb Devキーを使用するWebサイト間で、キャッシュは共有されます。そのため、別の開発者がテストページを利用している場合、その開発者の画面でもキャッシュがクリアされます。
          * **一時停止 / 開始**：自動更新を一時停止します。開始をクリックするまで、新しいイベントは表示されません。

        **イベントテーブルの列**

        | フィールド | 説明 |
        | --- | --- |
        | 時刻（UTC） | イベント発生時刻 |
        | イベントタイプ | イベントタイプは以下のとおりです。<br /><br />* ユーザーが送信するイベント：<br />  * `EVENT`<br />  * `setCustomerUserId`<br />  * `pageLoad`：Webサイトのページが読み込まれる、または再読み込みされるたびに、Web SDKが送信します。 |
        | イベント内容 | PBAに記録されたイベントのペイロードです。 |
        | コメント | * **有効**：PBAがイベントを受信し、記録しました。追加の対応は不要です。<br />* **無効**：修正が必要なエラーの一覧です。エラーメッセージは以下の形式で表示されます。  <br />  イベントのフィールド名：エラーの説明<br />* エラーメッセージにカーソルを合わせると、詳細を確認できます。  <br /><br />  ![PBAWebSDKTestingErrorMessagesPopup_en-us.png](https://files.readme.io/0e050e60dbf9f1289880b5d58c4885d4be66392265986eaf4b2f76876697e429-360011317358.png) |
      </td>
    </tr>
    <tr>
      <td>
        **詳細表示**  

        ![mceclip0.png](https://files.readme.io/893f2654c8a3d4f9e8bce43728c65723d9fe1583825b2ae8c2276afc33612511-360011199738.png)

        イベントの行をクリックすると、処理後の内容が表示されます。詳細は、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#web-sdk-event-parameters">Web SDKのイベントパラメータ</Anchor>を参照してください。
      </td>
    </tr>
  </tbody>
</Table>

<div id="procedures" />

## 操作手順

以下の手順を実施してください。

<div id="enable-test-mode" />

<Accordion title="テストモードの有効化">

**前提条件**

テストの前に、対象のWebサイトまたはテスト用Webサイトに<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#installation-and-integration">Web SDKを実装してください</Anchor>。

**ブラウザの制限**

ブラウザでテストモードを有効にすると、どのタブを使用する場合でも、そのブラウザからは指定したWebサイトにのみ接続でき、他のWebサイトには接続できません。同じパソコンから別のWebサイトに接続するには、Chromeの代わりにSafariを使うなど、別のブラウザを使用してください。

**テストモードを有効にするには：**

1. **SDKが読み込まれていることを確認します。**
   1. AppsFlyerの上部メニューで、**マイアプリ** > <strong>［ブランドバンドルを表示］</strong>を選択します。
   2. 対象のWeb SDK実装テスト  
      を選択します。実装テストページが開きます。 Web Devキーが表示されます。  

      <Image align="center" alt="pba_web_sdk_integration_test_web_dev_key_en-us.png" src="https://files.readme.io/48c37f28d833c0b864fee0a3f417bbd946a385f329ed0e906e20596aeef79b71-360011130257.png" />
   3. ブラウザの新しいタブで、Web SDKを実装したWebサイトを開きます。
   4. 右クリックして「検証」を選択し、ブラウザの開発者ツールを開きます。
   5. **Console**タブを開きます。
   6. コンソールに以下を入力します。  

      ```javascript
      window.AF_SDK.initPluginsConfig.pba.webAppId
      ```

      webAppIDが表示されます。

      <Image align="center" alt="testing_pba_integration_webappid_check_en-us.png" src="https://files.readme.io/030f867d82d122f2f493d20f65793ded7739ebb32d92ee15e0668aceded02a58-360011059197.png" />
   7. webAppIDが、**Web SDK実装テスト**ページのWeb Devキーと一致していることを確認します。
2. **テストモードを有効にします**。
   1. Webサイトを開いているタブで、**Console**タブを開きます。
   2. 以下を入力します。

      ```javascript
      window.AF_SDK.PLUGINS.PBA.turnOnDevMode()
      ```

      関数から`undefined`が返されます。

      <Image align="center" alt="testing_pba_integration_turnondevmode.png" src="https://files.readme.io/b26f180876556e90bce8512f310ca3acff97b7ca040b0dcf98362d9076c81e5b-360011059137.png" />
3. **テストモードが有効なことを確認します。**
   * **Console**タブに以下を入力します。  

     ```javascript
     window.AF_SDK.PLUGINS.PBA.isDevModeOn()
     ```

     戻り値は`true`です。これは、テストモードが有効であることを示します。   
     <Image align="center" alt="PBATestingWebSDKIntegrationIsDevModeOn_en-us.png" src="https://files.readme.io/4b5d8f3c3ef31148c9f3cd4021d83404810382fd654defa86d733c0377ffd968-360011482797.png" />

</Accordion>

<div id="send-test-events" />

<Accordion title="テストイベントの送信">

* テストモードで送信したイベントは、実装テストページに表示されます。
* 注意：テストイベントも処理され、その後PBAレポートに含まれます。レポートへの影響を抑えるため、`eventRevenue`には小さい値を設定してください。値を送信しない場合、PBAは0を設定します。

以下で説明する各タイプのサンプルイベントを送信してください。

| 手順 | 操作<br /><br />（入力するコマンド） | Web SDK実装テストページ<br /><br />（想定される結果） |
| --- | --- | --- |
| 1 | ブラウザで新しいタブを開き、Webサイトの任意のページにアクセスします。 | Webサイトが開かれる、または再読み込みされるたびに、PBAは`'pageLoad'`イベントを記録します。<br /><br />![PBATestingWebSDKPageLoadEvent_en-us.png](https://files.readme.io/25ae1b2efbfea897caeb5da94d683b3465c9068245acbedb976959cb8fd3cc77-360011369638.png) |
| 2 | ユーザーとしてWebサイトにログインまたは会員登録し、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#setting-customer-user-id-after-signup">setCustomerUserIdイベントを発生させます</Anchor>。 | ![mceclip3.png](https://files.readme.io/7fb5276c5d24b1c6128aaee60684e9f2941e1686eeef4dcf4df4a91c86c9ebb6-360011199558.png) |
| 3 | <Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#recording-event-scenarios">Webイベントの送信を開始</Anchor>し、PBAが正しく処理することを確認します。<br /><br />**注意：**<br /><br />`eventRevenue`と`eventRevenueCurrency`を指定しない場合、以下のデフォルト値が設定されます。<ul><li>`eventRevenueCurrency: "USD"`</li><li>`eventRevenue: 0`</li></ul>![PBAWebSDKTestEventEVENT_en-us.png](https://files.readme.io/208c42edaa132b69279a5a99232763e2e9da1be950dd3dec3b5636d650e540c8-360011317918.png)<br /><br />詳細は、<Anchor target="_blank" href="/marketers/ja/docs/pba-web-sdk-integration-guide#web-sdk-event-parameters">Web SDKのイベントパラメータ</Anchor>を参照してください。 | ![mceclip5.png](https://files.readme.io/51f3c824c253bc825d22c672393adc002c365a2084d71ce6183e412b76e9d3eb-360011199578.png) |

</Accordion>

<div id="troubleshooting" />

## トラブルシューティング

<div id="events-do-not-display-in-the-test-page" />

<Accordion title="テストページにイベントが表示されない">

1. ブラウザの開発者ツールで、**Network**タブを開きます。
2. フィルター欄に「websdk.」と入力します。
3. HTTPレスポンスコードに応じて、以下のように対応してください。
   * 200：AppsFlyerのテクニカルサポートにお問い合わせください。
   * 400：すべてのパラメータが" "で囲まれていることを確認してください。

</Accordion>

<div data-zendesk-anchors="test-pba-web-events=pba-web%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 h_01HKW32BE04AKHFMY853211C1A=pba-web%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E3%81%AE%E3%83%86%E3%82%B9%E3%83%88 web-sdk-integration-test-page=web-sdk%E5%AE%9F%E8%A3%85%E3%83%86%E3%82%B9%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8 h_01HKW32BE0Z2ZKTBHSCSWVT04N=web-sdk%E5%AE%9F%E8%A3%85%E3%83%86%E3%82%B9%E3%83%88%E3%83%9A%E3%83%BC%E3%82%B8 procedures=%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 h_01HKW32BE0VA0X9ZX4Z26EY6CZ=%E6%93%8D%E4%BD%9C%E6%89%8B%E9%A0%86 h_01HKW32BE08Z9CCMBPK4Z0854C=enable-test-mode h_01HKW32BE0E4A1W221FKY97EZB=send-test-events troubleshooting=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01HKW32BE1HFV0NM64QMASBCCT=%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0 h_01HKW32BE1QHV0W6ZDYHG94RQA=events-do-not-display-in-the-test-page" />
