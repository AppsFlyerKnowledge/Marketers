---
title: Настройка кампании Bidease
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
  created_at: '2023-11-13T13:17:18Z'
  edited_at: '2026-12-10T14:16:44Z'
  id: 20106343354129
  locale: ru
  section: Ad network configuration guides (A-F)
  section_id: 6551990971793
  url: https://support.appsflyer.com/hc/ru/articles/20106343354129
---
> **Краткий обзор:** Bidease (bidease\_int) — интегрированный партнер AppsFlyer и полностью прозрачная DSP-платформа для специалистов по мобильному маркетингу. Используя собственную технологию программируемой рекламы, машинное обучение и данные первой стороны, Bidease без риска для клиентов оптимизирует кампании во всех основных мобильных форматах для достижения желаемого поведения после установки.

<Image align="center" alt="bidease.png" src="https://files.readme.io/4a3373c0fdb73190017601c374ca7634cc0feb1954b6e23fc1bd9693c60605f9-20106376017041.png" width="100px" />

<div id="setting-up-bidease" />

## Настройка Bidease

Интеграция с Bidease поддерживает атрибуцию по кликам и просмотрам.

**Необходимые условия.** Если у вас нет аккаунта, перед настройкой интеграции обратитесь к партнеру и откройте у него аккаунт.

**Чтобы активировать интеграцию:**

1. В AppsFlyer перейдите на вкладку **Сотрудничество > Интеграции партнеров > Маркетплейс партнёров** .  
   (**Чтобы изменить существующую интеграцию:** перейдите на вкладку **Сотрудничество > Интеграции партнеров > Активные интеграции** .)
2. Выберите соответствующее приложение.
3. Нажмите **Настроить интеграцию**.
4. При **первом посещении** этой страницы включите **Активировать партнера**, чтобы настроить параметры вкладки интеграции.   
   **Примечание:** Переключатель **должен оставаться включенным (активным), пока вы работаете с партнером**. <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">Узнать больше</Anchor>
5. Завершите настройку, используя соответствующие вкладки, как описано ниже. Узнать больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner">партнерских интеграциях.</Anchor>

Окно общей конфигурации содержит следующие вкладки: Интеграция, Ссылка атрибуции, Затраты, Доход от рекламы, Разрешения. Для Bidease доступны следующие вкладки: Интеграция, Ссылка атрибуции и Разрешения.

<div id="note" />

> 📘 **Примечание.**
>
> * Некоторые настройки отличаются для устройств iOS и Android
> * Узнайте больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner">настройке партнерских интеграций.</Anchor>

<div id="integration-tab" />

<Accordion title="Вкладка «Интеграция»">

На вкладке **Интеграция** есть ряд разделов, описанных ниже.

<div id="activate-partner" />

#### Активация партнера

Включите переключатель **Активировать партнёра** .  
**Примечание:** Переключатель **должен оставаться включенным (активным) на протяжении всего времени работы с партнером.**

<div id="advanced-privacy" />

#### Расширенные настройки конфиденциальности

**Только для приложений на iOS:** Ваш контроль над данными, передаваемыми партнеру через постбэки и <Anchor target="_blank" href="/marketers/ru/docs/about-raw-data-identifier-restrictions">отчеты</Anchor>, зависит от состояния переключателя **Расширенная конфиденциальность (для iOS 14.5+ и более поздних версий)**:

| Расширенная конфиденциальность включена | Расширенная конфиденциальность выключена |
| --- | --- |
| Постбэки отправляются только для событий, атрибутированных партнеру | Постбэки отправляются в соответствии с вашей настройкой:<ul><li>**Все медиа-источники и органический трафик**</li><li>**Только данный партнер**</li></ul> |
| Постбэки отправляются в соответствии с <Anchor target="_blank" href="/partners/ru/docs/advanced-privacy-guide-postback-macros-for-ad-networks">шаблоном Расширенная конфиденциальность</Anchor> |  |
| Партнеру передаются <Anchor target="_blank" href="/marketers/ru/docs/apply-aggregated-advanced-privacy-framework">агрегированные и анонимные данные</Anchor>, то есть данные на уровне пользователя (ID устройства) не передаются. |  |

