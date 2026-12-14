---
title: 'Integraciones web: postbacks y medición de costo, clics e impresiones'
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
  edited_at: '2026-12-10T14:37:41Z'
  id: 53311983866385
  locale: es
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/es/articles/53311983866385
---
> **At a glance:** Conecta la aplicación de tu sitio web con las ad networks para enviar eventos de conversión para optimizar campañas y recopilar datos de costo, clics e impresiones de campañas para la medición del performance.

Los postbacks y el costo requieren integraciones independientes. Configura cada función que necesites para cada red.

| Integración | Qué hace | Dónde configurarlo |
| --- | --- | --- |
| Devoluciones de mensajes | Envía desde AppsFlyer a la ad network los eventos del sitio web que selecciones. | **Colaborar > Integraciones de partners** |
| Costo | Recopila el costo de la ad network para generar informes en AppsFlyer. Requiere ROI360. | **Configuración > ROI360 > Configuración de costo** o la pestaña **Costo** del partner |
| Clics e impresiones | Recopila clics e impresiones de la ad network para generar informes en AppsFlyer. No requiere ROI360. | la pestaña **Costo** del partner para clientes sin ROI360 |

<div id="before-you-begin" />

## Antes de comenzar:

* Crea una aplicación de sitio web en AppsFlyer y configura la medición web con la <Anchor target="_blank" href="/marketers/es/docs/onboard-web-performance-measurement#lista-de-comprobación-para-la-configuración-de-la-atribución-web-de-appsflyer">checklist de onboarding web</Anchor>.
* Para los postbacks, asegúrate de que los eventos del sitio web que quieras reenviar se envíen a AppsFlyer mediante el <Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk#5-configurar-y-registrar-eventos">Web SDK</Anchor> o la <Anchor target="_blank" href="/marketers/es/docs/server-to-server-s2s-api-for-web-performance-measurement#medir-un-evento">Web S2S API</Anchor>.
* Para la medición de costo, asegúrate de que tu cuenta tenga ROI360 y de que tu rol de usuario tenga el permiso **Conexiones de costo**.

<div id="set-up-postbacks" />

## Configurar postbacks

Las siguientes redes son compatibles con los postbacks de eventos del sitio web. Sigue la guía enlazada para configurar las credenciales de la red, la asignación de eventos y las campañas.

| Ecomonline | Guía de configuración |
| --- | --- |
| Anuncios de Google | <Anchor target="_blank" href="/marketers/es/docs/google-ads-adwords-create-web-campaigns-for-website-apps#configura-la-integración-de-google-ads-en-appsflyer">Google Ads: crea campañas web para aplicaciones web</Anchor> |
| Anuncios de Meta | <Anchor target="_blank" href="/marketers/es/docs/meta-ads-create-web-campaigns-for-website-apps#parte-1-configura-la-integración-de-meta-ads-en-appsflyer">Meta Ads: crea campañas web para aplicaciones web</Anchor> |
| TikTok for Business | <Anchor target="_blank" href="/marketers/es/docs/tiktok-for-business-create-web-campaigns-for-website-apps#parte-1-configura-la-integración-de-tiktok-web-ads-en-appsflyer">TikTok: crea campañas web para aplicaciones web</Anchor> |
| Snapchat | <Anchor target="_blank" href="/marketers/es/docs/snapchat-create-web-campaigns-for-website-apps#parte-1-configura-la-integración-de-anuncios-de-snapchat-en-appsflyer">Snapchat: crea campañas web para aplicaciones web</Anchor> |
| Pinterest | <Anchor target="_blank" href="/marketers/es/docs/pinterest-create-a-website-app-integration#configurar-la-integración">Pinterest: crea una integración para una aplicación web</Anchor> |
| ChatGPT Anuncios (OpenAI) | <Anchor target="_blank" href="/marketers/es/docs/chatgpt-ads-openai-integration-setup#integra-tu-sitio-web">Configuración de la integración de ChatGPT Ads</Anchor> |
| Smadex | Selecciona Smadex para tu aplicación web en **Integraciones de partners** y completa la configuración de la integración. |

