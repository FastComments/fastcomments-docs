[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Gør det muligt at hente de stemmer, en bruger har afgivet på en given `urlId`. Tager en `userId`, som kan være enhver FastComments.com- eller `SSO User`.

Omkostningerne er baseret på antallet af returnerede stemmer og koster `1 credit per 1000` returnerede stemmer med et minimum på `1`.

Dette er nyttigt, hvis du vil vise, om en bruger har stemt på en kommentar. Når du henter kommentarer, skal du blot kalde denne API samtidig for brugeren med det samme `urlId`.

Hvis du bruger anonym afstemning, skal du i stedet sende `anonUserId`.

[inline-code-attrs-start title = 'Votes For User cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Votes For Anon User cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Bemærk, at anonyme stemmer vil blive vist i `appliedAuthorizedVotes`-listen. De betragtes som autoriserede, da de blev oprettet via API\'et med en API-nøgle.

[inline-code-attrs-start title = 'Votes For User Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes For User Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]