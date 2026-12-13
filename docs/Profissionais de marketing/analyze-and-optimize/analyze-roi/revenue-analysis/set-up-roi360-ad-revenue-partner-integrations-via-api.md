---
title: Configure integrações de parceiros de receita de anúncios do ROI360 via API
metadata:
  keywords:
    - ad revenue
    - Premium
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2022-10-16T14:53:47Z'
  edited_at: '2026-11-20T01:04:17Z'
  id: 9901416616465
  locale: pt
  section: Revenue analysis
  section_id: 6551069075089
  url: https://support.appsflyer.com/hc/pt/articles/9901416616465
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** Crie, atualize, consulte e exclua integrações de parceiros de receita de anúncios para vários aplicativos de uma só vez usando a API de integrações de receita de anúncios.

> 📘 **Note**
>
> Requer o ROI360.

<div id="about-the-api" />

## Sobre a API

Use a API de integrações de receita de anúncios para gerenciar essas integrações em massa, em vez de configurá-las uma por uma na plataforma. Com uma única chamada de API, você pode:

* Criar ou atualizar integrações para um ou mais aplicativos e parceiros
* Consultar as integrações de aplicativos específicos ou de todos os aplicativos da sua conta
* Excluir integrações de aplicativos específicos para todos os parceiros ou apenas alguns deles

Para cada aplicativo e parceiro, você pode definir um tipo de integração:

| Tipo de integração (como na plataforma) | Valor da API | Credenciais do parceiro | Evento fonte |
| --- | --- | --- | --- |
| Nível agregado via S2S API | `aggregate_s2s` | OBRIGATÓRIA | OBRIGATÓRIA |
| Nível do dispositivo via S2S API | `device_s2s` | OBRIGATÓRIA | - |
| Nível de impressão via SDK | `impression_sdk` | - | - |
| Nível de impressão (via SDK) com nível de dispositivo (via S2S API) | `impression_sdk_and_device_s2s` | OBRIGATÓRIA | - |

Para saber mais sobre cada tipo de integração, consulte <Anchor target="_blank" href="/marketers/pt/docs/roi360-guide-ad-revenue-attribution">Tipos de integração para atribuição de receita de anúncios</Anchor>.

<div id="before-you-begin" />

## Antes de começar

* Obtenha o token da API V2. Somente o administrador da conta pode recuperar o token. <Anchor target="_blank" href="/marketers/pt/docs/managing-appsflyer-tokens">Saiba mais</Anchor>
* Para cada aplicativo, decida quais parceiros e tipos de integração você precisa. Nem todos os parceiros são compatíveis com todos os tipos de integração. Consulte a <Anchor target="_blank" href="/marketers/pt/docs/roi360-guide-ad-revenue-attribution#af-accordion-13">lista de parceiros integrados de receita de anúncios</Anchor>.
* Obtenha as credenciais de API de cada parceiro. Você não precisa de credenciais para o nível de impressão via SDK.
* Para o nível agregado via S2S API, escolha o evento-fonte (por exemplo, `af_app_opened`). A receita de anúncios é registrada como `<source_event>_monetized`.

<div id="set-up-integrations-via-api" />

## Configurar integrações pela API

1. Prepare a lista de integrações com o App ID, o parceiro, o tipo de integração, as credenciais e o evento de origem (quando necessário).
2. Forneça ao seu desenvolvedor o token da API V2 e essa lista.
3. Peça ao seu desenvolvedor que siga as instruções da <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview">API de integrações de receita de anúncios</Anchor> no DevHub. As credenciais necessárias para cada parceiro estão listadas em <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-credentials">Credenciais dos parceiros</Anchor>.
4. Confira as integrações na AppsFlyer: **Configurações** > **Configurações de receita** > **Receita de anúncios**, ou com a API Get integrations.

As regras são as mesmas da plataforma. Por exemplo, se você usa uma plataforma de mediação, não mantenha integrações separadas para as networks que ela intermedeia, para evitar dados duplicados.

<div id="when-changes-take-effect" />

## Quando as alterações entram em vigor

| Action | Entra em vigor |
| --- | --- |
| Criar nova integração | Instantaneamente |
| Atualizar uma integração existente (inclusive para alterar o tipo de integração) | Às 00:00 UTC do dia seguinte |
| Excluir integração | Instantaneamente |

<div id="specs-and-limitations" />

## Especificações e limitações

| Especificação | Observações |
| --- | --- |
| Limite de chamadas | Até 1.000 integrações em uma única chamada de criação ou atualização. |
| Tudo ou nada | Se uma integração em uma chamada falhar, nenhuma das integrações dessa chamada será aplicada. |
| Atualizar | Uma atualização substitui por completo a integração existente desse aplicativo e parceiro (tipo de integração, credenciais e evento de origem). |
| Ativar / desativar | Não compatível Para interromper uma integração, exclua-a. |
| Credenciais | A API de consulta de integrações não retorna essa informação. |
| Status e teste de conexão | Disponível somente na plataforma. |
| Parceiros OAuth | As integrações via API S2S em nível agregado com Meta Ads, Google AdMob e Google Ad Manager usam OAuth, então você só pode configurá-las na plataforma. As integrações com o Google AdMob em nível de impressão via SDK podem ser configuradas pela API. |
| API v1.0 | Não mais disponível. Se você usou a API, consulte <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview#migrating-from-api-v10">Como migrar da API v1.0</Anchor>. |

<div data-zendesk-anchors="h_01M7Q5YRV84ZB53RN272R6DMXS=sobre-a-api h_01M7Q5YRV8RNTSCXFJN6CVYA1R=antes-de-come%C3%A7ar h_01M7Q5YRV8SDXX547RNRB3WAQD=configurar-integra%C3%A7%C3%B5es-pela-api h_01M7Q5YRV8XETQHWV928BHM9D6=quando-as-altera%C3%A7%C3%B5es-entram-em-vigor h_01M7Q5YRV8TK6RHDSH5QSKJMTM=especifica%C3%A7%C3%B5es-e-limita%C3%A7%C3%B5es" />
