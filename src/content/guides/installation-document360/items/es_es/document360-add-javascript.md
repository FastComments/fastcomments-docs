1. En el portal de la base de conocimiento, ve a `Settings` > `Knowledge base site`.
2. En el panel de navegación izquierdo, abre `Site customization` y haz clic en `Custom CSS & JavaScript`.
3. Selecciona la pestaña `JavaScript`.
4. Pega el siguiente código. Si el editor ya contiene código, pégalo después del código existente.

[inline-code-attrs-start title = 'JavaScript de FastComments para Document360'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // El código de idioma del idioma predeterminado de tu base de conocimiento.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Devuelve false para ocultar los comentarios en un artículo.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Solo las páginas de artículos contienen un elemento d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Reemplaza `demo` con tu ID de inquilino, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Si el idioma predeterminado de tu base de conocimiento no es inglés, reemplaza `en` con su código de idioma.
7. Haz clic en `Save`.

La pestaña `JavaScript` solo acepta JavaScript. No añadas etiquetas `<script>` alrededor del código.

Si tu cuenta de FastComments está en la región de la UE, carga el script desde `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto pasado a `window.FastCommentsUI`.

El código se comporta de la siguiente manera:

- El script de FastComments se carga una sola vez. Document360 dispara el evento `articleload` cada vez que se actualiza el contenido de un artículo, y `render` se ejecuta en cada evento.
- Cuando el lector abre otro artículo, el widget anterior se elimina con `destroy()` y se crea un nuevo widget para el nuevo artículo.
- El widget se coloca al final del área de contenido principal, debajo del artículo, del aviso de comentarios y de los artículos relacionados.
- La página de inicio no contiene un artículo, por lo que el widget no aparece allí.

El ID de elemento `main-content` y el nombre de elemento `d360-article-content` provienen del marcado de los sitios de Document360 y no están descritos en la documentación de Document360. Si el widget deja de aparecer después de una actualización de Document360, comprueba que ambos sigan existiendo en una página de artículo.