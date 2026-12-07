---
title: Disponibilidade do histórico de dados agregados
metadata:
  keywords:
    - Aggregated Data
    - Advertisers
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2023-05-24T08:38:43Z'
  edited_at: '2026-11-17T03:25:23Z'
  id: 15557418667537
  locale: pt
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/pt/articles/15557418667537
---
> **Em resumo:** veja quais históricos de dados estão disponíveis em diferentes dashboards e relatórios agregados da AppsFlyer.

<div id="historical-aggregate-data-availability" />

## Disponibilidade do histórico de dados agregados

A tabela a seguir mostra por até quanto tempo os históricos de dados ficam disponíveis em diferentes dashboards e relatórios agregados da AppsFlyer.

A partir de 1º de abril de 2026, os dados agregados de LTV (incluindo cliques, impressões e instalações) serão retidos por 25 meses (2 anos + 1 mês), em vez de 5 anos. Para mais detalhes, consulte <Anchor target="_blank" href="/marketers/pt/docs/bulletin-aggregated-ltv-data-availability">Boletim: disponibilidade de dados agregados de LTV</Anchor>.

<table><thead><tr><th>Método de relatório</th><th>Disponibilidade do histórico de dados</th></tr></thead><tbody><tr><td>Dashboard Overview</td><td>25 meses (2 anos + 1 mês)</td></tr><tr><td>Master API</td><td><ul><li>Dados de LTV: 25 meses (2 anos + 1 mês)</li><li>Dados de cohort (cohort diária): 2 anos</li><li>Dados de atividade: 3 anos</li></ul></td></tr><tr><td><p>Pull API</p><p>(relatórios agregados)</p></td><td>25 meses (2 anos + 1 mês)</td></tr><tr><td><p>Página de exportar dados</p><p>(relatórios agregados)</p></td><td>25 meses (2 anos + 1 mês)</td></tr><tr><td>SKAN Overview</td><td>Disponibilidade de dados de conversão mais antigos: 1 de novembro de 2020</td></tr><tr><td>APIs de dados agregados da SKAN</td><td>Disponibilidade de dados de conversão mais antigos: 1 de novembro de 2020</td></tr><tr><td>Dashboard do Protect360</td><td>Os dados estão disponíveis desde o início da assinatura do Protect360</td></tr><tr><td>Dashboard de Atividades</td><td><ul><li>3 anos</li><li>Aba de alto nível: 1 ano</li></ul></td></tr><tr><td>Recurso</td><td>25 meses (2 anos + 1 mês)</td></tr><tr><td>Retenção</td><td>2 anos</td></tr><tr><td>Dashboard de Cohort</td><td><ul><li>Cohorts diárias: 2 anos</li><li>Cohorts semanais/mensais: 3 anos</li></ul></td></tr><tr><td>Cohort API</td><td>Cohorts diárias: 2 anos</td></tr><tr><td>Cohort Data Locker</td><td>Irrelevante\*</td></tr><tr><td>Dashboard personalizado</td><td>25 meses (2 anos + 1 mês)</td></tr><tr><td>Relatórios Pivot</td><td><ul><li>Dados de LTV: 25 meses (2 anos + 1 mês)</li><li>Dados de atividade: 3 anos</li></ul></td></tr><tr><td>Cost ETL</td><td>Irrelevante\*\*</td></tr><tr><td colspan="2"><p>\* Os relatórios do Data Locker são enviados diariamente com conversões, sessões e eventos gerados por usuários convertidos no último ano (3 anos no beta).</p><p>\*\* Os relatórios de Cost ETL são enviados várias vezes por dia. Eles fornecem dados de custo do dia atual e dos 6 dias anteriores (mencionados como 7 dias neste artigo), bem como dos dias 14, 29 e 88. Os dados retroativos permitem atualizações e correções ao relatar os dados de custos.</p></td></tr></tbody></table>

<div data-zendesk-anchors="historical-aggregate-data-availability=disponibilidade-do-hist%C3%B3rico-de-dados-agregados h_01KYPDRP64DHB3RN8E51NTGPFE=disponibilidade-do-hist%C3%B3rico-de-dados-agregados" />
