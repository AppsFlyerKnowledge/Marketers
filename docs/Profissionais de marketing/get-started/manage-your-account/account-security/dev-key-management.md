---
title: Gerenciamento da Dev Key
metadata:
  keywords:
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2025-07-14T11:20:11Z'
  edited_at: '2026-11-17T03:31:32Z'
  id: 37139123425809
  locale: pt
  section: Account security
  section_id: 6551173202065
  url: https://support.appsflyer.com/hc/pt/articles/37139123425809
---
> **At a glance:** Controle e atualize a Dev Key do seu aplicativo diretamente em Configurações do aplicativo. Isso oferece mais flexibilidade e segurança.

<div id="what-is-a-dev-key" />

## O que é uma Dev Key?

A Developer Key (Dev Key) é um identificador exclusivo do seu aplicativo, usado para autenticar os dados de evento enviados pelo SDK e por integrações server-to-server (S2S) para a AppsFlyer. Ela é essencial para permitir a atribuição, as sessões e a mensuração de eventos in-app.  
Por padrão, todos os aplicativos da sua conta compartilham a mesma Dev Key. Mas, se necessário, você pode criar uma Dev Key exclusiva para cada aplicativo.  
Para dar a você mais controle, a página Dev Keys nas configurações do aplicativo permite que usuários administradores visualizem e gerenciem as Dev Keys, inclusive atualizando ou substituindo uma Dev Key existente.

<div id="where-to-find-your-dev-keys" />

## Onde encontrar suas Dev Keys

Na AppsFlyer, no menu lateral, selecione **Configurações** > **Configurações do aplicativo**. Na seção **Chaves de desenvolvimento**, clique em **Gerenciar chaves de desenvolvimento**.

<Image align="center" alt="1.png" src="https://files.readme.io/ef105191faf37d45dae70edae3e8c2f16d13830143d06d0d8efec0a33410a53f-53090709729681.png" width="3840px" />

<div id="dev-key-management" />

## Gerenciamento de Dev Key

Os administradores podem usar a página Dev Keys para:

* Gerar uma Dev Key exclusiva para um aplicativo específico.
* Atribuir uma Dev Key já em uso por outro aplicativo na conta.
* Executar até **2 Dev Keys por aplicativo ao mesmo tempo**. Ao atingir o limite, a opção **+ Adicionar chave de desenvolvimento** fica desativada até que você revogue uma das chaves existentes.

<Image align="center" alt="2.png" src="https://files.readme.io/c62b2c6dbb53eb244e1123735ba257c90f4cea6970618f2baaf43635c9b2d30b-53090709729937.png" width="3840px" />

<div id="why-you-might-need-to-change-your-dev-key" />

### Por que talvez você precise alterar sua Dev Key

Você pode querer alterar sua Dev Key por vários motivos:

* **Segurança**: altere a chave se ela tiver sido exposta para evitar o acesso não autorizado.
* **Transferências de conta**: Gere uma nova Dev Key após mover um aplicativo para uma conta diferente, para alinhá-la com a conta atual.
* **Granularidade**: atribua chaves exclusivas por aplicativo para simplificar o monitoramento, a solução de problemas ou o controle de acesso.

<div id="how-to-run-two-dev-keys-in-parallel" />

### Como executar duas Dev Keys em paralelo

Você pode executar duas Dev Keys em paralelo por até 90 dias durante a migração. As duas chaves funcionam ao mesmo tempo. Assim, você não perde tráfego enquanto a atualização é disponibilizada aos usuários.

<div id="important" />

> 🚧 **Importante:**
>
> Assim que você gera uma segunda chave, ela fica pronta para receber tráfego, sem uma etapa de ativação separada nem período de espera. Ela não receberá tráfego até que você a implemente, mas fica pronta imediatamente. Isso significa que, mesmo que você gere uma nova chave antes de estar pronto e não a implemente, a contagem regressiva de 90 dias da chave existente começará. Por isso, gere uma nova chave somente quando estiver pronto para iniciar a integração.

1. Na AppsFlyer, no menu lateral, selecione **Configurações > Configurações do aplicativo**. Na seção **Chaves de desenvolvimento**, clique em **Gerenciar chaves de desenvolvimento**.
2. Clique em **+ Adicionar chave de desenvolvimento**.

   <Image align="center" alt="3.png" src="https://files.readme.io/fdcb720dc9ce03bbf395ae249e91e5c8a5716edf94b95c9f2b6a9ed8cb7b8055-53090738904337.png" width="3840px" />
3. Escolha uma opção:
   * **Gerar uma nova chave de desenvolvimento:** cria uma chave nova e exclusiva para este aplicativo.
   * **Usar uma chave de desenvolvimento existente:** atribui uma chave já usada por outro aplicativo da sua conta.
