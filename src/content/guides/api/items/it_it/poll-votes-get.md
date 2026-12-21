[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Elenca i singoli voti alla base dei conteggi di un sondaggio, dal più vecchio al più recente. Un credito ogni 100 voti restituiti.

Un sondaggio appartiene a un commento, quindi i voti vengono letti un sondaggio alla volta e `commentId` è obbligatorio. Puoi restringere ulteriormente
la ricerca con `voterId` per verificare come ha votato una persona, oppure con `optionId` per elencare tutti coloro che hanno scelto una determinata opzione.

Vengono restituiti al massimo 1000 voti per chiamata. Usa `skip` per sfogliare i risultati successivi.

L'impostazione `privacy` del sondaggio viene rispettata: i voti di un sondaggio anonimo non possono essere letti e la richiesta fallisce
con `poll-anonymous`. Consulta la struttura `PollVote` per i dettagli.

[inline-code-attrs-start title = 'Esempio cURL di PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della richiesta PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetQueryParams {
    tenantId: string
    API_KEY: string
    commentId: string
    voterId?: string
    optionId?: string
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della risposta PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Incluso in caso di errore. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Conteggio dei voti per opzione

Non devi sommare questi voti per ottenere i risultati: il sondaggio contiene già i propri conteggi. Leggi il sondaggio con
`GET /api/v1/polls/:commentId` invece, e usa questa API quando hai bisogno di sapere chi ha votato.

### Tutti i sondaggi di una pagina

Non esiste un elenco di voti a livello di pagina. Per fare report su un'intera pagina, recupera i suoi commenti con
`GET /api/v1/comments`, che restituisce il sondaggio di ogni commento e i suoi conteggi, e poi leggi i voti dei
sondaggi che ti interessano.