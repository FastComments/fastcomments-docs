[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Позволяет получить голоса, оставленные пользователем для заданного `urlId`. Принимает `userId`, который может быть любым пользователем FastComments.com или `SSO User`.

Стоимость зависит от количества возвращённых голосов: `1 кредит за 1000` возвращённых голосов, минимум `1`.

Это полезно, если вы хотите показать, голосовал ли пользователь за комментарий. При получении комментариев просто одновременно вызывайте этот API для пользователя с тем же `urlId`.

Если вы используете анонимное голосование, то вместо этого следует передать `anonUserId`.

[inline-code-attrs-start title = 'Пример cURL запроса голосов пользователя'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Пример cURL запроса голосов анонимного пользователя'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Обратите внимание, что анонимные голоса появятся в списке `appliedAuthorizedVotes`. Они считаются авторизованными, так как были созданы через API с использованием API-ключа.

[inline-code-attrs-start title = 'Структура запроса голосов пользователя'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа голосов пользователя'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserResponse {
    status: 'success' | 'failed'
    /** Включается при ошибке. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id' | 'invalid-user-id'
    /** Включается при ошибке. **/
    reason?: string
    /** Авторизованные, проверенные голоса, применённые к соответствующим комментариям. **/
    appliedAuthorizedVotes: Vote[]
    /** Голоса, ожидающие проверки, ещё не применённые к соответствующим комментариям. **/
    pendingVotes: Vote[]
}
[inline-code-end]