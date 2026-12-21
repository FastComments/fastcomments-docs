[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Дозволяє отримувати голоси, залишені користувачем для заданого `urlId`. Приймає `userId`, яким може бути будь-який користувач FastComments.com або `SSO User`.

Вартість залежить від кількості повернутих голосів — `1 кредит за 1000` повернутих голосів, мінімум `1`.

Це корисно, якщо ви хочете показати, чи голосував користувач за коментар. Отримуючи коментарі, просто одночасно викликайте цей API для користувача з тим самим `urlId`.

Якщо ви використовуєте анонімне голосування, то замість цього слід передати `anonUserId`.

[inline-code-attrs-start title = 'Приклад cURL запиту Votes For User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Приклад cURL запиту Votes For Anon User'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Зверніть увагу, що анонімні голоси з\'являться у списку `appliedAuthorizedVotes`. Вони вважаються авторизованими, оскільки були створені через API з API-ключем.

[inline-code-attrs-start title = 'Структура запиту Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура відповіді Votes For User'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]