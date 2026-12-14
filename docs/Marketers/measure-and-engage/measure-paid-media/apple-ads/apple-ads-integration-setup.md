---
title: Configuración de integración de Apple Ads (Search Ads)
metadata:
  keywords:
    - cost
    - Advertisers
    - apple search ads
    - asa
    - apple ads
    - apple search advanced
    - apple search ads campaign group
    - apple keywords
    - apple searchads
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2016-08-31T09:04:38Z'
  edited_at: '2026-12-10T14:19:36Z'
  id: 213747963
  locale: es
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/es/articles/213747963
---
> **At a glance:** Apple Ads, un partner de red de autorreporte (SRN) de AppsFlyer, ayuda a los usuarios a encontrar tu aplicación en la tienda de aplicaciones mediante palabras clave.

<Image align="center" alt="medium_originaljpeg_apple_ads_logo_blk_highres_720 (1) (1).jpg" src="https://files.readme.io/f89d1a5ec1a1de2ec2dfdec7465465fc2be73e0cf41ddd6be8b2e3f62de3c9e8-47598828154001.jpg" width="719px" />

La relevancia de la aplicación determina si tu anuncio es el que se muestra en respuesta a una query de búsqueda en la App Store. La respuesta del usuario a un anuncio es una señal de la relevancia del mismo. Apple Ads utiliza las respuestas de los usuarios como una señal para decidir qué anuncios mostrar con más frecuencia.

> 📘 **Note**
>
> * AppsFlyer admite la atribución móvil basada en clics de Apple Ads, retargeting de usuarios y datos de costo a través de la API (con una suscripción a ROI360).
> * A partir del 27 de marzo de 2025, AppsFlyer también admitirá la atribución móvil basada en impresiones de Apple Ads.
> * A partir del 1 de septiembre de 2026, Apple Ads añade una marca de tiempo exacta a todas las reclamaciones de atribución de iOS.

<div id="set-up-apple-ads-integration" />

## Configurar la integración de Apple Ads

<Accordion title="Comienza">

**Requisitos previos**

* Tener adoptada la versión más reciente del SDK de AppsFlyer para iOS

**Configurar Apple Ads en AppsFlyer:**

La configuración se realiza desde la página **Integraciones activas**, pero para encontrar nuevos partners primero debes ir al <Anchor target="_blank" href="/marketers/es/docs/partner-integrations">Partner Marketplace</Anchor>. Completa la configuración utilizando las pestañas correspondientes, como se describe a continuación.

> 📘 **Note**
>
> Antes de configurar una integración, asegúrate de contactar al partner y abrir una cuenta con él.

</Accordion>

<Accordion title="Pestaña de Integración">

Apple Ads, una SRN, se integra con AppsFlyer a través de la API. Como tal, no hay ninguna configuración de postback. Completa las siguientes secciones de acuerdo con tus metas de atribución.

<table><thead><tr><th>Sección </th><th>Detalles</th></tr></thead><tbody><tr><td>Activación de la integración</td><td><p><strong>Para activar o editar la integración:</strong></p><ol><li>En la pestaña de <strong>Integración</strong> selecciona la aplicación para la integración y haz clic en <strong>Activar partner</strong><br/><strong>Nota:</strong> El selector debe estar encendido <a href="./partner-activation-deactivation" target="_blank">(activado)mientras</a> trabajes con el partner.</li><li>Selecciona la aplicación correspondiente. </li><li>Haz clic en <strong>Configurar integración</strong>.</li><li>En la <strong>primera visita</strong> aquí, deberás activar <strong>Activar partner</strong> para habilitar la configuración de los parámetros de integración. Mantenlo activado mientras trabajes con el partner.</li><li>Completa la configuración utilizando las pestañas correspondientes, como se describe a continuación.</li></ol><p><strong>Para activar o editar la integración:</strong></p><p>Busca al partner y selecciónalo.</p></td></tr><tr><td>Atribución click-through en la instalación</td><td><ol><li><p><strong>Configura la ventana de lookback de clics hasta la instalación</strong><br/>Define el tiempo máximo entre el clic en el anuncio y la instalación. Esto permite que AppsFlyer atribuya a Apple Ads las instalaciones (primeras aperturas) que tienen lugar dentro de la ventana de lookback.</p><ul><li> <strong>Rango:</strong> 1–30 días</li><li> <strong>Valor predeterminado:</strong> 30 días</li></ul><p>Para obtener más información, consulta <a href="./set-up-lookback-windows" target="_blank">Explicación de las ventanas de lookback</a>.</p></li></ol><ol><li> <strong>Medición de campañas de prerregistro (pedido anticipado)</strong><br/>Si ejecutas campañas de prerregistro para aplicaciones de iOS, configura la ventana de lookback de la campaña de prerregistro. <br/>Este control deslizante determina la ventana de lookback utilizada para atribuir instalaciones a campañas de preregistro.<br/>La ventana de lookback de prerregistro permite atribuir las instalaciones que se producen cuando se lanzan las aplicaciones preregistradas (precompradas), vinculándolas a la interacción original con el anuncio. <ul><li> <strong>Rango:</strong> 1–90 días</li><li> <strong>Valor predeterminado:</strong>  90 días</li></ul></li></ol></td></tr><tr><td>Atribución view-through en la instalación</td><td><ol><li><p><span><strong>Configura la ventana de lookback de visualización hasta la instalación</strong></span><br/>Define el tiempo máximo entre la visualización del anuncio y la instalación. AppsFlyer atribuye a Apple Ads las instalaciones (primeras aperturas) que se producen dentro de esta ventana. <strong>Nota:</strong> El control deslizante de la ventana de lookback de visualización hasta la instalación solo admite horas (máx.: 24 h; valor predeterminado: 24 h). </p><ul><li> <strong>Rango:</strong> 1–24 horas</li><li> <strong>Valor predeterminado:</strong>  24 horas</li></ul><p>Para obtener más información, consulta <a href="./set-up-lookback-windows" target="_blank">Explicación de las ventanas de lookback</a>.</p></li><li> <strong>Medición de campañas de prerregistro (pedido anticipado)</strong><br/>Si ejecutas campañas de prerregistro para aplicaciones de iOS, configura la ventana de lookback de la campaña de prerregistro.<br/>Este control deslizante determina la ventana de lookback utilizada para atribuir instalaciones a campañas de preregistro.<br/>La ventana de lookback de prerregistro permite la atribución de instalaciones que se producen cuando se lanzan apps prerregistradas (preordenadas), vinculándolas al engagement original con el anuncio.<ul><li> <strong>Rango:</strong> 1–61 días</li><li> <strong>Valor predeterminado:</strong> 61 días</li></ul></li></ol></td></tr><tr><td rowspan="2">Reinstalaciones </td><td><p><strong>Reinstalación</strong></p><p>Si <strong>la atribución de reinstalaciones está</strong> activada, AppsFlyer puede atribuir las reinstalaciones a Apple Ads.</p><p>La configuración de la ventana de lookback de la atribución de reinstalaciones se realiza de acuerdo con la configuración de la atribución de instalaciones.</p><p>Si el usuario se encuentra dentro de la <a href="./set-up-re-attribution-window" target="_blank">ventana de reatribución</a> (establecida en el momento de la instalación original), la instalación se atribuye a Apple Ads como una reinstalación.</p><p>La reinstalación se puede ver en la vista de retargeting del dashboard general.</p><p>El campo de raw data <strong>Store reinstall</strong> se establece en true. </p><p>Actualmente, el retargeting de Apple Ads no admite re-engagements.</p></td></tr><tr><td><p><strong>Ventana de inactividad</strong></p><p>Configura el <a href="./set-retargeting-inactivity-window" target="_blank">umbral de inactividad</a> de los usuarios (en días) para controlar el impacto de las campañas de retargeting. </p></td></tr><tr><td>Devoluciones de mensajes</td><td>Actualmente, la integración de Apple Ads no admite postbacks.  </td></tr></tbody></table>

