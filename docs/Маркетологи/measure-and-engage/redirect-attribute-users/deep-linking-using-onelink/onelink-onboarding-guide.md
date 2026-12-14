---
title: OneLink – руководство по подключению
metadata:
  keywords:
    - Marketers
    - set up
    - Smart Banners and Scripts
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - pm-asaf-mashiah
    - Marketers
    - Smart Banners and Scripts
  created_at: '2024-08-21T11:48:39Z'
  edited_at: '2026-12-10T14:26:04Z'
  id: 27699299657617
  locale: ru
  section: Deep linking using OneLink
  section_id: 6551203111057
  url: https://support.appsflyer.com/hc/ru/articles/27699299657617
---
> **Краткий обзор**: Используйте OneLink для высокоэффективного, настраиваемого перенаправления пользователей, диплинкинга и атрибуции в ваших кампаниях, независимо от устройства, операционной системы, канала или платформы пользователя, для максимальной конверсии и выручки.

<Image align="center" alt="53010_Onelink.jpg" src="https://files.readme.io/c0d24ab87126bf765a89a25077b07d8678159cdb6f1b68eddc14a4cd2759b12a-30192941047185.jpg" />

<div id="about-onelink" />

## Описание OneLink

<Anchor target="_blank" href="/marketers/ru/docs/onelink-guide">OneLink</Anchor> от AppsFlyer позволяет создавать ссылки для ваших кампаний с возможностями диплинкинга, перенаправления и атрибуции, которые конвертируют пользователей из собственных медиа в пользователей приложений и вовлекают существующих пользователей с помощью плавных контекстуальных переходов, независимо от устройства, операционной системы, канала или платформы. Используйте OneLink для создания персонализированных, контекстуальных пользовательских путей, чтобы направлять пользователей в ваше приложение и достигать максимальных показателей конверсии и выручки. Персонализированные возможности, которые вы можете создать, включают:

* **Social-to-app**: Привлекайте пользователей в социальных сетях и направляйте их из лент социальных сетей в ваше приложение.
* **Приложение-приложение**: Направляйте пользователей в ваше приложение из других приложений.
* <Anchor target="_blank" href="/marketers/ru/docs/convert-your-mobile-web-visitors-to-app-users">**Web-to-app**</Anchor>: Превращайте посетителей вашего мобильного сайта в пользователей мобильного приложения с помощью Smart Banners и Smart Scripts. **Включает платные функции**
* **QR-to-app**: Используйте QR-коды, чтобы стимулировать установки приложения, предлагая пользователям сканировать QR-код в ключевых точках их офлайн-опыта. Вы также можете разместить QR-коды на своем сайте для ПК или в ТВ и CTV-рекламе, чтобы направлять пользователей в ваше приложение.
* **Email-to-app**: используйте поставщиков услуг электронной почты (ESP), чтобы взаимодействовать с пользователями по электронной почте и направлять их из входящих писем в ваше приложение. **Включает платные функции**
* **Text-to-app**: Создавайте ссылки для SMS-кампаний и рассылок и взаимодействуйте с пользователями через текстовые сообщения.
* **Referral-to-app**: Создавайте ссылки для приглашения пользователей, чтобы пользователи и лидеры мнений могли приглашать других в ваше приложение или делиться определенным контентом в приложении, например статьей. **Включает платные функции**
* **Персонализация**: Создайте пользовательский опыт с множеством вариантов для максимальной настройки. Используйте OneLink, чтобы направлять пользователей в нужное место независимо от того, откуда они приходят: с компьютеров или мобильных устройств, из онлайн- или офлайн-каналов, собственных или платных медиа.

**Примечание:** Базовая настройка OneLink доступна на бесплатных тарифных планах, но для большинства функций требуется платный <Anchor target="_blank" href="/marketers/ru/docs/account-management-plans-payments-and-billing#appsflyer-plans">тарифный план AppsFlyer</Anchor>. .

<div id="onelink-onboarding" />

## Ознакомление с OneLink

**Чтобы начать использовать OneLink, выполните следующие шаги:**

<span id="h_01J5WC8Z4J352AHSDTRCEP2W9H"></span>**Необходимые условия**

