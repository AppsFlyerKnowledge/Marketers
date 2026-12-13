---
title: Gestión de Dev Keys
metadata:
  keywords:
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
  created_at: '2025-07-14T11:20:11Z'
  edited_at: '2026-11-17T03:59:14Z'
  id: 37139123425809
  locale: es
  section: Account security
  section_id: 6551173202065
  url: https://support.appsflyer.com/hc/es/articles/37139123425809
---
> **At a glance:** Controla y actualiza la clave de desarrollador de tu aplicación directamente desde Configuración de la aplicación. Así tendrás más flexibilidad y seguridad.

<div id="what-is-a-dev-key" />

## ¿Qué es una Dev Key?

La Developer Key (Dev Key) es un identificador único de tu aplicación que se utiliza para autenticar los datos de eventos enviados desde el SDK y las integraciones de servidor a servidor (S2S) a AppsFlyer. Es esencial para habilitar la atribución, las sesiones y la medición de eventos in-app.  
De forma predeterminada, todas las aplicaciones de tu cuenta comparten la misma Dev Key. Pero, si lo necesitas, puedes crear una Dev Key única para cada aplicación.  
Para darte más control, la página Claves de desarrollador, en la configuración de la aplicación, permite a los administradores consultar y gestionar las claves, así como actualizar o sustituir una clave existente.

<div id="where-to-find-your-dev-keys" />

## Dónde encontrar tus Dev Keys

En AppsFlyer, en el menú lateral, selecciona **Configuración** > **Configuración de la aplicación**. En la sección **Claves de desarrollador**, haz clic en **Gestionar claves de desarrollador**.

<Image align="center" alt="1.png" src="https://files.readme.io/ef105191faf37d45dae70edae3e8c2f16d13830143d06d0d8efec0a33410a53f-53090709729681.png" width="3840px" />

<div id="dev-key-management" />

## Gestión de Dev Keys

Los administradores pueden usar la página Claves de desarrollador para:

* Generar una Dev Key única para una aplicación concreta.
* Asignar una Dev Key ya en uso por otra aplicación de la cuenta.
* Usar **hasta 2 claves de desarrollador por aplicación al mismo tiempo**. Al alcanzar el límite, **+ Añadir clave de desarrollador** se deshabilita hasta que revoques una de las claves existentes.

<Image align="center" alt="2.png" src="https://files.readme.io/c62b2c6dbb53eb244e1123735ba257c90f4cea6970618f2baaf43635c9b2d30b-53090709729937.png" width="3840px" />

<div id="why-you-might-need-to-change-your-dev-key" />

### Por qué podrías necesitar cambiar tu Dev Key

Puede que quieras cambiar tu Dev Key por varios motivos:

* **Seguridad**: Si la clave ha quedado expuesta, rótala para evitar el acceso no autorizado.
* **Transferencias de cuenta**: Genera una nueva clave de desarrollador después de mover una aplicación a otra cuenta, para alinearla con la cuenta actual.
* **Granularidad**: asigna claves únicas por aplicación para simplificar la supervisión, la resolución de problemas o el control de acceso.

<div id="how-to-run-two-dev-keys-in-parallel" />

### Cómo ejecutar dos claves de desarrollador en paralelo

Puedes ejecutar dos claves de desarrollador en paralelo durante un máximo de 90 días mientras realizas la migración. Ambas claves funcionan a la vez, por lo que no perderás tráfico mientras la actualización llega a los usuarios.

<div id="important" />

> 🚧 **Importante**
>
> En cuanto generas una segunda clave, esta queda lista para recibir tráfico de inmediato, sin necesidad de activarla por separado ni de esperar. No recibirá tráfico hasta que la implementes, pero estará disponible al instante. Esto significa que, aunque generes una nueva clave antes de estar preparado y no la implementes, empezará la cuenta atrás de 90 días de la clave existente. Por eso, genera una nueva clave solo cuando estés listo para comenzar la integración.

1. En AppsFlyer, desde el menú lateral, selecciona **Configuración > Configuración de la aplicación**. En la sección **Claves de desarrollador**, haz clic en **Gestionar claves de desarrollador**.
2. Haz clic en **+ Añadir clave de desarrollador**.

   <Image align="center" alt="3.png" src="https://files.readme.io/fdcb720dc9ce03bbf395ae249e91e5c8a5716edf94b95c9f2b6a9ed8cb7b8055-53090738904337.png" width="3840px" />
3. Elige una opción:
   * **Generar una nueva clave de desarrollador:** crea una clave nueva y única para esta aplicación.
   * **Usar una clave de desarrollador existente:** asigna una clave que ya utiliza otra aplicación de tu cuenta.
