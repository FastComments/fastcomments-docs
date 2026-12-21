[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Omogućuje dohvaćanje glasova koje je korisnik ostavio na određenom `urlId`. Prima `userId` koji može biti bilo koji FastComments.com ili `SSO User`.

Cijena se temelji na broju vraćenih glasova, košta `1 kredit po 1000` vraćenih glasova, s minimumom od `1`.

Ovo je korisno ako želite prikazati je li korisnik glasao na komentar. Prilikom dohvaćanja komentara, jednostavno pozovite ovaj API istovremeno za korisnika s istim `urlId`.

Ako koristite anonimno glasanje, tada trebate proslijediti `anonUserId` umjesto toga.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za glasove korisnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za glasove anonimnog korisnika'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Imajte na umu da će se anonimni glasovi pojaviti u listi `appliedAuthorizedVotes`. Smatraju se autoriziranim jer su stvoreni putem API-ja s API ključem.

[inline-code-attrs-start title = 'Struktura zahtjeva za glasove korisnika'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za glasove korisnika'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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