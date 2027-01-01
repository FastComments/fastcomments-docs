O Pelican renderiza páginas, como uma página "sobre", com o template `page.html` em vez de `article.html`. Para exibir comentários em páginas, crie `theme_overrides/page.html` com o seguinte conteúdo:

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

Substitua `demo` pelo seu tenant ID. O prefixo `page-` mantém o tópico de uma página separado do tópico de um artigo com o mesmo slug.

O campo de metadados `Comments: false` funciona em páginas da mesma forma que em artigos.