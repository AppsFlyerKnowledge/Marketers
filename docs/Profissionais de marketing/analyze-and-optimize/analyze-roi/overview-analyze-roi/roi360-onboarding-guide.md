---
title: 'ROI360: guia de integração'
metadata:
  keywords:
    - ROI
    - cost
    - Marketers
    - revenue
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-05-23T08:36:31Z'
  edited_at: '2026-11-20T01:03:47Z'
  id: 25301111725329
  locale: pt
  section: Overview
  section_id: 15173289016593
  url: https://support.appsflyer.com/hc/pt/articles/25301111725329
---
> **Resumo**: siga as instruções de integração deste artigo para começar a utilizar o ROI360 para dados de custo e receita.

<Image align="center" alt="" src="https://files.readme.io/fa3644980702d735f81d7243f91cb0f0d454bd971e83685ab9759ff7bd925e93-26137252926097.png" />

<div id="about-roi360" />

## Sobre o ROI360

O ROI360 é um conjunto exclusivo de ferramentas de relatórios de custo e receita que oferece dados precisos e atualizados. Com os insights de custo e receita, você tem uma visão completa do retorno sobre o ad spend (ROAS) e do retorno sobre o investimento (ROI), permitindo otimizar e melhorar suas estratégias.

Siga as instruções de integração abaixo para ativar os relatórios de custo, receita de anúncios e receitas de compras in-app e assinaturas no ROI360. A integração requer a participação de profissionais de marketing, desenvolvedores de aplicativos e desenvolvedores de BI.

**Dica**! Para uma integração rápida, priorize um aplicativo e conclua todos os passos para operacionalizar o ROI360. Você pode se concentrar nos custos, receitas de anúncios ou receitas de compras in-app e assinaturas, mas conclua a integração de um aplicativo primeiro.

<div id="cost-onboarding" />

<Accordion title="Integração de custos">

<Image align="center" alt="" src="https://files.readme.io/0e7102766b3b7cdba3f301ca89c51edf8e4bd2ec88e09bc912ce3c1436c43fcb-26137252929681.png" />

Com a solução de custos do ROI360, você obterá insights detalhados sobre custo e ROI, atualizados diversas vezes ao dia. Isso permite gerenciar os custos das campanhas de maneira eficaz e visualizar a distribuição do orçamento entre diferentes fontes de mídia (ad networks), campanhas e geos, independentemente de você utilizar ad networks, mídias próprias ou agências.

Após concluir a integração de custos, você poderá:

* Ter uma visão completa e atualizada dos custos de campanhas com consolidação automática em todas as fontes de mídia.
* Basear sua análise em dados de custo mais precisos e atualizados após a instalação.
* Enviar dados de custo detalhados para seu sistema de BI até 4 vezes ao dia (para usuários do ROI360 Advanced).
* Gerenciar taxas de agência e mensurar com precisão o custo total de campanhas para garantir controle financeiro e transparência.

| Tarefa | Objetivo | Ações necessárias | Responsável |
| --- | --- | --- | --- |
| Conecte as integrações da Cost API para todas as ad networks com as quais você trabalha. | Obtenha dados de custo de todas as fontes ligadas à atribuição no nível mais granular. | <Anchor target="_blank" href="/marketers/pt/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">Ative a Cost API</Anchor> para cada ad network na interface da AppsFlyer. **Observação**: antes da integração, é necessário obter as credenciais de acesso para cada ad network. | Profissional de marketing |
| Configure relatórios de Cost ETL. (Disponível para assinantes do ROI360 Advanced) | Visualize dados de custo de campanhas com o maior nível de granularidade disponível por fonte de mídia, com atualizações de até 4 vezes ao dia. | Configure relatórios de Cost ETL para <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl-for-aws-s3">AWS S3</Anchor> ou <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl-for-gcs">GCS</Anchor>. | Profissional de marketing/Desenvolvedor de BI |
| Faça upload de dados de custo através do Cost Import. | Obtenha dados de custo:<ul><li>Para ad networks que não reportam custos via API ou cliques.</li><li>Quando você utiliza links do OneLink para fazer publicidade com influenciadores, etc.</li><li>Quando você precisa corrigir dados de custo.</li></ul> | Faça upload dos arquivos de dados de custo ou envie-os por e-mail com o <Anchor target="_blank" href="/marketers/pt/docs/import-cost-data">Cost Import</Anchor>. | Profissional de marketing |
| Configure as taxas de agência. | Se você trabalha com agências, obtenha o custo total das campanhas, incluindo as taxas percentuais cobradas pelas agências sobre o tráfego. | Crie <Anchor target="_blank" href="/marketers/pt/docs/incorporate-agency-fees-into-campaign-costs">regras de taxas de agência</Anchor> para cada agência com a qual você trabalha. | Profissional de marketing |

</Accordion>

<div id="ad-revenue-onboarding" />

<Accordion title="Integração de receita de anúncios">

<Image align="center" alt="" src="https://files.readme.io/877e4abddd466bbe7dfa31f7fffb2f17fe3e6419f3bf6345e9d619253126b0e6-26137252932369.png" />

Com a solução de receita de anúncios do ROI360, você receberá dados valiosos e detalhados, com atualizações várias vezes ao dia.

Após concluir a integração da receita de anúncios, incluindo a conexão com as plataformas de mensuração ou monetização com as quais você trabalha (além da implementação da API do SDK no nível da impressão e do compartilhamento de dados com parceiros de UA), você poderá:

* Obter dados precisos e atualizados sobre receitas de anúncios em todos os dashboards e relatórios da AppsFlyer.
* Enviar dados para o seu sistema de BI com níveis de precisão e atualização que atendam às suas necessidades.
* Melhorar a performance das suas campanhas, permitindo que as redes de UA otimizem métricas de receita de anúncios.

