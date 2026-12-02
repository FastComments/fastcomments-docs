Прикључак копира коментаре из FastComments назад у WordPress базу података помоћу WP-Cron догађаја, `fastcomments_cron_hook`. Копија се чува ради резервних копија и за прикључке који читају WordPress коментаре. Коментари се посетиоцима приказују из FastComments, тако да распоред синхронизације не утиче на оно што посетиоци виде.

#### Интервал синхронизације

Изаберите колико често ће се синхронизација извршавати помоћу подешавања `Sync Interval` на страници `Advanced Settings` прикључка:

- Сваких 24 сата (подразумевано)
- Сваког сата
- Сваких 15 минута
- Сваких 5 минута

#### Како Pantheon извршава WP-Cron

Pantheon-ов WordPress upstream онемогућава WP-Cron при захтевима страница. Pantheon Cron уместо тога извршава `wp cron event run --due-now` једном на сат на сваком окружењу. Не извршава се на окружењима која су неактивна и угашена, а једно cron извршавање може трајати највише 180 секунди ([Pantheon документација: Cron за WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Интервали `Every 24 hours` и `Every hour` извршавају се по распореду са Pantheon Cron-ом. Интервали `Every 15 minutes` и `Every 5 minutes` извршавају се највише једном на сат, осим ако спољни сервис не позове cron сајта. Да би се cron извршавао чешће, Pantheon документација описује онемогућавање WP-Cron у `wp-config.php` изнад `require_once` за `wp-config-pantheon.php`, и позивање `https://example.com/wp-cron.php?doing_wp_cron` из спољног cron сервиса, на пример сваких 15 минута.

На WordPress Multisite-у, Pantheon Cron је подразумевано онемогућен и стандардни WP-Cron се извршава при захтевима страница.

#### Почетно отпремање коментара

Током подешавања, прикључак отпрема постојеће WordPress коментаре у FastComments док је страница за подешавање отворена. Ако се страница за подешавање затвори пре него што се отпремање заврши, отпремање се наставља кроз једнократне WP-Cron догађаје, који се на Pantheon-у извршавају са Pantheon Cron-ом једном на сат. Оставите страницу за подешавање отвореном док се отпремање не заврши.

#### Ручно покретање синхронизације

Синхронизација се може покренути у било ком тренутку са контролне табле прикључка помоћу `Manually Sync`, како је описано у [WordPress водичу](/guide-installation-wordpress.html). Помоћу Terminus-а, извршите заказане WP-Cron догађаје окружења:

[inline-code-attrs-start title = 'Извршавање заказаних cron догађаја помоћу Terminus-а'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]