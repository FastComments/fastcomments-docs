[api-resource-header-start name = 'TenantUser'; route = 'DELETE /api/v1/tenant-users/:id'; creditsCost = 5; creditsVary = true; api-resource-header-end]

Цей маршрут забезпечує видалення `TenantUser` за ідентифікатором.

Видалення коментарів користувача можливе за допомогою параметра запиту `deleteComments`. Зверніть увагу, що якщо він має значення true:

1. Усі коментарі користувача буде видалено в режимі реального часу.
2. Усі __дочірні__ (тепер осиротілі) коментарі буде видалено або анонімізовано залежно від конфігурації сторінки, пов'язаної з кожним коментарем. Наприклад, якщо режим видалення гілки — "anonymize", відповіді залишаться, а коментарі користувача буде анонімізовано. Це застосовується лише тоді, коли `commentDeleteMode` має значення `Remove` (значення за замовчуванням).
3. `creditsCost` стає `10`.

### Анонімізовані коментарі

Ви можете зберегти коментарі користувача, але просто анонімізувати їх, встановивши `commentDeleteMode=1`.

Якщо коментарі користувача анонімізовано, наступні значення встановлюються в null:

    - commenterName
    - commenterEmail
    - avatarSrc
    - userId
    - anonUserId
    - mentions
    - badges

`isDeleted` та `isDeletedUser` встановлюються в `true`.

Під час відображення віджет коментарів використовуватиме `DELETED_USER_PLACEHOLDER` (за замовчуванням: "[deleted]") для імені користувача та `DELETED_CONTENT_PLACEHOLDER` для коментаря. Їх можна налаштувати через інтерфейс налаштування віджета (Widget Customization UI).

### Приклади

[inline-code-attrs-start title = 'Приклад cURL видалення TenantUser'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/tenant-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту видалення TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum TenantUserCommentDeleteMode {
    Remove = 0, // за замовчуванням
    Anonymize = 1
}

interface TenantUserDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: TenantUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді видалення TenantUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface TenantUserDeleteResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'not-found' | 'unauthorized'
    /** Included on failure. **/
    reason?: string
}
[inline-code-end]