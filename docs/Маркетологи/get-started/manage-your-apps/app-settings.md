---
title: Настройки приложения
metadata:
  keywords:
    - App Settings
    - Advertisers
    - Agencies
    - Developers
    - Marketers
    - Platform essentials
x-zendesk:
  category: Marketers
  category_id: 6550444307985
  content_tags:
    - Marketers
    - Platform essentials
    - Agencies
    - pm-guy-riesenberg
  created_at: '2016-08-16T07:50:37Z'
  edited_at: '2026-12-10T14:09:06Z'
  id: 211719806
  locale: ru
  section: Manage your apps
  section_id: 6551015977105
  url: https://support.appsflyer.com/hc/ru/articles/211719806
---
> **At a glance:** Узнайте о настройках, которые влияют на атрибуцию и аналитику вашего приложения во всех медиаисточниках.

<div id="app-settings" />

## Настройки приложения

**Доступ:**

* Администратор (или другие пользователи с соответствующими разрешениями) может **изменять** настройки приложения.
* Все пользователи аккаунта, имеющие доступ к конкретному приложению, могут **просматривать** его настройки.

**Для изменения или просмотра настроек приложения:**

1. В AppsFlyer в боковом меню выберите **Настройки** > **Настройки приложения.**
2. Просмотрите настройки и внесите необходимые изменения на странице настроек приложения.
3. Нажмите **Сохранить настройки**.

<div id="note" />

> 📘 **Примечание**
>
> Вы также можете изменить многие из этих настроек сразу для нескольких приложений, а не по одному. Найдите кнопку **Применить к дополнительным приложениям** рядом с измененной настройкой. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.

<div id="general-app-settings" />

### Общие настройки приложения

