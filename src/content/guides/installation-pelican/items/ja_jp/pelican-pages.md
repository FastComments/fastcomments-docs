Pelicanは、aboutページなどのページを`article.html`ではなく`page.html`テンプレートでレンダリングします。ページにコメントを表示するには、以下の内容で`theme_overrides/page.html`を作成してください:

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

`demo`をあなたのテナントIDに置き換えてください。`page-`プレフィックスにより、同じslugを持つ記事のスレッドとページのスレッドが分離されます。

`Comments: false`メタデータフィールドは、記事と同様にページでも機能します。