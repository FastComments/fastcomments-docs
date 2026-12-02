Abre la plantilla de entrada y añade el siguiente código donde deban aparecer los comentarios, normalmente después del cuerpo de la entrada.

[inline-code-attrs-start title = 'Fragmento de plantilla de entrada de Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Reemplaza `demo` con tu ID de inquilino, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si la plantilla extiende un diseño con `{% extends %}`, coloca el código dentro del `{% block %}` que genera el contenido de la página. Twig no permite que una plantilla que extiende otra plantilla genere contenido fuera de los bloques.

El fragmento utiliza estas propiedades de la entrada:

- `entry.id`: el ID de elemento de la entrada. Se usa como [urlId](/guide-customizations-and-configuration.html#url-id), de modo que el hilo permanezca vinculado a la entrada cuando cambien su slug o el `Entry URI Format` de la sección.
- `entry.url`: la URL completa de la entrada. FastComments la usa para enlazar a la entrada desde los correos de notificación y la página de moderación.
- `entry.title`: el título de la entrada, almacenado con el hilo para su uso en las herramientas de moderación.

El filtro `e('js')` escapa los valores para que las comillas en un título o URL no rompan la cadena de JavaScript.

Guarda la plantilla y carga una entrada de la sección. El widget de comentarios aparecerá donde se añadió el código.