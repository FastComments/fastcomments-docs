[api-resource-header-start name = 'Vote'; route = 'GET /api/v1/votes/for-user'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Позволява извличане на гласовете, оставени от потребител на даден `urlId`. Приема `userId`, който може да бъде всеки FastComments.com или `SSO User`.

Цената се базира на броя върнати гласове — `1 кредит на 1000` върнати гласа, с минимум `1`.

Това е полезно, ако искате да покажете дали потребител е гласувал за коментар. При извличане на коментари просто извикайте този API едновременно за потребителя със същия `urlId`.

Ако използвате анонимно гласуване, вместо това трябва да подадете `anonUserId`.

[inline-code-attrs-start title = 'Пример с cURL за гласове на потребител'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&userId=some-user-id'
[inline-code-end]

[inline-code-attrs-start title = 'Пример с cURL за гласове на анонимен потребител'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request GET \
  --url 'https://fastcomments.com/api/v1/votes/for-user?tenantId=demo&API_KEY=DEMO_API_SECRET&urlId=test&anonUserId=some-user-id'
[inline-code-end]

Имайте предвид, че анонимните гласове ще се появят в списъка `appliedAuthorizedVotes`. Те се считат за упълномощени, тъй като са създадени чрез API с API ключ.

[inline-code-attrs-start title = 'Структура на заявката за гласове на потребител'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface VotesForUserRequestQueryParams {
    tenantId: string
    API_KEY: string
    urlId: string
    userId?: string
    anonUserId?: string
}
[inline-code-end]

[inline-code-attrs-start title = 'Структура на отговора за гласове на потребител'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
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