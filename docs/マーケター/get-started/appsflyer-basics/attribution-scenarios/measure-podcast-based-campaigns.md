---
title: ポッドキャスト広告キャンペーンの計測
metadata:
  keywords:
    - Advertisers
    - Agencies
    - audio
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2019-12-22T15:49:12Z'
  edited_at: '2026-11-18T16:44:45Z'
  id: 360004494318
  locale: ja
  section: Attribution scenarios
  section_id: 6551328497041
  url: https://support.appsflyer.com/hc/ja/articles/360004494318
---
> **概要：** AppsFlyerが提供する複数のソリューションを活用し、ポッドキャストで配信するモバイルアプリ広告のアトリビューション計測に対応できます。

<div id="podcast-attribution-methods" />

## ポッドキャスト広告のアトリビューション計測方法

ポッドキャストは、モバイルユーザーの獲得にまだ十分活用されていない流入元です。ポッドキャストのリスナーはモバイルアプリ広告に好意的に反応する可能性がありますが、アトリビューションの計測が課題となります。これは、ポッドキャストには、インプレッションやクリックを発生させる視覚的なインターフェイスがないためです。

ただし、次の方法を使えば、こうした制約を回避してポッドキャスト広告のアトリビューションを計測できます。

* 専用ランディングページの利用
* 専用のポッドキャストアプリからOneLinkのクリックを送信

<div id="dedicated-landing-page" />

### 専用ランディングページの利用

ポッドキャストでモバイルアプリを宣伝する場合、通常はアプリ名を伝え、リスナーに検索を促す形で行動を呼びかけます（CTA）。

* 専用ランディングページを使用する場合は、CTAでランディングページの特定のWebアドレスを案内します。
* このページに、OneLinkを設定したボタンやバナーなどの要素を配置します。コードを書かずにランディングページ用の動的なバナーを簡単に作成するには、<Anchor target="_blank" href="/marketers/ja/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banners</Anchor>の使用を推奨します。
* これらの要素に反応してモバイルアプリをインストールしたユーザーは、OneLinkのパラメータに基づいてアトリビューション計測されます。

<div id="example" />

> 📄 **例**
>
> Joe Roganのポッドキャストでアプリを宣伝し、専用のランディングページを使用することにしました。
>
> Joeは喫煙しながらアプリを紹介し、最後に「[www.greatapp.com/joe](https://www.greatapp.com/joe)にアクセスすると25%割引になります」と案内します。
>
> ランディングページには、OneLink URLを設定した［**アプリをダウンロード**］バナーを配置します。 URLには、メディアソース「podcast」（&pid=podcast）とキャンペーン名「joe」（&c=joe）が含まれています。
>
> OneLink URLをクリックしてアプリをインストールしたユーザーは、AppsFlyer上でメディアソース「podcast」、キャンペーン「joe」の成果として計測されます。

<div id="firing-onelink-click-from-a-podcast-app" />

### ポッドキャストアプリからOneLinkのクリックを送信

この方法では、視覚的なインターフェイスがなくても、専用のランディングページへのアクセスを介さずにユーザーのアトリビューションを計測できます。

* ユーザーが広告に接触した際に、ポッドキャストアプリからOneLink URLのクリック（またはインプレッション）を送信します。
* 通常は広告の終了時に送信しますが、別のタイミングに設定することもできます。
* ポッドキャスト広告を聞いた後にアプリをインストールしたユーザーは、OneLinkのパラメータに基づいてアトリビューション計測されます。

<div id="example-1" />

> 📄 **例**
>
> リスナーが広告を聞いた直後にOneLinkのクリックを送信できるポッドキャスト「Making history」で、アプリを宣伝することにしました。
>
> OneLink URLには、デバイスID、メディアソース「podcast」（&pid=podcast）、キャンペーン名「making history」（&c=making%20history）が含まれています。
>
> 広告ではアプリ名を何度か紹介しますが、特定のURLは案内しません。それでも、アプリをインストールしたユーザーは、AppsFlyer上でメディアソース「podcast」、キャンペーン「making history」の成果として計測されます。

<div id="who-gets-the-attribution" />

#### アトリビューションの対象となるメディアソース

AppsFlyerでは、「podcast」というメディアソースは、連携済みパートナーではなくカスタムメディアソースとして扱われます。ただし、ポッドキャストアプリの運営者がAppsFlyerと連携すれば、自社の成果として計測されたインストールのポストバックを受信できます。ポッドキャストアプリの運営者は、AppsFlyerのパートナー開発チームまで<Anchor target="_blank" href="https://www.appsflyer.com/get-started/partners">お問い合わせ</Anchor>ください。

<div data-zendesk-anchors="podcast-attribution-methods=%E3%83%9D%E3%83%83%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%E5%BA%83%E5%91%8A%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E6%96%B9%E6%B3%95 01JB9NB6DY4ZTS1VAK9S0QSM2R=%E3%83%9D%E3%83%83%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%E5%BA%83%E5%91%8A%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E8%A8%88%E6%B8%AC%E6%96%B9%E6%B3%95 dedicated-landing-page=%E5%B0%82%E7%94%A8%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E5%88%A9%E7%94%A8 01JB9NB6E5BHETTEY7Q0WD8JXE=%E5%B0%82%E7%94%A8%E3%83%A9%E3%83%B3%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%AE%E5%88%A9%E7%94%A8 01JB9NB6E9DZXTJTGDPT6HA3FS=%E4%BE%8B firing-onelink-click-from-a-podcast-app=%E3%83%9D%E3%83%83%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%E3%82%A2%E3%83%97%E3%83%AA%E3%81%8B%E3%82%89onelink%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%92%E9%80%81%E4%BF%A1 01JB9NB6EANCCA0FG7ZQY48VSB=%E3%83%9D%E3%83%83%E3%83%89%E3%82%AD%E3%83%A3%E3%82%B9%E3%83%88%E3%82%A2%E3%83%97%E3%83%AA%E3%81%8B%E3%82%89onelink%E3%81%AE%E3%82%AF%E3%83%AA%E3%83%83%E3%82%AF%E3%82%92%E9%80%81%E4%BF%A1 01JB9NB6EDW22XGAM2HCA3CY9Q=%E4%BE%8B-1 who-gets-the-attribution=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AF%BE%E8%B1%A1%E3%81%A8%E3%81%AA%E3%82%8B%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9 01JB9NB6EDFJ3YNP1JYKDGPHEX=%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E5%AF%BE%E8%B1%A1%E3%81%A8%E3%81%AA%E3%82%8B%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%82%BD%E3%83%BC%E3%82%B9" />
