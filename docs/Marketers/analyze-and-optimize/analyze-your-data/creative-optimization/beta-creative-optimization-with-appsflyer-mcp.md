---
title: '[Beta] Optimización creativa con MCP de AppsFlyer'
deprecated: false
hidden: false
metadata:
  keywords:
    - Beta feature
    - Marketers
    - Creative Optimization
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Creative Optimization
    - pm-amit-strul
  created_at: '2026-11-18T13:26:52Z'
  edited_at: '2026-12-10T14:37:36Z'
  id: 53150478996497
  locale: es
  section: Creative Optimization
  section_id: 4419063475217
  url: https://support.appsflyer.com/hc/es/articles/53150478996497
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** Usa MCP de AppsFlyer para acceder a los datos de optimización creativa y analizarlos directamente desde tu herramienta de IA conectada, mediante lenguaje natural. Compara la performance de los creativos, identifica tendencias, recupera recursos creativos y usa herramientas de IA compatibles para crear reportes y automatizar análisis recurrentes.

<Embed title="[Beta] Optimización creativa con MCP de AppsFlyer" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

> 📘 **Note**
>
> **Caso de éxito:** <Anchor target="_blank" href="https://www.appsflyer.com/customers/exmox/">exmox ahorra 40 horas a la semana con Creative MCP</Anchor>


<div id="overview" />

## Visión general

MCP de AppsFlyer te permite analizar datos de optimización creativa de distintas fuentes de medios, campañas y aplicaciones sin tener que abrir dashboards ni exportar reportes manualmente. Puedes consultar métricas de performance, comparar atributos de los creativos, analizar eventos in-app e identificar los creativos con mejor performance o posibles signos de fatiga creativa.

Puedes acceder a la Optimización creativa mediante tu conexión actual con MCP de AppsFlyer. No necesitas configurar otra conexión.

<div id="key-features" />

## Características principales

Con la Optimización creativa en MCP de AppsFlyer, puedes:

* **Analizar la performance de los creativos:** Obtén métricas como el gasto, las instalaciones, el costo por instalación (CPI), el retorno de la inversión publicitaria (ROAS), la retención y los ingresos.
* **Analizar eventos in-app:** Compara la performance de los creativos según eventos como compras, registros y finalización de niveles.
* **Comparar los atributos de los creativos:** Desglosa los resultados por nombre, tipo, tamaño, duración, orientación, antigüedad y pantalla final.
* **Acceder a los recursos creativos:** Obtén enlaces a los recursos creativos junto con los datos de performance.
* **Identifica tendencias de performance:** Compara los resultados a lo largo del tiempo para identificar los creativos con mejor performance y posibles signos de fatiga creativa.
* **Crea reportes:** Usa herramientas de IA compatibles para crear reportes con métricas de performance, vistas previas de los creativos y gráficos.
* **Automatiza el análisis:** Usa las funciones de programación y automatización de las plataformas de IA compatibles para crear reportes o alertas periódicas.

<div id="prerequisites" />

## Requisitos previos

Asegúrate de que se llamó a:

* Tu cuenta tiene una suscripción activa a Optimización creativa.
* Las fuentes de medios pertinentes están conectadas a Optimización creativa.
* Tu herramienta de IA está conectada a MCP de AppsFlyer. Para obtener más información, consulta <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">MCP de AppsFlyer</Anchor>.
* Tu usuario de AppsFlyer tiene permiso para acceder a las aplicaciones que quieres analizar.

<div id="analyze-creative-performance" />

## Analiza el rendimiento creativo

Puedes usar MCP de AppsFlyer para acceder a los datos de optimización creativa y analizarlos directamente desde tu herramienta de IA conectada, mediante lenguaje natural. Cuando tu herramienta de IA esté conectada a MCP de AppsFlyer, introduce un prompt que describa los datos que quieres recuperar. La herramienta de IA utiliza `get_creative_performance` para obtener los datos pertinentes de Optimización creativa.

<div id="examples-of-use-cases-and-prompts" />

## Ejemplos de casos de uso y prompts

