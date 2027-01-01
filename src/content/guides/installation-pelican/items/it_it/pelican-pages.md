Pelican esegue il rendering delle pagine, come una pagina "about", utilizzando il template `page.html` invece di `article.html`. Per mostrare i commenti nelle pagine, crea `theme_overrides/page.html` con il seguente contenuto:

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

Sostituisci `demo` con il tuo tenant ID. Il prefisso `page-` mantiene il thread di una pagina separato dal thread di un articolo con lo stesso slug.

Il campo metadata `Comments: false` funziona sulle pagine allo stesso modo in cui funziona sugli articoli.