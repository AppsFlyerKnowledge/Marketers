---
title: 'Boletín: Añadir una cola de prioridad al SDK de Android'
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-guy-sarfatty
    - Marketers
    - Mobile Attribution
  created_at: '2022-06-19T13:46:02Z'
  edited_at: '2026-12-10T14:10:04Z'
  id: 6971914107025
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/6971914107025
---
| **Novedades** | En la versión 6.7.0 introdujimos algunos cambios en la forma en que el SDK gestiona las distintas solicitudes a los servidores de AppsFlyer.<br /><br />Hemos observado que hay apps que intentan enviar eventos in-app antes de haber iniciado el SDK. Con este cambio, nos aseguramos de que todo se ejecute en el orden correcto. |
| --- | --- |
| **Qué ha cambiado** | **Antes del cambio**: En versiones anteriores del SDK, la app podía enviar eventos in-app a AppsFlyer antes de llamar al método `start` del SDK (es decir, antes de que la conversión se enviara al Servidor).<br /><br />**Después del cambio**: A partir de esta versión, se da prioridad a la solicitud de conversión y todos los eventos in-app que tienen lugar antes de llamar a `start` se almacenan y esperan a que se envíe la solicitud de conversión. |