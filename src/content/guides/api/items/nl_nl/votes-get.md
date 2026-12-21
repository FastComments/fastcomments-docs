[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Stemmen moeten worden opgehaald via `urlId`.

De kosten zijn gebaseerd op het aantal geretourneerde stemmen, met een prijs van `1 credit per 1000` geretourneerde stemmen, met een minimum van `1`.

### Soorten stemmen

Er zijn drie soorten stemmen:

- Geauthenticeerde stemmen, die worden toegepast op de bijbehorende opmerking. Je kunt deze via deze API aanmaken.
- Geauthenticeerde stemmen die **in behandeling** zijn voor verificatie en dus nog niet zijn toegepast op de opmerking. Deze worden aangemaakt wanneer een gebruiker het *login to vote*-mechanisme van FastComments.com gebruikt.
- Anonieme stemmen, die worden toegepast op de bijbehorende opmerking. Deze worden aangemaakt samen met anoniem reageren.

Deze worden in afzonderlijke lijsten in de API geretourneerd om verwarring te voorkomen.

[inline-code-attrs-start title = 'Stemmen cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Stemmen Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Stemmen Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Opmerkingen over anonieme stemmen

Let op: anonieme stemmen die via deze API worden aangemaakt, verschijnen in de lijst `appliedAuthorizedVotes`. Ze worden als geautoriseerd beschouwd omdat ze via de API met een API-sleutel zijn aangemaakt.

De structuur `appliedAnonymousVotes` is bedoeld voor stemmen die zijn aangemaakt zonder e-mailadres, API-sleutel, enz.