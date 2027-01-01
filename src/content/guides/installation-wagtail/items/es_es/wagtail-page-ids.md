El hilo de comentarios se identifica por el ID de la página de Wagtail, por lo que el hilo sigue al registro de la página.

- Mover una página, o cambiar su slug, mantiene su ID. La página conserva sus comentarios.
- Copiar una página crea una nueva página con un nuevo ID. La copia comienza con un hilo vacío, y la página original conserva sus comentarios.
- Un alias de una página es una página separada con su propio ID. Tiene su propio hilo.

#### Páginas traducidas

En Wagtail, cada traducción de una página es una página separada con su propio ID. Por defecto, cada traducción tiene, por lo tanto, su propio hilo de comentarios.

Las traducciones de la misma página comparten el mismo valor de `translation_key`, un UUID. El módulo `simple_translation` de Wagtail mantiene este valor cuando copia una página a otro idioma. Para mostrar un único hilo de comentarios en todas las traducciones de una página, use la clave de traducción como `urlId` en `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Un hilo para todas las traducciones'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail asigna a una página un nuevo `translation_key` cuando la página se copia en el explorador de páginas, por lo que una copia todavía tiene su propio hilo.

Elija el valor antes de que el sitio tenga comentarios. Cambiar `urlId` en un sitio en producción hace que cada página cargue un hilo diferente, y los comentarios en los hilos existentes ya no se muestran.