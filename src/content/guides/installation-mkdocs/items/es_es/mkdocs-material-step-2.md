Material for MkDocs incluye la plantilla `partials/comments.html` al final del contenido de la página. La versión propia del tema de este archivo está vacía.

Copia el siguiente código en `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

La plantilla genera un encabezado, traducido por el tema al idioma del sitio, y un contenedor vacío. El atributo `data-page` del contenedor contiene los valores de la página actual:

- `urlId` identifica el hilo de comentarios de la página. Es la ruta de la página dentro del sitio, por ejemplo `/guide/install/`, o `/` para la página de inicio. Una página puede establecer un valor diferente con `comments_id`, como se describe en [Mover o Renombrar Páginas](#mkdocs-moving-pages).
- `url` es la URL completa de la página, generada a partir de `site_url`.
- `pageTitle` es el título que se muestra para la página en las herramientas de moderación.

El filtro `tojson` escapa los valores, de modo que las comillas en un título no rompan el marcado. Mantén las comillas simples alrededor del valor de `data-page`, porque el JSON contiene comillas dobles.

`page.url` no incluye la ruta establecida en `site_url`. Si publicas varias copias de la documentación con la misma cuenta de FastComments, por ejemplo una carpeta por versión, las páginas con la misma ruta comparten un hilo. Para separarlas, añade un prefijo al valor, por ejemplo `"/v2/" ~ page.url`.