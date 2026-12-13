---
title: Data Collaboration Platform（DCP） ｜ ID5によるソースへの識別子の付加
metadata:
  keywords:
    - Marketers
    - Audience Activation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-yael-sharabi
    - Marketers
    - Audience Activation
  created_at: '2026-01-08T07:53:48Z'
  edited_at: '2026-11-18T15:03:23Z'
  id: 42626850533137
  locale: ja
  section: Data Collaboration Platform
  section_id: 26230608274065
  url: https://support.appsflyer.com/hc/ja/articles/42626850533137
---
> **概要：** ファーストパーティデータにID5識別子を付加することで、分散したユーザーデータを統合し、配信先パートナーとのマッチ率を高め、オーディエンスの規模を拡大できます。

<div id="about-id5-enrichment" />

## ID5による識別子の付加について

AppsFlyerのData Collaboration Platformは、オープンWeb向けの主要なIDソリューションプロバイダーであるID5と連携しています。 ID5は、IPアドレス、ハッシュ化メールアドレス（HEM）、モバイル広告ID（MAID）などの異なる識別子を、プライバシーを重視した共通のIDに結び付けます。これにより、連携相手とのデータセット間のマッチ率が向上し、より多くのユーザーを識別・結合して、広告配信に活用するオーディエンスに含められます。このガイドでは、DCPでID5識別子を付加する仕組み、設定方法、コラボレーションや広告配信での活用方法を説明します。

**ID5識別子の付加により、以下を行えます。**

* ファーストパーティデータと、メディアパートナーや連携相手のデータとのマッチ率を高める
* ターゲットオーディエンスの規模を最大化する
* HEM、MAID、IPアドレスとタイムスタンプなどの識別子を共通のIDに結び付ける
* サードパーティCookieの段階的な廃止を見据え、広告配信への活用体制を整える

**主な活用例は、以下のとおりです。**

* **ブランドのファーストパーティデータへの識別子の付加**：ブランドがファーストパーティデータのソースをDCPにアップロードし、自身のID5接続を使用してID5 IDを付加します。
* **小売事業者とブランドのコラボレーション**：小売事業者がブランドと連携し、自身のID5サブスクリプションへのアクセスを共有します。安全なコラボレーションの範囲内で、ブランドは小売事業者のID5接続を使用して顧客データに識別子を付加します。ブランド自身がID5アカウントを直接契約しなくても、マッチ率を高められます。
* **パートナーでの広告配信への活用**：識別子を付加したソースを、対応する配信先パートナーに送信してマッチ率を高められます。その結果、自社データ内のより多くのユーザーを照合し、パートナー側のオーディエンスに含められます。

<div id="how-id5-works" />

## ID5の仕組み

DCPは、返されたID5 IDをソースに付加します。これにより、セグメント分けや広告配信に活用できる新しいソースが作成されます。

**対応する2つの処理方式：**

| 方式 | 説明 | 利用する状況 |
| --- | --- | --- |
| タグを使用する方式 | データ所有者がドメインにID5のサイトタグをすでに設置しており、アップロードするデータにID5 IDの列が含まれている場合の方式です。 | 自社サイトでID5のタグを直接管理しており、識別子を追加で付加せずにDCPを使用したい場合。 |
| サーバー間（S2S）で識別子を付加する方式 | AppsFlyerが選択したデータソースをID5に送信し、ID5がID5 IDを付加してDCPに返します。 | ソースにID5の列が含まれていない場合、または識別子の付加をAppsFlyerで自動処理したい場合。 |

<div id="get-started-with-id5-enrichment" />

## ID5識別子の付加を開始するには

DCPでID5接続を作成し、識別子の付加に使用する手順を説明します。

**前提条件：**

* DCPの利用権限があるAppsFlyerアカウント
* ID5トークン（ID5のアカウントマネージャーから提供されます）
* 対応する識別子（HEM、MAID、またはIPアドレスとタイムスタンプ）を少なくとも1種類含むソース

<div id="create-an-id5-connection" />

<Accordion title="ID5接続の作成">

ID5識別子を付加するには、まずDCPで**Data & Identity**接続を作成します。

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」をクリックし、Data Collaboration Platformを開きます。

   <Image align="center" alt="Click Data Clean Room.png" src="https://files.readme.io/2dc54e035b17aafa17b7eb4c526643284aa7979919f8caa0add13b7e6ae19e0c-41945704690065.png" width="33.49%" />
2. 右上の「**接続を管理**」を開きます。
3. 「**Data & Identity**」タブで、「**+ 新規接続**」を選択します。

   **<Image alt="+New connection.png" src="https://files.readme.io/815ec20e84d85da413dfe9c9358b54d772461e1eeb3dff3ff7c5c31ced1088ac-42729247721873.png" width="72.63%" />**
4. 「**ID5**」を選択します。

   **<Image alt="Select ID5.png" src="https://files.readme.io/a0c53243318fa7eed48ac5886ff5f3272bec0e6fd83a41117d53473757ab16d7-42729260095633.png" width="66.76%" />**
5. 該当する場合は、ID5トークンを入力します。
6. 「**保存**」をクリックします。

保存すると、権限の範囲内で、ソースやコラボレーションから接続を利用できるようになります。

</Accordion>

<div id="enrich-a-source-with-id5" />

<Accordion title="ID5識別子のソースへの付加">

S2S方式でソースに識別子を付加できます。

**ソースに識別子を付加するには：**

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」をクリックし、Data Collaboration Platformを開きます。
2. 「**ソース**」タブを開き、対象のソースにカーソルを合わせます。
3. 操作メニューで、「**データを付加**」を選択します。

   <Image align="center" alt="Enrich.png" src="https://files.readme.io/51c3f33da62d84ec9214e178e3bbaef15d6a03a32827ad393166db0dcd9a70fd-42729376739473.png" width="245px" />
