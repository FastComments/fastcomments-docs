[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей API використовує пагінацію, що надається параметрами `skip`, `limit`, `before` та `after`. AuditLogs повертаються сторінками по `1000` за замовчуванням, з максимальним `limit` у `10000`, відсортованими за `when` та `id`. Сторінки великі, оскільки цей ендпоінт зазвичай використовується для вивантаження історії, а не для її інтерактивного перегляду.

Кожні `100` повернутих логів мають вартість `1` кредит.

За замовчуванням ви отримаєте список, де **спочатку йдуть найновіші елементи**. Таким чином, ви можете почати опитування з `skip=0` і продовжувати пагінацію, доки не знайдете останній запис, який ви вже опрацювали.

Крім того, ви можете відсортувати від найстаріших до найновіших і виконувати пагінацію, доки записи не закінчаться.

Сортування можна виконати, встановивши `order` у значення `ASC` або `DESC`. За замовчуванням використовується `DESC`.

Фільтрація за датою можлива через `before` та `after` як часові мітки з мілісекундами. `before` та `after` НЕ є інклюзивними, і кожен з них можна використовувати окремо.

## З'ясування, що сталося з людиною

Кожна подія записує, хто її виконав (`username`, `userId`, `ip`) і, окремо, над чим вона була виконана. `targetLabel` — це зрозуміла для людини мітка цього об'єкта, наприклад `jsmith (jsmith@example.com)`, а `targetId` — її ідентифікатор. Використовуйте `target` для пошуку за підрядком без урахування регістру в мітці, коли ви знаєте ім'я або email людини, але не її ідентифікатор.

Видалення фіксують мітку на момент події, тому видаленого користувача або модератора все одно можна ідентифікувати після того, як вихідний запис зник.

## Керовані орендарі

Якщо ваш орендар керує іншими орендарями, встановіть `includeManagedTenants=true`, щоб отримати події від вашого орендаря та кожного орендаря, яким він керує, в одній відповіді. Поле `tenantId` кожного повернутого логу вказує, з якого орендаря він походить.

[inline-code-attrs-start title = 'Приклад AuditLog за допомогою cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Максимум 10000. За замовчуванням 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Тільки події, виконані цим користувачем. **/
    username?: string
    /** Тільки події з цієї IP-адреси. **/
    ip?: string
    /** Тільки події цього типу. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Тільки події для цього ресурсу, наприклад User або Moderator. **/
    resourceName?: string
    /** Тільки події, чиїм задіяним об'єктом є об'єкт з цим id. **/
    targetId?: string
    /** Пошук за підрядком без урахування регістру в мітці задіяного об'єкта. **/
    target?: string
    /** Також повертати події від орендарів, якими керує цей орендар. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Включається у разі помилки. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Включається у разі помилки. **/
    reason?: string
    /** Логи! **/
    auditLogs: AuditLog[]
}
[inline-code-end]