---
title: 'ROI360: guía de onboarding'
metadata:
  keywords:
    - ROI
    - cost
    - Marketers
    - revenue
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-05-23T08:36:31Z'
  edited_at: '2026-11-20T01:03:44Z'
  id: 25301111725329
  locale: es
  section: Overview
  section_id: 15173289016593
  url: https://support.appsflyer.com/hc/es/articles/25301111725329
---
> **Resumen**: Sigue las instrucciones de onboarding de este artículo para poner en marcha ROI360 y obtener datos de costos e ingresos.

<Image align="center" alt="" src="https://files.readme.io/fa3644980702d735f81d7243f91cb0f0d454bd971e83685ab9759ff7bd925e93-26137252926097.png" />

<div id="about-roi360" />

## Acerca de ROI360

ROI360 es un conjunto exclusivo de herramientas de reporte de costos e ingresos que te ofrece los datos más precisos y actualizados. Al combinar los insights de costos e ingresos, obtienes una visión completa de tu retorno de la inversión publicitaria (ROAS) y de tu retorno de la inversión (ROI), y puedes optimizar y mejorar en consecuencia.

Sigue las instrucciones de onboarding que encontrarás a continuación para poner en marcha las herramientas de ROI360 de reporte de costos, ingresos publicitarios e ingresos (compras in-app e ingresos por suscripciones). Para completar el onboarding, tienen que participar los marketers, los desarrolladores de la app y los desarrolladores de BI.

**¡Consejo!** Para completar el onboarding rápidamente, prioriza una app y completa todos los pasos para que ROI360 esté operativo. Puedes centrarte en los costos, en los ingresos publicitarios o en los ingresos por compras in-app y suscripciones, pero asegúrate de terminar primero el onboarding de una app.

<div id="cost-onboarding" />

<Accordion title="Onboarding de costos">

<Image align="center" alt="" src="https://files.readme.io/0e7102766b3b7cdba3f301ca89c51edf8e4bd2ec88e09bc912ce3c1436c43fcb-26137252929681.png" />

Con la solución de costos de ROI360, obtendrás insights detallados de costos y ROI que se actualizan varias veces al día. Así podrás gestionar de forma eficaz el costo de las campañas y ver cómo se reparte el presupuesto entre las distintas fuentes de medios (ad networks), campañas y geolocalizaciones, tanto si trabajas con ad networks como con medios propios o agencias.

Cuando completes el onboarding de costos, podrás:

* Obtener una visión general completa y actualizada de los costos de las campañas, con la consolidación automática de todas las fuentes de medios.
* Basar tus análisis en los datos de costos más precisos, actualizados después de la instalación.
* Si usas ROI360 Advanced, enviar datos de costos detallados a tu sistema de BI hasta 4 veces al día.
* Gestionar las comisiones de agencia y medir con precisión el costo total de las campañas para tener control financiero y transparencia.

| Tarea | Objetivo | Acciones requeridas | ¿Quiénes están involucrados? |
| --- | --- | --- | --- |
| Conecta las integraciones de costos por API de todas las ad networks con las que trabajas. | Obtener datos de costos de todas las fuentes, vinculados a la atribución con el máximo nivel de granularidad. | <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">Activa la API de costo</Anchor> de cada ad network en la interfaz de AppsFlyer. **Nota**: Antes de hacer la integración, necesitas las credenciales o los datos de inicio de sesión de cada ad network. | Marketer |
| Configura los reportes de Cost ETL. (Disponible para los suscriptores de ROI360 Advanced) | Ver los datos de costos de las campañas con la mejor granularidad disponible para cada fuente de medios, actualizados hasta 4 veces al día. | Configura los reportes de Cost ETL para <Anchor target="_blank" href="/marketers/es/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl-for-aws-s3">AWS S3</Anchor> o <Anchor target="_blank" href="/marketers/es/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl-for-gcs">GCS</Anchor>. | Marketer/Desarrollador de BI |
| Sube los datos de costos con la importación de costos | Obtener datos de costos:<ul><li>De las ad networks que no reportan el costo por API ni por clic.</li><li>Cuando usas enlaces de OneLink para hacer publicidad con influencers, etc.</li><li>Cuando necesitas corregir datos de costos.</li></ul> | Sube los archivos de datos de costos o envíalos por correo electrónico con <Anchor target="_blank" href="/marketers/es/docs/import-cost-data">Importar costos</Anchor>. | Marketer |
| Configura las comisiones de agencia. | Si trabajas con agencias, obtener el costo total de las campañas, incluido el porcentaje de comisión que cobran las agencias por el tráfico. | Crea <Anchor target="_blank" href="/marketers/es/docs/incorporate-agency-fees-into-campaign-costs">reglas de comisiones de agencia</Anchor> para cada agencia con la que trabajas. | Marketer |

