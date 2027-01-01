Wagtail 使用以页面模型命名的模板来渲染每种页面类型。名为 `blog` 的应用中的 `BlogPage` 模型使用 `blog/templates/blog/blog_page.html`，除非模型设置了不同的 `template`。

打开应包含评论的页面类型的模板，并在评论应出现的位置引入评论模板：

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

此模板的其余部分仅为示例。请保留您自己的标记，只添加 `{% include %}` 这一行。该行必须位于 `{% block %}` 内，因为 Django 不会输出在继承其他模板的模板中位于块之外的内容。

对每种应包含评论的页面类型重复此步骤。每个页面引入一次该模板。

被引入的模板会从页面模板中读取 `page` 和 `request` 变量。Wagtail 在每个页面模板中都提供 `page`。`request` 变量需要 `django.template.context_processors.request` 上下文处理器，该处理器在使用 `wagtail start` 创建的项目中已启用。

部署模板更改并打开一个已发布的页面。评论组件将出现在模板被引入的位置。