Pelican renderuje stranice, kao što je stranica "o nama", koristeći `page.html` šablon umesto `article.html`. Da biste prikazali komentare na stranicama, napravite `theme_overrides/page.html` sa sledećim sadržajem:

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

Zamenite `demo` svojim tenant ID-om. Prefiks `page-` održava nit stranice odvojenu od niti članka sa istim slug-om.

Metapodatak `Comments: false` radi na stranicama na isti način kao i na člancima.