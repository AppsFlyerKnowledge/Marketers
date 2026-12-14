---
title: 'Boletín: migración de Digital Turbine a la integración unificada con AppsFlyer'
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-09-01T10:27:56Z'
  edited_at: '2026-12-10T14:33:24Z'
  id: 50419778565521
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/50419778565521
---
| **Sección** | **Detalles** |
| --- | --- |
| **Novedades** | Digital Turbine (DT) está migrando a los anunciantes del PID heredado `digitalturbine_int` al nuevo PID unificado `onedigitalturbine_int`, como parte de la migración de DT a su plataforma Ads.<br /><br />La integración unificada te da acceso a las capacidades de machine learning de DT y a sus señales de dispositivo propias (first-party). |
| **Fecha de entrada en vigor** | 1 de octubre de 2026 |
| **Lo que debes saber** | **Nueva fuente de medios**<ul><li>La nueva fuente de medios es `onedigitalturbine_int`.</li></ul>**Dimensiones de los reportes de campañas**<ul><li>Los reportes pasan de Campaign/Campaign ID a Adset/Adset ID.</li><li>Esto afecta a los reportes de cohortes y de LTV.</li></ul>**Reportes durante la transición**<ul><li>Selecciona ambas fuentes de medios (`digitalturbine_int` y `onedigitalturbine_int`) cuando revises los reportes durante el periodo de transición.</li><li>Revisa los dashboards personalizados, las integraciones de BI o los reportes guardados que hagan referencia al PID heredado, ya que no detectarán automáticamente el nuevo PID.</li></ul> |
| **Qué debes hacer** | <ol><li>Genera nuevos enlaces de atribución con la <Anchor target="_blank" href="https://docs.digitalturbine.com/measurement/mmp-guides/appsflyer">guía de integración DT&lt;>AppsFlyer</Anchor> y envíalos a tu gestor de cuenta de DT.</li><li>DT migrará tus campañas a los nuevos enlaces. No tienes que volver a crearlas manualmente.</li><li>Mantén activa la integración heredada hasta que venza tu ventana de lookback, para que las conversiones en curso se sigan atribuyendo correctamente. El día de la transición, pasa a reportar los costos únicamente a través de la Unified Reporting API de DT. Hazlo en cuanto `onedigitalturbine_int` esté activo y no uses ambas a la vez para no contabilizar dos veces la inversión.</li></ol>**Reporting API y datos de costos**<ul><li>Pasa de la Reporting API heredada a la Unified Reporting API de DT para evitar datos duplicados.</li><li>InCost se configura a nivel de cuenta.</li><li>La pestaña de costo a nivel de app se está retirando progresivamente en las redes migradas.</li><li>Se requiere autenticación de API a nivel de cuenta en la configuración del partner `onedigitalturbine_int`.</li><li>No se necesita Client ID ni Secret para los datos de costos. AppsFlyer los recibe directamente de DT. Lo que cambia es el flujo de configuración: antes, la integración de costos se activaba app por app y ahora se configura una sola vez a nivel de cuenta para varias apps.</li></ul>**Fecha límite de la migración**<ul><li>La **fecha límite es el 1 de octubre de 2026**. Genera tus nuevos enlaces lo antes posible.</li><li>DT supervisará los datos de entrega y de costos después de la migración.</li><li>Si tienes algún problema, ponte en contacto con el equipo de soporte de AppsFlyer o con tu CSM, o habla con tu gestor de cuenta de DT.</li></ul> |