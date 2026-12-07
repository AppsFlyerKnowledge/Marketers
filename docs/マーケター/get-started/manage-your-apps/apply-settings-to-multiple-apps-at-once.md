---
title: 複数のアプリへの設定の一括適用
deprecated: false
hidden: false
metadata:
  keywords:
    - App Settings
    - Advertisers
    - Agencies
    - Developers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Platform essentials
    - Agencies
    - pm-guy-riesenberg
  created_at: '2026-09-09T09:10:13Z'
  edited_at: '2026-11-26T18:59:23Z'
  id: 50696362899089
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/50696362899089
---
> **At a glance:** アプリごとに同じ操作を繰り返す代わりに、同じ設定変更を複数のアプリに一括で適用できます。

<div id="about-bulk-app-settings" />

## アプリ設定の一括変更について

アプリ設定ページの一括設定機能を使用すると、複数のアプリに同じ設定変更を一括で適用できます。設定を一度変更すれば、対象となる他のアプリにも1回の操作で適用できます。

アプリ設定を開くには、サイドメニューから<strong>［設定］</strong>＞<strong>［アプリ設定］</strong>を選択します。または、<strong>［マイアプリ］</strong>でアプリを選択し、そのアプリのアプリ設定を開きます。

<div id="apply-a-setting-to-multiple-apps" />

## 複数のアプリへの設定の適用

<div id="note" />

> 📘 **注意**
>
> 一括変更の対象となるのは、次の条件をすべて満たすアプリです。設定がそのアプリのプラットフォームに対応していること、適用する値がまだ設定されていないこと、必要な前提条件を満たしていること、そして、そのアプリのアプリ設定に対する管理権限を持っていることが必要です。設定ごとの詳しい条件は、以下の**仕様と制限事項**を参照してください。

**設定変更を複数のアプリに適用するには：**

1. 設定を変更するアプリのアプリ設定を開き、トグル、ドロップダウン、スライダーなどで設定を変更します。

   <Image align="center" alt="Screenshot 2026-09-16 at 14.31.44.png" src="https://files.readme.io/8a1abce58e1e8da4af5899e2e03a2a7fe9e6e9b8e9a04c240585bfd3e7934126-50944987863825.png" width="2557px" />
2. 変更したフィールドの横にある<strong>［他のアプリにも適用］</strong>をクリックします。

   <Image align="center" alt="aap.png" src="https://files.readme.io/0f2144ca43c6db7ffe9967df5c2b2f2fe3e8cffdbefa77167ed9262a61511774-50945027652113.png" width="612px" />
3. アプリ名またはアプリIDで検索し、同じ変更を適用するアプリを選択します。この変更を適用できないアプリも一覧には表示されますが、グレー表示になります。そのアプリにカーソルを合わせると、理由を確認できます。

   <Image align="center" alt="Screenshot 2026-09-16 at 14.32.32.png" src="https://files.readme.io/95c79ce8c176e4a0836661a119ca12b1268b8874181d4fd78c96113e5339d6c9-50945018039953.png" width="1304px" />
4. 一覧の外側をクリックすると、一覧が閉じて選択内容が確定します。<strong>［他のアプリにも適用］</strong>ボタンは、選択したアプリ数を示すバッジに変わります。バッジをクリックすれば、いつでも選択内容を変更できます。

   <Image align="center" alt="ssa.png" src="https://files.readme.io/b93174999053cdbbf5591eb215e6cd10becbd2d1bcb699ff286a8b1523f8a8f0-50944987865361.png" width="1238px" />
5. 必要な設定について、同じ手順を繰り返します。
6. ページ下部で、他のアプリを選択していない場合は<strong>［変更を保存］</strong>を、一括変更するアプリを追加した場合は<strong>［確認して保存］</strong>をクリックします。どちらのボタンにも、変更の総数が括弧内に表示されます。

   <Image align="center" alt="Screenshot 2026-09-16 at 14.33.32.png" src="https://files.readme.io/6dfb050b984932023455af9022364b37534af276d7bb117ddb05ad0fc25d936c-50945018041489.png" width="2269px" />
7. 他のアプリを追加した場合は、<strong>［保存前の確認］</strong>画面で、各アプリの変更前と変更後の値を確認します。変更前の値には、各アプリで現在設定されている値が使用されます。確定する前であれば、任意の変更を一括適用の対象から除外できます。

   <Image align="center" alt="Screenshot 2026-09-16 at 14.33.38.png" src="https://files.readme.io/c22f67575fc8ac9cbd868c923b5addfe8c70529ee1183fa7231f080d1b54d18c-50945018042385.png" width="1286px" />
8. <strong>［確定して保存］</strong>をクリックします。最初に操作したアプリと、一括変更の対象に追加したすべてのアプリが、1回の操作で保存されます。

<div id="note-1" />

