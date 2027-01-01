Copia el siguiente código en `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Reemplaza `demo` con tu ID de inquilino, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si tu cuenta está en la región de la UE, cambia la dirección del script a `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto `config`.

#### Carga instantánea

Cuando la función `navigation.instant` está habilitada, Material for MkDocs reemplaza el contenido de la página sin recargarla, y ejecuta de nuevo los scripts dentro del contenido reemplazado. El código de FastComments está en un archivo separado, fuera del contenido reemplazado, para que la navegación instantánea no lo ejecute de nuevo.

Material for MkDocs proporciona el observable `document$`, que emite después de la primera carga de la página y después de cada navegación instantánea. En cada evento, el código elimina el widget de la página anterior y crea uno para la nueva página. `embed-v2.min.js` se carga una sola vez, en la primera página que tiene los comentarios habilitados. Si `document$` no está disponible, el código se ejecuta cuando la página ha cargado.

#### Modo oscuro

Material for MkDocs almacena el esquema de color activo en el atributo `data-md-color-scheme` del elemento `<body>`. El código establece `hasDarkBackground` a partir de este atributo y actualiza el widget cuando un visitante usa el interruptor de paleta.

`slate` es el esquema de color oscuro del tema. Si tu sitio usa un esquema oscuro personalizado, reemplaza `slate` en la función `isDark` con el nombre de ese esquema.