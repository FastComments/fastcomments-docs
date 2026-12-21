[api-resource-header-start name = 'Comment'; route = 'GET /api/v1/comments'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Questa API viene utilizzata per ottenere i commenti da mostrare a un utente. Ad esempio, filtra automaticamente
i commenti non approvati o contrassegnati come spam.

Il costo si basa sul numero di commenti restituiti, con un costo di `1 credito ogni 30` commenti restituiti, con un minimo di `1`.
Le richieste senza `urlId`, `userId` o `hashTag` cercano in tutto il tuo tenant e costano `10x` tanto. Ad esempio, recuperare 150 commenti
costa `5` crediti con un `urlId`, e `50` crediti con solo un `fromDate`.

### Paginazione

La paginazione può essere effettuata in uno dei due modi seguenti, a seconda dei requisiti di prestazioni e del caso d'uso:

1. Più veloce: **Paginazione Precalcolata**:
   1. È così che funziona FastComments quando usi i nostri widget e client predefiniti.
   2. Cliccare su "successivo" semplicemente aumenta il numero di pagina.
   3. Puoi pensarlo come un recupero tramite un archivio chiave-valore.
   4. In questo modo, definisci semplicemente un parametro `page` a partire da `0` e una direzione di ordinamento come `direction`.
   5. Le dimensioni della pagina possono essere personalizzate tramite regole di personalizzazione.
2. Più flessibile: **Paginazione Flessibile**:
   1. In questo modo puoi definire parametri personalizzati `limit` e `skip`. Non passare `page`.
   2. Anche la `direction` di ordinamento è supportata.
   3. `limit` è il numero totale da restituire dopo l'applicazione di `skip`.
      - Esempio: imposta `skip = 200, limit = 100` quando `page size = 100` e `page = 2`.
   4. I commenti figli contano comunque nella paginazione. Puoi ovviare a questo utilizzando l'opzione `asTree`.
      - Puoi paginare i figli tramite `limitChildren` e `skipChildren`.
      - Puoi limitare la profondità dei thread restituiti tramite `maxTreeDepth`.

### Thread

1. Quando usi la `Paginazione Precalcolata`, i commenti sono raggruppati per *pagina* e i commenti nei thread influiscono sulla pagina complessiva.
   1. In questo modo, i thread possono essere determinati sul client in base a `parentId`.
   2. Ad esempio, con una pagina con un commento di primo livello e 29 risposte, impostando `page=0` nell'API - otterrai solo il commento di primo livello e i 29 figli.
2. Quando usi la `Paginazione Flessibile`, puoi definire un parametro `parentId`.
   1. Impostalo su null per ottenere solo i commenti di primo livello.
   2. Quindi per visualizzare i thread, chiama di nuovo l'API passando `parentId`.
   3. Una soluzione comune è effettuare una chiamata API per i commenti di primo livello e poi effettuare chiamate API in parallelo per ottenere i commenti dei figli di ciascun commento.
3. __NOVITÀ Da Febbraio 2023!__ Recupera come albero usando `&asTree=true`.
   1. Puoi pensarlo come `Paginazione Flessibile come Albero`.
   2. Solo i commenti di primo livello contano nella paginazione.
   3. Imposta `parentId=null` per far partire l'albero dalla radice (devi impostare `parentId`).
   4. Imposta `skip` e `limit` per la paginazione.
   5. Imposta `asTree` su `true`.
   6. Il costo in crediti aumenta del `2x`, poiché il nostro backend deve fare molto più lavoro in questo scenario.
   7. Imposta `maxTreeDepth`, `limitChildren` e `skipChildren` come desideri.

### Spiegazione degli Alberi

Quando usi `asTree`, può essere difficile ragionare sulla paginazione. Ecco un grafico utile:

<div class="screenshot white-bg">
    <div class="title">Diagramma della Paginazione ad Albero</div>
    <img class="screenshot-image" src="/images/fastcomments-comments-api-tree.png" alt="Diagramma della Paginazione ad Albero" />
</div>

### Recupero dei Commenti nel Contesto di un Utente

L'API `/comments` può essere utilizzata in due contesti, per diversi casi d'uso:

- Per restituire commenti ordinati e etichettati con informazioni per creare il tuo client.
  - In questo caso, definisci un parametro di query `contextUserId`.
- Per recuperare commenti dal tuo backend per integrazioni personalizzate.
  - La piattaforma passerà per impostazione predefinita a questo senza `contextUserId`.

[inline-code-attrs-start title = 'Paginazione Precalcolata dei Commenti'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&page=0&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR'
[inline-code-end]

[inline-code-attrs-start title = 'Paginazione Flessibile dei Commenti'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10'
[inline-code-end]

[inline-code-attrs-start title = 'Paginazione Flessibile dei Commenti nel Contesto Utente'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Paginazione Flessibile dei Commenti nel Contesto Utente Solo per Commenti di Primo Livello'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null'
[inline-code-end]

### Ottenere i Commenti come Albero

È possibile ottenere i commenti restituiti come albero, con la paginazione che conta solo i commenti di primo livello.

[inline-code-attrs-start title = 'Commenti Come Albero nel Contesto Utente'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true'
[inline-code-end]

Vuoi ottenere solo i commenti di primo livello e i figli immediati? Ecco un modo:

[inline-code-attrs-start title = 'Commenti Come Albero con Profondità Massima'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&urlId=test&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&maxTreeDepth=1&limitChildren=10'
[inline-code-end]

Tuttavia, nella tua UI potresti aver bisogno di sapere se mostrare un pulsante "mostra risposte" su
ciascun commento. Quando recuperi i commenti tramite un albero, esiste una proprietà `hasChildren` aggiunta
ai commenti quando applicabile.

### Ottenere i Commenti come Albero, Cercando per Hash Tag

È possibile cercare per hashtag utilizzando l'API, in tutto il tuo tenant (non limitato a una pagina o a un `urlId`).

In questo esempio, omettiamo `urlId` e cerchiamo per più hashtag. L'API restituirà solo i commenti che hanno tutti gli hashtag richiesti.

[inline-code-attrs-start title = 'Commenti Come Albero nel Contesto Utente, Per Hash Tag'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/comments?tenantId=demo&API_KEY=DEMO_API_SECRET&direction=MR&skip=20&limit=10&contextUserId=my-user-id&parentId=null&asTree=true&hashTag=TestTag&hashTag=OtherTestTag'
[inline-code-end]

### Tutti i Parametri della Richiesta

[inline-code-attrs-start title = 'Struttura della Richiesta dei Commenti'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** L'urlId (URL della pagina o ID dell'articolo) a cui i commenti sono associati. **/
    urlId?: string
    /** Limita i commenti restituiti a questo utente. **/
    userId?: string
    /** Usa questo per cercare per hashtag. Per restringere all'intersezione di più hashtag, usa &hashTag=a&hashTag=b. **/
    hashTag?: string
    /** Restituisce solo i commenti con una data a o dopo questo momento, in millisecondi dall'epoca. Senza urlId, userId o hashTag il costo in crediti è 10x. **/
    fromDate?: number
    /** Restituisce solo i commenti con una data a o prima di questo momento, in millisecondi dall'epoca. Senza urlId, userId o hashTag il costo in crediti è 10x. **/
    toDate?: number
    /** La direzione di ordinamento. Il valore predefinito è MR (Most Relevant). Altre opzioni sono OF (Oldest First) e NF (Newest First). **/
    direction?: 'MR' | 'OF' | 'NF'
    /** Paginazione Precalcolata: La pagina da recuperare, a partire da 0. Passa -1 per tutti i commenti (fino a 250). **/
    page?: number
    /** Paginazione Flessibile: Quanti commenti dobbiamo restituire? **/
    limit?: number
    /** Paginazione Flessibile: Quanti commenti figli dobbiamo restituire per ogni genitore? **/
    limitChildren?: number
    /** Paginazione Flessibile: Quanti commenti dobbiamo saltare? **/
    skip?: number
    /** Paginazione Flessibile: Quanti commenti figli dobbiamo saltare per ogni genitore? **/
    skipChildren?: number
    /** Per determinare i commenti bloccati e segnalati. **/
    contextUserId?: string
    /** Per determinare i commenti bloccati e segnalati. **/
    anonUserId?: string
    /** Per recuperare i commenti figli. **/
    parentId?: string
    /** Per il recupero come albero. **/
    asTree?: boolean
    /** Fino a che punto nell'albero dobbiamo restituire dati? 0 non restituisce figli. 1 restituisce i figli immediati, ecc. **/
    maxTreeDepth?: number
}
[inline-code-end]

### La Risposta

[inline-code-attrs-start title = 'Struttura della Risposta dei Commenti'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface CommentsResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di fallimento. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'missing-date' | 'unauthorized-page' | 'invalid-pagination-request' | 'invalid-limit' | 'invalid-limit-children' | 'invalid-skip' | 'invalid-skip-children' | 'invalid-max-tree-depth'
    /** Incluso in caso di fallimento. **/
    reason?: string
    /** I commenti! **/
    comments: Comment[]
}
[inline-code-end]

### Consigli Utili

#### URL ID

Probabilmente vorrai usare l'API `Comment` con il parametro `urlId`. Puoi chiamare prima l'API `Pages`, per vedere come sono i valori `urlId` disponibili per te.

#### Azioni Anonime

Per i commenti anonimi probabilmente vorrai passare `anonUserId` quando recuperi i commenti e quando esegui segnalazioni e blocchi.

(!) Questo è richiesto da molti app store poiché gli utenti devono poter segnalare i contenuti creati dagli utenti che possono vedere, anche se non sono registrati. Non farlo potrebbe causare la rimozione della tua app dallo store.

#### Commenti Non Restituiti

Verifica che i tuoi commenti siano approvati e non siano spam.