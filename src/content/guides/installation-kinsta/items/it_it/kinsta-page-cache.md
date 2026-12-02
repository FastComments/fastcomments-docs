Kinsta memorizza nella cache le pagine complete a livello di server e, quando Edge Caching è abilitato, anche sulla rete di Cloudflare. FastComments funziona con entrambe le cache senza esclusioni o regole di cache.

#### Visitatori anonimi

Il plugin genera un elemento `<div id="fastcomments-widget">` e uno script che viene caricato da `cdn.fastcomments.com` e chiama `FastCommentsUI`. I commenti vengono caricati nel browser del visitatore, non renderizzati nell'HTML. Per i visitatori che non hanno effettuato l'accesso a WordPress, la configurazione del widget nella pagina identifica solo l'articolo, quindi la stessa pagina in cache può essere servita a tutti loro. I nuovi commenti appaiono senza dover svuotare la cache.

#### Utenti connessi e SSO

Quando SSO è abilitato nel plugin, l'HTML della pagina contiene il payload SSO dell'utente WordPress connesso. Kinsta non serve pagine in cache agli utenti connessi:

- La cache del server di Kinsta rileva i cookie di accesso di WordPress e bypassa la cache per quelle richieste ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching bypassa la cache ogni volta che un utente è connesso ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Il payload SSO di un utente non viene quindi mai memorizzato in una pagina in cache né servito a un altro visitatore. La configurazione di SSO è descritta nella [guida WordPress](/guide-installation-wordpress.html).

#### Svuotare la cache

Svuota la cache dopo l'installazione, la configurazione o la rimozione del plugin, in modo che le pagine in cache recepiscano la modifica. Le pagine in cache scadono dopo 24 ore per impostazione predefinita.

- In MyKinsta, vai su `Sites > sitename > Caching > Server Caching` e clicca su `Clear cache`. Se Edge Caching è abilitato, svuotalo anche in `Caching > Edge Caching`, che svuota solo la cache edge.
- Nella dashboard di WordPress, clicca su `Clear Caches` nella barra degli strumenti di amministrazione, oppure usa la pagina `Kinsta Cache` nel menu di navigazione a sinistra. Entrambi sono forniti dal plugin MU di Kinsta, che Kinsta installa sui propri siti.
- Con WP-CLI via SSH, esegui `wp kinsta cache purge --all`.

Le personalizzazioni del widget effettuate nella dashboard di FastComments non richiedono lo svuotamento della cache, perché il widget le carica nel browser.