4. Se quiser, dê um nome à chave (por exemplo, "Chave de produção de agosto de 2026"). Se você pular esta etapa, uma chave será gerada automaticamente. Você pode alterar o rótulo de qualquer chave a qualquer momento, inclusive de uma chave revogada.

   <Image align="center" alt="4.png" src="https://files.readme.io/2845c359cd2cb3846e40f57bbeaa628f7aed97209414b14e393f17422fe594f8-53090709730449.png" width="3840px" />
5. Confirmar. As duas chaves agora estão **ativas**. Sua chave anterior passa a exibir imediatamente uma contagem regressiva, e a AppsFlyer a revoga automaticamente após 90 dias, a menos que você a revogue antes.
6. Na etapa **Enviar ao desenvolvedor**, clique no ícone de cópia para copiar a nova chave. A chave aparece mascarada na tela, e cada chave da lista Chaves de desenvolvedor também tem um ícone de cópia.
7. Forneça a nova chave ao desenvolvedor para que ele a adicione à configuração do SDK do seu aplicativo. Em seguida, lance a versão atualizada do aplicativo.

   <Image align="center" alt="5.png" src="https://files.readme.io/24b0a0694852a3d4d38b5053419a287109f554f3686d0aea97904000357ac37b-53090709730705.png" width="1920px" />
8. Quando a nova versão estiver disponível e o tráfego tiver migrado, volte à página Chaves de desenvolvedor e revogue a chave antiga (consulte "Revogar uma chave de desenvolvedor" abaixo — esta etapa é manual, tem efeito imediato e não pode ser desfeita).
9. Se você não revogar a chave antiga manualmente, a AppsFlyer a revoga automaticamente 90 dias depois que você gerar a nova chave.

   <Image align="center" alt="6.png" src="https://files.readme.io/709686b74f28a040b8725153d0fa072acd7ccba241209f573737500434f01466-53090738904721.png" width="3840px" /> <Image align="center" alt="7.png" src="https://files.readme.io/c16a5fa8c851d3bab57e1e57fb145550e3cf94b79c2cf6b76fa6e57c59f42af1-53090709732241.png" width="3840px" />

<div id="note" />

> 📘 **Atenção**
>
> * As duas chaves aceitam tráfego do SDK, de servidor para servidor (S2S) e sem SDK durante todo o período em que ficam ativas em paralelo. Os usuários que ainda não atualizaram o aplicativo continuam usando a chave antiga normalmente. Os usuários com a nova versão do aplicativo usam a nova chave. Não há interrupção na coleta de dados durante essa janela, inclusive nas integrações S2S (API2): a chave antiga continua válida e aceita tráfego até que você a revogue.
> * Uma chave recém-gerada pode levar até 30 minutos para se propagar completamente. Isso não causa interrupção nos seus dados, pois as duas chaves já recebem tráfego em paralelo durante essa janela.

<div id="revoking-a-dev-key" />

### Revogar uma chave de desenvolvedor

A revogação de uma chave de desenvolvedor é **imediata e permanente**.

<div id="important-1" />

> 🚧 **Importante:**
>
> Antes de revogar a chave antiga, confirme se a nova chave está recebendo dados: verifique se há eventos associados a ela no dashboard ou nos relatórios de dados brutos. Essa é sua proteção real contra a perda de dados durante a transição. Depois que você revogar uma chave, não há como desfazer.

* Assim que você clicar em **Revogar** e confirmar, a chave para de aceitar tráfego imediatamente. A partir desse momento, a AppsFlyer rejeita qualquer evento, sessão ou chamada S2S que ainda use essa chave.
* Você só pode revogar uma chave enquanto existirem duas chaves ativas.
* Você verá esta confirmação antes de revogar: *"Tem certeza de que deseja revogar esta chave de desenvolvedor? [Rótulo da outra chave] continuará sendo sua chave de desenvolvedor ativa para este aplicativo. Isso entra em vigor imediatamente e não pode ser desfeito."*
* **Se você revogar a chave errada por engano:** não poderá restaurá-la por conta própria. Entre em contato com o suporte, que pode encaminhar o caso para P&D para uma reativação manual no backend. No entanto, isso só pode ser feito até 90 dias após a revogação. Depois dessa janela, a AppsFlyer exclui permanentemente o valor subjacente à chave, e ninguém pode restaurá-la.

<div id="auto-revocation-reverting-and-limits" />

### Revogação automática, reversão e limites

**Revogação automática após 90 dias**

