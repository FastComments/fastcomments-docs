Pelican 使自定义元数据可供模板使用。本指南中的模板会读取名为 `comments` 的元数据字段，当其值为 `false` 时不渲染评论组件。

在 Markdown 文章中，将该字段添加到文件顶部的元数据中：

[inline-code-attrs-start title = 'Markdown 文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

在 reStructuredText 文章中，使用字段列表语法：

[inline-code-attrs-start title = 'reStructuredText 文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

关闭评论功能会将评论组件从文章中移除。已有的评论不会被删除，如果移除该字段，它们会重新显示。

要默认关闭评论，请在 `pelicanconf.py` 的 `DEFAULT_METADATA` 中设置该字段，并在每篇需要评论的文章中添加 `Comments: true`：

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]