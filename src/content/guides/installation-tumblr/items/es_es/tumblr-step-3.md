En el HTML del tema, busca la etiqueta de cierre `{/block:Posts}`. Tumblr renderiza todo lo que está entre `{block:Posts}` y `{/block:Posts}` una vez por cada publicación. Pega el siguiente código directamente antes de `{/block:Posts}`:

[inline-code-attrs-start title = 'Código de FastComments para Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Cuando inicias sesión en FastComments, el fragmento contiene tu ID de inquilino en lugar de `demo`. Si sigue mostrando `tenantId: 'demo'`, inicia sesión y recarga esta página, o reemplaza `demo` con tu ID de inquilino.

Para comprobar el resultado, haz clic en `Update Preview`. Cuando hayas terminado, haz clic en la flecha de retroceso y luego en `Save`.

El código funciona de la siguiente manera:

- `{block:PermalinkPage}` renderiza su contenido solo en las páginas de enlace permanente de las publicaciones, por lo que el widget no se añade a las páginas que listan varias publicaciones.
- `{PostID}` es el ID numérico de la publicación y se usa como `urlId`. El hilo de comentarios permanece asociado a la publicación si su enlace permanente cambia.
- `{JSPermalink}` genera el enlace permanente de la publicación como una cadena de JavaScript, incluidas las comillas. Se almacena como el enlace a la publicación en las notificaciones y las herramientas de moderación.

Para posicionar el widget en otro lugar de la página de enlace permanente, mueve el código a otra ubicación dentro del bloque `{block:Posts}`.