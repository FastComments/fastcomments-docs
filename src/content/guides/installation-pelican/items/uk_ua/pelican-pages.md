Pelican відображає сторінки, наприклад сторінку «Про нас», за допомогою шаблону `page.html` замість `article.html`. Щоб показувати коментарі на сторінках, створіть `theme_overrides/page.html` з наступним вмістом:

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

Замініть `demo` на ваш ідентифікатор орендаря (tenant ID). Префікс `page-` зберігає гілку коментарів сторінки окремо від гілки статті з таким самим slug.

Метадані `Comments: false` працюють на сторінках так само, як і на статтях.