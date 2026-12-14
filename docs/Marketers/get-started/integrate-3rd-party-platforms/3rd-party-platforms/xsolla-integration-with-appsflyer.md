---
title: Integración de Xsolla con AppsFlyer
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2024-03-25T06:20:28Z'
  edited_at: '2026-12-10T14:04:35Z'
  id: 23593013687185
  locale: es
  section: 3rd-party platforms
  section_id: 6551199962257
  url: https://support.appsflyer.com/hc/es/articles/23593013687185
---
> **En resumen:** Xsolla, un partner integrado de AppsFlyer, es un partner tecnológico de comercio de juegos especializado en el procesamiento de pagos fuera de las plataformas de aplicaciones tradicionales. La integración entre Xsolla y AppsFlyer permite a Xsolla automatizar las compras de la tienda web y enviar ingresos a AppsFlyer para presentar el ROAS y el LTV completos del juego, incluidas las compras realizadas en la tienda web de Xsolla.

<div id="important" />

> 🚧 **Importante:**
>
> <Anchor target="_blank" href="/marketers/es/docs/about-raw-data-identifier-restrictions#restricciones-de-fuente-de-medios">Algunas fuentes de medios</Anchor> restringen el intercambio de datos con terceros. Por lo tanto, los postbacks para eventos restringidos no se enviarán a este partner, independientemente de la selección configurada para enviar postbacks.

<div id="integration-types" />

## Tipos de integración

Hay dos métodos de integración disponibles con Xsolla:

