---
title: Onboarding para a mensuração da performance web
metadata:
  keywords:
    - Attribution
    - Agencies
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T19:35:31Z'
  edited_at: '2026-11-25T01:18:54Z'
  id: 43529798016401
  locale: pt
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/pt/articles/43529798016401
---
> **Resumo:** Siga as instruções de onboarding deste guia para configurar a mensuração da performance web. Após a configuração, você poderá mensurar e atribuir visitas ao site e eventos web a canais de marketing, compreender o que impulsiona resultados significativos e auxiliar a mensuração cross-platform.

<div id="about-web-performance-measurement" />

## Sobre a mensuração da performance web

A mensuração da performance web ajuda você a conectar o que acontece no seu site, como visitas e eventos web, às fontes de marketing que os impulsionaram. Em resumo, ela mostra quais canais de mídia e campanhas atraem usuários para o seu site e influenciam suas próximas ações, permitindo que você realize a mensuração de performance e otimize o ROI.

<div id="create-a-web-app-in-appsflyer" />

### Criar um aplicativo web na AppsFlyer

<Embed title="Onboarding para a mensuração da performance web" typeOfEmbed="youtube" url="https://www.youtube.com/embed/MOn_UsirYCU" providerUrl="https://www.youtube.com" />

<div id="set-up-network-integrations-postbacks-and-cost-measurement" />

### Configurar integrações de ad network, postbacks e mensuração de custo

<Embed title="Onboarding para a mensuração da performance web" typeOfEmbed="youtube" url="https://www.youtube.com/embed/-sYIv3YQEwo" providerUrl="https://www.youtube.com" />

Para dar início à mensuração de visitas ao site e eventos web na AppsFlyer, siga as etapas de onboarding na checklist de configuração da mensuração da performance web:

<div id="web-performance-measurement-setup-checklist" />

## Checklist de configuração da mensuração da performance web

Use a tabela abaixo para definir as principais tarefas de configuração, os responsáveis e a ordem para registrar visitas e eventos web na AppsFlyer.

Comece criando e configurando seu aplicativo web. Depois, implemente e valide a coleta de dados, conecte seus canais de mídia de marketing e execute uma verificação de integridade antes de usar os dados para tomar decisões de campanha.

