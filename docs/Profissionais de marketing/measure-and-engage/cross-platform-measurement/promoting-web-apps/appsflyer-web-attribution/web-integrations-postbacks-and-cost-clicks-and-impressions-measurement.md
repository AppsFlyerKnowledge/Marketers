---
title: 'Integrações web: postbacks e mensuração de custo, cliques e impressões'
deprecated: false
hidden: false
metadata:
  keywords:
    - Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
  created_at: '2026-11-23T13:31:35Z'
  edited_at: '2026-11-25T01:29:35Z'
  id: 53311983866385
  locale: pt
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/pt/articles/53311983866385
---
> **At a glance:** Conecte o aplicativo do seu site às ad networks para enviar eventos de conversão para otimização de campanhas e coletar dados de custo, cliques e impressões das campanhas para mensuração de performance.

As integrações de postbacks e de custo são separadas. Configure os recursos necessários para cada ad network.

| integração | O que faz | Onde configurar |
| --- | --- | --- |
| Postbacks | Envia os eventos do site que você seleciona na AppsFlyer para a ad network. | **Colaborar > Integrações de parceiros** |
| Cost | Coleta dados de custo da ad network para relatórios na AppsFlyer. Requer o ROI360. | **Configurações > ROI360 > Configurações de custo** ou a aba **Custo** do parceiro |
| Cliques e impressões | Coleta cliques e impressões da ad network para relatórios na AppsFlyer. Não requer ROI360. | a aba **Custo** do parceiro para clientes sem ROI360 |

<div id="before-you-begin" />

## Antes de começar

* Crie um aplicativo de site na AppsFlyer e configure a mensuração web usando a <Anchor target="_blank" href="/marketers/pt/docs/onboard-web-performance-measurement#checklist-de-configuração-da-mensuração-da-performance-web">lista de verificação de onboarding web</Anchor>.
* Para os postbacks, verifique se você envia à AppsFlyer os eventos do site que deseja encaminhar, por meio do <Anchor target="_blank" href="/marketers/pt/docs/integrate-appsflyer-web-sdk#5-configurar-e-gravar-eventos">SDK web</Anchor> ou da <Anchor target="_blank" href="/marketers/pt/docs/server-to-server-s2s-api-for-web-performance-measurement#mensurar-um-evento">API S2S web</Anchor>.
* Para a mensuração de custo, verifique se sua conta tem ROI360 e se sua função de usuário tem a permissão **Conexões de custo**.

<div id="set-up-postbacks" />

## Configurar postbacks

As seguintes networks são compatíveis com postbacks de eventos de sites. Consulte o guia no link para configurar as credenciais da network, o mapeamento de eventos e a campanha.

| Ad network | Guia de configuração |
| --- | --- |
| Google Ads | <Anchor target="_blank" href="/marketers/pt/docs/google-ads-adwords-create-web-campaigns-for-website-apps#configure-a-integração-do-google-ads-na-appsflyer">Google Ads: crie campanhas na web para aplicativos de sites</Anchor> |
| Anúncios do Facebook | <Anchor target="_blank" href="/marketers/pt/docs/meta-ads-create-web-campaigns-for-website-apps#parte-1-configurar-a-integração-do-meta-web-ads-na-appsflyer">Meta Ads: crie campanhas na web para aplicativos de sites</Anchor> |
| TikTok para Empresas | <Anchor target="_blank" href="/marketers/pt/docs/tiktok-for-business-create-web-campaigns-for-website-apps#parte-1-configurar-a-integração-do-tiktok-web-ads-na-appsflyer">TikTok: crie campanhas na web para aplicativos de sites</Anchor> |
| Snapchat | <Anchor target="_blank" href="/marketers/pt/docs/snapchat-create-web-campaigns-for-website-apps#parte-1-configurar-a-integração-do-snapchat-ads-na-appsflyer">Snapchat: crie campanhas na web para aplicativos de sites</Anchor> |
| Pinterest | <Anchor target="_blank" href="/marketers/pt/docs/pinterest-create-a-website-app-integration#configurar-a-integração">Pinterest: crie uma integração de aplicativo de site</Anchor> |
| ChatGPT Ads (OpenAI) | <Anchor target="_blank" href="/marketers/pt/docs/chatgpt-ads-openai-integration-setup#integrar-seu-site">Configuração de integração do ChatGPT Ads</Anchor> |
| Smadex | Selecione a Smadex para seu aplicativo de site em **Integrações de parceiros** e conclua as configurações de integração. |

