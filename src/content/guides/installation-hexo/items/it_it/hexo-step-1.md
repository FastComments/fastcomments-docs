Hexo carica ogni file JavaScript nella cartella `scripts` del sito durante l'inizializzazione.

Nella cartella principale del tuo sito Hexo (la cartella che contiene `_config.yml`), crea una cartella denominata `scripts` se non esiste. Al suo interno, crea un file denominato `fastcomments.js`:

[inline-code-attrs-start title = 'Posizione del file'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
your-site/
  _config.yml
  scripts/
    fastcomments.js
  source/
[inline-code-end]

Usa la cartella `scripts` del sito, non una cartella all'interno del tema, così che il file venga conservato quando il tema viene aggiornato o sostituito.