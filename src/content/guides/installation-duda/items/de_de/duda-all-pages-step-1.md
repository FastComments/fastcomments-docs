Ein HTML-Widget, das im Header oder Footer einer Duda-Website platziert wird, erscheint auf allen Seiten der Website.

Öffnen Sie die Website im Duda-Editor. Klicken Sie im Seitenpanel auf `Add` und dann auf `Elements`. Suchen Sie nach `HTML` und ziehen Sie das HTML-Widget in eine Zeile oder Spalte des Website-Footers.

Klicken Sie mit der rechten Maustaste auf das Widget und wählen Sie `Edit Content`. Im Flex-Modus oder Editor 2.0 öffnen Sie den Inhaltseditor über das schwebende Menü des Widgets. Fügen Sie den folgenden Code in den Inhaltseditor ein:

[code-example-start config = {}; title = 'FastComments Duda Code für alle Seiten'; code-example-end]

Veröffentlichen Sie die Website. Jede Seite hat ihren eigenen Kommentar-Thread, da das Widget den Thread anhand der Seiten-URL identifiziert.

Das Widget erscheint auch auf Seiten, auf denen keine Kommentare gewünscht sind, z. B. auf einer Kontaktseite. Um Kommentare nur auf ausgewählten Seiten anzuzeigen, verwenden Sie stattdessen die Methode mit [bestimmter Seite](#duda-page-step-1).