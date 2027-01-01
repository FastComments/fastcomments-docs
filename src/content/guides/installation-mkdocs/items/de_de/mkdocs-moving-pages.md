Der Kommentar-Thread einer Seite wird durch ihre [urlId](/guide-customizations-and-configuration.html#url-id) identifiziert, die die Templates in diesem Anleitung aus dem Pfad der Seite generieren. Das Ändern des Titels einer Seite oder der Domain der Website hat keinen Einfluss auf ihren Thread.

Der Pfad ändert sich, wenn Sie die Markdown-Datei umbenennen oder verschieben oder wenn Sie die Einstellung `use_directory_urls` ändern. Die Seite lädt dann einen neuen, leeren Thread. Die vorhandenen Kommentare bleiben unter dem vorherigen Pfad erhalten.

Um den Thread beim Verschieben einer Seite beizubehalten, setzen Sie `comments_id` im Front Matter der verschobenen Seite auf ihren vorherigen Pfad:

[inline-code-attrs-start title = 'Front Matter einer verschobenen Seite'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

Der Wert muss exakt dem vorherigen `urlId` entsprechen, einschließlich der führenden und abschließenden Schrägstriche. Für eine Seite, die aus `docs/guide/install.md` generiert wird, lautet der Wert `/guide/install/`. Wenn `use_directory_urls` auf `false` steht, lautet der Wert `/guide/install.html`.

`comments_id` ist eine Eigenschaft, die von den Templates in dieser Anleitung definiert wird, und keine MkDocs-Einstellung. Zwei Seiten mit derselben `comments_id` zeigen denselben Thread.