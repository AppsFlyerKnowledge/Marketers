---
title: 'Веб-интеграции: постбэки и стоимость, измерение кликов и показов'
deprecated: false
hidden: false
metadata:
  keywords:
    - Attribution
    - Marketers
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-gil-or
    - Marketers
  created_at: '2026-11-23T13:31:35Z'
  edited_at: '2026-11-25T01:29:26Z'
  id: 53311983866385
  locale: ru
  section: AppsFlyer Web Attribution
  section_id: 43560690387729
  url: https://support.appsflyer.com/hc/ru/articles/53311983866385
---
> **At a glance:** Подключите приложение веб-сайта к рекламным сетям, чтобы отправлять события конверсии для оптимизации кампаний и собирать данные о стоимости, кликах и показах кампаний для измерения эффективности.

Постбэки и стоимость — это отдельные интеграции. Настройте нужные возможности для каждой сети.

| Интеграция | Что делает | Где это настроить |
| --- | --- | --- |
| Постбэки | Отправляет выбранные вами события веб-сайта из AppsFlyer в рекламную сеть. | **Совместная работа > Партнерские интеграции** |
| Стоимость | Собирает данные о стоимости из рекламной сети для отчетности в AppsFlyer. Требуется ROI360. | **Настройки > ROI360 > Настройки расходов** или вкладка партнера **Cost** |
| Данные о нажатиях и показах | Собирает данные о кликах и показах из рекламной сети для отчетности в AppsFlyer. ROI360 не требуется. | вкладка партнера **Cost** для клиентов без ROI360 |

<div id="before-you-begin" />

## Прежде чем начать

* Создайте приложение веб-сайта в AppsFlyer и настройте веб-измерение с помощью <Anchor target="_blank" href="/marketers/ru/docs/onboard-web-performance-measurement#чек-лист-по-настройке-web-performance-measurement">чек-листа по онбордингу для веб-измерения</Anchor>.
* Для постбэков убедитесь, что события веб-сайта, которые вы хотите передавать, отправляются в AppsFlyer через <Anchor target="_blank" href="/marketers/ru/docs/integrate-appsflyer-web-sdk#5-установите-и-запишите-события">Web SDK</Anchor> или <Anchor target="_blank" href="/marketers/ru/docs/server-to-server-s2s-api-for-web-performance-measurement#измерить-событие">Web S2S API</Anchor>.
* Для измерения стоимости убедитесь, что у вашей учетной записи есть ROI360, а у вашей роли пользователя — разрешение **Cost Connections**.

<div id="set-up-postbacks" />

## Настройте постбэки

Следующие сети поддерживают постбэки событий веб-сайта. Учетные данные сети, сопоставление событий и настройку кампании см. в руководстве по ссылке.

| Сеть | Руководство по настройке |
| --- | --- |
| Google Ads | <Anchor target="_blank" href="/marketers/ru/docs/google-ads-adwords-create-web-campaigns-for-website-apps#настройка-интеграции-с-google-ads-в-appsflyer">Google Ads — Создание веб-кампаний для веб-приложений</Anchor> |
| Meta Ads | <Anchor target="_blank" href="/marketers/ru/docs/meta-ads-create-web-campaigns-for-website-apps#часть-1-настройка-интеграции-meta-web-ads-в-appsflyer">Meta Ads — Создание веб-кампаний для веб-приложений</Anchor> |
| TikTok для бизнеса | <Anchor target="_blank" href="/marketers/ru/docs/tiktok-for-business-create-web-campaigns-for-website-apps#часть-1-настройте-интеграцию-с-tiktok-web-ads-в-appsflyer">TikTok — создание веб-кампаний для веб-приложений</Anchor> |
| Snapchat | <Anchor target="_blank" href="/marketers/ru/docs/snapchat-create-web-campaigns-for-website-apps#часть-1-настройте-интеграцию-snapchat-web-ads-в-appsflyer">Snapchat: создание веб-кампаний для веб-приложений</Anchor> |
| Pinterest | <Anchor target="_blank" href="/marketers/ru/docs/pinterest-create-a-website-app-integration#настроить-интеграцию">Pinterest: создание интеграции для веб-приложения</Anchor> |
| Реклама ChatGPT (OpenAI) | <Anchor target="_blank" href="/marketers/ru/docs/chatgpt-ads-openai-integration-setup#интегрируйте-свой-сайт">Настройка интеграции рекламы ChatGPT</Anchor> |
| Smadex | Выберите Smadex для своего веб-приложения в разделе **Partner Integrations** и завершите настройку интеграции. |

