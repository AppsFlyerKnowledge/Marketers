---
title: Tabela Pivot — métricas do usuário
metadata:
  keywords:
    - Pivot
    - Advertisers
    - 透视表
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
  created_at: '2017-03-16T13:11:23Z'
  edited_at: '2026-11-18T01:00:28Z'
  id: 115001421846
  locale: pt
  section: Analytics and aggregate reporting/APIs
  section_id: 6550976670225
  url: https://support.appsflyer.com/hc/pt/articles/115001421846
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Visão geral**: veja diferentes métricas do usuário — LTV, atividade, Protect360 e retenção. Baixe os resultados em arquivos CSV para ingestão nos seus sistemas de BI. O Pivot é compatível com vários aplicativos em um único query. Use-o para gerar chamadas de Master API.

<div id="about-pivot-reports-page" />

## Sobre a página de relatórios Pivot

Usando o Pivot, você gera relatórios personalizados contendo métricas de aquisição de usuários. O Pivot possui vários relatórios predefinidos que podem ser usados como base para criar relatórios personalizados. Os relatórios criados por um determinado usuário estão disponíveis para todos os usuários.

Veja abaixo quais relatórios predefinidos estão disponíveis:

* Fonte de mídia por data
* Hierarquia completa
* Análise de custos

**Atenção:** para que os dados da campanha possam ser visualizados nas tabelas Pivot, as campanhas devem conter instalações.

<div id="pivot-procedures" />

## Procedimentos do Pivot

Crie e modifique tabelas pivot na interface do usuário, seguindo os procedimentos abaixo.

**Para usar o Pivot** :

* Na AppsFlyer, no menu lateral, selecione **Analisar** > **Pivot**.  
  A lista de relatórios disponíveis é exibida.

<div id="pivot-page-controls-and-options" />

<Accordion title="Página do Pivot — controles e opções">

<Table>
  <thead>
    <tr>
      <th>
        Coluna/opção
      </th>
      <th>
        Descrição
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Nome
      </td>
      <td>
        Selecione um nome de relatório para visualizar a tabela Pivot associada.
      </td>
    </tr>
    <tr>
      <td>
        Clique na coluna
      </td>
      <td>
        Algumas colunas, conforme indicado na interface, são organizadas ao clicar no nome da coluna.
      </td>
    </tr>
    <tr>
      <td>
        Última modificação
      </td>
      <td>
        A última vez em que a estrutura do relatório foi modificada.
      </td>
    </tr>
    <tr>
      <td>
        Modificado por
      </td>
      <td>
        Nome do usuário que modificou a tabela Pivot.
      </td>
    </tr>
    <tr>
      <td>
        Nome do aplicativo
      </td>
      <td>
        * Se um app foi incluído: o nome do aplicativo
        * Se vários apps foram incluídos: o número de aplicativos
      </td>
    </tr>
    <tr>
      <td>
        Ações
      </td>
      <td>
        | Ação | Observações |
        | --- | --- |
        | Duplicar | Copie um relatório Pivot existente. |
        | Renomear | Altere o nome do relatório. |
        | Ver histórico | Veja quem configurou a estrutura do relatório, o que foi feito e quando. |
        | Copiar link da Master API | Gere um URL para extrair os dados por meio da <Anchor target="_blank" href="/marketers/pt/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor>. Para usar a Master API, você precisa obter o <Anchor target="_blank" href="/marketers/pt/docs/managing-appsflyer-tokens">token da API</Anchor> (permissões de administrador necessárias) para usar no header de autenticação. |
        | Excluir | Exclua o Pivot selecionado. |
      </td>
    </tr>
  </tbody>
</Table>

</Accordion>

<div id="add-a-pivot-report" />

<Accordion title="Adicionar um relatório Pivot">

**Para adicionar um relatório Pivot**:

1. Clique em **Adicionar Pivot.**  
   A janela "Novo Pivot" é aberta.
2. Insira o nome da tabela Pivot.
3. Clique em **Enviar**.  
   A janela "Adicionar tabela Pivot" é aberta.
4. Selecione aplicativos, dimensões e métricas. Defina configurações de filtros e valores a serem exibidos.