| Caso de uso | Descripción | Ejemplo de prompt | Respuesta de IA esperada |
| --- | --- | --- | --- |
| Las creatividades con mayor performance | Ordena los creativos según sus métricas de performance para identificar los que generan los mejores resultados. | "¿Qué creativos tuvieron el mejor rendimiento por ROAS D30 el mes pasado para Mypets.android.com?" | Una lista de creativos ordenados por ROAS D30, con el gasto y las instalaciones. |
| Las creatividades con mayor performance | Ordena los creativos según sus métricas de performance para identificar los que generan los mejores resultados. | «Muéstrame los cinco creativos con más ingresos en D7 e incluye los enlaces a sus recursos creativos». | Los cinco creativos con más ingresos en D7, con enlaces a sus recursos. |
| Comparar formatos y atributos de los creativos | Compara la performance entre distintos tipos de creativos y atributos para identificar diferencias en los resultados. | «¿Qué tipo de creativo tuvo el CPI más bajo en Estados Unidos el trimestre pasado?» | Una comparación del CPI por tipo de creativo. |
| Comparar formatos y atributos de los creativos | Compara la performance entre distintos tipos de creativos y atributos para identificar diferencias en los resultados. | «¿Qué pantallas finales de vídeo generaron la mayor retención, desglosada por antigüedad del creativo?» | Una comparación de la retención por pantalla final y antigüedad del creativo. |
| Identificar la fatiga creativa | Analiza cómo cambia el performance a lo largo del tiempo para identificar los creativos que muestran signos de pérdida de eficacia. | «Muéstrame los creativos de Meta que llevan más de dos semanas en circulación y cuyo ROAS está disminuyendo». | Una lista de los creativos que cumplen los criterios, con sus tendencias de ROAS. |
| Analiza los eventos in-app | Compara el performance de los creativos a partir de los eventos in-app relevantes para tu negocio. | «¿Qué creativos generaron más primeros depósitos el mes pasado y cuál fue el coste por primer depósito?» | Un desglose de los primeros depósitos y del coste por evento para cada creativo. |
| Evaluar creativos recién lanzados | Compara los creativos lanzados recientemente con los datos históricos de performance. | «¿Qué creativos se detectaron por primera vez en los últimos 14 días y acumulan al menos 200 $ de gasto? Compara su CPI y ROAS con los valores medios de mi cuenta" | Una comparación de la performance de los creativos que cumplen los criterios con el valor de referencia solicitado. |
| Comparar creativos similares | Compara los creativos de un mismo grupo de similitud para evaluar las variaciones. | «Muestra los creativos del mismo grupo de similitud y compara su ROAS». | Una comparación del ROAS de los creativos del mismo grupo de similitud. |

> 📘 **Note**
>
> Indica el nombre exacto del evento in-app configurado en AppsFlyer, como `af_purchase`. Cada consulta admite hasta cinco eventos in-app.

<div id="create-reports" />

## Crear reportes

Puedes usar herramientas de IA compatibles para crear reportes a partir de los datos de optimización creativa recuperados a través de MCP de AppsFlyer.

<div id="creative-performance-report-html" />

### Reporte de performance de los creativos (HTML)

**Para crear un reporte HTML sobre el performance de los creativos que incluya métricas de performance, enlaces a los recursos creativos, gráficos y comparaciones, usa el siguiente prompt:**

**Ejemplo de prompt:** Crea un reporte HTML sobre el performance de los creativos durante los últimos 30 días. Incluye los 10 creativos con mayor ROAS D7 y los 10 con menor ROAS D7, identifica el descenso del performance a partir de las tendencias de CPI e IPM e incluye vistas previas de los creativos y oportunidades de optimización recomendadas.

**Qué puede incluir el reporte**

| Sección | Descripción |
| --- | --- |
| Resumen de performance | Gasto, instalaciones, CPI, tasa de click-through (CTR), instalaciones por cada mil impresiones (IPM) y ROAS D7 |
| Creativos con mejores y peores resultados | Creativos clasificados según las métricas de performance seleccionadas |
| Vistas previas de la creatividad | Enlaces a los activos creativos |
| Comparación de rendimiento | Gráficos que comparan métricas de performance |
| Comparación entre fuentes de medios | Rendimiento del mismo creativo en distintas fuentes de medios |
| Tendencias de rendimiento | Evolución del CPI, el ROAS y otras métricas a lo largo del tiempo |

Para modificar un reporte, introduce otro prompt. Por ejemplo:

* «Añade una sección independiente para los creativos jugables».
* «Compara los resultados de este mes con los del mes pasado».

> 📘 **Note**
>
> El diseño del reporte, las visualizaciones, las opciones de exportación y las funciones para compartirlo dependen de la herramienta de IA conectada. MCP de AppsFlyer proporciona los datos necesarios para crear el reporte.

<div id="weekly-creative-performance-report" />

### Reporte semanal de performance creativo

**Para programar un reporte periódico que compare el performance de los creativos entre distintos períodos, usa el siguiente prompt:**

**Ejemplo de prompt:** Cada lunes, analiza el performance de los creativos de `<app_name>` durante los siete días anteriores. Incluye los creativos con un gasto de al menos $200. Muestra los cinco creativos con mayor ROAS a D7 y los cinco con menor ROAS a D7, e incluye el gasto, el CPI, el CTR, el IPM y los enlaces a los activos creativos. Destaca los creativos cuyo CPI haya aumentado y cuyo IPM haya disminuido respecto al periodo anterior.

<div id="creative-fatigue-alert" />

### Alerta de fatiga creativa

Identifica los creativos que muestran indicios de una caída de performance.

**Ejemplo de prompt:** Revisa los 10 creativos con mayor gasto de `<app_name>`. Identifica los creativos cuyo CPI haya aumentado al menos un 15% y cuyo IPM haya disminuido en comparación con su performance previa. Incluye el nombre, el formato y la antigüedad del creativo, la tendencia de su performance y el enlace al recurso creativo.

