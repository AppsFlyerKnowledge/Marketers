---
title: Incorporando taxas de agência aos custos de campanha
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Premium
    - Xpend
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - Agencies
    - ROI360
  created_at: '2021-06-03T13:53:23Z'
  edited_at: '2026-11-17T03:24:30Z'
  id: 4402103019665
  locale: pt
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/pt/articles/4402103019665
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Resumo:** As regras para taxas de agência fazem parte do recurso premium do ROI360 da AppsFlyer. Com elas, é possível que os anunciantes adicionem percentuais de taxas cobradas pelas agências sobre o tráfego, bem como visualizar o custo total da campanha.

<div id="overview" />

## Visão geral

As regras para taxas de agência são definidas pelo anunciante (com privilégios de administrador da conta AppsFlyer) no builder de regras. Com condições personalizadas, é possível adicionar percentuais de taxa aos custos de campanha das agências para aplicativos específicos e/ou canais de mídia.

O ROI360 usa essa regra para calcular o custo total do anúncio com a taxa, baseado na API da ad network e no custo do link de atribuição. O cálculo se aplica a todos os níveis de granularidade (campanha, conjunto de anúncios, etc.). Os resultados são exibidos nos seus dashboards, relatórios e no Cost ETL; não nos dashboards e relatórios da agência ou da ad network. **Observação**: os relatórios do Cost ETL têm <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports#file-fields">campos adicionais para taxas de agência</Anchor>.

As regras para agências ajudam os anunciantes a:

* Entender o custo real das suas campanhas de anúncios
* Economizar tempo e esforço manual para gerar relatórios sobre dados de custo
* Gerenciar a performance de agências
* Analisar com precisão os dados de custo históricos

<div id="procedures" />

## Procedimentos

Consulte as seções a seguir para ver instruções sobre como visualizar, adicionar, editar e excluir regras. Todos os procedimentos exigem privilégios de administrador da AppsFlyer.

<div id="view-rule-list" />

<Accordion title="Ver lista de regras">

**![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) Para visualizar todas as regras para taxas de agência criadas na sua conta**:

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **Controle de custo**.  
   A tela de controle de custo exibe a lista de regras para agências. As regras são categorizadas nos seguintes status possíveis:
   * **Ativa:** a regra deve ter uma data de início igual ou anterior à data atual e já ter calculado os dados de taxas pelo menos uma vez.
   * **Inativa:** a data de término da regra está no passado (ou seja, antes do dia de hoje).
   * **Agendada:** ainda há dados que aguardam processamento. Depois de criar uma regra ou editar data/preço, a regra fica com o status "Agendada" até ser processada e, em seguida, muda para "Ativa" ou "Inativa".
   * **Falha:** não é possível calcular a regra por motivos técnicos.
2. Filtre as regras na lista usando as opções de filtro: parceiro, aplicativo e canal de mídia.

</Accordion>

<div id="add-rule" />

<Accordion title="Adicionar regra">

A interface do builder de regras foi projetada para a criação de regras interativas. **Dica!** Conheça e experimente o builder de regras antes de ler este artigo em detalhes.

**Para adicionar uma nova regra**:

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **Controle de custo**.
2. Clique em + **Adicionar regra para taxas de agência**.  
   A tela da regra para taxas de agência é exibida.
3. Selecione um parceiro (agência).
4. Escolha um ou mais aplicativos ou selecione **Todos os aplicativos**. Se você selecionar **Todos os aplicativos**, a regra será aplicada a todos os seus aplicativos, incluindo aqueles adicionados à sua conta no futuro.
5. Selecione um ou mais canais de mídia ou marque "Todos os canais de mídia". Se você marcar "Todos os canais de mídia", a regra se aplica a todos os canais de mídia, incluindo aqueles adicionados no futuro.
   * Se a agência com a qual você trabalha não agir com transparência, a opção **Todos os canais de mídia** será selecionada por padrão e você não poderá selecionar um canal de mídia específico.
   * Se o aplicativo selecionado não oferecer transparência, o menu suspenso de origem de mídia permanecerá desabilitado. A exceção ocorre quando o aplicativo selecionado inclui Meta Ads ou X Ads, pois são sempre transparentes.
6. Insira uma data de início.
7. [Opcional] Insira uma data de término.
8. Insira o percentual de taxas de agência. Pode ser um número entre 100 e -100 (para refletir descontos ou reembolsos concedidos pela agência).
9. Clique em **Criar regra**.

<div id="note" />

> 📘 **Observação**
>
> Os erros a seguir podem impedir a criação da sua regra:
>
> * Um campo obrigatório não foi preenchido. Para resolver, verifique se todos os campos obrigatórios foram preenchidos.
> * A lógica da regra entra em conflito com uma regra existente. Para resolver, altere o aplicativo ou o canal de mídia.

</Accordion>

<div id="edit-duplicate-or-delete-a-rule" />

<Accordion title="Editar, duplicar ou excluir uma regra">

**Considerações:**

Ao editar ou excluir uma regra, os dados calculados anteriormente (de até 90 dias retroativos) são substituídos:

* No caso de uma regra editada, o custo total reflete o percentual atualizado da taxa de agência.
* No caso de uma regra excluída, a taxa de agência é removida do custo total.

**Para editar, duplicar ou excluir uma regra**:

1. Na [lista de regras](/docs/incorporate-agency-fees-into-campaign-costs#view-rule-list), passe o cursor sobre a regra que você deseja editar, duplicar ou excluir.
2. Clique no **Menu** ⋮ no lado direito.
3. Selecione a ação que você deseja realizar.

<div id="note-1" />

> 📘 **Observação**
>
> A agência e a data de início de uma regra não podem ser editadas após sua criação. Se você precisar alterá-las, exclua a configuração antiga e crie uma nova regra.

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="Características e limitações">

| Caraterística | Observações |
| --- | --- |
| Agências e ad networks | Agências e ad networks não podem visualizar regras nem consultar, em seus dashboards e relatórios, o custo total dos anúncios, incluindo as taxas de agência. |
| Atualização de dados | <Anchor target="_blank" href="/marketers/pt/docs/about-data-freshness-and-timezone-support#intraday-during-the-day">Intradiária</Anchor>. Os cálculos iniciais podem levar até 5 horas para serem exibidos. |
| Histórico de dados | As regras podem ser criadas e aplicadas a dados de até 90 dias retroativos. |
| Frequência do processamento de regras | Novas regras para taxas de agência são processadas a cada **4 horas**. Isso significa que uma regra pode levar até **4 horas** para ser aplicada. |

Características e limitações

</Accordion>

<div data-zendesk-anchors="overview=vis%C3%A3o-geral h_01HFV23CD24HQVC82NNNBDKFRH=vis%C3%A3o-geral procedures=procedimentos h_01HFV23CD38RXRT59DNGZAADV1=procedimentos h_01HFV23CD3F5ZPT4D3X8PHJS4T=view-rule-list h_01HFV23CD3MZSZDKTH8CZAY954=add-rule h_01HFV23CD3W6J9QSPHBV9NE19S=observa%C3%A7%C3%A3o h_01HFV23CD3SHHR1HRK6DX4QCET=edit-duplicate-or-delete-a-rule h_01HFV23CD3QH6X0WJEAFTMXNMD=observa%C3%A7%C3%A3o-1 h_01HFV23CD3E486GBA5XBSN41RA=traits-and-limitations" />
