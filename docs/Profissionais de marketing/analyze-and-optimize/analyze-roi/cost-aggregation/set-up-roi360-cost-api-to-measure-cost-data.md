---
title: Configure a Cost API do ROI360 para mensurar dados de custo
metadata:
  keywords:
    - ROI
    - cost
    - Advertisers
    - Agencies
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
  created_at: '2020-05-19T12:50:13Z'
  edited_at: '2026-12-10T01:38:02Z'
  id: 360008850257
  locale: pt
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/pt/articles/360008850257
---
> **At a glance:** Obtenha dados agregados de custo de marketing, incluindo métricas de performance do LTV (lifetime value) relacionadas a custo, usando a Cost API no nível da conta do canal de mídia.

<div id="overview" />

## Visão geral

O ROI360 fornece dados agregados de custo de marketing, incluindo métricas de performance de LTV relacionadas a custo, no nível da conta de anúncios.

As integrações de custo são configuradas em **Configurações de custo**. Cada integração é conectada a uma conta de canal de mídia e mensura o custo de todos os aplicativos selecionados. Dependendo da ad network, isso pode incluir aplicativos mobile, CTV, PC e console e web. Conecte cada conta de canal de mídia apenas uma vez para ativar o custo para vários aplicativos.

As integrações de custo também podem ser criadas e editadas na aba **Custo** do Partner Marketplace. Ambos os pontos de entrada geram a mesma integração no nível da conta.

<div id="note" />

> 📘 **Importante!**
>
> O acesso às **configurações de custo** é controlado de acordo com as permissões de cada função. Se você não conseguir acessar as **configurações de custo**, peça ao seu administrador que atualize suas permissões na página **Gerenciamento do usuário**. No caso, você precisa de permissão para gerenciar as **conexões de custo**.

<div id="create-a-new-api-cost-integration" />

## Criar uma nova integração da Cost API

Toda integração de custos segue as mesmas etapas: autenticar com o canal de mídia, selecionar as contas de anúncios para coletar custos (somente para Google Ads, Meta e TikTok), nomear a integração e selecionar os aplicativos que ela abrange. Alguns canais de mídia exigem uma etapa adicional para que a AppsFlyer possa associar seus aplicativos aos identificadores usados no sistema deles.

Após a configuração inicial, os dados de custos serão exibidos no dashboard na próxima coleta de dados, programada para ocorrer a cada quatro horas, seis vezes ao dia.

<div id="h_01M43Y9WQ8WCXWQ0S9ZAT59CWW" />

<Accordion title="Etapa 1: Forneça as credenciais">

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **ROI360** > **Configurações de custo**.
2. Clique em **+ Nova integração**, selecione o canal de mídia e depois clique em **Próximo**.
3. Dependendo do canal de mídia, você verá uma das seguintes opções:
   * **Login:** faça login com sua conta da ad network e conclua o fluxo de autenticação. A AppsFlyer valida a conexão e nomeia a integração com base na conta que você conectou.
   * **Credenciais:** forneça credenciais estáticas e preencha os campos exibidos para esse canal de mídia, por exemplo, nome de usuário e senha ou uma chave da API. Os nomes dos campos variam de acordo com o canal de mídia. As credenciais estáticas não são validadas durante a configuração.
4. Renomeie a integração se quiser usar um nome diferente ou mantenha o nome padrão. O nome pode ter no máximo 50 caracteres e funciona como um rótulo para identificar a integração. Isso é importante ao criar mais de uma integração para o mesmo canal de mídia.

</Accordion>

<div id="h_01M43Y9WQ8HK1N0GJNW5BH4MPZ" />

<Accordion title="Etapa 2: Selecione os aplicativos">

Clique em **Selecionar aplicativos** e escolha os aplicativos contemplados por essa integração. Você pode selecionar qualquer aplicativo ao qual tenha permissão de acesso: mobile, web, CTV ou qualquer outra plataforma usada para executar suas campanhas. Clique em **Aplicar** e depois em **Próximo**.

