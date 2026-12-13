---
title: Relatórios Creative Optimization ETL
metadata:
  keywords:
    - Premium
    - Marketers
    - Creative Optimization
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-omer-katzburg
    - Marketers
    - Creative Optimization
  created_at: '2023-10-10T14:33:17Z'
  edited_at: '2026-12-01T01:33:27Z'
  id: 19253873174801
  locale: pt
  section: Creative Optimization
  section_id: 4419063475217
  url: https://support.appsflyer.com/hc/pt/articles/19253873174801
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Em resumo:** o Creative Optimization ETL transfere diariamente seus dados de performance de criativos para o armazenamento em nuvem, permitindo que eles sejam enviados diretamente para seus sistemas de business intelligence (BI) sem necessidade de exportações manuais. Escolha entre o **Standard Creative ETL**, que oferece uma estrutura fixa de relatório, e o **Custom Creative ETL**, que permite que você escolha quais dimensões, métricas e eventos devem ser incluídos.

<div id="about-creative-optimization-etl-reporting" />

## Sobre o Creative Optimization ETL

O Creative Optimization ETL transfere automaticamente dados de performance de criativos para o seu armazenamento em nuvem, disponibilizando-os para carregamento programático nos seus sistemas de BI. Duas opções estão disponíveis, a depender das suas necessidades e do seu plano de assinatura.

O **Standard Creative ETL** é configurado pelo Data Locker e entrega um relatório diário fixo com as principais dimensões de criativos e métricas de performance. Ele está disponível para todos os clientes que usam a Otimização de criativos.

O **Custom Creative ETL** oferece controle total sobre o esquema do seu relatório (as dimensões, métricas e eventos que compõem o seu relatório e a ordem em que aparecem). Configure seu esquema diretamente na interface do Creative ETL, selecionando exatamente as dimensões, métricas, dimensões de IA e eventos in-app de que você precisa, incluindo análises por retargeting e atribuição unificada. Ele está disponível para assinantes do plano premium da Otimização de criativos.

<div id="standard-creative-etl" />

<Accordion title="Standard Creative ETL">

O Creative Optimization ETL fornece aos analistas de dados todas as informações necessárias para a análise da performance de criativos. Isso é feito através do carregamento automático dos relatórios para o seu armazenamento em nuvem, permitindo o envio programático aos seus sistemas de BI.

A solução fornece relatórios completos de performance a nível de asset, incluindo os principais indicadores de performance (KPIs), KPIs de topo e fundo de funil, dados de atribuição e dados de assets.

O Creative Optimization ETL utiliza o Data Locker para enviar dados de relatórios da Otimização de criativos para o seu armazenamento em nuvem. Você pode selecionar vários destinos de armazenamento, como um bucket de propriedade da AppsFlyer na Amazon Web Services (AWS) ou seu próprio armazenamento na AWS, GCS, Yandex, BigQuery, Snowflake e mais. O Data Locker é compatível com vários destinos, o que significa que você pode enviar todos os dados para um ou mais destinos, enviar dados específicos para locais específicos ou personalizar a entrega de dados de acordo com as suas necessidades.

<div id="note" />

