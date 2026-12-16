---
title: Интеграция Localytics с AppsFlyer
metadata:
  keywords:
    - Localytics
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
  created_at: '2016-07-27T11:09:25Z'
  edited_at: '2026-08-28T00:10:52Z'
  id: 210748626
  locale: ru-ru
  section: 3rd-party platforms
  section_id: 6551199962257
  url: >-
    https://support.appsflyer.com/hc/ru/articles/210748626
---
> **Краткий обзор:** Localytics — интегрированный партнер AppsFlyer и маркетинговая и аналитическая платформа для мобильных и веб-приложений. Аналитика приложений Localytics предоставляет когортный анализ удержания, воронки, сегментацию клиентов и анализ в реальном времени, помогая выявлять группы пользователей с самым высоким уровнем лояльности и наибольшей пожизненной ценностью. Маркетинг приложений Localytics предоставляет приложениям сервисы автоматизации маркетинга за счет измерения долгосрочной эффективности кампаний по привлечению клиентов и отправки насыщенных и полезных in-app- и push-сообщений релевантным клиентам в момент, когда они могут оказать наибольшее воздействие.

<div id="important" />

> 🚧 **Important!**
>
> <Anchor target="_blank" href="/marketers/ru/docs/about-raw-data-identifier-restrictions#ограничения-медиа-источников">Некоторые медиа-источники</Anchor> ограничивают передачу данных третьим лицам.Поэтому постбэки для ограниченных событий не будут отправляться этому партнёру, независимо от настроек отправки постбэков.

<div id="setting-up-localytics" />

## Настройка Localytics

**Prerequisite:** An account with the partner. **Необходимые условия.** Перед настройкой интеграции необходимо <Anchor target="_blank" href="/marketers/ru/docs/partner-integrations#contact-details">связаться с партнером</Anchor> и открыть у него аккаунт.

**Чтобы активировать интеграцию:**

1. **Чтобы активировать:** В AppsFlyer в боковом меню выберите**Сотрудничество** > **Маркетплейс партнеров**.  
   **Чтобы изменить**: В боковом меню AppsFlyer выберите **Сотрудничество** > **Активные интеграции**.
2. Выберите соответствующее приложение.
3. Search for the partner and select **Integrate**.
4. При **первом заходе** сюда включите **Активацию партнера**, чтобы настройка параметров на вкладке интеграции стала возможной.  
   Переключатель должен оставаться во включенном положении все время, которое вы работаете с Medialyzer. Подробнее об <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">активации партнеров</Anchor>.
5. Завершите настройку, используя соответствующие вкладки, как описано ниже.

Окно конфигурации Localytics содержит 4 вкладки: **Интеграция, Ссылка атрибуции, Обогащение данных** и **Разрешения**. Чтобы ознакомиться с настройками этих вкладок, нажмите на названия пунктов ниже.

Подробное описание заголовка окна настройки параметров партнера см. <Anchor target="_blank" href="/marketers/ru/docs/set-up-an-integrated-partner#about-the-integrated-partner-page">здесь</Anchor>.

<div id="integration-tab" />

<Accordion title="Integration tab">

На вкладке «Интеграция» есть несколько разделов, которые описаны ниже.

<div id="activate-partner" />

### Активация партнера

При **первом посещении** вам нужно будет включить переключатель ниже. При **первом посещении** вам нужно будет включить переключатель _**Активировать партнера**_, чтобы включить настройку параметров на вкладке интеграции. Этот переключатель должен быть активирован все время, пока вы работаете с этим партнером.  
Дополнительная информация по активации партнеров доступна <Anchor target="_blank" href="/marketers/ru/docs/partner-activation-deactivation">здесь</Anchor>.

<Image align="center" alt="" src="https://files.readme.io/5064c48a0851c34c51b4cfd28e2808a11e6d8d271f1cd735616f6de0d827cea8-360001902809.png" />

<div id="general-settings" />

### Общие настройки

**Идентификатор ID атрибуции**

