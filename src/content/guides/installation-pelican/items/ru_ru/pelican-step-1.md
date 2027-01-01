В корневой папке вашего проекта (папке, содержащей `pelicanconf.py`), создайте папку с именем `theme_overrides`. Внутри неё создайте файл с именем `article.html`:

[inline-code-attrs-start title = 'Расположение файлов'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Добавьте папку в `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Значение должно быть списком. Pelican ищет шаблоны в указанных папках перед тем, как искать в папке `templates` темы.

Относительный путь разрешается относительно папки, из которой запускается команда `pelican`, поэтому запускайте команду из корневой папки проекта.