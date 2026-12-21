[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Голоса должны запрашиваться по `urlId`.

Стоимость зависит от количества возвращённых голосов: `1 кредит за 1000` возвращённых голосов, минимум `1`.

### Типы голосов

Существует три типа голосов:

- Аутентифицированные голоса, которые применяются к соответствующему комментарию. Вы можете создавать их через этот API.
- Аутентифицированные голоса, которые **ожидают** проверки и поэтому ещё не применены к комментарию. Они создаются, когда пользователь использует механизм *login to vote* на FastComments.com.
- Анонимные голоса, которые применяются к соответствующему комментарию. Они создаются вместе с анонимным комментированием.

Они возвращаются в отдельных списках API, чтобы избежать путаницы.

[inline-code-attrs-start title = 'Пример запроса голосов через cURL'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Структура запроса голосов'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура ответа голосов'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesResponse {
    status: 'success' | 'failed'
    /** Included on failure. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-url-id'
    /** Included on failure. **/
    reason?: string
    /** Authorized, verified votes, applied to their corresponding comments. **/
    appliedAuthorizedVotes: Vote[]
    /** Anonymous votes, applied to their corresponding comments. **/
    appliedAnonymousVotes: Vote[]
    /** Votes pending verification, not yet applied to their corresponding comments. **/
    pendingVotes: Vote[]
}
[inline-code-end]

#### Примечания об анонимных голосах

Обратите внимание, что анонимные голоса, созданные через этот API, появятся в списке `appliedAuthorizedVotes`. Они считаются авторизованными, так как были созданы через API с использованием API-ключа.

Структура `appliedAnonymousVotes` предназначена для голосов, созданных без email, API-ключа и т.д.