1. В разделе **Collaborate > Partner Integrations** выберите свое веб-приложение и найдите партнера на вкладке **Marketplace**.
2. Откройте интеграцию и включите переключатель **Активировать партнера**.
3. Введите учетные данные, необходимые для сети.
4. В настройках постбэков событий сопоставьте каждое веб-событие AppsFlyer с соответствующим событием партнера. Эти настройки могут называться **In-app event postbacks**, в том числе для веб-приложений.
5. Выберите, какие события и данные событий отправлять с помощью параметров, доступных для этой сети, а затем сохраните интеграцию.
6. Завершите дополнительную настройку на платформе сети (например, создайте действия-конверсии и настройте их сопоставление для Google Ads).

Простая активация партнера не запускает передачу всех веб-событий. События должны быть сопоставлены и соответствовать настройкам постбэков интеграции. Посещения и сессии не передаются автоматически. Чтобы отправить просмотр страницы, <Anchor target="_blank" href="/marketers/ru/docs/integrate-appsflyer-web-sdk#5-установите-и-запишите-события">регистрируйте его как веб-событие</Anchor> и сопоставьте его.

<div id="prevent-duplicate-events" />

### Предотвратите дублирование событий

Если вы уже отправляете веб-события в рекламную сеть через ее браузерный пиксель, убедитесь, что сеть не учитывает одно и то же событие дважды, когда также получает постбэк AppsFlyer. Передавайте один и тот же уникальный идентификатор события через пиксель сети и AppsFlyer. AppsFlyer включает этот идентификатор в постбэк, что позволяет сети распознавать два отчета как одно и то же событие и дедуплицировать их. При использовании <Anchor target="_blank" href="/marketers/ru/docs/integrate-appsflyer-web-sdk#5-установите-и-запишите-события">Web SDK</Anchor> передавайте идентификатор как af\_customer\_event\_id внутри eventValue. При использовании <Anchor target="_blank" href="/marketers/ru/docs/server-to-server-s2s-api-for-web-performance-measurement#измерить-событие">Web S2S API</Anchor> передавайте af\_customer\_event\_id на верхнем уровне данных события. Следуйте рекомендациям сети по настройке пикселя и требованиям к дедупликации.

<div id="set-up-cost-measurement" />

## Настройка измерения стоимости

Следующие сети поддерживают веб-интеграции по расходам. Для некоторых сетей нужно выбирать разные интеграции для сбора расходов и веб-постбэков. Например, Google Ads использует googleadwords\_int для расходов и googleads\_int для веб-постбэков. Используйте интеграцию по расходам, указанную в таблице ниже.

| Сеть | Интеграция затрат | Руководство по настройке |
| --- | --- | --- |
| Google Ads | googleadwords\_int | <Anchor target="_blank" href="/marketers/ru/docs/google-ads-adwords-create-web-campaigns-for-website-apps#измеряйте-данные-веб-атрибуции-с-учётом-затрат-на-веб-трафик">Руководство по настройке приложения на сайте Google Ads</Anchor> |
| Meta Ads | facebook\_int | <Anchor target="_blank" href="/marketers/ru/docs/meta-ads-create-web-campaigns-for-website-apps#измеряйте-данные-веб-атрибуции-вместе-с-данными-о-затратах-на-веб">Руководство по настройке приложения на сайте Meta Ads</Anchor> |
| TikTok для бизнеса | tiktokglobal\_int | <Anchor target="_blank" href="/marketers/ru/docs/tiktok-for-business-create-web-campaigns-for-website-apps#измерение-стоимости-кликов-и-показов">Руководство по настройке приложения на сайте TikTok</Anchor> |
| Snapchat | snapchat\_int | <Anchor target="_blank" href="/marketers/ru/docs/snapchat-create-web-campaigns-for-website-apps#измеряйте-данные-веб-атрибуции-вместе-с-данными-о-затратах-на-веб">Руководство по настройке приложения на сайте Snapchat</Anchor> |
| Display & Video 360 (DV360) | Выберите DV360 в **Настройках расходов**. | <Anchor target="_blank" href="/marketers/ru/docs/set-up-roi360-cost-api-to-measure-cost-data#h_01K9S0A1PTQW9YJM3C4LKZRHFB">Настройка API стоимости ROI360</Anchor>; Настройка расходов для DV360 |
| X Ads (ранее Twitter Ads) | Выберите X Ads в **Настройках расходов**. | <Anchor target="_blank" href="/marketers/ru/docs/set-up-roi360-cost-api-to-measure-cost-data#h_01K9S0A1PTQW9YJM3C4LKZRHFB">Настройка API стоимости ROI360</Anchor>; <Anchor target="_blank" href="/marketers/ru/docs/x-ads-formerly-twitter-ads-integration-setup#cost-tab">Настройка расходов для X Ads</Anchor> |