> 📘 **注意**
>
> Aggregated Advanced Privacyでは、変更が反映される前に必ず確認のステップが表示されます。リエンゲージメント計測では、一括変更する場合にのみ確認のステップが表示されます。

<div id="important" />

> 🚧 **重要**
>
> 一括変更の対象となるすべてのアプリが、同時に更新されます。結果は、次のいずれかになります。
>
> 1. 成功し、すべてのアプリが更新される。
> 2. 失敗し、どのアプリも更新されない。
>    1. 保存に失敗した場合は、再試行できます。

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| <span id="supported-settings-ships-first"></span>対応している設定（現在利用可能） | <ul><li>Aggregated Advanced Privacy（iOSのみ）</li><li>リエンゲージメント計測（iOS、Android）</li><li>リエンゲージメントコンバージョン間の最小間隔（iOS、Android）</li><li>SEOアトリビューション（有効化はiOS・Android、無効化はすべてのプラットフォーム）</li><li>IPアドレスのマスキング（Web以外のすべてのプラットフォーム）</li><li>ロイヤルユーザーの判定イベント（iOS、Android）</li><li>セッション間の最小間隔（iOS、Android）</li></ul> |
| <span id="supported-settings-coming-soon"></span>対応予定の設定 | 以下の設定の一括変更には、まだ対応していません。今後対応予定：<ul><li>リアトリビューション期間（モバイルは日単位、Webサイトは秒単位。1回の操作で両者をまとめて変更することはできません）</li><li>確率論的モデリング（すべてのプラットフォーム。あらかじめフィンガープリンティングが有効になっている必要があります）</li><li>タイムゾーン（すべてのプラットフォーム）</li><li>通貨（すべてのプラットフォーム）</li><li>アンインストール計測（iOSではP12証明書のアップロードが、AndroidではFirebaseの設定が事前に完了している必要があります）</li><li>再インストール検出（iOS、Android）</li></ul> |
| <span id="not-supported"></span>非対応の設定 | SDK認証（Dev key）、アプリストアの国、アプリ名の変更、iOSアンインストール計測用の証明書のアップロード、FirebaseプロジェクトID、代理店・パートナーのアカウント設定。 |
| <span id="why-an-app-might-be-grayed-out"></span>アプリがグレー表示になる理由 | グレー表示のアプリには、今回の変更を適用できません。次のいずれかの理由が表示されます。<ul><li>**プラットフォームの不一致：** そのアプリのプラットフォームには、対象の設定がありません。</li><li>**設定済み：** 適用しようとしている値が、そのアプリにすでに設定されています。</li><li>**前提条件を満たしていない：** 例えば、確率論的モデリングでは、あらかじめフィンガープリンティングがオンになっている必要があります。</li><li>**変更後の待機期間中：** タイムゾーンは、前回の変更から2日間は再変更できません。ツールチップに、再び変更可能になる日付が表示されます。</li><li>**権限なし：** そのアプリのアプリ設定に対する管理権限がありません。</li></ul> |
| <span id="limits"></span>上限 | 一括変更の対象に含められるアプリの数に、実質的な上限はありません。 |

<div id="see-also" />

> 📄 **関連情報**
>
> * <Anchor target="_blank" href="/marketers/ja/docs/app-settings">アプリ設定</Anchor>

<div data-zendesk-anchors="about-bulk-app-settings=%E3%82%A2%E3%83%97%E3%83%AA%E8%A8%AD%E5%AE%9A%E3%81%AE%E4%B8%80%E6%8B%AC%E5%A4%89%E6%9B%B4%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01N1A2B3C4D5E6F7G8H9J0K1L2=%E3%82%A2%E3%83%97%E3%83%AA%E8%A8%AD%E5%AE%9A%E3%81%AE%E4%B8%80%E6%8B%AC%E5%A4%89%E6%9B%B4%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 apply-a-setting-to-multiple-apps=%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%AE%E9%81%A9%E7%94%A8 h_02N1A2B3C4D5E6F7G8H9J0K1L2=%E8%A4%87%E6%95%B0%E3%81%AE%E3%82%A2%E3%83%97%E3%83%AA%E3%81%B8%E3%81%AE%E8%A8%AD%E5%AE%9A%E3%81%AE%E9%81%A9%E7%94%A8 h_01M25MDHN4Q2TDAZHPGSXQFQKR=%E6%B3%A8%E6%84%8F h_01M22PVGBQT0V9BSE1Y37V0KB8=%E6%B3%A8%E6%84%8F-1 h_01M22PVGBQQAFHMR7XDYB2BMXN=%E9%87%8D%E8%A6%81 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_03N1A2B3C4D5E6F7G8H9J0K1L2=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01M22PVGBQ8BZN09TZ2S4A70SW=%E9%96%A2%E9%80%A3%E6%83%85%E5%A0%B1" />
