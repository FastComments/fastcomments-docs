[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Glasovi se moraju dobiti putem `urlId`.

Cena se zasniva na broju vraćenih glasova, i iznosi `1 kredit na 1000` vraćenih glasova, sa minimumom od `1`.

### Vrste glasova

Postoje tri vrste glasova:

- Autentifikovani glasovi, koji se primenjuju na odgovarajući komentar. Možete ih kreirati putem ovog API-ja.
- Autentifikovani glasovi, koji su **na čekanju** verifikacije, i stoga još nisu primenjeni na komentar. Oni se kreiraju kada korisnik koristi FastComments.com mehanizam *login to vote*.
- Anonimni glasovi, koji se primenjuju na odgovarajući komentar. Oni se kreiraju zajedno sa anonimnim komentarisanjem.

Oni se vraćaju u odvojenim listama u API-ju kako bi se smanjila zabuna.

[inline-code-attrs-start title = 'Primer cURL zahteva za glasove'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteva za glasove'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

Imajte na umu da će anonimni glasovi kreirani putem ovog API-ja biti prikazani u listi `appliedAuthorizedVotes`. Smatraju se autorizovanim pošto su kreirani putem API-ja sa API ključem.

Struktura `appliedAnonymousVotes` je namenjena glasovima kreiranim bez email adrese, API ključa, itd.