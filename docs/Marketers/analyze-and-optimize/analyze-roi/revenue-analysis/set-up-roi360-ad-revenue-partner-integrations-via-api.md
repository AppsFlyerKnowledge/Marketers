---
title: >-
  Configura mediante API las integraciones de Partners de ingresos por anuncios
  de ROI360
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
  edited_at: '2026-12-10T13:54:41Z'
  id: 9901416616465
  locale: es
  section: Revenue analysis
  section_id: 6551069075089
  url: https://support.appsflyer.com/hc/es/articles/9901416616465
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **At a glance:** Crea, actualiza, consulta y elimina integraciones con partners de ingresos por anuncios de varias aplicaciones a la vez con la API de integraciones de ingresos por anuncios.

> 📘 **Note**
>
> Requiere ROI360.

<div id="about-the-api" />

## Acerca de la API

Usa la API de integraciones de ingresos por anuncios para gestionar integraciones de ingresos por anuncios de forma masiva, en lugar de hacerlo una a una en la plataforma. Con una sola llamada a la API, puedes:

* Crear o actualizar integraciones para una o varias aplicaciones y uno o varios partners
* Consultar las integraciones de aplicaciones concretas o de todas las aplicaciones de tu cuenta
* Eliminar las integraciones de aplicaciones concretas para todos los partners o solo para algunos

Para cada aplicación y partner, puedes configurar un tipo de integración:

| Tipo de integración (en la plataforma) | Valor de la API | Credenciales del partner | Evento de origen |
| --- | --- | --- | --- |
| Nivel agregado por API S2S | `aggregate_s2s` | Obligatorio | Obligatorio |
| Nivel de dispositivo por API S2S | `device_s2s` | Obligatorio | - |
| Nivel de impresión (por SDK) | `impression_sdk` | - | - |
| Nivel de impresión (por SDK) con nivel de dispositivo (por API S2S) | `impression_sdk_and_device_s2s` | Obligatorio | - |

Para saber más sobre cada tipo de integración, consulta <Anchor target="_blank" href="/marketers/es/docs/roi360-guide-ad-revenue-attribution">Tipos de integración para la atribución de ingresos por publicidad</Anchor>.

<div id="before-you-begin" />

## Antes de comenzar:

* Obtén el token de la API V2. Solo el administrador de la cuenta puede recuperarlo. <Anchor target="_blank" href="/marketers/es/docs/managing-appsflyer-tokens">Más información</Anchor>
* Decide qué partners y tipos de integración necesitas para cada aplicación. No todos los partners son compatibles con todos los tipos de integración. Consulta la <Anchor target="_blank" href="/marketers/es/docs/roi360-guide-ad-revenue-attribution#af-accordion-13">lista de partners integrados de ingresos por publicidad</Anchor>.
* Obtén las credenciales de la API de cada partner. No necesitas credenciales para la integración a nivel de impresión mediante SDK.
* Para la integración a nivel agregado por API S2S, elige el evento fuente (por ejemplo, `af_app_opened`). Los ingresos por publicidad se registran como `<source_event>_monetized`.

<div id="set-up-integrations-via-api" />

## Configura integraciones mediante API

1. Prepara la lista de integraciones: App ID, partner, tipo de integración, credenciales y evento fuente (cuando sea necesario).
2. Dale a tu desarrollador el token de la API V2 y esta lista.
3. Pide a tu desarrollador que siga las instrucciones de la <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview">API de integraciones de ingresos por publicidad</Anchor> en DevHub. Las credenciales que necesita cada partner figuran en <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-credentials">Credenciales de los partners</Anchor>.
4. Comprueba las integraciones en AppsFlyer: **Configuración** > **Configuración de ingresos** > **Ingresos por publicidad**, o mediante la API para obtener integraciones.

Se aplican las mismas reglas que en la plataforma. Por ejemplo, si usas una plataforma de mediación, no mantengas integraciones independientes para las redes que gestiona; así evitarás duplicar los datos.

<div id="when-changes-take-effect" />

## Cuándo entran en vigor los cambios

| Acción | Entrada en vigor |
| --- | --- |
| Crear una nueva integración | Inmediatamente |
| Actualizar una integración existente (incluido cambiar el tipo de integración) | A las 00:00 UTC del día siguiente |
| Eliminar integración | Inmediatamente |

<div id="specs-and-limitations" />

## Especificaciones y limitaciones

| Especificaciones | Observaciones |
| --- | --- |
| Límite de llamadas | Hasta 1.000 integraciones en una sola llamada de creación o actualización. |
| Todo o nada | Si falla una integración en una llamada, no se aplica ninguna de las integraciones de esa llamada. |
| Actualizar | Una actualización sustituye por completo la integración existente de esa aplicación y ese partner (tipo de integración, credenciales y evento fuente). |
| Activar / desactivar | No es compatible. Para detener una integración, elimínala. |
| Credenciales | No se devuelve en la API Get integrations. |
| Estado y Probar conexión | Disponible solo en la plataforma. |
| Partners que usan OAuth | Las integraciones a nivel agregado mediante la API S2S para Meta ads, Google AdMob y Google Ad Manager utilizan OAuth, por lo que solo puedes configurarlas en la plataforma. Las integraciones de Google AdMob a nivel de impresión mediante el SDK se pueden configurar a través de la API. |
| API v1.0 | Ya no está disponible. Si la has usado, consulta <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/adrevenue-integrations-v2-overview#migrating-from-api-v10">Migrating from API v1.0</Anchor>. |

<div data-zendesk-anchors="h_01M7Q5YRV84ZB53RN272R6DMXS=acerca-de-la-api h_01M7Q5YRV8RNTSCXFJN6CVYA1R=antes-de-comenzar h_01M7Q5YRV8SDXX547RNRB3WAQD=configura-integraciones-mediante-api h_01M7Q5YRV8XETQHWV928BHM9D6=cu%C3%A1ndo-entran-en-vigor-los-cambios h_01M7Q5YRV8TK6RHDSH5QSKJMTM=especificaciones-y-limitaciones" />
