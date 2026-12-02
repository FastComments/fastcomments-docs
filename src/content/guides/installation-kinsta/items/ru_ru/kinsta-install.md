На сайтах Kinsta используется стандартный установщик плагинов WordPress. MyKinsta может обновлять, активировать и деактивировать уже установленные плагины, но новые плагины устанавливаются через WordPress.

#### Установка из WordPress

1. Войдите в панель управления WordPress сайта.
2. Перейдите в `Plugins > Add New` и выполните поиск `FastComments`.
3. Нажмите `Install Now`, затем `Activate`.

Плагин также можно скачать со страницы [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) и загрузить через `Plugins > Add New > Upload Plugin`.

FastComments отсутствует в [списке запрещённых и несовместимых плагинов](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) Kinsta, поэтому Kinsta не блокирует его установку.

#### Запуск настройки

Нажмите `FastComments` в левой навигации WordPress и следуйте шагам настройки. Настройка создаёт или подключает вашу учётную запись FastComments, спрашивает, размещена ли учётная запись в ЕС, и может загрузить существующие комментарии WordPress. Шаги описаны в [руководстве по WordPress](/guide-installation-wordpress.html).

Запустите настройку на рабочем (live) окружении, где хранятся текущие комментарии сайта. Перед тестированием на промежуточном (staging) окружении Kinsta см. раздел `Staging Environments and Domains`.

#### Сетевые требования

Все запросы, выполняемые плагином, — это исходящие HTTPS-запросы с сервера Kinsta к `fastcomments.com` или к `eu.fastcomments.com` для учётных записей в ЕС. REST-маршруты плагина по пути `/wp-json/fastcomments/v1/api/` используются страницами администрирования плагина и требуют прав администратора. Никакие правила входящего файрвола или изменения конфигурации Kinsta не требуются.