</Accordion>

<Accordion title="Pestaña de costos">

La integración de costos proporciona los siguientes datos agregados:

* Datos de costo de tus campañas, conjuntos de anuncios, geos/países y palabras clave. Consulta la <Anchor target="_blank" href="/marketers/es/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">tabla de integración de costos de redes de publicidad</Anchor> para obtener más información sobre las dimensiones, métricas y funciones admitidas.  
  **Nota:** Los datos de costos requieren una suscripción a ROI360.
* Datos sobre clics, impresiones y datos enriquecidos: palabras clave, nombres de campañas y conjuntos de anuncios.

> 📘 **Note**
>
> * Se admite el uso de varias cuentas de Apple Ads. En otras palabras, si ejecutas campañas para la misma app con distintas cuentas de Apple Ads, AppsFlyer puede recibir estos datos de todas las cuentas.
> * Varios usuarios de la misma cuenta de Apple Ads pueden conectar cada uno su propia integración de costos de Apple Ads. AppsFlyer mantiene cada integración de costos por separado. Cuando otro usuario de tu cuenta de Apple crea una nueva integración de costos con Apple, tu conexión se mantiene tal como está y no se sobrescribe. Cada integración de costos extrae datos de costo según los permisos de Apple Ads del usuario que ha iniciado sesión.
> * Los datos de costos de los "grupos de campañas" no son compatibles con la API de reportes de Apple Ads, por lo que los datos del "grupo de campañas" no están disponibles en AppsFlyer.
> * Para iniciar sesión con Apple, necesitas permisos de Apple Ads **Campaign Group Manage** (Account Read Only o Account Read and Write).
> * Cuando inicias sesión con Apple, la autorización de los grupos de campañas de Apple Ads no es acumulativa. Esto significa que, al integrar una nueva aplicación, la autorización de los grupos de campaña seleccionados en aplicaciones anteriores se revoca, a menos que se vuelvan a seleccionar.
> * Cuando inicias sesión con Apple, no puedes usar un inicio de sesión federado.

**Para habilitar los datos de costos, clics, impresiones y enriquecidos:**

* Sigue <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">estas instrucciones de integración</Anchor>

<Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-status">Consulta el estado de tu API de costos</Anchor> y la última vez que AppsFlyer logró extraer datos de costo coincidentes, ya sea en el Dashboard de estado de la integración de costos (e ingresos por publicidad) o en el Dashboard individual de la ad network.

</Accordion>

<Accordion title="Pestaña de permisos">

<Anchor target="_blank" href="/marketers/es/docs/set-up-an-integrated-partner#permissions-tab">Configurar permisos de ad network y agencia.</Anchor>

</Accordion>

<div id="set-up-agencies-and-apple-ads-marketing-partners" />

## Configura agencias y partners de marketing de Apple Ads

<Accordion title="Principios">

**Apple Search Ads: Partner de marketing vs Agencia**

Los anunciantes y las agencias pueden optar por trabajar con partners de marketing de Apple Ads para reportar y optimizar campañas en Apple Ads.

Las diferencias entre las agencias y los partners de marketing se describen en la tabla siguiente.

<div id="agency-vs-marketing-partner" />

#### Agencia vs partner de marketing

|  | Agencia | Partner de marketing |
| --- | --- | --- |
| AppsFlyer envía postbacks | No | Sí |
| Tecnología | Ejecutar campañas por tu cuenta. | Disponer de una solución tecnológica de valor añadido para optimizar campañas |

<div id="configuring-agencies-and-marketing-partners" />

#### Configuración de agencias y partners de marketing

Usa la siguiente lista de verificación para asegurarte de completar todos los pasos del proceso de configuración. En las secciones siguientes se proporcionan instrucciones detalladas para cada tipo de partner.

<div id="configuration-steps-checklist" />

#### Lista de verificación de pasos de configuración

| Configurado por | Integración con una agencia | Integración con un partner de marketing |
| --- | --- | --- |
| Anunciante | <ol><li>En AppsFlyer, en la pestaña de integración de Apple Ads, activa **Activar partner.**</li><li>Selecciona la agencia; en la pestaña de permisos de la agencia, activa **Agency Permission.**</li></ol> | <ol><li>En la pestaña de integración de Apple Ads, activa **Activar partner.**</li><li>En el dashboard de Apple Ads, obtén el **ID del grupo de campaña** del partner de marketing.</li><li>En la pestaña integración del partner de marketing:<ol><li>Activa **Activar partner.**</li><li>Configura el grupo de campañas.</li><li>Configura los postbacks de eventos in-app.</li></ol></li></ol> |
| Agencia | En la pestaña de integración de Apple Ads, configura el **Grupo de Campañas de Apple Ads.** | <ol><li>En la pestaña de integración de Apple Ads, activa **Activar partner.**</li><li>En el dashboard de Apple Ads, obtén el **ID del grupo de campaña** del partner de marketing.</li><li>En la pestaña integración del partner de marketing:<ol><li>Activa **Activar partner.**</li><li>Configura el grupo de campañas.</li><li>Configura los postbacks de eventos in-app.</li></ol></li></ol> |

