---
title: 'Boletim: relatórios consolidados do Cost ETL com custo sem atribuição'
deprecated: false
hidden: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-11-09T15:44:20Z'
  edited_at: '2026-12-08T01:26:10Z'
  id: 52838594920465
  locale: pt
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/pt/articles/52838594920465
---
| Secção | Atenção |
| --- | --- |
| **Novidade** | O Cost ETL consolida o custo das campanhas sem atribuição do Google, Meta e TikTok (custo sem atribuição, reportado sem App ID) nos relatórios Resumo, Geo e Canal, junto com o custo das campanhas com atribuição (com App ID). Como parte dessa mudança, o relatório Custo total está em descontinuação. Ele mostra o custo integral das campanhas obtido das APIs do Google, da Meta e do TikTok, sem filtro de atribuição.<br /><br />Até agora, você precisava combinar o custo sem atribuição do relatório Todos os custos com o custo atribuído dos relatórios do Cost ETL. Agora, a AppsFlyer faz isso para você com o máximo de precisão e granularidade. Assim, você não precisa mais combinar os dados dos dois relatórios nem eliminar duplicações entre eles para mensurar o custo de todas as suas campanhas do Google, Meta e TikTok. Isso simplifica a mensuração de custos com o Cost ETL e facilita a integração. |
| **Data de vigência** | A migração para os relatórios consolidados ocorrerá em duas fases:<ul><li>**Fase 1:** Em **7 de dezembro de 2026**, esses clientes recebem um e-mail com 57 dias de antecedência para se preparar. Em **1º de fevereiro de 2027**, a AppsFlyer migra todos os clientes da Fase 1 para os relatórios consolidados, e os relatórios All Cost deles são descontinuados.</li><li>**Fase 2:** Todos os demais clientes do Cost ETL recebem os relatórios consolidados durante o **primeiro semestre de 2027.**</li></ul> |
| **Ação necessária** | Se você usa o relatório Custo total atualmente, a AppsFlyer migrará você para os relatórios consolidados conforme as fases de implementação. Você não precisa realizar nenhuma ação para a integração. Os clientes da Fase 1 têm até 1º de fevereiro de 2027 para se preparar. Se você receber o e-mail e quiser ser migrado antes de 1º de fevereiro, entre em contato com seu gerente de sucesso do cliente (CSM).<br /><br />**Para preparar seus pipelines de dados:**<ul><li>Remova qualquer lógica interna que leia no relatório Custo total os custos de campanhas sem App ID.</li><li>Redirecione para os relatórios Resumo, Geolocalização e Canal todos os pipelines de BI, dashboards ou scripts que leem no relatório Custo total os dados de custos sem App ID.</li><li>Remova qualquer lógica que combine ou elimine duplicações entre o relatório Custo total e os relatórios do Cost ETL. Você não precisará mais dessa lógica após a consolidação.</li><li>Adapte ao esquema dos relatórios consolidados qualquer lógica que dependa do esquema atual do Cost ETL ou dos valores reportados. Para conhecer as diferenças, consulte "Alterações no esquema, nos valores e na cobertura em comparação com o relatório Custo total".</li></ul> |
| **O que você deve saber** | Lembre-se:<ul><li>**Quem é afetado:** Todos os clientes do Cost ETL receberão os relatórios consolidados. As etapas em Ação necessária se aplicam apenas aos clientes que usam o relatório Custo total atualmente.</li><li>**Plataforma de engajamento:** Os relatórios consolidados incluem uma nova dimensão opcional, **Plataforma de engajamento**. Mostra a plataforma em que a campanha foi exibida para o usuário. A AppsFlyer só reporta isso para custos sem atribuição. Para incluir isso, selecione **Plataforma de engajamento** na página de configuração do relatório Cost ETL. A AppsFlyer a adiciona como última coluna dos relatórios por canal e geo. O relatório Resumo não o inclui.</li><li>**Valores padrão:** O custo sem atribuição é reportado com App ID `unknown`. O fuso horário (UTC) e a moeda (USD) são os mesmos do relatório All Cost.</li><li>**Dados históricos:** a AppsFlyer não preenche automaticamente os dados de custo sem atribuição das datas mais distantes (dia 14, dia 29 e dia 88) nos dois primeiros meses após o início da migração.</li></ul><Image alt="image (33).png" src="https://files.readme.io/35d7d1347b55cf3644d596cf8b91cea57aab9da5ff0558f55a71cabdbc4ef9b8-52895775378321.png" width="371px" /><br /><br />A nova dimensão **Plataforma de engajamento** na seção **Dimensões** da página de configuração do relatório Cost ETL.<br /><br /><Image alt="Exemplo de dados do relatório Geo com as colunas app_id, media_source, date, campaign, cost, impressions, clicks, installs e engagement_platform. A coluna campaign é mascarada. As seis linhas mostram unknown em app_id e zero instalações. A coluna engagement_platform mostra connected_tv, desktop ou mobile." src="https://files.readme.io/683e4d474fb62eabf51677c4af1585989ab05e97e97e7d6198fc26062181a311-52895775378705.png" width="371px" /><br /><br />Exemplo de dados do relatório Geolocalização. A última coluna, `engagement_platform`, mostra onde cada campanha foi exibida. |

<div id="schema-value-and-coverage-changes-compared-to-the-all-cost-report" />

## Mudanças no esquema, nos valores e na cobertura em comparação com o relatório All Cost

A tabela compara os relatórios consolidados do Cost ETL com o relatório All Cost atual.

