Pelican 渲染頁面(例如關於頁面)時,使用的是 `page.html` 模板而非 `article.html`。若要在頁面上顯示留言,請建立 `theme_overrides/page.html`,內容如下:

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

請將 `demo` 替換為您的租戶 ID。`page-` 前綴可讓頁面的留言串與相同 slug 的文章留言串保持分開。

`Comments: false` 中繼資料欄位在頁面上的作用與在文章上相同。