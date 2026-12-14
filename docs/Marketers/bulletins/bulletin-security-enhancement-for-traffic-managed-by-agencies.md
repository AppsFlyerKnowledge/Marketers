---
title: 'Boletín: Mejora de la seguridad para el tráfico gestionado por las agencias'
metadata:
  keywords:
    - Advertisers
    - Agencies
    - Ad Networks
    - Marketers
    - Platform essentials
table_of_contents: false
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-roy-negri
    - Marketers
    - Platform essentials
    - Agencies
    - Ad Networks
  created_at: '2024-06-09T14:08:35Z'
  edited_at: '2026-12-10T14:12:19Z'
  id: 25770412740369
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/25770412740369
---
| **¿Qué hay de nuevo?** | Para proteger tus datos, garantizar su seguridad y reducir el fraude, estamos mejorando las medidas de seguridad para las agencias que administran el tráfico en nombre de los anunciantes que ejecutan campañas en redes de publicidad. A partir del 14 de julio de 2024, solo el tráfico de las agencias autorizadas por las redes de publicidad se registrará y medirá en AppsFlyer. Esto significa que las agencias no autorizadas no podrán configurar la integración (la ventana de configuración del partner aparecerá atenuada) y que el tráfico no autorizado procedente de estas agencias dará lugar a una respuesta 403 (Prohibido) de AppsFlyer. Una vez añadidas las agencias a la lista, la aprobación se aplica a toda la cuenta, lo que les permite ejecutar campañas con todas las aplicaciones de tu red.<br /><br />**Nota:**<ul><li>Se aplica también a parámetros af\_prt vacíos en enlaces de atribución</li><li>No se aplica a agencias que trabajan con <Anchor target="_blank" href="/marketers/es/docs/self-reporting-networks-srns">SRNs</Anchor></li></ul> |
| --- | --- |
| **Fecha de vigencia** | 14 de julio de 2024 |
| **Dónde** | <ul><li>**Agencia:** Página de integración</li><li>**Red de publicidad:** Centro de seguridad</li></ul> |
| **Lo que debes saber** | <ul><li>**Agencia:** Comunícate con el partner y asegúrate de que el ID de tu agencia (el nombre af\_prt) esté agregado a su lista de agencias autorizadas.</li><li>**Partner:** Asegúrese de agregar todos los ID de agencia (af\_prt) en la <Anchor target="_blank" href="/partners/es/docs/set-up-your-list-of-authorized-agencies">nueva sección de la lista de agencias autorizadas</Anchor>.</li></ul> |
| **Implicaciones** | A partir de la fecha especificada, no se registrará ni medirá el tráfico de las agencias que no estén en la lista aprobada de la red de publicidad, ni podrán acceder a la página de integración de todas las aplicaciones que ejecuten campañas en la red de publicidad. |