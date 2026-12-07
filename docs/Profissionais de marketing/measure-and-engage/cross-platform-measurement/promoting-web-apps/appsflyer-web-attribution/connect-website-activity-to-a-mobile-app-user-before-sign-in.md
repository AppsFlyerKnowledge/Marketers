---
title: Conecte a atividade no site ao usuário do app mobile antes do login
deprecated: false
hidden: false
metadata:
  keywords:
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
  created_at: '2026-11-25T18:36:33Z'
  edited_at: '2026-11-27T02:22:38Z'
  id: 53407359936401
  locale: pt
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/pt/articles/53407359936401
---
> **At a glance:** A AppsFlyer pode conectar a atividade de uma pessoa no site antes do login à mesma pessoa depois que ela instala e faz login no seu app mobile. Isso ajuda você a mensurar uma jornada web-to-app que começa antes de você saber que o usuário está conectado.

<div id="why-this-matters" />

## Por que isso é importante?

Imagine que uma pessoa chega ao seu site por uma campanha, visualiza produtos, instala seu aplicativo e faz uma compra. Ela pode clicar em um link de instalação ou sair do site e instalar o aplicativo mais tarde, sem clicar em nenhum link. Seu site registrou as visualizações dos produtos, e seu aplicativo registrou a compra. Se parecer que essas ações pertencem a pessoas diferentes, você não conseguirá ver todo o caminho da campanha até a compra.

A AppsFlyer pode conectar a atividade anterior no site à pessoa identificada quando ela faz login no aplicativo. Assim, você tem uma visão mais clara do caminho da campanha até as atividades nas duas plataformas, sem precisar criar essa conexão por conta própria.

Há três formas de conectar uma visita na web a uma instalação do aplicativo:

* **Com um clique:** O visitante clica em um link do Smart Banner ou do Smart Script que o leva ao aplicativo. O link leva a identidade do visitante do site ao aplicativo.
* **Sem clique:** O Smart Script pode <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors#impressions">registrar uma impressão</Anchor> quando o visitante visualiza o site. Se o rastreamento de impressões e a atribuição de view-through estiverem ativados, a AppsFlyer poderá associar uma instalação posterior do aplicativo a essa visita, mesmo sem um clique no link de instalação. A impressão usa o mesmo link do Smart Script e, por isso, também leva a identidade do visitante do site.
* **Do desktop com um QR code:** O visitante usa o celular para ler um QR code do Smart Script no site aberto no desktop. O QR code contém o mesmo link e, por isso, leva a identidade do visitante do site ao aplicativo.

<div id="before-you-start" />

## Antes de começar

* Seu site usa o <Anchor target="_blank" href="/marketers/pt/docs/integrate-appsflyer-web-sdk">AppsFlyer Web SDK</Anchor> para registrar as visitas e ações que você quer conectar.
* Seu site e seu app mobile pertencem à mesma linha de produtos, e a <Anchor target="_blank" href="/marketers/pt/docs/beta-user-based-cross-platform-attribution">atribuição cross-platform</Anchor> está configurada.
* Seu site usa o <Anchor target="_blank" href="/marketers/pt/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor> ou o <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors">Smart Script</Anchor> para jornadas web-to-app.
* Seu aplicativo envia um ID de usuário do cliente quando a pessoa faz login. O visitante não precisa fazer login no site primeiro.

<div id="set-up-the-connection" />

## Configurar a conexão

1. Confirme que o Web SDK registra as ações no site que você quer incluir na jornada.
2. Para todas as jornadas, com ou sem clique, peça ao desenvolvedor web que adicione o cookie first-party do visitante, gerado pelo Web SDK, ao link de saída do Smart Banner ou do Smart Script como `cookie_id`. Nenhuma das duas ferramentas adiciona esse valor automaticamente. No Smart Script, adicione o valor ao criar o link para que a impressão e o QR code também o incluam.
3. Para jornadas do Smart Script sem clique, peça ao seu desenvolvedor para <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors#impressions">chamar a função de impressão</Anchor> e ativar a atribuição de view-through. Smart Script não registra impressões só por estar instalado.
4. Confirme se o app mobile envia o ID de usuário do cliente quando ele faz login.

<div id="what-to-expect-and-limitations" />

## O que esperar e quais são as limitações

* **Momento do login:** A AppsFlyer só pode preencher um ID de usuário do cliente ausente em eventos anteriores do aplicativo dentro da <Anchor target="_blank" href="/marketers/pt/docs/beta-user-based-cross-platform-attribution">janela de processamento de 1 a 4 horas para enriquecimento do CUID</Anchor>. Se o aplicativo enviar o ID depois que a janela se fechar, o evento anterior do aplicativo não será atualizado retroativamente, e essa jornada não poderá ser conectada por meio desse evento. Envie o ID de usuário do cliente assim que ele estiver disponível após o login.
* **Janelas de atribuição mobile:** Um clique ou uma impressão só pode receber o crédito pela instalação se ainda estiver dentro da <Anchor target="_blank" href="/marketers/pt/docs/set-up-lookback-windows">janela de lookback aplicável à instalação mobile</Anchor>. Se o visitante não clicar e instalar o aplicativo depois que a janela de view-through da impressão do Smart Script terminar, essa impressão não poderá receber o crédito pela instalação, e o caminho sem clique não conectará essa visita à web à jornada no aplicativo. Um clique elegível pode ter prioridade sobre uma impressão e mudar qual campanha recebe o crédito.
* **Impressões na web mobile:** A <Anchor target="_blank" href="/marketers/pt/docs/set-up-smart-script-to-convert-web-visitors#impressions">atribuição de view-through</Anchor> do Smart Script funciona na web mobile, mas não em computadores.
* **Identidade do visitante:** O cookie de visitante do Web SDK deve ser incluído no link do Smart Banner ou do Smart Script. Se o cookie estiver ausente, a AppsFlyer não poderá usar esse clique ou essa impressão para conectar as ações anteriores no site ao usuário do aplicativo.

<div data-zendesk-anchors="h_01M89ZVSH8FG2BQEHZW32HW9SZ=por-que-isso-%C3%A9-importante h_01M89ZVSH8GR6Y63RH8Y8511CZ=antes-de-come%C3%A7ar h_01M89ZVSH8Z7T92GYAXS9PD77S=configurar-a-conex%C3%A3o h_01M89ZVSH83S5WM1NQGZ6ER0HE=o-que-esperar-e-quais-s%C3%A3o-as-limita%C3%A7%C3%B5es" />
