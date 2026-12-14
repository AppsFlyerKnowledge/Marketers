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
  edited_at: '2026-12-10T13:53:48Z'
  id: 360008850257
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/360008850257
---
> **At a glance:** Obtén datos agregados de costos de marketing, incluidas métricas de performance de LTV (lifetime value) relacionadas con los costos, con la API de costo a nivel de cuenta de la fuente de medios.

<div id="overview" />

## Visión general

ROI360 proporciona datos agregados de costo de marketing, incluidas métricas de performance de LTV relacionadas con el costo, a nivel de cuenta publicitaria.

Las integraciones de costos se configuran en **Configuración de costos**, donde cada integración se conecta a una cuenta de fuente de medios y mide el costo de todas las aplicaciones que selecciones. Según la ad network, esto puede incluir aplicaciones móviles, de CTV, de PC y consola, y web. Conecta cada cuenta de fuente de medios una vez para habilitar el costo para varias aplicaciones.

Las integraciones de costos también se pueden crear y editar desde la pestaña **Costo** en el Partner Marketplace. Ambos puntos de entrada crean la misma integración a nivel de cuenta.

<div id="note" />

> 📘 **Advertencia**
>
> El acceso a **Configuración de costos** está controlado por los permisos de rol. Si no puedes abrir la **Configuración de costos**, pide a tu administrador que actualice los permisos de tu rol en la página **Gestión de usuarios**. La función correspondiente es **Conexiones de costos**.

<div id="create-a-new-api-cost-integration" />

## Crear una nueva integración de costos de API

Todas las integraciones de costos siguen los mismos pasos: autenticarte con la fuente de medios, seleccionar las cuentas publicitarias de las que se obtendrán los costos (solo en Google Ads, Meta y TikTok), poner nombre a la integración y seleccionar las apps que abarca. Algunas fuentes de medios requieren un paso adicional para que AppsFlyer pueda asociar tus aplicaciones con los identificadores utilizados en su sistema.

Tras la configuración inicial, los datos de costo aparecen en el dashboard en la siguiente extracción de datos, programada cada cuatro horas, seis veces al día.

<div id="h_01M43Y9WQ8WCXWQ0S9ZAT59CWW" />

<Accordion title="Paso 1: Proporciona credenciales">

1. En AppsFlyer, desde el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en **+ Nueva integración**, selecciona la fuente de medios y luego haz clic en **Siguiente**.
3. Según la fuente de medios, verás una de las siguientes opciones:
   * **Login:** inicia sesión con tu cuenta de ad network y completa el flujo de autenticación. AppsFlyer valida la conexión y asigna a la integración el nombre de la cuenta que has conectado.
   * **Credenciales:** proporciona credenciales estáticas y completa los campos que se muestran para esa fuente de medios, por ejemplo, un nombre de usuario y una contraseña, o una clave de la API. Los nombres de los campos varían según la fuente de medios. Las credenciales estáticas no se validan durante la configuración.
4. Cambia el nombre de la integración si quieres usar otro o conserva el nombre predeterminado. El nombre tiene un máximo de 50 caracteres y es una etiqueta que te ayuda a identificar la integración más adelante, lo que resulta importante si creas más de una para la misma fuente de medios.

</Accordion>

<div id="h_01M43Y9WQ8HK1N0GJNW5BH4MPZ" />

<Accordion title="Paso 2: Selecciona apps">

Haz clic en **Seleccionar aplicaciones** y elige las aplicaciones que cubre esta integración. Puedes seleccionar cualquier aplicación a la que tengas acceso: móvil, web, CTV o cualquier otra plataforma que uses para ejecutar tus campañas. Haz clic en **Aplicar** y luego en **Siguiente**.

