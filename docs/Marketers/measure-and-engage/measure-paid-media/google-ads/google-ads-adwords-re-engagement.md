---
title: 'Google Ads (AdWords): re-engagement'
metadata:
  keywords:
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2022-01-20T09:55:51Z'
  edited_at: '2026-12-10T14:21:14Z'
  id: 4417296925073
  locale: es
  section: Google Ads
  section_id: 6551205645457
  url: https://support.appsflyer.com/hc/es/articles/4417296925073
---
> **En resumen:** Mide las campañas de retargeting de Google Ads.

<div id="google-ads-retargeting-campaigns" />

## Campañas de retargeting de Google Ads

Con AppsFlyer, puedes medir los resultados de las **campañas de aplicaciones para interacción de Google Ads**.  
En AppsFlyer, estas campañas se denominan campañas de <Anchor target="_blank" href="/marketers/es/docs/retargeting-attribution-guide">retargeting</Anchor>. AppsFlyer admite la obtención de datos de costos, clics e impresiones para campañas de retargeting. Esta integración te permite ver y medir tu gasto publicitario en Google Ads, y luego calcular el eCPI y el ROI de tus campañas de Google Ads.

Las campañas de retargeting están dirigidas a usuarios que instalaron tu app anteriormente.

* Las interacciones de retargeting realizadas por usuarios que todavía tienen instalada tu app se denominan **re-engagements**. Normalmente, esto da lugar al deep linking de los usuarios.
* Las interacciones de retargeting realizadas por usuarios que ya no tienen instalada tu app se denominan **reinstalaciones** o **reatribuciones**.

Para más información, consulta la <Anchor target="_blank" href="https://support.google.com/google-ads/answer/9234180">documentación de soporte de Google Ads para engagement</Anchor>.

<div id="setting-up-google-ads-app-campaigns-for-engagement" />

## Configuración de las campañas de aplicaciones para engagement de Google Ads

Antes de comenzar, revisa las <Anchor target="_blank" href="https://support.google.com/google-ads/answer/7365001?hl=en">instrucciones de Google sobre cómo compartir un enlace con otras cuentas de Google Ads</Anchor> para asegurarte de que tus campañas de engagement se midan correctamente mediante el ID de enlace existente.

Para medir las campañas de aplicaciones para engagement de Google Ads, sigue estos tres pasos:

<div id="enabling-retargeting-in-app-settings" />

<Accordion title="Activar el retargeting en la configuración de la app">

Para habilitar las campañas de retargeting de cualquier fuente de medios, debes activarlo a nivel de app. Si esta es la primera campaña de retargeting de tu app, haz lo siguiente:

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **Configuración de la app**.
2. Desplázate hasta la parte inferior.
3. Activa la **atribución de re-engagement**.

</Accordion>

<div id="enable-google-ads-retargeting-in-appsflyer" />

<Accordion title="Activa el retargeting de Google Ads en AppsFlyer">

* Sigue las <Anchor target="_blank" href="/marketers/es/docs/google-ads-adwords-integration-setup-for-advertisers#step-2-set-up-google-ads-on-appsflyer-mandatory">instrucciones</Anchor> para configurar Google Ads en AppsFlyer.

</Accordion>

<div id="importing-session-start-conversions-in-google-ads" />

<Accordion title="Importar conversiones de session_start en Google Ads">

Para registrar las conversiones de las campañas de re-engagement en **Google Ads**, debes importar el evento session\_start en Google Ads.

Este evento aparece en Google Ads si al menos un usuario abre la app después de activar el retargeting en AppsFlyer para Google Ads. Para asegurarte de que todo funciona correctamente, abre la app tú mismo después de activar el retargeting.

Para más información sobre cómo importar conversiones en Google Ads, consulta <Anchor target="_blank" href="/marketers/es/docs/google-ads-adwords-integration-setup-for-advertisers#step-4-measure-your-app-conversions-mandatory">aquí</Anchor>.

<div id="note" />

> 📘 **Advertencia**
>
> A diferencia de los demás eventos, session\_start puede ser reclamado por la API de Google Ads, aunque no importes session\_start desde AppsFlyer a Google Ads.
> Sin embargo, en ese caso, estas conversiones seguirán atribuyéndose en AppsFlyer. Esto **genera una diferencia significativa entre tus datos en AppsFlyer y en Google Ads**. Además, esto **impide que Google Ads optimice** la segmentación de usuarios de tu campaña.

</Accordion>

<div id="setting-up-deep-linking-for-app-campaigns-for-engagement" />

<Accordion title="Configuración de deep linking para las campañas de aplicaciones para engagement">

