Esistono alcuni endpoint per ottenere i conteggi, a seconda di ciò di cui hai bisogno e se vuoi ottenerli da un browser, da un server o utilizzando
l'API SDK.

## Conteggi Pubblici dei Commenti

Puoi ottenere i conteggi pubblici dei commenti utilizzando i widget sopra indicati o le API che essi usano. Queste API sono invariate dal 2019 e
non cambieranno mai.

[inline-code-attrs-start title = 'Endpoint Conteggio Singolo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count/:tenantId?urlId=page_id_or_url
[inline-code-end]

Questo restituirà una struttura come:

[inline-code-attrs-start title = 'Risposta Endpoint Conteggio Singolo'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{"count":0,"postfix":"comments"}
[inline-code-end]

La proprietà `postfix` è sempre inclusa.

[inline-code-attrs-start title = 'Endpoint Conteggio in Blocco'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
https://fastcomments.com/widgets/comment-count-bulk/:tenantId?urlIds=x,y,z
[inline-code-end]

Questo restituirà una struttura come:

[inline-code-attrs-start title = 'Risposta Endpoint Conteggio in Blocco'; type = 'json'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
    "status": "success",
    "translations": {
        "t174": "0 Comments",
        "t175": "1 Comment",
        "t176": "[count] Comments"
    },
    "counts": {
        "x": 10
    }
}
[inline-code-end]

L'oggetto `counts` è popolato solo per le pagine che hanno conteggi, quindi considera un `urlId` assente da `counts` come zero commenti. Ogni chiave in `counts` è il `urlId` esattamente come l'hai inviato. La mappa `translations` è sempre presente poiché viene utilizzata per il widget.

Puoi richiedere fino a 2.000 `urlIds` per chiamata. Le richieste con un numero maggiore restituiscono un `422` con il codice `too-many-ids`. Per ottenere i conteggi di più pagine, suddividili in più chiamate.

L'endpoint in blocco è il modo migliore per mostrare i conteggi per un elenco di pagine, come un indice di articoli o una pagina di categoria. Una sola chiamata copre l'intero elenco, dal browser o dal tuo server. Non è necessaria alcuna chiave API.

### Crediti

Ogni chiamata agli endpoint di conteggio pubblici utilizza un Small Widget Credit e nessun credito API. Una chiamata in blocco utilizza un credito indipendentemente dal numero di `urlIds` inclusi, quindi recuperare i conteggi per un elenco di 50 articoli in una singola chiamata in blocco costa 1 credito invece di 50.

### Comportamento degli Endpoint Pubblici / Caching

Gli endpoint pubblici hanno un meccanismo di caching di 60 secondi per gestire i picchi di traffico. Internamente si tratta di una cache LRU in memoria per thread sul server,
quindi potresti vedere i conteggi cambiare leggermente (salire e poi scendere temporaneamente) quando le persone lasciano molti commenti.

Gli endpoint pubblici restituiscono sempre il conteggio *totale* dei commenti, non il conteggio dei commenti principali (root).

### API / SDK Lato Server

Il modo per ottenere i commenti dal tuo server è chiamare la [Pages API](/guide-api.html#page-structure) e ottenere l'oggetto pagina, che contiene il conteggio totale dei commenti
e il conteggio dei commenti principali (root). Forniamo SDK che ti consentono di chiamare questa API senza costruire manualmente la richiesta API e forniscono valori di ritorno tipizzati.

`GET /api/v1/pages/by-url-id` restituisce una singola pagina. `GET /api/v1/pages` restituisce ogni pagina del tuo account in un'unica risposta, senza paginazione, quindi su un sito con
molte pagine è pensato per una sincronizzazione completa occasionale, non per il rendering dei conteggi. Per mostrare i conteggi di molte pagine contemporaneamente, usa l'endpoint di conteggio in blocco sopra indicato.