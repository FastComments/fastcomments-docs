Pelican omogoča predlogam dostop do metapodatkov po meri. Predloga v tem vodiču prebere metapodatkovno polje z imenom `comments` in izpusti pripomoček, če je njegova vrednost `false`.

V članku Markdown dodajte polje v metapodatke na vrhu datoteke:

[inline-code-attrs-start title = 'Članek Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

V članku reStructuredText uporabite sintakso seznama polj:

[inline-code-attrs-start title = 'Članek reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Izklop komentarjev odstrani pripomoček iz članka. Obstoječi komentarji niso izbrisani in se znova pojavijo, če je polje odstranjeno.

Če želite, da so komentarji privzeto izklopljeni, nastavite polje v `DEFAULT_METADATA` v `pelicanconf.py` in dodajte `Comments: true` vsakemu članku, ki naj ima komentarje:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]