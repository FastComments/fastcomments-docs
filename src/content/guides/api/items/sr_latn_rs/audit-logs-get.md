[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API koristi paginaciju, koju obezbeđuju parametri `skip`, `limit`, `before` i `after`. AuditLog zapisi se vraćaju po stranicama od `1000` zapisa podrazumevano, sa maksimalnim `limit` od `10000`, sortirano po `when` i `id`. Stranice su velike jer se ovaj endpoint obično koristi za izvoz istorije, a ne za njeno interaktivno pregledanje.

Svaka `100` vraćenih log zapisa ima cenu od `1` kredita.

Podrazumevano, dobićete listu sa **najnovijim stavkama prvo**. Na taj način možete započeti pretragu sa `skip=0` i paginirati dok ne pronađete poslednji zapis koji ste već obradili.

Alternativno, možete sortirati od najstarijeg ka najnovijem i paginirati dok više nema zapisa.

Sortiranje se vrši postavljanjem `order` na `ASC` ili `DESC`. Podrazumevana vrednost je `DESC`.

Pretraga po datumu je moguća putem `before` i `after` kao vremenskih oznaka sa milisekundama. `before` i `after` NISU inkluzivni, i svaki od njih može se koristiti samostalno.

## Pronalaženje šta se desilo sa osobom

Svaki zapis evidentira ko je izvršio radnju (`username`, `userId`, `ip`) i, odvojeno, na šta je radnja izvršena. `targetLabel` je čitljiva oznaka tog objekta, na primer `jsmith (jsmith@example.com)`, a `targetId` je njegov id. Koristite `target` za pretragu podniza bez obzira na velika/mala slova na oznaci kada znate ime ili email osobe, ali ne i njen id.

Brisanja čuvaju oznaku u trenutku događaja, tako da se uklonjeni korisnik ili moderator i dalje mogu identifikovati nakon što osnovni zapis nestane.

## Upravljani zakupci (tenants)

Ako vaš zakupac upravlja drugim zakupcima, postavite `includeManagedTenants=true` da biste u jednom odgovoru vratili događaje iz vašeg zakupca i svih zakupaca koje on upravlja. `tenantId` svakog vraćenog log zapisa vam govori iz kog zakupca potiče.

[inline-code-attrs-start title = 'AuditLog cURL primer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog zahteva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Maksimalno 10000. Podrazumevano 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Samo događaji koje je izvršio ovaj username. **/
    username?: string
    /** Samo događaji sa ove IP adrese. **/
    ip?: string
    /** Samo događaji ovog tipa. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Samo događaji za ovaj resurs, npr. User ili Moderator. **/
    resourceName?: string
    /** Samo događaji čiji pogođeni objekat ima ovaj id. **/
    targetId?: string
    /** Podudaranje podniza bez obzira na velika/mala slova na oznaci pogođenog objekta. **/
    target?: string
    /** Takođe vrati događaje iz zakupaca koje ovaj zakupac upravlja. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Uključeno pri neuspehu. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Uključeno pri neuspehu. **/
    reason?: string
    /** Log zapisi! **/
    auditLogs: AuditLog[]
}
[inline-code-end]