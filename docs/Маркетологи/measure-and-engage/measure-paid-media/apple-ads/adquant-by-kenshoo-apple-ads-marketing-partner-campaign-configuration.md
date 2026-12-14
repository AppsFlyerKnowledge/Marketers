---
title: 'Adquant by Kenshoo — маркетинговый партнер Apple Ads: настройка кампании'
metadata:
  keywords:
    - kenshoo
    - Advertisers
    - apple search ads
    - Agencies
    - adquant
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
    - Agencies
  created_at: '2018-09-20T07:53:06Z'
  edited_at: '2026-12-10T14:19:34Z'
  id: 360001491269
  locale: ru
  section: Apple Ads
  section_id: 6551310453393
  url: https://support.appsflyer.com/hc/ru/articles/360001491269
---
> **Кратко:** Оптимизируйте кампании Apple Ads с помощью Adquant by Kenshoo. После настройки AppsFlyer отправляет постбэки в Adquant.

<div id="enabling-sending-postbacks-to-adquant-apple-ads-marketing-partner" />

## Включение отправки постбэков в Adquant (маркетинговый партнер Apple Ads)

И рекламодатели, и агентства могут включить атрибуцию для Apple Ads.

<div id="note" />

> 📘 **Примечание.**
>
> Если рекламодатель или агентство отключает атрибуцию для Apple Ads, атрибуция для этого приложения, включая отправку постбэков маркетинговым партнерам Apple Ads, прекращается.

* **Рекламодатели:** следуйте приведенным ниже инструкциям, чтобы включить атрибуцию для Apple Ads.
* **Агентства:** <Anchor target="_blank" href="/marketers/ru/docs/apple-ads-integration-setup#agency-setup">следуйте этим инструкциям</Anchor>, чтобы включить атрибуцию для Apple Ads.

<div id="configuring-adquant-by-kenshoo" />

### Настройка Adquant by Kenshoo

**Чтобы настроить Adquant:**

1. При необходимости активируйте **интеграцию с Apple Search Ads:**
   1. В AppsFlyer в боковом меню выберите **Сотрудничество** > **Маркетплейс партнёров**.
   2. Найдите и выберите партнера. Вы перенаправлены на страницу конфигурации партнера.
   3. На вкладке **Интеграция** включите **Активировать партнёра**.
   4. Нажмите **Сохранить интеграцию**.
2. **На дэшборде Apple Ads**: получите идентификатор группы кампаний Apple Ads, связанный с Adquant. Чтобы найти идентификатор, следуйте указаниям на скриншоте ниже.

   <Image align="center" alt="ASACGroupID.png" src="https://files.readme.io/722ab215c9a096628b42caefc6838dfe790d726524839c588d9e01c061620711-21589950935057.png" />
3. **В AppsFlyer настройте Adquant:**
   1. В AppsFlyer в боковом меню выберите **Сотрудничество** > **Интеграции партнеров**.
   2. Найдите Adquant by Kenshoo среди маркетинговых партнеров Apple Ads.  
      Отображается список маркетинговых партнеров.
   3. Выберите маркетингового партнера Apple Ads Adquant by Kenshoo.
   4. Установите переключатель **Активировать партнера** в положение «Включено».
   5. Введите **идентификатор кампании Apple Ads** Adquant, полученный на предыдущем шаге. Введите только цифры.
   6. В поле **action\_identifier** введите домен, используемый для отправки постбэков.
   7. [Необязательно] **Запретить передачу геолокации пользователя:** Чтобы прекратить передачу геолокации пользователя, в поле **Disable\_Country\_Sending** введите `1`.
   8. Нажмите **Сохранить**.

<div id="default-postbacks" />

### Постбэки по умолчанию

Эти постбэки начинают отправляться автоматически после активации партнера.

<div id="configuring-in-app-events-postback" />

### Настройка постбэка по событиям в приложении

**Чтобы настроить постбэки по событиям внутри приложения:**

1. Введите acion\_identifier.
2. Включите **постбэк событий в приложении**.
3. Нажмите **Add Event**, чтобы добавить в список событие SDK или событие server-to-server к списку.
4. Введите следующие параметры:

   

| Название параметра | Описание |
| --- | --- |
| <span id="appsflyer-event"></span>**AppsFlyer event (Событие AppsFlyer)** | Имя события, полученное AppsFlyer из SDK, интегрированного в приложение, или из межсерверного события.<br />**Совет**: Не нашли нужное вам событие?<ul><li>Убедитесь, что событие активировано на устройстве с неорганической установкой, и повторите поиск.</li><li>Введите его в поле **AppsFlyer event** (Событие AppsFlyer) и нажмите **Create custom** (Добавить другое). Подробнее о сопоставлении пользовательских событий <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#пользовательские-события">читайте здесь</Anchor>.</li></ul> |
| <span id="mapped-to-partner-event"></span>**mapped to partner event (сопоставлено с событием партнера)** | Уникальное имя или идентификатор каждого события, определенные партнером. <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#методы-сопоставления">Возможны следующие настройки сопоставления</Anchor>:<ul><li>**Текстовое поле**. Введите в него соответствующий идентификатор события, полученный от партнера.</li><li>**Раскрывающийся список:** Выберите наиболее подходящее предопределенное событие партнера.</li><li>**Как есть**: Отправляйте события в исходном виде, без сопоставления имени события.</li></ul> |
| <span id="for-users-from"></span>**for users from (для пользователей от)** | Выберите вариант отправки для события:<ul><li>**Только этот партнер**: постбэки отправляются только в том случае, когда событие атрибутируется этому партнеру, то есть когда пользователь, выполнивший событие, пришел от этого партнера.</li><li>**Все медиаисточники, включая органический трафик**: постбэки отправляются для событий, атрибутированных любому партнеру, а также для органических событий, то есть когда пользователь, выполнивший событие, пришел из любого медиаисточника.</li></ul> |
| <span id="including"></span>**Включая** | Выберите, <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#данные-для-включения-в-постбэки">какие данные о событиях</Anchor> следует передать партнеру в постбэке:<ul><li>**Нет значений и нет дохода**: отправляет само событие без каких-либо параметров (значений или доходов).</li><li>**Значения, нет дохода:** отправляет все параметры, **кроме** значения дохода.</li><li>**Значения и доход**: отправляет все параметры события, **включая** значение дохода (если оно есть в событии).</li></ul> |

5. Нажмите **Сохранить интеграцию**.

<div data-zendesk-anchors="enabling-sending-postbacks-to-adquant-apple-search-ads-marketing-partner=%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B8-%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%BE%D0%B2-%D0%B2-adquant-%D0%BC%D0%B0%D1%80%D0%BA%D0%B5%D1%82%D0%B8%D0%BD%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80-apple-ads h_01HKW0AW61TW7TGPB4KX4XYVCB=%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%BA%D0%B8-%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%BE%D0%B2-%D0%B2-adquant-%D0%BC%D0%B0%D1%80%D0%BA%D0%B5%D1%82%D0%B8%D0%BD%D0%B3%D0%BE%D0%B2%D1%8B%D0%B9-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80-apple-ads h_01HKW0AW61RDVXCB37PAFKAXW3=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5 configuring-adquant-by-kenshoo=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-adquant-by-kenshoo h_01HKW0AW61QT8823TXVYB7JWTC=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-adquant-by-kenshoo default-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E h_01HKW0AW61EKKGK1NSKBDXSDJC=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E configuring-inapp-events-postback=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%B2-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B8 h_01HKW0AW6184ZH4H6JEJPBNXSH=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B0-%D0%BF%D0%BE-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%B2-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B8" />
