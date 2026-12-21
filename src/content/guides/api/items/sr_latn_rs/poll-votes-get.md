[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Navodi pojedinačne glasove iza brojača jedne ankete, od najstarijih ka najnovijim. Jedan kredit na svakih 100 vraćenih glasova.

Anketa pripada komentaru, pa se glasovi čitaju jedna anketa po jedna i `commentId` je obavezan. Suzite rezultate
sa `voterId` da proverite kako je glasala jedna osoba, ili sa `optionId` da izlistate sve koji su izabrali datu opciju.

Najviše 1000 glasova se vraća po pozivu. Koristite `skip` za listanje kroz ostatak.

Poštuje se podešavanje `privacy` ankete: glasovi na anonimnoj anketi ne mogu se pročitati, a zahtev ne uspeva
sa greškom `poll-anonymous`. Pogledajte strukturu `PollVote` za detalje.

[inline-code-attrs-start title = 'Primer cURL zahteva za PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura PollVotes Get zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura PollVotes Get odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PollVotesGetResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-comment-id' | 'poll-not-found' | 'poll-anonymous'
    /** Included on failure. **/
    reason?: string
    pollVotes: PollVote[]
}
[inline-code-end]

### Brojanje glasova po opciji

Ne morate ovo sabirati da biste dobili rezultate - anketa nosi svoje brojače. Pročitajte anketu preko
`GET /api/v1/polls/:commentId`, a ovaj API koristite kada treba da znate ko je glasao.

### Svaka anketa na stranici

Ne postoji listanje glasova za celu stranicu. Da biste izveštavali o celoj stranici, dohvatite njene komentare preko
`GET /api/v1/comments`, koji vraća anketu svakog komentara i njene brojače, a zatim pročitajte glasove za
anke koje vas zanimaju.