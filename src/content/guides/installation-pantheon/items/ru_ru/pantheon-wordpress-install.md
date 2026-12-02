На Pantheon код можно добавлять или изменять только в среде Dev (и в средах Multidev). Test и Live получают код через деплои, и их код доступен только для чтения. Установка плагина из панели управления WordPress работает только на Dev в режиме подключения SFTP. Если WordPress запрашивает FTP-учётные данные, значит среда или режим подключения выбраны неверно.

#### Установка на Dev

1. В панели управления сайтом Pantheon откройте вкладку `Dev`, выберите `Code` и установите режим подключения `SFTP`.
2. Нажмите `Site Admin`, чтобы открыть панель управления WordPress среды Dev.
3. Перейдите в `Plugins > Add New`, найдите `FastComments` и нажмите `Install Now`.
4. Вернитесь в панель управления сайтом, просмотрите ожидающие изменения, введите сообщение коммита и нажмите `Commit`.

Плагин также доступен на [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Сайты на основе upstream `wordpress-composer-managed` от Pantheon добавляют плагины через Composer, используя зеркало WordPress.org, настроенное в файле `composer.json` сайта (WPackagist или WP Packages).

#### Деплой на Test и Live

1. Откройте вкладку `Test`, выберите `Deploys` и нажмите `Deploy Code from Development to Test Environment`.
2. Откройте вкладку `Live`, выберите `Deploys` и нажмите `Deploy Code from Test to Live Environment`.

Активация плагина хранится в базе данных, и у каждой среды своя база данных. Активируйте плагин в каждой среде, где нужен FastComments, через раздел `Plugins` в панели управления WordPress этой среды.

Те же шаги с помощью Terminus:

[inline-code-attrs-start title = 'Установка и деплой с помощью Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Запуск настройки на Live

Нажмите `FastComments` в левой навигации WordPress сайта Live и следуйте шагам настройки. База данных Live содержит актуальные комментарии сайта, поэтому запустите настройку именно там, чтобы загрузить их в FastComments. Настройка описана в [руководстве по WordPress](/guide-installation-wordpress.html).

#### Сетевые требования

Все запросы, выполняемые плагином, — это исходящие HTTPS-запросы от Pantheon к `fastcomments.com` или к `eu.fastcomments.com` для аккаунтов ЕС. REST-маршруты плагина по адресу `/wp-json/fastcomments/v1/api/` используются страницами администрирования плагина и требуют прав администратора.