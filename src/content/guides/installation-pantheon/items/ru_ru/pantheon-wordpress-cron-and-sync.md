Плагин копирует комментарии из FastComments обратно в базу данных WordPress с помощью события WP-Cron, `fastcomments_cron_hook`. Копия хранится для резервных копий и для плагинов, которые читают комментарии WordPress. Посетителям комментарии показываются из FastComments, поэтому расписание синхронизации не влияет на то, что видят посетители.

#### Интервал синхронизации

Выберите, как часто выполняется синхронизация, с помощью настройки `Sync Interval` на странице `Advanced Settings` плагина:

- Каждые 24 часа (по умолчанию)
- Каждый час
- Каждые 15 минут
- Каждые 5 минут

#### Как Pantheon запускает WP-Cron

В WordPress-апстриме Pantheon WP-Cron отключён при запросах страниц. Вместо этого Pantheon Cron запускает `wp cron event run --due-now` раз в час в каждом окружении. Он не запускается в окружениях, которые простаивают и были отключены, а выполнение cron может занимать не более 180 секунд ([Документация Pantheon: Cron для WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Интервалы `Every 24 hours` и `Every hour` выполняются по расписанию с Pantheon Cron. Интервалы `Every 15 minutes` и `Every 5 minutes` выполняются не чаще одного раза в час, если только внешний сервис не вызывает cron сайта. Чтобы запускать cron чаще, документация Pantheon описывает отключение WP-Cron в `wp-config.php` выше `require_once` для `wp-config-pantheon.php` и вызов `https://example.com/wp-cron.php?doing_wp_cron` из внешнего cron-сервиса, например каждые 15 минут.

В WordPress Multisite Pantheon Cron отключён по умолчанию, и стандартный WP-Cron запускается при запросах страниц.

#### Первоначальная загрузка комментариев

Во время настройки плагин загружает существующие комментарии WordPress в FastComments, пока открыта страница настройки. Если страница настройки закрыта до завершения загрузки, загрузка продолжается через одноразовые события WP-Cron, которые на Pantheon выполняются с Pantheon Cron раз в час. Держите страницу настройки открытой до завершения загрузки.

#### Запуск синхронизации вручную

Синхронизацию можно запустить в любой момент из панели плагина с помощью `Manually Sync`, как описано в [руководстве по WordPress](/guide-installation-wordpress.html). С помощью Terminus выполните запланированные события WP-Cron окружения:

[inline-code-attrs-start title = 'Запуск запланированных событий Cron с Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]