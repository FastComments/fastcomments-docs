Pelican čini prilagođene metapodatke dostupnima predlošcima. Predložak u ovom vodiču čita metapodatak pod nazivom `comments` i izostavlja widget kada je njegova vrijednost `false`.

U Markdown članku dodajte polje u metapodatke na vrhu datoteke:

[inline-code-attrs-start title = 'Markdown članak'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

U reStructuredText članku koristite sintaksu popisa polja:

[inline-code-attrs-start title = 'reStructuredText članak'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Isključivanje komentara uklanja widget iz članka. Postojeći komentari se ne brišu i ponovno se pojavljuju ako se polje ukloni.

Da biste komentare zadano ostavili isključenima, postavite polje u `DEFAULT_METADATA` u `pelicanconf.py` i dodajte `Comments: true` svakom članku koji treba imati komentare:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]