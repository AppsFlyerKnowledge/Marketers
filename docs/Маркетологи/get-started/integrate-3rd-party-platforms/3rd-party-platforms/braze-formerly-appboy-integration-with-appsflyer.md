---
title: Интеграция Braze (ранее Appboy) с AppsFlyer
metadata:
  keywords:
    - Appboy
    - Advertisers
    - Ad Networks
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-ravid-naori
    - Marketers
    - Mobile Attribution
    - Ad Networks
  created_at: '2017-03-30T08:39:03Z'
  edited_at: '2026-12-10T14:03:24Z'
  id: 115001603343
  locale: ru
  section: 3rd-party platforms
  section_id: 6551199962257
  url: https://support.appsflyer.com/hc/ru/articles/115001603343
---
> **At a glance:** Braze, интегрированный партнер AppsFlyer, предлагает платформу для взаимодействий на протяжении всего жизненного цикла продуктов для команд маркетинга, развития и вовлечения клиентов. Платформа позволяет маркетологам налаживать прямые контакты со своими клиентами, способствуя глубокому вовлечению и повышению рентабельности инвестиций. Центром нашей платформы является целостный профиль пользователя, который предлагает единое представление о клиенте.

Узнайте больше на сайте <Anchor target="_blank" href="https://www.braze.com/">braze.com</Anchor>.

> 🚧 **Important**
>
> **Вкладка «Затраты»**
>
> * <Anchor target="_blank" href="/marketers/ru/docs/about-raw-data-identifier-restrictions#ограничения-медиа-источников">Некоторые медиа-источники</Anchor> ограничивают передачу данных третьим лицам. Поэтому постбэки для ограниченных событий не будут отправляться этому партнёру, независимо от настроек отправки постбэков.
> * Постбэки не будут отправляться, если источник — органический.

<div id="integration-overview" />

## Обзор интеграции

Чтобы настроить интеграцию с Braze, следуйте инструкциям ниже.

Минимальные требования — AppsFlyer SDK:

* <Anchor target="_blank" href="/marketers/ru/docs/sdk-integration-overview">Android</Anchor> (Android SDK – версия 2.3.1.18 и выше)
* <Anchor target="_blank" href="/marketers/ru/docs/sdk-integration-overview">iOS</Anchor>

На Android для интеграции с Braze необходимо, чтобы <Anchor target="_blank" href="https://www.braze.com/docs/partners/advertising_technologies/attribution/appsflyer/#integration">идентификатор устройства</Anchor> Braze (уникальный идентификатор пользователя Braze) был указан в SDK AppsFlyer для Android. Этот параметр отправляется с каждым постбэком и позволяет идентифицировать каждого пользователя. Для этого необходимо вставить в код приложения следующие строки:

> 📘 **Note**
>
> **Важно!**
>
> Убедитесь, что строки кода вставлены в правильное место — после запуска Braze SDK и перед кодом инициализации AppsFlyer SDK (см. раздел «Инициализация SDK» в нашем Руководстве по интеграции Android SDK).

<Tabs>
<Tab title="Android">

```java
HashMap<String, Object> customData = new HashMap<String,Object>();
String deviceId =(Braze.getInstance(MyActivity.this).getDeviceId());
customData.put("brazeCustomerId", deviceId);
AppsFlyerLib.getInstance().setAdditionalData(customData);
```

</Tab>

<Tab title="iOS">

**Swift**

Есть два API Swift: один с обработчиком завершения, а другой использует новую поддержку параллельных процессов Swift. Оба они выдают одно и то же значение — выбор того, какое из них использовать, зависит от контекста.

**Обработчик завершения Swift**

```swift
let configuration = Braze.Configuration(
    apiKey: "<BRAZE_API_KEY>",
    endpoint: "<BRAZE_ENDPOINT>")
configuration.useUUIDAsDeviceId = false
let braze = Braze(configuration: configuration)
braze.deviceId {
    brazeDeviceId in
    AppsFlyerLib.shared().customData = [“brazeDeviceId”: brazeDeviceId]
}
```

**Swift await**

```swift
let configuration = Braze.Configuration(
    apiKey: "<BRAZE_API_KEY>",
    endpoint: "<BRAZE_ENDPOINT>")
configuration.useUUIDAsDeviceId = false
let braze = Braze(configuration: configuration)
let brazeDeviceId = await braze.deviceId()
AppsFlyerLib.shared().customData = ["brazeDeviceId": brazeDeviceId]
```

**Objective C**

```objectivec
BRZConfiguration *configurations = [[BRZConfiguration alloc] initWithApiKey:@"BRAZE_API_KEY" endpoint:@"BRAZE_END_POINT"];
[configurations setUseUUIDAsDeviceId:NO];
Braze *braze = [[Braze alloc] initWithConfiguration:configurations];
[braze deviceIdWithCompletion:^(NSString * _Nonnull brazeDeviceId) {
    NSLog(@">>[BRZ]: %@", brazeDeviceId);
    [[AppsFlyerLib shared] setAdditionalData:@{
        @"brazeDeviceId": brazeDeviceId
    }];
}];
```

</Tab>

<Tab title="Unity">

```csharp
Appboy.AppboyBinding.getDeviceID()
Dictionary<string, string> customData = new Dictionary<string, string>();
customData.Add("brazeCustomerId", Appboy.AppboyBinding.getDeviceId());
AppsFlyer.setAdditionalData(customData);
```

</Tab>
</Tabs>

<div id="setting-up-braze" />

## Настройка Braze

**Необходимые условия.** Если у вас нет аккаунта, перед настройкой интеграции обратитесь к партнеру и откройте у него аккаунт.

