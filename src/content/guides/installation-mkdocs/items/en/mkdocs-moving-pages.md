The comment thread of a page is identified by its [urlId](/guide-customizations-and-configuration.html#url-id), which the templates in this guide generate from the page's path. Changing the title of a page or the domain of the site does not affect its thread.

The path changes when you rename or move the Markdown file, or when you change the `use_directory_urls` setting. The page then loads a new, empty thread. The existing comments are kept under the previous path.

To keep the thread when moving a page, set `comments_id` in the front matter of the moved page to its previous path:

[inline-code-attrs-start title = 'Front Matter of a Moved Page'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

The value must match the previous `urlId` exactly, including the leading and trailing slashes. For a page generated from `docs/guide/install.md`, the value is `/guide/install/`. If `use_directory_urls` is `false`, the value is `/guide/install.html`.

`comments_id` is a property defined by the templates in this guide and is not a MkDocs setting. Two pages with the same `comments_id` show the same thread.
