PressCACHE — это кэш страниц на основе NGINX от Pagely. Виджет FastComments рендерится в браузере посетителя: кэшированный HTML содержит элемент `<div id="fastcomments-widget">` и скрипт, загружаемый с `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` для аккаунтов EU). Для посетителей, не авторизованных в WordPress, конфигурация виджета на странице определяет только пост, поэтому одна и та же кэшированная страница может отдаваться всем им. Новые комментарии появляются без очистки кэша.

#### Очистка кэша после активации

Страницы, кэшированные до активации плагина, всё ещё содержат прежний раздел комментариев темы. PressCACHE [автоматически очищает соответствующие страницы](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) при изменении или публикации поста, но активация плагина не изменяет ни один пост. Один раз после завершения настройки FastComments очистите все кэшированные страницы одним из способов, описанных в [инструкциях по очистке](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) Pagely:

- Админ-панель WordPress: нажмите `Pagely`, затем `App Dashboard` и нажмите `Purge All Caches + CDN`.
- Панель управления Atomic: нажмите `Apps` в левом меню, выберите приложение, нажмите значок CDN под именем приложения и нажмите `Purge Cache`. Дата `Last Purged` обновится до текущего времени.
- WP-CLI по SSH из домашнего каталога сайта ([Очистка кэша сайта WordPress с помощью WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Очистка кэша страниц и CDN Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Авторизованные пользователи и SSO

Когда опция SSO плагина включена, каждая страница содержит SSO-полезную нагрузку для авторизованного пользователя WordPress. PressCACHE не отдаёт кэшированные страницы посетителям, авторизованным в WordPress ([Что такое PressCACHE и как это работает](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), поэтому страница, содержащая SSO-полезную нагрузку одного пользователя, не будет отдана другому посетителю.

Pagely может настроить [пользовательские ключи кэша](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), включая ключ, который отдаёт кэшированные страницы авторизованным пользователям. Не используйте правило, кэширующее страницы для авторизованных пользователей, пока включён SSO FastComments.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) доставляет статические ресурсы сайта, такие как CSS, JavaScript, изображения и шрифты. Скрипт FastComments и API-запросы виджета идут на серверы FastComments, а не на домен сайта, поэтому PressCDN их не кэширует.