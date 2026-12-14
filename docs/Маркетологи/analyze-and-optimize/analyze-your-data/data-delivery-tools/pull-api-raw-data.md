---
title: Сырые данные Pull API
metadata:
  keywords:
    - Premium
    - Marketers
    - Raw Reports
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-rona-einat
    - Marketers
    - Raw Reports
  created_at: '2020-04-14T18:24:00Z'
  edited_at: '2026-12-10T13:56:53Z'
  id: 360007530258
  locale: ru
  section: Data delivery tools
  section_id: 6550995484561
  url: https://support.appsflyer.com/hc/ru/articles/360007530258
---
<span class="af-tag af-tag--premium" title="This AppsFlyer premium feature is available for advanced account plans or as an add-on. You can check the Account management page to see if this feature is already included in your plan. For any further questions, contact your AppsFlyer CSM or write to hello@appsflyer.com.">Premium</span>

> **Краткий обзор:** Используйте этот API для получения отчетов с необработанными данными в формате CSV.

<Image align="center" alt="PullAPIRaw_us-en.png" src="https://files.readme.io/1e68c85ee7d41a275ac6e09b35f6913fc10d974fc51c7c9c1357d3fd4d6d561c-33379479618705.png" />

<div id="pull-api-raw-data" />

## Сырые данные Pull API

* Pull API позволяет получать отчеты по сырым данным в виде файлов CSV. <Anchor target="_blank" href="/marketers/ru/docs/raw-data-reporting-overview">Подробнее об отчетах по необработанным данным</Anchor>
* Фильтры по доступным параметрам: медиаисточник, диапазон дат, название события в приложении и гео.
* Дополнительные возможности в Pull API:
  * Выберите валюту
  * Выбор часового пояса

<div id="raw-data-reports-available-via-pull-api" />

#### Отчеты по сырым данным, доступные через Pull API

