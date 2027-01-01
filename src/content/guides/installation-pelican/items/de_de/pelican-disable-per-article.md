Pelican stellt benutzerdefinierte Metadaten für Templates bereit. Das Template in dieser Anleitung liest ein Metadatenfeld namens `comments` und lässt das Widget weg, wenn dessen Wert `false` ist.

Fügen Sie in einem Markdown-Artikel das Feld zu den Metadaten am Anfang der Datei hinzu:

[inline-code-attrs-start title = 'Markdown-Artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Verwenden Sie in einem reStructuredText-Artikel die Field-List-Syntax:

[inline-code-attrs-start title = 'reStructuredText-Artikel'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Das Deaktivieren von Kommentaren entfernt das Widget aus dem Artikel. Vorhandene Kommentare werden nicht gelöscht und erscheinen wieder, wenn das Feld entfernt wird.

Um Kommentare standardmäßig zu deaktivieren, setzen Sie das Feld in `DEFAULT_METADATA` in `pelicanconf.py` und fügen Sie `Comments: true` zu jedem Artikel hinzu, der Kommentare haben soll:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]