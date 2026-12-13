---
title: 'Boletín: reportes consolidados de Cost ETL con costo sin atribuir'
deprecated: false
hidden: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-11-09T15:44:20Z'
  edited_at: '2026-12-06T13:45:19Z'
  id: 52838594920465
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/52838594920465
---
| Sección. | Detalles |
| --- | --- |
| **¿Qué hay de nuevo?** | Cost ETL incorpora el costo de las campañas sin atribución (costo sin atribuir, reportado sin App ID) de Google, Meta y TikTok a los reportes Resumen, Geolocalización y Canal, junto con el costo de las campañas atribuidas (con App ID). Como parte de este cambio, queda en desuso el reporte Todos los costos, que muestra el costo total de las campañas obtenido de las API de Google, Meta y TikTok, sin filtrar por atribución.<br /><br />Hasta ahora, tenías que combinar el costo sin atribuir del reporte Todos los costos con el costo atribuido de los reportes de Cost ETL. Ahora AppsFlyer lo hace por ti de la forma más precisa y granular. Ya no necesitas combinar los datos de los dos reportes ni eliminar duplicados entre ellos para medir el costo de todas tus campañas de Google, Meta y TikTok. Así, la medición de costos con Cost ETL es más sencilla y la implementación resulta más fácil. |
| **Fecha de entrada en vigor** | La migración a los reportes consolidados se realizará en dos fases:<ul><li>**Fase 1:** El **7 de diciembre de 2026**, estos clientes reciben un correo electrónico con 40 días de antelación para prepararse. El **15 de enero de 2027**, AppsFlyer migra a todos los clientes de la fase 1 a los reportes consolidados y sus reportes All Cost quedan obsoletos.</li><li>**Fase 2:** El resto de los clientes de Cost ETL reciben los reportes consolidados durante el **primer semestre de 2027.**</li></ul> |
| **Acción requerida** | Si actualmente usas el reporte Todos los costos, AppsFlyer te migrará a los reportes consolidados según las fases de despliegue. No tienes que hacer nada para empezar a usarlos. Los clientes de la fase 1 tienen hasta el 17 de diciembre de 2026 para prepararse. Si recibes el correo electrónico y quieres que te migren antes del 17 de diciembre, ponte en contacto con tu customer success manager (CSM).<br /><br />**Para preparar tus pipelines de datos:**<ul><li>Elimina cualquier lógica interna que lea el costo de las campañas sin App ID del reporte All Cost.</li><li>Redirige los pipelines de BI, dashboards y scripts que leen datos de costo sin App ID del reporte All Cost a los reportes Summary, Geo y Channel.</li><li>Elimina cualquier lógica que combine o elimine duplicados de datos entre el reporte All Cost y los reportes Cost ETL. Ya no la necesitarás después de la consolidación.</li><li>Alinea cualquier lógica que dependa del esquema actual de Cost ETL o de los valores reportados con el esquema de los reportes consolidados. Para conocer las diferencias, consulta «Cambios en el esquema, los valores y la cobertura respecto al reporte de todos los costos».</li></ul> |
| **Lo que debes saber** | Recuerda lo siguiente:<ul><li>**A quién afecta:** Todos los clientes de Cost ETL reciben los reportes consolidados. Los pasos de la sección «Acción requerida» solo se aplican a los clientes que actualmente usan el reporte All Cost.</li><li>**Plataforma de engagement:** Los reportes consolidados incluyen una nueva dimensión opcional: **Plataforma de engagement**. Indica la plataforma en la que se mostró la campaña al usuario. AppsFlyer solo la reporta para el costo sin atribuir. Para incluirla, selecciona **Plataforma de engagement** en la página de configuración de los reportes de Cost ETL. AppsFlyer la añade como última columna de los reportes Channel y Geo. El reporte Resumen no lo incluye.</li><li>**Valores predeterminados:** El costo sin atribuir se reporta con el App ID `unknown`. La zona horaria (UTC) y la moneda (USD) son las mismas que en el reporte de todos los costos.</li><li>**Datos históricos:** AppsFlyer no rellena automáticamente las fechas de cola larga (días 14, 29 y 88) del costo sin atribuir durante los dos primeros meses tras el inicio de la migración.</li></ul><Image alt="image (33).png" src="https://files.readme.io/35d7d1347b55cf3644d596cf8b91cea57aab9da5ff0558f55a71cabdbc4ef9b8-52895775378321.png" width="371px" /><br /><br />La nueva dimensión **plataforma de engagement** de la sección **Dimensiones** de la página de configuración del reporte Cost ETL.<br /><br /><Image alt="Datos de ejemplo del reporte Geolocalización con las columnas app_id, media_source, date, campaign, cost, impressions, clicks, installs y engagement_platform. La columna campaign está enmascarada. Las seis filas muestran el valor unknown en app_id y cero instalaciones. La columna engagement_platform muestra connected_tv, desktop o mobile." src="https://files.readme.io/683e4d474fb62eabf51677c4af1585989ab05e97e97e7d6198fc26062181a311-52895775378705.png" width="371px" /><br /><br />Datos de ejemplo del reporte Geolocalización. La última columna, `engagement_platform`, indica dónde se mostró cada campaña. |

<div id="schema-value-and-coverage-changes-compared-to-the-all-cost-report" />

## Cambios en el esquema, los valores y la cobertura respecto al reporte de todos los costos

