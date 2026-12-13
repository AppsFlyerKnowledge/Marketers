---
title: '[Beta] Otimização de criativos com o MCP da AppsFlyer'
deprecated: false
hidden: false
metadata:
  keywords:
    - Beta feature
    - Marketers
    - Creative Optimization
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Creative Optimization
    - pm-amit-strul
  created_at: '2026-11-18T13:26:52Z'
  edited_at: '2026-12-04T01:28:28Z'
  id: 53150478996497
  locale: pt
  section: Creative Optimization
  section_id: 4419063475217
  url: https://support.appsflyer.com/hc/pt/articles/53150478996497
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** Use o MCP da AppsFlyer para acessar e analisar dados de otimização de criativos diretamente na sua ferramenta de IA conectada. Compare a performance dos seus criativos, identifique tendências, acesse seus assets e use ferramentas de IA compatíveis para criar relatórios e automatizar análises recorrentes.

<Embed title="[Beta] Otimização de criativos com o MCP da AppsFlyer" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

> 📘 **Note**
>
> **História de sucesso:** <Anchor target="_blank" href="https://www.appsflyer.com/customers/exmox/">A exmox economiza 40 horas por semana com Creative MCP</Anchor>


<div id="overview" />

## Visão geral

O MCP da AppsFlyer permite que você analise dados de otimização de criativos em diferentes canais de mídia, campanhas e aplicativos sem precisar abrir dashboards ou exportar relatórios manualmente. Você pode consultar métricas de performance, comparar atributos de criativos, analisar eventos in-app e identificar quais assets têm a melhor performance ou apresentam uma possível fadiga.

A otimização de criativos está disponível na sua conexão existente com o MCP da AppsFlyer. Você não precisa configurar outra conexão.

<div id="key-features" />

## Principais características

Com a otimização de criativos no MCP da AppsFlyer, você pode:

* **Analisar a performance dos seus criativos:** Consulte métricas como gastos, instalações, custo por instalação (CPI), retorno do gasto com anúncios (ROAS), retenção e receita.
* **Analisar eventos in-app:** Compare a performance dos criativos com base em eventos como compras, cadastros e conclusão de níveis.
* **Comparar atributos dos criativos:** Separe os resultados por nome, tipo, tamanho, duração, orientação, idade do criativo e end card.
* **Acessar assets criativos:** Acesse links de assets junto com os dados de performance.
* **Identificar tendências de performance:** Compare os resultados ao longo do tempo para identificar quais criativos têm a melhor performance ou apresentam uma possível fadiga criativa.
* **Criar relatórios:** Use ferramentas de IA compatíveis para criar relatórios com métricas de performance, prévias dos criativos e gráficos.
* **Automatizar análises:** Use os recursos de agendamento e automação de plataformas de IA compatíveis para criar relatórios ou alertas recorrentes.

<div id="prerequisites" />

## Pré-requisitos

Certifique-se de que:

* Sua conta tem uma assinatura ativa do produto otimização de criativos.
* Os canais de mídia relevantes estão conectados à solução.
* Sua ferramenta de IA está conectada ao MCP da AppsFlyer. Para saber mais, consulte <Anchor target="_blank" href="/marketers/pt/docs/beta-appsflyer-mcp">MCP da AppsFlyer</Anchor>.
* Seu usuário da AppsFlyer tem permissão para acessar os apps que você deseja analisar.

<div id="analyze-creative-performance" />

## Analise a performance dos criativos

Você pode usar o MCP da AppsFlyer para acessar e analisar dados de otimização de criativos diretamente da sua ferramenta de IA conectada. Depois que sua IA estiver conectada ao MCP da AppsFlyer, digite um prompt que descreva os dados que você deseja acessar. A ferramenta de IA usa `get_creative_performance` para recuperar os dados relevantes de otimização de criativos.

<div id="examples-of-use-cases-and-prompts" />

## Exemplos de casos de uso e prompts

