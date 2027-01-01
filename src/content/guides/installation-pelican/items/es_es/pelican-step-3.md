Genera el sitio e inicia el servidor local desde la carpeta raíz del proyecto:

[inline-code-attrs-start title = 'Previsualizar el sitio'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Abre un artículo en `http://localhost:8000/`. El widget aparece debajo del artículo.

La opción `--autoreload` observa el contenido, el archivo de configuración y el tema. No observa las carpetas en `THEME_TEMPLATES_OVERRIDES`, por lo que debes reiniciar el comando después de editar `theme_overrides/article.html`.

#### SITEURL en desarrollo y producción

Un proyecto creado con `pelican-quickstart` tiene dos archivos de configuración:

- `pelicanconf.py` se usa para el desarrollo local y define `SITEURL = ""`. La plantilla entonces omite `url`, y el widget usa la dirección de la página en el navegador.
- `publishconf.py` se usa para el sitio publicado. Define `SITEURL` en este archivo con la dirección del sitio, incluyendo `https://` y sin barra final.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importa la configuración de `pelicanconf.py`, por lo que no es necesario repetir `THEME_TEMPLATES_OVERRIDES`.

Genera la versión de producción del sitio con `publishconf.py` y luego despliega la carpeta `output` con tu flujo de trabajo habitual:

[inline-code-attrs-start title = 'Generar el sitio de producción'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

El `urlId` de un artículo es el mismo en ambas versiones, por lo que los comentarios publicados en la vista previa local se añaden al hilo del artículo publicado.