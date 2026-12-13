---
title: '[Beta] Visão geral do Agent Hub'
metadata:
  keywords:
    - Advertisers
    - Beta feature
    - Marketers
    - Agent Hub
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Agent Hub
  created_at: '2025-11-16T10:18:23Z'
  edited_at: '2026-11-20T01:06:58Z'
  id: 40967933109649
  locale: pt
  section: AI
  section_id: 36348470056081
  url: https://support.appsflyer.com/hc/pt/articles/40967933109649
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** O Agent Hub é uma plataforma centralizada da AppsFlyer que permite a gestão de agentes de IA, oferecendo insights de marketing práticos diretamente no seu workflow. Esses agentes fazem uma análise constante dos seus dados para fornecer outputs úteis e recomendar ações, tudo dentro do ambiente colaborativo da sua equipe.

<Embed title="[Beta] Visão geral do Agent Hub" typeOfEmbed="youtube" url="https://www.youtube.com/embed/LEuqdVEXBD0" providerUrl="https://www.youtube.com" />

<div id="about-agent-hub" />

## Sobre o Agent Hub

Cada agente assume uma tarefa de marketing de ponta a ponta: trabalha com seus dados, chega às próprias conclusões e as entrega onde sua equipe trabalha. O Agent Hub permite que você acesse diversos agentes criados pela AppsFlyer, ajudando a otimizar a sua atividade de marketing e a descobrir novas oportunidades de crescimento. Além disso, você pode **criar um agente** próprio que realiza ações definidas por você. Todo agente opera com integridade para dar suporte à tomada de decisões da sua equipe.

<div id="agent-hub-page" />

## Página do Agent Hub

A página do Agent Hub possui duas abas: **Meus agentes** e **Atividade**. Use-as para gerenciar agentes e revisar execuções que foram concluídas.

Use a aba **Meus agentes** para configurar, implementar e gerenciar agentes. Use a aba **Atividade** para revisar outputs, verificar execuções anteriores, fornecer feedback e analisar o raciocínio da execução com o AI Assistant.

<Accordion title="Meus agentes">

A aba **Meus agentes** mostra os agentes disponíveis para a sua conta.

Use essa aba para:

* Visualizar os agentes disponíveis.
* Configurar e implementar agentes.
* Gerenciar agentes implementados.
* Monitorar o status da última execução a partir do agent card.

<div id="prerequisites-and-permissions" />

#### Pré-requisitos e permissões

Alguns recursos do Agent Hub requerem configuração adicional, a depender do canal que você deseja utilizar para receber notificações.

<div id="slack-optional" />

##### Slack (opcional)

A configuração do Slack somente é necessária se você quiser receber outputs no Slack.

* Sua empresa precisa permitir o uso do aplicativo da AppsFlyer no Slack. Para isso:
  * Vá para o Agent Hub e selecione o agente que deseja usar.
  * Clique em **Conectar ao Slack** na configuração do agente.

Antes de configurar o agente, você deve criar um canal Slack dedicado dentro da sua empresa e convidar o aplicativo do Agent Hub para participar desse canal. Você deve informar o nome do canal para configurar o agente.

Para convidar o aplicativo para um canal:

1. No canal do Slack em que você deseja receber as notificações, digite: **/invite**
2. Escolha a opção de **adicionar um aplicativo ao canal.**

<Image align="center" alt="Opção de adicionar um aplicativo ao canal no canal do Slack - detalhes do menu" src="https://files.readme.io/6f4f06ff2a6871c38ab74347b05356b5482a859b3f40b02f01273abd3a10ee84-40967906089745.png" width="624px" />

Selecione **AppsFlyer Agent Hub** -> **Adicionar.**

<Image align="center" alt="Aplicativo AppsFlyer Agent Hub selecionado no diretório de apps do Slack com o botão Adicionar" src="https://files.readme.io/6290174c2950340f7766abb94f0080dbbcbd954cc44896a0f0ec1155fdd00524-40967906092049.png" width="624px" />

* As seguintes funções têm acesso total automático:
  * Administrador
  * Marketing manager
  * Gerente de equipe
  * Líder de marketing

* **Outras funções:** Exigem o recurso AI Tools habilitado por meio de <Anchor target="_blank" href="/marketers/pt/docs/user-management">Gestão de usuários</Anchor>.

<div id="email-optional" />

##### E-mail (opcional)

* E-mails só podem ser enviados para endereços de e-mail que estão conectados a uma conta do AppsFlyer.
* Os usuários devem estar inscritos para receber notificações da AppsFlyer. Para mais informações, clique <Anchor target="_blank" href="/marketers/pt/docs/notifications#quais-notificações-posso-receber">aqui</Anchor>.

Atenção: Em cada agente, você pode configurar até 5 endereços de e-mail.

<div id="set-up-an-agent" />

#### Configure um agente

Agentes podem ser configurados e implementados para funcionar com base em um cronograma ou manualmente. Você também pode configurar para onde o output do agente será enviado, como Slack ou e-mail.

Você pode monitorar o status da última execução diretamente a partir do agent card no Agent Hub. Para visualizar outputs concluídos e histórico de execuções, clique na aba **Atividade**.

Siga os passos abaixo para configurar e implementar um agente.

