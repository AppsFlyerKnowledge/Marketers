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
  edited_at: '2026-12-04T01:49:46Z'
  id: 53150478996497
  locale: es
  section: Creative Optimization
  section_id: 4419063475217
  url: https://support.appsflyer.com/hc/es/articles/53150478996497
---
<span class="af-tag af-tag--beta-feature">Beta feature</span>

> **At a glance:** Usa MCP de AppsFlyer para acceder a los datos de optimización creativa y analizarlos directamente desde tu herramienta de IA conectada, mediante lenguaje natural. Compara el performance de los creativos, identifica tendencias, recupera recursos creativos y usa herramientas de IA compatibles para crear reportes y automatizar análisis recurrentes.

<Embed title="[Beta] Optimización creativa con MCP de AppsFlyer" typeOfEmbed="youtube" url="https://www.youtube.com/embed/FdZhZ497684" providerUrl="https://www.youtube.com" />

> 📘 **Note**
>
> **Caso de éxito:** <Anchor target="_blank" href="https://www.appsflyer.com/customers/exmox/">exmox ahorra 40 horas a la semana con Creative MCP</Anchor>


<div id="overview" />

## General

MCP de AppsFlyer te permite analizar datos de optimización creativa en distintas fuentes de medios, campañas y apps sin abrir dashboards ni exportar reportes manualmente. Puedes consultar métricas de performance, comparar atributos de los creativos, analizar eventos in-app e identificar los creativos con mejor performance o posibles signos de fatiga creativa.

Puedes acceder a la optimización creativa a través de tu conexión actual con MCP de AppsFlyer. No necesitas configurar otra conexión.

<div id="key-features" />

## Características principales

Con la optimización creativa en MCP de AppsFlyer, puedes:

* **Analiza el performance de los creativos:** Consulta métricas como el gasto, las instalaciones, el costo por instalación (CPI), el retorno de la inversión publicitaria (ROAS), la retención y los ingresos.
* **Analiza eventos in-app:** Compara el performance de los creativos según eventos como compras, registros y finalización de niveles.
* **Compara atributos de los creativos:** Desglosa los resultados por nombre, tipo, tamaño, duración, orientación, antigüedad y tarjeta final del creativo.
* **Accede a recursos creativos:** Obtén enlaces a recursos creativos junto con los datos de performance.
* **Identifica tendencias de performance:** Compara los resultados a lo largo del tiempo para identificar los creativos con mejor performance y posibles signos de fatiga creativa.
* **Crea reportes:** Usa herramientas de IA compatibles para crear reportes con métricas de performance, vistas previas de creativos y gráficos.
* **Automatiza análisis:** Usa las funciones de programación y automatización de plataformas de IA compatibles para crear reportes o alertas recurrentes.

<div id="prerequisites" />

## Prerrequisitos

Asegúrate de que se llamó a:

* Tu cuenta tiene una suscripción activa a la optimización creativa.
* Las fuentes de medios pertinentes están conectadas a la optimización creativa.
* Tu herramienta de IA está conectada a MCP de AppsFlyer. Para obtener más información, consulta <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">MCP de AppsFlyer</Anchor>.
* Tu usuario de AppsFlyer tiene permiso para acceder a las aplicaciones que quieres analizar.

<div id="analyze-creative-performance" />

## Analiza el performance de los creativos

Puedes usar MCP de AppsFlyer para acceder a los datos de optimización creativa y analizarlos directamente desde tu herramienta de IA conectada, mediante lenguaje natural. Una vez que tu herramienta de IA esté conectada a MCP de AppsFlyer, introduce un prompt que describa los datos que quieres obtener. La herramienta de IA utiliza `get_creative_performance` para obtener los datos pertinentes de optimización creativa.

<div id="examples-of-use-cases-and-prompts" />

## Ejemplos de casos de uso y prompts

