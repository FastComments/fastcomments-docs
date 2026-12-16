Pega el siguiente código en el archivo en la posición donde pertenece la sección de comentarios, por ejemplo directamente antes de la etiqueta de cierre `</body>`:

[inline-code-attrs-start title = 'Código de FastComments para Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Cuando hayas iniciado sesión en FastComments, el fragmento contiene tu ID de inquilino en lugar de `demo`. Si todavía muestra `tenantId: 'demo'`, inicia sesión y recarga esta página, o reemplaza `demo` con tu ID de inquilino.

El `<div>` es el contenedor donde se renderiza el widget. Para colocar la sección de comentarios en otro lugar de la página, mueve el `<div>` y mantén las dos etiquetas `<script>` después de él.