---
title: 'Boletín: actualización del reporte posterior a la atribución de Protect360'
metadata:
  keywords:
    - Pull API
    - Advertisers
    - Protect360
    - Raw Data
    - Marketers
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-yanai
    - Marketers
    - Protect360
  created_at: '2020-11-25T11:39:55Z'
  edited_at: '2026-12-10T14:12:09Z'
  id: 360015900018
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/360015900018
---
| **Novedades** | Los reportes posteriores a la atribución de Protect360 muestran el contribuidor válido (fuente de medios) para instalaciones y eventos in-app secuestrados. Es decir, el contribuidor que originalmente debería haber recibido la atribución. |
| --- | --- |
| **Fecha de entrada en vigor** | 23 de noviembre de 2020 |
| **Dónde** | Reportes de raw data posteriores a la atribución de Protect360 a través de:<ul><li>Exportar datos (descarga) reportes de raw data</li><li>Reportes de raw data de Pull API</li></ul> |
| **Qué** | <ul><li>Hasta ahora, los reportes posteriores a la atribución no mostraban la fuente de medios válida del contribuidor. Los campos **contributor[1-3]** y **organic** mostraban las fuentes de medios contribuyentes, pero no te permitían saber cuál de ellas justificaba la atribución.</li><li>A partir del 23 de noviembre de 2020, el valor del campo **rejected\_reason\_value** muestra **contributor[1-3]** o **organic**.<ul><li>En Data Locker, este es el **validation\_reason\_value**.</li></ul></li><li>Los anunciantes pueden consultar los campos **contributor[1-3]** para ver cuál debería ser la fuente de medios atribuida y usar esta información para la conciliación.<ul><li>Si los campos de contribuidor no se muestran en tu reporte, se pueden añadir desde la página **Export data**.</li></ul></li></ul> |

<div id="see-also" />

> 📄 **Ver también**
>
> * <Anchor target="_blank" href="/marketers/es/docs/protect360-raw-data-reports#postattribution-reports">Informes posteriores a la atribución</Anchor>
> * <Anchor target="_blank" href="/marketers/es/docs/protect360-raw-data-reports#pull-api">Reportes de Pull API</Anchor>
> * <Anchor target="_blank" href="/marketers/es/docs/raw-data-field-dictionary#protect360::440536f1">Rejected\_reason\_value</Anchor>
> * <Anchor target="_blank" href="/marketers/es/docs/raw-data-field-dictionary#attribution::f1c497c7">Contributor[1-3]</Anchor>
> * Novedades en AppsFlyer

<div data-zendesk-anchors="h_01HDPEGXJSMW6Q9DXA89AZ20T6=ver-tambi%C3%A9n" />
