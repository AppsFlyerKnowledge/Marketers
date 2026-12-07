---
title: PCユーザーへのアプリリンクのSMS送信
metadata:
  keywords:
    - Advertisers
    - Developers
    - Marketers
    - QR-to-App
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - QR-to-App
  created_at: '2019-11-21T09:13:52Z'
  edited_at: '2026-11-26T15:00:46Z'
  id: 360003799658
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/360003799658
---
> **概要：** SMS配信サービスとOneLinkを使用して、PCユーザーをモバイルアプリへ誘導します。

<Image align="center" alt="text-me-the-app-web-form.png" src="https://files.readme.io/d28b843ab7528138b4d85b147b8d613efde740d354238227b0f123030fa3a1de-360004940018.png" />

## はじめに

自社でWebアプリとモバイルアプリの両方を提供している場合、PCでWebアプリを利用しているユーザーが、モバイルアプリもインストールしたいと考えることがあります。

アプリのインストールをスムーズにし、ユーザー体験を向上させるために、アプリへの直接リンクをSMSで送信できます。これは、ユーザーが最もすばやくアプリをインストールできる方法です。

モバイルデバイスでアプリストアを開き、アプリを探してインストールする手間を省けます。ユーザーの手間と時間を減らすことで、モバイルアプリのインストールにつながりやすくなります。

> 📘 **注意**
>
> <Anchor target="_blank" href="/marketers/ja/docs/qr-to-app-conversion">PCからアプリへの誘導</Anchor>には、OneLinkで生成したQRコードをPC向けサイトに掲載するだけで利用できる別の方法もあります。

## 必要な準備

PCユーザーにモバイルアプリへのリンクをSMSで送信するには、次のものが必要です。

1. Twilio、AWS SNS、bandwidth.comなどのSMS配信サービスのアカウント。
2. ユーザーにリンクをSMSで送信する処理を実行できるバックエンド環境。
3. <Anchor target="_blank" href="/marketers/ja/docs/onelink-guide">OneLink</Anchor>など、複数のプラットフォームに対応したカスタムリンク。

## 設定

以下では、準備が必要な各項目について説明します。

### アプリリンクをSMSで送信するための配信サービスのアカウント

任意のSMS配信サービスでアカウントを作成します。これにより、多数のユーザーに任意のタイミングでモバイルアプリへのリンクを送信できます。

以下は、さまざまなプログラミング言語に対応し、幅広い用途に利用できる充実したAPIを備えた、代表的なサービスです。

