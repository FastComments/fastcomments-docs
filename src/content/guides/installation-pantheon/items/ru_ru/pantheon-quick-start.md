Код добавляется в среде Dev и развертывается в Test и Live. В каждой среде своя база данных, поэтому плагин или модуль активируется и настраивается в каждой среде отдельно.

#### WordPress

1. Установите режим подключения SFTP для среды Dev, установите плагин FastComments через `Plugins > Add New` в панели управления WordPress сайта Dev и зафиксируйте изменение в Pantheon Site Dashboard.
2. Разверните код в Test и Live и активируйте плагин на Live.
3. Выполните настройку FastComments на Live.
4. При желании выберите `Every hour` в качестве `Sync Interval` в `Advanced Settings` плагина. Pantheon Cron запускает WP-Cron раз в час.

#### Drupal

1. В локальном клоне репозитория сайта выполните `composer require drupal/fcom`, зафиксируйте `composer.json` и `composer.lock` и отправьте изменения в Dev.
2. Включите модуль командой `terminus drush <site>.dev -- en fastcomments -y` и настройте его по адресу `/admin/config/content/fastcomments`.
3. Разверните код в Test и Live, затем включите и настройте модуль в каждой среде.

#### Для обеих платформ

Добавьте пользовательский домен сайта и используемые вами домены `pantheonsite.io` на [странице настройки доменов](https://fastcomments.com/auth/my-account/configure-domains). Настройки Global CDN менять не нужно.