1. Faça login na AppsFlyer.
2. No menu à esquerda, acesse o **Agent Hub.**
3. No agente que você deseja configurar e implementar, clique em **implementar**.
4. Na página seguinte, defina as configurações necessárias do agente.
5. Adicione seu endereço de e-mail ou conecte seu workspace do Slack, se relevante.
   1. Certifique-se de que o canal do Slack foi configurado. [Veja os pré-requisitos](#pré-requisitos-e-permissões).
6. Selecione um cronograma de execução (atualmente baseado em UTC; fusos horários adicionais serão adicionados em breve).
7. Clique em **Implementar agente**.

O agente aparece em **Meus agentes**. Veja **Agentes predefinidos** e **Agente personalizado** abaixo para conferir a lista completa de agentes disponíveis e o que cada um faz.

</Accordion>

<Accordion title="Aba Atividade">

A aba **Atividade** mostra os outputs do agente após a conclusão de uma execução. Ela aparece quando pelo menos um agente concluiu outputs na sua conta.

Use essa aba para revisar a atividade recente do agente, visualizar outputs anteriores, fornecer feedback e fazer perguntas ao AI Assistant sobre uma execução específica.

A aba Atividade inclui duas seções:

| Seção | Descrição |
| --- | --- |
| Última atividade | Mostra a última execução concluída para cada instância do agente. |
| Execuções anteriores | Mostra execuções concluídas nos últimos 30 dias. |

Você pode filtrar a atividade por:

* Aplicativo
* Instância do agente

Atenção: o filtro de agente se baseia na instância específica do agente, não no tipo de agente.

<div id="view-activity-output" />

#### Ver atividade de output

Para ver a atividade de output:

1. Vá para o **Agent Hub**.
2. Clique na aba **Atividade**.
3. Selecione os filtros de aplicativo ou instâncias relevantes.
4. Clique em uma execução para expandi-la.

A execução expandida mostra o mesmo output enviado por Slack ou e-mail.

A partir da execução expandida, você pode:

* Copiar o output.
* Avaliar o output como positivo ou negativo.
* Adicionar feedback por escrito.
* Clique em **Analisar atividade** para fazer perguntas sobre a execução ao AI Assistant.

<div id="analyze-activity-with-ai-assistant" />

#### Analise a atividade com o AI Assistant

Use **Analisar atividade** para fazer perguntas ao AI Assistant sobre uma execução específica que foi concluída.

O recurso **Analisar atividade** está disponível para todos os agentes. O AI Assistant abre no contexto da execução selecionada. Ele pode ajudá-lo a entender como o agente chegou ao output final, quais dados foram utilizados e quais fatores foram considerados ou descartados.

Isso não é um bate-papo geral com o agente. O AI Assistant responder apenas a perguntas sobre a execução selecionada. Ele não realiza novo trabalho do agente, não acessa dados fora da execução nem faz previsões.

Para fazer perguntas ao AI Assistant sobre uma execução:

1. Vá para o **Agent Hub**.
2. Clique na aba **Atividade**.
3. Clique em uma atividade em execução para expandi-la.
4. Clique em **Analisar atividade**.
5. Escolha uma sugestão de pergunta ou digite uma nova.

Por exemplo, você pode digitar:

* Explique seu raciocínio.
* Em quais dados isso se baseou?
* Por que essa descoberta foi priorizada?
* Quais fatores o agente considerou?
* Quais fatores o agente descartou?

<div id="supported-and-unsupported-questions" />

##### Perguntas possíveis

| Você pode perguntar | Você não pode perguntar sobre |
| --- | --- |
| Como o agente chegou a um output | Dados que não foram incluídos na execução |
| Dados que o agente usou para a execução | Nova análise que não fazia parte da execução |
| Por que as descobertas foram priorizadas ou descartadas | Previsões futuras |
| O contexto e o raciocínio da execução selecionada | Recomendações gerais de otimização fora do contexto da execução |

<div id="notes" />

#### Observações

Ao usar a aba **Atividade** e **Analisar atividade**, lembre-se:

* O AI Assistant deve estar ativado para a conta. Se o AI Assistant estiver desativado, **Analisar atividade** não estará disponível. Veja <Anchor target="_blank" href="/marketers/pt/docs/account-settings#agent-hub">configurações da conta</Anchor>.
* O histórico de atividades inclui execuções concluídas apenas nos últimos 30 dias.
* Excluir um agente também exclui sua atividade anterior, incluindo outputs, descobertas e dados de raciocínio. Essa ação não pode ser desfeita.
* O AI Assistant responde apenas a perguntas sobre a execução selecionada. Ele não realiza novas análises, não acessa dados fora da execução nem faz previsões.

</Accordion>

<div id="agent-types" />

## Tipos de agentes

O Agent Hub inclui dois tipos de agentes: **Crie um agente**, configurado para uma tarefa definida por você; E agentes prontos para uso, que são implementados sem alterações.

<div id="h_01M3PDTFQDFQNMHTWKP23JV1A8" />

<Accordion title="Crie um agente">

Os agentes prontos para uso do Agent Hub executam tarefas específicas e predefinidas. Já o recurso **Crie um agente** executa uma tarefa que você adapta às suas necessidades específicas. Escreva a tarefa em linguagem simples, escolha o aplicativo, revise o plano elaborado pelo agente e defina como e quando você quer receber os resultados. Feito isso, o agente faz o trabalho de ponta a ponta, sob demanda ou de acordo com um cronograma, e envia o output para você.

Ele analisa os dados, executa a tarefa especificada e entrega os resultados solicitados. Como resultado, você pode receber uma lista, um resumo de performance semanal, uma investigação de causa raiz, uma recomendação com as evidências por trás dela ou uma análise ad hoc complexa. O output final se baseia nas exigências da tarefa executada.

Defina as instruções desejadas como se estivesse falando com um analista da sua equipe. Em seguida, o agente confirma o que entendeu, mostra como pretende realizar o trabalho e como define cada termo, e só começa a execução depois que você aprova.

<div id="how-to-make-an-agent" />

#### Como criar um agente

O processo é feito em três etapas: definir o agente, revisar o plano e por fim configurar e implementar as ações necessárias.

<div id="step-1-define-the-agent" />

##### Etapa 1: definir o agente

1. No AppsFlyer, vá para **Agent Hub** no menu à esquerda.
2. Em **Crie um agente**, clique em **criar**.
3. Em **Selecione seu aplicativo**, selecione o app. Você pode selecionar um aplicativo por agente.
4. (Opcional) Configure os filtros de **geo** e de **canal de mídia**. Se quiser incluir tudo, basta deixar os filtros em branco.
5. Em **Tarefa**, descreva a a tarefa desejada. Você também pode clicar em um prompt pronto e editá-lo conforme as suas necessidades.
6. Clique em **Gerar plano**.

<div id="step-2-review-the-agent-plan" />

##### Etapa 2: revisar o plano do agente

O agente transforma sua tarefa em um plano, que ele compartilha com você antes de executar uma ação. Esse é o momento no qual você pode identificar uma falha de interpretação ou uma definição que não corresponde à forma como a sua equipe mensura dados.

| Plano | O que verificar |
| --- | --- |
| Objetivo | Descrição da tarefa desejada. |
| Plano do agente | Como o agente vai executar o trabalho. |
| Configurações | Todas as métricas, janelas e limites da sua tarefa, explicados em detalhes, por exemplo: o que significa "retenção D7", o que significa "queda significativa" e quais canais de mídia fazem parte do escopo. Se algo não corresponde às suas próprias definições, esse é o momento de fazer as edições necessárias. |
| Filtros | O aplicativo, a geolocalização e o canal de mídia aos quais o agente será aplicado. |

A partir daqui:

* A opção de **editar** pode ser usada para alterar qualquer campo; em seguida, clique em **salvar alterações**.
* A opção de **começar de novo** leva você de volta à tarefa.
* **Aceitar plano** leva você adiante.

<div id="step-3-configure-and-deploy" />

##### Etapa 3: configurar e implementar

1. Escolha um **nome para o agente**.
2. Em **Selecionar como você quer receber os resultados**, selecione **Slack**, **e-mail** ou ambos.
   * Slack: clique em **Conectar ao Slack** se o workspace ainda não estiver conectado e, em seguida, selecione o canal.
   * E-mail: até cinco endereços de usuários da AppsFlyer.
3. Em **Executar cronograma**, selecione uma das opções.
4. Clique em **Implementar agente**.

Os cronogramas são executados em UTC.

O agente aparece em **Meus agentes**. O card mostra o status da execução mais recente. As execuções concluídas podem ser visualizadas no dashboard de **Atividade** e podem ser filtradas por aplicativo e nome do agente.

<div id="h_01M3PDTFQESQY349XK0SNH5NB8" />

<Accordion title="Dados utilizados ao criar um agente">

O recurso **Crie um agente** usa duas fontes de dados: a nível de evento e dados agregados. Ele escolhe a fonte de acordo com a tarefa, sem que você precise especificá-la. Em algumas tarefas, o agente usa ambas as fontes em uma única execução. Nesses casos raros, a mesma métrica pode mostrar valores ligeiramente diferentes entre diferentes etapas de uma execução. Para entender qual fonte o agente usou, verifique o raciocínio do agente usando o recurso **Analisar atividade**.

**Dados a nível de evento:** eventos brutos em todo o funil, desde o engajamento até a atividade no aplicativo. Isso é o que diferencia a opção de **criar um agente**: você pode definir suas próprias métricas e proporções, trabalhar no nível de cada usuário e rastrear sequências de eventos.

| O que está incluso | Detalhes |
| --- | --- |
| Engajamentos | Cliques e impressões |
| Instalações e reengajamentos | Conversões |
| Sessões | Eventos de abertura do aplicativo |
| Eventos in-app | Incluindo a receita de compras in-app |
| Dimensões | Canal de mídia, campanha, geolocalização (até o nível de cidade), dispositivo, versão do sistema operacional, versão do aplicativo, anúncio, ID do site e outros campos de eventos brutos |
| Disponibilidade dos dados | Últimos 30 dias |

**Dados de atividade e de cohort (agregados).** Todos os pontos de dados disponíveis no My Dashboards, incluindo custo.

| O que está incluso | Detalhes |
| --- | --- |
| Métricas | Instalações, conversões, primeiras visitas, sessões, contagem de eventos, usuários únicos, usuários ativos, receita, receita líquida, receita média por usuário (ARPU), receita por usuário único, contagem por usuário único, taxa de retenção |
| Eventos in-app, conversões, desinstalações, sessões | Contagem, usuários únicos, receita, receita líquida, contagem de primeiros eventos |
| Métricas de custo | Gasto (custo), eCPI, ROAS, ROI |
| Dimensões | Canal de mídia, canal, ID e nome da campanha, Ad set ID e nome, ad ID e nome do anúncio, ID do site, agência, palavras-chave, sub\_param\_1, categoria e tipo de engajamento e destino, App ID unificado, plataforma, loja de aplicativos no momento da instalação, versão do aplicativo, versão do sistema operacional e código do país (conversão), tipo de evento agregado (conversão, sessão, in-app, desinstalação), nome do evento, nome e tipo de conversão, tipo de monetização, is-attributed, is-organic, is-primary-attribution, data do evento (somente cohort), data do evento (conversão), dias após a conversão, moeda do cliente |
| Disponibilidade dos dados | Três anos para atividade, dois anos para cohort |

Os dados agregados são exibidos em USD e na moeda da sua conta. Dados agregados de cohort têm granularidade diária.

**Limitações atuais.** Essas limitações são temporárias e vão mudar à medida que o recurso **Crie um agente** sair da fase beta.

* Engajamento e custo fazem parte de fontes diferentes. Cliques e impressões são exibidos apenas nos dados a nível de evento; custo é exibido apenas em dados agregados. O agente não consegue juntar os dois, então métricas que combinam esses dois tipos de dados, como CPC, CPM, CTR, IPM e CPA, não retornam resultados. Métricas baseadas em custo que não precisam de dados de engajamento (gasto, eCPI, ROAS, ROI) são exibidas normalmente.
* Dados ausentes: dados gerados por Audiences, SKAdNetwork, SSOT, Protect360, Otimização de criativos e Incrementalidade; receita de anúncios e receita de assinaturas (a receita cobre apenas compras in-app).
* Métricas ou dimensões personalizadas definidas nos seus dashboards não são incluídas.
* As dimensões agregadas incluem dados a partir de junho de 2025 para plataforma, sub\_param\_1, destino de engajamento, tipo de engajamento e fonte (orgânico vs. não orgânico).
* Quando não há dados, o agente mostra 0, não N/A.
* "Primeiras visitas" e "revisitas" estão disponíveis apenas para aplicativos web.

<div id="note" />

> 📘 **Importante**
>
> Você pode identificar discrepâncias entre os valores brutos de eventos e os dados do dashboard. Os valores a nível de evento (dados brutos) e os valores agregados (dashboard) nem sempre correspondem; pequenas diferenças entre os dois são esperadas. Valores agregados devem corresponder àqueles exibidos no My Dashboards para o mesmo aplicativo e as mesmas datas.

</Accordion>

<div id="h_01M3PDTFQEF8ZPV4PP04YGNGBK" />

<Accordion title="Como definir uma tarefa">

A qualidade do plano que o agente cria depende da qualidade do briefing fornecido. Por isso, é importante fornecer uma descrição detalhada da tarefa que você quer que seja executada:

1. **O trabalho.** O que você quer que seja feito, descrito em linguagem simples. Lembre-se de usar verbos como: comparar, classificar, identificar, sinalizar, encontrar, recomendar, resumir.
2. **Período de análise.** Defina uma janela de tempo específica. Por exemplo: "a última semana completa" ou "os últimos 14 dias x os 14 anteriores". Não inclua o dia de hoje, pois os dados coletados são parciais.
3. **Escopo.** A geolocalização, o canal de mídia, a campanha ou a plataforma que devem fazer parte da análise. Você também pode definir a geolocalização e o canal de mídia como filtros.
4. **Métricas e limites.** Nomeie seus KPIs e explique como você os define. Por exemplo, explicar que "uma queda de mais de 10% em relação à semana anterior deve ser considerada uma mudança significativa" é uma forma de oferecer ao agente uma regra que ele pode aplicar.
5. **Output desejado.** Se for importante, diga: quero receber "uma tabela organizada por gasto", "um breve resumo com as três principais conclusões" ou "apenas identifique o que pedi, sem uma narrativa adicional".
6. **Por quê.** O contexto ajuda o agente a decidir o que deve ser priorizado.

Para ver os detalhes de configuração, consulte **Pré-requisitos e permissões**.

</Accordion>

<div id="h_01M3PDTFQE6GP95M541FYHG15N" />

<Accordion title="Revisar e refinar uma execução">

Execuções concluídas aparecem no dashboard de **Atividade** e o mesmo conteúdo é enviado para o Slack ou por e-mail. A partir de uma execução, você pode copiar o output, dar um joinha para cima ou para baixo, adicionar feedback por escrito e selecionar [Analisar atividade](#analise-a-atividade-com-o-ai-assistant) para perguntar ao AI Assistant como o agente chegou ao resultado.

Se uma execução voltar vazia ou com resultados fora do esperado, leia o raciocínio antes de mudar a tarefa. Em [Analisar atividade](#analise-a-atividade-com-o-ai-assistant), pergunte quais dados o agente usou, por que chegou a esse resultado e o que deve mudar no plano. Reescrever a tarefa sem o contexto completo normalmente produz uma nova resposta incorreta. Depois de analisar todas essas informações, edite o plano ou a tarefa e execute o agente novamente.

Se o raciocínio também estiver vazio, é possível que você tenha solicitado dados que ainda não existem. Consulte **Limitações** acima, revise o prompt e tente novamente.

<div id="note-1" />

> 📘 **Importante**
>
> Você não pode voltar ao prompt original depois de salvar e implementar um agente. Só é possível editar o plano aprovado do agente.

Consulte a [página do Agent Hub](#página-do-agent-hub) e [Analisar atividade com o AI Assistant](#analise-a-atividade-com-o-ai-assistant) para mais detalhes.

</Accordion>

<div id="h_01M3PDTFQE2XA949N4GPBSHVKY" />

<Accordion title="Gerenciar um agente criado a partir do recurso Crie um agente">

No card do agente em **Meus agentes**, você pode executar o agente imediatamente, editar sua configuração (nome, entrega, cronograma) ou excluí-lo.

Excluir um agente também exclui seu histórico, incluindo outputs e raciocínios. Essa ação não pode ser desfeita.

</Accordion>

<div id="h_01M3PDTFQEENY4TB2QY7M1MPN9" />

<Accordion title="Informações úteis">

* Você pode selecionar apenas um app por agente. Crie um agente separado para cada app.
* O dashboard de Atividade mantém o histórico de execuções dos últimos 30 dias.

</Accordion>

</Accordion>

<div id="h_01M3PDTFQEDCZ7AJFC1FCTHERZ" />

<Accordion title="Agentes prontos para uso">

Agentes prontos para uso já estão prontos para implementação: escolha um, configure-o e deixe que ele seja executado nos seus dados. A tabela abaixo traz um resumo do que cada agente faz. Expanda uma seção para ver os detalhes completos antes de implementar.

<div id="h_01M3PDTFQET68PRA9CN49CQ8Q7" />

<Accordion title="Identificar oportunidades criativas">

**Tarefa.** Encontra os criativos com melhor performance e mostra onde eles ainda não estão em execução. O agente avalia a performance dos criativos em todos os seus parceiros nos últimos 30 dias, classifica os melhores assets e, em seguida, verifica cada parceiro para ver quais desses criativos estão ausentes. Como resultado, você recebe uma lista com recomendações de posições específicas, com os números que justificam cada uma delas.

**Onde usar.** Gasto e ROAS a nível de criativo entre parceiros, ao longo dos últimos 30 dias. Requer a solução de Otimização de criativos.

**Resultados da execução.** O agente identifica criativos com melhor performance, incluindo o gasto e ROAS correspondentes. Além disso, ele analisa cada parceiro e mostra quais desses criativos não estão atualmente em execução e o motivo para adicioná-los. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQE2WB2SNWBCS81C2DE" />

<Accordion title="Resumos executivos personalizados">

**Tarefa.** Envia uma atualização de performance que, sem o agente, você faria manualmente para enviar para gerentes e stakeholders. O agente lê seus analytics agregados, identifica tendências, destaques e mudanças relevantes ao longo do período analisado e transforma tudo em um resumo com recomendações específicas, pronto para ser encaminhado.

**Onde usar.** Analytics agregados em todos os seus aplicativos e canais de mídia. Nenhum recurso premium é necessário.

**Resultados da execução.** Um resumo por escrito: principais tendências, destaques e piores performances, mudanças relevantes e próximas etapas recomendadas. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQEB9MKH44X5XX4AGDT" />

<Accordion title="Análise de Deep Research">

**Tarefa.** Executa uma análise semanal do que mudou e por quê. Toda segunda-feira, o agente compara as duas semanas completas mais recentes (de segunda a domingo) e analisa dados brutos a nível de evento entre parceiros, geolocalizações, versões de sistema operacional e versões de SDK, identificando mudanças que os dashboards agregados não conseguem mostrar, incluindo problemas de configuração que parecem mudanças de performance.

**Onde usar.** Dados brutos e consolidados a nível de evento. O agente exclui deliberadamente a semana atual para evitar dados parciais ou ainda não consolidados. Por exemplo, na segunda-feira, 26 de janeiro, ele compara 12 a 18 de janeiro com 5 a 11 de janeiro. Nenhum recurso premium é necessário.

**Resultados da execução.** Um relatório escrito com as mudanças relevantes de uma semana para outra, o que as impulsiona e os problemas de configuração identificados nesse período. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Semanalmente, todas as segundas-feiras ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQEPFMS38RWXT923VX7" />

<Accordion title="Detectar anomalias de performance">

**Tarefa.** Monitora seus principais KPIs todos os dias e avisa quando algo muda sem que devesse. O agente compara cada métrica à sua faixa esperada, sinaliza anomalias positivas ou negativas significativas e explica o que mudou e onde: um pico de CPI em um parceiro, uma queda de IPM em uma geolocalização ou uma campanha cuja performance caiu repentinamente.

**Onde usar.** Dados diários de KPI entre parceiros, campanhas e geos. Nenhum recurso premium é necessário.

**Resultados da execução.** Alertas explicativos: qual métrica mudou, quanto mudou, em qual parceiro, campanha ou geo, e o motivo mais provável. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQEFHYR29GN1XMRM16N" />

<Accordion title="Detectar problemas de configuração">

**Tarefa.** O agente analisa sua configuração de mensuração e alerta sobre problemas que podem degradar silenciosamente a qualidade dos dados. O agente verifica integrações inativas nos dashboards de SKAdNetwork e Custo, atribuições de view-through desativadas pelo modelo probabilístico e outros problemas de configuração para que você identifique esses problemas antes que eles distorçam a leitura de uma campanha.

**Onde usar.** Status de integração e configuração em seus aplicativos e parceiros. Nenhum recurso premium é necessário.

**Resultados da execução.** O agente envia alertas a cada problema encontrado, identificando onde ele está e como pode ser corrigido. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQEP6E7D4TF5G4PX1KV" />

<Accordion title="Monitorar lançamentos de aplicativos">

**Tarefa.** Mantém você por dentro dos lançamentos do seu próprio aplicativo sem precisar esperar pela equipe de desenvolvimento. O agente monitora os lançamentos nas lojas de aplicativos do iOS e Android, avisa quando uma versão entra no ar, acompanha o avanço do lançamento e destaca as mudanças relevantes para marketing: novos recursos, mudanças no comportamento in-app e eventos adicionados ou removidos. Assim, você pode alinhar campanhas de UA com o que realmente acontece no aplicativo.

**Onde usar.** Dados de lançamento na loja de aplicativos e definições de eventos in-app para os seus aplicativos. Nenhum recurso premium é necessário.

**Resultados da execução.** O agente envia alertas de lançamento com versão, status de rollout e um resumo das mudanças relevantes de marketing. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M3PDTFQEEKJQTRKEC9GK4TE6" />

<Accordion title="Otimizar estratégia anti-fraudes (Protect360)">

**Tarefa.** Busca sinais iniciais de fraude no seu tráfego e mostra o que deve ser feito. O agente analisa seus dados do Protect360 em busca de padrões emergentes, reporta as principais descobertas e recomenda ações que reduzem a exposição à fraude sem comprometer a performance.

**Onde usar.** Dados do Protect360. Requer o Protect360 e os recursos da versão beta fechada do Protect360.

**Resultados da execução.** Descobertas e recomendações no dashboard do Protect360.

**Frequência.** Semanalmente, às segundas-feiras ou sob demanda.

</Accordion>

<div id="h_01M57AQ8G83P5H1JDJ4FM9ETCV" />

<Accordion title="Mensurar a incrementalidade para UA">

**Tarefa.** O agente **Mensurar a incrementalidade para UA** orienta você ao longo de todo o ciclo de vida dos testes de incrementalidade, facilitando todo o processo sem exigir conhecimentos mais aprofundados. Ele define o que deve ser testado, explica o que significam os resultados do seu experimento e recomenda ações de marketing concretas, agilizando o processo de aprendizado e fornecendo em um fluxo de trabalho guiado que permite que você mensure o impacto causal do seu gasto com UA paga (como quais instalações ou eventos aconteceram por causa dos seus anúncios x quais você teria conquistado de forma orgânica).

**Onde usar.** Dados de instalações, eventos in-app, receita e de custo dos últimos 90 dias; todos os dados de experimentos de incrementalidade para UA.

**Resultados da execução.** Um relatório estruturado em três partes: (1) o status atual de UA e a análise de experimentos ativos ou concluídos, (2) um plano sequencial de testes que define o que testar em seguida e por que isso importa para o seu orçamento e (3) ações de marketing recomendadas — expandir, manter, cortar ou testar novamente.

**Frequência.** O agente é executado conforme o cronograma definido. Por padrão, a frequência é semanal. Você pode aumentar a frequência para diariamente ou acioná-lo pontualmente para ter uma leitura atualizada sempre que precisar.

**Configurar.** Exige uma assinatura premium da solução de Incrementalidade para UA. Inicie o agente no Agent Hub e selecione um aplicativo, país e métrica de sucesso; em seguida, defina o cronograma de envio (ou acione de forma pontual). O agente herda a política de geo degisn definida na Incrementalidade para UA.

**Informações úteis.** O agente faz uma recomendação. Ele nunca mexe no seu orçamento nem inicia um experimento por conta própria; primeiro você deve aprovar, e em seguida ele age. Os agentes são específicos para cada aplicativo, país e evento. Por exemplo, seus aplicativos Android e iOS devem ter dois agentes separados. Como acontece com qualquer output de IA, recomendamos que você sempre valide o resultado antes de agir.

</Accordion>

<div id="h_01M3PDTFQEP2RQW39AD8127J19" />

<Accordion title="Verificação da integridade da web">

**Tarefa.** O agente analisa como seu aplicativo web coleta eventos e atribui conversões a fontes de marketing. O relatório mostra o que está funcionando, sinaliza problemas que podem afetar a precisão da atribuição e recomenda melhorias de implementação.

**Onde usar.** Configurações de atribuição do aplicativo web selecionado e dados recentes de SDK ou server-to-server. O agente verifica a coleta de dados, eventos e receita, links de campanha, referrers, identidade e configuração cross-platform. A janela de análise padrão é de sete dias.

**Resultados da execução.** Um relatório com duas seções: o que foi verificado e aprovado, e as melhorias recomendadas. As descobertas incluem valores que explicam os resultados, uma correção recomendada e um status verde, amarelo ou vermelho de acordo com o impacto.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M6A3KZ7XQ4N8RW5TB2VD9HYC" />

<Accordion title="Monitore o consumo do plano">

**Tarefa.** Acompanhe o uso da sua assinatura sem precisar verificar manualmente o status do plano. O agente avisa se você já ultrapassou o limite do plano, prevê se está prestes a ultrapassá-lo e destaca mudanças incomuns de uma semana para outra, para que você possa agir antes que os custos pelo uso excedente se acumulem.

**Onde usar.** Sua cota e seu uso em **My plan**, mensurados conforme a forma de cobrança do plano, além do consumo por aplicativo e canal de mídia. Disponível para usuários com a permissão **Plan, Payment & Billing**. Nenhum recurso premium é necessário.

**Resultados da execução.** Sempre que o agente executa uma consulta, você recebe o status de uso e vê quais aplicativos e canais de mídia impulsionam o consumo. Quando algo exige atenção, como uma previsão de uso excedente ou um aumento acentuado de uma semana para outra, você também recebe uma previsão do excedente com uma próxima etapa recomendada, além de um resumo do que mudou. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Pode ser configurada conforme as opções padrão ou sob demanda.

</Accordion>

<div id="h_01M7Q5QW46FVQHD1FN20GK3R6V" />

<Accordion title="Monitore a integridade das audiências">

**Tarefa.** Monitora os uploads das suas audiências e alerta você sobre qualquer falha. O agente verifica os uploads mais recentes dos aplicativos e canais de mídia selecionados por você e envia um alerta diário sobre qualquer falha, incluindo detalhes do erro e uma correção recomendada.

**Onde usar.** Os status dos uploads de todas as audiências ativas nos últimos sete dias. Requer <Anchor target="_blank" href="/marketers/pt/docs/audiences-guide">Audiences</Anchor>.

**Resultados da execução.** Uma lista de todas as novas falhas, com o motivo de cada uma, as audiências afetadas, uma correção recomendada e um link para a página relevante. O agente também envia um alerta quando não encontra novas falhas ou quando você não tem audiências ativas. Os resultados são enviados para o Slack ou por e-mail.

**Frequência.** Feito para ser executado diariamente. Você seleciona em uma lista de opções o horário em UTC em que o agente será executado. Também há agendamentos semanais e mensais, e você pode executar o agente sob demanda.

**Configurar.** Selecione os aplicativos e canais de mídia que deseja monitorar. Em seguida, selecione um canal de entrega (Slack, e-mail ou ambos) e uma agenda de execução. Consulte [Configurar um agente](#configure-um-agente) para ver todas as etapas.

**Informações úteis.** O agente envia alertas sobre uma falha específica no máximo sete vezes seguidas.

</Accordion>

<div id="h_01M5VP47MCYYQVP89CJN9KZ4BP" />

<Accordion title="[Beta fechado] Otimize o Share of Voice no Apple Ads">

**Tarefa.** Mantém o seu Share of Voice (SoV) para as suas palavras-chave principais no intervalo de valores definido, sem pagar a mais. O SoV, também conhecido como share de impressões, é a porcentagem de pesquisas qualificadas para uma palavra-chave onde o seu anúncio é exibido. Quando uma palavra-chave fica abaixo ou ultrapassa o intervalo definido, o agente recomenda uma mudança de bid: aumentar o bid máximo de custo por toque (CPT máx.) para recuperar o share ou reduzi-lo para não pagar a mais.

**Como o agente verifica seu SoV.** A Apple relata o SoV com um dia de atraso, mas o leilão muda ao longo do dia. Em **Duração fora da meta**, escolha por quanto tempo o resultado pode ficar de fora da meta antes que o agente recomende uma alteração no bid:

| Duração fora da meta | Com base em | Quando você recebe a recomendação |
| --- | --- | --- |
| Intradiária | A cada hora, o agente fornece uma estimativa de SoV comparada com o SoV oficial da Apple no dia anterior | No intervalo de algumas horas |
| 1 dia | SoV diário oficial da Apple | Quando o resultado do dia anterior fica de fora da meta |
| 2 dias | SoV diário oficial da Apple | Após dois dias consecutivos fora da meta |
| 3 dias | SoV diário oficial da Apple | Após três dias consecutivos fora da meta |
| 5 dias | SoV diário oficial da Apple | Após cinco dias consecutivos fora da meta |
| 7 dias | SoV diário oficial da Apple | Após sete dias consecutivos fora da meta |

Com durações diárias, o agente verifica uma vez por dia quando os dados da Apple estão disponíveis.

**Onde usar.** Dados horários do Apple Ads a nível de palavra-chave (impressões, toques, gasto e bid máximo de CPT) e relatório diário de share de impressões da Apple. O agente coleta ambos a partir da sua conexão com o Apple Ads em **Configurações de custo** e usa os últimos 30 dias como histórico. Requer o ROI360.

**Resultados da execução.** Para cada palavra-chave e geolocalização:

* O intervalo de SoV mais recente da Apple e se a palavra-chave está acima ou abaixo da meta.
* A mudança de bid recomendada em %.
* O lance máximo de CPT atual e recomendado para cada campanha e grupo de anúncios onde a palavra-chave é utilizada.
* Com durações diárias, o agente mostra por quantos dias seguidos a palavra-chave ficou fora da segmentação.

As palavras-chave que estão dentro da meta ou ainda não têm uma recomendação são exibidas no final. Os resultados sãp enviados para o Slack ou por e-mail, e para o dashboard de **Atividade**.

**Aplicar uma recomendação.** Em **Atividade**, cada mudança de bid aparece como um card. Clique em **Aplicar** para enviar o bid recomendado ao Apple Ads, edite o bid e depois clique em **Aplicar** ou **Rejeitar**. Nada muda no Apple Ads até você aplicar uma recomendação.

**Frequência.** Essa são as opções disponíveis:

* **Quando acionado:** o agente envia uma mensagem apenas quando há uma nova recomendação ou uma recomendação alterada. A frequência das verificações depende da duração fora da meta selecionada. Para mais informações, consulte **Como o agente verifica seu SoV**.
* **Sem cronograma:** o agente é executado apenas quando você o executa manualmente.

**Configurar. Para implementar o agente:**

1. Em **Configurações de custo**, conecte o Apple Ads com a conta que executa suas palavras-chave.

   <div id="note-2" />

   > 📘 **Atenção**
   >
   > Para conectar o Apple Ads, use uma conta que não seja de agência e forneça permissões de **Leitura e escrita**. Assim, você poderá aplicar alterações de bids diretamente no Agent Hub. Com acesso de somente leitura, você recebe recomendações, mas não pode aplicá-las, e os bids devem ser alterados manualmente no Apple Ads.

2. No **Agent Hub**, no card **Otimizar Share of Voice do Apple Ads**, clique em **Implementar agente**.
3. Digite um **Nome para o agente** ou use o nome preenchido automaticamente.
4. Em **Selecione seu aplicativo iOS**, selecione o app. Você pode selecionar apenas um app por agente.
5. Em **Palavras-chave**, insira pelo menos uma e no máximo três palavras-chave, conforme configuradas nas suas campanhas do Apple Ads.
6. Em **Geo do Apple Ads**, selecione até cinco geolocalizações.
7. Em **Intervalo de Share of Voice**, selecione o intervalo de valores desejado, como 81-90%.
8. Em **Duração fora da meta**, selecione por quanto tempo o bid pode ficar de fora da meta antes que o agente recomende uma alteração.
9. Em **Selecionar como você quer receber os resultados**, selecione **Slack**, **e-mail** ou ambos.
10. Em **Executar cronograma**, selecione **Quando acionado** ou **Sem cronograma**.
11. Clique em **Implementar agente**.

**Ainda não recebi nenhuma recomendação.** Uma palavra-chave e um geo podem mostrar esse status em dois casos:

* Não há dados suficientes. Por exemplo, a palavra-chave tem baixo volume de pesquisa e, portanto, a Apple não relata o SoV para ela. Ou então, a palavra-chave não é usada nessa geolocalização.
* O bid mudou recentemente. O agente espera para ver o efeito da mudança antes de fazer uma nova recomendação.

**Limitações.** Lembre-se:

* **A primeira execução acontece no dia seguinte.** Depois que você implementa um novo agente, ele preenche retroativamente 30 dias de histórico na manhã seguinte (UTC). O agente só começa a ser executado depois que o preenchimento retroativo (backfill) é concluído.
* **Conexão do Apple Ads.** A conexão do Apple Ads em **Configurações de custo** deve ser de uma conta que não seja uma agência. Para aplicar alterações de bid, são necessárias permissões de leitura e escrita.
* **O bidding automatizado não é compatível.** Se uma campanha usar bidding automatizado no Apple Ads, as palavras-chave dela não terão um bid máximo manual de CPT. Nesse caso, o agente não pode recomendar nem aplicar uma alteração de bid.
* **Use campanhas com uma única geolocalização.** O Apple Ads define um bid por palavra-chave por grupo de anúncios, para todos os países segmentados pela campanha. Se uma campanha segmentar vários países, uma alteração de bid para uma geolocalização também a altera para os outros. Assim, a recomendação final pode não ser precisa.
* **Escopo por agente.** Um aplicativo, até três palavras-chave e até cinco geolocalizações. Crie mais agentes para mais palavras-chave ou geolocalizações.

**Informações úteis.** O agente nunca altera um bid por conta própria. Você aprova cada alteração. Como acontece com qualquer output de IA, valide as recomendações antes de aplicá-las.

</Accordion>

</Accordion>

<Accordion title="Posso criar meus próprios agentes?">

Sim. O recurso **Crie um agente** permite que você defina a tarefa a ser executada. Para mais informações, consulte a seção [**Crie um agente**](#h_01M3PDTFQDFQNMHTWKP23JV1A8).

</Accordion>

<Accordion title="O Agent Hub está disponível para todos os tipos de conta?">

Não. Atualmente, o Agent Hub está disponível apenas para anunciantes.

</Accordion>

<Accordion title="Todos os agentes estão disponíveis para todos?">

A disponibilidade dos agentes varia com base na sua assinatura da AppsFlyer e no acesso a produtos premium. Entre em contato com seu CSM para detalhes específicos.

</Accordion>

<Accordion title="Administradores podem desativar o Agent Hub de uma conta?">

Sim. Os administradores podem gerenciar a disponibilidade do Agent Hub em **Configurações da conta e Recursos de IA**.

Na configuração padrão, o Agent Hub fica automaticamente disponível para a conta.

Se um administrador desativá-lo:

* Todos os usuários perdem acesso ao Agent Hub.
* Todos os agentes existentes são excluídos permanentemente e não podem ser restaurados.
* Qualquer agente ativo é interrompido.

Se um administrador ativar o Agent Hub novamente mais tarde, os usuários poderão acessá-lo novamente, mas deverão criar e implementar agentes do zero.

Consulte <Anchor target="_blank" href="/marketers/pt/docs/account-settings#agent-hub">Configurações da conta</Anchor> para mais informações.

</Accordion>

<Accordion title="Onde posso receber notificações?">

Você pode receber notificações por e-mail ou Slack. As notificações por e-mail exigem que você esteja inscrito para receber notificações de recursos de IA na Central de notificações.

</Accordion>

<Accordion title="Por que não estou recebendo notificações por e-mail?">

Se você concluiu os pré-requisitos para notificações por e-mail, mas ainda não recebe e-mails do Agent Hub, é possível que você tenha cancelado anteriormente o recebimento de e-mails da AppsFlyer. Se precisar de ajuda, entre em contato com o nosso suporte.

</Accordion>

<Accordion title="A AppsFlyer treina modelos de IA nos meus dados?">

Não. A AppsFlyer não usa seus dados para treinar nenhum modelo de IA. A IA pode produzir resultados imprecisos ou incompletos, por isso reveja os outputs antes de agir com base neles.

</Accordion>

<div data-zendesk-anchors="about-agent-hub=sobre-o-agent-hub h_01KA62R2NX6YEFMVG0SN0Y7NQ9=sobre-o-agent-hub agent-hub-page=p%C3%A1gina-do-agent-hub h_01KQF6P3ED1KB47THJP8J3KAE5=p%C3%A1gina-do-agent-hub prerequisites-and-permissions=pr%C3%A9-requisitos-e-permiss%C3%B5es h_01KQF8YAEDQW52YMK3W4FE2KE1=pr%C3%A9-requisitos-e-permiss%C3%B5es h_01KQF8H9A6FPB3VVBWAAXM257W=slack-opcional h_01KQF8HEEMRBFK1K54VH2YDPSC=e-mail-opcional set-up-an-agent=configure-um-agente h_01KQF8T91KTZ01YKJD8JT6G0ZJ=configure-um-agente view-activity-output=ver-atividade-de-output h_01KQF6P3EJMJDMF0BWWXQA091K=ver-atividade-de-output analyze-activity-with-ai-assistant=analise-a-atividade-com-o-ai-assistant h_01KQF6P3EMCX0HQKPVQ89S9VGF=analise-a-atividade-com-o-ai-assistant h_01KQF6P3EPWHV7J742F3S4Q0GY=perguntas-poss%C3%ADveis notes=observa%C3%A7%C3%B5es h_01KQF7NTQYDGA17KCCMTNYY72H=observa%C3%A7%C3%B5es agent-types=tipos-de-agentes h_01M3PDTFQDAEVRHJYK4ZJXQ3DH=tipos-de-agentes create-a-custom-agent=como-criar-um-agente h_01M3PDTFQEJA8GAE579P1AZG0E=como-criar-um-agente step-1-define-the-agent=etapa-1-definir-o-agente h_01M3PDTFQECPBKDEXMQMPZJTCS=etapa-1-definir-o-agente step-2-review-the-agent-plan=etapa-2-revisar-o-plano-do-agente h_01M3PDTFQEF9QCN15FKMRST3GW=etapa-2-revisar-o-plano-do-agente step-3-configure-and-deploy=etapa-3-configurar-e-implementar h_01M3PDTFQE7FN9GPTJ5GEKSNVG=etapa-3-configurar-e-implementar h_01M3PDTFQEZJGPZ0AY4ZWRDR8D=importante h_01M3PDTFQENS64JZYT2Y56QMXQ=importante-1 h_01M5VP47MCS7HM339EW9AT6NGG=aten%C3%A7%C3%A3o" />
