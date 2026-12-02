Hexo під час ініціалізації завантажує кожен JavaScript-файл у папці `scripts` сайту.

У кореневій папці вашого Hexo-сайту (папці, що містить `_config.yml`) створіть папку з назвою `scripts`, якщо її не існує. Усередині неї створіть файл з назвою `fastcomments.js`:

[inline-code-attrs-start title = 'Розташування файлу'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Використовуйте папку `scripts` сайту, а не папку всередині теми, щоб файл зберігався під час оновлення або заміни теми.