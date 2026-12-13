---
title: Acerca de la validación de recibos
metadata:
  keywords:
    - Marketers
    - ROI360
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2025-12-21T14:32:24Z'
  edited_at: '2026-11-20T13:02:23Z'
  id: 42136725767569
  locale: es
  section: Purchase and subscription validation
  section_id: 42227328788241
  url: https://support.appsflyer.com/hc/es/articles/42136725767569
---
> **At a glance:** Descubre cómo la validación de recibos mide los ingresos de las compras in-app y las suscripciones y los verifica con las tiendas de aplicaciones para garantizar una medición precisa de los ingresos.

Los anunciantes pueden usar la validación de recibos para validar y medir las compras in-app y las suscripciones de Play Store y App Store.

La validación de recibos es gratuita en todos los planes.

> 📘 **Note**
>
> Te recomendamos usar nuestra solución premium de ingresos de tiendas de ROI360 para beneficiarte del cálculo de ingresos netos, la cobertura completa del funnel de suscripciones, la gestión de reembolsos y la detección y deduplicación automáticas de compras. Para más información y comparar las dos soluciones, consulta "Las dos soluciones para validar compras y suscripciones".

<div id="how-does-receipt-validation-work" />

## ¿Cómo funciona la validación de recibos?

El flujo de validación de recibos es el siguiente:

1. El usuario hace una compra in-app.
2. La tienda de aplicaciones notifica a la app que la compra se ha realizado correctamente.
3. El desarrollador de la app llama al método de validación de recibos del SDK: `validateAndLogInAppPurchase`
4. El SDK llama al servicio de validación de AppsFlyer.
5. AppsFlyer valida la compra para asegurarse de que no es fraudulenta.
6. Si la validación es correcta, AppsFlyer registra el evento de compra o de suscripción.
7. Si la validación del recibo falla, el evento se muestra en el <Anchor target="_blank" href="/marketers/es/docs/protect360-raw-data-reports#blocked-inapp-events">reporte de raw data de eventos in-app bloqueados</Anchor> (disponible para los suscriptores de Protect360) y en la <Anchor target="_blank" href="/marketers/es/docs/testing-the-sdk-integration-for-marketers#view-live-events">página de visualización de eventos en tiempo real</Anchor>, con el parámetro `af_validated` establecido en `false`.
8. El servicio de validación de AppsFlyer envía la respuesta al SDK.
9. El SDK envía a la app la respuesta de la validación del recibo (correcta o fallida).

<div id="activate-receipt-validation" />

## Activar la validación de recibos

Para activar la validación de recibos, sigue estos pasos:

1. En AppsFlyer, en el menú lateral, abre **Configuración** y, en **ROI360**, selecciona **Configuración de ingresos**.
2. Abre la pestaña **Compras y suscripciones**.
3. En **1 Elige el tipo de producto**, selecciona **Validación de recibos**.
4. Haz clic en **Guardar y continuar** para pasar a la configuración de la validación de recibos.

<div id="set-up-receipt-validation" />

## Configurar la validación de recibos

Para más información, consulta <Anchor target="_blank" href="/marketers/es/docs/set-up-receipt-validation">Configurar la validación de recibos</Anchor><Anchor target="_blank" href="/marketers/es/docs/set-up-receipt-validation#3-verificar-la-implementación-del-sdk">.</Anchor>

<div id="in-app-purchase-events-and-parameters-for-receipt-validation" />

## Eventos y parámetros de compras in-app para la validación de recibos

Todos los eventos predefinidos tienen las siguientes propiedades:

* Se procesan como eventos S2S.
* Están disponibles en los dashboards y en los reportes de raw data como eventos in-app orgánicos o no orgánicos.
* Se pueden enviar a los partners mediante postbacks.
* Se pueden usar en SKAN Conversion Studio.

**Los eventos que se registran para las compras in-app son:**

* `af_purchase` - Producción
* `af_purchase_sandbox_sdk` - Sandbox

**Eventos de suscripción:**

* `af_ars_trial_started` - Se ha iniciado una suscripción con periodo de prueba.
* `af_ars_subscriptions_started` - Se ha iniciado una suscripción de pago (sin periodo de prueba), producción
* `af_ars_sandbox_sdk` - Se ha iniciado una suscripción de prueba o de pago, sandbox