* <Anchor target="_blank" href="https://www.appsflyer.com/sign-up/">Аккаунт AppsFlyer</Anchor> с хотя бы одним вашим приложением.
* Для большинства функций требуется <Anchor target="_blank" href="/marketers/ru/docs/account-management-plans-payments-and-billing#appsflyer-plans">платный тарифный план</Anchor> AppsFlyer. Если вам нужна помощь, свяжитесь с нами: [hello@appsflyer.com](mailto:hello@appslfyer.com)
* Чтобы настроить OneLink, необходимо быть администратором AppsFlyer или иметь <Anchor target="_blank" href="/marketers/ru/docs/user-management">разрешения</Anchor> на добавление или редактирование шаблонов OneLink.
* В ваших мобильных приложениях должен быть установлен <Anchor target="_blank" href="/marketers/ru/docs/integrate-the-appsflyer-sdk">SDK AppsFlyer</Anchor> для атрибуции установок, событии в приложении и диплинкинга.
  * Если SDK ещё не установлен, вы можете создать рабочую ссылку для перенаправления, но без атрибуции.

| Задача | Цель | Необходимые действия | Кто задействован |
| --- | --- | --- | --- |
| 1. Создайте шаблон OneLink | Шаблон OneLink является основой логики перенаправления для всех ссылок, которые вы создадите. | <ul><li>Маркетолог/менеджер по продукту: Настройте <Anchor target="_blank" href="/marketers/ru/docs/create-a-onelink-template">шаблон OneLink</Anchor> в AppsFlyer.</li><li>Разработчик Android: Настройте методы открытия приложения для существующих пользователей (ссылки Android App Links и схема URI).</li><li>Разработчик iOS: Настройте методы открытия приложения для существующих пользователей (универсальные ссылки iOS и схема URI).</li></ul><Anchor target="_blank" href="/marketers/ru/docs/create-a-onelink-template#add-redirection-logic-for-existing-app-users">Инструкции для разработчиков</Anchor> | Маркетолог и разработчик |
| 2. Создание ссылки OneLink | Создайте ссылку OneLink из вашего созданного шаблона для использования в кампании. | <ul><li>Маркетолог/менеджер по продукту: Настройте <Anchor target="_blank" href="/marketers/ru/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#создание-ссылки-onelink">ссылку OneLink</Anchor> в AppsFlyer, в том числе выберите опыт пользователей и добавьте нужные вам параметры атрибуции и диплинкинга.</li><li>Разработчики Android и iOS: Настройте <Anchor target="_blank" href="/marketers/ru/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#deep-linking-and-deferred-deep-linking">диплинкинг</Anchor> (если диплинкинг требуется).</li></ul> | Маркетолог и разработчик |
| 3. Настройте список разрешенных доменов для перенаправлений | В целях безопасности ссылки, созданные в AppsFlyer, будут перенаправлять пользователей только на веб-адреса из вашего списка разрешённых доменов. | Обновите <Anchor target="_blank" href="/marketers/ru/docs/set-up-your-domain-redirect-allowlist">список разрешённых доменов для перенаправления</Anchor> и добавьте все домены, куда вы хотите направлять пользователей. | Маркетолог |
| 4. Проверьте вашу новую ссылку | Убедитесь, что ваша ссылка успешно перенаправляет:<ul><li>Новых пользователей, у которых не установлено ваше приложение</li><li>Имеющихся пользователей, у которых уже есть ваше приложение</li></ul> | Вы можете <Anchor target="_blank" href="/marketers/ru/docs/create-deep-linking-and-redirection-links-for-your-campaigns-with-onelink#testing">протестировать</Anchor> недавно созданную ссылку. | Маркетолог |
| 5. Смело используйте ссылку в своей кампании, а затем оцените результаты |  | <ol><li>Добавьте новую ссылку в кампанию и покажите её своей аудитории.</li><li>Посмотрите результаты кампании на обзорном дэшборде AppsFlyer (отфильтруйте по кампании).</li></ol>Поздравляем! Вы полностью завершили ознакомление с OneLink. | Маркетолог, аналитик данных |
| **Дополнительные функции** |  | Теперь, когда все настроено, вы можете изучить и открыть для себя дополнительные функции OneLink, такие как:<ul><li>Веб-приложение к мобильным: Превращайте веб-пользователей в пользователей приложения и измеряйте воронки перехода из веба в приложение.</li><li><Anchor target="_blank" href="/marketers/ru/docs/use-onelink-api-to-create-links-in-large-scale-campaigns">API OneLink</Anchor> и <Anchor target="_blank" href="/marketers/ru/docs/perform-onelink-bulk-actions-via-csv">массовое создание ссылок</Anchor>: Масштабируйте и запускайте несколько кампаний одновременно, также быстро и легко создавайте тысячи ссылок OneLink.<br />*API OneLink требует подписки Enterprise.</li><li><Anchor target="_blank" href="/marketers/ru/docs/export-onelink-urls">Экспорт URL OneLink</Anchor>: Загрузите создаваемые в AppsFlyer URL OneLink.</li><li><Anchor target="_blank" href="/marketers/ru/docs/user-invite-attribution">Атрибуция приглашений пользователей</Anchor> — повышайте вовлеченность, интегрируя ссылки-приглашения пользователей, созданные непосредственно в приложении.</li><li><Anchor target="_blank" href="/marketers/ru/docs/cross-promotion-attribution-for-marketers">Атрибуция при меж-продвижении</Anchor>: Существующие пользователи ваших приложений — отличные кандидаты для установки других ваших новых приложений. Узнайте, как использовать методы SDK (пакет средств разработки ПО) для создания и оценки меж-кампаний продвижения.</li><li><Anchor target="_blank" href="/marketers/ru/docs/understand-onelink-short-vs-long-urls">Длинные URL-адреса</Anchor>: Добавьте параметры в свои пользовательские ссылки OneLink или создайте большое количество пользовательских ссылок OneLink, используя простые формулы в электронной таблице.</li></ul>**Примечание:** Для большинства функций требуется <Anchor target="_blank" href="/marketers/ru/docs/account-management-plans-payments-and-billing#appsflyer-plans">платный тарифный план</Anchor> AppsFlyer. | Маркетолог и разработчик |