La tabla compara los reportes consolidados de Cost ETL con el reporte All Cost actual.

| Aspecto | Detalles | Reporte All Cost (actual) | Reportes consolidados de Cost ETL (después del cambio) |
| --- | --- | --- | --- |
| Cobertura | Dónde aparece el costo sin App ID | Solo en el reporte All Cost | En los reportes Summary, Geo y Channel |
| Cobertura (Meta) | Costo de Meta sin App ID, con granularidad de canal | No disponible | Disponible en el reporte Channel |
| Los valores | App ID para el costo sin App ID | `desconocido` | `desconocido` |
| Los valores | SO para el costo sin App ID | Vacío | `desconocido` |
| Esquema | Campo `engagement_platform` | Existe con el nombre anterior `platform`. Se reporta para el costo con y sin App ID. | Dimensión opcional que añades en la página de configuración del reporte Cost ETL. Se reporta como el último campo del esquema. Contiene valores solo para el costo sin atribución de Google, Meta y TikTok. |
| Cobertura tras la división de costos | Costo que Google, Meta y TikTok devuelven sin App ID y que ROI360 vincula con aplicaciones atribuidas de tu cuenta de anunciante con una integración de costos activa | Sin división de costos. Se reporta con App ID `unknown`. | Se reporta en las aplicaciones atribuidas correspondientes. AppsFlyer divide el costo entre ellas según la lógica de división de costos. Para obtener más información, consulta <Anchor target="_blank" href="/marketers/es/docs/roi360-cost-aggregation-overview#closed-beta--cost-split">Vista general de la agregación de costo en ROI360</Anchor>. |
| Cobertura tras la división de costos | Costo que Google, Meta y TikTok devuelven sin App ID y que corresponde a aplicaciones atribuidas fuera de tu cuenta de anunciante | Sin división de costos. Se reporta con App ID `unknown`. | No se incluye en los reportes consolidados porque no hay indicios claros de que el costo de esas campañas corresponda a tu cuenta de anunciante. |
| Cobertura tras la división de costos | Costo que Google, Meta y TikTok devuelven sin App ID y que corresponde a aplicaciones atribuidas sin una integración de costos activa | Sin división de costos. Se reporta con App ID `unknown`. | No se incluye en los reportes consolidados porque, al configurar la integración de costos, elegiste no medir el costo de esas aplicaciones. Para medir el costo de esas aplicaciones con ROI360, actualiza la integración de costos en la configuración de costos. Para obtener instrucciones, consulta <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data">Configurar la API de costo de ROI360 para medir datos de costo</Anchor>. |

<div id="faq" />

## Preguntas frecuentes

<Accordion title="¿A qué clientes afecta este cambio en la fase 1?">

La fase 1 afecta a los clientes que reciben el reporte de todos los costos y miden todo el costo de Google o Meta, incluidos los clientes que también miden todo el costo de TikTok. No afecta a los clientes que miden todo el costo de TikTok, pero solo el costo atribuido de Google y Meta, ni a otros clientes de Cost ETL. Esos clientes migran en la fase 2.

</Accordion>

<Accordion title="¿Qué ocurre cuando el reporte All Cost queda en desuso?">

El reporte All Cost deja de generarse en la carpeta o tabla All Cost para todos los clientes de Cost ETL que lo recibían hasta entonces. A partir de ese momento, AppsFlyer solo reporta el costo de las campañas sin atribución ni App ID en los reportes Summary, Geo y Channel de Cost ETL.

</Accordion>

<Accordion title="¿La consolidación y la entrada en desuso ocurren en la misma fecha?">

Sí. AppsFlyer pone en desuso el reporte All Cost cuando te migra a los reportes consolidados.

</Accordion>

<Accordion title="¿Qué debo hacer para que los datos sigan siendo compatibles con versiones anteriores tras los cambios?">

Redirige los flujos de datos de BI o dashboards que leen datos de costos sin App ID del reporte All Cost a los reportes de resumen, geolocalización y canal de Cost ETL. Elimina también la lógica de deduplicación que usas actualmente para conciliar los dos conjuntos de reportes.

</Accordion>

<Accordion title="¿Qué cambia en los reportes de Cost ETL?">

Los reportes consolidados añaden el campo opcional **engagement platform** y usan valores predeterminados para el costo sin App ID. Para consultar la comparación completa, sección por sección, consulta «Cambios en el esquema, los valores y la cobertura respecto al reporte All Cost» en este artículo.

</Accordion>

<Accordion title="¿Rellena AppsFlyer retroactivamente el costo sin atribuir de las fechas de cola larga?">

AppsFlyer no rellena automáticamente el costo sin atribuir de las fechas de cola larga (día 14, día 29 y día 88) durante los dos primeros meses después de que empiece la migración.

</Accordion>

<Accordion title="¿Puedo medir por canal el costo de Meta sin atribuir en los reportes consolidados?">

Sí. Los reportes consolidados te permiten medir el costo de las campañas de Meta sin atribución por canal y por geolocalización. El reporte All Cost no ofrece actualmente un desglose por canal para Meta.

</Accordion>

<div data-zendesk-anchors="h_01M70FXD8E2TVET4CDKS373VSX=cambios-en-el-esquema-los-valores-y-la-cobertura-respecto-al-reporte-de-todos-los-costos h_01M70FXD8EW3H3EV23P0TBXFBN=preguntas-frecuentes" />
