---
title: Multiplataforma en My Dashboards
deprecated: false
hidden: false
metadata:
  keywords:
    - Marketers
    - Cross-Platform Measurement
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shani-elkabetz
    - Marketers
    - Cross-Platform Measurement
  created_at: '2026-12-08T08:41:03Z'
  edited_at: '2026-12-10T14:37:54Z'
  id: 53843826261393
  locale: es
  section: Overview
  section_id: 15323084579345
  url: https://support.appsflyer.com/hc/es/articles/53843826261393
---
> **Resumen:** Mide la actividad de tus clientes en móvil, web, CTV, PC y consola con My Dashboards y descubre cómo pasan de una plataforma a otra. Usa esta guía para configurar la medición multiplataforma, leer el dashboard multiplataforma y crear el widget Recorridos.

<div id="about-cross-platform-in-my-dashboards" />

## Acerca de multiplataforma en My Dashboards

La medición multiplataforma de My Dashboards conecta la actividad de un cliente en móvil, web, CTV, PC y consola. AppsFlyer utiliza el Customer User ID (CUID) para reconocer al mismo cliente en cada plataforma. Ves el recorrido completo, desde el primer engagement con un anuncio hasta las acciones posteriores del cliente, y atribuyes los resultados a la campaña que lo atrajo.

Tradicionalmente, la atribución se ha centrado en los dispositivos. Asocia los eventos y las conversiones a dispositivos individuales. Con el modelo multiplataforma, la atribución se basa en el usuario. AppsFlyer unifica las interacciones de un cliente entre dispositivos y plataformas mediante un único identificador: el CUID. Así obtienes una visión más clara del recorrido del usuario, una atribución más precisa y decisiones de marketing mejor fundamentadas.

Como AppsFlyer mide a nivel de usuario, también suma los ingresos de todas las plataformas para obtener el LTV completo del usuario. Puedes comparar tu coste de adquisición con el valor total de un cliente, no solo con los ingresos de la plataforma en la que lo adquiriste.

