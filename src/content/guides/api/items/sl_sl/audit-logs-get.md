[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ta API uporablja paginacijo, ki jo omogočajo parametri `skip`, `limit`, `before` in `after`. AuditLogi se privzeto vračajo v straneh po `1000`, z največjim `limit`om `10000`, razvrščeni po `when` in `id`. Strani so velike, ker se ta endpoint običajno uporablja za izvoz zgodovine in ne za interaktivno listanje.

Vsakih `100` vrnjenih dnevnikov ima ceno `1` kredita.

Privzeto prejmete seznam z **najnovejšimi elementi na začetku**. Tako lahko začnete z anketiranjem pri `skip=0` in paginirate, dokler ne najdete zadnjega porabljenega zapisa.

Alternativno lahko razvrstite od najstarejšega proti najnovejšemu in paginirate, dokler ni več zapisov.

Razvrščanje se izvede z nastavitvijo `order` na `ASC` ali `DESC`. Privzeto je `DESC`.

Poizvedba po datumu je mogoča prek `before` in `after` kot časovni žigi z milisekundami. `before` in `after` NISTA vključujoča, vsak pa se lahko uporablja tudi samostojno.

## Iskanje, kaj se je zgodilo z osebo

Vsak dogodek beleži, kdo ga je izvedel (`username`, `userId`, `ip`) in ločeno, na čem je bil izveden. `targetLabel` je človeku berljiva oznaka tega objekta, na primer `jsmith (jsmith@example.com)`, `targetId` pa je njegov id. Uporabite `target` za iskanje podniza neodvisno od velikosti črk na oznaki, ko poznate ime ali e-pošto osebe, ne pa njenega id.

Brisanja zajamejo oznako v času dogodka, zato je odstranjenega uporabnika ali moderatorja mogoče še vedno prepoznati, tudi ko osnovni zapis ne obstaja več.

## Upravljani najemniki (tenants)

Če vaš tenant upravlja druge tenante, nastavite `includeManagedTenants=true`, da v enem odgovoru vrnete dogodke iz svojega tenanta in vseh tenantov, ki jih upravlja. `tenantId` vsakega vrnjenega dnevnika vam pove, iz katerega tenanta izvira.

[inline-code-attrs-start title = 'Primer AuditLog cURL zahteve'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog zahteve'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Največ 10000. Privzeto 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Samo dogodki tega uporabniškega imena. **/
    username?: string
    /** Samo dogodki s tega IP naslova. **/
    ip?: string
    /** Samo dogodki te vrste. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Samo dogodki za ta vir, npr. User ali Moderator. **/
    resourceName?: string
    /** Samo dogodki, katerih prizadeti objekt ima ta id. **/
    targetId?: string
    /** Iskanje podniza neodvisno od velikosti črk na oznaki prizadetega objekta. **/
    target?: string
    /** Vrni tudi dogodke iz tenantov, ki jih ta tenant upravlja. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Vključeno ob napaki. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Vključeno ob napaki. **/
    reason?: string
    /** Dnevniki! **/
    auditLogs: AuditLog[]
}
[inline-code-end]