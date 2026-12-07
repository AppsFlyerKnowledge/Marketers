---
title: Utiliza Predictive Audiences para llegar a usuarios con alta intención
metadata:
  keywords:
    - Premium
    - Beta
    - Marketers
    - Audience Segmentation
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-neama-benhabib
    - Marketers
    - Audience Segmentation
  created_at: '2026-04-15T09:20:36Z'
  edited_at: '2026-11-09T02:12:08Z'
  id: 45762246838801
  locale: es
  section: Audiences
  section_id: 6551336428945
  url: https://support.appsflyer.com/hc/es/articles/45762246838801
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Resumen:** Predictive Audiences utiliza IA para crear audiencias de usuarios con más probabilidades de realizar una acción determinada, como una compra o una conversión. Así puedes centrar el gasto en usuarios con alta intención y maximizar el impacto de tu campaña.

<div id="about-predictive-audiences" />

## Sobre Predictive Audiences

Predictive Audiences, parte de <Anchor target="_blank" href="/marketers/es/docs/audiences-guide">Audiences</Anchor> de AppsFlyer, te ayuda a crear audiencias con IA formadas por los usuarios con más probabilidades de realizar una acción clave en uno o varios eventos objetivo, como efectuar una primera compra o repetir una conversión, durante los próximos 7 días. Utilízalo para centrar tus campañas en usuarios con alta intención y mejorar su eficiencia e impacto.

Puedes ajustar el rango de probabilidad para crear una audiencia más reducida de usuarios con mayor intención o una audiencia más amplia con mayor alcance, y luego conectar la audiencia con tus partners para activarla. Una vez creada, la audiencia se actualiza diariamente y se envía de forma automática y continua a los partners conectados.

El comportamiento de predicción que selecciones define la audiencia que crea Predictive Audiences y determina qué eventos objetivo puedes elegir. las opciones incluyen una audiencia de usuarios que son:

* Con probabilidades de realizar una compra
* Con probabilidades de realizar una primera compra
* Con probabilidades de repetir una compra
* Con probabilidades de realizar una conversión
* Con probabilidades de realizar una primera conversión
* Con probabilidades de repetir una conversión
* Con probabilidades de realizar una conversión única (usuarios con probabilidades de realizar una conversión que solo se produce una vez en su recorrido)

<div id="create-a-predictive-audience" />

## Crear una audiencia predictiva

**Para comenzar a utilizar Predictive Audiences, sigue los pasos a continuación:**

**Requisito previo:** Una suscripción a <Anchor target="_blank" href="/marketers/es/docs/audiences-guide">Audiences</Anchor> de AppsFlyer. Predictive Audiences está habilitado por cuenta. Para obtener acceso, contacta con tu CSM.

<div id="step-1-define-the-goal" />

<Accordion title="Paso 1: Definir el objetivo">

En este paso, defines lo que quieres que Predictive Audiences prediga seleccionando un comportamiento de predicción, una app y uno o varios eventos objetivo.

**Para definir el objetivo:**

1. Ve a **Engage > Audiences**.
2. En **Audiences**, haz clic en **Nueva audiencia predictiva**.
3. Ingresa un nombre para la audiencia.
4. Selecciona un comportamiento de predicción. La lista de comportamientos incluye:

| Group | Comportamiento | Descripción | Eventos objetivo disponibles |
| --- | --- | --- | --- |
| Probabilidad de compra | Con probabilidades de realizar una compra | Usuarios con probabilidades de realizar una compra | Eventos generadores de ingresos |
| Probabilidad de compra | Con probabilidades de realizar una primera compra | Usuarios con probabilidades de realizar su primera compra | Eventos generadores de ingresos |
| Probabilidad de compra | Con probabilidades de repetir la compra | Usuarios que ya han comprado y tienen probabilidades de volver a hacerlo | Eventos generadores de ingresos |
| Con probabilidades de convertir | Con probabilidades de realizar una conversión | Usuarios con probabilidades de realizar una conversión | Eventos que no generan ingresos |
| Con probabilidades de convertir | Con probabilidades de realizar una primera conversión | Usuarios con probabilidades de realizar su primera conversión | Eventos que no generan ingresos |
| Con probabilidades de convertir | Con probabilidades de volver a realizar una conversión | Usuarios que ya han realizado una conversión y tienen probabilidades de volver a hacerlo | Eventos que no generan ingresos |
| Con probabilidades de convertir | Con probabilidades de realizar una conversión única | Usuarios con probabilidades de realizar una conversión que solo se produce una vez en su recorrido | Eventos que no generan ingresos |

   **Nota: App** y **Evento objetivo** solo están disponibles después de seleccionar un comportamiento.
5. Selecciona una app. La lista muestra las 10 apps aptas con más usuarios. Para encontrar otra aplicación, utiliza la búsqueda.
6. Selecciona uno o varios eventos objetivo. La lista muestra los 10 eventos aptos principales por número de eventos, filtrados según el comportamiento que has seleccionado. Para encontrar otro evento, utiliza la búsqueda. Cuando seleccionas varios eventos, Predictive Audiences predice la probabilidad de que un usuario realice al menos uno de ellos.

   <div id="warning" />

   > ❗️ **Advertencia**
   >
   > Selecciona más de un evento objetivo solo si representan la misma acción.

7. Haz clic en **Continuar**.

</Accordion>

<div id="step-2-set-the-probability-range" />

