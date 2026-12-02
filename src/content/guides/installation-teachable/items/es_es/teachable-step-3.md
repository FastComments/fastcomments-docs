Copia el siguiente código en la ventana emergente `Custom Code`:

[inline-code-attrs-start title = 'Fragmento de Lección de FastComments para Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Usa un valor diferente en cada lección.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Un frame de origen cruzado no puede leer la página padre; se mantienen los valores del frame.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Si el fragmento contiene `tenantId: 'demo'`, no has iniciado sesión en FastComments. Inicia sesión y copia el fragmento de nuevo, o reemplaza `demo` con tu ID de tenant.

### Establecer el ID de la Lección

Cambia `my-course-lesson-1` por un valor que sea único para la lección, como el nombre del curso seguido del número de lección. Cada lección que use el mismo valor mostrará el mismo hilo de comentarios.

El fragmento establece `urlId` explícitamente en lugar de derivarlo de la dirección de la página. Esto mantiene el hilo de comentarios de cada lección separado, ya sea que Teachable renderice el bloque Custom Code directamente en la página de la lección o dentro de un frame. Los valores `url` y `pageTitle`, que se usan para vincular los comentarios en los correos de notificación y las herramientas de moderación de vuelta a la lección, se leen de la página de la lección cuando el navegador lo permite.

Una vez pegado el código, haz clic en `Save`.