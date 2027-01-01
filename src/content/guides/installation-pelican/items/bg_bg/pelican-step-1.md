В основната папка на вашия проект (папката, която съдържа `pelicanconf.py`), създайте папка с име `theme_overrides`. В нея създайте файл с име `article.html`:

[inline-code-attrs-start title = 'Местоположения на файловете'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Добавете папката към `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Стойността трябва да е списък. Pelican търси шаблони в изброените папки, преди да търси в папката `templates` на темата.

Относителен път се разрешава спрямо папката, в която се изпълнява командата `pelican`, затова изпълнявайте командата от основната папка на проекта.