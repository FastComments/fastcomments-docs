[api-resource-header-start name = 'PollVote'; route = 'GET /api/v1/poll-votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Toont de individuele stemmen achter de tellingen van één poll, van oud naar nieuw. Eén credit per 100 geretourneerde stemmen.

Een poll hoort bij een comment, dus stemmen worden per poll opgevraagd en `commentId` is verplicht. Verder verfijnen
met `voterId` om te zien hoe één persoon heeft gestemd, of met `optionId` om iedereen te tonen die een bepaalde optie heeft gekozen.

Er worden maximaal 1000 stemmen per aanroep geretourneerd. Gebruik `skip` om door meer resultaten te pagineren.

De `privacy`-instelling van de poll wordt gerespecteerd: de stemmen op een anonieme poll kunnen niet worden gelezen en het verzoek
faalt met `poll-anonymous`. Zie de `PollVote`-structuur voor details.

[inline-code-attrs-start title = 'PollVotes Get cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/poll-votes?tenantId=demo&API_KEY=DEMO_API_SECRET&commentId=comment-id'
[inline-code-end]

[inline-code-attrs-start title = 'PollVotes Get Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

[inline-code-attrs-start title = 'PollVotes Get Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

### Stemmen Per Optie Tellen

Je hoeft deze niet zelf op te tellen om de resultaten te krijgen - de poll bevat zijn eigen tellingen. Lees de poll met
`GET /api/v1/polls/:commentId` en gebruik deze API wanneer je wilt weten wie er heeft gestemd.

### Elke Poll Op Een Pagina

Er is geen paginabrede lijst van stemmen. Om over een hele pagina te rapporteren, haal je de comments op met
`GET /api/v1/comments`, wat de poll van elke comment en de tellingen retourneert, en lees je daarna de stemmen voor de
polls die je interesseren.