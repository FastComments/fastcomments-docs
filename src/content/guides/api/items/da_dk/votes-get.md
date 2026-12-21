[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Stemmer skal hentes via `urlId`.

Omkostningerne er baseret på antallet af returnerede stemmer, med en pris på `1 credit per 1000` returnerede stemmer, med et minimum på `1`.

### Typer af stemmer

Der er tre typer stemmer:

- Autentificerede stemmer, som anvendes på den tilhørende kommentar. Du kan oprette disse via denne API.
- Autentificerede stemmer, som er **afventer** verifikation, og derfor endnu ikke er anvendt på kommentaren. Disse oprettes, når en bruger bruger FastComments.com *login to vote*-mekanismen.
- Anonyme stemmer, som anvendes på den tilhørende kommentar. Disse oprettes sammen med anonym kommentering.

Disse returneres i separate lister i API'et for at reducere forvirring.

[inline-code-attrs-start title = 'Stemmer cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struktur for stemme-forespørgsel'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktur for stemme-svar'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Anonymous votes, applied to their corresponding comments. **/
    appliedAnonymousVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Bemærkninger om anonyme stemmer

Bemærk, at anonyme stemmer, der oprettes via denne API, vil blive vist i `appliedAuthorizedVotes`-listen. De betragtes som autoriserede, da de blev oprettet via API'et med en API-nøgle.

`appliedAnonymousVotes`-strukturen er til stemmer, der er oprettet uden en e-mail, API-nøgle osv.