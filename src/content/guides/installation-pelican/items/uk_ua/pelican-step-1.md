У кореневій папці вашого проєкту (папці, що містить `pelicanconf.py`), створіть папку з назвою `theme_overrides`. Усередині неї створіть файл з назвою `article.html`:

[inline-code-attrs-start title = 'Розташування файлів'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Додайте папку до `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Значенням має бути список. Pelican шукає шаблони у перелічених папках перед тим, як шукати у папці `templates` теми.

Відносний шлях розвʼязується відносно папки, у якій виконується команда `pelican`, тому запускайте команду з кореневої папки проєкту.