| Seção | Descrição |
| --- | --- |
| Aplicativos | Selecione 1 ou mais aplicativos para incluir na tabela Pivot. |
| Dimensões | <Image alt="" src="https://files.readme.io/9b0fda106b5de3401a71ceaeb45bac5cc4215b164e263a1422bf6097a9320553-360002246845.png" width="221px" /><br /><br />Use dimensões para agrupar, estruturar e organizar seus relatórios Pivot.<br /><br />**Para selecionar dimensões**:<ol><li>Clique em **Dimensões.**</li><li>Selecione uma dimensão e arraste-a para uma seção. As dimensões afetam:<ul><li>**Linhas**: as dimensões colocadas nas linhas determinam a hierarquia "agrupar por".</li><li>**Colunas**: as dimensões colocadas em colunas multiplicam todo o resultado da tabela de acordo com os valores da dimensão.</li></ul></li></ol> |
| KPIs | <Image alt="" src="https://files.readme.io/6b210b1bdc38ee96ef8b73dcacbac3389b914aaef76a680604e41d4becbad807-360000640109.png" width="294px" /><br /><br />Os KPIs são agrupados por tipo, da seguinte forma:<ul><li>LTV</li><li><Anchor target="_blank" href="/marketers/pt/docs/activity-dashboard#especificações-e-limitações">Atividade</Anchor></li><li>Retenção: dia em que ocorreu a retenção, taxa de retenção. **Atenção:** role a tela para baixo para selecionar taxas de retenção e Protect360 (para contas que possuem o Protect360 ativado.)</li><li><Anchor target="_blank" href="/marketers/pt/docs/master-api-user-acquisition-metrics-via-api#kpis">Sobre as métricas.</Anchor></li></ul>Na maior parte dos casos, você deve inserir KPIs na seção de valor. Se necessário, os KPIs podem ser usados como uma dimensão.<br /><br />Arraste e solte o KPI para a seção relevante. |
| Valores | Para cada KPI, defina o método de cálculo selecionando um operador:<ul><li>Soma</li><li>Contagem</li><li>Máx</li><li>Mín</li><li>Taxa</li><li>Média</li></ul> |
| Filtros | Aplique os filtros necessários na seção de filtros. Configure como os filtros são definidos:<ul><li>Texto</li><li>Seleção múltipla</li></ul> |

</Accordion>

<div id="view-a-pivot-report" />

<Accordion title="Visualizar um relatório Pivot">

<Image align="center" alt="" src="https://files.readme.io/cb549ba9b17e75f05d723cdb56335232dd40c419ebfe7ecad08b80a71be46296-360002246865.png" />

**Para visualizar um relatório Pivot**:

* Na página do Pivot, selecione um relatório para exibi-lo.
* Opções de exibição de relatório:

