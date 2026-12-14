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
  edited_at: '2026-12-10T14:08:33Z'
  id: 37139123425809
  locale: es
  section: Account security
  section_id: 6551173202065
  url: https://support.appsflyer.com/hc/es/articles/37139123425809
---
> **At a glance:** Controla y actualiza la Dev Key de tu aplicación directamente en la configuración de la App. Para darte más flexibilidad y seguridad.

<div id="what-is-a-dev-key" />

## ¿Qué es una Dev Key?

La Developer Key (Dev Key) es un identificador único de tu aplicación que se utiliza para autenticar los datos de eventos enviados desde el SDK y las integraciones de servidor a servidor (S2S) a AppsFlyer. Es esencial para habilitar la Atribución, las Sesiones y la medición de eventos in-app.  
De forma predeterminada, todas las aplicaciones de tu cuenta comparten la misma Dev Key. Pero, si lo necesitas, puedes crear una Dev Key única para cada aplicación.  
Para darte un mayor control, la página de claves de desarrollo en la configuración de tu aplicación permite a los usuarios administradores ver y gestionar las claves de desarrollo, incluida la actualización o sustitución de una clave de desarrollo existente.

<div id="where-to-find-your-dev-keys" />

## Dónde encontrar tus Dev Keys

En AppsFlyer, en el menú lateral, selecciona **Configuración** > **Configuración de la aplicación**. En la sección **Claves de desarrollo**, haz clic en **Gestionar claves de desarrollo**.

<Image align="center" alt="1.png" src="https://files.readme.io/ef105191faf37d45dae70edae3e8c2f16d13830143d06d0d8efec0a33410a53f-53090709729681.png" width="3840px" />

<div id="dev-key-management" />

## Gestión de Dev Keys

Los administradores pueden usar la página de claves de desarrollo para:

* Generar una Dev Key única para una aplicación concreta.
* Asignar una Dev Key ya en uso por otra aplicación de la cuenta.
* Ejecuta hasta **2 claves de desarrollo por aplicación a la vez**. Cuando alcances el límite, **+ Add Dev Key** se desactiva hasta que revoques una de las claves existentes.

<Image align="center" alt="2.png" src="https://files.readme.io/c62b2c6dbb53eb244e1123735ba257c90f4cea6970618f2baaf43635c9b2d30b-53090709729937.png" width="3840px" />

<div id="why-you-might-need-to-change-your-dev-key" />

### Por qué podrías necesitar cambiar tu Dev Key

Puede que quieras cambiar tu Dev Key por varios motivos:

* **Seguridad**: rota la clave si ha quedado expuesta para evitar accesos no autorizados.
* **Transferencias de cuenta**: Genera una nueva clave de desarrollador después de mover una aplicación a otra cuenta, para alinearla con la cuenta actual.
* **Granularidad**: asigna claves únicas por aplicación para simplificar la supervisión, la resolución de problemas o el control de acceso.

<div id="how-to-run-two-dev-keys-in-parallel" />

### Cómo ejecutar dos Dev Keys en paralelo

Puedes ejecutar dos Dev Keys en paralelo durante un máximo de 90 días mientras migras. Ambas claves funcionan simultáneamente, para que no pierdas tráfico mientras la actualización se implementa para los usuarios.

<div id="important" />

> 🚧 **Importante**
>
> En cuanto generes una segunda clave, estará lista de inmediato para aceptar tráfico, sin ningún paso de activación aparte ni período de espera. No recibirá tráfico hasta que la implementes, pero estará lista al instante. Esto significa que, si generas una clave nueva antes de estar listo, aunque no la implementes, igualmente se inicia la cuenta atrás de 90 días de tu clave actual. Así que genera una clave nueva solo cuando estés listo para empezar la integración.

1. En AppsFlyer, en el menú lateral, selecciona **Configuración > Configuración de la aplicación**. En la sección **Claves de desarrollo**, haz clic en **Gestionar claves de desarrollo**.
2. Haz clic en **+ Add Dev Key**.

   <Image align="center" alt="3.png" src="https://files.readme.io/fdcb720dc9ce03bbf395ae249e91e5c8a5716edf94b95c9f2b6a9ed8cb7b8055-53090738904337.png" width="3840px" />
3. Elige una opción:
   * **Generar una nueva clave de desarrollo:** crea una clave nueva y única para esta aplicación.
   * **Usar una clave de desarrollo existente:** asigna una clave que ya se utiliza en otra aplicación de tu cuenta.
