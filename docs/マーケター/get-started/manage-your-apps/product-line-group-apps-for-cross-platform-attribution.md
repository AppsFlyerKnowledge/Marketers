---
title: プロダクトライン｜クロスプラットフォームアトリビューション用のアプリのグループ化
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Cross-Platform Measurement
  created_at: '2025-09-30T07:06:57Z'
  edited_at: '2026-11-26T18:59:14Z'
  id: 39524780935185
  locale: ja
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ja/articles/39524780935185
---
> **概要：** プロダクトラインを使用して、同じブランドの各プラットフォーム向けアプリをグループ化します。共通のカスタマーユーザーID（CUID）を使用すると、モバイル、Web、CTVアプリをまたぐアトリビューションを行い、ユーザージャーニーを把握できます。

<div id="about-product-line" />

## プロダクトラインについて

プロダクトラインは、同じアプリの異なるプラットフォーム向けバージョン（Android、iOS、Web、CTVなど）を、1つのブランドのもとにまとめる機能です。アプリの管理を簡素化し、カスタマーユーザーID（CUID）に基づいて、プラットフォームをまたぐアトリビューションを行えます。

プロダクトラインでは、次のことが可能です。

* デバイスをまたいだユーザーの顧客生涯価値（LTV）の計測
* プラットフォームをまたいだ行動の分析
* 同じブランドのアプリを社内管理用にグループ化
* クロスプラットフォームのリエンゲージメント計測の有効化

  注意：クロスプラットフォームのリエンゲージメント計測の利用は任意です。有効にすると、再訪ユーザーによるアトリビューション対象の行動を、プラットフォームをまたいでそのユーザーの再利用を促したメディアソースに紐づけられます。詳しくは、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-re-engagement-attribution">クロスプラットフォームのリエンゲージメント計測</Anchor>を参照してください。

例えば、ユーザーがiOSでアプリをインストールし、PlayStationアプリでログインした後、Samsung TVでコンテンツをストリーミング視聴した場合、その一連の行動を1人のユーザーのジャーニーとして確認できます。

プロダクトラインのより詳しい概要は、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-attribution">ユーザーベースのクロスプラットフォームアトリビューション</Anchor>を参照してください。

<div id="how-to-set-up-a-product-line" />

## プロダクトラインの設定方法

<div id="prerequisites" />

### 前提条件

