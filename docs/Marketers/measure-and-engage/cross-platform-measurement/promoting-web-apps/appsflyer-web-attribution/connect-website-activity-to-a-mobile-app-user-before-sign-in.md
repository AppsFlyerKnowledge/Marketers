---
title: >-
  Vincula la actividad en el sitio web con un usuario de la aplicación móvil
  antes de que inicie sesión
deprecated: false
hidden: false
metadata:
  keywords:
    - Web Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
  created_at: '2026-11-25T18:36:33Z'
  edited_at: '2026-11-27T02:22:37Z'
  id: 53407359936401
  locale: es
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/es/articles/53407359936401
---
> **At a glance:** AppsFlyer puede vincular la actividad de una persona en el sitio web antes de iniciar sesión con esa misma persona después de que instale tu aplicación móvil e inicie sesión. Esto te ayuda a medir un recorrido web-to-app que empieza antes de saber que el usuario ha iniciado sesión.

<div id="why-this-matters" />

## Por qué es importante

Imagina que una persona llega a tu sitio web desde una campaña, consulta productos, instala tu aplicación y realiza una compra. Puede hacer clic en un enlace de instalación o salir del sitio web e instalar la aplicación más tarde sin hacer clic en ningún enlace. Tu sitio web ha registrado las visualizaciones de los productos y tu aplicación ha registrado la compra. Si parece que esas acciones corresponden a personas distintas, no puedes ver el recorrido completo desde la campaña hasta la compra.

AppsFlyer puede vincular la actividad anterior en el sitio web con la persona identificada cuando inicia sesión en la aplicación. Así puedes ver con más claridad el recorrido desde la campaña hasta la actividad en ambas plataformas, sin tener que establecer la conexión por tu cuenta.

Hay tres formas de vincular una visita web con la instalación de la aplicación:

* **Con un clic:** El visitante hace clic en un enlace de Smart Banner o Smart Script que le lleva a la aplicación. El enlace transmite la identidad del visitante del sitio web a la aplicación.
* **Sin clic:** Smart Script puede <Anchor target="_blank" href="/marketers/es/docs/set-up-smart-script-to-convert-web-visitors#impressions">registrar una impresión</Anchor> cuando el visitante ve el sitio web. Si el tracking de impresiones y la atribución view-through están habilitados, AppsFlyer puede asociar una instalación posterior de la aplicación con esa visita sin hacer clic en un enlace de instalación. La impresión utiliza el mismo enlace de Smart Script, por lo que también transmite la identidad del visitante del sitio web.
* **Desde desktop con un QR code:** El visitante escanea con su teléfono un QR code de Smart Script en el sitio web abierto en desktop. El QR code contiene el mismo enlace, por lo que transmite la identidad del visitante del sitio web a la aplicación.

<div id="before-you-start" />

## Antes de empezar

* Tu sitio web utiliza <Anchor target="_blank" href="/marketers/es/docs/integrate-appsflyer-web-sdk">AppsFlyer Web SDK</Anchor> para registrar las visitas y acciones que quieres vincular.
* Tu sitio web y tu aplicación móvil pertenecen a la misma Product Line, y la <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">atribución multiplataforma</Anchor> está configurada.
* Tu sitio web utiliza <Anchor target="_blank" href="/marketers/es/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor> o <Anchor target="_blank" href="/marketers/es/docs/set-up-smart-script-to-convert-web-visitors">Smart Script</Anchor> para los recorridos web-to-app.
* Tu aplicación envía un ID de usuario de cliente cuando la persona inicia sesión. El visitante no necesita iniciar sesión antes en el sitio web.

<div id="set-up-the-connection" />

## Configura la conexión

1. Comprueba que el Web SDK registra las acciones del sitio web que quieres incluir en el recorrido.
2. Para todos los recorridos, con o sin clic, pide a tu desarrollador web que añada la cookie de visitante de origen de Web SDK al enlace saliente de Smart Banner o Smart Script como `cookie_id`. Ninguna de las dos herramientas añade este valor automáticamente. Si usas Smart Script, añade el valor al crear el enlace para que también se incluya en la impresión y el QR code.
3. Para los recorridos de Smart Script sin clic, pide a tu desarrollador que <Anchor target="_blank" href="/marketers/es/docs/set-up-smart-script-to-convert-web-visitors#impressions">llame a la función de impresión</Anchor> y habilite la atribución view-through. Smart Script no registra impresiones solo por estar instalado.
4. Confirma que la aplicación móvil envía el ID de usuario del cliente al iniciar sesión.

<div id="what-to-expect-and-limitations" />

## Qué esperar y limitaciones

* **Momento del inicio de sesión:** AppsFlyer solo puede añadir un ID de usuario del cliente que falte en eventos anteriores de la aplicación dentro de su <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">ventana de procesamiento de enriquecimiento del CUID de 1–4 horas</Anchor>. Si la aplicación envía el ID después de que se cierre la ventana, el evento anterior de la aplicación no se actualiza con carácter retroactivo y el recorrido no puede conectarse a través de ese evento. Envía el ID de usuario del cliente en cuanto esté disponible después de iniciar sesión.
* **Ventanas de atribución móvil:** Un clic o una impresión solo puede recibir el crédito de la instalación mientras esté dentro de la <Anchor target="_blank" href="/marketers/es/docs/set-up-lookback-windows">ventana de lookback de instalación móvil</Anchor> aplicable. Si el visitante no hace clic e instala la aplicación después de que termine la ventana view-through de la impresión de Smart Script, esa impresión no puede recibir el crédito de la instalación y la ruta sin clic no conectará esta visita web con el recorrido de la aplicación. Un clic apto puede tener prioridad sobre una impresión y cambiar qué campaña recibe el crédito.
* **Impresiones en la web móvil:** La <Anchor target="_blank" href="/marketers/es/docs/set-up-smart-script-to-convert-web-visitors#impressions">atribución view-through</Anchor> de Smart Script funciona en la web móvil, pero no en ordenadores de escritorio.
* **Identidad del visitante:** La cookie del visitante del Web SDK debe incluirse en el enlace de Smart Banner o Smart Script. Si falta, AppsFlyer no puede usar ese clic o esa impresión para conectar las acciones anteriores en el sitio web con el usuario de la aplicación.

<div data-zendesk-anchors="h_01M89ZVSH8FG2BQEHZW32HW9SZ=por-qu%C3%A9-es-importante h_01M89ZVSH8GR6Y63RH8Y8511CZ=antes-de-empezar h_01M89ZVSH8Z7T92GYAXS9PD77S=configura-la-conexi%C3%B3n h_01M89ZVSH83S5WM1NQGZ6ER0HE=qu%C3%A9-esperar-y-limitaciones" />