<table><thead><tr><th>Отчет</th><th>Описание</th><th>Частота обновления</th></tr></thead><tbody><tr><td colspan="3"><h4><span id="raw-data-reports-non-organic"></span><strong><span id="raw-data-reports-nonorganic"></span>Отчеты по необработанным данным (неорганические)</strong></h4></td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-installs-report-v5" target="_blank">Установки</a></td><td>Регистрирует неорганические установки. Запись создается, когда пользователь впервые открывает приложение.<br/> </td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-in-app-events-report-v5" target="_blank">События в приложении</a></td><td>Регистрирует события, совершенные пользователями.<br/> </td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-uninstall-events-report-v5" target="_blank">Удаления</a></td><td>Регистрирует, когда пользователь удаляет приложение.<br/> </td><td>Ежедневно</td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-reinstalls-v5" target="_blank">Повторные установки</a><br/> </td><td>Регистрирует пользователей, которые после удаления приложения взаимодействуют с UA медиаисточником и переустанавливают приложение в течение окна повторной атрибуции.</td><td>В реальном времени</td></tr><tr><td colspan="3"><h4><strong><span id="raw-data-reports-organic"></span>Отчеты по необработанным данным (органические)</strong></h4></td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-organic-installs-report-v5" target="_blank">Органические установки</a><br/> </td><td>Регистрирует момент первого открытия приложения пользователем.<br/> </td><td>Непрерывно</td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-organic-in-app-events-report-v5" target="_blank">Органические события в приложении</a><br/> </td><td>Регистрирует сведения о событиях, совершенных пользователями.<br/> </td><td>Непрерывно</td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-organic-uninstall-events-report-v5" target="_blank">Органические удаления</a><br/> </td><td>Регистрирует пользователей, удаляющих приложение.<br/> </td><td>Ежедневно</td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-reinstalls-organic-v5" target="_blank">Органические повторные установки</a><br/> </td><td>Регистрирует доходы от рекламы от пользователей, атрибутированных ретаргетинговому медиаисточнику в течение окна повторного взаимодействия.</td><td>Ежедневно<br/> </td></tr><tr><td colspan="3"><h4><strong><span id="retargeting"></span>Ретаргетинг</strong></h4></td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-installs-retarget-v5">Конверсии</a></td><td>Запись о том, как пользователь открывает приложение после участия в ретаргетинговой кампании.</td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-in-app-events-retarget-v5">События в приложении</a></td><td>События в приложении, выполняемые пользователем в течение окна повторного взаимодействия.</td><td>В реальном времени</td></tr><tr><td colspan="3"><h4><strong><span id="ad-revenue-raw-data"></span>Сырые данные по доходу от рекламы</strong></h4></td></tr><tr><td> <a href="https://dev.appsflyer.com/hc/reference/get_app-id-ad-revenue-raw-v5" target="_blank">Атрибутированный доход от рекламы</a><br/> </td><td>Регистрирует доходы от рекламы от пользователей, атрибутированных медиаисточнику.</td><td>Ежедневно</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-ad-revenue-organic-raw-v5" target="_blank">Органический доход от рекламы</a></td><td>Регистрирует доходы от рекламы от пользователей, не атрибутированных медиаисточнику.</td><td>Ежедневно</td></tr><tr><td colspan="3"><h4><strong><span id="protect360-fraud"></span>Защита от мошенничества Protect360</strong></h4></td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-blocked-installs-report-v5" target="_blank">Установки</a></td><td>Регистрирует установки, признанные мошенническими и не атрибутированные какому-либо медиаисточнику.</td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-detection-v5" target="_blank">Установки после атрибуции</a></td><td>Регистрирует события в приложении, происходящие из мошеннических установок и поэтому не атрибутированные.</td><td>Ежедневно</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-blocked-in-app-events-report-v5" target="_blank">События в приложении</a></td><td>Регистрирует события в приложении, признанные мошенническими в Protect360.</td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-fraud-post-inapps-v5" target="_blank">События в приложении после атрибуции</a></td><td>Регистрирует события в приложении, происходящие из установок, которые признаны мошенническими после их атрибуции медиаисточнику, или считающиеся мошенническими независимо от установки.</td><td>Ежедневно</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-blocked-clicks-report-v5" target="_blank">Клики</a></td><td>Регистрирует клики от пользователей, заблокированных Protect360.</td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-blocked-install-postbacks-v5" target="_blank">Заблокированные постбэки установок</a></td><td>Регистрирует копии постбэков, отправленных в медиаисточник, в результате чего установка была заблокирована.</td><td>В реальном времени</td></tr><tr><td colspan="3"><strong>Постбэки</strong></td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-postbacks-v5" target="_blank">Постбэки установок</a></td><td>Регистрирует события установки, возникающие, когда пользователь впервые открывает приложение.</td><td>Ежедневно</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-in-app-events-postbacks-v5" target="_blank">Постбэки по внутренним событиям приложения</a></td><td>Регистрирует постбэки по внутренним событиям, отправленные в медиаисточник.</td><td>Ежедневно</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-retarget-in-app-events-postbacks-v5" target="_blank">Постбэки событий ретаргетинга в приложении</a></td><td>Регистрирует события в приложении, выполненные пользователями во время окна повторного вовлечения.</td><td>В реальном времени</td></tr><tr><td><a href="https://dev.appsflyer.com/hc/reference/get_app-id-retarget-install-postbacks-v5" target="_blank">Постбэки конверсий ретаргетинга</a></td><td>Регистрирует события в приложении, выполненные пользователями во время окна повторного вовлечения.</td><td>В реальном времени</td></tr></tbody></table>

<div id="using-pull-api-raw-data" />

<Accordion title="Использование сырых данных Pull API">

**Для использования необработанных данных Pull API**:

1. ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png) <Anchor target="_blank" href="/marketers/ru/docs/managing-appsflyer-tokens#открытие-страницы-токены">Получите токен API</Anchor>. Получить токен должен администратор.
2. Передайте своему разработчику токен API, который будет использоваться в заголовке аутентификации.
3. Предоставьте разработчикам параметры, которые они должны ввести при вызове API, как описано в следующем разделе. Параметры определяют, что содержится в отчете, как он организован, а также устанавливают временные рамки отчетности.
4. Попросите разработчика следовать <Anchor target="_blank" href="https://dev.appsflyer.com/hc/reference/overview-5">инструкциям по получению сырых данных через Pull API</Anchor> в центре для разработчиков.