<Table>
  <thead>
    <tr>
      <th>
        Параметр
      </th>
      <th>
        Описание
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td><span id="sdk-authentication-dev-key"></span>
        Аутентификация SDK (пакет средств разработки ПО): Ключ разработчика
      </td>
      <td>
        * Ключ разработчика аутентифицирует события, отправляемые приложением или S2S в AppsFlyer.
        * Ключ уникален для каждой учетной записи и используется всеми приложениями в учетной записи.
        * Ключ доступен на странице настроек приложения любому пользователю учетной записи, имеющему доступ к этому приложению.
        * [Необязательно] В некоторых сценариях может быть выделен индивидуальный ключ для приложения. Обратитесь к вашему менеджеру по работе с клиентами.
      </td>
    </tr>
    <tr>
      <td><span id="aggregated-advanced-privacy-ios-apps"></span>
        Агрегированная расширенная конфиденциальность (приложения iOS)
      </td>
      <td>
        Когда этот параметр включен, данные атрибуции на уровне пользователя недоступны рекламодателям. Постбэки и данные о событиях, которыми делятся с Партнерами, агрегируются и становятся анонимными (подробнее о структуре <Anchor target="_blank" href="/marketers/ru/docs/apply-aggregated-advanced-privacy-framework">Aggregated Advanced Privacy</Anchor>).

        Если эта функция отключена, данные атрибуции на уровне пользователя доступны для всех Партнеров в виде агрегированных данных и могут быть настроены для каждого Партнера индивидуально.

        Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.
      </td>
    </tr>
    <tr>
      <td><span id="analytics-define-loyal-user-trigger"></span>
        Аналитика: Определение триггера лояльного пользователя
      </td>
      <td>
        * Триггер для обозначения пользователя в качестве лояльного пользователя. По умолчанию при добавлении приложения установлено 3 открытия приложения.
        * После атрибуции событий в приложении вы можете использовать внутреннее событие приложения в качестве триггера.
          * [По умолчанию] 3 открытия приложения.
          * Настройки лояльного пользователя являются показателем качества пользователей. Рассмотрите возможность использования <Anchor target="_blank" href="/marketers/ru/docs/protect360-anti-fraud-guide#faq">Protect360</Anchor> для борьбы с мошенничеством.
          * Изменение этого параметра влияет на данные задним числом, то есть пересчитываются исторические данные о лояльных пользователях.
        * Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.
      </td>
    </tr>
    <tr>
      <td><span id="minimum-time-between-sessions"></span>
        Минимальное время между сессиями
      </td>
      <td>
        Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.
      </td>
    </tr>
    <tr>
      <td><span id="app-store-country"></span>
        Страна в магазине приложений
      </td>
      <td>
        Устанавливает страну в магазине приложений, где доступно приложение. Этот параметр влияет на приложение, как подробно описано здесь.

        * **Изменение статуса приложения с 'Ожидание' на 'Активно'**:
          * <Anchor target="_blank" href="/marketers/ru/docs/why-is-my-app-still-pending">Когда приложение становится активным</Anchor>, AppsFlyer проверяет магазин, используя настройки страны, чтобы получить информацию о приложении, такую как его значок.
          * Если приложение не найдено в стране магазина, AppsFlyer не может изменить его статус с 'Ожидание' на 'Активно'.
        * Поведение перенаправления зависит от настроек и варьируется в зависимости от сценария, как это описано в таблице ниже.

        | Тип пользователя | Сценарий перенаправления |
        | --- | --- |
        | <span id="mobile"></span>Мобильная платформа | Пользователи обычно кликают на ссылки атрибуции в других мобильных приложениях. При клике операционная система определяет страну магазина приложений, на которую перенаправляются пользователи:<br /><br />* **Android** перенаправляет на основе IP/местоположения пользователя.<br />* **iOS** перенаправляет в магазин приложений, связанный с учетной записью iTunes активной на устройстве. |
        | <span id="mobile-and-web"></span>Мобильный и веб | Когда веб-пользователи кликают на ссылки атрибуции на **веб-сайтах** (мобильных и настольных), начальное перенаправление происходит в магазин, заданный для страны.<br /><br />При попытке установки операционная система перенаправляет их в страновой магазин, как описано для мобильных в предыдущей строке. |
        | <span id="ipad-ios-13"></span>iPad iOS 13 | Начиная с iOS 13, <Anchor target="_blank" href="https://www.apple.com/ipados/features/">iPad отображают настольную версию веб-сайтов</Anchor>. Это означает, что тип пользователя (мобильный или веб) не имеет значения. Клик по ссылке атрибуции ведет на настольную версию сайта, а затем действуют правила перенаправления для веб-пользователей. |
      </td>
    </tr>
    <tr>
      <td><span id="localization-time-zone"></span>
        Локализация: Часовой пояс
      </td>
      <td>
        Настройка приложения по умолчанию — UTC. <Anchor target="_blank" href="/marketers/ru/docs/changing-app-time-zone-settings">О часовом поясе приложения.</Anchor>

        Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.
      </td>
    </tr>
    <tr>
      <td><span id="localization-currency"></span>
        Локализация: Валюта
      </td>
      <td>
        * Определяет валюту конкретного приложения, которая используется для следующих показателей:
          * Затраты
          * Доход от внутренних события приложения
          * Доход от рекламы
        * Настройки валюты приложения по умолчанию – доллар США (USD).
          * Изменение валюты доступно для приложений без выручки или стоимости.
          * Для новых приложений валюта устанавливается при их добавлении.
        * Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.

        <div id="reporting-tools-impacted-by-app-currency" />

        #### Влияние валюты приложения на отчетность

        | Инструмент отчетности | Доступные валютные опции |
        | --- | --- |
        | <span id="dashboards"></span>Панели управления | Валюта приложения |
        | <span id="export-data-page"></span>Страница экспорта данных | Валюта приложения |
        | <span id="push-api"></span>Push API | Валюта приложения и USD доступны одновременно |
        | <span id="pull-api"></span>Pull API | Агрегированные данные: Валюта приложения<br /><br />Необработанные данные: Можно выбрать USD или валюту приложения |
        | <span id="master-api"></span>Master API | Можно выбрать USD или валюту приложения |
        | <span id="data-locker"></span>Data Locker | Только USD |
      </td>
    </tr>
  </tbody>
</Table>

<div id="attribution-settings" />

### Настройки атрибуции

<div id="note-1" />

> 📘 **Примечание**
>
> Настройки в этой таблице применяются к мобильным приложениям (iOS и Android). Некоторые настройки могут быть недоступны или работать иначе для веб-приложений.