</Accordion>

<div id="ad-revenue-onboarding" />

<Accordion title="Onboarding de ingresos publicitarios">

<Image align="center" alt="" src="https://files.readme.io/877e4abddd466bbe7dfa31f7fffb2f17fe3e6419f3bf6345e9d619253126b0e6-26137252932369.png" />

Con la solución de ingresos publicitarios de ROI360, recibirás datos de ingresos publicitarios valiosos y granulares que se actualizan varias veces al día.

Cuando completes el onboarding de ingresos publicitarios, lo que incluye conectarte a las plataformas de mediación o redes de monetización con las que trabajas, implementar la API del SDK de ingresos publicitarios a nivel de impresión y compartir los datos con los partners de UA, podrás:

* Obtener datos de ingresos publicitarios precisos y actualizados en todos los dashboards y reportes de AppsFlyer.
* Enviar datos a tu sistema de BI con la granularidad y la frecuencia de actualización que necesites.
* Mejorar la performance de las campañas haciendo que las redes de UA optimicen en función de las métricas de ingresos publicitarios.

| Tarea | Objetivo | Acciones requeridas | ¿Quiénes están involucrados? |
| --- | --- | --- | --- |
| Decide el tipo de integración de atribución de ingresos publicitarios. | Conocer las ventajas de cada tipo de integración y decidir cuál se adapta mejor a las necesidades de tu negocio. | Infórmate sobre los distintos <Anchor target="_blank" href="/marketers/es/docs/roi360-guide-ad-revenue-attribution#integration-types-for-ad-revenue-attribution">tipos de integración de ingresos publicitarios</Anchor> y elige 1. | Marketer |
| Conéctate a todas las redes de mediación y monetización de ingresos publicitarios con las que trabajas. | Obtener los datos de ingresos publicitarios de tus redes de mediación o monetización. | <Anchor target="_blank" href="/marketers/es/docs/roi360-guide-ad-revenue-attribution#connect-to-ad-revenue-integrated-partners">Conecta las integraciones de ingresos publicitarios</Anchor> en la interfaz de AppsFlyer. | Marketer |
| Implementa la API del SDK de ingresos publicitarios a nivel de impresión. | <ul><li>Se aplica a los tipos de integración a nivel de SDK.</li><li>Obtener datos de ingresos publicitarios actualizados casi en tiempo real.</li></ul> | <ol><li>Integra la <Anchor target="_blank" href="/marketers/es/docs/integrate-the-roi360-ad-revenue-sdk-api">API del SDK de ingresos publicitarios de AppsFlyer ROI360</Anchor>.</li><li>Para ver los datos de ingresos publicitarios en el dashboard de SKAN, activa la <Anchor target="_blank" href="/marketers/es/docs/skan-conversion-studio#report-events-by-servertoserver-api">compatibilidad servidor a servidor de SKAdNetwork</Anchor>.</li></ol> | Desarrollador/Marketer |
| Comparte los datos de ingresos publicitarios con los partners de UA. | Las ad networks de UA pueden usar los datos de ingresos publicitarios para optimizar sus campañas de UA. | <ol><li>Infórmate sobre los 2 <Anchor target="_blank" href="/marketers/es/docs/share-ad-revenue-data-with-partners#sobre-el-uso-compartido-de-datos-de-ingresos-publicitarios-con-partners">métodos para compartir los datos de ingresos publicitarios con los partners de UA</Anchor>.</li><li><Anchor target="_blank" href="/marketers/es/docs/share-ad-revenue-data-with-partners#procedimientos">Implementa el método</Anchor> que elijas.</li></ol> | Marketer |
| Configura los reportes de Revenue ETL. (Disponible para los suscriptores de ROI360 Advanced) | Enviar y ver los datos de ingresos publicitarios en tu sistema de BI con la mejor granularidad disponible, actualizados varias veces al día. | Configura los <Anchor target="_blank" href="/marketers/es/docs/revenue-etl-reports">reportes de ETL de ingresos publicitarios</Anchor>. | Marketer / Desarrollador de BI |

