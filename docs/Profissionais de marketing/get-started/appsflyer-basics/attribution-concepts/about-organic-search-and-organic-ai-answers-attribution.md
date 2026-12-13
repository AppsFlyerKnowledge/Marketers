---
title: Sobre a atribuição da busca orgânica e das respostas orgânicas de IA
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
  created_at: '2026-11-01T17:06:19Z'
  edited_at: '2026-11-11T02:13:45Z'
  id: 52556274395537
  locale: pt
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/pt/articles/52556274395537
---
> **At a glance:** Use a atribuição da busca orgânica (SEO) e das respostas orgânicas de IA (AEO) para ver quais mecanismos de busca e mecanismos de resposta de IA enviam tráfego não pago para o seu site e aplicativo. Atribua as conversões na web, as instalações do aplicativo e os reengajamentos in-app a elas.

<div id="about-seo-and-aeo-attribution" />

## Sobre a atribuição de SEO e de AEO

Um usuário faz uma pesquisa no Google ou uma pergunta ao ChatGPT e clica em um resultado que leva ao seu site. A AppsFlyer credita as visitas e conversões no seu site, as instalações e as aberturas do aplicativo ao mecanismo de busca ou ao mecanismo de resposta de IA.

<div id="supported-user-journeys" />

## Jornadas do usuário compatíveis

Cada jornada começa quando um usuário faz uma pesquisa em um mecanismo de busca compatível ou uma pergunta a um mecanismo de resposta de IA compatível. Se a resposta incluir um link não pago e o usuário clicar nele, uma das três jornadas poderá ocorrer:

| Jornada | O que a AppsFlyer mensura | Implementação necessária |
| --- | --- | --- |
| O usuário acessa o seu site | Visitas à web e conversões na web, como cadastros e compras | SDK de atribuição web da AppsFlyer ou integração server-to-server (S2S) |
| O usuário acessa o seu site e clica em um botão de download que leva à loja de aplicativos | Instalações de aplicativos | SDK mobile da AppsFlyer e Smart Script 2.10.3 ou versões posteriores, com a opção **canal de mídia para instalações via busca orgânica** ativada |
| O usuário acessa o seu site e é direcionado para o aplicativo instalado | Reengajamentos in-app (aberturas do aplicativo) | SDK da AppsFlyer para Android e iOS 6.12.1 ou versões posteriores, além de App Links e Universal Links |

<div id="use-case-1-web-measurement" />

## 1º caso de uso: Mensuração web

Atribua as visitas e conversões na web ao mecanismo de busca ou mecanismo de resposta de IA de origem do usuário.

**Pré-requisitos:**

* SDK de atribuição web da AppsFlyer ou integração server-to-server (S2S). Saiba mais em <Anchor target="_blank" href="/marketers/pt/docs/web-performance-measurement-overview">Mensuração da performance web - Visão geral</Anchor>.

**Como funciona:**

1. Um usuário clica em um resultado de busca não pago ou em um link de resposta de IA e acessa o seu site.
2. O SDK de atribuição web ou a integração S2S lê o referenciador da web, ou seja, o campo que mostra a origem do usuário. A AppsFlyer atribui a visita na web ao canal de mídia de SEO ou AEO correspondente.
3. Se o usuário concluir uma ação relevante depois, como se cadastrar ou fazer uma compra, a AppsFlyer atribuirá o evento ao mecanismo de busca ou mecanismo de resposta de IA.

<Image align="center" alt="Google Chrome 2026-11-01 19.17.00.png" src="https://files.readme.io/62c5484c5da854dda37a25e681befe49d9f42ae03d2124f7eff513eb7a3c6630-52588347122577.png" width="2266px" />

Saiba mais sobre a <Anchor target="_blank" href="/marketers/pt/docs/about-traffic-source-resolution#etapa-2-identificação-de-fontes-de-mídia">identificação de fontes de tráfego</Anchor>.

<div id="use-case-2-app-install-measurement" />

## 2º caso de uso: Mensuração de instalação do aplicativo

