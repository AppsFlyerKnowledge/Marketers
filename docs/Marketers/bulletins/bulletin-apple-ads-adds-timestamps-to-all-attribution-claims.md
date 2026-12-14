---
title: >-
  Boletín: Apple Ads añade marcas de tiempo a todas las declaraciones de
  atribución
metadata:
  keywords:
    - apple ads
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-08-26T09:02:50Z'
  edited_at: '2026-12-10T14:32:50Z'
  id: 50216486847249
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/50216486847249
---
| Sección | Detalles |
| --- | --- |
| Novedades | A partir del 1 de septiembre de 2026:<ul><li>La API AdServices de Apple añade una marca de tiempo de engagement a todas las declaraciones de atribución de iOS, incluidas las que antes no tenían una. AppsFlyer usa esta marca de tiempo para aplicar a estas reclamaciones la ventana de lookback que has configurado y las reglas de atribución de último toque.</li><li>En los grupos de anuncios con targeting por edad o género, Apple devolverá una carga útil de atribución con el valor false, y estos engagement no podrán atribuirse a Apple Ads en AppsFlyer.</li></ul> |
| Fecha de vigencia | 1 de septiembre de 2026 |
| Lo que debes saber | <ul><li>En la mayoría de las campañas de Apple Ads, la precisión de la atribución mejora porque ahora los engagement se evalúan según la ventana de lookback definida por el anunciante, en lugar de las ventanas predeterminadas anteriores, incluidos los engagement de usuarios que no dieron su consentimiento y que antes se reclamaban sin marcas de tiempo.</li><li>Además, los grupos de anuncios con targeting por edad o sexo devolverán una carga útil de atribución con valor false. Apple Ads no reclama los engagement de esos grupos de anuncios y, por tanto, no pueden atribuirse a Apple Ads.</li></ul> |
| Qué debes hacer | No se requiere ninguna acción. Tu integración de Apple Ads refleja este cambio automáticamente. Si ejecutas grupos de anuncios segmentados por edad o género, revisa los reportes de Apple Ads después del 1 de septiembre para entender cualquier cambio en las conversiones atribuidas. |

<div id="see-also" />

#### Ver también

* <Anchor target="_blank" href="/marketers/es/docs/apple-ads-integration-setup">Configuración de integración de Apple Ads (Search Ads)</Anchor>

<div data-zendesk-anchors="h_01M0YZSHS593T92XC58PR1FXYY=ver-tambi%C3%A9n" />
