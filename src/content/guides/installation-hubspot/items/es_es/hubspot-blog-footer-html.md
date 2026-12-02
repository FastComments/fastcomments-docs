La pestaña `Templates` de la configuración del blog tiene secciones de `Header HTML` y `Footer HTML`. HubSpot genera el Footer HTML a través de la variable HubL `standard_footer_includes`, que las plantillas de página y de blog deben colocar antes de la etiqueta de cierre `</body>`. El código añadido allí se ejecuta en cada publicación sin necesidad de editar la plantilla de la publicación del blog.

1. En su cuenta de HubSpot, haga clic en el icono de configuración en la barra de navegación superior.
2. En la barra lateral izquierda, vaya a `Content` > `Blog`.
3. Si la cuenta tiene más de un blog, seleccione el blog en el menú desplegable `Current view`.
4. Haga clic en la pestaña `Templates`.
5. Seleccione `Use custom header/footer HTML for blog posts`. Sin esta opción, el Footer HTML también se aplica a la página de listado del blog, que entonces mostraría su propio hilo de comentarios.
6. Pegue el fragmento de código siguiente en el footer HTML para las publicaciones del blog.
7. Haga clic en `Save` en la parte inferior izquierda.

[inline-code-attrs-start title = 'Fragmento de HTML del footer del blog de HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // El widget se inserta después del primer elemento que coincida con este selector.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Reemplace `demo` con su ID de tenant, que se muestra en el [fragmento de código de su cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

El script coloca el widget después del primer elemento `<article>` de la página. Si su plantilla de publicación del blog no envuelve la publicación en un elemento `<article>`, establezca `afterSelector` en un selector CSS que coincida con el elemento después del cual deben ir los comentarios, como el contenedor del cuerpo de la publicación. Si ningún elemento coincide, el widget se añade al final del elemento `<main>`, o al final de la página cuando no hay ningún elemento `<main>`.

Si ya existe un elemento con el ID `fastcomments-widget` en la página, el script renderiza el widget en ese elemento en su lugar.

`urlId` se establece en la ruta de la página, por lo que cada publicación tiene su propio hilo de comentarios, y los parámetros de consulta o un dominio diferente no crean un hilo separado. Cambiar el slug de la URL de una publicación cambia su ruta, lo que inicia un hilo nuevo y vacío para esa publicación. El método de [plantilla de publicación del blog codificada](#hubspot-blog-post-template) identifica los hilos por ID de publicación en su lugar.