Если вам нужна помощь в начале работы с OneLink, обратитесь к своему менеджеру или напишите на [hello@appsflyer.com](mailto:hello@appsflyer.com)

<div id="traits-and-limitations" />

## Характеристики и ограничения

| Характеристика | Примечания |
| --- | --- |
| Атрибуция собственных медиа на iPad Safari | Когда пользователи нажимают на ссылки к медиаконтенту на iPad с использованием браузера Safari, браузер может сообщить о **пользовательском агенте типа Macintosh** вместо модели устройства iPad. В результате AppsFlyer определяет клик как исходящий с компьютера Mac, в то время как установка приложения определяется как исходящая с iPad. Поскольку вероятностная атрибуция зависит от сопоставления характеристик устройства между кликом и установкой, это несоответствие препятствует атрибуции и может привести к неатрибутированным установкам или сбоям отложенного диплинкинга. Это ограничение применяется только к трафику на собственных медиа на устройствах iPad, использующих Safari. |

<div data-zendesk-anchors="overview=%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-onelink h_01J2G7RMHSPPXCWJ60W9HZASXX=%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-onelink h_01HKHGX9JJQQCKF9SDZRSCM1XJ=%D0%BE%D0%BF%D0%B8%D1%81%D0%B0%D0%BD%D0%B8%D0%B5-onelink xyz-onboarding=%D0%BE%D0%B7%D0%BD%D0%B0%D0%BA%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81-onelink h_01J2RJFH0B4R815CWDQNEB2C1P=%D0%BE%D0%B7%D0%BD%D0%B0%D0%BA%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%81-onelink traits-and-limitations=%D1%85%D0%B0%D1%80%D0%B0%D0%BA%D1%82%D0%B5%D1%80%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B8-%D0%B8-%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F h_01KFAG3N0X0W0RCJXK00KX038E=%D1%85%D0%B0%D1%80%D0%B0%D0%BA%D1%82%D0%B5%D1%80%D0%B8%D1%81%D1%82%D0%B8%D0%BA%D0%B8-%D0%B8-%D0%BE%D0%B3%D1%80%D0%B0%D0%BD%D0%B8%D1%87%D0%B5%D0%BD%D0%B8%D1%8F" />
