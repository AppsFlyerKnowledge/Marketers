---
title: 'Boletín: actualización del desglose de anuncios de Meta por canal'
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2026-08-04T08:33:09Z'
  edited_at: '2026-12-10T14:11:28Z'
  id: 49465306965393
  locale: es
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/es/articles/49465306965393
---
| Sección | Detalles |
| --- | --- |
| **Novedades** | Meta ahora requiere una suscripción por cada cuenta de anuncios para el desglose de `impression_device`, a partir del 6 de agosto de 2026. Dado que la API de reportes de Meta no puede devolver datos de costo desglosados por geolocalización y canal en la misma consulta, las cuentas sin esta suscripción verán datos incompletos:<ul><li>Es posible que falten datos de costo a nivel de canal en la vista predeterminada de My Dashboards</li><li>Es posible que falten datos de Meta en Cost ETL</li></ul>Esta misma limitación también afecta a los datos de rendimiento de creatividades desglosados por canal. |
| **Fecha de vigencia** | Agosto 6, 2026 |
| **Lo que debes saber** | Meta aplica automáticamente esta suscripción en las cuentas de cliente de AppsFlyer. No necesitas realizar ninguna acción antes del 6 de agosto.<ul><li>Si después del 6 de agosto faltan tus datos de costo desglosados por canal o tus datos de rendimiento de creatividades desglosados por canal, la suscripción automática aún no se ha aplicado a tu cuenta.</li></ul> |
| **Qué debes hacer** | Realiza los siguientes pasos:<ol><li>Después del 6 de agosto, revisa tus datos de costo desglosados por canal (My Dashboards) y tus datos de performance de creativos desglosados por canal.</li><li>Si detectas alguna discrepancia, ponte en contacto directamente con Meta para que te indiquen cómo habilitar la suscripción, o contacta con tu representante de AppsFlyer para obtener ayuda.</li><li>Una vez que la suscripción se aplique a tu cuenta, tus datos se completarán automáticamente poco después mediante backfill.</li><li>También puedes comprobar directamente en Ads Manager si el desglose por dispositivo de impresiones ya está habilitado para la cuenta. Consulta [Comprobar el desglose por dispositivo de impresiones en Ads Manager](#comprobar-el-desglose-por-dispositivo-de-impresiones-en-ads-manager) a continuación para ver los pasos.</li></ol> |

<div id="check-impression-device-in-ads-manager" />

## Comprobar el desglose por dispositivo de impresiones en Ads Manager

Para comprobar si el desglose por dispositivo de impresiones ya está habilitado para una cuenta de anuncios:

1. Ve a <Anchor target="_blank" href="https://adsmanager.facebook.com/">Ads Manager</Anchor> y selecciona **Configuración**.

<Image align="center" alt="Barra de herramientas de Ads Manager que muestra el botón Configuración" src="https://files.readme.io/64c9ac8d571e88bfd098b542456886cc64d6320bf3856721335a077c4f19e5b5-49469436208529.png" />

2. En el panel de la vista Create, selecciona **Entrega**.
3. En Entrega, busca **Desgloses adicionales**.
4. En Desgloses adicionales, comprueba si el símbolo de más junto a **Dispositivo de impresiones** (`impression_device`) ya está seleccionado. Si lo está, la suscripción está activa para esta cuenta.

<Image align="center" alt="Panel Desgloses adicionales en Ads Manager con iconos de más para Hora del día, Dispositivo de impresiones y Valor de frecuencia" src="https://files.readme.io/71eb7c75a3f49a82e98522fcf418acbc6ef378eeda5f093535a168aa8505ade1-49469462456081.png" />

<div data-zendesk-anchors="check-impression-device-in-ads-manager=comprobar-el-desglose-por-dispositivo-de-impresiones-en-ads-manager h_01KZ63J08GPADE2AH0KV9NNESC=comprobar-el-desglose-por-dispositivo-de-impresiones-en-ads-manager" />
