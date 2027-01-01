En la carpeta raíz de tu proyecto (la carpeta que contiene `pelicanconf.py`), crea una carpeta llamada `theme_overrides`. Dentro de ella, crea un archivo llamado `article.html`:

[inline-code-attrs-start title = 'Ubicaciones de archivos'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Añade la carpeta a `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

El valor debe ser una lista. Pelican busca las plantillas en las carpetas listadas antes de buscar en la carpeta `templates` del tema.

Una ruta relativa se resuelve desde la carpeta en la que se ejecuta el comando `pelican`, así que ejecuta el comando desde la carpeta raíz del proyecto.