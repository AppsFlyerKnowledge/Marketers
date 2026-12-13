---
title: Sobre dimensões excedidas e limites de cardinalidade
metadata:
  keywords:
    - performance reports
    - Advertisers
    - exceeded
    - reports
    - faq
    - Agencies
    - Exceeded_Events_Limit
    - Exceeded Events Limit
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
    - Agencies
  created_at: '2017-10-08T15:20:55Z'
  edited_at: '2026-11-18T01:00:25Z'
  id: 115005099063
  locale: pt
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/pt/articles/115005099063
---
> **Visão geral:** entenda porque algumas dimensões de dados agregados são exibidas como *excedidas* e saiba como evitar atingir os limites de cardinalidade.

<div id="what-are-exceeded-dimensions" />

## O que são dimensões excedidas?

A AppsFlyer coleta seus dados de instalação e eventos e os agrega. Os dados são agregados usando valores exclusivos que preenchem uma determinada dimensão. O número de valores exclusivos em uma dimensão é chamado de cardinalidade. A maioria das ferramentas de analytics e relatórios agregados possuem limites de cardinalidade por dimensão. Quando o número de valores exclusivos em uma dimensão excede o limite de cardinalidade, os dados restantes são agrupados em um grupo *Exceeded*. Além disso, quando a mesma coisa acontece na fonte de mídia, os dados restantes dessa fonte **e todas as dimensões que se baseiam nas fontes de mídia restantes** são agrupados em *Exceeded*.

Os exemplos a seguir ilustram a cardinalidade e como ela afeta seus relatórios.

<div id="example" />

> 📄 **Exemplo**
>
> **Exemplo A: limite de cardinalidade do Campaign ID**
>
> O limite de cardinalidade do Campaign ID é 3000. Se o número de campaign IDs informados em um determinado dia exceder 3000, todos os campaign IDs restantes serão agrupados em Exceeded\_CampaignID\_Limit.
>
> **Exemplo B: limite de cardinalidade de eventos**
>
> * Vamos supor que o limite de cardinalidade de eventos é 3.
> * Em um determinado dia, 7 eventos únicos são relatados: A, B, C, D, E, F e G. Nesse caso, a cardinalidade de eventos é 7.
> * Nos relatórios agregados, os eventos A, B, C são listados separadamente. Os eventos D, E, F e G são agrupados em Exceeded\_Events\_Limit.

As dimensões excedidas e os limites de cardinalidade afetam os dados agregados da seguinte maneira:

* Dashboard Overview
* Relatórios de dados agregados e da Pull API
* Relatórios da Master API
* Dados de cliques e impressões nos dashboards personalizados e de Atividades
* Dashboard do Protect360

Os dados brutos não são afetados pelos limites de cardinalidade.

Se uma grande parte dos seus dados estiver agrupada em *Exceeded*, esses dados não passam por uma análise mais detalhada. Como consequência, você pode observar resultados imprecisos em relatórios de analytics. Se necessário, use dados brutos para criar agrupamentos sem limites de cardinalidade.

A tabela a seguir lista os limites de cardinalidade por dia e por aplicativo.

<table><tbody><tr><th>Dimensão</th><th>Nome do grupo Exceeded</th><th>Tipo de limite por...</th><th>Limite de cardinalidade por dia </th><th>Cardinalidade para Protect360 por dia</th></tr><tr><td>Ad</td><td>Exceeded_Ad_Limit</td><td>Canal de mídia</td><td>1.000</td><td>-</td></tr><tr><td>Ad ID</td><td>Exceeded_AdID_Limit</td><td>Canal de mídia</td><td>1.000</td><td>-</td></tr><tr><td>Ad set</td><td>Exceeded_AdSet_Limit</td><td>Canal de mídia</td><td>1.000</td><td>-</td></tr><tr><td>Adset ID</td><td>Exceeded_AdSetID_Limit</td><td>Canal de mídia</td><td>1.000</td><td>-</td></tr><tr><td>Campaign</td><td>Exceeded_Campaign_Limit</td><td>Canal de mídia</td><td>3.000</td><td><ul><li>Instalações/eventos in-app: 3000</li><li>Impressões/cliques: 100 </li></ul></td></tr><tr><td>Campaign ID</td><td>Exceeded_CampaignID_Limit</td><td>Canal de mídia</td><td>3.000</td><td><ul><li>Instalações/eventos in-app: 3000</li><li>Impressões/cliques: 100 </li></ul></td></tr><tr><td>Channel</td><td>Exceeded_Channels_Limit</td><td>Canal de mídia</td><td>20</td><td>20</td></tr><tr><td>Site ID</td><td>Exceeded_SiteID_Limit</td><td>Canal de mídia</td><td>1000\*\*</td><td><ul><li>Instalações/eventos in-app/impressões/cliques: 1000\*\*</li></ul></td></tr><tr><td>Events</td><td>Exceeded_Events_Limit</td><td>Aplicativo </td><td>300</td><td>Instalações/eventos in-app: 300</td></tr><tr><td>Keywords</td><td>Exceeded_Keywords_Limit</td><td>Canal de mídia</td><td>1.000</td><td>-</td></tr><tr><td>Media source names\*</td><td>Exceeded_MediaSource_Limit</td><td>Aplicativo</td><td>1.000</td><td><ul><li>Instalações/eventos in-app: 1000</li><li>Impressões/cliques: 100 </li></ul></td></tr><tr><td colspan="5"><p>\* <span>Se o número de valores exclusivos na dimensão media source ultrapassar o limite de cardinalidade, os dados </span> <strong>e todas as dimensões que se baseiam nos canais de mídia restantes</strong><span> são agrupados em </span><em>Exceeded</em><span>.</span></p><p><span>\*\* Consulte <a href="./measure-exceeded-dimensions-and-cardinality-limits#exceeded_siteid_limit">Exceeded_SiteID_Limit</a> para mais informações.</span></p></td></tr></tbody></table>