<div id="parameters" />

#### Параметры

| Параметр | Описание |
| --- | --- |
| из | <ul><li>Диапазон дат задают параметры `от`и `до` . Даты относятся к активности.</li><li>Формат: `yyyy-mm-dd`, `yyyy-mm-dd hh:mm` или `yyyy-mm-dd hh:mm:ss` **Примечание**: пробел необходимо кодировать, как показано в примере: `from=2020-04-01%2001:00:00`. Как правило, браузеры автоматически кодируют пробелы.</li><li>Пример: 2010-01-01 или 2010-01-01 20:15 (параметры часов и минут доступны для отчетов по необработанным данным).</li></ul> |
| до | Дата окончания. Так же, как и параметр `от` |
| media\_source | `media_source`: чтобы ограничить (отфильтровать) вызов определенным медиаисточником.<br /><br />Установите параметры `media_source` и `category` следующим образом:<ul><li>Для Meta ads установите category и media source на *facebook*</li><li>Для X Ads задайте значение *twitter* для категории и медиаисточника.</li><li>Для всех других медиаисточников установите категорию как *standard*, а медиаисточник — по названию медиаисточника.</li></ul><ul><li>Примеры<ul><li>`media_source=facebook&category=facebook`</li><li>`media_source=abc_example&category=standard`</li></ul></li></ul> |
| maximum\_rows | Максимальное количество строк, возвращаемых за один вызов API.<ul><li>[По умолчанию] если значение не указано, до 200 тыс. строк</li><li>200000: До 200 тыс. строк</li><li>1000000: До 1 млн строк</li><li>Пример: `maximum_rows=1000000` позволяет получить до 1 млн строк.</li></ul> |
| event\_name | Фильтрует события в приложении по указанным событиям. Чтобы выбрать несколько событий, перечислите их через запятую.<br /><br />**Пример**: `event_name=af_purchase,ftd` |
| reattr | Установите данные атрибуции ретаргетинга.<ul><li>[По умолчанию] Если установлено значение false, возвращаются кампании с данными о пользователях (UA).</li><li>Если true, возвращаются данные ретаргетинговой атрибуции.</li><li>**Пример**:`reattr=true`</li></ul> |
| additional\_fields | Чтобы получить дополнительные поля вдобавок к полям по умолчанию.<br /><br />**Пример**: `additional_fields=device_download_time,deeplink_url` |
| currency | Валюта выручки и стоимости<ul><li>[По умолчанию] Если параметр не указан, данные возвращаются в долларах США. То есть ничего делать не нужно — результаты будут предоставлены в долларах США.</li><li>Если передать параметр `currency=preferred`, будет использоваться валюта, <Anchor target="_blank" href="/marketers/ru/docs/app-settings#localization-time-zone">заданная для приложения</Anchor>. Речь идет о валюте, указанной в настройках приложения.</li></ul>**Пример**: если для приложения задана валюта EUR, при передаче `currency=preferred` значения возвращаются в EUR. |
| timezone | [По умолчанию] Данные предоставляются по часовому поясу UTC.<ul><li>Чтобы получить данные в <Anchor target="_blank" href="/marketers/ru/docs/app-settings#localization-time-zone">часовом поясе, специфичном для приложения</Anchor>, добавьте `timezone`, как показано в этом разделе, в вызов:</li></ul><ul><li>`timezone=[Numerical value]`</li><li>Пример: для часового пояса UTC+10:00 используйте `timezone=+10:00` **Примечание**: знаки `+`, `-` и `:` необходимо закодировать. Пример: +10:00 кодируется как `%2B10%3A00`</li></ul> |
| геолокация | Отфильтруйте данные по коду страны.<br /><br />Ограничение: Вы можете указать только один фильтр кода страны на один вызов API.<br /><br />Пример: `geo=ZA` |
| время установки | <ul><li>Диапазон дат задают параметры `от`и `до` . Даты относятся к активности.</li><li>Формат: `yyyy-mm-dd`</li><li>Пример: 2010-01-01</li></ul> |
| to\_install\_time | Дата окончания. Как для  `from_install time` |
| agency | Чтобы ограничить (фильтровать) вызов конкретным агентством. |

