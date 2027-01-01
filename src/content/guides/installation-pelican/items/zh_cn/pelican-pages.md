Pelican 渲染页面（例如“关于”页面）时，使用的是 `page.html` 模板而不是 `article.html`。要在页面上显示评论，请创建 `theme_overrides/page.html`，内容如下：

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

将 `demo` 替换为您的租户 ID。`page-` 前缀可确保页面的评论线程与具有相同 slug 的文章的评论线程保持独立。

`Comments: false` 元数据字段在页面上的作用方式与在文章上相同。