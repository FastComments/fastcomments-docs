Erstellen Sie im Stammordner Ihres Projekts (dem Ordner, der `mkdocs.yml` enthält) die folgenden Ordner und leeren Dateien:

[inline-code-attrs-start title = 'Dateispeicherorte'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  mkdocs.yml
  docs/
    index.md
    javascripts/
      fastcomments.js
  overrides/
    partials/
      comments.html
[inline-code-end]

Fügen Sie die folgenden Einstellungen zu `mkdocs.yml` hinzu:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: material
  custom_dir: overrides

extra_javascript:
  - javascripts/fastcomments.js
[inline-code-end]

Führen Sie diese Einstellungen mit den bereits in der Datei vorhandenen zusammen. Wenn `custom_dir` bereits gesetzt ist, verwenden Sie den vorhandenen Ordner anstelle von `overrides`.

- `site_url` ist die Adresse, unter der die Website veröffentlicht wird. MkDocs verwendet sie, um die vollständige URL jeder Seite zu generieren, was FastComments für Links in Benachrichtigungs-E-Mails und auf der Moderationsseite nutzt. Auch das sofortige Laden (`navigation.instant`) erfordert sie.
- `custom_dir` ist der Ordner, der Template-Überschreibungen enthält. Dateien darin ersetzen Theme-Dateien mit demselben Pfad.
- Die Pfade in `extra_javascript` sind relativ zum Ordner `docs`.