---
title: 'Boletín: actualización de la API S2S de AppsFlyer'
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
  created_at: '2023-11-28T16:26:35Z'
  edited_at: '2026-12-10T14:12:54Z'
  id: 20509378973457
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/20509378973457
---
| **Novedades** | Para ofrecer una experiencia más segura en el uso de la API y reducir el fraude, AppsFlyer ha actualizado su API de servidor a servidor (S2S) para eventos in-app. El endpoint actual quedará obsoleto en el futuro y te recomendamos que empieces a planificar el cambio.<br /><br />AppsFlyer está trabajando en una solución para partners tecnológicos externos que envían datos en tu nombre. |
| --- | --- |
| **Fecha de vigencia** | 12 de diciembre de 2023 |
| **Requisitos previos** | Solo un administrador puede actualizar la nueva API S2S. |
| **Acción requerida** | Actualiza los siguientes campos para enviar eventos in-app S2S a AppsFlyer:<ol><li>Ve a la <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/post_s2s_inappevent">API de POST de evento in-app S2S</Anchor>.</li><li>Sustituye la URL:<br />De <Anchor target="_blank" href="https://api2.appsflyer.com/inappevent">https://api2.appsflyer.com/inappevent</Anchor><br />A <Anchor target="_blank" href="https://api3.appsflyer.com/inappevent">https://api3.appsflyer.com/inappevent</Anchor></li><li>Actualiza el encabezado Authorization: sustituye la clave de desarrollador por la <Anchor target="_blank" href="/marketers/es/docs/managing-appsflyer-tokens">**nueva clave S2S**</Anchor>.</li><li>Si envías eventos S2S a AppsFlyer a través de un partner integrado (como Segment, Tealium, Amplitude, mParticle, RevenueCat u otros), ponte en contacto con él para saber cómo actualizar la integración.</li></ol> |
| **Medidas recomendadas:** | **Antes de actualizar la nueva API en todas tus llamadas de producción:**<br /><br />Te recomendamos encarecidamente que envíes varios eventos in-app de prueba al nuevo endpoint y **te asegures de que no se devuelva ningún error**. |
| **Lo que debes saber** | Si te preocupa que se envíen eventos de fraude al endpoint anterior después de actualizar la nueva API, ponte en contacto con tu CSM o con el soporte de AppsFlyer. Asegúrate de incluir los ID de aplicación correspondientes.<br /><br />Después de completar la migración a producción, AppsFlyer bloqueará el endpoint de la API antigua para estas aplicaciones, por lo que también se bloquearán las llamadas de fraude. |
| **¿Quién debe actualizar la nueva API?** | Solo los anunciantes deben actualizar la nueva API S2S para eventos in-app. |
| **Acerca de la API S2S** | Saber más sobre <Anchor target="_blank" href="/marketers/es/docs/managing-appsflyer-tokens">S2S y los tokens de API</Anchor>. |