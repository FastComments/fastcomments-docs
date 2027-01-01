Pelican приказује странице, као што је страница „о нама“, користећи `page.html` шаблон уместо `article.html`. Да бисте приказали коментаре на страницама, направите `theme_overrides/page.html` са следећим садржајем:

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

Замените `demo` вашим ID-јем закупца (tenant ID). Префикс `page-` одржава нит странице одвојеном од нити чланка са истим slug-ом.

Метаподатак `Comments: false` ради на страницама на исти начин као и на чланцима.