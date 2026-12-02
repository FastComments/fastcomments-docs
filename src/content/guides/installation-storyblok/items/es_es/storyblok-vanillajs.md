Los frontends que renderizan HTML desde una plantilla, o que no usan una librería de framework de FastComments, pueden cargar el widget con el script FastComments VanillaJS. La plantilla escribe el `uuid` de la historia en un atributo `data-story-uuid` en el contenedor del widget, y el script lo pasa al widget como `urlId`.

Añade lo siguiente a la plantilla que renderiza una historia, en la posición donde deben aparecer los comentarios. Reemplaza `STORY_UUID` con la expresión de la plantilla que genera el `uuid` de la historia.

[inline-code-attrs-start title = 'Código de FastComments para Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` con tu ID de tenant.

Para cuentas en la región de la UE, carga el script desde `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto de configuración.

En una aplicación de una sola página que obtiene historias en el navegador, pasa `story.uuid` a `urlId` directamente en lugar de leerlo desde un atributo. `@storyblok/api-client` es compatible con las versiones actuales de Chrome, Edge, Firefox y Safari.

FastComments también tiene librerías para otros frameworks de frontend. Cada una de ellas acepta una opción `urlId` que recibe el UUID de la historia de la misma manera:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)