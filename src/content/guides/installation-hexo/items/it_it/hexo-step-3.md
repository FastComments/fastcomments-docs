Gli script vengono caricati all'avvio di Hexo. Se `hexo server` è già in esecuzione, fermalo e riavvialo in modo che carichi `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Avvia il server locale'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo server
[inline-code-end]

Apri un post su `http://localhost:4000/` per verificare che il widget dei commenti appaia sotto il contenuto del post.

Quando il widget appare come previsto, genera e distribuisci il sito con il tuo solito flusso di lavoro, ad esempio:

[inline-code-attrs-start title = 'Genera e distribuisci'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo clean
hexo generate
hexo deploy
[inline-code-end]

`hexo clean` rimuove il file di cache e i file generati in precedenza, così tutti i post vengono rigenerati con il nuovo script.