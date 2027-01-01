Pelican renderira stranice, poput stranice "O nama", koristeći predložak `page.html` umjesto `article.html`. Da biste prikazali komentare na stranicama, stvorite `theme_overrides/page.html` sa sljedećim sadržajem:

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

Zamijenite `demo` svojim ID-om klijenta (tenant ID). Prefiks `page-` održava nit stranice odvojeno od niti članka s istim slugom.

Metapodatak `Comments: false` radi na stranicama na isti način kao i na člancima.