* <strong>CUID（カスタマーユーザーID）</strong>には、すべてのプラットフォームで共通の識別子（ログインIDやハッシュ化したメールアドレスなど）を使用する必要があります。
* **SDKまたは**[**S2S**](https://dev.appsflyer.com/hc/docs/set-customer-user-id)**でCUIDを設定します。**
* デバイスやセッションをまたいで同じユーザーを識別できるよう、アプリの起動ごとにCUIDが設定されることを確認してください。

<div id="how-to-create-a-product-line" />

### プロダクトラインの作成方法

1. <strong>［マイアプリ］</strong>に移動します。
2. 上部バーで<strong>［プロダクトラインを作成］</strong>をクリックします。
3. 含めるアプリを最大30個選択し、<strong>［作成］</strong>をクリックします。
4. 新しいウィンドウで、次の設定を行います。
   1. <strong>［プロダクトライン名］</strong>を入力します。
   2. <strong>［クロスプラットフォームでの計測と分析を開始］</strong>を有効にします。  
      注意：有効にしないと、クロスプラットフォームアトリビューションは機能しません。
   3. <strong>［休眠期間］</strong>を選択します。
   4. クロスプラットフォームのリエンゲージメント計測をオンにするかどうかを選択します。
      1. <strong>［リエンゲージメント期間］</strong>を選択します。
      2. <strong>［リエンゲージメントの休眠期間］</strong>を選択します。
5. 右側に、プロダクトラインに含まれるすべてのアプリが表示されます。
6. <strong>［作成］</strong>をクリックします。
7. **CUIDの実装手順**を開発者に送ります。

**注意：** クロスプラットフォームのリエンゲージメントアトリビューションは、クロスプラットフォームアトリビューションを前提として機能します。リエンゲージメント計測を有効にするには、まずプロダクトラインを作成し、クロスプラットフォームアトリビューションを有効にして、有効なCUIDを含むイベントを送信する必要があります。プラットフォームをまたいだリエンゲージメントアトリビューションの仕組みは、<Anchor target="_blank" href="/marketers/ja/docs/beta-user-based-cross-platform-re-engagement-attribution">クロスプラットフォームのリエンゲージメントアトリビューション</Anchor>を参照してください。

<div id="how-to-remove-an-app-from-a-product-line" />

<Accordion title="プロダクトラインからアプリを除外する方法">

<div id="important" />

> 🚧 **重要！**
>
> プロダクトラインからアプリを除外することは推奨していません。アプリを除外または移動すると、そのアプリのクロスプラットフォームアトリビューション設定がリセットされます。新しい紐づけを作成するまで、以降のイベントはクロスプラットフォームアトリビューションの対象になりません。

1. <strong>［マイアプリ］</strong>に移動します。
2. <strong>［プロダクトライン］</strong>セクションで、編集するプロダクトラインをクリックします。
3. ウィンドウの右側に、プロダクトラインに含まれるすべてのアプリが表示されます。
4. 除外するアプリにカーソルを合わせ、そのアプリの<strong>［X］</strong>をクリックします。
5. アプリを除外した後、ウィンドウ下部の<strong>［更新］</strong>をクリックします。

</Accordion>

<div id="how-to-add-an-app-to-a-product-line" />

<Accordion title="プロダクトラインにアプリを追加する方法">

1. <strong>［マイアプリ］</strong>に移動します。
2. <strong>［すべてのアプリ］</strong>セクションで、追加するアプリにカーソルを合わせ、チェックボックスを選択します。
3. 上部のバナーで<strong>［プロダクトラインに追加］</strong>を選択します。
4. アプリを追加するプロダクトラインを選択します。
5. プロダクトラインのウィンドウで内容に間違いがないことを確認し、ウィンドウ下部の<strong>［更新］</strong>をクリックします。

</Accordion>

<div id="how-to-delete-a-product-line" />

<Accordion title="プロダクトラインの削除方法">

<div id="important-1" />

> 🚧 **重要！**
>
> プロダクトラインを削除することは推奨していません。プロダクトラインを削除すると、そのクロスプラットフォームアトリビューション設定がリセットされます。新しい紐づけを作成するまで、以降のイベントはクロスプラットフォームアトリビューションの対象になりません。

1. <strong>［マイアプリ］</strong>に移動します。
2. <strong>［プロダクトライン］</strong>セクションで、削除するプロダクトラインの3点メニューをクリックします。
3. <strong>［プロダクトラインを削除］</strong>を選択します。

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

| 項目 | 説明 |
| --- | --- |
| アプリのグループ化 | 同じブランドのアプリである必要があります。 |
| アプリ数の上限 | プロダクトラインごとに最大30個 |
| 所属できるプロダクトラインは1つのみ | 1つのアプリが同時に所属できるプロダクトラインは1つのみです。 |
| CUIDの要否 | クロスプラットフォームアトリビューションを行う場合にのみ必須 |
| 休眠からの復帰判定期間 | 14～390日（デフォルト：90日） |
| アプリ除外の影響 | アプリを除外すると、アトリビューション設定がリセットされます。<br /><br />プロダクトラインからアプリを除外すると、それ以降のクロスプラットフォームアトリビューションに影響します。<br /><br />• イベントはプロダクトラインに所属するアプリから送信される必要があるため、除外したアプリで今後発生するアプリ内イベントは、そのプロダクトラインでのクロスプラットフォームアトリビューションの対象になりません。<br /><br />• 過去の結果がさかのぼって再処理されることはありません。 |

<div id="faqs" />

## よくある質問

**アプリの整理だけを目的に、プロダクトラインを使用できますか？**  
はい。クロスプラットフォームのトグルを<strong>［オフ］</strong>にしておけば、管理目的でのみアプリをグループ化できます。

**プロダクトラインからアプリを除外するとどうなりますか？**  
プロダクトラインからアプリを除外することは推奨していません。アプリを除外または移動すると、そのアプリのクロスプラットフォームアトリビューション設定がリセットされます。新しい紐づけを作成するまで、以降のイベントはクロスプラットフォームアトリビューションの対象になりません。

**プロダクトラインを作成すると、従来のAppsFlyerのアトリビューション結果に影響しますか？**

いいえ。プロダクトラインを作成しても、従来のAppsFlyerのデバイス単位のアトリビューション結果には影響しません。

<div data-zendesk-anchors="about-product-line=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01K6CQ3YXD9QGGMM08WJWNKX65=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 how-to-set-up-a-product-line=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95 h_01K6CQ3YXHBXVHE2V0WATR74T5=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95 prerequisites=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 h_01K6CQ3YXHXXYXKKQ3Q7B6N9JQ=%E5%89%8D%E6%8F%90%E6%9D%A1%E4%BB%B6 how-to-create-a-product-line=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AE%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95 h_01K6CQ3YXKBMS7NZSH0GSJMTBM=%E3%83%97%E3%83%AD%E3%83%80%E3%82%AF%E3%83%88%E3%83%A9%E3%82%A4%E3%83%B3%E3%81%AE%E4%BD%9C%E6%88%90%E6%96%B9%E6%B3%95 h_01K6CQ8MJFXS6WNWE0GPV18NPT=how-to-remove-an-app-from-a-product-line h_01K6CQPY31VW8BS7DR2TSKRPZZ=%E9%87%8D%E8%A6%81 h_01K6CQ8MJFRD9R9SNZ84D6QQB4=how-to-add-an-app-to-a-product-line h_01K6CQ8MJF61375RE001YMMS4E=how-to-delete-a-product-line h_01K6CQPY31DB9DKQJEBX1PXDPT=%E9%87%8D%E8%A6%81-1 traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01K6CQ3YXZM5F0DVGTAQNHHN9B=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 faqs=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F h_01K6CQD81T4VNMMNVH0X9SZ1TT=%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F" />
