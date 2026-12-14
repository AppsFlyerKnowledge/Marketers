---
title: 'Boletín: Nuevos campos en los informes de ingresos por publicidad'
metadata:
  keywords:
    - Marketers
    - ROI360
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-michael-talapov
    - Marketers
    - ROI360
  created_at: '2024-07-22T13:25:32Z'
  edited_at: '2026-12-10T14:11:53Z'
  id: 26907692192273
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/26907692192273
---

<Table>
  <tbody>
    <tr>
      <td>
        **¿Qué hay de nuevo?**
      </td>
      <td>
        Los informes de ingresos por publicidad tienen nuevos campos.
      </td>
    </tr>
    <tr>
      <td>
        **Fecha de vigencia**
      </td>
      <td>
        19 de septiembre de 2024
      </td>
    </tr>
    <tr>
      <td>
        **Lo que debes saber**
      </td>
      <td>
        La siguiente tabla muestra qué campos se están añadiendo a qué informes. Consulta el <Anchor target="_blank" href="/marketers/es/docs/raw-data-field-dictionary">diccionario de campos de datos raw</Anchor> para definiciones y detalles de cada campo.

        | Reporte | Nombres de campos API |
        | --- | --- |
        | <Anchor target="_blank" href="/marketers/es/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">Ingresos por publicidad antiguo [una versión]</Anchor> | * {"tipo_de_engagement"}<br />* {"datos_personalizados"}<br />* {"id_usuario_cliente"}<br />* {"tipo_anuncio_ingreso_publicidad"} |
        | <Anchor target="_blank" href="/marketers/es/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">Ingresos por publicidad [versionado]</Anchor> | * {"tipo_de_engagement"}<br />* {"datos_personalizados"}<br />* {"id_usuario_cliente"}<br />* {"tipo_anuncio_ingreso_publicidad"} |
        | <Anchor target="_blank" href="/marketers/es/docs/revenue-etl-reports#impression-level-report">Ingresos por publicidad atribuidos [nivel de impresión del SDK]</Anchor> | * {"tipo_de_engagement"}<br />* {"datos_personalizados"}<br />* {"id_usuario_cliente"}<br />* {"tipo_anuncio_ingreso_publicidad"}<br />* {"parametros_personalizados_ingreso_publicidad"}<br />* {"version_app"}<br />* {"version_sdk"} |
      </td>
    </tr>
    <tr>
      <td>
        **Qué debes hacer**
      </td>
      <td>
        * En la configuración de <Anchor target="_blank" href="/marketers/es/docs/data-locker-for-marketers#set-up-data-locker">AppsFlyer Data Locker</Anchor>, selecciona los nuevos campos para añadir a tus informes.**¡Consejo!** Si ya recibes un campo como customer\_user\_id mediante la configuración predeterminada de Data Locker, para completar los campos en los reportes de ingresos por anuncios tienes que añadir otro campo nuevo y guardar la configuración. Después puedes revertir los cambios.
        * Configura tus sistemas de BI para ingerir y usar los nuevos campos.
      </td>
    </tr>
  </tbody>
</Table>