| Função | Ações necessárias | Onde aprender a | Responsável |
| --- | --- | --- | --- |
| 1. Criar um aplicativo web | **Para criar o aplicativo:**<ol><li>Em **Meus aplicativos**, clique em **Adicionar aplicativo** e selecione **Site**.</li><li>Insira os detalhes do seu site.</li><li>Defina o **fuso horário** e a **moeda** para os relatórios.</li></ol>**Para obter o ID do SDK web:**<ol><li>Abra a página **Configurações do aplicativo**.</li><li>Copie o **ID do Web SDK** e compartilhe com seus desenvolvedores.</li></ol> | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/adding-an-app-to-appsflyer#web">Configurar as definições do aplicativo web</Anchor></li><li><Anchor target="_blank" href="https://www.youtube.com/watch?v=MOn_UsirYCU">Assista: como criar um aplicativo web na AppsFlyer</Anchor></li></ul> | Marketer |
| 2. Configurar as definições de atribuição do aplicativo web | Na página **Configurações do aplicativo**, configure as definições de atribuição do aplicativo web, como as janelas de lookback e os eventos de aquisição de usuários.  <br />  <br />Revise também as configurações de reengajamento e os domínios excluídos.  <br />  <br />Para usar um evento de aquisição de usuários personalizado, volte a essa configuração depois que a AppsFlyer receber o evento do seu site. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/configure-web-performance-measurement-settings">Configurar as definições de atribuição do aplicativo web</Anchor></li></ul> | Marketer |
| 3. (Opcional) Criar uma linha de produtos para mensuração entre plataformas | Agrupe seu site e os aplicativos relacionados em uma linha de produtos ou adicione seu aplicativo web a uma linha de produtos existente. Para conectar jornadas de clientes identificados, envie o mesmo Customer User ID (CUID) no site e nos aplicativos. Pule esta etapa se você precisar apenas de relatórios independentes do site. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/product-line-group-apps-for-cross-platform-attribution">Criar uma linha de produtos</Anchor></li></ul> | Profissional de marketing / Desenvolvedor |
| 4. Escolha como enviar dados da web e implemente a coleta de dados | Use o SDK web, a API Server-to-Server (S2S) ou ambos. Use a API S2S junto com o SDK web para ampliar a cobertura da mensuração e enriquecer os dados de eventos ou, por conta própria, para uma integração totalmente server-side. Defina em conjunto quais ações dos clientes serão mensuradas, incluindo o evento de aquisição de usuários, os eventos de receita e as propriedades relevantes. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/integrate-appsflyer-web-sdk">Integrar o Web SDK no seu site</Anchor></li><li><Anchor target="_blank" href="/marketers/pt/docs/server-to-server-s2s-api-for-web-performance-measurement">Configurar a S2S API para mensurar a performance web</Anchor></li></ul> | Profissional de marketing / Desenvolvedor / Engenheiro de inteligência de negócios (BI) |
| 5. Valide a implementação do SDK web | **Se você usa o SDK web:**<ol><li>Acesse **Configurações** > **Testes de integração do SDK** > **Teste do SDK web**.</li><li>Execute um teste para verificar os carregamentos de página, os eventos, as chamadas de identificação e as propriedades dos eventos.</li></ol>Repita o teste depois de alterar sua implementação. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/use-the-web-sdk-test-page">Teste a integração do SDK web</Anchor></li></ul> | Desenvolvedor/Profissional de marketing |
| 6. Criar URLs para mensurar a performance na web | Crie URLs usando os parâmetros de atribuição corretos para obter resultados de atribuição mais precisos e granulares. Em seguida, aplique-os às URLs das páginas de destino das suas campanhas. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/choose-attribution-parameters-for-landing-page-urls">Selecionar os parâmetros de atribuição para as URLs das landing pages</Anchor></li></ul> | Marketer |
| 7. Configurar a integração com os parceiros compatíveis | Ative os parceiros e mapeie os eventos do site que você quer que cada parceiro receba como postbacks. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Configurar postbacks web</Anchor></li></ul> | Marketer |
| 8. Calcular o custo das campanhas no site<br /><br />**(Apenas para o ROI360)** | Conecte o aplicativo do seu site às networks compatíveis nas configurações de custo para coletar custo, cliques e impressões. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Configurar mensuração de custo web</Anchor></li></ul> | Marketer / Engenheiro de BI |
| 9. Executar o agente de verificação da integridade da web | **Para executar o agente de verificação da integridade da web:**<ol><li>No **Agent Hub**, configure e execute o agente de **verificação da integridade da web** para seu aplicativo web.</li><li>Analise os resultados e as correções recomendadas.</li><li>Resolva os problemas relevantes e execute o agente novamente para verificar suas alterações.</li></ol>Use verificações periódicas para monitorar sua configuração ao longo do tempo. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/beta-agent-hub-overview#h_01M3PDTFQEP2RQW39AD8127J19">Verificação da integridade da web no Agent Hub</Anchor></li></ul> | Profissional de marketing / Desenvolvedor |
| 10. Ver a performance do site no My Dashboards | No **My Dashboards**, selecione o modelo **Mensuração de performance web** para analisar a performance do site. Para reportar dados multiplataforma, use o dashboard **Cross-Platform** com sua linha de produtos. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/my-dashboards#atribuição-web-no-dashboard-cross-platform">Usar My Dashboards</Anchor></li></ul> | Marketer |
| 11. (Opcional) Explorar a performance do site com IA | Analise os dados do seu site com o **AI Assistant** na AppsFlyer ou com sua ferramenta de IA preferida conectada pelo MCP da AppsFlyer. Isso requer acesso ao AI Assistant ou ao MCP da AppsFlyer. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/ai-assistant">Usar AI Assistant</Anchor></li><li><Anchor target="_blank" href="/marketers/pt/docs/beta-appsflyer-mcp">Configurar o MCP da AppsFlyer</Anchor></li></ul> | Profissional de marketing / Analista |
| 12. (Opcional) Exportar dados de mensuração de performance web do Data Locker | Configure o **Data Locker** para os relatórios de dados brutos da mensuração da performance web, para que as equipes de business intelligence e analytics possam analisar jornadas web. | <ul><li><Anchor target="_blank" href="/marketers/pt/docs/export-web-performance-measurement-report-data-from-data-locker">Exportar dados de mensuração web a partir do Data Locker</Anchor></li></ul> | Marketer / Engenheiro de BI |

<div data-zendesk-anchors="about-appsflyer-web-attribution=sobre-a-mensura%C3%A7%C3%A3o-da-performance-web h_01KGN43TYPKCQ7H3SRRHHPT387=sobre-a-mensura%C3%A7%C3%A3o-da-performance-web how-to-create-a-web-app-in-appsflyer=criar-um-aplicativo-web-na-appsflyer h_01KVSNN9H462X8DVYBS6TJ8JXQ=criar-um-aplicativo-web-na-appsflyer how-to-set-up-network-integrations-postbacks-and-cost-measurement=configurar-integra%C3%A7%C3%B5es-de-ad-network-postbacks-e-mensura%C3%A7%C3%A3o-de-custo h_01KVSNSSZ7QY090JVWVTRF88ND=configurar-integra%C3%A7%C3%B5es-de-ad-network-postbacks-e-mensura%C3%A7%C3%A3o-de-custo appsflyer-web-attribution-setup-checklist=checklist-de-configura%C3%A7%C3%A3o-da-mensura%C3%A7%C3%A3o-da-performance-web h_01KGN43TYP1EV5KFQ37FC4SM0C=checklist-de-configura%C3%A7%C3%A3o-da-mensura%C3%A7%C3%A3o-da-performance-web" />
