Pelican изобразява страниците, като например страница „За нас“, с шаблона `page.html` вместо `article.html`. За да показвате коментари на страниците, създайте `theme_overrides/page.html` със следното съдържание:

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

Заменете `demo` с вашия tenant ID. Представката `page-` поддържа нишката на страница отделна от нишката на статия със същия slug.

Полето за метаданни `Comments: false` работи на страниците по същия начин, както на статиите.