Si la fuente de medios requiere un paso adicional, continúa con el [Paso 3](#additional-steps-specific-media-sources-only) a continuación. Si no, haz clic en **Guardar integración**.

</Accordion>

<div id="additional-steps-specific-media-sources-only" />

<Accordion title="Paso 3: Pasos adicionales (solo para fuentes de medios específicas)">

Algunas fuentes de medios requieren un paso adicional después de seleccionar las aplicaciones. Añade una asignación a los nombres de paquete y los IDs de bundle, o a los IDs de sitio.

<div id="map-apps-to-package-names-or-bundle-ids" />

#### Asignar aplicaciones a nombres de paquete o IDs de bundle

Hay fuentes de medios que identifican las aplicaciones por el nombre del paquete de Android o el ID de bundle de iOS, por ejemplo, AppLovin.

Como parte de la configuración de costos, después de seleccionar tus aplicaciones, introduce el nombre exacto del paquete o el ID de bundle de cada aplicación, tal como aparece en el sistema de la fuente de medios. Cada aplicación requiere un valor de asignación. Haz clic en **Guardar integración**.

<div id="map-apps-to-site-ids" />

#### Asignar aplicaciones a IDs de sitio

Para las fuentes de medios que identifican aplicaciones por ID de sitio; por ejemplo, Liftoff.

Después de seleccionar tus aplicaciones, elige un parámetro de ID de sitio predeterminado. Se aplica a todas las aplicaciones de la integración. Patrones disponibles:

* `${APP_ID}`
* `${APP_NAME}`
* `${APP_ID}_${APP_NAME}`
* `${APP_NAME}_${APP_ID}`

Para anular el valor predeterminado de una aplicación concreta, selecciona un parámetro distinto en el menú desplegable **ID del sitio** de esa aplicación. Utiliza esta opción cuando el ID de sitio de una aplicación tenga un formato diferente en el sistema de la fuente de medios. Haz clic en **Guardar integración**.

<div id="note-1" />

> 📘 **Advertencia**
>
> La asignación del ID del sitio garantiza que las macros de ID del sitio del enlace de atribución de AppsFlyer coincidan con el valor que espera la fuente de medios. Si tu enlace de atribución usa macros diferentes del mapeo que seleccionas, los datos del ID de sitio no se rellenarán correctamente.

<div id="select-ad-accounts-for-google-meta-and-tiktok---beta-phase" />

### Seleccionar cuentas publicitarias de Google, Meta y TikTok: fase beta

En Google Ads, Meta y TikTok, cada integración de costos tiene acceso a varias cuentas publicitarias según el usuario con el que se haya iniciado sesión. Después de iniciar sesión en la fuente de medios, selecciona las cuentas publicitarias de las que AppsFlyer obtendrá los costos para esta integración. AppsFlyer solo recopila y reporta los costos de las cuentas publicitarias seleccionadas. Estos costos se contabilizan en el consumo de tu paquete ROI360.

1. En el paso de la lista de cuentas publicitarias, selecciona las cuentas publicitarias que quieres incluir en el reporte de costos.
2. La lista incluye todas las cuentas publicitarias conectadas al usuario de la ad network que ha iniciado sesión. Todas las cuentas publicitarias están seleccionadas de forma predeterminada.
3. La lista muestra las primeras 100 cuentas publicitarias, ordenadas de la A a la Z (por nombre de la cuenta publicitaria). Si la cuenta publicitaria que buscas no aparece entre las primeras 100, utiliza la búsqueda.
4. Para excluir determinadas cuentas, elige **Seleccionar todo** y, después, desmarca solo las que quieras excluir. Para incluir todas las cuentas, elige **Seleccionar todo**.
5. Haz clic en **Aplicar** y, después, en **Siguiente**.

<div id="note-2" />

> 📘 **Advertencia**
>
> Debes seleccionar al menos una cuenta publicitaria para guardar la integración de costos. Si la red devuelve 0 cuentas, no se puede guardar la integración de costos.

</Accordion>

<div id="edit-and-delete-an-integration" />

## Editar y eliminar una integración

Esto funciona igual para todas las integraciones, independientemente de si la creaste desde **Configuración de costos** o desde la pestaña **Costo**.

<div id="h_01M43Y9WQ804YMN8TZ7HGYSQH7" />

<Accordion title="Editar una integración de costos">

1. En AppsFlyer, desde el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en la fuente de medios que quieres editar.
3. En la página de la fuente de medios, haz clic en la cuenta concreta que quieres editar.
4. En la pestaña **Aplicaciones**, haz clic en **Editar** para añadir o quitar aplicaciones y, después, guarda los cambios.

Las aplicaciones añadidas a una integración que usa un paso adicional deben asignarse antes de que puedas guardar los cambios. La pestaña **Detalles de la integración** muestra la configuración de la conexión.

<div id="edit-ad-accounts-list-relevant-only-for-google-ads-meta-and-tiktok" />

#### Editar la lista de cuentas publicitarias (solo para Google Ads, Meta y TikTok):

Para actualizar la lista de cuentas publicitarias, abre la integración y, en el paso Cuentas publicitarias, haz clic en **Editar**. La lista de cuentas publicitarias que se muestra corresponde a las cuentas publicitarias conectadas actualmente al usuario que ha iniciado sesión en la ad network, con la última selección de cuentas publicitarias. Para actualizar esta lista, selecciona o desmarca cuentas publicitarias, haz clic en **Aplicar** , luego guarda la integración en la página de integración.

<div id="ad-account-with-removed-status" />

#### Cuenta publicitaria con estado eliminado:

En algunos casos, la ad network elimina la conexión entre la cuenta publicitaria y el usuario que ha iniciado sesión en Meta. En ese caso, la cuenta publicitaria eliminada (que estaba seleccionada) aparecerá deshabilitada en la lista, con la etiqueta «Eliminada». Cuando esto ocurra, dejarán de obtenerse los costos de esa cuenta publicitaria. La próxima vez que pulses Aplicar y guardes los cambios, esa cuenta publicitaria también se eliminará automáticamente de la lista.

<div id="notes" />

> 📘 **Notas**
>
> * AppsFlyer recopila los costos de la selección actualizada de cuentas publicitarias a partir de la siguiente extracción programada y completa los datos históricos. Por tanto, los costos reportados para fechas anteriores también reflejan la selección actual.
> * En la página de la fuente de medios, la columna **Cuentas publicitarias** muestra la selección guardada: **Todas** si está activada la opción Seleccionar todo o **No disponible** si el estado de la integración es Credenciales no válidas.
> * Si una cuenta publicitaria aparece en la ad network, pero no en tu lista, usa el botón de actualización para sincronizar la lista de la integración de costos con la lista de cuentas publicitarias que devuelve la ad network.

<div id="note-3" />

> 📘 **Advertencia**
>
> Si vuelves a conectar una integración, la lista de cuentas publicitarias se actualiza según el nuevo login. Revisa tu selección antes de guardar.

<div id="note-4" />

> 📘 **Advertencia**
>
> Las integraciones de costos de Google y Meta creadas antes de que se añadiera el paso de selección de cuentas publicitarias se configuran de forma predeterminada con toda la lista de cuentas publicitarias seleccionada, tal como la devuelve la ad network. En las integraciones de costos existentes de TikTok, se seleccionan de forma predeterminada los ID de anunciante que ya estaban configurados (antes de que se añadiera el paso de selección de cuentas publicitarias). Para revisar o cambiar la selección, consulta «Editar una integración de costos».

</Accordion>

<div id="h_01M43Y9WQ89XKB2CN2EY4TG2AD" />

<Accordion title="Eliminar una integración de costos">

1. En AppsFlyer, desde el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Haz clic en la fuente de medios de la que quieres eliminar una cuenta.
3. En la página de la fuente de medios, en la columna **Acción**, haz clic en el icono de eliminación de la cuenta concreta que quieres quitar.
4. En el cuadro de diálogo de confirmación, haz clic en **Sí, eliminar**.

La recopilación de datos de costo se detiene inmediatamente. Los datos históricos de costo no se ven afectados.

</Accordion>

<div id="h_01M43Y9WQ8ANZY2KNHKMV67YNY" />

<Accordion title="Transferir una aplicación a otra cuenta">

Las integraciones de costos se desconectan automáticamente cuando una app se transfiere a otra cuenta.

</Accordion>

<div id="view-cost-api-status" />

## Ver el estado de la API de costos

El estado de la integración de costos se muestra en dos niveles.

* **Nivel de aplicación:** cada aplicación incluida en una integración tiene su propio estado. Aquí es donde se muestra el estado real de la recopilación de datos.
* **Nivel de conexión:** cada integración muestra un único estado, derivado de los estados de las aplicaciones que incluye. Cuando todas las aplicaciones comparten el mismo estado, la conexión muestra ese estado. Cuando las aplicaciones tienen estados diferentes, la conexión muestra **Mixto**. Mixto no indica un problema con la conexión en sí, sino que las aplicaciones no están en un estado uniforme. Abre la integración para ver qué aplicaciones se ven afectadas.

El estado está disponible en los siguientes lugares:

| Dónde | Nivel mostrado |
| --- | --- |
| Configuraciones de costo | Tanto a nivel de conexión como de aplicación |
| Dashboard del estado de integración de costos (e ingresos por publicidad) | Nivel de aplicación, en todas las fuentes de medios con la integración de costos habilitada en tu cuenta y en la cuenta de agencia con la que trabajas. No se muestra el estado mixto. |
| Pestaña de costos | A nivel de aplicación, para una aplicación y una fuente de medios cada vez |

<div id="view-status-in-cost-settings" />

<Accordion title="Ver el estado en Configuración de costos">

1. En AppsFlyer, desde el menú lateral, selecciona **Configuración** > **ROI360** > **Configuración de costos**.
2. Selecciona la fuente de medios correspondiente. La columna **Estado** muestra el estado a nivel de conexión de cada integración.
3. Para ver el estado a nivel de aplicación, haz clic en la fila de la integración para abrir la página **integración de costos** y, a continuación, consulta el estado de cada aplicación en la lista.

</Accordion>

<div id="view-status-in-cost-tab" />

<Accordion title="Ver el estado en la pestaña Costo">

Es relevante para las fuentes de medios que permiten obtener datos de costo a través de la API. Esta vista muestra el estado de la aplicación seleccionada, junto con la última vez que AppsFlyer extrajo correctamente datos de costo coincidentes para ella.

1. En AppsFlyer, desde el menú lateral, ve a **Colaborar** > **Integraciones activas**.
2. Selecciona la fuente de medios.
3. En la lista de aplicaciones situada sobre la barra de pestañas, selecciona la aplicación cuyo estado de costo quieres ver.
4. Haz clic en la pestaña **Costo** para ver el estado y la última hora de sincronización.

</Accordion>

<div id="h_01M43Y9WQ8H8ANPDEGYCH0T0MF" />

<Accordion title="Tabla de estados">

La siguiente tabla enumera todos los estados de integración de costos y su significado.

| Estado | Observaciones/acción requerida |
| --- | --- |
| Activo | La integración está activada y conectada correctamente a la fuente de medios. AppsFlyer está extrayendo datos de costo. |
| Cuenta de anunciante no habilitada | La cuenta de anuncios conectada no está habilitada para la recopilación de datos de costo en la fuente de medios. Ponte en contacto con la fuente de medios para habilitar el acceso a la API de la cuenta y, a continuación, vuelve a conectar la integración. |
| Error general | Se produjo un error inesperado durante la extracción. AppsFlyer lo vuelve a intentar en la siguiente extracción programada. Si el estado persiste, comunícate con el soporte técnico de AppsFlyer. |
| Credenciales inválidas | AppsFlyer no puede obtener datos a través de la API porque las credenciales no son válidas. Vuelve a conectar la integración con las credenciales correctas. |
| Faltan credenciales | No has configurado las credenciales para esta integración. Añade las credenciales necesarias en Configuración de costos o en la pestaña Costo del partner. |
| No hay campañas activas | Normalmente, la integración extrae el costo solo de las campañas que tienen conversiones en AppsFlyer. En esta extracción, no se encontró ninguna campaña de este tipo durante el periodo seleccionado. No se requiere ninguna acción. AppsFlyer informa de que esta extracción se ha realizado correctamente. |
| No hay datos | La API del partner respondió, pero no devolvió datos. Esto suele ocurrir porque tus campañas están en pausa y no hay datos que extraer. No es necesario realizar ninguna acción, a menos que esperes que las campañas estén en funcionamiento. Si lo están, revisa la integración. |
| La API del partner no responde | El servidor del partner integrado no responde a AppsFlyer, o la API del partner ha limitado la solicitud por tasa. AppsFlyer lo vuelve a intentar en la siguiente extracción programada. Espera seis horas. Si el estado persiste, comunícate con el soporte técnico de AppsFlyer. |
| La API del partner no devuelve datos para la información proporcionada. Verifica la configuración | La fuente de medios no devolvió datos a pesar de que había campañas activas (campañas con conversiones en AppsFlyer), lo que apunta a una configuración incorrecta a nivel de la fuente de medios. Vuelve a conectar la cuenta mediante OAuth y verifica que se haya seleccionado la cuenta publicitaria correcta. |
| Esperando sincronización | La cuenta o la aplicación aún se está sincronizando con la ad network. Espera a que se complete la sincronización. |
| Mixto | Se muestra solo en Configuración de costos > Fuente de medios, cuando las aplicaciones de una integración tienen estados diferentes. Abre la página de Integración para ver el estado de cada aplicación. No se muestra en el dashboard de estado. |

</Accordion>

<div id="cost-integration-and-agencies" />

## Integración de costos y agencias

Si un anunciante trabaja con una agencia para gestionar sus campañas, te recomendamos que sea la agencia, y no el anunciante, quien se integre con los partners correspondientes. De lo contrario, los datos de costo se duplican si tanto el anunciante como la agencia se integran con una fuente de medios con las mismas credenciales para la misma app.

Si un anunciante deja de trabajar con una agencia, los datos de costo se seguirán extrayendo si la agencia aún tiene el costo configurado para la aplicación. El anunciante debe pedirle a la agencia que elimine su integración de costos para evitar que estos datos se sigan extrayendo.

<div id="traits-and-limitations" />

## Rasgos y limitaciones

| Caducado | Observaciones |
| --- | --- |
| Agencias | Las agencias no pueden usar la configuración de Costo para realizar integraciones de costos en varias aplicaciones a la vez, pero sí pueden usar la pestaña Costo en el Partner Marketplace para hacerlo. |
| Las aplicaciones futuras heredan automáticamente la función de configuración de costos en la configuración de costos a nivel de cuenta | Actualmente no soportado. |
| Comportamiento de los datos de costo cuando el anunciante y la agencia se conectan a la misma ad network | Si tanto un anunciante como una agencia se conectan a la integración de costos para la misma cuenta de ad network (por ejemplo, Google Ads), los datos de costos se obtienen de la cuenta que recibe la atribución. Ejemplo: el anunciante se conecta con credenciales de anunciante, la agencia se conecta con credenciales de agencia y la atribución se asigna a la cuenta de la agencia. Resultado: ROI360 extrae los datos de costo de la conexión de la agencia, y la conexión del anunciante aparece como Sin datos. |
| Desconexión automática de las integraciones de costos de Google | Las integraciones de costos que muestran el estado Sin datos o Credenciales no válidas durante más de 365 días consecutivos se desconectan automáticamente. Actualmente, esto solo se aplica a las integraciones de costos de Google. |
| Selección de cuentas publicitarias (Google Ads, Meta y TikTok) | Solo se obtienen datos de costos de las cuentas publicitarias seleccionadas en cada integración. No se obtienen datos de costos de las cuentas publicitarias que ya no están disponibles en la fuente de medios. Las nuevas cuentas publicitarias creadas en la fuente de medios después de la configuración no se añaden automáticamente. |
| Orden de la lista de cuentas publicitarias | La lista muestra las primeras 100 cuentas publicitarias, agrupadas en seleccionadas anteriormente, nuevas de la ad network y eliminadas. Dentro de cada grupo, las cuentas publicitarias se ordenan por nombre de la A a la Z. |

<div data-zendesk-anchors="overview=visi%C3%B3n-general h_01K9S0A1PRMX3VBGHTNQ8C5FJW=visi%C3%B3n-general h_01M43Y9WQ83AK0KTKB9XM8FGM6=advertencia create-a-new-api-cost-integration=crear-una-nueva-integraci%C3%B3n-de-costos-de-api h_01K9S0A1PTQW9YJM3C4LKZRHFB=crear-una-nueva-integraci%C3%B3n-de-costos-de-api h_01K9S0A1PVCXZ3NQ7MWFKTJRH8=additional-steps-specific-media-sources-only h_01M43Y9WQ8HNRN4ZKWRBT9QY9G=asignar-aplicaciones-a-nombres-de-paquete-o-ids-de-bundle site-id-mapping=asignar-aplicaciones-a-ids-de-sitio h_01K3DGA6SKDTTPY8Q1JBTCTY7H=asignar-aplicaciones-a-ids-de-sitio h_01M43Y9WQ8V94HB74M6CAKC9PB=advertencia-1 h_01M43Y9WQ8P3XATJS0TBB27ZPQ=seleccionar-cuentas-publicitarias-de-google-meta-y-tiktok-fase-beta h_01M9AN11EPFC8SJ2A6Z2VHPZ96=advertencia-2 deleting-cost-integrations=editar-y-eliminar-una-integraci%C3%B3n h_01K3DGA6SKF8ZA5M9AW6DA0V3J=editar-y-eliminar-una-integraci%C3%B3n h_01M9AMKWX05AZNY8866B6DQ472=editar-la-lista-de-cuentas-publicitarias-solo-para-google-ads-meta-y-tiktok h_01M9AMNC0B67BXN9CEJNZE59Q8=cuenta-publicitaria-con-estado-eliminado h_01M9DBXA7QY1KCDWGZ2M5MWDEE=notas h_01M9ARV64HRVV7TSBDW5H3Q9FA=advertencia-3 h_01M9ARV64J1F0ADMQTAR6CY6WM=advertencia-4 view-cost-api-status=ver-el-estado-de-la-api-de-costos h_01K9S0A1PWRNK08ZQXCF5V3YTM=ver-el-estado-de-la-api-de-costos h_01K9S0A1PXJQF2NVC9ZRMLK6HT=view-status-in-cost-settings h_01K9S0A1PYMBX4RQJZC8TNVK3F=view-status-in-cost-tab cost-integration-and-agencies=integraci%C3%B3n-de-costos-y-agencias h_01K9S0A1PZQXN4RTC7VWBLKM9H=integraci%C3%B3n-de-costos-y-agencias specification-and-limitation=rasgos-y-limitaciones h_01K3DGA6SKVZ347ZDY599S0Y7Y=rasgos-y-limitaciones" />
