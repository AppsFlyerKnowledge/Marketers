---
title: ［Beta機能］AppsFlyer MCP
metadata:
  keywords:
    - Marketers
    - Beta feature
    - MCP
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-eden-locker
    - Marketers
    - MCP
  created_at: '2025-06-19T07:19:33Z'
  edited_at: '2026-11-18T14:44:11Z'
  id: 36349070304785
  locale: ja
  section: AI
  section_id: 36348470056081
  url: https://support.appsflyer.com/hc/ja/articles/36349070304785
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **概要：** AppsFlyer MCPは、AppsFlyerのデータを、Claude、ChatGPT、Gemini CLI、Copilot CLI、VS Codeなどの大規模言語モデル（LLM）を利用するツールに接続します。 AIチャットや開発環境から直接、質問したり、パフォーマンスの分析結果を確認したり、AppsFlyerの情報を取得したりできます。

<Embed title="［Beta機能］AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/jAw7oocIx6o?si=-s107vTaTTwO076n" providerUrl="https://www.youtube.com" />

<Accordion title="免責事項">

**AppsFlyer MCPサーバーは、評価目的でAppsFlyerが提供する、現在Beta段階のサービスです。**

本サービスを使って外部のAIツールを接続することにより、お客様は、それらのツール、その出力、結果、パフォーマンス、動作、適法性、信頼性について、AppsFlyerが一切の責任を負わないことに同意するものとします。 AppsFlyerは、これらのツールやその結果を管理、推奨、検証するものではなく、これらに関する明示または黙示の一切の保証を明確に否認します。 AppsFlyerは、これらのツールによるデータの保存、保持、処理、使用について責任を負いません。適用される法令およびお客様の社内ポリシーの遵守については、お客様が単独で責任を負います。お客様は、これらのツールをMCPサーバーに接続し、お客様のデータへのアクセスを許可するために必要な、すべての権利と同意を有していることを表明するものとします。本サービスは、サポート対象のユースケースに限り、「現状有姿」で提供されます。その範囲外での利用は、お客様ご自身の責任で行ってください。利用には、<Anchor target="_blank" href="https://www.appsflyer.com/legal/msa/">基本サービス契約（Master Services Agreement）</Anchor>の条項が適用されます。ただし、正式な契約を別途締結している場合は、その契約の条項が適用されます。

</Accordion>

## AppsFlyer MCPとは

AppsFlyer MCPでは、LLMをAppsFlyerプラットフォームに安全に接続し、日常的な会話を通じてマーケティングデータを活用できます。リアルタイムのデータに基づく、迅速で的確な意思決定を支援します。

MCPでは、次のことができます。

* キャンペーンのパフォーマンス、傾向、KPIの情報をすぐに取得。
* ROAS、インストール数、LTVなどの指標を比較。
* OneLinkリンクの作成、およびOneLinkテンプレートやリンクの点検・トラブルシューティング。
* Audiencesの接続の点検・トラブルシューティング。
* 設定ガイドや製品ドキュメントの取得。

## AppsFlyer MCPの設定

AppsFlyer MCPは、チャットアシスタント、CLI、IDE、自動化プラットフォーム、自社環境で稼働するエージェントに接続できます。設定方法は、利用するクライアントと、そのクライアントが対応する認証方式によって異なります。

> 📘 **注意**
>
> プラットフォームによっては、MCPサーバーの接続に管理者の承認が必要な場合があります。以下で説明する設定項目が表示されない場合は、IT管理者またはワークスペースの管理者にお問い合わせください。

## 認証方式

AppsFlyer MCPは、2種類の認証方式に対応しています。 AppsFlyer MCPへの接続方法に合う認証方式を選択してください。

| 認証方式 | 利用するクライアント | 適した用途 | アクセスの有効期間 |
| --- | --- | --- | --- |
| ブラウザでのOAuthログイン | Gemini CLI、Copilot CLI、ChatGPT、Claude.ai、Claude Desktop | その都度の質問、探索的な分析、単発のレポート | 接続から7日間有効です。セッション終了時に、再認証が必要です。 |
| Bearerトークン認証 | Claude Code、自動化プラットフォーム、自社環境で稼働するエージェント、各種連携 | 自動化、定期実行タスク、バックグラウンドで稼働するエージェント、対話操作を伴わないワークフロー | 手動で失効させるまで有効 |

### ブラウザでのOAuthログイン

ブラウザでのOAuthログインでは、ブラウザ上の対話操作で接続します。接続時にMCPクライアントがブラウザウィンドウを開き、AppsFlyerへのログインを求めます。アクセスを承認すると、クライアントがお客様のAppsFlyerアカウントに接続します。

対話形式のセッション、探索的な分析、単発のレポートには、この方式を使用してください。

### Bearerトークン認証

Bearerトークン認証では、AppsFlyer MCPトークンを使って、対話操作を伴わないツールをAppsFlyer MCPに接続できます。トークンは、リクエストヘッダーで渡します。

```http
Authorization: Bearer <YOUR_MCP_TOKEN>
```

この方式は、自動化、定期実行タスク、バックグラウンドで稼働するエージェント、ブラウザログインを利用できない連携に使用してください。

トークンを作成するには、<strong>［アカウントメニュー > セキュリティセンター > AppsFlyerトークン］</strong>に移動し、MCPトークンを作成します。

## クライアント別の設定

<Accordion title="ClaudeチャットとCowork">

ClaudeのチャットとClaude Coworkでは、ブラウザでのOAuthログインを使用します。以下の手順は、Web版、デスクトップ版、CoworkのClaudeに適用されます。

> 📘 **注意**
>
> TeamプランおよびEnterpriseプランでは、組織全体の連携を追加できるのはオーナーまたは管理者のみです。

#### ClaudeチャットとCoworkの設定

1. 左下の自分の名前をクリックし、<strong>［設定］</strong>を選択します。または、新しいチャットで<strong>［検索とツール］</strong> > <strong>［コネクタを管理］</strong>をクリックします。
2. <Anchor target="_blank" href="https://claude.ai/settings/integrations">コネクタ</Anchor>タブを開きます。
3. <strong>［組織のコネクタ］</strong>タブに切り替えます。
4. コネクタのセクションで、<strong>［コネクタを追加］</strong>をクリックします。
5. 次のコネクタ情報を入力します。
   * **コネクタ名：** AppsFlyer
   * **コネクタURL：**`https://mcp.appsflyer.com/auth/mcp`
6. <strong>［追加］</strong>をクリックします。
7. <strong>［自分のコネクタ］</strong>タブに切り替えます。
8. コネクタのセクションで、AppsFlyerの接続の横にある<strong>［接続］</strong>をクリックします。
9. 求められたら、AppsFlyerにログインします。

#### Claudeの接続確認

1. 任意のチャットウィンドウで、設定ボタンをクリックします。  
   <Image align="center" alt="" src="https://files.readme.io/5f27783a0743f9005c5df4f580455777aa3ef612feb220d1058664ee63431cf3-46334217789073.png" width="25%" />
2. AppsFlyer MCPが正しく設定されていれば、メニューにAppsFlyerのツールが表示されます。

