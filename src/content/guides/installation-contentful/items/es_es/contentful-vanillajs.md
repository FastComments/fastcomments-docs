Los frontends que renderizan HTML desde una plantilla, o que no utilizan una librería de framework de FastComments, pueden cargar el widget con el script VanillaJS de FastComments. La plantilla escribe el `sys.id` de la entrada en un atributo `data-entry-id` en el contenedor del widget, y el script lo pasa al widget como `urlId`.

Añade lo siguiente a la plantilla que renderiza una entrada, en la posición donde deberían aparecer los comentarios. Reemplaza `ENTRY_ID` con la expresión de la plantilla que genera el `sys.id` de la entrada.

[inline-code-attrs-start title = 'Código de FastComments para Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Si has iniciado sesión en FastComments, el fragmento anterior contiene tu ID de tenant. De lo contrario, reemplaza `demo` con tu ID de tenant.

Para cuentas en la región de la UE, carga el script desde `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto de configuración.

En una aplicación de una sola página que obtiene las entradas en el navegador con la librería `contentful`, pasa `entry.sys.id` directamente a `urlId` en lugar de leerlo desde un atributo.

FastComments también tiene librerías para otros frameworks de frontend. Cada una de ellas acepta una opción `urlId` que recibe el ID de la entrada de la misma manera:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)