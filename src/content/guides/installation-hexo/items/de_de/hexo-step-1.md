Hexo lädt bei der Initialisierung jede JavaScript-Datei im Ordner `scripts` der Website.

Erstellen Sie im Stammordner Ihrer Hexo-Website (der Ordner, der `_config.yml` enthält) einen Ordner namens `scripts`, falls dieser nicht existiert. Erstellen Sie darin eine Datei namens `fastcomments.js`:

[inline-code-attrs-start title = 'Dateispeicherort'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Verwenden Sie den Ordner `scripts` der Website und nicht einen Ordner innerhalb des Themes, damit die Datei erhalten bleibt, wenn das Theme aktualisiert oder ersetzt wird.