**Чтобы активировать интеграцию:**

1. В AppsFlyer перейдите на вкладку **Сотрудничество > Интеграции партнеров > Маркетплейс**.  
   (**Чтобы изменить существующую интеграцию:** перейдите на вкладку **Сотрудничество > Интеграции партнеров > Активные интеграции**.)
2. Выберите соответствующее приложение.
3. Нажмите **Настроить интеграцию**.
4. На вкладке **Интеграция** включите переключатель **Активировать партнера**.  
   **Примечание:** Переключатель **должен оставаться включенным (активным), пока вы работаете с партнером**. <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">Узнать больше</Anchor>
5. Завершите настройку, используя соответствующие вкладки, как описано ниже. Узнать больше о <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner">интеграциях с партнёрами</Anchor>.

<Accordion title="Вкладка «Интеграция»">

На вкладке «Интеграция» есть несколько разделов, которые описаны ниже.

<div id="activate-partner" />

### Активация партнера

При **первом посещении** вам необходимо ***Активировать партнера***, чтобы включить настройку параметров вкладки интеграции. Кнопка ДОЛЖНА оставаться в положении «Включено», пока вы работаете с этим партнером.  
Дополнительная информация по активации партнеров доступна <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">здесь</Anchor>.

<div id="general-settings" />

### Общие настройки

Braze подключается к AppsFlyer через уникальный ключ API и конечную точку REST.

**Чтобы получить ключ API Braze и конечную точку REST:**

1. В своем аккаунте Braze в разделе **Технологические партнеры** перейдите в раздел **Атрибуция**.
2. Выберите **AppsFlyer**.  ![Выберите AppsFlyer в качестве технологического партнера в Braze](https://files.readme.io/db96e8b5e2363f5250c6c1146a1f7a15e1ed6457fe4543dbe649f8818bb5db78-360017328637.png)
3. В разделе **Импорт данных для атрибуции установок** нажмите «Сгенерировать ключ API».
4. braze-af-API-key.png
5. В AppsFlyer вставьте ключ API Braze и конечную точку REST.  ![Введите ключ API Braze и адрес конечной точки REST в AppsFlyer](https://files.readme.io/b13aba84c394c0b4603e0aad2edd723525dadf204250349620b571bc47b0ba9d-360001907229.png)
6. Нажмите **Сохранить и закрыть**.

После сохранения конфигурации AppsFlyer отправляет в Braze следующие данные для каждой органической и неорганической установки:

* Braze Dev\_ID
* Медиаисточник
* Название кампании
* Название группы объявлений
* Название рекламного объявления

<div id="default-postbacks" />

### Постбэки по умолчанию

AppsFlyer может отправлять автоматические постбэки об установках пользователей Braze. В этом разделе можно определить отправку этих постбэков.

 <Image align="center" alt="Раздел стандартных постбэков" src="https://files.readme.io/0144ced7a8f0e6eec2a4847971c1d058efde9bdb0efbef961c6451a4c7e81ccf-18274450980753.png" />

Выберите **События, атрибутированные любому партнеру или органически**, чтобы отправлять постбэки в Braze для любого пользователя, который загружает приложение.

Нажмите **Сохранить.**

> 📘 **Note**
>
> **Примечание**
>
> Хотя все события отправляются AppsFlyer, органические установки не учитываются в Braze и, следовательно, игнорируются API Braze.

</Accordion>

<Accordion title="Вкладка «Ссылки атрибуции»">

Ссылки атрибуции недоступны для Braze.

</Accordion>

<Accordion title="Вкладка «Стоимость»">

Данные о расходах не поддерживаются при интеграции с этим партнером.

</Accordion>

<Accordion title="Вкладка «Доходы от рекламы»">

Доход от рекламы не поддерживается при интеграции с этим партнером.

</Accordion>

<Accordion title="Вкладка Permissions (Разрешения)">

Разрешения для Braze недоступны.

</Accordion>

<div id="viewing-user-attribution-data-in-braze" />

## Просмотр данных атрибуции пользователя в Braze

Базу пользователей можно сегментировать по данным атрибуции на панели инструментов Braze с помощью фильтров атрибуции установки.

 <Image align="center" alt="Установите фильтры атрибуции установок в дэшборде Braze" src="https://files.readme.io/7289491d4d301eb38618298536ac5b895a610024bf162c733409d3f50b10b8f4-360001908045.png" />

Кроме того, данные об атрибуции конкретного пользователя доступны в профиле каждого пользователя на панели инструментов Braze.

 <Image align="center" alt="Braze_msc_new_2.png" src="https://files.readme.io/d9ee5206a8bf3c092c5297c361cf38b2c77717fbb9638b282032e4fc4c31091e-360001907289.png" />

<div data-zendesk-anchors="integration-overview=%D0%BE%D0%B1%D0%B7%D0%BE%D1%80-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8 h_01H9FK453A9W5DCPR4X8PR06MZ=%D0%BE%D0%B1%D0%B7%D0%BE%D1%80-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8 setting-up-braze=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-braze h_01H9FK453AWXF006KEVKD797QF=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-braze activate-partner=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 h_01H9FK453AVK4YKF41FEP0YRJN=%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D0%B0%D1%80%D1%82%D0%BD%D0%B5%D1%80%D0%B0 general-settings=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01H9FK453AG6AXA7J43X6NGZT1=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 default-postbacks=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E h_01H9FK453ASAKVHT7GV8BG56YS=%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E viewing-user-attribution-data-in-braze=%D0%BF%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F-%D0%B2-braze h_01H9FK453AQXG7NNT2841686MJ=%D0%BF%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F-%D0%B2-braze" />
