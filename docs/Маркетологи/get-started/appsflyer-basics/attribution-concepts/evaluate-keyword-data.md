---
title: Данные ключевых слов
metadata:
  keywords:
    - Marketers
    - Mobile Attribution
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-moran-davida
    - Marketers
    - Mobile Attribution
  created_at: '2023-07-25T08:19:25Z'
  edited_at: '2026-12-10T14:01:48Z'
  id: 17255366785553
  locale: ru
  section: Attribution concepts
  section_id: 6551394235409
  url: https://support.appsflyer.com/hc/ru/articles/17255366785553
---
> **Краткий обзор:** Получите подробные данные о ключевых словах, которые позволяют вам увидеть, какие поисковые запросы наиболее популярны, чтобы вы могли оптимизировать органические конверсии.

<div id="keyword-data" />

## Данные ключевых слов

Органический поиск является ценным источником трафика для ваших приложений. Органические пользователи не несут затрат на привлечение и, как правило, входят в число самых вовлеченных когорт.

С несколькими изменениями на странице вашего приложения возможно увеличить количество новых органических установок. Чтобы оптимизировать органические поиски, вам нужно получить данные об органических ключевых словах для вашего приложения.

<div id="ios-keywords" />

### ключевые слова iOS

Если вы работаете с Apple Ads, вы можете получить <Anchor target="_blank" href="/marketers/ru/docs/apple-ads-integration-setup#get-keyword-data">подробные данные о ключевых словах</Anchor> для ваших **неорганических** пользователей, атрибутированных Apple Ads. В iOS данные об **органических** ключевых словах недоступны.

<div id="android-keywords" />

### Ключевые слова Android

Google делится данными об органических ключевых словах (по URL-адресу реферера) для пользователей, которые делают следующее:

* Используйте устройства Android
* Используйте браузер Chrome
* Посетите Google.com и выполните поиск
* Установите приложение со страницы результатов Google
* Запустите приложение.

SDK извлекает ключевые слова, если Google передает их в параметре *&utm\_term* реферера, если он является частью ссылки на Google Play. При наличии значения содержатся в следующих полях сырых данных AppsFlyer: *http\_referrer*, g*p\_broadcast\_referrer*, *keywords.*

**Менее 1% органических пользователей Android проходят по этой воронке и имеют данные об органических ключевых словах**.

В других сценариях Google не делится данными о органических ключевых словах. Например, пользователи, ищущие в Google Play, не имеют органических данных по ключевым словам.

<div id="note" />

> 📘 **Примечание.**
>
> Это ограничение применяется Google ко всем внешним поставщикам, включая всех поставщиков атрибуции.

<div id="using-thekeyworddata" />

### Используя данные ключевых слов

Органические данные по ключевым словам находятся в следующем:

* **Отчеты по сырым органическим данным**  
  В AppsFlyer в боковом меню выберите **Экспорт** > **Экспорт сырых данных** , чтобы просмотреть разбивку по использованным органическим ключевым словам.
* **Расширенные отчеты**   
  Перейдите к отчетам <Anchor target="_blank" href="/marketers/ru/docs/pivot-table-user-metrics">Pivot</Anchor>, <Anchor target="_blank" href="/marketers/ru/docs/cohort-and-retention-dashboard">Retention и Cohort</Anchor> и сгруппируйте данные по ключевым словам.  
  Сравните качество органических пользователей на основе их ключевых слов.
* Сообщения <Anchor target="_blank" href="/marketers/ru/docs/push-api-streaming-raw-data">Push API</Anchor>

<div id="testing-organickeyworddata" />

### Тестирование данных органических ключевых слов

1. Используйте устройство Android из <Anchor target="_blank" href="/marketers/ru/docs/registering-test-devices">списка разрешённых</Anchor>.
2. Откройте браузер Chrome и перейдите на Google.com.
3. Используйте сильное ключевое слово для поиска вашего приложения.   
   В этом примере используется "**hotels tonight**".  
     
   <Image align="center" alt="organic_keywords_search.jpg" src="https://files.readme.io/b06db96b53df1502939b86cefd7217991d842f1c7e736cab6ba2c6e0de691400-32966747169425.jpg" width="426px" />
4. Нажмите ***Установить*** , чтобы перейти в Google Play.
5. Установите и запустите приложение.  
   <Image align="center" alt="Hotels_Tonight_3.png" src="https://files.readme.io/c455f8229ba7879157eec6782d0eb2d94a91e1080a3c081f5452cc7e92608047-205710046.png" width="373px" />
6. Найдите ключевое слово в источниках AppsFlyer, описанных выше.

<div data-zendesk-anchors="keyword-data=%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2 h_01HKA1D1TW1R20X6K05Q9GX904=%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2 ios-keywords=%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D0%B5-%D1%81%D0%BB%D0%BE%D0%B2%D0%B0-ios h_01HKA1D1TW9YXBMGERHW4EHZZN=%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D0%B5-%D1%81%D0%BB%D0%BE%D0%B2%D0%B0-ios android-keywords=%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D0%B5-%D1%81%D0%BB%D0%BE%D0%B2%D0%B0-android h_01HKA1D1TWT1VQ6NZ789BTCZJX=%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D0%B5-%D1%81%D0%BB%D0%BE%D0%B2%D0%B0-android h_01HKA1D1TW7E2RM7SXC9R5SA99=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5 using-the%C2%A0keyword%C2%A0data=%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D1%8F-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2 h_01HKA1D1TWRPGTNGJKF7T1R71B=%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D1%8F-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2 testing-organic%C2%A0keyword%C2%A0data=%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%BE%D1%80%D0%B3%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D1%85-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2 h_01HKA1D1TW5W9A72V2NMPX932H=%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85-%D0%BE%D1%80%D0%B3%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D1%85-%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%B2%D1%8B%D1%85-%D1%81%D0%BB%D0%BE%D0%B2" />
