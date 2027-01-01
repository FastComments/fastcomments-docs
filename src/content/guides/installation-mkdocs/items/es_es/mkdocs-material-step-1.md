En la carpeta raíz de tu proyecto (la carpeta que contiene `mkdocs.yml`), crea las siguientes carpetas y archivos vacíos:

[inline-code-attrs-start title = 'Ubicaciones de archivos'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Añade las siguientes configuraciones a `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Combina estas configuraciones con las que ya existen en el archivo. Si `custom_dir` ya está configurado, usa la carpeta existente en lugar de `overrides`.

- `site_url` es la dirección donde se publica el sitio. MkDocs la usa para generar la URL completa de cada página, que FastComments utiliza para los enlaces en los correos de notificación y en la página de moderación. La carga instantánea (`navigation.instant`) también la requiere.
- `custom_dir` es la carpeta que contiene las anulaciones de plantillas. Los archivos que contiene reemplazan los archivos del tema con la misma ruta.
- Las rutas de `extra_javascript` son relativas a la carpeta `docs`.