> 📘 **注意**
>
> <strong>Coworkですぐに使い始めるには、スキルとして保存してください。</strong>チームでClaude Coworkを利用している場合は、<Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">マーケター向けClaude Coworkスターターキット</Anchor>を使うと、設定をスムーズに進められます。スターターキットには、導入計画、すぐに使えるテンプレート、そのままコピーして使えるプロンプトが含まれています。AppsFlyerのデータを初日からAIで活用でき、最初のワークフロー、レポート、依頼内容を一から作成する必要がありません。

</Accordion>

<Accordion title="Claude Code">

Claude Codeで自動化、定期実行、対話操作を伴わないワークフローを利用する場合は、Bearerトークン認証を使用します。

#### Claude CodeへのAppsFlyer MCPの追加

1. AppsFlyerで、<strong>［アカウントメニュー > セキュリティセンター > AppsFlyerトークン］</strong>に移動します。
2. MCPトークンを作成します。
3. ターミナルで、AppsFlyer MCPサーバーを追加します。

   ```bash
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
4. Claude Codeを起動します。

   ```bash
   claude .
   ```
5. MCPサーバーが追加されたことを確認します。

   ```bash
   claude mcp list
   ```
6. 設定済みのMCPサーバーの一覧に、`appsflyer`が表示されることを確認します。
7. AppsFlyerに関する質問を入力します。例：

   ```text
   AppsFlyerアカウントには、どのアプリがありますか？
   ```

   ```text
   先週、米国での「Mypets.android.com」の成果が高かったメディアソースを教えてください。
   ```

   ```text
   「Mypets.android.com」の直近1日間のパフォーマンスを、キャンペーン別にまとめてください。
   ```

</Accordion>

<Accordion title="Cursor IDE">

Cursor IDEでは、ローカルの開発環境からAppsFlyer MCPに接続できます。

1. 設定を適用する範囲に応じて、設定ファイルを作成するか、既存のファイルを開きます。
   * **グローバル設定：**`~/.cursor/mcp.json`
   * **プロジェクト固有の設定：**`.cursor/mcp.json`
2. JSONファイルの`mcpServers`フィールドに、次の設定を追加します。

   ```json
   {
     "mcpServers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
3. 新しい設定を適用するため、Cursor IDEを再起動します。
4. 求められたら認証し、AppsFlyer MCPサービスへのアクセスを許可します。

</Accordion>

<Accordion title="VS Code">

1. `Cmd+Shift+P`または`Ctrl+Shift+P`を押し、コマンドパレットを開きます。
2. <strong>［MCPサーバーの構成］</strong>を選択します。
3. `.vscode/mcp.json`に、AppsFlyer MCPサーバーの設定を追加します。

   ```json
   {
     "servers": {
       "appsflyer": {
         "url": "https://mcp.appsflyer.com/auth/mcp"
       }
     }
   }
   ```
4. ファイルを保存し、Copilot Chatを再起動します。

</Accordion>

<Accordion title="ChatGPT">

ChatGPTでAppsFlyer MCPを利用するには、2つの方法があります。

* [カスタムGPT](#custom-gpt-available-for-all-packages-including-free-enterprise)：AppsFlyerのアシスタントに簡単にアクセスしたい場合に適しています。
* [ChatGPT内でMCPを利用](#mcp-in-chatgpt-supported-for-chatgpt-users-on-all-paid-plans)：AppsFlyerのデータをChatGPTの会話で活用したい場合に適しています。

#### AppsFlyerカスタムGPTの追加

1. <Anchor target="_blank" href="https://chatgpt.com/g/g-68b6a92eb8e0819194cbb81e1e635c0d-appsflyer">AppsFlyerカスタムGPT</Anchor>をクリックします。
2. アクセスしやすいよう、GPTをサイドバーに保存します。
3. カスタムGPTを開きます。
4. 質問を入力します。例：

   ```text
   先週のMetaキャンペーンのパフォーマンスを表示してください。
   ```

#### ChatGPTへのAppsFlyer MCPの追加

> 📘 **注意**
>
> 組織にコネクタを追加・公開するには、管理者による設定が必要な場合があります。

1. コネクタを追加し、組織に公開します。
2. 次のコネクタ情報を入力します。
   * **名前：** AppsFlyer MCP
   * **URL：**`https://mcp.appsflyer.com/auth/mcp`
   * **認証：** OAuth
3. 初回接続時は、<strong>［設定 > アプリとソース > AppsFlyer MCP］</strong>に移動します。
4. AppsFlyer MCPに接続します。
5. 接続手順に従い、AppsFlyerの認証情報でログインします。

設定後、チャットを開いて<strong>［ソース］</strong>または<strong>［コネクタ］</strong>を選択し、AppsFlyerの接続を有効にします。

セキュリティ上の理由から、AppsFlyer MCPの接続は約10時間ごとに切断されます。再接続するには、接続手順をもう一度行ってください。

</Accordion>

<div id="h_gemini-cli" />

<Accordion title="Gemini CLI">

Gemini CLIでは、ブラウザでのOAuthログインを使用します。

<div id="troubleshoot-gemini-cli-authentication" />

<div id="add-appsflyer-mcp-to-gemini-cli" />

#### Gemini CLIへのAppsFlyer MCPの追加

1. ターミナルで、AppsFlyer MCPサーバーを追加します。

   ```bash
   gemini mcp add appsflyer https://mcp.appsflyer.com/auth/mcp -t http
   ```
2. Gemini CLIを起動します。

   ```bash
   gemini
   ```
3. Gemini CLIのプロンプトで、次のコマンドを入力します。

   ```text
   auth
   ```
4. ブラウザで認証を完了し、ターミナルに戻ります。
5. AppsFlyerに関する質問を入力します。例：

   ```text
   AppsFlyerアカウントには、どのアプリがありますか？
   ```

#### Gemini CLIの認証に関するトラブルシューティング

認証に失敗した場合は、Gemini CLIをデバッグモードで起動します。

```bash
GEMINI_LOG_LEVEL=debug gemini
```

その後、Gemini CLIのプロンプトでもう一度`auth`と入力します。

</Accordion>

<div id="h_copilot-cli" />

<Accordion title="Copilot CLI">

Copilot CLIでは、ブラウザでのOAuthログインを使用します。

<div id="h_third-party-and-self-hosted-platforms" />

<div id="note-4" />

<div id="mcp-connection-details" />

<div id="add-appsflyer-mcp-to-copilot-cli" />

#### Copilot CLIへのAppsFlyer MCPの追加

1. ターミナルを開きます。
2. Copilot CLIを起動します。

   ```bash
   copilot
   ```
3. ログインしていない場合は、Copilot CLIのプロンプトで次のコマンドを入力します。

   ```text
   /login
   ```
4. ブラウザでのログインを完了します。
5. Copilot CLIのプロンプトで、次のコマンドを入力します。

   ```text
   /mcp add
   ```
6. 次のMCPサーバー情報を入力します。

| フィールド | 値 |
| --- | --- |
| サーバー名 | `appsflyer` |
| サーバーの種類 | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| ツール | `*` |

7. **Ctrl+S**を押して、設定を保存します。
8. 求められたら、ブラウザでAppsFlyerの認証を完了します。
9. ターミナルに戻ります。
10. AppsFlyerに関する質問を入力します。例：

    ```text
    AppsFlyerアカウントには、どのアプリがありますか？
    ```

</Accordion>

<Accordion title="外部プラットフォームと自社環境で稼働するプラットフォーム">

外部システムや自社環境で稼働するシステムをAppsFlyer MCPに接続するには、MCPトークンで認証します。 n8n、Make、自社のLLM搭載エージェントなどのプラットフォームで、自動化やAI連携を利用できます。

MCPトークンはアカウントレベルのBearerトークンであり、作成した管理者の権限を引き継ぎます。<Anchor target="_blank" href="/marketers/ja/docs/managing-appsflyer-tokens">セキュリティセンター > AppsFlyerトークン</Anchor>からアクセスし、管理できます。

#### MCPの接続情報

自動化プラットフォームやエージェントプラットフォームをAppsFlyer MCPに接続するには、次の設定を使用します。

* **認証の種類：** Bearerトークン
* **ベースURL / エンドポイント：**`https://mcp.appsflyer.com/auth/mcp`
* **Bearerトークン：** お客様のMCPトークン

> 📘 **注意**
>
> トークンを不特定の相手と共有したり、公開したりしないでください。非公開の認証情報として取り扱ってください。 MCPトークンは、MCP環境への直接アクセスを許可するものです。

<div id="traits-and-limitations" />

<div id="tool-mapping" />

<div id="h_privacy-and-security" />

<div id="user-management-and-role-control" />

<div id="ad-revenue-integrations" />

<div id="cost-configuration-integration" />

<div id="feedback-tool" />

<div id="audiences-management" />

<div id="h_break-down-integrations-by-partner-type" />

<div id="h_audit-forgotten-configurations" />

<div id="h_verify-a-partner-before-launch" />

<div id="h_watch-for-new-integrations" />

<div id="h_check-configuration-consistency-across-apps" />

<div id="h_check-portfolio-integration-hygiene" />

<div id="h_automate-partner-integration-checks" />

<div id="h_01M6DQ8W2JQ9ECH5VEZPRT7221" />

<div id="apps-management" />

<div id="knowledge-base-and-developer-support" />

<div id="onelink-management" />

<div id="h_protect360-detection-analytics" />

<div id="analyze-skan-performance" />

<div id="h_analyze-incrementality-experiments" />

<div id="h_analyze-creative-performance" />

<div id="h_analyze-web-performance" />

<div id="analyze-performance" />

<div id="h_use-multiple-accounts-or-agencies" />

<div id="certifications" />

<div id="ai-provider-data-usage" />

<div id="read-and-write-access" />

<div id="permissions" />

<div id="credentials" />

<div id="data-processing" />

<div id="other-information" />

<div id="note-6" />

<div id="attribution-spoofing" />

<div id="tagged-detections" />

<div id="validation-rules-outcomes" />

<div id="biggest-movers" />

<div id="concentration-by-source" />

<div id="fraud-composition" />

<div id="note-5" />

<div id="important" />

<div id="use-cases-and-prompts" />

<div id="use-appsflyer-mcp" />

<div id="connect-multiple-accounts-simultaneously-bearer-token" />

<div id="switch-between-accounts-browser-based-oauth" />

<div id="example-use-cases" />

#### 利用例

| カテゴリ | 例 |
| --- | --- |
| カスタムエージェント | MCPでデータを取得・分析し、提案を送信するAIエージェントを構築します。 |
| LLM連携 | 自社環境で稼働するLLMから、MCPを通じてキャンペーンのパフォーマンス指標を照会します。 |

</Accordion>

<div id="h_other-platforms" />

<Accordion title="その他のプラットフォーム">

AppsFlyer MCPは、以下のプラットフォームとの接続にも対応しています。

| プラットフォーム | リダイレクトURI | 参考資料 |
| --- | --- | --- |
| Microsoft 365 Copilot | `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect` | <Anchor target="_blank" href="https://github.com/MicrosoftDocs/m365copilot-docs/blob/main/docs/plugin-mcp-apps.md">Microsoft 365 Copilot：プラグインとMCPアプリ</Anchor> |
| Microsoft Azure AI Foundry | `https://cas.services.azure-ai.net/app/oauth/redirect` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/mcp-authentication">Azure AI Foundry：MCP認証</Anchor> |
| Microsoft Copilot Studio / Power Platform（カスタムコネクタ） | `https://global.consent.azure-apim.net/redirect/{connector-slug}` | <Anchor target="_blank" href="https://learn.microsoft.com/en-us/graph/mcp-server/use-enterprise-mcp-server-copilot-studio">Copilot StudioでのエンタープライズMCPサーバーの利用</Anchor> |
| Google Gemini Enterprise | `https://vertexaisearch.cloud.google.com/oauth-redirect` | <Anchor target="_blank" href="https://docs.cloud.google.com/gemini/enterprise/docs/connectors/custom-mcp-server/set-up-custom-mcp-server">カスタムMCPサーバーの設定</Anchor> |
| Amazon Quick（旧QuickSight） | `https://{region}.quicksight.aws.amazon.com/sn/oauthcallback` | <Anchor target="_blank" href="https://docs.aws.amazon.com/quick/latest/userguide/mcp-integration.html">MCP連携 ｜ Amazon Quick</Anchor> |

対応を検証し、手順を整備したプラットフォームを、順次この一覧に追加しています。ご利用のプラットフォームが一覧にない場合は、担当のCSMにお問い合わせいただくか、[hello@appsflyer.com](mailto:hello@appsflyer.com)にメールでご連絡ください。接続を支援します。

</Accordion>

<Accordion title="複数のアカウントや代理店での利用">

AppsFlyer MCPは、一度に1つのAppsFlyerアカウントに接続します。

#### アカウントの切り替え（ブラウザでのOAuth）

同じメールアドレスで複数のAppsFlyerアカウントを管理している場合は、MCPの接続先アカウントを切り替えられます。

1. AppsFlyerで、接続したいアカウントをプライマリアカウントに設定します。
2. MCPクライアントで、もう一度ログインします。

1つの接続で、複数のアカウントを並べて表示したり、照会したりすることはできません。

#### 複数のアカウントへの同時接続（Bearerトークン）

代理店での利用など、複数のアカウントに同時に接続する場合は、ブラウザでのOAuthではなく、複数のエージェントを使うフローを使用してください。

1. アカウントごとに、<strong>［アカウントメニュー > セキュリティセンター > AppsFlyerトークン］</strong>でMCPトークンを作成します。
2. エージェントプラットフォームで、各アカウント固有のBearerトークンを使い、それぞれ個別に接続します。

このフローの例は、<Anchor target="_blank" href="https://www.youtube.com/watch?v=o5oK-yWuE5E">こちらの動画</Anchor>で確認できます。

</Accordion>

## AppsFlyer MCPの利用

### ユースケースとプロンプト

AppsFlyer MCPには、マーケティング分析、パフォーマンスの分析結果、設定情報の取得に使えるツールとリソースが用意されています。

> 🚧 **重要**
>
> AppsFlyer MCPで生成される回答の信頼性が確保されるのは、以下のサポート対象ユースケースで利用する場合のみです。これらのユースケース以外の回答はAppsFlyerによる検証の対象外であり、不正確な情報や誤解を招く内容が含まれる可能性があります。 AppsFlyer MCP連携の想定範囲外で生成されたAIの回答について、精度や正確性は保証できません。

ユースケースとプロンプトの例を、以下に示します。

<Accordion title="パフォーマンス分析">

集計済みのマーケティングのパフォーマンスデータを、リアルタイムで分析できます。成果の高いキャンペーンと低いキャンペーンの特定、比較分析、傾向の把握、意思決定に役立つ発見などに活用できます。

**プロンプト：** 「先週、米国でのMypets.android.comの成果が高かったメディアソースを教えてください。」

**想定されるAIの回答：** 成果の高いメディアソースを、インストール数、収益、ROASとともに取得します。

**プロンプト：** 「合計インストール数が5,000件以上のキャンペーンのうち、ROASが最も高いものはどれですか？」

**想定されるAIの回答：** 条件を満たすキャンペーンを特定し、パフォーマンスの分析結果を添えて順位付けします。

**プロンプト：** 「Mypets.android.comアプリの、中国における昨日のインストール数を教えてください。」

**想定されるAIの回答：** 指定した日付とアプリについて、中国でのインストール数を取得します。

**プロンプト：** 「Mypets.android.comの直近1日間のパフォーマンスを、キャンペーン別にまとめてください。」

**想定されるAIの回答：** 対象アプリのパフォーマンスレポートを、キャンペーン別に返します。

**プロンプト：** 「先週とその前の週のD1継続率を、メディアソース別に比較してください。」

**想定されるAIの回答：** メディアソース別に、D1継続率の前週比を比較します。

> 📘 **注意**
>
> <strong>Coworkですぐに使い始めるには、スキルとして保存してください。</strong>チームでClaude Coworkを利用している場合は、<Anchor target="_blank" href="https://github.com/AppsFlyerKnowledge/appsflyer-ai-agents-examples/tree/main/Claude/AppsFlyer%20Cowork%20Starter%20Kit">マーケター向けClaude Coworkスターターキット</Anchor>を使うと、設定をスムーズに進められます。スターターキットには、導入計画、すぐに使えるテンプレート、そのままコピーして使えるプロンプトが含まれています。AppsFlyerのデータを初日からAIで活用でき、最初のワークフロー、レポート、依頼内容を一から作成する必要がありません。

</Accordion>

<Accordion title="クリエイティブのパフォーマンス分析">

<Embed title="［Beta機能］AppsFlyer MCP" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

アドネットワーク、キャンペーン、アプリを横断して、クリエイティブ単位のパフォーマンスデータ（広告費、インストール数、CPI、ROAS、継続率、収益コホート）を分析できます。クリエイティブ名、種類、サイズ、長さ、配信開始からの経過期間、エンドカード、アプリ内イベント（レベル到達、初回入金、購入など）をはじめ、さまざまな項目で内訳を確認できます。この情報を使って、成果の高いクリエイティブと低いクリエイティブを特定し、クリエイティブ摩耗を早期に把握できます。数値とあわせて素材のプレビューを表示することもできます。

**プロンプト：** 「先月、Mypets.android.comでROASが高かったクリエイティブを教えてください。」

**想定されるAIの回答：** ROASの高い順にクリエイティブを取得し、それぞれの広告費、インストール数、ROASを示します。

**プロンプト：** 「今四半期の米国で、CPIが最も良かったクリエイティブの種類（動画、画像、HTML、テキスト）はどれですか？」

**想定されるAIの回答：** クリエイティブの種類別にパフォーマンスを分析し、それぞれのCPIと、最も成果の高い種類を示します。

**プロンプト：** 「Metaで配信開始から2週間を超えており、ROASが低下しているクリエイティブ（摩耗の可能性があるもの）を表示してください。」

**想定されるAIの回答：** クリエイティブごとの日次ROASの推移を返し、継続的な低下傾向にあるものを示します。

**プロンプト：** 「Mypets.android.comの7日目の収益コホートで上位5件のクリエイティブを、プレビュー付きで表示してください。」

**想定されるAIの回答：** 7日目の収益が高い順に上位5件のクリエイティブを返します。素材へのリンクも含まれるため、数値とあわせて各クリエイティブを確認できます。

**プロンプト：** 「動画クリエイティブで最も継続率が高いエンドカードはどれですか？また、配信開始からの経過期間によって、どのような違いがありますか？」

**想定されるAIの回答：** エンドカードの種類とクリエイティブの配信開始からの経過期間で継続率を分析し、成果の高い組み合わせを示します。

**プロンプト：** 「先月、インストールコストが最も高かったキャンペーンと、その主な要因となったクリエイティブ上位3件を教えてください。」

**想定されるAIの回答：** コストが最も高かったキャンペーンを特定し、広告費またはインストール数でクリエイティブを順位付けします。

**プロンプト：** 「先月、初回入金が最も多く発生したクリエイティブと、それぞれの初回入金あたりのコストを教えてください。」

**想定されるAIの回答：** 初回入金イベントをクリエイティブ別に分析し、件数とイベントあたりのコストを、広告費・インストール数とあわせて返します。

**プロンプト：** 「過去30日間のMetaのROASとレベルアップイベントを、クリエイティブの種類別に表示してください。」

**想定されるAIの回答：** クリエイティブの種類ごとのROASとレベルアップイベント数を返し、成果の高い種類を示します。

</Accordion>

<Accordion title="Incrementality for UAの実験の分析">

Incrementality for UAの実験と、その結果を取得します。リフト、増分コンバージョン数、インクリメンタリティ係数、増分コンバージョンあたりのコストが含まれます。この情報を使って、実際に増分の成長をもたらしたキャンペーンと、予算を振り向けるべき先を確認できます。

**プロンプト：** 「前四半期に、米国でMypets.android.comを対象に実施されたインクリメンタリティ実験を教えてください。」

**想定されるAIの回答：** アプリ、国、期間の条件に合う実験を返します。各実験のステータス、メディアソース、計測イベント、テスト期間も示します。

**プロンプト：** 「Incrementalityの実験12345の結果をまとめてください。」

**想定されるAIの回答：** 実験のリフト、増分コンバージョン数、従来のアトリビューションと比較したインクリメンタリティ係数、増分コンバージョンあたりのコストを返します。実験の信頼水準に対応する信用区間も示します。

**プロンプト：** 「過去6か月間のすべてのIncrementality実験について、増分アクションあたりのコストと増分ROASを比較してください。」

**想定されるAIの回答：** 過去6か月間に完了した実験の効率を並べて比較し、広告費1ドルあたりに最も大きな増分効果をもたらしたキャンペーンを示します。

</Accordion>

<Accordion title="SKANのパフォーマンス分析">

AppleのSKAdNetworkフレームワークを使って、iOSキャンペーンのパフォーマンスを分析できます。成果の高いキャンペーンの特定やKPIの傾向分析を通じて、意思決定に役立てられます。

**プロンプト：** 「先月のアドネットワーク別ROIを教えてください。」

**想定されるAIの回答：** 指定期間のROIを取得し、成果の高いアドネットワークを示します。

**プロンプト：** 「CPIが最も低いキャンペーンはどれですか？」

**想定されるAIの回答：** CPIの低いキャンペーンを特定し、成果の高い順に順位付けします。

**プロンプト：** 「先月のaf\_subscribedイベントの週次コンバージョン率を教えてください。」

**想定されるAIの回答：** イベントのコンバージョン率を週ごとに示し、全体の傾向を説明します。

**プロンプト：** 「コンバージョン値のNull率が最も高いアドネットワークと、その配下でNull率が最も高いキャンペーンを教えてください。」

**想定されるAIの回答：** コンバージョン値のNull率が高いアドネットワークを特定し、その率に最も影響しているキャンペーンを示します。

</Accordion>

<Accordion title="OneLinkの管理">

OneLinkリンクの作成、テンプレートの照会・点検、Smart Bannersの照会・点検を通じて、一貫した誘導と正確なユーザージャーニーを実現します。 MCPでは、問題のトラブルシューティング、多数のリンクの設定確認、会話を通じた新しいリンクの作成を行えます。

**プロンプト：** 「メールマガジン用に、HolidayPush2025テンプレートでOneLinkリンクを作成してください。キャンペーン名はblack\_friday、ディープリンク値はsale\_pageにしてください。」

**想定されるAIの回答：** テンプレートとそのドメインを特定し、リンクのパラメータをまとめて、確認を求めます。承認後、リンクを作成して短縮URLを返します。

**プロンプト：** 「HolidayPush2025テンプレートを点検し、すべてのリンクとパラメータを表示してください。」

**想定されるAIの回答：** 短縮リンクと、紐づくパラメータの値をCSV形式の表で返します。

**プロンプト：** 「このOneLinkで、既存ユーザーがApp Storeにリダイレクトされるのはなぜですか？」

**想定されるAIの回答：** リンクのパラメータとフォールバックのロジックに基づき、問題の解決に役立つ情報を返します。

**プロンプト：** 「TravelBuddyアプリで、QRコードが有効になっているOneLinkをすべて一覧表示してください。」

**想定されるAIの回答：** 作成済みのOneLinkを、QRリンクと関連するメタデータとともに一覧で返します。

**プロンプト：** 「このリンクのパラメータ、機能、リダイレクト動作を教えてください：[https://mypets.onelink.me/abc123](https://mypets.onelink.me/abc123)?」

**想定されるAIの回答：** カテゴリ別のパラメータ、ディープリンクやリターゲティングなどの有効な機能、デバイス・プラットフォーム・インストール状況ごとのリダイレクト動作を返します。

**プロンプト：** 「アカウント内の有効なSmart Bannersをすべて一覧表示してください。」

**想定されるAIの回答：** バナーID、名前、グループ、Webサイト、バナーの種類などのメタデータを返します。

**プロンプト：** 「過去30日間の、2つのSmart Bannerクリエイティブのパフォーマンスを比較してください。」

**想定されるAIの回答：** 選択したバナーのインプレッション数、クリック数、インストール数を並べて返します。

</Accordion>

<Accordion title="ナレッジベースと開発者向けサポート">

AppsFlyerのドキュメントやDevHubのリソースに、すばやくアクセスできます。 AIチャットから直接、SDKの設定、製品の動作、計測ロジックに関する回答を得られます。

**プロンプト：** 「Androidでアプリ内イベントの重複排除を設定するには、どうすればよいですか？」

**想定されるAIの回答：** 設定手順、コード例、推奨される方法を示します。

**プロンプト：** 「TikTokのインストールのアトリビューションルックバック期間は、どのくらいですか？」

**想定されるAIの回答：** プラットフォーム固有の最新のアトリビューションルールを説明します。

**プロンプト：** 「AppsFlyerを使って、アプリのROASを最適化するには、どのような方法が最も効果的ですか？」

**想定されるAIの回答：** セグメント分け、パートナーの最適化、LTV計測の推奨される方法など、戦略上の改善策を示します。

</Accordion>

<Accordion title="アプリの管理">

アトリビューション期間、セッションタイムアウト、リエンゲージメント設定など、アプリの主要な設定情報を取得できます。複数のアプリの設定を点検・比較する際に活用できます。

**プロンプト：** 「自社のゲームアプリには、どのようなアトリビューション期間が設定されていますか？」

**想定されるAIの回答：** アプリと設定済みのアトリビューション期間を一覧で返し、標準と異なるものを示します。

**プロンプト：** 「ルックバック期間が他と異なるアプリはどれですか？」

**想定されるAIの回答：** 標準と異なるルックバック期間のアプリと、その設定値を示します。

**プロンプト：** 「ピン留め済みのiOSアプリのうち、有効なものをすべて一覧表示してください。」

**想定されるAIの回答：** 現在有効な、ピン留め済みのiOSアプリを、アプリIDと名前とともに一覧で返します。

**プロンプト：** 「AppsFlyerゲームアプリの現在のセッションタイムアウト設定を教えてください。この設定によって、リエンゲージメントがアトリビューションされなくなる可能性はありますか？」

**想定されるAIの回答：** セッションタイムアウトの設定値と、リエンゲージメントへの影響を説明します。

</Accordion>

<Accordion title="パートナー連携の管理">

有効なパートナー、設定内容、イベントの対応付けやアトリビューション設定が想定どおりかどうかなど、アプリのパートナー連携の状態と設定を取得できます。 AppsFlyer管理画面を開かずに、連携の状態の点検や、特定のパートナーに関する問題のトラブルシューティングに活用できます。

<div id="h_chatgpt" />

<div id="h_vs-code" />

<div id="h_cursor-ide" />

<div id="h_claude-code" />

<div id="h_claude-ai-and-claude-desktop" />

<div id="note-3" />

<div id="add-appsflyer-mcp-in-chatgpt" />

<div id="add-the-appsflyer-custom-gpt" />

<div id="add-appsflyer-mcp-to-claude-code" />

<div id="note-2" />

<div id="test-the-claude-connection" />

<div id="set-up-claude-chat-and-cowork" />

<div id="note-1" />

<div id="set-up-by-client" />

<div id="bearer-token-authentication" />

<div id="browser-based-oauth-login" />

<div id="authentication-methods" />

> 📘 **Note**
>
> 現在、パートナー連携の管理は読み取り専用です。 AppsFlyer MCPで設定を取得・点検できますが、変更は引き続きAppsFlyer管理画面で行う必要があります。

**プロンプト：** 「Mypets.android.comで有効なパートナーを教えてください。」

**想定されるAIの回答：** 対象アプリの有効なパートナー連携を、パートナー名、カテゴリ、プラットフォームとともに一覧で返します。

**プロンプト：** 「Mypets.android.comでは、どのテクノロジーパートナーを利用していますか？」

**想定されるAIの回答：** 対象アプリの有効な連携のうち、テクノロジーパートナーに分類されるもの（分析系の連携）を返します。

**プロンプト：** 「このアプリのAppLovinには、どのようなアトリビューション期間が設定されていますか？」

**想定されるAIの回答：** AppLovin連携に設定されている、インストールのアトリビューションルックバック期間を返します。

**プロンプト：** 「Mypets.android.comのMolocoの設定を、すべて表示してください。」

**想定されるAIの回答：** アトリビューション設定、データ共有の切り替え設定、アプリ内イベントの対応付けを含む、連携のすべての設定を返します。

</Accordion>

<Accordion title="Audiencesの管理">

オーディエンスの構成、所有者、パートナーとの接続、実施中のテストを把握できます。アップロードの状態の監視、接続失敗の検出、更新されていないオーディエンスの特定、各オーディエンスの設定の確認を行えます。この情報を活用し、部門をまたぐキャンペーン管理を効率化できます。

**プロンプト：** 「FinanceProアプリの有効なオーディエンスをすべて表示してください。」

**想定されるAIの回答：** オーディエンスを、作成日、所有者、パートナーなどのメタデータとともに一覧で返します。

**プロンプト：** 「オーディエンス『Churned Users - Tier A』を最後に更新したのは誰ですか？」

**想定されるAIの回答：** ユーザーIDまたはメールアドレスと、最終更新日時を返します。

**プロンプト：** 「現在、MetaとTikTokでスプリットテスト中のオーディエンスをすべて一覧表示してください。」

**想定されるAIの回答：** 有効なオーディエンスを、テスト設定と分割比率とともに一覧で返します。

**プロンプト：** 「MolocoとGoogleを比較するテストを実施したいので、Googleに接続されているオーディエンスをすべて表示してください。」

**想定されるAIの回答：** Googleに接続されているオーディエンスを、現在のステータスと設定とともに一覧で返します。

**プロンプト：** 「(network)との連携を終了する予定です。現在配信中の有効なオーディエンスを一覧表示してください。」

**想定されるAIの回答：** 有効なオーディエンスをすべて、接続先パートナーと現在のステータスとともに返します。

**プロンプト：** 「有効なオーディエンス、その接続先パートナー、現在の分割比率をすべて一覧表示してください。」

**想定されるAIの回答：** オーディエンスの完全な一覧を、各パートナー接続とその分割比率とともに返します。

**プロンプト：** 「Metaのオーディエンスで、現在アップロードに失敗しているものはありますか？」

**想定されるAIの回答：** Metaに接続されている、アップロード失敗ステータスのオーディエンスを、それぞれのエラーメッセージとともに一覧で返します。

**プロンプト：** 「TikTokキャンペーンを確認したいので、TikTokに接続されているオーディエンスのうち、失敗しているものと、いつから失敗しているかを教えてください。」

**想定されるAIの回答：** TikTokに接続されている、失敗ステータスのオーディエンスをすべて、最終アップロード成功日時とともに返します。

**プロンプト：** 「過去7日間にアップロードが一度も成功していないオーディエンスを、すべて表示してください。」

**想定されるAIの回答：** 過去7日間にアップロードが一度も成功していないオーディエンスを、現在の接続ステータスとともに一覧で返します。

</Accordion>

<Accordion title="フィードバックツール">

AppsFlyer MCPの利用に関するフィードバックを、アシスタントの画面から直接送信できます。いただいたフィードバックは、製品の改善や今後の開発に役立てられます。

**プロンプト：** 「分析ツールから得られるデータはとても優れており、意思決定に役立っています。分析の選択肢に、アプリ内イベント計測も追加してほしいです。」

**想定されるAIの回答：** AppsFlyer MCPの製品チームにフィードバックを送信します。

</Accordion>

<Accordion title="コスト連携の設定">

コスト設定用のMCPを使って、コストデータの状況を把握し、管理できます。この連携は、計測できるコストの範囲を広げ、連携の設定漏れなどを早期に検出し、アドネットワークを横断してコストデータの完全性と正確性を保つのに役立ちます。

**プロンプト：** 「AppsFlyerアカウントで有効なコスト連携を教えてください。」

**想定されるAIの回答：** AppsFlyerアカウント内の有効なコスト連携をすべて、紐づくアプリIDと現在のステータスとともに一覧で返します。

**プロンプト：** 「有効なコスト連携で発生している問題を表示してください。」

**想定されるAIの回答：** 過去7日間に問題があった有効なコスト連携を、アドネットワークと接続先アプリ別に表示します。

**プロンプト：** 「最近のアトリビューションデータに基づいて、どのコスト連携を接続すべきか教えてください。」

**想定されるAIの回答：** コスト連携に対応しているものの未接続のアドネットワークを、アプリ別の直近のトラフィック量で順位付けして示します。

</Accordion>

<Accordion title="広告収益連携">

AppsFlyer MCPで、広告収益連携の状況を把握し、管理できます。 MCPを使うと、有効な広告収益連携の確認、連携状態の監視、設定漏れなどの早期検出を行えます。また、アプリや収益化パートナーを横断して、広告収益データを継続的に取得できる状態を維持できます。

**プロンプト：** 「AppsFlyerアカウントで有効な広告収益連携を教えてください。」

**想定されるAIの回答：** AppsFlyerアカウント内の有効な広告収益連携をすべて、接続先アプリと現在の連携ステータスとともに一覧で返します。

**プロンプト：** 「有効な広告収益連携で発生している問題を表示してください。」

**想定されるAIの回答：** 過去7日間に問題があった有効な広告収益連携を、メディエーションパートナー、連携の種類、アプリ別にまとめて表示します。

</Accordion>

<Accordion title="ユーザー管理とロール制御">

AppsFlyerアカウントのユーザーとロールの情報を取得できます。管理者がユーザー情報を明確に把握し、アクセス権を効率的に管理するのに役立ちます。

**プロンプト：** 「過去6か月間にAppsFlyerにログインしていない、非アクティブなユーザーを一覧表示してください。」

**想定されるAIの回答：** 最終ログインが6か月より前のユーザーと、一度もログインしていないユーザーを、メールアドレス、ロール、最終ログイン日時とともに返します。

**プロンプト：** 「権限レベル別にすべてのユーザーを表示し、管理者ユーザーが分かるようにしてください。」

**想定されるAIの回答：** ロールの種類別にユーザーを整理し、管理者ユーザーを示します。関連するアプリと、アクセス可能な地域の情報も含まれます。

**プロンプト：** 「チームメンバーの1人から、AppsFlyerにログインできないとの連絡がありました。そのユーザーが存在するかと、現在のステータスを確認してもらえますか？」

**想定されるAIの回答：** ユーザーの有無を確認し、現在のロール、関連するアプリ、最終ログイン日、考えられるアクセス制限を返します。

**プロンプト：** 「6つ以上のアプリにアクセスできるユーザーと、そのロールを教えてください。」

**想定されるAIの回答：** 多くのアプリにアクセスできるユーザー、そのロール、アクセス可能なすべてのアプリの一覧を返します。

</Accordion>

## その他の情報

<Accordion title="プライバシーとセキュリティ">

AppsFlyer MCPでは、既存の権限に基づいて、選択したAIツールからAppsFlyerのデータを照会できます。

#### データ処理

AppsFlyer MCPは、安全なプロキシとして機能します。 AppsFlyerのデータをリアルタイムで取得し、質問への回答に必要なデータを返します。 AppsFlyer MCPが照会結果をアーカイブしたり、長期間保存したりすることはありません。

#### 認証情報

AppsFlyerへのログインにより、AppsFlyer MCPがお客様に代わってAPIを呼び出せるようになります。 AppsFlyerの認証情報が、AIツールと共有されることはありません。

#### 権限

AppsFlyer MCPは、既存のAppsFlyerの権限を使用します。ユーザーがアクセスできるのは、AppsFlyerで閲覧権限を持つアプリとデータのみです。

MCPアクセス用に、別の権限設定を行う必要はありません。

#### 読み取りと書き込みのアクセス権

AppsFlyer MCPのほとんどのツールは、読み取りと照会のみを行います。例外はcreate\_onelink\_linkで、アカウント内にOneLinkリンクを作成します。リンクを作成する前に、AIがリンクの詳細を表示し、確認を求めます。承認しない限り、リンクは作成されません。

#### AIプロバイダーによるデータの利用

AppsFlyer MCPが取得したデータは、質問に回答するために、選択したAIツールと共有される場合があります。共有されるのは、回答の生成に必要なデータのみです。

選択したAIツールがデータを保存・処理したり、学習に使用したりするかどうかは、AppsFlyerの管理範囲外です。 AppsFlyer MCPを接続する前に、AIプロバイダーの利用規約とデータ利用ポリシーを確認してください。

#### 取得済みの認証

AppsFlyerは、ISO 27001、ISO 42001、SOC 2の認証を取得しています。 ISO 42001は、AIマネジメントシステムに関する国際規格です。

</Accordion>

<Accordion title="ツールと機能の対応">

デフォルトでは、すべてのツールが有効です。すべての機能を利用し、利用中の問題を防ぐため、有効な状態を維持することをお勧めします。

各ツールは、パフォーマンス分析、アプリの管理、OneLinkの管理などの機能カテゴリに対応付けられています。 1つのカテゴリに、複数のツールが含まれる場合があります。

ツールとカテゴリの対応の一覧は、以下の表を参照してください。

<table><thead><tr><th>カテゴリ</th><th>ツール</th><th>説明</th></tr></thead><tbody><tr><td><a href="#analyze-performance">パフォーマンス分析</a></td><td>fetch_aggregated_data</td><td>期間、グループ分け、指標、フィルターを指定して、ダッシュボードの集計データを取得します。</td></tr><tr><td><a href="#analyze-creative-performance">クリエイティブのパフォーマンス分析</a></td><td>get_creative_performance</td><td>アドネットワーク、キャンペーン、アプリを横断して、クリエイティブ単位のパフォーマンスデータ（広告費、インストール数、CPI、ROAS、継続率、収益コホート）を取得します。クリエイティブ名、種類、サイズ、長さ、配信開始からの経過期間、エンドカード、アプリ内イベント名などの項目で内訳を確認できます。クリエイティブのプレビュー用の素材リンクも含まれます。</td></tr><tr><td rowspan="2"><a href="#analyze-incrementality-experiments">Incrementality for UAの実験の分析</a></td><td>incrementality_list_experiments</td><td>ステータス、アプリ、国、メディアソース、期間で絞り込んだ、インクリメンタリティ実験の一覧を取得します。</td></tr><tr><td>incrementality_get_experiment_results</td><td>特定の実験の結果を取得します。リフト、増分コンバージョン数、インクリメンタリティ係数、増分コンバージョンあたりのコストが含まれます。</td></tr><tr><td rowspan="2"><a href="#apps-management">アプリの管理</a></td><td>get_apps</td><td>アクセス権のあるすべてのアプリを、ピン留め済み・未ピン留め別に一覧で取得します。移管リクエストも含まれます。</td></tr><tr><td>get_app_settings</td><td>アトリビューション期間、プライバシー制御、セッション管理、プラットフォーム固有の設定など、アプリの設定を取得します。</td></tr><tr><td><a href="#h_01M6DQ8W2JQ9ECH5VEZPRT7221">パートナー連携の管理</a></td><td>get_app_partner_integration_configuration</td><td>アトリビューション設定、データ共有、アプリ内イベントの対応付けを含む、特定のパートナー連携のすべての設定を取得します。</td></tr><tr><td><a href="#cost-configuration-integration">コスト連携の設定</a></td><td><p>get_active_cost_integrations</p><p>list_cost_supported_media_source</p></td><td>アカウント内の有効なコスト連携の状態と、未設定のコスト連携の概要を取得します。</td></tr><tr><td><a href="#ad-revenue-integrations">広告収益連携</a></td><td><p>list_adrevenue_supported_media_sources</p><p>get_active_adrevenue_integrations</p></td><td>有効な連携の確認、連携状態の監視、設定漏れなどの検出を行い、広告収益データの一貫性を維持できるよう支援します。</td></tr><tr><td><a href="#analyze-skan-performance">SKANのパフォーマンス</a></td><td>skan_get_app_data</td><td>期間を指定し、アドネットワーク、キャンペーン、イベント別にグループ化したSKANの集計データを取得します。</td></tr><tr><td rowspan="4"><a href="#onelink-management">OneLinkの管理</a></td><td>get_onelink_templates</td><td>すべてのOneLinkテンプレートを一覧で取得します。</td></tr><tr><td>get_onelink_template_links</td><td>特定のテンプレートから作成された、すべてのOneLinkリンクを取得します。</td></tr><tr><td>get_onelink_details</td><td>特定のOneLinkの設定の詳細を取得します。</td></tr><tr><td>discover_onelink</td><td>短縮URLまたは長いURLから、リンクのパラメータ、機能、リダイレクト動作を確認します。</td></tr><tr><td> </td><td>create_onelink_link</td><td>既存のOneLinkテンプレートで、新しい短縮リンクを作成します。リンクの作成前に、ユーザーによる確認が必要です。</td></tr><tr><td> </td><td>list_smart_banners</td><td><p>アカウント内のSmart Bannersをメタデータとともに一覧で取得します。有効な状態かどうかと、作成日で絞り込めます。</p><p><strong>注意：</strong>list_smart_bannersが返すバナーは、アカウントごとに最大30件です。有効なバナーを優先し、その後は最終更新順に並べられます。</p></td></tr><tr><td> </td><td>get_smart_banner_performance</td><td>特定のバナーIDについて、合計または日次の粒度でSmart Bannerのパフォーマンスを取得します。</td></tr><tr><td rowspan="3"><a href="#audiences-management">Audiencesの管理</a></td><td>list_active_audiences</td><td>日次で計算される、有効なオーディエンスをすべて一覧で取得します。</td></tr><tr><td>list_audiences_connections</td><td>オーディエンスデータの広告パートナー連携を一覧で取得します。</td></tr><tr><td>get_audience_connections</td><td>特定のオーディエンスのパートナー接続を取得します。</td></tr><tr><td><a href="#knowledge-base-and-developer-support">ナレッジベースと開発者向けサポート</a></td><td>get_public_knowledge</td><td>AppsFlyerのナレッジベースとDevHubのドキュメントを検索します。</td></tr><tr><td><a href="#feedback-tool">フィードバックツール</a></td><td>send_feedback</td><td>ツールやシステムに関するフィードバックを送信します。</td></tr><tr><td><a href="#user-management-and-role-control">ユーザー管理とロール制御</a></td><td>get_users</td><td>AppsFlyerのユーザーとロールを一覧で取得します。</td></tr></tbody></table>

</Accordion>

<Accordion title="仕様と制限事項">

| 項目 | 説明 |
| --- | --- |
| 複数アカウントでの利用 | AppsFlyer MCPは、デフォルトのアカウントのデータのみを使用します。アカウントの切り替えや複数アカウントへの同時接続については、[複数のアカウントや代理店での利用](#use-multiple-accounts-or-agencies)を参照してください。 |
| OneLinkリンク | <ul><li>**OneLinkリンクの作成：**</li></ul><ul><li>アカウントごとに、1日最大10件のリンクを作成できます。</li><li>リンクは、既存のOneLinkテンプレートで作成されます。</li></ul><ul><li>get\_onelink\_template\_linksツールの対象は、OneLink管理ページで作成されたリンクのみです。API、SDK、一括作成で作成されたリンクは含まれません。</li><li>Discover OneLink（discover\_onelink）には、この制限はありません。単一プラットフォーム向けの従来型リンク、ブランドドメイン、UI・API・SDK・一括作成で作成されたリンクなど、AppsFlyerのすべてのリンクタイプに対応しています。</li></ul> |
| パートナー連携 | <ul><li>このツールでは、代理店タイプのパートナー連携の設定の詳細は取得できません。</li><li>代理店タイプとアドネットワークタイプのパートナー連携には対応していません。</li><li>権限設定は取得できません。</li></ul> |
| リクエスト数の制限 | <ul><li>分析：1分あたり20リクエスト</li><li>Audiences：1分あたり350リクエスト</li><li>SKAN：1クエリあたり最大10,000行</li></ul> |
| 行数の上限 | クリエイティブのパフォーマンスを照会する場合、1リクエストあたり最大300行が返されます。現在、ページネーションには対応していません。条件に一致するクリエイティブやキャンペーンが300件を超える場合は、期間、メディアソース、その他のフィルターで絞り込み、上限内に収めてください。 |
| 対象期間 | <ul><li>分析：3年間</li><li>SKAN：1リクエストあたり最大90日間</li></ul> |
| グループ分け | <ul><li>分析：1リクエストあたり4項目</li><li>SKAN：<Anchor target="_blank" href="/marketers/ja/docs/skadnetwork-skan-overview-dashboard-by-appsflyer#metrics">SKANダッシュボード</Anchor>で利用可能な項目</li></ul> |
| アプリ数の上限 | <ul><li>分析：1リクエストあたり10アプリ</li><li>SKAN：1リクエストあたり1アプリ。iOSのみ</li></ul> |
| 対応するディメンション | 分析では、マイダッシュボードで利用可能なすべてのディメンションに対応しています。 |
| 集計データ | 集計データに対応しています。週次・月次の粒度と、カスタム指標も含まれます。 |
| データの更新・反映 | SKANデータは最大3日の遅れで提供され、タイムゾーンはUTCです。 |
| 通貨とタイムゾーン | SKANデータは、デフォルトではUSDで提供されます。 `revenue_alt = true`を指定すると、別の通貨を使用できます。データはUTCで報告されます。 |
| MCPの無効化 | <ul><li>MCPはデフォルトで有効です。管理者は、<strong>［アカウントとプロフィール > AI機能］</strong>から無効にできます。</li><li>MCPを無効にすると、ユーザーは外部のAIツールからMCPを通じてAppsFlyerのデータにアクセスできなくなります。</li><li>既存の接続は、現在のセッションが切れるまで継続する場合があります。</li><li>MCPを無効にしても、通常のAPI接続や、AppsFlyerの他のAI機能には影響しません。</li><li>MCPトークンを使用している場合は、先に<strong>［セキュリティセンター > AppsFlyerトークン］</strong>で削除してください。</li></ul> |

</Accordion>

<div id="h_general-connection-checks" />

<div id="h_access-and-permission-issues" />

<div id="h_troubleshoot-browser-based-oauth-login" />

<div id="troubleshoot-connection-issues" />

## 接続の問題のトラブルシューティング

AppsFlyer MCPに接続できない場合は、認証方式に応じて以下の手順を行ってください。

<Accordion title="ブラウザでのOAuthログイン">

Gemini CLI、Copilot CLI、ChatGPT、Claude.ai、Claude Desktopなど、ブラウザログインで接続するクライアントは、このセクションを参照してください。

1. **セッションを再認証します。** OAuthセッションは、約7日で有効期限が切れます。接続手順を再実行し、ブラウザでのログインをもう一度完了してください。
2. <strong>認証手順を完了します。</strong>ブラウザでのログインが正常に完了することを確認してください。求められたら、<strong>［許可］</strong>または<strong>［承認］</strong>をクリックし、MCPクライアントに戻ります。
3. **セッションを再起動します。** CLI、チャット、アプリケーションのセッションを再起動します。その後、MCPサーバーに再接続します。
4. <strong>MCPサーバーの設定を確認します。</strong>次の値を確認してください。

| フィールド | 値 |
| --- | --- |
| サーバーの種類 | `HTTP` |
| URL | `https://mcp.appsflyer.com/auth/mcp` |

5. **ユーザー権限を確認します。** AppsFlyerユーザーに、対象のアプリと、要求するデータへのアクセス権があることを確認してください。

</Accordion>

<div id="h_troubleshoot-bearer-token-authentication" />

<Accordion title="Bearerトークン認証">

Claude Code、n8n、Make、自社環境で稼働するエージェント、その他の自動化ツールは、このセクションを参照してください。

1. <strong>トークンが失効していないか確認します。</strong>トークンは、手動で失効させることができます。 <strong>2026年3月10日19:00（UTC）</strong>より前に作成されたトークンは、利用できなくなっている可能性があります。
2. <strong>新しいMCPトークンを作成します。</strong>アクセスを復旧するには、次の手順を行います。
   1. AppsFlyerにログインします。
   2. <strong>［アカウントメニュー > セキュリティセンター > トークン管理］</strong>に移動します。
   3. 失効したトークンを探します。
   4. 失効したトークンを削除します。
   5. 新しいMCPトークンを作成します。
   6. MCPクライアントまたは自動化の設定を、新しいトークンに更新します。
3. <strong>Authorizationヘッダーを確認します。</strong>ヘッダーが、以下の形式と完全に一致していることを確認してください。

   ```http
   Authorization: Bearer <YOUR_MCP_TOKEN>
   ```
4. <strong>MCPサーバーの設定を確認します。</strong>次の値を確認してください。

| フィールド | 値 |
| --- | --- |
| URL | `https://mcp.appsflyer.com/auth/mcp` |
| 通信方式 | `HTTP` |
| ヘッダー | `Authorization: Bearer <YOUR_MCP_TOKEN>` |

5. **サーバーが登録されていることを確認します。** Claude Codeでは、次のコマンドを実行します。

   ```bash
   claude mcp list
   ```
6. **必要に応じて、MCPサーバーを再追加します。**

   ```bash
   claude mcp remove appsflyer
   claude mcp add-json appsflyer '{"type":"http","url":"https://mcp.appsflyer.com/auth/mcp","headers":{"Authorization":"Bearer YOUR_APPSFLYER_MCP_TOKEN"}}'
   ```
7. **トークンの権限を確認します。** MCPトークンは、作成した管理者の権限を引き継ぎます。トークンに、対象のアプリと、要求するデータへのアクセス権があることを確認してください。

</Accordion>

<Accordion title="アクセスと権限の問題">

認証に成功してもアクセスできない場合は、次の点を確認してください。

* AppsFlyerの管理者によって、MCPアクセスが制限されている可能性があります。
* アカウントとプロフィールの設定にアクセスできない場合は、MCPアクセスがブロックされている可能性があります。
* AppsFlyerの管理者に連絡し、アクセスを有効にしてもらってください。
* ユーザーまたはトークンに、対象のアプリと、要求するデータへのアクセス権があることを確認してください。

</Accordion>

<Accordion title="一般的な確認事項">

問題が解消しない場合は、次の点を確認してください。

* クライアントがMCPに対応していることを確認します。
* ネットワークやファイアウォールの制限で、MCPのエンドポイントがブロックされていないか確認します。
* MCPのURLが正しいことを確認します。

  ```text
  https://mcp.appsflyer.com/auth/mcp
  ```
* 新しいセッションや環境から、再接続を試してください。

</Accordion>
