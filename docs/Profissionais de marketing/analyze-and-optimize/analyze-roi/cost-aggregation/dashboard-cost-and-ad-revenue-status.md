---
title: Dashboard - Status de custo e receita de anúncios
metadata:
  keywords:
    - ad revenue
    - cost
    - Advertisers
    - Agencies
    - Xpend
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - Agencies
    - ROI360
  created_at: '2020-12-23T12:52:57Z'
  edited_at: '2026-11-12T03:25:23Z'
  id: 360016789458
  locale: pt
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/pt/articles/360016789458
---
> **Resumo:** anunciantes e agências podem verificar o status das integrações de custo e receita de anúncios.

<div id="cost-and-ad-revenue-integration-status" />

## Status das integrações de custo e receita de anúncios

* O dashboard exibe o status de operação atual das suas integrações de custo/receita de anúncios.
  * Os anunciantes veem os status de todos os aplicativos, canais de mídia e agências na conta.
  * As agências veem os status de todos os aplicativos e canais de mídia com que trabalham.
* As integrações de receita de anúncios são listadas pelo canal de mídia de receita de anúncios, não pelo canal de mídia de aquisição de usuários.
* Para integrações que exigem ações corretivas, a ação necessária será exibida.
* Para ver o status de custo e receita de anúncios, no menu lateral da AppsFlyer, selecione **Configurações** > **Status de custo e receita de anúncios**.
* A imagem e a tabela a seguir mostram em detalhes os componentes do dashboard.

<div id="cost--ad-revenue-status-dashboard" />

#### Dashboard do status de custo e receita de anúncios

<Image align="center" alt="cost_and_ad_revenue_status_dashboard.jpg" src="https://files.readme.io/da713daae6c7044e8e4f32274520961e1b43c183d8e4cb95f58854cb614efb39-360016000898.jpg" />