1. Em **Colaborar > Integrações de parceiros**, selecione seu aplicativo de site e encontre o parceiro na aba **Marketplace**.
2. Abra a integração e ative **Ativar parceiro**.
3. Insira as credenciais exigidas pela network.
4. Nas configurações de postback de eventos, mapeie cada evento de site da AppsFlyer para o evento correspondente do parceiro. Essas configurações podem aparecer como **Postbacks de eventos in-app**, inclusive para aplicativos de sites.
5. Selecione os eventos e os dados de eventos que você quer enviar usando as opções disponíveis para essa network e salve a integração.
6. Conclua qualquer configuração adicional na plataforma da network (como criar e mapear ações de conversão para o Google Ads).

Apenas ativar um parceiro não inicia o encaminhamento de todos os eventos do site. Os eventos precisam ser mapeados e atender às configurações de postback da integração. Visitas e sessões não são encaminhadas automaticamente; para enviar uma visualização de página, <Anchor target="_blank" href="/marketers/pt/docs/integrate-appsflyer-web-sdk#5-configurar-e-gravar-eventos">reporte como um evento de site</Anchor> e faça o mapeamento.

<div id="prevent-duplicate-events" />

### Evite eventos duplicados

Se você já envia eventos do site a uma ad network pelo pixel do navegador, verifique se ela não contabiliza o mesmo evento duas vezes ao receber também um postback da AppsFlyer. Envie o mesmo ID exclusivo do evento pelo pixel da network e pela AppsFlyer. A AppsFlyer inclui esse ID no postback para que a network reconheça os dois relatórios como referentes ao mesmo evento e elimine a duplicidade. Com o <Anchor target="_blank" href="/marketers/pt/docs/integrate-appsflyer-web-sdk#5-configurar-e-gravar-eventos">SDK web</Anchor>, envie o ID como af\_customer\_event\_id no eventValue. Com a <Anchor target="_blank" href="/marketers/pt/docs/server-to-server-s2s-api-for-web-performance-measurement#mensurar-um-evento">API S2S web</Anchor>, envie af\_customer\_event\_id no nível superior do payload do evento. Siga as orientações da network para a configuração do pixel e os requisitos de deduplicação.

<div id="set-up-cost-measurement" />

## Configurar mensuração de custos

As networks a seguir são compatíveis com integrações de custos web. Em algumas networks, você seleciona integrações diferentes para coletar custos e enviar postbacks web. Por exemplo, o Google Ads usa googleadwords\_int para custos e googleads\_int para postbacks web. Use a integração de custos indicada na tabela abaixo.

| Ad network | Integração de custos | Guia de configuração |
| --- | --- | --- |
| Google Ads | googleadwords\_int | <Anchor target="_blank" href="/marketers/pt/docs/google-ads-adwords-create-web-campaigns-for-website-apps#mensurar-dados-de-performance-web-com-custo-web">Guia do app de site do Google Ads</Anchor> |
| Anúncios do Facebook | facebook\_int | <Anchor target="_blank" href="/marketers/pt/docs/meta-ads-create-web-campaigns-for-website-apps#mensurar-os-dados-de-atribuição-web-com-os-custos-da-web">Guia do app de site do Meta Ads</Anchor> |
| TikTok para Empresas | tiktokglobal\_int | <Anchor target="_blank" href="/marketers/pt/docs/tiktok-for-business-create-web-campaigns-for-website-apps#meça-custo-cliques-e-impressões">Guia do app de site do TikTok</Anchor> |
| Snapchat | "snapchat\_int" | <Anchor target="_blank" href="/marketers/pt/docs/snapchat-create-web-campaigns-for-website-apps#mensurar-os-dados-de-atribuição-web-com-os-custos-da-web">Guia do app de site do Snapchat</Anchor> |
| Display & Video 360 (DV360) | Selecione DV360 em **Configurações de custos**. | <Anchor target="_blank" href="/marketers/pt/docs/set-up-roi360-cost-api-to-measure-cost-data#criar-uma-nova-integração-da-cost-api">Configurar a API de custos do ROI360</Anchor>; Configuração de custos do DV360 |
| X Ads (antigo Twitter Ads) | Selecione X Ads em **Configurações de custos**. | <Anchor target="_blank" href="/marketers/pt/docs/set-up-roi360-cost-api-to-measure-cost-data#criar-uma-nova-integração-da-cost-api">Configurar a API de custos do ROI360</Anchor>; <Anchor target="_blank" href="/marketers/pt/docs/x-ads-formerly-twitter-ads-integration-setup#cost-tab">Configuração de custos do X Ads</Anchor> |