4. Si quieres, asigna una etiqueta a la clave (por ejemplo, «Clave de producción de agosto de 2026»). Si omites este paso, se genera una automáticamente. Puedes cambiar la etiqueta de cualquier clave en cualquier momento, incluso si está revocada.

   <Image align="center" alt="4.png" src="https://files.readme.io/2845c359cd2cb3846e40f57bbeaa628f7aed97209414b14e393f17422fe594f8-53090709730449.png" width="3840px" />
5. Confirmar. Ambas claves están ahora **activas**. Tu clave anterior muestra de inmediato una cuenta atrás. AppsFlyer la revoca automáticamente a los 90 días, a menos que la revoques antes.
6. En el paso **Enviar al desarrollador**, haz clic en el icono de copiar para copiar la clave nueva. La clave aparece oculta en pantalla. Además, cada clave de la lista Claves de desarrollador tiene un icono de copiar.
7. Entrega la clave nueva al desarrollador para que la añada a la configuración del SDK de tu aplicación. Después, lanza la versión actualizada de la aplicación.

   <Image align="center" alt="5.png" src="https://files.readme.io/24b0a0694852a3d4d38b5053419a287109f554f3686d0aea97904000357ac37b-53090709730705.png" width="1920px" />
8. Cuando la nueva versión esté disponible y el tráfico haya migrado, vuelve a la página Claves de desarrollador y revoca la clave antigua (consulta «Revocación de una clave de desarrollador» más abajo). Este paso es manual, tiene efecto inmediato y no se puede deshacer.
9. Si no la revocas manualmente, AppsFlyer revocará automáticamente la clave antigua 90 días después de que generes la nueva.

   <Image align="center" alt="6.png" src="https://files.readme.io/709686b74f28a040b8725153d0fa072acd7ccba241209f573737500434f01466-53090738904721.png" width="3840px" /> <Image align="center" alt="7.png" src="https://files.readme.io/c16a5fa8c851d3bab57e1e57fb145550e3cf94b79c2cf6b76fa6e57c59f42af1-53090709732241.png" width="3840px" />

<div id="note" />

> 📘 **Advertencia**
>
> * Ambas claves aceptan tráfico del SDK, de servidor a servidor (S2S) y sin SDK durante todo el periodo en que funcionan en paralelo. Los usuarios que aún no hayan actualizado siguen utilizando la clave antigua con normalidad. Los usuarios con la nueva versión de la aplicación utilizan la clave nueva. Durante esta ventana no se interrumpe la recopilación de datos, ni siquiera en las integraciones S2S (API2): la clave antigua sigue siendo válida y aceptando tráfico hasta que la revoques.
> * Una clave recién generada puede tardar hasta 30 minutos en propagarse por completo. Esto no interrumpe la recopilación de datos: ambas claves ya aceptan tráfico en paralelo durante esa ventana.

<div id="revoking-a-dev-key" />

### Revocación de una clave de desarrollador

La revocación de una clave de desarrollador es **inmediata y permanente**.

<div id="important-1" />

> 🚧 **Importante**
>
> Antes de revocar la clave antigua, confirma que la nueva está recibiendo datos: comprueba si hay eventos asociados a ella en tu dashboard o en los reportes de raw data. Esta es la medida que realmente te protege frente a la pérdida de datos durante la transición. Una vez revocada una clave, no puedes deshacer la acción.

* En cuanto haces clic en **Revocar** y confirmas la acción, la clave deja de aceptar tráfico de inmediato. A partir de ese momento, AppsFlyer rechaza cualquier evento, sesión o llamada S2S que siga utilizando esa clave.
* Solo puedes revocar una clave si hay dos claves activas.
* Antes de revocarla, verás este mensaje de confirmación: *«¿Seguro que quieres revocar esta clave de desarrollador?» [Other key label] seguirá siendo la clave de desarrollador activa de esta aplicación. Esto surte efecto de inmediato y no se puede deshacer."*
* **Si revocas la clave equivocada por error:** no podrás recuperarla por tu cuenta. Contacta con soporte, que puede derivar el caso a R&D para una reactivación manual en el backend. Sin embargo, esto solo puede hacerse dentro de los 90 días posteriores a la revocación. Pasado ese plazo, AppsFlyer elimina definitivamente el valor subyacente de la clave y nadie puede restaurarlo.

<div id="auto-revocation-reverting-and-limits" />

### Revocación automática, reversión y límites

**Revocación automática a los 90 días**

* Si no revocas manualmente la clave antigua, AppsFlyer la revoca automáticamente 90 días después de que generes la nueva, no a partir de cuando la integraste o lanzaste tu aplicación.
* La revocación automática funciona exactamente igual que una revocación manual: surte efecto de inmediato, no hay periodo de gracia y se aplican las mismas reglas de reactivación durante los 90 días posteriores a la revocación.
* Si la actualización de tu aplicación no se ha distribuido por completo al llegar el día 90, las versiones que todavía usan la clave antigua dejan de reportar datos cuando AppsFlyer la revoca automáticamente.