Las campañas de aplicaciones para engagement de Google Ads requieren que <Anchor target="_blank" href="https://support.google.com/google-ads/answer/6310747?hl=en&ref_topic=3121770">utilices deep links para las campañas de re-engagement</Anchor>. No se pueden utilizar soluciones de deep linking de terceros debido a una incompatibilidad de dominios. Esto incluye OneLink de AppsFlyer. Utiliza tus propios <Anchor target="_blank" href="https://support.google.com/google-ads/answer/6046977?hl=en">App Links, Universal Links o esquemas URI personalizados desarrollados internamente</Anchor>.

No es necesario añadir parámetros adicionales al deep link (is\_retargeting=true y pid=adwords no son obligatorios).

</Accordion>

<div id="dynamic-remarketing-and-shopping-campaigns" />

## Campañas de remarketing dinámico y compras

AppsFlyer admite el remarketing dinámico para apps y las campañas de compras. La plataforma de AppsFlyer las trata como cualquier otra campaña de re-engagement.

* Para más información sobre el remarketing dinámico para aplicaciones, haz clic <Anchor target="_blank" href="https://support.google.com/adwords/answer/7538938">aquí</Anchor>.
* Para más información sobre las campañas de compras, haz clic <Anchor target="_blank" href="https://support.google.com/google-ads/answer/2454022?hl=en">aquí</Anchor>.
* Para más información sobre Google Ads para engagement, haz clic <Anchor target="_blank" href="https://support.google.com/google-ads/answer/9234180">aquí</Anchor>.

<div id="support-for-non-app-campaigns" />

### Soporte para campañas que no son de aplicaciones

Con su solución actualizada [W2AA](https://support.google.com/google-ads/answer/16440462?hl=en "https://support.google.com/google-ads/answer/16440462?hl=en") (adquisición de la web a la aplicación), Google se atribuye las instalaciones (first\_open) y las reatribuciones (reinstall\_open) de cualquier tipo de campaña, incluidas las que no son de aplicaciones (distintas de ACI / ACE / ACPre). Esto se suma a las atribuciones de re-engagement (session\_start), que siempre han sido compatibles con las campañas que no son de aplicaciones.

El único caso en el que Google no se atribuirá instalaciones de campañas que no son de aplicaciones es cuando la URL final lleve al usuario directamente del anuncio de Google a la App / Play store. En ese caso, Google recomienda usar campañas ACI (de aplicaciones) y evitar las campañas que no son de aplicaciones. La forma recomendada de medir las instalaciones en ese caso es mediante la solución W2A googleads\_int de AppsFlyer, como se explica <Anchor target="_blank" href="/marketers/es/docs/google-ads-adwords-create-web-based-campaigns">aquí</Anchor>.

<div id="see-also" />

> 📄 **Ver también**
>
> * Para conocer las consideraciones relacionadas con iOS 14, consulta <Anchor target="_blank" href="/marketers/es/docs/get-skan-postback-data-from-google-ads">Interoperabilidad de SKAdNetwork de Google Ads con AppsFlyer</Anchor>.

<div data-zendesk-anchors="google-ads-retargeting-campaigns=campa%C3%B1as-de-retargeting-de-google-ads h_01HDP34BWZFG09ABN5NQB6EY32=campa%C3%B1as-de-retargeting-de-google-ads setting-up-google-ads-app-campaigns-for-engagement=configuraci%C3%B3n-de-las-campa%C3%B1as-de-aplicaciones-para-engagement-de-google-ads h_01HDP34BWZXXNZDE0SR4MXBC9V=configuraci%C3%B3n-de-las-campa%C3%B1as-de-aplicaciones-para-engagement-de-google-ads h_01HDP34BWZNHY08NDX6YSE9CXR=enabling-retargeting-in-app-settings h_01HDP34BWZNNNT4HRMXJB2X3S2=enable-google-ads-retargeting-in-appsflyer h_01HDP34BWZ8MGJKEZFC77VYWNG=importing-session-start-conversions-in-google-ads h_01HDP34BWZHWVKKNB7CEHY73R0=advertencia h_01HDP34BWZ64XG2G0PTH6XCCMG=setting-up-deep-linking-for-app-campaigns-for-engagement dynamic-remarketing-and-shopping-campaigns=campa%C3%B1as-de-remarketing-din%C3%A1mico-y-compras h_01HDP34BWZ990SD3B1C5DZRESK=campa%C3%B1as-de-remarketing-din%C3%A1mico-y-compras h_google-non-app-campaign-support=soporte-para-campa%C3%B1as-que-no-son-de-aplicaciones support-for-nonapp-campaigns-demand-gen-and-sem=soporte-para-campa%C3%B1as-que-no-son-de-aplicaciones h_01HDP2XBSEJVQ5G0MD0V5R05CM=ver-tambi%C3%A9n" />
