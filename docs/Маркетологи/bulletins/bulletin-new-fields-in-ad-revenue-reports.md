---
title: 'Бюллетень: Новые поля в отчетах о выручке от рекламы'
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
  edited_at: '2026-12-10T14:11:55Z'
  id: 26907692192273
  locale: ru
  section: Bulletins
  section_id: 6551161473041
  url: https://support.appsflyer.com/hc/ru/articles/26907692192273
---

<Table>
  <tbody>
    <tr>
      <td>
        **Что нового?**
      </td>
      <td>
        В отчетах о выручке от рекламы появились новые поля.
      </td>
    </tr>
    <tr>
      <td>
        **Дата вступления в силу**
      </td>
      <td>
        19 сентября 2024 г.
      </td>
    </tr>
    <tr>
      <td>
        **Что вам нужно знать**
      </td>
      <td>
        Следующая таблица показывает, какие поля добавляются в какие отчеты. Определения и подробную информацию о каждом поле смотрите в <Anchor target="_blank" href="/marketers/ru/docs/raw-data-field-dictionary">словаре полей необработанных данных</Anchor>.

        | Отчет | Наименования полей API |
        | --- | --- |
        | <Anchor target="_blank" href="/marketers/ru/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">Выручка от рекламы [прежняя версия]</Anchor> | * SDK (пакет средств разработки ПО)<br />* Значение причины блокировки<br />* customer\_user\_id<br />* ad\_revenue\_ad\_type |
        | <Anchor target="_blank" href="/marketers/ru/docs/revenue-etl-reports#ad-revenue-single-version-report-device-level">Выручка от рекламы [версионность]</Anchor> | * SDK (пакет средств разработки ПО)<br />* Значение причины блокировки<br />* customer\_user\_id<br />* ad\_revenue\_ad\_type |
        | <Anchor target="_blank" href="/marketers/ru/docs/revenue-etl-reports#impression-level-report">Доход от рекламы [SDK, на уровне показов]</Anchor> | * SDK (пакет средств разработки ПО)<br />* Значение причины блокировки<br />* {"customer_user_id"}<br />* {"ad_revenue_ad_type"}<br />* {"ad_revenue_custom_parameters"}<br />* Двухбуквенное сокращение названия континента<br />* Атрибуция |
      </td>
    </tr>
    <tr>
      <td>
        **Что необходимо сделать**
      </td>
      <td>
        * В <Anchor target="_blank" href="/marketers/ru/docs/data-locker-for-marketers#set-up-data-locker">настройках AppsFlyer Data Locker</Anchor> выберите новые поля для добавления в отчеты.  
          **Совет**! Если вы уже получаете такое поле, как customer\_user\_id через настройки Data Locker по умолчанию, то для заполнения полей в отчетах о доходах от рекламы нужно добавить еще одно поле и сохранить настройки. Вы сможете отменить изменения позже.
        * Настройте свои системы бизнес-аналитики для приема и использования новых полей.
      </td>
    </tr>
  </tbody>
</Table>
