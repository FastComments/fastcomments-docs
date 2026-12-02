Плагін копіює коментарі з FastComments назад у базу даних WordPress за допомогою події WP-Cron, `fastcomments_cron_hook`. Копія зберігається для резервних копій та для плагінів, які читають коментарі WordPress. Відвідувачам коментарі показуються з FastComments, тому розклад синхронізації не впливає на те, що бачать відвідувачі.

#### Інтервал синхронізації

Виберіть, як часто виконується синхронізація, за допомогою налаштування `Sync Interval` на сторінці `Advanced Settings` плагіна:

- Кожні 24 години (за замовчуванням)
- Щогодини
- Кожні 15 хвилин
- Кожні 5 хвилин

#### Як Pantheon виконує WP-Cron

WordPress-апстрім Pantheon вимикає WP-Cron під час запитів до сторінок. Натомість Pantheon Cron виконує `wp cron event run --due-now` раз на годину на кожному середовищі. Він не виконується на середовищах, які простоюють і були зупинені, а виконання cron може тривати щонайбільше 180 секунд ([Документація Pantheon: Cron для WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Інтервали `Every 24 hours` та `Every hour` виконуються за розкладом за допомогою Pantheon Cron. Інтервали `Every 15 minutes` та `Every 5 minutes` виконуються щонайбільше раз на годину, якщо зовнішній сервіс не викликає cron сайту. Щоб запускати cron частіше, документація Pantheon описує вимкнення WP-Cron у `wp-config.php` вище `require_once` для `wp-config-pantheon.php` та виклик `https://example.com/wp-cron.php?doing_wp_cron` із зовнішнього cron-сервісу, наприклад, кожні 15 хвилин.

На WordPress Multisite Pantheon Cron вимкнено за замовчуванням, і стандартний WP-Cron виконується під час запитів до сторінок.

#### Початкове завантаження коментарів

Під час налаштування плагін завантажує наявні коментарі WordPress до FastComments, поки сторінка налаштування відкрита. Якщо сторінку налаштування закрито до завершення завантаження, воно продовжується через одноразові події WP-Cron, які на Pantheon виконуються за допомогою Pantheon Cron раз на годину. Тримайте сторінку налаштування відкритою до завершення завантаження.

#### Ручний запуск синхронізації

Синхронізацію можна запустити будь-коли з панелі керування плагіном за допомогою `Manually Sync`, як описано в [посібнику з WordPress](/guide-installation-wordpress.html). За допомогою Terminus виконайте заплановані події WP-Cron середовища:

[inline-code-attrs-start title = 'Виконання запланованих подій cron за допомогою Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]