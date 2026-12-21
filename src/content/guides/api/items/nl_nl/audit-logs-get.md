[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Deze API gebruikt paginering, aangeboden via de parameters `skip`, `limit`, `before` en `after`. AuditLogs worden standaard in pagina's van `1000` geretourneerd, met een maximale `limit` van `10000`, gesorteerd op `when` en `id`. De pagina's zijn groot omdat dit endpoint meestal wordt gebruikt om de geschiedenis te exporteren in plaats van er interactief door te bladeren.

Elke `100` geretourneerde logs heeft een creditkosten van `1`.

Standaard ontvangt u een lijst met **de nieuwste items eerst**. Zo kunt u beginnen met pollen met `skip=0` en pagineren tot u de laatste record vindt die u al heeft verwerkt.

U kunt ook oudste-eerst sorteren en pagineren tot er geen records meer zijn.

Sorteren kan door `order` in te stellen op `ASC` of `DESC`. De standaardwaarde is `DESC`.

Query's op datum zijn mogelijk via `before` en `after` als tijdstempels met milliseconden. `before` en `after` zijn NIET inclusief, en elk kan afzonderlijk worden gebruikt.

## Achterhalen wat er met een persoon is gebeurd

Elk event registreert wie het heeft uitgevoerd (`username`, `userId`, `ip`) en, afzonderlijk, waarop het is uitgevoerd. `targetLabel` is een voor mensen leesbaar label voor dat object, bijvoorbeeld `jsmith (jsmith@example.com)`, en `targetId` is de id ervan. Gebruik `target` voor een hoofdletterongevoelige substring-match op het label wanneer u de naam of het e-mailadres van een persoon kent, maar niet diens id.

Verwijderingen leggen het label vast op het moment van het event, zodat een verwijderde gebruiker of moderator nog steeds kan worden geïdentificeerd nadat de onderliggende record is verdwenen.

## Beheerde tenants

Als uw tenant andere tenants beheert, stel dan `includeManagedTenants=true` in om events van uw tenant en elke tenant die het beheert in één antwoord te retourneren. De `tenantId` van elke geretourneerde log vertelt u van welke tenant deze afkomstig is.

[inline-code-attrs-start title = 'AuditLog cURL Voorbeeld'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog Request Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Max 10000. Standaard 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Alleen events uitgevoerd door deze gebruikersnaam. **/
    username?: string
    /** Alleen events van dit IP-adres. **/
    ip?: string
    /** Alleen events van dit type. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Alleen events voor deze resource, bijv. User of Moderator. **/
    resourceName?: string
    /** Alleen events waarvan het betreffende object deze id heeft. **/
    targetId?: string
    /** Hoofdletterongevoelige substring-match op het label van het betreffende object. **/
    target?: string
    /** Retourneer ook events van tenants die deze tenant beheert. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog Response Structuur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Inbegrepen bij fout. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Inbegrepen bij fout. **/
    reason?: string
    /** De logs! **/
    auditLogs: AuditLog[]
}
[inline-code-end]