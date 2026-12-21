[api-resource-header-start name = 'Moderator'; route = 'GET /api/v1/moderators'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze API gebruikt paginering, aangeboden via de `skip` queryparameter. Moderators worden geretourneerd in pagina's van `100`, gesorteerd op `createdAt` en `id`.

De kosten zijn gebaseerd op het aantal geretourneerde moderators, met een prijs van `1 credit per 10` geretourneerde moderators.

[inline-code-attrs-start title = 'Moderator cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/moderators?tenantId=demo&skip=0&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Moderator Verzoekstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsRequestQueryParams {
    tenantId: string
    API_KEY: string
    /** Het aantal moderators dat moet worden overgeslagen voor paginering. **/
    skip?: number
}
[inline-code-end]

[inline-code-attrs-start title = 'Moderator Antwoordstructuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface ModeratorsResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key'
    /** Inbegrepen bij fout. **/
    reason?: string
    moderators?: Moderator[]
}
[inline-code-end]