| Tarefa | Objetivo | Ações necessárias | Responsável |
| --- | --- | --- | --- |
| Escolha o tipo de integração de atribuição de receita de anúncios. | Entenda os benefícios de cada tipo de integração e decida qual se adapta melhor às necessidades do seu negócio. | Saiba mais sobre os diferentes <Anchor target="_blank" href="/marketers/pt/docs/roi360-guide-ad-revenue-attribution#integration-types-for-ad-revenue-attribution">tipos de integração de receita de anúncios</Anchor> e escolha um deles. | Profissional de marketing |
| Conecte-se a todas as redes de mensuração e monetização de receita de anúncios com as quais você trabalha. | Obtenha dados de receita de anúncios das suas redes de mensuração ou monetização. | <Anchor target="_blank" href="/marketers/pt/docs/roi360-guide-ad-revenue-attribution#connect-to-ad-revenue-integrated-partners">Conecte integrações de receita de anúncios</Anchor> na interface da AppsFlyer. | Profissional de marketing |
| Implemente a API de receita de anúncios do SDK no nível da impressão. | <ul><li>Relevante para tipos de integração no nível do SDK.</li><li>Obtenha dados de receita de anúncios com atualização quase em tempo real.</li></ul> | <ol><li>Integre a <Anchor target="_blank" href="/marketers/pt/docs/integrate-the-roi360-ad-revenue-sdk-api">API de receita de anúncios do SDK do ROI360 da AppsFlyer</Anchor>.</li><li>Para visualizar dados de receita de anúncios no dashboard do SKAN, ative o <Anchor target="_blank" href="/marketers/pt/docs/skan-conversion-studio#report-events-by-servertoserver-api">suporte S2S do SKAdNetwork</Anchor>.</li></ol> | Desenvolvedor/Profissional de marketing |
| Compartilhe dados de receita de anúncios com parceiros de UA. | As ad networks de UA podem utilizar os dados de receita de anúncios para otimizar as próprias campanhas. | <ol><li>Saiba mais sobre os dois <Anchor target="_blank" href="/marketers/pt/docs/share-ad-revenue-data-with-partners#compartilhamento-de-dados-de-receita-de-anúncios-com-parceiros">métodos para compartilhar dados de receita de anúncios com parceiros de UA</Anchor>.</li><li><Anchor target="_blank" href="/marketers/pt/docs/share-ad-revenue-data-with-partners#procedimentos">Implemente o método</Anchor> da sua escolha.</li></ol> | Profissionais de marketing |
| Configure de relatórios ETL de receita. (Disponível para assinantes do ROI360 Advanced) | Acesse e visualize dados de receita de anúncios no seu BI com o maior nível de granularidade disponível, com atualizações várias vezes ao dia. | Configure os <Anchor target="_blank" href="/marketers/pt/docs/revenue-etl-reports">relatórios de ETL de receita de anúncios</Anchor>. | Profissional de marketing/Desenvolvedor de BI |

</Accordion>

<div id="revenue-onboarding" />

<Accordion title="Integração de receita de compras in-app e assinaturas">

<Image align="center" alt="" src="https://files.readme.io/811c90ec42465994455fe42be8400b4ebb94ab6d1a5703bc9a77251aba95ed3b-26137252934545.png" />

Com a solução de receita ROI360, adquire um controlo proativo sobre os seus fluxos de renda.

Após concluir a integração da receita, incluindo a configuração de notificações da loja e a implementação de APIs de compra do SDK para Android e iOS, você irá:

* Estabelecer validação e mensuração automáticas para transações na App Store e no Google Play.
* Acessar relatórios de receita precisos, sem exigir nenhum esforço adicional dos desenvolvedores. O ROI360 lidará com o registro de todos os eventos de receita in-app.
* Obter mensurações precisas de receita para gerenciar com eficiência iniciativas estratégicas de crescimento em todo o seu portfólio.

| Tarefa | Objetivo | Ações necessárias | Responsável |
| --- | --- | --- | --- |
| Implemente a solução de receita de compras in-app e assinaturas do ROI360. | Valide e mensure automaticamente a receita proveniente de compras in-app, assinaturas de renovação automática e eventos relacionados através da App Store (iOS) ou do Google Play (Android). | Siga <Anchor target="_blank" href="/marketers/pt/docs/purchase-and-subscription-validation-overview">essas instruções</Anchor> para:<ol><li>Configure notificações do Google Play.</li><li>Configure notificações da App Store.</li><li>Integre a API do SDK de compras da AppsFlyer para Android e iOS.</li><li>Teste a mensuração da receita de compras in-app e assinaturas.</li><li>Publique as versões do aplicativo com o conector do SDK.</li></ol> | Desenvolvedor/Profissional de marketing |
| Configure relatórios de ETL de receita. (Disponível para assinantes do ROI360 Advanced) | Acesse e visualize dados de receita no seu BI com o maior nível de granularidade disponível, com atualizações várias vezes ao dia. | Configure os <Anchor target="_blank" href="/marketers/pt/docs/revenue-etl-reports">relatórios de ETL de receita</Anchor>. | Profissional de marketing/Desenvolvedor de BI |

</Accordion>

<div data-zendesk-anchors="overview=sobre-o-roi360 h_01HKHGX9JJQQCKF9SDZRSCM1XJ=sobre-o-roi360 h_01HYJ8PSPTFR6QH329TBR73AXM=cost-onboarding h_01HYJ8PSPTKBZ60TF7T0EMSCXW=ad-revenue-onboarding h_01HYJ8PSPTWK4SEGVJWG5J86E2=revenue-onboarding" />