Atribua instalações do app ao mecanismo de busca ou mecanismo de respostas de IA que levou o usuário ao seu site.

**Pré-requisitos:**

* SDK mobile da AppsFlyer
* Smart Script 2.10.3 ou versões posteriores da AppsFlyer, com a opção **canal de mídia para instalações via busca orgânica** ativada

**Como funciona:**

1. Um usuário clica em um resultado de pesquisa não pago ou em um link de resposta de IA e acessa seu site.
2. A página um botão de download com o Smart Script integrado em segundo plano. O usuário não tem seu app instalado, sendo direcionado para a loja de aplicativos.
3. O Smart Script cria um link de atribuição da AppsFlyer. Seu canal de mídia (`pid`) se baseia no referenciador da web, ou seja, na página de origem do usuário. Por exemplo, um usuário vem de google.com e a visita não tem indicadores pagos (`pid`, parâmetros UTM, `gclid`, `gbraid` ou `wbraid`). O Smart Script pode definir `pid=google_organic_seo`.
4. O usuário instala o aplicativo e o abre pela primeira vez. A AppsFlyer pode atribuir a instalação ao clique e credita o mecanismo de busca ou o mecanismo de resposta de IA que direcionou o usuário para o seu site.

<Image align="center" alt="Google Chrome 2026-11-01 19.18.06.png" src="https://files.readme.io/8247f06616323e07fe6c4d00bca81ac965b6955ef46f2d8554c245ade866b70a-52588347123601.png" width="2250px" />

Saiba mais sobre como <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors#seo-referrer-mapping">configurar o Smart Script para converter visitantes da web</Anchor>.

<div id="use-case-3-app-re-engagement-measurement" />

## 3º caso de uso: mensuração de reengajamento in-app

Atribua aberturas feitas por usuários que já têm o aplicativo instalado.

**Pré-requisitos:**

* SDK da AppsFlyer para Android e iOS 6.12.1 ou versões posteriores
* Conteúdo do site mapeado para o conteúdo do aplicativo usando App Links e Universal Links

**Como funciona:**

1. Um usuário clica em um resultado de pesquisa não pago ou em um link de resposta de IA.
2. O conteúdo do seu site está mapeado para o seu app, que já está instalado no dispositivo do usuário. O link abre o app diretamente no conteúdo relevante.
3. O app é aberto por meio do deep linking. O referenciador da web, ou seja, a página de origem do usuário, é enviado para a AppsFlyer. Com ele, atribuímos a abertura do app ao mecanismo de pesquisa ou mecanismo de resposta de IA correspondente.

<Image align="center" alt="Google Chrome 2026-11-01 19.18.53.png" src="https://files.readme.io/28b9c4eddb17c2eb6a63ad1c52158b03200bb45bd079d969e72652c94ed6614a-52588347124113.png" width="2227px" />

Saiba mais sobre como <Anchor target="_blank" href="/marketers/pt/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">configurar a atribuição de reengajamento da busca orgânica (SEO) e das respostas orgânicas de IA (AEO)</Anchor>.

<div id="data-availability" />

## Disponibilidade de dados

O tráfego de SEO e AEO aparece na AppsFlyer da seguinte forma:

* **Dashboards e relatórios:** Os mecanismos de pesquisa aparecem como `<search engine>_organic_seo`, por exemplo `google_organic_seo`. Os mecanismos de resposta de IA aparecem como `<AI engine>_organic_aeo`, por exemplo, `chatgpt_organic_aeo`.
* **Relatórios de dados brutos:** O campo `channel` é `seo` para tráfego de mecanismos de busca e `aeo` para tráfego de mecanismos de resposta de IA.

<div id="supported-search-engines-and-ai-answer-engines" />

## Mecanismos de busca e mecanismos de resposta de IA compatíveis

A AppsFlyer atribui tráfego dos mecanismos a seguir.

**Mecanismos de busca:** Google, Bing, Yahoo, Ask, DuckDuckGo, Yandex, Naver, Daum, Baidu, Ecosia, Coccoc, Sogou e Yahoo Japan.

