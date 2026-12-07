---
title: お知らせ ｜ TikTok for BusinessのアドバンスSRN連携
metadata:
  keywords:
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
  created_at: '2022-07-26T12:27:56Z'
  edited_at: '2026-11-18T14:58:53Z'
  id: 7925111265041
  locale: ja
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ja/articles/7925111265041
---
<div id="note" />

> 📘 **注意**
>
> 2023年1月30日に、新しい**TikTok for BusinessのアドバンスSRN**連携`tiktokglobal_int`が追加されました。**従来のTikTok for Business**連携`bytedanceglobal_int`は段階的に廃止され、2025年9月9日までに提供を終了します。移行はTikTokが実施し、従来の連携を削除する時期は、TikTokからすべてのお客様に通知されます。**データの欠落を防ぐため、移行期間中は両方の連携を有効にしておいてください**。

| <span id="headline"></span>**概要** | AppsFlyerが、TikTok for BusinessのアドバンスSRN（セルフレポーティングネットワーク）連携に対応しました。 |
| --- | --- |
| <span id="effective-date"></span>**適用日** | <ul><li>2023年1月30日：新しい`tiktokglobal_int`連携を提供開始</li><li>2025年9月9日：従来の`bytedanceglobal_int`連携の提供終了</li></ul> |
| <span id="where-is-it-changing"></span>**変更の適用先** | 「有効な連携」のTikTok for Business連携ページ。 |
| <span id="required-actions"></span>**必要な対応** | <ul><li><Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup">新しい連携を設定</Anchor>してください。 TikTok for Businessの新しいPIDは`tiktokglobal_int`です。</li><li>従来のTikTok for Business連携`bytedanceglobal_int`を使用している場合は、データの欠落を防ぐため、**移行日**まで削除しないでください（次の行を参照）。</li></ul> |
| <span id="transition-date"></span>**移行日** | 新しい連携を有効にした後、TikTok for Businessが正常に動作することをテストします。確認後、従来の`bytedanceglobal_int`連携から新しい連携へ移行する正確な日付を、TikTokからお知らせします。**最大45日かかる場合があり**、その間はダッシュボードとレポートに従来の連携のデータが表示されます。<br /><br />移行日以降は、ダッシュボードとレポートに新しい`tiktokglobal_int`連携のデータが表示されます。<br /><br />**注意：** 従来の連携から移行するのではなく、新規に連携する場合は、ダッシュボードとレポートにすぐにデータが表示されます。 |
| <span id="what-does-this-new-integration-mean"></span>**新しい連携による変更点** | <ul><li>**ダッシュボードとレポート**<ul><li>移行日以降、TikTok for Businessの新しいコンバージョンは、すべて新しいPIDの`tiktokglobal_int`にアトリビューションされます。</li><li>新しい連携を有効にする前に記録されたクリックとインプレッションは、`bytedanceglobal_int`にアトリビューションされます。</li></ul></li><li>**集計されたクリックとインプレッション**<br />移行日以降、クリックとインプレッションはローデータレポートでは取得できません。<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#cost-tab-for-cost-clicks-and-impressions">TikTokとのAPI接続を有効にする</Anchor>と、集計データを含むレポートで取得できます。<br />**注意：**<ul><li>連携の設定時に、API接続を必ず有効にしてください。</li><li>移行にはAppsFlyerの計測レポートの大幅な変更を伴うため、新しい連携のクリックとインプレッションのデータは、すぐには取得できません。</li></ul></li><li>**コストデータ**<ul><li>**コストデータの重複：** 新しい<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#cost-tab-for-cost-clicks-and-impressions">`tiktokglobal_int`</Anchor>と従来の`bytedanceglobal_int`の<Anchor target="_blank" href="/marketers/ja/docs/tiktok-for-business-advanced-srn-integration-setup#cost-tab-for-cost-clicks-and-impressions">コスト連携</Anchor>を同時に有効にすると、**コストデータが二重に表示される場合があります**。これを防ぐには、**一方のコスト連携のみを有効にしてください**。<br />ただし、新しいコスト連携を有効にすると、移行日前の5日分のコストデータが自動的に取得されます。そのため、新しい連携では、この5日間のコストデータが重複する見込みです。**例**：1月15日に従来のコスト連携を無効にし、同日に新しいコスト連携を有効にした場合、新しい連携を有効にしたのは1月15日でも、1月10日〜14日のコストデータが重複して表示されます。</li><li>**一方のコスト連携のみを有効にするには、次の手順に従ってください。**<ol><li>**移行日**に、**従来の連携**の**コスト**タブでトグルを**無効**にします。</li><li>次に、**新しい連携**の**コスト**タブでトグルを**有効**にします。</li></ol></li><li>移行日以降、コストデータは新しいPIDに紐付きます。以前のコストデータを確認するには、ダッシュボードのフィルターに従来のPIDを含めてください。</li><li>移行期間中の数日間は、インストール数が2つの連携に分かれる一方、コストデータは全体が表示される場合があります。その間は、eCPIやROIなど、これらのデータを使用するKPIが正確でない可能性があります。<br /><Image alt="cost integration on.png" src="https://files.readme.io/802e43a872253691d15cdf68feeaf59b7d21f348380819a38742be5e70987b51-18535286024337.png" width="283px" /></li></ul></li></ul><ul><li>**SKANポストバック**<br />移行日以降、すべてのSKANポストバックは新しい連携の`tiktokglobal_int`に紐付きます。</li><li>**リターゲティングキャンペーン**<br />新しい連携への移行時は、従来の設定にかかわらず、**リエンゲージメント**のトグルが**デフォルトで無効**になります。<Anchor target="_blank" href="/marketers/ja/docs/retargeting-attribution-guide">リターゲティングキャンペーン</Anchor>を**継続するには、必ず新しい連携のリエンゲージメント**トグルを有効にしてください。</li></ul> |
| <span id="example-illustrating-the-process"></span>**移行手順の例** | <ul><li>**1日目（有効化日）：** 連携タブで、新しいTikTok連携のみを有効にします。コスト連携は無効のままにします。両方の連携が有効でも、新しい連携はまだ稼働していないため、アトリビューションは発生しません。</li><li>**2〜10日目（TikTokの確認期間。最大45日かかる場合があります）：** TikTokが新しい連携をテストします。データを承認した後、移行日をお知らせします。この例では、移行日は11日目です。<br />その間、ダッシュボードとレポートには従来の連携のアトリビューションのみが表示されます。両方の連携でコストを有効にすると、両方に二重のコストデータが表示されます。これを避けるため、新しい連携のコストは無効のままにしておくことをお勧めします。</li><li>**11日目（移行日）：** TikTokが切り替えを実施し、新しい連携へのアトリビューションを開始します。移行日から約1週間、従来のクリックがすべて期限切れになるまでは、インストールのアトリビューションデータが両方の連携に分かれます。<ul><li>新しい連携では、TikTokがSRNとしてデータを送信します。</li><li>従来の連携では、移行日前のクリックに対してAppsFlyerが引き続きアトリビューションする場合があります。</li></ul></li><li>**18日目（移行後）：** 従来の連携へのインストールのアトリビューションは終了し、新しい連携のみになります。<br />その後60日間は、従来の連携へのアプリ内イベントのアトリビューションが引き続き発生する場合があります。これらのイベントのポストバック送信を継続できるよう、従来の連携は連携タブで有効にしておくことをお勧めします。<br />新しい連携のコストが無効の場合は、この時点で有効にできます。二重のコストデータが表示されないよう、従来の連携のコストを無効にしてください。</li><li>**78日目（移行完了）：** 従来の連携を無効にします。 TikTokがSRNとして動作するため、アプリ内イベントのポストバックは不要になります。<br />従来の連携を無効にしても、従来のコスト連携を無効にしていない場合は、新しい連携に引き続き重複したコストデータが表示されます。</li></ul> |

<div id="see-also" />

> 📄 **関連記事**
>
> * <Anchor target="_blank" href="https://appsflyer.showpad.com/share/XB6r4QA1TN0wN63kqmslA">TikTokの新しいアドバンスSRN連携への移行</Anchor>
> * AppsFlyerの最新情報

<div data-zendesk-anchors="01H8JZVADPFQ4NTHMCB8PSCV6P=%E6%B3%A8%E6%84%8F h_01HDPFFJ6129APQF5DV3TV0SM2=%E9%96%A2%E9%80%A3%E8%A8%98%E4%BA%8B" />
