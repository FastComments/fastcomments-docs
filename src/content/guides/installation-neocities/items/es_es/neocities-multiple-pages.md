El mismo código se puede pegar sin cambios en cada página que necesite comentarios. Cada página obtiene su propio hilo de comentarios, identificado por la dirección de la página.

Neocities sirve un archivo HTML sin su extensión `.html` y redirige `/about.html` a `/about`. Por lo tanto, una página tiene una dirección y un hilo.

Neocities no tiene plantillas de página, por lo que el código se añade a cada archivo HTML por separado. Un sitio construido con un generador de sitios estáticos y subido a Neocities puede colocar el código una sola vez en el archivo de diseño del generador.

## Mantener un Hilo Cuando se Renombra un Archivo

Renombrar o mover un archivo cambia la dirección de la página. La página entonces muestra un hilo nuevo y vacío, y los comentarios existentes permanecen adjuntos a la dirección antigua.

Para mantener los comentarios adjuntos a una página independientemente de su nombre de archivo, establezca un `urlId` fijo:

[inline-code-attrs-start title = 'Código de FastComments para Neocities con un urlId Fijo'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: 'about'
    });
</script>
[inline-code-end]

Use un `urlId` diferente en cada página. Las páginas que usan el mismo `urlId` muestran el mismo hilo. Consulte [Cómo se Vinculan los Comentarios a Páginas y Artículos](/guide-customizations-and-configuration.html#url-id) para más detalles.