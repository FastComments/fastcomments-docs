Pelican renderer sider, såsom en om-side, med `page.html`-skabelonen i stedet for `article.html`. For at vise kommentarer på sider, opret `theme_overrides/page.html` med følgende indhold:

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

Erstat `demo` med dit tenant ID. Præfikset `page-` holder en sides tråd adskilt fra tråden for en artikel med samme slug.

Metadatafeltet `Comments: false` virker på sider på samme måde som på artikler.