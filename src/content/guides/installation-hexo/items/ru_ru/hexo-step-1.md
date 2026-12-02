Hexo при инициализации загружает все JavaScript-файлы в папке `scripts` сайта.

В корневой папке вашего Hexo-сайта (папке, содержащей `_config.yml`) создайте папку с именем `scripts`, если она ещё не существует. Внутри неё создайте файл с именем `fastcomments.js`:

[inline-code-attrs-start title = 'Расположение файла'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Используйте папку `scripts` самого сайта, а не папку внутри темы, чтобы файл сохранялся при обновлении или замене темы.