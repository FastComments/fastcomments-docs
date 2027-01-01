Pelican pone los metadatos personalizados a disposición de las plantillas. La plantilla de esta guía lee un campo de metadatos llamado `comments` y omite el widget cuando su valor es `false`.

En un artículo en Markdown, añade el campo a los metadatos en la parte superior del archivo:

[inline-code-attrs-start title = 'Artículo en Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

En un artículo en reStructuredText, usa la sintaxis de lista de campos:

[inline-code-attrs-start title = 'Artículo en reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Desactivar los comentarios elimina el widget del artículo. Los comentarios existentes no se eliminan, y vuelven a aparecer si se elimina el campo.

Para dejar los comentarios desactivados por defecto, establece el campo en `DEFAULT_METADATA` en `pelicanconf.py`, y añade `Comments: true` a cada artículo que deba tener comentarios:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]