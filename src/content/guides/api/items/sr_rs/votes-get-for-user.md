[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Омогућава добављање гласова које је корисник оставио на датој `urlId`. Прихвата `userId` који може бити било који FastComments.com или `SSO User`.

Трошак се заснива на броју враћених гласова и износи `1 кредит на 1000` враћених гласова, са минимумом од `1`.

Ово је корисно ако желите да прикажете да ли је корисник гласао на коментар. Када добављате коментаре, једноставно позовите овај API истовремено за корисника са истим `urlId`.

Ако користите анонимно гласање, онда треба да проследите `anonUserId` уместо тога.

[inline-code-attrs-start title = 'Пример cURL захтева за гласове корисника'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Пример cURL захтева за гласове анонимног корисника'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Имајте у виду да ће анонимни гласови бити приказани у листи `appliedAuthorizedVotes`. Они се сматрају ауторизованим јер су креирани путем API-ја са API кључем.

[inline-code-attrs-start title = 'Структура захтева за гласове корисника'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за гласове корисника'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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