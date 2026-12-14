---
title: Pinterest — создание интеграции мобильного приложения
metadata:
  keywords:
    - Pinterest
    - Advertisers
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-shay-maoz
    - Marketers
    - Mobile Attribution
  created_at: '2016-11-09T12:51:03Z'
  edited_at: '2026-12-10T14:22:46Z'
  id: 216912786
  locale: ru
  section: Pinterest
  section_id: 6551388216337
  url: https://support.appsflyer.com/hc/ru/articles/216912786
---
> **Краткий обзор.** Pinterest, интегрированный партнер AppsFlyer, является одним из основных источников трафика для блогеров и брендов. Pinterest предлагает мобильную атрибуцию как по кликам, так и по просмотрам. Кроме того, Pinterest также предлагает ретаргетинг по кликам, который можно записывать с помощью AppsFlyer.

<div id="note" />

> 📘 **Примечание.**
>
> * Приняв Условия использования рекламы Pinterest, примите Правила и условия измерения мобильного трафика Pinterest <Anchor target="_blank" href="https://ads.pinterest.com/terms/app_install/">здесь</Anchor>.
> * Pinterest требует от поставщиков услуг атрибуции удалять свои данные уровня пользователей через <Anchor target="_blank" href="/marketers/ru/docs/user-level-data-retention#установленные-партнерами-сроки-хранения-данных">6 месяцев после установки</Anchor>. Это означает, что события этих пользователей, которые произошли через 6 месяцев после установки приложения, считаются органическими. Агрегированные данные за прошлое время не изменяются.
> * С 4 сентября 2023 года Pinterest требует от поставщиков услуг атрибуции <Anchor target="_blank" href="/marketers/ru/docs/about-raw-data-identifier-restrictions#ограничения-медиа-источников">ограничивать доступность некоторых полей в отчетах по необработанным данным</Anchor>, чтобы сохранить конфиденциальность пользователей и обеспечить соответствие нормативным требованиям.

<div id="set-up-pinterest" />

## Настройка Pinterest

**Необходимые условия.** Если у вас нет аккаунта, перед настройкой интеграции обратитесь к партнеру и откройте у него аккаунт.

**Чтобы активировать интеграцию:**

1. В AppsFlyer перейдите на вкладку **Сотрудничество > Интеграции партнеров > Маркетплейс партнёров** .  
   (**Чтобы изменить существующую интеграцию:** перейдите на вкладку **Сотрудничество > Интеграции партнеров > Активные интеграции** .)
2. Выберите соответствующее приложение.
3. Нажмите **Настроить интеграцию**.
4. При **первом посещении** этой страницы включите **Активировать партнера**, чтобы настроить параметры вкладки интеграции.   
   **Примечание:** Переключатель **должен оставаться включенным (активным), пока вы работаете с партнером**. <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">Узнать больше</Anchor>
5. Завершите настройку, используя соответствующие вкладки, как описано ниже. Узнать больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner">партнерских интеграциях.</Anchor>

<div id="integration-tab" />

<Accordion title="Вкладка «Интеграция»">

<div id="activate-partner" />

### Активация партнера

При **первом посещении** вам нужно включить переключатель **Активировать партнера**, чтобы начать настройку параметров вкладки интеграции. Этот переключатель должен быть активирован все время, пока вы работаете с этим партнером.  
Дополнительная информация по активации партнеров доступна <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">здесь</Anchor>.

<div id="general-settings" />

### Общие настройки

Ниже приведены общие настройки вкладки интеграции в Pinterest.

**Активация атрибуции по просмотрам**

Включите эту опцию, если хотите атрибутировать установки по просмотрам с Pinterest. На вкладке «Ссылка атрибуции» (описана ниже) имеется шкала для окна атрибуции по просмотрам.

**Обмен данными расширенного сопоставления**

Включите этот параметр, чтобы передавать в Pinterest поля Advanced Matching, такие как хешированный email, хешированный номер телефона, хешированное имя и хешированная фамилия, если эти поля включены в информацию о событии, отправляемую в AppsFlyer. Более подробную информацию см. здесь: <Anchor target="_blank" href="/marketers/ru/docs/advanced-matching-data-sharing">Обмен данными с расширенным сопоставлением</Anchor>.