> 📘 **Atenção**
>
> O Standard Creative ETL tem um esquema fixo e não oferece suporte a eventos in-app, dimensões de IA nem análises detalhadas unificadas/de retargeting. Para um esquema totalmente personalizável, consulte [Custom Creative ETL](#custom-creative-etl) abaixo.

<div id="get-started" />

#### Primeiros passos

Veja como configurar o Data Locker para relatórios de otimização de criativos.

**Pré-requisito**

* Assinatura premium da Otimização de criativos (para mais informações, entre em contato com seu customer success manager da AppsFlyer)

**Para configurar o Data Locker:**

1. Siga <Anchor target="_blank" href="/marketers/pt/docs/data-locker-cloud-service-setup">as instruções de configuração do Data Locker</Anchor>.
2. Ao configurar, selecione **Otimização de criativos** (abaixo de **Selecionar relatórios**).

<div id="edit-data-locker-configuration" />

#### Editar configuração do Data Locker

Saiba como editar sua configuração existente do Data Locker para adicionar relatórios da Otimização de criativos.

**Para adicionar relatórios:**

1. Na AppsFlyer, vá para **Exportar** > **Data Locker**.
2. Em **Selecionar relatórios**, escolha **Otimização de criativos**.

<div id="data-freshness" />

#### Atualização dos dados

Depois de configurado, o relatório de Otimização de criativos é enviado para o Data Locker uma vez por dia. Cada entrega inclui dados dos últimos 30 dias, transmitidos diariamente em UTC+12. O horário local exato depende do seu fuso horário:

* Nova York: UTC+12 − 5 = 7:00 AM
* Berlim: UTC+12 + 1 = 1:00 PM
* Xangai: UTC+12 + 8 = 8:00 PM

<div id="available-data" />

#### Dados disponíveis

Veja abaixo quais dados da Otimização de criativos estão disponíveis no Data Locker.

| Campo | Tipo |
| --- | --- |
| date | String |
| asset\_link | String |
| creative | String |
| media\_source | String |
| campaign | String |
| campaign\_id | String |
| ad | String |
| ad\_id | String |
| adset | String |
| adset\_id | String |
| app\_name | String |
| app\_id | String |
| creative\_first\_seen | String |
| creative\_age | String |
| creative\_type | String |
| duration | String |
| end\_card\_type | String |
| geo | String |
| platform | String |
| orientation | String |
| resolution | String |
| impressions | String |
| clicks | String |
| installs | String |
| ctr | String |
| cvr | String |
| ipm | String |
| cost | String |
| ecpi | String |
| reattributions | String |
| reengagements | String |
| cpm | String |
| roas\_d1 | String |
| roas\_d7 | String |
| roas\_d14 | String |
| roas\_d30 | String |
| roas\_d60 | String |
| roas\_d90 | String |
| retention\_d1 | String |
| retention\_d7 | String |
| retention\_d14 | String |
| retention\_d30 | String |
| retention\_d60 | String |
| retention\_d90 | String |
| revenue\_d1 | String |
| revenue\_d7 | String |
| revenue\_d14 | String |
| revenue\_d30 | String |
| revenue\_d60 | String |
| revenue\_d90 | String |
| partner\_cpm | String |
| partner\_ctr | String |
| partner\_cvr | String |
| partner\_clicks | String |
| partner\_cost | String |
| partner\_ipm | String |
| partner\_impressions | String |
| partner\_installs | String |
| partner\_ecpi | String |

Veja as <Anchor target="_blank" href="/marketers/pt/docs/creative-optimization-guide#standard-metrics-and-dimensions">definições das métricas padrão e métricas exclusivas na Otimização de criativos</Anchor>.

<div id="note-1" />

> 📘 **Atenção**
>
> Quando um anúncio não tem prévia disponível, as colunas `asset_link` e `creative` não são preenchidas.

Os dados a seguir **não** estão disponíveis no Standard Creative ETL:

* Dimensão personalizada
* Métricas personalizadas
* Eventos in-app
* Dados de IA (elementos e cenas)
* Dados de retargeting

</Accordion>

<div id="custom-creative-etl" />

<Accordion title="Custom Creative ETL">

O Custom Creative ETL oferece total controle sobre o esquema do seu relatório. Você configura relatórios diretamente na interface do Creative ETL, escolhendo dimensões, métricas, dimensões de IA, análises por tipo de atribuição e eventos in-app. Os dados são enviados diariamente ao destino configurado no Data Locker.

Ao contrário do esquema fixo do Standard Creative ETL, o Custom Creative ETL permite que você crie relatórios personalizados:

* **Dados completos de eventos in-app**: até 30 eventos in-app por relatório, com submétricas de contagem de eventos, usuários únicos, receita e custo por ação (CPA).
* **Análise por tipo de atribuição**: relatórios de aquisição de usuários, retargeting ou uma visualização unificada que combina ambos.
* **Dimensões de IA**: tags de criativos gerados por IA (auto-tags e dimensões personalizadas) junto com dados de performance padrão.
* **Configuração self-serve**: crie, edite e gerencie relatórios diretamente na interface do Creative ETL, sem necessidade de configuração de backend e sem exigir a ação do customer success manager.

<div id="before-you-begin" />

#### Antes de começar

Antes de configurar o Custom Creative ETL, verifique se os itens a seguir já estão funcionando:

* **Assinatura premium da Otimização de criativos.** O Custom Creative ETL está disponível exclusivamente no plano premium. Entre em contato com seu representante da AppsFlyer para confirmar sua assinatura.
* **Permissões de administrador.** Somente usuários administradores podem criar, editar ou excluir configurações de relatórios de ETL.
* **Destino no Data Locker.** O Custom Creative ETL entrega dados a uma conexão do Data Locker. Você deve ter pelo menos uma conexão já configurada ou criar uma durante a configuração do relatório (consulte a etapa 1 abaixo). Os destinos compatíveis incluem AWS S3, GCS, BigQuery, Snowflake, Azure Blob [beta] e Yandex [beta]. Veja <Anchor target="_blank" href="/marketers/pt/docs/data-locker-cloud-service-setup">como configurar a conexão com o Data Locker</Anchor>.

<div id="set-up-custom-creative-etl" />

#### Configure o Custom Creative ETL

A configuração do Custom Creative ETL é um processo de três etapas: 1. configurar o destino dos dados; 2. definir os detalhes do relatório e 3. selecionar o esquema (as colunas que aparecem na entrega do relatório).

**Para configurar o Custom Creative ETL:**

1. Na AppsFlyer, vá para **Exportar** > **Data Locker**.
2. Clique em **Criar relatório**.

<div id="step-1---destination" />

##### Etapa 1 - Destino

Selecione ou configure a conexão do Data Locker para a qual o seu relatório será enviado.

3. No menu suspenso **Conexões do Data Locker**, selecione uma conexão existente.
   * Se você ainda não tiver uma conexão, clique em **+ Nova conexão no Data Locker**. Isso abre a página de configuração do Data Locker. Depois de criar uma conexão, volte para o Creative ETL e selecione-a no menu suspenso.
   * Você pode selecionar várias conexões se quiser que o mesmo relatório seja entregue a mais de um destino.
4. Clique em **próximo**.

<div id="step-2---details" />

##### Etapa 2 - Detalhes

Defina o nome e o tipo de relatório.

5. Digite um **nome para o relatório**. Esse nome o identifica na lista de relatórios e não pode ser alterado depois de salvo.

   <div id="note-2" />

   > 📘 **Atenção**
   >
   > Use apenas letras, números e sublinhados. O nome deve ter entre 2 e 80 caracteres.

6. Selecione um **tipo de relatório**:

| Tipo de relatório | Descrição |
| --- | --- |
| Aquisição de usuários | Instalações de novos usuários atribuídas a mídias pagas |
| Retargeting | Atividade de reengajamento e reatribuição |
| Unificado | Visualização combinada de aquisição de usuários e retargeting em um único relatório |

7. Clique em **próximo**.

<div id="step-3---schema" />

##### Etapa 3 - Esquema

Selecione as dimensões, métricas, dimensões de IA e eventos in-app que devem fazer parte do seu relatório.

<div id="what-is-a-schema" />

> 📘 **O que é um esquema?**
>
> Um esquema define as colunas do seu relatório, quais dimensões (atributos como campanha, geo ou tipo de criativo) e quais métricas (números de performance, como instalações, CTR ou ROAS) devem ser incluídas e em que ordem. A ordem em que você seleciona os campos na interface do usuário determina a ordem das colunas no arquivo final.

9. Em **Dimensões**, selecione as dimensões de criativo e campanha que serão incluídas.

   <div id="note-3" />

   > 📘 **Atenção**
   >
   > Os campos **Event date** (data de atribuição do evento), **App ID**, **Creative** e **Asset link** são obrigatórios e não podem ser removidos. Dois campos adicionais, `dt` (data da partição) e `version` (versão da execução para cenários de backfill), são sempre incluídos em todos os relatórios, mas ficam ocultos na interface.

10. Em **Dimensões de IA**, selecione os campos de auto-tag ou de dimensão personalizada que serão incluídos. Esses campos são gerados pelo pipeline de análise de criativos de IA da AppsFlyer.

    > 📘 **Atenção**
    >
    > As dimensões de IA são preenchidas apenas para criativos que foram processados pelo pipeline de tags de IA. Pode haver um atraso até que as tags de IA fiquem disponíveis para criativos enviados recentemente.

11. Em **Métricas**, selecione os KPIs de performance que serão incluídos.
12. Em **Eventos in-app**, selecione os eventos a serem incluídos. Cada evento selecionado inclui automaticamente quatro submétricas no relatório final: contagem de eventos, usuários únicos, receita e CPA.

    <div id="important" />

    > 🚧 **Importante!**
    >
    > Você pode incluir no máximo **30 eventos in-app** por relatório.

13. Clique em **Salvar** para ativar o relatório.

O relatório agora está configurado. A primeira entrega ocorrerá na próxima execução diária.

<div id="edit-an-existing-report" />

#### Editar um relatório existente

Você pode modificar um relatório existente do Custom Creative ETL, incluindo seu esquema, tipo de relatório e conexão de dados. Não é possível alterar o nome do relatório depois que ele é salvo.

**Para editar um relatório:**

1. Na AppsFlyer, vá para **Exportar** > **Data Locker**.
2. Na lista de relatórios, clique no ícone **Editar** (lápis) no relatório que você deseja modificar.
3. Faça alterações nas três etapas de configuração.
4. Clique em **Salvar alterações**.

<div id="note-5" />

> 📘 **Atenção**
>
> As alterações no esquema se aplicam apenas às execuções futuras do relatório. Os arquivos entregues anteriormente não são atualizados retroativamente.
>
> As dimensões **Event date**, **App ID**, **Asset link** e **Creative** são obrigatórias e não podem ser removidas.

Você também pode **duplicar** ou **excluir** um relatório usando os ícones de ação em cada linha.

<div id="important-1" />

> 🚧 **Importante!**
>
> Excluir um relatório remove permanentemente sua configuração e todo o histórico de execuções associado. Essa ação não pode ser desfeita.

<div id="report-management" />

#### Gestão de relatórios

A página Creative ETL lista todos os relatórios personalizados do Custom Creative ETL configurados na sua conta. Para cada relatório, você pode ver o nome e tipo de relatório, além do timestamp da última entrega bem-sucedida.

As seguintes ações estão disponíveis nos ícones de ação em cada linha de relatório:

* **Visualizar** (ícone de olho): abre uma visualização somente de leitura da configuração completa do relatório.
* **Editar** (ícone de lápis): abre o relatório no modo de edição.
* **Duplicar** (ícone de cópia): cria uma cópia da configuração do relatório.
* **Excluir** (ícone de lixeira): remove permanentemente o relatório e o histórico de execuções.

<div id="note-6" />

> 📘 **Atenção**
>
> Cada conta pode ter no máximo **5 relatórios ativos de Custom Creative ETL**.

Se você tiver um relatório Standard Creative ETL configurado via Data Locker, um banner de notificação aparecerá na parte superior da página do Creative ETL. Ao clicar, você será direcionado ao Data Locker, onde o relatório padrão é configurado.

<div id="data-delivery" />

#### Entrega de dados

**Cronograma**

Os relatórios de Custom Creative ETL são entregues uma vez por dia. Para monitorar o status, verifique o timestamp de **Última execução bem-sucedida** na lista de relatórios do Creative ETL.

**Janela de lookback**

Cada entrega diária inclui dados de uma janela de lookback de 30 dias. Cada arquivo reflete a janela completa, não apenas o dia mais recente. Ao carregar dados no seu sistema de BI, evite acrescentar apenas as linhas do dia mais recente e substitua os dados de todas as datas na janela de entrega.

**Estrutura de pastas**

Os arquivos de dados são organizados na sua pasta de entrega com base na configuração escolhida na conexão do Data Locker:

* **Unificado (padrão):** Todos os aplicativos são incluídos em arquivos de dados unificados. Use o campo `app_id` a nível de linha para distinguir os aplicativos para o consumo de dados.
* **Por aplicativo:** Os dados são organizados em subpastas, uma por aplicativo.

Consulte <Anchor target="_blank" href="/marketers/pt/docs/data-locker-for-marketers#app-segregation">segregação por aplicativo no Data Locker</Anchor> para saber mais.

<div id="schema-reference" />

#### Referência do esquema

<div id="mandatory-fields" />

##### Campos obrigatórios

Os campos a seguir sempre são incluídos em todos os relatórios de Custom Creative ETL e não podem ser removidos.

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `event_date` | String | A data à qual o evento ou a instalação é atribuído |
| `app_id` | String | App ID na AppsFlyer |
| `creative` | String | Nome do criativo |
| `asset_link` | String | URL para a prévia do asset criativo. Esse campo não é preenchido quando não há prévia disponível |
| `dt` | String (AAAA-MM-DD) | Data da partição, ou seja, a data em que os dados do relatório foram gravados no armazenamento |
| `version` | String | Identifica a versão da execução. Incrementos para backfill são executados novamente para o mesmo campo `dt` |

<div id="dimensions" />

##### Dimensões

Você pode selecionar qualquer combinação das dimensões abaixo e incluí-la(s) no seu relatório.

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `app_name` | String | Nome do aplicativo |
| `ad` | String | Nome do anúncio |
| `ad_id` | String | ID do anúncio |
| `adset` | String | Nome do adset |
| `adset_id` | String | ID do conjunto de anúncios |
| `agency` | String | Agência responsável pela veiculação do anúncio |
| `campaign` | String | Nome da campanha |
| `campaign_id` | String | ID da campanha |
| `channel` | String | Canal dentro da hierarquia da fonte de mídia |
| `creative_age` | String | Número de dias em que um criativo foi exibido, calculado a partir da primeira impressão, clique ou instalação recebida pela AppsFlyer |
| `creative_similarity` | String | Agrupa criativos de imagem e vídeo que compartilham o mesmo tema visual ou conceito |
| `creative_type` | String | Tipo de asset (por exemplo, imagem, vídeo ou anúncio jogável) |
| `duration` | String | Duração do vídeo em segundos (para criativos em vídeo) |
| `end_card` | String | Nome do end card |
| `end_card_duration` | String | Duração de exibição do end card em segundos |
| `end_card_orientation` | String | Orientação do end card (retrato ou paisagem) |
| `end_card_resolution` | String | Resolução do end card |
| `end_card_type` | String | Tipo do end card |
| `first_seen` | String | Data em que os dados de performance do criativo foram recebidos pela primeira vez |
| `geo` | String (ISO 3166-1 alfa-2) | Código do país |
| `media_source` | String | Fonte de mídia (ad network) |
| `orientation` | String | Orientação do criativo (retrato ou paisagem) |
| `platform` | String | Plataforma do dispositivo (iOS ou Android) |
| `resolution` | String | Resolução do criativo |
| `text_type` | String | Classificação do tipo de texto do criativo |

<div id="ai-dimensions" />

##### Dimensões de IA

As dimensões de IA são geradas pelo mecanismo de análise criativa com IA da AppsFlyer e incluem auto-tags, smart tags e dimensões personalizadas.

| Grupo | Prefixo do campo | Descrição |
| --- | --- | --- |
| Auto-tags | `at_` | Tags geradas por IA para elementos criativos, cenas, emoções e atributos narrativos. As tags disponíveis são específicas por conta |
| Smart tags | `cd_ai_label` | Tags inteligentes geradas por IA |
| Dimensões personalizadas | `cd_` | Atributos criativos definidos pelo usuário e configurados para a sua conta |

<div id="note-7" />

<div id="note-4" />

> 📘 **Atenção**
>
> As dimensões de IA são preenchidas apenas para criativos que foram processados pelo pipeline de tags de IA. Por isso, criativos enviados recentemente podem não exibir tags de IA.

<div id="metrics" />

##### Métricas

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `impressions` | Número inteiro | Número de impressões de anúncios |
| `clicks` | Número inteiro | Número de cliques em anúncios |
| `installs` | Número inteiro | Número de instalações atribuídas ao criativo |
| `reattributions` | Número inteiro | Número de reatribuições (retargeting) |
| `reengagements` | Número inteiro | Número de reengajamentos (retargeting) |
| `cost` | Decimal | Gasto total com anúncios |
| `ctr` | Decimal | Taxa de cliques (cliques / impressões) |
| `cvr` | Decimal | Taxa de conversão (instalações / cliques) |
| `ipm` | Decimal | Instalações por mil (instalações por 1.000 impressões) |
| `cpm` | Decimal | Custo por mil (custo por 1.000 impressões) |
| `eCPI` | Decimal | Custo efetivo por instalação |
| `roas_d0` | Decimal | Retorno do gasto com anúncios em D0 |
| `roas_d1` | Decimal | Retorno do gasto com anúncios em D1 |
| `roas_d3` | Decimal | Retorno do gasto com anúncios em D3 |
| `roas_d7` | Decimal | Retorno do gasto com anúncios em D7 |
| `roas_d14` | Decimal | Retorno do gasto com anúncios em D14 |
| `roas_d30` | Decimal | Retorno do gasto com anúncios em D30 |
| `roas_d60` | Decimal | Retorno do gasto com anúncios em D60 |
| `roas_d90` | Decimal | Retorno do gasto com anúncios em D90 |
| `retention_d0` | Decimal | Taxa de retenção em D0 |
| `retention_d1` | Decimal | Taxa de retenção em D1 |
| `retention_d3` | Decimal | Taxa de retenção em D3 |
| `retention_d7` | Decimal | Taxa de retenção em D7 |
| `retention_d14` | Decimal | Taxa de retenção em D14 |
| `retention_d30` | Decimal | Taxa de retenção em D30 |
| `retention_d60` | Decimal | Taxa de retenção em D60 |
| `retention_d90` | Decimal | Taxa de retenção em D90 |
| `unique_users_0` | Número inteiro | Usuários únicos em D0 |
| `unique_users_1` | Número inteiro | Usuários únicos em D1 |
| `unique_users_3` | Número inteiro | Usuários únicos em D3 |
| `unique_users_7` | Número inteiro | Usuários únicos em D7 |
| `unique_users_14` | Número inteiro | Usuários únicos em D14 |
| `unique_users_30` | Número inteiro | Usuários únicos em D30 |
| `unique_users_60` | Número inteiro | Usuários únicos em D60 |
| `usuarios_únicos_90` | Número inteiro | Usuários únicos em D90 |
| `receita_d0` | Decimal | Receita total em D0 |
| `revenue_d1` | Decimal | Receita total em D1 |
| `receita_d3` | Decimal | Receita total em D3 |
| `revenue_d7` | Decimal | Receita total em D7 |
| `revenue_d14` | Decimal | Receita total em D14 |
| `revenue_d30` | Decimal | Receita total em D30 |
| `revenue_d60` | Decimal | Receita total em D60 |
| `Revenue_d90` | Decimal | Receita total em D90 |
| `ad_revenue_d0` | Decimal | Receita de anúncios em D0 |
| `ad_revenue_d1` | Decimal | Receita de anúncios em D1 |
| `ad_revenue_d3` | Decimal | Receita de anúncios em D3 |
| `ad_revenue_d7` | Decimal | Receita de anúncios em D7 |
| `ad_revenue_d14` | Decimal | Receita de anúncios em D14 |
| `ad_revenue_d30` | Decimal | Receita de anúncios em D30 |
| `ad_revenue_d60` | Decimal | Receita de anúncios em D60 |
| `ad_revenue_d90` | Decimal | Receita de anúncios em D90 |
| `partner_impressions` | Número inteiro | Impressões conforme relatado pela fonte de mídia |
| `partner_clicks` | Número inteiro | Cliques conforme relatado pela fonte de mídia |
| `partner_installs` | Número inteiro | Instalações conforme relatado pela fonte de mídia |
| `partner_cost` | Número inteiro | Custo conforme relatado pela fonte de mídia |
| `partner_cpm` | Número inteiro | CPM conforme relatado pela fonte de mídia |
| `partner_ctr` | Decimal | CTR conforme relatado pela fonte de mídia |
| `partner_cvr` | Decimal | CVR conforme relatado pela fonte de mídia |
| `partner_ipm` | Decimal | IPM conforme relatado pela fonte de mídia |
| `partner_ecpi` | Decimal | eCPI conforme relatado pela fonte de mídia |
| `partner_video_viewed_2s` | Número inteiro | Visualizações de vídeo em 2 segundos (relatadas pelo parceiro) |
| `partner_video_viewed_3s` | Número inteiro | Visualizações de vídeo em 3 segundos (relatadas pelo parceiro) |
| `partner_video_viewed_6s` | Número inteiro | Visualizações de vídeo em 6 segundos (relatadas pelo parceiro) |
| `partner_engaged_views_6s` | Número inteiro | Engaged views em 6 segundos (relatadas pelo parceiro) |
| `partner_engaged_views_15s` | Número inteiro | Engaged views em 15 segundos (relatadas pelo parceiro) |
| `partner_video_started` | Número inteiro | Quantas vezes os usuários deram play no vídeo (relatadas pelo parceiro) |
| `partner_video_25p_views` | Número inteiro | Vídeo reproduzido até 25% (relatado pelo parceiro) |
| `partner_video_50p_views` | Número inteiro | Vídeo reproduzido até 50% (relatado pelo parceiro) |
| `partner_video_75p_views` | Número inteiro | Vídeo reproduzido até 75% (relatado pelo parceiro) |
| `partner_video_completions` | Número inteiro | Conclusões de vídeo (relatadas pelo parceiro) |

<div id="in-app-events" />

##### Eventos in-app

Os eventos in-app aparecem no relatório como colunas de métricas no formato `{event_name}.{sub_metric}`. Quando você seleciona um evento, as quatro submétricas são incluídas automaticamente. Por exemplo, selecionar `af_purchase` gera as seguintes colunas: `af_purchase.event_count`, `af_purchase.unique_users`, `af_purchase.revenue` e `af_purchase.cpa`.

| Submétrica | Descrição |
| --- | --- |
| `event_count` | Número de vezes que o evento foi acionado |
| `unique_users` | Número de usuários únicos que acionaram o evento |
| `revenue` | Receita total atribuída ao evento |
| `cpa` | Custo por ação (custo / contagem de eventos) |

Limites:

* Máximo de **30 eventos in-app** por relatório.
* Os eventos disponíveis são específicos por conta e refletem aqueles que os seus aplicativos enviam para a AppsFlyer.

<div id="limitations" />

#### Limitações

| Limitação | Detalhes |
| --- | --- |
| Relatórios por conta | Máximo de 5 relatórios ativos por conta |
| Eventos in-app por relatório | Máximo de 30 eventos por relatório |
| Total de colunas por relatório | Máximo de 150 colunas (dimensões + métricas + submétricas combinadas de eventos in-app) |
| Janela de dados | Os dados estão disponíveis durante uma janela de lookback de 30 dias. Os dados não estão disponíveis fora dessa janela. |
| Frequência de entrega | Uma vez por dia. Entrega intradiária indisponível |
| Disponibilidade de dimensões de IA | As dimensões de IA são preenchidas apenas para criativos processados pelo pipeline de tags de IA. Criativos enviados recentemente podem apresentar um atraso |
| Métricas personalizadas | Indisponível |
| Ações de conversão (web) | Indisponível |
| Seleção de aplicativos | Todos os aplicativos da sua conta são incluídos em cada relatório. A capacidade de filtrar por aplicativos específicos está planejada para uma versão futura |

</Accordion>

<div id="faq" />

## Perguntas frequentes

Perguntas frequentes sobre relatórios de ETL.

<div id="whats-the-difference-between-standard-creative-etl-and-custom-creative-etl" />

<Accordion title="Qual é a diferença entre o Standard Creative ETL e o Custom Creative ETL?">

O **Standard Creative ETL** é configurado na página de seleção de relatórios do Data Locker. Ele fornece um conjunto fixo de campos (esquema) uma vez ao dia. Esse modelo não oferece suporte a eventos in-app, retargeting, análises unificadas nem dimensões de IA.

O **Custom Creative ETL** é configurado diretamente na interface da AppsFlyer e fornece um conjunto de campos totalmente personalizável. Você pode incluir até 30 eventos in-app, dimensões de IA e análises unificadas/de aquisição de usuários/retargeting, sem exigir a configuração de backend ou a ação do customer success manager.

</Accordion>

<div id="can-i-run-both-standard-creative-etl-and-custom-creative-etl-at-the-same-time" />

<Accordion title="Posso executar o Standard Creative ETL e o Custom Creative ETL ao mesmo tempo?">

Sim. sim, Ambos podem ser executados em paralelo. Se você tiver um relatório de Standard Creative ETL ativo, um banner de notificação aparecerá na página Creative ETL com um link para sua configuração do Data Locker.

</Accordion>

<div id="can-i-have-multiple-custom-creative-etl-reports-with-different-report-types" />

<Accordion title="Posso ter vários relatórios de Custom Creative ETL com diferentes tipos de relatório?">

Sim. Cada relatório é configurado de acordo com um único tipo (Aquisição de usuários, retargeting ou Unificado), e você pode criar até 5 relatórios por conta.

</Accordion>

<div id="how-do-i-add-new-inapp-events-to-an-existing-custom-creative-etl-report" />

<Accordion title="Como adiciono novos eventos in-app a um relatório Custom Creative ETL existente?">

Acesse **Exportar** > **Creative ETL**, clique no ícone **Editar**, vá para a **Etapa 3 (esquema)** e adicione os novos eventos. As alterações entram em vigor na próxima entrega diária.

</Accordion>

<div id="what-happens-if-a-report-runs-more-than-once-on-the-same-day" />

<Accordion title="O que acontece se um relatório for executado mais de uma vez no mesmo dia?">

Se um relatório for executado novamente (normalmente durante um backfill), cada execução receberá um valor de `versão` incrementado. Sempre use a última versão disponível para um determinado `dt`.

</Accordion>

<div id="see-also" />

> 📄 **Veja também**
>
> * <Anchor target="_blank" href="/marketers/pt/docs/creative-optimization-guide">Guia para a otimização de criativos</Anchor>
> * <Anchor target="_blank" href="/marketers/pt/docs/data-locker-advertiser-reports">Relatórios do Data Locker para anunciantes</Anchor>
> * <Anchor target="_blank" href="/marketers/pt/docs/data-locker-cloud-service-setup">Configurar uma conexão do Data Locker</Anchor>
> * <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports">Configurar e use os relatórios de Cost ETL do ROI360</Anchor>

<div data-zendesk-anchors="about-creative-optimization-etl-reporting=sobre-o-creative-optimization-etl h_01KW7A0CWMCFQA7K6YE909BVW4=sobre-o-creative-optimization-etl h_01KW7A0CWMH2SCPQ917TKASCC7=standard-creative-etl h_01KW7A0CWMJDR014M6JSA2HBHY=aten%C3%A7%C3%A3o get-started=primeiros-passos h_01KW7A0CWM2SPE4RYFJKZBDKJG=primeiros-passos edit-data-locker-configuration=editar-configura%C3%A7%C3%A3o-do-data-locker h_01KW7A0CWMAR0E52M7T6PXMCKT=editar-configura%C3%A7%C3%A3o-do-data-locker data-freshness=atualiza%C3%A7%C3%A3o-dos-dados h_01KW7A0CWM9K9J7X64S14TX2AE=atualiza%C3%A7%C3%A3o-dos-dados available-data=dados-dispon%C3%ADveis h_01KW7A0CWM1JYVQXKBDH06X1BA=dados-dispon%C3%ADveis h_01KW7A0CWMT7Q8BFTB8WAT7M0W=aten%C3%A7%C3%A3o-1 h_01KW7A0CWNZMPD7RSX41VNGSCF=custom-creative-etl before-you-begin=antes-de-come%C3%A7ar h_01KW7A0CWNK0R6XAB37E5ZP7KG=antes-de-come%C3%A7ar set-up-custom-creative-etl=configure-o-custom-creative-etl h_01KW7A0CWN2DZFZP3YK23ZW9EH=configure-o-custom-creative-etl h_01KW7A0CWNQJT83A9KAE8E7XHD=etapa-1---destino h_01KW7A0CWNH69H47EF7FAV1FRF=etapa-2---detalhes h_01KW7A0CWN0M4ZFRPQ7BN9TRTC=aten%C3%A7%C3%A3o-2 h_01KW7A0CWNG5PVQNC8ED1RXV28=etapa-3---esquema h_01KW7A0CWNER5KD46VJHE1X0VH=o-que-%C3%A9-um-esquema h_01KW7A0CWNJYPD5TXZ301PMF7S=aten%C3%A7%C3%A3o-3 h_01KW7A0CWN4NWNP10TAYD26GCQ=aten%C3%A7%C3%A3o-7 h_01KW7A0CWNFWY5BYGVPPXTYQ1X=importante edit-an-existing-report=editar-um-relat%C3%B3rio-existente h_01KW7A0CWNVJJTVW1MP0V25ZC5=editar-um-relat%C3%B3rio-existente h_01KW7A0CWNFZCW1NNBY2H0BSDS=aten%C3%A7%C3%A3o-5 h_01KW7A0CWNY50EV4EDS3BWGP6S=importante-1 report-management=gest%C3%A3o-de-relat%C3%B3rios h_01KW7A0CWNRKGS9TJ4Y2H7JD5S=gest%C3%A3o-de-relat%C3%B3rios h_01KW7A0CWNN3MN0S8Z563BYQ97=aten%C3%A7%C3%A3o-6 data-delivery=entrega-de-dados h_01KW7A0CWNS62EYWZ8V41E7RRY=entrega-de-dados schema-reference=refer%C3%AAncia-do-esquema h_01KW7A0CWNWM3JTMEFF8B3SPXG=refer%C3%AAncia-do-esquema h_01KW7A0CWNP32RKD6YW1GNPNEE=campos-obrigat%C3%B3rios h_01KW7A0CWNJRT87NYJQ19YHSSG=dimens%C3%B5es h_01KW7A0CWNTSGC4BPEBME4WWNC=dimens%C3%B5es-de-ia h_01KW7A0CWNNA03BG2BAQ4MGGMX=aten%C3%A7%C3%A3o-7 h_01KW7A0CWN6H39Q9D7SX2TFXAF=m%C3%A9tricas h_01KW7A0CWP4JQSDP8E2BQESE2A=eventos-in-app limitations=limita%C3%A7%C3%B5es h_01KW7A0CWPJ8W3ZE2JZ9YTZFQF=limita%C3%A7%C3%B5es faq=perguntas-frequentes h_01KW9K4YXMJ14TX6FMGYY4811K=perguntas-frequentes h_01KW9K4YXM8E6ZF226DTTVZHK8=whats-the-difference-between-standard-creative-etl-and-custom-creative-etl h_01KW9K4YXMNDT73BPAV1CC5JZ5=can-i-run-both-standard-creative-etl-and-custom-creative-etl-at-the-same-time h_01KW9K4YXM3F3W45MTNDHS9DM9=can-i-have-multiple-custom-creative-etl-reports-with-different-report-types h_01KW9K4YXMVH2NSM46S63EVX01=how-do-i-add-new-inapp-events-to-an-existing-custom-creative-etl-report h_01KW9K4YXMDQZHF5TZGQE1NR0P=what-happens-if-a-report-runs-more-than-once-on-the-same-day h_01KW7A0CWP90HES8D1S2A1PF6X=veja-tamb%C3%A9m" />
