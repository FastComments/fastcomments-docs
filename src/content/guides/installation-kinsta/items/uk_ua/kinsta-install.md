Сайти Kinsta використовують стандартний установник плагінів WordPress. MyKinsta може оновлювати, активувати та деактивувати вже встановлені плагіни, але нові плагіни встановлюються з WordPress.

#### Встановлення з WordPress

1. Увійдіть у панель керування WordPress сайту.
2. Перейдіть до `Plugins > Add New` і знайдіть `FastComments`.
3. Натисніть `Install Now`, а потім `Activate`.

Плагін також можна завантажити з [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) та завантажити через `Plugins > Add New > Upload Plugin`.

FastComments відсутній у [списку заборонених і несумісних плагінів](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) Kinsta, тому Kinsta не блокує його встановлення.

#### Запуск налаштування

Натисніть `FastComments` у лівій навігації WordPress і дотримуйтесь кроків налаштування. Налаштування створює або підключає ваш обліковий запис FastComments, запитує, чи розміщено обліковий запис у ЄС, і може завантажити наявні коментарі WordPress. Кроки описані в [посібнику з WordPress](/guide-installation-wordpress.html).

Запускайте налаштування на робочому середовищі (live), яке містить поточні коментарі сайту. Перед тестуванням на проміжному (staging) середовищі Kinsta перегляньте розділ `Staging Environments and Domains`.

#### Мережеві вимоги

Усі запити, що виконуються плагіном, є вихідними HTTPS-запитами з сервера Kinsta до `fastcomments.com` або до `eu.fastcomments.com` для облікових записів у ЄС. REST-маршрути плагіна за адресою `/wp-json/fastcomments/v1/api/` використовуються адміністративними сторінками плагіна та вимагають прав адміністратора. Правила вхідного фаєрвола або зміни конфігурації Kinsta не потрібні.