La cache delle pagine di WordPress VIP memorizza le risposte `200` per 30 minuti per impostazione predefinita ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Il widget FastComments viene renderizzato nel browser del visitatore: l'HTML memorizzato nella cache contiene un elemento `<div id="fastcomments-widget">` e uno script che viene caricato da `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` per gli account UE). Per i visitatori che non hanno effettuato l'accesso a WordPress, la configurazione del widget nella pagina identifica solo l'articolo, quindi la stessa pagina memorizzata nella cache può essere servita a tutti loro. I nuovi commenti appaiono senza dover invalidare la cache.

#### Utenti Autenticati e SSO

Quando l'opzione SSO del plugin è abilitata, ogni pagina include un payload SSO per l'utente WordPress che ha effettuato l'accesso. Le richieste degli utenti WordPress autenticati bypassano la cache delle pagine, quindi una pagina che contiene il payload SSO di un utente non viene servita a un altro visitatore.

La stessa regola si applica alla pagina di configurazione del plugin e alle sue richieste REST API, che vengono inviate con il cookie di accesso dell'amministratore.

#### Invalidazione della Cache Dopo la Configurazione

Le pagine memorizzate nella cache prima del completamento della configurazione di FastComments contengono la sezione commenti precedente del tema fino alla scadenza della loro voce nella cache. Per aggiornare immediatamente pagine specifiche, utilizza uno dei [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Barra degli strumenti di amministrazione di WordPress: apri l'articolo mentre sei autenticato e clicca su `Purge Page Cache`.
- Amministrazione di WordPress: vai su `VIP > Purge Cache`, seleziona `Purge a specific URL` e inserisci l'URL completo.
- Dashboard VIP: seleziona l'ambiente, vai su `Performance > Cache`, inserisci fino a 4.000 URL, uno per riga, e seleziona `Purge`.
- VIP-CLI: passa gli URL a `cache purge-url`:

[inline-code-attrs-start title = 'Invalidare gli articoli con VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` offre anche un'opzione per invalidare la cache dell'intero sito. WordPress VIP avverte che un'invalidazione completa può causare instabilità temporanea e problemi di prestazioni. Le pagine memorizzate nella cache vengono aggiornate entro 30 minuti senza di essa.