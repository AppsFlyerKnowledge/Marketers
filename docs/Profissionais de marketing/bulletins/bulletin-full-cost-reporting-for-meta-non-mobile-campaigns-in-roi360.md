---
title: >-
  Boletim: relatório completo de custos para campanhas não mobile da Meta no
  ROI360
deprecated: false
hidden: false
metadata:
  keywords:
    - Cost
    - ROI360
    - Meta
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
  created_at: '2026-11-01T08:56:35Z'
  edited_at: '2026-11-09T01:50:03Z'
  id: 52545079276561
  locale: pt
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/pt/articles/52545079276561
---
| **Seção** | **Informações** |
| --- | --- |
| **Novidade** | Após esta atualização, o ROI360 passou a reportar o custo total das campanhas não mobile da Meta nos relatórios de canal e geolocalização. Essa mudança corrige a discrepância identificada entre o dashboard da Meta e os relatórios de geolocalização e canal.<br /><br />A Meta reporta o custo de campanhas não mobile sem App IDs. O ROI360 associa esse custo aos aplicativos com atribuição na AppsFlyer e o distribui proporcionalmente às conversões de cada app. Essa abordagem se aplica aos relatórios de geolocalização e canal. Depois da atualização:<ul><li>O custo no nível da campanha é o mesmo nos relatórios de geolocalização e canal porque ambos incluem todos os custos reportados pela Meta.</li><li>O custo no nível do aplicativo pode diferir entre os relatórios de geolocalização e canal. O ROI360 distribui os custos entre os aplicativos, alinhando a divisão dos custos à divisão das conversões. Como os dois relatórios usam granularidades diferentes (geolocalização e canal), a divisão das conversões por aplicativo é distinta. Portanto, o custo alocado para cada aplicativo também é distinto.</li></ul> |
| **Data de vigência** | 9 de novembro de 2026<br /><br />As mudanças serão implementadas gradualmente. Elas se aplicam aos novos dados a partir de agora e atualizam retroativamente os dados históricos dos últimos 7 dias. |
| **O que você precisa fazer** | Se você aplica uma lógica interna para completar o custo da Meta nos relatórios de canal e geolocalização, remova essa lógica após a atualização para evitar que os custos sejam reportados acima do valor real. |
| **O que você precisa saber** | **Relatório de canal**<ul><li>Mudança: hoje, o ROI360 mensura apenas o custo que pode ser atribuído a um aplicativo mobile (iOS ou Android). Após a atualização, o ROI360 passa a reportar o custo total das campanhas não mobile da Meta e identifica os aplicativos correspondentes com base nos dados de atribuição e na lógica de distribuição de custos. Isso elimina a divergência identificada em relação aos dados da Meta.</li><li>Impacto: o custo total no relatório de canal aumenta nos níveis de campanha e aplicativo para corresponder ao seu investimento real na Meta.</li></ul>Para ver um exemplo, consulte um [relatório de canal](#REPLACE_CHANNEL_EXAMPLE_ID).<br /><br />**Relatório de geolocalização**<ul><li>Mudança: hoje, o custo no nível de geolocalização para campanhas não mobile da Meta está disponível apenas para clientes beta. Após a atualização, o custo no nível de geolocalização fica disponível para todos os clientes no dashboard e no relatório geolocalização do Cost ETL. O ROI360 aloca custos entre geolocalizações e aplicativos atribuídos usando a lógica de divisão de custos.</li><li>Impacto: o custo total mensurado da Meta com granularidade de geolocalizações aumenta nos níveis de campanha e aplicativo.</li></ul>Para ver um exemplo, consulte um [relatório de geolocalização](#REPLACE_GEO_EXAMPLE_ID). |

<div id="examples" />

## Exemplos

<div id="channel-report-example" />

### Relatório de canal

**Quando o dashboard da Meta mostra o custo por dispositivo de impressão:**

| **Dispositivo de impressão** | **Custo** |
| --- | --- |
| iPhone | US$ 100 |
| Android | US$ 200 |
| Desktop | US$ 50 |
| **Total** | **US$ 350** |

**Antes da atualização, o ROI360 reporta o custo parcial:**

| **App ID** | **Custo** |
| --- | --- |
| id12345 | US$ 100 |
| android.com | US$ 200 |
| **Total** | **US$ 300** |

O ROI360 reporta apenas os custos que podem ser claramente atribuídos a aplicativos mobile. Ele não reporta o restante. Nesse exemplo, isso corresponde aos US$ 50 que a Meta retornou com dispositivo de impressão = desktop.

**Após a atualização, o ROI360 reporta todos os custos:**

| **App ID** | **Taxa** | **Custo** |
| --- | --- | --- |
| id12345 | 0,3 | US$ 105 |
| android.com | 0,6 | US$ 210 |
| www.test.com | 0,1 | US$ 35 |
| **Total** |  | **US$ 350** |

O ROI360 reporta o custo total no nível da campanha, em conformidade com os dados reportados pela Meta. Ele divide o custo entre os aplicativos atribuídos (mobile e não mobile).

<div id="geo-report-example" />

### Exemplo de relatório por geolocalização

**Quando o dashboard da Meta mostra o custo por geolocalização:**

| **Geolocalização** | **Custo** |
| --- | --- |
| UK | US$ 200 |
| BE | US$ 150 |
| **Total** | **US$ 350** |

**Depois da atualização, o ROI360 reporta o custo por geolocalização e aplicativo:**

| **Geolocalização** | **App ID** | **Custo** |
| --- | --- | --- |
| UK | id12345 | US$ 50 |
| UK | android.com | US$ 150 |
| BE | id12345 | US$ 50 |
| BE | android.com | US$ 100 |
| **Total** |  | **US$ 350** |

<div data-zendesk-anchors="h_01M6BT1WAPZBCJQMGSFEYNX4D4=exemplos h_01M6BT1WAPJHDGF5N5SACGDWAX=relat%C3%B3rio-de-canal h_01M6BT1WAP2PW79ZZPM4WD7SKK=exemplo-de-relat%C3%B3rio-por-geolocaliza%C3%A7%C3%A3o" />