| Параметр | Описание |
| --- | --- |
| <span id="reattribution-window"></span>Окно реатрибуции | <Anchor target="_blank" href="/marketers/ru/docs/set-up-re-attribution-window">Окно re-attribution</Anchor> — это период, начинающийся с даты первой установки, в течение которого повторные установки не могут быть атрибутированы как новые.<ul><li>[По умолчанию] Три месяца</li><li>Диапазон значений: 1-24 месяца</li></ul>Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |
| <span id="viewthrough-attribution-via-probabilistic-modeling"></span>Атрибуция по просмотрам с использованием вероятностного моделирования | <ul><li>Если этот параметр отключен, активируйте вероятностное моделирование по просмотрам.</li><li>После активации вероятностного моделирования по просмотрам необходимо также активировать атрибуцию по просмотрам на вкладке интеграции рекламной сети.</li><li>Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Для этого необходимо предварительно включить фингерпринтинг. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>.</li></ul> |
| <span id="reengagement-attribution"></span>Атрибуция повторного вовлечения | Материал по теме: <Anchor target="_blank" href="/marketers/ru/docs/retargeting-attribution-guide">Руководство по ретаргетингу</Anchor><br /><br />**Чтобы включить атрибуцию повторного вовлечения:**<ul><li>В AppsFlyer в боковом меню выберите **Настройки** > **Настройки приложения** и включите **атрибуцию повторного вовлечения**.</li></ul>Помимо настройки приложения, необходимо также <Anchor target="_blank" href="/marketers/ru/docs/retargeting-attribution-guide#retargeting-settings">провести настройки для каждого партнера</Anchor>.<br /><br /><Anchor target="_blank" href="/marketers/ru/docs/retargeting-attribution-guide#окна-исключения">**Минимальное время между конверсиями повторного вовлечения**</Anchor> используется для предотвращения завершения существующего окна повторного вовлечения до истечения установленной продолжительности.<br /><br />Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. При массовом применении вы также увидите шаг подтверждения перед тем, как изменения вступят в силу — это не применяется при изменении отдельного приложения. |
| <span id="minimum-time-between-reengagement-conversions"></span>Минимальное время между конверсиями повторного вовлечения | Не позволяет существующему окну повторного вовлечения завершиться раньше заданного срока. Материал по теме: <Anchor target="_blank" href="/marketers/ru/docs/retargeting-attribution-guide#окна-исключения">Руководство по атрибуции ретаргетинга</Anchor>.<br /><br />Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |
| <span id="organic-search-seo-mobile-app-attribution"></span>Атрибуция повторного взаимодействия с мобильным приложением для SEO (органического поиска) и AEO | Материал по теме: <Anchor target="_blank" href="/marketers/ru/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">Атрибуция органического поиска</Anchor><br /><br />**Чтобы включить атрибуцию SEO / AEO:**<ul><li>В AppsFlyer в боковом меню выберите **Настройки** > **Настройки приложения** и включите **атрибуцию повторного вовлечения мобильного приложения из SEO (органического поиска) и AEO.**</li></ul>Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |
| <span id="uninstall-measurement"></span>Измерение удалений | <Anchor target="_blank" href="/marketers/ru/docs/measure-uninstalls">Измерение удалений</Anchor> относится к установкам, осуществленным при включенном измерении удаления.<br /><br />Эта настройка доступна только для приложений iOS и Android.<br /><br />**Чтобы включить измерение удаления:**<ol><li>Выполните действия для каждой операционной системы:<ul><li>**iOS**: Для приложений, реализующих функцию атрибуции удаления iOS, необходимо загрузить P12 сертификат здесь.</li><li>**Android**: Для приложений необходимо определить здесь серверный ключ Firebase\/GCM для атрибуции удаления Android.</li></ul></li><li>Включите **измерение удаления**.</li><li>Нажмите **Сохранить настройки**.</li></ol>**Чтобы прекратить измерение удаления:**<ol><li>Отключите **измерение удаления**.</li><li>Нажмите **Сохранить настройки**.</li></ol>Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |

<div id="advanced-settings" />

### Расширенные настройки

