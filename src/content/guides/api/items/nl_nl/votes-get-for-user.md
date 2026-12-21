[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Maakt het mogelijk om stemmen op te halen die een gebruiker heeft achtergelaten op een bepaalde `urlId`. Neemt een `userId` die elke FastComments.com- of `SSO User` kan zijn.

De kosten zijn gebaseerd op het aantal geretourneerde stemmen, met een prijs van `1 credit per 1000` geretourneerde stemmen, met een minimum van `1`.

Dit is handig als je wilt tonen of een gebruiker op een reactie heeft gestemd. Bij het ophalen van reacties kun je deze API tegelijkertijd aanroepen voor de gebruiker met dezelfde `urlId`.

Als je anoniem stemmen gebruikt, moet je in plaats daarvan `anonUserId` doorgeven.

[inline-code-attrs-start title = 'Votes For User cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Votes For Anon User cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Merk op dat anonieme stemmen verschijnen in de `appliedAuthorizedVotes`-lijst. Ze worden als geautoriseerd beschouwd omdat ze via de API zijn aangemaakt met een API-sleutel.

[inline-code-attrs-start title = 'Votes For User Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Votes For User Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Inbegrepen bij fout. **/
    reason?: string
    /** Geautoriseerde, geverifieerde stemmen, toegepast op de bijbehorende reacties. **/
    appliedAuthorizedVotes: Vote[]
    /** Stemmen die wachten op verificatie, nog niet toegepast op de bijbehorende reacties. **/
    pendingVotes: Vote[]
}
[inline-code-end]