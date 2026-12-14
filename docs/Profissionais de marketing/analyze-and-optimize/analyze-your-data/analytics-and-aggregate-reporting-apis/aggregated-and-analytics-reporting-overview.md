---
title: Relatórios agregados e analíticos
metadata:
  keywords:
    - Agencies
    - Ad Networks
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
    - Ad Networks
  created_at: '2020-02-04T09:38:14Z'
  edited_at: '2026-12-12T01:35:40Z'
  id: 360005437257
  locale: pt
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/pt/articles/360005437257
---
> **At a glance:** Descrição e comparação de relatórios de atribuição agregados e analíticos, ferramentas e APIs disponíveis.

<div id="aggregated-and-analytics-performance-reporting-overview" />

## Relatórios de performance agregados e analíticos - visão geral

As ferramentas de análise agregada na plataforma fornecem métricas que permitem que os anunciantes avaliem a performance dos seus aplicativos, campanhas e usuários.

A forma como os dados são apresentados varia de acordo com a ferramenta. Alguns relatórios mostram métricas de lifetime value (LTV) para campanhas, enquanto outras métricas, como a de cohort, são usadas para analisar o engajamento do usuário ao longo do tempo.

As informações apresentadas neste artigo dizem respeito a dados que podem ser exportados a partir da plataforma. Use a tabela de comparação a seguir para entender a função principal e as diferenças de cada ferramenta.

<Accordion title="Comparação do método de relatório">

A tabela a seguir descreve os diferentes métodos usados nos relatórios e dashboards para obter dados agregados.

