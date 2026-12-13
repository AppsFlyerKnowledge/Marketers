---
title: Dashboard - Estado de costos e ingresos publicitarios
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
  edited_at: '2026-11-17T03:52:30Z'
  id: 360016789458
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/360016789458
---
> **En resumen:** Los anunciantes y las agencias pueden consultar el estado de las integraciones de costos e ingresos publicitarios.

<div id="cost-and-ad-revenue-integration-status" />

## Estado de las integraciones de costos e ingresos publicitarios

* El dashboard muestra el estado operativo actual de tus integraciones de costos/ingresos publicitarios.
  * Los anunciantes ven el estado de todas las apps, fuentes de medios y agencias de su cuenta.
  * Las agencias ven el estado de todas las apps y fuentes de medios con las que trabajan.
* Las integraciones de ingresos publicitarios se muestran según la fuente de medios de los ingresos publicitarios, no según la fuente de medios de adquisición de usuarios.
* En las integraciones que requieren medidas correctivas, se muestra la acción necesaria.
* Para ver el estado de costos e ingresos publicitarios, en AppsFlyer, en el menú lateral, selecciona **Configuración** > **Estado de costos e ingresos publicitarios**.
* En la siguiente imagen y tabla, se desglosan los componentes del dashboard.

<div id="cost--ad-revenue-status-dashboard" />

#### Dashboard de estado de costo e ingresos publicitarios

<Image align="center" alt="cost_and_ad_revenue_status_dashboard.jpg" src="https://files.readme.io/da713daae6c7044e8e4f32274520961e1b43c183d8e4cb95f58854cb614efb39-360016000898.jpg" />

