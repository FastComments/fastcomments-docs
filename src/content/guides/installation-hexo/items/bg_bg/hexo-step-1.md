Hexo зарежда всеки JavaScript файл в папката `scripts` на сайта по време на инициализация.

В основната папка на вашия Hexo сайт (папката, която съдържа `_config.yml`), създайте папка с име `scripts`, ако не съществува. В нея създайте файл с име `fastcomments.js`:

[inline-code-attrs-start title = 'Местоположение на файла'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Използвайте папката `scripts` на сайта, а не папка вътре в темата, така че файлът да се запази, когато темата бъде обновена или заменена.