WP Engine memorizza le pagine nella cache per 600 secondi (10 minuti) per impostazione predefinita ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). Il widget FastComments viene renderizzato nel browser del visitatore: l'HTML in cache contiene un elemento `<div id="fastcomments-widget">` e uno script che viene caricato da `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` per gli account UE). Per i visitatori che non hanno effettuato l'accesso a WordPress, la configurazione del widget nella pagina identifica solo l'articolo, quindi la stessa pagina in cache può essere servita a tutti. I nuovi commenti appaiono senza dover svuotare la cache.

#### Svuotare la Cache Dopo l'Attivazione

Le pagine memorizzate nella cache prima dell'attivazione del plugin contengono ancora la sezione commenti precedente del tema fino alla scadenza della relativa voce di cache. Per aggiornarle immediatamente, svuota la cache una volta al termine della configurazione di FastComments, utilizzando uno dei metodi descritti in [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- Admin di WordPress: clicca sulla scheda `WP Engine` nel menu principale, seleziona `Caching` e clicca su `Clear All Caches`.
- User Portal: nella pagina `Sites`, clicca sul nome dell'ambiente, seleziona `Cache` nel menu a sinistra (sotto `Manage`) e scegli `Clear all caches`.

`Clear All Caches` svuota anche la Edge Full Page Cache quando è abilitata.

#### Utenti Connessi e SSO

Quando l'opzione SSO del plugin è abilitata, ogni pagina include un payload SSO per l'utente WordPress che ha effettuato l'accesso. Le esclusioni di cache predefinite di WP Engine includono qualsiasi richiesta con un cookie il cui nome contiene `wordpress_` e ha un valore impostato, il che copre il cookie `wordpress_logged_in_`, e WP Engine dichiara che [le sessioni degli utenti connessi bypassano la cache delle pagine](https://wpengine.com/support/cookies-and-php-sessions/). Una pagina che contiene il payload SSO di un utente non viene quindi servita a un altro visitatore.

La stessa esclusione si applica alle richieste REST API del plugin dalla pagina di configurazione, che vengono inviate con il cookie di accesso dell'amministratore.

#### Edge Full Page Cache e la CDN

La Edge Full Page Cache (EFPC) memorizza l'HTML delle pagine nella rete di WP Engine per i domini su Global Edge Security o Advanced Network. La documentazione di WP Engine dichiara che la EFPC non rispetta le esclusioni personalizzate basate sui cookie e che le pagine che generano contenuti personalizzati in PHP, come le pagine dei plugin di membership e LMS, potrebbero non funzionare correttamente con essa. Se la EFPC è abilitata per il dominio e FastComments SSO è attivo, verifica che le pagine dei utenti connessi non siano condivise: accedi a WordPress e apri un articolo, poi apri lo stesso articolo in una finestra del browser privata. Il widget nella finestra privata non deve mostrarti come connesso.

La CDN di WP Engine serve le risorse statiche del sito. Lo script FastComments e le richieste API del widget vanno ai server FastComments, non al dominio del sito, quindi la CDN di WP Engine non le memorizza nella cache.