| Sección | Descripción |
| --- | --- |
| <span id="a-filters"></span>A. Filtros | <ul><li>App</li><li>Agencias</li><li>Fuente de medios</li><li>Estado</li><li>Tipo de integración (costos o ingresos publicitarios)</li><li>Problema</li></ul> |
| <span id="b-headline-metrics"></span>D. Métricas principales | <ul><li>**Total de integraciones**: número de apps/partners que tienen la integración habilitada, independientemente de su estado. Por ejemplo, si tienes una app de Android y otra de iOS, ambas integradas con Meta ads, el total de integraciones es dos.</li><li>**Acción necesaria**: número de apps y fuentes de medios de tu cuenta con problemas de API que deben actualizarse.</li><li>**Advertencia**: número de integraciones que no tienen datos o que tienen un error de red temporal.</li><li>**Esperando sincronización**: número de integraciones que están conectadas, pero a la espera de que se extraigan los datos. Los datos pueden tardar hasta 24 horas en aparecer en AppsFlyer.</li><li>**Activa**: número de partners con las API de costos/ingresos publicitarios sincronizadas y operativas.</li></ul> |
| <span id="c-status"></span>C. Estado | Cada estado tiene su propia tabla en el dashboard con todas las integraciones correspondientes. Para ver la definición de cada estado, consulta las métricas principales más arriba.<ul><li>**Acción requerida**</li><li>**Advertencia**</li><li>**Esperando sincronización**</li><li>**Activo**</li></ul> |
| <span id="d-columns"></span>D. Columnas | Cada sección de estado contiene varias columnas:<ul><li>Fuente de medios</li><li>App: aplicación con integración de API de datos de costos o ingresos publicitarios.</li><li>Última sincronización: la última vez que se recibieron datos.</li><li>Tipo de integración:<ul><li>Costo</li><li>Ingresos publicitarios (atrib.): los ingresos publicitarios se atribuyen a la fuente de medios de adquisición de usuarios</li><li>Ingresos publicitarios (agreg.): los ingresos publicitarios se agregan según la fuente de monetización (la fuente de medios que mostró el anuncio)</li></ul></li><li>Costo/ingresos de la campaña (según la API): costo de la campaña o ingresos publicitarios de la app por fuente de medios en los últimos 7 días.</li><li>Problema: consulta la lista que aparece a continuación.</li><li>Acción: acción necesaria para habilitar los datos si la integración de API tiene algún problema. Al hacer clic en **Reconectar** , accedes a la acción necesaria.</li></ul> |
| <span id="e-problem"></span>E. Problema | <ul><li>**Credenciales no válidas**: AppsFlyer no puede obtener datos a través de la API porque las credenciales no son válidas. Vuelve a conectar la integración con las credenciales correctas.</li><li>**Esperando la primera sincronización**: a la espera de la primera extracción de datos del partner. Vuelve a consultarlo dentro de unas horas.</li><li>**No habilitada**: el anunciante o la agencia ha recibido tráfico y más de 20 instalaciones de este partner en los últimos 28 días, pero la integración de costos no está habilitada. Habilita la integración de costos.</li><li>**Sin datos**: la integración está activa, pero el partner no devuelve datos.<ul><li>Para recibir una notificación cuando se produzca el problema, habilita la alerta por correo electrónico de fallo de datos de ingresos publicitarios.</li></ul></li><li>**No disponible**: la integración está activa, pero no hay datos de costos del partner de los últimos 30 días porque no hay campañas activas.</li><li>**Problema de red**: hay un problema temporal con este partner. Vuelve a consultarlo dentro de unas horas.</li><li>**Error general**: hay un problema temporal con este partner. Contacta con el equipo de soporte.</li><li>**Versión antigua de la API**: revisa la integración y actualiza las credenciales de la API.</li><li>**Configuración no válida**: no se ha encontrado el nombre del evento configurado para la atribución de ingresos. Revisa la configuración y actualiza el nombre de Event Source.</li><li>**Integración deshabilitada**: vuelve a conectar tu integración.</li><li>**Restringida por el partner**: tu cuenta no está habilitada en el sistema del partner para obtener los datos de costos. Contacta con el partner.</li><li>**Integración suspendida**: la integración del partner ha tenido el estado Advertencia durante 30 días consecutivos. Vuelve a conectarte con el partner.<ul><li>Para recibir una notificación cuando se produzca el problema, habilita la alerta por correo electrónico de integración suspendida de ingresos publicitarios.</li><li>**Nota**: después de 180 días, los partners con una integración suspendida dejan de mostrarse en el dashboard de estado.</li></ul></li><li>**Discrepancia entre API y atribución**: la API del partner no devuelve datos de costos que coincidan. Esto ocurre porque:<ul><li>Has integrado otra cuenta publicitaria del partner al iniciar sesión en él a través de AppsFlyer (por ejemplo, otra cuenta de Meta ads). Comprueba que has conectado la cuenta publicitaria correcta del partner.</li><li>Uno de los campos de credenciales de la integración de costos del partner es incorrecto. Por ejemplo, el bundle ID. Revisa y corrige las credenciales de la integración.</li></ul></li><li>**Error de configuración**: la API del partner no devuelve datos. Esto ocurre porque:<ul><li>Tus campañas están en pausa y no hay datos.</li><li>Has integrado otra cuenta publicitaria del partner al iniciar sesión en él a través de AppsFlyer (por ejemplo, otra cuenta de Meta ads). Comprueba que has conectado la cuenta publicitaria correcta del partner.</li><li>Uno de los campos de credenciales de la integración de costos del partner es incorrecto. Por ejemplo, el bundle ID. Revisa y corrige las credenciales de la integración.</li></ul></li></ul> |

<div data-zendesk-anchors="cost-and-ad-revenue-integration-status=estado-de-las-integraciones-de-costos-e-ingresos-publicitarios h_01HKW10FWXCZ1QFFJA1FTYH50F=estado-de-las-integraciones-de-costos-e-ingresos-publicitarios cost-ad-revenue-status-dashboard=dashboard-de-estado-de-costo-e-ingresos-publicitarios h_01HKW10FWXGWHSQKFTHRDHGWSP=dashboard-de-estado-de-costo-e-ingresos-publicitarios" />
