Der Kommentar-Thread wird durch die Wagtail-Seiten-ID identifiziert, daher folgt der Thread dem Seiten-Datensatz.

- Das Verschieben einer Seite oder das Ändern ihres Slugs ändert ihre ID nicht. Die Seite behält ihre Kommentare.
- Das Kopieren einer Seite erstellt eine neue Seite mit einer neuen ID. Die Kopie beginnt mit einem leeren Thread, und die ursprüngliche Seite behält ihre Kommentare.
- Ein Alias einer Seite ist eine separate Seite mit eigener ID. Sie hat ihren eigenen Thread.

#### Übersetzte Seiten

In Wagtail ist jede Übersetzung einer Seite eine separate Seite mit eigener ID. Standardmäßig hat daher jede Übersetzung ihren eigenen Kommentar-Thread.

Übersetzungen derselben Seite teilen sich denselben `translation_key`-Wert, eine UUID. Wagtails `simple_translation`-Modul behält diesen Wert bei, wenn es eine Seite in eine andere Sprache kopiert. Um einen Kommentar-Thread auf allen Übersetzungen einer Seite anzuzeigen, verwenden Sie den Übersetzungsschlüssel als `urlId` in `includes/fastcomments.html`:

[inline-code-attrs-start title = 'Ein Thread für alle Übersetzungen'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
urlId: '{{ page.translation_key }}',
[inline-code-end]

Wagtail weist einer Seite einen neuen `translation_key` zu, wenn die Seite im Seiten-Explorer kopiert wird, daher hat eine Kopie weiterhin ihren eigenen Thread.

Wählen Sie den Wert, bevor die Website Kommentare hat. Das Ändern von `urlId` auf einer Live-Website bewirkt, dass jede Seite bei jedem Laden einen anderen Thread lädt, und Kommentare in den vorhandenen Threads werden nicht mehr angezeigt.