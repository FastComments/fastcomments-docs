Плагін копіює нові коментарі, редагування та видалення з FastComments до бази даних WordPress за допомогою події WP-Cron, `fastcomments_cron_hook`. Інтервал налаштовується параметром `Sync Interval` у розділі `Advanced Settings` на сторінці плагіна FastComments: кожні 24 години (за замовчуванням), щогодини, кожні 15 хвилин або кожні 5 хвилин. Велике початкове імпортування коментарів також продовжується у фоновому режимі через одноразові події WP-Cron.

#### Як Pagely запускає WP-Cron

На Pagely WP-Cron не запускається під час завантаження сторінок. Серверний cron виконує заплановані завдання WordPress кожні три хвилини за замовчуванням на тарифах VPS, і цей інтервал можна змінити ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). Синхронізація FastComments виконується за розкладом незалежно від того, чи подаються сторінки з кешу, із затримкою приблизно до трьох хвилин після настання терміну. Зміни конфігурації не потрібні.

Панель керування WordPress може показувати повідомлення про те, що `DISABLE_WP_CRON` встановлено на true і що заплановані завдання не виконуються. Pagely документує це повідомлення як очікувану поведінку: заплановані завдання натомість виконує серверний cron ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Перевірка події синхронізації

Через SSH перегляньте подію синхронізації та час її наступного запуску за допомогою WP-CLI або запустіть її негайно:

[inline-code-attrs-start title = 'Перевірка події синхронізації FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Синхронізацію також можна запустити зі сторінки плагіна FastComments за допомогою кнопки `Manually Sync`.