| Aspecto | Atenção | Relatório All Cost (hoje) | Relatórios consolidados do Cost ETL (após a mudança) |
| --- | --- | --- | --- |
| de cobertura | Onde aparece o custo sem App ID | Somente no relatório de todos os custos | Nos relatórios Resumo, Geolocalização e Canal |
| Cobertura (Meta) | Custo da Meta sem App ID, com granularidade por canal | Disponível | Disponível no relatório de canal |
| Valores | App ID para custo sem App ID | `desconhecido` | `desconhecido` |
| Valores | Sistema operacional para custo sem App ID | Vazio | `desconhecido` |
| Esquema | campo `engagement_platform` | Existe com o nome anterior `platform`. Reportado para custo com e sem App ID. | Dimensão opcional que você adiciona na página de configuração do relatório Cost ETL. Reportado como o último campo do esquema. Contém valores apenas para custos sem atribuição do Google, da Meta e do TikTok. |
| Cobertura após a divisão de custos | Custo retornado sem App ID pelo Google, Meta e TikTok que o ROI360 associa a aplicativos com atribuição na sua conta de anunciante e com integração de custos ativa | Sem divisão de custos. Reportado com App ID `unknown`. | Reportado nos aplicativos atribuídos correspondentes. A AppsFlyer divide o custo entre eles usando a lógica de divisão de custos. Para saber mais, consulte a <Anchor target="_blank" href="/marketers/pt/docs/roi360-cost-aggregation-overview#closed-beta--cost-split">visão geral dos custos agregados do ROI360</Anchor>. |
| Cobertura após a divisão de custos | Custo retornado sem App ID pelo Google, Meta e TikTok que corresponde a aplicativos com atribuição fora da sua conta de anunciante | Sem divisão de custos. Reportado com App ID `unknown`. | Não é compatível nos relatórios consolidados porque não há indicação clara de que o custo dessas campanhas pertence à sua conta de anunciante. |
| Cobertura após a divisão de custos | Custo retornado sem App ID pelo Google, Meta e TikTok que corresponde a aplicativos com atribuição sem integração de custos ativa | Sem divisão de custos. Reportado com App ID `unknown`. | Não é compatível nos relatórios consolidados porque você optou por não mensurar o custo desses aplicativos na configuração da integração de custos. Para mensurar o custo desses aplicativos com o ROI360, atualize a integração de custos nas configurações de custo. Para ver as instruções, consulte <Anchor target="_blank" href="/marketers/pt/docs/set-up-roi360-cost-api-to-measure-cost-data">Configure a API de custos do ROI360 para mensurar dados de custo</Anchor>. |

<div id="faq" />

## Perguntas frequentes

<Accordion title="Quais clientes são afetados por essa mudança na fase 1?">

A fase 1 afeta os clientes que recebem o relatório Todos os custos e mensuram todos os custos do Google ou da Meta, incluindo os clientes que também mensuram todos os custos do TikTok. Ela não afeta os clientes que mensuram todos os custos do TikTok, mas mensuram apenas os custos atribuídos do Google e da Meta, nem os demais clientes do Cost ETL. Esses clientes migram na fase 2.

</Accordion>

<Accordion title="O que acontece quando o relatório Todos os custos é descontinuado?">

O relatório Todos os custos deixa de ser gerado na pasta ou tabela Todos os custos para clientes do Cost ETL que o recebiam antes. Depois disso, a AppsFlyer reporta os custos de campanhas sem atribuição e sem App ID apenas nos relatórios Resumo, geo e canal do Cost ETL.

</Accordion>

<Accordion title="A consolidação e a descontinuação acontecem na mesma data?">

sim, A AppsFlyer descontinua o relatório Todos os custos quando migra você para os relatórios consolidados.

</Accordion>

<Accordion title="O que preciso fazer para manter os dados compatíveis com versões anteriores após as mudanças?">

Redirecione pipelines de BI ou dashboards que leem dados de custo sem App ID do relatório Todos os custos para os relatórios Resumo, geo e canal do Cost ETL. Remova também a lógica de deduplicação que você usa atualmente para conciliar os dois conjuntos de relatórios.

</Accordion>

<Accordion title="O que muda nos relatórios do Cost ETL?">

Os relatórios consolidados adicionam o campo opcional **Plataforma de engajamento** e usam valores padrão para custos sem App ID. Para ver a comparação completa, consulte "Alterações no esquema, nos valores e na cobertura em comparação com o relatório Todos os custos" neste artigo.

</Accordion>

<Accordion title="A AppsFlyer preenche retroativamente os dados de custo sem atribuição referentes às datas de cauda longa?">

A AppsFlyer não preenche automaticamente os dados de custo sem atribuição referentes às datas de cauda longa (dia 14, dia 29 e dia 88) nos dois primeiros meses após o início da migração.

</Accordion>

<Accordion title="Posso mensurar por canal os custos sem atribuição da Meta nos relatórios consolidados?">

sim, Os relatórios consolidados permitem mensurar os custos de campanhas da Meta sem atribuição por canal e por geo. Atualmente, o relatório Todos os custos não oferece detalhamento por canal para a Meta.

</Accordion>

<div data-zendesk-anchors="h_01M70FXD8E2TVET4CDKS373VSX=mudan%C3%A7as-no-esquema-nos-valores-e-na-cobertura-em-compara%C3%A7%C3%A3o-com-o-relat%C3%B3rio-all-cost h_01M70FXD8EW3H3EV23P0TBXFBN=perguntas-frequentes" />