| Caso de uso | Descrição | Exemplo de prompt | Resposta esperada da IA |
| --- | --- | --- | --- |
| Identificar os criativos que têm a melhor performance | Classificar criativos por métricas de performance para identificar aqueles que geram os melhores resultados. | "Quais foram os meus criativos com melhor performance em ROAS D30 no mês passado para Mypets.android.com?" | Uma lista de criativos classificados por ROAS D30, incluindo gastos e instalações. |
| Identificar os criativos que têm a melhor performance | Classificar criativos por métricas de performance para identificar aqueles que geram os melhores resultados. | "Mostre os cinco principais criativos por receita D7, incluindo links para acessar esses assets." | Uma lista com os cinco criativos com maior receita D7, com links para acessá-los. |
| Comparar formatos e atributos dos criativos | Comparar a performance entre tipos e atributos dos criativos para identificar diferenças nos resultados. | "Qual tipo de criativo teve o menor CPI nos EUA no último trimestre?" | Uma comparação do CPI por tipo de criativo. |
| Comparar formatos e atributos dos criativos | Comparar a performance entre tipos e atributos dos criativos para identificar diferenças nos resultados. | "Quais end cards de vídeo geraram a maior retenção, considerando a idade dos criativos?" | Uma comparação da retenção por end card e por idade do criativo. |
| Identificar fadiga | Analisar as mudanças na performance ao longo do tempo para identificar criativos com sinais de queda na eficácia. | "Mostre os criativos da Meta que estão em execução há mais de duas semanas e apresentam ROAS em queda." | Uma lista dos criativos correspondentes e das tendências de ROAS de cada um. |
| Analisar eventos in-app | Comparar a performance dos criativos usando eventos in-app relevantes para sua empresa. | "Quais criativos geraram mais primeiros depósitos no mês passado e qual foi o custo por primeiro depósito?" | Um detalhamento dos primeiros depósitos e do custo por evento para cada criativo. |
| Avaliar criativos recém-lançados | Comparar os criativos lançados recentemente com a performance histórica. | "Quais criativos foram vistos pela primeira vez nos últimos 14 dias e tiveram um gasto de pelo menos US$ 200? Compare o CPI e o ROAS deles com a média da minha conta." | Uma comparação da performance dos criativos correspondentes com relação ao benchmark solicitado. |
| Comparar criativos semelhantes | Comparar os criativos do mesmo grupo de similaridade para avaliar suas variações. | "Mostre os criativos do mesmo grupo de similaridade e compare o ROAS de cada um." | Uma comparação do ROAS dos criativos do mesmo grupo de similaridade. |

> 📘 **Note**
>
> Especifique o nome exato do evento in-app configurado na AppsFlyer, como `af_purchase`. Cada consulta é compatível com até cinco eventos in-app.

<div id="create-reports" />

## Criar relatórios

Você pode usar ferramentas de IA compatíveis para criar relatórios com os dados de Otimização de criativos obtidos pelo MCP da AppsFlyer.

<div id="creative-performance-report-html" />

### Relatório de performance dos criativos (HTML)

**Para criar um relatório HTML de performance dos criativos com métricas de performance, links para assets criativos, gráficos e comparações, use o seguinte prompt:**

**Exemplo de prompt:** Crie um relatório HTML de performance dos criativos referente aos últimos 30 dias. Inclua os 10 criativos com maior ROAS e os 10 com menor ROAS D7, identifique quedas de performance com base nas tendências de CPI e IPM e inclua prévias dos criativos e oportunidades de otimização recomendadas.

**O que o relatório pode incluir**

| Seção | Descrição |
| --- | --- |
| Visão geral da performance | Gasto, instalações, CPI, Click-Through Rate (CTR), instalações por mil (IPM) e ROAS D7 |
| Criativos com melhor e pior performance | Classificação dos criativos de acordo com métricas de performance selecionadas |
| Prévias de criativos | Links para os assets criativos |
| Comparação de performance | Gráficos que comparam métricas de performance |
| Comparação entre canais de mídia | Performance do mesmo criativo em diferentes canais de mídia |
| Tendências de performance | Variações no CPI, no ROAS e em outras métricas ao longo do tempo |

Para modificar um relatório, digite um prompt complementar. Exemplo:

* "Adicione uma seção separada para criativos jogáveis."
* "Compare os resultados deste mês com os do mês passado."

> 📘 **Note**
>
> O layout do relatório, as visualizações, as opções de exportação e os recursos de compartilhamento dependem da ferramenta de IA conectada. O MCP da AppsFlyer fornece os dados usados para criar o relatório.

<div id="weekly-creative-performance-report" />

### Relatório semanal de performance dos criativos

**Para programar um relatório recorrente que compare a performance dos criativos entre períodos, use o seguinte prompt:**

**Exemplo de prompt:** Toda segunda-feira, analise a performance dos criativos de `<app_name>` nos sete dias anteriores. Inclua criativos com gasto de pelo menos US$ 200. Mostre os cinco criativos com maior e os cinco com menor ROAS D7, incluindo gasto, CPI, CTR, IPM e links para criativos. Destaque os criativos cujo CPI aumentou e cujo IPM caiu em comparação com o período anterior.

<div id="creative-fatigue-alert" />

### Alerta de fadiga de criativos

Identifique criativos que apresentam sinais de queda na performance.

**Exemplo de prompt:** Verifique os 10 criativos com maior gasto para `<app_name>`. Identifique criativos com aumento de pelo menos 15% no CPI e queda no IPM em comparação com a performance anterior. Inclua o nome do criativo, o formato, a idade, a tendência de performance e o link do arquivo.

> 📘 **Note**
>
> Sua ferramenta de IA conectada e as integrações dela gerenciam o agendamento, o monitoramento baseado em condições, as notificações e o envio por plataformas como e-mail ou Slack. O MCP da AppsFlyer não gerencia esses recursos. A disponibilidade e a configuração dependem da plataforma.

