该模板使用文章的 slug 作为其评论线程的 [urlId](/guide-customizations-and-configuration.html#url-id)。当文章的日期或分类发生变化，或者你修改 `ARTICLE_URL` 设置时，评论线程仍会保持与文章的关联。

#### 更改 Slug

默认情况下，当文章未设置 slug 时，Pelican 会根据标题生成 slug。因此更改标题会改变 slug，文章将加载一个全新的空评论线程。在文章的元数据中设置 `Slug` 字段可以固定 slug：

[inline-code-attrs-start title = '固定 Slug 的文章'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

在之前的 slug 下发布的评论会保留在该 slug 下。

#### 翻译文章

Pelican 将具有相同 slug 但 `lang` 值不同的文章视为彼此的翻译。由于翻译共享同一个 slug，文章的所有语言版本都会显示同一个评论线程。

若要让每种语言拥有各自的评论线程，请将 `theme_overrides/article.html` 中的 `urlId` 行替换为以下内容：

[inline-code-attrs-start title = '每种语言一个评论线程'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

请在网站收到评论之前做出此选择。之后更改 `urlId` 格式会使文章与其现有评论线程断开连接。

如果你将 `ARTICLE_TRANSLATION_ID` 设置为 `slug` 以外的字段，翻译可以使用不同的 slug，且每个 slug 都有自己的评论线程。