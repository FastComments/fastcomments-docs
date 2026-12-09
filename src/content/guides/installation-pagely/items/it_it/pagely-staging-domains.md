Il widget FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi ogni dominio su cui il sito viene aperto, inclusi i nomi host di produzione, staging e anteprima.

#### URL di anteprima

Un'app senza un dominio primario viene servita su un sottodominio `*.pressdns.com` in modalità anteprima, e tutta la caching è disabilitata sugli URL di anteprima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Per testare FastComments su un URL di anteprima, aggiungi quel nome host nella pagina di configurazione dei domini.

#### Siti di staging

Un sito di staging Pagely è un'app separata con il proprio dominio primario, tipicamente un sottodominio come `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Aggiungi il dominio di staging nella pagina di configurazione dei domini.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia sia i file che il database, quindi un sito di staging clonato dalla produzione mantiene le impostazioni del plugin FastComments e il token che collega il plugin al tuo account FastComments. Il sito di staging carica gli stessi thread di commenti della produzione, perché il plugin identifica ogni thread tramite l'ID del post WordPress.

Dalla versione 3.20.0, il plugin rileva che il sito è in esecuzione su un indirizzo diverso da quello a cui era stato collegato. Interrompe la sincronizzazione di commenti e utenti su quel sito e mostra un avviso nell'amministrazione di WordPress con tre scelte:

- `This is a copy`: la sincronizzazione rimane disattivata e i commenti sono in sola lettura su questo sito. Usa questa opzione per un sito di staging.
- `The site moved`: la connessione si sposta su questo indirizzo e la sincronizzazione riprende qui. Il sito al vecchio indirizzo smette di sincronizzarsi.
- `This is a new site`: il sito viene disconnesso da FastComments e la configurazione ricomincia da capo. I commenti in WordPress vengono conservati.

Finché un amministratore non sceglie, i visitatori del sito di staging possono comunque pubblicare commenti, e quei commenti appaiono sul sito di produzione. L'eccezione è un sito in cui WordPress segnala un tipo di ambiente diverso da `production`. Lì i commenti sono in sola lettura finché non viene fatta una scelta. Scegli `This is a copy` dopo ogni clonazione verso un nuovo indirizzo di staging.

Per mantenere un sito in pausa indipendentemente dal suo indirizzo, aggiungi `define('FASTCOMMENTS_SAFE_MODE', true);` al suo `wp-config.php`. La sincronizzazione rimane disattivata e i commenti sono in sola lettura finché la riga non viene rimossa.

#### Alias di dominio

Se il sito risponde su domini aggiuntivi configurati in Atomic nella scheda `Domains` dell'app ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), come `www.example.com`, aggiungi anche ogni alias nella pagina di configurazione dei domini.