1. En **Colaborar > Integraciones de partners**, selecciona tu aplicación web y busca el partner en la pestaña **Marketplace**.
2. Abre la integración y activa **Activar partner**.
3. Introduce las credenciales que requiere la red.
4. En los ajustes de postbacks de eventos, asigna cada evento del sitio web de AppsFlyer al evento correspondiente del partner. Estos ajustes pueden aparecer como **Postbacks de eventos in-app**, incluso para aplicaciones web.
5. Selecciona los eventos y los datos de eventos que quieres enviar mediante las opciones disponibles para esa red y, después, guarda la integración.
6. Completa cualquier configuración adicional en la plataforma de la red (como crear y asignar acciones de conversión para Google Ads).

Activar un partner no hace que se reenvíen automáticamente todos los eventos del sitio web. Los eventos deben estar asignados y cumplir la configuración de postbacks de la integración. Las visitas y las sesiones no se reenvían automáticamente. Para enviar una visualización de página, <Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk#5-configurar-y-registrar-eventos">repórtala como un evento del sitio web</Anchor> y asígnala.

<div id="prevent-duplicate-events" />

### Evitar eventos duplicados

Si ya envías eventos del sitio web a una ad network mediante su píxel del navegador, asegúrate de que no contabilice dos veces el mismo evento cuando reciba también un postback de AppsFlyer. Envía el mismo ID único de evento a través del píxel de la red y de AppsFlyer. AppsFlyer incluye este ID en el postback para que la red reconozca ambos reportes como el mismo evento y los deduplique. Con el <Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk#5-configurar-y-registrar-eventos">SDK web</Anchor>, envía el ID como af\_customer\_event\_id dentro de eventValue. Con la <Anchor target="_blank" href="/marketers/es/docs/server-to-server-s2s-api-for-web-performance-measurement#medir-un-evento">API S2S web</Anchor>, envía af\_customer\_event\_id en el nivel superior del payload del evento. Sigue las indicaciones de la red para configurar el píxel y cumplir los requisitos de deduplicación.

<div id="set-up-cost-measurement" />

## Configuración de la medición de costos

Las siguientes redes son compatibles con integraciones de costos para la web. En algunas redes, debes seleccionar integraciones distintas para recopilar costos y enviar postbacks web. Por ejemplo, Google Ads utiliza googleadwords\_int para los costos y googleads\_int para los postbacks web. Utiliza la integración de costos indicada en la siguiente tabla.

| Ecomonline | Integración de costos | Guía de configuración |
| --- | --- | --- |
| Anuncios de Google | googleadwords\_int | <Anchor target="_blank" href="/marketers/es/docs/google-ads-adwords-create-web-campaigns-for-website-apps#mide-los-datos-de-rendimiento-web-con-el-costo-web">Guía de Google Ads Web</Anchor> |
| Anuncios de Meta | facebook\_int | <Anchor target="_blank" href="/marketers/es/docs/meta-ads-create-web-campaigns-for-website-apps#medir-datos-de-atribución-web-con-costo-web">Guía de Meta Ads Web</Anchor> |
| TikTok for Business | tiktokglobal\_int | <Anchor target="_blank" href="/marketers/es/docs/tiktok-for-business-create-web-campaigns-for-website-apps#mide-el-costo-los-clics-y-las-impresiones">Guía de TikTok Web</Anchor> |
| Snapchat | "snapchat\_int" | <Anchor target="_blank" href="/marketers/es/docs/snapchat-create-web-campaigns-for-website-apps#medir-datos-de-atribución-web-con-costo-web">Guía de Snapchat Web</Anchor> |
| Display & Video 360 (DV360) | Selecciona DV360 en **Configuración de costos**. | <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#crear-una-nueva-integración-de-costos-de-api">Configurar la API de costos de ROI360</Anchor>; Configuración de costos de DV360 |
| X Ads (anteriormente Twitter Ads) | Selecciona X Ads en **Configuración de costos**. | <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#crear-una-nueva-integración-de-costos-de-api">Configurar la API de costos de ROI360</Anchor>; <Anchor target="_blank" href="/marketers/es/docs/x-ads-formerly-twitter-ads-integration-setup#cost-tab">Configuración de costos de X Ads</Anchor> |

