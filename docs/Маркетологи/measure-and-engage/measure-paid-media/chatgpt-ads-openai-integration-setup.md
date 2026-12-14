---
title: Настройка интеграции с ChatGPT Ads (OpenAI)
metadata:
  keywords:
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  created_at: '2026-07-05T13:42:23Z'
  edited_at: '2026-12-10T14:24:33Z'
  id: 48439655791249
  locale: ru
  section: Measure paid media
  section_id: 6550990672401
  url: https://support.appsflyer.com/hc/ru/articles/48439655791249
---
> **Краткий обзор:** ChatGPT Ads — рекламная платформа OpenAI и интегрированный партнер AppsFlyer . Настройте интеграцию, чтобы измерять и атрибутировать установки мобильного приложения, события внутри приложения и конверсии на веб-сайте, полученные из ваших кампаний ChatGPT Ads.

<div id="about-the-integration-with-chatgpt-ads" />

## Об интеграции с ChatGPT Ads

Интеграция AppsFlyer с ChatGPT Ads (OpenAI) позволяет измерять и атрибутировать установки приложений, события внутри приложения, события в приложении и конверсии на веб-сайте, полученные в результате ваших кампаний в ChatGPT Ads. Он поддерживает измерение как мобильного приложения, так веб-сайтов.

* **Мобильное приложение** — AppsFlyer атрибутирует установки и повторные взаимодействия вашим кампаниям ChatGPT Ads, а также отправляет постбэки о событиях внутри приложения.
* **Веб-сайт** — AppsFlyer передает веб-события (например, просмотры страниц, просмотры контента и покупки), зафиксированные с помощью Web SDK AppsFlyer , в Conversions API (CAPI) сервиса ChatGPT Ads — в дополнение к JavaScript-пикселю ChatGPT Ads (или вместо него).

Если вы также запускаете на своем сайте пиксель ChatGPT Ads, ChatGPT Ads выполняет дедупликацию серверных событий (отправленных через Conversions API, или CAPI) с событиями пикселя с помощью общего идентификатора события, поэтому вы можете параллельно запускать CAPI и пиксель, не завышая количество конверсий.

