PressCACHE è la cache di pagine basata su NGINX di Pagely. Il widget FastComments viene renderizzato nel browser del visitatore: l'HTML in cache contiene un elemento `<div id="fastcomments-widget">` e uno script che viene caricato da `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` per gli account UE). Per i visitatori che non hanno effettuato l'accesso a WordPress, la configurazione del widget nella pagina identifica solo l'articolo, quindi la stessa pagina in cache può essere servita a tutti. I nuovi commenti appaiono senza bisogno di svuotare la cache.

#### Svuotamento della cache dopo l'attivazione

Le pagine messe in cache prima dell'attivazione del plugin contengono ancora la sezione commenti precedente del tema. PressCACHE [svuota automaticamente le pagine pertinenti](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) quando un articolo viene modificato o pubblicato, ma l'attivazione di un plugin non modifica alcun articolo. Svuota tutte le pagine in cache una volta al termine della configurazione di FastComments, utilizzando uno dei metodi descritti nelle [istruzioni per lo svuotamento](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) di Pagely:

- Pannello di amministrazione di WordPress: clicca su `Pagely`, poi su `App Dashboard` e premi `Purge All Caches + CDN`.
- Pannello di controllo Atomic: clicca su `Apps` nel menu a sinistra, seleziona l'app, clicca sull'icona CDN sotto il nome dell'app e clicca su `Purge Cache`. La data `Last Purged` viene aggiornata all'ora corrente.
- WP-CLI via SSH, dalla directory home del sito ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Svuota la cache di pagine e CDN di Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Utenti connessi e SSO

Quando l'opzione SSO del plugin è abilitata, ogni pagina include un payload SSO per l'utente WordPress che ha effettuato l'accesso. PressCACHE non serve pagine in cache ai visitatori che hanno effettuato l'accesso a WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), quindi una pagina che contiene il payload SSO di un utente non viene servita a un altro visitatore.

Pagely può configurare [chiavi di cache personalizzate](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), inclusa una chiave che serve pagine in cache agli utenti connessi. Non utilizzare una regola che mette in cache le pagine per gli utenti connessi mentre l'SSO di FastComments è abilitato.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) distribuisce le risorse statiche del sito, come CSS, JavaScript, immagini e font. Lo script di FastComments e le richieste API del widget vanno ai server di FastComments, non al dominio del sito, quindi PressCDN non le mette in cache.