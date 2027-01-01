The template uses the article's slug as the [urlId](/guide-customizations-and-configuration.html#url-id) of its comment thread. The thread stays attached to the article when its date or category changes, or when you change the `ARTICLE_URL` setting.

#### Changing a Slug

By default, Pelican generates the slug from the title when an article does not set one. Changing the title then changes the slug, and the article loads a new, empty thread. Set the `Slug` field in the article's metadata to keep the slug fixed:

[inline-code-attrs-start title = 'Article With a Fixed Slug'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Comments posted under a previous slug are kept under that slug.

#### Translated Articles

Pelican treats articles with the same slug and different `lang` values as translations of one another. Because translations share a slug, all language versions of an article show the same comment thread.

To give each language its own thread, replace the `urlId` line in `theme_overrides/article.html` with the following:

[inline-code-attrs-start title = 'One Thread per Language'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Make this choice before the site receives comments. Changing the `urlId` format later disconnects articles from their existing threads.

If you set `ARTICLE_TRANSLATION_ID` to a field other than `slug`, translations can have different slugs, and each slug has its own thread.
