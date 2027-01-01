La plantilla del Paso 2 muestra el widget en las páginas donde la propiedad `comments` es `true`.

#### Una página

Añade `comments: true` al front matter en la parte superior del archivo Markdown de la página:

[inline-code-attrs-start title = 'Front Matter de la página'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Todas las páginas de una carpeta

El plugin meta aplica front matter a cada página de una carpeta y sus subcarpetas. Está incluido con Material for MkDocs 9.6.0 y posteriores. Actívalo en `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs habilita el plugin `search` por defecto solo cuando la configuración `plugins` está ausente, así que lista `search` explícitamente para mantener la barra de búsqueda.

Crea un archivo llamado `.meta.yml` en la carpeta, por ejemplo `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Para desactivar los comentarios en una página de la carpeta, establece `comments: false` en el front matter de esa página.

#### Todas las páginas

Para mostrar comentarios en todas las páginas sin el plugin meta, reemplaza la primera línea de `overrides/partials/comments.html` por lo siguiente:

[inline-code-attrs-start title = 'Condición para todas las páginas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Las páginas que establezcan `comments: false` en su front matter no mostrarán el widget. Las páginas de listado de publicaciones generadas por el plugin de blog usan una plantilla que no incluye el partial de comentarios, por lo que el widget aparece en las publicaciones del blog y no en los listados.

#### Previsualizar el sitio

Inicia el servidor local con `mkdocs serve` y abre una página que tenga los comentarios habilitados. El widget aparece debajo del contenido de la página.

La vista previa local y el sitio publicado usan el mismo `urlId` para una página, por lo que los comentarios publicados en la vista previa se añaden al hilo de la página publicada.