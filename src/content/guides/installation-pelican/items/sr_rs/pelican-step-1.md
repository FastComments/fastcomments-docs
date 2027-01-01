У кореном фолдера вашег пројекта (фолдер који садржи `pelicanconf.py`), направите фолдер под називом `theme_overrides`. Унутар њега направите датотеку под називом `article.html`:

[inline-code-attrs-start title = 'Локације датотека'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Додајте фолдер у `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Вредност мора бити листа. Pelican претражује наведене фолдере за шаблоне пре него што претражи `templates` фолдер теме.

Релативна путања се разрешава у односу на фолдер у којем се извршава команда `pelican`, па покрените команду из кореног фолдера пројекта.