* [Integración de partners tecnológicos](#configuración-de-la-integración-de-partners-tecnológicos): Esta integración permite a Xsolla enviar compras e ingresos de la tienda web como eventos in-app móviles, mejorando así el ROAS y el LTV de la campaña de aplicaciones móviles más allá de las compras estándar de la tienda de aplicaciones.
* [Integración web](#configuración-de-la-integración-web): Esta integración permite a Xsolla enviar las visitas, las compras y los ingresos de la tienda web a tu aplicación de sitio web de AppsFlyer para que AppsFlyer pueda medir la performance de las campañas web que llevan a los usuarios del juego directamente a la tienda web.

**Requisitos previos:**

* Antes de configurar la integración, asegúrate de <Anchor target="_blank" href="/marketers/es/docs/partner-integrations#contact-details">contactar al partner</Anchor> y abrir una cuenta con este.
* Para que la integración funcione correctamente, asegúrate de compartir el ID de usuario de cliente (CUID) con AppsFlyer y de que coincida con el ID de usuario compartido con Xsolla. Esta alineación permite a los usuarios iniciar sesión en la tienda web de Xsolla y garantiza que los datos de los usuarios se envíen con precisión a AppsFlyer.

<div id="setting-up-the-tech-partner-integration" />

## Configuración de la integración de partners tecnológicos

**Requisito previo:** Antes de configurar la integración, asegúrate de <Anchor target="_blank" href="/marketers/es/docs/partner-integrations#contact-details">contactar al partner</Anchor> y abrir una cuenta con él. Antes de configurar una integración, asegúrate de <Anchor target="_blank" href="/marketers/es/docs/partner-integrations#contact-details">contactar al partner</Anchor> y abrir una cuenta con este.

**Para activar o editar la integración:**

1. **Para activarla:** en AppsFlyer, en el menú lateral, selecciona **Colaborar** > **Partner Marketplace**.  
   **Para editarla:** en AppsFlyer, en el menú lateral, selecciona **Colaborar**> **Integraciones activas**.
2. Selecciona la aplicación correspondiente.
3. Haz clic en **Configurar integración**.
4. En la **primera visita** aquí, deberás activar **Activar partner** para habilitar la configuración de los parámetros de integración. El selector debe estar activado mientras trabajes con el partner.  
    Para obtener más detalles sobre la activación de partners, haz clic <Anchor target="_blank" href="/marketers/es/docs/partner-activation-deactivation">aquí</Anchor>.
5. Completa la configuración utilizando las pestañas correspondientes, como se describe a continuación. Para ver una descripción detallada del Encabezado de la ventana de configuración de partner, haz clic <Anchor target="_blank" href="/marketers/es/docs/set-up-an-integrated-partner#about-the-integrated-partner-page">aquí</Anchor>.

La ventana de configuración solo hace uso de la pestaña **Integración**.

<div id="integration-tab" />

<Accordion title="Pestaña de Integración">

<div id="activate-partner" />

#### Activar socio

La configuración se realiza desde la página **Integraciones activas**, pero para encontrar al partner primero debes ir al <Anchor target="_blank" href="/marketers/es/docs/partner-integrations">marketplace</Anchor>. El conmutador debe permanecer encendido durante todo el tiempo que se trabaje con Xsolla. Obtén más información sobre la <Anchor target="_blank" href="/marketers/es/docs/partner-activation-deactivation">activación del partner</Anchor>.

<div id="advanced-privacy" />

#### Privacidad avanzada

Para las aplicaciones de iOS, aparece el selector de <Anchor target="_blank" href="/marketers/es/docs/apply-aggregated-advanced-privacy-framework">Privacidad avanzada</Anchor>. Cuando se activa, limita el intercambio de identificadores de usuario con el partner. Ten en cuenta que cuando el selector <Anchor target="_blank" href="/marketers/es/docs/apply-aggregated-advanced-privacy-framework">Privacidad avanzada agregada</Anchor> está activado en la Configuración de la aplicación, la **Privacidad avanzada (para iOS 14.5+ y versiones posteriores)** está activada y bloqueada de forma predeterminada.

<div id="default-postbacks" />

#### Postbacks predeterminados

AppsFlyer envía postbacks predeterminados a Xsolla después de las instalaciones de los usuarios. Usa esta sección para <Anchor target="_blank" href="/marketers/es/docs/set-up-an-integrated-partner#f">definir estos postbacks</Anchor>.

* **Desactivado:** Los postbacks de instalaciones no se envían a Xsolla.  
  **Nota:** La integración de Xsolla con AppsFlyer no requiere el envío de postbacks de instalación. Por lo tanto, se recomienda configurarlo en Desactivado.
* **Todas las fuentes de medios, incluidas las orgánicas:** Los postbacks de instalaciones se envían para los eventos atribuidos a cualquier partner y para los eventos orgánicos.

<Image align="center" alt="default_postbacks.png" src="https://files.readme.io/d78c2e8335e80c3a1b18b57ba3b2974ffd5622a3728c85b6ecd89569b48e905b-14963640623505.png" />

<div id="in-app-event-postbacks" />

#### Postbacks de eventos in-app

En esta sección, puedes asignar tus eventos de AppsFlyer con tus partners a través de postbacks.

<Image align="center" alt="xsolla-af-login-3.jpg" src="https://files.readme.io/6b694389980e67023a506e0fc8c302f0512d12681e44d3d3a414c511d6dd83e4-26908967996177.jpg" />

1. Activa los **postbacks de eventos in-app**.
2. Haz clic en **Agregar evento** para agregar un evento de SDK o de servidor a servidor a la lista.
3. Completa los siguientes parámetros:

| Nombre de parámetro | Descripción |
| --- | --- |
| **Evento de AppsFlyer** | El nombre del evento, tal como lo recibió AppsFlyer, ya sea del SDK integrado en tu aplicación o de los eventos servidor a servidor.<br /><br />**Note:**<ul><li>Para Xsolla, asegúrate de agregar el evento `af_login` o cualquier otro evento que represente el inicio de sesión del usuario en la aplicación móvil, como se muestra en la captura de pantalla anterior.</li></ul> |
| **asignado al evento de partner** | Ingresa el nombre del evento correspondiente que deseas enviar a Xsolla. El nombre de Xsolla es flexible y se puede usar cualquier nombre en este campo. |
| **para usuarios de** | Selecciona **Todas las fuentes de medios, incluidas las orgánicas** para enviar postbacks de los eventos atribuidos a cualquier partner y los eventos orgánicos. |
| **Incluyendo** | <ul><li>**Sin valores y sin ingresos**: envía solo el evento en sí sin parámetros (valores o ingresos).</li><li>**Valores y sin ingresos**: envía todos los parámetros **excluyendo** el valor de los ingresos.</li><li>**Valores e ingresos**: envía todos los parámetros del evento, **incluido** el valor de ingresos (si existe en el evento).</li></ul>Nota: La integración de Xsolla con AppsFlyer no requiere el envío de valores ni ingresos. Por lo tanto, se aplica cualquier opción seleccionada. |

4. Haz clic en **Guardar integración**.

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Pestaña de enlaces de atribución">

Los enlaces de atribución no están disponibles para Xsolla.

</Accordion>

<div id="cost-tab" />

<Accordion title="Pestaña de costos">

Los datos de costos no se admiten en la integración con Xsolla.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Pestaña de Ingresos publicitarios">

Los datos de ingresos publicitarios no se admiten en la integración con Xsolla.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Pestaña de permisos">

Los permisos no están disponibles para Xsolla.

</Accordion>

<div id="setting-up-the-web-integration" />

## Configuración de la integración web

Esta integración mide las visitas y las compras en la tienda web, las atribuye a tus campañas web y las muestra en los reportes de Medición del performance web.

<div id="important-1" />

> 🚧 **Importante**
>
> La Atribución people-based (PBA) dejará de estar disponible el 30 de noviembre de 2026 y será sustituida por <Anchor target="_blank" href="/marketers/es/docs/web-performance-measurement-overview">Medición del performance web</Anchor>. Si ya usas la integración del SDK web de la PBA con Xsolla, sigue las instrucciones de [Migración de una integración de la PBA existente](#migración-de-una-integración-de-la-pba-existente) que encontrarás más abajo.

<div id="setting-up-the-web-sdk-integration" />

### Configuración de la integración del SDK web

**Para configurar la integración:**

1. **En AppsFlyer:** <Anchor target="_blank" href="/marketers/es/docs/adding-an-app-to-appsflyer#web">Añade una aplicación de sitio web</Anchor>.
   1. Usa el dominio de tu tienda web como URL del sitio web. Por ejemplo, si el dominio de tu tienda web es www.webshop.com, úsalo como URL del sitio web.
   2. Sigue todos los <Anchor target="_blank" href="/marketers/es/docs/onboard-web-performance-measurement">pasos del onboarding</Anchor>.
2. **En AppsFlyer:** Copia el <Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk#1-obtén-tus-claves">**ID del SDK web**</Anchor> de la página de configuración de la aplicación de sitio web.
3. **En Xsolla:** Conecta AppsFlyer con tu cuenta de publisher de Xsolla:
   1. Abre tu proyecto en tu <Anchor target="_blank" href="https://publisher.xsolla.com/">cuenta de publisher</Anchor>.
   2. Selecciona tu sitio y haz clic en **Configurar**.
   3. En la pestaña **Configuración del sitio**, ve a la sección **Aplicaciones**.
   4. En el bloque **AppsFlyer**, haz clic en **Conectar**.  
      <Image align="center" alt="xsolla-connect.jpg" src="https://files.readme.io/e29b2444769092cc6ea8e6b0fe0cf7753b65c6d5eef5770b920d5604f922d6c0-28569784464913.jpg" />
   5. En el campo **Clave de desarrollador de AppsFlyer**, pega el **ID del SDK web** que copiaste en el paso 2.
   6. Haz clic en **Conectar**.

<div id="migrating-an-existing-pba-integration" />

### Migración de una integración de la PBA existente

Si Xsolla ya está conectado a tu clave de desarrollador web de la PBA, mantendrás la misma clave de desarrollador y no tendrás que cambiar nada en Xsolla.

**En AppsFlyer:** Cuando <Anchor target="_blank" href="/marketers/es/docs/adding-an-app-to-appsflyer#web">añadas una aplicación de sitio web</Anchor>, selecciona en el campo **ID del SDK web** tu clave de desarrollador web existente (la que introdujiste en Xsolla).

<div id="identifying-xsollas-events-in-appsflyer" />

## Identificación de eventos de Xsolla en AppsFlyer

<div id="tech-partner-s2s-integration" />

### Integración de partners tecnológicos (S2S):

Xsolla envía a AppsFlyer 2 eventos in-app:

* **xsolla-billing-payment** - Artículo comprado
* **xsolla-billing-refund** - Reembolso de compra de artículos

Ambos eventos son parte de los eventos in-app de la aplicación móvil.

<div id="web-performance-measurement-integration" />

### Integración de medición del performance web:

Xsolla envía a AppsFlyer las visitas a AppsFlyer Web Shop y múltiples eventos web personalizados según la actividad específica del anunciante. El más importante se llama "COMPRA" y contiene ingresos.

Las visitas y los eventos de Xsolla aparecen en el dashboard de medición del performance web de la aplicación de tu sitio web y en el <Anchor target="_blank" href="/marketers/es/docs/export-web-performance-measurement-report-data-from-data-locker">reporte de eventos de usuarios finales en Data Locker</Anchor>.

<div id="traits-and-limitations" />

<Accordion title="Rasgos y limitaciones">

Compatibilidad con PC/consolas: la integración de AppsFlyer con Xsolla no es compatible con aplicaciones de PC/consolas en esta fase.

</Accordion>

<div id="see-also" />

> 📄 **Ver también**
>
> * <Anchor target="_blank" href="https://developers.xsolla.com/solutions/web-shop/analytics/appsflyer/">Documentación de Xsolla</Anchor>

<div data-zendesk-anchors="h_01HST42K52VQDWCWGP7TQVFB2X=importante integration-types=tipos-de-integraci%C3%B3n h_01J3DB8MCNQKKKCV1M39KN7Q0H=tipos-de-integraci%C3%B3n setting-up-xsolla=configuraci%C3%B3n-de-la-integraci%C3%B3n-de-partners-tecnol%C3%B3gicos h_01HST42K52JKQ70F7Y5PHDZAZ5=configuraci%C3%B3n-de-la-integraci%C3%B3n-de-partners-tecnol%C3%B3gicos h_01HST42K52YZMTE3C2TBTK865M=integration-tab activate-partner=activar-socio h_01HST42K52RCTSGRNRCJ1C70NP=activar-socio advanced-privacy=privacidad-avanzada h_01HST42K52BBJ6JS5KM0WCN6CF=privacidad-avanzada default-postbacks=postbacks-predeterminados h_01HST47F5BXWV5W8BNHS9M2MTN=postbacks-predeterminados inapp-event-postbacks=postbacks-de-eventos-in-app h_01H9FKEAV3GG6X17X3NCCSWJAS=postbacks-de-eventos-in-app h_01HST42K53GSMD91ACXY9DMP7S=attribution-link-tab h_01HST42K53D0PPXTM7MHBQ8P04=cost-tab h_01HST42K53YS8N6G2V0279F5GA=ad-revenue-tab h_01H9FKEAV3ZNKMZSG76B61H2AS=permissions-tab setting-up-the-web-integration=configuraci%C3%B3n-de-la-integraci%C3%B3n-web h_01M81DA102THXHZJ433JDP1WED=configuraci%C3%B3n-de-la-integraci%C3%B3n-web h_01M81DA102CT8PD9SWWB3NXBGF=importante-1 setting-up-the-web-sdk-integration=configuraci%C3%B3n-de-la-integraci%C3%B3n-del-sdk-web h_01M81DA1021HGD15W36C38G18R=configuraci%C3%B3n-de-la-integraci%C3%B3n-del-sdk-web migrating-an-existing-pba-integration=migraci%C3%B3n-de-una-integraci%C3%B3n-de-la-pba-existente h_01M81DA102SKWV7NNDR3FH38VN=migraci%C3%B3n-de-una-integraci%C3%B3n-de-la-pba-existente identifying-xsollas-events-in-appsflyer=identificaci%C3%B3n-de-eventos-de-xsolla-en-appsflyer h_01JMHXRGB60RVZ399FNHS18ZHZ=identificaci%C3%B3n-de-eventos-de-xsolla-en-appsflyer tech-partner-s2s-integration=integraci%C3%B3n-de-partners-tecnol%C3%B3gicos-s2s h_01JMHXS5MZ7B781WNNVYMDGGFY=integraci%C3%B3n-de-partners-tecnol%C3%B3gicos-s2s web-performance-measurement-integration=integraci%C3%B3n-de-medici%C3%B3n-del-performance-web h_01M81DA102SJ4P6F9P3Q9HMGQA=integraci%C3%B3n-de-medici%C3%B3n-del-performance-web h_01JN0HXSEJV9JPAXGSBM7B3X7X=traits-and-limitations h_01J1C78W0MP8KXFB4251FKWJBX=ver-tambi%C3%A9n" />
