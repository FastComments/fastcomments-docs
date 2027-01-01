#### Оновлення

Плагін оновлюється шляхом заміни його каталогу в репозиторії. У новій гілці:

[inline-code-attrs-start title = 'Оновлення плагіна FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Надішліть гілку та відкрийте pull request так само, як під час першого встановлення. Плагін визначає нову версію при першому запиті до WordPress після розгортання та за потреби оновлює свої таблиці бази даних. З\'єднання з FastComments і налаштування плагіна зберігаються.

Панель `Plugins` у VIP Dashboard показує доступні оновлення для розгорнутих плагінів ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Видалення

Деактивація плагіна видаляє токен з\'єднання з бази даних WordPress і скасовує заплановану подію синхронізації. Цей код виконується лише тоді, коли плагін деактивується на екрані `Plugins`. Видалення рядка з `plugin-loader.php` не запускає його, і токен із запланованою подією залишаються в базі даних.

Щоб видалити плагін, який було активовано в коді:

1. Видаліть рядок `wpcom_vip_load_plugin()` з `/client-mu-plugins/plugin-loader.php` і розгорніть зміни. Залиште каталог `plugins/fastcomments`.
2. На екрані `Plugins` натисніть `Activate` під FastComments, якщо плагін неактивний, а потім натисніть `Deactivate`.
3. Видаліть каталог `plugins/fastcomments` з репозиторію та розгорніть зміни.

Коментарі, які було синхронізовано з WordPress, залишаються в базі даних WordPress, а розділ коментарів теми знову відображається. Коментарі у вашому обліковому записі FastComments не видаляються. Щоб спочатку скопіювати недавні коментарі до WordPress, виконайте `Manually Sync` перед видаленням плагіна.