| Параметр | Описание |
| --- | --- |
| <span id="mask-ip-address-in-raw-data-reports"></span>Скрытие IP адресов | При включении этого параметра <Anchor target="_blank" href="/marketers/ru/docs/apply-ip-masking-to-user-data">IP адреса устройств конечных пользователей скрываются</Anchor> в отчетах о необработанных данных и в обратных сообщениях партнерам из текущего выбранного приложения.<br /><br />Вы также можете изменить эту настройку сразу для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |
| <span id="reinstall-detection-using-ondevice-storage-ios-only"></span>Обнаружение переустановок с использованием хранилища на устройстве (только для iOS) | Обнаружение переустановок без зависимости от рекламных идентификаторов. Это осуществляется путем сохранения даты последней установки приложения в защищенном локальном хранилище устройства (в iOS — Связке ключей). Определение, являлась ли установка переустановкой или новой установкой, позволяет исключить дублирование переустановок из ваших NOI, делая аналитику атрибуции более точной. Примечание: для этой цели в локальном хранилище устройства сохраняется только дата последней установки приложения — никакие другие идентификаторы устройства (например, IDFA, IDFV) не сохраняются.<br /><br />Скоро появится поддержка одновременного изменения этого параметра для нескольких приложений. Узнать больше в статье <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Apply settings to multiple apps at once</Anchor>. |
| <span id="ios-103-redirect-fallback"></span>Резервное перенаправление iOS 10.3 | [Устарело] Для iOS 10.3+. Мы упростили процесс для пользователей iOS, и этот параметр больше не используется. <Anchor target="_blank" href="/marketers/ru/docs/uri-scheme-fallback-for-ios">Перенаправления iOS</Anchor>.<br /><br />Эта опция доступна только для приложений iOS. |
| <span id="change-app-name"></span>Изменить название приложения | <ul><li>Название приложения, которое затем отображается на дэшборде и в отчетах по данным. Это полезно, если у вас есть различные версии одного и того же приложения, например, для регионального распространения.</li><li>Это изменение влияет на отображение приложения. Идентификатор приложения, используемый для идентификации приложения при использовании различных API AppsFlyer, **остаётся прежним**.</li><li>Длина имени ограничена 50 символами.</li></ul> |
| <span id="outofstore-app-url"></span>URL-адрес приложения, приобретенного не в магазине приложений | <ul><li>Установите URL-адрес загрузки приложения, используемый в качестве пункта назначения перенаправления по умолчанию в атрибуционных ссылках, связанных с приложением.</li><li>Это поле обязательно для приложений Android, указанных как приобретенных не в магазине приложений.</li><li>После настройки URL-адрес будет применятьcя в качестве пункта назначения перенаправления по умолчанию примерно через час.</li></ul> |

<div id="see-also" />

> 📄 **См. также**
>
> * <Anchor target="_blank" href="/marketers/ru/docs/retargeting-attribution-guide">Руководство по атрибуции ретаргетинга</Anchor>
> * <Anchor target="_blank" href="/marketers/ru/docs/set-up-organic-search-seo-and-organic-ai-answers-aeo-re-engagement-attribution">Атрибуция органического поиска</Anchor>
> * <Anchor target="_blank" href="/marketers/ru/docs/apply-settings-to-multiple-apps-at-once">Применяйте настройки одновременно для нескольких приложений</Anchor>

<div data-zendesk-anchors="app-settings=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F 01ECHQME56X51MDW9TMA6DBNCK=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01M22QK1N5EMMPVZ7ZJ55Z3YFF=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5 general-app-settings=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F h_01HAVS8CVPQKSDKCEM3YHHJ99Y=%D0%BE%D0%B1%D1%89%D0%B8%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F reporting-tools-impacted-by-app-currency=%D0%B2%D0%BB%D0%B8%D1%8F%D0%BD%D0%B8%D0%B5-%D0%B2%D0%B0%D0%BB%D1%8E%D1%82%D1%8B-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BD%D0%B0-%D0%BE%D1%82%D1%87%D0%B5%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C h_01HAVS8CVQESWAQXKDW5SNVHCJ=%D0%B2%D0%BB%D0%B8%D1%8F%D0%BD%D0%B8%D0%B5-%D0%B2%D0%B0%D0%BB%D1%8E%D1%82%D1%8B-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BD%D0%B0-%D0%BE%D1%82%D1%87%D0%B5%D1%82%D0%BD%D0%BE%D1%81%D1%82%D1%8C attribution-settings=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8 h_01HAVS8CVQN1YYTT7S49VGB3J0=%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B0%D1%82%D1%80%D0%B8%D0%B1%D1%83%D1%86%D0%B8%D0%B8 h_01M1XPKX6DECQPK4R9X6Y4KMBP=%D0%BF%D1%80%D0%B8%D0%BC%D0%B5%D1%87%D0%B0%D0%BD%D0%B8%D0%B5-1 advanced-settings=%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01HAVS8CVQTKXVXSMT5KNYZ3T4=%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8 h_01HDPCC9465DR4A3CCXYQC2M56=%D1%81%D0%BC-%D1%82%D0%B0%D0%BA%D0%B6%D0%B5" />
