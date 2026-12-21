[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Consente di recuperare i voti lasciati da un utente su un determinato `urlId`. Accetta un `userId` che può essere qualsiasi utente FastComments.com o `SSO User`.

Il costo è basato sul numero di voti restituiti, con un costo di `1 credit per 1000` voti restituiti, con un minimo di `1`.

Questo è utile se vuoi mostrare se un utente ha votato su un commento. Quando recuperi i commenti, chiama semplicemente questa API contemporaneamente per l'utente con lo stesso `urlId`.

Se stai usando la votazione anonima, dovrai passare `anonUserId` invece.

[inline-code-attrs-start title = 'Esempio cURL Voti Per Utente'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Esempio cURL Voti Per Utente Anonimo'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Nota che i voti anonimi appariranno nella lista `appliedAuthorizedVotes`. Sono considerati autorizzati poiché sono stati creati tramite l'API con una chiave API.

[inline-code-attrs-start title = 'Struttura della Richiesta Voti Per Utente'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Risposta Voti Per Utente'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Incluso in caso di errore. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Incluso in caso di errore. **/
    reason?: string
    /** Voti autorizzati e verificati, applicati ai rispettivi commenti. **/
    appliedAuthorizedVotes: Vote[]
    /** Voti in attesa di verifica, non ancora applicati ai rispettivi commenti. **/
    pendingVotes: Vote[]
}
[inline-code-end]