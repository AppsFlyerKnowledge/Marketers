---
title: リマーケティング向けIncrementalityの検証手順
metadata:
  keywords:
    - Advertisers
    - Premium
    - Marketers
    - Incrementality
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-niv-klein
    - Marketers
    - Incrementality
  created_at: '2020-10-12T19:26:09Z'
  edited_at: '2026-11-26T15:01:36Z'
  id: 360014225577
  locale: ja
  section: Incrementality for remarketing
  section_id: 6551378485649
  url: https://support.appsflyer.com/hc/ja/articles/360014225577
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **概要**　Incrementalityで検証を実施し、リマーケティングキャンペーンが実際に生み出した効果を把握します。

<Image align="center" alt="KB_toggle_final.jpg" src="https://files.readme.io/4de8c3ff1edaaae77fc0571de6125b25c884bcc4e4ac67471fc90610298866e1-30780522054801.jpg" />

<div id="about-the-experiment" />

## 検証について

<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview">Incrementality</Anchor>の検証では、A/Bテストでリマーケティングキャンペーンによって発生したコンバージョンと、キャンペーンがなくても発生していたコンバージョンとの差を正確に計測し、キャンペーンの純増効果を把握します。

結果は、マーケティングへの投資で実際にどれだけの価値が生まれたかを判断するうえで重要です。 Incrementalityの検証を使うと、チャネルやキャンペーンごとの効果を客観的に把握できるため、予算配分やキャンペーンの最適化について、より的確に判断できます。

AppsFlyerでは、オーディエンスの作成時点から手順を自動化し、Incrementalityの検証を簡単に実施できるようにしています。［純増効果を計測］トグルが有効になっていると、新しいオーディエンスが連携先のメディアパートナーとコントロールグループに自動で振り分けられます。コントロールグループは、パートナーに送信しないオーディエンスの一部で、検証に欠かせません。オーディエンスを保存すると、Incrementalityの検証が自動的に作成されます。パートナー側でキャンペーンを開始し、正しいキャンペーンが紐づいていることを確認すると、Incrementalityダッシュボードで検証結果を確認できます。

<div id="get-started" />

## 検証を始める