<div id="cardinality-limits-per-dimension" />

## Limites de cardinalidade por dimensão

<div id="exceeded_adset_limit-and-exceeded_ad_limit" />

<Accordion title="Exceeded_AdSet_Limit e Exceeded_Ad_Limit">

* Até 1.000 nomes de adset e 1.000 nomes de anúncios por canal de mídia.
  * Exemplo: em um determinado dia, as informações do 1001º ad set em diante são agrupadas em **Exceeded\_AdSet\_Limit** . O mesmo se aplica à fonte **Exceeded\_Ad\_Limit** .

<div id="tip" />

> 👍 **Dica**
>
> Defina um pequeno número de nomes genéricos de ad set (de preferência até 50) e atribua todos os nomes anteriores como anúncios únicos. Você também pode usar os parâmetros **af\_sub** nos links de atribuição da AppsFlyer. Isso permite que você:
> 1. Oculte a visualização de **Exceeded\_AdSet\_Limit** ou **Exceeded\_Ad\_Limit.**
> 2. Faça otimizações eficazes de acordo com ad sets e tráfego de anúncios específicos.
> 3. Faça uma análise aprofundada nos dados brutos, com base no ad set e nos nomes dos anúncios.

</Accordion>

<div id="exceeded_adsetid_limit-and-exceeded_adid_limit" />

<Accordion title="Exceeded_AdSetID_Limit e Exceeded_AdID_Limit">

* Até 1.000 ad set IDs e 1.000 ad IDs por canal de mídia.
  * Exemplo: em um determinado dia, as informações do 1001º ad set ID em diante são agrupadas em **Exceeded\_AdSetID\_Limit**. O mesmo se aplica à fonte **Exceeded\_AdID\_Limit** .

</Accordion>

<div id="exceeded_campaign_limit" />

<Accordion title="Exceeded_Campaign_Limit">

