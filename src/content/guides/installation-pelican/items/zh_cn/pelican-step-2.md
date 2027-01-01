将以下代码复制到 `theme_overrides/article.html` 中：

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在[您的 FastComments 账户中的代码片段](https://fastcomments.com/auth/my-account/get-acct-code)里。

如果您的账户位于欧盟（EU）区域，请将脚本地址更改为 `https://cdn-eu.fastcomments.com/js/embed-v2.min.js`，并在配置对象中添加 `region: 'eu'`。

该模板的工作方式如下：

- `{% extends "!theme/article.html" %}` 继承当前激活主题的文章模板。`{{ super() }}` 输出主题原有的文章内容，评论组件（widget）会被放置在其后。
- `{% if %}` 条件会排除草稿以及[关闭了评论](#pelican-disable-per-article)的文章。
- `urlId` 用于标识文章的评论线程。它被设置为文章的 slug。参见 [Slugs 和翻译](#pelican-slugs-and-translations)。
- `url` 是文章的完整 URL，FastComments 用它来生成通知邮件和审核页面中的链接。仅当 `SITEURL` 是完整地址时才会包含此项。
- `tojson` 过滤器会将每个值输出为带引号且已转义的 JavaScript 字符串，因此不要在其周围再添加引号。
- `body` 类使评论组件在 `notmyidea` 主题中获得内容列的宽度。

#### 结构不同的主题

该代码要求主题的 `article.html` 定义一个名为 `content` 的块，正如内置的 `notmyidea` 和 `simple` 主题所做的那样。如果评论组件没有显示，请打开主题的 `article.html`，并使用包含文章内容的块的名称。

如果主题没有自己的 `article.html`，Pelican 会使用 `simple` 主题中的文件。在这种情况下，请将第一行更改为 `{% extends "!simple/article.html" %}`。