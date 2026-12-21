[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

I voti devono essere recuperati tramite `urlId`.

Il costo è basato sul numero di voti restituiti, con un costo di `1 credito per 1000` voti restituiti, con un minimo di `1`.

### Tipi di Voti

Esistono tre tipi di voti:

- Voti autenticati, che vengono applicati al commento corrispondente. Puoi crearli tramite questa API.
- Voti autenticati, che sono **in attesa** di verifica, e quindi non ancora applicati al commento. Questi vengono creati quando un utente utilizza il meccanismo *login to vote* di FastComments.com.
- Voti anonimi, che vengono applicati al commento corrispondente. Questi vengono creati insieme ai commenti anonimi.

Questi vengono restituiti in elenchi separati nell'API per ridurre la confusione.

[inline-code-attrs-start title = 'Esempio cURL per i Voti'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Richiesta dei Voti'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta dei Voti'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di fallimento. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Incluso in caso di fallimento. **/
    reason?: string
    /** Voti autorizzati e verificati, applicati ai commenti corrispondenti. **/
    appliedAuthorizedVotes: Vote[]
    /** Voti anonimi, applicati ai commenti corrispondenti. **/
    appliedAnonymousVotes: Vote[]
    /** Voti in attesa di verifica, non ancora applicati ai commenti corrispondenti. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Note sui Voti Anonimi

Nota che i voti anonimi creati tramite questa API appariranno nell'elenco `appliedAuthorizedVotes`. Sono considerati autorizzati poiché sono stati creati tramite l'API con una chiave API.

La struttura `appliedAnonymousVotes` è per i voti creati senza email, chiave API, ecc.