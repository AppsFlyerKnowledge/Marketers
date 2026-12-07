---
title: >-
  Boletín: reporte completo de los costos de las campañas de Meta no móviles en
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
  edited_at: '2026-11-14T04:11:01Z'
  id: 52545079276561
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/52545079276561
---
| **Sección** | **Detalles** |
| --- | --- |
| **Novedades** | Tras esta actualización, ROI360 reporta el costo total de las campañas de Meta no móviles en los reportes por canal y por geolocalización. Este cambio resuelve la discrepancia conocida entre el dashboard de Meta y los reportes por geolocalización y por canal.<br /><br />Meta reporta el costo de las campañas no móviles sin ID de app. ROI360 asigna este costo a las apps que tienen atribución en AppsFlyer y lo reparte entre ellas en proporción a las conversiones de cada una. Este enfoque se aplica tanto al reporte por geolocalización como al reporte por canal. Tras la actualización:<ul><li>El costo a nivel de campaña es el mismo en los reportes por geolocalización y por canal, ya que ambos incluyen todos los costos que reporta Meta.</li><li>El costo a nivel de app puede variar entre los reportes por geolocalización y por canal. ROI360 reparte el costo entre aplicaciones haciendo coincidir el desglose del costo con el desglose de conversiones. Como los dos reportes usan una granularidad distinta (geolocalización y canal), el desglose de conversiones por aplicación también difiere, por lo que el costo asignado a cada aplicación también es diferente.</li></ul> |
| **Fecha de entrada en vigor** | 9 de noviembre de 2026<br /><br />Los cambios se aplican de forma gradual. Se aplican a los datos nuevos a partir de ahora e incluyen la actualización retroactiva de los datos históricos de los últimos 7 días. |
| **Qué tienes que hacer** | Si aplicas una lógica interna para completar el costo de Meta en los reportes por canal y por geolocalización, elimínala cuando la actualización esté activa para no reportar un costo mayor del real. |
| **Lo que debes saber** | **Reporte por canal**<ul><li>Cambio: actualmente, ROI360 solo mide el costo que se puede asociar claramente a una app móvil (iOS o Android). Tras esta actualización, ROI360 reporta el costo total de las campañas de Meta no móviles e identifica las apps mediante los datos de atribución y la lógica de reparto de costos. Así se resuelve la discrepancia conocida con Meta.</li><li>Impacto: el costo total del reporte por canal aumenta a nivel de campaña y de app para coincidir con tu inversión real en Meta.</li></ul>Consulta el [ejemplo del reporte por canal](#REPLACE_CHANNEL_EXAMPLE_ID).<br /><br />**Reporte por geolocalización**<ul><li>Cambio: actualmente, el costo a nivel de geolocalización de las campañas de Meta no móviles solo está disponible para los clientes de la beta. Tras esta actualización, el costo a nivel de geolocalización está disponible para todos los clientes en el dashboard y en el reporte por geolocalización de Cost ETL. ROI360 reparte los costos entre las geolocalizaciones y las apps atribuidas mediante la lógica de reparto de costos.</li><li>Impacto: el costo total de Meta medido con granularidad por geolocalización aumenta a nivel de campaña y de app.</li></ul>Consulta el [ejemplo del reporte por geolocalización](#REPLACE_GEO_EXAMPLE_ID). |

<div id="examples" />

## Ejemplos

<div id="channel-report-example" />

### Ejemplo del reporte por canal

**Cuando el dashboard de Meta muestra el costo por dispositivo de impresión:**

| **Dispositivo de impresión** | **Costo** |
| --- | --- |
| iPhone | $100 |
| Android | $200 |
| Desktop | $50 |
| **Total** | **$350** |

**Antes de la actualización, ROI360 reporta un costo parcial:**

| **ID de app** | **Costo** |
| --- | --- |
| id12345 | $100 |
| android.com | $200 |
| **Total** | **$300** |

ROI360 solo reporta el costo que se puede asociar claramente a apps móviles. El resto no lo reporta. En este ejemplo, se trata de los $50 que Meta devolvió con impression device = desktop.

**Tras la actualización, ROI360 reporta todos los costos:**

| **ID de app** | **Ratio** | **Costo** |
| --- | --- | --- |
| id12345 | 0.3 | $105 |
| android.com | 0.6 | $210 |
| www.test.com | 0.1 | $35 |
| **Total** |  | **$350** |

ROI360 reporta todo el costo a nivel de campaña, en línea con los reportes de Meta. Reparte el costo entre las apps atribuidas (móviles y no móviles).

<div id="geo-report-example" />

### Ejemplo del reporte por geolocalización

**Cuando el dashboard de Meta muestra el costo por geolocalización:**

| **Geolocalización** | **Costo** |
| --- | --- |
| UK | $200 |
| BE | $150 |
| **Total** | **$350** |

**Tras la actualización, ROI360 reporta el costo por geolocalización y por app:**

| **Geolocalización** | **ID de app** | **Costo** |
| --- | --- | --- |
| UK | id12345 | $50 |
| Reino Unido | android.com | $150 |
| BE | id12345 | $50 |
| BE | android.com | $100 |
| **Total** |  | **$350** |

<div data-zendesk-anchors="h_01M6BT1WAPZBCJQMGSFEYNX4D4=ejemplos h_01M6BT1WAPJHDGF5N5SACGDWAX=ejemplo-del-reporte-por-canal h_01M6BT1WAP2PW79ZZPM4WD7SKK=ejemplo-del-reporte-por-geolocalizaci%C3%B3n" />
