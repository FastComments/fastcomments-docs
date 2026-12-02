В административной панели WordPress перейдите в `Plugins > Add Plugin`, найдите `FastComments`, нажмите `Install Now`, а затем `Activate`. Плагин также можно скачать с [wordpress.org](https://wordpress.org/plugins/fastcomments/) и загрузить через `Plugins > Add Plugin > Upload Plugin`.

После активации нажмите `FastComments` в меню администратора. Настройка спрашивает, находится ли ваш аккаунт в ЕС, подключает сайт к аккаунту FastComments и может загрузить существующие комментарии WordPress с сайта. Держите страницу настройки открытой до завершения загрузки. Каждый шаг настройки, а также модерация, уведомления и SSO описаны в [руководстве по WordPress](/guide-installation-wordpress.html).

#### Политики плагинов WP Engine

FastComments отсутствует в [списке запрещённых плагинов](https://wpengine.com/support/disallowed-plugins/) WP Engine. WP Engine заявляет, что этот список является единственным источником истины по запрещённым плагинам.

#### Сетевые требования

Вся связь между плагином и FastComments — это исходящий HTTPS от сервера WordPress к `fastcomments.com` или `eu.fastcomments.com` для аккаунтов ЕС. Комментарии синхронизируются обратно в WordPress путём опроса FastComments сервером WordPress, поэтому FastComments не открывает входящие соединения к сайту.

Страница настройки плагина вызывает административные REST API маршруты на сайте по пути `/wp-json/fastcomments/v1/api/`, запрашиваемые как `/index.php?rest_route=/fastcomments/v1/api/...`. Эти маршруты принимают запросы только от вошедших в систему администраторов.