---
title: 'Boletín: Cambio en el parámetro de atribución de referencia de precarga'
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-alina-koifman
    - Marketers
    - Mobile Attribution
  created_at: '2023-11-15T10:47:47Z'
  edited_at: '2026-12-10T14:10:33Z'
  id: 20161765461009
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/20161765461009
---
| **Novedades** | El parámetro de atribución de referencia de precarga de las nuevas instalaciones y los eventos y las sesiones in-app atribuidas a nuevas instalaciones registradas después de la fecha de entrada en vigor se notificarán de forma diferente.<br /><br />A continuación se muestran los cambios en el parámetro de atribución de referencia de precarga:<ul><li>**attributed\_touch\_type** será **descarga** (en lugar de precarga o click\_to\_download)<ul><li>e**ngagement\_type** será **precarga** (para preload\_rfr) o **click\_to\_download** (para af\_referrer)</li></ul></li></ul>Los eventos y las sesiones in-app atribuidas a instalaciones anteriores a la fecha de entrada en vigor mantendrán el comportamiento existente:<ul><li>**attributed\_touch\_type** será **precarga** o **click\_to\_download**<ul><li>**engagement\_type** será **vacío**</li></ul></li></ul> |
| --- | --- |
| **Fecha de vigencia** | 17 de enero de 2024 |
| **Esto afecta a** | <ul><li>Anunciantes y agencias que utilizan la <Anchor target="_blank" href="/marketers/es/docs/set-up-appsflyer-preload-referrer-attribution">atribución de referencia de precarga de AppsFlyer</Anchor></li><li>Dónde está cambiando: reportes de raw data y dashboards</li></ul> |