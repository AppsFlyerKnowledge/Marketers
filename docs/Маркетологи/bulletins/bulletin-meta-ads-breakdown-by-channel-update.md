---
title: 'Бюллетень: обновление разбивки рекламы Meta по каналам'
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
  edited_at: '2026-12-10T14:11:30Z'
  id: 49465306965393
  locale: ru
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ru/articles/49465306965393
---
| Раздел | Подробности |
| --- | --- |
| **Что нового?** | Meta теперь требует отдельного opt-in для каждого рекламного аккаунта для разбивки `impression_device`; требование вступает в силу 6 августа 2026 года. Поскольку API отчетности Meta не может возвращать данные о стоимости с разбивкой одновременно по гео и каналам в одном запросе, в аккаунтах без этого подтверждения данные будут неполными:<ul><li>В представлении My Dashboards по умолчанию могут отсутствовать данные о стоимости на уровне канала</li><li>В Cost ETL могут отсутствовать данные Meta</li></ul>Это ограничение также влияет на данные об эффективности креативов с разбивкой по каналам. |
| **Дата вступления в силу** | 6 августа 2026 г. |
| **Что важно знать** | Meta автоматически применяет это подтверждение для клиентских аккаунтов AppsFlyer. До 6 августа вам не нужно предпринимать никаких действий.<ul><li>Если после 6 августа у вас отсутствуют данные о стоимости с разбивкой по каналам или данные об эффективности креативов с разбивкой по каналам, значит, автоматическое подтверждение еще не применено к вашему аккаунту.</li></ul> |
| **Что необходимо сделать** | Выполните следующие действия:<ol><li>После 6 августа проверьте данные о стоимости с разбивкой по каналам (My Dashboards) и данные об эффективности креативов с разбивкой по каналам.</li><li>Если вы заметили пробел в данных, обратитесь напрямую в Meta за рекомендациями по включению opt-in или свяжитесь с представителем AppsFlyer за помощью.</li><li>Как только opt-in будет применен к вашему аккаунту, вскоре после этого данные автоматически подтянутся через backfill.</li><li>Вы также можете напрямую проверить в Ads Manager, включена ли уже разбивка Impression Device для этого аккаунта. Инструкции см. ниже в разделе [Проверка Impression Device в Ads Manager](#проверка-impression-device-в-ads-manager).</li></ol> |

<div id="check-impression-device-in-ads-manager" />

## Проверка Impression Device в Ads Manager

Чтобы проверить, включен ли уже Impression Device для рекламного аккаунта:

1. Перейдите в <Anchor target="_blank" href="https://adsmanager.facebook.com/">Ads Manager</Anchor> и выберите **Settings**.

<Image align="center" alt="Панель инструментов Ads Manager с кнопкой Settings" src="https://files.readme.io/64c9ac8d571e88bfd098b542456886cc64d6320bf3856721335a077c4f19e5b5-49469436208529.png" />

2. В панели Create view выберите **Delivery**.
3. В разделе Delivery найдите **Additional Breakdowns**.
4. В разделе Additional Breakdowns проверьте, выбран ли уже символ плюса рядом с **Impression Device** (`impression_device`). Если да, значит opt-in активен для этого аккаунта.

<Image align="center" alt="Панель Additional Breakdowns в Ads Manager со значками плюса для Time of Day, Impression Device и Frequency Value" src="https://files.readme.io/71eb7c75a3f49a82e98522fcf418acbc6ef378eeda5f093535a168aa8505ade1-49469462456081.png" />

<div data-zendesk-anchors="check-impression-device-in-ads-manager=%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-impression-device-%D0%B2-ads-manager h_01KZ63J08GPADE2AH0KV9NNESC=%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B0-impression-device-%D0%B2-ads-manager" />
