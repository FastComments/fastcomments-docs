Pelican udostępnia niestandardowe metadane szablonom. Szablon w tym przewodniku odczytuje pole metadanych o nazwie `comments` i pomija widżet, gdy jego wartość wynosi `false`.

W artykule Markdown dodaj pole do metadanych na górze pliku:

[inline-code-attrs-start title = 'Artykuł Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

W artykule reStructuredText użyj składni listy pól:

[inline-code-attrs-start title = 'Artykuł reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Wyłączenie komentarzy usuwa widżet z artykułu. Istniejące komentarze nie są usuwane i pojawią się ponownie, jeśli pole zostanie usunięte.

Aby domyślnie wyłączyć komentarze, ustaw pole w `DEFAULT_METADATA` w `pelicanconf.py` i dodaj `Comments: true` do każdego artykułu, który ma mieć komentarze:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]