4. 「**データの付加を開始**」をクリックします。
5. 処理が完了すると、元のソースに関連付けられた、ID5 IDが追加された新しいソースが作成されます。  
   **注意：** 元のソースを削除すると、新しいソースも削除されます。

</Accordion>

<div id="grant-id5-permissions-in-a-collaboration" />

<Accordion title="コラボレーションでのID5権限の付与">

コラボレーションの所有者は、ID5との契約の範囲内で、連携相手がコラボレーションでID5接続を利用できるように許可できます。

**連携相手にID5権限を付与するには：**

1. AppsFlyerのサイドメニューで、**コラボレーション** > 「**Data Clean Room**」をクリックし、Data Collaboration Platformを開きます。
2. 「**コラボレーション**」タブで、既存のコラボレーションを開くか、<Anchor target="_blank" href="/marketers/ja/docs/data-collaboration-platform-dcp-create-a-collaboration">新しく作成</Anchor>します。
3. **「連携相手の名前」とのコラボレーション**をクリックします。

   **<Image alt="Update collaboration policy.png" src="https://files.readme.io/25d707c47bed9f5f60cd1ba521c4b48f41afbb0e36949f0ffa35cecf9a932ddc-42838633495313.png" width="58.95%" />**
4. 「**コラボレーションポリシーを編集**」をクリックします。

   <Image align="center" alt="Click Edit collaboration policy.png" src="https://files.readme.io/07aab2a3165d26779e94f62eb8487893bc725dfa3ad4c406de576480e2ed6c13-42838633497489.png" width="80.3%" />
5. 「**アクセス権限**」をクリックします。

   **<Image alt="Click Access permissions.png" src="https://files.readme.io/b239775d71e1fa1dcc23537e73e35b80bff0184c9ee2aa213f644d90251284f3-42838633499281.png" width="78.62%" />**
6. 「**ID5接続**」を有効にします。

   <Image align="center" alt="ID5 permissions.png" src="https://files.readme.io/f2831ec4f775b51ef419da33444198de6aabfde3b27d83cc9af623eaed4a865c-42789059643793.png" width="79.6%" />
7. 「**保存**」をクリックします。

連携相手は、自身のソースをコラボレーションに関連付け、パートナーのID5接続を使用して識別子を付加できるようになります。

</Accordion>

<div id="traits-and-limitations" />

## 仕様と制限事項

主な仕様と制限事項は、以下のとおりです。

| 仕様 / 制限事項 | 説明 |
| --- | --- |
| 初回処理と日次更新 | 識別子の初回付加処理はすぐに開始され、通常は数時間以内に完了します。<br /><br />初回処理後は、毎日決まった処理時刻に識別子の付加が行われ、IDの対応関係が最新の状態に更新されます。<br /><br />識別子の付加はいつでも一時停止でき、日次更新を停止できます。 |
| ソースへの依存関係 | 元のソースを削除すると、識別子を付加したソースも自動的に削除されます。 |
| 広告配信への活用範囲 | コラボレーション内では、広告主は識別子を付加したデータを広告配信に活用できますが、ダウンロードやクエリの実行はできません。 |
| ステータスによる制限 | 識別子を付加できるのは、ステータスが**有効**のソースのみです。 |
| 識別子付加後の利用開始までの時間 | ステータスが**待機中**または**処理中**のソースでも識別子の付加は続きますが、利用できるのは「**有効**」になってからです。 |
| 保持期間 | ID5は、アクティビティに応じてIDの対応関係を14～90日間保持します。 |
| 識別子の要件 | ソースにHEM、MAID、またはIPアドレスとタイムスタンプが含まれていない場合、識別子の付加は無効になります。 |
| 接続の競合 | 1つのコラボレーションに含められるID5接続は1つだけです。双方がそれぞれのID5接続を持っている場合、そのコラボレーション内ではどちらの接続も使用できません。この場合、それぞれが自分の環境でデータに識別子を付加する必要があります。その結果得られたソースのみを、コラボレーションで使用できます。 |

<div data-zendesk-anchors="about-id5-enrichment=id5%E3%81%AB%E3%82%88%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E4%BB%98%E5%8A%A0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 h_01KD7VPW5NX5QHVPJWX5YCGXAH=id5%E3%81%AB%E3%82%88%E3%82%8B%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E4%BB%98%E5%8A%A0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6 how-id5-works=id5%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF h_01KD7VPW5NW24X53QQE2ZVDA2N=id5%E3%81%AE%E4%BB%95%E7%B5%84%E3%81%BF get-started-with-id5-enrichment=id5%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E4%BB%98%E5%8A%A0%E3%82%92%E9%96%8B%E5%A7%8B%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01KD7VPW5P0FEEAET9RXVPSECY=id5%E8%AD%98%E5%88%A5%E5%AD%90%E3%81%AE%E4%BB%98%E5%8A%A0%E3%82%92%E9%96%8B%E5%A7%8B%E3%81%99%E3%82%8B%E3%81%AB%E3%81%AF h_01KD80FBKDHB6HKTTMXFDPGH5E=create-an-id5-connection h_01KD80FBKE4Q8TMNW7WFCN4QGC=enrich-a-source-with-id5 h_01KD80FBKE6TB00E8PZCFWST6M=grant-id5-permissions-in-a-collaboration traits-and-limitations=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85 h_01KD7VPW5P5XV61Z3X2CWZ7GV9=%E4%BB%95%E6%A7%98%E3%81%A8%E5%88%B6%E9%99%90%E4%BA%8B%E9%A0%85" />
