---
title: お知らせ ｜ Google Marketing Platform（GMP）連携の移行
metadata:
  keywords:
    - Agencies
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2023-12-18T11:43:04Z'
  edited_at: '2026-11-18T14:57:29Z'
  id: 21035061438737
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/21035061438737
---

<Table>
  <tbody>
    <tr>
      <td>
        **変更内容**
      </td>
      <td>
        Googleは、<Anchor target="_blank" href="https://commission.europa.eu/strategy-and-policy/priorities-2019-2024/europe-fit-digital-age/digital-markets-act-ensuring-fair-and-open-digital-markets_en">デジタル市場法</Anchor>（DMA）の施行に向けた準備の一環として、<Anchor target="_blank" href="https://www.google.com/about/company/user-consent-policy/?sjid=15416941068016224808-NA">EUユーザー同意ポリシー</Anchor>を更新しています。 AppsFlyerは、Googleのポリシー要件に対応するための変更を行っています。

        現在、以下のGoogle Marketing Platform（GMP）連携を利用できます。

        * ［従来］CM360（DoubleClick） `doubleclick_int`
        * <Anchor target="_blank" href="/marketers/ja/docs/google-marketing-platform-display-video-360-dv360-integration">DV360（新しい連携）</Anchor> `dv360_int`

        従来の`doubleclick_int`連携は、2025年9月9日に提供を終了します。この連携を使用している場合、GMPでキャンペーンの運用と計測を継続するには、新しいDV360連携へ移行する必要があります。
      </td>
    </tr>
    <tr>
      <td>
        **必要な対応**
      </td>
      <td>
        できるだけ早く、遅くとも2025年6月30日までに、新しいDV360の`dv360_int`連携へ移行してください。
      </td>
    </tr>
    <tr>
      <td>
        **対応手順**
      </td>
      <td>
        GMPとAppsFlyerの両方で、以下の設定を行ってください。

        **GMPでの設定**

        1. CM360またはDV360のアカウントにログインします。   
           **注意：** CM360で手順を完了した場合、DV360で同じ手順を行う必要はありません。
        2. <Anchor target="_blank" href="https://support.google.com/displayvideo/answer/10956727">こちらの手順</Anchor>に従い、パートナーのアトリビューションリンク（リンクID）を新規作成するか、既存のものを再利用します。

        **AppsFlyerでの設定**

        1. <Anchor target="_blank" href="/marketers/ja/docs/google-marketing-platform-display-video-360-dv360-integration#integration-procedures">こちらの手順</Anchor>に従い、AppsFlyerでDV360連携を設定します。   
           **注意：** データの一貫性を保つため、ルックバック期間やアプリ内イベントのポストバックなどを、従来の連携と同様に設定してください。
        2. **新しい連携のテスト：**  
           新しい連携のデータを確認するため、約1日待ちます。確認後、従来の連携を無効にできます。
      </td>
    </tr>
    <tr>
      <td>
        **留意事項**
      </td>
      <td>

      </td>
    </tr>
    <tr>
      <td>

      </td>
      <td>
        <table><thead><tr><th><strong>留意点</strong></th><th>利用可能なオプション</th></tr></thead><tbody><tr><td colspan="2"><span id="media-source-pid"></span><strong>メディアソースのPID</strong></td></tr><tr><td><span id="after-completing-the-migration-the-dv360-media-source-pid-changes-from-doubleclick_int-to-dv360_int"></span>移行が完了すると、DV360のメディアソースPIDは<kbd>doubleclick_int</kbd>から<kbd>dv360_int</kbd>に変わります。</td><td>AppsFlyerのローデータをBIやサードパーティの分析ツールに取り込んでいる場合は、メディアソース名の変更にご留意ください。</td></tr><tr><td colspan="2"><span id="outofstore-apps"></span><strong>公式ストア以外のアプリ</strong></td></tr><tr><td><span id="apps-from-unofficial-app-stores-arent-supported-in-the-dv360-integration-the-integration-relies-on-a-link-id-which-is-generated-for-apps-obtained-through-official-app-stores"></span>DV360連携は、非公式アプリストアのアプリに対応していません。この連携には、公式アプリストアで取得するアプリ向けに生成されるリンクIDが必要です。</td><td>公式アプリストア以外からダウンロードされるアプリの場合は、CSMまたは<a href="mailto:hello@appsflyer.com">hello@appsflyer.com</a>にお問い合わせください。</td></tr><tr><td colspan="2"><span id="attribution-data-duplication"></span><strong>アトリビューションデータの配分</strong></td></tr><tr><td colspan="2"><span id="while-both-integrations-are-active-in-appsflyer-data-duplication-is-expected-inapp-events-for-installsreengagements-attributed-to-the-legacy-integration-remain-credited-accordingly"></span>両方の連携が有効で、インストールのアトリビューションを申告する場合、<strong>アトリビューションは両者にランダムに配分されます</strong>。一方がプライマリソースとなり、もう一方が貢献として扱われます。これにより、データの重複を防ぎます。たとえば、DV360が100件のインストールをもたらした場合、従来の連携で70件・DV360で30件、またはDV360で80件・従来の連携で20件と表示されることがあります。</td></tr><tr><td colspan="2"><span id="inapp-events-for-installsreengagements-attributed-to-the-legacy-integration-remain-credited-accordingly"></span>従来の連携にアトリビューションされたインストールやリエンゲージメントのアプリ内イベントは、引き続き同じ連携にアトリビューションされます。</td></tr><tr><td colspan="2"><span id="reengagement-reengagement-attribution-is-supported-in-the-dv360-integration"></span><p><strong>リエンゲージメント</strong></p><p>DV360連携は、リエンゲージメントのアトリビューションに対応しています。</p></td></tr></tbody></table>

        **フィールドの差異**

        従来のAPIと新しいAPIで提供されるデータフィールドが異なるため、AppsFlyerの一部のフィールドに、以下の差異が生じます。

        | **AppsFlyerのフィールド** | **従来のフィールド（doubleclick\_int）** | **DV360のフィールド（dv360\_int）** |
        | --- | --- | --- |
        | キャンペーン名 | placement\_id | line\_item\_name |
        | キャンペーンID | placement\_id | line\_item\_id |
        | 広告セット名 | ad\_id | 該当なし（未対応） |
        | 広告セットID | ad\_id | 該当なし（未対応） |
        | 広告名 | creative\_id | 該当なし（未対応） |
        | 広告ID | creative\_id | creative\_id |
      </td>
    </tr>
  </tbody>
</Table>

<div data-zendesk-anchors="while-both-integrations-are-active-in-appsflyer-data-duplication-is-expected%0Ainapp-events-for-installsreengagements-attributed-to-the-legacy-integration-remain-credited-accordingly=while-both-integrations-are-active-in-appsflyer-data-duplication-is-expected-inapp-events-for-installsreengagements-attributed-to-the-legacy-integration-remain-credited-accordingly reengagement%0Areengagement-attribution-is-supported-in-the-dv360-integration=reengagement-reengagement-attribution-is-supported-in-the-dv360-integration" />
