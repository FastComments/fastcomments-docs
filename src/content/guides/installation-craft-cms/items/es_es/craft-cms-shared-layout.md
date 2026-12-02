Cuando varias secciones comparten una plantilla de layout, el widget puede añadirse al layout una sola vez en lugar de a cada plantilla de entrada. El layout también se renderiza para plantillas que no pertenecen a una entrada, por lo que hay que envolver el código en una comprobación de la variable `entry`:

[inline-code-attrs-start title = 'Fragmento de Layout de Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft proporciona la variable `entry` cuando renderiza una solicitud para la URL de una entrada. Esto incluye las entradas en secciones únicas (singles), como una página de inicio construida como single, por lo que esas páginas también muestran el widget. Para limitar los comentarios a secciones específicas, añada el widget a las plantillas de esas secciones como se describe en [Añadir el Widget a la Plantilla de Entrada](#craft-cms-add-widget) en su lugar.

Una plantilla que asigna su propia variable llamada `entry` con `{% set %}` también pasa esta comprobación.

Utilice este método o el método por sección, pero no ambos, para que el widget no se muestre dos veces en la misma página.