</Accordion>

<Accordion title="Configuración de partners de marketing">

**Para configurar un partner de marketing:**

1. Si es necesario, activa la **integración de Apple Search Ads:**
   1. En AppsFlyer, ve a **Configuración**> **Partners de integración activos** > **Apple Ads**.
   2. Activa **Activar partner.**
   3. Haz clic en **Guardar**.
2. **En tu dashboard de Apple Ads,** obtén el parámetro ID del grupo de campaña de Apple Ads relacionado con el partner de marketing. Utiliza la captura de pantalla a seguie como guía para localizar el ID.

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **En AppsFlyer, configura el partner de marketing de Apple Ads:**
   1. En **AppsFlyer**, desde el menú lateral, selecciona **Colaboración** > **Integraciones activas.**
   2. Busca el ***partner de marketing de*** **Apple Search Ads**.  

      Se muestra la lista de partners de marketing.
   3. Selecciona un partner de marketing.
   4. Activa **Activar partner.**
   5. Introduce el **pple Search Ads Campaign Group ID** del partner que has conseguido en el paso anterior. Ingresa solo los dígitos (números).
   6. Haz clic en **Guardar**.
4. [Opcional] Configura los postbacks de eventos in-app:
   1. Activa **Postback de evento in-app.**
   2. Haz clic en **Añadir evento** para agregar un evento de SDK a la lista.
   3. Completa los siguientes parámetros:
      1. **Nombre del evento del SDK**: el nombre del evento tal como lo recibe AppsFlyer, ya sea desde el SDK integrado en tu aplicación o desde eventos de servidor a servidor. **Consejo:** Si no encuentras el evento que buscas en la lista, asegúrate de activar el evento en un dispositivo con una instalación no orgánica y vuelve a verificar.
      2. **Enviar ingresos:** Selecciona uno de los siguientes: Sin valores y sin ingresos, Con valores y sin ingresos o Con valores e ingresos.
5. **Haz clic en Guardar integración**.

</Accordion>

<Accordion title="Configuración de agencias">

Los anunciantes permiten que las agencias realicen campañas en su nombre utilizando Apple Search Ads. Tanto los anunciantes como las agencias realizan acciones de configuración en AppsFlyer como se describe en esta sección.

**Requisitos previos**

Antes de configurar una agencia en AppsFlyer, tanto la agencia como el anunciante deben seguir estos pasos en la plataforma Apple Ads:

* **Agencia:**
  1. Crea grupos de campaña separados dentro de la cuenta de la agencia.
  2. Invita al anunciante como Campaign Group Manager o a través del rol de Link Accounts para conectar su cuenta de App Store Connect.
* **Anunciante:** Después de recibir la invitación para vincular cuentas, el anunciante debe vincular los grupos de campaña a su cuenta de App Store Connect.

Consulta la documentación de Apple Ads sobre <Anchor target="_blank" href="https://searchads.apple.com/help/get-started/0012-link-app-store-connect-accounts">Cómo vincular la cuenta de App Store Connect de un cliente a una cuenta de agencia.</Anchor>

**Grupo de campañas de Apple Search Ads**

* Las campañas de agencia y las campañas de anunciantes deben ser IDs de grupos de campaña de Apple Search Ads separados.
* No uses caracteres especiales ni espacios para el nombre del grupo.
* Cuando inicias sesión con Apple, la autorización de los grupos de campañas de Apple Ads no es acumulativa. Esto significa que al integrar una nueva aplicación, la autorización para los grupos de campaña elegidos para las aplicaciones anteriores se revoca a menos que se vuelva a elegir. Necesitarás seleccionar **Acceso limitado** y cada uno de los grupos de campaña relevantes (relacionados con las aplicaciones que deseas conectar para el anunciante).

<div id="advertiser-actions" />

#### **Acciones del anunciante**

**Requisito previo**:

<Anchor target="_blank" href="/marketers/es/docs/set-up-an-integrated-partner#permisos-de-la-agencia">Conceder permiso a una agencia</Anchor>

**Para habilitar la Atribución de Apple Ads, el anunciante:**

1. En **AppsFlyer**, desde el menú lateral, selecciona **Colaboración** > **Integraciones activas.**
2. Selecciona **Apple Search Ads.**
3. Ve a la pestaña **Integración**, activa **Activar partner**.
4. [Opcional] Si deseas atribuir a los usuarios que reinstalan la aplicación durante la ventana de reatribución, activa **Atribución de reinstalaciones**
5. Haz clic en **Guardar**.

<div id="agency-actions" />

#### **Acciones de la agencia**

1. **En tu dashboard de Apple Ads,** obtén tu ID de grupo de campaña. Utiliza la captura de pantalla a seguie como guía para localizar el ID. Obtén solo los dígitos.

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
2. En AppsFlyer, selecciona una aplicación.
3. Desde el menú lateral, selecciona **Colaboración** > **Integraciones activas**.
4. Selecciona **Apple Search Ads.**
5. Ingresa el parámetro del **ID de campaña de Apple Search Ads**. ¡Atención! ¡Nota! Ingresa solo dígitos (solo números)
6. Haz clic en **Guardar**.

> 📘 **Note**
>
> Cuando una agencia trabaja con un partner de marketing de Apple Ads, debe configurar el mismo ID de grupo de campaña tanto en la página de configuración de Apple Ads como en la página de configuración del partner de marketing.

<div id="cost-clicks-and-impressions-data" />

### Datos de impresiones, clics y costos

Si habilitas la API de costos, AppsFlyer recibe datos de costo, clics e impresiones de Apple Ads a través de la API. Consulta la <Anchor target="_blank" href="/marketers/es/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">tabla de integración de costos de la ad network</Anchor> para obtener detalles completos sobre las dimensiones, métricas y funciones admitidas. **Nota:** Los datos de costos requieren una suscripción a ROI360. Sin ROI360, solo se reciben datos de clics e impresiones.

**Para habilitar la API de costos**:

* Sigue <Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">estas instrucciones de integración</Anchor>. Asegúrate de que, cuando se te pida iniciar sesión en tu cuenta de Apple Ads en **Select permissions**, selecciones una de las siguientes opciones:
  * **Lectura y escritura de la cuenta**
  * **Cuenta Solo Lectura**  
     **Nota**: Si eliges Acceso Limitado y un grupo de campaña específico, puedes encontrar errores de datos.