**Ambas claves entran en funcionamiento automáticamente, sin necesidad de activarlas manualmente**

* En cuanto generas una segunda clave o asignas una clave existente como segunda clave, esta se activa y queda lista para recibir tráfico. No hay ningún paso de activación.
* La cuenta atrás de 90 días de tu clave actual comienza en cuanto generas la nueva, aunque todavía no la hayas implementado. Por eso, genera la segunda clave cuando tengas todo listo para integrarla.

**Revertir una rotación**

* Si hay algún problema con la integración de la clave nueva, revoca la clave **nueva**. Tu clave antigua vuelve a ser la única clave activa y se cancela su cuenta atrás de 90 días.
* Puedes hacerlo en cualquier momento durante los 90 días, siempre que no hayas revocado la clave antigua.
* Si ya has revocado la clave antigua, no puedes revertir la revocación por tu cuenta. Contacta con soporte dentro de los 90 días posteriores a la revocación para solicitar la reactivación.

**Nunca te quedarás sin ninguna clave operativa**

AppsFlyer nunca permite que una revocación manual, automática o iniciada mediante la API deje una aplicación sin ninguna Dev Key operativa. 

<Image align="center" alt="8.png" src="https://files.readme.io/1e9dc65d6e1ccb7c6ffe56bdc8a4439c59c563f0f03c2495c26097c46796aab0-53090709732497.png" width="3840px" />

<div id="legacy-pending-dev-keys-before-november-2-2026" />

### Dev Keys pendientes antiguas (antes del 2 de noviembre de 2026)

Antes del 2 de noviembre de 2026, una segunda Dev Key permanecía **Pending** hasta que alguien la activaba. Este estado ya no existe. Las nuevas claves de desarrollador están activas en cuanto las generas.

Si el 2 de noviembre de 2026 tenías una clave **Pending**, AppsFlyer la canceló automáticamente. Tu clave activa original no se vio afectada y sigue siendo tu clave de desarrollador principal.

Una clave cancelada deja de funcionar y ya no aparece en tu lista de claves de desarrollador. AppsFlyer conserva un registro de esa clave. Para restaurar una clave cancelada, escribe a [hello@appsflyer.com](mailto:hello@appsflyer.com). El equipo de soporte de AppsFlyer coordinará su restauración.

Para rotar una clave, sigue los pasos de [Cómo tener dos claves de desarrollador en paralelo](#cómo-ejecutar-dos-claves-de-desarrollador-en-paralelo).

<div data-zendesk-anchors="what-is-a-dev-key=qu%C3%A9-es-una-dev-key h_01K04ARS7NRB6H9JVPAZNXE36H=qu%C3%A9-es-una-dev-key where-to-find-your-dev-keys=d%C3%B3nde-encontrar-tus-dev-keys h_01K0BS18HAZ2QK2ADHEZAH5QNF=d%C3%B3nde-encontrar-tus-dev-keys dev-key-management=gesti%C3%B3n-de-dev-keys h_01K04ASZEQHRAE4AVS88NMTTC4=gesti%C3%B3n-de-dev-keys why-you-might-need-to-change-your-dev-key=por-qu%C3%A9-podr%C3%ADas-necesitar-cambiar-tu-dev-key h_01K09HM57MXQY4R3MCVB4KCV1G=por-qu%C3%A9-podr%C3%ADas-necesitar-cambiar-tu-dev-key how-to-run-two-dev-keys-in-parallel=c%C3%B3mo-ejecutar-dos-claves-de-desarrollador-en-paralelo h_01K1RUN2PAR6LKEY9F87VW0WQB=c%C3%B3mo-ejecutar-dos-claves-de-desarrollador-en-paralelo h_01K1RUN3D74VZP6XG29MC5JY7T=importante h_01K1RUN4E85WYQ7XH39ND6KZ8U=advertencia revoking-a-dev-key=revocaci%C3%B3n-de-una-clave-de-desarrollador h_01K1RUN5F96XZR8YJ40OE7LA0V=revocaci%C3%B3n-de-una-clave-de-desarrollador h_01K1RUN7H18ZBT0AL62QG9NC2X=importante-1 auto-revocation-reverting-and-limits=revocaci%C3%B3n-autom%C3%A1tica-reversi%C3%B3n-y-l%C3%ADmites h_01K1RUN6G07YAS9ZK51PF8MB1W=revocaci%C3%B3n-autom%C3%A1tica-reversi%C3%B3n-y-l%C3%ADmites h_01M59SH9GR32BNFYSTZXK6V3JM=dev-keys-pendientes-antiguas-antes-del-2-de-noviembre-de-2026" />