<Accordion title="Paso 2: Configurar el rango de probabilidad">

En este paso, configuras el rango de probabilidad para equilibrar precisión y alcance. Los umbrales mínimos más altos crean audiencias más pequeñas y con mayor intención, mientras que los umbrales mínimos más bajos amplían el alcance manteniendo un alto rendimiento.

Puedes seleccionar una configuración predefinida sugerida o arrastrar los marcadores del gráfico para personalizar el rango. A medida que lo ajustas, el tamaño estimado de la audiencia se actualiza en tiempo real, ayudándote a comprender el equilibrio entre escala y probabilidad de conversión.

**Para configurar el rango de probabilidad:**

1. Elige una configuración predefinida (**Alta intención**, **Equilibrada** o **Máximo alcance**) para establecer un rango predeterminado. Recomendamos seleccionar **Equilibrada**.

**O**

2. Para personalizar el rango, arrastra los marcadores mínimo y máximo en el gráfico.

   <Image align="center" alt="Set probability range Correct version.png" src="https://files.readme.io/8dd9b6368d86e5641e99e7fe66e137b1137adf8fdf7760d597826f7c2d5be745-45796825322385.png" width="1898px" />

   El **Tamaño estimado de la audiencia** se actualiza en tiempo real según tus selecciones.

<div id="compare-audiences-optional" />

#### Comparar audiencias (opcional):

Comparar Audiences es una funcionalidad opcional que te permite comparar tu audiencia predictiva con una o más audiencias existentes. Te permite comparar el rendimiento según indicadores clave (KPIs), como el retorno de la inversión publicitaria (ROAS) y la tasa de conversión. Puedes seleccionar cualquier audiencia para comparar; sin embargo, los datos de rendimiento actualmente solo están disponibles para campañas conectadas a Facebook, TikTok, Google o Snap.

</Accordion>

<div id="step-3-connect-to-partners" />

<Accordion title="Paso 3: Conectar con partners">

En este paso, conectas la audiencia predictiva con tus partners para que pueda activarse y cargarse al momento de su creación.

**Para conectar partners y activar la audiencia:**

1. Selecciona conexiones de partners existentes o agrega una nueva conexión.

   <Image align="center" alt="Connect to partners.png" src="https://files.readme.io/3fd67bfe6d3fd760ad1569c8e0b360432f7874d152804cbef9a4925189837e0c-45796884976401.png" width="1633px" />
2. Revisa tus selecciones en el **Resumen** del lado derecho.
3. Haz clic en **Conectar y finalizar**.

Cada nueva combinación de app, eventos objetivo y comportamiento requiere un nuevo modelo de predicción, que puede tardar hasta 24 horas en crearse. Cuando el modelo está listo, Predictive Audiences activa automáticamente la audiencia con tus partners. Si ya existe un modelo que utiliza la misma combinación, Predictive Audiences crea la audiencia de inmediato.

Después de su creación, tu nueva audiencia predictiva aparecerá en la tabla **Audiences**.

</Accordion>

<div id="traits-and-limitations" />

## Características y limitaciones

| Caducado | Description |
| --- | --- |
| Disponibilidad | Se habilita por cuenta. Disponible para todos los verticales. |
| Ventana de predicción | Predice la probabilidad de que se produzca el comportamiento seleccionado en los próximos 7 días. |
| Una app por audiencia | Las audiencias predictivas multi-app no son compatibles. |
| Selección basada en elegibilidad y limitaciones de datos | Las apps y los eventos objetivo elegibles dependen del comportamiento seleccionado. Solo aparecen en los menús desplegables las apps y los eventos elegibles que cuentan con una cantidad mínima de datos (por ejemplo, 1.000 usuarios activos en los últimos 30 días). |
| Campos bloqueados | Después de crear una audiencia, no puedes cambiar su app, sus eventos objetivo ni su comportamiento. Una audiencia duplicada conserva la misma app, los mismos eventos objetivo y el mismo comportamiento. Para usar una combinación diferente, crea una nueva audiencia. |
| Protección de datos | Los datos de tu audiencia pueden procesarse para respaldar las capacidades de Audiences impulsadas por IA. Los datos de tu cuenta nunca se comparten y se utilizan únicamente para mejorar los modelos internos y las predicciones. |
| Actualización diaria | La audiencia se actualiza y se carga a los partners diariamente. |

<div data-zendesk-anchors="about-predictive-audiences=sobre-predictive-audiences h_01KP871KNVB69BFATSZYVK9SMM=sobre-predictive-audiences create-a-predictive-audience=crear-una-audiencia-predictiva h_01KP871KNVC3W8WNA9XVCFYCMA=crear-una-audiencia-predictiva h_01KP8835A2Z5QRHGJKR7BH6H1W=step-1-define-the-goal h_01M5F5SC79ESQWR8FJ7FFPCJW0=advertencia h_01KP8835A2746F64JRHCF9CVF2=step-2-set-the-probability-range compare-audiences-optional=comparar-audiencias-opcional h_01KPJJH00TMZ2NQKPDN07RW1B1=comparar-audiencias-opcional h_01KP8835A203NTEVCS3VPQDB0D=step-3-connect-to-partners traits-and-limitations=caracter%C3%ADsticas-y-limitaciones h_01KP871KNVWVAQMXYXNT6Q0D0P=caracter%C3%ADsticas-y-limitaciones" />
