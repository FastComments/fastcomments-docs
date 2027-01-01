Esegui il setup sull'ambiente di produzione, perché il suo database contiene i commenti attuali del sito.

Nell'amministrazione di WordPress, clicca su `FastComments` nel menu. Il setup richiede un utente con la capability `manage_options`, come un amministratore. Chiede se il tuo account si trova nell'UE, collega il sito a un account FastComments e può caricare i commenti WordPress esistenti del sito. Mantieni aperta la pagina di setup fino al termine del caricamento. Ogni passaggio del setup è descritto nella [guida di WordPress](/guide-installation-wordpress.html).

Se il sito non è stato ancora lanciato, imposta il suo dominio personalizzato come dominio primario prima di eseguire il setup. Il plugin registra l'indirizzo del sito quando viene collegato, e una successiva modifica dell'indirizzo mette in pausa la sincronizzazione finché un amministratore non la conferma. Vedi [Ambienti e Sincronizzazione Dati](#wordpress-vip-environments).

#### Commenti WordPress Nativi

Al termine del setup, il widget FastComments viene mostrato al posto della sezione commenti del tema. Le richieste a `wp-comments-post.php` e la creazione di commenti tramite la REST API di WordPress vengono rifiutate con una risposta `403`. I commenti sono moderati in FastComments, e la voce `Comments` nel menu di amministrazione di WordPress viene sostituita da `FastComments`.

I plugin anti-spam che filtrano il modulo di commenti nativo di WordPress, come Akismet, non controllano i commenti pubblicati tramite FastComments. FastComments ha il proprio [rilevamento dello spam](/guide-moderation.html#spam-detection).

Un articolo con `Allow comments` disattivato in WordPress mostra i suoi commenti esistenti in sola lettura se il tema restituisce il template dei commenti per quell'articolo.