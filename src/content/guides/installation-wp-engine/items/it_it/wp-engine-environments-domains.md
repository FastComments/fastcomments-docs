Il widget FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi ogni dominio su cui il sito viene aperto.

#### Domini degli ambienti

Un sito WP Engine può avere ambienti di Produzione, Staging e Sviluppo. Ogni ambiente ha un dominio predefinito nel formato `environmentname.wpenginepowered.com` ([Gestisci siti e ambienti](https://wpengine.com/support/environments/)). Aggiungi quanto segue nella pagina di configurazione dei domini:

- I domini personalizzati dell'ambiente di produzione, come `example.com` e `www.example.com`.
- Il dominio `environmentname.wpenginepowered.com` di ogni ambiente di staging o sviluppo in cui il plugin è attivo.
- Il dominio `environmentname.wpenginepowered.com` della produzione, se il sito viene aperto su quel dominio prima che un dominio personalizzato vi sia puntato.

#### Copia degli ambienti

Una copia effettuata con `Push to` o `Pull from` nel User Portal include il database quando scegli `Full`, oppure `Custom` con le tabelle del database selezionate ([Copia un ambiente](https://wpengine.com/support/copy-site/)). Il database contiene le impostazioni del plugin FastComments e il token che collega il plugin al tuo account FastComments. Un ambiente di staging copiato dalla produzione carica gli stessi thread di commenti della produzione, perché il plugin identifica ogni thread tramite l'ID del post WordPress.

Dalla versione 3.20.0, il plugin rileva che il sito è in esecuzione su un indirizzo diverso da quello a cui era stato collegato. Interrompe la sincronizzazione di commenti e utenti in quell'ambiente e mostra un avviso nell'amministrazione di WordPress con tre scelte:

- `This is a copy`: la sincronizzazione rimane disattivata e i commenti sono in sola lettura in questo ambiente. Usa questa opzione per gli ambienti di staging e sviluppo.
- `The site moved`: la connessione si sposta su questo indirizzo e la sincronizzazione riprende qui. Il sito all'indirizzo precedente smette di sincronizzarsi.
- `This is a new site`: il sito viene disconnesso da FastComments e la configurazione ricomincia da capo. I commenti in WordPress vengono conservati.

Finché un amministratore non sceglie, i visitatori della copia possono comunque pubblicare commenti, e quei commenti appaiono sul sito di produzione. L'eccezione è un ambiente in cui WordPress segnala un tipo di ambiente diverso da `production`. Lì i commenti sono in sola lettura finché non viene effettuata una scelta. Scegli `This is a copy` dopo aver copiato la produzione in un ambiente per la prima volta.

Anche la modifica dell'indirizzo WordPress dell'ambiente di produzione dal suo dominio `environmentname.wpenginepowered.com` a un dominio personalizzato, dopo che il plugin è stato collegato, è un cambio di indirizzo. I commenti continuano a funzionare sull'ambiente di produzione nel frattempo. Scegli `The site moved` per riprendere la sincronizzazione.

Per mantenere un ambiente in pausa indipendentemente dal suo indirizzo, aggiungi `define('FASTCOMMENTS_SAFE_MODE', true);` al suo `wp-config.php`. La sincronizzazione rimane disattivata e i commenti sono in sola lettura finché la riga non viene rimossa.

Le configurazioni WP Engine come le esclusioni dalla cache non vengono copiate tra gli ambienti. Controlla l'interruttore `Alternate cron` su ogni ambiente separatamente.