Las referencias de DV360 y X Ads tratan sobre sus integraciones generales. Para las aplicaciones de sitio web, estas redes admiten la integración de costos, pero no figuran en la lista anterior de redes compatibles con postbacks web.

1. Ve a **Configuración > ROI360 > Configuración de costos** y haz clic en **+ Nueva integración**, o abre una conexión existente para la cuenta publicitaria.
2. Selecciona la fuente de medios y autentícate con la ad network. Utiliza la integración de costos indicada arriba, no la entrada independiente de postbacks web.
3. Selecciona tu aplicación de sitio web entre las aplicaciones incluidas en la conexión y guarda los cambios.
4. Incluye el ID de la campaña (af\_c\_id) en la URL de la página de destino de tu campaña para que los costos se puedan asociar a la atribución web. Incluye la jerarquía completa de la campaña para asociar los datos con mayor detalle. Sigue la guía específica de la red y las <Anchor target="_blank" href="/marketers/es/docs/choose-attribution-parameters-for-landing-page-urls#parámetros-pid-y-utm-compatibles">indicaciones sobre los parámetros de la URL de la página de destino</Anchor>.
5. Si utilizas Cost ETL con el paquete avanzado de ROI360, añade tu aplicación web a la lista de aplicaciones incluidas en la configuración de Cost ETL. Sigue las instrucciones de <Anchor target="_blank" href="/marketers/es/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl">Configurar y usar reportes de Cost ETL de ROI360</Anchor>.

<div id="reporting-and-limitations" />

## Reportes y limitaciones

* **Los reportes de costos de las campañas requieren conversiones atribuidas.** En los reportes de costos web vinculados a la atribución, AppsFlyer incluye los costos de las campañas con al menos una conversión atribuida. Para identificar la campaña y asociar su costo a la actividad del sitio web, incluye los parámetros de atribución necesarios, entre ellos el ID de campaña (af\_c\_id), en las URL de tus páginas de destino. Si habilitas la integración de costos sin configurar estas URL, los costos de las campañas pueden faltar en tus reportes o aparecer sin asociar. Sigue las <Anchor target="_blank" href="/marketers/es/docs/choose-attribution-parameters-for-landing-page-urls#parámetros-pid-y-utm-compatibles">indicaciones sobre los parámetros de las URL de las páginas de destino</Anchor>.
* **Cost ETL ofrece un reporte independiente para las campañas sin conversiones atribuidas.** El **reporte de todos los costos** muestra los costos directamente de Google Ads, Meta Ads y TikTok sin requerir atribución de AppsFlyer. Úsalo cuando necesites consultar gastos que pueden no aparecer en los reportes vinculados a conversiones. Ponte en contacto con tu representante de AppsFlyer para habilitar Google Ads y Meta Ads en este reporte. Consulta la <Anchor target="_blank" href="/marketers/es/docs/set-up-and-use-roi360-cost-etl-reports#tabla-con-el-resumen-de-los-tipos-de-reporte-de-cost-etl">comparación de los reportes de Cost ETL</Anchor>.
* **Enviar eventos a una red no habilita la recopilación de costos de esa red.** Los postbacks envían eventos de conversión a la red, mientras que las integraciones de costos obtienen de ella los datos de gasto. Configura cada función por separado utilizando las tablas de redes compatibles anteriores. Por ejemplo, ChatGPT Ads puede recibir postbacks de eventos del sitio web, pero su integración no proporciona datos de costo.

<div data-zendesk-anchors="h_01M848YMJRZT29NXG1XKG33625=antes-de-comenzar h_01M848YMJRFWGAVNPMWQCGZ8P7=configurar-postbacks h_01M848YMJRYG92N5WEBTJY95D9=evitar-eventos-duplicados h_01M848YMJRBKKS7VF2YGBTXN3P=configuraci%C3%B3n-de-la-medici%C3%B3n-de-costos h_01M848YMJRMDAZ5VHW9AHJNH2T=reportes-y-limitaciones" />
