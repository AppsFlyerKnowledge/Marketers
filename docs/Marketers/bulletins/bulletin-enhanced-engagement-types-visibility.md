---
title: Visibilidad mejorada de los tipos de interacción
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2024-10-29T15:52:59Z'
  edited_at: '2026-12-10T14:10:58Z'
  id: 29614354758545
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/29614354758545
---
| **¿Qué hay de nuevo?** | Los Tipos de Interacción Enriquecidos (ETT) estarán visibles para TODAS las cuentas. |
| --- | --- |
| **¿Cuál es el impacto?** | <ul><li>se reportará para todas las redes compatibles (tanto redes de clic como SRN).</li><li>Si falta el parámetro `engagement_type`  o no coincide, <Anchor target="_blank" href="/marketers/es/docs/bulletin-unspecified-engagement-type">se usará de forma predeterminada `click_unspecified` o `impression_unspecified`</Anchor>.</li><li>Las vistas interactuadas y los clics interactivos tendrán <Anchor target="_blank" href="/marketers/es/docs/about-enriched-engagement-types#attribution-model-with-enriched-engagement-types-beta">la misma prioridad de atribución</Anchor> que los clics, asegurando coherencia en todas las redes publicitarias.</li><li>Sin impacto en la atribución ni en el número de instalaciones.</li><li>(Solo para redes que no admiten SRN ) Nuevos controles deslizantes de ventana retrospectiva (en la pestaña Integración) para clics y vistas interactuadas, con un valor predeterminado de 7 días.</li><li>En las redes SRN compatibles, la ventana de lookback se toma de la ventana de lookback de clic configurada en la pestaña **Intergration** del partner.</li><li>Puedes ver la dimensión **Tipo de Interacción** en los paneles.</li><li>`engagement_type` se incluye en los informes de datos brutos si lo selecciona el anunciante.</li><li>Las visualizaciones interactivas se reportan con `attributed_touch_type=impression` (también aplica para Google Ads).</li><li>A partir del 19 de noviembre, puede producirse un cambio de clics a vistas comprometidas.<ul><li>Una disminución en `attributed_touch_type=click`</li><li>/docs/about-enriched-engagement-types#enriched-engagement-types</li></ul></li><li>Las vistas comprometidas se miden y se reportan incluso si el interruptor de **view-through** está desactivado. Para identificar esas impresiones como vistas comprometidas, utiliza la métrica `engagement_type=engaged_view` en dashboards y reportes de raw data en lugar de basarte únicamente en `attributed_touch_type`.</li><li>Las impresiones totales incluyen tanto vistas comprometidas como vistas regulares. Para calcular el IPM, debes **restar las engaged views de las impresiones totales** porque las vistas engaged views son un subconjunto de las impresiones, y contarlas dos veces aumentaría el conteo de impresiones.</li><li>Las instalaciones siempre se atribuirán al tipo de toque más fuerte. Si se reportan tanto una vista como una vista comprometida, la instalación se atribuirá a la vista comprometida (la vista no se registrará como colaboradora, porque procede de la misma campaña).</li></ul> |
| **Fecha de vigencia** | 19 de noviembre de 2024 |
| **Redes publicitarias compatibles** | Actualmente, solo las redes permitidas pueden reportar tipos de interacción a AppsFlyer. |
| **Lo que debes saber** | Toda la información relacionada con ETT se puede encontrar en la base de conocimientos:<ul><li><Anchor target="_blank" href="/marketers/es/docs/about-enriched-engagement-types">Tipos de Interacción Enriquecidos</Anchor></li><li><Anchor target="_blank" href="/partners/es/docs/enriched-engagement-types-guide-for-ad-networks">Guía de Tipos de Interacción Enriquecidos para Socios</Anchor></li></ul> |