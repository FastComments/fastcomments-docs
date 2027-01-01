页面的评论线程由其 [urlId](/guide-customizations-and-configuration.html#url-id) 标识，本指南中的模板会根据页面路径生成该标识。更改页面标题或站点域名不会影响其线程。

当您重命名或移动 Markdown 文件，或更改 `use_directory_urls` 设置时，路径会发生变化。此时页面将加载一个新的空线程。现有评论仍保留在之前的路径下。

要在移动页面时保留线程，请在被移动页面的 front matter 中将 `comments_id` 设置为其之前的路径：

[inline-code-attrs-start title = '被移动页面的 Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

该值必须与之前的 `urlId` 完全一致，包括开头和结尾的斜杠。对于由 `docs/guide/install.md` 生成的页面，该值为 `/guide/install/`。如果 `use_directory_urls` 为 `false`，则该值为 `/guide/install.html`。

`comments_id` 是本指南中的模板定义的属性，不是 MkDocs 的设置。具有相同 `comments_id` 的两个页面会显示相同的线程。