**El evento incluye los siguientes parámetros predefinidos:**

* `af_product_id`
* `af_transaction_id` (Solo para iOS)
* `af_purchase_token` (Solo para Android)
* `af_revenue` (en los eventos de sandbox, `af_sandbox_revenue`)
* `af_currency`
* `af_store` (app\_store / play\_store)
* `af_environment` (sandbox/production)
* `af_validation_type` (receipt\_validation)

**Parámetros personalizados adicionales:**

* Los parámetros personalizados adicionales que se envíen en la llamada al SDK aparecerán en el campo`custom_data` de los reportes de raw data

<div id="switch-from-roi360-store-revenue-to-receipt-validation" />

## Cambiar de los ingresos de tiendas de ROI360 a la validación de recibos

Si actualmente usas los ingresos de tiendas de ROI360 y quieres cambiar a la validación de recibos, sigue estos pasos:

1. En AppsFlyer, en el menú lateral, abre **Configuración** y, en **ROI360**, selecciona **Configuración de ingresos**.
2. En la pestaña **Compras y suscripciones**, comprueba que el **Tipo de producto** está configurado actualmente como **ROI360**.
3. Clic <Image alt="Untitled 3.png" src="https://files.readme.io/c27f864253e6749f883047b4529ad292153500db5aebd452568a6aa04407472e-34623601366033.png" width="2.07%" />.
4. Aparece un mensaje que explica las consecuencias de cambiar a la validación de recibos:
   * Se desactivarán las funciones de ROI360, como la atribución de reembolsos, la medición de las renovaciones de suscripciones y el cálculo de los ingresos netos.
   * Es posible que disminuya la precisión de los datos.
   * El conector de compras no es compatible con la validación de recibos.
   * Solo es compatible el método del SDK `validateAndLogInAppPurchase`.
5. Si es necesario, revisa la tabla comparativa haciendo clic en "**Ver comparación de productos"**.
6. Si aun así quieres continuar, haz clic en **Cambiar** para confirmar el cambio.
7. Después del cambio, el **Tipo de producto** se actualiza a **Validación de recibos** y la pantalla muestra la configuración simplificada.
8. Tendrás que volver a validar lo siguiente:
   * La **implementación del SDK** para el método validateAndLog

<div id="traits-and-limitations" />

## Características y limitaciones

| Característica | Observación |
| --- | --- |
| Tiendas compatibles | • Play Store  <br />• App Store  <br />• En cualquier otra tienda (third-party), tienes que enviar manualmente los eventos de compras in-app. |
| Apps de iOS en sandbox | En las apps de iOS en sandbox, es decir, las que no están publicadas en App Store, "Validar la clave" siempre mostrará el estado no válido |

<div data-zendesk-anchors="how-does-receipt-validation-work=c%C3%B3mo-funciona-la-validaci%C3%B3n-de-recibos h_01KD0PBEK0M2NEZJ95QXBA1H3W=c%C3%B3mo-funciona-la-validaci%C3%B3n-de-recibos enable-receipt-validation=activar-la-validaci%C3%B3n-de-recibos h_01KD0PBEK0BZNW8YP02EW0DHH4=activar-la-validaci%C3%B3n-de-recibos set-up-receipt-validation=configurar-la-validaci%C3%B3n-de-recibos h_01KD0PBEK1GZSJQPTP0P2TJMNJ=configurar-la-validaci%C3%B3n-de-recibos inapp-purchase-events-and-parameters-for-receipt-validation=eventos-y-par%C3%A1metros-de-compras-in-app-para-la-validaci%C3%B3n-de-recibos h_01KD0PBEK1DVMRXR64EMSWT75W=eventos-y-par%C3%A1metros-de-compras-in-app-para-la-validaci%C3%B3n-de-recibos switch-from-roi360-store-revenue-to-receipt-validation=cambiar-de-los-ingresos-de-tiendas-de-roi360-a-la-validaci%C3%B3n-de-recibos h_01KD0PBEK1AKE1XM2XVTCNTJ68=cambiar-de-los-ingresos-de-tiendas-de-roi360-a-la-validaci%C3%B3n-de-recibos traits-and-limitations=caracter%C3%ADsticas-y-limitaciones h_01KD0PBEK1HQKTGM7JP2KYPJAR=caracter%C3%ADsticas-y-limitaciones" />
