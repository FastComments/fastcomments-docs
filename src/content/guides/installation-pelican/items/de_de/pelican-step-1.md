Erstellen Sie im Stammordner Ihres Projekts (dem Ordner, der `pelicanconf.py` enthält) einen Ordner namens `theme_overrides`. Erstellen Sie darin eine Datei namens `article.html`:

[inline-code-attrs-start title = 'Dateispeicherorte'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Fügen Sie den Ordner zu `pelicanconf.py` hinzu:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Der Wert muss eine Liste sein. Pelican durchsucht die aufgelisteten Ordner nach Templates, bevor es den `templates`-Ordner des Themes durchsucht.

Ein relativer Pfad wird relativ zu dem Ordner aufgelöst, in dem der Befehl `pelican` ausgeführt wird. Führen Sie den Befehl daher aus dem Stammordner des Projekts aus.