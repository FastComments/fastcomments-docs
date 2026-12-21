[api-resource-header-start name = 'AuditLog'; route = 'GET /api/v1/audit-logs'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Этот API использует пагинацию, предоставляемую параметрами `skip`, `limit`, `before` и `after`. AuditLogs по умолчанию возвращаются страницами по `1000` записей, с максимальным `limit` равным `10000`, отсортированные по `when` и `id`. Страницы такие большие, потому что этот эндпоинт обычно используется для выгрузки истории, а не для её интерактивного просмотра.

Каждые `100` возвращённых логов имеют стоимость `1` кредит.

По умолчанию вы получите список, **отсортированный от самых новых к старым**. Таким образом, вы можете начать опрос с `skip=0` и продолжать пагинацию, пока не найдёте последнюю обработанную вами запись.

В качестве альтернативы, вы можете отсортировать от старых к новым и продолжать пагинацию, пока записи не закончатся.

Сортировка выполняется установкой `order` в значение `ASC` или `DESC`. По умолчанию используется `DESC`.

Фильтрация по дате возможна через `before` и `after` в виде временных меток с миллисекундами. `before` и `after` НЕ являются включающими, и каждый из них можно использовать отдельно.

## Поиск событий, связанных с пользователем

Каждое событие записывает, кто его выполнил (`username`, `userId`, `ip`) и, отдельно, над каким объектом оно было выполнено. `targetLabel` — это удобочитаемая метка этого объекта, например `jsmith (jsmith@example.com)`, а `targetId` — его идентификатор. Используйте `target` для поиска подстроки без учёта регистра по метке, когда вы знаете имя или email пользователя, но не его идентификатор.

При удалении метка фиксируется на момент события, поэтому удалённого пользователя или модератора всё ещё можно идентифицировать после удаления исходной записи.

## Управляемые тенанты

Если ваш тенант управляет другими тенантами, установите `includeManagedTenants=true`, чтобы получить события из вашего тенанта и всех управляемых им тенантов в одном ответе. Поле `tenantId` каждого возвращённого лога указывает, из какого тенанта он пришёл.

[inline-code-attrs-start title = 'Пример cURL-запроса AuditLog'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/audit-logs?tenantId=demo&API_KEY=DEMO_API_SECRET&skip=0&order=ASC&before=123&after=456'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsRequestQueryParams {
    tenantId: string
    API_KEY: string
    order?: 'ASC' | 'DESC'
    /** Максимум 10000. По умолчанию 1000. **/
    limit?: number
    skip?: number
    before?: number
    after?: number
    /** Только события, выполненные этим именем пользователя. **/
    username?: string
    /** Только события с этого IP-адреса. **/
    ip?: string
    /** Только события этого типа. **/
    crudType?: 'c' | 'r' | 'u' | 'd' | 'login'
    /** Только события для этого ресурса, например User или Moderator. **/
    resourceName?: string
    /** Только события, у которых затронутый объект имеет этот идентификатор. **/
    targetId?: string
    /** Поиск подстроки без учёта регистра по метке затронутого объекта. **/
    target?: string
    /** Также возвращать события из тенантов, которыми управляет этот тенант. **/
    includeManagedTenants?: boolean
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа AuditLog'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface AuditLogsResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'invalid-limit' | 'invalid-skip'
    /** Включается при ошибке. **/
    reason?: string
    /** Логи! **/
    auditLogs: AuditLog[]
}
[inline-code-end]