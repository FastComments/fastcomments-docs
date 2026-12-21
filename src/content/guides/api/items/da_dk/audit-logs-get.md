[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Denne API bruger paginering, leveret via parametrene `skip`, `limit`, `before` og `after`. AuditLogs returneres som standard i sider på `1000`, med en maksimal `limit` på `10000`, sorteret efter `when` og `id`. Siderne er store, fordi dette endpoint typisk bruges til at dumpe historik frem for at bladre igennem den interaktivt.

Hver `100` returnerede logfiler koster `1` credit.

Som standard modtager du en liste med **de nyeste elementer først**. På den måde kan du polle med start ved `skip=0` og paginere, indtil du finder den sidste post, du har forbrugt.

Alternativt kan du sortere ældst-først og paginere, indtil der ikke er flere poster.

Sortering kan udføres ved at sætte `order` til enten `ASC` eller `DESC`. Standardværdien er `DESC`.

Forespørgsel efter dato er mulig via `before` og `after` som tidsstempler i millisekunder. `before` og `after` er IKKE inkluderende, og hver af dem kan bruges separat.

## Finde ud af, hvad der er sket med en person

Hver begivenhed registrerer, hvem der udførte den (`username`, `userId`, `ip`) og, separat, hvad den blev udført på. `targetLabel` er en menneskelæsbar etiket for det objekt, f.eks. `jsmith (jsmith@example.com)`, og `targetId` er dets id. Brug `target` til en versalfølsom substring-match på etiketten, når du kender en persons navn eller e-mail, men ikke deres id.

Sletninger gemmer etiketten på tidspunktet for begivenheden, så en fjernet bruger eller moderator stadig kan identificeres, efter at den underliggende post er væk.

## Administrerede tenants

Hvis din tenant administrerer andre tenants, så sæt `includeManagedTenants=true` for at returnere begivenheder fra din tenant og alle tenants, den administrerer, i ét svar. Hver returnerede logføringens `tenantId` fortæller dig, hvilken tenant den kom fra.

[inline-code-attrs-start title = 'AuditLog cURL Eksempel'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog Forespørgselsstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Maks 10000. Standard er 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Kun begivenheder udført af dette brugernavn. **/
    username?: string
    /** Kun begivenheder fra denne IP-adresse. **/
    ip?: string
    /** Kun begivenheder af denne type. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Kun begivenheder for denne ressource, f.eks. User eller Moderator. **/
    resourceName?: string
    /** Kun begivenheder, hvis berørte objekt har dette id. **/
    targetId?: string
    /** Versalfølsom substring-match på det berørte objekts etiket. **/
    target?: string
    /** Returner også begivenheder fra tenants, som denne tenant administrerer. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'AuditLog Svarstruktur'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Inkluderet ved fejl. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Inkluderet ved fejl. **/
    reason?: string
    /** Logfilerne! **/
    auditLogs: AuditLog[]
}
[inline-code-end]