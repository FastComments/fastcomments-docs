[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Glasove je potrebno dohvatiti putem `urlId`.

Cijena se temelji na broju vraćenih glasova, košta `1 kredit na 1000` vraćenih glasova, s minimumom od `1`.

### Vrste glasova

Postoje tri vrste glasova:

- Autentificirani glasovi, koji se primjenjuju na odgovarajući komentar. Možete ih stvoriti putem ovog API-ja.
- Autentificirani glasovi, koji su **na čekanju** provjere, te stoga još nisu primijenjeni na komentar. Oni se stvaraju kada korisnik koristi FastComments.com mehanizam *login to vote*.
- Anonimni glasovi, koji se primjenjuju na odgovarajući komentar. Oni se stvaraju zajedno s anonimnim komentiranjem.

Oni se vraćaju u odvojenim listama u API-ju kako bi se smanjila zabuna.

[inline-code-attrs-start title = 'Primjer glasova putem cURL-a'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva za glasove'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura odgovora za glasove'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Napomene o anonimnim glasovima

Imajte na umu da će se anonimni glasovi stvoreni putem ovog API-ja pojaviti u listi `appliedAuthorizedVotes`. Smatraju se autoriziranim budući da su stvoreni putem API-ja s API ključem.

Struktura `appliedAnonymousVotes` namijenjena je glasovima stvorenim bez e-pošte, API ključa itd.