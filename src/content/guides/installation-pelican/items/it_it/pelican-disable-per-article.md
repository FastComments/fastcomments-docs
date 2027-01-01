Pelican rende i metadati personalizzati disponibili ai template. Il template in questa guida legge un campo di metadati chiamato `comments` e omette il widget quando il suo valore è `false`.

In un articolo Markdown, aggiungi il campo ai metadati in cima al file:

[inline-code-attrs-start title = 'Articolo Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

In un articolo reStructuredText, usa la sintassi dell'elenco di campi:

[inline-code-attrs-start title = 'Articolo reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Disattivare i commenti rimuove il widget dall'articolo. I commenti esistenti non vengono eliminati e riappare se il campo viene rimosso.

Per lasciare i commenti disattivati per impostazione predefinita, imposta il campo in `DEFAULT_METADATA` in `pelicanconf.py`, e aggiungi `Comments: true` a ogni articolo che dovrebbe avere i commenti:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]