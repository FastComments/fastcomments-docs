[api-resource-header-start name = 'SSOUser'; route = 'DELETE /api/v1/sso-users/:id'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Цей маршрут забезпечує видалення одного SSO-користувача за його ідентифікатором.

Зверніть увагу, що повторне завантаження віджета коментарів із даними (payload) для цього користувача просто безшовно відтворить користувача.

Видалення коментарів користувача можливе за допомогою параметра запиту `deleteComments`. Зверніть увагу, що якщо він має значення true:

1. Усі коментарі користувача буде видалено в режимі реального часу.
2. Усі __дочірні__ (тепер осиротілі) коментарі буде видалено або анонімізовано залежно від конфігурації сторінки, пов'язаної з кожним коментарем. Наприклад, якщо режим видалення гілки — "anonymize", відповіді залишаться, а коментарі користувача буде анонімізовано. Це застосовується лише тоді, коли `commentDeleteMode` має значення `Remove` (значення за замовчуванням).
3. `creditsCost` стає `2`.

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

Під час рендерингу віджет коментарів використовуватиме `DELETED_USER_PLACEHOLDER` (за замовчуванням: "[deleted]") для імені користувача та `DELETED_CONTENT_PLACEHOLDER` для коментаря. Їх можна налаштувати через інтерфейс налаштувань віджета (Widget Customization UI).

### Приклади

[inline-code-attrs-start title = 'Приклад видалення SSOUser за допомогою cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request DELETE \
  --url 'https://fastcomments.com/api/v1/sso-users/xyz?tenantId=demo&API_KEY=DEMO_API_SECRET'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запиту на видалення SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
enum SSOUserCommentDeleteMode {
    Remove = 0, // за замовчуванням
    Anonymize = 1
}

interface SSOUsersDeleteQueryParams {
    tenantId: string
    API_KEY: string
    /** You can set this to true to also delete the user's comments. This will double the credit cost. **/
    deleteComments?: 'true' | 'false'
    /** You can set this as desired to determine how to handle the user's comments. **/
    commentDeleteMode?: SSOUserCommentDeleteMode
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді на видалення SSOUser'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface SSOUsersResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-id' | 'user-does-not-exist'
    /** Included on failure. **/
    reason?: string
    user?: SSOUser; // We return the removed user on success.
}
[inline-code-end]