Код се додаје на Dev окружењу и деплојује на Test и Live. Свако окружење има своју базу података, тако да се додатак или модул активира и конфигурише на сваком окружењу посебно.

#### WordPress

1. Поставите Dev окружење у SFTP режим повезивања, инсталирајте FastComments додатак преко `Plugins > Add New` на WordPress контролном панелу Dev сајта, и извршите commit промене у Pantheon Site Dashboard.
2. Деплојујте код на Test и Live, и активирајте додатак на Live.
3. Покрените FastComments подешавање на Live.
4. Опционо, изаберите `Every hour` као `Sync Interval` у `Advanced Settings` додатка. Pantheon Cron покреће WP-Cron једном на сат.

#### Drupal

1. У локалној копији репозиторијума сајта, покрените `composer require drupal/fcom`, извршите commit за `composer.json` и `composer.lock`, и push на Dev.
2. Омогућите модул командом `terminus drush <site>.dev -- en fastcomments -y`, и конфигуришите га на `/admin/config/content/fastcomments`.
3. Деплојујте код на Test и Live, затим омогућите и конфигуришите модул на сваком окружењу.

#### Оба

Додајте прилагођени домен сајта и `pantheonsite.io` домене које користите на [страници за конфигурацију домена](https://fastcomments.com/auth/my-account/configure-domains). Ниједно Global CDN подешавање не треба мењати.