* Se você não revogar manualmente a chave antiga, a AppsFlyer a revogará automaticamente 90 dias após o momento em que você gerar a nova chave — não após integrá-la nem lançar o aplicativo.
* A revogação automática funciona exatamente como a revogação manual: é imediata, não há período de carência e se aplicam as mesmas regras de reativação em até 90 dias após a revogação.
* Se a atualização do seu aplicativo não tiver sido disponibilizada para todos até o 90º dia, as versões que ainda usam a chave antiga deixarão de reportar dados quando a AppsFlyer revogar a chave automaticamente.

**As duas chaves ficam ativas automaticamente, sem uma etapa de ativação manual**

* Assim que você gera uma segunda chave ou atribui uma chave existente como segunda chave, ela fica ativa e pronta para receber tráfego. Não há uma etapa de ativação.
* O prazo de 90 dias para sua chave atual começa a contar assim que você gera a nova chave, mesmo que ainda não a tenha implementado. Por isso, gere a segunda chave quando estiver pronto para integrá-la.

**Reverter uma rotação**

* Se houver algum problema com a integração da nova chave, revogue a chave **nova**. Sua chave antiga volta a ser a única chave ativa, e o prazo de 90 dias deixa de contar.
* Você pode fazer isso a qualquer momento durante a janela de 90 dias, desde que não tenha revogado a chave antiga.
* Se você já revogou a chave antiga, não pode revertê-la por conta própria. Entre em contato com o suporte até 90 dias após a revogação para solicitar a reativação.

**Você nunca ficará sem uma chave funcional**

A AppsFlyer nunca permite que uma revogação manual, automática ou acionada por API deixe um aplicativo sem uma chave de desenvolvedor funcional. 

<Image align="center" alt="8.png" src="https://files.readme.io/1e9dc65d6e1ccb7c6ffe56bdc8a4439c59c563f0f03c2495c26097c46796aab0-53090709732497.png" width="3840px" />

<div id="legacy-pending-dev-keys-before-november-2-2026" />

### Chaves de desenvolvedor pendentes legadas (antes de 2 de novembro de 2026)

Antes de 2 de novembro de 2026, uma segunda Dev Key permanecia **Pendente** até que alguém a ativasse. Esse estado não existe mais. As novas chaves de desenvolvedor ficam ativas assim que você as gera.

Se você tinha uma chave **Pending** em 2 de novembro de 2026, a AppsFlyer a cancelou automaticamente. Sua chave ativa original não foi afetada e continua sendo sua principal chave de desenvolvedor.

Uma chave cancelada deixa de funcionar e não aparece mais na sua lista de chaves de desenvolvedor. A AppsFlyer mantém esse registro. Para restaurar uma chave cancelada, entre em contato pelo e-mail [hello@appsflyer.com](mailto:hello@appsflyer.com), e o suporte da AppsFlyer coordenará essa restauração.

Para fazer a rotação de uma chave, siga as etapas em [Como executar duas chaves de desenvolvedor em paralelo](#como-executar-duas-dev-keys-em-paralelo).

<div data-zendesk-anchors="what-is-a-dev-key=o-que-%C3%A9-uma-dev-key h_01K04ARS7NRB6H9JVPAZNXE36H=o-que-%C3%A9-uma-dev-key where-to-find-your-dev-keys=onde-encontrar-suas-dev-keys h_01K0BS18HAZ2QK2ADHEZAH5QNF=onde-encontrar-suas-dev-keys dev-key-management=gerenciamento-de-dev-key h_01K04ASZEQHRAE4AVS88NMTTC4=gerenciamento-de-dev-key why-you-might-need-to-change-your-dev-key=por-que-talvez-voc%C3%AA-precise-alterar-sua-dev-key h_01K09HM57MXQY4R3MCVB4KCV1G=por-que-talvez-voc%C3%AA-precise-alterar-sua-dev-key how-to-run-two-dev-keys-in-parallel=como-executar-duas-dev-keys-em-paralelo h_01K1RUN2PAR6LKEY9F87VW0WQB=como-executar-duas-dev-keys-em-paralelo h_01K1RUN3D74VZP6XG29MC5JY7T=importante h_01K1RUN4E85WYQ7XH39ND6KZ8U=aten%C3%A7%C3%A3o revoking-a-dev-key=revogar-uma-chave-de-desenvolvedor h_01K1RUN5F96XZR8YJ40OE7LA0V=revogar-uma-chave-de-desenvolvedor h_01K1RUN7H18ZBT0AL62QG9NC2X=importante-1 auto-revocation-reverting-and-limits=revoga%C3%A7%C3%A3o-autom%C3%A1tica-revers%C3%A3o-e-limites h_01K1RUN6G07YAS9ZK51PF8MB1W=revoga%C3%A7%C3%A3o-autom%C3%A1tica-revers%C3%A3o-e-limites h_01M59SH9GR32BNFYSTZXK6V3JM=chaves-de-desenvolvedor-pendentes-legadas-antes-de-2-de-novembro-de-2026" />
