[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Omogoča pridobivanje glasov, ki jih je uporabnik pustil na določenem `urlId`. Vzame `userId`, ki je lahko kateri koli FastComments.com ali `SSO User`.

Stroški temeljijo na številu vrnjenih glasov, in sicer `1 kredit na 1000` vrnjenih glasov, z minimalno vrednostjo `1`.

To je uporabno, če želite pokazati, ali je uporabnik glasoval o komentarju. Pri pridobivanju komentarjev preprosto pokličite ta API hkrati za uporabnika z istim `urlId`.

Če uporabljate anonimno glasovanje, boste namesto tega želeli posredovati `anonUserId`.

[inline-code-attrs-start title = 'Primer cURL zahteve Votes For User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Primer cURL zahteve Votes For Anon User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Upoštevajte, da se anonimni glasovi pojavijo v seznamu `appliedAuthorizedVotes`. Štejejo se za pooblaščene, saj so bili ustvarjeni prek API-ja z API ključem.

[inline-code-attrs-start title = 'Struktura zahteve Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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