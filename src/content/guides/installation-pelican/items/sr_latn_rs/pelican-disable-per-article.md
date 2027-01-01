Pelican čini prilagođene metapodatke dostupnim šablonima. Šablon u ovom vodiču čita polje metapodataka pod nazivom `comments` i izostavlja vidžet kada je njegova vrednost `false`.

U Markdown članku, dodajte polje u metapodatke na vrhu datoteke:

[inline-code-attrs-start title = 'Markdown članak'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

U reStructuredText članku, koristite sintaksu liste polja:

[inline-code-attrs-start title = 'reStructuredText članak'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Isključivanje komentara uklanja vidžet iz članka. Postojeći komentari se ne brišu, i ponovo se pojavljuju ako se polje ukloni.

Da biste podrazumevano ostavili komentare isključenim, postavite polje u `DEFAULT_METADATA` u `pelicanconf.py`, i dodajte `Comments: true` u svaki članak koji treba da ima komentare:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]