[**Baixe a tabela como um arquivo CSV**](https://docs.google.com/spreadsheets/d/e/2PACX-1vSICicxcvD0996RT59fTLDJvdGUKxqPqr47f5SMD8BmsbZtrWIoxRxJEo7tAXTBBmnIbiH097VtK6L9/pub?output=xlsx) **para ver campos adicionais que explicam diversas especificações e limitações, permitindo que você compare os diferentes métodos de relatório.**

Nesses campos, estão inclusas as seguintes informações:

* <Anchor target="_blank" href="/marketers/pt/docs/about-data-freshness-and-timezone-support">Atualização de dados</Anchor>: o período de tempo entre a ocorrência do evento e a disponibilização dos dados por meio do método de relatório.
* <Anchor target="_blank" href="/marketers/pt/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">LTV/atividade</Anchor>: se os dados são de LTV ou atividade.
* <Anchor target="_blank" href="/marketers/pt/docs/retargeting-attribution-guide">Retargeting</Anchor>: se os dados de retargeting (reengajamento e reatribuição) são exibidos.
* <Anchor target="_blank" href="/marketers/pt/docs/measure-reinstalls#attributed-to-the-first-install">Atribuição de eventos de reinstalação à primeira instalação</Anchor>: se os eventos após uma reinstalação podem ser atribuídos à instalação original.
* <Anchor target="_blank" href="/marketers/pt/docs/about-data-freshness-and-timezone-support#date-and-timezone-principles">Fuso horário</Anchor>: qual fuso horário (UTC ou específico do aplicativo) é usado na exinição dos dados.
* <Anchor target="_blank" href="/marketers/pt/docs/measure-reinstalls#unattributed-organic-inapps">Eventos não atribuídos</Anchor>: se os eventos que não foram atribuídos após uma reinstalação são exibidos.
* <Anchor target="_blank" href="/marketers/pt/docs/campaign-name-changes?">Alterações no nome da campanha</Anchor>: se você pode alterar nomes de campanha sem criar exibições duplicadas.

| Método de relatório | Descrição |
| --- | --- |
| <Anchor target="_blank" href="/marketers/pt/docs/master-api-user-acquisition-metrics-via-api">>Master API</Anchor>  <br />(recurso premium) | KPIs selecionados de LTV, atividade, retenção, cohort e performance da campanha no Protect360 por API, no formato CSV ou JSON. |
| <Anchor target="_blank" href="/marketers/pt/docs/pull-api-aggregate-data">Pull API - relatórios agregados</Anchor> | Lifetime value (LTV) de usuários que instalam, reengajam ou são reatribuídos, em arquivos CSV. Os dados de UA e retargeting são exibidos separadamente; não há uma opção unificada. |
| <Anchor target="_blank" href="/marketers/pt/docs/aggregated-data-export-page">Página de exportação de dados - relatórios agregados</Anchor> | Lifetime value (LTV) de usuários que instalam, reengajam ou são reatribuídos, em arquivos CSV. Os dados de UA e retargeting são exibidos separadamente; não há uma opção unificada. |
| <Anchor target="_blank" href="/marketers/pt/docs/skadnetwork-skan-overview-dashboard-by-appsflyer">Overview - SKAN</Anchor> | Métricas relatadas por meio de postbacks da SKAN no iOS e postbacks adicionais enviados durante as janelas iniciais de mensuração do usuário. |
| <Anchor target="_blank" href="/marketers/pt/docs/skan-aggregated-performance-report-api">APIs de dados agregados da SKAN</Anchor> | Métricas relatadas por meio de postbacks da SKAN no iOS e postbacks adicionais enviados durante as janelas iniciais de mensuração do usuário. |
| <Anchor target="_blank" href="/marketers/pt/docs/protect360-dashboard">Dashboard do Protect360</Anchor> | Métricas e insights relacionados ao tráfego fraudulento.  <br />Dados baseados em LTV para instalações e dados baseados em atividades para eventos in-app. |
| <Anchor target="_blank" href="/marketers/pt/docs/cohort-and-retention-dashboard">Dashboard de Cohort</Anchor> | Várias métricas de LTV de usuários em um cohort para cada dia após a instalação. |
| <Anchor target="_blank" href="/marketers/pt/docs/cohort-api">Cohort API</Anchor>  <br />(recurso premium) | Várias métricas de LTV de usuários em um cohort para cada dia após a instalação. Também inclui atividade a nível de evento por event\_date para usuários cuja conversão ocorreu em um intervalo de 365 dias. |
| <Anchor target="_blank" href="/marketers/pt/docs/cohort-analytics-via-data-locker">Cohort Data Locker</Anchor>  <br />(recurso premium) | Várias métricas de LTV de usuários em um cohort para cada dia após a instalação. Também inclui atividade a nível de evento por event\_date para usuários cuja conversão ocorreu em um intervalo de 1.095 dias. |
| <Anchor target="_blank" href="/marketers/pt/docs/advanced-aggregated-reports-in-data-locker">Relatórios agregados avançados</Anchor>  <br />(recurso premium) | Relatórios de dados agregados versionados. LTV. |
| <Anchor target="_blank" href="/marketers/pt/docs/custom-dashboards">Dashboard personalizado</Anchor> | Dashboard personalizado com métricas de LTV de aquisição de usuários. |
| <Anchor target="_blank" href="/marketers/pt/docs/pivot-table-user-metrics">Relatórios Pivot</Anchor>  <br />(recurso premium) | KPIs selecionados de LTV, atividade, retenção e performance da campanha no Protect360, exibidos no dashboard ou obtidos via CSV. |
| <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports">Cost ETL</Anchor> | Dados de custo de campanha com a melhor granularidade disponível por fonte de mídia. |
| Relatório de uso | Uma combinação de todos os recursos em uso na AppsFlyer que afetam as obrigações contratuais durante ciclos de cobrança. |
| <Anchor target="_blank" href="/marketers/pt/docs/creative-optimization-guide">Dashboard de otimização de criativos</Anchor> | Dados de performance de LTV sobre criativos. Isso significa que as métricas correspondem às conversões impulsionadas por criativos durante o intervalo de datas selecionado. |

</Accordion>

<Accordion title="Métodos de entrega de dados de cohort">

Dados de cohort ficam disponíveis através de diferentes métodos de entrega: <Anchor target="_blank" href="/marketers/pt/docs/cohort-and-retention-dashboard">dashboard de Cohort</Anchor>, <Anchor target="_blank" href="/marketers/pt/docs/cohort-api">Cohort API</Anchor> e <Anchor target="_blank" href="/marketers/pt/docs/cohort-analytics-via-data-locker">analytics de cohort via Data Locker</Anchor>. A tabela a seguir lista as diferenças entre cada formato.

| Característica | Analytics de cohort no Data Locker | Relatórios agregados avançados no Data Locker | Dashboard de Cohort | Cohort API |
| --- | --- | --- | --- | --- |
| Vários ou um único aplicativo | Vários aplicativos. Os dados são agrupados por aplicativo em um único arquivo ou separados em arquivos por aplicativo. | Vários aplicativos. Os dados são agrupados por aplicativo em um único arquivo ou separados em arquivos por aplicativo. | Vários aplicativos. Performance combinada ou agrupada segundo as opções dos aplicativos. | Um único aplicativo. |
| Agrupamentos | Hierarquia completa de campanhas e nomes de eventos. Aproximadamente 20 agrupamentos | Hierarquia completa de campanhas e nomes de eventos. Aproximadamente 20 agrupamentos | 4 agrupamentos | 7 agrupamentos |
| Métricas disponíveis | Todas as métricas | Todas as métricas | 1 métrica selecionável e 3 métricas fixas por visualização | 1 métrica selecionável e 3 métricas fixas por chamada |
| Dias disponíveis após a atribuição (dias de cohort) | 365 | 1095 | 180 | 180 |
| Limitações na exportação de dados | Todo o conjunto de dados está disponível | Todo o conjunto de dados está disponível | Download e configurações manuais | Taxa e tamanho de resposta limitados |
| Solicitação personalizável | Não | Não | Sim | Sim |

Diferenças entre métodos de entrega de dados de cohort

</Accordion>

<div id="user-journey-reports" />

### Relatórios de jornada do usuário

Os relatórios descritos estão disponíveis na página Exportar dados ou através da Pull API agregada.

São relatórios de <Anchor target="_blank" href="/marketers/pt/docs/troubleshooting-discrepancies-in-appsflyer-dashboards-and-reports">Lifetime value (LTV)</Anchor>. Portanto:

* A data mais antiga do relatório é a primeira data de atribuição do aplicativo.
* O intervalo de datas do relatório está relacionado à data de atribuição:
  * Data de instalação para relatórios de UA e Protect360.
  * Data de reatribuição ou reengajamento para relatórios de retargeting.

<Accordion title="Relatórios de dados agregados de UA e LTV que contêm usuários não orgânicos e orgânicos">

<table><thead><tr><th>Nome do relatório</th><th>Agrupado por</th></tr></thead><tbody><tr><td>Partners (media sources)</td><td>Agência, canal de mídia, campanha</td></tr><tr><td>Partners by date</td><td>Data, agência, canal de mídia, campanha</td></tr><tr><td>Daily activity</td><td>Data, agência, canal de mídia, campanha</td></tr><tr><td>Geo</td><td>País, agência, canal de mídia, campanha</td></tr><tr><td>Geo by date</td><td>Data, país, agência, canal de mídia, campanha</td></tr><tr><td>View-through attribution (VTA) KPIs</td><td><a href="./pull-api-aggregate-data" target="_blank">Os relatórios VTA estão disponíveis via Pull API</a></td></tr><tr><td colspan="2"> <strong>Atenção</strong>: se Meta ads for o <em>canal de mídia</em> selecionado, colunas adicionais serão incluídas: Adgroup ID, Adgroup name, Adset ID, Adset name</td></tr></tbody></table>

Os campos de data nos arquivos CSV têm o formato aaaa-mm-dd. Quando você abre um arquivo CSV no Excel, os campos de data são formatados usando as configurações de data e hora do seu computador. Certifique-se de selecionar a exibição da data apropriada no <Anchor target="_blank" href="https://support.office.com/en-us/article/format-a-date-the-way-you-want-8e10019e-d5d8-47a1-ba95-db95123d273e#ID0EAACAAA=Windows">Excel.</Anchor>

<div id="examples-of-aggregate-reports" />

#### Exemplos de relatórios agregados

[Exemplos de relatórios em uma planilha](https://docs.google.com/spreadsheets/d/e/2PACX-1vQmzRons779Dk5QWVoPsOF8E7yJLwNPB1IF87shZr6rcMJLjszlSNIbAMVcdeQLysr8Bc4QAby5QB4u/pub?output=xlsx)

<div id="fields-in-ua-aggregate-reports" />

#### Campos nos relatórios agregados de UA

<table><thead><tr><th rowspan="2">Campo</th><th rowspan="2">Descrição</th><th colspan="5">Nome do relatório</th></tr><tr><th>Parceiro (canal de mídia)</th><th>Parceiro por data</th><th>Diariamente</th><th>Geo</th><th>Geo por data</th></tr></thead><tbody><tr><td>País</td><td>País da instalação</td><td></td><td></td><td></td><td>✓</td><td>✓</td></tr><tr><td>Date</td><td>Data de atribuição</td><td></td><td>✓</td><td></td><td></td><td>✓</td></tr><tr><td>Agência/PMD (af_prt)</td><td>Nome da agência/parceiro</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Media Source (pid)</td><td>Canal de mídia que trouxe o usuário (pid=media source)</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Campaign</td><td>Nome da campanha (c= campaign name)</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Campaign ID</td><td>ID de campanha do Meta</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td></tr><tr><td>Adgroup ID</td><td>Ad group ID do Meta ou Ad ID</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td></tr><tr><td>Adgroup Name</td><td>Grupo de anúncios do Meta</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td></tr><tr><td>Adset ID</td><td>Adset ID do Meta</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td></tr><tr><td>Adset Name</td><td>Nome do adset do Meta</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td><td>Somente Meta ads</td></tr><tr><td>ARPU</td><td>Receita média por usuário</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>Average eCPI</td><td>eCPI médio</td><td></td><td>✓</td><td></td><td></td><td></td></tr><tr><td>Clicks</td><td>Número de cliques</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Conversion Rate</td><td>Número de instalações/número de cliques</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>CTR</td><td>Taxa de click-through</td><td></td><td>✓</td><td>✓</td><td></td><td></td></tr><tr><td>`{nome do seu evento}(Usuários únicos)</td><td>Número de usuários únicos que realizaram o evento</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>{nome do seu evento} (Contador de eventos)</td><td>Contador de eventos</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>{nome do seu evento}` (Vendas em XXX)</td><td>Vendas do evento em XXX, em que XXX é a moeda selecionada pelo aplicativo</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>Impressions</td><td>Número de impressões</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td>Installs</td><td>Número de instalações</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Loyal Users</td><td>[padrão] Usuário que abre o aplicativo mais de 3 vezes</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Loyal Users/Installs</td><td>Taxa de usuários fidelizados</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>ROI</td><td>Retorno sobre o investimento</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>Sessions</td><td><ul><li>Número de aberturas não orgânicas do app</li><li>Sessões orgânicas e não orgânicas estão disponíveis nos analytics de cohort</li></ul></td><td>✓</td><td>✓</td><td>✓</td><td>✓</td><td>✓</td></tr><tr><td>Total Cost</td><td>-</td><td>✓</td><td>✓</td><td></td><td></td><td></td></tr><tr><td>Total revenue</td><td>Receita total gerada a partir do canal de mídia e da campanha</td><td>✓</td><td>✓</td><td></td><td>✓</td><td>✓</td></tr><tr><td colspan="7"> <strong>Atenção:</strong> as colunas que mostram "somente Meta ads" são incluídas ao selecionar o Meta ads como o único canal de mídia.</td></tr></tbody></table>

</Accordion>

<Accordion title="Relatórios de dados agregados de retargeting">

Os relatórios de retargeting consistem em usuários que engajaram com uma <Anchor target="_blank" href="/marketers/pt/docs/retargeting-attribution-guide#retargeting-reports-and-raw-data">campanha de retargeting</Anchor> e realizaram um reengajamento ou reatribuição.

Nos relatórios de retargeting, não há distinção entre usuários orgânicos e não orgânicos.

Para obter relatórios de retargeting via Pull API, adicione o parâmetro *&reattr=true* aos URIs dos relatórios de performance.

<div id="aggregate-ltv-retargeting-reports" />

#### Relatórios de retargeting de LTV agregado

| Nome do relatório | Agrupado por |
| --- | --- |
| Parceiros (canais de mídia) | Agência, canal de mídia, campanha |
| Parceiros por data | Data, agência, canal de mídia, campanha |
| Atividade por data | Data, agência, canal de mídia, campanha |
| País | País, agência, canal de mídia, campanha |
| País por data | Data, país, agência, canal de mídia, campanha |

<div id="aggregate-ltv-retargeting-reports-1" />

#### Relatórios de retargeting de LTV agregado

| Campo | Descrição | Parceiros | Diariamente | Parceiros por data | Geo por data | Geo |
| --- | --- | --- | --- | --- | --- | --- |
| Date | Data de conversão | - | - | ✓ | ✓ | - |
| Country |  | - | ✓ |  | ✓ | ✓ |
| Agency/PMD (af\_prt) | Nome da agência/parceiro | ✓ | ✓ | ✓ | ✓ | ✓ |
| Media Source (pid) |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Campaign (c) |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Clicks |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Conversions |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Conversion Type | Reatribuição ou reengajamento | ✓ | ✓ | ✓ | ✓ | ✓ |
| Conversion Rate | Conversões/cliques | ✓ | ✓ | ✓ | ✓ | ✓ |
| Sessions |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Loyal Users |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Loyal Users/Installs |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| Total Cost |  | - | - | - | - | - |
| Average eCPI |  | - | - | - | - | - |
| Total Revenue |  | ✓ | ✓ | ✓ | ✓ | ✓ |
| ROI |  | - | - | - | - | - |
| ARPU |  | ✓ | ✓ | ✓ | - | ✓ |

</Accordion>

<div id="feature-reports" />

## Relatórios de recurso

<Accordion title="SKAdNetwork">

<Anchor target="_blank" href="/marketers/pt/docs/skadnetwork-skan-solution-guide#reporting-options">Relatórios agregados SKAdNetwork</Anchor>

</Accordion>

<Accordion title="Protect360—fraude bloqueada">

<Image align="center" alt="Exemplo de relatório de fraude bloqueada do Protect360" src="https://theme.zdassets.com/theme_assets/245528/ffbbc473bb0e74b9fb636ed735f69e9af6a25a18.png" />

Os relatórios agregados de fraude bloqueada fornecem detalhes de eventos bloqueados pelo <Anchor target="_blank" href="/marketers/pt/docs/protect360-anti-fraud-guide">Protect360</Anchor>.

Os relatórios estão disponíveis via Pull API. Eles não estão disponíveis na página Exportar dados.

O intervalo de datas está relacionado à data de instalação.

<div id="aggregate-protect360-reports-available-via-pull-api" />

#### Relatórios agregados do Protect360 disponíveis via Pull API

| Nome do relatório |
| --- |
| Partners (media sources) |
| Partners by date |
| Geo |
| Geo by date |
| Partner's campaign report |

**Limitação:** **Bots** aparece como motivo para uma fraude bloqueada mesmo em casos em que o motivo deveria ser **versão do aplicativo** ou **customer user ID ausente**.

</Accordion>

<div id="see-also" />

#### Veja também

* <Anchor target="_blank" href="/marketers/pt/docs/configuring-meta-campaign-management-partners">Configuração de parceiros de gerenciamento de campanhas do Meta</Anchor>
* <Anchor target="_blank" href="/marketers/pt/docs/raw-data-reporting-overview">Visão geral dos relatórios de dados brutos</Anchor>

<div data-zendesk-anchors="aggregated-and-analytics-performance-reporting%E2%80%94tools-and-reports=relat%C3%B3rios-de-performance-agregados-e-anal%C3%ADticos---vis%C3%A3o-geral 01EWA9VQ2HH93525BMK6WN0P6S=relat%C3%B3rios-de-performance-agregados-e-anal%C3%ADticos---vis%C3%A3o-geral user-journey-reports=relat%C3%B3rios-de-jornada-do-usu%C3%A1rio 01ED4D7W8CVAQ9V2GCEX1G6KD7=relat%C3%B3rios-de-jornada-do-usu%C3%A1rio examples-of-aggregate-reports=exemplos-de-relat%C3%B3rios-agregados 01ED4D7W8C3ZNBYR3CMHJF3QSE=exemplos-de-relat%C3%B3rios-agregados fields-in-ua-aggregate-reports=campos-nos-relat%C3%B3rios-agregados-de-ua h_01HDNYFR9KTQ7ZF35C7E7M7AF1=campos-nos-relat%C3%B3rios-agregados-de-ua aggregate-ltv-retargeting-reports=relat%C3%B3rios-de-retargeting-de-ltv-agregado h_01HDNYFR9MSJWCP3JA4M1WXN1H=relat%C3%B3rios-de-retargeting-de-ltv-agregado aggregate-ltv-retargeting-reports::b2093953=relat%C3%B3rios-de-retargeting-de-ltv-agregado-1 h_01HDNYFR9MSK9VQQ0Q889Z55TN=relat%C3%B3rios-de-retargeting-de-ltv-agregado-1 feature-reports=relat%C3%B3rios-de-recurso h_01HDNYFR9MYXVZ5BA9FDZ6D82M=relat%C3%B3rios-de-recurso aggregate-protect360-reports-available-via-pull-api=relat%C3%B3rios-agregados-do-protect360-dispon%C3%ADveis-via-pull-api h_01HDNYFR9MSZ9K8F283J0WBHCZ=relat%C3%B3rios-agregados-do-protect360-dispon%C3%ADveis-via-pull-api h_01HDNYYJXVY9XHX87K06NXYQNS=veja-tamb%C3%A9m" />