Incrementalityはプレミアム機能です。契約後、以下の手順で検証を始めます。各手順の詳細は、以下の[検証の設定](/docs/run-an-incrementality-for-remarketing-experiment#set-up-the-experiment)を参照してください。

|  | 手順 |
| --- | --- |
| 1 | [**検証の目的を明確にする**](/docs/run-an-incrementality-for-remarketing-experiment#know-your-test-objectives)<br /><br />検証結果を施策に活かせるよう、目的と予想される結果についての仮説を明確にします。 |
| 2 | [**対象オーディエンスの作成とグループ分け**](/docs/run-an-incrementality-for-remarketing-experiment#create-the-target-audience-and-split-groups)<br /><br /><Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiences</Anchor>で、次の作業を行います。<ul><li>オーディエンスを設定します。</li><li>オーディエンスをアドネットワークに連携します。</li><li>Incrementalityを契約している場合、2023年1月11日より後に作成したオーディエンスではトグルが有効になっており、テストグループとコントロールグループに自動で分割されます。<br />AppsFlyer Audiencesはテストグループのユーザーをアドネットワークにアップロードし、コントロールグループのユーザーは送りません。</li></ul> |
| 3 | [**キャンペーンと検証の開始**](/docs/run-an-incrementality-for-remarketing-experiment#launch-the-campaign-and-experiment)<ul><li>アドネットワーク側で、オーディエンスに含まれるユーザーを対象としたキャンペーンを作成し、配信を開始します。</li><li>Incrementalityを契約している場合は、検証が自動的に作成されます。</li></ul>テストグループのユーザーには広告が配信されます。コントロールグループのユーザーには広告が配信されません。 |
| 4 | [**結果の分析**](/docs/run-an-incrementality-for-remarketing-experiment#analyze-the-results)<ul><li>純増効果の分析結果は、<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#incrementalityダッシュボード">Incrementalityダッシュボード</Anchor>に表示されます。</li><li>行単位のユーザーデータは、Data Locker経由で<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#ローデータレポート">Incrementalityのローデータレポート</Anchor>から取得できます。</li></ul>適切に実施した検証から得られる知見を活かすことで、マーケティングキャンペーンの効果を最大化するための改善につなげられます。たとえば、対象オーディエンスに響くメッセージ、最適なクリエイティブやプロモーション、最も効果的なメディアソースなどを見極められます。 |

<div id="set-up-the-experiment" />

## 検証の設定

<div id="know-your-test-objectives" />

<Accordion title="検証の目的を明確にする">

検証では、何を調べるか（変数）と、どのような結果を予想するか（仮説）を明確にすることが重要です。以下の表に、検証を設計する際の指針とベストプラクティスを示します。

| 変数 / 仮説 | 指針とベストプラクティス |
| --- | --- |
| オーディエンス | 検証対象のオーディエンスの条件を記述します。 AppsFlyer Audiencesで設定済みのオーディエンスを選択するか、検証条件に合う新しいオーディエンスを作成します。 |
| オーディエンスの規模 | ユーザー数の多いオーディエンスと、コンバージョン率の高いイベントを選択します。サンプルが大きいほど、<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#statistical-significance">統計的に有意な結果</Anchor>が得られる可能性が高くなります。<br /><br />**ベストプラクティス**　5万人以上のオーディエンスを、1～3社のアドネットワークとコントロールグループに分割します。 |
| キャンペーン | キャンペーンの内容を記述します。メッセージやインセンティブなどが含まれます。 |
| コントロールグループの割合 | オーディエンスの15%がコントロールグループとして自動で設定されます。推奨範囲は15～25%です。 |
| テストグループ | 検証対象のアドネットワークを決めます。オーディエンスは各ネットワークに均等に振り分けられます。ネットワークごとに送信する割合は調整できます。<br /><br />**ベストプラクティス**　アドネットワークは1～3社を選びます。 |
| 仮説 | 検証で予想される結果を明確にします。<br /><br />実施前に結果を予想することは意外に感じるかもしれませんが、仮説を立てておくと結果を解釈しやすくなるため、検証設計の重要なステップです。<br /><br /><strong>ベストプラクティス</strong>　曖昧な見積もりを避け、具体的な割合を使って確かめやすい仮説を立てます。たとえば、次のような仮説を比較します。<ul><li><strong><em>「アップグレードを購入するユーザーが15%増える」</em></strong>という仮説は、容易に検証できます。</li><li><strong><em>「アップグレードを購入するユーザーが大幅に増える」</em></strong>という仮説は、検証が難しくなります。</li></ul> |

<div id="example" />

> 📄 **例**
>
> 上記の指針に沿って、たとえば次のように検証を設計できます。
>
>
>
> | 変数 / 仮説 | 例 |
> | --- | --- |
> | オーディエンス | 登録は完了したものの、購入には至っていないユーザー |
> | オーディエンスの規模 | 100,000人 |
> | キャンペーン | 指定期間内に購入したユーザーに割引クーポンを提供するキャンペーン |
> | コントロールグループの割合 | オーディエンスの15% |
> | テストグループ | オーディエンスの残りのユーザーを次のネットワークに送信します。<br /><br />* ネットワークA（オーディエンスの42%）<br />* ネットワークB（オーディエンスの43%） |
> | 仮説 | テストグループでリマーケティングキャンペーンに反応して購入するユーザーの割合は、コントロールグループで購入するユーザーの割合を10%上回ります。 |

</Accordion>

<div id="create-the-target-audience-and-split-groups" />

<Accordion title="対象オーディエンスの作成とグループ分け">

目的を明確にしたら、検証対象のオーディエンスを設定します。

1. AppsFlyer Audiencesで<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#オーディエンスの作成と管理">オーディエンスを作成します</Anchor>。検証設計の要件を満たす既存のオーディエンスを分割して使うこともできます。
2. 選択したオーディエンスの<strong>［接続］</strong>タブで、次の操作を行います。
   * オーディエンスを1～3社のアドネットワークパートナーに連携します。
   * <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#audience-split-and-control-groups">オーディエンスを分割する</Anchor>トグルが有効になっていることを確認します（**Incrementalityを契約している場合、2023年1月11日より後に作成したオーディエンスでは自動で有効になります**）。無効になっている場合は、トグルをクリックして有効にします。  
     <Image align="center" alt="Measure_inc_impact_toggle.jpg" src="https://files.readme.io/a04b3be68fcc00d62e6a92391fbbea685ca2bfcbf83bd5678660c6a1b8c58fc2-30780493858065.jpg" />
   * コントロールグループの割合は15%（推奨）に自動で設定されます。
   * 残りのユーザーは、選択したアドネットワークパートナーに均等に振り分けられます。
     * コントロールグループを含め、振り分ける割合の合計が100%になるようにしてください。

分割が有効な状態でオーディエンスを保存すると、Incrementalityの検証が自動で開始されます（Incrementalityの契約者のみ）。自動作成された検証は、タイトルの先頭に「[Auto]」が付いた状態でIncrementalityダッシュボードに表示されます。

<Image align="center" alt="Auto_before_title.jpg" src="https://files.readme.io/fdab39eee29240ae0d9b907f7c6504a9e08e470454d5f8e43933512c65db15d4-30780522066833.jpg" />

**注意**

* 検証中にオーディエンスの設定を変更しないでください。パートナー、オーディエンス名、その他の設定を変更すると、統計分析の精度が損なわれます。  
  **ベストプラクティス**　検証の終了後であっても、過去に検証したオーディエンスの定義を変更する必要がある場合は、まずオーディエンスを複製し、複製した方を変更してください。こうすることで、Incrementalityダッシュボードに表示される履歴データの整合性を保てます。
* 既存のオーディエンスの分割やパートナーの設定を変更すると、現在のIncrementality検証は終了し、新しい検証が作成されます。
* #### <span id="check-for-audience-expansion-features"></span>オーディエンス拡張機能の確認

Meta AdsとGoogle Adsには、設定済みのオーディエンスリスト以外にも配信してリーチを広げるオプション機能があります。この機能が有効なままだと、Incrementalityの検証に偏りが生じ、結果が不正確になります。**この機能が無効になっていることを確認してください。**

Meta Adsでは、この機能は［Advantageカスタムオーディエンス］と呼ばれます。広告セット単位で表示され、デフォルトで有効になっています。

<Image align="center" alt="image__4_.png" src="https://files.readme.io/a0bee1bbb2c6521007146a5ac70de52ce821f459fd2aece127a97a2e0b75c93d-30780493862033.png" width="458px" />
Google Adsでは、［オーディエンスの拡張］と呼ばれます。

<Image align="center" alt="Google_Ads_Incrementality_limitation_cropped.jpg" src="https://files.readme.io/042aac534d0a527753b643bb63a52f59889219ebda922cc04f8a61c5984afb80-30780493867409.jpg" width="436px" />

</Accordion>

<div id="launch-the-campaign-and-experiment" />

<Accordion title="キャンペーンと検証の開始">

**次の作業を行います。**

<div id="1-configure-campaigns-on-ad-networks" />

#### 1. アドネットワーク側でのキャンペーン設定

まず、オーディエンス内のユーザーを配信対象とするキャンペーンを作成し、オーディエンスのアップロード先の各アドネットワークで配信を開始します。

* **重要**　正確な検証結果を得るため、検証対象のオーディエンスに含まれるユーザー**だけ**に配信するよう設定してください。ほかのオーディエンスからユーザーを追加しないでください。
* オーディエンスを新規作成した場合、アドネットワーク側で利用可能になるまで最大24時間かかることがあります。

<div id="2-ensure-the-correct-campaign-is-linked-to-the-experiment" />

#### 2. 検証に紐づけるキャンペーンの確認

［純増効果を計測］トグルが有効な状態で新しいオーディエンスを作成するか、既存のオーディエンスでトグルを有効にすると、新しいIncrementality検証が自動で開始されます。最も関連性の高いキャンペーンが検証に自動で紐づきます。必要に応じて変更できます。

**キャンペーンを紐づける、または変更するには、次の手順に従います。**

1. **Incrementalityダッシュボード**で対象の検証を開き、<strong>［検証を編集］</strong>をクリックします。

<Image align="center" alt="Edit_experiment.jpg" src="https://files.readme.io/f478737e2a8db560a5ea33b287fe8f41587ec1f743c1bc01ba15ab6ce72478e9-30780493873425.jpg" width="642px" />

または

**Audiences**で対象のオーディエンスを探し、［Incrementality］列の<strong>［+ キャンペーンを紐づける］</strong>をクリックします。

<Image align="center" alt="Link_campaign__audiences_status_.jpg" src="https://files.readme.io/5da762448fb731843fef0aec66ae826ed6922a5dd213a78ccd93f544b21fcfdc-small-30780522084625.jpg" width="768px" />

キャンペーンを紐づけるウィンドウが表示されます。

<Image align="center" alt="Link_campaign_to_experiment_window.jpg" src="https://files.readme.io/9492444847bfc6a26778624d72d5b468acc62b705530db66d0bd0fdff89f5e89-30780493883409.jpg" width="506px" />

2. アドネットワークごとに該当するキャンペーンを選択します。

**注意**　ドロップダウンには、メディアパートナーから取得したキャンペーンが表示されます。データが利用できる場合、キャンペーンは対象のオーディエンスへの配信に使われている可能性が高い順に表示されます。最上位の候補があらかじめ選択されています。

3. <strong>［保存］</strong>をクリックします。

キャンペーンが検証に紐づきます。

<div id="manually-create-an-experiment" />

#### 検証の手動作成

Incrementalityを契約しており、2023年1月11日より後にオーディエンスを作成した場合は、検証を手動で作成する必要はありません。オーディエンスの検証は自動作成され、Incrementalityダッシュボードでは検証タイトルの先頭に「[Auto]」が付きます。以前作成したオーディエンスを使うなどの理由で検証を手動で作成する場合は、以下の手順に従います。

**Incrementalityで新しい検証を手動で作成するには、次の操作を行います。**

* AppsFlyerのサイドメニューで、**［最適化］** > <strong>［Incrementality］</strong>を選択します。
* **Incrementalityの検証一覧**で、<strong>［新しい検証］</strong>ボタンをクリックします。
* ウィザードの手順に沿って検証を作成します。各ステップには詳しい手順が表示されます。

  <div id="notes" />

  > 📘 **注意**
  >
  > 　**オーディエンスの設定**
  >
  > <Image align="center" alt="" src="https://files.readme.io/e956b50df1931b190206f42b48a8f2f061937fe1f25c96801a416d287d7eb3f5-30780493888273.png" width="603px" />
  >
  > ウィザードのステップ2では、**オーディエンスのユーザーを検証対象に含める起点日**を選択します。
  >
  > デフォルトでは、コントロールグループを含めてオーディエンスを初めて分割した日です。次のいずれかに該当する場合は、正確に検証できるよう日付を変更してください。
  >
  > * 選択したオーディエンスの定義（<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#ルールセットについて">オーディエンスのセグメント分けルール</Anchor>、<Anchor target="_blank" href="/marketers/ja/docs/audiences-guide#user-identifier-device-id-vs-customer-id">ユーザー識別子</Anchor>など）を変更した場合 → オーディエンスの定義を最後に変更した日に設定します。
  > * 既存のオーディエンスで新しいキャンペーンを検証する場合 → 新しいキャンペーンの配信開始日に設定します。
  >
  > **ウィザードのステップ3　対象の設定**
  >
  > <Image align="center" alt="Step_3_Set_targets.jpg" src="https://files.readme.io/9c58ad61463b1751f5ad8b2c5235d6d61b13baa156db56d5edeb156debbcfeaa-30780522104081.jpg" />
  >
  > 対象のアプリとKPIを選びます。
  >
  > **注意**　ここで選択しなかったKPIも、検証の終了後に確認できます。
  >
  > **ウィザードのステップ4**　**内容の確認**
  >
  > <Image align="center" alt="" src="https://files.readme.io/75c90dc66cff6abc772a352d81b6b57498e5915da66efaa83a754d9a5a08be70-30780522113681.png" width="583px" />
  >
  > ウィザードのステップ4で、**検証期間**を設定します。
  >
  > * デフォルトでは、作成時点から30日間、検証を実施します。これが検証の推奨最短期間です。
  > * 手動で停止するまで検証を継続する場合は、<strong>［検証を無期限で継続］</strong>を選択します。


</Accordion>

<div id="analyze-the-results" />

<Accordion title="結果の分析">

紐づけたキャンペーンの配信をアドネットワーク側で開始してから約48時間後に、<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#incrementalityダッシュボード">Incrementalityダッシュボード</Anchor>で初回の検証結果を確認できるようになります。結果は<Anchor target="_blank" href="/marketers/ja/docs/about-data-freshness-and-timezone-support#eod">日次</Anchor>で更新されます。<Anchor target="_blank" href="/marketers/ja/docs/understand-incrementality-for-remarketing-experiment-alerts">検証ページにアラート</Anchor>が表示されることがあります。アラートでは、結果の精度を損なうおそれのある問題と、その対処方法を確認できます。

<Anchor target="_blank" href="/marketers/ja/docs/incrementality-for-remarketing-overview#ローデータレポート">Incrementalityのローデータレポート</Anchor>は、Data Lockerから取得できます。

</Accordion>

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/audiences-guide">Audiencesガイド</Anchor>