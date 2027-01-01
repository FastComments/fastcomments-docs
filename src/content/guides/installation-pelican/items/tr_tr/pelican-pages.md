Pelican, hakkında sayfası gibi sayfaları `article.html` yerine `page.html` şablonuyla oluşturur. Sayfalarda yorumları göstermek için `theme_overrides/page.html` dosyasını şu içerikle oluşturun:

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

`demo` değerini kendi tenant ID'nizle değiştirin. `page-` öneki, bir sayfanın yorum dizisini aynı slug'a sahip bir makalenin yorum dizisinden ayrı tutar.

`Comments: false` meta veri alanı, sayfalarda makalelerdekiyle aynı şekilde çalışır.