На Pantheon код можна додавати чи змінювати лише в середовищі Dev (та в середовищах Multidev). Test і Live отримують код через деплої, і їхній код доступний лише для читання. Встановлення плагіна з панелі керування WordPress працює лише на Dev у режимі підключення SFTP. Якщо WordPress запитує облікові дані FTP, це означає, що середовище або режим підключення обрано неправильно.

#### Встановлення на Dev

1. У Site Dashboard Pantheon відкрийте вкладку `Dev`, виберіть `Code` і встановіть режим підключення `SFTP`.
2. Натисніть `Site Admin`, щоб відкрити панель керування WordPress середовища Dev.
3. Перейдіть до `Plugins > Add New`, знайдіть `FastComments` і натисніть `Install Now`.
4. Поверніться до Site Dashboard, перегляньте очікувані зміни, введіть повідомлення коміту та натисніть `Commit`.

Плагін також доступний на [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Сайти на основі upstream `wordpress-composer-managed` від Pantheon додають плагіни за допомогою Composer, з дзеркала WordPress.org, налаштованого у файлі `composer.json` сайту (WPackagist або WP Packages).

#### Деплой на Test і Live

1. Відкрийте вкладку `Test`, виберіть `Deploys` і натисніть `Deploy Code from Development to Test Environment`.
2. Відкрийте вкладку `Live`, виберіть `Deploys` і натисніть `Deploy Code from Test to Live Environment`.

Активація плагіна зберігається в базі даних, а кожне середовище має власну базу даних. Активуйте плагін у кожному середовищі, де потрібен FastComments, через `Plugins` у панелі керування WordPress цього середовища.

Ті самі кроки за допомогою Terminus:

[inline-code-attrs-start title = 'Встановлення та деплой за допомогою Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Запуск налаштування на Live

Натисніть `FastComments` у лівій навігації WordPress сайту Live і виконайте кроки налаштування. База даних Live містить поточні коментарі сайту, тому запускайте налаштування саме там, щоб завантажити їх до FastComments. Налаштування описано в [посібнику з WordPress](/guide-installation-wordpress.html).

#### Мережеві вимоги

Усі запити, які виконує плагін, є вихідними HTTPS-запитами з Pantheon до `fastcomments.com` або до `eu.fastcomments.com` для облікових записів EU. REST-маршрути плагіна за адресою `/wp-json/fastcomments/v1/api/` використовуються адміністративними сторінками плагіна та вимагають прав адміністратора.