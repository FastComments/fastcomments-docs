Pelican upodablja strani, kot je stran »O nas«, s predlogo `page.html` namesto `article.html`. Za prikaz komentarjev na straneh ustvarite `theme_overrides/page.html` z naslednjo vsebino:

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

Zamenjajte `demo` s svojim ID-jem najemnika. Predpona `page-` ohranja nit strani ločeno od niti članka z istim slugom.

Metapodatkovno polje `Comments: false` deluje na straneh na enak način kot na člankih.