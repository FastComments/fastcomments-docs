Pelican génère les pages, comme une page « à propos », avec le template `page.html` au lieu de `article.html`. Pour afficher les commentaires sur les pages, créez `theme_overrides/page.html` avec le contenu suivant :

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

Remplacez `demo` par votre ID de tenant. Le préfixe `page-` permet de garder le fil de discussion d'une page séparé de celui d'un article ayant le même slug.

Le champ de métadonnées `Comments: false` fonctionne sur les pages de la même manière que sur les articles.