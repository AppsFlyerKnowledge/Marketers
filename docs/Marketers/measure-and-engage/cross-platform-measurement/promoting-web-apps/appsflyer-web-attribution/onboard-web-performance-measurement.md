---
title: Incorpora la medición del rendimiento web
metadata:
  keywords:
    - Attribution
    - Agencies
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
    - Web Attribution
    - Agencies
  created_at: '2026-02-04T19:35:31Z'
  edited_at: '2026-11-25T01:18:52Z'
  id: 43529798016401
  locale: es
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/es/articles/43529798016401
---
> **Resumen:** Sigue las instrucciones de onboarding que se incluyen en esta guía para configurar la atribución web de AppsFlyer. Una vez configurado, podrás medir y atribuir las visitas y los eventos web a las fuentes de marketing, comprender qué factores impulsan los resultados significativos del sitio web y proporcionar soporte para la medición multiplataforma.

<div id="about-web-performance-measurement" />

## Acerca de la medición del rendimiento web

La medición del rendimiento web te ayuda a relacionar lo que ocurre en tu sitio web, como las visitas y los eventos web, con las fuentes de marketing que los impulsaron. En otras palabras, te muestra qué fuentes de medios y campañas atraen a los usuarios a tu sitio web e influyen en sus acciones posteriores, para que puedas medir el rendimiento y optimizar el ROI.

<div id="create-a-web-app-in-appsflyer" />

### Sobre la atribución web de AppsFlyer

<Embed title="Incorpora la medición del rendimiento web" typeOfEmbed="youtube" url="https://www.youtube.com/embed/tJ_LoaQinzY" providerUrl="https://www.youtube.com" />

<div id="set-up-network-integrations-postbacks-and-cost-measurement" />

### Configura integraciones de red, postbacks y medición de costes

<Embed title="Incorpora la medición del rendimiento web" typeOfEmbed="youtube" url="https://www.youtube.com/embed/-sYIv3YQEwo" providerUrl="https://www.youtube.com" />

Para empezar a realizar la medición de las visitas al sitio web y los eventos web en AppsFlyer, sigue los pasos de onboarding que se indican en la siguiente lista de verificación para la configuración de la atribución web de AppsFlyer.

<div id="web-performance-measurement-setup-checklist" />

## Lista de comprobación para la configuración de la atribución web de AppsFlyer

Utiliza la tabla siguiente para completar las tareas clave de configuración, quién debe hacer qué y en qué orden, a fin de empezar a recopilar visitas y eventos web en AppsFlyer.

Empieza por crear y configurar tu aplicación web. Después, implementa y valida la recopilación de datos, conecta tus fuentes de medios y ejecuta una comprobación del estado antes de usar los datos para tomar decisiones sobre campañas.

