Se usa el mismo código en ambos constructores y en todas las páginas que deben tener comentarios:

[inline-code-attrs-start title = 'Código de FastComments para beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Reemplace `demo` por su ID de tenant, que se muestra en la [página de código de cuenta](https://fastcomments.com/auth/my-account/get-acct-code).

#### Hilos de comentarios

El código usa la ruta de la página, por ejemplo `/community`, como `urlId` que identifica el hilo de comentarios. Los parámetros de consulta no forman parte de la ruta. Un lector que sigue un enlace desde un correo electrónico con parámetros como `utm_source` ve el mismo hilo que un lector que abre la página directamente.

Si el slug de una página cambia, su ruta cambia y se usa un nuevo hilo.

Si se usa una cuenta de FastComments para varios sitios web de beehiiv, añada un prefijo diferente para cada sitio web, por ejemplo `urlId: 'my-newsletter' + path`. De lo contrario, las páginas con la misma ruta en ambos sitios web comparten un hilo. Consulte [URL ID](/guide-customizations-and-configuration.html#url-id) para más detalles.

#### Navegación sin carga de página

La documentación de beehiiv no indica si un sitio web publicado carga un nuevo documento para cada página, o si los scripts se ejecutan de nuevo cuando un visitante se desplaza entre páginas. El código comprueba la ruta de la página dos veces por segundo. Cuando la ruta cambia, elimina el widget y carga el hilo para la nueva ruta.