<div id="transaction-id" />

#### Идентификатор транзакции

**Только для приложений iOS:** Если переключатель **Передавать идентификатор транзакции SKAN** включен, вы разрешаете AppsFlyer <Anchor target="_blank" href="/marketers/ru/docs/skadnetwork-skan-solution-guide#sending-postbacks-to-integrated-partners">передавать идентификатор транзакции постбэков SKAdNetwork</Anchor> партнеру Bidease. Это позволит Bidease декодировать ваши значения конверсии SKAdNetwork.

<div id="install-attribution" />

#### Атрибуция установки

Чтобы атрибутировать установки по просмотрам от Bidease, включите опцию **Атрибуция установок по просмотрам**. На вкладке [Ссылка атрибуции](#attribution-link-tab) имеется слайдер окна атрибуции по просмотрам.

<div id="default-postbacks" />

#### Постбэки по умолчанию

Укажите источник пользователей для автоматической отправки постбэков партнерам о действиях пользователей, совершенных до запуска приложения:

* Для параметра **Установки** выберите один из следующих вариантов:
  * **Только этот партнер**: постбэки отправляются только в том случае, когда событие атрибутируется этому партнеру, то есть когда пользователь, установивший приложение, пришел от Bidease.
  * **Все медиа-источники и органический трафик**: постбэки отправляются для установок, атрибутированных любому партнеру, а также для органических событий, то есть когда пользователь, установивший приложение, пришел из любого медиа-источника.
* Для **отклоненных установок** и **повторных вовлечений:** постбэки отправляются только в Bidease.

<div id="in-app-event-postbacks" />

#### Постбэки по внутренним событиям приложения

При необходимости настройте **Окно постбэков по событиям в приложении** (подробнее о<Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#окно-постбэков-по-внутренним-событиям"> настройке окна постбэков по событиям в приложении</Anchor>).

Настройте сопоставление внутренних событий приложения с событиями Bidease, отправляемыми через постбэки:

1. Включите **постбэки событий в приложении**.
2. Чтобы добавить в список событие, определённое в SDK, или межсерверное событие, нажмите **Добавить событие**. В таблице ниже описаны поля, которые необходимо заполнить:

| Название параметра | Описание |
| --- | --- |
| **AppsFlyer event (Событие AppsFlyer)** | Имя события, полученное AppsFlyer из SDK, интегрированного в приложение, или из межсерверного события.<br />**Совет**: Не нашли здесь нужное событие?<ul><li>Убедитесь, что событие активировано на устройстве с неорганической установкой, и повторите поиск.</li><li>Введите его в поле **Событие AppsFlyer** и нажмите **Добавить другое**. Подробнее о сопоставлении пользовательских событий <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#пользовательские-события">читайте здесь</Anchor>.</li></ul> |
| **for users from (для пользователей от)** | Выберите вариант отправки для события:<ul><li>**Только для этого партнера**: отправляйте постбэки, только если это событие атрибутировано этому партнеру.</li><li>**Все медиаисточники, включая органический трафик**: отправляйте постбэки по событиям, атрибутированным любому партнеру, а также по органическим событиям.</li></ul> |
| **Включая** | <ul><li>**Нет данных (по умолчанию)**: отправляется только само событие без каких-либо значений.</li><li>**Значения и выручка**: отправляются все параметры события, **включая** значение выручки (если оно есть в событии).</li><li>**Значения без выручки**: отправляются все параметры, **кроме** значения выручки.</li></ul> |

3. [Необязательно] Нажмите значок **Добавить условие**<Image alt="conditional-iae-postbacks-icon.png" src="https://files.readme.io/575c9ab0dd82a125319591072b17604a7f9d1b71fff6baff4124d99edc1a7fc7-16570673855121.png" width="30px" />, чтобы <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#условные-постбэки-по-событиям-в-приложении">установить условия</Anchor> для события.
4. Нажмите **Сохранить интеграцию**.
5. [Необязательно] После сохранения интеграции, оставаясь на странице конфигурации, вы можете интегрировать с этим партнером другие свои приложения:
   1. В левом верхнем углу под именем партнера нажмите на название приложения, чтобы открыть список приложений.
   2. Выберите другое приложение из выпадающего списка.
   3. Повторите <Anchor target="_blank" href="/marketers/ru/docs/amazon-ads-campaign-configuration#integration-tab">шаги по интеграции</Anchor> для выбранного приложения.

<div id="note-1" />

> 📘 **Примечание.**
>
> **Только для приложений на iOS:** Ваш контроль над данными, передаваемыми партнеру через постбэки и <Anchor target="_blank" href="/marketers/ru/docs/about-raw-data-identifier-restrictions">отчеты</Anchor>, зависит от состояния переключателя **Расширенная конфиденциальность (для iOS 14.5+ и более поздних версий)**<Anchor target="_blank" href="/marketers/ru/docs/tiktok-for-business-advanced-srn-integration-setup#advanced-privacy">.</Anchor>

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Вкладка «Ссылки атрибуции»">

Сгенерируйте и сохраните ссылки атрибуции и отправьте их партнеру, чтобы атрибутировать определенные кампании, группы объявлений и отдельные объявления — как для кампаний по привлечению пользователей, так и для ретаргетинговых кампаний. Вы можете использовать ссылку для одной платформы или <Anchor target="_blank" href="/marketers/ru/docs/onelink-guide">OneLink</Anchor>. <Anchor target="_blank" href="/marketers/ru/docs/about-link-structure-and-parameters">Подробнее о структуре и параметрах ссылок атрибуции</Anchor>.

**Чтобы создать ссылку атрибуции,** следуйте <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#attribution-link-tab">этим инструкциям</Anchor>.

</Accordion>

<div id="cost-tab" />

<Accordion title="Вкладка «Стоимость»">

<Anchor target="_blank" href="/marketers/ru/docs/roi360-guide-cost-and-revenue-data">Данные о затратах</Anchor> для Bidease недоступны.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Вкладка «Доходы от рекламы»">

<Anchor target="_blank" href="/marketers/ru/docs/roi360-guide-ad-revenue-attribution">Доход от рекламы</Anchor> недоступен для Bidease.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Вкладка Permissions (Разрешения)">

Выберите, какие <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#permissions-tab">разрешения предоставить</Anchor> Bidease для доступа к вашим данным и выполнения различных действий.

<div id="note-2" />

> 📘 **Примечание.**
>
> Когда интеграция <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">деактивирована</Anchor>, а переключатель Разрешения все еще включен, разрешения действуют.

</Accordion>

<div data-zendesk-anchors="setting-up-bidease=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-bidease h_01HF4ED4B5QHY92B03426260QY=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-bidease h_01HF4DWFAP55JRXTR8Z65YAR68=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5 h_01HF4DWFAP4S45241VR1PJ3RFC=integration-tab activate-partner::b746d215=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 h_01HF4DWFAP9BS1G612WS5HNQ6S=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 advanced-privacy=%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B4%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8 h_01HF4DWFAQHEJATJG6DRVMKA34=%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B4%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8 transaction-id=%D0%B8%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D1%80-%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D0%B8 h_01HF4DWFAQ1Y1AVQ0EV63H5YJ1=%D0%B8%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D1%80-%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D0%B8 install-attribution=%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D1%8F-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B8 h_01HF4DWFAQQRR8XH5S7NW2NCB6=%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D1%8F-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B8 default-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E h_01HF4DWFAQG4YEEH3HMD61GEWE=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E inapp-event-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01HF4DWFAQQCM4TK3JJNMSM6RD=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01HF4DWFAQQ3C7GBA4Q4SA6G0Y=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5-1 h_01HF4DWFAQ9D9BV6PG4BEYX788=attribution-link-tab h_01HF4DWFAQT2PD4863N6EB7HHH=cost-tab h_01HF4DWFAQXMNDHWT0Y4C0M6EN=ad-revenue-tab h_01HF4DWFAQJWNFMFDEZ8XT0DM5=permissions-tab h_01HF4DWFAQJ9HRMD1FE717F1WK=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5-2" />
