[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Овај API користи пагинацију, обезбеђену преко параметара `skip`, `limit`, `before` и `after`. AuditLogs се подразумевано враћају у страницама од `1000`, са максималним `limit` од `10000`, сортирани по `when` и `id`. Странице су велике јер се овај крајња тачка обично користи за извоз историје, а не за интерактивно листање.

Сваких `100` враћених логова кошта `1` кредит.

Подразумевано ћете добити листу са **најновијим ставкама прво**. На тај начин можете почети са `skip=0` и пагинирати док не пронађете последњи запис који сте конзумирали.

Алтернативно, можете сортирати од најстаријег ка најновијем и пагинирати док више нема записа.

Сортирање се врши постављањем `order` на `ASC` или `DESC`. Подразумевано је `DESC`.

Претрага по датуму је могућа преко `before` и `after` као временске ознаке у милисекундама. `before` и `after` НИСУ инклузивни, и сваки од њих може се користи самостално.

## Проналажење шта се десило са особом

Сваки догађај бележи ко га је извршио (`username`, `userId`, `ip`) и, одвојено, на чему је извршен. `targetLabel` је читљива ознака за тај објекат, на пример `jsmith (jsmith@example.com)`, а `targetId` је његов id. Користите `target` за претрагу подстринга без разликовања великих и малих слова у ознаци када знате име или имејл особе, али не и њен id.

Брисања бележе ознаку у тренутку догађаја, тако да уклоњеног корисника или модератора и даље можете идентификовати након што је основни запис избрисан.

## Управљани тенанти

Ако ваш tenant управља другим tenant-има, поставите `includeManagedTenants=true` да бисте у једном одговору добили догађаје из свог tenant-а и свих tenant-а којима управља. `tenantId` сваког враћеног лога вам говори из ког tenant-а потиче.

[inline-code-attrs-start title = 'AuditLog cURL пример'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Структура AuditLog захтева'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Максимално 10000. Подразумевано 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Само догађаји које је извршио овај username. **/
    username?: string
    /** Само догађаји са ове IP адресе. **/
    ip?: string
    /** Само догађаји овог типа. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Само догађаји за овај ресурс, нпр. User или Moderator. **/
    resourceName?: string
    /** Само догађаји чији погођени објекат има овај id. **/
    targetId?: string
    /** Претрага подстринга без разликовања великих и малих слова у ознаци погођеног објекта. **/
    target?: string
    /** Такође врати догађаје из tenant-а којима овај tenant управља. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура AuditLog одговора'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Укључено при неуспеху. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Укључено при неуспеху. **/
    reason?: string
    /** Логови! **/
    auditLogs: AuditLog[]
}
[inline-code-end]