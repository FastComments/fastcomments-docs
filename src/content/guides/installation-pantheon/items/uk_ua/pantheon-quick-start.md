Код додається в середовищі Dev і розгортається на Test та Live. Кожне середовище має власну базу даних, тому плагін або модуль активується та налаштовується в кожному середовищі окремо.

#### WordPress

1. Встановіть режим з'єднання SFTP для середовища Dev, встановіть плагін FastComments через `Plugins > Add New` у панелі керування WordPress сайту Dev і зафіксуйте зміну в Pantheon Site Dashboard.
2. Розгорніть код на Test та Live і активуйте плагін на Live.
3. Запустіть налаштування FastComments на Live.
4. За бажанням оберіть `Every hour` як `Sync Interval` у `Advanced Settings` плагіна. Pantheon Cron запускає WP-Cron раз на годину.

#### Drupal

1. У локальній копії репозиторію сайту виконайте `composer require drupal/fcom`, зафіксуйте `composer.json` і `composer.lock` та надішліть на Dev.
2. Увімкніть модуль командою `terminus drush <site>.dev -- en fastcomments -y` і налаштуйте його за адресою `/admin/config/content/fastcomments`.
3. Розгорніть код на Test та Live, потім увімкніть і налаштуйте модуль у кожному середовищі.

#### Обидва

Додайте власний домен сайту та домени `pantheonsite.io`, які ви використовуєте, на [сторінці налаштування доменів](https://fastcomments.com/auth/my-account/configure-domains). Налаштування Global CDN змінювати не потрібно.