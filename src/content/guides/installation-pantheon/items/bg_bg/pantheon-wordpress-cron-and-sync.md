Плъгинът копира коментарите от FastComments обратно в базата данни на WordPress чрез WP-Cron събитие, `fastcomments_cron_hook`. Копието се съхранява за резервни копия и за плъгини, които четат коментарите на WordPress. Коментарите се показват на посетителите от FastComments, така че графикът на синхронизацията не влияе на това, което виждат посетителите.

#### Интервал на синхронизация

Изберете колко често да се изпълнява синхронизацията чрез настройката `Sync Interval` на страницата `Advanced Settings` на плъгина:

- На всеки 24 часа (по подразбиране)
- Всеки час
- На всеки 15 минути
- На всеки 5 минути

#### Как Pantheon изпълнява WP-Cron

WordPress upstream на Pantheon деактивира WP-Cron при заявки към страниците. Вместо това Pantheon Cron изпълнява `wp cron event run --due-now` веднъж на час на всяка среда. Той не се изпълнява в среди, които са неактивни и са били спрени, а едно изпълнение на cron може да отнеме най-много 180 секунди ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Интервалите `Every 24 hours` и `Every hour` се изпълняват по график с Pantheon Cron. Интервалите `Every 15 minutes` и `Every 5 minutes` се изпълняват най-много веднъж на час, освен ако външна услуга не извиква cron на сайта. За да изпълнявате cron по-често, документацията на Pantheon описва деактивирането на WP-Cron в `wp-config.php` над `require_once` за `wp-config-pantheon.php` и извикване на `https://example.com/wp-cron.php?doing_wp_cron` от външна cron услуга, например на всеки 15 минути.

При WordPress Multisite, Pantheon Cron е деактивиран по подразбиране и стандартният WP-Cron се изпълнява при заявки към страниците.

#### Първоначално качване на коментари

По време на настройката плъгинът качва съществуващите коментари на WordPress в FastComments, докато страницата за настройка е отворена. Ако страницата за настройка бъде затворена преди качването да приключи, качването продължава чрез еднократни WP-Cron събития, които на Pantheon се изпълняват с Pantheon Cron веднъж на час. Дръжте страницата за настройка отворена, докато качването завърши.

#### Ръчно стартиране на синхронизацията

Синхронизацията може да бъде стартирана по всяко време от таблото на плъгина с `Manually Sync`, както е описано в [ръководството за WordPress](/guide-installation-wordpress.html). С Terminus изпълнете предстоящите WP-Cron събития на дадена среда:

[inline-code-attrs-start title = 'Изпълнение на предстоящите cron събития с Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]