**![](https://files.readme.io/6b96713b7a7ef6dc781fdd6d8b61507788bf79b452cfe2a3aa6fd80d7be71e0b-115016680246.png)**

* Até 3.000 nomes de campanha por dia.
  * Exemplo: em um determinado dia, as informações da 3001ª campanha em diante são agrupadas em **Exceeded\_Campaign\_Limit**.

<div id="tip-1" />

> 👍 **Dica**
>
> Defina um pequeno número de nomes genéricos de campanha (de preferência até 300) e atribua todos os nomes anteriores como conjuntos de anúncios. Nos links de atribuição da AppsFlyer, o parâmetro é **af\_adset**. Isso permite que você:
> 1. Oculte a visualização de **Exceeded\_Campaign\_Limit**.
> 2. Faça otimizações eficazes de acordo com o tráfego de adset relevante.
> 3. Faça uma análise aprofundada nos dados brutos, com base nas campanhas e nos nomes de ad set.

</Accordion>

<div id="exceeded_campaignid_limit" />

<Accordion title="Exceeded_CampaignID_Limit">

* Até 3.000 campaign IDs exclusivos por dia.
  * Exemplo: em um determinado dia, as informações do 3001ª campaign ID em diante são agrupadas em **Exceeded\_CampaignID\_Limit**.

</Accordion>

<div id="exceeded_channels_limit" />

<Accordion title="Exceeded_Channels_Limit">

* Até 20 nomes de canais exclusivos por dia, por canal de mídia. Para o Protect360, o limite é 1.000.
  * Exemplo: em um determinado dia, as informações do 21ª canal em diante são agrupadas em **Exceeded\_Channel\_Limit**.

</Accordion>

<div id="exceeded_events_limit" />

<Accordion title="Exceeded_Events_Limit">

* Até 300 nomes de eventos exclusivos por dia.
  * Exemplo: em um determinado dia, as informações do 301ª evento em diante são agrupadas em **Exceeded\_Events\_Limit**.

<div id="tip-2" />

> 👍 **Dica**
>
> Para ocultar **Exceeded\_Events\_Limit**, considere usar:
>
> * <Anchor target="_blank" href="/marketers/pt/docs/in-app-events-overview">Eventos in-app avançados</Anchor>. Em vez de relatar centenas de eventos diferentes, defina um pequeno número de nomes genéricos de eventos (de preferência até 20). Use valores de eventos dinâmicos para diferenciar esses eventos. Isso permite a otimização de acordo com os parâmetros de valor, além da execução de análises com base nos valores do evento, que estão disponíveis por meio do <Anchor target="_blank" href="/marketers/pt/docs/raw-data-reporting-overview">relatório de dados brutos de eventos in-app.</Anchor>
> * <Anchor target="_blank" href="/marketers/pt/docs/implement-validation-rules-to-prevent-fraud">Regras de validação</Anchor> para remover eventos in-app desnecessários da plataforma da AppsFlyer.

<div id="example-1" />

> 📄 **Exemplo**
>
> Seu aplicativo com.greatapp envia um evento de compra in-app para cada cor de meias que vende, por exemplo, buy\_red\_socks, buy\_blue\_socks, buy\_white\_socks, etc. Para evitar essa inflação de eventos diferentes, restrinja-os a um único evento, como buy\_socks, e insira a cor como um <Anchor target="_blank" href="/marketers/pt/docs/in-app-events-overview">parâmetro de evento</Anchor>.

</Accordion>

<div id="exceeded_keywords_limit" />

<Accordion title="Exceeded_Keywords_Limit">

* Até 1.000 palavras-chave por dia e por canal de mídia de mídia.
  * Exemplo: em um determinado dia, as informações da 1001ª palavra-chave em diante são agrupadas em **Exceeded\_Keywords\_Limit**.

</Accordion>

<div id="exceeded_mediasource_limit" />

<Accordion title="Exceeded_MediaSource_Limit">

* Até 1000 nomes de canal de mídia por dia.
  * Exemplo: em um determinado dia, as informações do 1001º canal de mídia em diante são agrupadas em **Exceeded\_MediasSource\_Limit**.

</Accordion>

<div id="exceeded_siteid_limit" />

<Accordion title="Exceeded_SiteID_Limit">

O site ID (por cliques, impressões, instalações e eventos in-app) tem 2 limites: 1.000 e 5.000.

* No geral, até 1.000 site IDs por dia e por mídia.
  * Exemplo: em um determinado dia, as informações do 1001º site ID em diante, por canal de mídia, são agrupadas em **Exceeded\_SiteID\_Limit.** Portanto, se você identificar o site ID **Exceeded\_SiteID\_Limit**, isso significa que muitos site IDs foram usados de acordo para o canal de mídia em questão. Assim, a otimização do tráfego da fonte segundo site IDs passa a ser menos precisa e menos eficaz.
* A partir de 19 de agosto de 2024, sempre que houver mais de 5.000 site IDs por dia e por canal de mídia, apenas 10 site IDs são exibidos. Todos os outros site IDs são agrupados em um único site ID chamado **Exceeded\_SiteID\_Limit**.

<div id="tip-3" />

> 👍 **Dica**
>
> Em vez de usar milhares de site IDs por canal de mídia, que podem distorcer seus dados agregados, use o segundo parâmetro **af\_sub\_siteid** em seus links de atribuição. Defina um pequeno número de site IDs genéricos (de preferência até 50) e atribua todos os site IDs anteriores como sub-site IDs sob esses IDs genéricos. Isso permite que você:
> 1. Oculte a visualização de **Exceeded\_SiteID\_Limit**
> 2. Faça otimizações eficazes de acordo com o tráfego de site IDs relevante.
>  Faça uma análise aprofundada nos dados brutos, com base nos site IDs e sub-site IDs.

<div id="note" />

> 📘 **Atenção**
>
> No relatório de retenção, não é possível visualizar um Exceeded\_SiteID\_Limit e nem todos os site IDs são exibidos. Site IDs são mostrados aleatoriamente. Isso se deve a uma limitação da interface do usuário (quando o limite é ultrapassado). Para contornar esse problema, recupere os dados de retenção da Master API.

</Accordion>

<div id="how-to-avoid-getting-exceeded-sources" />

## Como evitar fontes Exceeded?

<div id="the-long-term-solution" />

### A solução de longo prazo

A maioria dos anunciantes não se depara fontes **Exceeded**, pois é raro que eles configurem 3.000 campanhas manualmente.

Se você encontrar fontes de **Exceeded**, a causa mais provável é que um ou mais canais de mídia estão usando valores dinâmicos para nomes de campanhas, site IDs, ad sets e/ou anúncios. Eventos dinâmicos in-app dentro do código do aplicativo podem fazer com que a fonte **Exceeded\_Events\_Limit** apareça.

<div id="tip-4" />

> 👍 **Dica**
>
> Use apenas valores estáticos para nomes de eventos in-app, campanhas, site IDs, ad sets e anúncios para evitar fontes **Exceeded**.
>
> Além disso, verifique as dicas específicas para qualquer fonte **Exceeded** mencionada acima.

<div id="the-short-term-solution" />

### A solução de curto prazo

Sabemos que nossa primeira sugestão de solução pode levar dias ou semanas para ser completamente implementada.

E se você quiser ver seus dados agora?

Uma fonte **Exceeded** ocorre quando a AppsFlyer recebe a origem de N+1 clique (ou evento) durante um único dia. É possível que os canais de mídia que você usa enviem dados no final do dia, que acabam sendo combinados com os dados de uma fonte **Exceeded**. Para minimizar o efeito de qualquer fonte **Exceeded**, temos uma dica:

<div id="tip-5" />

> 👍 **Dica**
>
> Ignore o dia de hoje e olhe apenas para os dados de ontem e dos dias anteriores. Todos os dias, um processo de agregação recalcula os dados do último dia e, em retrospecção, atribui apenas as fontes menores (não as mais atrasadas) a qualquer fonte **Exceeded**. Assim, a distorção causada pelo excesso de cliques se torna mínima!

<div data-zendesk-anchors="what-are-exceeded-dimensions=o-que-s%C3%A3o-dimens%C3%B5es-excedidas h_01J1VY82KFVMRW99RK0SXWSEZ4=o-que-s%C3%A3o-dimens%C3%B5es-excedidas h_01J1VY82KFXYA0XCA1XFVTJ2DZ=exemplo cardinality-limits-per-dimension=limites-de-cardinalidade-por-dimens%C3%A3o h_01J1VY82KF5WP6PJQ1MKYPP7YY=limites-de-cardinalidade-por-dimens%C3%A3o h_01J1VY82KF9XQ08EQ2BH89B6QK=exceeded_adset_limit-and-exceeded_ad_limit h_01J1VY82KFM4VAD4FG5CEKTQK6=dica h_01J1VY82KFWMF6DN3XNFSWBFHH=exceeded_adsetid_limit-and-exceeded_adid_limit h_01J1VY82KFF7AWBCB54KRPJNS4=exceeded_campaign_limit h_01J1VY82KFBPK2PAHSSMCER6TW=dica-1 h_01J1VY82KF4TFVTGQ31RCE3QK7=exceeded_campaignid_limit h_01J1VY82KFXPX63XKKKTZ9AWN1=exceeded_channels_limit h_01J1VY82KFRDRVNEAG6S72Q1T4=exceeded_events_limit h_01J1VY82KFYXAXTJ613VAN1PXX=dica-2 h_01J1VY82KF48N1M8DZ89XQBJTD=exemplo-1 h_01J1VY82KFAFK03F3SDJBA5ZNX=exceeded_keywords_limit h_01J1VY82KFV85460FCZB77EY1A=exceeded_mediasource_limit h_01J1VY82KFQG2ZGF91F80X2AAK=exceeded_siteid_limit h_01J1VY82KFMD2DJWDYXF8528CY=dica-3 h_01J1VY82KFQRVCAW82ZSNJ96G7=aten%C3%A7%C3%A3o how-to-avoid-getting-exceeded-sources=como-evitar-fontes-exceeded h_01J1VY82KFE9E2DNRNPBRQSW22=como-evitar-fontes-exceeded the-long-term-solution=a-solu%C3%A7%C3%A3o-de-longo-prazo h_01J1VY82KFDBASKPRK2GJ16FDZ=a-solu%C3%A7%C3%A3o-de-longo-prazo h_01J1VY82KFSWQ2Y4WSSASYDFWR=dica-4 the-short-term-solution=a-solu%C3%A7%C3%A3o-de-curto-prazo h_01J1VY82KFR7Z8422MYFK71ET8=a-solu%C3%A7%C3%A3o-de-curto-prazo h_01J1VY82KF83SADWJCESRNSJCJ=dica-5" />
