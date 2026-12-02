Los frontends que no usan React, como Astro, Nuxt o plantillas renderizadas en el servidor, pueden cargar el widget con el script de FastComments. La plantilla que renderiza la entrada escribe el `_id` del documento en un atributo `data-document-id`, y el script lo pasa al widget como `urlId`:

[inline-code-attrs-start title = 'Código de Sanity FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-document-id="SANITY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-document-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Si ha iniciado sesión en FastComments, el fragmento anterior contiene su ID de inquilino. De lo contrario, reemplace `demo` por su ID de inquilino.

Reemplace `SANITY_DOCUMENT_ID` por la expresión de plantilla del `_id` publicado del documento. Por ejemplo, en un componente de Astro el atributo se escribe como `data-document-id={post._id}`, y en una plantilla de Vue como `:data-document-id="post._id"`.

Si su cuenta de FastComments está en la región de la UE, cargue el script desde `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añada `region: 'eu'` al objeto pasado a `window.FastCommentsUI`.

FastComments también proporciona bibliotecas de componentes para otros frameworks, incluyendo [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) y [Svelte](/guide-lib-svelte.html). Con estas bibliotecas, pase el `_id` como la opción `urlId` del widget de comentarios.