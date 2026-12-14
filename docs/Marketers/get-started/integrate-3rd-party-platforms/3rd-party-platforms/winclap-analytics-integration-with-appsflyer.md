---
title: Integración de Winclap Analytics con AppsFlyer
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
  created_at: '2019-09-04T11:07:12Z'
  edited_at: '2026-12-10T14:04:32Z'
  id: 360002403537
  locale: es
  section: 3rd-party platforms
  section_id: 6551199962257
  url: https://support.appsflyer.com/hc/es/articles/360002403537
---
> **De un vistazo:** Winclap Analytics, partner integrado de AppsFlyer, utiliza los datos de atribución de AppsFlyer para BI y análisis posteriores a la atribución.

<div id="important" />

> 🚧 **Importante:**
>
> <Anchor target="_blank" href="/marketers/es/docs/about-raw-data-identifier-restrictions#restricciones-de-fuente-de-medios">Algunas fuentes de medios</Anchor> restringen el intercambio de datos con terceros. Por lo tanto, los postbacks para eventos restringidos no se enviarán a este partner, independientemente de la selección configurada para enviar postbacks.

<div id="setting-up-winclap" />

## Configuración de Winclap

La configuración se realiza desde la página **Integraciones activas**, pero para encontrar al partner primero debes ir al <Anchor target="_blank" href="/marketers/es/docs/partner-integrations">Marketplace</Anchor>.

<div id="note" />

> 📘 **Nota:**
>
> **Requisito previo:** Antes de configurar la integración, asegúrate de <Anchor target="_blank" href="/marketers/es/docs/partner-integrations#contact-details">contactar al partner</Anchor> y abrir una cuenta con él. Antes de configurar una integración, asegúrate de <Anchor target="_blank" href="/marketers/es/docs/partner-integrations#contact-details">contactar al partner</Anchor> y abrir una cuenta con este.
>
> **Para activar o editar la integración:**
>
> 1. **Para activarla:** en AppsFlyer, en el menú lateral, selecciona **Colaborar** > **Partner Marketplace**.
>    **Para editarla:** en AppsFlyer, en el menú lateral, selecciona **Colaborar**> **Integraciones activas**.
> 2. Selecciona la aplicación correspondiente.
> 3. Haz clic en **Configurar integración**.
> 4. En la **primera visita** aquí, deberás activar **Activar partner** para habilitar la configuración de los parámetros de integración. El selector debe estar activado mientras trabajes con el partner.
>     Para obtener más detalles sobre la activación de partners, haz clic <Anchor target="_blank" href="/marketers/es/docs/partner-activation-deactivation">aquí</Anchor>.
> 5. Completa la configuración utilizando las pestañas correspondientes, como se describe a continuación. Para ver una descripción detallada del Encabezado de la ventana de configuración de partner, haz clic <Anchor target="_blank" href="/marketers/es/docs/set-up-an-integrated-partner#about-the-integrated-partner-page">aquí</Anchor>.

La configuración de Winclap Analytics utiliza solo la pestaña ***Integración***.

<div id="integration-tab" />

<Accordion title="Pestaña de Integración">

La pestaña Integración está dividida en distintas secciones, tal como se describe a continuación.

<div id="activate-partner" />

### Activar socio

En la **primera visita** aquí, debes activar el selector ***Activar partner*** para habilitar la configuración de los parámetros de la pestaña de integración. El selector debe estar activado mientras trabajes con el partner.  
Para obtener más detalles sobre la activación de partners, haz clic <Anchor target="_blank" href="/marketers/es/docs/user-level-data-retention">aquí</Anchor>.

<div id="default-postbacks" />

### Postbacks predeterminados

AppsFlyer puede enviar postbacks automáticos a Winclap Analytics tras las instalaciones de usuarios y los re-engagements. Utiliza esta sección para definir la **fuente de los usuarios** que permite enviar estos postbacks.

<Image align="center" alt="integración de Winclap Analytics: postbacks predeterminados" src="https://files.readme.io/a45d8d7ab4687876d8dea4b026580d80f4b34c151b00c3c47a701771d16582aa-50896714399761.png" />

Para las **instalaciones**, selecciona:

* (Predeterminado) ***Solo este partner*** para eventos que provienen únicamente de usuarios atribuidos a Winclap.
* ***Todas las fuentes de medios, incluidas las orgánicas*** para enviar postbacks de cualquier Usuario que descargue la Aplicación a Winclap.

Para los **re-engagements**, los postbacks se pueden enviar para ***Solo este partner***.

Una vez guardada esta configuración, AppsFlyer envía los siguientes datos a Winclap Analytics para cada instalación, tanto orgánica como no orgánica:

* ID de clic
* Nombre de la campaña
* Agente de usuario
* Horario del clic
* IP
* País
* Ciudad
* Subanunciante
* ID de dispositivo para Android & iOS
* Operador
* Idioma
* Entero
* Versión de la aplicación
* Nombre de la aplicación
* Horario de instalación

