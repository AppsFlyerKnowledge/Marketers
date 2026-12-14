---
title: Cross-platform no My Dashboards
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shani-elkabetz
    - Marketers
    - Cross-Platform Measurement
  created_at: '2026-12-08T08:41:03Z'
  edited_at: '2026-12-10T01:58:38Z'
  id: 53843826261393
  locale: pt
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/pt/articles/53843826261393
---
> **Resumo:** Mensure seus clientes em mobile, web, CTV, PC e console no My Dashboards e veja como eles transitam entre plataformas. Use este guia para configurar a mensuração cross-platform, interpretar o dashboard cross-platform e criar o widget Jornadas.

<div id="about-cross-platform-in-my-dashboards" />

## Sobre o cross-platform no My Dashboards

A mensuração cross-platform no My Dashboards conecta a atividade de um cliente em mobile, web, CTV, PC e console. A AppsFlyer usa o Customer User ID (CUID) para reconhecer o mesmo cliente em cada plataforma. Você vê o caminho completo, desde o primeiro engajamento com um anúncio até as ações seguintes do cliente, e atribui os resultados à campanha que o atraiu.

Tradicionalmente, a atribuição se concentra nos dispositivos. Ela associa eventos e conversões a dispositivos individuais. No modelo cross-platform, a atribuição se baseia no usuário. A AppsFlyer unifica as interações de um cliente em diferentes dispositivos e plataformas usando um único identificador: o CUID. Com isso, você tem uma visão mais clara da jornada do usuário, uma atribuição mais precisa e decisões de marketing mais bem informadas.

Como a AppsFlyer mensura no nível do usuário, ela também soma a receita de todas as plataformas para obter o LTV total de cada usuário. Você pode comparar seu custo de aquisição com o valor total de um cliente, e não apenas com a receita na plataforma em que o adquiriu.

