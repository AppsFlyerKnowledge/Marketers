---
title: 'Boletín: actualización de los datos de actividad en Master API y Pivot'
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-08-17T07:26:26Z'
  edited_at: '2026-12-10T14:32:45Z'
  id: 49896622875537
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/49896622875537
---
| Sección | Detalles |
| --- | --- |
| ¿Qué hay de nuevo? | Master API y Pivot pasarán a usar los mismos datos de actividad que ya impulsan My Dashboards, AppsFlyer MCP, AI Assistant y Agents, para que las métricas de actividad coincidan en todas partes.<br /><br />Algunos valores subyacentes que se usan para filtrar y agrupar en los datos de actividad están cambiando. Consulta los detalles a continuación.<br /><br />La mayoría de los clientes no tienen que hacer nada. |
| Fecha de vigencia | 15 de octubre de 2026 |
| A quiénes afecta | <ul><li>Todos los clientes de Master API y Pivot que analizan las métricas de actividad: `activity_average_dau`, `activity_average_dau_mau_rate`, `activity_average_arpdau`, `activity_sessions`, `activity_revenue`, `activity_event_counter_[event_name]`, `activity_sales_in_usd_[event_name]`, `activity_average_unique_users_[event_name]`.</li></ul>Nota: `activity_average_mau` no se ve afectado.<ul><li>Los datos de Cohort, LTV, Retention y otros tipos de datos no están cambiando. Si los combinas con actividad en el mismo reporte, es posible que algunos valores, especialmente la fuente de medios / `pid`, no coincidan hasta que esos tipos de datos adopten los mismos cambios.</li></ul> |
| Acciones requeridas | Este cambio se aplica automáticamente y la mayoría de los clientes no tienen que realizar ninguna acción.<br /><br />Si filtras o agrupas los reportes de actividad por cualquier valor de la lista a continuación, revisa esos filtros después del 15 de octubre de 2026. Los valores antiguos pueden devolver resultados diferentes o ningún resultado. |
| Lo que debes saber | Ten en cuenta los siguientes cambios:<ul><li>**Los valores de las métricas pueden mostrar pequeñas variaciones después de la actualización.** Los datos de actividad pasarán a una nueva canalización de datos, por lo que los valores de las métricas pueden variar ligeramente. Para Usuarios únicos, DAU y métricas relacionadas, prevé una diferencia de hasta el 3%. Esto es normal como parte del cambio de canalización, no es un error en los datos.</li><li>**«Pre-install» y «preload» ahora se agrupan en «descarga»** para la agrupación `attributed_touch_type`. Filtrar o agrupar `attributed_touch_type` de Master API por «pre-install» o «preload» ya no devuelve resultados separados. Ese tráfico ahora aparece en «descarga».</li><li>**Los valores nulos se sustituyen por cadenas vacías.** Esto incluye la fuente de medios orgánico/None (`pid` en Master API, fuente de medios en Pivot), que ahora se muestra como una cadena vacía.</li><li>**Cambian dos nombres de fuentes de medios:** `facebook` pasa a ser `Facebook Ads`, y `twitter` y `twitter_int` pasan a ser `Twitter`. Todos los demás nombres de fuentes de medios permanecen sin cambios.</li><li>**Se aplican nuevos límites de truncamiento de campos:**<ul><li>`ad_id` (250 caracteres)</li><li>`ad_name` (256)</li><li>`event_name` (100)</li><li>`app_version` (64)</li><li>`agency` (32)</li><li>`keywords` (90)</li><li>`install_app_store` (50)</li><li>`os_version` (20)</li></ul></li></ul>Esta migración traslada los datos de actividad a una infraestructura más moderna y escalable, lo que mejora la fiabilidad y el rendimiento, y da soporte a futuras mejoras del producto. |