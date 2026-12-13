---
title: Ver los datos de costo agregados de los enlaces de atribución
metadata:
  keywords:
    - eCPI
    - clicks
    - ROI
    - Advertisers
    - Agencies
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-maytav-avnat
    - Marketers
    - Agencies
    - ROI360
  created_at: '2020-05-20T10:50:58Z'
  edited_at: '2026-11-18T13:31:09Z'
  id: 360008981698
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/360008981698
---
> **Resumen:** Consulta los datos de costo agregados de cada clic en un anuncio, tal como los reportan las ad networks en el enlace de atribución.

<div id="basic-cost-reporting" />

## Reporte básico de costos

Reportan los datos de costo a AppsFlyer:

* Las ad networks: cada vez que un usuario hace clic en un anuncio. Consultar el costo de las campañas en AppsFlyer ayuda a los anunciantes a medir el ROI y a tomar las decisiones de presupuesto adecuadas.
  * El costo se reporta en el <Anchor target="_blank" href="/marketers/es/docs/about-link-structure-and-parameters">enlace de atribución</Anchor> con el modelo de costo por instalación (CPI).
  * Cuando envíes el enlace de atribución a la ad network, asegúrate de que la ad network <Anchor target="_blank" href="/partners/es/docs/cost-reporting-on-the-attribution-link-for-ad-networks">añada los parámetros de reporte de costos</Anchor>.
* <Anchor target="_blank" href="/marketers/es/docs/roi360-cost-aggregation-overview">Opciones avanzadas de agregación de costos</Anchor>, como la API e Importación de costos (carga de archivos CSV).

  * Los métodos de agregación de costos admiten, además del CPI, otros modelos de costo que usa el partner, como CPA, CPC y CPM.

<div id="viewing-ad-cost-by-click" />

<Accordion title="Ver el costo publicitario reportado en el enlace de atribución">

Los datos de costo reportados en los enlaces de atribución se agregan y se pueden consultar en tiempo real (como máximo, hasta 2 horas después del clic en el enlace) en los dashboards de AppsFlyer, en los reportes de performance y en los reportes de raw data.

En el ***Dashboard general,** el Reporte de performance agregado* incluye datos de costo, clics, impresiones, ROI y eCPI medio.

<Image align="center" alt="CostReporting.jpg" src="https://files.readme.io/5d4dbe5dc74fd0915924518f76c63e379f0b072b5d5dbb7a7f92455b83e33a12-17313191631633.jpg" />

Los reportes de performance y de raw data también se pueden <Anchor target="_blank" href="/marketers/es/docs/raw-data-reporting-overview">descargar</Anchor>.

</Accordion>

<div id="ad-networks-providing-cost-by-click-data" />

<Accordion title="Ad networks que proporcionan datos de costo en el enlace de atribución">

En las ad networks que reportan el costo en el enlace de atribución, las dimensiones admitidas son las que incluye el enlace.

**Entre las ad networks que reportan el costo en el enlace de atribución están:**

* AdAction
* Aura de Unity
* Blind Ferret
* Chartboost
* Cross Install
* Digital Turbine
* Fyber
* HangMyAds
* ironSource
* Criteo DSP (Manage)
* Mintegral
* TikTok for Business
* Vungle
* <Anchor target="_blank" href="https://docs.google.com/spreadsheets/d/e/2PACX-1vTMPZ9anfZoFBelK2bsBUoHG9n4YE3WxpXOayDF_wI8vyYClM6_6yXelFCZ3khwhd9Z_5Louxd4VVgx/pub?gid=0&single=true&output=csv">Ver la lista completa de ad networks que admiten el costo en el enlace de atribución</Anchor>

</Accordion>

<div id="limitations" />

<Accordion title="Limitaciones">

Limitaciones del costo en el enlace de atribución:

* El costo solo se reporta con el modelo de costo por instalación (CPI). No se admiten otros modelos, como CPA, CPC y CPM.
* Las <Anchor target="_blank" href="/marketers/es/docs/self-reporting-networks-srns">redes de autorreporte</Anchor> (SRN) no reportan el costo en el enlace de atribución.
* Los datos de costo del enlace de atribución no se pueden modificar. Por lo tanto, una vez registrados en AppsFlyer, no se pueden cambiar, aunque haya errores en el reporte de los datos.

</Accordion>

<div data-zendesk-anchors="basic-cost-reporting=reporte-b%C3%A1sico-de-costos h_01HX954Y5X7ZP2VMB5W2XAMCR0=reporte-b%C3%A1sico-de-costos h_01HX954Y5XTRRQV4JHA5XX1AQ0=viewing-ad-cost-by-click h_01HX954Y5XV8M2R2VDAV34641R=ad-networks-providing-cost-by-click-data h_01HX954Y5X84BM7F8TGQRDPBTS=limitations" />