<Anchor target="_blank" href="/marketers/es/docs/set-up-roi360-cost-api-to-measure-cost-data#cost-api-status">Consulta el estado de tu API de costos</Anchor> y la última vez que AppsFlyer logró extraer datos de costo coincidentes, ya sea en el Dashboard de estado de la integración de costos (e ingresos por publicidad) o en el Dashboard individual de la ad network.

> 📘 **Note**
>
> Los datos de costo de Apple Ads no están disponibles en el dashboard de SKAdNetwork (SKAN) ni en la Pull API de SKAN porque los postbacks de SKAN no incluyen datos a nivel de campaña. Sin embargo, los datos de costos están disponibles en los reportes de SSOT, que combinan los datos de instalación de SKAN con la información de costos recuperada a través de nuestra integración clásica de Apple Search Ads.

</Accordion>

<Accordion title="Desactivación de agencias y partners de marketing">

**Para dejar de registrar la atribución de las instalaciones de Apple Search Ads generadas por agencias o partners de marketing:**

1. En **AppsFlyer**, desde el menú lateral, selecciona **Colaboración** > **Integraciones activas.**
2. Selecciona la agencia o el partner de marketing según sea el caso.
3. Elimina el contenido del **campo Apple Search Ads Campaign Group ID.**
4. Haz clic en **Guardar integración.** Sin embargo, asegúrate de crear plantillas separadas con el subdominio; no agregues manualmente el subdominio al ID de plantilla.

</Accordion>

<div id="skadnetwork-and-adattributionkit-integration" />

## Integración de SKAdNetwork y AdAttributionKit

<Accordion title="Empieza con la medición de SKAN y AAK">

La medición de Apple Ads mediante SKAdNetwork (SKAN) y AdAttributionKit (AAK) en AppsFlyer se basa en copias de postback. Esta medición es independiente de la atribución de AdServices para los anuncios de la App Store.

Apple News utiliza AAK en dispositivos con iOS 26,2 o versiones posteriores. La atribución de AAK para Apple News solo está disponible si el anuncio utiliza la URL de la aplicación en la App Store. La atribución de Apple News no está disponible a través de AdServices.

</Accordion>

<Accordion title="Configura las copias de postback de SKAN y AAK">

Pide a tu desarrollador de iOS que configure tu aplicación para enviar copias de postback de SKAdNetwork (SKAN) y AdAttributionKit (AAK) a AppsFlyer. Consulta <Anchor target="_blank" href="/marketers/es/docs/send-skan-and-adattributionkit-postback-copies-directly-to-appsflyer-ios-15">Enviar copias de postback de SKAN y AdAttributionKit directamente a AppsFlyer</Anchor> y las <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/integrate-ios-sdk#send-skan-and-adattributionkit-postback-copies-to-appsflyer">instrucciones de Dev Hub</Anchor> para obtener más información.

<div id="skan-and-aak-interoperability" />

#### Interoperabilidad de SKAN y AAK

Cuando tu aplicación llama a las API de SKAdNetwork para actualizar el valor de conversión, SKAdNetwork replica la llamada en AdAttributionKit. Por tanto, los postbacks de AAK contienen los mismos valores de conversión que los de SKAN. Consulta <Anchor target="_blank" href="https://developer.apple.com/documentation/adattributionkit/adattributionkit-skadnetwork-interoperability">Interoperabilidad de AdAttributionKit y SKAdNetwork</Anchor> para obtener más información.

</Accordion>

<Accordion title="Datos y reportes de SKAN y AAK">

AppsFlyer procesa las copias de postback de Apple Ads de SKAN y AAK mediante su proceso estándar de generación de reportes de SKAN. Los datos están disponibles en los dashboard de SKAN, las API, las exportaciones de Data Locker y Single Source of Truth (SSOT).

La fuente de medios es **Apple Search Ads** y el identificador de la ad network es `com.apple.ads`.

Apple Ads utiliza identificadores de emplazamiento en lugar de los ID de campaña del anunciante. La correspondencia de emplazamientos está disponible en los reportes de raw data de SKAN, donde `skad_campaign_id` identifica el emplazamiento:

| Identificador del emplazamiento | Ubicación |
| --- | --- |
| 10 | Resultados de la búsqueda |
| 20 | Pestaña de búsqueda |
| 30 | Pestaña Hoy |
| 40 | Páginas de productos |
| 90 | Apple News y Apple Stocks |

En los postbacks de AAK, `publisher-item-identifier` es `1066498020` para Apple News y `1069512882` para Apple Stocks. Está disponible como **Site ID** en el dashboard de SKAN y como `skad_source_app_id` en los reportes de raw data de SKAN y de copias de postback.

</Accordion>

<Accordion title="Limitaciones de SKAN y AAK">

* Los ID reales de las campañas y los reportes a nivel de campaña no están disponibles mediante esta integración. Los campos de enriquecimiento de campaña, adset, anuncio, geolocalización y creativo no se completan.
* Los anuncios de la App Store se registran en las versiones 1.0–3.0 de SKAN para dispositivos y apps con iOS 11.3 o posterior, únicamente con atribución por clic.
* La medición AAK de Apple News admite descargas y redescargas. No admite la medición del re-engagement.
* Los datos de costo de Apple Ads no están disponibles en el dashboard de SKAN ni en SKAN Pull API. SSOT puede incluir el costo obtenido mediante la integración clásica de Apple Ads.
* Apple News no está incluido en la <Anchor target="_blank" href="https://developer.apple.com/documentation/apple-ads-platform-api">Apple Ads Platform API v1</Anchor> (anteriormente Campaign Management API). Los datos de costo de Apple News no están disponibles a través de esa integración.

</Accordion>

<div id="additional-information" />

## Información adicional

<Accordion title="Atribución de Apple Ads">

Apple Ads funciona independientemente de SKAdNetwork y atribuye a los usuarios de forma determinística, independientemente del consentimiento de ATT (App Tracking Transparency). Esto significa que, para los usuarios atribuidos a Apple Ads, tienes acceso a todas las funciones y mediciones que proporciona nuestro <Anchor target="_blank" href="/marketers/es/docs/appsflyer-attribution-model">modelo de atribución LTV.</Anchor>

La atribución de Apple Ads no se basa en el IDFA; se realiza mediante un token del dispositivo (atribución determinística).

<div id="after-september-1-2026" />

#### Después del 1 de septiembre de 2026

