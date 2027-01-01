步骤 2 中的模板会在 `comments` 属性为 `true` 的页面上显示评论组件。

#### 单个页面

在页面 Markdown 文件顶部的 front matter 中添加 `comments: true`：

[inline-code-attrs-start title = '页面 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# 页面标题
[inline-code-end]

#### 文件夹中的所有页面

meta 插件会将 front matter 应用到某个文件夹及其子文件夹中的每个页面。它随 Material for MkDocs 9.6.0 及更高版本提供。在 `mkdocs.yml` 中启用它：

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs 仅在缺少 `plugins` 设置时才默认启用 `search` 插件，因此请显式列出 `search` 以保留搜索栏。

在该文件夹中创建一个名为 `.meta.yml` 的文件，例如 `docs/guides/.meta.yml`：

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

要为该文件夹中的某个页面关闭评论，请在该页面的 front matter 中设置 `comments: false`。

#### 所有页面

要在不使用 meta 插件的情况下在每个页面上显示评论，请将 `overrides/partials/comments.html` 的第一行替换为以下内容：

[inline-code-attrs-start title = '所有页面的条件'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

在其 front matter 中设置了 `comments: false` 的页面不会显示评论组件。由博客插件生成的文章列表页面使用的模板不包含 comments partial，因此该组件会显示在博客文章上，而不会显示在列表页上。

#### 预览站点

使用 `mkdocs serve` 启动本地服务器，并打开一个已启用评论的页面。评论组件会显示在页面内容下方。

本地预览和已发布的站点对页面使用相同的 `urlId`，因此在预览中发布的评论会被添加到已发布页面的评论线程中。