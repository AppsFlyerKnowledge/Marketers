---
title: Incorpora las comisiones de agencia a los costos de campaña
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Premium
    - Xpend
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
  created_at: '2021-06-03T13:53:23Z'
  edited_at: '2026-12-10T13:53:38Z'
  id: 4402103019665
  locale: es
  section: Cost aggregation
  section_id: 6551029483281
  url: https://support.appsflyer.com/hc/es/articles/4402103019665
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Resumen:** Las reglas de comisiones de agencia forman parte de la función premium ROI360 de AppsFlyer, que permite a los anunciantes añadir el porcentaje de comisión que cobran las agencias por el tráfico para ver el costo total de la campaña.

<div id="overview" />

## Visión general

El anunciante (con privilegios de administrador de la cuenta de AppsFlyer) define las reglas de comisiones de agencia en el generador de reglas. Para ello, usa condiciones personalizadas que añaden porcentajes de comisión al costo de las campañas de agencia para apps concretas, fuentes de medios concretas o ambas.

ROI360 usa la regla de comisión de agencia para calcular el costo publicitario total con la comisión incluida, a partir de la API de la ad network y del costo del enlace de atribución. El cálculo se aplica en todos los niveles de granularidad (campaña, conjunto de anuncios, etc.). Los resultados se muestran en tus dashboards, en tus reportes y en Cost ETL, pero no en los dashboards ni en los reportes de la agencia o de la ad network. **Nota**: Los reportes de Cost ETL incluyen otros <Anchor target="_blank" href="/marketers/es/docs/set-up-and-use-roi360-cost-etl-reports#file-fields">campos para las comisiones de agencia</Anchor>.

Las reglas de agencia ayudan a los anunciantes a:

* Conocer el costo real de sus campañas publicitarias
* Ahorrar tiempo y trabajo manual al reportar los datos de costos
* Gestionar la performance de las agencias
* Analizar con precisión los datos históricos de costos

<div id="procedures" />

## Procedimientos

En las secciones siguientes encontrarás instrucciones para ver, añadir, editar y eliminar reglas. Todos los procedimientos requieren privilegios de administrador de AppsFlyer.

<div id="view-rule-list" />

<Accordion title="Ver la lista de reglas">

**![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) Para ver todas las reglas de comisiones de agencia creadas en tu cuenta**:

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **Control de costos.**  
   La pantalla Control de costos muestra la lista de reglas de agencia. Las reglas se clasifican en los siguientes estados posibles:
   * **Activa:** La fecha de inicio de la regla es hoy o anterior, y la regla ha calculado datos de comisiones al menos una vez.
   * **Inactiva:** La fecha de finalización de la regla ya ha pasado (es decir, es anterior a hoy).
   * **Programada:** Hay datos pendientes de procesar. Después de crear una regla o de editar la fecha o el precio, la regla queda programada hasta que se procesa y, a continuación, pasa a Activa o Inactiva.
   * **Fallida:** La regla no se puede calcular por motivos técnicos.
2. Filtra las reglas de la lista con las opciones de filtro: Partner, App y Fuente de medios.

</Accordion>

<div id="add-rule" />

<Accordion title="Añadir regla">

La interfaz del generador de reglas está pensada para crear reglas de forma interactiva. **Consejo!** Familiarízate con el generador de reglas y experimenta con él antes de leer este artículo en detalle.

**![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) Para añadir una regla nueva**:

1. En AppsFlyer, en el menú lateral, selecciona **Configuración** > **Control de costos.**
2. Haz clic en + **Añadir regla de comisiones de agencia**.  
   Se abre la pantalla Regla de comisiones de agencia.
