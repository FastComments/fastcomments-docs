Pelican rendert Seiten, wie z. B. eine Über-uns-Seite, mit der Vorlage `page.html` anstelle von `article.html`. Um Kommentare auf Seiten anzuzeigen, erstellen Sie `theme_overrides/page.html` mit folgendem Inhalt:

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

Ersetzen Sie `demo` durch Ihre Tenant-ID. Das Präfix `page-` hält den Thread einer Seite vom Thread eines Artikels mit demselben Slug getrennt.

Das Metadatenfeld `Comments: false` funktioniert auf Seiten auf dieselbe Weise wie auf Artikeln.