<div id="in-app-events-settings" />

### Configuración de eventos in-app

En esta sección, puedes asignar qué eventos in-app enviar a Winclap Analytics mediante postbacks:

<Image align="center" alt="winclap analytics - configuración del postback de eventos in-app" src="https://files.readme.io/f14f801a50b3c699f71141a387a9d75586bae7b91aad88f29f97778408ee12fb-50896714404369.png" />

1. Cambia el interruptor ***Postbacks de eventos in-app*** a ON.
2. Establece la ***ventana de postback de eventos in-app***, si es necesario (Leer más sobre <Anchor target="_blank" href="/marketers/es/docs/in-app-event-postback-configuration#ventana-de-postback-de-eventos-in-app">la configuración de la ventana de postback de eventos in-app</Anchor>).
3. Haz clic en ***Agregar evento*** para añadir un evento del SDK a la lista.
4. Completa los siguientes parámetros:

| Nombre de parámetro | Descripción |
| --- | --- |
| **Nombre de evento SDK** | El nombre del evento tal como lo recibe AppsFlyer, ya sea del SDK integrado en tu aplicación o de eventos de servidor a servidor.  <br />**Consejo**: ¿No encuentras el evento que buscas? Escribe su nombre de evento del SDK, haz clic en **Crear personalizado** y asigna normalmente. Obtén más información sobre la <Anchor target="_blank" href="/marketers/es/docs/in-app-event-postback-configuration#eventos-personalizados">asignación de eventos personalizados</Anchor>. |
| **Identificador de evento de partner** | El nombre o ID único de cada evento, tal como lo define Winclap.  <br />Obtén de Winclap el ID correspondiente de cada uno de los eventos que quieras reportarles e introdúcelo en este campo. |
| **Opción de envío** | Selecciona la opción de envío para el evento:  <br />**Solo este partner** para eventos que provienen **solo** de usuarios atribuidos a este partner  <br />**Todas las fuentes de medios, incluidas las orgánicas** para que toda tu base de usuarios esté disponible para reportarla al partner |
| **Enviar datos de eventos** | <ul><li>**Sin valores ni ingresos:** envía solo el evento en sí sin el valor del evento.</li><li>**Con valores y sin ingresos:** envía todos los parámetros, excepto el valor de ingresos.</li><li>**Con valores e ingresos**: envía todos los parámetros del evento, incluido el valor de ingresos (si existe en el evento).</li></ul> |

5. Haz clic en ***Guardar***.

Una vez guardada esta configuración, AppsFlyer envía los siguientes datos a Winclap Analytics para cada evento no orgánico:

* ID de clic
* Nombre del evento
* Google Play Store
* Ingresos del evento
* Evento in-app
* Ingresos del evento en USD
* Nombre de la campaña
* Agente de usuario
* Horario del clic
* IP
* País
* Ciudad
* Subanunciante
* ID de dispositivo para Android & iOS
* Operador
* Idioma
* Entero
* Versión de la aplicación
* Nombre de la aplicación
* Horario de instalación

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Pestaña de enlaces de atribución">

Los enlaces de atribución no están disponibles para Winclap Analytics.

</Accordion>

<div id="cost-tab" />

<Accordion title="Pestaña de costos">

Los datos de costos no son compatibles con la integración con este partner.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Pestaña de Ingresos publicitarios">

Los ingresos por publicidad no se admiten en la integración con este partner.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Pestaña de permisos">

Los permisos no están disponibles para Winclap Analytics.

</Accordion>

<div data-zendesk-anchors="h_01H9HWQK6JA2194MPE8PVQJ346=importante setting-up-winclap=configuraci%C3%B3n-de-winclap h_01H9HWQK6JAQ2GCHHGQ57PJ570=configuraci%C3%B3n-de-winclap h_01H9HWQK6JRZ1KVDJK00PZR7T9=nota h_01H9HWQK6JX9MAD64MQ1HPK4T0=integration-tab activate-partner=activar-socio h_01H9HWQK6JKRB5MDE43RKV3SEH=activar-socio default-postbacks=postbacks-predeterminados h_01H9HWQK6JP4HQHRFC011KW6XQ=postbacks-predeterminados inapp-events-settings=configuraci%C3%B3n-de-eventos-in-app h_01H9HWQK6J1MEK67XDMAMKAQKW=configuraci%C3%B3n-de-eventos-in-app h_01H9HWQK6JBH1M2MZQM12R0SAR=attribution-link-tab h_01H9HWQK6JG46BGNRMR8ZM9W2J=cost-tab h_01H9HWQK6J7HHJWKVB55WE1VW9=ad-revenue-tab h_01H9HWQK6J6BD0ER2M9Z7GYGSM=permissions-tab" />
