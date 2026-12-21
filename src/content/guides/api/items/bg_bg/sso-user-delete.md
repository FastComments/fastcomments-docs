[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Този маршрут осигурява премахването на един SSO потребител по неговия id.

Имайте предвид, че при повторно зареждане на коментарния уиджет с payload за този потребител, потребителят просто ще бъде безпроблемно пресъздаден.

Изтриването на коментарите на потребителя е възможно чрез query параметъра `deleteComments`. Имайте предвид, че ако той е true:

1. Всички коментари на потребителя ще бъдат изтрити на живо.
2. Всички __дъщерни__ (вече осиротели) коментари ще бъдат изтрити или анонимизирани в зависимост от конфигурацията на страницата, свързана с всеки коментар. Например, ако режимът на изтриване на нишка е "anonymize", отговорите ще останат, а коментарите на потребителя ще бъдат анонимизирани. Това се прилага само когато `commentDeleteMode` е `Remove` (стойността по подразбиране).
3. `creditsCost` става `2`.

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

При рендиране коментарният уиджет ще използва `DELETED_USER_PLACEHOLDER` (по подразбиране: "[deleted]") за името на потребителя и `DELETED_CONTENT_PLACEHOLDER` за коментара. Те могат да бъдат персонализирани чрез UI за персонализиране на уиджета.

### Примери

[inline-code-attrs-start title = 'Пример с cURL за премахване на SSOUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура на заявката за премахване на SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // по подразбиране
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** Можете да зададете това на true, за да изтриете и коментарите на потребителя. Това удвоява цената в кредити. **/
    deleteComments?: 'true' | 'false'
    /** Можете да зададете това по желание, за да определите как да се обработят коментарите на потребителя. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за премахване на SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Включва се при неуспех. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Включва се при неуспех. **/
    reason?: string
    user?: SSOUser; // При успех връщаме премахнатия потребител.
}
[inline-code-end]