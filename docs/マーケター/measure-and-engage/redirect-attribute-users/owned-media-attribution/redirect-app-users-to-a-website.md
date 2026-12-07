---
title: アプリユーザーのWebサイトへの誘導
metadata:
  keywords:
    - OneLink
    - Marketers
    - Social-to-App
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Social-to-App
  created_at: '2022-02-22T11:45:43Z'
  edited_at: '2026-11-26T15:00:41Z'
  id: 4460838224273
  locale: ja
  section: Owned media attribution
  section_id: 6551214397585
  url: https://support.appsflyer.com/hc/ja/articles/4460838224273
---
> **概要：** OneLinkで生成したURLを使用して、アプリユーザーをWebページやソーシャルメディアのページへ誘導します。

<div id="redirect-app-users-to-a-web-url" />

## アプリユーザーのWebページへの誘導

広告主は、外部のWebページやソーシャルメディアのサイトへ誘導するOneLink URLを掲載できます。 AppsFlyerでアプリ内のリンクのクリック数を計測し、広告効果を確認できます。

**前提条件**：1つ以上のアプリが登録されたAppsFlyerアカウント。

**アプリからWebサイトへのリダイレクト設定手順**：

1. <Anchor target="_blank" href="/marketers/ja/docs/create-a-onelink-template#onelinkテンプレートの作成">OneLinkテンプレート</Anchor>を設定します。
   * ［**アプリがインストールされている場合**］セクションでは、アプリを開く方法（ユニバーサルリンク、App Links、URIスキーム）を設定しないでください。
2. <Anchor target="_blank" href="/marketers/ja/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#onelinkリンクの作成">OneLinkカスタムリンク</Anchor>を作成します。
   * ［**アプリがインストールされていない場合**］セクションで、リダイレクト先に目的のWebページのURLが設定されていることを確認します。
   * URIスキームを指定した`af_dp`パラメータは追加しないでください。
3. 誘導先のドメインが、<Anchor target="_blank" href="/marketers/ja/docs/set-up-your-domain-redirect-allowlist">リダイレクト許可リスト</Anchor>に登録されていることを確認します。   
   **注意：** 検証済みの信頼できるドメインにユーザーを誘導するため、ドメインのリダイレクト許可リストの設定は必須です。

**リンクのテスト手順**：

**前提条件**：アプリがインストールされているモバイルデバイス。

1. 短縮URLまたは長いURLを自分のスマートフォンに送信し、クリックします。  
   **注意**：メールやWhatsAppで自分宛てにリンクを送り、スマートフォンで開いてください。 iOSのメモアプリや、モバイルブラウザのアドレスバーに直接貼り付けないでください。
2. 指定したWebページに移動することを確認します。

<div data-zendesk-anchors="redirect-app-users-to-a-web-url=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AEweb%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E8%AA%98%E5%B0%8E 01JENAXDEE8C81DN0JGPWPZQSY=%E3%82%A2%E3%83%97%E3%83%AA%E3%83%A6%E3%83%BC%E3%82%B6%E3%83%BC%E3%81%AEweb%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%B8%E3%81%AE%E8%AA%98%E5%B0%8E" />