As referências do DV360 e do X Ads abrangem as integrações gerais. Para aplicativos de site, essas networks são compatíveis com a integração de custos, mas não estão incluídas na lista acima de postbacks web compatíveis.

1. Acesse **Configurações > ROI360 > Configurações de custos** e clique em **+ Nova integração** ou abra uma conexão existente da conta de anúncios.
2. Selecione o canal de mídia e autentique-se na ad network. Use a integração de custos indicada acima, não a entrada separada para postbacks web.
3. Selecione seu app de site entre os aplicativos incluídos na conexão e salve.
4. Inclua o ID da campanha (af\_c\_id) na URL da página de destino da campanha para que o custo possa ser associado à atribuição web. Inclua toda a hierarquia da campanha para uma correspondência mais detalhada. Siga o guia específico da network e as <Anchor target="_blank" href="/marketers/pt/docs/choose-attribution-parameters-for-landing-page-urls#parâmetros-pid-e-utm-compatíveis">orientações sobre os parâmetros de URL da página de destino</Anchor>.
5. Se você usa o Cost ETL com o ROI360 avançado, adicione seu aplicativo web à lista de aplicativos incluídos na configuração do Cost ETL. Siga as instruções em <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl">Configure e use os relatórios de Cost ETL do ROI360</Anchor>.

<div id="reporting-and-limitations" />

## Relatórios e limitações

* **Os relatórios de custo de campanha exigem conversões atribuídas.** Nos relatórios de custos web vinculados à atribuição, a AppsFlyer inclui os custos de campanhas com pelo menos uma conversão atribuída. Para identificar a campanha e associar seu custo à atividade no site, inclua os parâmetros de atribuição necessários, como o ID da campanha (af\_c\_id), nas URLs das páginas de destino. Se você ativar a integração de custos sem configurar essas URLs, o custo da campanha pode ficar ausente ou sem correspondência nos seus relatórios. Siga as <Anchor target="_blank" href="/marketers/pt/docs/choose-attribution-parameters-for-landing-page-urls#parâmetros-pid-e-utm-compatíveis">orientações sobre os parâmetros de URL da página de destino</Anchor>.
* **O Cost ETL oferece um relatório separado para campanhas sem conversões atribuídas.** O **Relatório de todos os custos** informa o custo diretamente do Google Ads, Meta Ads e TikTok sem exigir atribuição da AppsFlyer. Use esse relatório quando precisar consultar gastos que talvez não apareçam nos relatórios vinculados a conversões. Entre em contato com seu representante da AppsFlyer para ativar o Google Ads e o Meta Ads nesse relatório. Consulte a <Anchor target="_blank" href="/marketers/pt/docs/set-up-and-use-roi360-cost-etl-reports#tabela-de-visão-geral-dos-tipos-de-relatório-de-cost-etl">comparação dos relatórios de Cost ETL</Anchor>.
* **Enviar eventos a uma network não ativa a coleta de custos dessa network.** Os postbacks enviam eventos de conversão à network, enquanto as integrações de custos recuperam os gastos dela. Configure cada recurso separadamente usando as tabelas de networks compatíveis acima. Por exemplo, o ChatGPT Ads pode receber postbacks de eventos do site, mas sua integração não fornece dados de custo.

<div data-zendesk-anchors="h_01M848YMJRZT29NXG1XKG33625=antes-de-come%C3%A7ar h_01M848YMJRFWGAVNPMWQCGZ8P7=configurar-postbacks h_01M848YMJRYG92N5WEBTJY95D9=evite-eventos-duplicados h_01M848YMJRBKKS7VF2YGBTXN3P=configurar-mensura%C3%A7%C3%A3o-de-custos h_01M848YMJRMDAZ5VHW9AHJNH2T=relat%C3%B3rios-e-limita%C3%A7%C3%B5es" />