| Tarea | Acciones requeridas | Dónde aprender a | Quiénes participan |
| --- | --- | --- | --- |
| 1. Crear una aplicación web | **Para crear la aplicación:**<ol><li>En **Mis aplicaciones**, haz clic en **Añadir aplicación** y selecciona **Sitio web**.</li><li>Ingresa los datos de tu sitio web.</li><li>Configura la **zona horaria** y la **moneda** de los reportes.</li></ol>**Para obtener el ID del Web SDK:**<ol><li>Abre la página **de configuración de la aplicación**.</li><li>Copia el **ID del SDK web** y compártelo con tus desarrolladores.</li></ol> | <ul><li><Anchor target="_blank" href="/marketers/es/docs/adding-an-app-to-appsflyer#web">Configurar los ajustes de la aplicación web</Anchor></li><li><Anchor target="_blank" href="https://www.youtube.com/watch?v=MOn_UsirYCU">Ver: Cómo crear una aplicación web en AppsFlyer</Anchor></li></ul> | Comercializador |
| 2. Crear URLs para la atribución web de AppsFlyer | En la página **de configuración de la aplicación**, configura los ajustes de atribución de la aplicación web, como las ventanas de lookback de atribución y los eventos de adquisición de usuarios.  <br />  <br />Revisa también los ajustes de re-engagement y los dominios excluidos.  <br />  <br />Si quieres usar un evento de adquisición de usuarios personalizado, vuelve a este ajuste después de que AppsFlyer reciba el evento de tu sitio web. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/configure-web-performance-measurement-settings">Configurar los ajustes de atribución de la aplicación web</Anchor></li></ul> | Comercializador |
| 3. (Opcional) Crear una línea de productos para la medición multiplataforma | Agrupa tu sitio web y las aplicaciones relacionadas en una línea de productos, o añade tu aplicación web a una línea de productos existente. Para conectar los recorridos de clientes identificados, envía el mismo Customer User ID (CUID) desde el sitio web y las aplicaciones. Omite este paso si solo necesitas informes independientes del sitio web. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/product-line-group-apps-for-cross-platform-attribution">Crear una línea de productos</Anchor></li></ul> | Marketer / Desarrollador |
| 4. Elige cómo enviar los datos web e implementar la recopilación de datos | Utiliza el Web SDK, la Server-to-Server (S2S) API o ambos. Utiliza la API S2S junto con el Web SDK para ampliar la cobertura de la medición y enriquecer los datos de los eventos, o úsala por sí sola para una integración totalmente del lado del servidor. Acordad qué acciones del cliente vais a medir, incluidos el evento de adquisición de usuarios, los eventos de ingresos y las propiedades pertinentes. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk">Integra el SDK web en tu sitio web</Anchor></li><li><Anchor target="_blank" href="/marketers/es/docs/server-to-server-s2s-api-for-web-performance-measurement">Configura la API S2S para la medición del rendimiento web</Anchor></li></ul> | Marketer / Desarrollador / Ingeniero de inteligencia de negocio (BI) |
| 5. Valida la implementación del Web SDK | **Si utilizas el Web SDK:**<ol><li>Ve a **Configuración** > **Pruebas de integración del SDK** > **Prueba del Web SDK**.</li><li>Ejecuta una prueba para verificar las cargas de página, los eventos, las llamadas de identificación y las propiedades de los eventos.</li></ol>Repite la prueba después de cambiar la implementación. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/use-the-web-sdk-test-page">Prueba la integración del SDK web</Anchor></li></ul> | Desarrollador / Marketer |
| 6. Configurar la integración con los partners compatibles | Crea URLs utilizando el parámetro de atribución correcto para obtener resultados de atribución más precisos y granulares. Después, aplícalos a las URL de las páginas de destino de tus campañas. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/choose-attribution-parameters-for-landing-page-urls">Selecciona los parámetros de atribución para las URLs de las landing pages</Anchor></li></ul> | Comercializador |
| 7. Exportar datos de atribución web de AppsFlyer desde Data Locker | Activa los partners y asigna los eventos del sitio web que quieres que cada partner reciba como postbacks. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Configurar postbacks web</Anchor></li></ul> | Comercializador |
| 8. Calcular el costo de las campañas en la web<br /><br />**(Solo para ROI360)** | Conecta la app de tu sitio web a las redes compatibles en la configuración de costo para recopilar costo, clics e impresiones. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/web-integrations-postbacks-and-cost-clicks-and-impressions-measurement">Configurar la medición de costo web</Anchor></li></ul> | Marketer / Ingeniero de BI |
| 9. Ejecuta el agente de comprobación del estado de la web | **Para ejecutar el agente de comprobación del estado de la web:**<ol><li>En **Agent Hub**, configura y ejecuta el agente de **Comprobación del estado de la web** para tu aplicación web.</li><li>Revisa los resultados y las soluciones recomendadas.</li><li>Resuelve los problemas pertinentes y vuelve a ejecutar el agente para verificar los cambios.</li></ol>Utiliza comprobaciones periódicas para monitorizar tu configuración a lo largo del tiempo. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/beta-agent-hub-overview#h_01M3PDTFQEP2RQW39AD8127J19">Comprobación del estado de la web en Agent Hub</Anchor></li></ul> | Marketer / desarrollador |
| 10. Consulta el performance del sitio web en My Dashboards | En **My Dashboards**, selecciona la plantilla **Medición del performance web** para analizar el performance del sitio web. Para crear informes multiplataforma, utiliza el dashboard **Cross-Platform** con tu línea de producto. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/my-dashboards#atribución-web-en-el-dashboard-entre-plataformas">Utiliza My Dashboards</Anchor></li></ul> | Comercializador |
| 11. (Opcional) Explora el performance de tu sitio web con IA | Analiza los datos de tu sitio web con el **Asistente de IA** de AppsFlyer o con la herramienta de IA que prefieras, conectada mediante el MCP de AppsFlyer. Para ello, necesitas acceso al Asistente de IA o al MCP. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/ai-assistant">Utiliza el Asistente de IA</Anchor></li><li><Anchor target="_blank" href="/marketers/es/docs/beta-appsflyer-mcp">Configura el MCP de AppsFlyer</Anchor></li></ul> | Marketer / Analista |
| 12. (Opcional) Exporta los datos de Medición del performance web desde Data Locker | Configura **Data Locker** para los reportes de datos sin procesar de la medición del rendimiento web, de modo que los equipos de business intelligence y de análisis puedan analizar los viajes web. | <ul><li><Anchor target="_blank" href="/marketers/es/docs/export-web-performance-measurement-report-data-from-data-locker">Exportar datos de atribución web de AppsFlyer desde Data Locker</Anchor></li></ul> | Marketer / Ingeniero de BI |

<div data-zendesk-anchors="about-appsflyer-web-attribution=acerca-de-la-medici%C3%B3n-del-rendimiento-web h_01KGN43TYPKCQ7H3SRRHHPT387=acerca-de-la-medici%C3%B3n-del-rendimiento-web how-to-create-a-web-app-in-appsflyer=sobre-la-atribuci%C3%B3n-web-de-appsflyer h_01KVSNN9H462X8DVYBS6TJ8JXQ=sobre-la-atribuci%C3%B3n-web-de-appsflyer how-to-set-up-network-integrations-postbacks-and-cost-measurement=configura-integraciones-de-red-postbacks-y-medici%C3%B3n-de-costes h_01KVSNSSZ7QY090JVWVTRF88ND=configura-integraciones-de-red-postbacks-y-medici%C3%B3n-de-costes appsflyer-web-attribution-setup-checklist=lista-de-comprobaci%C3%B3n-para-la-configuraci%C3%B3n-de-la-atribuci%C3%B3n-web-de-appsflyer h_01KGN43TYP1EV5KFQ37FC4SM0C=lista-de-comprobaci%C3%B3n-para-la-configuraci%C3%B3n-de-la-atribuci%C3%B3n-web-de-appsflyer" />
