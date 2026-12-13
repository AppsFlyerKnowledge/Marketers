---
title: Configurar la API de costos de ROI360 para medir los datos de costos
metadata:
  keywords:
    - ROI
    - cost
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
  created_at: '2020-05-19T12:50:13Z'
  edited_at: '2026-11-18T13:31:07Z'
  id: 360008850257
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/360008850257
---
> **At a glance:** Obtén datos agregados de costos de marketing, incluidas métricas de performance de LTV (Lifetime Value) relacionadas con los costos, con la API de costos a nivel de cuenta de la fuente de medios.

<div id="overview" />

## General

ROI360 proporciona datos agregados de costos de marketing, incluidas métricas de performance de LTV relacionadas con los costos, a nivel de cuenta publicitaria.

Las integraciones de costos se configuran en **Configuración de costos**. Cada integración se conecta a una cuenta de una fuente de medios y mide el costo de todas las apps que selecciones. Según la ad network, puede incluir apps móviles, de CTV, PC y consola, y web. Conecta cada cuenta de fuente de medios una sola vez para activar el costo en varias apps.

También puedes crear y editar integraciones de costos desde la pestaña **Costo** de Partner Marketplace. Las dos opciones crean la misma integración a nivel de cuenta.

<div id="note" />

> 📘 **Nota**
>
> El acceso a **Configuración de costos** depende de los permisos del rol. Si no puedes abrir la **Configuración de costos**, pide a tu administrador que actualice los permisos de tu rol en la página **Gestión de usuarios**. La función correspondiente es **Conexiones de costos**.

<div id="create-a-new-api-cost-integration" />

## Crear una nueva integración de costos por API

Todas las integraciones de costos siguen los mismos dos pasos: autenticarte con la fuente de medios y, después, poner nombre a la integración y seleccionar las apps que abarca. Algunas fuentes de medios requieren un paso adicional para que AppsFlyer pueda asociar tus apps con los identificadores que se usan en su sistema.

Tras la configuración inicial, los datos de costo aparecen en el dashboard con la siguiente extracción de datos, programada cada cuatro horas, seis veces al día.

<div id="h_01M43Y9WQ8WCXWQ0S9ZAT59CWW" />

<Accordion title="Paso 1: proporcionar las credenciales">

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en **+ Nueva integración**, selecciona la fuente de medios y, después, haz clic en **Siguiente**.
3. Según la fuente de medios, verás una de las siguientes opciones:
   * **Inicio de sesión:** inicia sesión con tu cuenta de la ad network y completa el flujo de autenticación. AppsFlyer valida la conexión y le pone a la integración el nombre de la cuenta que has conectado.
   * **Credenciales:** proporciona credenciales estáticas rellenando los campos que se muestran para esa fuente de medios, por ejemplo, un nombre de usuario y una contraseña, o una clave de API. Los nombres de los campos varían según la fuente de medios. Las credenciales estáticas no se validan durante la configuración.
4. Cambia el nombre de la integración si quieres otro o mantén el nombre predeterminado. El nombre puede tener un máximo de 50 caracteres. Es una etiqueta que te ayuda a identificar la integración más adelante, algo importante si creas más de una para la misma fuente de medios.

</Accordion>

<div id="h_01M43Y9WQ8HK1N0GJNW5BH4MPZ" />

<Accordion title="Paso 2: seleccionar las apps">

Haz clic en **Seleccionar apps** y elige las apps que abarca esta integración. Puedes seleccionar cualquier app a la que tengas permiso de acceso: móvil, web, CTV o cualquier otra plataforma que uses para tus campañas. Haz clic en **Aplicar** y, después, en **Siguiente**.

