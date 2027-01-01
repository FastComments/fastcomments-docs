Estos pasos se aplican a las aplicaciones Softr Classic.

Un bloque Item Details muestra cada registro en la misma página. El registro se selecciona mediante la URL, por ejemplo `https://yourapp.softr.app/item-details?recordId=XXXXX`. Un solo bloque Custom Code en esa página sirve para todos los registros, y el código utiliza el ID del registro para identificar el hilo de comentarios.

1. Abre la página que contiene el bloque Item Details en Softr Studio.
2. Añade un bloque debajo del bloque Item Details y selecciona `Static`, luego `Custom code`.
3. Abre la configuración del bloque y pega el siguiente código:

[inline-code-attrs-start title = 'Código de FastComments para Item Details de Softr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function () {
        var recordId = new URLSearchParams(window.location.search).get('recordId');

        if (!recordId) {
            // Las URLs SEO de Softr terminan en /r/ seguido del ID del registro.
            var match = window.location.pathname.match(/\/r\/([^\/]+)\/?$/);
            recordId = match ? match[1] : null;
        }

        // Sin un registro no hay hilo que mostrar.
        if (!recordId) {
            return;
        }

        window.fcConfigs = [{
            tenantId: 'demo',
            urlId: 'softr-record-' + recordId,
            url: window.location.href,
            pageTitle: document.title
        }];
    })();
</script>
[inline-code-end]

Reemplaza `demo` con tu ID de inquilino, que se muestra en la [página de código de cuenta](https://fastcomments.com/auth/my-account/get-acct-code).

Publica la aplicación y luego abre dos registros de tu lista. Cada registro tiene su propio hilo de comentarios.

#### URLs de registros

Softr documenta dos formas de URL para un registro: el parámetro de consulta `recordId` y la forma SEO `https://yourdomain.com/page-name/SEO-slug/r/recordID`. El código lee el ID del registro de cualquiera de las dos formas.

Si la URL no contiene ningún ID de registro, el código no renderiza el widget.

#### Uso de varias páginas Item Details

El hilo se identifica por el ID del registro y no por la página. Si dos páginas Item Details muestran el mismo registro, ambas mostrarán los mismos comentarios. Para mantener los hilos separados, cambia el prefijo `softr-record-` en una de las páginas. Consulta [URL ID](/guide-customizations-and-configuration.html#url-id) para más detalles.