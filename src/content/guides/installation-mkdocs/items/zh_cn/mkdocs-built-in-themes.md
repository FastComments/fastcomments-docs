`mkdocs` 和 `readthedocs` 主题没有评论模板。该组件是通过扩展 `main.html` 中的 `content` 块来添加的。

在项目的根目录（包含 `mkdocs.yml` 的文件夹）中，创建一个名为 `overrides` 的文件夹。将其设置为 `mkdocs.yml` 中主题的 `custom_dir`：

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

对于 Read the Docs 主题，请使用 `name: readthedocs`。将 `site_url` 设置为网站发布的地址，以便 FastComments 能够获取每个页面的完整 URL。

创建包含以下内容的 `overrides/main.html`：

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

将 `demo` 替换为您的租户 ID，该 ID 显示在 [FastComments 账户中的代码片段页面](https://fastcomments.com/auth/my-account/get-acct-code)。

`{{ super() }}` 会输出主题原始的页面内容，组件会被放置在其后。`col-md-9 offset-md-3` 类用于将组件与 `mkdocs` 主题的内容列对齐。它们在 `readthedocs` 主题中不起作用。

如果 `overrides/main.html` 已经存在，请将 `content` 块添加到现有文件中。

#### 选择页面

组件会出现在在其 front matter 中设置了 `comments: true` 的页面上：

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

要在除设置了 `comments: false` 的页面之外的所有页面上显示评论，请修改 `main.html` 中的条件：

[inline-code-attrs-start title = 'Condition for All Pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### 深色模式

组件会在页面加载时检测页面是否为深色背景。如果在 `mkdocs` 主题中启用了 `user_color_mode_toggle`，并且访问者更改了颜色模式，组件将在下次页面加载时更改。要立即更改，请按照 [切换深色模式](/guide-customizations-and-configuration.html#has-dark-background-toggle) 中的说明调用组件的 `update` 函数。