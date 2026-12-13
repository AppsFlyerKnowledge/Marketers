---
title: Master API – métricas de aquisição de usuários via API
metadata:
  keywords:
    - Master API
    - Customizable
    - Aggregated Data
    - Advertisers
    - Developers
    - Premium
    - Marketers
    - Marketing Analytics
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-nohar-avigal
    - Marketers
    - Marketing Analytics
  created_at: '2016-09-27T15:10:38Z'
  edited_at: '2026-11-26T01:10:29Z'
  id: 213223166
  locale: pt
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/pt/articles/213223166
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Visão geral:** receba KPIs selecionados de LTV, atividade, retenção, cohort e performance de campanha (Protect360) via API, em um arquivo CSV ou JSON. Selecione um ou mais aplicativos.

<div id="master-apiuser-acquisition-metrics-via-api" />

## Master API – métricas de aquisição de usuários via API

A Master API:

* Permite que você receba KPIs selecionados de LTV, atividade, retenção, cohort e performance de campanha (Protect360). Mostra KPIs equivalentes aos exibidos nos dashboards Overview, Atividade, Retenção, Cohort e Protect360.
* Realiza cálculos diariamente. Disponibiliza dados atualizados dentro de 24 a 48 horas, dependendo do fuso horário específico do seu aplicativo.
* É a infraestrutura que comporta a <Anchor target="_blank" href="/marketers/pt/docs/pivot-table-user-metrics">pivot table</Anchor> da AppsFlyer.

Para usar a Master API, você precisa definir os dados que deseja visualizar (semelhante à implementação da <Anchor target="_blank" href="/marketers/pt/docs/pull-api-aggregate-data">Pull API</Anchor>). Feito isso, você pode baixar o resultado como um arquivo CSV ou JSON.

**Para usar a Master API**:

1. ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) Obtenha o <Anchor target="_blank" href="/marketers/pt/docs/managing-appsflyer-tokens">token da API</Anchor>. Um administrador deve solicitar o token.
2. Forneça ao seu desenvolvedor o token da API para ser usado no header de autenticação.
3. Forneça aos seus desenvolvedores os parâmetros que devem ser inseridos quando eles fizerem a chamada de API, conforme descrito nas seções a seguir. Os parâmetros determinam o foco do relatório e a maneira como ele é organizado, além de um cronograma de relatórios.
4. Diga ao seu desenvolvedor para seguir as <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-9">instruções da Master API</Anchor> no developer hub.
5.
   <div id="api-parameters" />

   <Accordion title="Parâmetros da API">

   | Parâmetro | Valor | Obrigatório |
   | --- | --- | --- |
   | app\_id | * Identificador do aplicativo (app ID), conforme disponibilizado na AppsFlyer.<br />* Insira o app ID exatamente como ele está na AppsFlyer<br />* Coloque o prefixo **id** em apps do iOS<br />* Use **todos os app IDs** para consultar todos os seus aplicativos | Sim |
   | from | Limite inferior do período de atribuição de LTV.<br /><br />* Formato: string aaaa-mm-dd<br />* Exemplo: `from: 2020-01-02` | Sim |
   | to | Limite superior do período de atribuição de LTV<br /><br />* Número de dias no intervalo: 1 a 31 dias<br />* Para um único dia: os valores `from` e `to` são idênticos.<br />* Formato: aaaa-mm-dd<br />* Exemplo: `from: 2021-01-01, to: 2021-01-31` correspondem a 31 dias. | Sim |
   | [Groupings](/docs/master-api-user-acquisition-metrics-via-api#groupings) | Agrupar por parâmetros, separados por vírgula. Consulte a tabela Agrupamentos para ver a lista disponível <br /><br />Exemplo: `groupings=pid,geo` | Sim |
   | [KPIs](/docs/master-api-user-acquisition-metrics-via-api#kpis) | Lista de KPIs que devem ser incluídos, separados por vírgula. Para acessar a lista de KPIs, veja a tabela abaixo.<br /><br />Exemplo: `kpis=installs,clicks, impressions,sessions,retention_day_7` | Sim |
   | [Filters](/docs/master-api-user-acquisition-metrics-via-api#filters-optional) | Os dados podem ser filtrados usando uma ou mais opções de filtro. | Não |
   | [Currency](/docs/master-api-user-acquisition-metrics-via-api#localization) | Para retornar dados usando a moeda específica do aplicativo, defina currency=preferred | Não |
   | [Timezone](/docs/master-api-user-acquisition-metrics-via-api#localization) | Para retornar dados usando o fuso horário específico do aplicativo, defina timezone=preferred.  Veja as [regras de localização](/docs/master-api-user-acquisition-metrics-via-api#localization) | Não |
   | Formato | Por padrão, os dados de resposta são recebidos no formato de arquivo CSV. Se preferir receber os dados no formato JSON, selecione `format=json`. | Não |

   </Accordion>

   <div id="groupings" />

   <Accordion title="Agrupamentos">

   As dimensões abaixo são usadas para a coleta de dados, que são agrupados para uma análise mais rápida e precisa das informações recebidas. Acesse as descrições dos campos <Anchor target="_blank" href="/marketers/pt/docs/raw-data-field-dictionary">aqui</Anchor>.

   <table><thead><tr><th>Agrupar por<br/>Nome da API</th><th>Agrupar por nome de exibição</th><th>KPIs de LTV</th><th>KPIs de retenção</th><th>KPIs de atividade</th><th>Protect360</th><th>Cohort</th></tr></thead><tbody><tr><td>app_id</td><td>App ID</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td></tr><tr><td>pid</td><td>Fonte de mídia</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td></tr><tr><td>af_prt</td><td>Agência</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td></tr><tr><td>c</td><td>Campanha</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td></tr><tr><td>af_adset</td><td>Conjunto de anúncios</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td><td>Não</td></tr><tr><td>af_ad</td><td>Anúncio</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td><td>Não</td></tr><tr><td>af_channel</td><td>Canal</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td></tr><tr><td>af_siteid</td><td>Publisher ID</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td></tr><tr><td>af_keywords</td><td>Palavras-chave</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td><td>Não</td></tr><tr><td>is_primary</td><td>É atribuição primária</td><td>Sim</td><td>Não</td><td>Sim</td><td>Sim</td><td>Não</td></tr><tr><td>af_c_id</td><td>Campaign ID</td><td>Sim</td><td>Não</td><td>Sim</td><td>Sim</td><td>Não</td></tr><tr><td>af_adset_id</td><td>Adset ID</td><td>Sim</td><td>Não</td><td>Sim</td><td>Não</td><td>Não</td></tr><tr><td>af_ad_id</td><td>Ad ID</td><td>Sim</td><td>Não</td><td>Sim</td><td>Não</td><td>Não</td></tr><tr><td>install_time</td><td>Hora da instalação</td><td>Sim</td><td>Sim</td><td>Sim\*</td><td>Sim</td><td>Sim</td></tr><tr><td>attributed_touch_type</td><td>Tipo de toque</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Não</td></tr><tr><td>geo</td><td>Geolocalização</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td><td>Sim</td></tr><tr><td colspan="7">\* No contexto dos KPIs de atividade, considere a hora de instalação como a hora em que o evento ocorreu. </td></tr></tbody></table>

   </Accordion>

   <div id="kpis" />

   <Accordion title="KPIs">

   KPIs são métricas usadas para obter insights sobre o comportamento no seu aplicativo. Veja a seguir como eles são agrupados.

   <div id="ltv" />

   <Accordion title="LTV">

   Lifetime value - eventos agregados, segmentados por data de instalação até o dia atual

   | Nome do KPI na API | Descrição |
   | --- | --- |
   | impressions | Número de impressões no período selecionado |
   | clicks | Número de cliques no período selecionado |
   | installs | Número de instalações no período selecionado |
   | cr | Taxa de conversão |
   | sessions | Número de sessões criadas por usuários que instalaram o app no período selecionado |
   | loyal\_users | Número de usuários fidelizados que instalaram o app no período selecionado |
   | loyal\_users\_rate | Usuários fidelizados/instalações |
   | cost | Custo total no período selecionado. [Ver limitações](/docs/master-api-user-acquisition-metrics-via-api#limitations). |
   | revenue | Receita vitalícia gerada por usuários que instalaram o app no período selecionado |
   | roi | Retorno do investimento (ROI) em um determinado período de tempo |
   | arpu\_ltv | Receita média por usuário, para usuários que instalaram o app no período selecionado |
   | average\_ecpi | Custo efetivo por instalação (eCPI) em um determinado período. Disponível somente se o custo e as instalações estiverem incluídos na chamada. |
   | uninstalls | Usuários que desinstalaram o app, que inicialmente o instalaram no período selecionado |
   | uninstalls\_rate | Taxa de desinstalação |
   | event\_counter\_[event\_name] | Número de ocorrências de eventos |
   | unique\_users\_[event\_name] | Número de usuários únicos que realizaram o evento |
   | sales\_in\_usd\_[event\_name] | Receita relatada como parte dos eventos registrados |

   </Accordion>

   <div id="retention" />

   <Accordion title="Retenção">

   A retenção é uma métrica que indica quantos usuários existentes estão ativos no seu aplicativo.

   **Atenção:**

   * O número máximo de dias de retenção é 30 dias após a instalação, sendo que D0 é o dia da instalação. Isso significa que o valor [x] não pode exceder 30.
   * Se você solicitar "retention\_day\_1", antes que os dados desse dia estejam disponíveis, a métrica retornada estará relacionada aos usuários que fizeram a instalação no dia anterior. Por exemplo, em 2 de janeiro, você solicita "retention\_day\_1" para usuários que fizeram a instalação em 1 de janeiro. Como a métrica ainda não está disponível, a métrica retornada está relacionada aos usuários que fizeram a instalação em 31 de dezembro.

   | KPI | Descrição |
   | --- | --- |
   | retention\_day\_[x] | Número de usuários retidos no dia X |
   | retention\_rate\_day\_[x] | Taxa de usuários retidos no dia X do total de usuários que instalaram o app |

   </Accordion>

   <div id="activity" />

   <Accordion title="Atividade">

   Atividade no aplicativo durante o período selecionado **Atenção**: os KPIs de atividade incluem dados unificados (UA e retargeting juntos).

   | KPI | Descrição |
   | --- | --- |
   | activity\_average\_dau | Média de usuários ativos diários (DAU) no período selecionado |
   | activity\_average\_mau | Média de usuários ativos mensais no período selecionado (os dados de MAU em determinado dia representam os usuários ativos nos últimos 30 dias) |
   | activity\_average\_dau\_mau\_rate | Taxa média de DAU/MAU |
   | activity\_average\_arpdau | Receita média por usuário diário ativo - a receita média de um determinado dia, obtida de cada usuário |
   | activity\_sessions | Número de sessões realizadas no período selecionado |
   | activity\_revenue | Receita relatada no período selecionado |
   | activity\_event\_counter\_[event\_name] | Número de eventos gerados pelos usuários no período selecionado |
   | activity\_sales\_in\_usd\_[event\_name] | Receita relatada como parte dos eventos relatados no período selecionado |
   | activity\_average\_unique\_users\_[event\_name] | Média de usuários únicos que realizaram determinado evento no período selecionado |

   </Accordion>

   <div id="cohort" />

   <Accordion title="Cohort">

   Os cohorts da AppsFlyer permitem que os anunciantes visualizem e comparem diferentes métricas para vários cohorts em diferentes períodos de tempo.

   **Atenção:**

   * **Erros de arredondamento:** os KPIs de cohort por usuário são calculados usando quatro casas decimais. Isso significa que, se o valor calculado por usuário for &lt; 0,0001, ele será mostrado como 0. Por exemplo, o número de usuários é 100.000 e a receita total é de US$ 9. A receita por usuário é 9/100000=0,00009. Como 0,00009 &lt; 0,0001, o valor mostrado será 0.
   * **Dias de cohort**: o número máximo de dias de cohort é 90 dias após a instalação, em que D0 é o dia da instalação. Assim, o valor do dia [x] deve estar no intervalo de 1 a 90.  **Atenção**: cohort\_day\_0 não é compatível com a Master API, embora seja compatível com o dashboard de Cohort.
   * **Master API vs. Cohort API e** <Anchor target="_blank" href="/marketers/pt/docs/cohort-and-retention-dashboard">**dashboard de Cohort:**</Anchor> os resultados podem variar por conta das diferenças no tratamento de reinstalações e problemas de sincronização.

   **Sessões**

   | KPI | Descrição |
   | --- | --- |
   | cohort\_day\_[x]\_total\_sessions\_per\_user | Cohort dia X - sessões cumulativas por usuário até o dia x (incluindo o dia x) |
   | cohort\_day\_[x]\_sessions\_per\_user | Cohort dia X - sessões no dia x realizadas somente pelo cohort em questão |
   | cohort\_[x]\_days\_total\_sessions\_per\_user | Substitui a especificação de KPIs Cohort\_day\_1\_total\_sessions\_per\_user por Cohort\_day\_x\_total\_sessions\_per\_user na URL.<br /><br />Por exemplo: "cohort\_3\_days\_total\_sessions\_per\_user" na URL produz 3 colunas de relatório:  <br />Cohort\_day\_1\_total\_sessions\_per\_user+ Cohort\_day\_2\_total\_sessions\_per\_user+Cohort\_day\_3\_total\_sessions\_per\_user |

   **Receita**

   | KPI | Descrição |
   | --- | --- |
   | cohort\_day\_[x]\_total\_revenue\_per\_user | Cohort dia X - receita cumulativa por usuário até o dia x (incluindo o dia x) |
   | cohort\_day\_[x]\_revenue\_per\_user | Cohort dia X - ARPU recebido de um determinado cohort no dia x |
   | cohort\_[x]\_days\_total\_revenue\_per\_user | Substitui a especificação de KPIs "Cohort\_day\_1\_total\_revenue\_per\_user" por "Cohort\_day\_x\_total\_revenue\_per\_user".<br /><br />Por exemplo: "cohort\_3\_days\_total\_revenue\_per\_user" na URL produz 3 colunas de relatório:  <br />Cohort\_day\_1\_total\_revenue\_per\_user+ Cohort\_day\_2\_total\_revenue\_per\_user+Cohort\_day\_3\_total\_revenue\_per\_user |
   | cohort\_day\_[x]\_total\_event\_[eventname]\_revenue\_per\_user | Receita acumulada por usuário de acordo com um evento in-app específico para o cohort no dia X |
   | cohort\_day\_[x]\_event\_[eventname]\_revenue\_per\_user | Receita por usuário de acordo com evento in-app específico para o cohort no dia X |

   **Eventos**

   | KPI | Descrição |
   | --- | --- |
   | cohort\_day\_[x]\_total\_event\_[eventname]\_per\_user | Eventos cumulativos por usuário no cohort para o dia X (incluindo dia x) |
   | cohort\_day\_[x]\_event\_[eventname]\_per\_user | Eventos recebidos de um determinado cohort no dia x |
   | cohort\_[x]\_days\_total\_event\_[eventname]\_per\_user | Substitui a especificação de eventos de KPIs por "Cohort\_day\_x\_total\_events\_per\_user".<br /><br />Por exemplo: "cohort\_3\_days\_total\_events\_per\_user" na URL produz 3 colunas de relatório:  <br />Cohort\_day\_1\_total\_events\_per\_user+ Cohort\_day\_2\_total\_events\_per\_user+Cohort\_day\_3\_total\_events\_per\_user |

   </Accordion>

   <div id="protect360" />

   <Accordion title="Protect360">

   **KPIs do Protect360**

   | Descrição | KPI |
   | --- | --- |
   | **Instalações** |  |
   | Total | protect360\_total\_installs |
   | Bloqueadas | blocked\_installs |
   | Bloqueadas (%) | blocked\_installs\_rate |
   | Pós-atribuição | post\_attribution\_installs |
   | Pós-atribuição (%) | post\_attribution\_installs\_rate |
   | Total de instalações fraudulentas | total\_fraudulent\_installs |
   | Instalações fraudulentas (%) | fraudulent\_installs\_rate |
   | **Instalações falsas** |  |
   | Bloqueio em tempo real | real\_time\_fake\_installs |
   | Fraude pós-atribuição | post\_attribution\_fake\_installs |
   | **Hijacking de instalações** |  |
   | Bloqueio em tempo real | real\_time\_hijacked\_installs |
   | Fraude pós-atribuição | post\_attribution\_installs\_hijacked\_installs |
   | **Regras de validação** |  |
   | Instalações bloqueadas | validation\_rules\_blocked\_installs |
   | Atribuição bloqueada | validation\_rules\_blocked\_attribution |
   | **Detalhes do bloqueio de instalações falsas** |  |
   | Lista de exclusão de site IDs bloqueados | blocked\_installs\_siteid\_blacklist |
   | Lista de exclusão de site IDs pós-atribuição | post\_attribution\_installs\_siteid\_blacklist |
   | Bots bloqueados | blocked\_installs\_bots |
   | Bots pós-atribuição | post\_attribution\_installs\_bots |
   | Anomalias comportamentais bloqueadas | blocked\_installs\_behavioral\_anomalies |
   | Anomalias comportamentais pós-atribuição | post\_attribution\_installs\_behavioral\_anomalies |
   | Validação de instalações bloqueadas | blocked\_installs\_install\_validation |
   | **Detalhes do bloqueio de hijacking de instalação** |  |
   | Hijacking de instalações bloqueados | blocked\_installs\_install\_hijacking |
   | Hijacking de instalação pós-atribuição | post\_attribution\_installs\_installs\_hijacking |
   | Anomalias de CTIT bloqueadas | blocked\_installs\_ctit\_anomalies |
   | Anomalias de CTIT pós-atribuição | post\_attribution\_installs\_ctit\_anomalies |
   | Flooding de cliques bloqueados | blocked\_installs\_click\_flood |
   | Flooding de cliques pós-atribuição | post\_attribution\_installs\_click\_flood |
   | **Cliques** |  |
   | Total | protect360\_total\_clicks |
   | Bloqueados | blocked\_clicks |
   | % | blocked\_clicks\_rate |
   | **Eventos in-app** |  |
   | Total | protect360\_total\_in\_apps |
   | Bloqueados | blocked\_in-app-events |
   | % | blocked\_in-app-events\_rate |
   | Indicadores de device farm - novos dispositivos |  |
   | Instalações | install\_fraud\_new\_devices\_total |
   | Instalações (%) | install\_fraud\_new\_devices\_total\_installs\_rate |
   | Usuários fidelizados (%) | install\_fraud\_new\_devices\_total\_loyal\_user\_rate |
   | **Indicadores de device farm - dispositivos LAT** |  |
   | Instalações | install\_fraud\_lat\_devices\_total |
   | Instalações (%) | install\_fraud\_lat\_devices\_total\_installs\_rate |
   | Usuários fidelizados (%) | install\_fraud\_lat\_devices\_total\_loyal\_user\_rate |
   | **Indicadores de flooding de cliques** |  |
   | Taxa de conversão | conversion\_rate |
   | **Indicadores de flooding de cliques - CTIT** |  |
   | Mais de 60 minutos | click\_flood\_over\_1\_hour\_rate |
   | Mais de 5 horas | click\_flood\_over\_5\_hours\_rate |

   </Accordion>

   <div id="calculated-kpis" />

   #### KPIs calculados

   Além dos KPIs descritos anteriormente, você pode adicionar KPIs calculados aos seus relatórios da Master API. Isso permite que você inclua seus próprios relatórios nos relatórios da Master API.

   Você pode inserir qualquer quantidade de objetos de KPI integrados nas fórmulas de KPI. Cada cálculo de objeto de KPI inclui uma chave e um valor. A chave é o nome que você dá ao KPI e o valor é a fórmula do KPI.

   Operadores aritméticos padrão podem ser usados: adição (+) codificada como %2b, subtração (-), multiplicação (*), divisão (/) codificada como %2f.

   As chaves do campo de KPI calculado **devem** começar com "calculated\_kpi\_", seguido por qualquer string válida, como "calculated\_kpi\_purchaserate".

   <div id="example" />

   > 📄 **Exemplo**
   >
   > **Retenção combinada dos primeiros três dias**
   >
   > ```http
   > kpis=installs,loyal_users_rate&calculated_kpi_3days_retention=
   > retention_day_1%2Bretention_day_2%2Bretention_day_3
   > ```
   >
   > **Receita média por impressão**
   >
   > ```http
   > kpis=installs&calculated_kpi_rev_per_impression=revenue%2Fimpression
   > ```
   >
   > **ROI D7 do cohort**
   >
   > ```http
   > kpis=installs,roi,arpu_ltv,cost,revenue&calculated_kpi_roi_day_7=
   > (cohort_day_7_total_revenue_per_user-average_ecpi)%2Faverage_ecpi
   > ```

   </Accordion>

   <div id="filters-optional" />

   <Accordion title="Filtros (opcional)">

   | Parâmetro | Descrição | Exemplo | Obrigatório? |
   | --- | --- | --- | --- |
   | pid | * Usado para selecionar as linhas nas quais as fontes de mídia especificadas são exibidas.<br />* É possível realizar seleção múltipla separada por vírgula. | pid=organic,applovin\_int | Não |
   | c | * Usado para filtrar por nome de campanha.<br />* É possível realizar seleção múltipla separada por vírgula. | c=my\_sample\_campaign | Não |
   | af\_prt | * Usado para filtrar por nome de agência.<br />* É possível realizar seleção múltipla separada por vírgula. | af\_prt=moburst | Não |
   | af\_channel | * Usado para filtrar por nome de canal.<br />* É possível realizar seleção múltipla separada por vírgula. | af\_channel=Instagram | Não |
   | af\_siteid | * Usado para filtrar por publisher ID.<br />* É possível realizar seleção múltipla separada por vírgula. | af\_siteid=12345678 | Não |
   | geo | * Usado para filtrar por país.<br />* É possível realizar seleção múltipla separada por vírgula. | geo=US,DE | Não |

   </Accordion>

   <div id="localization" />

   <Accordion title="Localização">

   A moeda local e o fuso horário específico do aplicativo são definidos na <Anchor target="_blank" href="/marketers/pt/docs/app-settings">página de configurações do aplicativo</Anchor>. A Master API pode extrair dados usando a moeda e o fuso horário padrão do sistema ou usando o fuso horário e a moeda específicos do aplicativo.

   O seguinte se aplica:

   * O uso do fuso horário/moeda específica do aplicativo só será possível se todos os aplicativos tiverem o mesmo fuso horário/moeda. Caso contrário, serão usados UTC e USD. O fuso horário e a moeda são métricas separadas. Isso significa que se a moeda de todos os aplicativos for a mesma, mas os fusos horários não, você poderá usar a moeda específica do aplicativo, mas não o fuso horário específico do aplicativo.
   * Se o fuso horário "preferred" tiver sido alterado no dashboard dentro do intervalo de tempo solicitado, o relatório gerado conterá valores a partir da alteração de fuso horário mais recente.

   Use os parâmetros a seguir para selecionar a configuração específica do aplicativo. **Atenção**: se você não usar os parâmetros "preferred", obterá as configurações padrão, que são USD para moeda e UTC para fuso horário.

   | Parâmetro | Descrição | Exemplo | Obrigatório? |
   | --- | --- | --- | --- |
   | currency | Valores monetários na moeda específica do aplicativo | currency=preferred | Não |
   | timezone | O fuso horário usado aplica o fuso horário específico do aplicativo | timezone=preferred | Não |

   </Accordion>

<div id="additional-information" />

## Informações adicionais

<div id="limitations" />

<Accordion title="Características e limitações">

| Caraterística | Observações |
| --- | --- |
| Dados de custo | <ul><li>Disponibilidade de diferentes dimensões de custo. Ou seja, adsed, at, geo, channel e site ID <Anchor target="_blank" href="/marketers/pt/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">dependem da configuração da ad network</Anchor>.</li><li>Para obter o eCPI: se os dados de custo estiverem disponíveis, inclua as instalações e o custo na chamada.</li><li>Em geral, todas as fontes que usam links da AppsFlyer e possuem o parâmetro de custo nos links (incluindo mídias próprias), são totalmente compatíveis com os dados de custo, independentemente das dimensões solicitadas. Redes de autorrelato, que possuem uma API própria, geralmente são compatíveis com dados de custos, mas incluem apenas algumas das dimensões disponíveis. Por exemplo, o <Anchor target="_blank" href="/marketers/pt/docs/meta-ads-faq#what-are-the-limitations-of-facebook-cost-data-in-master-api">Meta Ads</Anchor> não oferece suporte ao agrupamento por Geo e Channel na mesma chamada. No entanto, é possível agrupá-los separadamente.</li><li>Campanhas que possuem dados de custo, mas não coletaram dados de instalações recentemente (aprox. 7 dias), não estão disponíveis via Master API.</li></ul> |
| Agrupamentos | Agrupamentos específicos estão disponíveis apenas para KPIs de LTV, Atividade ou KPIs de Retenção. A API retorna N/A quando os dados de um KPI específico não estão disponíveis. Por exemplo, a solicitação "detention\_rate\_day\_7" agrupada por "af\_channel" retorna N/A. |
| Dimensões | Para dados de cohort, se uma agência estiver envolvida na atribuição, a fonte de mídia retornada será o nome da agência |
| Máximo de linhas por relatório | 200 mil |
| Nomes de eventos | Atualmente, a Master API não oferece suporte a nomes de eventos que incluam uma barra `/` . Por isso, recomendamos que você evite usar `/` em nomes de eventos. |
| Tempo de processamento | Selecionar mais de um aplicativo aumenta o tempo de processamento e a resposta pode demorar mais. |
| Intervalo de dados | Granularidade diária. |
| Agências | Master API indisponível |
| Ad networks | Master API indisponível |
| Histórico de dados | <ul><li>Dados de LTV: 25 meses (2 anos + 1 mês)</li><li>Dados de cohort (cohort diária): 2 anos</li><li>Dados de atividade: 3 anos</li></ul> |
| Retargeting | <ul><li>Não compatível</li><li>Exceção: os KPIs de atividade para tráfego após 1 de fevereiro de 2025 incluem dados unificados (UA e retargeting juntos).</li></ul> |

</Accordion>

<div data-zendesk-anchors="master-api%E2%80%94user-acquisition-metrics-via-api=master-api--m%C3%A9tricas-de-aquisi%C3%A7%C3%A3o-de-usu%C3%A1rios-via-api h_01JJVMXKACJ2V4YZFGYXVB8FQF=master-api--m%C3%A9tricas-de-aquisi%C3%A7%C3%A3o-de-usu%C3%A1rios-via-api h_01JJVMXKACZDXPQG4271HFYWCE=api-parameters h_01JJVMXKAEXMKQQRT0RT6N8P74=groupings h_01JJVMXKAEHM0871GBQHZENRXA=kpis h_01JK2ZEH32Y92Y553540XDYZFA=ltv h_01JK2ZEH32A08EEDZEWFSX3ZFS=retention h_01JK2ZEH3219694E4PFPZ8ZXZF=activity h_01JK2ZEH32NCWZWKTDS0J6DFS2=cohort h_01JK2ZEH32Q7B6RCQYXNHM8KGK=protect360 calculated-kpis=kpis-calculados h_01JJVMXKAFW1TEE35GK9B20TRP=kpis-calculados h_01JJVMXKAFZDPNXKAZCBQ27DBD=exemplo h_01JJVMXKAFWA4D47MH7VSXKN14=filters-optional h_01JJVMXKAFSBXJ9EJJ16BF8H7Q=localization additional-information=informa%C3%A7%C3%B5es-adicionais h_01JJVMXKAFFW2G3N7188DHYCB8=informa%C3%A7%C3%B5es-adicionais h_01JJVMXKAF25YX092NE9DV9862=limitations" />
