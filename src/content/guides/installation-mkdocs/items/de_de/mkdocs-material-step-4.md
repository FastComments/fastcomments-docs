Die Vorlage aus Schritt 2 zeigt das Widget auf Seiten, bei denen die Eigenschaft `comments` auf `true` gesetzt ist.

#### Einzelne Seite

Fügen Sie `comments: true` zum Front Matter am Anfang der Markdown-Datei der Seite hinzu:

[inline-code-attrs-start title = 'Front Matter der Seite'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Alle Seiten in einem Ordner

Das Meta-Plugin wendet Front Matter auf jede Seite in einem Ordner und seinen Unterordnern an. Es ist in Material for MkDocs ab Version 9.6.0 enthalten. Aktivieren Sie es in `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

MkDocs aktiviert das `search`-Plugin standardmäßig nur, wenn die Einstellung `plugins` fehlt. Listen Sie daher `search` explizit auf, um die Suchleiste zu behalten.

Erstellen Sie eine Datei namens `.meta.yml` im Ordner, zum Beispiel `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Um die Kommentare für eine einzelne Seite im Ordner zu deaktivieren, setzen Sie `comments: false` im Front Matter dieser Seite.

#### Alle Seiten

Um Kommentare auf jeder Seite anzuzeigen, ohne das Meta-Plugin, ersetzen Sie die erste Zeile von `overrides/partials/comments.html` durch Folgendes:

[inline-code-attrs-start title = 'Bedingung für alle Seiten'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Seiten, die `comments: false` in ihrem Front Matter setzen, zeigen das Widget nicht an. Die Beitragslistenseiten, die vom Blog-Plugin generiert werden, verwenden eine Vorlage, die das Kommentare-Partial nicht enthält. Daher erscheint das Widget auf Blogbeiträgen, aber nicht auf den Listenseiten.

#### Vorschau der Website

Starten Sie den lokalen Server mit `mkdocs serve` und öffnen Sie eine Seite, auf der Kommentare aktiviert sind. Das Widget erscheint unterhalb des Seiteninhalts.

Die lokale Vorschau und die veröffentlichte Website verwenden dieselbe `urlId` für eine Seite. Kommentare, die in der Vorschau gepostet werden, werden daher zum Thread der veröffentlichten Seite hinzugefügt.