Los datos multiplataforma requieren una línea de productos y la activación de la atribución multiplataforma. Consulta [Configurar la medición multiplataforma](#configurar-la-medición-multiplataforma).

<div id="how-cross-platform-measurement-works" />

## Cómo funciona la medición multiplataforma

Estos conceptos se aplican a todos los widgets multiplataforma de My Dashboards.

| Concepto | Descripción |
| --- | --- |
| Línea de producto | Un grupo de aplicaciones específicas de cada plataforma que pertenecen a una misma marca. AppsFlyer calcula todos los datos multiplataforma dentro de una línea de productos. |
| CUID | El Customer User ID que AppsFlyer utiliza para conectar eventos del mismo cliente entre plataformas. Las adquisiciones de usuarios y las activaciones de plataforma solo cuentan los CUID distintos. Otras métricas multiplataforma que reportan usuarios únicos usan el CUID cuando está disponible. Si falta el CUID, utilizan el ID de AppsFlyer. |
| Fecha de adquisición | La fecha de la primera adquisición del cliente en la línea de productos, en cualquier plataforma. En las vistas multiplataforma, las cohortes se basan en esta fecha. |
| Fuente de atribución | La fuente de medios de la primera adquisición del cliente en la línea de productos, en cualquier plataforma. Puede ser pagada u orgánica. AppsFlyer atribuye a esta fuente todos los eventos posteriores del mismo CUID en la línea de productos. |
| LTV completo del usuario | La suma, para cada usuario, de los ingresos de todos los eventos en todas las plataformas de la línea de productos, incluidas las aplicaciones móviles, la web, los PC y las consolas. Consulta [LTV completo del usuario en todas las plataformas](#ltv-completo-del-usuario-en-todas-las-plataformas). |
| Ventana de restauración de inactividad | El periodo de inactividad tras el cual AppsFlyer considera que un cliente que vuelve ha sido adquirido de nuevo. Si has activado re-engagement, AppsFlyer considera que el cliente vuelve a interactuar en lugar de considerarlo adquirido de nuevo. Puedes establecer la ventana entre 14 y 390 días. El valor predeterminado es de 90 días. |

<div id="complete-user-ltv-across-platforms" />

## LTV completo del usuario en todas las plataformas

La medición multiplataforma calcula el LTV por usuario. AppsFlyer suma todos los eventos de ingresos de todas las plataformas de la línea de productos, incluidas las aplicaciones móviles, la web, los PC y las consolas. El resultado es el LTV completo del usuario en todas las plataformas.

Usa el LTV completo para entender la economía unitaria de tu negocio. Compara tu costo de adquisición de clientes (CAC) con el valor total de cada cliente, no solo con los ingresos generados en la plataforma en la que lo adquiriste.

Por ejemplo, un cliente instala tu aplicación móvil después de ver un anuncio de Meta, hace una compra en la aplicación y más tarde se suscribe en tu sitio web. La medición multiplataforma suma ambos eventos de ingresos al LTV del mismo usuario. En la vista «Adquisición de usuarios», AppsFlyer atribuye el total a la fuente de medios que adquirió al usuario.

<div id="why-numbers-differ-from-platform-level-dashboards" />

## Por qué las cifras difieren de las de los dashboards por plataforma

Los widgets multiplataforma realizan la medición a nivel de usuario mediante el CUID. Los dashboards por plataforma cuentan las instalaciones y las plataformas como usuarios independientes. Por eso, las cifras de ambos tipos de dashboards pueden ser diferentes.

Por ejemplo, un cliente interactúa con tu marca tanto en tu aplicación móvil como en tu sitio web:

| Panel de Control | Cómo AppsFlyer contabiliza al cliente |
| --- | --- |
| Por plataforma | Un usuario en la aplicación móvil y otro en la web. |
| Multiplataforma | Un usuario con dos plataformas activadas. |

Los dos tipos de dashboards también se diferencian en lo siguiente:

| Diferencia | Dashboards por plataforma | Widgets multiplataforma |
| --- | --- | --- |
| Unidad contabilizada | Instalaciones o plataformas | Usuarios identificados por CUID |
| Usuarios en varias plataformas | Se contabiliza una vez por plataforma | Se contabiliza una sola vez |
| Característica | Ingresos en una plataforma | Ingresos de todas las plataformas |
| Eventos sin CUID | Incluidos | Depende de la métrica. Consulta la descripción del CUID en [Cómo funciona la medición multiplataforma](#cómo-funciona-la-medición-multiplataforma). |

Para conocer las diferencias en la lógica y la fecha de atribución, consulta <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">Atribución multiplataforma basada en el usuario</Anchor>.

<div id="set-up-cross-platform-measurement" />

## Configurar la medición multiplataforma

Antes de poder ver datos multiplataforma en My Dashboards, completa lo siguiente en AppsFlyer y en el código de tu aplicación.

**Para configurar la medición multiplataforma:**

1. En AppsFlyer, asigna tus aplicaciones a una línea de productos. Consulta <Anchor target="_blank" href="/marketers/es/docs/product-line-group-apps-for-cross-platform-attribution#cómo-configurar-una-product-line">Línea de productos: agrupa aplicaciones para la atribución multiplataforma</Anchor>.
2. Activa la atribución multiplataforma.
3. Para medir el re-engagement en distintas plataformas, activa la atribución de re-engagement multiplataforma. Consulta <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-re-engagement-attribution">Atribución de re-engagement multiplataforma</Anchor>.
4. Configura la ventana de restablecimiento de la inactividad entre 14 y 390 días. El valor predeterminado es de 90 días.
5. Configura el SDK de AppsFlyer en tus aplicaciones para enviar eventos con el CUID. También puedes enviar CUIDs mediante una integración de servidor a servidor (S2S). Para obtener instrucciones para desarrolladores, consulta <Anchor target="_blank" href="https://dev.appsflyer.com/hc/docs/set-customer-user-id">Configurar ID de usuario de cliente</Anchor>. Para conocer los requisitos del SDK, consulta <Anchor target="_blank" href="/marketers/es/docs/beta-user-based-cross-platform-attribution">Atribución multiplataforma basada en el usuario</Anchor>.

<div id="view-cross-platform-data-in-my-dashboards" />

## Ver datos multiplataforma en My Dashboards

**Para ver los datos multiplataforma:**

1. En AppsFlyer, ve a **My Dashboards**.
2. Selecciona la plantilla **Multiplataforma** o crea un dashboard personalizado.
3. En la barra superior, selecciona la **Línea de productos**, el **Tipo de vista**, el **Intervalo de fechas** y los demás filtros que necesites.

<div id="note" />

> 📘 **Advertencia**
>
> Cuando añadas una métrica a un dashboard, selecciona un método de atribución multiplataforma. La métrica refleja entonces la atribución basada en el usuario en lugar de la atribución basada en el dispositivo.

<div id="note-1" />

> 📘 **Advertencia**
>
> Los datos están disponibles desde el 1 de noviembre de 2025 o desde la fecha en que crees tu línea de productos y actives la atribución multiplataforma.

<div id="view-types" />

### Tipo de cohorte

Los dashboards multiplataforma admiten los siguientes tipos de vista:

| Tipo de vista | Lo que muestra |
| --- | --- |
| Unificado | Datos atribuidos a la fuente de medios del último contacto que atrajo al cliente, según las reglas de doble atribución de AppsFlyer. Incluye la adquisición de usuarios y el re-engagement. |
| Adquisición de usuarios | Datos atribuidos a la fuente de medios de adquisición de usuarios, incluida la LTV generada durante las ventanas de re-engagement. En las vistas multiplataforma, la fecha de atribución es la de la primera adquisición del cliente entre todas las plataformas. |

<div id="cross-platform-dimensions" />

### Dimensiones multiplataforma

Todas las métricas de My Dashboards pueden utilizarse con la atribución multiplataforma. Las siguientes dimensiones solo se aplican a la atribución multiplataforma:

| Dimensión | Descripción |
| --- | --- |
| Plataforma | La plataforma en la que se ejecuta la aplicación, como Android, iOS, Samsung, LG o Roku. |
| Grupo de plataforma | Un grupo de plataformas. Por ejemplo, el grupo de plataformas móviles incluye Android e iOS. El grupo de plataformas CTV incluye Roku, Samsung, LG y otros. Consulta la <Anchor target="_blank" href="/marketers/es/docs/ctv-pc-and-console-platform-attribution-concepts#plataformas-compatibles">lista completa de dispositivos CTV y de juegos compatibles</Anchor>. |
| Línea de producto | Un grupo de aplicaciones específicas de cada plataforma que pertenecen a una misma marca. Consulta <Anchor target="_blank" href="/marketers/es/docs/product-line-group-apps-for-cross-platform-attribution">Product Line: Group apps for cross-platform attribution</Anchor>. |

<div id="widgets-in-the-cross-platform-template" />

### Widgets de la plantilla multiplataforma

La plantilla multiplataforma incluye los siguientes widgets de forma predeterminada. Puedes añadir, modificar o eliminar widgets. Para consultar las definiciones completas de las métricas, ve a la tabla Métricas de <Anchor target="_blank" href="/marketers/es/docs/my-dashboards">My Dashboards</Anchor>.

| Widget | Lo que muestra |
| --- | --- |
| Adquisiciones de usuarios | El número de CUID distintos cuya primera adquisición se produjo dentro del intervalo de fechas seleccionado, sin duplicados entre plataformas. |
| Activaciones de plataforma | El número total de nuevos grupos de plataformas cuya atribución multiplataforma se produjo durante el intervalo de fechas seleccionado, sumado para todos los usuarios. Para cada CUID, AppsFlyer cuenta cada grupo de plataformas una sola vez como máximo. |
| ROAS del día 30 | Retorno del gasto en anuncios, medido 30 días después de la fecha de atribución del usuario. |
| Ingresos totales del día 30 | Ingresos totales generados durante los 30 días posteriores a la fecha de atribución. |
| ARPU del día 30 | Ingresos medios por usuario durante los 30 días posteriores a la fecha de atribución. |
| Costo | Gasto publicitario total atribuido a la adquisición de usuarios durante el intervalo de fechas seleccionado. |
| Adquisición de usuarios por grupo de plataformas | El número total de nuevos usuarios adquiridos en el rango de atribución seleccionado, por grupo de plataformas. |
| Ingresos totales del día 30 por grupo de plataformas | Ingresos totales del día 30 registrados en el rango de atribución seleccionado, por grupo de plataformas. |
| Activaciones de plataformas por grupo de plataformas | El número total de nuevos grupos de plataformas activados, sumado para todos los usuarios, por grupo de plataformas. |
| Adquisición de usuarios por aplicación y fuente | El número total de nuevos usuarios adquiridos en el rango de atribución seleccionado, por aplicación y fuente (orgánica y no orgánica). |
| Reenganches | El número total de conversiones aptas de re-engagement multiplataforma, atribuidas a la fuente de medios que hizo volver a un usuario existente a través de distintas plataformas, durante el intervalo de fechas seleccionado. |

<div id="note-2" />

> 📘 **Advertencia**
>
> Cuando la atribución de re-engagement multiplataforma está activada, los resultados del dashboard pueden reflejar tanto la fuente de adquisición original como la fuente de medios a la que se atribuye el re-engagement multiplataforma. Esto depende de la métrica, el widget y el contexto de atribución seleccionados.

<div id="web-attribution-in-the-cross-platform-dashboard" />

### Atribución web en el dashboard multiplataforma

Las sesiones y los eventos web se incluyen en el dashboard multiplataforma cuando tu aplicación web forma parte de una línea de productos que tiene activada la atribución multiplataforma. AppsFlyer vincula la actividad web con la actividad en dispositivos móviles, CTV, PC y consolas mediante el CUID. Puedes ver el recorrido completo del usuario en lugar de la visita web de forma aislada.

Ten en cuenta lo siguiente al analizar los datos web en este dashboard:

* **El CUID impulsa las métricas a nivel de usuario.** Si los eventos in-app de la web no incluyen un CUID, AppsFlyer no contabiliza esa actividad en las adquisiciones de usuarios ni en las activaciones de plataforma. Las métricas de ingresos y eventos siguen apareciendo aunque no haya un CUID.
* **Los eventos anteriores a un evento de adquisición de usuarios personalizado se excluyen de las cohortes.** Si configuras un evento de adquisición de usuarios personalizado en lugar de la primera visita predeterminada, los eventos web anteriores a ese evento se clasifican como `PRE_USER_ACQUISITION`. AppsFlyer los excluye de las métricas de cohortes porque estas se basan en la fecha de adquisición.
* **Los resultados pueden diferir de los del informe independiente de atribución web.** Cuando AppsFlyer integra la actividad web en la visión global multiplataforma, la atribución puede cambiar con respecto al <Anchor target="_blank" href="/marketers/es/docs/export-web-performance-measurement-report-data-from-data-locker">informe de atribución web</Anchor>.
* **Comprueba el método de atribución de cada métrica.** Las métricas etiquetadas como **Classic** reflejan la atribución a nivel de dispositivo o de plataforma, no la visión multiplataforma (basada en CUID). Selecciona **Cross-platform** para ver los datos web integrados en el recorrido unificado del usuario.

<div id="cross-platform-capabilities-in-my-dashboards" />

## Funcionalidades multiplataforma de My Dashboards

My Dashboards ofrece las siguientes funcionalidades multiplataforma:

| Capacidad | A qué pregunta responde | Dónde encontrarlo |
| --- | --- | --- |
| Plantilla multiplataforma | ¿Qué performance tienen las campañas en todas las plataformas de la línea de producto? | Crea un dashboard a partir de la plantilla **Cross-platform**. |
| Comparación de plataformas | ¿Cómo se compara el performance entre móvil, web, CTV, PC y consola? | Agrupa los widgets por **plataforma** y compáralas en paralelo. |
| Medición del re-engagement | ¿Qué campañas hacen que los clientes vuelvan e impulsan las conversiones en otras plataformas? | Disponible cuando la atribución de re-engagement multiplataforma está activada. |
| Widget de recorridos | ¿De dónde vienen los clientes y a qué plataformas se dirigen después? | Consulta el [widget de recorridos](#widget-de-recorridos). |

<div id="journeys-widget" />

## Widget de recorridos

<div id="about-the-journeys-widget" />

### Acerca del widget de recorridos

El widget de recorridos muestra los recorridos que siguen los clientes después de adquirirlos en tu línea de productos. El recorrido empieza en la fuente de medios que dio lugar a la adquisición. Continúa en la plataforma en la que adquiriste al cliente. Después, muestra hasta tres cambios de plataforma posteriores a la adquisición.

Por ejemplo, un recorrido puede ser: Google Ads, después Móvil (adquisición), luego CTV, luego PC y después Consola.

Usa el widget para ver:

* Qué fuentes de medios atraen a clientes que permanecen en una plataforma y cuáles atraen a clientes que pasan a otras plataformas.
* A qué plataformas pasan los clientes después de la adquisición.
* Dónde se producen las mayores pérdidas entre pasos.
* Cuántos ingresos fluyen por cada plataforma y recorrido.

<div id="before-you-start" />

### Antes de empezar

El widget de recorridos tiene los siguientes requisitos:

| Requisito | Detalles |
| --- | --- |
| Línea de producto | El widget está disponible para las cuentas que tienen una línea de productos. |
| Atribución multiplataforma | El widget está disponible en los dashboards que usan la atribución multiplataforma. Consulta [Configurar la medición multiplataforma](#configurar-la-medición-multiplataforma). |
| Tipo de vista Unified | El widget solo es compatible con el tipo de vista Unified. |
| CUID | Solo se incluyen los clientes con un CUID. |

<div id="add-a-journeys-widget-to-your-dashboard" />

### Agrega un widget de recorridos a tu dashboard

**Para agregar el widget de recorridos:**

1. En AppsFlyer, ve a **My Dashboards**.
2. Abre un dashboard o crea uno nuevo.
3. Selecciona **Línea de productos** y establece **Tipo de vista** en **Unified**.
4. En la barra de herramientas, haz clic en + y selecciona **recorridos**. Se abre la configuración del widget con la pestaña **recorridos** seleccionada.
5. En **Métricas**, haz clic en **Nueva métrica** y selecciona **Adquisición de usuarios** o **Ingresos totales**.
6. Opcional: En **Filtros**, haz clic en + y filtra por fuente de medios.
7. Opcional: Introduce un nombre en **Pon nombre a tu widget**. Si lo dejas en blanco, el widget recibe el nombre de la métrica y la agrupación, por ejemplo, «Adquisición de usuarios por fuente de medios».
8. Haz clic en **Guardar**.

<div id="metrics-and-the-revenue-split" />

### Métricas y desglose de ingresos

Cada widget de recorridos muestra una métrica. Seleccionas la métrica al añadir el widget.

| Métrica | Lo que muestra | Unidad en el gráfico y en los 5 recorridos principales |
| --- | --- | --- |
| La adquisición de usuarios | Cómo pasan de una plataforma a otra los clientes adquiridos, por fuente de medios. | Número de usuarios por ruta |
| Ingresos totales | Cuántos ingresos genera cada ruta. | Suma de los ingresos por ruta, en USD |

En **Ingresos totales**, AppsFlyer contabiliza los ingresos registrados en todas las plataformas durante los primeros 90 días tras la adquisición de cada cliente. Incluye los eventos de ingresos de todas las plataformas, incluidas las aplicaciones móviles, la web, los PC y las consolas. Un cliente adquirido hace cinco días solo tiene cinco días de ingresos hasta ahora.

Con **Adquisición de usuarios**, también puedes activar **Separar usuarios con y sin ingresos**. Esta opción separa a los clientes que han generado ingresos de los que no. Cada nodo de plataforma se divide en dos. Un nodo tiene un rombo verde (◆) cuando los clientes de ese paso han pagado en esa plataforma, y la leyenda añade **Usuarios con ingresos**. Por ejemplo, si un cliente se adquiere en Web y solo paga en Móvil, el rombo aparece en el paso de Móvil, pero no en el de Web.

<div id="widget-settings" />

### Configuración de widgets

El widget de recorridos tiene las siguientes opciones:

| Configuración | Detalles |
| --- | --- |
| Métricas | Una métrica por widget: **Adquisición de usuarios** o **Ingresos totales**. |
| Método de atribución | Muestra **Cross Platform** debajo de la métrica. |
| Agrupar por | Fijado en la fuente de medios. No puedes cambiarlo. |
| Filtros | Fuente de los medios. |
| Línea de producto | La línea de producto que selecciones. |
| Tipo de vista | Unificado. |
| Rango de fechas | Según la fecha de adquisición del cliente. Puedes seleccionar hasta 90 días. |
| Apps | El widget siempre incluye todas las aplicaciones de la línea de producto. No puedes seleccionar aplicaciones concretas. |
| Nombra tu widget | Opcional: |
| Top 5 recorridos | Después de guardar el widget, haz clic en **Top 5 recorridos** debajo del gráfico para abrir o cerrar la lista de los cinco recorridos principales. Consulta [Top 5 recorridos](#top-5-recorridos). |

<div id="read-the-chart" />

### Cómo leer el gráfico

El gráfico se lee de izquierda a derecha. Cada columna representa un paso del recorrido.

| Columna | Lo que muestra |
| --- | --- |
| **Fuente de medios** | La fuente de medios que dio lugar a la adquisición. Los clientes sin fuente de medios aparecen como **orgánico**. |
| **Grupo de plataformas de adquisición de usuarios** | El grupo de plataformas en el que adquiriste al cliente. |
| **1. er cambio de plataforma**, **2.º cambio de plataforma**, **3. er cambio de plataforma** | Los siguientes grupos de plataformas que utilizó el cliente después de la adquisición, por orden. |

Los nodos representan las fuentes de medios y los grupos de plataformas. Las conexiones entre nodos muestran cuántos clientes (o cuántos ingresos) pasaron de un nodo al siguiente. Cuanto más ancha es la conexión, mayor es el volumen.

**Fuentes de medios.** El gráfico muestra las adquisiciones orgánicas y las cinco principales fuentes de medios. AppsFlyer agrupa todas las demás fuentes de medios como **Others**.

**Plataformas.** El gráfico agrupa las plataformas en las siguientes categorías. Cada categoría tiene su propio color en la leyenda.

| Grupo de plataforma | Descripción |
| --- | --- |
| Móvil | Aplicaciones móviles. |
| CTV | Aplicaciones de TV conectada. |
| Consola | Aplicaciones de consola. |
| PC | Aplicaciones de PC. |
| Web | Web. |
| Otro | Cualquier plataforma que no pertenezca a los grupos anteriores. |

**Cambios de plataforma.** Se produce un cambio de plataforma cuando el cliente pasa a una plataforma diferente. La actividad consecutiva en una misma plataforma no cuenta como cambio.

Para interpretar un recorrido, sigue las etiquetas de izquierda a derecha. Por ejemplo, Google Ads → Web → CTV significa que Google Ads llevó a esos clientes a tu sitio web. La siguiente plataforma registrada para esos clientes fue CTV.

<div id="hover-to-see-details" />

### Pasa el cursor para ver los detalles

Pasa el cursor sobre una conexión para resaltarla y ver sus detalles. AppsFlyer resalta la conexión y los dos nodos que une, y atenúa el resto del gráfico.

El cuadro de detalles indica los dos pasos que une la conexión, por ejemplo, Fuente de medios → Grupo de plataformas de adquisición de usuarios. A continuación, muestra los dos nodos. Cada nodo muestra su valor y el porcentaje que representa del total de su columna. Por ejemplo, si pasas el cursor sobre la conexión entre orgánico y CTV, el cuadro muestra ambos nodos con sus valores y porcentajes.

<div id="top-5-journeys" />

### Top 5 recorridos

El panel **Top 5 journeys** muestra los cinco recorridos con mayor volumen del gráfico. Úsalo para ver un resumen de los recorridos con más volumen sin tener que seguirlos por el diagrama.

Para abrir o cerrar el panel, haz clic en **Top 5 journeys** debajo del gráfico.

Cada fila corresponde a un recorrido, ordenado de mayor a menor:

| Columna | Lo que muestra |
| --- | --- |
| Ruta | El recorrido: la fuente de medios, seguida de cada grupo de plataformas que usa el cliente, en orden. |
| Usuarios | En **Adquisición de usuarios**: el número de usuarios que siguieron el recorrido. |
| Ingresos | En **Ingresos totales**: los ingresos del recorrido, en USD. |
| Compartir | El porcentaje de usuarios o ingresos que representa el recorrido respecto al total de todos los recorridos del gráfico. |

Por ejemplo, la primera fila muestra **network\_b\_int → CTV**, **$130** y **15,6%**. Los clientes adquiridos en CTV a través de network\_b\_int generaron $130 a lo largo de este recorrido. Eso representa el 15,6% de los ingresos de todos los recorridos del gráfico.

<div id="note-3" />

> 📘 **Advertencia**
>
> AppsFlyer calcula la participación respecto a todos los recorridos del gráfico, no solo a los cinco del panel. Los cinco porcentajes no suman el 100%.

<div id="use-cases" />

### Casos de uso

Usa el widget Recorridos para responder a preguntas como estas:

**¿Qué recorridos son los más importantes?** Abre **Top 5 journeys** para ver los recorridos con más volumen y qué porcentaje del total de usuarios o ingresos representa cada uno. Compara el panel en **Adquisición de usuarios** y en **Ingresos totales**. Así podrás comprobar si los recorridos con más usuarios son también los que generan más ingresos.

**¿Qué fuentes de medios atraen a clientes que utilizan más de una plataforma?** Selecciona **Adquisición de usuarios** y compara qué proporción del flujo de cada fuente de medios continúa más allá de la plataforma de adquisición.

**¿A dónde van los clientes después de instalar la aplicación?** Sigue los flujos desde la plataforma de adquisición. Un flujo amplio hacia CTV o la web muestra dónde amplían su actividad los clientes. Una línea más fina indica que menos clientes han dado ese salto.

**¿Qué recorridos generan ingresos?** En **Adquisición de usuarios**, activa **Separar usuarios con y sin ingresos** para ver qué recorridos generan ingresos. Después, cambia a **Ingresos totales** para ver cuánto aporta cada recorrido. Un rombo verde (◆) marca un paso en el que los clientes pagaron en esa plataforma.

**¿Qué fuentes atraen únicamente a clientes que usan una sola plataforma?** Busca fuentes de medios cuyo flujo termine en la plataforma de adquisición.

**¿Cómo se comparan las fuentes de pago con el tráfico orgánico?** Compara el flujo **orgánico** con el de las fuentes de medios de pago. Así puedes ver si las campañas de pago generan un comportamiento diferente entre plataformas.

<div id="how-journeys-are-built" />

### Cómo se construyen los recorridos

AppsFlyer construye los recorridos según estas reglas:

* Un recorrido empieza con la conversión de adquisición de usuarios más reciente del cliente en la línea de productos.
* Solo se incluyen los eventos con atribución primaria. Así se evita que las conversiones de retargeting interrumpan un recorrido antes de tiempo.
* Solo se incluyen los eventos posteriores a la adquisición.
* Un recorrido se reinicia cuando el cliente permanece inactivo durante más tiempo que la ventana de restauración por inactividad configurada para la línea de productos y se produce una nueva conversión de adquisición de usuarios. El recorrido anterior no se incorpora al nuevo.
* Se excluyen los usuarios de prueba y de QA.
* La fuente de medios y la plataforma de adquisición se determinan según la fecha de adquisición. Todos los pasos posteriores se determinan según la fecha de cada evento.

<div id="traits-and-limitations" />

## Rasgos y limitaciones

<table><thead><tr><th>Caducado</th><th>Descripción</th></tr></thead><tbody><tr><td colspan="2"><strong>Datos multiplataforma</strong></td></tr><tr><td>Línea de producto</td><td>Los datos multiplataforma requieren una línea de productos y la activación de la atribución multiplataforma.</td></tr><tr><td>Disponibilidad de datos</td><td>Los datos están disponibles desde el 1 de noviembre de 2025 o desde la fecha en que crees tu línea de productos y actives la atribución multiplataforma.</td></tr><tr><td>Actualización de los datos</td><td>Los datos se actualizan diariamente. Los datos nuevos pueden tardar hasta ocho horas en aparecer después de la medianoche UTC.</td></tr><tr><td>Agregación de cohortes</td><td>La agregación de cohortes se limita a datos diarios.</td></tr><tr><td>Retargeting y re-engagement</td><td>A partir del 1 de mayo de 2026, las cohortes multiplataforma también pueden basarse en la fecha de re-engagement del cliente. Esta fecha corresponde a una nueva conversión atribuida al cliente después de su adquisición inicial. Esta opción se añade a la cohorte existente basada en la fecha de adquisición, que corresponde a la primera vez que AppsFlyer registra el CUID del cliente en la línea de productos.</td></tr><tr><td>Grupo de plataforma</td><td>No se admite agrupar ni filtrar por <strong>Grupo de plataformas</strong> en las métricas <strong>Costo</strong>, <strong>Clics</strong> e <strong>Impresiones</strong>.</td></tr><tr><td>Métricas de asistencia</td><td>Las métricas de asistencia no están disponibles en el dashboard multiplataforma.</td></tr><tr><td>Métricas de actividad</td><td>Compatible solo con el tipo de vista Unificado.</td></tr><tr><td>CUID</td><td>Las adquisiciones de usuarios y las activaciones de plataforma solo contabilizan los CUID. Otras métricas multiplataforma que contabilizan usuarios únicos pueden usar el ID de AppsFlyer cuando falta el CUID.</td></tr><tr><td colspan="2"><strong>Widget de recorridos</strong></td></tr><tr><td>Tipo de vista</td><td>Solo en Unificado.</td></tr><tr><td>Métricas</td><td>Una métrica por widget: <strong>Adquisición de usuarios</strong> o <strong>Ingresos totales</strong>.</td></tr><tr><td>Desglose de ingresos</td><td>La opción <strong>Separar usuarios con ingresos y sin ingresos</strong> solo está disponible con <strong>Adquisición de usuarios</strong>.</td></tr><tr><td>Agrupar por</td><td>Solo fuente de medios.</td></tr><tr><td>Filtros</td><td>Solo fuente de medios.</td></tr><tr><td>Apps</td><td>Todas las aplicaciones de la línea de productos. No puedes filtrar por aplicación.</td></tr><tr><td>Rango de fechas</td><td>Según la fecha de adquisición del cliente. Puedes seleccionar hasta 90 días.</td></tr><tr><td>Fuentes de medios</td><td>El gráfico muestra las adquisiciones orgánicas y las cinco principales fuentes de medios. AppsFlyer agrupa todos los demás como Otros.</td></tr><tr><td>Cambios de plataforma</td><td>El gráfico muestra hasta tres cambios de plataforma después de la adquisición.</td></tr><tr><td>Ingresos</td><td>Los ingresos totales muestran los ingresos registrados en todas las plataformas durante los primeros 90 días después de la adquisición de cada cliente.</td></tr><tr><td>Actualización de los datos</td><td>Actualizado diariamente.</td></tr><tr><td>Clientes sin CUID</td><td>No se incluye en el widget Recorridos.</td></tr></tbody></table>

<div id="faq" />

## Preguntas frecuentes

<div id="h_01M9D4Z9ZZD7RPC6BNRJF0X6EN" />

<Accordion title="¿Por qué aparece atenuado el widget de recorridos?">

El widget Recorridos solo admite el tipo de vista Unificada. Configura **Tipo de vista** como **Unificada**.

</Accordion>

<div id="h_01M9D4Z9ZZN3ZB2FDDVJBFK8HE" />

<Accordion title="¿Por qué no veo recorridos en el menú +?">

El widget requiere una línea de productos y atribución multiplataforma. Consulta [Configurar la medición multiplataforma](#configurar-la-medición-multiplataforma).

</Accordion>

<div id="h_01M9D4Z9ZZ6VYXJGGY5BK4X3VS" />

<Accordion title="¿Por qué las cifras del widget de recorridos no coinciden con las de mis otros widgets?">

El widget Recorridos contabiliza a los clientes con un CUID desde su adquisición más reciente y excluye a los usuarios de prueba. Otros widgets pueden utilizar cohortes o criterios de fecha diferentes. El widget Recorridos cuenta usuarios, no instalaciones ni plataformas. Por eso, un cliente que utiliza dos plataformas se cuenta una sola vez. Consulta [Por qué las cifras difieren de las de los dashboards de cada plataforma](#por-qué-las-cifras-difieren-de-las-de-los-dashboards-por-plataforma).

</Accordion>

<div id="h_01M9D4Z9ZZHEKF3SAC1BE4EVSS" />

<Accordion title="¿Por qué aparece un cliente como orgánico?">

El cliente no tiene ninguna fuente de medios atribuida en el momento de la adquisición.

</Accordion>

<div id="h_01M9D4ZA00T6YXBK107JP2TJZ7" />

<Accordion title="¿Por qué no aparece la actividad anterior de un cliente cuando vuelve?">

Si un cliente permanece inactivo más allá de la ventana de restauración de la inactividad y vuelve a ser adquirido, AppsFlyer inicia un nuevo recorrido. La ruta anterior no se conserva.

</Accordion>

<div id="h_01M9D4ZA00D2DB530EVX02P3GY" />

<Accordion title="¿Puedo filtrar el widget de recorridos por aplicación?">

N.º El widget siempre incluye todas las aplicaciones de la línea de producto.

</Accordion>

<div id="h_01M9D4ZA00ASVGKFRX2S5X2HCG" />

<Accordion title="¿Por qué los porcentajes de los 5 recorridos principales no suman el 100%?">

AppsFlyer calcula cada porcentaje sobre el total de recorridos del gráfico, no sobre los cinco recorridos del panel.

</Accordion>

<div data-zendesk-anchors="about-cross-platform-in-my-dashboards=acerca-de-multiplataforma-en-my-dashboards how-cross-platform-measurement-works=c%C3%B3mo-funciona-la-medici%C3%B3n-multiplataforma complete-user-ltv-across-platforms=ltv-completo-del-usuario-en-todas-las-plataformas why-numbers-differ-from-platform-level-dashboards=por-qu%C3%A9-las-cifras-difieren-de-las-de-los-dashboards-por-plataforma set-up-cross-platform-measurement=configurar-la-medici%C3%B3n-multiplataforma view-cross-platform-data-in-my-dashboards=ver-datos-multiplataforma-en-my-dashboards h_01M9D4Z9ZZR8P9SX3KPMZSRJ9N=advertencia h_01M9D4Z9ZZNMYACM4SBF578NPG=advertencia-1 view-types=tipo-de-cohorte cross-platform-dimensions=dimensiones-multiplataforma widgets-in-the-cross-platform-template=widgets-de-la-plantilla-multiplataforma h_01M9D4Z9ZZMA7WY1MQ4QFG1T6Y=advertencia-2 web-attribution-in-the-cross-platform-dashboard=atribuci%C3%B3n-web-en-el-dashboard-multiplataforma cross-platform-capabilities-in-my-dashboards=funcionalidades-multiplataforma-de-my-dashboards journeys-widget=widget-de-recorridos about-the-journeys-widget=acerca-del-widget-de-recorridos before-you-start=antes-de-empezar add-a-journeys-widget-to-your-dashboard=agrega-un-widget-de-recorridos-a-tu-dashboard metrics-and-the-revenue-split=m%C3%A9tricas-y-desglose-de-ingresos widget-settings=configuraci%C3%B3n-de-widgets read-the-chart=c%C3%B3mo-leer-el-gr%C3%A1fico hover-to-see-details=pasa-el-cursor-para-ver-los-detalles top-5-journeys=top-5-recorridos h_01M9D4Z9ZZJCW8QWSJ59K86YN9=advertencia-3 use-cases=casos-de-uso how-journeys-are-built=c%C3%B3mo-se-construyen-los-recorridos traits-and-limitations=rasgos-y-limitaciones faq=preguntas-frecuentes" />