4. Si quieres, ponle una etiqueta a la clave (por ejemplo, «Clave de producción ago 2026»). Si omites este paso, se genera una automáticamente. Puedes cambiar una etiqueta en cualquier momento, en cualquier clave, incluidas las revocadas.

   <Image align="center" alt="4.png" src="https://files.readme.io/2845c359cd2cb3846e40f57bbeaa628f7aed97209414b14e393f17422fe594f8-53090709730449.png" width="3840px" />
5. Confirmar. Ambas claves están ahora **Activas**. Tu clave anterior muestra una cuenta atrás de inmediato, y AppsFlyer la revoca automáticamente en 90 días, salvo que la revoques antes.
6. En el paso **Enviar al desarrollador**, haz clic en el icono de copia para copiar la nueva clave. La clave aparece enmascarada en pantalla y cada clave de la lista de Dev Keys también tiene un icono de copia.
7. Entrega la nueva clave a tu desarrollador para que la añada a la configuración del SDK de tu aplicación y, después, lance la versión actualizada de la app.

   <Image align="center" alt="5.png" src="https://files.readme.io/24b0a0694852a3d4d38b5053419a287109f554f3686d0aea97904000357ac37b-53090709730705.png" width="1920px" />
8. Cuando la nueva versión esté activa y el tráfico se haya migrado, vuelve a la página de Dev Keys y revoca la clave anterior (consulta «Revocar una Dev Key» más abajo; este paso es manual, inmediato y no se puede deshacer).
9. Si no la revocas manualmente, AppsFlyer revoca automáticamente la clave anterior 90 días después de que generes la nueva.

   <Image align="center" alt="6.png" src="https://files.readme.io/709686b74f28a040b8725153d0fa072acd7ccba241209f573737500434f01466-53090738904721.png" width="3840px" /> <Image align="center" alt="7.png" src="https://files.readme.io/c16a5fa8c851d3bab57e1e57fb145550e3cf94b79c2cf6b76fa6e57c59f42af1-53090709732241.png" width="3840px" />

<div id="note" />

> 📘 **Advertencia**
>
> * Ambas claves aceptan tráfico —SDK, server-to-server (S2S) y sin SDK— durante todo el periodo en paralelo. Los usuarios que aún no hayan actualizado siguen funcionando con normalidad con la clave anterior. Los usuarios de la nueva versión de la App trabajan con la nueva clave. No hay ninguna interrupción en la recopilación de datos durante esta ventana, tampoco en las integraciones S2S (API2): tu clave anterior sigue siendo válida y continúa aceptando tráfico hasta que la revoques de verdad.
> * Una clave recién generada puede tardar hasta 30 minutos en propagarse por completo. Esto no crea ninguna interrupción en tus datos: ambas claves ya gestionan tráfico en paralelo durante esa ventana.

<div id="revoking-a-dev-key" />

### Revocar una clave de desarrollador

Revocar una clave de desarrollador es **inmediato y permanente**.

<div id="important-1" />

> 🚧 **Importante**
>
> Antes de revocar la clave anterior, confirma que la nueva clave realmente está recibiendo datos: comprueba tu Dashboard o los Reportes de raw data para ver eventos asociados a esa clave. Esta es tu verdadera protección frente a la pérdida de datos durante la transición. Una vez que revoques una clave, no hay vuelta atrás.

* En cuanto hagas clic en **Revoke** y lo confirmes, la clave deja de aceptar tráfico de inmediato. AppsFlyer rechaza cualquier evento, sesión o llamada S2S que siga usando esa clave desde ese mismo momento.
* Solo puedes revocar una clave mientras existan dos claves activas.
* Antes de revocar, verás esta confirmación: *«¿Seguro que quieres revocar esta clave de desarrollador?» [Other key label] seguirá siendo tu clave de desarrollador activa para esta app. Esto surte efecto de inmediato y no se puede deshacer.»*
* **Si revocas por error la clave equivocada:** no hay ninguna opción de autoservicio para recuperarla. Ponte en contacto con soporte, que puede escalar el caso a I&D para una reactivación manual en el backend. Sin embargo, esto solo puede hacerse dentro de los 90 días posteriores a la revocación. Después de esa ventana, AppsFlyer elimina de forma permanente el valor subyacente de la clave y nadie puede restaurarlo.

<div id="auto-revocation-reverting-and-limits" />

### Revocación automática, reversión y límites

**Revocación automática a los 90 días**

* Si no revocas manualmente la clave anterior, AppsFlyer la revoca automáticamente 90 días después del momento en que generaste la nueva clave —no desde cuando la integraste o lanzaste tu App.
* La revocación automática funciona exactamente igual que una revocación manual: es inmediata, no tiene periodo de gracia y se aplican las mismas reglas de reactivación durante 90 días después de la revocación.
* Si la actualización de tu aplicación no se ha desplegado por completo antes del día 90, las versiones de la aplicación que aún usan la clave antigua dejarán de reportar datos cuando AppsFlyer la revoque automáticamente.