3. Selecciona un partner (agencia).
4. Elige una o varias apps o selecciona **Todas las apps**. Si seleccionas **Todas las apps**, la regla se aplica a todas tus apps, incluidas las que añadas a tu cuenta en el futuro.
5. Selecciona una o varias fuentes de medios o marca Todas las fuentes de medios. Si marcas Todas las fuentes de medios, la regla se aplica a todas las fuentes de medios, incluidas las que se añadan en el futuro.
   * Si la agencia con la que trabajas no es transparente, la opción **Todas las fuentes de medios** está seleccionada de forma predeterminada y no puedes seleccionar una fuente de medios concreta.
   * Si la app seleccionada no es transparente, el desplegable de fuentes de medios permanece desactivado, salvo que la app seleccionada en el desplegable incluya Meta Ads o X Ads, ya que estas siempre son transparentes.
6. Introduce una fecha de inicio.
7. [Opcional] Introduce una fecha de finalización.
8. Introduce el porcentaje de la comisión de agencia. Puede ser un número entre 100 y -100 (para reflejar descuentos o reembolsos de la agencia).
9. Haz clic en **Crear regla**.

<div id="note" />

> 📘 **Nota**
>
> Los siguientes errores pueden impedir que se cree la regla:
>
> * No se ha rellenado un campo obligatorio. Para solucionarlo, asegúrate de que todos los campos obligatorios estén rellenados.
> * La lógica de la regla entra en conflicto con una regla existente. Para solucionarlo, cambia la app o la fuente de medios.

</Accordion>

<div id="edit-duplicate-or-delete-a-rule" />

<Accordion title="Editar, duplicar o eliminar una regla">

**Consideraciones:**

Cuando editas o eliminas una regla, se sobrescriben los datos calculados anteriormente (hasta 90 días atrás):

* Si editas una regla, el costo total refleja el porcentaje de comisión de agencia actualizado.
* Si eliminas una regla, la comisión de agencia se quita del costo total.

**![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) Para editar, duplicar o eliminar una regla**:

1. En la [lista de reglas](/docs/incorporate-agency-fees-into-campaign-costs#view-rule-list), pasa el cursor sobre la regla que quieres editar, duplicar o eliminar.
2. Haz clic en **Menú** ⋮ a la derecha.
3. Selecciona la acción que quieres realizar.

<div id="note-1" />

> 📘 **Nota**
>
> La agencia y la fecha de inicio de una regla no se pueden editar una vez creada la regla. Si necesitas cambiarlas, elimina la configuración anterior y crea una regla nueva.

</Accordion>

<div id="traits-and-limitations" />

<Accordion title="Rasgos y limitaciones">

| Caducado | Observaciones |
| --- | --- |
| Agencias y ad networks | Las agencias y las ad networks no pueden ver las reglas ni, en sus dashboards y reportes, los datos de costo publicitario total que resultan de las reglas de comisiones de agencia. |
| Actualización de los datos | <Anchor target="_blank" href="/marketers/es/docs/about-data-freshness-and-timezone-support#intraday-during-the-day">A lo largo del día</Anchor>. Los cálculos iniciales pueden tardar hasta 5 horas en mostrarse. |
| Datos históricos | Se pueden crear reglas que afecten a datos de hasta 90 días atrás. |
| Frecuencia de procesamiento de las reglas | Las nuevas reglas de comisiones de agencia se procesan cada **4 horas**. Esto significa que una regla puede tardar hasta **4 horas** en aplicarse. |

Rasgos y limitaciones

</Accordion>

<div data-zendesk-anchors="overview=visi%C3%B3n-general h_01HFV23CD24HQVC82NNNBDKFRH=visi%C3%B3n-general procedures=procedimientos h_01HFV23CD38RXRT59DNGZAADV1=procedimientos h_01HFV23CD3F5ZPT4D3X8PHJS4T=view-rule-list h_01HFV23CD3MZSZDKTH8CZAY954=add-rule h_01HFV23CD3W6J9QSPHBV9NE19S=nota h_01HFV23CD3SHHR1HRK6DX4QCET=edit-duplicate-or-delete-a-rule h_01HFV23CD3QH6X0WJEAFTMXNMD=nota-1 h_01HFV23CD3E486GBA5XBSN41RA=traits-and-limitations" />
