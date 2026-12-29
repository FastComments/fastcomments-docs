Se abre el editor de fragmentos. Sobre el área de contenido, selecciona `Code View`, luego pega el siguiente código en el área de contenido:

[inline-code-attrs-start title = 'Fragmento inteligente de FastComments para DropInBlog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Cuando hayas iniciado sesión en FastComments, el fragmento contiene tu ID de inquilino en lugar de `demo`. Si aún muestra `tenantId: 'demo'`, inicia sesión y recarga esta página, o reemplaza `demo` con tu ID de inquilino.

En `Snippet Name` a la derecha, introduce un nombre como `FastComments`. El nombre solo se muestra dentro de DropInBlog. Deja `Active` activado.

<div class="screenshot white-bg">
    <div class="title">Código de FastComments en el editor de fragmentos</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="El código de FastComments pegado en la vista Code View del editor de fragmentos inteligentes de DropInBlog" />
</div>

Cuando se guarda el fragmento, el editor reformatea el código y añade un `<br>` dentro del `<div>`. Esto no afecta a la sección de comentarios.