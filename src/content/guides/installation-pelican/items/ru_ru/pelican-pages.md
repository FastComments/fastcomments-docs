Pelican отображает страницы, например страницу «О нас», используя шаблон `page.html` вместо `article.html`. Чтобы показывать комментарии на страницах, создайте файл `theme_overrides/page.html` со следующим содержимым:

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

Замените `demo` на ID вашего тенанта. Префикс `page-` позволяет отделить ветку комментариев страницы от ветки статьи с таким же slug.

Метаданное `Comments: false` работает на страницах так же, как и на статьях.