> 📘 **Note**
>
> La plataforma de IA que tienes conectada y sus integraciones gestionan la programación, la supervisión basada en condiciones, las notificaciones y el envío a través de servicios como el correo electrónico o Slack. MCP de AppsFlyer no gestiona estas funciones. La disponibilidad y la configuración dependen de la plataforma.

<div id="tips-for-better-results" />

## Tips para conseguir mejores resultados

Para obtener resultados más relevantes:

* **Especifica una aplicación y un intervalo de fechas:** Incluye el ID de la aplicación y el periodo que quieres analizar.
* **Aplica filtros:** Acota los resultados por fuente de medios, campaña, país u otras dimensiones compatibles.
* **Establece umbrales mínimos:** Especifica un gasto mínimo o un número mínimo de instalaciones para centrarte en los creativos con suficientes datos de performance.
* **Solicita enlaces a los recursos creativos:** Incluye enlaces a los recursos si quieres ver los creativos junto con sus métricas de performance.
* **Usa los nombres exactos de los eventos:** Al analizar eventos in-app, especifica el nombre del evento configurado en AppsFlyer.

<div id="traits-and-limitations" />

## Rasgos y limitaciones

| Caducado | Descripción |
| --- | --- |
| Límite de filas | Cada solicitud devuelve hasta 300 filas. MCP de AppsFlyer no admite la paginación. Para obtener resultados más específicos, reduce el intervalo de fechas o aplica filtros. |
| Eventos in-app | Cada consulta admite hasta cinco eventos in-app. Debes introducir los nombres exactos de los eventos. |
| Permisos | Solo puedes acceder a las aplicaciones y los datos que te permiten tus permisos actuales de AppsFlyer. |
| Creación de reportes | Los formatos y las visualizaciones de los reportes dependen de la herramienta de IA conectada. |
| Automatización | La programación, las alertas y la entrega dependen de la plataforma de IA conectada y de sus integraciones. |
| Acceso a MCP | Un administrador de la cuenta puede desactivar MCP en **Cuenta & perfil** > **Capacidades de IA**. |

<div id="troubleshooting" />

## Resolución de problemas

<Accordion title="¿Por qué aparece el mensaje «Se requiere una suscripción a Optimización creativa»?">

Tu cuenta no tiene acceso a Optimización creativa. Contacta con tu CSM o gestor de cuentas de AppsFlyer para obtener más información.

</Accordion>

<Accordion title="¿Por qué la herramienta de IA no devuelve datos de performance de los creativos?">

Verifica que:

* La fuente de medios correspondiente está conectada a Optimización creativa.
* Tu usuario de AppsFlyer tiene acceso a la aplicación.
* Hay datos de performance disponibles para el rango de fechas seleccionado.

</Accordion>

<Accordion title="¿Por qué la herramienta de IA devuelve menos resultados de los que esperabas?">

Cada solicitud devuelve hasta 300 filas. Reduce el intervalo de fechas o aplica filtros adicionales.

</Accordion>

<Accordion title="¿Por qué mi herramienta de IA no puede conectarse al MCP de AppsFlyer?">

Consulta <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">la guía de solución de problemas de AppsFlyer MCP</Anchor>.

</Accordion>

<div id="related-articles" />

## Artículos relacionados

* <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">AppsFlyer MCP</Anchor>
* <Anchor target="_blank" href="/marketers/es/docs/creative-optimization-guide">Guía de optimización creativa</Anchor>
* Guía de onboarding de Optimización creativa
* Optimización creativa: Dashboard general
* Optimización Creativa: integraciones de partners

<div data-zendesk-anchors="h_01M7QDDCGVS7E9TK7VS4ERJSQN=visi%C3%B3n-general h_01M8XSQ93FERS67VJ56259SAN8=visi%C3%B3n-general h_01M7QDDCGV2P8M2S73RYE70MX0=caracter%C3%ADsticas-principales h_01M7QDDCGV1Y4VW3NRX6W34AXS=requisitos-previos h_01M7QDDCGVWZ233HK6P8Z38FNV=analiza-el-rendimiento-creativo h_01M7QDDCGVZAK0H4AJ945YZS47=ejemplos-de-casos-de-uso-y-prompts h_01M7QDDCGVVP10Q8JCE90P1ZCS=crear-reportes h_01M7QDDCGVRBRDWDTS991XS5BF=reporte-de-performance-de-los-creativos-html h_01M7QDDCGVEPK2WQZDXSWYBM5M=reporte-semanal-de-performance-creativo h_01M7QDDCGVQYG9VTZVZNK0RHRR=alerta-de-fatiga-creativa h_01M7QDDCGVPXKX4CDD63R752QF=tips-para-conseguir-mejores-resultados h_01M7QDDCGVGZ4XY7CQP24H6GG5=rasgos-y-limitaciones h_01M7QDDCGVT0ZYB0EXAZ4RPYX9=resoluci%C3%B3n-de-problemas h_01M7QDDCGV7FHX90GHRG2JE8WN=art%C3%ADculos-relacionados" />
