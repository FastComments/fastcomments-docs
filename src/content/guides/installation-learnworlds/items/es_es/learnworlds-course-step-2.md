Copia el siguiente fragmento. Si el `tenantId` es `demo`, inicia sesión en tu cuenta de FastComments y recarga esta página para que el fragmento contenga tu ID de tenant.

[inline-code-attrs-start title = 'Fragmento de curso de LearnWorlds de FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Cambia este valor para cada actividad Embed. Cada valor es un hilo de comentarios separado.
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Antes de pegar, cambia el valor de `threadId`. El valor de `threadId` se pasa al widget como `urlId`, que identifica el hilo de comentarios. Usa un valor diferente para cada actividad Embed, por ejemplo `intro-course-lesson-1`. Dos actividades con el mismo valor mostrarán los mismos comentarios. Consulta [URL ID](/guide-customizations-and-configuration.html#url-id) para más detalles.

Pega el fragmento en el campo de código de la actividad de aprendizaje Embed y haz clic en `Save`.

El fragmento lee la dirección y el título de la página desde la ventana superior del navegador cuando puede, y desde su propia ventana en caso contrario. Estos valores se almacenan con cada comentario y se utilizan para los enlaces en las notificaciones y el panel de moderación.