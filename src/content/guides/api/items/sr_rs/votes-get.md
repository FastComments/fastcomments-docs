[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Гласови се морају дохватити преко `urlId`.

Цена се заснива на броју враћених гласова и износи `1 кредит на 1000` враћених гласова, са минимумом од `1`.

### Врсте гласова

Постоје три врсте гласова:

- Аутентификовани гласови, који се примењују на одговарајући коментар. Њих можете креирати преко овог API-ја.
- Аутентификовани гласови, који су **на чекању** верификације, па још увек нису примењени на коментар. Ови се креирају када корисник користи FastComments.com механизам *пријави се да гласаш*.
- Анонимни гласови, који се примењују на одговарајући коментар. Ови се креирају заједно са анонимним коментарисањем.

Они се враћају у одвојеним листама у API-ју како би се смањила забуна.

[inline-code-attrs-start title = 'Пример cURL захтева за гласове'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test'
[inline-code-end]

[inline-code-attrs-start title = 'Структура захтева за гласове'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура одговора за гласове'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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

#### Напомене о анонимним гласовима

Имајте на уму да ће анонимни гласови креирани преко овог API-ја бити приказани у листи `appliedAuthorizedVotes`. Они се сматрају ауторизованим јер су креирани преко API-ја са API кључем.

Структура `appliedAnonymousVotes` је намењена гласовима креираним без имејла, API кључа итд.