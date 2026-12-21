[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този API използва пагинация, осигурена от параметрите `skip`, `limit`, `before` и `after`. AuditLogs се връщат по страници от `1000` по подразбиране, с максимален `limit` от `10000`, подредени по `when` и `id`. Страниците са големи, защото този endpoint обикновено се използва за извличане на цялата история, а не за интерактивно разглеждане.

Всеки `100` върнати лога има кредитна стойност от `1`.

По подразбиране ще получите списък с **най-новите елементи първи**. По този начин можете да започнете опитване със `skip=0` и да пагинирате, докато намерите последния консумиран запис.

Алтернативно можете да сортирате от най-стария към най-новия и да пагинирате, докато няма повече записи.

Сортирането се извършва чрез задаване на `order` на `ASC` или `DESC`. По подразбиране е `DESC`.

Търсене по дата е възможно чрез `before` и `after` като времеви печати с милисекунди. `before` и `after` НЕ са включителни и всеки от тях може да се използва самостоятелно.

## Намиране на случилото се с дадено лице

Всяко събитие записва кой го е извършил (`username`, `userId`, `ip`) и, отделно, върху какво е извършено. `targetLabel` е четимо от човек етикет на този обект, например `jsmith (jsmith@example.com)`, а `targetId` е неговият идентификатор. Използвайте `target` за търсене на подниз без значение на регистъра в етикета, когато знаете името или имейла на лице, но не и неговия идентификатор.

Изтриванията запазват етикета в момента на събитието, така че премахнат потребител или модератор може да бъде идентифициран и след изчезването на основния запис.

## Управлявани наематели

Ако вашият tenant управлява други tenants, задайте `includeManagedTenants=true`, за да върнете събития от вашия tenant и всеки tenant, който той управлява, в един отговор. `tenantId` на всеки върнат лог ви казва от кой tenant идва.

[inline-code-attrs-start title = 'Пример за AuditLog с cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Максимум 10000. По подразбиране 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Само събития, извършени от този username. **/
    username?: string
    /** Само събития от този IP адрес. **/
    ip?: string
    /** Само събития от този тип. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Само събития за този ресурс, напр. User или Moderator. **/
    resourceName?: string
    /** Само събития, чийто засегнат обект има този идентификатор. **/
    targetId?: string
    /** Търсене на подниз без значение на регистъра в етикета на засегнатия обект. **/
    target?: string
    /** Да върне и събития от tenants, които този tenant управлява. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Включва се при неуспех. **/
    reason?: string
    /** Логовете! **/
    auditLogs: AuditLog[]
}
[inline-code-end]