Si la fuente de medios requiere un paso adicional, continúa con el [Paso 3](#additional-steps-specific-media-sources-only) que aparece a continuación. De lo contrario, haz clic en **Guardar integración**.

</Accordion>

<div id="additional-steps-specific-media-sources-only" />

<Accordion title="Paso 3: pasos adicionales (solo en algunas fuentes de medios)">

Algunas fuentes de medios requieren un paso adicional después de seleccionar las apps. Añade el mapeo a los package names y bundle IDs, o a los site IDs.

<div id="map-apps-to-package-names-or-bundle-ids" />

#### Mapear las apps a package names o bundle IDs

Algunas fuentes de medios, como AppLovin, identifican las apps por su package name de Android o su bundle ID de iOS.

Como parte de la configuración de costos, después de seleccionar tus apps, introduce el package name o el bundle ID exacto de cada app, tal como aparece en el sistema de la fuente de medios. Todas las apps necesitan un valor de mapeo. Haz clic en **Guardar integración**.

<div id="map-apps-to-site-ids" />

#### Mapear las apps a site IDs

Para las fuentes de medios que identifican las apps por site ID, como Liftoff.

Después de seleccionar tus apps, elige un parámetro de site ID predeterminado. Se aplica a todas las apps de la integración. Patrones disponibles:

* `${APP_ID}`
* `${APP_NAME}`
* `${APP_ID}_${APP_NAME}`
* `${APP_NAME}_${APP_ID}`

Para sustituir el valor predeterminado en una app concreta, selecciona otro parámetro en el desplegable **Site ID** de esa app. Usa esta opción cuando el site ID de una app tenga otro formato en el sistema de la fuente de medios. Haz clic en **Guardar integración**.

<div id="note-1" />

> 📘 **Nota**
>
> El mapeo de site IDs garantiza que las macros de site ID del enlace de atribución de AppsFlyer coincidan con el valor que espera la fuente de medios. Si tu enlace de atribución usa macros distintas del mapeo que selecciones, los datos de site ID no se rellenarán correctamente.

<div id="select-which-ad-account-to-pull-cost-from" />

#### Seleccionar la cuenta publicitaria de la que extraer el costo

En algunas fuentes de medios, como TikTok, un mismo inicio de sesión puede dar acceso a varias cuentas publicitarias. Después de iniciar sesión en la fuente de medios, tienes que seleccionar tú mismo la cuenta publicitaria concreta.

</Accordion>

<div id="edit-and-delete-an-integration" />

## Editar y eliminar una integración

Funciona igual en todas las integraciones, independientemente de dónde la hayas creado: en **Configuración de costos** o en la pestaña **Costo**.

<div id="h_01M43Y9WQ804YMN8TZ7HGYSQH7" />

<Accordion title="Editar una integración de costos">

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en la fuente de medios que quieres editar.
3. En la página de la fuente de medios, haz clic en la cuenta concreta que quieres editar.
4. En la pestaña **Apps**, haz clic en **Editar** para añadir o quitar apps y, después, guarda los cambios.

Si añades apps a una integración que tiene un paso adicional, tienes que mapearlas antes de poder guardar los cambios. La pestaña **Detalles de la integración** muestra la configuración de la conexión.

</Accordion>

<div id="h_01M43Y9WQ89XKB2CN2EY4TG2AD" />

<Accordion title="Eliminar una integración de costos">

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en la fuente de medios de la que quieres eliminar la integración.
3. En la página de la fuente de medios, en la columna **Acción**, haz clic en el icono de eliminar de la cuenta concreta que quieres quitar.
4. En el cuadro de diálogo de confirmación, haz clic en **Sí, eliminar**.

La recopilación de datos de costo se detiene de inmediato. Los datos históricos de costo no se ven afectados.

</Accordion>

<div id="h_01M43Y9WQ8ANZY2KNHKMV67YNY" />

<Accordion title="Transferir una app a otra cuenta">

Las integraciones de costos se desconectan automáticamente cuando una app se transfiere a otra cuenta.

</Accordion>

<div id="view-cost-api-status" />

## Ver el estado de la API de costos

El estado de las integraciones de costos se reporta en dos niveles.

* **Nivel de app:** cada app incluida en una integración tiene su propio estado. Aquí es donde se reporta el estado real de la recopilación de datos.
* **Nivel de conexión:** cada integración muestra un único estado, que se obtiene a partir de los estados de sus apps. Cuando todas las apps tienen el mismo estado, la conexión muestra ese estado. Cuando las apps tienen estados distintos, la conexión muestra **Mixto**. Mixto no indica un problema en la propia conexión, sino que las apps no tienen todas el mismo estado. Abre la integración para ver qué apps están afectadas.

Puedes consultar el estado en los siguientes lugares:

| Dónde | Nivel mostrado |
| --- | --- |
| Configuración de costos | Nivel de conexión y nivel de app |
| Dashboard de estado de las integraciones de costos (e ingresos publicitarios) | Nivel de app, en todas las fuentes de medios con la integración de costos activada en tu cuenta y en la cuenta de la agencia con la que trabajas. No se muestra el estado Mixto. |
| Pestaña Costo | Nivel de app, para una app y una fuente de medios a la vez |

<div id="view-status-in-cost-settings" />

<Accordion title="Ver el estado en Configuración de costos">

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Selecciona la fuente de medios correspondiente. La columna **Estado** muestra el estado a nivel de conexión de cada integración.
3. Para ver el estado a nivel de app, haz clic en la fila de la integración para abrir la página **Integración de costos** y consulta el estado de cada app de la lista.

</Accordion>

<div id="view-status-in-cost-tab" />

<Accordion title="Ver el estado en la pestaña Costo">

Se aplica a las fuentes de medios que permiten obtener datos de costo mediante API. Esta vista muestra el estado de la app seleccionada y la última vez que AppsFlyer extrajo correctamente sus datos de costo correspondientes.

1. En AppsFlyer, en el menú lateral, ve a **Colaborar** > **Integraciones activas**.
2. Selecciona la fuente de medios.
3. En la lista de apps que hay encima de la barra de pestañas, selecciona la app cuyo estado de costos quieres ver.
4. Haz clic en la pestaña **Costo** para ver el estado y la hora de la última sincronización.

</Accordion>

<div id="h_01M43Y9WQ8H8ANPDEGYCH0T0MF" />

<Accordion title="Tabla de estados">

En la siguiente tabla se indican todos los estados de las integraciones de costos y lo que significa cada uno.

| Estado | Observaciones/acción necesaria |
| --- | --- |
| Activo | La integración está activada y conectada correctamente a la fuente de medios. AppsFlyer está extrayendo datos de costo. |
| Cuenta del anunciante no activada | La cuenta publicitaria conectada no tiene activada la recopilación de datos de costo en la fuente de medios. Ponte en contacto con la fuente de medios para que active el acceso a la API de la cuenta y, después, vuelve a conectar la integración. |
| Error general | Se ha producido un error inesperado durante la extracción. AppsFlyer lo vuelve a intentar en la siguiente extracción programada. Si el estado persiste, ponte en contacto con el soporte de AppsFlyer. |
| Credenciales no válidas | AppsFlyer no puede obtener datos mediante la API porque las credenciales no son válidas. Vuelve a conectarte con las credenciales correctas. |
| Faltan credenciales | No has configurado las credenciales de esta integración. Añade las credenciales necesarias en Configuración de costos o en la pestaña Costo del partner. |
| No hay campañas activas | Normalmente, la integración solo extrae el costo de las campañas que tienen conversiones en AppsFlyer. En esta extracción, no se encontró ninguna campaña de este tipo durante el periodo seleccionado. No tienes que hacer nada. AppsFlyer lo reporta como una extracción correcta. |
| Sin datos | La API del partner ha respondido, pero no ha devuelto datos. Suele ocurrir porque tus campañas están en pausa y no hay datos que extraer. No tienes que hacer nada, salvo que tus campañas deban estar activas. Si es así, revisa la integración. |
| La API del partner no responde | El servidor del partner integrado no responde a AppsFlyer o la API del partner ha limitado la frecuencia de la solicitud. AppsFlyer lo vuelve a intentar en la siguiente extracción programada. Espera seis horas. Si el estado persiste, ponte en contacto con el soporte de AppsFlyer. |
| La API del partner no devuelve datos para la información proporcionada. Revisa la configuración | La fuente de medios no ha devuelto datos aunque hay campañas activas (campañas con conversiones en AppsFlyer), lo que indica un error de configuración en la fuente de medios. Vuelve a conectar la cuenta mediante OAuth y comprueba que se ha seleccionado la cuenta publicitaria correcta. |
| Esperando la sincronización | La cuenta o la app aún se está sincronizando con la ad network. Espera a que termine la sincronización. |
| Mixto | Solo se muestra en Configuración de costos > página de la fuente de medios, cuando las apps de una integración tienen estados distintos. Abre la página de la integración para ver el estado de cada app. No se muestra en el dashboard de estado. |

</Accordion>

<div id="cost-integration-and-agencies" />

## Integración de costos y agencias

Si un anunciante trabaja con una agencia para gestionar sus campañas, te recomendamos que sea la agencia, y no el anunciante, quien se integre con los partners correspondientes. De lo contrario, los datos de costo se duplican si tanto el anunciante como la agencia se integran con una fuente de medios con las mismas credenciales para la misma app.

Si un anunciante deja de trabajar con una agencia, los datos de costo se siguen extrayendo mientras la agencia mantenga el costo configurado para la app. Para que estos datos dejen de extraerse, el anunciante tiene que pedir a la agencia que elimine su integración de costos.

<div id="traits-and-limitations" />

## Características y limitaciones

| Característica | Comentarios |
| --- | --- |
| Agencias | Las agencias no pueden usar Configuración de costos para hacer integraciones de costos en varias apps a la vez, pero sí pueden hacerlo desde la pestaña Costo de Partner Marketplace. |
| Herencia automática de la configuración de costos a nivel de cuenta en las apps futuras | Actualmente no es compatible. |
| Comportamiento de los datos de costo cuando el anunciante y la agencia se conectan a la misma ad network | Si tanto un anunciante como una agencia se conectan a la integración de costos de la misma cuenta de ad network (por ejemplo, Google Ads), los datos de costo se extraen de la cuenta que recibe la atribución. Ejemplo: el anunciante se conecta con sus credenciales de anunciante, la agencia se conecta con sus credenciales de agencia y la atribución se asigna a la cuenta de la agencia. Resultado: ROI360 extrae los datos de costo de la conexión de la agencia y la conexión del anunciante aparece como Sin datos. |
| Desconexión automática de las integraciones de costos de Google | Las integraciones de costos que muestran el estado Sin datos o Credenciales no válidas durante más de 365 días seguidos se desconectan automáticamente. Por ahora, esto solo se aplica a las integraciones de costos de Google. |
| Configuración de la lista de advertiser IDs de TikTok | Configura la lista de advertiser IDs a nivel de cuenta usando solo los advertiser IDs vinculados al usuario de TikTok en la ad network. Los advertiser IDs de la lista que no están asociados al usuario en la ad network no devuelven datos de costo. |

<div data-zendesk-anchors="overview=general h_01K9S0A1PRMX3VBGHTNQ8C5FJW=general h_01M43Y9WQ83AK0KTKB9XM8FGM6=nota create-a-new-api-cost-integration=crear-una-nueva-integraci%C3%B3n-de-costos-por-api h_01K9S0A1PTQW9YJM3C4LKZRHFB=crear-una-nueva-integraci%C3%B3n-de-costos-por-api h_01K9S0A1PVCXZ3NQ7MWFKTJRH8=additional-steps-specific-media-sources-only h_01M43Y9WQ8HNRN4ZKWRBT9QY9G=mapear-las-apps-a-package-names-o-bundle-ids site-id-mapping=mapear-las-apps-a-site-ids h_01K3DGA6SKDTTPY8Q1JBTCTY7H=mapear-las-apps-a-site-ids h_01M43Y9WQ8V94HB74M6CAKC9PB=nota-1 h_01M43Y9WQ8P3XATJS0TBB27ZPQ=seleccionar-la-cuenta-publicitaria-de-la-que-extraer-el-costo deleting-cost-integrations=editar-y-eliminar-una-integraci%C3%B3n h_01K3DGA6SKF8ZA5M9AW6DA0V3J=editar-y-eliminar-una-integraci%C3%B3n view-cost-api-status=ver-el-estado-de-la-api-de-costos h_01K9S0A1PWRNK08ZQXCF5V3YTM=ver-el-estado-de-la-api-de-costos h_01K9S0A1PXJQF2NVC9ZRMLK6HT=view-status-in-cost-settings h_01K9S0A1PYMBX4RQJZC8TNVK3F=view-status-in-cost-tab cost-integration-and-agencies=integraci%C3%B3n-de-costos-y-agencias h_01K9S0A1PZQXN4RTC7VWBLKM9H=integraci%C3%B3n-de-costos-y-agencias specification-and-limitation=caracter%C3%ADsticas-y-limitaciones h_01K3DGA6SKVZ347ZDY599S0Y7Y=caracter%C3%ADsticas-y-limitaciones" />