Localytics подключается к AppsFlyer через уникальный идентификатор атрибуции. Если у вас его еще нет, для продолжения интеграции вы должны получить его в Localytics или выполнить следующие шаги.

<Image align="center" alt="Localytics_msc_new_3.png" src="https://files.readme.io/2a51018b2248a855ed5a86207c18d132addf5ab56449f4c9915df2eb754e39ca-360001902869.png" />

Получение ключа приложения Localytics в Localytics

- Войдите в дэшборд Localytics
- Нажмите **Атрибуция** на панели слева
- Выберите **Сторонняя атрибуция**
- Скопируйте ключ атрибуции

<Image align="center" alt="" src="https://files.readme.io/dbac1c9beb6d22f4cf8f2ccfbdc0f6a22fec7e6ccad5a52e77c7c32044cab55c-207223506.png" />

Настройте Localytics в дэшборде AppsFlyer.

<div id="default-postbacks" />

### Постбэки по умолчанию

AppsFlyer может отправлять автоматические постбэки в Localytics после установки пользователем. В этом разделе можно определить отправку этих постбэков.

<Image align="center" alt="Swrve_msc_new_4.png" src="https://files.readme.io/0144ced7a8f0e6eec2a4847971c1d058efde9bdb0efbef961c6451a4c7e81ccf-18274450980753.png" />

Выберите **События, атрибутированные любому партнеру или органически**, чтобы отправлять постбэки в Localytics для любого пользователя, который загрузил приложение.

После завершения настройки AppsFlyer отправляет в Localytics следующие данные для каждой органической и неорганической установки:

- Идентификатор устройства (IDFA / Google Advertising ID)
- Источник медиа
- Название кампании

Нажмите кнопку **Сохранить.**

</Accordion>

<div id="attribution-link-tab" />

<Accordion title="Attribution link tab">

Ссылки атрибуции недоступны для Localytics.

</Accordion>

<div id="cost-tab" />

<Accordion title="Cost tab">

Данные о расходах не поддерживаются при интеграции с этим партнером.

</Accordion>

<div id="ad-revenue-tab" />

<Accordion title="Ad revenue tab">

Доход от рекламы не поддерживается при интеграции с этим партнером.

</Accordion>

<div id="permissions-tab" />

<Accordion title="Permissions tab">

Разрешения недоступны для Localytics.

</Accordion>

<div id="viewing-the-attribution-data-in-the-localytics-console" />

## Просмотр данных атрибуции в консоли Localytics

Перейдите на экран настроек атрибуции Localytics и включите атрибуцию третьих сторон в Localytics, чтобы видеть данные AppsFlyer.

<Image align="center" alt="" src="https://files.readme.io/0c171096b9bfd8a559ba8e1a0ad4296559dc050c7b3b52b8987bd9707e44220a-205662666.png" />

<Image align="center" alt="" src="https://files.readme.io/53524088099556d72e6e7573f3997bbb55b1a89e38a2f7a74eec1a1632125c72-205663286.png" />

<div data-zendesk-anchors="h_01H9FKCBM5W16BYJQ6TH9SSBVC=important h_01H9FKCBM5Z39GPE5772799DB1=setting-up-localytics h_01H9FKCBM5JZ5V4YMB6S24JA6V=integration-tab h_01H9FKCBM5PSZZ5FP1G12M9F63=activate-partner h_01H9FKCBM5N4RB5ZSB61W02368=general-settings h_01H9FKCBM5STZ79NBP3EFYGMB9=default-postbacks h_01H9FKCBM54S067F1Z51E4FXQD=attribution-link-tab h_01H9FKCBM591RG57Q80JZ7FJWY=cost-tab h_01H9FKCBM5Q8P53V34QRQMS0BS=ad-revenue-tab h_01H9FKCBM5GGXX04JEH3DHNV78=permissions-tab h_01H9FKCBM5VBM87C2PHNZVZ4RJ=viewing-the-attribution-data-in-the-localytics-console" />