Se o canal de mídia exigir uma etapa adicional, continue para a [Etapa 3](#additional-steps-specific-media-sources-only) abaixo. Caso contrário, clique em **Salvar integração**.

</Accordion>

<div id="additional-steps-specific-media-sources-only" />

<Accordion title="Etapa 3: Etapas adicionais (apenas para canais de mídia específicos)">

Alguns canais de mídia exigem uma etapa adicional depois que você seleciona os aplicativos. Adicione o mapeamento aos nomes de pacote e IDs de bundle ou aos IDs de site.

<div id="map-apps-to-package-names-or-bundle-ids" />

#### Mapeie aplicativos para nomes de pacote ou IDs de bundle

Há canais de mídia que identificam aplicativos pelo nome do pacote do Android ou pelo ID de bundle do iOS, por exemplo, a AppLovin.

Como parte da configuração de custo, depois que você selecionar seus aplicativos, insira o nome exato do pacote ou o ID de bundle de cada aplicativo, como aparece no sistema do canal de mídia. Todo aplicativo exige um valor de mapeamento. Clique em **Salvar integração**.

<div id="map-apps-to-site-ids" />

#### Mapeie aplicativos para IDs de site

Para canais de mídia que identificam aplicativos por ID de site, por exemplo, a Liftoff.

Depois que você selecionar seus aplicativos, escolha um parâmetro de ID de site padrão. Isso se aplica a todos os aplicativos da integração. Padrões disponíveis:

* `${APP_ID}`
* `${APP_NAME}`
* `${APP_ID}_${APP_NAME}`
* `${APP_NAME}_${APP_ID}`

Para substituir o padrão em um aplicativo específico, selecione um parâmetro diferente no menu suspenso de **ID de site** desse aplicativo. Use isso quando o ID de site de um aplicativo estiver formatado de maneira diferente no sistema do canal de mídia. Clique em **Salvar integração**.

<div id="note-1" />

> 📘 **Importante!**
>
> O mapeamento de ID de site garante que as macros de ID de site do link de atribuição da AppsFlyer correspondam ao valor previsto pelo canal de mídia. Se o seu link de atribuição usar macros diferentes do mapeamento selecionado, os dados de ID de site não serão preenchidos corretamente.

<div id="select-ad-accounts-for-google-meta-and-tiktok---beta-phase" />

### Selecione contas de anúncios do Google, da Meta e do TikTok - fase beta

Para Google Ads, Meta e TikTok, cada integração de custos tem acesso a várias contas de anúncios, conforme o usuário que fez login. Depois de fazer login no canal de mídia, selecione as contas de anúncios das quais a AppsFlyer coletará custos para esta integração. A AppsFlyer coleta e reporta custos apenas das contas de anúncios selecionadas. Esse custo é contabilizado no consumo do seu pacote ROI360.

1. Na etapa da lista de contas de anúncios, selecione as contas de anúncios que você quer incluir no reporte de custos.
2. A lista inclui todas as contas de anúncios vinculadas ao usuário conectado à ad network. Por padrão, todas as contas de anúncios estão selecionadas.
3. A lista mostra as primeiras 100 contas de anúncios em ordem alfabética (pelo nome da conta de anúncios). Se você não encontrar uma conta de anúncios entre as primeiras 100 exibidas, use a busca.
4. Para excluir contas específicas, escolha **Selecionar tudo**, depois desmarque a seleção apenas delas. Para incluir todas as contas, escolha **Selecionar tudo**.
5. Clique **Aplicar**, depois **Próximo**.

<div id="note-2" />

> 📘 **Observações**
>
> Você deve selecionar pelo menos uma conta de anúncios para salvar a integração de custos. Se a network retornar 0 contas, a integração de custos não poderá ser salva.

</Accordion>

<div id="edit-and-delete-an-integration" />

## Editar e excluir uma integração

Isso funciona da mesma forma para todas as integrações, independentemente do ponto de entrada, **Configurações de custo** ou a aba **Custo**, que você usou para criá-la.

<div id="h_01M43Y9WQ804YMN8TZ7HGYSQH7" />

<Accordion title="Editar uma integração de custos">

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **ROI360** > **Configurações de custo**.
2. Clique no canal de mídia que você deseja editar.
3. Na página do canal de mídia, clique na conta específica que você deseja editar.
4. Na aba **Aplicativos**, clique em **Editar** para adicionar ou remover aplicativos e, em seguida, salve as alterações.

Os aplicativos adicionados a uma integração que usa uma etapa adicional precisam ser mapeados antes que você possa salvar as alterações. A aba **Detalhes da integração** mostra as configurações da conexão.

<div id="edit-ad-accounts-list-relevant-only-for-google-ads-meta-and-tiktok" />

#### Editar a lista de contas de anúncios (apenas para Google Ads, Meta e TikTok):

Para atualizar a lista de contas de anúncios, abra a integração e, na etapa Contas de anúncios, clique em **Editar**. A lista exibida mostra as contas de anúncios atualmente vinculadas ao usuário de login na ad network, considerando a última seleção de contas de anúncios. Para atualizar esta lista, selecione ou desmarque contas de anúncios, clique **Aplicar**, depois salve a integração na página de integração.

<div id="ad-account-with-removed-status" />

#### Conta de anúncios com status removido:

Em alguns casos, a conexão entre a conta de anúncios e o usuário de login da Meta é removida no lado da ad network. Nesse caso, a conta de anúncios removida (e selecionada) aparecerá desativada na lista, com o status Removida. Quando isso acontece, os custos dessa conta de anúncios deixam de ser coletados. Ao aplicar novamente e salvar, essa conta de anúncios também será removida automaticamente da lista de contas de anúncios.

<div id="notes" />

> 📘 **Atenção**
>
> * A AppsFlyer coleta os custos da seleção atualizada de contas de anúncios a partir da próxima coleta programada e preenche os dados históricos, para que os custos reportados em datas anteriores também reflitam a seleção atual.
> * Na página do canal de mídia, a coluna **Contas de anúncios** mostra a seleção salva: **Todas** quando Select all está ativado ou **Unavailable** quando o status da integração é Invalid credentials.
> * Se uma conta de anúncios aparecer na ad network, mas não na sua lista, use o botão Atualizar para sincronizar a lista da integração de custos com as contas de anúncios retornadas pela ad network.

<div id="note-3" />

> 📘 **Observações**
>
> Se você reconectar uma integração, a lista de contas de anúncios será atualizada com base no novo login. Revise a seleção antes de salvar.

<div id="note-4" />

> 📘 **Observações**
>
> Nas integrações de custos existentes do Google e da Meta, criadas antes da inclusão da etapa adicional de contas de anúncios, todas as contas de anúncios retornadas pela ad network são selecionadas por padrão. Nas integrações de custos existentes do TikTok, os IDs de anunciante que já estavam configurados (antes da inclusão da etapa de contas de anúncios) ficam selecionados por padrão. Para revisar ou alterar a seleção, consulte Como editar uma integração de custos.

</Accordion>

<div id="h_01M43Y9WQ89XKB2CN2EY4TG2AD" />

<Accordion title="Excluir uma integração de custos">

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **ROI360** > **Configurações de custo**.
2. Clique no canal de mídia do qual você deseja excluir.
3. Na página do canal de mídia, na coluna **Ação**, clique no ícone de exclusão da conta específica que você deseja remover.
4. Na caixa de diálogo de confirmação, clique em **Sim, excluir**.

A coleta de dados de custo é interrompida imediatamente. Os dados históricos de custo não são afetados.

</Accordion>

<div id="h_01M43Y9WQ8ANZY2KNHKMV67YNY" />

<Accordion title="Transferir um aplicativo para outra conta">

As integrações de custo são desconectadas automaticamente quando um aplicativo é transferido para outra conta.

</Accordion>

<div id="view-cost-api-status" />

## Ver o status da Cost API

O status da integração de custos é informado em dois níveis.

* **Nível do aplicativo:** Cada aplicativo incluído em uma integração tem o próprio status. É nesse nível que o status atual da coleta de dados é exibido.
* **Nível da conexão:** Cada integração mostra um único status, derivado dos status dos aplicativos dentro dela. Quando todos os aplicativos compartilham o mesmo status, a conexão exibe isso. Quando os aplicativos têm status diferentes, a conexão exibe **Misto**. "Misto" não indica um problema com a conexão em si, mas que os aplicativos não possuem um único status. Abra a integração para ver quais aplicativos foram afetados.

O status está disponível nos seguintes locais:

| Local | Nível |
| --- | --- |
| Configurações de custo | Nível da conexão e nível do aplicativo |
| Dashboard do status da integração de custo (e receita de anúncios) | Nível do aplicativo, em todos os canais de mídia com integração de custos ativada na sua conta e na conta da agência com a qual você trabalha. O status "Misto" não é exibido. |
| Aba "Custo" | Nível do aplicativo, para um aplicativo e um canal de mídia por vez |

<div id="view-status-in-cost-settings" />

<Accordion title="Ver status em 'Configurações de custo'">

1. Na AppsFlyer, no menu lateral, selecione **Configurações** > **ROI360** > **Configurações de custo**.
2. Selecione o canal de mídia relevante. A coluna **Status** mostra o status no nível da conexão para cada integração.
3. Para ver o status no nível do aplicativo, clique na linha da integração que abre a página **Integração de custos** e veja o status de cada aplicativo na lista.

</Accordion>

<div id="view-status-in-cost-tab" />

<Accordion title="Ver status na aba 'Custo'">

Relevante para canais de mídia compatíveis com a obtenção de dados de custo via API. Essa visualização mostra o status do aplicativo selecionado, junto com a última vez em que a AppsFlyer extraiu com sucesso os dados de custo correspondentes.

1. Na AppsFlyer, no menu lateral, vá para **Colaborar** > **Integrações ativas**.
2. Selecione o canal de mídia.
3. Na lista de aplicativos acima da barra de abas, selecione o aplicativo com o status dos custos que você deseja consultar.
4. Clique na aba **Custo** para ver o status e o horário da última sincronização.

</Accordion>

<div id="h_01M43Y9WQ8H8ANPDEGYCH0T0MF" />

<Accordion title="Tabela de status">

A tabela a seguir lista todos os status de integração de custos e o que cada um significa.

| Status | Observações/ação necessária |
| --- | --- |
| Ativo | A integração está habilitada e conectada com sucesso ao canal de mídia. A AppsFlyer está extraindo dados de custo. |
| Conta de anunciante não ativada | A conta de anúncios conectada não está ativada para a coleta de dados de custo no canal de mídia. Entre em contato com o canal de mídia para habilitar o acesso à API da conta e, em seguida, reconecte a integração. |
| Erro geral | Ocorreu uma falha inesperada durante a extração. A AppsFlyer tentará novamente na próxima extração agendada. Se o status persistir, entre em contato com o suporte da AppsFlyer. |
| Credenciais inválidas | A AppsFlyer não consegue obter dados por meio da API porque as credenciais não são válidas. Reconecte-se usando as credenciais corretas. |
| Credenciais ausentes | Você não configurou as credenciais para essa integração. Adicione as credenciais necessárias em "Configurações de custo" ou na aba "Custo do parceiro". |
| Nenhuma campanha ativa | Geralmente, a integração extrai o custo apenas das campanhas que têm conversões na AppsFlyer. Nessa extração, nenhuma campanha desse tipo foi encontrada durante o período selecionado. Nenhuma ação é necessária. A AppsFlyer informa que essa extração foi bem-sucedida. |
| Sem dados | A API do parceiro respondeu, mas não retornou dados. Isso geralmente acontece porque suas campanhas estão pausadas e não há dados para extrair. Nenhuma ação é necessária, a menos que você espere que as campanhas estejam em execução. Se estiverem, revise a integração. |
| A API do parceiro não está respondendo | O servidor do parceiro integrado não está respondendo à AppsFlyer ou a API do parceiro limitou a taxa da solicitação. A AppsFlyer tenta novamente na próxima extração agendada. Aguarde seis horas. Se o status persistir, entre em contato com o suporte da AppsFlyer. |
| A API do parceiro não está retornando dados para as informações fornecidas. Verifique a configuração | O canal de mídia não retornou dados apesar de haver campanhas ativas (campanhas com conversões na AppsFlyer), o que indica uma configuração incorreta no nível do canal de mídia. Reconecte a conta via OAuth e verifique se a conta de anúncio correta foi selecionada. |
| Aguardando sincronização | A conta ou o aplicativo ainda está sincronizando com a ad network. Aguarde a sincronização ser concluída. |
| Misto | Exibido apenas na página Configurações de custo > Canal de mídia, quando os aplicativos em uma integração têm status diferentes. Abra a página de integração para ver o status de cada aplicativo. Não exibido no dashboard de status. |

</Accordion>

<div id="cost-integration-and-agencies" />

## Integração de custos e agências

Se um anunciante usar uma agência para gerenciar suas campanhas, recomendados que a agência, e não o anunciante, integre-se aos parceiros relevantes. Caso contrário, se tanto o anunciante como a agência se integrarem a um parceiro usando as mesmas credenciais para o mesmo aplicativo, os dados de custo são duplicados.

Se um anunciante parar de trabalhar com uma agência, os dados de custo ainda serão extraídos se a agência ainda tiver custos configurados para o aplicativo. O anunciante deve pedir à agência para excluir a integração de custos para que esses dados deixem de ser extraídos.

<div id="traits-and-limitations" />

## Características e limitações

| Caraterística | Observações |
| --- | --- |
| Agências | As agências não podem usar as configurações de custo para realizar integrações de custos em vários aplicativos ao mesmo tempo, mas podem usar a aba Custo no Partner Marketplace para fazer isso. |
| Aplicativos futuros herdam automaticamente o recurso de configurações de custo das "Configurações de custo" no nível da conta | Atualmente indisponível. |
| Comportamento dos dados de custo quando o anunciante e a agência se conectam à mesma ad network | Se um anunciante ou uma agência se conectarem à integração de custos para a mesma conta de ad network (exemplo: Google Ads), os dados de custo são extraídos da conta que recebe a atribuição. Exemplo: o anunciante se conecta usando credenciais de anunciante, a agência se conecta usando credenciais de agência e a atribuição é vinculada à conta da agência. Resultado: o ROI360 extrai dados de custo da conexão da agência e a conexão do anunciante aparece como "Sem dados". |
| Desconexão automática da integração de custos do Google | As integrações de custo que apresentam o status "Sem dados" ou "Credenciais inválidas" por mais de 365 dias consecutivos são desconectadas automaticamente. Atualmente, isso se aplica apenas às integrações de custo do Google. |
| Seleção de contas de anúncios (Google Ads, Meta e TikTok) | Os custos são coletados apenas das contas de anúncios selecionadas em cada integração. As contas de anúncios que não estão mais disponíveis no canal de mídia não retornam custo. As novas contas de anúncios criadas no canal de mídia após a configuração não são adicionadas automaticamente. |
| Ordem da lista de contas de anúncios | A lista mostra as primeiras 100 contas de anúncios, agrupadas em selecionadas anteriormente, novas na ad network e removidas. Em cada grupo, as contas de anúncios são ordenadas pelo nome, de A a Z. |

<div data-zendesk-anchors="overview=vis%C3%A3o-geral h_01K9S0A1PRMX3VBGHTNQ8C5FJW=vis%C3%A3o-geral h_01M43Y9WQ83AK0KTKB9XM8FGM6=importante create-a-new-api-cost-integration=criar-uma-nova-integra%C3%A7%C3%A3o-da-cost-api h_01K9S0A1PTQW9YJM3C4LKZRHFB=criar-uma-nova-integra%C3%A7%C3%A3o-da-cost-api h_01K9S0A1PVCXZ3NQ7MWFKTJRH8=additional-steps-specific-media-sources-only h_01M43Y9WQ8HNRN4ZKWRBT9QY9G=mapeie-aplicativos-para-nomes-de-pacote-ou-ids-de-bundle site-id-mapping=mapeie-aplicativos-para-ids-de-site h_01K3DGA6SKDTTPY8Q1JBTCTY7H=mapeie-aplicativos-para-ids-de-site h_01M43Y9WQ8V94HB74M6CAKC9PB=importante-1 h_01M43Y9WQ8P3XATJS0TBB27ZPQ=selecione-contas-de-an%C3%BAncios-do-google-da-meta-e-do-tiktok---fase-beta h_01M9AN11EPFC8SJ2A6Z2VHPZ96=observa%C3%A7%C3%B5es deleting-cost-integrations=editar-e-excluir-uma-integra%C3%A7%C3%A3o h_01K3DGA6SKF8ZA5M9AW6DA0V3J=editar-e-excluir-uma-integra%C3%A7%C3%A3o h_01M9AMKWX05AZNY8866B6DQ472=editar-a-lista-de-contas-de-an%C3%BAncios-apenas-para-google-ads-meta-e-tiktok h_01M9AMNC0B67BXN9CEJNZE59Q8=conta-de-an%C3%BAncios-com-status-removido h_01M9DBXA7QY1KCDWGZ2M5MWDEE=aten%C3%A7%C3%A3o h_01M9ARV64HRVV7TSBDW5H3Q9FA=observa%C3%A7%C3%B5es-1 h_01M9ARV64J1F0ADMQTAR6CY6WM=observa%C3%A7%C3%B5es-2 view-cost-api-status=ver-o-status-da-cost-api h_01K9S0A1PWRNK08ZQXCF5V3YTM=ver-o-status-da-cost-api h_01K9S0A1PXJQF2NVC9ZRMLK6HT=view-status-in-cost-settings h_01K9S0A1PYMBX4RQJZC8TNVK3F=view-status-in-cost-tab cost-integration-and-agencies=integra%C3%A7%C3%A3o-de-custos-e-ag%C3%AAncias h_01K9S0A1PZQXN4RTC7VWBLKM9H=integra%C3%A7%C3%A3o-de-custos-e-ag%C3%AAncias specification-and-limitation=caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es h_01K3DGA6SKVZ347ZDY599S0Y7Y=caracter%C3%ADsticas-e-limita%C3%A7%C3%B5es" />