* <Anchor target="_blank" href="https://www.twilio.com/docs/sms/send-messages">Twilio</Anchor>
* <Anchor target="_blank" href="https://dev.bandwidth.com/messaging/about.html">bandwidth</Anchor>
* <Anchor target="_blank" href="https://docs.aws.amazon.com/sns/latest/dg/sns-mobile-phone-number-as-subscriber.html">AWS SNS</Anchor>
* <Anchor target="_blank" href="https://www.braze.com/docs/user_guide/message_building_by_channel/sms/create/">Braze</Anchor>
* <Anchor target="_blank" href="https://www.airship.com/platform/channels/sms/">Airship</Anchor>
* [Swrve](https://docs.swrve.com/user-documentation/campaigns/campaign-channels/intro-to-sms/)
* <Anchor target="_blank" href="https://help.mixpanel.com/hc/en-us/articles/115004730066-Send-SMS-Messages-From-Mixpanel">Mixpanel</Anchor>

### SMS配信サービスと通信するためのバックエンド環境

SMS配信サービスを利用するには、認証トークンが必要です。また、ユーザーの電話番号は機密性の高いデータです。これらの理由から、関連する処理はすべてバックエンドで行うことを推奨します。

### 複数のプラットフォームに対応したカスタムリンク

複数のプラットフォームに対応したカスタムリンクを使用すると、ユーザーのデバイスに応じて適切なアプリストアや遷移先へ誘導できます。そのため、ユーザーがどのデバイスを使用していても、同じリンクを送信できます。

## アプリリンクのSMS送信

このセクションでは、アプリへのリンクをユーザーにSMSで送信する流れを説明します。また、送信したリンク経由でアプリをインストールしたユーザー数を確認する方法も説明します。

### 複数のプラットフォームに対応したOneLinkの作成

SMSに掲載するために、複数のプラットフォームに対応したOneLinkを作成します。リンクの作成時に、メディアソースとキャンペーンを指定できます。メディアソースとキャンペーンは、次のように設定することを推奨します。

* メディアソース：website
* キャンペーン：text-me-the-app

OneLinkをSMSで送信する場合は、短縮URLの使用を推奨します。

リンクの作成方法は、<Anchor target="_blank" href="/marketers/ja/docs/onelink-guide">こちら</Anchor>を参照してください。

### SMS配信サービスのアカウントでのSMSトピックの設定

この手順では、アプリへのOneLinkを含むSMSトピックまたはメッセージを作成します。このSMSは、ユーザーがフォームに電話番号を入力して送信すると配信されます。ユーザーがフォームを送信すると、バックエンドがリクエストを受信し、SMS配信サービスのAPIと通信してリンクを送信します。

### 電話番号を収集するWebフォームの設定

自社Webサイトの任意のページに、アプリのインストールを促すボタンなどの導線（CTA）を設置します。 CTAから、ユーザーが電話番号を入力して送信できるWebフォームを開くようにします。

### バックエンドへの処理の実装

フォームの送信時に、Webサイトからバックエンドへリクエストを送信するようにします。バックエンドで電話番号を受け取り、そのユーザーのスマートフォンへアプリへのリンクをSMSで送信するよう、SMS配信サービスにリクエストします。

バックエンドへの処理の実装方法は、利用するSMS配信サービスのAPIとドキュメントを参照してください。

## アプリリンクをSMSで送信した場合のアトリビューションの仕組み

 PCユーザーにアプリへのリンクをSMSで送信する際は、広告IDを含めることができません。そのため、AppsFlyerは<Anchor target="_blank" href="/marketers/ja/docs/appsflyer-attribution-model#probabilistic-modeling">確率論的モデリングによるアトリビューション</Anchor>を使用します。

AppsFlyerは、計測の精度を維持するため、確率論的モデリングで使用するクリックの<Anchor target="_blank" href="/marketers/ja/docs/set-up-lookback-windows#確率論的モデリングのルックバック期間">ルックバック期間に上限を設けています</Anchor>。上限は、次のとおりです。

* iOS：最大24時間
* Android（Google Play）：最大1時間
* Android（ストア外）：最大24時間

AppsFlyerがインストールをSMSのリンクに正確に紐づけられるよう、リンクのクリック後、できるだけ早くアプリをインストールするようユーザーに促してください。たとえば、クーポン、割引、ゲーム内クレジットなどを提供して、インストールを促せます。

## People-based attribution

ユーザーをWebからアプリへ誘導する方法は、アプリリンクのSMS送信以外にもあります。こうしたユーザーの流入元や、コンバージョンに貢献したメディアソースやキャンペーンは、必ずしも明らかではありません。

Webユーザーのうち、どのくらいがモバイルアプリのユーザーになったのか、また、その過程でどのメディアソースやキャンペーンが関わったのかを詳しく把握するには、People-based attributionを使用します。

People-based attribution（PBA）は、Webとモバイルアプリのキャンペーンデータを統合します。統合したデータを使って、プラットフォームをまたぐユーザージャーニーや、Webからモバイルアプリへの移行を分析できます。

詳細は、<Anchor target="_blank" href="/marketers/ja/docs/people-based-attribution-pba-overview">こちら</Anchor>を参照してください。

<div data-zendesk-anchors="introduction=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01KQS4E94MVN7NEEDR7ESA17K9=%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB h_01KQS4E94MSP2PQ0RVAHS2JY8R=%E6%B3%A8%E6%84%8F requirements=%E5%BF%85%E8%A6%81%E3%81%AA%E6%BA%96%E5%82%99 h_01KQS4E94MVYA0EZ7Y0FCMZEBC=%E5%BF%85%E8%A6%81%E3%81%AA%E6%BA%96%E5%82%99 setting-up=%E8%A8%AD%E5%AE%9A h_01KQS4E94MF2BZZ5AXP67R7YRW=%E8%A8%AD%E5%AE%9A sms-provider-account-to-text-a-link-to-the-app=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%82%92sms%E3%81%A7%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 h_01KQS4E94MYPEBKN80CNHCV1DG=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%82%92sms%E3%81%A7%E9%80%81%E4%BF%A1%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88 a-backend-environment-to-communicate-with-the-sms-provider=sms%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%A8%E9%80%9A%E4%BF%A1%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89%E7%92%B0%E5%A2%83 h_01KQS4E94MW7DWRGPNX8D98W46=sms%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%A8%E9%80%9A%E4%BF%A1%E3%81%99%E3%82%8B%E3%81%9F%E3%82%81%E3%81%AE%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89%E7%92%B0%E5%A2%83 a-multiplatform-custom-link=%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%AA%E3%83%B3%E3%82%AF h_01KQS4E94MP2Q29S7892GGT0QM=%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9F%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%A0%E3%83%AA%E3%83%B3%E3%82%AF texting-the-app-to-users=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AEsms%E9%80%81%E4%BF%A1 h_01KQS4E94MGBCX0TM5AGHXPX0Z=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%81%AEsms%E9%80%81%E4%BF%A1 create-a-multiplatform-onelink=%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9Fonelink%E3%81%AE%E4%BD%9C%E6%88%90 h_01KQS4E94MQSWQ9S0CHNJG8B77=%E8%A4%87%E6%95%B0%E3%81%AE%E3%83%97%E3%83%A9%E3%83%83%E3%83%88%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AB%E5%AF%BE%E5%BF%9C%E3%81%97%E3%81%9Fonelink%E3%81%AE%E4%BD%9C%E6%88%90 set-up-an-sms-topic-in-your-sms-provider-account=sms%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A7%E3%81%AEsms%E3%83%88%E3%83%94%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQS4E94MG7KGB8HQVT11717J=sms%E9%85%8D%E4%BF%A1%E3%82%B5%E3%83%BC%E3%83%93%E3%82%B9%E3%81%AE%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%A7%E3%81%AEsms%E3%83%88%E3%83%94%E3%83%83%E3%82%AF%E3%81%AE%E8%A8%AD%E5%AE%9A set-up-a-web-form-to-collect-phone-numbers=%E9%9B%BB%E8%A9%B1%E7%95%AA%E5%8F%B7%E3%82%92%E5%8F%8E%E9%9B%86%E3%81%99%E3%82%8Bweb%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E8%A8%AD%E5%AE%9A h_01KQS4E94MNPRC5AJ9EJD4GPG3=%E9%9B%BB%E8%A9%B1%E7%95%AA%E5%8F%B7%E3%82%92%E5%8F%8E%E9%9B%86%E3%81%99%E3%82%8Bweb%E3%83%95%E3%82%A9%E3%83%BC%E3%83%A0%E3%81%AE%E8%A8%AD%E5%AE%9A apply-logic-in-your-backend=%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89%E3%81%B8%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85 h_01KQS4E94MA810B0QRSMDQ0FQM=%E3%83%90%E3%83%83%E3%82%AF%E3%82%A8%E3%83%B3%E3%83%89%E3%81%B8%E3%81%AE%E5%87%A6%E7%90%86%E3%81%AE%E5%AE%9F%E8%A3%85 how-attribution-works-when-sending-a-link-to-the-app=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%82%92sms%E3%81%A7%E9%80%81%E4%BF%A1%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KQS4E94MC8C19RCCPV52G7N1=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%AA%E3%83%B3%E3%82%AF%E3%82%92sms%E3%81%A7%E9%80%81%E4%BF%A1%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88%E3%81%AE%E3%82%A2%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF peoplebased-attribution=people-based-attribution h_01KQS4E94MJ0C6Q82H67R22S2W=people-based-attribution" />