<div id="in-app-events-settings" />

### In-App Events Settings (Настройки внутренних событий приложения)

Чтобы отправлять в Pinterest постбэки по внутренним событиям приложения, необходимо ввести идентификатор тега. Эти учетные данные будут включены в постбэки событий, отправляемые в Pinterest.

* **Идентификатор рекламного аккаунта** — уникальный идентификатор вашего аккаунта Pinterest.
* **Токен доступа** - Токен доступа, созданный в Pinterest.

Идентификатор рекламного аккаунта и токен доступа можно найти непосредственно в интерфейсе Pinterest Ads Manager (см. [документацию Pinterest](https://developers.pinterest.com/docs/api-features/tracking-conversions/#getting-your-access-token-and-ad-account-id)).  Если вам нужна помощь, обратитесь в команду Pinterest.

**Укажите учетные данные Pinterest:**

1. В AppsFlyer на странице Pinterest **Активная интеграция** > вкладка **Интеграция** прокрутите до раздела **Настройки событий в приложении.**
2. Введите значения ID рекламного аккаунта и токена доступа в соответствующие поля.

<div id="legacy-set-tag-id" />

#### Идентификатор тега

**Чтобы получить Tag ID и настроить постбэки событий в приложении:**

1. В бизнес-аккаунте Pinterest перейдите в раздел «Реклама» > «Конверсии» и скопируйте идентификатор тега.  
   Если у вас еще нет тега, нажмите Create Tag и завершите процесс создания. Скопируйте новый тег.
2. В AppsFlyer на странице Pinterest **Активная интеграция** > вкладка **Интеграция** прокрутите до раздела **Настройки событий в приложении** и введите Pinterest Tag ID.

<div id="in-app-event-postbacks" />

### Постбэки по внутренним событиям приложения

В этом разделе можно сопоставить события AppsFlyer с Pinterest посредством постбэков.

1. В AppsFlyer откройте настройки интеграции с Pinterest и прокрутите страницу до раздела **Постбэки событий в приложении.**
2. Включите **Постбэки во внутренним событиям приложения**.
3. https://files.readme.io/8d5c3b6d1dd7542860d58b2cff8581a8eb72880764b730a4c87b8161eb04edab-360001712765.png
4. Выберите настройки постбэков и маппинг событий.

| Имя параметра | Описание |
| --- | --- |
| <span id="appsflyer-event-name"></span>**Имя события в SDK** | Имя события, которое AppsFlyer получает из SDK, интегрированного в ваше приложение, или из межсерверных событий.   <br />**Совет** — если нужного события нет в списке, активируйте его на устройстве с неорганической установкой и проверьте список еще раз. |
| <span id="partner-event-name"></span>**Идентификатор события партнера** | Уникальное имя события, заданное на стороне Pinterest. Имена событий Pinterest приведены в <Anchor target="_blank" href="https://developers.pinterest.com/docs/api-features/track-conversion-events/#understand-conversion-events">документации Pinterest.</Anchor> |
| <span id="to-users-from"></span>**Пользователям из** | <ul><li>**- Только события, атрибутированные этому партнеру**: партнер будет получать сведения о событиях **только** тех пользователей, которые ему атрибутированы.</li><li>**- События, атрибутированные любому партнеру или органические**: партнер будет получать сведения о событиях всех пользователей, которые есть в вашей базе.</li></ul> |
| <span id="including"></span>**преимущества** | Выберите, передается ли партнеру в постбэке доход от события или значения параметров, либо эти данные не включаются.<br /><br />AppsFlyer может отправлять партнеру все параметры насыщенного события в приложении, кроме параметра выручки, который содержится в параметре **af\_revenue**. Или AppsFlyer может отправлять все параметры, включая значение выручки (если оно есть в событии). |

5. Чтобы добавить в список событие, определенное в SDK, нажмите **Add Event** (Добавить событие).

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Вкладка «Ссылки атрибуции»">

Сгенерируйте и сохраните ссылки атрибуции и отправьте их партнеру, чтобы атрибутировать определенные кампании, группы объявлений и отдельные объявления — как для кампаний по привлечению пользователей, так и для ретаргетинговых кампаний. Вы можете использовать либо ссылку для конкретной платформы, либо <Anchor target="_blank" href="/marketers/ru/docs/onelink-guide">OneLink</Anchor>.  
<Anchor target="_blank" href="/marketers/ru/docs/about-link-structure-and-parameters">Подробнее о структуре и параметрах ссылок атрибуции</Anchor>.

**Чтобы создать ссылку атрибуции,** следуйте <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#attribution-link-tab">этой инструкции</Anchor>.

<div id="attribution-link-for-retargeting-campaign" />

#### Ссылка атрибуции для кампании ретаргетинга

Pinterest рекомендует использовать для кампаний ретаргетинга ссылки атрибуции в соответствии с ОС. Выберите опцию **Использовать одноплатформенную ссылку** и добавьте необходимые параметры в ссылку атрибуции ретаргетинга.

<div id="deep-link-url" />

#### URL-адрес диплинка

<div id="note-1" />

> 📘 **Примечание.**
>
> Диплинки, содержащиеся в пине, будут работать корректно только в том случае, если ваше приложение включено в список разрешений Pinterest.
> Обратитесь к представителю Pinterest или [отправьте электронное письмо по адресу apps@pinterest.com](mailto:apps@pinterest.com), чтобы получить доступ к диплинкингу.

Используйте это поле, если ссылка предназначена для прямого перехода пользователей к какому-либо конкретному действию в вашем приложении.

</Accordion>

<div id="cost-tab" />

<Accordion title="Вкладка «Стоимость»">

Установив стоимость в Pinterest, не меняйте название запущенной кампании, блока рекламы или отдельного объявления, а также не используйте динамические макросы с параметром названия кампании, поскольку это может привести к серьезным расхождениям или отсутствию данных о затратах.

<div id="enabling-and-testing-pinterest-integration" />

### Активация и тестирование интеграции Pinterest

AppsFlyer получает информацию о затратах через API. Подробную информацию о поддерживаемых параметрах, метриках и функциях см. в таблице <Anchor target="_blank" href="/marketers/ru/docs/roi360-cost-aggregation-overview#ad-networks-supporting-cost-api">интеграции затрат рекламной сети</Anchor>. **Примечание**. Для получения сведений о затратах требуется подписка ROI360.

**Чтобы включить API данных о расходах**:

* Следуйте <Anchor target="_blank" href="/marketers/ru/docs/set-up-roi360-cost-api-to-measure-cost-data#enable-cost-api">этим инструкциям по интеграции</Anchor>.

<div id="cost-data-sync-status" />

### Статус синхронизации данных о затратах

<Anchor target="_blank" href="/marketers/ru/docs/set-up-roi360-cost-api-to-measure-cost-data#статус-api-затрат">Просмотреть статус API данных о затратах</Anchor> и время последнего получения AppsFlyer соответствующих данных о затратах можно либо на дэшборде статуса интеграции данных о затратах (и доходах от рекламы), либо на дэшборде конкретной рекламной сети.

<div id="stop-pinterest-cost-sync" />

### Остановка синхронизации расходов Pinterest

**Чтобы удалить связанную учетную запись:**

* <Anchor target="_blank" href="/marketers/ru/docs/set-up-roi360-cost-api-to-measure-cost-data#deleting-connected-accounts-in-the-cost-tab">В столбце действий наведите курсор на аккаунт и нажмите ***Удалить подключение***</Anchor>. После его удаления AppsFlyer перестанет получать данные о расходах. Удаление подключения не влияет на исторические данные.

<div id="ad-revenue-tab" />

<Accordion title="Вкладка «Доходы от рекламы»">

Этот партнер не поддерживает данные о доходах от рекламы.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Вкладка Permissions (Разрешения)">

На этой вкладке вы можете выбрать разрешения для предоставления Pinterest. Обратите внимание, что даже если атрибуция отключена для Pinterest, вкладка разрешений остается активной, и вы можете предоставить Pinterest права управления.

Узнайте больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#permissions-tab">разрешениях, которые вы можете предоставить Pinterest</Anchor>.

</Accordion>

</Accordion>

<div id="troubleshooting" />

## Устранение неполадок

Сообщение об ошибке на вкладке «Затраты»: *Соответствующие данные отсутствуют* означает, что аккаунт Pinterest, который вы подключили к AppsFlyer, не является правильным аккаунтом Pinterest. Не найдено данных, соответствующих приложению. Вам следует войти в Pinterest с другими учетными данными

<div data-zendesk-anchors="h_01H95QTA3ZZ9GJW9EN1VZ01TH2=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5 set-up-pinterest=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-pinterest h_01H95QTA3Z5HXW39AHAF8FMFWH=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-pinterest h_01H95QTA3ZNQWBRA86E6TRQ46Y=integration-tab activate-partner=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 h_01H95QTA3ZGEM34HY1A7NC8NX7=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 general-settings=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01H95QTA3Z0NW9V51D8J7MHEX0=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 inapp-events-settings=in-app-events-settings-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01JTDP2T0BFP5WP03X5EMXVAWA=in-app-events-settings-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D1%85-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F %5Blegacy%5D-set-tag-id=%D0%B8%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D1%80-%D1%82%D0%B5%D0%B3%D0%B0 h_01JTMX6DD0G101KC0HQ0D34S48=%D0%B8%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%D0%BE%D1%80-%D1%82%D0%B5%D0%B3%D0%B0 inapp-event-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01JTDP2T0BTW986GN5HSWPR3JH=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D1%8F%D0%BC-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01H95QTA3ZT7PVGAJW5AKPC186=attribution-link-tab attribution-link-for-retargeting-campaigns=%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B0-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%B0%D0%BC%D0%BF%D0%B0%D0%BD%D0%B8%D0%B8-%D1%80%D0%B5%D1%82%D0%B0%D1%80%D0%B3%D0%B5%D1%82%D0%B8%D0%BD%D0%B3%D0%B0 h_01H95QTA3ZPQZ422AB2JBZAS07=%D1%81%D1%81%D1%8B%D0%BB%D0%BA%D0%B0-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8-%D0%B4%D0%BB%D1%8F-%D0%BA%D0%B0%D0%BC%D0%BF%D0%B0%D0%BD%D0%B8%D0%B8-%D1%80%D0%B5%D1%82%D0%B0%D1%80%D0%B3%D0%B5%D1%82%D0%B8%D0%BD%D0%B3%D0%B0 deep-link-url=url-%D0%B0%D0%B4%D1%80%D0%B5%D1%81-%D0%B4%D0%B8%D0%BF%D0%BB%D0%B8%D0%BD%D0%BA%D0%B0 h_01H95QTA3ZT23CYTCE2V3728MD=url-%D0%B0%D0%B4%D1%80%D0%B5%D1%81-%D0%B4%D0%B8%D0%BF%D0%BB%D0%B8%D0%BD%D0%BA%D0%B0 h_01H95QTA3ZYHQED2T5B2FA5PV8=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5-1 h_01H95QTA3Z3XJDM5YRXFK7DA0E=cost-tab enabling-and-testing-pinterest-integration=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8-pinterest h_01H95QTA3ZZ56R8EZBJY1ESX5W=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8-pinterest cost-data-sync-status=%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%BE-%D0%B7%D0%B0%D1%82%D1%80%D0%B0%D1%82%D0%B0%D1%85 h_01H95QTA3ZST8WS3TAR79H06FM=%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%BE-%D0%B7%D0%B0%D1%82%D1%80%D0%B0%D1%82%D0%B0%D1%85 stop-pinterest-cost-sync=%D0%BE%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%D1%80%D0%B0%D1%81%D1%85%D0%BE%D0%B4%D0%BE%D0%B2-pinterest h_01H95QTA3ZFCJ82E3YDMP7S716=%D0%BE%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D0%B8%D0%BD%D1%85%D1%80%D0%BE%D0%BD%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8-%D1%80%D0%B0%D1%81%D1%85%D0%BE%D0%B4%D0%BE%D0%B2-pinterest h_01H95QTA3ZM2REWR2A5DHK1DSA=ad-revenue-tab h_01H95QTA3ZM4WPHV3MB00WZXSB=permissions-tab troubleshooting=%D1%83%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%B5%D0%BF%D0%BE%D0%BB%D0%B0%D0%B4%D0%BE%D0%BA h_01H95QTA3ZP20DSJQGY4QQX0Z7=%D1%83%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%B5%D0%BF%D0%BE%D0%BB%D0%B0%D0%B4%D0%BE%D0%BA" />