**Mecanismos de resposta de IA:** ChatGPT, Claude, Perplexity, Manus, Copilot, Gemini, Grok e DeepSeek.

<div id="faq" />

## Perguntas frequentes

<div id="is-there-an-additional-fee-for-seo-and-aeo-attribution" />

### Existe uma taxa adicional para atribuição de SEO e de AEO?

Não. Já está tudo incluído na sua assinatura. As conversões orgânicas são contabilizadas no seu pacote da mesma forma que as conversões não orgânicas.

<div id="can-i-customize-the-seo-or-aeo-media-source-name" />

### Posso personalizar o nome do canal de mídia de SEO ou AEO?

Não. O nome do canal de mídia é definido pela AppsFlyer.

<div id="does-appsflyer-attribute-an-install-when-the-user-taps-an-install-button-shown-in-the-search-results" />

### A AppsFlyer atribui uma instalação quando o usuário clica no botão "Instalar" exibido nos resultados de busca?

Não. Nesse fluxo, não é possível coletar as informações necessárias para atribuição.

<div id="is-keyword-search-term-or-prompt-data-available" />

### Os dados de palavras-chave, termos de pesquisa ou prompts estão disponíveis?

Não. O referenciador da web não inclui essas informações.

<div id="see-also" />

## Veja também

* <Anchor target="_blank" href="/marketers/pt/docs/about-traffic-source-resolution">Sobre a identificação de fontes de tráfego</Anchor>
* <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors">Configure o Smart Script para converter visitantes da web</Anchor>
* <Anchor target="_blank" href="/marketers/pt/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">Configure a atribuição de reengajamento da busca orgânica (SEO) e das respostas orgânicas de IA (AEO)</Anchor>
* <Anchor target="_blank" href="/marketers/pt/docs/appsflyer-attribution-model">Modelo de atribuição da AppsFlyer</Anchor>

<div data-zendesk-anchors="h_01M6C15DBDG1JVJ11WZ2ZB5A0R=sobre-a-atribui%C3%A7%C3%A3o-de-seo-e-de-aeo h_01M6C15DBDFD0H52Y2V2X9J89K=jornadas-do-usu%C3%A1rio-compat%C3%ADveis h_01M6C15DBDKJH8NN771ED3ZWVX=1%C2%BA-caso-de-uso-mensura%C3%A7%C3%A3o-web h_01M6C15DBDY5Y4KM23NBYN12RH=2%C2%BA-caso-de-uso-mensura%C3%A7%C3%A3o-de-instala%C3%A7%C3%A3o-do-aplicativo h_01M6C15DBDK3HC4SD9X9V7BGWD=3%C2%BA-caso-de-uso-mensura%C3%A7%C3%A3o-de-reengajamento-in-app h_01M6C15DBDSSBM7JK28KT01EA9=disponibilidade-de-dados h_01M6C15DBDQSE84ZGBJ7EBHR99=mecanismos-de-busca-e-mecanismos-de-resposta-de-ia-compat%C3%ADveis h_01M6C15DBDFQ4R4CE8021ANQ8Z=perguntas-frequentes h_01M6C15DBDP74VR7JTPMMDP91H=existe-uma-taxa-adicional-para-atribui%C3%A7%C3%A3o-de-seo-e-de-aeo h_01M6C15DBDSVC2E5HTRPJ27PM2=posso-personalizar-o-nome-do-canal-de-m%C3%ADdia-de-seo-ou-aeo h_01M6C15DBD6Q000S8S8VZ2PEK9=a-appsflyer-atribui-uma-instala%C3%A7%C3%A3o-quando-o-usu%C3%A1rio-clica-no-bot%C3%A3o-instalar-exibido-nos-resultados-de-busca h_01M6C15DBDQ2JPM01NX82N110A=os-dados-de-palavras-chave-termos-de-pesquisa-ou-prompts-est%C3%A3o-dispon%C3%ADveis h_01M6C15DBD6442ATGZVZNZKGJ9=veja-tamb%C3%A9m" />