| Caso de uso | Descripción | Ejemplo de instrucción | Respuesta de IA esperada |
| --- | --- | --- | --- |
| Identifica los creativos con mejores resultados | Ordena los creativos según las métricas de performance para identificar los que generan mejores resultados. | "¿Qué creativos obtuvieron el mejor ROAS a D30 el mes pasado para Mypets.android.com?" | Una lista de creativos ordenados por ROAS a D30, con gasto e instalaciones. |
| Identifica los creativos con mejores resultados | Ordena los creativos según las métricas de performance para identificar los que generan mejores resultados. | «Muéstrame los cinco creativos con más ingresos a D7 e incluye enlaces a sus creativos». | Los cinco creativos con más ingresos a D7, con enlaces a sus creativos. |
| Compara formatos y atributos de los creativos | Compara la performance de los tipos de creativos y sus atributos para detectar diferencias en los resultados. | «¿Qué tipo de creativo tuvo el CPI más bajo en Estados Unidos el trimestre pasado?» | Una comparación del CPI por tipo de creativo. |
| Compara formatos y atributos de los creativos | Compara la performance de los tipos de creativos y sus atributos para detectar diferencias en los resultados. | «¿Qué pantallas finales de vídeo generaron la mayor retención, desglosada por antigüedad del creativo?» | Una comparación de la retención por tarjeta final y antigüedad del creativo. |
| Identifica la fatiga creativa | Analiza cómo cambia la performance con el tiempo para identificar los creativos cuya eficacia empieza a disminuir. | «Muéstrame los creativos de Meta que llevan activos más de dos semanas y cuyo ROAS está disminuyendo». | Una lista de los creativos que cumplen los criterios, con la evolución de su ROAS. |
| Analiza los eventos in-app | Compara la performance de los creativos a partir de eventos in-app relevantes para tu negocio. | «¿Qué creativos generaron más primeros depósitos el mes pasado y cuál fue el coste por primer depósito?» | Un desglose de los primeros depósitos y del coste por evento de cada creativo. |
| Evalúa los creativos recién lanzados | Compara los creativos lanzados recientemente con su performance histórica. | «¿Qué creativos se detectaron por primera vez en los últimos 14 días y tienen un gasto de al menos 200 $? Compara su CPI y su ROAS con la media de mi cuenta" | Una comparación de performance de los creativos que coinciden con el valor de referencia solicitado. |
| Compara creativos similares | Compara los creativos de un mismo grupo de similitud para evaluar sus variaciones. | «Muestra los creativos de un mismo grupo de similitud y compara su ROAS». | Una comparación del ROAS de los creativos de un mismo grupo de similitud. |

> 📘 **Note**
>
> Especifica el nombre exacto del evento in-app configurado en AppsFlyer, como `af_purchase`. Cada consulta admite hasta cinco eventos in-app.

<div id="create-reports" />

## Crear reportes

Puedes usar herramientas de IA compatibles para crear reportes a partir de los datos de Optimización creativa obtenidos mediante MCP de AppsFlyer.

<div id="creative-performance-report-html" />

### Reporte de performance creativo (HTML)

**Para crear un reporte HTML sobre el performance de los creativos que incluya métricas de performance, enlaces a los activos creativos, gráficos y comparaciones, usa el siguiente prompt:**

**Ejemplo de prompt:** Crea un reporte HTML sobre el performance de los creativos de los últimos 30 días. Incluye los 10 creativos con mejor ROAS D7 y los 10 con peor ROAS D7, identifica las caídas de performance a partir de las tendencias del CPI y el IPM e incluye vistas previas de los creativos y oportunidades de optimización recomendadas.

**Qué puede incluir el reporte**

| Sección. | Descripción |
| --- | --- |
| Resumen de performance | Gasto, instalaciones, CPI, tasa de click-through (CTR), instalaciones por mil (IPM) y ROAS D7 |
| Creativos con mejores y peores resultados | Creativos ordenados según las métricas de performance seleccionadas |
| Vistas previas de los creativos | Enlaces a los activos creativos |
| Comparación de performance | Gráficos que comparan métricas de performance |
| Comparación entre fuentes de medios | Performance del mismo creativo en varias fuentes de medios |
| Tendencias del performance | Evolución del CPI, el ROAS y otras métricas a lo largo del tiempo |

Para modificar un reporte, introduce otra instrucción. Por ejemplo,

* «Añade una sección independiente para los creativos jugables».
* «Compara los resultados de este mes con los del mes pasado».

> 📘 **Note**
>
> El diseño del reporte, las visualizaciones, las opciones de exportación y las funciones para compartirlo dependen de la herramienta de IA conectada. MCP de AppsFlyer proporciona los datos que se usan para crear el reporte.

<div id="weekly-creative-performance-report" />

### Reporte semanal del performance de los creativos

**Para programar un reporte periódico que compare el performance de los creativos entre distintos periodos, utiliza la siguiente instrucción:**

**Ejemplo de instrucción:** Cada lunes, analiza el performance de los creativos de `<app_name>` durante los siete días anteriores. Incluye los creativos con un gasto de al menos $200. Muestra los cinco creativos con mayor ROAS a D7 y los cinco con menor ROAS a D7, e incluye el gasto, el CPI, el CTR, el IPM y los enlaces a los materiales creativos. Destaca los creativos cuyo CPI haya aumentado y cuyo IPM haya disminuido respecto al periodo anterior.

<div id="creative-fatigue-alert" />

### Alerta de fatiga creativa

Identifica los creativos que muestren indicios de una caída del performance.

**Ejemplo de instrucción:** Revisa los 10 creativos de `<app_name>` con mayor gasto. Identifica los creativos cuyo CPI haya aumentado al menos un 15% y cuyo IPM haya disminuido respecto a su rendimiento anterior. Incluye el nombre, el formato, la antigüedad, la tendencia del performance y el enlace al material creativo.

