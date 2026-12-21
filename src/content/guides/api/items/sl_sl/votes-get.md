[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Glasove je treba pridobiti prek `urlId`.

Stroški temeljijo na številu vrnjenih glasov, in sicer `1 kredit na 1000` vrnjenih glasov, z najmanj `1`.

### Vrste glasov

Obstajajo tri vrste glasov:

- Avtentificirani glasovi, ki se uporabijo na ustreznem komentarju. Te lahko ustvarite prek tega API-ja.
- Avtentificirani glasovi, ki so **v čakanju** na preverjanje in zato še niso uporabljeni na komentarju. Ti se ustvarijo, ko uporabnik uporabi mehanizem *login to vote* na FastComments.com.
- Anonimni glasovi, ki se uporabijo na ustreznem komentarju. Ti se ustvarijo skupaj z anonimnim komentiranjem.

Ti so vrnjeni v ločenih seznamih v API-ju, da se zmanjša zmeda.

[inline-code-attrs-start title = 'Primer cURL zahteve za glasove'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve za glasove'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Opombe o anonimnih glasovih

Upoštevajte, da se anonimni glasovi, ustvarjeni prek tega API-ja, prikažejo v seznamu `appliedAuthorizedVotes`. Štejejo se za avtorizirane, saj so bili ustvarjeni prek API-ja z API ključem.

Struktura `appliedAnonymousVotes` je namenjena glasovom, ustvarjenim brez e-pošte, API ključa itd.