</Accordion>

<div id="revenue-onboarding" />

<Accordion title="Onboarding de ingresos por compras in-app y suscripciones">

<Image align="center" alt="" src="https://files.readme.io/811c90ec42465994455fe42be8400b4ebb94ab6d1a5703bc9a77251aba95ed3b-26137252934545.png" />

Con la solución de ingresos de ROI360, controlas de forma proactiva tus fuentes de ingresos.

Cuando completes el onboarding de ingresos, lo que incluye configurar las notificaciones de las tiendas e implementar las API del SDK de compras para Android e iOS, podrás:

* Establecer la validación y la medición automáticas de las transacciones de App Store y Google Play.
* Disfrutar de un reporte de ingresos preciso y sin complicaciones, sin que tus desarrolladores tengan que hacer nada más: ROI360 se encarga de registrar por ti todos los eventos in-app de ingresos.
* Obtener mediciones precisas de los ingresos para gestionar de forma eficaz las iniciativas estratégicas de crecimiento de todo tu portfolio.

| Tarea | Objetivo | Acciones requeridas | ¿Quiénes están involucrados? |
| --- | --- | --- | --- |
| Implementa la solución de ingresos por compras in-app y suscripciones de ROI360. | Validar y medir automáticamente los ingresos de las compras in-app, las suscripciones con renovación automática y los eventos relacionados que llegan a través de App Store (iOS) o Google Play (Android). | Sigue <Anchor target="_blank" href="/marketers/es/docs/purchase-and-subscription-validation-overview">estas instrucciones</Anchor> para:<ol><li>Configurar la integración con Google Play.</li><li>Configurar la integración con App Store para iOS.</li><li>Integrar el conector del SDK de compras de AppsFlyer.</li><li>Probar la medición de los ingresos por compras in-app y suscripciones.</li><li>Publicar las versiones de la app con el conector del SDK.</li></ol> | Desarrollador/Marketer |
| Configura los reportes de Revenue ETL. (Disponible para los suscriptores de ROI360 Advanced) | Enviar y ver los datos de ingresos en tu sistema de BI con la mejor granularidad disponible, actualizados varias veces al día. | Configura los <Anchor target="_blank" href="/marketers/es/docs/revenue-etl-reports">reportes de ETL de ingresos</Anchor>. | Marketer / Desarrollador de BI |

</Accordion>

<div data-zendesk-anchors="overview=acerca-de-roi360 h_01HKHGX9JJQQCKF9SDZRSCM1XJ=acerca-de-roi360 h_01HYJ8PSPTFR6QH329TBR73AXM=cost-onboarding h_01HYJ8PSPTKBZ60TF7T0EMSCXW=ad-revenue-onboarding h_01HYJ8PSPTWK4SEGVJWG5J86E2=revenue-onboarding" />