| Seção | Descrição |
| --- | --- |
| <span id="a-filters"></span>A. Filtros | <ul><li>Aplicativo</li><li>Agências</li><li>Canal de mídia</li><li>Status</li><li>Tipo de integração (custo ou receita de anúncios)</li><li>Problema</li></ul> |
| <span id="b-headline-metrics"></span>B. Métricas principais | <ul><li>**Total de integrações**: Número de aplicativos/parceiros para os quais a integração está habilitada, independentemente do status. Por exemplo, se você tiver aplicativos Android e iOS, ambos integrados ao Meta Ads, o total de integrações será dois.</li><li>**Ação necessária**: Número de aplicativos e canais de mídia na sua conta com problemas de API que precisam ser atualizados.</li><li>**Aviso**: Número de integrações para as quais não há dados disponíveis ou que estão enfrentando um erro temporário de rede.</li><li>**Aguardando sincronização**: Número de integrações que estão conectadas, mas ainda aguardam a coleta de dados. Pode levar até 24 horas para ver os dados na AppsFlyer.</li><li>**Ativo**: Número de parceiros com as APIs de custo/receita de anúncios sincronizadas e em operação.</li></ul> |
| <span id="c-status"></span>C. Status | Cada status tem uma tabela separada no dashboard com todas as integrações que se aplicam. Para ver as definições de status, consulte as métricas principais acima.<ul><li>**Ação necessária**</li><li>**Atenção**</li><li>**Aguardando sincronização**</li><li>**Ativa**</li></ul> |
| <span id="d-columns"></span>D. Colunas | Cada seção de status contém várias colunas:<ul><li>Canal de mídia</li><li>Aplicativo: app com integração de API de dados de custo ou receita de anúncios.</li><li>Última sincronização: momento mais recente em que os dados foram recebidos.</li><li>Tipo de integração:<ul><li>Custo</li><li>Receita de anúncios (atrib.): significa que a receita de anúncios é atribuída ao canal de mídia de aquisição de usuários</li><li>Receita de anúncios (agreg.): significa que a receita de anúncios é agregada com base na fonte de monetização (o canal de mídia que exibiu o anúncio)</li></ul></li><li>Custo/receita da campanha (com base na API): custo da campanha ou receita de anúncios do aplicativo por canal de mídia nos últimos 7 dias.</li><li>Problema: veja a lista abaixo.</li><li>Ação: ação necessária para habilitar os dados, se houver um problema na integração da API. Clicar em **Reconectar** leva à ação necessária.</li></ul> |
| <span id="e-problem"></span>E. Problema | <ul><li>**Credenciais inválidas**: A AppsFlyer não consegue obter dados por meio da API porque as credenciais não são válidas. Conecte-se novamente usando as credenciais corretas.</li><li>**Aguardando a primeira sincronização**: Aguardando a coleta inicial de dados do parceiro. Volte novamente em algumas horas.</li><li>**Não habilitada**: O anunciante ou a agência recebeu tráfego e mais de 20 instalações desse parceiro nos últimos 28 dias, mas a integração de custo não está ativada. Habilite a integração de custo.</li><li>**Sem dados**: A integração está ativa, mas o parceiro não está retornando dados.<ul><li>Para receber uma notificação quando o problema ocorrer, ative o alerta por e-mail de falha nos dados de receita de anúncios.</li></ul></li><li>**Não disponível**: A integração está ativa, mas não há dados de custos do parceiro nos últimos 30 dias devido à ausência de campanhas ativas.</li><li>**Problema de rede**: Existe um problema temporário com este parceiro. Verifique novamente daqui a algumas horas.</li><li>**Erro geral**: Existe um problema temporário com este parceiro. Entre em contato com a equipe de suporte.</li><li>**Versão antiga da API**: Verifique a integração e atualize as credenciais da API.</li><li>**Configuração inválida**: Nome do evento configurado não encontrado para atribuição de receita. Verifique a configuração e atualize o nome da fonte do evento.</li><li>**Integração desativada**: Conecte novamente sua integração.</li><li>**Restrito pelo parceiro**: Sua conta não está habilitada no sistema do parceiro para obter dados de custos. Entre em contato com o parceiro.</li><li>**Integração suspensa**: A integração do parceiro permaneceu com o status “Atenção” por 30 dias consecutivos. Conecte-se novamente ao parceiro.<ul><li>Para receber uma notificação quando o problema ocorrer, ative o alerta por e-mail de falha nos dados de receita de anúncios.</li><li>**Observação**: Após 180 dias, parceiros com uma integração suspensa não são exibidos no dashboard de status.</li></ul></li><li>**Incompatibilidade entre API e atribuição**: A API do parceiro não está retornando dados de custo correspondentes. Isso acontece porque:<ul><li>Você integrou uma conta de anúncios do parceiro diferente ao fazer login na AppsFlyer (por exemplo, uma outra conta de anúncios da Meta). Verifique se você conectou a conta de anúncios correta do parceiro.</li><li>Um dos campos de credenciais na integração de custos do parceiro está incorreto. Por exemplo, o bundle ID. Verifique e corrija as credenciais da integração.</li></ul></li><li>**Erro de configuração**: A API do parceiro não está retornando dados. Isso acontece porque:<ul><li>Suas campanhas estão pausadas e não há dados disponíveis.</li><li>Você integrou uma conta de anúncios do parceiro diferente ao fazer login na AppsFlyer (por exemplo, uma outra conta de anúncios da Meta). Verifique se você conectou a conta de anúncios correta do parceiro.</li><li>Um dos campos de credenciais na integração de custos do parceiro está incorreto. Por exemplo, o bundle ID. Verifique e corrija as credenciais da integração.</li></ul></li></ul> |

<div data-zendesk-anchors="cost-and-ad-revenue-integration-status=status-das-integra%C3%A7%C3%B5es-de-custo-e-receita-de-an%C3%BAncios h_01HKW10FWXCZ1QFFJA1FTYH50F=status-das-integra%C3%A7%C3%B5es-de-custo-e-receita-de-an%C3%BAncios cost-ad-revenue-status-dashboard=dashboard-do-status-de-custo-e-receita-de-an%C3%BAncios h_01HKW10FWXGWHSQKFTHRDHGWSP=dashboard-do-status-de-custo-e-receita-de-an%C3%BAncios" />
