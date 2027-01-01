Pelican makes custom metadata available to templates. The template in this guide reads a metadata field named `comments` and leaves out the widget when its value is `false`.

In a Markdown article, add the field to the metadata at the top of the file:

[inline-code-attrs-start title = 'Markdown Article'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

In a reStructuredText article, use the field list syntax:

[inline-code-attrs-start title = 'reStructuredText Article'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Turning comments off removes the widget from the article. Existing comments are not deleted, and they appear again if the field is removed.

To leave comments off by default, set the field in `DEFAULT_METADATA` in `pelicanconf.py`, and add `Comments: true` to each article that should have comments:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]