La hora del clic y de la impresión está disponible independientemente del estado de la ATT. La ventana de lookback la establece el anunciante, y AppsFlyer aplica sus reglas de atribución de último toque al engagement.

<div id="before-september-1-2026" />

#### Antes del 1 de septiembre de 2026

La disponibilidad de la hora del clic y de la impresión, así como la ventana de lookback, varían según el consentimiento de ATT:

| **Consentimiento de la ATT** | **Tiempo de clic/impresión disponible** | **Ventana de lookback de clics/impresiones** | **Observaciones** |
| --- | --- | --- | --- |
| Sí | Sí | Establecido por el anunciante | Reglas de atribución de último toque de AppsFlyer en uso |
| No | No | Clics: 30 días (establecido por Apple Ads), impresiones: 24 h | No se proporciona tiempo de clic o impresión. Se da prioridad a los candidatos deterministas |

</Accordion>

<Accordion title="Discrepancias">

AppsFlyer y Apple Ads usan una lógica de atribución diferente, lo que genera discrepancias entre las plataformas. <Anchor target="_blank" href="/marketers/es/docs/self-reporting-networks-srns#atribución">Apple Ads</Anchor>, una SRN, reporta nuevas instalaciones por API.

**Apple Ads reporta a AppsFlyer por API**

* Las campañas se agregan por geolocalización.
* No se reporta lo siguiente: impresiones, toques o el costo de las geolocalizaciones con menos de 100 impresiones para una campaña determinada.
* Al agrupar por geolocalización en AppsFlyer, las geolocalizaciones con datos no disponibles no se muestran y el total de datos no disponibles aparece como N/A.

<div id="retargeting-related-discrepancies" />

### Discrepancias relacionadas con el retargeting

El mecanismo de atribución de retargeting de AppsFlyer permite a los anunciantes medir y analizar las campañas de retargeting, además de las campañas de adquisición de usuarios.

Las cifras que siguen muestran cómo pueden producirse discrepancias en relación con las campañas de retargeting (independientemente de la configuración de los controles de retargeting) que se ejecutan en Apple Ads.

**Retargeting activado**

 <Image align="center" alt="ASA R Enabled2.jpg" src="https://files.readme.io/0d26cc4844aa97adb793a266cb2a51961a1345e71a24eec305fcc16539d86027-31197524086801.jpg" />

**Retargeting desactivado**

 <Image align="center" alt="ASA_R_Disabled.png" src="https://files.readme.io/425a0e1e802482a00230d7ceaebdcaa7f74523fb6feb75d60168f94b56886201-31197514618001.png" />

<div id="additional-reasons-for-discrepancies" />

### Razones adicionales para discrepancias

En la siguiente tabla se enumeran las principales razones.