Укажите этот общий идентификатор как `af_customer_event_id` в полезной нагрузке события, которое вы отправляете в AppsFlyer. См. [Интеграция вашего сайта](#интегрируйте-свой-сайт) ниже.

<div id="set-up-the-integration" />

## Настройка интеграции

Настройте интеграцию отдельно для каждого мобильного приложения и веб-сайта, которые вы хотите измерять. Для каждого из них вам понадобятся ID пикселя и API -ключ из вашего аккаунта в Ads Manager ChatGPT Ads (OpenAI).

**Необходимые условия:**

* Перед настройкой интеграция создайте аккаунт в ChatGPT Ads.
* Ваши мобильное и веб-приложения настроены в AppsFlyer. <Anchor target="_blank" href="/marketers/ru/docs/adding-an-app-to-appsflyer">Узнать больше</Anchor>

**Для настройки интеграции:**

1. **Чтобы активировать:** В AppsFlyer в боковом меню выберите **Сотрудничество** > **Партнерские интеграции** > **Marketplace** .  
   **Чтобы отредактировать:** В AppsFlyer в боковом меню выберите **Сотрудничество** > **Партнерские интеграции** > **Активные интеграции** .
2. Настройте интеграцию для вашего:

* [**Мобильное приложение**](#интегрируйте-свое-мобильное-приложение) — атрибуция установок, повторных взаимодействий и события в приложении кампаниям ChatGPT Ads.
* [**Веб-сайт**](#интегрируйте-свой-сайт) — передача событий веб-конверсии в Conversions API для ChatGPT Ads с дедупликацией данных относительно пикселя ChatGPT Ads.

<div id="integrate-your-mobile-app" />

## Интегрируйте свое мобильное приложение

Чтобы настроить атрибуцию и постбэки событий в приложении для ChatGPT Ads, потребуются следующие действия в вашем мобильном приложении.

**Чтобы интегрировать ваше мобильное приложение:**

1. В AppsFlyer в боковом меню выберите **Сотрудничество** > **Партнерские интеграции** > **Marketplace** .
2. Выберите свое мобильное приложение из выпадающего меню.  
   **Примечание:** Вам потребуется повторить эти действия для каждой платформы, на которой работает ваше приложение (например, для версий на Android и iOS) .
3. Найдите **ChatGPT Ads (OpenAI)** и нажмите **«Интегрировать»** .
4. Выполните настройку на вкладках, как описано ниже.

<div id="integration-tab" />

<Accordion title="Вкладка «Интеграция»">

<div id="activate-partner" />

#### Активация партнера

**Чтобы активировать интеграцию:**

Включите переключатель **Активировать партнёра**.

**Важно!** Переключатель **должен оставаться включенным,** пока вы работаете с ChatGPT Ads. Деактивация интеграции отключит атрибуцию и постбэки для ваших кампаний.  
Подробнее об <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">активации партнёров</Anchor>.

<div id="general-settings" />

#### Общие настройки

Введите следующие учетные данные:

* **ID пикселя** — пиксель создается в вашем ChatGPT Ads Manager. Получите его на вкладке «Конверсии» в вашем аккаунте Ads Manager.
* **Ключ API** — ключ API необходим для аутентификации вызовов Events API . Получите его на вкладке «Конверсии» в вашем аккаунте ChatGPT Ads Manager.   
  **Примечание:** Убедитесь, что используете ключ конверсий API , а не ключ API для управления рекламой, поскольку требуемые права привязаны именно к ключу CAPI.

<div id="note" />

<div id="advanced-privacy" />

##### **Расширенные настройки конфиденциальности**

Переключатель Advanced Privacy (AP) определяет, как события отправляются в OpenAI для пользователей iOS (14.5 и выше), которые не сделали свой IDFA доступным:

* Advanced Privacy **отключена**: события отправляются со всеми доступными идентификаторами пользователя (IP-адреса, user agent и т. д.), даже если IDFA недоступен.
* Advanced Privacy **включена**: отправляются только события, атрибутированные к `openai_int`, и эти постбэки содержат только данные атрибуции. Перед отправкой из постбэка удаляются все идентификаторы уровня пользователя.

<div id="advanced-matching-data-sharing" />

##### **Обмен данными Advanced Matching**

Включите этот параметр, чтобы передавать в ChatGPT Ads поля расширенного сопоставления, такие как хешированные адреса электронной почты, номера телефонов, имена и фамилии, если эти поля содержатся в данных о событиях, отправляемых в AppsFlyer. Более подробную информацию см. здесь: <Anchor target="_blank" href="/marketers/ru/docs/advanced-matching-data-sharing">Обмен данными с расширенным сопоставлением</Anchor>.

<div id="default-postbacks" />

#### Постбэки по умолчанию

Постбэк — это уведомление, передаваемое напрямую между серверами (server-to-server), которое AppsFlyer отправляет в ChatGPT Ads для отчета об атрибутированном событии (например, об установке или действии в приложении). В этом разделе отображаются ваши постбэки. Узнайте, как <Anchor target="_blank" href="/marketers/ru/docs/set-up-re-attribution-window">настроить постбэки для установки и реатрибуции</Anchor> .

Узнать больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#default-postbacks">настройке постбэков по умолчанию</Anchor> .

<div id="in-app-event-settings" />

#### Настройки внутренних событий приложения

Чтобы отправлять постбэки о событии в приложении в ChatGPT Ads, введите необходимые учетные данные:

* ID пикселя:
* Ключ API

Подробности см. в разделе [«Общие настройки»](#общие-настройки) выше.

<div id="in-app-event-postbacks" />

#### Постбэки по внутренним событиям приложения

Настройте отправку постбэков о событии в ChatGPT Ads. <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration">Узнать больше</Anchor>

**Активируйте постбэки по событиям в приложении.**

Включите переключатель **постбэков для событий в приложении** .

**Окно постбэков по внутренним событиям**

Определите период после установки, повторной атрибуции или повторного вовлечения, в течение которого AppsFlyer отправляет постбэки событий в приложении в ChatGPT Ads. <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration">Узнать больше</Anchor>

**Составьте карту событий**

Чтобы ваши события соответствовали событиям в ChatGPT Ads, сопоставьте названия событий. <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#сопоставление-событий">Узнать больше</Anchor>

ChatGPT Ads поддерживает следующие стандартные события, а также любое **пользовательское** резервное событие, не включенное в список ниже:

| Название события ChatGPT Ads | Когда использовать |
| --- | --- |
| page\_viewed | Пользователь переходит на важную страницу или просматривает её. |
| contents\_viewed | Пользователь просматривает конкретный товар, объявление, статью или единицу контента. |
| items\_added | Пользователь добавляет один или несколько товаров в корзину, комплект или подборку. |
| checkout\_started | Пользователь начинает оформление заказа. |
| order\_created | Покупка завершена |
| registration\_completed | Пользователь завершает регистрацию учетной записи или событие. |
| lead\_created | Пользователь отправляет форму для сбора лидов или запрашивает обратную связь. |
| appointment\_scheduled | Пользователь записывается на встречу, заказывает демонстрацию или консультацию. |
| trial\_started | Начался бесплатный пробный период |
| subscription\_created | Начинается платная подписка. |
| app\_opened | Мобильное приложение открыто. |
| custom | Любое событие, не охваченное стандартной таксономией. |

**Устранение дубликатов событий**

Если вы также используете пиксель ChatGPT Ads на своем сайте, отправляйте один и тот же идентификатор события и в AppsFlyer, и в ChatGPT Ads, чтобы AppsFlyer мог дедуплицировать события:

* Добавьте `af_customer_event_id` в полезную нагрузку события, которое вы отправляете в AppsFlyer: внутри eventValue для Web SDK или event\_value для S2S API (server-to-server).
* Передавайте то же значение в соответствующем событии Pixel.

AppsFlyer передает это значение в ChatGPT Ads как идентификатор события. Затем ChatGPT Ads использует его, чтобы дедуплицировать серверное событие, полученное от AppsFlyer, с событием пикселя, чтобы AppsFlyer засчитал конверсию один раз.

Если вы не отправляете `af_customer_event_id`, AppsFlyer автоматически генерирует идентификатор события. Этот идентификатор не будет совпадать с вашими событиями Pixel.

Дополнительную информацию см. в разделе «Интеграция AppsFlyer Web SDK».

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Вкладка «Ссылки атрибуции»">

ChatGPT Ads (OpenAI) поддерживают ссылки для атрибуции.

<div id="choose-your-attribution-type" />

#### Выберите тип атрибуции

Решите, хотите ли вы:

1. Направлять пользователей напрямую в магазин приложений. Если да, вам потребуется создать либо ссылку атрибуции для одной платформы, либо <Anchor target="_blank" href="/marketers/ru/docs/onelink-guide">OneLink</Anchor> в качестве конечного URL-адреса — в зависимости от потребностей вашей кампании и настроек таргетинга.   

   ИЛИ
2. Использовать целевую страницу в качестве места назначения рекламы, а затем использовать <Anchor target="_blank" href="/marketers/ru/docs/onelink-smart-script-overview">Smart Script</Anchor> или <Anchor target="_blank" href="/marketers/ru/docs/smart-banners-mobile-web-to-app-for-marketers">Smart Banner</Anchor>, чтобы направить пользователя в магазин приложений или Google Play (при этом создавая ссылку, которая обеспечит атрибуцию).

<div id="select-parameters" />

#### Выберите параметр

Выберите параметры ссылки атрибуции, которые вы хотите включить.

* Выберите параметры ссылки атрибуции, которые хотите включить (например, **Название кампании** и **идентификатор сайта**), и задайте **окно атрибуции/лукбэк по кликам** (7 дней — рекомендуемое AppsFlyer значение по умолчанию). AppsFlyer автоматически генерирует ссылку атрибуции, которую можно использовать в рекламных кампаниях ChatGPT.
* Следующие параметры URL-адреса могут автоматически заполняться в ChatGPT с помощью этих динамических макросов URL:
  * `af_partner_account_id={ad_account_id}`
  * `af_c_id={campaign_id}`
  * `af_adset_id={ad_group_id}`
  * `af_ad_id={ad_id}`
  * `clickid={oppref}`
* Макросы поля названия не поддерживаются.

<div id="important" />

> 🚧 **Важно!**
>
> * Чтобы AppsFlyer мог зафиксировать идентификатор клика из ChatGPT Ads и отправить его обратно в ChatGPT Ads, обязательно используйте `clickid={oppref}`, если ваши объявления ведут напрямую в магазин приложений или Google Play. Если целевая страница объявления — лендинг со Smart Script, убедитесь, что входящий параметр `oppref` сохраняется и сопоставляется с `clickid` в исходящем URL-адресе.
> * ChatGPT Ads обрабатывает макросы (например, `{campaign_id}`) только тогда, когда соответствующие параметры указаны в поле **Tracking parameters**, а не в поле **Ad destination URL**. Вставьте параметры запроса (например, `af_c_id={campaign_id}`) в поле **Tracking parameters**, а поле **Ad destination URL** используйте только для самого URL-адреса назначения.

**Примечание:** Созданная ссылка содержит `openai_int` (идентификатор интеграции ChatGPT Ads в AppsFlyer).

<Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#attribution-link-tab">Подробнее о ссылках атрибуции</Anchor>.

</Accordion>

<div id="cost-tab" />

<Accordion title="Вкладка «Стоимость»">

В настоящее время для ChatGPT Ads нет интеграции с API затрат.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Вкладка «Доходы от рекламы»">

Данные о доходах от рекламы невозможно получить из ChatGPT Ads. Используйте постбэки или сигналы UA для передачи данных о доходах с целью оптимизации кампании.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Вкладка Permissions (Разрешения)">

Включите **Разрешения для рекламной сети** , чтобы предоставить сотрудникам команды ChatGPT Ads доступ к вашим данным. После активации выберите, какие конкретные права предоставить, например: настройка интеграции, доступ к отчётам по удержанию и когорте или просмотр агрегированных данных по конверсиям и доходу. Обратите внимание: даже если атрибуция для ChatGPT Ads отключена, вы по-прежнему можете предоставить разрешения.

Узнать больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#permissions-tab">разрешениях</Anchor> .

</Accordion>

<div id="integrate-your-website" />

## Интегрируйте свой сайт

Используйте следующие шаги, чтобы настроить серверную пересылку событий на ChatGPT Ads для вашего сайта.

**Для интеграции вашего сайта:**

1. В AppsFlyer в боковом меню выберите **Сотрудничество** > **Партнерские интеграции** > **Marketplace** .
2. Выберите ваше веб-приложение из выпадающего меню.
3. Найдите **ChatGPT Ads (OpenAI)** и нажмите **«Интегрировать»** .
4. Завершите настройку на вкладке интеграция , как описано ниже.

<div id="integration-tab::2739744d" />

<Accordion title="Вкладка «Интеграция»">

<div id="activate-partner-1" />

#### Активация партнера

**Чтобы активировать интеграцию:**

Включите переключатель **Активировать партнёра**.

**Важно!** Переключатель **должен оставаться включенным,** пока вы работаете с ChatGPT Ads. Деактивация интеграции отключит пересылку события для вашего сайта.  
Подробнее об <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">активации партнёров</Anchor>.

<div id="in-app-event-settings-1" />

#### Настройки внутренних событий приложения

Чтобы иметь возможность отправлять постбэки о событии в ChatGPT Ads, введите следующие учетные данные:

* **ID пикселя** — пиксель создается в вашем ChatGPT Ads Manager. Получите его на вкладке «Конверсии» в вашем аккаунте Ads Manager.
* **Ключ API** — ключ API необходим для аутентификации вызовов Events API . Получите его на вкладке «Конверсии» в вашем аккаунте ChatGPT Ads Manager.

**Обмен данными с расширенным сопоставлением:** Включите передачу полей расширенного сопоставления — хэшированного email, номера телефона, имени и фамилии — в ChatGPT Ads, если эти поля включены в данные о событии, отправляемые в AppsFlyer. Более подробную информацию см. здесь: <Anchor target="_blank" href="/marketers/ru/docs/advanced-matching-data-sharing">Обмен данными с расширенным сопоставлением</Anchor>.

<div id="in-app-event-postbacks-1" />

#### Постбэки по внутренним событиям приложения

Настройте отправку постбэков о внутреннее событие приложения, in-app событие в ChatGPT Ads. <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration">Узнать больше</Anchor>

**Чтобы включить постбэки события:**

Включите переключатель **постбэков для событий в приложении** .

**Составьте карту событий**

Настройте отправку постбэков о событии в ChatGPT Ads. . <Anchor target="_blank" href="/marketers/ru/docs/in-app-event-postback-configuration#сопоставление-событий">Узнать больше</Anchor>

</Accordion>

<div id="h_01KWVSPJ9WATTRLNK" />

<Accordion title="Вкладка «Ссылки атрибуции»">

ChatGPT Ads (OpenAI) не использует внешние ссылки атрибуции для интеграции сайтов. Web SDK от AppsFlyer отслеживает веб-события и передает их напрямую в Conversions API ChatGPT Ads, поэтому настройка атрибуции на основе ссылок не требуется.

</Accordion>

<div id="h_01KWVSPJ9WCOST" />

<Accordion title="Вкладка «Стоимость»">

Данные о стоимости недоступны для интеграций сайтов с ChatGPT Ads.

</Accordion>

<div id="h_01KWVSPJ9WADREV" />

<Accordion title="Вкладка «Доходы от рекламы»">

Данные о рекламной выручке недоступны для веб-интеграций с ChatGPT Ads.

</Accordion>

<div id="h_01KWVSPJ9WPERM" />

<Accordion title="Вкладка Permissions (Разрешения)">

Настройки разрешений недоступны для интеграции сайтов с ChatGPT Ads.

</Accordion>

<div id="traits-and-limitations" />

## Характеристики и ограничения

| Характеристика | Описание |
| --- | --- |
| Поддерживаемые страны | <Anchor target="_blank" href="https://help.openai.com/en/articles/20001245-ads-manager-availability">Список стран</Anchor>, где доступен ChatGPT Ads Manager. |

<div id="see-also" />

> 📄 **См. также**
>
> * <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner">Интеграции партнеров</Anchor>

<div data-zendesk-anchors="about-the-integration=%D0%BE%D0%B1-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8-%D1%81-chatgpt-ads h_01KWS8SS8RE2VQ275MFB7CT39J=%D0%BE%D0%B1-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8-%D1%81-chatgpt-ads set-up-the%20integration=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8 h_01H95QTA3Z5HXW39AHAF8FMFWH=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8 integrate-your-mobile-app=%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B8%D1%80%D1%83%D0%B9%D1%82%D0%B5-%D1%81%D0%B2%D0%BE%D0%B5-%D0%BC%D0%BE%D0%B1%D0%B8%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5 h_01KWVBQG0G85W6QJ8AT2520GTX=%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B8%D1%80%D1%83%D0%B9%D1%82%D0%B5-%D1%81%D0%B2%D0%BE%D0%B5-%D0%BC%D0%BE%D0%B1%D0%B8%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5 h_01KWVK5J7FBA81238JD4AD0219=integration-tab activate-partner=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 h_01H95QTA3ZGEM34HY1A7NC8NX7=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 general-settings=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01KWVKHV36H34XCHYBFRHNF8TB=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01M39MMERMEBK470T0NDCVRN2E=%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BA%D0%BE%D0%BD%D1%84%D0%B8%D0%B4%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8 h_01M39MP266X5KME19RBVQZRDE6=%D0%BE%D0%B1%D0%BC%D0%B5%D0%BD-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%BC%D0%B8-advanced-matching default-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E h_01KWVKZJ7AZ8Z4CFM8J0PV071A=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E inapp-event-settings=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01JTDP2T0BFP5WP03X5EMXVAWA=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F inapp-event-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01KWVMZC74AQSN7BDQP2QQWBT4=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01KWVK5J7FE0ZF74NGXKSASMBV=attribution-link-tab h_01_choose-your-attribution-type=%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D1%82%D0%B8%D0%BF-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8 choose-your-attribution-type=%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D1%82%D0%B8%D0%BF-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8 h_01_select-parameters=%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80 select-parameters=%D0%B2%D1%8B%D0%B1%D0%B5%D1%80%D0%B8%D1%82%D0%B5-%D0%BF%D0%B0%D1%80%D0%B0%D0%BC%D0%B5%D1%82%D1%80 h_01M254BFC0V68RJ6B903D8XKD3=%D0%B2%D0%B0%D0%B6%D0%BD%D0%BE h_01KWVK5J7FK8BAQKEMNA35ABPY=cost-tab h_01KWVK5J7FQRYXQ9FGCWHWY16T=ad-revenue-tab h_01KWVK5J7G3E8NSNDG4CR9FA7N=permissions-tab integrate-your-website=%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B8%D1%80%D1%83%D0%B9%D1%82%D0%B5-%D1%81%D0%B2%D0%BE%D0%B9-%D1%81%D0%B0%D0%B9%D1%82 h_01KWVSJRYSQEH12C5RH7BN4CC2=%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B8%D1%80%D1%83%D0%B9%D1%82%D0%B5-%D1%81%D0%B2%D0%BE%D0%B9-%D1%81%D0%B0%D0%B9%D1%82 h_01KWVSPJ9WJERF84ZNGTS7P0HZ=integration-tab::2739744d activate-partner::3c5a91e7=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0-1 h_01KWVSPJ9WBQ2AS5JZPTJZPTRG=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0-1 inapp-event-settings::a3adef08=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-1 h_01KWVSPJ9WV7ZQZD00ZB7T639X=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-1 inapp-event-postbacks::c3d06354=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-1 h_01KWVSPJ9WA7Q1M281Q5NBYHV7=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-1 attribution-link-tab::3e2b1646=h_01KWVSPJ9WATTRLNK cost-tab::c486dc3c=h_01KWVSPJ9WCOST ad-revenue-tab::84884d8a=h_01KWVSPJ9WADREV permissions-tab::6f805250=h_01KWVSPJ9WPERM traits-and-limitations=%D1%85%D0%B0%D1%80%D0%B0%D0%BA%D1%82%D0%B5%D1%80%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B8-%D0%B8-%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F h_01KX3DAS0FBTKGKE7CZJTDTY2X=%D1%85%D0%B0%D1%80%D0%B0%D0%BA%D1%82%D0%B5%D1%80%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B8-%D0%B8-%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F h_01KWVT1XJ2FKP1CACRV24C1R8E=%D1%81%D0%BC-%D1%82%D0%B0%D0%BA%D0%B6%D0%B5" />
