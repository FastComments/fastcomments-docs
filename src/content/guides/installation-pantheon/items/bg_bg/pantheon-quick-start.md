Кодът се добавя в средата Dev и се разполага в Test и Live. Всяка среда има собствена база данни, така че плъгинът или модулът се активира и конфигурира във всяка среда.

#### WordPress

1. Задайте средата Dev на SFTP режим на връзка, инсталирайте плъгина FastComments от `Plugins > Add New` в WordPress таблото на Dev сайта и запишете промяната в Pantheon Site Dashboard.
2. Разположете кода в Test и Live и активирайте плъгина на Live.
3. Стартирайте настройката на FastComments на Live.
4. По избор изберете `Every hour` като `Sync Interval` в `Advanced Settings` на плъгина. Pantheon Cron изпълнява WP-Cron веднъж на час.

#### Drupal

1. В локално копие на хранилището на сайта изпълнете `composer require drupal/fcom`, запишете `composer.json` и `composer.lock` и изпратете към Dev.
2. Активирайте модула с `terminus drush <site>.dev -- en fastcomments -y` и го конфигурирайте на `/admin/config/content/fastcomments`.
3. Разположете кода в Test и Live, след което активирайте и конфигурирайте модула във всяка среда.

#### И в двата случая

Добавете персонализирания домейн на сайта и домейните `pantheonsite.io`, които използвате, на [страницата за конфигурация на домейни](https://fastcomments.com/auth/my-account/configure-domains). Не е необходимо да се променят настройки на Global CDN.