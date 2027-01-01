Pelican rendert pagina's, zoals een over-pagina, met het `page.html` template in plaats van `article.html`. Om reacties op pagina's te tonen, maak je `theme_overrides/page.html` aan met de volgende inhoud:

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

Vervang `demo` door je tenant ID. Het `page-` voorvoegsel houdt de thread van een pagina gescheiden van de thread van een artikel met dezelfde slug.

Het `Comments: false` metadata-veld werkt op pagina's op dezelfde manier als op artikelen.