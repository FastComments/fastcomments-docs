[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Navodi pojedinačne glasove iza brojača jedne ankete, od najstarijih prema najnovijima. Jedan kredit po 100 vraćenih glasova.

Anketa pripada komentaru, pa se glasovi čitaju jednu anketu istovremeno i `commentId` je obavezan. Sužite rezultate
pomoću `voterId` da provjerite kako je jedna osoba glasala, ili pomoću `optionId` da izlistate sve koji su odabrali zadanu opciju.

Najviše 1000 glasova vraća se po pozivu. Koristite `skip` za listanje dalje.

Postavka ankete `privacy` se poštuje: glasovi na anonimnoj anketi ne mogu se pročitati, a zahtjev ne uspijeva
s `poll-anonymous`. Pogledajte strukturu `PollVote` za detalje.

[inline-code-attrs-start title = 'Primjer cURL zahtjeva za PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahtjeva PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'Struktura odgovora PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

Ne morate ove brojeve zbrajati da biste dobili rezultate - anketa nosi vlastite brojače. Pročitajte anketu pomoću
`GET /api/v1/polls/:commentId` umjesto toga, a ovaj API koristite kada trebate znati tko je glasao.

### Sve ankete na stranici

Ne postoji listanje glasova za cijelu stranicu. Za izvještaj o cijeloj stranici, dohvatite njezine komentare pomoću
`GET /api/v1/comments`, koji vraća anketu svakog komentara i njezine brojače, a zatim pročitajte glasove za
ankete koje vas zanimaju.