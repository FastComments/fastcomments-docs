[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Ovaj API koristi paginaciju, koju omogućavaju parametri `skip`, `limit`, `before` i `after`. AuditLogovi se vraćaju u stranicama od `1000` zapisa po defaultu, s maksimalnim `limit`om od `10000`, sortirani po `when` i `id`. Stranice su velike jer se ovaj endpoint obično koristi za izvoz povijesti, a ne za interaktivno listanje.

Svaki `100` vraćenih zapisa ima cijenu od `1` kredita.

Po defaultu dobit ćete listu s **najnovijim stavkama prvo**. Tako možete započeti s `skip=0` i paginirati dok ne pronađete posljednji zapis koji ste već obradili.

Alternativno, možete sortirati od najstarijeg prema najnovijem i paginirati dok više nema zapisa.

Sortiranje se može postaviti parametrom `order` na `ASC` ili `DESC`. Default je `DESC`.

Pretraživanje po datumu moguće je putem `before` i `after` kao vremenskih oznaka s milisekundama. `before` i `after` NISU inkluzivni, a svaki se može koristiti i samostalno.

## Pronalaženje što se dogodilo s osobom

Svaki zapisuje tko je izvršio događaj (`username`, `userId`, `ip`) te, odvojeno, na čemu je izvršen. `targetLabel` je čitljiva oznaka tog objekta, npr. `jsmith (jsmith@example.com)`, a `targetId` je njegov id. Koristite `target` za pretragu podniza bez obzira na velika/mala slova na oznaci kada znate ime ili e-mail osobe, ali ne i njezin id.

Brisanja bilježe oznaku u trenutku događaja, tako da se uklonjeni korisnik ili moderator može identificirati i nakon što temeljni zapis nestane.

## Upravljani tenantovi

Ako vaš tenant upravlja drugim tenantovima, postavite `includeManagedTenants=true` da biste u jednom odgovoru dobili događaje iz svog tenanta i svih tenantova koje upravlja. `tenantId` svakog vraćenog zapisa govori vam iz kojeg tenanta dolazi.

[inline-code-attrs-start title = 'AuditLog cURL primjer'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog zahtjeva'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Maksimalno 10000. Default 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Samo događaji koje je izvršio ovaj username. **/
    username?: string
    /** Samo događaji s ove IP adrese. **/
    ip?: string
    /** Samo događaji ovog tipa. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Samo događaji za ovaj resurs, npr. User ili Moderator. **/
    resourceName?: string
    /** Samo događaji čiji pogođeni objekt ima ovaj id. **/
    targetId?: string
    /** Pretraga podniza bez obzira na velika/mala slova na oznaci pogođenog objekta. **/
    target?: string
    /** Također vrati događaje iz tenantova koje ovaj tenant upravlja. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Struktura AuditLog odgovora'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Uključeno kod neuspjeha. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Uključeno kod neuspjeha. **/
    reason?: string
    /** Zapisi! **/
    auditLogs: AuditLog[]
}
[inline-code-end]