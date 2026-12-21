[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Prikaže posamezne glasove za številke ene ankete, od najstarejše naprej. En kredit na 100 vrnjenih glasov.

Anketa pripada komentarju, zato se glasove berejo ena anketa naenkrat in je `commentId` obvezen. Iskanje lahko dodatno ožjišče
z `voterId`, da preverite, kako je glasovala določena oseba, ali z `optionId`, da izpišete vse, ki so izbrali določeno možnost.

Na klic se vrne največ 1000 glasov. Uporabite `skip` za listanje po več straneh.

Upoštevana je nastavitev `privacy` ankete: glasov anonimne ankete ni mogoče prebrati, zahteva pa ne uspe
s kodo `poll-anonymous`. Za podrobnosti glejte strukturo `PollVote`.

[inline-code-attrs-start title = 'Primer cURL zahteve PollVotes Get'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura zahteve PollVotes Get'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Štetje glasov po možnostih

Ni vam treba seštevati teh glasov, da bi dobili rezultate - anketa ima lastne številke. Anketo preberite z
`GET /api/v1/polls/:commentId`, ta API pa uporabite, ko morate vedeti, kdo je glasoval.

### Vse ankete na strani

Ni izpisa glasov za celotno stran. Za poročanje o celotni strani pridobite njene komentarje z
`GET /api/v1/comments`, ki vrne anketo vsakega komentarja in njene številke, nato pa preberite glasove za
anke, ki vas zanimajo.