> 📘 **Note**
>
> La plataforma de IA conectada y sus integraciones gestionan la programación, la supervisión basada en condiciones, las notificaciones y el envío a través de servicios como el correo electrónico o Slack. MCP de AppsFlyer no gestiona estas funciones. La disponibilidad y la configuración dependen de la plataforma.

<div id="tips-for-better-results" />

## Consejos para obtener mejores resultados

Para obtener resultados más relevantes:

* **Especifica una aplicación y un intervalo de fechas:** Indica el App ID y el intervalo que quieres analizar.
* **Aplica filtros:** Acota los resultados por fuente de medios, campaña, país u otras dimensiones compatibles.
* **Establece umbrales mínimos:** Indica un gasto mínimo o un número mínimo de instalaciones para centrarte en los creativos con suficientes datos de performance.
* **Solicita enlaces a los recursos creativos:** Inclúyelos si quieres ver los creativos junto a sus métricas de performance.
* **Usa los nombres exactos de los eventos:** Al analizar eventos in-app, indica el nombre del evento configurado en AppsFlyer.

<div id="traits-and-limitations" />

## Características y limitaciones

| Característica | Descripción |
| --- | --- |
| Límite de filas | Cada solicitud devuelve hasta 300 filas. El MCP de AppsFlyer no admite la paginación. Para obtener resultados más específicos, reduce el intervalo de fechas o aplica filtros. |
| In-app events | Cada consulta admite hasta cinco eventos in-app. Debes introducir los nombres exactos de los eventos. |
| Permisos | Solo puedes acceder a las aplicaciones y los datos a los que te permiten acceder tus permisos actuales de AppsFlyer. |
| Creación de informes | Los formatos y las visualizaciones de los informes dependen de la herramienta de IA conectada. |
| Automatización | La programación, las alertas y la entrega dependen de la plataforma de IA conectada y de sus integraciones. |
| Acceso a MCP | Un administrador de la cuenta puede desactivar MCP en **Cuenta & perfil** > **Capacidades de IA**. |

<div id="troubleshooting" />

## Resolución de problemas

<Accordion title="¿Por qué aparece un mensaje de «Se requiere una suscripción a Optimización creativa»?">

Tu cuenta no tiene acceso a la Optimización creativa. Contacta con tu CSM o gestor de cuentas de AppsFlyer para obtener más información.

</Accordion>

<Accordion title="¿Por qué la herramienta de IA no devuelve datos de performance de los creativos?">

Comprueba que:

* La fuente de medios correspondiente está conectada con la Optimización creativa.
* Tu usuario de AppsFlyer tiene acceso a la aplicación.
* Los datos de performance están disponibles para el rango de fechas seleccionado.

</Accordion>

<Accordion title="¿Por qué la herramienta de IA devuelve menos resultados de lo esperado?">

Cada solicitud devuelve hasta 300 filas. Acota el rango de fechas o aplica filtros adicionales.

</Accordion>

<Accordion title="¿Por qué mi herramienta de IA no puede conectarse al MCP de AppsFlyer?">

Consulta <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">la guía de solución de problemas de MCP de AppsFlyer</Anchor>.

</Accordion>

<div id="related-articles" />

## Artículos relacionados

* <Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">MCP de AppsFlyer</Anchor>
* <Anchor target="_blank" href="/marketers/es/docs/creative-optimization-guide">Guía de Optimización Creativa</Anchor>
* Guía de onboarding de Optimización creativa
* Optimización creativa: Dashboard general
* Integraciones de partners de Optimización creativa

<div data-zendesk-anchors="h_01M7QDDCGVS7E9TK7VS4ERJSQN=general h_01M8XSQ93FERS67VJ56259SAN8=general h_01M7QDDCGV2P8M2S73RYE70MX0=caracter%C3%ADsticas-principales h_01M7QDDCGV1Y4VW3NRX6W34AXS=prerrequisitos h_01M7QDDCGVWZ233HK6P8Z38FNV=analiza-el-performance-de-los-creativos h_01M7QDDCGVZAK0H4AJ945YZS47=ejemplos-de-casos-de-uso-y-prompts h_01M7QDDCGVVP10Q8JCE90P1ZCS=crear-reportes h_01M7QDDCGVRBRDWDTS991XS5BF=reporte-de-performance-creativo-html h_01M7QDDCGVEPK2WQZDXSWYBM5M=reporte-semanal-del-performance-de-los-creativos h_01M7QDDCGVQYG9VTZVZNK0RHRR=alerta-de-fatiga-creativa h_01M7QDDCGVPXKX4CDD63R752QF=consejos-para-obtener-mejores-resultados h_01M7QDDCGVGZ4XY7CQP24H6GG5=caracter%C3%ADsticas-y-limitaciones h_01M7QDDCGVT0ZYB0EXAZ4RPYX9=resoluci%C3%B3n-de-problemas h_01M7QDDCGV7FHX90GHRG2JE8WN=art%C3%ADculos-relacionados" />
