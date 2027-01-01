Genera il sito e avvia il server locale dalla cartella radice del progetto:

[inline-code-attrs-start title = 'Anteprima del Sito'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican --autoreload --listen
[inline-code-end]

Apri un articolo all'indirizzo `http://localhost:8000/`. Il widget appare sotto l'articolo.

L'opzione `--autoreload` monitora il contenuto, il file delle impostazioni e il tema. Non monitora le cartelle in `THEME_TEMPLATES_OVERRIDES`, quindi riavvia il comando dopo aver modificato `theme_overrides/article.html`.

#### SITEURL in Sviluppo e Produzione

Un progetto creato con `pelican-quickstart` ha due file di impostazioni:

- `pelicanconf.py` viene usato per lo sviluppo locale e imposta `SITEURL = ""`. Il template quindi omette `url`, e il widget usa l'indirizzo della pagina nel browser.
- `publishconf.py` viene usato per il sito pubblicato. Imposta `SITEURL` in questo file con l'indirizzo del sito, includendo `https://` e senza barra finale.

[inline-code-attrs-start title = 'publishconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
SITEURL = "https://example.com"
[inline-code-end]

`publishconf.py` importa le impostazioni da `pelicanconf.py`, quindi `THEME_TEMPLATES_OVERRIDES` non deve essere ripetuto.

Genera la versione di produzione del sito con `publishconf.py`, poi distribuisci la cartella `output` con il tuo consueto flusso di lavoro:

[inline-code-attrs-start title = 'Genera il Sito di Produzione'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
pelican content -s publishconf.py
[inline-code-end]

Il `urlId` di un articolo è lo stesso in entrambe le versioni, quindi i commenti pubblicati nell'anteprima locale vengono aggiunti al thread dell'articolo pubblicato.