Os dados cross-platform exigem uma linha de produto e a adesão à atribuição cross-platform. Consulte [Configurar a mensuração cross-platform](#configure-a-mensuração-cross-platform).

<div id="how-cross-platform-measurement-works" />

## Como funciona a mensuração cross-platform

Esses conceitos se aplicam a todos os widgets cross-platform do My Dashboards.

| Conceito | A descrição |
| --- | --- |
| Linha de produto | Um grupo de aplicativos específicos de cada plataforma que pertencem a uma única marca. A AppsFlyer calcula todos os dados cross-platform dentro de uma linha de produto. |
| CUID | O Customer User ID que a AppsFlyer usa para conectar eventos do mesmo cliente em diferentes plataformas. Aquisições de usuários e ativações de plataformas contam apenas CUIDs distintos. Outras métricas multiplataforma que reportam usuários únicos usam o CUID quando ele está disponível. Quando o CUID não está disponível, elas usam o ID da AppsFlyer. |
| Data de aquisição | A data da primeira aquisição do cliente na linha de produtos, em qualquer plataforma. Em visualizações multiplataforma, os cohorts se baseiam nessa data. |
| Fonte de atribuição | O canal de mídia da primeira aquisição do cliente na linha de produtos, em qualquer plataforma. Esse canal pode ser pago ou orgânico. A AppsFlyer atribui a essa fonte todos os eventos posteriores do mesmo CUID na linha de produtos. |
| LTV completo do usuário | A soma de todos os eventos de receita de cada usuário em todas as plataformas da linha de produtos, incluindo apps mobile, web, PC e console. Veja [LTV completo do usuário em todas as plataformas](#ltv-completo-do-usuário-em-todas-as-plataformas). |
| Janela de restauração de inatividade | O período de inatividade após o qual a AppsFlyer considera um cliente que retornou como recém-adquirido. Se você ativou o reengajamento, a AppsFlyer considera o cliente como reengajado. Você pode definir a janela entre 14 e 390 dias. O padrão é 90 dias. |

<div id="complete-user-ltv-across-platforms" />

## LTV completo do usuário em todas as plataformas

A mensuração cross-platform calcula o LTV no nível do usuário. A AppsFlyer soma todos os eventos de receita de todas as plataformas da linha de produtos, incluindo apps mobile, web, PC e console. O resultado é o LTV completo do usuário em todas as plataformas.

Use o LTV completo para entender a economia unitária. Compare o custo de aquisição de clientes (CAC) com o valor total do cliente, não apenas com a receita gerada na plataforma em que você o adquiriu.

Por exemplo, um cliente instala seu app mobile após um anúncio da Meta, faz uma compra no app e depois assina no seu site. A mensuração cross-platform soma os dois eventos de receita ao LTV do mesmo usuário. Na visualização Aquisição de usuários, a AppsFlyer atribui o valor total ao canal de mídia que adquiriu o usuário.

<div id="why-numbers-differ-from-platform-level-dashboards" />

## Por que os números diferem dos dashboards em nível de plataforma

Os widgets cross-platform fazem a mensuração no nível do usuário usando o CUID. Os dashboards em nível de plataforma contabilizam instalações e plataformas como usuários distintos. Por isso, os números dos dois tipos de dashboard podem ser diferentes.

Por exemplo, um cliente interage com sua marca tanto no app mobile quanto no site:

| Painel | Como a AppsFlyer contabiliza o cliente |
| --- | --- |
| Em nível de plataforma | Um usuário no mobile e outro na web. |
| Cross-platform | Um usuário, com duas plataformas ativadas. |

Os dois tipos de dashboard também diferem nos seguintes aspectos:

| Diferença | Dashboards em nível de plataforma | Widgets cross-platform |
| --- | --- | --- |
| Unidade contada | Instalações ou plataformas | Usuários identificados pelo CUID |
| Usuários em várias plataformas | Contabilizados uma vez por plataforma | Contabilizados uma vez |
| preditivas | Receita em uma única plataforma | Receita em todas as plataformas |
| Eventos sem um CUID | Inclusos | Depende da métrica. Veja a descrição do CUID em [Como funciona a mensuração cross-platform](#como-funciona-a-mensuração-cross-platform). |

Para as diferenças na lógica de atribuição e na data de atribuição, consulte <Anchor target="_blank" href="/marketers/pt/docs/beta-user-based-cross-platform-attribution">Atribuição cross-platform baseada em usuários</Anchor>.

<div id="set-up-cross-platform-measurement" />

## Configure a mensuração cross-platform

Antes de visualizar dados cross-platform no My Dashboards, conclua as etapas a seguir na AppsFlyer e no código do seu aplicativo.

**Para configurar a mensuração cross-platform:**

1. Na AppsFlyer, atribua seus aplicativos a uma linha de produtos. Veja <Anchor target="_blank" href="/marketers/pt/docs/product-line-group-apps-for-cross-platform-attribution#como-configurar-uma-linha-de-produto">Linha de produtos: agrupe aplicativos para atribuição cross-platform</Anchor>.
2. Ative a atribuição cross-platform.
3. Para mensurar o reengajamento entre plataformas, ative a atribuição de reengajamento cross-platform. Veja <Anchor target="_blank" href="/marketers/pt/docs/beta-user-based-cross-platform-re-engagement-attribution">Atribuição de reengajamento cross-platform</Anchor>.
4. Defina a janela de restauração da inatividade entre 14 e 390 dias. O padrão é 90 dias.
5. Configure o SDK da AppsFlyer nos seus aplicativos para enviar eventos com o CUID. Você também pode enviar CUIDs por meio de uma integração server-to-server (S2S). Se precisar de instruções para desenvolvedores, acesse o artigo <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/set-customer-user-id">Set Customer User ID</Anchor>. Para consultar os requisitos do SDK, veja <Anchor target="_blank" href="/marketers/pt/docs/beta-user-based-cross-platform-attribution">Atribuição cross-platform baseada em usuários</Anchor>.

<div id="view-cross-platform-data-in-my-dashboards" />

## Visualize dados cross-platform no My Dashboards

**Para visualizar dados entre plataformas:**

1. Na AppsFlyer, acesse **My Dashboards**.
2. Selecione o modelo **Cross-platform** ou crie um dashboard personalizado.
3. Na barra superior, selecione **Linha de produto**, **Tipo de visualização**, **Intervalo de datas** e os demais filtros.

<div id="note" />

> 📘 **Importante!**
>
> Ao adicionar uma métrica a um dashboard, selecione um método de atribuição cross-platform. A métrica passa a refletir a atribuição baseada no usuário, em vez da atribuição baseada no dispositivo.

<div id="note-1" />

> 📘 **Observações**
>
> Os dados estão disponíveis a partir de 1 de novembro de 2025 ou da data em que você criar sua linha de produto e ativar a atribuição cross-platform.

<div id="view-types" />

### Tipo de cohort

Os dashboards cross-platform são compatíveis com os seguintes tipos de visualização:

| Tipo de visualização | O que mostra |
| --- | --- |
| Unificada | Dados no canal de mídia de último toque que trouxe o cliente, de acordo com as regras de atribuição dupla da AppsFlyer. Inclui aquisição de usuários e reengajamento. |
| Aquisição de usuários | Dados atribuídos ao canal de mídia de aquisição de usuários, incluindo o LTV registrado durante as janelas de reengajamento. Nas visualizações cross-platform, a data de atribuição é a data da primeira aquisição do cliente em todas as plataformas. |

<div id="cross-platform-dimensions" />

### Dimensões cross-platform

Todas as métricas do My Dashboards podem ser usadas com a atribuição cross-platform. As seguintes dimensões se aplicam apenas à atribuição cross-platform:

| Dimensão | A descrição |
| --- | --- |
| platform | A plataforma em que o aplicativo é executado, como Android, iOS, Samsung, LG ou Roku. |
| Grupo de plataformas | Um grupo de plataformas. Por exemplo, o grupo de plataformas mobile inclui Android e iOS. O grupo de plataformas de CTV inclui Roku, Samsung, LG e outros. Consulte a <Anchor target="_blank" href="/marketers/pt/docs/ctv-pc-and-console-platform-attribution-concepts#plataformas-compatíveis">lista completa de dispositivos de CTV e gaming compatíveis</Anchor>. |
| Linha de produto | Um grupo de aplicativos específicos para cada plataforma que pertencem a uma única marca. Consulte <Anchor target="_blank" href="/marketers/pt/docs/product-line-group-apps-for-cross-platform-attribution">Linha de produto: agrupar aplicativos para atribuição cross-platform</Anchor>. |

<div id="widgets-in-the-cross-platform-template" />

### Widgets do modelo Entre plataformas

Por padrão, o modelo Entre plataformas inclui os seguintes widgets. Você pode adicionar, alterar ou remover widgets. Para ver as definições completas das métricas, consulte a tabela Métricas em <Anchor target="_blank" href="/marketers/pt/docs/my-dashboards">My Dashboards</Anchor>.

| Widget | O que mostra |
| --- | --- |
| Aquisições de usuários | Número de CUIDs distintos cuja primeira aquisição ocorre no intervalo de datas selecionado, deduplicados entre plataformas. |
| Ativações de plataformas | Número total de novos grupos de plataformas cuja atribuição cross-platform ocorreu no intervalo de datas selecionado, somado entre usuários. Para cada CUID, a AppsFlyer contabiliza cada grupo de plataformas no máximo uma vez. |
| ROAS Dia 30 | Retorno sobre o gasto com anúncios, medido 30 dias após a data de atribuição do usuário. |
| Receita total Dia 30 | Receita total gerada nos 30 dias após a data de atribuição. |
| ARPU Dia 30 | Receita média por usuário nos 30 dias após a data de atribuição. |
| Cost | Gasto total com anúncios atribuído à aquisição de usuários durante o intervalo de datas selecionado. |
| Aquisições de usuários por grupo de plataformas | Número total de novos usuários adquiridos no intervalo de atribuição selecionado, por grupo de plataformas. |
| Receita total Dia 30 por grupo de plataformas | Receita total do Dia 30 registrada no intervalo de atribuição selecionado, por grupo de plataformas. |
| Ativações de plataformas por grupo de plataformas | Número total de novos grupos de plataformas ativados, somado entre os usuários, por grupo de plataformas. |
| Aquisição de usuários por aplicativo e origem | Número total de novos usuários adquiridos no intervalo de atribuição selecionado, por aplicativo e origem (orgânica e não orgânica). |
| Reatribuições | Número total de conversões elegíveis de reengajamento cross-platform atribuídas ao canal de mídia que trouxe de volta um usuário existente, considerando todas as plataformas, no intervalo de datas selecionado. |

<div id="note-2" />

> 📘 **Importante!**
>
> Quando a atribuição de reengajamento cross-platform está ativada, os resultados do dashboard podem refletir tanto a fonte da aquisição original quanto o canal de mídia ao qual o reengajamento cross-platform foi atribuído. Isso depende da métrica, do widget e do contexto de atribuição selecionados.

<div id="web-attribution-in-the-cross-platform-dashboard" />

### Atribuição web no dashboard cross-platform

As sessões e os eventos na web são incluídos no dashboard cross-platform quando seu aplicativo web faz parte de uma linha de produto com a atribuição cross-platform ativada. A AppsFlyer usa o CUID para integrar a atividade na web à atividade em mobile, CTV, PC e consoles. Você vê a jornada completa do usuário, em vez de ver a visita à web de forma isolada.

Ao analisar dados da web neste dashboard, lembre-se do seguinte:

* **O CUID impulsiona métricas no nível do usuário.** Sem um CUID nos eventos in-app da web, a AppsFlyer não contabiliza essa atividade em Aquisição de usuários nem em Ativações da plataforma. As métricas de receita e eventos continuam aparecendo independentemente do CUID.
* **Eventos anteriores a um evento personalizado de aquisição de usuários são excluídos dos cohorts.** Se você definir um evento personalizado de aquisição de usuários no lugar da primeira visita padrão, os eventos da web anteriores a esse evento serão classificados como `PRE_USER_ACQUISITION`. A AppsFlyer exclui esses eventos das métricas de cohort porque os cohorts se baseiam na data de aquisição.
* **Os resultados podem diferir do relatório independente de atribuição web.** Depois que a AppsFlyer integra a atividade na web à visão completa entre plataformas, a atribuição pode mudar em comparação com o <Anchor target="_blank" href="/marketers/pt/docs/export-web-performance-measurement-report-data-from-data-locker">relatório de atribuição web</Anchor>.
* **Verifique o método de atribuição de cada métrica.** As métricas identificadas como **Classic** refletem a atribuição no nível do dispositivo ou da plataforma, não a visualização entre plataformas (baseada no CUID). Selecione **Cross-platform** para ver os dados da web integrados à jornada unificada do usuário.

<div id="cross-platform-capabilities-in-my-dashboards" />

## Recursos entre plataformas no My Dashboards

O My Dashboards oferece os seguintes recursos entre plataformas:

| Capacidade | O que isso responde | Onde encontrá-lo |
| --- | --- | --- |
| Modelo multiplataforma | Qual é a performance das campanhas em todas as plataformas da linha de produtos? | Crie um dashboard com o modelo **multiplataforma**. |
| Comparação entre plataformas | Como a performance se compara entre mobile, web, CTV, PC e console? | Agrupe os widgets por **Plataforma** e compare as plataformas lado a lado. |
| Mensuração de reengajamento | Quais campanhas trazem os clientes de volta e impulsionam conversões em outras plataformas? | Disponível quando a atribuição de reengajamento cross-platform está ativada. |
| Widget de jornadas | De onde vêm os clientes e para onde vão em seguida entre plataformas? | Consulte [Widget de jornadas](#widget-de-jornadas). |

<div id="journeys-widget" />

## Widget de jornadas

<div id="about-the-journeys-widget" />

### Sobre o widget de jornadas

O widget de jornadas mostra os caminhos que os clientes percorrem depois que você os adquire na sua linha de produtos. O caminho começa no canal de mídia que levou à aquisição. Em seguida, passa pela plataforma em que você adquiriu o cliente. Depois, acompanha até três mudanças de plataforma após a aquisição.

Por exemplo, um caminho pode ser: Google Ads, depois mobile (aquisição), depois CTV, depois PC e, por fim, console.

Use o widget para ver:

* Quais canais de mídia trazem clientes que permanecem em uma plataforma e quais trazem clientes que passam para outras plataformas.
* Para quais plataformas os clientes vão após a aquisição.
* Onde ocorrem as maiores perdas entre as etapas.
* Quanta receita passa por cada plataforma e caminho.

<div id="before-you-start" />

### Antes de começar

O widget de jornadas tem os seguintes requisitos:

| Requisito | Atenção |
| --- | --- |
| Linha de produto | O widget está disponível para contas que têm uma linha de produtos. |
| Atribuição entre plataformas | O widget está disponível em dashboards que usam atribuição cross-platform. Consulte [Configurar a mensuração cross-platform](#configure-a-mensuração-cross-platform). |
| Tipo de exibição unificada | O widget é compatível apenas com o tipo de exibição unificada. |
| CUID | Apenas clientes com um CUID são incluídos. |

<div id="add-a-journeys-widget-to-your-dashboard" />

### Adicionar um widget de jornadas ao seu dashboard

**Para adicionar o widget de jornadas:**

1. Na AppsFlyer, acesse **My Dashboards**.
2. Abra um dashboard ou crie um novo.
3. Selecione a **Linha de produtos** e defina o **Tipo de exibição** como **Unificada**.
4. Na barra de ferramentas, clique em + e selecione **Jornadas**. As configurações do widget são abertas com a aba **Jornadas** selecionada.
5. Em **Métricas**, clique em **Nova métrica** e selecione **Aquisição de usuários** ou **Receita total**.
6. Opcional: em **Filtros**, clique em + e filtre por canal de mídia.
7. Opcional: insira um nome em **Dê um nome ao widget**. Se você deixar o campo vazio, o widget receberá o nome da métrica e do agrupamento, por exemplo, "Aquisição de usuários por canal de mídia".
8. Clique em **Guardar**.

<div id="metrics-and-the-revenue-split" />

### Métricas e divisão da receita

Cada widget de jornadas mostra uma métrica. Você seleciona a métrica ao adicionar o widget.

| Métrico | O que mostra | Unidade no gráfico e nas 5 principais jornadas |
| --- | --- | --- |
| Aquisição de usuário | Como os clientes adquiridos transitam entre plataformas, por canal de mídia. | Número de usuários por caminho |
| Receita Total | Quanta receita cada caminho gera. | Soma da receita por caminho, em USD |

Em **Receita total**, a AppsFlyer contabiliza a receita registrada em diferentes plataformas nos primeiros 90 dias após a aquisição de cada cliente. Isso inclui eventos de receita de todas as plataformas, incluindo apps mobile, web, PCs e consoles. Um cliente adquirido há cinco dias tem, até agora, apenas cinco dias de receita.

Com **Aquisição de usuários**, você também pode ativar **Separar usuários com e sem receita**. Essa opção separa os clientes que geraram receita daqueles que não geraram. Cada nó de plataforma se divide em dois. Um nó exibe um losango verde (◆) quando os clientes nessa etapa pagaram nessa plataforma, e a legenda passa a incluir **Usuários com receita**. Por exemplo, um cliente adquirido na web que paga apenas no mobile tem um losango na etapa mobile, mas não na etapa web.

<div id="widget-settings" />

### Configurações do widget

O widget de jornadas tem as seguintes configurações:

| Configuração | Atenção |
| --- | --- |
| Metrics | Uma métrica por widget: **Aquisição de usuários** ou **Receita total**. |
| Método de atribuição | Exibe **Entre plataformas** abaixo da métrica. |
| Agrupar por: | Fixo no canal de mídia. Você não pode alterar essa opção. |
| Filters | Canal de mídia. |
| Linha de produto | A linha de produtos que você selecionar. |
| Tipo de visualização | Unificada. |
| Intervalo de dados | Com base na data de aquisição do cliente. Você pode selecionar até 90 dias. |
| Apps | O widget sempre inclui todos os aplicativos da linha de produtos. Você não pode selecionar aplicativos específicos. |
| Dê um nome ao seu widget | OPCIONAL. |
| As 5 principais jornadas | Depois de salvar o widget, clique em **As 5 principais jornadas** abaixo do gráfico para abrir ou fechar a lista das cinco jornadas principais. Consulte [5 principais jornadas](#as-5-principais-jornadas). |

<div id="read-the-chart" />

### Como ler o gráfico

Você lê o gráfico da esquerda para a direita. Cada coluna representa uma etapa da jornada.

| Nome da | O que mostra |
| --- | --- |
| **Media Source** | O canal de mídia que levou à aquisição. Clientes sem canal de mídia aparecem como **orgânico**. |
| **Grupo de plataformas de aquisição de usuários** | O grupo de plataformas em que você adquiriu o cliente. |
| **1ª transição entre plataformas**, **2ª transição entre plataformas**, **3ª transição entre plataformas** | Os grupos de plataformas que o cliente usou após a aquisição, em ordem. |

Os nós representam os canais de mídia e os grupos de plataformas. As conexões entre os nós mostram quantos clientes (ou quanta receita) passaram de um nó para o seguinte. Quanto mais larga a conexão, maior o volume.

**Canais de mídia.** O gráfico mostra orgânico e os cinco principais canais de mídia. A AppsFlyer agrupa todos os demais canais de mídia em **Outros**.

**Plataformas.** O gráfico agrupa as plataformas nas seguintes categorias. Cada categoria tem sua própria cor na legenda.

| Grupo de plataformas | A descrição |
| --- | --- |
| Mobile | Aplicativos mobile. |
| CTV | Aplicativos para TV conectada. |
| Console | Aplicativos para consoles. |
| PC | Aplicativos para PC. |
| Web | Web. |
| Other | Qualquer plataforma que não se encaixe nos grupos acima. |

**Transições entre plataformas.** Uma transição entre plataformas ocorre quando o cliente passa para outra plataforma. A atividade consecutiva na mesma plataforma não conta como transição.

Para interpretar um caminho, siga os rótulos da esquerda para a direita. Por exemplo, Google Ads → Web → CTV significa que o Google Ads levou esses clientes ao seu site. A próxima plataforma registrada foi a CTV.

<div id="hover-to-see-details" />

### Passe o cursor para ver os detalhes

Você pode passar o cursor sobre uma conexão para destacá-la e ver os detalhes. A AppsFlyer destaca a conexão e os dois nós que ela liga e esmaece o restante do gráfico.

A caixa de detalhes mostra as duas etapas que a conexão une, como canal de mídia → grupo de plataformas de aquisição de usuários. Em seguida, ela lista os dois nós. Cada nó mostra seu valor e a porcentagem que ele representa do total da coluna. Por exemplo, ao passar o cursor sobre a conexão entre orgânico e CTV, você vê um quadro com os valores e as porcentagens de orgânico e CTV.

<div id="top-5-journeys" />

### As 5 principais jornadas

O painel **As 5 principais jornadas** lista as cinco jornadas com maior volume no gráfico. Use o painel para ver um resumo dos caminhos com maior volume, sem precisar acompanhá-los pelo diagrama.

Para abrir ou fechar o painel, clique em **As 5 principais jornadas** abaixo do gráfico.

Cada linha representa uma jornada, em ordem decrescente de volume:

| Nome da | O que mostra |
| --- | --- |
| Path | A jornada: o canal de mídia, seguido de cada grupo de plataformas usado pelo cliente, na ordem em que foram usados. |
| Usuários | Em **Aquisição de usuários**: o número de usuários que percorreram a jornada. |
| Revenue | Em **Receita total**: a receita da jornada, em dólares americanos. |
| Compartilhar | A porcentagem de usuários ou da receita que a jornada representa entre todas as jornadas do gráfico. |

Por exemplo, a primeira linha mostra **network\_b\_int → CTV**, **US$ 130** e **15,6%**. Os clientes adquiridos na CTV por meio de network\_b\_int geraram US$ 130 nessa jornada. Isso corresponde a 15,6% da receita de todas as jornadas do gráfico.

<div id="note-3" />

> 📘 **Observações**
>
> A AppsFlyer calcula a participação com base em todas as jornadas do gráfico, não apenas nas cinco jornadas do painel. As cinco porcentagens não somam 100%.

<div id="use-cases" />

### casos de uso

Use o widget Jornadas para responder a perguntas como estas:

**Quais jornadas são mais importantes?** Abra **As 5 principais jornadas** para ver os caminhos com maior volume e a parcela de usuários ou da receita correspondente a cada um. Compare o painel em **Aquisição de usuários** e **Receita total**. Assim, você vê se os caminhos com mais usuários também são os que geram mais receita.

**Quais canais de mídia trazem clientes que usam mais de uma plataforma?** Selecione **Aquisição de usuários** e compare quanto do fluxo de cada canal de mídia continua além da plataforma de aquisição.

**Para onde vão os clientes após a instalação?** Acompanhe os fluxos que saem da plataforma de aquisição. Um fluxo mais espesso para CTV ou web mostra para onde os clientes expandem. Uma linha mais fina significa que menos clientes fizeram essa transição.

**Quais caminhos geram receita?** Em **Aquisição de usuários**, ative **Separar usuários com e sem receita** para ver quais caminhos geram receita. Em seguida, selecione **Receita total** para ver quanto vale cada caminho. Um losango verde (◆) marca uma etapa em que os clientes pagaram nessa plataforma.

**Quais fontes trazem clientes que usam apenas uma plataforma?** Procure canais de mídia cujo fluxo termina na plataforma de aquisição.

**Como as fontes pagas se comparam às orgânicas?** Compare o fluxo **orgânico** com os canais de mídia pagos. Você vê se as campanhas pagas geram comportamentos diferentes entre plataformas.

<div id="how-journeys-are-built" />

### Como as jornadas são construídas

A AppsFlyer constrói as jornadas de acordo com as seguintes regras:

* Uma jornada começa com a conversão de aquisição de usuários mais recente do cliente na linha de produto.
* Apenas eventos com atribuição primária são incluídos. Isso impede que as conversões de retargeting interrompam uma jornada antes da hora.
* Apenas eventos posteriores à aquisição são incluídos.
* Uma jornada é reiniciada quando o cliente fica inativo por mais tempo do que a janela de restauração por inatividade definida nas configurações da linha de produto e ocorre uma nova conversão de aquisição de usuários. O caminho anterior não é transferido para a nova jornada.
* Usuários de teste e de QA são excluídos.
* O canal de mídia e a plataforma de aquisição são definidos com base na data da aquisição. Todas as etapas posteriores são definidas com base na data de cada evento.

<div id="traits-and-limitations" />

## Especificações e limitações

<table><thead><tr><th>Caraterística</th><th>A descrição</th></tr></thead><tbody><tr><td colspan="2"><strong>Dados multiplataforma</strong></td></tr><tr><td>Linha de produto</td><td>Os dados entre plataformas exigem uma linha de produto e a adesão à atribuição cross-platform.</td></tr><tr><td>Disponibilidade de dados</td><td>Os dados estão disponíveis a partir de 1 de novembro de 2025 ou da data em que você cria sua linha de produto e ativa a atribuição cross-platform.</td></tr><tr><td>Relevância dos dados</td><td>Os dados são atualizados diariamente. Os novos dados podem levar até oito horas após a meia-noite UTC para ficarem disponíveis.</td></tr><tr><td>Agregação de cohort</td><td>A agregação de cohort possui um limite diário.</td></tr><tr><td>Retargeting e reengajamento</td><td>A partir de 1º de maio de 2026, os cohort entre plataformas também podem se basear na data de reengajamento do cliente. Essa é a data de uma nova conversão atribuída ao cliente após a aquisição inicial. Isso complementa o cohort existente, baseado na data de aquisição, quando a AppsFlyer registra pela primeira vez o CUID do cliente na linha de produto.</td></tr><tr><td>Grupo de plataformas</td><td>O agrupamento e a filtragem por <strong>Grupo de plataformas</strong> não são compatíveis com as métricas de <strong>Custo</strong>, <strong>Cliques</strong> e <strong>Impressões</strong>.</td></tr><tr><td>Métricas de assistência</td><td>As métricas de assistência não estão disponíveis no dashboard cross-platform.</td></tr><tr><td>Métricas de atividade</td><td>Compatível apenas no tipo de visualização Unificado.</td></tr><tr><td>CUID</td><td>Aquisições de usuários e ativações de plataformas contam apenas CUIDs. Outras métricas cross-platform que contam usuários únicos podem usar o ID da AppsFlyer quando o CUID não estiver disponível.</td></tr><tr><td colspan="2"><strong>Widget de jornadas</strong></td></tr><tr><td>Tipo de visualização</td><td>Apenas Unificado.</td></tr><tr><td>Metrics</td><td>Uma métrica por widget: <strong>Aquisição de usuários</strong> ou <strong>Receita total</strong>.</td></tr><tr><td>Divisão da receita</td><td>A opção <strong>Separar usuários com e sem receita</strong> está disponível apenas com <strong>Aquisição de usuários</strong>.</td></tr><tr><td>Agrupar por:</td><td>Apenas canal de mídia.</td></tr><tr><td>Filters</td><td>Apenas canal de mídia.</td></tr><tr><td>Apps</td><td>Todos os aplicativos da linha de produto. Você não pode filtrar por aplicativo.</td></tr><tr><td>Intervalo de dados</td><td>Com base na data de aquisição do cliente. Você pode selecionar até 90 dias.</td></tr><tr><td>Canais de mídia</td><td>O gráfico mostra o tráfego orgânico e os cinco principais canais de mídia. A AppsFlyer agrupa todos os demais em Outros.</td></tr><tr><td>Transições entre plataformas</td><td>O gráfico mostra até três transições entre plataformas após a aquisição.</td></tr><tr><td>Revenue</td><td>A receita total mostra a receita registrada em todas as plataformas nos primeiros 90 dias após a aquisição de cada cliente.</td></tr><tr><td>Relevância dos dados</td><td>Atualizados diariamente.</td></tr><tr><td>Clientes sem CUID</td><td>Não incluído no widget Jornadas.</td></tr></tbody></table>

<div id="faq" />

## Perguntas frequentes

<div id="h_01M9D4Z9ZZD7RPC6BNRJF0X6EN" />

<Accordion title="Por que o widget de jornada está desativado?">

O widget Jornadas é compatível apenas com o tipo de visualização Unificada. Defina **Tipo de visualização** como **Unificada**.

</Accordion>

<div id="h_01M9D4Z9ZZN3ZB2FDDVJBFK8HE" />

<Accordion title="Por que não vejo jornadas no menu +?">

O widget requer uma linha de produtos e atribuição entre plataformas. Consulte [Configure a mensuração entre plataformas](#configure-a-mensuração-cross-platform).

</Accordion>

<div id="h_01M9D4Z9ZZ6VYXJGGY5BK4X3VS" />

<Accordion title="Por que os números de jornadas não correspondem aos dos outros widgets?">

O widget Jornadas contabiliza os clientes com CUID a partir da aquisição mais recente e exclui os usuários de teste. Outros widgets podem usar cohorts ou critérios de data diferentes. O widget Jornadas também contabiliza usuários, não instalações nem plataformas. Por isso, um cliente que usa duas plataformas é contabilizado uma única vez. Consulte [Por que os números diferem dos dashboards de cada plataforma](#por-que-os-números-diferem-dos-dashboards-em-nível-de-plataforma).

</Accordion>

<div id="h_01M9D4Z9ZZHEKF3SAC1BE4EVSS" />

<Accordion title="Por que um cliente aparece como orgânico?">

O cliente não tem um canal de mídia atribuído no momento da aquisição.

</Accordion>

<div id="h_01M9D4ZA00T6YXBK107JP2TJZ7" />

<Accordion title="Por que a atividade anterior de um cliente não aparece quando ele retorna?">

Se um cliente ficar inativo por mais tempo do que a janela de restauração de inatividade e for adquirido novamente, a AppsFlyer inicia uma nova jornada. O percurso anterior não é mantido.

</Accordion>

<div id="h_01M9D4ZA00D2DB530EVX02P3GY" />

<Accordion title="Posso filtrar o widget de jornada por aplicativo?">

Sem. O widget sempre inclui todos os aplicativos da linha de produtos.

</Accordion>

<div id="h_01M9D4ZA00ASVGKFRX2S5X2HCG" />

<Accordion title="Por que as porcentagens das 5 principais jornadas não somam 100%?">

A AppsFlyer calcula cada porcentagem com base em todas as jornadas do gráfico, não apenas nas cinco jornadas do painel.

</Accordion>

<div data-zendesk-anchors="about-cross-platform-in-my-dashboards=sobre-o-cross-platform-no-my-dashboards how-cross-platform-measurement-works=como-funciona-a-mensura%C3%A7%C3%A3o-cross-platform complete-user-ltv-across-platforms=ltv-completo-do-usu%C3%A1rio-em-todas-as-plataformas why-numbers-differ-from-platform-level-dashboards=por-que-os-n%C3%BAmeros-diferem-dos-dashboards-em-n%C3%ADvel-de-plataforma set-up-cross-platform-measurement=configure-a-mensura%C3%A7%C3%A3o-cross-platform view-cross-platform-data-in-my-dashboards=visualize-dados-cross-platform-no-my-dashboards h_01M9D4Z9ZZR8P9SX3KPMZSRJ9N=importante h_01M9D4Z9ZZNMYACM4SBF578NPG=observa%C3%A7%C3%B5es view-types=tipo-de-cohort cross-platform-dimensions=dimens%C3%B5es-cross-platform widgets-in-the-cross-platform-template=widgets-do-modelo-entre-plataformas h_01M9D4Z9ZZMA7WY1MQ4QFG1T6Y=importante-1 web-attribution-in-the-cross-platform-dashboard=atribui%C3%A7%C3%A3o-web-no-dashboard-cross-platform cross-platform-capabilities-in-my-dashboards=recursos-entre-plataformas-no-my-dashboards journeys-widget=widget-de-jornadas about-the-journeys-widget=sobre-o-widget-de-jornadas before-you-start=antes-de-come%C3%A7ar add-a-journeys-widget-to-your-dashboard=adicionar-um-widget-de-jornadas-ao-seu-dashboard metrics-and-the-revenue-split=m%C3%A9tricas-e-divis%C3%A3o-da-receita widget-settings=configura%C3%A7%C3%B5es-do-widget read-the-chart=como-ler-o-gr%C3%A1fico hover-to-see-details=passe-o-cursor-para-ver-os-detalhes top-5-journeys=as-5-principais-jornadas h_01M9D4Z9ZZJCW8QWSJ59K86YN9=observa%C3%A7%C3%B5es-1 use-cases=casos-de-uso how-journeys-are-built=como-as-jornadas-s%C3%A3o-constru%C3%ADdas traits-and-limitations=especifica%C3%A7%C3%B5es-e-limita%C3%A7%C3%B5es faq=perguntas-frequentes" />
