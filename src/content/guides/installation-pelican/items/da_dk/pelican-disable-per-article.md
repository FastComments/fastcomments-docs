Pelican gør brugerdefinerede metadata tilgængelige for skabeloner. Skabelonen i denne guide læser et metadatafelt ved navn `comments` og udelader widgetten, når dets værdi er `false`.

I en Markdown-artikel skal du tilføje feltet til metadataene i toppen af filen:

[inline-code-attrs-start title = 'Markdown-artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

I en reStructuredText-artikel skal du bruge field list-syntaksen:

[inline-code-attrs-start title = 'reStructuredText-artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

At slå kommentarer fra fjerner widgetten fra artiklen. Eksisterende kommentarer slettes ikke, og de vises igen, hvis feltet fjernes.

For at have kommentarer slået fra som standard skal du angive feltet i `DEFAULT_METADATA` i `pelicanconf.py` og tilføje `Comments: true` til hver artikel, der skal have kommentarer:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]