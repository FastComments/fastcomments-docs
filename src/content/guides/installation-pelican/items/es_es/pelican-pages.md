Pelican renderiza páginas, como una página "acerca de", con la plantilla `page.html` en lugar de `article.html`. Para mostrar comentarios en las páginas, crea `theme_overrides/page.html` con el siguiente contenido:

[inline-code-attrs-start title = 'theme_overrides/page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/page.html" %}

{% block content %}
{{ super() }}
{% if page.status != "draft" and page.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ ("page-" ~ page.slug)|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ page.url)|tojson }},
        {% endif %}
        pageTitle: {{ page.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Reemplaza `demo` con tu ID de tenant. El prefijo `page-` mantiene el hilo de una página separado del hilo de un artículo con el mismo slug.

El campo de metadatos `Comments: false` funciona en las páginas de la misma manera que en los artículos.