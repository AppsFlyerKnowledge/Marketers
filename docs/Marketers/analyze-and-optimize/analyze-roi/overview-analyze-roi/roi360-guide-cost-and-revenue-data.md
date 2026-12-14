---
title: 'Guía de ROI360: datos de costos e ingresos'
metadata:
  keywords:
    - cost
    - Advertisers
    - Premium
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
  created_at: '2022-11-10T13:52:03Z'
  edited_at: '2026-12-10T13:53:55Z'
  id: 10515748254609
  locale: es
  section: Overview
  section_id: 15173289016593
  url: https://support.appsflyer.com/hc/es/articles/10515748254609
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Resumen**: Obtén datos de costos e ingresos para conocer tu ROI y tu ROAS totales.

<Image align="center" alt="M_emptyState.png" src="https://files.readme.io/5eec5be77bf0b72afdd95b1957642cc67ba509000bc756ac68d87da5e96ed08e-11832563913489.png" />

<div id="overview" />

## Visión general

ROI360 es un conjunto exclusivo de herramientas de reporte de costos e ingresos que te ofrece los datos más precisos lo antes posible.

Al combinar los insights de costos e ingresos, obtienes una visión completa de tu retorno de la inversión publicitaria (ROAS) y de tu retorno de la inversión (ROI).

<div id="cost-tools" />

### Herramientas de costos

Las herramientas de costos de ROI360, antes conocidas como Xpend, agregan y reportan los datos de costos. En la siguiente tabla se describe el conjunto completo de herramientas y funciones de costos. Haz clic en los enlaces para obtener más información sobre cada función.

<table><thead><tr><th>Herramienta</th><th>Descripción</th></tr></thead><tbody><tr><td><a href="./roi360-cost-aggregation-overview" target="_blank">Costo atribuido</a></td><td><p><span>Datos de costos vinculados a la atribución, los clics y las impresiones, con el máximo nivel de granularidad disponible.</span></p><p><span>Incluye acceso a más de 80 integraciones por API, para que puedas conectarte fácilmente a ad networks globales o locales.</span></p></td></tr><tr><td><a href="./import-cost-data" target="_blank">Importación de archivos</a></td><td><span>Importación de costos para registrar los datos de costos que no se reciben por API.</span></td></tr><tr><td><a href="./incorporate-agency-fees-into-campaign-costs" target="_blank">Comisiones de agencia</a></td><td><span>Cálculo de las comisiones de agencia incluido en tu costo.</span></td></tr><tr><td><a href="./set-up-and-use-roi360-cost-etl-reports" target="_blank">Cost ETL\*</a></td><td>Envía a tu bucket de AWS S3 o GCS los datos de costos de las campañas, que se actualizan 4 veces al día, listos para cargarlos en los sistemas de BI del anunciante.</td></tr><tr><td colspan="2">\* Disponible con el paquete avanzado de ROI360</td></tr></tbody></table>

**Nota**: También puedes agregar los <Anchor target="_blank" href="/marketers/es/docs/view-aggregated-cost-data-for-attribution-links">datos de costos reportados en el enlace de atribución</Anchor> sin ROI360. Sin embargo, este método solo sirve para el modelo de costo CPI, no para otros modelos, como CPA, CPC y CPM.

<div id="revenue-tools" />

### Herramientas de ingresos

Las herramientas de ingresos de ROI360 agregan y reportan los datos de ingresos teniendo en cuenta las compras in-app, las suscripciones y los ingresos publicitarios. Los impuestos y las comisiones de las tiendas de aplicaciones también se incluyen en las métricas de ingresos. En la siguiente tabla se describe el conjunto completo de herramientas y funciones de ingresos. Haz clic en los enlaces para obtener más información sobre cada función.

<table><thead><tr><th>Herramienta</th><th>Descripción</th></tr></thead><tbody><tr><td><a href="./purchase-and-subscription-validation-overview" target="_blank">Compras in-app</a></td><td><span>Reporte automático de las compras in-app validadas, incluidos los datos de las transacciones posteriores, como reembolsos o cancelaciones.</span></td></tr><tr><td><a href="./purchase-and-subscription-validation-overview" target="_blank">Ingresos por suscripciones</a></td><td><span>Reporte automático de las suscripciones, incluidos los cambios, las cancelaciones y compartir en familia.</span></td></tr><tr><td><a href="./roi360-guide-ad-revenue-attribution" target="_blank">Ingresos publicitarios</a></td><td>Acceso a más de 20 partners de ingresos publicitarios que se conectan por API o SDK y que ofrecen una mayor precisión y unos datos más actualizados.</td></tr><tr><td> <a href="./revenue-etl-reports" target="_blank">Revenue ETL</a>\*</td><td>Envía a tu bucket de AWS S3 o GCS los datos de ingresos, listos para cargarlos en los sistemas de BI del anunciante.</td></tr><tr><td colspan="2">\* Disponible con el paquete avanzado de ROI360</td></tr></tbody></table>

**Nota**: También hay algunas herramientas básicas de medición de ingresos que no se incluyen en ROI360. A diferencia de las herramientas incluidas en ROI360, estas requieren bastante configuración por parte de tus desarrolladores:

* <Anchor target="_blank" href="/marketers/es/docs/about-receipt-validation">Validación de recibos de compras in-app</Anchor>
* <Anchor target="_blank" href="/marketers/es/docs/purchase-and-subscription-validation-overview">Medición de los ingresos por suscripciones</Anchor>
* <Anchor target="_blank" href="/marketers/es/docs/roi360-revenue-attribution-overview">Registro de ingresos mediante eventos in-app personalizados</Anchor>

<div data-zendesk-anchors="overview=visi%C3%B3n-general h_01HKHGX9JJQQCKF9SDZRSCM1XJ=visi%C3%B3n-general cost-tools=herramientas-de-costos h_01HKHGX9JJRWDP9PMYP9CFA7MQ=herramientas-de-costos revenue-tools=herramientas-de-ingresos h_01HKHGX9JJFQ9ZM6J3B2D5G6C5=herramientas-de-ingresos" />
