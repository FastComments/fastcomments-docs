Copia el siguiente fragmento. Si el `tenantId` es `demo`, inicia sesión en tu cuenta de FastComments y recarga esta página para que el fragmento contenga tu ID de tenant.

[inline-code-attrs-start title = 'Fragmento de página de FastComments para LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Luego:

1. Pega el fragmento en el cuadro `Embeddable script` en el sideform.
2. Haz clic en `Update`.
3. Haz clic en `Save` para guardar la página.

LearnWorlds renderiza los embeds solo después de que la página se actualice o al previsualizarla, por lo que el área de comentarios puede no aparecer en el editor hasta ese momento.

El fragmento usa la ruta de la página como `urlId`, por lo que el mismo fragmento se puede pegar en varias páginas y cada página obtiene su propio hilo de comentarios.