Il widget FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi ogni dominio su cui il sito viene aperto.

#### Domini degli ambienti

Un sito WP Engine può avere ambienti Production, Staging e Development. Ogni ambiente ha un dominio predefinito nel formato `environmentname.wpenginepowered.com` ([Gestione di siti e ambienti](https://wpengine.com/support/environments/)). Aggiungi quanto segue nella pagina di configurazione dei domini:

- I domini personalizzati dell'ambiente di produzione, come `example.com` e `www.example.com`.
- Il dominio `environmentname.wpenginepowered.com` di ogni ambiente di staging o development in cui il plugin è attivo.
- Il dominio `environmentname.wpenginepowered.com` dell'ambiente di produzione, se il sito viene aperto su quel dominio prima che un dominio personalizzato venga puntato su di esso.

#### Copia degli ambienti

Una copia effettuata con `Push to` o `Pull from` nel User Portal include il database quando scegli `Full`, oppure `Custom` con le tabelle del database selezionate ([Copiare un ambiente](https://wpengine.com/support/copy-site/)). Il database contiene le impostazioni del plugin FastComments, quindi un ambiente di staging copiato dalla produzione utilizza lo stesso account FastComments e carica gli stessi thread di commenti della produzione, perché il plugin identifica ogni thread tramite l'ID del post WordPress. I commenti pubblicati in staging appaiono sul sito di produzione. Rimuovi i commenti di test dalla pagina di moderazione di FastComments dopo il test.

Il database copiato contiene anche il token che collega il plugin a FastComments, quindi la copia esegue la propria sincronizzazione dei commenti con lo stesso account. Disattiva il plugin sugli ambienti di staging e development quando non è in fase di test. La disattivazione rimuove il token dal database di quell'ambiente e interrompe la sincronizzazione in quell'ambiente. Non modifica il sito di produzione.

Le configurazioni WP Engine come le esclusioni dalla cache non vengono copiate tra gli ambienti. Verifica l'interruttore `Alternate cron` su ogni ambiente separatamente.