| Seção | Descrição |
| --- | --- |
| (1) Dimensões selecionadas | A primeira coluna contém as dimensões selecionadas para os agrupamentos do relatório. As dimensões são agrupadas de acordo com a ordem na página de edição do Pivot. No exemplo acima, a dimensão principal é o nome do aplicativo, seguido pela fonte de mídia e, por fim, a data de instalação. |
| (2) Métricas | As colunas restantes representam os KPIs selecionados como **valores** na página de edição do Pivot. No exemplo acima, o primeiro KPI são as impressões, seguidas de cliques, instalações etc. |
| (3) Filtros | Os filtros definidos para o relatório aparecem aqui. Você pode digitar um filtro ou selecionar vários itens nas caixas suspensas.<br /><br />**![](https://files.readme.io/e7f16a6e848b8e9f6942615dd14257b3c0e358cefabbdcfe86c498612fcaae26-115004149786.png)** |
| (4) Data selecionada | Use o seletor de data para refinar sua busca para datas específicas. Você pode selecionar um período personalizado ou usar um dos botões de período predefinido. |
| (5) Ações | Você pode acessar as mesmas ações disponíveis na [lista de relatórios Pivot](/docs/pivot-table-user-metrics#view-a-pivot-report). |

</Accordion>

<div id="traits-and-limitations" />

## Características e limitações

<div id="traits-and-limitations::e6883df" />

<Accordion title="Características e limitações">

| Caraterística | Observações |
| --- | --- |
| Acesso da ad network ao relatório | Não |
| Acesso de agência | Não |
| Transparência das agências | Sim |
| Fuso horário específico do aplicativo | Sim<br /><br />Exceção: em todos os casos a seguir, a AppsFlyer ignora o fuso horário específico do aplicativo e usa UTC +0 como fuso horário padrão:<ul><li>O relatório contém dados de vários aplicativos, e os aplicativos têm fusos horários diferentes.</li><li>Todos os aplicativos têm o mesmo fuso horário, mas o fuso de pelo menos um dos apps foi alterado durante o período de coleta do relatório de Cohort. Para determinar o período utilizado para o relatório:<ul><li>Data inicial: a primeira data no período da conversão.</li><li>Data final: é calculada somando o número de dias da exibição até a última data no período da conversão. Exemplo: última data - 1 de janeiro de 2019. Duração do relatório: 30 dias. Data final: 31 de janeiro de 2019.</li></ul></li></ul> |
| Moeda específica do app | Os resultados sempre retornam em USD. |
| Dados orgânicos | Inclusos |
| Dados não orgânicos | Inclusos |
| Atualização dos dados | Diária. A atualização dos dados é equivalente à da <Anchor target="_blank" href="/marketers/pt/docs/master-api-user-acquisition-metrics-via-api">Master API</Anchor>. |
| Acesso do usuário à conta | Sim |
| Receita de retargeting | Incluso |
| Mudanças no nome da campanha | O Pivot não alinha o custo do nome da campanha ao nome da campanha relatado por último. Isso significa que cada nome de campanha usado terá um custo específico associado a ele. |
| Dados de retargeting | <ul><li>Em geral, use <Anchor target="_blank" href="/marketers/pt/docs/cohort-and-retention-dashboard">Cohort</Anchor> para ver os dados de retargeting.</li><li>KPIs de atividade para tráfego após 1 de fevereiro de 2025 incluem dados unificados (UA e retargeting juntos).</li></ul> |
| Dados de custo | A AppsFlyer obtém dados de custo principalmente por meio da Cost API. Os dados são fornecidos pelos parceiros integrados. <Anchor target="_blank" href="/marketers/pt/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">Lista de dimensões por parceiro integrado.</Anchor> |
| Taxa de retenção | Para acessar a taxa de retenção, inclua as instalações no relatório. |
| Máximo de linhas por relatório | 200 mil |
| Histórico de dados | <ul><li>Dados de LTV: 25 meses (2 anos + 1 mês)</li><li>Dados de atividade: 3 anos</li></ul> |
| DAU médio e MAU médio | Ao usar DAU médio ou MAU médio com a agregação Soma em qualquer agrupamento (por exemplo, canal de mídia ou campanha), os totais podem incluir contagens de usuários duplicadas. Isso ocorre quando um usuário realiza tanto uma instalação quanto um reengajamento no período selecionado, fazendo com que ele apareça em vários agrupamentos. |

</Accordion>

<div data-zendesk-anchors="pivot-reports-page=sobre-a-p%C3%A1gina-de-relat%C3%B3rios-pivot h_01HJR8389QPFKR9X6V52N7PHMM=sobre-a-p%C3%A1gina-de-relat%C3%B3rios-pivot pivot-procedures=procedimentos-do-pivot h_01HJR8389QPNRX8Y26VQWN0ZXP=procedimentos-do-pivot pivot-page%E2%80%94controls-and-options=pivot-page-controls-and-options h_01HJR8389QDDWR8ZKCSDZGVAGP=pivot-page-controls-and-options h_01HJR8389R2C1E42JN9NFMS4CJ=add-a-pivot-report h_01HJR8389SQ40HZ8EXQME4807S=view-a-pivot-report traits-and-limitations=caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es h_01HJR8389SPJZG6AYGABB17V1N=caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es h_01HJR8389S19TVMVR60ZYAJMAA=traits-and-limitations::e6883df" />