</Accordion>

<div id="protect360-fields" />

<Accordion title="Поля Protect360">

<Anchor target="_blank" href="/marketers/ru/docs/protect360-raw-data-reports#postattribution-reports">См. руководство по необработанным данным Protect360</Anchor>

</Accordion>

<div id="time-frame-fields" />

<Accordion title="Поля временных рамок">

Если результаты API превышают максимум, разделите отчет, используя часы и минуты. Примените следующее:

* **от**/**до:** **гггг-мм-дд чч:мм**
* **от:**
  * Только дата = с начала (00:00) выбранной даты
  * Дата и время = с 00:00 включительно
* Параметр **до:**
  * Только дата = до конца (24:00) выбранного дня
  * Дата и время = до, но не включая указанное время

**Пример:** У владельца приложения 1,3 млн установок в день из всех источников. Чтобы превысить лимит в 1М строк, владелец приложения разбивает день на два вызова URI, каждый по 12 часов. Смотрите следующую таблицу.

<table><thead><tr><th>API вызов</th><th>От </th><th>До </th></tr></thead><tbody><tr><td><strong>Первый вызов API</strong> </td><td><p><strong>до</strong></p><p><strong>Пример:</strong></p><ul><li> <strong>from</strong>=<code>2019-12-29</code> </li><li>Начинается в эту дату с начала дня в 00:00</li></ul></td><td><p><strong>от</strong>=гггг-мм-дд 12:00</p><p><strong>Пример:</strong></p><ul><li> <strong>to</strong>=<code>2019-12-29 12:00</code> </li><li>Продолжается до 11:59:59, но не до 12:00 </li></ul></td></tr><tr><td><p><strong>Вариант A: Второй вызов API</strong> </p><p><strong>Пример:</strong> </p><p><code><kbd><strong>&amp;from=2019-12-29 12:00&amp;to=2019-12-29</strong></kbd></code></p><ul><li>Начало в полдень 29 декабря 2019 года</li><li>Окончается в полночь 29 декабря 2019 года</li></ul></td><td><p><strong>от</strong>=гггг-мм-дд 12:00</p><p><strong>Пример:</strong></p><ul><li> <strong>from</strong>=<code>2019-12-29 12:00</code> </li><li>Начинается с 12:00 и включает</li></ul></td><td><p><strong>до</strong></p><p><strong>Пример:</strong></p><ul><li> <strong>to</strong>=<code>2019-12-29</code> </li><li>Заканчивается в полночь</li></ul></td></tr><tr><td><strong>Вариант Б: Второй вызов API</strong></td><td><p><strong>от</strong>=гггг-мм-дд 12:00</p><p><strong>Пример:</strong></p><ul><li> <strong>from</strong>=<code>2019-12-29 12:00</code> </li><li>Начинается с 12:00 и включает</li></ul></td><td><p><strong>до</strong>=гггг-мм-дд+1 00:00</p><p><strong>+1</strong> = следующий день в 00:00</p><p><strong>Пример:</strong></p><ul><li> <strong>to=</strong><code><strong>2019-12-30 00:00</strong></code> </li><li>Означает "до того, как началось 30 декабря".</li></ul></td></tr><tr><td colspan="3"> <strong>Примечание:</strong> Используйте вариант A или B, так как они дают одинаковые результаты. </td></tr></tbody></table>

</Accordion>

<div id="additional-fields" />

<Accordion title="Дополнительные поля">

Дополнительные поля отчета не добавляются в список полей по умолчанию, поэтому новые поля не влияют на имеющиеся процессы импорта и загрузки данных. Используйте параметр `additional_fields` для получения нестандартных полей.

* Укажите поле только один раз.
* См. <Anchor target="_blank" href="/marketers/ru/docs/raw-data-field-dictionary">список доступных полей</Anchor>.
* Пример: `additional_fields=device_download_time,deeplink_url`

</Accordion>

<div id="default-fields" />

<Accordion title="Поля по умолчанию">

| Поля Pull API по умолчанию |
| --- |
| Тип атрибутированного взаимодействия |
| Время атрибутированного взаимодействия |
| Время установки |
| Время события |
| Название события |
| Значение события |
| Выручка от события |
| Валюта выручки от события |
| Выручка от события в USD |
| Источник события |
| Проверено ли получение |
| Партнер |
| Медиаисточник |
| Канал |
| Ключевые слова |
| Кампания |
| Идентификатор кампании |
| Набор объявлений |
| ID группы объявлений |
| Реклама |
| идентификатор рекламы |
| Тип рекламы |
| Идентификатор сайта |
| ID подсайта |
| Cубпараметр 1 |
| Cубпараметр 2 |
| Cубпараметр 3 |
| Cубпараметр 4 |
| Cубпараметр 5 |
| Модель затрат |
| Значение стоимости |
| Валюта стоимости |
| Партнер ассистента 1 |
| Исходная точка взаимодействия ассистента 1 |
| Кампания ассистента 1 |
| Тип касания ассистента 1 |
| Время касания ассистента 1 |
| Партнер ассистента 2 |
| Исходная точка взаимодействия ассистента 2 |
| Кампания ассистента 2 |
| Тип касания ассистента 2 |
| Время касания ассистента 2 |
| Партнер ассистента 3 |
| Исходная точка взаимодействия ассистента 3 |
| Кампания ассистента 3 |
| Тип касания ассистента 3 |
| Время касания ассистента 3 |
| Регион |
| Код страны |
| Штат |
| city |
| Почтовый индекс |
| ДМА |
| IP |
| Wi-Fi |
| Оператор |
| carrier |
| Язык |
| Идентификатор AppsFlyer |
| ID рекламы |
| IDFA |
| Идентификатор Android |
| ID пользователя |
| IMEI |
| IDFV |
| Платформа |
| Тип устройства |
| Версия ОС |
| Версия приложения |
| Версия SDK |
| Идентификатор приложения |
| Имя приложения |
| Идентификатор пакета |
| Is Retargeting (Ретаргетинг) |
| Тип конверсии ретаргетинга |
| Attribution Lookback (Ретроспективная атрибуция) |
| Окно повторного вовлечения |
| Is Primary Attribution (Основная атрибуция) |
| user agent |
| Источник ссылки HTTP |
| Исходный URL-адрес |

</Accordion>

<div id="additional-information" />

## Дополнительные сведения

<div id="traits-and-limitations" />

<Accordion title="Характеристики и ограничения">

| Характеристика | Комментарии |
| --- | --- |
| Необходимый тип токена API | ![AppsFlyerAdmin_us-en.png](https://files.readme.io/d67fdedd94c56e8da776e590b12883503f47d36f0d58b996c4c64cc5d0e9c675-16281491712785.png)<Anchor target="_blank" href="/marketers/ru/docs/managing-appsflyer-tokens">Токен версии 2.0</Anchor> |
| Доступ к рекламной сети | Нет |
| Доступ агентств | Да |
| Прозрачность агентства | Да. Однако, пожалуйста, обратите внимание, что если вы используете одновременно фильтры агентства и медиа-источника, то фильтры медиа-источника не применяются для непрозрачных агентств. Это значит, что для непрозрачных агентств учитываются все данные, а не только данные из отфильтрованных медиа-источников. . |
| Валюта приложения | Да |
| Часовой пояс приложения | Да |
| Актуальность данных | <ul><li>Эквивалент доступности данных на обзорном дэшборде.</li><li>Отчеты, которые обновляются с задержкой в несколько часов:<ul><li>Органические события в приложении</li></ul></li><li>Отчеты, которые обновляются ежедневно:<ul><li>Удаления</li><li>События в приложении после атрибуции</li><li>Доход от рекламы</li></ul></li></ul> |
| Исторические данные | Да.  В соответствии с <Anchor target="_blank" href="/marketers/ru/docs/user-level-data-retention">политиками хранения данных</Anchor> и <Anchor target="_blank" href="/marketers/ru/docs/report-generation-quotas-rate-limitations">ограничениями по скорости передачи</Anchor>. |
| Неорганические данные | Да |
| Органические данные | Да |
| Ограничение частоты запросов | API ограничения для <Anchor target="_blank" href="/marketers/ru/docs/report-generation-quotas-rate-limitations">сырых данных</Anchor>. |
| Ограничения по размеру | <ul><li>Вызов API возвращает максимум 200 тысяч / 1 млн строк.</li><li>Если в отчете ровно 200 тысяч / 1 млн строк, стоит предположить, что какие-то строки отсутствуют.</li><li>Используйте параметр maximum\_rows для выбора максимального количества строк.</li><li>Сделайте несколько API-вызовов, используя параметры от/до с указанием времени.</li></ul> |
| Install\_date from и install\_date\_to | Диапазон дат установки должен быть более ранним, чем диапазон дат активности. |

</Accordion>

<div id="troubleshooting" />

<Accordion title="Устранение неполадок">

| Симптом/сообщение | Решение |
| --- | --- |
| Отчет не содержит данных, ожидаемых в соответствии с выбранным диапазоном времени, или имеется несоответствие между отчетом по сырым данным и отчетом по агрегированным данным. | Убедитесь, что вы настроили параметр `timezone`. Если вы этого не сделаете, данные будут отправляться с использованием UTC, а не часового пояса вашего приложения. |

</Accordion>

<div id="see-also" />

> 📄 **См. также**
>
> * <Anchor target="_blank" href="/marketers/ru/docs/raw-data-reporting-overview#reporting-tools-characteristics-and-features">Выбор подходящего инструмента доставки и отчётности данных через API</Anchor>

<div data-zendesk-anchors="pull-api-raw-data=%D1%81%D1%8B%D1%80%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-pull-api h_01HE7S6WDVJD2XFW498P8FPY7W=%D1%81%D1%8B%D1%80%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-pull-api aggregate-performance-reports-available-via-pull-api=%D0%BE%D1%82%D1%87%D0%B5%D1%82%D1%8B-%D0%BF%D0%BE-%D1%81%D1%8B%D1%80%D1%8B%D0%BC-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%BC-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%BD%D1%8B%D0%B5-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-pull-api h_01HE7S6WDV59VTP6Z4X790QDRD=%D0%BE%D1%82%D1%87%D0%B5%D1%82%D1%8B-%D0%BF%D0%BE-%D1%81%D1%8B%D1%80%D1%8B%D0%BC-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%BC-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%BD%D1%8B%D0%B5-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-pull-api h_01KEVCHC25BDNS9F1GEPBDAW39=raw-data-reports-nonorganic h_01KEVCHJ8TRRM9BYW6C544PNFR=raw-data-reports-organic h_01KEVCHSNGPX2RW917QX4N03A2=retargeting h_01KEVCHYMHGC6VTVSERH611Q8X=ad-revenue-raw-data h_01KEVCJ3GWBZG8SWHZKTRJ6YAX=protect360-fraud h_01HE7S6WDVYJ5MAK04VWB4MF6A=using-pull-api-raw-data parameters=%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B h_01HE7S6WDVF8T4719HWDJH8JN1=%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80%D1%8B h_01HE7S6WDVGSS0F116ZB6QVG1N=protect360-fields h_01HE7S6WDVP47A3Q8J7NPH54T5=time-frame-fields h_01HE7S6WDWZ8FR6GRJ40B4CJAV=additional-fields h_01HE7S6WDWMXYF0RHYPF058A9K=default-fields additional-information=%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F h_01HE7S6WDW9V8XC3CJ0F96EHN0=%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5-%D1%81%D0%B2%D0%B5%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F h_01HE7S6WDWV87YVJMN76STX7A1=traits-and-limitations h_01HE7S6WDWMZPPTR41VHJQ8MWC=troubleshooting h_01HE7S8S8QCSKRA62A2HVK2MYJ=%D1%81%D0%BC-%D1%82%D0%B0%D0%BA%D0%B6%D0%B5" />
