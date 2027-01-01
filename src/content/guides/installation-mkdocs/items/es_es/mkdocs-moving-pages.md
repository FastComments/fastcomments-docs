El hilo de comentarios de una página se identifica mediante su [urlId](/guide-customizations-and-configuration.html#url-id), que las plantillas de esta guía generan a partir de la ruta de la página. Cambiar el título de una página o el dominio del sitio no afecta a su hilo.

La ruta cambia cuando renombras o mueves el archivo Markdown, o cuando cambias la configuración de `use_directory_urls`. La página entonces carga un hilo nuevo y vacío. Los comentarios existentes se conservan bajo la ruta anterior.

Para conservar el hilo al mover una página, establece `comments_id` en el front matter de la página movida con su ruta anterior:

[inline-code-attrs-start title = 'Front Matter de una Página Movida'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

El valor debe coincidir exactamente con el `urlId` anterior, incluidas las barras inicial y final. Para una página generada a partir de `docs/guide/install.md`, el valor es `/guide/install/`. Si `use_directory_urls` es `false`, el valor es `/guide/install.html`.

`comments_id` es una propiedad definida por las plantillas de esta guía y no es una configuración de MkDocs. Dos páginas con el mismo `comments_id` muestran el mismo hilo.