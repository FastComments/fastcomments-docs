Material for MkDocs 在页面内容末尾包含模板 `partials/comments.html`。主题自带的该文件版本是空的。

将以下代码复制到 `overrides/partials/comments.html` 中：

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

该模板会输出一个标题（由主题翻译为站点语言）和一个空容器。容器的 `data-page` 属性保存当前页面的值：

- `urlId` 标识页面的评论线程。它是页面在站点内的路径，例如 `/guide/install/`，主页则为 `/`。页面可以通过 `comments_id` 设置不同的值，如[移动或重命名页面](#mkdocs-moving-pages)中所述。
- `url` 是页面的完整 URL，由 `site_url` 生成。
- `pageTitle` 是在审核工具中显示的页面标题。

`tojson` 过滤器会对值进行转义，因此标题中的引号不会破坏标记。请保留 `data-page` 值周围的单引号，因为 JSON 中包含双引号。

`page.url` 不包含 `site_url` 中设置的路径。如果您使用同一个 FastComments 账户发布文档的多个副本（例如每个版本一个文件夹），路径相同的页面将共享一个线程。要将它们分开，请为该值添加前缀，例如 `"/v2/" ~ page.url`。