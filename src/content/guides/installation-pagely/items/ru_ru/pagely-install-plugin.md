В админ-панели WordPress перейдите в `Plugins > Add Plugin`, найдите `FastComments`, нажмите `Install Now`, а затем `Activate`. Плагин также можно скачать с [wordpress.org](https://wordpress.org/plugins/fastcomments/) и загрузить через `Plugins > Add Plugin > Upload Plugin`.

После активации нажмите `FastComments` в меню админ-панели. Настройка спрашивает, находится ли ваш аккаунт в ЕС, связывает сайт с аккаунтом FastComments и может загрузить существующие комментарии WordPress с сайта. Держите страницу настройки открытой до завершения загрузки. Каждый шаг настройки, а также модерация, уведомления и SSO описаны в [руководстве по WordPress](/guide-installation-wordpress.html).

#### Политики плагинов Pagely

FastComments отсутствует в [списке запрещённых плагинов](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) Pagely.

Pagely [автоматически обновляет плагины WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), поэтому новые версии плагина FastComments устанавливаются без ручных обновлений.

#### Сетевые требования

Вся связь между плагином и FastComments — это исходящий HTTPS с сервера WordPress на `fastcomments.com` или `eu.fastcomments.com` для аккаунтов в ЕС. Комментарии синхронизируются обратно в WordPress путём опроса FastComments сервером WordPress, поэтому FastComments не открывает входящие соединения к сайту. Pagely требует обращения в поддержку и добавления IP в белый список в своём WAF только для [входящих соединений из внешних систем](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), поэтому обращение в поддержку Pagely для FastComments не требуется.