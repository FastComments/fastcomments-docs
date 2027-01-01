Nella cartella principale del tuo progetto (la cartella che contiene `pelicanconf.py`), crea una cartella denominata `theme_overrides`. Al suo interno, crea un file denominato `article.html`:

[inline-code-attrs-start title = 'Posizione dei file'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  content/
  pelicanconf.py
  publishconf.py
  theme_overrides/
    article.html
[inline-code-end]

Aggiungi la cartella a `pelicanconf.py`:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
THEME_TEMPLATES_OVERRIDES = ["theme_overrides"]
[inline-code-end]

Il valore deve essere una lista. Pelican cerca i template nelle cartelle elencate prima di cercare nella cartella `templates` del tema.

Un percorso relativo viene risolto a partire dalla cartella in cui viene eseguito il comando `pelican`, quindi esegui il comando dalla cartella principale del progetto.