Pelican stelt aangepaste metadata beschikbaar aan templates. De template in deze handleiding leest een metadata-veld genaamd `comments` en laat de widget weg wanneer de waarde `false` is.

Voeg in een Markdown-artikel het veld toe aan de metadata bovenaan het bestand:

[inline-code-attrs-start title = 'Markdown-artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Gebruik in een reStructuredText-artikel de field list-syntax:

[inline-code-attrs-start title = 'reStructuredText-artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Het uitschakelen van reacties verwijdert de widget uit het artikel. Bestaande reacties worden niet verwijderd en verschijnen weer als het veld wordt verwijderd.

Om reacties standaard uit te schakelen, stel het veld in `DEFAULT_METADATA` in `pelicanconf.py` in en voeg `Comments: true` toe aan elk artikel dat reacties moet hebben:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]