| Discrepancia | Apple Search Ads | AppsFlyer |
| --- | --- | --- |
| <span id="differences-related-to-appsflyer-sdk-versions"></span>Diferencias relacionadas con las versiones del SDK de AppsFlyer. | Cuenta las conversiones independientemente de la versión del SDK de AppsFlyer. | Para atribuir correctamente con AdsServices, se requiere el SDK V6.1.3+. |
| <span id="limit-ad-tracking-lat-and-att"></span>Limit ad tracking (LAT) y ATT. | Siempre cuenta la conversión.<br /><br />Si tu campaña está limitada por la edad y el sexo, los usuarios de LAT quedan excluidos de la campaña.<br /><br />Los usuarios de Apple menores de 18 años son siempre LAT. | Las conversiones de LAT se atribuyen a orgánico.<br /><br />Si AdServices está implementado e iOS 14.3+ está instalado, los usuarios sin consentimiento se atribuyen correctamente. |
| <span id="counting-users"></span>Recuento de usuarios | Cuenta los usuarios en función de las descargas. | Cuenta los usuarios en función de la primera apertura de la aplicación. |
| <span id="reinstall-a-user-after-installing-the-app-deletes-it-clicks-on-a-search-ad-then-installs-the-app-again"></span>Reinstalación: Un usuario, después de instalar la app, la elimina, hace clic en un anuncio de Apple y vuelve a instalar la app | Cuenta como conversión (instalación). | <ul><li>Con IDFA: AppsFlyer identifica la reinstalación y no la contabiliza a efectos de UA. Consejo: Habilita el retargeting y la reinstalación se registrará como una instalación de retargeting (es decir, una reatribución)</li><li>Sin IDFA: AppsFlyer puede utilizar el IDFV para determinar si se trata de una reinstalación o de una nueva instalación:<ol><li>Si una o más apps del proveedor están instaladas en el dispositivo, AppsFlyer atribuye Apple Ads a una reatribución.</li><li>De lo contrario (si no hay ninguna otra app), AppsFlyer atribuye la instalación a Apple Ads.</li></ol></li></ul> |
| <span id="click-lookback-window"></span>Ventana de lookback de clics | Ventana fija de 30 días | Si las respuestas de AdServices no incluyen la hora del clic, la ventana de lookback de clics se fija en 30 días. |
| <span id="impression-lookback-window"></span>Ventana de lookback de impresiones | Ventana fija de 24 horas | Si las respuestas de AdServices no incluyen la hora de la impresión, la ventana de lookback de impresiones se fija en 24 horas. |
| <span id="preregistration-click-and-impression-lookback-window-discrepancy"></span>Discrepancia entre las ventanas de lookback de clics e impresiones de preinscripción |  | Si las respuestas de AdServices no incluyen la hora del clic o de la impresión, la ventana de lookback de clic o de impresión se fija.<ul><li>**Clic**: 90 días</li><li>**Impresión**: 61 días</li></ul> |
| <span id="winning-click"></span>Clic ganador | Siempre se atribuye a sí mismo si el usuario interactuó y descargó la app. | Tiene visibilidad en varias redes y atribuye las conversiones según la metodología de último clic |
| <span id="install-time"></span>Horario de instalación | Tiempo de descarga de la aplicación | Primera apertura de la aplicación |
| <span id="time-zone"></span>Zona horaria | Zona horaria local de la App Store | Zona horaria UTC o según lo ajustado en la configuración de AppsFlyer |
| <span id="conversion-data"></span>Datos de conversión | AppsFlyer puede tardar más de 5 segundos en actualizarse para reflejar que Apple Ads generó la instalación | Se atribuye dentro de los 5 segundos, momento en el que responde la API de datos de conversión. Si no se ha recibido ningún dato, la respuesta es orgánica. |
| <span id="cost-data"></span>Datos de costos | Reporta el costo para todas las palabras clave | No reporta los datos de costo de las palabras clave que contienen letras mayúsculas en el dashboard de cohorte o la API de cohorte. |
| <span id="geo-locations"></span>Geolocalizaciones | Apple Ads permite a los anunciantes segmentar a los usuarios según su país y región. Apple Ads admite un número limitado de [**países**](https://searchads.apple.com/storefronts/). | AppsFlyer reconoce la ubicación geográfica exacta del usuario en función de la IP y, por lo tanto, reporta geolocalizaciones no disponibles en Apple Ads.<br /><br />Consejo: Los usuarios que instalan la app mientras están en el país de la tienda de aplicaciones tienen los mismos datos de geolocalización en AppsFlyer y Apple Ads |
| <span id="missing-conversion-payload-for-gender-and-age-targeted-users"></span>Falta la carga útil de conversión para los usuarios segmentados por género o edad (se aplica a partir del 1 de septiembre de 2026) | Puede contabilizar estas conversiones en los reportes de Apple Ads, aunque Apple no proporciona una reclamación de atribución para esta cohorte. | Los grupos de anuncios con targeting por edad o género devuelven una carga útil de atribución con valor false, por lo que estos usuarios no se atribuyen a Apple Ads en AppsFlyer. Esto puede hacer que Apple Ads reporte más conversiones que AppsFlyer para los grupos de anuncios afectados. |

</Accordion>

<Accordion title="Consejos">

Trabajar con Apple Ads te permite recopilar datos de marketing valiosos que pueden influir en tus iniciativas de adquisición de usuarios con todas las fuentes de medios para tus apps de iOS.

Consejos para ayudarte a maximizar los beneficios de usar Apple Search Ads:

| Consejo | Detalles |
| --- | --- |
| <span id="get-keyword-data"></span>Obtener datos de palabras clave | Apple Search Ads comparte datos de palabras clave con AppsFlyer. Puedes ver los datos de palabras clave en las herramientas de raw data y de análisis como las de Pivot, Retención y Cohorte.<br /><br />**Note:**<ul><li>La obtención de datos de palabras clave puede retrasarse entre 8 y 12 horas y, en algunos casos, los datos pueden incluir solo el ID de la palabra clave, sin el término</li><li>Para obtener datos de palabras clave, el selector de costo debe estar activado. Los datos de palabras clave se proporcionan como parte de la [integración de costos](/docs/apple-ads-integration-setup#cost-tab), sin necesidad de una suscripción a ROI360.</li></ul>Si faltan datos de palabras clave en AppsFlyer, esto puede deberse a lo siguiente:<ul><li>**Tipo de paquete:** Apple Ads comparte los datos de palabras clave con los anunciantes que tienen el paquete Apple Ads [advanced](https://searchads.apple.com/advanced/).</li><li>**Tipo de campaña:** Puedes configurar distintos tipos de coincidencia de palabras clave en las campañas de Apple Ads. Según el tipo de coincidencia, Apple Ads comparte las palabras clave así:<ul><li>**Coincidencia exacta**: Las palabras clave exactas que ha buscado el usuario</li><li>**Coincidencia amplia**: Las palabras clave que Apple utilizó para realizar la búsqueda. Son similares a los términos que buscó el usuario.</li><li>**Coincidencia de búsqueda**: Apple **no** comparte estas palabras clave con los anunciantes.</li></ul></li></ul>**Usa solo campañas de búsqueda con coincidencia exacta o amplia** para recibir datos completos de palabras clave. |
| <span id="compare-the-quality-of-users-based-on-keyword-data"></span>Comparar la calidad de los usuarios en función de los datos de palabras clave | No todas las palabras clave son iguales: aunque distintas palabras clave puedan costar lo mismo, la calidad de los usuarios que atraen puede variar. Utiliza los reportes de retención o <Anchor target="_blank" href="/marketers/es/docs/pivot-table-user-metrics">pivot</Anchor> para identificar las palabras clave que maximizan tu ROI. |
| <span id="analyze-keyword-cost"></span>Analizar el costo de las palabra clave | La plataforma contiene datos agregados de costos de palabras clave cuando las campañas de palabras clave de Apple Ads se configuran como una [coincidencia exacta o una coincidencia amplia](/docs/apple-ads-integration-setup#get-keyword-data). Los datos de costos de palabras clave tienen las siguientes características:<ul><li>Los datos históricos están disponibles desde el 13 de octubre de 2019.</li><li>Dimensiones:<ul><li>Fecha</li><li>Campaña</li><li>Conjunto de anuncios</li></ul></li><li>Herramientas de análisis:<ul><li><Anchor target="_blank" href="/marketers/es/docs/cohort-and-retention-dashboard">Reporte Cohorte</Anchor></li><li><Anchor target="_blank" href="/marketers/es/docs/pivot-table-user-metrics">Pivot</Anchor></li><li><Anchor target="_blank" href="/marketers/es/docs/master-api-user-acquisition-metrics-via-api">API maestra</Anchor></li></ul></li></ul>**Limitaciones**<ul><li>Usa solo las dimensiones indicadas para filtrar y agrupar las consultas de datos de costo. Por ejemplo, no filtres ni agrupes por geolocalización.</li></ul>**<span id="h_01M0YZYCC5S0E3HA296KAA0SDZ"></span>Ejemplos**<br /><br />**<span id="cohort-example"></span>Ejemplo de cohorte**<br /><br />El siguiente ejemplo muestra cómo configurar la Cohorte para ver los costos y la información de ROI.<br /><br />**Configuración de cohorte**<br /><br /><Image alt="CohortRequest.png" src="https://files.readme.io/73004ab25cfff029786ec4601e22a0ac4b02a146141787b51bda1a02d5412330-31197524095377.png" width="327px" /><br /><br />**Tabla de resultados de cohorte**<br /><br />La siguiente tabla muestra el costo total y el ROI de la cohorte<br /><br /><Image alt="CohortTable.png" src="https://files.readme.io/ebceedb82207bdbc7f58daafc0557630ac35a73a11b14d207a7283b93294073d-31197514633233.png" width="429px" /><br /><br />**<span id="pivot-example"></span>Ejemplo de pivot**<br /><br />**Configuración de pivot**<br /><br /><Image alt="Pivot_define.png" src="https://files.readme.io/29ad177a5ef681f8358968092005d8ba871f3dd06661a8dea6d186318c08a476-31197524107153.png" width="413px" /><br /><br />**Tabla de resultados de pivote**<br /><br /><Image alt="Pivot.png" src="https://files.readme.io/ef9766de2059d0608e8ae6dc063053f2926ffa296e7eca2e13a1bc4171921d2c-31197524111505.png" width="439px" /> |
| <span id="find-the-best-performing-creative-set"></span>Encontrar el conjunto creativo de mejor rendimiento | ![creative_sets.png](https://files.readme.io/ef8e38d67121283742dcbd1faef11d94a8ea1c612dc258611e72cbf826d7ef8f-31197524112785.png) <br /><br />Es recomendable probar cómo responden los clientes potenciales a los distintos conjuntos creativos que utilizas. Los conjuntos creativos con mejor performance tienen las tasas de conversión más altas. Además, los mejores conjuntos creativos convierten a usuarios con un mayor nivel de engagement.<br /><br />Esto afecta a todos tus clientes potenciales de iOS, no solo a los de Apple Ads, ya que todos llegan a la página de tu aplicación en la tienda de aplicaciones. Sin embargo, para las instalaciones de Apple Ads, AppsFlyer indica el ID del conjunto creativo en el parámetro <Anchor target="_blank" href="/marketers/es/docs/raw-data-field-dictionary">raw data</Anchor> **Ad ID**, lo que te permite comparar el performance de distintos conjuntos creativos. |
| <span id="target-redownloaders"></span>Apunta a los que han vuelto a descargar la app | Puede que tus antiguos usuarios sean la mejor audiencia a la que dirigirte con Apple Ads.<br /><br />Apple Ads llama «Re-Downloader» a un usuario que desinstaló tu aplicación y, como resultado de tu campaña de retargeting de Apple Ads, la instala de nuevo. Si la reinstalación se realiza durante la <Anchor target="_blank" href="/marketers/es/docs/set-up-re-attribution-window">ventana de reatribución</Anchor>, AppsFlyer lo denomina una reatribución. En todos los demás casos, se trata como una instalación nueva.<br /><br /> ![ASACGroupID.png](https://files.readme.io/ebdc380f2abc3e9a3b134cd258d90ae32f75b3ee4d9eadde39adbc728daae523-31197514645265.png) |

</Accordion>

<Accordion title="Registro de cambios de Apple Ads">

| Fecha de vigencia | Actualización/modificación |
| --- | --- |
| <span id="20260901"></span>2026-09-01 | A partir del 1 de septiembre de 2026:<ul><li>La API AdServices de Apple añade una marca de tiempo de engagement a todas las reclamaciones de atribución de iOS, independientemente del estado de ATT. AppsFlyer usa esta marca de tiempo para aplicar a estas reclamaciones la ventana de lookback configurada por el anunciante y las reglas de atribución de último toque.</li><li>En los grupos de anuncios con targeting por edad o género, Apple devolverá un payload de atribución con el valor false, por lo que no se podrá aplicar la medición de SRN a esa cohorte objetivo.</li></ul>Consulta la documentación para desarrolladores de AdServices de Apple para conocer más detalles. |
| <span id="20230207"></span>07-02-2023 | Los parámetros de atribución enriquecidos `Nombre de la campaña`, `Nombre del adset` y `Palabras clave` solo están disponibles cuando la pestaña de Costo está habilitada, independientemente de tu plan de suscripción.  <br /> **Esto significa que para que tus dashboards y reportes de raw data muestren nombres de campañas, nombres de conjuntos de anuncios o palabras clave, debes tener habilitada la pestaña de Costo.** Sin embargo, asegúrate de crear plantillas separadas con el subdominio; no agregues manualmente el subdominio al ID de plantilla. |
| <span id="20220216"></span>16-02-2022 | Las palabras clave están disponibles a través de la API de costos. Debes habilitar la API en la página de integración de Apple Ads. ¡Atención! La API está disponible para todos los anunciantes, independientemente de tu plan de suscripción. |
| <span id="20210407"></span>07-04-2021 | Integración de Apple Ads: Apple Ads funciona independientemente de SKAdNetwork y atribuye a los usuarios de forma determinista. Esto significa que, para los usuarios atribuidos a Apple Ads, tienes todas las funciones y mediciones que proporciona nuestro <Anchor target="_blank" href="/marketers/es/docs/appsflyer-attribution-model">modelo de atribución LTV.</Anchor> |
| <span id="20210307"></span>07-03-2021 | Apple Ads está implementando la API de gestión de campañas V4.0. La API se refiere a los datos de costo y otros datos de las campañas. No tiene impacto en la atribución. Estamos en proceso de adoptar la API actualizada. No tienes que hacer nada. |
| <span id="20210215"></span>15-02-2021 | A partir de esta fecha, los campos de nombre de campaña y nombre de adset se pueden completar si habilitas la [API de Costo](/docs/apple-ads-integration-setup#cost-tab) de Apple Ads. La API está disponible para todos los anunciantes, independientemente del plan de suscripción. |

Actualizaciones y cambios de Apple Ads

</Accordion>

<Accordion title="Disponibilidad de los parámetros de las campañas de Apple Search Ads">

La siguiente tabla muestra la disponibilidad de los parámetros de atribución en los reportes de raw data o en el dashboard.

| Parámetro del reporte de raw data | Disponibilidad |
| --- | --- |
| Nombre de la campaña | Para que este parámetro esté disponible, debes habilitar la API de [Costo](/docs/apple-ads-integration-setup#cost-tab) en la página de integración de Apple Ads. La API está disponible para todos los anunciantes, independientemente de tu plan de suscripción |
| ID de campaña | Siempre disponible |
| web: El enlace está disponible dentro de un sitio web móvil. | Para que este parámetro esté disponible, debes habilitar la API de [Costo](/docs/apple-ads-integration-setup#cost-tab) en la página de integración de Apple Ads. La API está disponible para todos los anunciantes, independientemente de tu plan de suscripción |
| ID de conjunto de anuncios | Siempre disponible |
| Versión | Actualmente no disponible |
| ID de anuncio | Este parámetro solo está disponible si se cumplen las dos condiciones siguientes:<ul><li>Los usuarios tienen iOS 15.2 o versiones posteriores</li><li>El anuncio utiliza</li></ul><Anchor target="_blank" href="https://developer.apple.com/app-store/product-page/">Páginas de producto personalizadas</Anchor> para campañas asociadas con cualquiera de las siguientes ubicaciones de anuncios:<ul><li>`Pestaña Hoy`</li><li>`Resultados de búsqueda`</li></ul> |
| Palabras clave | Para que este parámetro esté disponible, debes habilitar la API de [Costo](/docs/apple-ads-integration-setup#cost-tab) API en la página de integración de Apple Ads. La API está disponible para todos los anunciantes, independientemente de su plan de suscripción |
| ID de palabra clave | Este parámetro está disponible a través de los reportes de raw data. Sin embargo, debe seleccionarse explícitamente en Data Locker, Push API y Datos exportados. En el caso de Pull API, añade `keyword_id` al  parámetro `&additional_fields` <Anchor target="_blank" href="/marketers/es/docs/pull-api-raw-data#additional-fields">de la llamada a Pull API</Anchor>. |
| Tipo de coincidencia de palabras clave | Actualmente no disponible |

</Accordion>

<Accordion title="Impacto de la privacidad avanzada agregada">

A partir de iOS 14, [ATTrackingManager](https://developer.apple.com/documentation/apptrackingtransparency/attrackingmanager/authorizationstatus/) (ATT) regula la disponibilidad del IDFA, y Apple Ads controla los datos de atribución a nivel de usuario de las instalaciones generadas por Apple Ads. Por tanto, la disponibilidad de los datos a nivel de usuario de las instalaciones generadas por Apple Ads no se ve afectada por <Anchor target="_blank" href="/marketers/es/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy</Anchor>.

<div id="after-september-1-2026-1" />

#### Después del 1 de septiembre de 2026

| **Consentimiento de la ATT** | **Tiempo de clic/impresión disponible** | **Ventana de lookback de clics/impresiones** | **Observaciones** | **Disponibilidad de datos** | **IDFA disponible** |
| --- | --- | --- | --- | --- | --- |
| Con consentimiento y sin consentimiento | Sí | Establecido por el anunciante | Reglas de atribución de último toque de AppsFlyer en uso | Datos de atribución a nivel usuario | Sí para quienes dan su consentimiento; no para quienes no lo dan |

<div id="before-september-1-2026-1" />

#### Antes del 1 de septiembre de 2026

La disponibilidad de la hora del clic/impresión, la ventana de lookback y la disponibilidad de datos variaban según el consentimiento de la ATT:

| **Consentimiento de la ATT** | **Tiempo de clic/impresión disponible** | **Ventana de lookback de clics/impresiones** | **Observaciones** | **Disponibilidad de datos** | **IDFA disponible** |
| --- | --- | --- | --- | --- | --- |
| Anunciante | Sí | Establecido por el anunciante | Reglas de atribución de último toque de AppsFlyer en uso | Datos de atribución a nivel usuario | Sí |
| Sin consentimiento | No | Clics: 30 días (establecido por Apple Ads), Impresiones: 24 horas | Se da prioridad a los candidatos deterministas. | Datos de atribución a nivel de usuario sin información sobre la hora del clic o de la impresión. | No |

</Accordion>

<div id="see-also" />

#### Ver también

* <Anchor target="_blank" href="/marketers/es/docs/apply-aggregated-advanced-privacy-framework">Framework de Privacidad Avanzada Agregada</Anchor>
* <Anchor target="_blank" href="/marketers/es/docs/set-up-lookback-windows">Ventanas de lookback explicadas</Anchor>

<div data-zendesk-anchors="set-up-asa-integration=configurar-la-integraci%C3%B3n-de-apple-ads h_01HDPCGMP2CY4B37VM3AT2P114=configurar-la-integraci%C3%B3n-de-apple-ads set-up-agencies-and-asa-marketing-partners=configura-agencias-y-partners-de-marketing-de-apple-ads h_01HDPCGMP3D96BG496G7H97YWP=configura-agencias-y-partners-de-marketing-de-apple-ads agency-vs-marketing-partner=agencia-vs-partner-de-marketing h_01HDPCGMP3YGJEA942DF2YC9P1=agencia-vs-partner-de-marketing configuring-agencies-and-marketing-partners=configuraci%C3%B3n-de-agencias-y-partners-de-marketing h_01HDPCGMP3NQQ76SC32SEC8TS4=configuraci%C3%B3n-de-agencias-y-partners-de-marketing configuration-steps-checklist=lista-de-verificaci%C3%B3n-de-pasos-de-configuraci%C3%B3n h_01HDPCGMP39HE117X4MP25M77W=lista-de-verificaci%C3%B3n-de-pasos-de-configuraci%C3%B3n advertiser-actions=acciones-del-anunciante h_01HDPCGMP3S3PHHH3F6KZE3SEV=acciones-del-anunciante agency-actions=acciones-de-la-agencia h_01HDPCGMP3MK61YRMCQA2KA5X2=acciones-de-la-agencia cost-clicks-and-impressions-data=datos-de-impresiones-clics-y-costos h_01HDPCGMP3AVYYK2X03RF057FN=datos-de-impresiones-clics-y-costos h_01M6XCV1TAD9ZR8QVZYV5N7RGV=integraci%C3%B3n-de-skadnetwork-y-adattributionkit h_01M6XCV1TAVKNW9FEPM6J063VE=interoperabilidad-de-skan-y-aak additional-information=informaci%C3%B3n-adicional h_01HDPCGMP3BXVASH2YJ9G8AS2C=informaci%C3%B3n-adicional h_01M0YZYCC477D5MMBC6D5BD3MG=despu%C3%A9s-del-1-de-septiembre-de-2026 h_01M0YZYCC4RRSRWBDAKN6ECV7N=antes-del-1-de-septiembre-de-2026 retargeting-related-discrepancies=discrepancias-relacionadas-con-el-retargeting h_01HDPCGMP4Z9M3QR6QGRR7A8BM=discrepancias-relacionadas-con-el-retargeting additional-reasons-for-discrepancies=razones-adicionales-para-discrepancias h_01HDPCGMP4QJ3HYEP7EAYMHRQQ=razones-adicionales-para-discrepancias h_01HDPCGMP4MF9FBP4WDRHVZ4BR=cohort-example h_01HDPCGMP4EFMZ4FHZ8WBWW9R2=pivot-example h_01M0YZYCC5H6FBKYNEHZA91BSZ=despu%C3%A9s-del-1-de-septiembre-de-2026-1 h_01M0YZYCC5QK9A6T9KV2XDSK8P=antes-del-1-de-septiembre-de-2026-1 h_01M0YZYCC5V5N4Z3M3327W2XFT=ver-tambi%C3%A9n" />
