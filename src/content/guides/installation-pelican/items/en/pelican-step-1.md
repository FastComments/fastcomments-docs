In the root folder of your project (the folder that contains `pelicanconf.py`), create a folder named `theme_overrides`. Inside it, create a file named `article.html`:

[inline-code-attrs-start title = 'File Locations'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Add the folder to `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

The value must be a list. Pelican searches the listed folders for templates before it searches the `templates` folder of the theme.

A relative path is resolved from the folder in which the `pelican` command runs, so run the command from the root folder of the project.
