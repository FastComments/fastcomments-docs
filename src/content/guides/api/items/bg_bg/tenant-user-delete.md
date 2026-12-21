[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Този маршрут осигурява премахването на `TenantUser` по идентификатор.

Изтриването на коментарите на потребителя е възможно чрез параметъра на заявката `deleteComments`. Обърнете внимание, че ако той е true:

1. Всички коментари на потребителя ще бъдат изтрити на живо.
2. Всички __дъщерни__ (вече осиротели) коментари ще бъдат изтрити или анонимизирани в зависимост от конфигурацията на страницата, свързана с всеки коментар. Например, ако режимът на изтриване на нишка е "anonymize", отговорите ще останат, а коментарите на потребителя ще бъдат анонимизирани. Това се прилага само когато `commentDeleteMode` е `Remove` (стойността по подразбиране).
3. `creditsCost` става `10`.

### Анонимизирани коментари

Можете да запазите коментарите на потребителя, но просто да ги анонимизирате, като зададете `commentDeleteMode=1`.

Ако коментарите на потребителя са анонимизирани, следните стойности се задават на null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` и `isDeletedUser` се задават на `true`.

При визуализиране уиджетът за коментари ще използва `DELETED_USER_PLACEHOLDER` (по подразбиране: "[deleted]") за името на потребителя и `DELETED_CONTENT_PLACEHOLDER` за коментара. Те могат да бъдат персонализирани чрез интерфейса за персонализация на уиджета.

### Примери

[inline-code-attrs-start title = 'Пример с cURL за премахване на TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за премахване на TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // по подразбиране
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** Можете да зададете това на true, за да изтриете и коментарите на потребителя. Това удвоява цената в кредити. **/
    deleteComments?: 'true' | 'false'
    /** Можете да зададете това по желание, за да определите как да се обработят коментарите на потребителя. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за премахване на TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Включва се при неуспех. **/
    reason?: string
}
[inline-code-end]