**Ambas claves se activan automáticamente, sin ningún paso de activación manual**

* En el momento en que generes una segunda clave o asignes una clave existente como segunda clave, estará activa y lista para aceptar tráfico. No hay ningún paso de activación.
* La cuenta atrás de 90 días de tu clave actual empieza en el momento en que generas la nueva clave, aunque todavía no la hayas implementado. Por eso, genera la segunda clave cuando estés listo para integrarla.

**Revertir una rotación**

* Si algo va mal con la integración de tu nueva clave, revoca la clave **nueva**. Tu clave antigua vuelve a ser tu única clave activa y se borra su cuenta atrás de 90 días.
* Puedes hacerlo en cualquier momento durante la ventana de 90 días, siempre que no hayas revocado la clave antigua.
* Si ya has revocado la clave antigua, no puedes revertirla por tu cuenta. Contacta con soporte en los 90 días posteriores a la revocación para solicitar la reactivación.

**Nunca puedes quedarte sin ninguna clave en funcionamiento**

AppsFlyer nunca permite que una revocación manual, automática o activada por API deje una aplicación sin una Dev Key operativa. 

<Image align="center" alt="8.png" src="https://files.readme.io/1e9dc65d6e1ccb7c6ffe56bdc8a4439c59c563f0f03c2495c26097c46796aab0-53090709732497.png" width="3840px" />

<div id="legacy-pending-dev-keys-before-november-2-2026" />

### Claves de desarrollo pendientes heredadas (antes del 2 de noviembre de 2026)

Antes del 2 de noviembre de 2026, una segunda clave de desarrollo permanecía **pendiente** hasta que alguien la activaba. Este estado ya no existe. Las nuevas claves de desarrollo están activas en cuanto las generas.

Si tenías una clave **pendiente** el 2 de noviembre de 2026, AppsFlyer la canceló automáticamente. Tu clave activa original no se vio afectada y sigue siendo tu clave de desarrollo principal.

Una clave cancelada deja de funcionar y ya no aparece en tu lista de Dev Keys. AppsFlyer conserva su registro. Para restaurar una clave cancelada, ponte en contacto con [hello@appsflyer.com](mailto:hello@appsflyer.com), y el soporte de AppsFlyer coordinará su restauración.

Para rotar una clave, sigue los pasos de [Cómo ejecutar dos claves de desarrollo en paralelo](#cómo-ejecutar-dos-dev-keys-en-paralelo).

<div data-zendesk-anchors="what-is-a-dev-key=qu%C3%A9-es-una-dev-key h_01K04ARS7NRB6H9JVPAZNXE36H=qu%C3%A9-es-una-dev-key where-to-find-your-dev-keys=d%C3%B3nde-encontrar-tus-dev-keys h_01K0BS18HAZ2QK2ADHEZAH5QNF=d%C3%B3nde-encontrar-tus-dev-keys dev-key-management=gesti%C3%B3n-de-dev-keys h_01K04ASZEQHRAE4AVS88NMTTC4=gesti%C3%B3n-de-dev-keys why-you-might-need-to-change-your-dev-key=por-qu%C3%A9-podr%C3%ADas-necesitar-cambiar-tu-dev-key h_01K09HM57MXQY4R3MCVB4KCV1G=por-qu%C3%A9-podr%C3%ADas-necesitar-cambiar-tu-dev-key how-to-run-two-dev-keys-in-parallel=c%C3%B3mo-ejecutar-dos-dev-keys-en-paralelo h_01K1RUN2PAR6LKEY9F87VW0WQB=c%C3%B3mo-ejecutar-dos-dev-keys-en-paralelo h_01K1RUN3D74VZP6XG29MC5JY7T=importante h_01K1RUN4E85WYQ7XH39ND6KZ8U=advertencia revoking-a-dev-key=revocar-una-clave-de-desarrollador h_01K1RUN5F96XZR8YJ40OE7LA0V=revocar-una-clave-de-desarrollador h_01K1RUN7H18ZBT0AL62QG9NC2X=importante-1 auto-revocation-reverting-and-limits=revocaci%C3%B3n-autom%C3%A1tica-reversi%C3%B3n-y-l%C3%ADmites h_01K1RUN6G07YAS9ZK51PF8MB1W=revocaci%C3%B3n-autom%C3%A1tica-reversi%C3%B3n-y-l%C3%ADmites h_01M59SH9GR32BNFYSTZXK6V3JM=claves-de-desarrollo-pendientes-heredadas-antes-del-2-de-noviembre-de-2026" />