Ссылки на DV360 и X Ads относятся к их общим интеграциям. Для веб-приложений эти сети поддерживают интеграцию по расходам; они не включены в приведенный выше список поддерживаемых веб-постбэков.

1. Перейдите в **Settings > ROI360 > Cost settings** и нажмите **+ New integration** или откройте существующее подключение для рекламного аккаунта.
2. Выберите медиаисточник и выполните аутентификацию в рекламной сети. Используйте указанную выше интеграцию по расходам, а не отдельную запись для веб-постбэка.
3. Выберите свое веб-приложение среди приложений, охватываемых этим подключением, и сохраните изменения.
4. Добавьте идентификатор кампании (af\_c\_id) в URL-адрес целевой страницы кампании, чтобы можно было сопоставить расходы с веб-атрибуцией. Для более детального сопоставления добавьте полную иерархию кампании. Следуйте руководству для конкретной сети и <Anchor target="_blank" href="/marketers/ru/docs/choose-attribution-parameters-for-landing-page-urls#поддерживаемые-параметры-pid-и-utm">рекомендациям по параметрам URL-адреса целевой страницы</Anchor>.
5. Если вы используете Cost ETL с пакетом ROI360 Advanced, добавьте свое веб-приложение в список включенных приложений в конфигурации Cost ETL. Следуйте инструкциям в статье <Anchor target="_blank" href="/marketers/ru/docs/set-up-and-use-roi360-cost-etl-reports#set-up-cost-etl">Настройка и использование отчетов ROI360 Cost ETL</Anchor>.

<div id="reporting-and-limitations" />

## Отчетность и ограничения

* **Для отчетности по стоимости кампаний нужны атрибутированные конверсии.** Для веб-отчетности по стоимости, связанной с атрибуцией, AppsFlyer включает стоимость из кампаний как минимум с одной атрибутированной конверсией. Чтобы определить кампанию и сопоставить ее стоимость с активностью на сайте, добавьте в URL-адреса целевых страниц обязательные параметры атрибуции, включая идентификатор кампании (af\_c\_id). Если включить интеграцию по расходам без настройки этих URL-адресов, стоимость кампании может отсутствовать в отчетах или не сопоставляться с данными. Следуйте <Anchor target="_blank" href="/marketers/ru/docs/choose-attribution-parameters-for-landing-page-urls#поддерживаемые-параметры-pid-и-utm">рекомендациям по параметрам URL-адресов целевых страниц</Anchor>.
* **Cost ETL предоставляет отдельный отчет для кампаний без атрибутированных конверсий.** В отчете **All Cost Report** отображается стоимость напрямую из Google Ads, Meta Ads и TikTok без необходимости в атрибуции AppsFlyer. Используйте его, если вам нужны данные о расходах, которых может не быть в отчетах, привязанных к конверсиям. Чтобы включить Google Ads и Meta Ads в этом отчете, обратитесь к вашему представителю AppsFlyer. См. <Anchor target="_blank" href="/marketers/ru/docs/set-up-and-use-roi360-cost-etl-reports#обзорная-таблица-типов-отчетов-cost-etl">сравнение отчетов Cost ETL</Anchor>.
* **Отправка событий в сеть не включает сбор данных о стоимости из нее.** Постбэки отправляют в сеть события конверсии, а интеграции по расходам получают из нее данные о расходах. Настройте каждую возможность отдельно, используя таблицы поддерживаемых сетей выше. Например, ChatGPT Ads может получать постбэки событий сайта, но его интеграция не предоставляет данные о расходах.

<div data-zendesk-anchors="h_01M848YMJRZT29NXG1XKG33625=%D0%BF%D1%80%D0%B5%D0%B6%D0%B4%D0%B5-%D1%87%D0%B5%D0%BC-%D0%BD%D0%B0%D1%87%D0%B0%D1%82%D1%8C h_01M848YMJRFWGAVNPMWQCGZ8P7=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%82%D0%B5-%D0%BF%D0%BE%D1%81%D1%82%D0%B1%D1%8D%D0%BA%D0%B8 h_01M848YMJRYG92N5WEBTJY95D9=%D0%BF%D1%80%D0%B5%D0%B4%D0%BE%D1%82%D0%B2%D1%80%D0%B0%D1%82%D0%B8%D1%82%D0%B5-%D0%B4%D1%83%D0%B1%D0%BB%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D0%BE%D0%B1%D1%8B%D1%82%D0%B8%D0%B9 h_01M848YMJRBKKS7VF2YGBTXN3P=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%B8%D0%B7%D0%BC%D0%B5%D1%80%D0%B5%D0%BD%D0%B8%D1%8F-%D1%81%D1%82%D0%BE%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8 h_01M848YMJRMDAZ5VHW9AHJNH2T=%D0%BE%D1%82%D1%87%D0%B5%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%B8-%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F" />