<div id="tips-for-better-results" />

## Dicas para obter resultados melhores

Para obter resultados mais relevantes:

* **Especifique um aplicativo e um intervalo de datas:** Inclua o App ID e o período que quer analisar.
* **Aplique filtros:** Restrinja os resultados por fonte de mídia, campanha, país ou outras dimensões compatíveis.
* **Defina limites mínimos:** Especifique valores mínimos de gasto ou de instalações para focar em criativos com dados de performance suficientes.
* **Solicite links dos assets criativos:** Inclua os links dos assets quando quiser visualizar os criativos junto com as métricas de performance.
* **Use os nomes exatos dos eventos:** Ao analisar eventos in-app, especifique o nome do evento configurado na AppsFlyer.

<div id="traits-and-limitations" />

## Especificações e limitações

| Caraterística | Descrição |
| --- | --- |
| Limite de linhas | Cada solicitação retorna até 300 linhas. O MCP da AppsFlyer não é compatível com paginação. Para obter resultados mais específicos, reduza o intervalo de datas ou aplique filtros. |
| Eventos in-app | Cada consulta é compatível com até cinco eventos in-app. Você deve inserir os nomes exatos dos eventos. |
| Permissões | Você só pode acessar os aplicativos e dados inclusos nas suas permissões atuais na AppsFlyer. |
| Criação de relatórios | Os formatos e as visualizações dos relatórios dependem da ferramenta de IA conectada. |
| Automação | O agendamento, os alertas e a entrega dependem da plataforma de IA conectada e suas integrações. |
| Acesso ao MCP | Um administrador da conta pode desativar o MCP em **Conta & Perfil** > **Recursos de IA**. |

<div id="troubleshooting" />

## Resolução de problemas

<Accordion title="Por que vejo a mensagem 'É necessária uma assinatura para a otimização de criativos'?">

Sua conta não tem acesso à otimização de criativos. Entre em contato com seu CSM ou gerente de conta da AppsFlyer para obter mais informações.

</Accordion>

<Accordion title="Por que a ferramenta de IA não retorna dados de performance dos criativos?">

Verifique se:

* O canal de mídia relevante está conectado à otimização de criativos.
* Seu usuário na AppsFlyer tem acesso ao aplicativo.
* Há dados de performance disponíveis para o intervalo de datas selecionado.

</Accordion>

<Accordion title="Por que a ferramenta de IA retorna menos resultados do que eu esperava?">

Cada solicitação retorna até 300 linhas. Reduza o intervalo de datas ou aplique filtros adicionais.

</Accordion>

<Accordion title="Por que minha ferramenta de IA não consegue se conectar ao MCP da AppsFlyer?">

Consulte <Anchor target="_blank" href="/marketers/pt/docs/beta-appsflyer-mcp">Solução de problemas do MCP da AppsFlyer</Anchor>.

</Accordion>

<div id="related-articles" />

## Artigos relacionados

* <Anchor target="_blank" href="/marketers/pt/docs/beta-appsflyer-mcp">MCP da AppsFlyer</Anchor>
* <Anchor target="_blank" href="/marketers/pt/docs/creative-optimization-guide">Guia para a otimização de criativos</Anchor>
* Guia de onboarding da otimização de criativos
* Dashboard Overview: otimização de criativos
* Otimização de criativos: integrações de parceiros

<div data-zendesk-anchors="h_01M7QDDCGVS7E9TK7VS4ERJSQN=vis%C3%A3o-geral h_01M8XSQ93FERS67VJ56259SAN8=vis%C3%A3o-geral h_01M7QDDCGV2P8M2S73RYE70MX0=principais-caracter%C3%ADsticas h_01M7QDDCGV1Y4VW3NRX6W34AXS=pr%C3%A9-requisitos h_01M7QDDCGVWZ233HK6P8Z38FNV=analise-a-performance-dos-criativos h_01M7QDDCGVZAK0H4AJ945YZS47=exemplos-de-casos-de-uso-e-prompts h_01M7QDDCGVVP10Q8JCE90P1ZCS=criar-relat%C3%B3rios h_01M7QDDCGVRBRDWDTS991XS5BF=relat%C3%B3rio-de-performance-dos-criativos-html h_01M7QDDCGVEPK2WQZDXSWYBM5M=relat%C3%B3rio-semanal-de-performance-dos-criativos h_01M7QDDCGVQYG9VTZVZNK0RHRR=alerta-de-fadiga-de-criativos h_01M7QDDCGVPXKX4CDD63R752QF=dicas-para-obter-resultados-melhores h_01M7QDDCGVGZ4XY7CQP24H6GG5=especifica%C3%A7%C3%B5es-e-limita%C3%A7%C3%B5es h_01M7QDDCGVT0ZYB0EXAZ4RPYX9=resolu%C3%A7%C3%A3o-de-problemas h_01M7QDDCGV7FHX90GHRG2JE8WN=artigos-relacionados" />
