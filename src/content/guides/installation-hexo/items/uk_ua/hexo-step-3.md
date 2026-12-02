Скрипти завантажуються під час запуску Hexo. Якщо `hexo server` уже запущено, зупиніть його та запустіть знову, щоб він завантажив `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Запуск локального сервера'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Відкрийте публікацію за адресою `http://localhost:4000/`, щоб перевірити, чи віджет коментарів з’являється під вмістом публікації.

Коли віджет з’являється належним чином, згенеруйте та розгорніть сайт за допомогою звичного робочого процесу, наприклад:

[inline-code-attrs-start title = 'Генерація та розгортання'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` видаляє файл кешу та раніше згенеровані файли, тому всі публікації буде згенеровано заново з новим скриптом.