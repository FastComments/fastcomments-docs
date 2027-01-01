Erzeuge die Website und starte den lokalen Server aus dem Stammordner des Projekts:

[inline-code-attrs-start title = 'Website-Vorschau'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Öffne einen Artikel unter `http://localhost:8000/`. Das Widget erscheint unterhalb des Artikels.

Die Option `--autoreload` überwacht die Inhalte, die Einstellungsdatei und das Theme. Sie überwacht nicht die Ordner in `THEME_TEMPLATES_OVERRIDES`, daher starte den Befehl nach dem Bearbeiten von `theme_overrides/article.html` neu.

#### SITEURL in Entwicklung und Produktion

Ein mit `pelican-quickstart` erstelltes Projekt hat zwei Einstellungsdateien:

- `pelicanconf.py` wird für die lokale Entwicklung verwendet und setzt `SITEURL = ""`. Das Template lässt dann `url` weg, und das Widget verwendet die Adresse der Seite im Browser.
- `publishconf.py` wird für die veröffentlichte Website verwendet. Setze `SITEURL` in dieser Datei auf die Adresse der Website, einschließlich `https://` und ohne abschließenden Schrägstrich.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importiert die Einstellungen aus `pelicanconf.py`, daher muss `THEME_TEMPLATES_OVERRIDES` nicht wiederholt werden.

Erzeuge die Produktionsversion der Website mit `publishconf.py` und deploye dann den Ordner `output` mit deinem üblichen Workflow:

[inline-code-attrs-start title = 'Produktions-Website erzeugen'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

Die `urlId` eines Artikels ist in beiden Versionen identisch, daher werden Kommentare, die in der lokalen Vorschau gepostet wurden, zum Thread des veröffentlichten Artikels hinzugefügt.